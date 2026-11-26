# M3 – Impact and Remediation

## 1. Finding Overview

**Finding:** Publicly Accessible Historical Database Backup

**Affected Resource:** `/old/mediroza_db_backup_2019.sql`

**Category:** Sensitive Information Disclosure / Security Misconfiguration

**Proposed Severity:** Critical (subject to formal risk validation)

**Status:** Confirmed during the authorized assessment.

## 2. Security Impact

The public exposure of a historical database backup creates a serious confidentiality risk.

The assessment confirmed that the exposed backup contained employee salary information and shareholder details.

### 2.1 Employee Information Exposure

Unauthorized access to employee salary information could result in:

- Employee privacy violations.
- Disclosure of confidential compensation information.
- Potential misuse of organizational employment information.
- Reputational damage to the hospital.

### 2.2 Shareholder Information Exposure

Exposure of shareholder details could result in:

- Disclosure of confidential ownership-related information.
- Privacy and confidentiality concerns.
- Potential misuse of organizational information.
- Damage to stakeholder trust.

### 2.3 Broader Organizational Risks

Depending on the contents of the backup, additional risks could include exposure of application configuration, user account information, and authentication-related data.

These additional categories should not be treated as confirmed unless separately verified.

## 3. Root Cause

The primary security weakness was the availability of a historical database backup within a publicly accessible web directory.

Database backups should be stored in protected locations and should not be served directly by a public-facing web server.

## 4. Recommended Remediation

### Priority 1: Remove Public Access

- Immediately restrict access to the exposed backup.
- Remove the file from the publicly accessible directory.
- Verify that the resource is no longer accessible without authorization.
- Review other historical backup files.

### Priority 2: Secure Backup Storage

- Store database backups outside the website document root.
- Restrict access to authorized administrators.
- Implement secure backup management procedures.
- Encrypt backups at rest.

### Priority 3: Investigate Potential Exposure

- Review web server access logs.
- Determine whether the backup was previously accessed or downloaded.
- Assess the scope of potentially exposed information.
- Follow applicable incident-response and notification requirements.

### Priority 4: Credential Protection

If the backup contains credentials or authentication-related secrets:

- Rotate affected credentials.
- Invalidate compromised sessions where applicable.
- Review privileged account access.
- Check for suspicious authentication activity.

### Priority 5: Prevent Future Exposure

- Disable unnecessary directory listing.
- Review public web directories regularly.
- Implement automated checks for backup files in the web root.
- Establish secure backup retention and disposal policies.
- Include backup exposure checks in future security assessments.

## 5. Recommended Validation

After remediation, the organization should verify that:

1. The exposed backup is no longer publicly accessible.
2. Other backup files are not exposed.
3. Directory indexing is appropriately restricted.
4. Backup storage permissions are correctly configured.
5. Relevant credentials have been reviewed and rotated where necessary.
6. Access logs have been reviewed for suspicious activity.

## 6. Risk Assessment

The finding is classified as Critical provisionally because an unauthenticated public resource exposed sensitive organizational information across multiple categories.

The final severity should be confirmed using the organization's risk-rating methodology and the actual exposure scope.

## Conclusion

The exposed historical database backup represents a significant confidentiality risk.

Removing public access, securing backup storage, investigating potential access, and implementing preventive controls are essential to reducing the risk of future exposure.