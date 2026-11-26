# M3 – Discovery of Sensitive Database Exposure

## 1. Objective

The objective of Milestone 3 was to analyze information gathered during the previous milestones and identify the critical data exposure required by the assignment.

The specific objectives were to identify hospital employee salary information and shareholder details.

## 2. Initial Reconnaissance Clue

During M1, the publicly accessible `robots.txt` file revealed three directory paths:

```text
/patient/
/staff/
/old/
```

The `/patient/` directory was investigated during the initial-access milestone.

The `/old/` directory remained an additional reconnaissance lead.

## 3. Discovery Process

During further investigation, the `/old/` directory was accessed and its directory listing was observed.

The listing revealed a historical database backup named:

```text
mediroza_db_backup_2019.sql
```

The discovery connected an earlier reconnaissance observation to a potentially significant information disclosure.

## 4. Public Accessibility

The identified SQL backup was accessible through a publicly reachable URL without an authentication requirement.

This represented a serious concern because database backup files may contain information that should never be exposed through a public web directory.

## 5. Information Identified

During the authorized assessment, examination of the backup confirmed the presence of:

- Employee salary information.
- Hospital shareholder details.
- Other sensitive organizational information.

The original database, personal records, salary values, and shareholder identities are excluded from this repository.

## 6. Relationship to Previous Findings

The discovery followed this investigation sequence:

1. Initial reconnaissance identified `robots.txt`.
2. The file disclosed the `/old/` directory.
3. Further investigation identified a directory listing.
4. The listing revealed the historical SQL backup.
5. Examination confirmed sensitive organizational information.

This demonstrates how an initial information-gathering observation can lead to the identification of a more serious security exposure.

## 7. Evidence

Sanitized evidence should include:

- The earlier reconnaissance observation identifying `/old/`.
- The directory listing showing the backup filename.
- Public accessibility verification.
- Redacted confirmation of the sensitive information categories.

No actual confidential database records or complete backup contents are reproduced.

## Conclusion

M3 identified a publicly accessible historical database backup containing sensitive organizational information, including employee salary information and shareholder details.

The finding completed the main data-exposure objectives of the Week 4 assignment.