# Day-9 Next Door Neighbour Web.IDOR

## Overview

This lab explores **IDOR (Insecure Direct Object Reference)**, a common web application security vulnerability that occurs when an application allows users to access another user's private information by changing an object identifier without performing proper authorization checks.

In this practical exercise, I explored how a website uses URL parameters to identify user accounts and how modifying the `user_id` parameter can expose information belonging to other users.

The lab demonstrates why authentication alone is not enough to protect sensitive information and why proper server-side authorization is essential.

## Learning Objectives

- Understand the concept of IDOR.
- Identify object references in URL parameters.
- Understand how changing user IDs can expose unauthorized data.
- Learn about ID enumeration.
- Understand the difference between Authentication and Authorization.
- Learn why Base64 encoding does not provide security.
- Understand how random identifiers affect IDOR risks.
- Explore methods to prevent IDOR vulnerabilities.

## Key Concepts

### 1. IDOR (Insecure Direct Object Reference)

IDOR occurs when an application provides access to an object based on a user-controlled identifier without verifying whether the user has permission to access that object.

Example:

```http
http://example.com/account.php?user_id=54
```

Changing `user_id=54` to another value may expose another user's account if proper authorization checks are missing.

### 2. URL Parameters

A URL parameter passes information to a web application.

Example:

```http
account.php?user_id=54
```

- `account.php` – Requested web page.
- `user_id` – Parameter name.
- `54` – Parameter value.

### 3. Enumeration

Enumeration is the process of testing multiple identifiers to discover available resources or accounts.

In an IDOR vulnerability, attackers may try different user IDs to identify records that they are not authorized to access.

### 4. Authentication vs Authorization

| Authentication | Authorization |
|---|---|
| Verifies who the user is. | Verifies what the user can access. |
| Checks user identity. | Checks access permissions. |
| Example: Login with credentials. | Example: Access only your own account. |

### 5. Base64 Encoding

Base64 is an encoding method, not encryption. It can easily be decoded and should never be used as an access-control mechanism.

Example:

```bash
echo "NTQ=" | base64 -d
```

Output:

```text
54
```

### 6. Random Identifiers

Using unpredictable identifiers can make ID guessing more difficult. However, random identifiers alone cannot prevent IDOR. The application must still verify authorization on the server.

## Practical Tasks Performed

1. Logged into the Gazette subscriber portal using the provided lab credentials.
2. Viewed the account information associated with the logged-in user.
3. Inspected the URL and identified the `user_id` parameter.
4. Changed the user ID to observe how the application handled different account requests.
5. Explored how unauthorized account information could be exposed.
6. Learned about account enumeration and the risks of sequential identifiers.
7. Investigated the Head of Security account using the lab-provided account identifier.
8. Retrieved the flag from the account notes as part of the authorized TryHackMe exercise.
9. Explored why Base64 encoding and random identifiers alone cannot fully prevent IDOR.

## IDOR Prevention

Developers can reduce IDOR risks by:

- Implementing server-side authorization checks.
- Verifying resource ownership before returning sensitive information.
- Applying access-control rules to every relevant request.
- Avoiding reliance on client-side validation.
- Using unpredictable identifiers as an additional security layer.
- Monitoring suspicious access attempts.
- Protecting sensitive account information and database records.

Example of a simplified authorization check:

```python
if requested_user_id == logged_in_user.id:
    return account_data
else:
    return "403 Forbidden"
```

This is a simplified example. Real applications may require additional role-based and resource-specific permission checks.

## Cybersecurity Relevance

IDOR is an important web application security vulnerability related to Broken Access Control.

If an application does not properly verify resource ownership, attackers may gain unauthorized access to:

- User profiles and personal information.
- Private documents.
- Customer records.
- Invoices and order details.
- Other sensitive account information.

Understanding IDOR helps security learners identify access-control weaknesses and understand how developers can protect sensitive resources.

## Tools and Technologies

- TryHackMe
- Web Browser
- URL Parameters
- Base64 Encoding/Decoding
- Python (for understanding authorization logic)



## Key Takeaways

- IDOR occurs when applications fail to verify access permissions for requested resources.
- Changing an identifier in a URL can expose unauthorized information when access control is missing.
- Authentication and Authorization are different security mechanisms.
- Base64 encoding does not protect sensitive identifiers.
- Random identifiers make guessing harder but do not replace authorization checks.
- Server-side authorization is the fundamental defense against IDOR.

## Conclusion

This lab helped me understand how IDOR vulnerabilities occur in web applications and how simple changes to URL parameters can expose private user information. I also learned the importance of distinguishing authentication from authorization and implementing proper server-side access-control mechanisms to protect sensitive data.
