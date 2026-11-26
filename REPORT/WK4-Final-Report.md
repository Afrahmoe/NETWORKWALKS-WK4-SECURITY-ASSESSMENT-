# Penetration Testing Report
## Mediroza General Hospital

**Prepared by:** Ifrah Mohamed Muhumed  
**Program:** NetworkWalks Cybersecurity Internship  
**Batch:** B084E  
**Project:** Week 4 – Penetration Testing  
**Assessment Type:** Black-Box Penetration Test  
**Target:** Mediroza General Hospital Web Application  
**Assessment Duration:** 5 Days  
**Report Classification:** Confidential – Authorized Personnel Only

---

# 1. Executive Summary

This report presents the findings of a five-day black-box penetration testing assessment conducted as part of the NetworkWalks Cybersecurity Internship, Week 4 project.

The assessment focused on identifying vulnerabilities in the target web application, evaluating their security impact, and documenting evidence-based findings.

The investigation began with reconnaissance, during which the web server, application entry points, and publicly available resources were identified.

Further testing identified an SQL injection vulnerability in the patient authentication mechanism. The vulnerability allowed authentication bypass and access to a restricted patient portal, from which three encrypted laboratory reports were retrieved.

The three documents were subsequently examined during Milestone 2. Their passwords were successfully recovered using password-recovery tools. Different approaches were required, including a dictionary-based attack with Hashcat for the third document.

During Milestone 3, analysis of the earlier reconnaissance findings led to the discovery of a publicly accessible historical database backup within the `/old/` directory. Examination confirmed that the backup contained sensitive organizational information, including employee salary information and shareholder details.

The assessment identified significant weaknesses involving authentication security, document password protection, and exposure of sensitive organizational data.

The most significant finding was the publicly accessible database backup, which represents a serious confidentiality risk.

# 2. Scope and Methodology

## 2.1 Assessment Scope

**Client:** Mediroza General Hospital

**Target:** Authorized hospital web application.

**Assessment Type:** Full Black-Box Penetration Test.

Testing was conducted within the authorized target domain, following the NetworkWalks project instructions.

The assessment rules excluded:

- Social engineering.
- Denial-of-service testing.
- Testing outside the agreed scope.

## 2.2 Assessment Objectives

The project was divided into three technical milestones:

**M1 – Initial Access**
- Conduct reconnaissance.
- Identify exposed application entry points.
- Investigate authentication weaknesses.
- Retrieve three confidential patient laboratory reports.

**M2 – Data Extraction**
- Analyze the encryption protecting the three retrieved documents.
- Select appropriate password-recovery tools.
- Recover the passwords and verify access to all three documents.

**M3 – Critical Data Exposure**
- Investigate information gathered during previous milestones.
- Identify employee salary information.
- Identify hospital shareholder details.
- Document the exposure and its potential impact.

## 2.3 Methodology

The assessment followed a structured approach:

1. Reconnaissance and information gathering.
2. Identification of application entry points.
3. Vulnerability investigation.
4. Controlled exploitation within the authorized scope.
5. Evidence collection and verification.
6. Password recovery and document analysis.
7. Sensitive information exposure assessment.
8. Risk evaluation and remediation planning.

## 2.4 Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Testing environment |
| Nmap | Network reconnaissance |
| dig | DNS information gathering |
| cURL | HTTP request and response inspection |
| WhatWeb | Web technology identification |
| WAFW00F | WAF fingerprinting |
| John the Ripper / Johnny | Password recovery |
| Hash Calculator | Hash analysis |
| pdf2john.py | PDF hash extraction |
| Hashcat | Dictionary-based password recovery |
| RockYou | Password wordlist |
| pdfinfo | PDF metadata inspection |
| ExifTool | Metadata examination |
| qpdf | PDF encryption and structure verification |

# 3. Findings and Proof of Exploitation

## F-01: SQL Injection Authentication Bypass

**Affected Area:** Patient Login  
**Severity:** High (provisional)  
**Status:** Confirmed

### Description

During reconnaissance, a database-related error was observed when testing the patient authentication functionality.

Further investigation demonstrated that the login mechanism was vulnerable to SQL injection.

The vulnerability allowed authentication bypass and access to the restricted patient portal without valid patient credentials.

### Evidence

- Initial database error disclosure.
- Sanitized authentication bypass demonstration.
- Screenshot of the restricted patient portal.
- Evidence of three available encrypted laboratory reports.

### Impact

An attacker could potentially bypass authentication and access confidential patient information.

This represents a significant risk to patient privacy and the confidentiality of medical records.

### Recommendations

- Implement parameterized SQL queries and prepared statements.
- Validate and safely handle user input.
- Avoid exposing database errors to users.
- Implement secure authentication and authorization mechanisms.
- Conduct regular application security assessments.

---

## F-02: Weak PDF Password Protection

**Affected Assets:** Three encrypted pathology laboratory reports  
**Severity:** High (provisional)  
**Status:** Confirmed

### Description

Three encrypted PDF documents were retrieved during M1.

During M2, password-recovery tools were used to assess their protection.

The passwords of all three documents were successfully recovered.

The third document initially resisted recovery using Johnny. An alternative approach using Hashcat 7.1.2 and the RockYou wordlist successfully recovered its password.

### Evidence

- PDF hash analysis.
- Password-recovery tool screenshots.
- Hashcat mode 10500 output.
- Successful password recovery statistics.
- PDF access and structural verification.

### Impact

An attacker obtaining the encrypted documents could potentially recover their passwords and access confidential patient information.

### Recommendations

- Enforce strong, randomly generated passwords.
- Avoid common and predictable password patterns.
- Use modern encryption standards.
- Restrict access to confidential documents.
- Review document protection policies periodically.

---

## F-03: Publicly Accessible Historical Database Backup

**Affected Resource:** Historical SQL database backup under `/old/`  
**Severity:** Critical (provisional)  
**Status:** Confirmed

### Description

During M1 reconnaissance, the publicly accessible `robots.txt` file identified the `/old/` directory.

During M3, further investigation of this directory revealed a historical database backup named:

`mediroza_db_backup_2019.sql`

The backup was publicly accessible without authentication.

Examination confirmed that it contained sensitive organizational information, including employee salary information and shareholder details.

### Evidence

- Initial `robots.txt` reconnaissance.
- `/old/` directory listing.
- Identification of the database backup filename.
- Public accessibility verification.
- Redacted confirmation of employee salary and shareholder information.

### Impact

An exposed database backup can allow unauthorized individuals to obtain confidential organizational information.

Potential consequences include:

- Exposure of employee compensation information.
- Disclosure of shareholder information.
- Organizational confidentiality breaches.
- Further compromise if sensitive application credentials are included.

### Recommendations

- Remove database backups from publicly accessible directories.
- Store backup files outside the web server document root.
- Enforce strict authentication and authorization.
- Encrypt database backups.
- Review historical backups for additional sensitive information.
- Audit access logs for possible unauthorized downloads.
- Rotate credentials if exposed within the backup.

# 4. Risk Rating

The following ratings are preliminary assessment judgments and should be validated against the client's risk criteria.

| Finding | Proposed Severity | Justification |
|---|---|---|
| F-01: SQL Injection Authentication Bypass | High | Unauthorized access to restricted patient portal |
| F-02: Weak PDF Password Protection | High | Successful recovery of all three document passwords |
| F-03: Public Database Backup Exposure | Critical | Public exposure of sensitive organizational information |

The database backup exposure is considered the highest-priority finding because it potentially exposes multiple categories of confidential organizational records through a publicly accessible resource.

# 5. Recommendations and Remediation

The following actions are recommended, prioritized by security impact.

## Priority 1 – Database Backup Exposure

- Immediately restrict public access to the exposed backup.
- Remove backup files from publicly accessible directories.
- Move backups to secure storage outside the web root.
- Review access logs to determine whether the backup was accessed or downloaded.
- Assess exposed information and rotate any compromised credentials.
- Establish secure backup retention and disposal procedures.

## Priority 2 – SQL Injection

- Review vulnerable authentication queries.
- Implement prepared statements and parameterized queries.
- Introduce secure input handling.
- Ensure database errors are not exposed to end users.
- Conduct regression testing after remediation.

## Priority 3 – PDF Password Protection

- Introduce strong password policies.
- Use modern encryption.
- Restrict document access through appropriate authorization controls.
- Review existing document-generation and distribution procedures.

## Additional Security Recommendations

- Review web server directory listing configurations.
- Disable unnecessary directory indexing.
- Review session cookie configuration, including Secure, HttpOnly, and SameSite attributes.
- Review WAF configuration alongside application-level security controls.
- Establish regular vulnerability assessments and security monitoring.

# 6. Assessment Limitations

This report documents observations and results obtained during the authorized five-day assessment.

The findings reflect the tested application behavior and evidence collected during the project.

The assessment does not establish whether the exposed backup was accessed by unauthorized parties before or during the testing period.

No conclusion regarding actual exploitation by external attackers should be drawn without supporting server logs or additional investigation.

# 7. Conclusion

The Week 4 penetration testing project demonstrated how weaknesses in web application authentication, document password protection, and backup management can create significant security risks.

The assessment progressed from initial reconnaissance to successful authentication bypass, PDF password recovery, and the discovery of a publicly accessible historical database backup.

An important lesson from this investigation was the value of examining earlier findings rather than treating each milestone as an isolated task. The initial discovery of `/old/` in `robots.txt` ultimately led to the database backup exposure identified during M3.

The project strengthened my practical understanding of web application security, vulnerability assessment, evidence collection, password recovery, sensitive information exposure, and professional security reporting.

**End of Report**