# Linux Fundamentals & CLI  (AWS re/Start)

A quick reference of essential Linux commands for managing Amazon EC2 instances, file permissions, users, packages, and system services.

---

## 1. Navigation & File Operations

| Command | Description | Example |
| :--- | :--- | :--- |
| `pwd` | Print current working directory | `pwd` |
| `ls -la` | List all files (including hidden) with permissions | `ls -la /var/log` |
| `cd <dir>` | Change directory (`cd ~` for home, `cd ..` for parent) | `cd /etc/nginx` |
| `mkdir -p` | Create directory (and parent directories if missing) | `mkdir -p app/logs` |
| `cp -r` | Copy files or directories recursively | `cp -r src/ backup/` |
| `mv` | Move or rename files/directories | `mv old.txt new.txt` |
| `rm -rf` | Force remove files/directories *(use with caution)* | `rm -rf temp_folder/` |
| `cat` / `less` | View file contents (`less` allows scrolling) | `less /var/log/messages` |
| `tail -f` | Follow live log updates in real time | `tail -f /var/log/secure` |
| `grep -i` | Search text patterns inside files (case-insensitive) | `grep -i "error" app.log` |

---

## 2. File Permissions & Ownership
Linux permissions are split into **User (u)**, **Group (g)**, and **Others (o)** using numeric values: **Read (`r`) = 4**, **Write (`w`) = 2**, **Execute (`x`) = 1**.

* **`chmod 400 my-key.pem`** — Read-only for owner only (strictly required for EC2 SSH `.pem` keys).
* **`chmod 755 script.sh`** — Owner can read/write/execute (`7`); group and others can read/execute (`5`).
* **`chmod +x script.sh`** — Add execute permission to a Bash script.
* **`chown ec2-user:ec2-user file.txt`** — Change file owner and group.

---

## 3. Users, Groups & Privilege Escalation
* `sudo <command>` — Execute a command with root (administrator) privileges.
* `sudo su -` — Switch to the root user shell.
* `useradd -m <username>` — Create a new user with a home directory.
* `passwd <username>` — Set or update a user's password.
* `usermod -aG <group> <username>` — Append a user to a secondary group (e.g., `wheel` or `docker`).

---

## 4. Package & Service Management (Amazon Linux / RHEL)
* `sudo yum update -y` *(or `dnf update -y`)* — Update all installed system packages.
* `sudo yum install httpd -y` — Install Apache web server.
* `sudo systemctl start httpd` — Start a background service immediately.
* `sudo systemctl enable httpd` — Configure a service to start automatically on boot.
* `sudo systemctl status httpd` — Check if a service is active, failed, or stopped.

---

## 5. System Monitoring & Networking Checks
* `df -h` — Check disk space usage in human-readable format (GB/MB).
* `free -m` — Check available RAM and swap memory in MB.
* `top` / `htop` — View real-time CPU, memory, and running processes.
* `ps aux | grep python` — Find active process IDs (PIDs) for a specific program.
* `kill -9 <PID>` — Force terminate an unresponsive process.
* `curl -I http://localhost` — Test HTTP response headers locally.
* `ip addr` / `ss -tulnp` — View network interfaces and active listening ports.
