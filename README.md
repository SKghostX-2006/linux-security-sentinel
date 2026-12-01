# Linux Security Sentinel

A lightweight, zero-dependency, modular Bash security auditing and baseline integrity framework for Linux systems. **Linux Security Sentinel** runs non-intrusive, read-only posture checks across seven core security vectors, computes a normalized `0–100` Security Score with risk classifications and remediation guidance, and archives timestamped audit reports.

---

## Features

* **Zero External Dependencies:** Built strictly on standard GNU/Linux tools (`bash`, `awk`, `sed`, `grep`, `find`, `stat`, `sha256sum`, `ss`, `ufw`, `iptables`).
* **Decoupled 7-Module Architecture:** Orchestrates standalone audit scripts (`01_os_audit.sh` through `07_firewall.sh`) from a central controller (`sentinel.sh`).
* **Cryptographic File Integrity Monitoring (FIM):** Generates SHA-256 baselines and compares file hashes on subsequent runs to detect tampering or missing files.
* **Normalized Risk Scoring (`0–100`):** Deducts weighted penalties from a 100-point baseline and assigns clear risk tiers (`[LOW RISK]`, `[MODERATE RISK]`, `[HIGH RISK]`).
* **Executive Summary & Health Bar:** Renders a 20-segment ASCII health bar (`[###################-]`), summary overview, and prioritized remediation steps.
* **Non-Destructive Demo Mode (`--demo`):** Simulates integrity and permission findings in memory during live presentations without modifying host files or firewall settings.
* **Persistent Audit History:** Automatically saves every run to `reports/audit_YYYY-MM-DD_HH-MM-SS.txt`.

---

## Project Structure

```text
linux-security-sentinel/
├── sentinel.sh                 # Main controller, risk scoring engine, health bar & report writer
├── modules/
│   ├── 01_os_audit.sh          # OS distribution, kernel version, and system uptime
│   ├── 02_accounts.sh          # UID 0 privilege check, interactive users (UID >= 1000), root lock status
│   ├── 03_permissions.sh       # SUID/SGID binaries and world-writable files in /etc and /var/tmp
│   ├── 04_fim.sh               # SHA-256 cryptographic baseline creation and integrity verification
│   ├── 05_auth_logs.sh         # Failed/invalid login event extraction from /var/log/auth.log
│   ├── 06_network.sh           # Listening TCP/UDP sockets and owning processes
│   └── 07_firewall.sh          # UFW status, active rule count, and non-default iptables rules
├── baselines/                  # Local SHA-256 baseline checksums (excluded via .gitignore)
└── reports/                    # Timestamped audit report logs (excluded via .gitignore)
```

---

## Getting Started

### Prerequisites

* Ubuntu / Debian-based Linux environment (tested on Ubuntu 22.04 / 24.04 / 26.04 LTS)
* GNU Bash (`v5.0+`)
* `sudo` / root privileges (required to read `/var/log/auth.log` and query `ufw` / `iptables` status)

### Installation

```bash
git clone https://github.com/SKghostX-2006/linux-security-sentinel.git
cd linux-security-sentinel
chmod +x sentinel.sh modules/*.sh
```

---

## Usage

### Standard Live Security Audit
Run all seven audit modules against your host system:

```bash
sudo ./sentinel.sh
```

### Safe Presentation / Demo Mode
Simulate file integrity (`-25 pts`) and world-writable permission (`-15 pts`) deductions without altering any system files:

```bash
sudo ./sentinel.sh --demo
```

### View Saved Reports
All reports are saved automatically under `./reports/`:

```bash
ls -lh reports/
```

---

## Risk Scoring Matrix

Every audit starts at **100 points** and applies deductions when security findings are detected:

| Security Vector | Trigger Condition | Penalty | Remediation Guidance |
| :--- | :--- | :--- | :--- |
| **Privileged Accounts** | Any account other than `root` with `UID 0` | `-30 pts` each | Verify whether extra account requires root privileges |
| **File Integrity (FIM)** | SHA-256 hash mismatch or missing baselined file | `-25 pts` | Inspect file diff and restore or re-baseline |
| **File Permissions** | World-writable files in `/etc` or `/var/tmp` | `-15 pts` | Remove world-write bit (`chmod o-w`) |
| **Login Activity** | Failed/invalid login events in `auth.log` | `-2 pts` each (max `-20`) | Check for typos or brute-force attempts |
| **Host Firewall** | `UFW` inactive, unknown, or not installed | `-10 pts` | Enable host firewall (`sudo ufw enable`) |

* **80 – 100 (`[LOW RISK]`):** System posture is healthy overall with only minor or routine items.
* **50 – 79 (`[MODERATE RISK]`):** Notable security findings require timely review to lower exposure.
* **0 – 49 (`[HIGH RISK]`):** Critical vulnerabilities or tampering indicators require immediate remediation.

---

## Sample Executive Summary Output

```text
==================================================================
                        EXECUTIVE SUMMARY                         
==================================================================
  Security Score : 98 / 100  [LOW RISK]
  Health Bar     : [###################-]
  Overview       : Your system looks healthy overall with only minor or routine items.
  Items Flagged  : 1
------------------------------------------------------------------
  Suggested Next Steps:
  * [Login Activity] 1 failed login attempt(s) seen (-2 pts): Check if typos or unauthorized sign-in attempts occurred.
------------------------------------------------------------------
  Report File    : ./reports/audit_2026-11-25_19-48-10.txt
==================================================================
[+] Audit complete!
```

---


