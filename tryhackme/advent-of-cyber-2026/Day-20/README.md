# Day-20 Enumeration Nmap

## Overview

This practical exercise focuses on network port scanning and service enumeration using Nmap and Netcat.

In this room, I investigated the Wareville Power Grid server to identify open ports, running services, software versions, and hidden communication channels used by Techo.

I learned how to perform TCP and UDP scans, detect service versions, grab service banners, and understand port knocking to access a restricted port.

## Learning Objectives

- Understand the concept of port scanning.
- Learn how to use Nmap for TCP and UDP scanning.
- Identify open, closed, and filtered ports.
- Perform service and version detection.
- Understand banner grabbing using Netcat.
- Discover hidden services through enumeration.
- Understand port knocking and how it works.
- Identify potential security weaknesses in network services.

## Tools Used

- **Nmap:** Network scanning and service enumeration.
- **Netcat (nc):** Connecting to network services and banner grabbing.
- **cURL:** Retrieving information from web servers.
- **Web Browser:** Inspecting web pages and their source code.
- **Linux Terminal:** Executing network security commands.

## Target Information

| Information | Value |
|---|---|
| Target IP | 10.49.185.152 |
| Target | Wareville Power Grid Server |
| Main Tools | Nmap, Netcat, cURL |
| Protocols | TCP and UDP |

## Step 1: Default TCP Port Scan

First, I performed a basic Nmap scan against the target server.

**Command:**

```bash
nmap 10.49.185.152
```

By default, Nmap scans the 1000 most commonly used TCP ports.

**Result:**

```text
PORT     STATE SERVICE
22/tcp   open  ssh
80/tcp   open  http
3000/tcp open  ppp
8080/tcp open  http-proxy
```

**Explanation:**

The scan identified four open TCP ports:

- **Port 22:** SSH service, commonly used for remote access.
- **Port 80:** HTTP service, used for web communication.
- **Port 3000:** A service running on port 3000.
- **Port 8080:** An HTTP proxy or web-related service.

This scan helped identify the services that were accessible on the target.

## Step 2: Full TCP Port Scan

The default scan only checks the 1000 most common TCP ports. To discover services running on other ports, I performed a full TCP port scan.

**Command:**

```bash
nmap -p- 10.49.185.152
```

The `-p-` option instructs Nmap to scan all 65,535 TCP ports.

**Result:**

```text
PORT     STATE     SERVICE
22/tcp   open      ssh
80/tcp   open      http
1225/tcp filtered  slinkysearch
3000/tcp open      ppp
8080/tcp open      http-proxy
```

**Explanation:**

This scan revealed an additional port:

- **Port 1225:** Filtered, meaning a firewall or another network filter was preventing Nmap from determining whether the port was open.

This was important because port 1225 was the hidden control channel that required port knocking.

## Step 3: Exploring the Web Dashboard (Port 80)

Next, I explored the web service running on port 80.

**Command:**

```bash
curl http://10.49.185.152
```

This command retrieves the content of a web page directly from the server.

I also opened the following address in a browser:

```text
http://10.49.185.152
```

After inspecting the page source using the browser's **View Source** option, I discovered an important message:

```text
grid relay still broadcasting on UDP 40311, kill it later
```

**Explanation:**

This message revealed that a UDP service was running on port 40311.

It provided useful information for the next stage of enumeration.

## Step 4: Service and Version Detection (Port 8080)

Nmap can identify open ports, but it may not accurately identify the actual software or its version.

To investigate the service running on port 8080, I used the `-sV` option.

**Command:**

```bash
nmap -sV -p 8080 10.49.185.152
```

**Result:**

```text
PORT     STATE SERVICE    VERSION
8080/tcp open  http-proxy GridManager/1.6.1
```

**Explanation:**

The scan identified the service as:

```text
GridManager 1.6.1
```

This showed that the target was running GridManager version 1.6.1.

Identifying software versions is important during security assessments because outdated software may contain known vulnerabilities.

## Step 5: Banner Grabbing Using Netcat

Banner grabbing is a technique used to collect information directly from a running network service.

I used Netcat to connect to port 3000.

**Command:**

```bash
nc 10.49.185.152 3000
```

**Result:**

The service returned a banner identifying itself as:

```text
Techo-Relay v3.1
Crew-only comms daemon.
```

The greeting also contained a flag and information about credentials dumped from the communication relay.

**Explanation:**

Netcat allowed me to communicate directly with the service and read the information it provided.

This demonstrated how banner grabbing can reveal service details and potentially sensitive information.

After collecting the information, I closed the connection using:

```text
Ctrl + C
```

## Step 6: UDP Port Scanning (Port 40311)

Unlike TCP, UDP is a connectionless protocol. It does not use a three-way handshake.

Therefore, UDP scanning can be slower and sometimes produces less definitive results.

Based on the information discovered from the web dashboard, I scanned UDP port 40311.

**Command:**

```bash
sudo nmap -sUVC -p 40311 10.49.185.152
```

**Explanation of options:**

- `sudo`: Runs the command with elevated privileges.
- `-sU`: Performs a UDP scan.
- `-V`: Requests service version information.
- `-C`: Runs Nmap's default scripts.
- `-p 40311`: Scans only UDP port 40311.

**Result:**

```text
PORT      STATE SERVICE
40311/udp open  unknown

GRID RELAY BEACON
Wareville Power-Grid Relay Frequency 40311
have found the grid relay broadcast!
control channel is locked down.
```

The service response also revealed a sequence of three port numbers required to unlock the restricted control channel.

This information was important for the next step.

## Step 7: Understanding Port Knocking

Port knocking is a firewall technique in which a specific sequence of connection attempts to designated ports triggers a firewall rule.

When the correct sequence is received, the firewall temporarily allows access to a previously restricted port.

In this scenario, the UDP beacon provided the following sequence:

```text
24 → 12 → 2026
```

The sequence had to be performed in the correct order.

**Commands:**

```bash
nmap -Pn -n -p 24 10.49.185.152 && nmap -Pn -n -p 12 10.49.185.152 && nmap -Pn -n -p 2026 10.49.185.152
```

**Explanation:**

- `-Pn`: Skips host discovery.
- `-n`: Disables DNS resolution.
- `-p`: Specifies the port to scan.
- `&&`: Executes the next command only if the previous command succeeds.

These options help execute the sequence quickly and in the required order.

After performing the correct sequence, the firewall allowed access to port 1225.

## Step 8: Accessing the Hidden Control Channel (Port 1225)

After completing the port knocking sequence, I verified whether port 1225 had become accessible.

**Command:**

```bash
nmap -p 1225 10.49.185.152
```

The port was now reported as open.

Next, I connected to the service using Netcat.

**Command:**

```bash
nc 10.49.185.152 1225
```

**Result:**

```text
*** TECHO'S RELAY UNLOCKED - ACCESS OK ***

You found the way in.

Here is your proof of access:
```

The service provided the final proof-of-access flag.

This confirmed that the hidden control channel had been successfully accessed through the correct port knocking sequence.

## Important Nmap Commands

| Command | Purpose |
|---|---|
| `nmap TARGET` | Scans the 1000 most common TCP ports |
| `nmap -p- TARGET` | Scans all TCP ports |
| `nmap -sV -p PORT TARGET` | Detects service versions |
| `sudo nmap -sU -p PORT TARGET` | Scans a specific UDP port |
| `nmap -Pn -n -p PORT TARGET` | Scans a port without host discovery or DNS resolution |

## Key Differences: Open, Closed and Filtered

- **Open:** A service is listening and accepting connections on the port.
- **Closed:** The target is reachable, but no service is listening on the port.
- **Filtered:** A firewall or network filter prevents Nmap from determining the port's actual state.

## What I Learned

Through this practical exercise, I learned:

1. How to perform basic and full TCP port scans using Nmap.
2. How to identify open, closed, and filtered ports.
3. How to detect running services and their software versions.
4. How to inspect web pages and identify useful information from their source code.
5. How to perform banner grabbing using Netcat.
6. The difference between TCP and UDP scanning.
7. How port knocking works and how a specific sequence can unlock a restricted port.
8. How different enumeration techniques can be combined to understand a target's network services.

## Conclusion

This practical exercise helped me understand the importance of network reconnaissance and service enumeration.

I used Nmap to discover open ports, identify services, and detect software versions. I also used cURL and Netcat to gather additional information from the target.

Finally, I learned how port knocking works and how the correct sequence can provide access to a restricted network service.

**Key Takeaway:** Port scanning and service enumeration help security professionals understand a target's exposed services and identify potential security weaknesses.

**Note:** All scanning and testing activities in this practical exercise were performed against the authorised TryHackMe lab environment.