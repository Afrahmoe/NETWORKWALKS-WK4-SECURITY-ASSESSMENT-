# M1 – Security Findings

## Finding F-01: SQL Injection in Patient Authentication

**Category:** Injection – SQL Injection  
**Affected Endpoint:** `/patient/login.php`  
**Status:** Confirmed  
**Severity:** High (provisional)

### Initial Observation

During initial reconnaissance, the patient login page returned a database-related error when SQL-related input was submitted.

This suggested that user-supplied input might be reaching a database query without appropriate handling.

At that stage, SQL injection was suspected, but authentication bypass had not yet been established.

### Confirmation

During subsequent authorized testing, an SQL injection authentication bypass was successfully demonstrated.

The result was access to the restricted patient portal without valid patient credentials.

### Observed Impact

The patient portal displayed three encrypted pathology laboratory reports available for download.

This demonstrated that the authentication weakness could expose confidential patient documents.

### Evidence

- `Redacted-database-error.png`
- `Sanitized-login-demonstration.png`
- `Redacted-patient-portal.png`

### Risk

An attacker could potentially bypass authentication and access restricted patient information.

### Recommendations

1. Use parameterized SQL queries and prepared statements.
2. Validate and safely handle all user-supplied input.
3. Avoid constructing SQL statements through string concatenation.
4. Return generic authentication errors instead of database error messages.
5. Implement appropriate authentication and authorization controls.
6. Conduct security testing after remediation.

---

## Finding F-02: Patient Session Cookie Configuration

**Affected Endpoint:** `/patient/login.php`  
**Status:** Configuration requires further verification  
**Severity:** Informational / potential security weakness

### Observation

The initial HTTP response showed a PHP session cookie with the `Secure` attribute.

The `HttpOnly` and `SameSite` attributes were not observed in the captured response.

### Potential Impact

If these attributes are not configured elsewhere, the session cookie may have reduced protection against certain client-side and cross-site attacks.

### Recommendations

Configure session cookies with appropriate `Secure`, `HttpOnly`, and `SameSite` attributes.

This observation is not treated as a confirmed exploitable vulnerability.

---

## Finding F-03: Public Directory Information Disclosure

**Affected Resource:** `/robots.txt`  
**Status:** Confirmed informational observation  
**Severity:** Informational

### Observation

The publicly accessible `robots.txt` file identified the following paths:

- `/patient/`
- `/staff/`
- `/old/`

These entries revealed aspects of the application's directory structure.

### Security Impact

The information could assist reconnaissance by revealing potentially interesting application locations.

However, robots.txt is not an access-control mechanism, and the presence of these entries alone does not establish unauthorized access.

### Recommendations

Avoid unnecessarily disclosing sensitive internal paths in public crawler directives. Enforce access controls independently of robots.txt.

---

## Finding F-04: Publicly Accessible Historical Database Backup

**Affected Resource:** `/old/mediroza_db_backup_2019.sql`  
**Status:** Confirmed during M3  
**Severity:** Critical (provisional)

### Description

During M1 reconnaissance, `/old/` was identified through robots.txt.

Further investigation during M3 revealed a historical SQL database backup within this directory.

The backup was publicly accessible without authentication.

Examination confirmed that it contained sensitive organizational information, including employee salary information and shareholder details.

### Impact

Unauthorized access to the backup could expose confidential organizational records and create significant privacy and business risks.

### Recommendations

- Remove database backups from public web directories.
- Store backups outside the document root.
- Restrict backup access through appropriate authorization.
- Encrypt backups at rest.
- Review server access logs.
- Rotate credentials if any were exposed.

### Evidence

Sanitized evidence should document the discovery path, public accessibility, and exposed information categories without displaying actual confidential records.

---

## Assessment Note

The findings represent different stages of the investigation. F-01 and F-04 are confirmed security exposures. F-02 requires further configuration verification, while F-03 is an informational reconnaissance observation.