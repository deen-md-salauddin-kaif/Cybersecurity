# Day 8 – Directory Enumeration with Gobuster

## Overview

In this lab, I explored website directory enumeration and learned how attackers can discover hidden directories and exposed files on a web server.

Using Gobuster, I scanned the Wareville Gazette website with a wordlist to discover an admin panel and an exposed configuration file.

The exposed `config.env` file contained CMS login credentials, which demonstrated how improperly secured configuration files can lead to unauthorized access.

## Learning Objectives

- Understand directory brute-forcing.
- Learn the difference between dictionary attacks and pure brute-force attacks.
- Understand how Gobuster performs directory enumeration.
- Learn how wordlists are used during enumeration.
- Identify hidden directories and exposed files.
- Understand common HTTP response status codes.
- Learn how exposed `.env` files can reveal sensitive information.
- Understand the security risks of poorly protected admin panels.

## Key Concepts

### 1. Directory Enumeration

Directory enumeration is the process of discovering directories and files hosted on a web server.

Some web pages may not be linked from the homepage but can still be accessed directly if their paths are known.

Examples:

```text
/admin
/login
/backup
/config
```

Security professionals use directory enumeration to identify exposed resources and potential security weaknesses.

### 2. Directory Brute-Forcing

Directory brute-forcing uses automated tools to test many possible directory and file names against a web server.

Instead of manually guessing URLs, a tool checks names from a wordlist.

### 3. Dictionary Attack vs Pure Brute-Force

**Dictionary Attack:**

A dictionary attack tests likely names from a predefined wordlist.

Examples:

```text
admin
login
backup
config
```

It is generally faster because it prioritises common or realistic guesses.

**Pure Brute-Force:**

Pure brute-force systematically tests every possible combination within a defined search space.

For example, a four-digit numeric combination can range from `0000` to `9999`.

| Dictionary Attack | Pure Brute-Force |
|---|---|
| Uses a predefined wordlist | Tests combinations systematically |
| Tests likely values first | Tests all possible values |
| Often faster | Can take much longer |
| May miss names not in the wordlist | Exhaustive within the defined search space |

### 4. Gobuster

Gobuster is a command-line tool used for enumeration.

It supports different modes, including:

- Directory and file enumeration.
- DNS subdomain enumeration.
- Virtual host enumeration.

In this lab, I used Gobuster's `dir` mode to discover hidden website directories and files.

### 5. Wordlist

A wordlist is a text file containing possible directory or file names, usually one entry per line.

Example:

```text
admin
login
backup
config
staff
```

Gobuster uses these entries to test possible paths on the target website.

## Practical Tasks and Commands

### Task 1: Directory Enumeration

**Command:**

```bash
gobuster dir -u http://10.48.184.140 -w /usr/share/wordlists/dirb/common.txt
```

**Command breakdown:**

| Option | Explanation |
|---|---|
| `gobuster` | Starts the Gobuster tool |
| `dir` | Selects directory enumeration mode |
| `-u` | Specifies the target URL |
| `-w` | Specifies the wordlist |
| `common.txt` | Contains common directory and file name guesses |

**Important findings:**

```text
/admin          (Status: 301)
/index.html     (Status: 200)
/server-status  (Status: 403)
```

The `/admin` path returned a `301` redirect, indicating that the server redirected the request to another URL.

The admin page was accessible at:

```text
http://10.48.184.140/admin/
```

### Task 2: Understanding HTTP Status Codes

During enumeration, Gobuster displayed different HTTP status codes.

| Status Code | Meaning |
|---|---|
| 200 | OK – Request succeeded |
| 301 | Moved Permanently – Resource redirected |
| 403 | Forbidden – Server refused access |
| 404 | Not Found – Resource does not exist at the requested path |

These status codes help identify how a web server responds to different requests.

### Task 3: File Enumeration Using Gobuster

After discovering the admin panel, I performed another scan to search for exposed configuration files.

**Command:**

```bash
gobuster dir -u http://10.48.184.140 -w /usr/share/wordlists/dirb/common.txt -x env
```

**New option:**

| Option | Explanation |
|---|---|
| `-x env` | Adds the `.env` extension to the wordlist entries during enumeration |

For example, Gobuster also checks names such as:

```text
admin.env
login.env
backup.env
config.env
```

**Important finding:**

```text
/config.env (Status: 200)
```

The `config.env` file was discovered during the second scan.

### Task 4: Understanding Environment Files

An `.env` file commonly stores environment variables and application configuration values.

Example:

```text
CMS_USERNAME=admin
CMS_PASSWORD=example_password
```

These files may contain sensitive information, including:

- Database credentials.
- API keys.
- Application passwords.
- Secret tokens.
- Other configuration values.

If an `.env` file is publicly accessible, sensitive information may be exposed to unauthorized users.

### Task 5: Accessing the Admin Panel

After discovering the exposed `config.env` file, I examined its contents in the browser.

The file revealed the CMS login credentials.

I then used the credentials from the lab environment to access the Gazette admin panel.

This demonstrated how an exposed configuration file can lead to unauthorized administrative access.

**Note:** Actual lab credentials are not included in this documentation.

## Attack Chain Summary

The lab demonstrated the following attack sequence:

1. Scan the website using Gobuster.
2. Discover the hidden `/admin` directory.
3. Perform another scan using the `-x env` option.
4. Discover the exposed `config.env` file.
5. Identify the exposed CMS credentials.
6. Use the credentials to access the admin panel.

## Tools and Technologies

- TryHackMe AttackBox
- Gobuster
- Linux Terminal
- DIRB Common Wordlist
- Web Browser
- HTTP
- Web Directory Enumeration


## Cybersecurity Relevance

Directory enumeration is an important technique in web application security testing.

Attackers may use automated tools to discover hidden directories, administrative pages, backup files, and exposed configuration files.

An improperly protected `.env` file can reveal sensitive credentials and potentially allow attackers to gain access to an application's administrative interface.

Security professionals can reduce these risks by:

- Restricting access to administrative pages.
- Keeping configuration files outside publicly accessible web directories.
- Preventing sensitive files from being served by the web server.
- Using strong authentication and access controls.
- Monitoring unusual directory scanning activity.
- Removing unnecessary files and backups from production environments.

**Important:** Hiding an admin URL is not a security measure. Sensitive pages must be protected by proper authentication and authorization.

## Key Takeaways

- Directory enumeration helps discover hidden website resources.
- Gobuster automates directory and file discovery.
- Wordlists contain possible directory and file names.
- Dictionary attacks test likely names from a list.
- Pure brute-force systematically tests possible combinations.
- The `-x` option allows Gobuster to test additional file extensions.
- HTTP status codes help interpret server responses.
- Publicly exposed `.env` files can reveal sensitive credentials.
- Admin panels require proper authentication and access control.

## Conclusion

This lab helped me understand how directory enumeration works and how Gobuster can identify hidden directories and exposed files on a web server.

I discovered the Gazette admin panel and an exposed `config.env` file through automated enumeration. The exercise demonstrated how poor file management and inadequate access controls can expose sensitive credentials and create security risks.

