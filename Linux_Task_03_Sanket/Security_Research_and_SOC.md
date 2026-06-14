# Linux Task 03 — Part F (Security Commands) & Part G (Mini SOC)

## Part F — Security Monitoring Command Reference

### `netstat`
- **Purpose:** Classic tool to display network connections, listening ports, routing tables, and interface statistics. (On this Kali box net-tools wasn't installed, so `ss` was used — they show the same information.)
- **Example output:**
  ```
  Proto Recv-Q Send-Q Local Address   Foreign Address  State
  tcp        0      0 0.0.0.0:22      0.0.0.0:*        LISTEN
  ```
- **Security use case:** Spot unexpected listening ports or active connections to suspicious remote IPs — a key indicator of a backdoor, reverse shell, or malware beaconing out (C2 traffic).

### `ss`
- **Purpose:** The modern, faster replacement for `netstat`. Shows sockets, listening ports, and connections. `ss -tulnp` = TCP+UDP, listening, numeric, with the owning process.
- **Example output:**
  ```
  Netid State  Local Address:Port  Peer Address:Port Process
  udp   UNCONN [fe80::...]%eth0:546  [::]:*
  ```
- **Security use case:** Quickly enumerate which processes own which open ports. An unfamiliar process listening on a high port is a red flag for investigation.

### `who`
- **Purpose:** Shows who is currently logged into the system, on which terminal, and since when.
- **Example output:**
  ```
  kali     tty7         2026-06-13 22:02 (:0)
  ```
- **Security use case:** Detect unauthorized active sessions. Multiple or unexpected logins (especially from remote IPs) may indicate a compromised account.

### `w`
- **Purpose:** Like `who`, but also shows what each user is currently doing (their active process) plus system load and idle time.
- **Example output:**
  ```
  USER  TTY   FROM   LOGIN@   IDLE   JCPU   PCPU WHAT
  kali  tty7  :0     22:02    21:34  11.10s 0.11s xfce4-session
  ```
- **Security use case:** See not just who is logged in, but what commands/programs they're running — useful for catching a logged-in attacker mid-activity.

### `last`
- **Purpose:** Shows the history of user logins and system reboots, read from the `wtmp` log.
- **Example output:**
  ```
  kali   tty7  :0  Sat Jun 13 22:02  still logged in
  reboot system boot 6.3.0-kali1-arm6 Sat Jun 13 22:01 still running
  kali   tty7  :0  Sat Jun 13 13:19 - crash (08:42)
  ```
- **Security use case:** Audit login history to spot unusual login times, unexpected source addresses, or signs of brute-force/unauthorized access. The `crash` entry also shows an unclean shutdown, which can be worth investigating.

---

## Part G — Mini SOC Activity

*Scenario: You are a Security Analyst. A system is running slowly.*

### 1. How would you identify resource-heavy processes?
I would start with live monitoring tools to find what's consuming CPU and memory:
- `top` (or `htop` if available) — sort by `%CPU` (press `P`) and by `%MEM` (press `M`) to see the heaviest processes in real time.
- `ps aux --sort=-%cpu | head` and `ps aux --sort=-%mem | head` for a quick ranked snapshot.
- `free -h` to confirm whether memory/swap pressure is the cause, and `uptime` to check load average against the number of CPU cores.
- `df -h` to rule out a full disk, which also causes slowdowns.

This narrows it down to the specific PID(s) responsible for the load.

### 2. How would you determine whether a process is suspicious?
After identifying a heavy process, I'd investigate before assuming it's malicious:
- **Name & path** — is it a known system/app process, or something with a random/misspelled name (e.g. `crypt0miner`, a process pretending to be `systemd`)? Check the full path with `ls -l /proc/<PID>/exe`.
- **Owner** — is it running as an unexpected user or unexpectedly as root?
- **Network activity** — use `ss -tulnp` / `netstat` to see if the process has outbound connections to unknown external IPs (possible C2 / data exfiltration).
- **CPU pattern** — sustained 100% CPU from an unknown process is a classic crypto-miner sign.
- **Parent process** — check PPID; a shell spawned by a web server, for example, is suspicious.
- **Start time & login history** — correlate with `last` / `who` to see if it appeared alongside an unexpected login.

### 3. What information would you collect before terminating a process?
I would document evidence first, because killing it destroys volatile data:
- **PID and PPID** (parent), process name, and full executable path (`/proc/<PID>/exe`).
- **Owner/user** running the process.
- **Resource usage** (CPU/MEM) and start time.
- **Open files and connections** — `ss -tulnp`, `lsof -p <PID>` to record network endpoints and files in use.
- **Command line** used to launch it (`cat /proc/<PID>/cmdline`).
- **Login context** — relevant `who` / `w` / `last` entries.

Only after capturing this evidence (for the incident report and possible forensics) would I terminate it — first with `kill <PID>` (graceful), escalating to `kill -9 <PID>` if it doesn't stop. This preserves the chain of evidence while still stopping the threat.
