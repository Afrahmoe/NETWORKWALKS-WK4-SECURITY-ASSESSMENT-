# NetworkWalks Internship – Week 4 Security Assessment

**Project:** Mediroza General Hospital  
**Program:** NetworkWalks Cybersecurity Internship  
**Batch:** B084E  
**Week:** 4  
**Assessment Type:** Black-Box Penetration Testing

## Overview

This repository documents my Week 4 penetration testing project, covering three assessment milestones: Initial Access, Data Extraction, and Sensitive Data Exposure.

The project involved assessing a web application, identifying security weaknesses, demonstrating their impact within the authorized assessment scope, and documenting findings with appropriate remediation recommendations.

## Project Milestones

### M1 – Initial Access: SQL Injection

- Conducted reconnaissance and identified exposed application entry points.
- Investigated database error disclosure.
- Identified and demonstrated an SQL injection authentication bypass.
- Retrieved three encrypted patient laboratory reports.

### M2 – Data Extraction: PDF Password Recovery

- Examined the encryption of three retrieved PDF documents.
- Used password recovery tools to assess their protection.
- Applied different approaches, including John the Ripper, Johnny, and Hashcat.
- Successfully recovered the passwords of all three documents.

### M3 – Sensitive Data Exposure

- Analyzed information gathered during previous milestones.
- Discovered a historical SQL database backup through the publicly accessible `/old/` directory listing.
- Confirmed that the exposed backup contained sensitive organizational information, including employee salary and shareholder details.

### M4 – Final Reporting

- Consolidated the assessment findings.
- Evaluated security impact and risk.
- Developed remediation recommendations.
- Documented the technical investigation and lessons learned.

## Tools and Technologies

- Kali Linux
- Nmap
- cURL
- DNS utilities
- WhatWeb
- WAFW00F
- John the Ripper / Johnny
- Hashcat
- RockYou Wordlist
- pdfinfo
- ExifTool
- qpdf

## Key Learning Outcomes

- Web application reconnaissance.
- SQL injection identification and impact assessment.
- Authentication and access-control testing.
- PDF encryption and password recovery.
- Sensitive information exposure assessment.
- Security evidence collection and documentation.
- Vulnerability reporting and remediation.

## Repository Structure

- `M1-SQL-INJECTION/` – Initial access and SQL injection investigation.
- `M2-PDF-PASSWORD-RECOVERY/` – PDF encryption analysis and password recovery.
- `M3-DATABASE-EXPOSURE/` – Exposed database backup investigation.
- `REPORT/` – Consolidated penetration testing report.

## Responsible Disclosure

This project was conducted as part of an authorized educational security assessment.

This repository is intended to contain sanitized technical documentation only. No patient medical information, employee personal information, shareholder records, database backups, credentials, or recovered passwords should be published.

**Note:** The original assignment is marked confidential and for authorized personnel. Public distribution of project-specific findings, screenshots, target identifiers, or client details requires explicit permission from the relevant authority.
