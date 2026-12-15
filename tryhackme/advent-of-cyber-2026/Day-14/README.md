# Day-14 Malware Awareness

## Overview

This lab focuses on understanding malware, different types of malicious software, and how information stealers compromise user data.

Using a safe practice environment, I explored how an information stealer can collect saved browser credentials and why relying only on browser password storage can create security risks.

I also learned how password managers, Multi-Factor Authentication (MFA), and safe downloading habits can help protect personal information from credential theft.

## Learning Objectives

- Understand what malware is and how it affects computer systems.
- Identify common types of malware.
- Understand how information stealers operate.
- Learn how malware can spread through fake downloads and malicious attachments.
- Understand the risks of saving passwords in web browsers.
- Learn the difference between browser password storage and password manager vaults.
- Understand encryption and master passwords.
- Learn how MFA improves account security.
- Practice identifying password theft behavior in a safe environment.

## Key Concepts

### 1. What Is Malware?

Malware stands for Malicious Software. It refers to software designed to damage systems, steal information, disrupt operations, or gain unauthorized access.

Malware can operate silently without the user's knowledge.

### 2. Common Types of Malware

| Malware Type | Description |
|---|---|
| Virus | Attaches itself to files or programs and spreads when they are executed. |
| Worm | Spreads automatically across systems or networks. |
| Trojan | Disguises itself as legitimate software. |
| Ransomware | Encrypts or locks files and demands payment. |
| Spyware / Info Stealer | Secretly collects sensitive information. |
| Adware | Displays unwanted advertisements and may track user activity. |

### 3. Information Stealer

An information stealer is a type of malware designed to collect sensitive information from an infected system.

It may target:

- Saved browser passwords
- Usernames
- Browser cookies
- Authentication tokens
- Other personal information

Information stealers commonly spread through cracked software, fake installers, malicious advertisements, and email attachments.

### 4. Browser Password Security

Web browsers can save usernames and passwords to make login processes more convenient.

Although browsers generally encrypt stored passwords, malware running with the user's permissions may be able to access the necessary decryption mechanisms.

This can expose saved credentials to information stealers.

### 5. Password Manager

A password manager stores credentials inside an encrypted vault protected by a master password.

Benefits include:

- Securely storing passwords.
- Generating strong and unique passwords.
- Reducing password reuse.
- Protecting stored credentials with a separate vault.

A password manager is not completely immune to malware, especially if the vault is already unlocked or the master password is captured.

### 6. Multi-Factor Authentication (MFA)

MFA adds another verification step during authentication.

Examples include:

- Authenticator application codes.
- Phone approval.
- Physical security keys.

Even if an attacker obtains a password, MFA provides an additional security layer. However, session theft can sometimes bypass MFA.

## Practical Tasks Performed

### Task 1: Exploring Malware

Studied the definition of malware and explored common malware categories, including viruses, worms, Trojans, ransomware, spyware, information stealers, and adware.

### Task 2: Understanding Information Stealer Attacks

Learned how information stealers can reach a system through:

- Cracked software.
- Fake software downloads.
- Malicious advertisements.
- Email attachments and links.

Explored how stolen credentials may be used to compromise online accounts.

### Task 3: Investigating Browser Password Storage

Learned how browsers store saved login credentials and why malware running under a user's account may be able to access and decrypt stored passwords.

### Task 4: Running the Safe Password Stealer Simulation

Navigated to the recovered tool directory:

```bash
cd ~/recovered-tool
```

Listed the available files:

```bash
ls
```

Identified the practice scripts:

- `peek-passwords.sh`
- `peek-passwords.py`

Executed the safe simulation:

```bash
./peek-passwords.sh
```

Observed how the simulated tool retrieved fictional browser credentials and displayed usernames and passwords in plain text.

### Task 5: Testing Password Manager Protection

Executed:

```bash
./peek-passwords.sh --target vault
```

Observed that the simulated tool could not retrieve credentials from the locked password manager vault because it required a master password.

This demonstrated the additional protection provided by a separately locked password manager vault.

## Security Best Practices

1. Use a reputable password manager instead of relying on browser-saved passwords alone.
2. Enable MFA on important online accounts.
3. Download software only from official websites or trusted app stores.
4. Avoid cracked software and suspicious installers.
5. Be cautious with unexpected email attachments and links.
6. Keep operating systems, browsers, and security software updated.
7. Review account activity and revoke suspicious sessions when necessary.

## Tools and Technologies

- Linux Terminal
- Bash
- Python
- Password Security Concepts
- Malware Analysis Concepts
- Password Manager
- Multi-Factor Authentication (MFA)

## Key Takeaways

- Malware is software designed to perform harmful activities.
- Information stealers can silently collect sensitive information.
- Browser-saved passwords can be exposed if malware obtains sufficient access.
- Password managers provide an additional layer of protection through encrypted vaults.
- MFA makes account compromise more difficult.
- Safe downloading habits help reduce malware infection risks.

## Conclusion

This lab provided practical knowledge of malware and information stealer behavior. I learned how browser credentials can become a target, explored a safe password-stealing simulation, and compared browser password storage with a locked password manager vault. It also highlighted the importance of MFA, secure downloading practices, and protecting sensitive information.

