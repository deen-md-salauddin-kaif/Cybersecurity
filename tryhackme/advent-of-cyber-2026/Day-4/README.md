# Day 4 – Linux System Exploration

## Overview

This lab focuses on Linux System Exploration and basic Linux command-line operations. Through the Wareville Data Centre scenario, I explored an old Linux machine to understand its environment, identify running services, and investigate its files and configurations.

I practiced essential Linux commands such as `pwd`, `ls`, `whoami`, `hostname`, `uptime`, `cat`, `cd`, and `systemctl`. I also checked Linux distribution information, RAM usage, disk space, and the status of the Apache web server.

Additionally, I explored the Apache web directory and inspected a Bash script to understand how the application works.

This lab helped me improve my Linux command-line skills and understand the importance of system inventory, service monitoring, and basic system investigation in cybersecurity.

## Learning Objectives

- Navigate through the Linux file system.
- Identify the current working directory.
- List files and directories.
- Identify the current user and hostname.
- Check system uptime.
- Read file contents from the terminal.
- Identify the installed Linux distribution.
- Monitor RAM and disk usage.
- Investigate running system services.
- Explore the Apache web server directory.
- Inspect and understand a Bash script.

## Lab Environment

| Component | Details |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Day | 04 |
| Target Machine | ECTO1-WEB |
| Operating System | Ubuntu 24.04.4 LTS |
| Username | mcskidy |
| Connection Method | SSH / TryHackMe Split View |
| Main Service | Apache2 |

## Linux Commands Practiced

### 1. Navigation and File Management

**pwd – Print Working Directory**

Displays the current working directory.

```bash
pwd
```

**ls – List Directory Contents**

Lists files and directories.

```bash
ls
ls -l
ls -a
```

- `ls -l`: Displays detailed file information.
- `ls -a`: Displays hidden files as well.

**cd – Change Directory**

Moves from one directory to another.

```bash
cd /var/www/
cd ecto1
```

### 2. User and System Information

**whoami – Current User**

Displays the username of the currently logged-in user.

```bash
whoami
```

**hostname – System Name**

Displays the hostname of the Linux machine.

```bash
hostname
```

**uptime – System Uptime**

Shows how long the system has been running.

```bash
uptime -p
```

### 3. Reading Files

**cat – Display File Contents**

Displays the contents of a file directly in the terminal.

```bash
cat notes.txt
```

**less – Read Files Page by Page**

Allows users to view and scroll through longer files.

```bash
cat call-ecto1.sh | less
```

Press `q` to exit the `less` viewer.

### 4. Linux Distribution Information

**lsb_release -a**

Displays information about the installed Linux distribution.

```bash
lsb_release -a
```

System information discovered:

- Distributor: Ubuntu
- Description: Ubuntu 24.04.4 LTS
- Release: 24.04
- Codename: noble

### 5. RAM and Disk Usage

**free -h – Memory Usage**

Displays RAM and swap memory information in human-readable format.

```bash
free -h
```

**df -h – Disk Usage**

Displays disk space information in human-readable format.

```bash
df -h
```

The investigation showed that the root filesystem had approximately 88% disk usage.

### 6. System Services

**systemctl status**

Displays the overall system status and information about loaded and failed units.

```bash
systemctl status
```

**systemctl status apache2**

Checks the status of the Apache web server.

```bash
systemctl status apache2
```

The investigation showed that the Apache2 service was active and running.

### 7. Apache Web Directory Investigation

Apache's default web content directory is commonly located under `/var/www/`.

I navigated to the application directory and inspected its contents.

```bash
cd /var/www/
ls

cd ecto1
ls
```

Files discovered:

- `call-ecto1.sh`
- `index.html`
- `quotes.txt`

### 8. Bash Script Investigation

I inspected the `call-ecto1.sh` script to understand its functionality.

```bash
cat call-ecto1.sh | less
```

The script contained Bash commands and functions, including URL-decoding logic.

This investigation helped me understand how Bash scripts can automate tasks and how examining scripts can reveal application behavior and potentially sensitive information.

## Practical Tasks Performed

1. Connected to the Linux target machine.
2. Identified the current working directory using `pwd`.
3. Listed files using `ls`.
4. Identified the current user using `whoami`.
5. Checked the machine hostname using `hostname`.
6. Checked system uptime using `uptime -p`.
7. Read the `notes.txt` file using `cat`.
8. Identified the installed Ubuntu version using `lsb_release -a`.
9. Checked RAM usage using `free -h`.
10. Checked disk usage using `df -h`.
11. Investigated system status using `systemctl status`.
12. Checked the Apache2 service status.
13. Explored the `/var/www/ecto1/` directory.
14. Inspected the `call-ecto1.sh` Bash script.



## Cybersecurity Relevance

Linux system exploration is an important skill in cybersecurity because security professionals need to understand the systems they monitor and protect.

Key security lessons:

- **System Enumeration:** Identifying users, hostnames, operating systems, and system information.
- **Service Monitoring:** Checking running services to identify unexpected or unnecessary services.
- **File Investigation:** Inspecting files and scripts to understand system behavior.
- **Resource Monitoring:** Checking RAM and disk usage to identify potential resource problems.
- **Attack Surface Awareness:** Unnecessary or forgotten services can increase security risks.
- **Sensitive Information Exposure:** Hardcoded secrets or credentials in scripts can expose systems to unauthorized access.

## Conclusion

This lab improved my understanding of Linux system navigation, file inspection, system information gathering, and service monitoring. I learned how to investigate an unfamiliar Linux machine using basic command-line tools and inspect its running services and application files.

These skills are useful for Linux administration, system troubleshooting, cybersecurity operations, and security investigations.

