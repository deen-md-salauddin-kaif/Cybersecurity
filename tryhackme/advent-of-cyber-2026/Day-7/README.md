# Day 7 – Web Application Fundamentals and HTTP

## Overview

In this room, I explored how websites work and how attackers can use fake websites to collect sensitive information.

The practical investigation focused on the phishing website used to trick Wareville employees into claiming a fake holiday gift. I learned how browsers process web pages, how websites communicate through HTTP and HTTPS, and how GET and POST requests work.

I also explored the fundamental technologies behind websites: HTML, CSS, and JavaScript.

## Learning Objectives

- Understand the basic structure of a website.
- Learn the roles of HTML, CSS, and JavaScript.
- Understand how DNS resolves domain names into IP addresses.
- Learn how browsers communicate with web servers.
- Understand HTTP requests and responses.
- Differentiate between GET and POST methods.
- Understand the purpose of HTTP status codes.
- Recognise how phishing websites can collect sensitive information.

## Key Concepts

### 1. The Phishing Website

The attackers created a fake holiday gift website to trick Wareville employees.

The website asked users to confirm their holiday and claim their gift. However, its actual purpose was to collect sensitive information about employees and their systems.

The collected information could help attackers prepare for further attacks.

**Suspicious URL:**

```text
https://tbfc-holiday-2026.thm/confirm
```

### 2. HTML – HyperText Markup Language

HTML defines the structure and content of a web page.

It uses tags to organise elements such as:
- Headings (`<h1>`, `<h2>`)
- Paragraphs (`<p>`)
- Images (`<img>`)
- Links (`<a>`)
- Forms (`<form>`)
- Buttons (`<button>`)

**Basic HTML Example:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <title>AoC Website</title>
</head>
<body>
  <h2>Welcome to Wareville!</h2>
  <p>This is a simple web page.</p>
</body>
</html>
```

The `<head>` section contains page information and resources, while the `<body>` contains the content displayed on the page.

### 3. CSS – Cascading Style Sheets

CSS controls the appearance and design of HTML elements.

It is used to define:
- Colours
- Fonts
- Text sizes
- Backgrounds
- Alignment
- Spacing and layout

**CSS Example:**

```css
body {
  background-color: #f0f4f8;
  text-align: center;
  font-family: Arial, sans-serif;
}

h2 {
  color: red;
}
```

CSS makes web pages visually attractive and easier to use.

### 4. JavaScript

JavaScript adds interactivity and dynamic behaviour to websites.

It can be used for:
- Form validation
- Pop-up messages
- Animations
- Interactive buttons
- Dynamic page updates

**The three main web technologies:**

| Technology | Main Purpose |
|---|---|
| HTML | Structure |
| CSS | Styling |
| JavaScript | Interactivity |

### 5. DNS – Domain Name System

DNS translates human-readable domain names into IP addresses.

For example:

```text
Domain: tbfc-holiday-2026.thm
IP:     10.10.87.42
```

Computers use IP addresses to communicate with other devices over a network.

**Basic DNS resolution process:**

1. The user enters a domain name in the browser.
2. The browser requests the domain's IP address through DNS resolution.
3. A DNS resolver returns the IP address.
4. The browser uses the IP address to connect to the web server.

DNS allows users to access websites without remembering numerical IP addresses.

### 6. HTTP – Hypertext Transfer Protocol

HTTP is an application-layer protocol used for communication between web clients and web servers.

A browser sends an HTTP request, and the server responds with the requested content or an appropriate status.

**Basic HTTP communication:**

1. The user opens a website URL.
2. DNS resolves the domain name.
3. The browser connects to the server.
4. The browser sends an HTTP request.
5. The server processes the request.
6. The server returns an HTTP response.

### 7. HTTPS – Hypertext Transfer Protocol Secure

HTTPS is the secure version of HTTP.

It uses TLS to protect communication between the browser and the web server.

HTTPS provides:
- Encryption
- Data integrity
- Server authentication

**Important:** HTTPS does not automatically mean a website is trustworthy. A phishing website can also use HTTPS.

### 8. HTTP Request Methods

HTTP methods describe the action a client wants to perform on a server resource.

| Method | Purpose |
|---|---|
| GET | Retrieve information from a server |
| POST | Submit data to a server |
| DELETE | Request deletion of a resource |
| PUT | Create or replace a resource |
| PATCH | Partially update a resource |

**Example – GET Request:**

When a user opens the phishing page, the browser sends a request similar to:

```http
GET /confirm HTTP/1.1
Host: tbfc-holiday-2026.thm
```

**Example – POST Request:**

When a user submits a form, the browser may send a POST request containing the submitted information.

```http
POST /confirm HTTP/1.1
Host: tbfc-holiday-2026.thm
Content-Type: application/x-www-form-urlencoded
```

In this scenario, the attackers used the form submission to collect information entered by employees.

### 9. HTTP Headers

HTTP headers provide additional information about a request or response.

Examples:

| Header | Purpose |
|---|---|
| Host | Identifies the target host |
| User-Agent | Describes the client software |
| Accept | Indicates the content types the client can accept |
| Content-Type | Describes the format of the message body |

Headers help clients and servers exchange information correctly.

### 10. HTTP Status Codes

HTTP status codes indicate the result of a server's response.

| Status Code | Meaning |
|---|---|
| 200 OK | Request succeeded |
| 201 Created | Resource successfully created |
| 301 Moved Permanently | Resource permanently redirected |
| 302 Found | Temporary redirect |
| 400 Bad Request | Invalid request |
| 401 Unauthorized | Authentication is required or failed |
| 403 Forbidden | Access is refused |
| 404 Not Found | Requested resource was not found |
| 500 Internal Server Error | Server encountered an error |

Status codes are useful for troubleshooting web applications and monitoring suspicious activity.

## Practical Tasks

- Examined the fake holiday gift phishing website.
- Explored the difference between the rendered web page and its HTML source.
- Learned the basic structure of an HTML document.
- Explored how CSS changes the appearance of a web page.
- Learned the role of JavaScript in interactive websites.
- Studied how DNS resolves domain names into IP addresses.
- Explored the HTTP request and response process.
- Compared HTTP and HTTPS.
- Learned about GET, POST, and other HTTP methods.
- Studied HTTP headers and status codes.

## Tools and Technologies

- TryHackMe
- Web Browser
- HTML
- CSS
- JavaScript
- DNS
- HTTP
- HTTPS
- HTTP Request and Response


## Cybersecurity Relevance

Understanding web technologies and HTTP communication is important in cybersecurity.

Attackers can create fake websites that look legitimate and use forms to collect sensitive information. Understanding DNS, HTTP requests, POST submissions, and website source code helps security analysts investigate suspicious websites and identify potential phishing activities.

HTTPS protects data in transit, but it does not guarantee that a website is legitimate. Users should always verify the domain and the purpose of a website before submitting sensitive information.

## Key Takeaways

- HTML defines the structure of a web page.
- CSS controls the appearance of web pages.
- JavaScript adds interactivity.
- DNS translates domain names into IP addresses.
- HTTP enables communication between browsers and web servers.
- HTTPS protects communication using TLS.
- GET retrieves resources, while POST commonly submits data.
- HTTP status codes indicate the result of requests.
- Phishing websites can use forms to collect sensitive information.

## Conclusion

This lab helped me understand how websites work and how phishing websites can misuse web technologies to collect sensitive information. I explored HTML, CSS, JavaScript, DNS, HTTP, HTTPS, request methods, headers, and status codes.

These concepts provide an important foundation for understanding web application security and investigating phishing attacks.

