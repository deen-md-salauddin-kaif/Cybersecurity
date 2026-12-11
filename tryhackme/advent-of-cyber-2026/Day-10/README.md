# Authentication Bypass Using SQL Injection

## Overview

This lab explores **Authentication Bypass** through **SQL Injection (SQLi)**, a common and dangerous web application security vulnerability.

Authentication bypass occurs when an attacker gains access to an application without providing valid login credentials by exploiting weaknesses in its authentication mechanism.

In this practical exercise, I explored how SQL Injection can manipulate a vulnerable SQL login query and bypass the Bank of Wareville's admin login page.

The lab also demonstrates how SQL comments, logical operators, and tautologies can change the behavior of a database query. Finally, I learned how parameterized queries help prevent SQL Injection attacks.

## Learning Objectives

- Understand Authentication Bypass.
- Learn the fundamentals of SQL Injection.
- Understand how web applications use SQL queries for login authentication.
- Identify the role of SQL operators such as `OR`.
- Understand tautologies and SQL comments.
- Explore how SQL Injection can bypass login authentication.
- Understand the security risks of vulnerable SQL queries.
- Learn how parameterized queries prevent SQL Injection.

## Key Concepts

### 1. Authentication Bypass

Authentication bypass is a security vulnerability that allows an attacker to access an application without valid login credentials.

Common techniques include:

- Default or weak credentials.
- Authentication logic flaws.
- Session and token manipulation.
- SQL Injection.

Authentication bypass can expose sensitive information and administrative functionality.

### 2. SQL (Structured Query Language)

SQL is a language used to communicate with relational databases.

Web applications commonly use SQL to retrieve usernames, passwords, account information, and other records.

Example:

```sql
SELECT * FROM users
WHERE username = 'mcskidy'
AND password = 'letmein';
```

This query searches for a user whose username and password match the supplied values.

### 3. SQL Injection (SQLi)

SQL Injection occurs when an application incorrectly handles user input and allows it to become part of an SQL command.

An attacker may manipulate the original database query to change its intended logic.

For example, the following input can manipulate a vulnerable login query:

```sql
' OR 1=1 --
```

### 4. Understanding the SQL Injection Payload

Example payload:

```sql
' OR 1=1 --
```

Breakdown:

| Component | Explanation |
|---|---|
| `'` | Closes the existing string value. |
| `OR` | Adds another logical condition. |
| `1=1` | A tautology because it is always true. |
| `--` | Starts an SQL comment in the relevant SQL syntax. |

The payload can transform a vulnerable query into:

```sql
SELECT * FROM users
WHERE username = ''
OR 1=1 -- ' AND password = '';
```

Because `1=1` is always true, the condition may match database records without requiring the correct username and password.

The application may then incorrectly treat the returned database result as a successful login.

**Note:** The exact behavior depends on the application's query structure and database engine.

### 5. SQL Comments

SQL comments allow developers to write notes that the database ignores when executing a query.

Example:

```sql
-- This is an SQL comment
```

In a vulnerable login query, an injected comment can cause the remaining part of the query to be ignored.

### 6. Tautology

A tautology is a logical statement that is always true.

Example:

```sql
1 = 1
```

This condition is always true, regardless of the database record.

In SQL Injection, attackers may use tautologies to manipulate the logic of vulnerable queries.

## Practical Tasks Performed

1. Accessed the Bank of Wareville admin login portal.
2. Examined the login form and its Query Preview panel.
3. Entered normal username and password values to understand how user input was included in the SQL query.
4. Observed how the SQL query changed when input values were modified.
5. Explored SQL Injection concepts using logical operators, quotation marks, and SQL comments.
6. Investigated how a tautology can change the authentication query's logic.
7. Successfully bypassed the vulnerable login mechanism in the authorized lab environment.
8. Accessed the admin dashboard and retrieved the flag.
9. Explored the Operation Files containing information about the GET Bandits' activities.
10. Compared vulnerable SQL queries with safer parameterized queries.

## SQL Injection Prevention

The most effective way to prevent SQL Injection is to use **Parameterized Queries (Prepared Statements)**.

Parameterized queries separate SQL commands from user-provided data.

Instead of directly inserting user input into a SQL statement, the application passes input as a parameter.

Example using Python:

```python
cursor.execute(
    "SELECT * FROM users WHERE username = %s AND password = %s",
    (username, password)
)
```

Here, the supplied values are treated as data rather than executable SQL code.

Additional security practices:

- Use parameterized queries or prepared statements.
- Validate user input on the server side.
- Avoid dynamically building SQL queries using string concatenation.
- Use database accounts with limited privileges.
- Store passwords securely using strong password hashing.
- Avoid exposing SQL query details in production applications.
- Follow secure authentication and access-control practices.

## Tools and Technologies

- TryHackMe
- Web Browser
- SQL (Structured Query Language)
- SQL Injection
- Parameterized Queries
- OWASP SQL Injection Prevention Cheat Sheet


## Cybersecurity Relevance

SQL Injection is a serious web application security vulnerability that can affect the confidentiality, integrity, and availability of information.

Depending on the application's database permissions and implementation, successful SQL Injection may allow attackers to:

- Bypass authentication.
- Access unauthorized records.
- Expose sensitive database information.
- Modify or delete database records.
- Gain access to administrative functionality.

Understanding SQL Injection helps cybersecurity professionals identify insecure database interactions and recommend effective security controls.

## Key Takeaways

- Authentication bypass allows access without valid credentials.
- SQL Injection occurs when untrusted input changes the intended SQL query.
- The `OR` operator can alter query logic.
- `1=1` is a tautology because it is always true.
- SQL comments can make the remaining query text ignored.
- Parameterized queries prevent user input from being interpreted as SQL code.
- Secure authentication requires careful database query handling.

## Conclusion

This lab helped me understand how SQL Injection can be used to bypass vulnerable authentication mechanisms. I learned how SQL queries work, how logical conditions and comments can manipulate query behavior, and why insecure handling of user input creates serious security risks. I also explored parameterized queries as an effective defense against SQL Injection.

