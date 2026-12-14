# Day-12 Race Conditions

## Overview

This lab explores **Race Conditions**, a web application security vulnerability that occurs when multiple requests access or modify the same resource at nearly the same time, causing unexpected results.

In this practical exercise, I investigated the Wareville Incident Review Portal, where the backend generates investigation tokens for suspicious reports.

The application was designed to issue only one investigation token per report. However, due to improper synchronization between validation and state updates, multiple concurrent requests could pass the initial check and generate duplicate tokens.

I used Python's `concurrent.futures` and `requests` libraries to send multiple HTTP POST requests simultaneously and investigate how the backend handled concurrent operations.

This lab also demonstrates why atomic operations, database transactions, locking mechanisms, and idempotency controls are important for secure application development.

## Learning Objectives

- Understand the concept of Race Conditions.
- Learn how concurrent requests interact with shared resources.
- Understand the Check-Then-Act problem.
- Explore how race conditions affect web applications.
- Identify sensitive HTTP requests using browser developer tools.
- Use Python to send concurrent HTTP requests.
- Understand the importance of atomic operations.
- Learn how database locking and transactions prevent race conditions.
- Understand idempotency and its role in secure application design.

## Key Concepts

### 1. Race Condition

A Race Condition occurs when multiple operations access or modify a shared resource at nearly the same time, and the final result depends on the order or timing of their execution.

For example, imagine two users trying to claim the same limited resource.

Both requests check whether the resource is available before either request updates its status. As a result, both requests may succeed even though only one claim should be allowed.

### 2. Check-Then-Act Problem

The vulnerable backend followed this sequence:

```text
1. Check whether the report already has an investigation token.
2. Generate the investigation token.
3. Mark the report as processed.
```

The problem is that multiple requests can pass the initial validation before the application updates the report status.

This creates an opportunity for duplicate token generation.

### 3. Concurrent Requests

Concurrent requests are multiple requests processed at overlapping times.

In this lab, multiple HTTP POST requests were sent to the same endpoint to test whether the backend could safely handle simultaneous token-generation operations.

### 4. HTTP POST Request

The portal used the following endpoint:

```http
POST /api/reports/12/issue-token
```

Breakdown:

| Component | Explanation |
|---|---|
| `POST` | Sends a request to perform an operation. |
| `/api/reports/12/` | Identifies report number 12. |
| `issue-token` | Requests the token-generation action. |

### 5. Expected vs Actual Behaviour

**Expected Behaviour:**

- Only one investigation token should be generated.
- The report should be marked as processed.
- Subsequent requests should be rejected.

**Actual Behaviour:**

- Multiple concurrent requests passed the initial validation.
- More than one request generated an investigation token.
- Duplicate tokens were created for the same report.

This demonstrated a race condition in the backend's token-generation logic.

## Practical Tasks Performed

1. Opened the Wareville Incident Review Portal using the TryHackMe AttackBox.
2. Examined the suspicious report classified as high risk by the AI-assisted reviewer.
3. Reviewed the recommendation to issue an investigation token.
4. Clicked the Issue Investigation Token button once.
5. Verified that the report status changed from `Token issued: No` to `Token issued: Yes`.
6. Attempted to issue another token sequentially and observed that the application rejected the request.
7. Reset the lab to restore the original report state.
8. Identified the sensitive token-generation HTTP POST endpoint.
9. Used Python to send multiple concurrent requests to the endpoint.
10. Inspected the Token History table to investigate the results.
11. Identified how concurrent requests could generate duplicate investigation tokens.
12. Explored techniques for preventing race conditions in backend applications.

## Python Concurrent Request Script

The following Python script was used to send ten concurrent HTTP POST requests to the authorized lab endpoint.

```python
import concurrent.futures
import requests

URL = "http://MACHINE_IP/api/reports/12/issue-token"

def issue_token():
    response = requests.post(URL)
    return response.json()

with concurrent.futures.ThreadPoolExecutor(max_workers=10) as executor:
    results = list(executor.map(lambda _: issue_token(), range(10)))

for result in results:
    print(result)
```

### Code Explanation

**1. Import Libraries**

```python
import concurrent.futures
import requests
```

- `concurrent.futures` provides tools for executing tasks concurrently.
- `requests` allows Python to send HTTP requests.

**2. Define the Target URL**

```python
URL = "http://MACHINE_IP/api/reports/12/issue-token"
```

This identifies the lab endpoint responsible for generating investigation tokens.

Replace `MACHINE_IP` with the current AttackBox target IP.

**3. Define the Request Function**

```python
def issue_token():
    response = requests.post(URL)
    return response.json()
```

This function sends an HTTP POST request and returns the JSON response.

**4. Create a Thread Pool**

```python
with concurrent.futures.ThreadPoolExecutor(max_workers=10) as executor:
```

`ThreadPoolExecutor` allows multiple tasks to execute concurrently.

`max_workers=10` allows up to ten worker threads to run at the same time.

**5. Execute Multiple Requests**

```python
results = list(executor.map(lambda _: issue_token(), range(10)))
```

- `range(10)` creates ten tasks.
- `executor.map()` executes the request function across those tasks.
- `list()` collects the returned results.

**6. Display Results**

```python
for result in results:
    print(result)
```

This prints the response from each request so the results can be examined.

## Race Condition Prevention

Race conditions can be prevented by ensuring that shared resources are updated safely.

### 1. Atomic Operations

An atomic operation executes as one indivisible operation.

The validation and state update should be performed together so that another request cannot interfere between them.

### 2. Database Locking

Database locks coordinate access to shared records.

They help prevent multiple requests from modifying the same resource simultaneously.

### 3. Database Transactions

Transactions help maintain database consistency.

A transaction can combine validation and state changes into a controlled operation that either completes successfully or rolls back.

### 4. Unique Constraints

A database uniqueness constraint can enforce the rule that only one investigation token may exist for a particular report.

For example, a unique constraint on the report identifier in the token table can prevent duplicate records.

### 5. Idempotency Controls

Idempotency ensures that repeated requests for the same logical operation do not create additional unintended effects.

For example, repeated token-generation requests for the same report should return the existing result or reject the duplicate operation rather than creating another token.

## Tools and Technologies

- TryHackMe
- AttackBox
- Python 3
- Requests Library
- Concurrent Futures
- HTTP POST
- Web Browser Developer Tools



## Cybersecurity Relevance

Race Conditions are important application security issues because they can allow multiple operations to succeed when an action should only happen once.

Depending on the application, race conditions may lead to:

- Duplicate transactions.
- Repeated coupon or reward claims.
- Duplicate token generation.
- Incorrect account balances.
- Unauthorized resource access.
- Inconsistent database records.

Understanding race conditions helps cybersecurity professionals identify timing-related vulnerabilities and evaluate how applications handle simultaneous requests.

## Key Takeaways

- Race Conditions occur when concurrent operations interact with shared resources.
- Check-Then-Act logic can create timing vulnerabilities.
- Sequential requests may behave differently from concurrent requests.
- Python can be used to test concurrent HTTP requests in authorized environments.
- Atomic operations help prevent interference between concurrent requests.
- Database locks, transactions, and unique constraints improve data consistency.
- Idempotency controls prevent repeated operations from creating duplicate effects.
- Backend validation must remain reliable under concurrent execution.

## Conclusion

This lab helped me understand how race conditions can affect web application security. By testing the Wareville Incident Review Portal, I explored how multiple concurrent HTTP requests could pass the same validation check before the backend updated the report status, resulting in duplicate investigation tokens.

I also learned how Python's concurrency features can be used to investigate timing-related vulnerabilities and why atomic operations, database transactions, locking mechanisms, and idempotency controls are essential for preventing race conditions.

