# TryHackMe – Linux-Fundamentals(PT1)

## Overview

This room introduces the fundamentals of the Linux Command Line Interface (CLI). It provides hands-on experience with basic Linux commands, file system navigation, searching files, and combining commands using operators and output redirection.

The main goal of this room is to understand how to interact with a Linux machine through the terminal, which is an essential skill in Cybersecurity.

## Learning Objectives

- Understand how to interact with a Linux terminal.
- Identify the current user on a Linux system.
- Display text and command output.
- Navigate directories and explore files.
- Search for files and specific text inside files.
- Combine commands using Linux operators.
- Redirect command output into files.

## Commands Practiced

| Command | Description |
|---|---|
| `whoami` | Displays the current logged-in user. |
| `echo` | Prints text to the terminal. |
| `ls` | Lists files and directories. |
| `cd` | Changes the current directory. |
| `cat` | Displays the contents of a file. |
| `pwd` | Displays the current working directory. |
| `find` | Searches for files and directories. |
| `grep` | Searches for specific text inside files. |

## Linux Operators

| Operator | Description |
|---|---|
| `&` | Runs a command in the background. |
| `&&` | Executes the second command only if the first command succeeds. |
| `>` | Redirects output to a file, overwriting existing content. |
| `>>` | Redirects output to a file without overwriting existing content (appends). |

## Practical Tasks

### 1. Identifying the Current User
Used `whoami` to identify the currently logged-in user and `echo` to display the text `TryHackMe`.

### 2. Navigating the Linux File System
Practiced using `ls`, `cd`, `cat`, and `pwd` to explore directories and read file contents.

### 3. Searching Files and Content
Used `find` to locate files and `grep` to search for specific text inside files.

Example:
```bash
grep "THM" access.log
```

This command searches for lines containing `THM` in the `access.log` file.

### 4. Combining Commands and Output Redirection

Practiced Linux operators to execute commands and manage their output.

**Overwrite a file:**
```bash
echo "TryHackMe" > thm
```

**Append content to a file:**
```bash
echo "thm" >> thm
```

**Display file contents:**
```bash
cat thm
```

## Key Takeaways

- The Linux terminal is an essential tool for system administration and cybersecurity.
- Linux commands help users navigate and manage files efficiently.
- `grep` and `find` make searching easier.
- Operators allow users to combine commands and control their execution.
- Output redirection helps save command results for future use.

## Skills Gained

- Linux Command Line Basics
- File System Navigation
- File and Text Searching
- Command Execution
- Output Redirection
- Basic Linux Administration

## Conclusion

This room provided practical experience with essential Linux commands and terminal operations. These fundamentals will help me work more efficiently with Linux systems and prepare me for further learning in Linux administration and Cybersecurity.

---

