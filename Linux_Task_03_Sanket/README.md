# Linux Task 03 — Process Management, System Monitoring & Basic Shell Scripting

**Author:** Sanket
**Environment:** Kali Linux (ARM64) | Kernel 6.3.0-kali1-arm64 | User/Host: kali/kali

## Objective
Understand how Linux manages processes, monitors system resources, and automates tasks using shell scripts — core skills for Linux Administrators, SOC Analysts, and Security Professionals.

## Contents
```
Linux_Task_03_Sanket/
├── README.md
├── system_report.sh                  # Part E shell script
├── System_Summary_Report.md          # Part C deliverable
├── Security_Research_and_SOC.md       # Part F reference + Part G Mini SOC
├── Command_Outputs/
│   └── command_outputs.md             # Parts A–F
└── Screenshots/                       # (add your screenshots here)
```

## Tasks Completed
- **Part A** — Process monitoring: `ps`, `ps aux`, `top` (htop unavailable — see note below)
- **Part B** — Process management: `sleep 300 &`, found PID, `kill` (SIGTERM) and `kill -9` (SIGKILL)
- **Part C** — System monitoring: `free -h`, `df -h`, `uptime`, `uname -a` → System Summary Report
- **Part D** — Service monitoring: `ssh` (inactive), `NetworkManager` (active)
- **Part E** — Shell script `system_report.sh` written and executed
- **Part F** — Security commands: `ss` (in place of netstat), `who`, `w`, `last`
- **Part G** — Mini SOC analyst write-up

## Environment Notes (real-world observations)
- **htop:** could not install — Kali rolling repo returned 404 + GPG key error (`NO_PUBKEY ED65462EC8D5E4C5`). Task permits this ("If htop is not installed"); used built-in `top -b -n 1` instead.
- **netstat:** net-tools not installed; used `ss -tulnp`, the modern equivalent.

## Key Findings
| Metric | Value |
|--------|-------|
| RAM | 3.8 GiB total, 718 MiB used, 3.1 GiB available |
| Disk `/` | 62 G, 20% used |
| Uptime | 21 min |
| ssh.service | inactive (disabled) |
| NetworkManager | active (running, PID 571) |

## Screenshots To Add
1. partA_ps_psaux_top.png
2. partB_sleep_kill.png
3. partC_system_monitoring.png
4. partD_services.png
5. partE_script_output.png
6. partF_ss_who_w_last.png
