# Linux Sessions 3, 5 and 6 - Complete Hinglish Notes

Language style: Simple English with Hinglish explanation.

Format used:

1. Topic explanation
2. Terminal example
3. Expected output
4. Command/output explanation

Target system: RHEL 10 / Linux server practice.

---

# Index

| Session | Main Topics |
|---|---|
| Session 3 | SSH, file permissions, Apache web server setup |
| Session 5 | Networking, SSH keys, file transfer, process management |
| Session 6 | Cron jobs, automation, sudo access control, RBAC |

---

# Session 3 - Linux SSH, File Permissions and Web Server Setup

## Topics Covered

- Linux command review
- User and group management
- YUM and DNF package management
- Internet and network architecture
- Routers and switches
- Public and private IP addresses
- SSH basics
- Remote Linux access
- SSH server configuration
- `/etc/ssh/sshd_config`
- Password authentication
- Permit root login
- SSH client connection
- Password-based authentication
- Key-based authentication
- File permissions
- `ls -l`
- `chmod`
- Letter and octal permission notation
- Apache web server installation
- Service configuration and startup
- Linux service management
- Troubleshooting connectivity issues

---

## 1. Linux Command Review

### Topic Explanation

Linux commands server ko control karne ke liye use hote hain. DevOps ya system administration mein terminal commands daily use hote hain.

Common commands:

| Command | Use |
|---|---|
| `pwd` | Current directory show karta hai |
| `ls` | Files/folders list karta hai |
| `cd` | Directory change karta hai |
| `mkdir` | New folder create karta hai |
| `touch` | Empty file create karta hai |
| `cat` | File content show karta hai |
| `rm` | File remove karta hai |

### Terminal Example

```bash
pwd
mkdir practice
cd practice
touch file1.txt
ls
```

### Expected Output

```text
/home/student
file1.txt
```

### Explanation

| Command | Explanation |
|---|---|
| `pwd` | Current path show karta hai |
| `mkdir practice` | `practice` naam ka folder create karta hai |
| `cd practice` | Practice folder ke andar jaata hai |
| `touch file1.txt` | Empty file create karta hai |
| `ls` | Current folder ka content show karta hai |

---

## 2. User and Group Management

### Topic Explanation

Linux multi-user system hai. Har user ka separate account hota hai. Groups users ko organize karne ke liye use hote hain.

Real-world example:

Company mein developers, testers, admins alag-alag groups mein ho sakte hain. Permissions group ke basis par assign kar sakte hain.

### Terminal Example

```bash
sudo useradd devuser
sudo passwd devuser
sudo groupadd devops
sudo usermod -aG devops devuser
id devuser
```

### Expected Output

```text
uid=1001(devuser) gid=1001(devuser) groups=1001(devuser),1002(devops)
```

### Explanation

| Command | Explanation |
|---|---|
| `sudo useradd devuser` | New user create karta hai |
| `sudo passwd devuser` | User ka password set karta hai |
| `sudo groupadd devops` | New group create karta hai |
| `sudo usermod -aG devops devuser` | User ko devops group mein add karta hai |
| `id devuser` | User ID aur group membership show karta hai |

Important:

`-aG` ka matlab append to group. Agar `-a` miss ho jaye toh existing groups overwrite ho sakte hain.

---

## 3. YUM and DNF Package Management

### Topic Explanation

RHEL-based systems mein packages install/update/remove karne ke liye `dnf` ya `yum` use hota hai. RHEL 10 mein `dnf` preferred hai.

Package manager ka kaam:

- Software install karna
- Software update karna
- Dependencies handle karna
- Packages remove karna

### Terminal Example

```bash
sudo dnf update -y
sudo dnf install httpd -y
dnf info httpd
```

### Expected Output

```text
Installed:
  httpd
Name         : httpd
Summary      : Apache HTTP Server
```

### Explanation

| Command | Explanation |
|---|---|
| `sudo dnf update -y` | System packages update karta hai |
| `sudo dnf install httpd -y` | Apache web server install karta hai |
| `dnf info httpd` | Package details show karta hai |
| `-y` | Automatically yes answer deta hai |

---

## 4. Internet and Network Architecture

### Topic Explanation

Internet multiple networks ka network hai. Data ek device se doosre device tak routers, switches, IP addresses aur protocols ke through travel karta hai.

Basic flow:

```text
Your PC -> Switch -> Router -> Internet -> Server
```

### Terminal Example

```bash
ip addr
ip route
ping -c 4 google.com
```

### Expected Output

```text
inet 192.168.1.20/24
default via 192.168.1.1
4 packets transmitted, 4 received
```

### Explanation

| Command | Explanation |
|---|---|
| `ip addr` | System ke IP addresses show karta hai |
| `ip route` | Routing table show karta hai |
| `ping -c 4 google.com` | Internet connectivity test karta hai |

---

## 5. Routers and Switches

### Topic Explanation

Switch same local network ke devices ko connect karta hai. Router different networks ko connect karta hai aur internet access provide karta hai.

| Device | Work |
|---|---|
| Switch | Same LAN devices connect karta hai |
| Router | Different networks/internet connect karta hai |

### Terminal Example

```bash
ip route
```

### Expected Output

```text
default via 192.168.1.1 dev eth0
```

### Explanation

`default via 192.168.1.1` ka matlab system ka default router/gateway `192.168.1.1` hai.

---

## 6. Public and Private IP Addresses

### Topic Explanation

Private IP local network ke andar use hota hai. Public IP internet par visible hota hai.

Private IP ranges:

| Range | Example |
|---|---|
| `10.0.0.0/8` | `10.0.0.5` |
| `172.16.0.0/12` | `172.16.1.10` |
| `192.168.0.0/16` | `192.168.1.20` |

### Terminal Example

```bash
hostname -I
curl ifconfig.me
```

### Expected Output

```text
192.168.1.20
203.0.113.10
```

### Explanation

| Command | Explanation |
|---|---|
| `hostname -I` | Private/local IP show karta hai |
| `curl ifconfig.me` | Public IP show karta hai |

---

## 7. SSH Basics and Remote Linux Access

### Topic Explanation

SSH ka full form Secure Shell hai. SSH remote Linux server ko securely access karne ke liye use hota hai.

SSH default port: `22`

### Terminal Example

```bash
ssh student@192.168.1.50
```

### Expected Output

```text
student@192.168.1.50's password:
[student@server ~]$
```

### Explanation

| Part | Meaning |
|---|---|
| `ssh` | SSH client command |
| `student` | Remote Linux username |
| `192.168.1.50` | Remote server IP |
| Password prompt | Password-based authentication |

---

## 8. SSH Server Configuration

### Topic Explanation

SSH server configuration file:

```text
/etc/ssh/sshd_config
```

Is file mein SSH behavior define hota hai, jaise password login allow hai ya nahi, root login allow hai ya nahi.

### Terminal Example

```bash
sudo vi /etc/ssh/sshd_config
sudo systemctl restart sshd
sudo systemctl status sshd
```

Common settings:

```text
PasswordAuthentication yes
PermitRootLogin no
```

### Explanation

| Setting | Explanation |
|---|---|
| `PasswordAuthentication yes` | Password se login allow karta hai |
| `PermitRootLogin no` | Direct root login block karta hai |
| `systemctl restart sshd` | SSH service restart karta hai |
| `systemctl status sshd` | SSH service running hai ya nahi check karta hai |

Important:

Production server mein `PermitRootLogin no` safer hota hai.

---

## 9. Password-Based and Key-Based Authentication

### Topic Explanation

Password-based authentication mein username/password use hota hai. Key-based authentication mein public/private key pair use hota hai.

| Type | Security |
|---|---|
| Password | Easy but less secure |
| SSH key | More secure |

### Terminal Example

```bash
ssh-keygen
ssh-copy-id student@192.168.1.50
ssh student@192.168.1.50
```

### Explanation

| Command | Explanation |
|---|---|
| `ssh-keygen` | Public/private key pair generate karta hai |
| `ssh-copy-id` | Public key remote server par copy karta hai |
| `ssh user@ip` | Key authentication se login karta hai |

---

## 10. File Permissions in Linux

### Topic Explanation

Linux file permissions decide karte hain kaun file read, write, execute kar sakta hai.

Permission types:

| Symbol | Meaning |
|---|---|
| `r` | Read |
| `w` | Write |
| `x` | Execute |

User categories:

| Category | Meaning |
|---|---|
| User | File owner |
| Group | File group |
| Others | Everyone else |

### Terminal Example

```bash
ls -l file1.txt
chmod 755 script.sh
chmod u+x script.sh
```

### Expected Output

```text
-rw-r--r-- 1 student student 0 Jun 17 file1.txt
-rwxr-xr-x 1 student student 0 Jun 17 script.sh
```

### Explanation

| Command | Explanation |
|---|---|
| `ls -l` | Long listing with permissions |
| `chmod 755 script.sh` | Owner full, group read/execute, others read/execute |
| `chmod u+x script.sh` | Owner ko execute permission add karta hai |

Octal meaning:

| Number | Permission |
|---|---|
| `4` | Read |
| `2` | Write |
| `1` | Execute |
| `7` | 4+2+1 = rwx |
| `5` | 4+1 = r-x |

---

## 11. Apache Web Server Installation

### Topic Explanation

Apache web server static web pages serve karne ke liye use hota hai. RHEL mein package name `httpd` hota hai.

### Terminal Example

```bash
sudo dnf install httpd -y
sudo systemctl enable httpd
sudo systemctl start httpd
sudo systemctl status httpd
echo "Hello from Apache" | sudo tee /var/www/html/index.html
curl http://localhost
```

### Expected Output

```text
Hello from Apache
```

### Explanation

| Command | Explanation |
|---|---|
| `dnf install httpd` | Apache install karta hai |
| `systemctl enable httpd` | Boot time par service auto-start |
| `systemctl start httpd` | Service start karta hai |
| `systemctl status httpd` | Service status check karta hai |
| `/var/www/html/index.html` | Default Apache web root |
| `curl http://localhost` | Local web server response test karta hai |

---

## 12. Service Management and Troubleshooting

### Topic Explanation

Linux services ko manage karne ke liye `systemctl` use hota hai.

### Terminal Example

```bash
sudo systemctl status httpd
sudo systemctl restart httpd
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --reload
ss -tulnp | grep :80
```

### Explanation

| Command | Explanation |
|---|---|
| `systemctl status httpd` | Apache running hai ya nahi check |
| `systemctl restart httpd` | Service restart |
| `firewall-cmd --add-service=http` | Firewall mein HTTP allow |
| `ss -tulnp` | Listening ports show karta hai |
| `grep :80` | Port 80 filter karta hai |

---

# Session 5 - Linux Networking, SSH and Process Management

## Topics Covered

- Networking fundamentals
- IP addresses
- Ports and protocols
- Internet data communication
- SSH command usage
- SSH key-based authentication
- Password vs key authentication
- Public and private keys
- Git Bash usage
- SSH key generation
- Remote Linux access
- File transfer between Windows and Linux
- Process management
- `ps`, `jobs`, `top`, `htop`
- Background and foreground processes

---

## 1. Networking Fundamentals

### Topic Explanation

Networking ka matlab devices ka ek dusre se communicate karna. IP address device ka network address hota hai. Port application/service ka door hota hai.

### Terminal Example

```bash
ip addr
ping -c 4 8.8.8.8
traceroute google.com
```

### Explanation

| Command | Explanation |
|---|---|
| `ip addr` | IP address show |
| `ping` | Connectivity test |
| `traceroute` | Data route show karta hai |

---

## 2. Ports and Protocols

### Topic Explanation

Protocol communication rule hota hai. Port service ka number hota hai.

| Service | Protocol | Port |
|---|---|---|
| SSH | TCP | 22 |
| HTTP | TCP | 80 |
| HTTPS | TCP | 443 |
| DNS | UDP/TCP | 53 |

### Terminal Example

```bash
ss -tulnp
ss -tulnp | grep :22
```

### Explanation

| Command | Explanation |
|---|---|
| `ss -tulnp` | Listening network ports show |
| `grep :22` | SSH port filter |

---

## 3. SSH Command Usage

### Topic Explanation

SSH command remote server login ke liye use hota hai.

### Terminal Example

```bash
ssh student@server-ip
ssh -p 22 student@server-ip
```

### Explanation

| Command | Explanation |
|---|---|
| `ssh student@server-ip` | Remote login |
| `-p 22` | SSH port specify karta hai |

---

## 4. SSH Key Generation and Authentication

### Topic Explanation

SSH key-based authentication password se zyada secure hoti hai. Isme private key local machine par hoti hai aur public key server par.

### Terminal Example

```bash
ssh-keygen -t ed25519
ls ~/.ssh
cat ~/.ssh/id_ed25519.pub
ssh-copy-id student@server-ip
```

### Explanation

| Command | Explanation |
|---|---|
| `ssh-keygen -t ed25519` | Secure SSH key pair create |
| `ls ~/.ssh` | SSH keys list |
| `cat id_ed25519.pub` | Public key show |
| `ssh-copy-id` | Public key remote server par add |

---

## 5. Git Bash Usage

### Topic Explanation

Windows users Git Bash se Linux-like commands aur SSH use kar sakte hain.

### Terminal Example

```bash
pwd
ls
ssh-keygen
ssh user@server-ip
```

### Explanation

Git Bash Windows par Linux commands ka practice environment provide karta hai.

---

## 6. File Transfer Between Windows and Linux

### Topic Explanation

Linux server aur local machine ke beech files transfer karne ke liye `scp` use kar sakte hain.

### Terminal Example

```bash
scp file.txt student@192.168.1.50:/home/student/
scp student@192.168.1.50:/home/student/report.txt .
```

### Explanation

| Command | Explanation |
|---|---|
| First `scp` | Local file remote server par copy |
| Second `scp` | Remote file local machine par copy |
| `.` | Current local folder |

---

## 7. Process Management

### Topic Explanation

Process running program ko bolte hain. Linux mein process monitor/control karna admin ka important kaam hai.

### Terminal Example

```bash
ps aux
top
jobs
sleep 100 &
jobs
fg %1
```

### Explanation

| Command | Explanation |
|---|---|
| `ps aux` | All processes list |
| `top` | Live process monitor |
| `jobs` | Current shell jobs show |
| `sleep 100 &` | Background process start |
| `fg %1` | Background job foreground mein laata hai |

---

## 8. htop Monitoring Tool

### Topic Explanation

`htop` top ka advanced interactive version hai.

### Terminal Example

```bash
sudo dnf install htop -y
htop
```

### Explanation

| Command | Explanation |
|---|---|
| `dnf install htop` | htop install |
| `htop` | Interactive process monitor open |

---

# Session 6 - Linux Cron Jobs and User Access Control

## Topics Covered

- Linux commands recap
- Ping command
- PS command
- Public and private key concepts
- Cron job scheduling
- Crontab command
- Shell script creation
- chmod permissions
- Linux file permissions
- Automating tasks
- Hourly and daily cron jobs
- Custom time scheduling
- Crontab syntax
- Editing cron jobs with `crontab -e`
- User access control
- RBAC
- Sudo permissions
- Sudoers file configuration
- Limited administrative access
- Restricting Linux commands
- User management commands
- Date command restrictions
- `which` command usage

---

## 1. Ping and PS Command Recap

### Topic Explanation

`ping` network connectivity test karta hai. `ps` running processes show karta hai.

### Terminal Example

```bash
ping -c 4 google.com
ps aux | head
```

### Explanation

| Command | Explanation |
|---|---|
| `ping -c 4 google.com` | 4 packets send karke connectivity test |
| `ps aux` | Running processes show |
| `head` | First few lines show |

---

## 2. Public and Private Key Concepts

### Topic Explanation

Private key local machine par secret rakhi jaati hai. Public key server par copy hoti hai. Login ke time dono key match hoti hain.

### Terminal Example

```bash
ls ~/.ssh
cat ~/.ssh/id_ed25519.pub
```

### Explanation

| File | Explanation |
|---|---|
| `id_ed25519` | Private key, share nahi karni |
| `id_ed25519.pub` | Public key, server par add kar sakte hain |

---

## 3. Cron Job Scheduling

### Topic Explanation

Cron Linux automation scheduler hai. Isse commands/scripts specific time par automatically run kar sakte hain.

Crontab syntax:

```text
* * * * * command
| | | | |
| | | | day of week
| | | month
| | day of month
| hour
minute
```

### Terminal Example

```bash
crontab -e
crontab -l
```

Example cron:

```text
*/5 * * * * date >> /home/student/time.log
```

### Explanation

| Part | Explanation |
|---|---|
| `crontab -e` | Cron jobs edit |
| `crontab -l` | Current cron jobs list |
| `*/5 * * * *` | Har 5 minute |
| `date >> time.log` | Date output log file mein append |

---

## 4. Shell Script Creation

### Topic Explanation

Shell script commands ka file hota hai. Repeated commands ko script mein save karke automate kar sakte hain.

### Terminal Example

```bash
vi backup.sh
chmod +x backup.sh
./backup.sh
```

Example script:

```bash
#!/bin/bash
date >> /home/student/backup.log
echo "Backup task completed" >> /home/student/backup.log
```

### Explanation

| Line/Command | Explanation |
|---|---|
| `#!/bin/bash` | Script bash shell se run hogi |
| `date >> backup.log` | Current date file mein append |
| `echo ... >> backup.log` | Message log mein append |
| `chmod +x backup.sh` | Script executable banata hai |
| `./backup.sh` | Script run karta hai |

---

## 5. Hourly, Daily and Custom Cron Jobs

### Topic Explanation

Cron jobs ko hourly, daily ya custom schedule par run kar sakte hain.

### Examples

```text
0 * * * * /home/student/hourly.sh
0 2 * * * /home/student/daily.sh
30 9 * * 1 /home/student/monday.sh
```

### Explanation

| Cron | Meaning |
|---|---|
| `0 * * * *` | Har hour ke start par |
| `0 2 * * *` | Roz 2 AM par |
| `30 9 * * 1` | Monday 9:30 AM |

---

## 6. User Access Control and RBAC

### Topic Explanation

RBAC ka full form Role-Based Access Control hai. Isme user ko role ke basis par permissions milti hain.

Example:

| Role | Access |
|---|---|
| Developer | App logs read |
| Admin | Services restart |
| Auditor | Reports read-only |

### Terminal Example

```bash
sudo useradd dev1
sudo groupadd developers
sudo usermod -aG developers dev1
id dev1
```

### Explanation

User ko group ke through role assign kiya ja sakta hai.

---

## 7. Sudo Permissions and Sudoers File

### Topic Explanation

`sudo` normal user ko limited admin command run karne deta hai. Sudo rules `/etc/sudoers` ya `/etc/sudoers.d/` files mein define hote hain.

Best practice: `visudo` use karo, direct file edit nahi.

### Terminal Example

```bash
sudo visudo
```

Example sudo rule:

```text
dev1 ALL=(ALL) /usr/bin/systemctl restart httpd
```

### Explanation

| Part | Meaning |
|---|---|
| `dev1` | User |
| `ALL=(ALL)` | Any host/as any user context |
| `/usr/bin/systemctl restart httpd` | Allowed command only |

---

## 8. Restricting Linux Commands

### Topic Explanation

Kabhi-kabhi user ko sirf limited commands allow karni hoti hain. Example: user date command run kar sake but service restart nahi.

Command path identify karne ke liye `which` use hota hai.

### Terminal Example

```bash
which date
which systemctl
```

### Expected Output

```text
/usr/bin/date
/usr/bin/systemctl
```

Sudo rule example:

```text
dev1 ALL=(ALL) /usr/bin/date
```

### Explanation

| Command | Explanation |
|---|---|
| `which date` | Date command ka full path |
| `which systemctl` | Systemctl command ka full path |
| Sudo rule | User ko sirf specific command allow |

---

## 9. Practical Cron Automation Example

### Topic Explanation

Ab ek practical automation banate hain jo har minute system date log karega.

### Terminal Example

Create script:

```bash
vi /home/student/date_logger.sh
```

Script content:

```bash
#!/bin/bash
date >> /home/student/date.log
```

Permission:

```bash
chmod +x /home/student/date_logger.sh
```

Cron:

```bash
crontab -e
```

Add line:

```text
* * * * * /home/student/date_logger.sh
```

Check:

```bash
cat /home/student/date.log
```

### Explanation

| Step | Explanation |
|---|---|
| Script create | Automation commands file mein save |
| `chmod +x` | Script executable |
| Cron line | Har minute script run |
| `cat date.log` | Output verify |

---

# Final Revision

| Topic | Key Point |
|---|---|
| SSH | Remote Linux access ke liye secure protocol |
| SSH keys | Password se safer login method |
| Permissions | File access control |
| Apache | Web server setup |
| Networking | IP, ports, protocols communication base |
| Process management | Running programs monitor/control |
| Cron | Task scheduling and automation |
| Sudo/RBAC | Limited admin access and role-based control |

Happy Learning.
