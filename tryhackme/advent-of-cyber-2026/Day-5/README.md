# Day 5 – OSINT (Open Source Intelligence)

## Overview

This lab focuses on **Open Source Intelligence (OSINT)** and how publicly available information can be collected and analyzed to identify potential security risks.

Through the Wareville Gazette scenario, I explored how attackers can gather information about individuals and organizations without directly hacking into their systems.

I investigated a public website, examined its `robots.txt` file to discover an unlinked page, and downloaded an annual report to inspect its metadata using `exiftool`. I also learned how usernames can be reused across different platforms and how this information can help build a detailed profile of a target.

This lab demonstrated how small pieces of publicly available information can be combined to support targeted phishing and other social engineering attacks.

## Learning Objectives

- Understand OSINT and its importance in cybersecurity.
- Identify publicly available information about people and organizations.
- Explore website directories and unlinked pages.
- Understand the purpose and limitations of `robots.txt`.
- Extract metadata from documents using `exiftool`.
- Identify usernames from document metadata.
- Understand username enumeration.
- Learn about OSINT tools such as Sherlock and WhatsMyName.
- Understand how public information can support targeted phishing attacks.

## Key Concepts Learned

### 1. Open Source Intelligence (OSINT)

OSINT stands for Open Source Intelligence. It is the process of collecting and analyzing information from publicly available sources.

Examples of OSINT sources:

- Public websites
- Social media profiles
- Company staff pages
- Public documents and reports
- Online forums
- Search engines

OSINT does not necessarily require hacking, password access, or exploiting vulnerabilities.

### 2. Website Enumeration

Website enumeration involves examining a website to discover useful information, pages, and publicly accessible resources.

During this lab, I explored the Wareville Gazette website and inspected its Our Team page.

Information discovered from a staff page may include:

- Employee names
- Job titles
- Work email addresses
- Organizational structure

This information can help attackers create convincing and targeted phishing emails.

### 3. robots.txt

`robots.txt` is a text file located in the root directory of a website. It provides instructions to web crawlers about which pages they should or should not index.

Example:

```text
http://MACHINE_IP/robots.txt
```

Important points:

- It is publicly accessible.
- It can reveal paths that website owners do not want search engines to index.
- It does not provide access control or protect restricted pages.
- A disallowed path may still be accessible directly through a browser.

### 4. Hidden or Unlinked Pages

Some website pages are not connected through visible navigation links.

By examining `robots.txt`, I learned how to discover an unlinked page on the Wareville Gazette website.

A page without a navigation link is not necessarily private or secure.

### 5. File Metadata

Metadata is information stored inside a file that describes details about the file itself.

For example, document metadata may contain:

- Author
- Creator
- Producer
- Creation date
- Modification date
- Document title

Metadata can unintentionally expose information about the person or system that created a document.

### 6. ExifTool

`exiftool` is a command-line tool used to read and extract metadata from files, including images and PDF documents.

Command used:

```bash
exiftool Downloads/WarevilleGazetteAnnualReport2025.pdf
```

During the investigation, I examined the PDF metadata and learned how the Author field could reveal a username.

### 7. Username Enumeration

Username enumeration is the process of searching for accounts associated with a particular username across different online platforms.

Many people reuse the same username across multiple websites.

This can allow investigators to connect publicly available profiles and discover additional information about a person.

### 8. OSINT Tools

Two tools introduced in this lab:

**Sherlock**

A tool that searches for a username across many social media and online platforms.

**WhatsMyName**

A username enumeration resource used to identify accounts associated with a username across different websites.

## Practical Tasks Performed

1. Started the TryHackMe target machine and AttackBox.
2. Opened the Wareville Gazette website.
3. Explored the Our Team page.
4. Identified publicly available employee information.
5. Accessed the `robots.txt` file.
6. Identified an unlinked website path.
7. Visited the discovered page.
8. Downloaded the Wareville Gazette Annual Report PDF.
9. Used `exiftool` to inspect the PDF metadata.
10. Examined the Author field to identify a username.
11. Searched for the username on the Gazette website.
12. Explored how public information can be combined to build a target profile.

## Tools and Technologies

| Tool / Resource | Purpose |
|---|---|
| Firefox | Exploring the target website |
| AttackBox | Linux-based investigation environment |
| robots.txt | Discovering website paths |
| exiftool | Extracting file metadata |
| Sherlock | Username enumeration |
| WhatsMyName | Username search across platforms |

## Screenshots

Screenshots of the practical activities will be added screenshots folder.

### 1. Wareville Gazette Website

### 2. Our Team Page

### 3. robots.txt Investigation

### 4. Hidden Page Discovery

### 5. Annual Report

### 6. PDF Metadata Analysis

### 7. Author Username Discovery

### 8. Username Search

### 9. Lab Completion



## Cybersecurity Relevance

OSINT is an important part of cybersecurity because publicly available information can help security professionals understand an organization's external exposure.

Key security lessons:

- **Information Disclosure:** Public documents may expose usernames and other sensitive details through metadata.
- **Reconnaissance:** Attackers can gather information about targets before launching an attack.
- **Phishing Prevention:** Public employee information can be misused to create personalized phishing emails.
- **Website Security:** Unlinked pages are not protected simply because they are difficult to find.
- **Digital Footprint:** Reusing usernames across platforms can make it easier to connect online identities.
- **Security Awareness:** Organizations should review publicly shared information and remove unnecessary sensitive metadata.

## Security Best Practices

- Review documents before publishing them online.
- Remove unnecessary metadata from public documents.
- Avoid exposing sensitive internal information on public websites.
- Do not rely on `robots.txt` to protect private resources.
- Use different usernames across important services when appropriate.
- Review publicly available personal and organizational information.
- Be cautious of personalized phishing emails.

## Conclusion

This lab helped me understand how OSINT techniques can reveal valuable information without directly accessing or compromising a target system.

I learned how to investigate public websites, discover unlinked pages through `robots.txt`, extract document metadata using `exiftool`, and understand username enumeration.

The lab demonstrated that publicly available information can be combined to create detailed target profiles and support targeted phishing attacks. It also highlighted the importance of managing digital footprints and reviewing information before publishing it online.

