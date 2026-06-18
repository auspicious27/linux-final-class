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

## Session 3 Learning Goal

Session 3 ka main goal learner ko Linux server ke basic administration workflow se introduce karna hai.

Is session ko ek real DevOps story ke through samjho:

```text
Company ne ek new Linux server diya
-> Admin user aur group create karega
-> Required software install karega
-> Network/IP check karega
-> SSH se remote access configure karega
-> Files ki permissions secure karega
-> Apache install karke website run karega
-> Connectivity issue troubleshoot karega
```

### Session 3 Concept Map

| Concept | Kya Hai? | Kyu Use Hota Hai? | Kahan Use Hoga? |
|---|---|---|---|
| Linux commands | Terminal instructions | Server operate karne ke liye | Daily Linux administration |
| Users and groups | Login identities and teams | Access separate/control karne ke liye | Company servers |
| DNF/YUM | Package managers | Software install/update karne ke liye | RHEL servers |
| Network architecture | Devices ke communication ka structure | Data flow samajhne ke liye | Internet, LAN, cloud |
| SSH | Secure remote login | Door se server manage karne ke liye | Cloud VM, data center |
| Permissions | File access rules | Data secure rakhne ke liye | Scripts, configs, shared files |
| Apache | Web server | Website/web page serve karne ke liye | Web hosting |
| Troubleshooting | Problem find and fix process | Downtime reduce karne ke liye | Production support |

### Linux Administrator Ka Typical Workflow

| Step | Admin Kya Karega? | Example Command |
|---|---|---|
| 1 | Server identity check | `hostname`, `whoami` |
| 2 | Network check | `ip addr`, `ping` |
| 3 | User create | `useradd` |
| 4 | Software install | `dnf install` |
| 5 | Service start | `systemctl start` |
| 6 | Firewall allow | `firewall-cmd` |
| 7 | Remote access test | `ssh user@ip` |
| 8 | Logs/status check | `systemctl status` |

---

## Detailed Theory - Linux Commands

### Linux Command Kya Hai?

Linux command ek instruction hai jo shell ko diya jaata hai. Shell command ko read karta hai, kernel/system se required action karwata hai, aur result terminal par show karta hai.

Simple flow:

```text
User types command -> Shell interprets command -> Linux performs action -> Terminal shows output
```

### Kahan Use Hota Hai?

- Server setup
- File management
- User management
- Software installation
- Service monitoring
- Network troubleshooting
- Automation scripts

### Important Command Structure

```text
command option argument
```

Example:

```bash
ls -l /etc
```

| Part | Meaning |
|---|---|
| `ls` | Command |
| `-l` | Option, long format |
| `/etc` | Argument/path |

---

## Detailed Theory - Users and Groups

### User Kya Hai?

User Linux system ki identity hai. Har user ka unique UID, home directory, default shell aur permissions hoti hain.

### Group Kya Hai?

Group multiple users ka collection hai. Group ke through ek hi permission multiple users ko di ja sakti hai.

Real-world example:

Company mein 5 developers ko same project folder access chahiye. Har user ko individually permission dene ke bajay `developers` group bana kar folder group permission assign kar sakte hain.

### Kahan Use Hota Hai?

- Employee login accounts
- Developer teams
- Shared application folders
- Database administration
- Limited server access

### Technical Files

| File | Purpose |
|---|---|
| `/etc/passwd` | User account information |
| `/etc/group` | Group information |
| `/etc/shadow` | Password hash and aging information |
| `/home/username` | User home directory |

---

## Detailed Theory - DNF and YUM

### Package Manager Kya Hai?

Package manager software install karne ka controlled system hai. Yeh package ke saath required dependencies bhi install karta hai.

Manual software installation difficult ho sakti hai because required libraries missing ho sakti hain. DNF automatically repository se correct package aur dependencies download karta hai.

### DNF Kaise Work Karta Hai?

```text
dnf command -> Repository metadata check -> Package download -> Dependency resolution -> Installation
```

### Kahan Use Hota Hai?

- Apache install
- Git install
- htop install
- Security updates
- Package remove/update

`yum` older/common command hai. Modern RHEL mein `dnf` backend/preferred command hai.

---

## Detailed Theory - Network Architecture

### Network Kya Hai?

Network connected devices ka group hai jo data exchange karte hain. Internet duniya bhar ke multiple networks ka combination hai.

### Data Kaise Travel Karta Hai?

```text
Application creates data
-> Operating system packets banata hai
-> Switch local network mein forward karta hai
-> Router destination network choose karta hai
-> Internet service provider data carry karta hai
-> Destination server response bhejta hai
```

### Main Components

| Component | Work |
|---|---|
| Client | Request send karta hai |
| Server | Request process karke response deta hai |
| Switch | Same local network devices connect karta hai |
| Router | Different networks connect karta hai |
| DNS | Domain name ko IP mein convert karta hai |
| Firewall | Network traffic allow/block karta hai |
| Port | Specific service identify karta hai |

### Kahan Use Hota Hai?

- Website access
- SSH remote login
- Cloud servers
- File transfer
- Application APIs
- Database connections

---

## Detailed Theory - Public and Private IP

### Private IP

Private IP local network ke andar use hota hai. Is address ko direct public internet se normally access nahi kar sakte.

Example:

```text
192.168.1.20
```

### Public IP

Public IP internet par organization/router/server ko identify karta hai.

Example:

```text
203.0.113.10
```

### NAT Ka Role

Home/office router NAT use karke multiple private IP devices ko ek public IP ke through internet access deta hai.

```text
Private devices -> Router/NAT -> Public IP -> Internet
```

### Kahan Use Hota Hai?

| IP Type | Use |
|---|---|
| Private IP | Internal VM, office LAN, database subnet |
| Public IP | Public web server, SSH access, internet gateway |

---

## Detailed Theory - SSH

### SSH Kya Hai?

SSH secure network protocol hai jo encrypted remote terminal connection provide karta hai. Admin physically server ke paas jaaye bina server manage kar sakta hai.

### SSH Kaise Work Karta Hai?

```text
SSH client connects to server port 22
-> Server identity verify hoti hai
-> User authentication hoti hai
-> Encrypted session establish hota hai
-> Remote commands securely run hote hain
```

### SSH Ke Main Parts

| Part | Meaning |
|---|---|
| SSH client | Jahan se connection start hota hai |
| SSH server (`sshd`) | Remote server par service |
| Port 22 | Default SSH port |
| Authentication | Password ya key verification |
| Encryption | Network data secure karta hai |

### Kahan Use Hota Hai?

- AWS EC2 access
- Azure/GCP Linux VM access
- Data center server administration
- GitHub SSH authentication
- Secure file transfer

### Password vs Key Authentication

| Password | SSH Key |
|---|---|
| User password type karta hai | Cryptographic key use hoti hai |
| Brute-force risk zyada | More secure |
| Easy setup | Initial setup required |
| Automation ke liye weak | Automation ke liye suitable |

---

## Detailed Theory - File Permissions

### Permissions Kyu Chahiye?

Linux multi-user system hai. Har user ko har file access nahi milna chahiye. Permissions data ko unauthorized read, change aur execution se protect karti hain.

### Permission Structure

```text
-rwxr-xr--
```

Breakdown:

| Part | Meaning |
|---|---|
| First character | File type |
| `rwx` | Owner permissions |
| `r-x` | Group permissions |
| `r--` | Others permissions |

### File vs Directory Permissions

| Permission | File par Meaning | Directory par Meaning |
|---|---|---|
| `r` | Content read | Directory list |
| `w` | Content modify | Files create/delete |
| `x` | Execute file | Directory enter/access |

### Kahan Use Hota Hai?

- Shell scripts executable banana
- SSH private keys protect karna
- Web server files readable banana
- Shared folders control karna
- Configuration files secure karna

---

## Detailed Theory - Apache Web Server

### Web Server Kya Hai?

Web server HTTP request receive karta hai aur browser/client ko web content return karta hai.

Apache ka RHEL package/service name `httpd` hai.

### Request Flow

```text
Browser requests server IP
-> Request port 80 par aati hai
-> Apache request receive karta hai
-> /var/www/html se file read karta hai
-> Browser ko HTML response deta hai
```

### Kahan Use Hota Hai?

- Static website hosting
- Internal company portal
- Application reverse proxy
- Development/testing server
- Web-based documentation

### Required Components

| Component | Role |
|---|---|
| `httpd` package | Apache software |
| `httpd` service | Running web server process |
| `/var/www/html` | Default website directory |
| Port 80 | HTTP traffic |
| Firewall rule | Remote access allow karta hai |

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

## Session 5 Learning Goal

Session 5 ka goal learner ko network communication, secure SSH keys, Windows-to-Linux file transfer aur Linux processes ko monitor/control karna sikhana hai.

Real DevOps workflow:

```text
Engineer network/IP verify karta hai
-> Required port check karta hai
-> SSH key generate karta hai
-> Remote server login karta hai
-> Files transfer karta hai
-> Running processes monitor karta hai
-> Problem process control karta hai
```

### Session 5 Concept Map

| Concept | Kya Hai? | Kahan Use Hota Hai? |
|---|---|---|
| IP address | Device ka network address | Server/client identification |
| Port | Application/service number | SSH, HTTP, database |
| Protocol | Communication rules | TCP, UDP, SSH, HTTP |
| SSH keys | Secure authentication pair | Remote login, Git |
| Git Bash | Windows Linux-like terminal | SSH and shell commands |
| SCP | Secure file copy | Windows-Linux transfer |
| Process | Running program | Applications and services |
| `top`/`htop` | Live monitoring tools | CPU/memory troubleshooting |
| Background job | Terminal ko block kiye bina process | Long-running tasks |

---

## Detailed Theory - IP Addresses, Ports and Protocols

### IP Address Kya Hai?

IP address network par device/interface ki logical identity hai. Data send karne ke liye source aur destination IP required hote hain.

### Port Kya Hai?

Ek server par multiple services run ho sakti hain. Port number decide karta hai incoming data kis application/service ko jaana chahiye.

Example:

```text
Server IP: 192.168.1.50
SSH: 192.168.1.50:22
Web: 192.168.1.50:80
```

### Protocol Kya Hai?

Protocol communication rules ka set hai.

| Protocol | Use |
|---|---|
| TCP | Reliable connection |
| UDP | Fast connectionless communication |
| SSH | Secure remote terminal |
| HTTP/HTTPS | Web communication |
| DNS | Name resolution |

### Data Communication Flow

```text
Application data
-> Source IP and port
-> Network packets
-> Router path selection
-> Destination IP and port
-> Destination application
```

### Kahan Use Hota Hai?

- Firewall rules
- Application troubleshooting
- Load balancer configuration
- Database connections
- SSH connectivity
- Website access

---

## Detailed Theory - SSH Key Authentication

### Key Pair Kya Hai?

SSH key pair mein do keys hoti hain:

| Key | Location | Rule |
|---|---|---|
| Private key | Client/local machine | Secret rakho, share mat karo |
| Public key | Remote server | Server par copy kar sakte hain |

### Authentication Kaise Work Hoti Hai?

```text
Client connection request bhejta hai
-> Server authorized public key check karta hai
-> Client private key se proof deta hai
-> Keys mathematically verify hoti hain
-> Login allow hota hai
```

Private key network par send nahi hoti. Isi wajah se key authentication secure hoti hai.

### Important Files

| File | Meaning |
|---|---|
| `~/.ssh/id_ed25519` | Private key |
| `~/.ssh/id_ed25519.pub` | Public key |
| `~/.ssh/authorized_keys` | Server par allowed public keys |
| `~/.ssh/known_hosts` | Connected servers ke host keys |

### Kahan Use Hota Hai?

- Cloud VM login
- Automated deployment
- GitHub/GitLab access
- Ansible server management
- Secure scripts

---

## Detailed Theory - Git Bash

Git Bash Windows par Bash-like terminal provide karta hai. Isse Windows user `ssh`, `scp`, `ls`, `pwd`, `cat`, `ssh-keygen` jaise commands use kar sakta hai.

### Kahan Use Hota Hai?

- Windows se Linux VM access
- SSH key generation
- Git operations
- SCP file transfer
- Linux command practice

Important:

Git Bash Linux operating system nahi hai. Yeh Windows par shell environment/tool hai.

---

## Detailed Theory - File Transfer

### SCP Kya Hai?

SCP ka full form Secure Copy Protocol hai. Yeh SSH connection ke through encrypted file transfer karta hai.

### Transfer Directions

```text
Local -> Remote
Remote -> Local
```

### Kahan Use Hota Hai?

- Configuration file server par copy
- Logs local machine par download
- Website files upload
- Backup transfer
- Script deployment

SCP syntax:

```text
scp source destination
```

Remote path format:

```text
user@server-ip:/remote/path
```

---

## Detailed Theory - Linux Processes

### Process Kya Hai?

Process running program ka instance hai. Jab command/application run hoti hai, Linux usko process ID (PID), memory aur CPU resources assign karta hai.

### Main Process Information

| Field | Meaning |
|---|---|
| PID | Unique process ID |
| PPID | Parent process ID |
| USER | Process owner |
| CPU | CPU usage |
| MEM | Memory usage |
| COMMAND | Running command |

### Foreground Process

Foreground process current terminal use karta hai. Process complete hone tak prompt return nahi hota.

Example:

```bash
sleep 100
```

### Background Process

Background process terminal ko free rakhta hai.

Example:

```bash
sleep 100 &
```

### Process Monitoring Kahan Use Hota Hai?

- High CPU issue identify
- Memory leak check
- Stuck application find
- Service process verify
- Long-running jobs monitor

### `ps`, `top`, `htop`, `jobs` Difference

| Tool | Use |
|---|---|
| `ps` | Process snapshot |
| `top` | Live process view |
| `htop` | Interactive graphical terminal view |
| `jobs` | Current shell ke background jobs |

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

## Session 6 Learning Goal

Session 6 ka main goal repetitive Linux tasks automate karna aur users ko controlled administrative access dena hai.

Real administration story:

```text
Admin ko daily report generate karni hai
-> Shell script banata hai
-> Script permission set karta hai
-> Cron schedule configure karta hai
-> Output log verify karta hai
-> New user create karta hai
-> User ko sirf required sudo command allow karta hai
-> Unauthorized commands restrict karta hai
```

### Session 6 Concept Map

| Concept | Kya Hai? | Kahan Use Hota Hai? |
|---|---|---|
| Shell script | Commands ki executable file | Automation |
| Cron | Time-based scheduler | Backup, cleanup, reports |
| Crontab | User cron configuration | Custom schedules |
| RBAC | Role-based permissions | Enterprise access control |
| Sudo | Limited elevated access | Admin commands |
| Sudoers | Sudo rules configuration | Command restrictions |
| `which` | Command ka full path | Sudo rules |
| Permissions | Script/file access | Secure automation |

---

## Detailed Theory - Linux Automation

### Automation Kya Hai?

Automation ka matlab repetitive task ko manual run karne ke bajay system se automatically execute karwana.

Manual process:

```text
Admin login -> Command run -> Output save -> Daily repeat
```

Automated process:

```text
Script ready -> Schedule configure -> Linux automatically run karta hai
```

### Kahan Use Hota Hai?

- Daily backup
- Log cleanup
- Disk usage report
- Database dump
- Health check
- Temporary files deletion
- Email/report generation

Automation ke two important parts:

| Part | Role |
|---|---|
| Shell script | Kya task perform hoga |
| Cron schedule | Task kab perform hoga |

---

## Detailed Theory - Shell Scripts

### Shell Script Kya Hai?

Shell script text file hoti hai jisme Linux commands sequence mein likhe hote hain. Script run hone par commands top-to-bottom execute hote hain.

### Shebang Kya Hai?

```bash
#!/bin/bash
```

Shebang system ko batata hai script kis interpreter se run hogi.

### Script Execution Flow

```text
Script file
-> Execute permission check
-> Bash interpreter start
-> Commands line-by-line execute
-> Output/error generate
```

### Kahan Use Hota Hai?

- Server setup scripts
- Deployment
- Backup
- Monitoring
- Cron automation
- User creation

---

## Detailed Theory - Cron and Crontab

### Cron Kya Hai?

Cron Linux ka time-based job scheduler hai. Cron daemon background mein schedules check karta hai aur correct time par commands run karta hai.

### Crontab Kya Hai?

Crontab user-specific schedule file hai. Har user apne cron jobs configure kar sakta hai.

### Cron Working Flow

```text
User adds crontab entry
-> Cron daemon schedule read karta hai
-> Time match hota hai
-> Command/script run hoti hai
-> Output configured file/email mein ja sakta hai
```

### Five Time Fields

```text
minute hour day-of-month month day-of-week command
```

| Field | Valid Range |
|---|---|
| Minute | 0-59 |
| Hour | 0-23 |
| Day of month | 1-31 |
| Month | 1-12 |
| Day of week | 0-7 |

### Symbols

| Symbol | Meaning |
|---|---|
| `*` | Every value |
| `,` | Multiple values |
| `-` | Range |
| `/` | Step interval |

Examples:

| Schedule | Meaning |
|---|---|
| `* * * * *` | Every minute |
| `*/5 * * * *` | Every 5 minutes |
| `0 2 * * *` | Daily 2 AM |
| `0 9 * * 1-5` | Weekdays 9 AM |

### Kahan Use Hota Hai?

- Regular backup
- Log rotation
- Scheduled reports
- Application maintenance
- Cleanup jobs

---

## Detailed Theory - User Access Control

### Access Control Kya Hai?

Access control decide karta hai kaunsa user kaunsa resource ya command use kar sakta hai.

Security principle:

```text
User ko sirf utni permission do jitni uske work ke liye required hai.
```

Isse Principle of Least Privilege bolte hain.

### Access Control Levels

| Level | Example |
|---|---|
| File permission | Read/write/execute |
| Group membership | Shared team access |
| Sudo rule | Specific admin command |
| Service access | Restart only one service |
| Network firewall | Specific port access |

---

## Detailed Theory - RBAC

### RBAC Kya Hai?

RBAC ka full form Role-Based Access Control hai. Permission direct individual user ko dene ke bajay role/group ko assign hoti hai.

Example:

```text
User Aman -> Developer role -> Application logs access
User Sara -> Admin role -> Service restart access
User Ravi -> Auditor role -> Read-only report access
```

### Benefits

- Permission management easy
- Consistent access
- Security improve
- Employee role change easy
- Audit simple

### Kahan Use Hota Hai?

- Enterprise Linux servers
- Kubernetes
- Cloud IAM
- Databases
- DevOps teams

---

## Detailed Theory - Sudo

### Sudo Kya Hai?

`sudo` normal user ko controlled elevated privileges ke saath command run karne deta hai.

User ko full root password dene ki zaroorat nahi hoti. Sudoers rule decide karta hai user kya run kar sakta hai.

### Sudo Flow

```text
User sudo command run karta hai
-> Sudoers policy check hoti hai
-> Authentication hoti hai
-> Allowed command elevated privilege se run hoti hai
-> Action log ho sakta hai
```

### Kahan Use Hota Hai?

- Package install
- Service restart
- Configuration edit
- User management
- Firewall management

---

## Detailed Theory - Sudoers Configuration

### Sudoers File

Main configuration:

```text
/etc/sudoers
```

Additional rules:

```text
/etc/sudoers.d/
```

### `visudo` Kyu Use Karte Hain?

`visudo` syntax validate karta hai. Wrong sudoers syntax system admin access break kar sakti hai.

### Rule Structure

```text
user host=(run-as-user) command
```

Example:

```text
dev1 ALL=(root) /usr/bin/systemctl restart httpd
```

Meaning:

| Part | Meaning |
|---|---|
| `dev1` | Rule kis user ke liye |
| `ALL` | Any host |
| `(root)` | Command root ke form mein run |
| Command path | Sirf allowed command |

### Command Full Path Kyu Chahiye?

Sudoers exact executable identify karta hai. `which` command full path find karne ke liye use hota hai.

```bash
which date
```

Output:

```text
/usr/bin/date
```

---

## Detailed Theory - Troubleshooting Cron Jobs

Cron job run na ho toh check:

| Check | Command/Reason |
|---|---|
| Cron entry | `crontab -l` |
| Script executable | `ls -l script.sh` |
| Full paths | Cron limited environment use karta hai |
| Script manually run | `/path/script.sh` |
| Cron service | `systemctl status crond` |
| Logs | `journalctl -u crond` |

Important:

Cron environment interactive terminal se different hota hai. Scripts mein full command paths aur full file paths use karna reliable hota hai.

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
