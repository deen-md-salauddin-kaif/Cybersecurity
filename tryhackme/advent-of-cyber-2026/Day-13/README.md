# Day 13 SOC Fundamentals Network Monitoring and SIEM Investigation

## Overview

This lab focuses on network monitoring, log analysis, Security Information and Event Management (SIEM), and basic SOC alert investigation.

Using the Wareville Watch environment, I learned how different devices generate logs, how a SIEM collects and analyzes those logs, and how detection rules identify suspicious activities.

The lab also demonstrated the importance of investigating alerts using timelines, approved destinations, maintenance schedules, and available evidence before making security decisions.

## Learning Objectives

- Understand basic network monitoring concepts.
- Identify source, destination, and connection actions.
- Understand the difference between events, logs, alerts, and incidents.
- Learn about host sources and network sources.
- Understand how a SIEM collects and analyzes logs.
- Investigate alerts using timelines and contextual information.
- Identify suspicious network connections.
- Understand the importance of evidence-based decisions and incident escalation.
- Prepare a SOC analyst hand-off note.

## Key Concepts

### 1. Network Monitoring

Network monitoring involves observing network connections and activities to identify normal and suspicious behavior.

Important fields in a network record:

- **Time:** When the activity occurred.
- **Source:** Where the connection originated.
- **Destination:** Where the connection was going.
- **Action:** Whether the connection was allowed or blocked.

### 2. Events and Logs

- **Event:** A single activity that happens on a device or network, such as a login or connection.
- **Log:** A stored record of one or more events.

Logs help security analysts understand what happened on systems and networks.

### 3. Host Sources and Network Sources

**Host Sources:**
- Laptops
- Workstations
- Servers

These devices generate logs about their internal activities, such as user logins and file access.

**Network Sources:**
- Firewalls
- DNS Servers
- Proxies

These sources generate logs about network traffic, connections, and domain lookups.

### 4. Security Information and Event Management (SIEM)

A SIEM is a centralized security platform that collects and analyzes logs from different devices and systems.

Its main processes include:

1. Log Collection / Ingestion
2. Log Normalization
3. Event Correlation
4. Detection Rules
5. Alert Generation

SIEM helps SOC analysts monitor security activities from a central location.

### 5. Event vs Alert vs Incident

- **Event:** Something happened.
- **Alert:** A detection rule identifies activity that requires attention.
- **Incident:** A confirmed security problem that requires investigation and response.

An alert is not automatically a confirmed incident. It must be investigated using evidence.

## Practical Tasks Performed

### Task 1: Understanding Network Records

Reviewed network activity records and identified:
- Source devices
- Destination systems
- Connection timestamps
- Allowed and blocked actions

### Task 2: Understanding Log Sources

Explored how host devices and network devices generate different types of security logs and why both are important for SOC monitoring.

### Task 3: Understanding SIEM Operations

Learned how logs are collected from multiple sources, normalized, correlated, and analyzed using detection rules to generate alerts.

### Task 4: Investigating an Expected Activity Alert

Investigated the alert:

`Generator controller accessed`

Compared its timestamp with the maintenance schedule and identified that the access matched the planned daily generator status check at 08:05.

The alert was classified as **Expected Activity** and closed with an explanation.

### Task 5: Investigating the Grid Controller Alert

Investigated the following alert:

- **Asset:** `GRID-TRAIN-01`
- **Alert:** Grid controller heartbeat lost
- **Raised:** 08:15

Reviewed the activity timeline:

| Time | Activity | Analysis |
|---|---|---|
| 08:11 | Connection to `updates.wareville.local` | Approved destination |
| 08:12 | Test account sign-in | Contextual information |
| 08:13 | Three connections to `10.10.24.19` | Unapproved destination |
| 08:14 | Heartbeat stopped | Suspicious change |

Compared the destinations with the controller's approved destination list and identified `10.10.24.19` as an unapproved destination.

The repeated connections followed by the loss of the controller's heartbeat created a strong lead requiring further investigation.

### Task 6: Alert Escalation and Hand-off

Selected **Escalate for Investigation** instead of closing the alert or declaring a confirmed attack.

Prepared a hand-off containing:

- **Affected Asset:** `GRID-TRAIN-01`
- **Observation:** The controller contacted an unapproved destination three times before its heartbeat stopped.
- **Next Action:** Escalate the case for further investigation.

The hand-off avoided unsupported assumptions about the attacker's identity, the cause of the activity, or the wider blackout.

## Important SOC Investigation Lessons

- Always investigate an alert before deciding whether it is malicious.
- Compare network destinations with approved destination lists.
- Use maintenance schedules to distinguish expected activity from suspicious activity.
- Analyze events chronologically to understand the sequence of activities.
- Do not confuse suspicious activity with a confirmed security incident.
- Record observations separately from conclusions.
- Escalate cases when evidence indicates a potential security problem but is not sufficient to confirm an attack.

## Tools and Technologies

- Wareville Watch (Lab Environment)
- SIEM Concepts
- Network Monitoring
- Security Logs
- Firewall Concepts
- SOC Investigation Techniques

## Conclusion

This lab provided practical knowledge of network monitoring, SIEM operations, and SOC alert investigation. I learned how to identify suspicious network activities, analyze event timelines, distinguish expected activity from potential threats, and escalate alerts based on available evidence. It also highlighted the importance of accurate documentation and proper hand-offs in security operations.

