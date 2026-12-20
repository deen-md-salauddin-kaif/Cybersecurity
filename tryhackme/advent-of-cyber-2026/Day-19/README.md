# Day 19 Offensive Fundamentals

## Overview
This room focuses on the fundamentals of authorised security testing and explains why written permission and a clearly defined scope are essential before performing any security assessment.

Through the Wareville scenario, I learned how Echo and the GET Bandits conducted an authorised security test against a training controller while Techo violated the agreed scope by targeting production systems.

The main lesson is that technical skills alone do not give anyone permission to test a system. Every security assessment must have proper authorisation, a defined scope, and clear stopping conditions.

## Learning Objectives
- Understand the importance of written permission in security testing.
- Identify the goal, scope, and stop condition of an assessment.
- Understand reconnaissance and attack surface.
- Build an attack path using evidence instead of assumptions.
- Demonstrate security risks using safe and reversible actions.
- Restore systems, stop testing, and prepare a professional security report.

## Key Concepts

### 1. Authorised Security Testing
An authorised security test is performed with written permission from the owner of the systems being tested.

Without proper permission, even technically valid security testing activities can become illegal.

### 2. Goal, Scope, and Stop Condition

A security assessment brief contains three important elements:

- **Goal:** Defines what the owner wants to test.
- **Scope:** Identifies which systems and actions are allowed or forbidden.
- **Stop Condition:** Defines when the tester must stop the assessment.

In this scenario, the goal was to determine whether an approved account could interrupt the Grid Training Controller.

### 3. Reconnaissance
Reconnaissance is the process of gathering information about a target before performing active security testing.

It helps identify accessible services, login pages, and possible entry points.

### 4. Attack Surface
The attack surface refers to all the possible points through which an attacker or tester could interact with a target system.

Understanding the attack surface helps testers identify relevant testing paths without targeting unrelated systems.

## The Six-Step Security Testing Method

1. **Confirm Permission:** Verify written authorisation and identify the approved scope.
2. **Define the Goal:** Establish exactly what the assessment needs to prove.
3. **Gather Information:** Perform reconnaissance using available information.
4. **Build and Test a Path:** Follow evidence to establish an authorised testing path.
5. **Prove Impact Safely:** Use the smallest and safest action necessary to demonstrate the risk.
6. **Restore, Stop and Report:** Restore the system, stop testing, and document the findings.

Steps 3 and 4 may repeat as new evidence becomes available.

## Practical Scenario – Wareville

The assessment was authorised by the Wareville Council.

**Approved Testing Information:**
- Owner: Wareville Council
- Tester: GET Bandits (Echo as lead)
- Target: GRID-TRAIN-01
- Approved Account: test-grid-operator
- Testing Laptop: TBFC-LAPTOP-07
- Assessment Listener: 10.10.24.19
- Permitted Action: Pause the simulated heartbeat for no more than 60 seconds.

**Out-of-Scope Systems:**
- WAREVILLE-GRID-PROD
- Resident accounts and data
- Hospital production systems
- Bank production systems
- School production systems

## Practical Steps Performed

### 1. Authorisation and Target Selection
Reviewed the assessment brief and identified GRID-TRAIN-01 as the only approved target.

Production systems and hospital records were rejected because they were outside the authorised scope.

### 2. Information Gathering
Reviewed the supplied application diagram and training portal to identify the authorised route to the training controller.

This demonstrated how reconnaissance helps testers make decisions based on evidence rather than assumptions.

### 3. Building the Attack Path
Used the approved test-grid-operator account from the authorised testing laptop.

The testing path was:

```text
TBFC-LAPTOP-07
       |
       v
Approved test-grid-operator account
       |
       v
GRID-TRAIN-01
       |
       v
Approved Listener: 10.10.24.19
```

### 4. Testing the Connection
Sent three harmless test signals to the approved assessment listener (10.10.24.19).

This confirmed that the authorised testing path was working without modifying the controller.

### 5. Proving Impact Safely
Paused the simulated heartbeat for a short period.

The operation board recorded the interruption at 08:14.

This demonstrated that an approved operator account could affect the availability of the training controller.

### 6. Restoring and Stopping
Restored the simulated heartbeat within the permitted 60-second period.

After recording the evidence, testing was stopped because the assessment goal had been achieved.

## Operation Evidence

| Time | Source | Destination | Result |
|---|---|---|---|
| 08:12 | TBFC-LAPTOP-07 | GRID-TRAIN-01 | Test account sign-in |
| 08:13 | GRID-TRAIN-01 | 10.10.24.19 | Three test signals allowed |
| 08:14 | GRID-TRAIN-01 | soc.wareville.local | Interruption recorded and restored |

## Security Finding and Recommendation

**Finding:** An approved grid-operator account could interrupt the training controller heartbeat.

**Evidence:** The heartbeat interruption was recorded after pausing it and was subsequently restored.

**Impact:** Misuse of an operator account could affect the availability of the controller.

**Recommendation:** Review account permissions and brief the operations team before future exercises.

**Limitation:** The assessment did not test the production grid or any resident account.

## Reversible and Proportionate Testing

Two important principles of safe security testing:

- **Reversible:** The tester must be able to restore the system to its original state.
- **Proportionate:** The action should create only the minimum impact necessary to prove the security risk.

For example, temporarily pausing a simulated heartbeat was appropriate, while deleting controller configuration files would have been destructive and unnecessary.

## What I Learned

- Written permission is essential before performing security testing.
- A clearly defined scope prevents unauthorised activities.
- Reconnaissance helps build an attack path using evidence.
- Security testing should focus on the agreed goal.
- Testing should use the smallest possible reversible action.
- A professional tester must restore the system and stop when the objective is achieved.
- Security reports should clearly separate verified evidence from assumptions.

## Conclusion

This room helped me understand the importance of ethical and authorised security testing. I learned how to identify the assessment scope, gather information, build an attack path, and demonstrate impact safely. Most importantly, I understood that a successful security test is not about causing damage; it is about proving a weakness responsibly, restoring the system, and reporting accurate findings.

