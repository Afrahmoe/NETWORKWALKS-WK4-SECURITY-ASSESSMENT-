# Week 4 – Lessons Learned

## Overview

The NetworkWalks Week 4 penetration testing project provided practical experience in web application security assessment, authentication testing, password recovery, sensitive information exposure, and professional security reporting.

The project was divided into three technical milestones followed by a consolidated penetration testing report.

This document summarizes the technical knowledge, challenges, and professional lessons gained throughout the assessment.

## 1. Reconnaissance Is More Than Information Gathering

The initial reconnaissance phase established the foundation for the entire investigation.

Identifying the patient and staff login endpoints, inspecting HTTP responses, and reviewing publicly available resources helped build an understanding of the application's structure.

One particularly important lesson was the value of documenting observations even when they did not immediately represent confirmed vulnerabilities.

The `/old/` directory was initially identified through `robots.txt`. Revisiting that observation during M3 eventually led to the discovery of the exposed database backup.

**Lesson:** Small reconnaissance findings can become important investigative leads later.

## 2. Understanding SQL Injection

The SQL injection investigation demonstrated how unsafe handling of user input can affect authentication mechanisms.

An initial database error provided an indication of potentially unsafe input handling.

Subsequent authorized testing confirmed an authentication bypass and demonstrated its impact through access to the patient portal.

**Lesson:** A suspected vulnerability should be investigated and verified before being reported as confirmed.

## 3. Different Password-Recovery Approaches

M2 demonstrated that one password-recovery approach may not work for every document.

The first two PDF passwords were successfully recovered using the internship tools.

The third document required a different approach.

Initial attempts with Johnny were unsuccessful, leading to the use of Hashcat and the RockYou wordlist.

**Lesson:** Understanding file formats, hash extraction, and tool compatibility is important when selecting password-recovery techniques.

## 4. Linux Troubleshooting and Python Environments

During the PDF hash extraction process, a missing pyHanko dependency prevented the initial script from running.

Kali Linux also prevented direct installation into its externally managed Python environment.

Creating a dedicated virtual environment provided a suitable way to install the required dependency.

**Lesson:** Troubleshooting is an essential part of practical cybersecurity work. Understanding the operating system and its package-management restrictions can save time and prevent unnecessary system changes.

## 5. Sensitive Information Exposure

The M3 investigation demonstrated the security risks associated with publicly accessible backup files.

The discovery of the historical SQL backup followed an earlier reconnaissance observation rather than an entirely new attack path.

Its contents confirmed exposure of employee salary information and shareholder details.

**Lesson:** Backup files require the same level of protection as production databases because they can contain large amounts of sensitive information.

## 6. Evidence Collection and Verification

Throughout the project, screenshots and command outputs were used to document the investigation.

An important distinction was made between:

- Initial observations.
- Suspected vulnerabilities.
- Confirmed vulnerabilities.
- Potential impacts.
- Verified results.

For example, the initial reconnaissance report documented SQL injection as suspected. The later successful authentication bypass established it as confirmed.

**Lesson:** Professional security reports should distinguish evidence from assumptions and should accurately reflect when a finding was established.

## 7. Responsible Security Reporting

The project involved sensitive patient and organizational information.

This reinforced the importance of protecting assessment evidence and limiting the disclosure of confidential information.

A professional report should demonstrate the security impact without unnecessarily reproducing personal records or sensitive business information.

**Lesson:** Finding a vulnerability is only part of the responsibility. Protecting the evidence and communicating the risk appropriately are equally important.

## 8. Technical Skills Practiced

The project provided practical experience with:

- DNS reconnaissance.
- Network and web server identification.
- HTTP response inspection.
- Authentication testing.
- SQL injection assessment.
- PDF encryption analysis.
- Password recovery using John the Ripper and Hashcat.
- Linux package and dependency troubleshooting.
- Metadata inspection.
- Database exposure assessment.
- Technical documentation and remediation planning.

## 9. Personal Reflection

One of the most valuable parts of this project was learning to continue investigating when an initial approach did not produce the expected result.

The third PDF password recovery required a different tool, while the M3 discovery required revisiting an earlier reconnaissance observation.

These experiences strengthened my problem-solving approach and demonstrated the importance of patience, curiosity, and evidence-based investigation.

## Conclusion

Week 4 provided an opportunity to apply theoretical cybersecurity knowledge to a structured practical assessment.

The project strengthened my understanding of how application weaknesses, inadequate document protection, and exposed backups can affect confidentiality.

Most importantly, it reinforced that effective penetration testing involves more than identifying vulnerabilities: it requires understanding their impact, verifying evidence, recommending remediation, and communicating findings responsibly.