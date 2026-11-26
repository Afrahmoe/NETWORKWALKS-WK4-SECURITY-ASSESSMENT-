# M1 – Initial Access: SQL Injection

## Overview

The objective of Milestone 1 was to conduct reconnaissance against the authorized target, identify exposed application entry points, investigate authentication weaknesses, and retrieve three confidential patient laboratory reports.

## 1. Initial Reconnaissance

The assessment began with identifying the target's DNS information, web server, and publicly accessible application endpoints.

The initial investigation identified:

- DNS resolution and target IP address.
- LiteSpeed web server.
- Patient login endpoint.
- Staff login endpoint.
- SQL-related database error disclosure.
- Publicly accessible `robots.txt` and sitemap.

The initial findings suggested a potential SQL injection vulnerability, which required further investigation.

## 2. Vulnerability Identification

During the investigation of the patient login functionality, SQL-related input resulted in a database syntax error being displayed in the browser.

This observation indicated insufficient handling of user-supplied input and provided a lead for further testing.

## 3. Authentication Bypass

Further authorized testing demonstrated that the patient login mechanism was vulnerable to SQL injection.

The successful authentication bypass provided access to the patient-facing portal.

**Observed result:** Access to the restricted patient portal without valid patient credentials.

## 4. Data Retrieval

Following successful access, the portal displayed three encrypted pathology laboratory reports.

The reports were downloaded for the subsequent M2 assessment.

The original documents and confidential patient information are excluded from this repository.

## 5. Tools Used

| Tool | Purpose |
|---|---|
| Nmap | Network reconnaissance |
| dig | DNS resolution |
| cURL | HTTP requests and response inspection |
| WhatWeb | Web technology identification |
| WAFW00F | WAF fingerprinting |
| Browser | Application behavior and access verification |

## 6. Security Impact

SQL injection in the authentication mechanism allowed access to a restricted patient portal.

This demonstrates a failure of authentication controls and creates a risk of unauthorized access to confidential patient information.

## 7. Recommendations

- Use parameterized queries and prepared statements.
- Validate and safely handle user-supplied input.
- Avoid exposing database errors to users.
- Implement secure authentication and authorization controls.
- Apply appropriate session cookie security attributes.
- Conduct regular security testing.

## 8. Evidence

Sanitized evidence is stored in the `evidence/` directory.

## Conclusion

Milestone 1 demonstrated how an SQL injection vulnerability can undermine authentication controls and expose restricted application functionality.

The three retrieved documents provided the basis for Milestone 2.