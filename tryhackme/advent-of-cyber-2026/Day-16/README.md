# Day-16 Log Analysis

## Overview

This lab explores Secure Shell (SSH), its authentication mechanisms, and how attackers attempt to gain unauthorized access through brute-force attacks.

It explains the differences between password-based authentication and SSH key-based authentication, demonstrates how automated tools such as Hydra can test passwords in an authorized lab environment, and introduces Linux authentication logs.

The practical focus is on understanding how repeated SSH login attempts occur, identifying successful and failed authentication events, and investigating suspicious login activity using Linux command-line tools.

## Learning Objectives

- Understand SSH and its purpose in remote system administration.
- Learn how SSH authentication works.
- Differentiate between password authentication and SSH key authentication.
- Understand how SSH brute-force attacks work.
- Learn the basic syntax and options of Hydra.
- Identify weak password security practices.
- Understand Linux SSH authentication logs.
- Recognize suspicious login patterns.
- Use `grep` to search authentication logs.
- Investigate failed and successful SSH login attempts.

## 1. Understanding SSH

SSH (Secure Shell) is a network protocol that provides secure remote access to another computer.

System administrators commonly use SSH to:

- Manage remote Linux servers.
- Execute commands remotely.
- Transfer files securely.
- Troubleshoot systems.
- Perform server maintenance.

The basic SSH connection command is:

```bash
ssh username@server_ip
```

For example:

```bash
ssh admin@192.168.1.100
```

The SSH server requests authentication before granting access.

### SSH Authentication Process

1. The client connects to the SSH server.
2. The user provides a username.
3. The user provides authentication credentials.
4. The server verifies the credentials.
5. If authentication succeeds, a remote shell session is established.

## 2. SSH Authentication Methods

SSH supports multiple authentication methods. Two commonly used methods are:

### Password Authentication

The user provides a username and password to authenticate with the SSH server.

Example:

```bash
ssh username@server_ip
```

**Advantages:**
- Easy to configure.
- Simple to use.
- Does not require generating SSH key pairs.

**Disadvantages:**
- Weak passwords can be guessed.
- Reused passwords create additional security risks.
- Accounts may be targeted by brute-force attacks.

### SSH Key Authentication

SSH key authentication uses a cryptographic key pair:

- **Private Key:** Kept secret on the user's machine.
- **Public Key:** Configured on the remote server.

Example:

```bash
ssh -i id_rsa.pem username@server_ip
```

The `-i` option specifies the private key file used by the SSH client.

SSH key authentication provides strong cryptographic protection when keys are properly generated, protected, and managed.

## 3. Understanding SSH Brute-Force Attacks

A brute-force attack is a technique in which an attacker repeatedly tries different passwords or credentials until a valid combination is discovered.

### How SSH Brute-Force Attacks Work

1. Identify a server running SSH.
2. Identify a possible username.
3. Obtain a list of possible passwords.
4. Attempt multiple logins.
5. Gain access if valid credentials are discovered.

### Manual SSH Login Attempt

A manual login attempt can be made using:

```bash
ssh admin@10.10.10.10
```

An unsuccessful authentication attempt may display:

```text
Permission denied, please try again.
```

Manually testing many passwords is time-consuming, which is why automated tools are used in authorized security testing.

## 4. Automating SSH Password Testing with Hydra

Hydra is a password-testing tool that supports multiple network services, including SSH, FTP, and HTTP.

It is used by security professionals during authorized penetration testing to evaluate password security.

Example syntax from the lab:

```bash
hydra -l username -P passwords.txt ssh://server_ip
```

### Understanding the Options

| Option | Description |
|---|---|
| `-l` | Specifies a single username |
| `-P` | Specifies a password list file |
| `ssh://` | Identifies the SSH service |
| `server_ip` | Specifies the target server address |

### Understanding the Lab Output

A successful authentication result may contain information such as:

```text
[ssh] host: TARGET_IP
login: it-backup
password: [REDACTED]
```

The important point is that the tool identified credentials accepted by the SSH server.

This demonstrates how weak passwords can put remote accounts at risk.

*All password-testing activities should be performed only against systems for which explicit authorization has been granted.*

## 5. Why SSH Brute-Force Attacks Succeed

Several factors can make SSH accounts vulnerable:

- **Weak Passwords:** Common or predictable passwords are easier to guess.
- **Password Reuse:** Credentials leaked from another service may also work on SSH.
- **Username Discovery:** Knowing valid usernames can make password testing more focused.
- **Automation:** Automated tools can perform repeated authentication attempts.

## 6. Understanding Linux Authentication Logs

Linux systems record authentication-related events, including successful and failed login attempts.

On many Debian and Ubuntu-based systems, SSH authentication events are stored in:

```bash
/var/log/auth.log
```

The SSH daemon is commonly identified as `sshd` in these records.

Example log entries:

```text
Failed password for it-backup from 10.10.130.54 port 59811 ssh2
Failed password for it-backup from 10.10.130.54 port 59809 ssh2
Failed password for invalid user it-admin from 10.10.130.54 port 59854 ssh2
Accepted password for it-backup from 10.10.130.54 port 59811 ssh2
```

### Important Log Entries

| Log Entry | Meaning |
|---|---|
| `Failed password` | Authentication failed because the password was incorrect. |
| `invalid user` | The attempted username does not exist on the system. |
| `Accepted password` | Password authentication succeeded. |

These records help investigators understand authentication activity on a Linux server.

## 7. Identifying Brute-Force Behaviour

A single failed login attempt does not necessarily indicate an attack.

However, repeated authentication failures within a short period can indicate suspicious activity.

Common warning signs include:

- Multiple failed attempts from the same source IP.
- Repeated attempts against one username.
- Attempts against multiple usernames.
- A successful login following numerous failed attempts.

Example:

```text
Failed password for admin from 10.10.10.50 port 42100 ssh2
Failed password for admin from 10.10.10.50 port 42101 ssh2
Failed password for admin from 10.10.10.50 port 42102 ssh2
Failed password for backup from 10.10.10.50 port 42103 ssh2
Accepted password for backup from 10.10.10.50 port 42104 ssh2
```

This sequence is suspicious because multiple failed attempts are followed by a successful login from the same source IP.

However, analysts should correlate these events with other evidence before confirming an attack.

## 8. Filtering Authentication Logs with grep

The `grep` command searches text files for lines matching a specified pattern.

### Display Failed Login Attempts

```bash
grep "Failed password" /var/log/auth.log
```

This command displays authentication records containing `Failed password`.

### Display Successful Password Logins

```bash
grep "Accepted password" /var/log/auth.log
```

This command displays successful password authentication records.

### Why Log Filtering Matters

Authentication logs may contain thousands of records. Using `grep` allows analysts to focus on relevant events instead of manually reading the entire file.

**Note:** Authentication log locations and formats may vary across Linux distributions. Some systems use the systemd journal, which can also be inspected using `journalctl`.

## Important Commands

| Command | Purpose |
|---|---|
| `ssh username@server_ip` | Connect to a remote SSH server |
| `ssh -i id_rsa.pem username@server_ip` | Connect using a specified private key |
| `hydra -l username -P passwords.txt ssh://server_ip` | Perform authorized SSH password testing |
| `cat /var/log/auth.log` | Display authentication logs |
| `grep "Failed password" /var/log/auth.log` | Search for failed password attempts |
| `grep "Accepted password" /var/log/auth.log` | Search for successful password logins |

## Defensive Security Recommendations

To reduce the risk of SSH brute-force attacks:

- Use strong and unique passwords.
- Prefer SSH key-based authentication where appropriate.
- Protect private keys with secure file permissions and passphrases.
- Disable password authentication when key-only access is practical and properly tested.
- Disable direct root login over SSH where possible.
- Restrict SSH access using firewalls or VPNs.
- Apply rate-limiting or tools such as Fail2ban.
- Monitor authentication logs regularly.
- Investigate repeated failed login attempts.
- Use multi-factor authentication where supported.

## Cybersecurity Relevance

Understanding SSH authentication and brute-force attacks is important for SOC analysts, Linux administrators, and penetration testers.

This knowledge helps security professionals:

- Identify suspicious remote login activity.
- Detect repeated password-guessing attempts.
- Investigate compromised accounts.
- Analyze authentication logs.
- Understand attacker access techniques.
- Recommend stronger SSH security configurations.

## Key Takeaways

- SSH provides secure remote access to computers.
- SSH supports password-based and public-key authentication.
- Weak passwords can expose SSH accounts to brute-force attacks.
- Hydra is used for automated password security testing.
- Linux authentication logs record successful and failed login events.
- Repeated failures followed by a successful login can indicate suspicious activity.
- The `grep` command helps analysts investigate authentication logs efficiently.

## Conclusion

This lab introduced SSH authentication, password-based and key-based login methods, and the fundamentals of SSH brute-force attacks.

It also demonstrated the importance of Linux authentication logs in identifying suspicious login patterns. Learning to recognize repeated failed attempts and investigate successful authentication events is an essential skill for Linux security monitoring and SOC operations.

