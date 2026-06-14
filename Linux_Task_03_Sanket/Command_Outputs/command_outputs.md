# Linux Task 03 — Command Outputs

> Environment: Kali Linux (ARM64) | User: `kali` | Hostname: `kali`
> Kernel: 6.3.0-kali1-arm64

> **Note:** `htop` could not be installed — the Kali rolling repo returned a 404 for the package and a GPG signing-key error (`NO_PUBKEY ED65462EC8D5E4C5`). As the task allows ("If htop is not installed"), the built-in `top` was used instead. Similarly `netstat` (net-tools) was unavailable, so the modern equivalent `ss` was used.

---

## Part A — Process Monitoring

### `ps` — processes in current shell
```
    PID TTY          TIME CMD
   1808 pts/0    00:00:01 zsh
  10484 pts/0    00:00:00 ps
```

### `ps aux | head -20` — all processes, detailed
```
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.0  0.2  21468 11404 ?        Ss   22:01   0:00 /sbin/init splash
root           2  0.0  0.0      0     0 ?        S    22:01   0:00 [kthreadd]
root           3  0.0  0.0      0     0 ?        I<   22:01   0:00 [rcu_gp]
...
root          20  0.0  0.0      0     0 ?        S    22:01   0:00 [ksoftirqd/1]
```

### `top -b -n 1 | head -20` — one-shot resource snapshot
```
top - 22:19:25 up 17 min,  1 user,  load average: 0.00, 0.00, 0.00
Tasks: 158 total,   1 running, 157 sleeping,   0 stopped,   0 zombie
%Cpu(s):  0.0 us,  0.0 sy,  0.0 ni,100.0 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
MiB Mem :   3921.2 total,   2733.4 free,    711.7 used,    663.1 buff/cache
MiB Swap:    976.0 total,    976.0 free,      0.0 used.   3209.5 avail Mem

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
      1 root      20   0   21468  11404   8332 S   0.0   0.3   0:00.26 systemd
      2 root      20   0       0      0      0 S   0.0   0.0   0:00.00 kthreadd
      ...
```

### Answers
| Question | Answer |
|----------|--------|
| **What is a Process?** | A process is a running instance of a program — code loaded into memory and being executed by the CPU, with its own resources (memory, file handles) and a unique ID. |
| **What is a PID?** | Process ID — a unique number the kernel assigns to each running process, used to reference, monitor, or terminate it. |
| **Which process uses most CPU?** | At capture the system was idle (100% idle, load avg 0.00). `systemd` (PID 1) was the top listed process; no process was CPU-heavy. |
| **Which process uses most Memory?** | `systemd` / `/sbin/init` (PID 1) at ~0.3% MEM (11404 KB RSS) — overall memory usage was low (~712 MiB used of 3.8 GiB). |

---

## Part B — Process Management

```bash
sleep 300 &
ps aux | grep sleep      # find the PID
kill 10772               # graceful termination (SIGTERM)
sleep 300 &
ps aux | grep sleep
kill -9 11854            # force kill (SIGKILL)
```

Output:
```
[1] 10772                         # first sleep started, PID 10772
kali  10772 ... sleep 300         # found via ps aux | grep sleep
[1]  + terminated  sleep 300      # kill 10772 succeeded

[1] 11854                         # second sleep started, PID 11854
kali  11854 ... sleep 300
[1]  + killed     sleep 300       # kill -9 11854 succeeded (force)
```

### Documentation
| Item | Value |
|------|-------|
| PID found (1st) | 10772 |
| Command used | `kill 10772` (SIGTERM — graceful) |
| Result | Process terminated cleanly |
| PID found (2nd) | 11854 |
| Command used | `kill -9 11854` (SIGKILL — force) |
| Result | Process killed immediately |

**`kill` vs `kill -9`:** plain `kill` sends SIGTERM (15), politely asking the process to shut down so it can clean up. `kill -9` sends SIGKILL, which the kernel enforces immediately and cannot be ignored — used when a process won't respond to SIGTERM.

---

## Part C — System Monitoring

```bash
free -h; df -h; uptime; uname -a
```

```
free -h
               total        used        free      shared  buff/cache   available
Mem:           3.8Gi       718Mi       2.7Gi        45Mi       664Mi       3.1Gi
Swap:          975Mi          0B       975Mi

df -h
Filesystem      Size  Used Avail Use% Mounted on
udev            1.9G     0  1.9G   0% /dev
tmpfs           393M  1.3M  391M   1% /run
/dev/vda2        62G   12G   47G  20% /
tmpfs           2.0G     0  2.0G   0% /dev/shm
tmpfs           5.0M     0  5.0M   0% /run/lock
/dev/vda1       512M  160K  512M   1% /boot/efi
tmpfs           393M  116K  392M   1% /run/user/1000

uptime
 22:22:56 up 21 min,  1 user,  load average: 0.12, 0.04, 0.01

uname -a
Linux kali 6.3.0-kali1-arm64 #1 SMP Debian 6.3.7-1kali1 (2023-06-29) aarch64 GNU/Linux
```

### System Summary Report
| Item | Value |
|------|-------|
| Total RAM | 3.8 GiB |
| Used RAM | 718 MiB |
| Available RAM | 3.1 GiB |
| Swap | 975 MiB (0 used) |
| Disk (root `/`) | 62 G total, 12 G used, 47 G avail (20%) |
| System Uptime | 21 minutes, 1 user, load 0.12 / 0.04 / 0.01 |
| Kernel Version | 6.3.0-kali1-arm64 (Debian 6.3.7-1kali1) |

---

## Part D — Service Monitoring

```bash
systemctl status ssh
systemctl status NetworkManager
```

**ssh.service:**
```
○ ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/lib/systemd/system/ssh.service; disabled; preset: disabled)
     Active: inactive (dead)
```

**NetworkManager.service:**
```
● NetworkManager.service - Network Manager
     Loaded: loaded (...; enabled; preset: enabled)
     Active: active (running) since Sat 2026-06-13 22:01:53 PDT; 21min ago
   Main PID: 571 (NetworkManager)
     Memory: 17.1M
```

Observation: **ssh is inactive/disabled**, **NetworkManager is active and running** (managing the `eth0` interface).

### Answers
| Question | Answer |
|----------|--------|
| **What is a Service?** | A background program (daemon) managed by the init system (systemd) that provides functionality without direct user interaction — e.g. networking, SSH, web server, database. |
| **Why are services important?** | They run essential system functions continuously and automatically (network, logging, scheduled jobs, remote access), keeping the system operational and available. |
| **How can a stopped service affect a system?** | Stopping a service disables its function — e.g. if NetworkManager stops, networking breaks; if ssh stops, remote login fails; if a database service stops, dependent apps fail. It can cause outages or break dependent components. |

---

## Part E — Shell Scripting

Script `system_report.sh` created and executed (`chmod +x` then `./system_report.sh`).

Output:
```
System Information Report
User: kali
Hostname: kali
Date: Sat Jun 13 22:23:21 PDT 2026
Current Directory: /home/kali/CyberSecurity_Lab

Memory Usage:
               total        used        free      shared  buff/cache   available
Mem:           3.8Gi       718Mi       2.7Gi        45Mi       665Mi       3.1Gi
Swap:          975Mi          0B       975Mi

Disk Usage:
Filesystem      Size  Used Avail Use% Mounted on
udev            1.9G     0  1.9G   0% /dev
tmpfs           393M  1.3M  391M   1% /run
/dev/vda2        62G   12G   47G  20% /
tmpfs           2.0G     0  2.0G   0% /dev/shm
tmpfs           5.0M     0  5.0M   0% /run/lock
/dev/vda1       512M  160K  512M   1% /boot/efi
tmpfs           393M  116K  392M   1% /run/user/1000
```

(Script file included separately as `system_report.sh`.)

---

## Part F — Security Monitoring Commands

```bash
ss -tulnp     # (used instead of netstat — net-tools unavailable)
who
w
last | head -20
```

**`ss -tulnp`** output:
```
Netid State  Recv-Q Send-Q   Local Address:Port   Peer Address:Port Process
udp   UNCONN 0      0  [fe80::...113a]%eth0:546        [::]:*
```

**`who`** output:
```
kali     tty7         2026-06-13 22:02 (:0)
```

**`w`** output:
```
 22:23:27 up 21 min,  1 user,  load average: 0.07, 0.04, 0.01
USER     TTY      FROM       LOGIN@   IDLE   JCPU   PCPU WHAT
kali     tty7     :0         22:02   21:34  11.10s  0.11s xfce4-session
```

**`last | head -20`** output:
```
kali     tty7   :0   Sat Jun 13 22:02   still logged in
reboot   system boot  6.3.0-kali1-arm6 Sat Jun 13 22:01   still running
kali     tty7   :0   Sat Jun 13 13:19 - crash  (08:42)
...
wtmp begins Fri Oct 20 18:07:02 2023
```

(Detailed purpose / security use case for each command is in `Security_Research_and_SOC.md`.)
