# Day 21 – Linux Privilege Escalation

## Overview

This room focuses on Linux Privilege Escalation and explains how an attacker can move from a low-privilege user account to full administrative control of a Linux system.

In this scenario, McSkidy and Echo investigate Techo's relay server (`techo-relay`). They already have access through a normal user account named `bandit-hunter`, but they need root privileges to gain complete control of the machine.

During this practical exercise, I learned about SUID permissions, Linux user privileges, system enumeration, vulnerable sudo versions, and CVE-2025-32463 (Sudo Chroot Vulnerability).

The main objective was to identify the vulnerability, understand how it works, and use it to achieve root access in the authorised TryHackMe lab environment.

## Learning Objectives

- Understand Linux Privilege Escalation.
- Identify the difference between low-privilege users and root users.
- Understand vertical and horizontal privilege escalation.
- Learn how SUID permissions work.
- Understand how trusted Linux utilities can introduce security vulnerabilities.
- Perform Linux system enumeration.
- Identify vulnerable sudo versions.
- Understand CVE-2025-32463.
- Escalate privileges from a normal user to root.
- Learn how patching and least privilege help prevent privilege escalation.

## Tools and Technologies

- **Linux:** Target operating system.
- **SSH:** Remote login to the target machine.
- **Terminal:** Executing Linux commands.
- **Sudo:** Running commands with elevated privileges.
- **GCC:** Compiling C source code.
- **Bash:** Running shell scripts.
- **NSS:** Name Service Switch configuration.

## Task 1: Connecting to the Target Machine

The first step was to establish a remote connection to Techo's relay server using SSH.

The lab provided the following credentials:

| Information | Value |
|---|---|
| Username | bandit-hunter |
| Password | CatchMeIfYouCan |
| Target | techo-relay |
| Connection | SSH |

**SSH Command:**

```bash
ssh bandit-hunter@MACHINE_IP
```

After executing the command, I entered the provided password and successfully connected to the remote Linux machine.

**Explanation:**

SSH (Secure Shell) is a network protocol used to securely access and manage remote computers.

After connecting, the commands I executed in the terminal ran on the remote target machine rather than my local AttackBox.

At this stage, I had access to the machine as a normal user, but I did not have administrative privileges.

## Task 2: Understanding Linux Privilege Escalation

### What is Privilege Escalation?

Privilege escalation is the process of gaining higher permissions than the user originally has.

For example, an attacker may initially access a Linux system through an ordinary user account and then exploit a vulnerability or misconfiguration to gain root access.

There are two main types:

**1. Vertical Privilege Escalation**

Moving from a lower-privilege account to a higher-privilege account.

Example:

```text
Normal User → Root User
```

**2. Horizontal Privilege Escalation**

Moving from one ordinary user account to another account with the same privilege level to access resources that the original account cannot access.

### Understanding the Root User

In Linux, root is the superuser account with the highest level of permissions.

The root user has:

- User ID (UID) 0.
- Full administrative privileges.
- Permission to read and modify protected files.
- Permission to manage users, processes, and system configurations.

### Understanding SUID

SUID stands for Set User ID.

It is a special Linux file permission that allows an executable program to run with the privileges of its file owner rather than the user who started it.

Example:

```bash
ls -l /usr/bin/passwd
```

Example output:

```text
-rwsr-xr-x 1 root root 68208 /usr/bin/passwd
```

The lowercase `s` indicates that the SUID bit is enabled.

Since the file is owned by root, the program can run with the file owner's privileges.

**Lowercase s vs Uppercase S:**

- Lowercase `s`: SUID is enabled and the execute permission is also set.
- Uppercase `S`: SUID is enabled, but the execute permission is not set.

SUID is useful for legitimate system operations, but incorrectly configured or vulnerable SUID programs can create security risks.

### Important Vulnerabilities

**PwnKit – CVE-2021-4034**

PwnKit is a privilege escalation vulnerability in `pkexec`, a component of the polkit toolkit. It allowed local users to gain root privileges on vulnerable systems.

**Baron Samedit – CVE-2021-3156**

This vulnerability affected sudo and allowed local users to escalate their privileges to root.

These examples demonstrate how vulnerabilities in trusted system utilities can become serious security threats.

## Task 3: Linux System Enumeration

Before attempting privilege escalation, it is important to gather information about the target machine.

This process is called enumeration.

Instead of blindly running exploits, I first checked the current user, permissions, and installed sudo version.

### 1. Checking Current User Information

**Command:**

```bash
id
```

**Output:**

```text
uid=1001(bandit-hunter) gid=1001(bandit-hunter) groups=1001(bandit-hunter)
```

**Explanation:**

- `uid=1001`: The current user's ID.
- `gid=1001`: The primary group ID.
- `groups`: Groups to which the user belongs.

The output confirmed that I was logged in as `bandit-hunter`, an ordinary user without special administrative group membership.

### 2. Checking the Sudo Version

**Command:**

```bash
sudo --version
```

**Output:**

```text
Sudo version 1.9.15p5
```

The installed version was `1.9.15p5`.

This version falls within the vulnerable range of CVE-2025-32463, which affects sudo versions from 1.9.14 through 1.9.17.

### 3. Checking Sudo Permissions

**Command:**

```bash
sudo -l
```

**Output:**

```text
Sorry, user bandit-hunter may not run sudo on techo-relay.
```

This showed that the current user was not authorised to execute commands through the normal sudo policy.

However, the vulnerable sudo version meant that the system could still be affected by CVE-2025-32463.

## Understanding CVE-2025-32463

CVE-2025-32463 is a critical vulnerability in sudo related to its `--chroot` option.

The vulnerability occurs because sudo can resolve certain paths inside a user-controlled chroot environment before properly checking the sudoers policy.

This incorrect order of operations can allow an attacker to make sudo load a malicious configuration and shared library with elevated privileges.

### Important Terms

**Sudo:** A Linux utility used to execute commands with elevated privileges.

**Chroot:** A mechanism that changes the apparent root directory for a process.

**NSS (Name Service Switch):** A Linux mechanism that determines how the system looks up information such as users, groups, and hosts.

**Shared Library:** A reusable collection of compiled code that programs can load when needed.

**Constructor Function:** A function that executes automatically when a shared library is loaded.

### Why Was This Vulnerability Dangerous?

The vulnerability allowed a local attacker to abuse the `--chroot` option and cause attacker-controlled code to execute with root privileges.

An important point is that the user did not need an authorised sudoers entry to exploit this particular vulnerability.

## Task 4: Privilege Escalation to Root

After identifying the vulnerable sudo version, the next step was to understand how the exploit worked.

The lab provided two files:

```text
library.c
exploit.sh
```

### 1. Understanding library.c

The `library.c` file contained the source code for a malicious shared library.

Its constructor function was designed to execute automatically when the library was loaded.

The code used:

- `setreuid(0,0)` to change the real and effective user IDs to root.
- `setregid(0,0)` to change the real and effective group IDs to root.
- `/bin/bash` to launch a shell.

### 2. Understanding exploit.sh

The script prepared the environment required for the vulnerability.

Its main tasks included:

1. Creating a temporary directory.
2. Preparing a fake root filesystem.
3. Creating a modified `nsswitch.conf`.
4. Compiling the C source into a shared library.
5. Triggering the vulnerable sudo chroot behaviour.

The vulnerability allowed the malicious library to be loaded with elevated privileges.

### 3. Executing the Exploit

The lab provided the exploit script in the user's home directory.

The script was executed from the SSH session:

```bash
cd ~
./exploit.sh
```

After successful execution, the terminal prompt changed:

```text
root@techo-relay:/#
```

This indicated that the privilege escalation had succeeded.

## Verifying Root Access

A changed terminal prompt alone is not enough to confirm privilege escalation.

Therefore, I used the `id` command again.

**Command:**

```bash
id
```

**Output:**

```text
uid=0(root) gid=0(root) groups=0(root),1001(bandit-hunter)
```

Previously, the user ID was 1001.

After privilege escalation, it became 0.

Since UID 0 belongs to the root account, this confirmed that I had successfully gained root privileges.

## Accessing the Root Flag

After obtaining root access, I accessed the protected flag file.

**Command:**

```bash
cat /root/flag.txt
```

The file contained the final flag for the room.

This demonstrated why root access is so powerful: ordinary users cannot normally access files protected by root-level permissions.

## What I Learned

Through this room, I learned:

1. How SSH provides remote access to Linux machines.
2. The difference between normal users and root users.
3. How vertical and horizontal privilege escalation work.
4. How SUID permissions affect executable programs.
5. Why trusted system utilities can become security risks.
6. How to enumerate a Linux machine before attempting exploitation.
7. How to identify vulnerable sudo versions.
8. How CVE-2025-32463 affects sudo.
9. How a vulnerability can allow an ordinary user to gain root privileges.
10. Why patching and least privilege are important for Linux security.

## Prevention and Security Recommendations

Organisations can reduce the risk of Linux privilege escalation by following these security practices:

- Keep sudo and other system packages updated.
- Upgrade vulnerable sudo installations to a patched release.
- Apply the principle of least privilege.
- Review SUID-enabled executables regularly.
- Monitor suspicious privilege escalation attempts.
- Restrict unnecessary administrative permissions.
- Audit system configurations and installed software.

For CVE-2025-32463, upgrading sudo to version `1.9.17p1` or a later patched release closes this specific vulnerability.

## Conclusion

This room provided practical experience with Linux privilege escalation.

I started with a low-privilege account named `bandit-hunter`, enumerated the target machine, identified the vulnerable sudo version, and learned how CVE-2025-32463 could be abused.

Finally, I successfully obtained root access and verified it using the `id` command.

**Key Takeaway:** A normal user account does not always mean limited access. A vulnerability in a trusted system component can turn a small foothold into complete administrative control.