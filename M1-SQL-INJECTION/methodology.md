# M1 – Methodology

## 1. Objective

The objective of Milestone 1 was to conduct reconnaissance against the authorized target, identify exposed application entry points, investigate authentication mechanisms, and retrieve three confidential patient laboratory reports.

## 2. Testing Environment

- Operating System: Kali Linux
- Project Directory: `~/Mediroza-Pentest`
- Target: Authorized NetworkWalks assessment environment

## 3. Reconnaissance

The investigation began with DNS resolution and web server identification.

### DNS Resolution

**Tool:** dig

The target domain was queried to identify its IPv4 address and verify DNS resolution.

**Observation:** DNS resolution completed successfully.

### HTTP Response Inspection

**Tool:** cURL

An HTTP HEAD request was used to inspect the website response and identify server information.

The response indicated:

- HTTP status: 200
- Web server: LiteSpeed
- HTTPS service available.

### Web Technology Identification

**Tool:** WhatWeb

WhatWeb was used to identify publicly observable web technologies.

The initial scan returned HTTP 403, which was documented as an observed response rather than proof of a vulnerability.

## 4. Application Entry Point Discovery

The investigation identified two authentication areas:

- Patient login.
- Staff login.

The patient login used username and password fields, while the staff login used staff ID and password fields.

Different authentication error messages were observed.

This provided an initial understanding of the application's authentication behavior.

## 5. HTTP and Session Inspection

cURL was used to inspect the HTTP responses from the patient and staff login endpoints.

The patient login response issued a PHP session cookie with the Secure attribute.

The HttpOnly and SameSite attributes were not observed in the captured response. This was documented as a configuration observation requiring further verification.

## 6. WAF Detection

**Tool:** WAFW00F v2.4.2

The main website and authentication endpoints were examined for web application firewall fingerprinting.

The results identified a LiteSpeed fingerprint.

The tool also observed a difference between normal HTTP responses and its SQL injection test response.

This observation did not establish that the WAF provided complete protection against application-level vulnerabilities.

## 7. SQL Injection Investigation

During examination of the patient login mechanism, SQL-related input resulted in a database error being displayed.

This provided an indication of potentially unsafe database input handling.

Further authorized testing confirmed an SQL injection authentication bypass.

The successful result was verified by access to the restricted patient portal.

## 8. Patient Report Retrieval

The patient portal displayed three encrypted pathology laboratory reports.

All three reports were retrieved for the subsequent M2 assessment.

The original patient documents and confidential medical information are excluded from this repository.

## 9. Evidence Collection

Evidence was collected throughout the investigation, including:

- DNS and web server reconnaissance.
- HTTP response observations.
- Database error disclosure.
- Authentication bypass demonstration.
- Patient portal access.

Sanitized screenshots are stored in the `evidence/` directory.

## 10. Limitations

The initial reconnaissance report documented observations available before authentication bypass was established.

Subsequent testing expanded the findings and confirmed the authentication weakness.

No conclusions about staff account compromise were established from the patient portal access.

## Conclusion

M1 successfully identified and demonstrated an SQL injection authentication bypass affecting the patient login functionality.

The resulting access provided the three encrypted patient reports required for M2.