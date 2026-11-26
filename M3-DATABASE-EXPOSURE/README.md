# M3 – Critical Data Exposure: Publicly Accessible Database Backup

## Overview

The objective of Milestone 3 was to analyze information collected during the previous milestones and identify sensitive organizational data exposed on the target server.

The assignment specifically required identifying hospital employee salaries and shareholder details.

## 1. Discovery Path

During initial reconnaissance, the publicly accessible `robots.txt` file revealed three disallowed paths:

- `/patient/`
- `/staff/`
- `/old/`

The `/patient/` directory was investigated during M1.

During further investigation of the `/old/` directory, a publicly accessible historical database backup was identified.

**Discovered resource:**

`mediroza_db_backup_2019.sql`

## 2. Exposure Verification

The database backup was publicly accessible without an authentication requirement.

During the authorized assessment, examination of the backup confirmed the presence of sensitive organizational information.

The identified categories included:

- Hospital employee salary information.
- Hospital shareholder details.

Actual employee records, salary values, shareholder identities, and other confidential database contents are intentionally excluded from this repository.

## 3. Security Impact

Public exposure of a database backup can result in significant confidentiality risks.

Potential consequences include:

- Unauthorized disclosure of employee compensation information.
- Exposure of shareholder information.
- Organizational privacy and confidentiality breaches.
- Further compromise if sensitive credentials or application data are included in the backup.

## 4. Vulnerability Classification

**Finding:** Publicly Accessible Database Backup

**Category:** Sensitive Information Disclosure / Security Misconfiguration

**Proposed severity:** Critical, subject to formal risk validation.

The exposure of sensitive organizational records through an unauthenticated public resource represents a serious confidentiality concern.

## 5. Recommendations

- Remove database backups from publicly accessible directories.
- Store backups outside the web server document root.
- Enforce authentication and strict access controls.
- Encrypt backups at rest.
- Review historical backup files for additional exposure.
- Audit access logs to identify possible unauthorized downloads.
- Rotate credentials if sensitive authentication information was included.

## 6. Evidence

Sanitized evidence should document:

- Discovery of the `/old/` directory.
- Identification of the historical backup filename.
- Public accessibility verification.
- Redacted confirmation of the exposed information categories.

No database backup, database dump, employee records, shareholder details, or sensitive personal information is included.

## Conclusion

Milestone 3 identified a publicly accessible historical database backup containing sensitive organizational information.

The discovery followed the reconnaissance lead identified through `robots.txt`, demonstrating how seemingly minor information disclosures can contribute to the discovery of more significant security weaknesses.
