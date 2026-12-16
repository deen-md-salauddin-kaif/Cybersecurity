# Day-15 Network Traffic Analysis

## Overview

This lab introduces network traffic analysis using Wireshark. It focuses on understanding network packets, IP addresses, communication protocols, packet captures, and HTTP traffic investigation.

The practical exercises demonstrate how to analyze PCAP files, apply display filters, follow HTTP streams, inspect HTTP headers, and identify potentially sensitive information transmitted over a network.

The final investigation uses `blackout.pcapng` to examine network communication associated with the Wareville blackout incident.

## Learning Objectives

- Understand network packets and how data travels across a network.
- Identify source and destination IP addresses.
- Understand HTTP, DNS, and TCP protocols.
- Learn the purpose of PCAP and PCAPNG files.
- Navigate the Wireshark interface.
- Apply Wireshark display filters.
- Reconstruct HTTP conversations using Follow HTTP Stream.
- Inspect HTTP User-Agent and Authorization headers.
- Understand Base64 encoding and why it is not encryption.
- Investigate suspicious network communication.

## Key Concepts

### 1. Network Packets

Packets are small units of data transmitted between network devices. Each packet contains information such as source and destination addresses, protocol information, and payload data.

### 2. IP Addresses

IP addresses identify devices or network interfaces communicating over a network.

- Source IP: The sender of a packet.
- Destination IP: The intended receiver of a packet.

### 3. Network Protocols

| Protocol | Purpose |
|---|---|
| HTTP | Web communication between clients and servers |
| DNS | Resolves domain names into IP addresses |
| TCP | Provides reliable, connection-oriented data delivery |

### 4. Packet Capture (PCAP)

A packet capture stores network packets recorded during a particular period. Security analysts use PCAP files to investigate network activity and understand suspicious communication.

### 5. Wireshark

Wireshark is a free and open-source network protocol analyzer used to capture and inspect network traffic.

Its main interface contains:

- Packet List: Displays captured packets.
- Packet Details: Shows detailed information about a selected packet.
- Packet Bytes: Displays the raw packet data.

## Practical Tasks Performed

### Task 1: Opening a Training Capture

- Opened `training.pcapng` in Wireshark.
- Explored the Packet List, Packet Details, and Packet Bytes panes.
- Examined individual packets and their protocol layers.

### Task 2: Reading Packet Information

Explored the following packet list columns:

- No.
- Time
- Source
- Destination
- Protocol
- Info

### Task 3: Applying Display Filters

Used Wireshark display filters to reduce irrelevant traffic and focus on specific protocols and requests.

```wireshark
http
```

Other useful filters:

```wireshark
dns
tcp
http.request
ip.addr == 192.168.1.10
http.request.uri == "/login"
```

### Task 4: Following HTTP Streams

Used the following process:

1. Applied the `http` display filter.
2. Selected an HTTP request.
3. Right-clicked the packet.
4. Selected Follow → HTTP Stream.
5. Examined the reconstructed HTTP request and response.

The HTTP response can contain HTML content, including the page title inside the `<title>` tag.

### Task 5: Inspecting HTTP Headers

Examined important HTTP request headers:

- User-Agent: Identifies the client application making the request.
- Authorization: Can contain authentication information.

### Task 6: Understanding Base64 Credentials

Learned how Wireshark displays decoded credentials from an HTTP Basic Authorization header.

Base64 is an encoding method, not encryption. Therefore, Base64-encoded credentials should not be considered secure by themselves.

### Task 7: Blackout Investigation

The final practical investigation uses:

```text
blackout.pcapng
```

The objective is to examine the captured network traffic and identify communication associated with the Wareville blackout incident.

Investigation workflow:

1. Open the blackout packet capture.
2. Filter HTTP traffic.
3. Identify suspicious requests.
4. Examine source and destination IP addresses.
5. Follow relevant HTTP streams.
6. Inspect User-Agent and Authorization headers.
7. Document the findings.

**Investigation Results:** To be completed after analyzing the actual `blackout.pcapng` file.

## Important Wireshark Display Filters

| Filter | Description |
|---|---|
| `http` | Displays HTTP traffic |
| `dns` | Displays DNS traffic |
| `tcp` | Displays TCP traffic |
| `http.request` | Displays HTTP requests |
| `ip.src == IP_ADDRESS` | Filters by source IP |
| `ip.dst == IP_ADDRESS` | Filters by destination IP |
| `ip.addr == IP_ADDRESS` | Filters traffic involving an IP |
| `http.request.uri == "/login"` | Filters requests targeting `/login` |

## Tools and Technologies

- Wireshark
- PCAP / PCAPNG
- HTTP
- DNS
- TCP
- Network Traffic Analysis

## Cybersecurity Relevance

Network traffic analysis is an important skill for SOC analysts and cybersecurity professionals.

Wireshark helps security analysts:

- Investigate suspicious network connections.
- Identify unusual HTTP requests.
- Examine communication between devices.
- Detect potentially exposed credentials.
- Analyze network activity during security incidents.
- Collect evidence for incident investigation.

## Key Takeaways

- Network communication is transmitted through packets.
- IP addresses help identify the source and destination of network traffic.
- Protocols define how devices communicate.
- PCAP files preserve captured network traffic for investigation.
- Wireshark display filters make packet analysis easier.
- Follow HTTP Stream helps reconstruct HTTP conversations.
- User-Agent and Authorization headers can provide useful investigation clues.
- Base64 encoding does not provide confidentiality.

## Conclusion

This lab provided practical knowledge of network traffic analysis using Wireshark. It introduced packet captures, network protocols, display filters, HTTP stream reconstruction, and HTTP header inspection.

These techniques are useful for investigating suspicious network activity, identifying potentially exposed information, and understanding how attackers communicate with target systems.

