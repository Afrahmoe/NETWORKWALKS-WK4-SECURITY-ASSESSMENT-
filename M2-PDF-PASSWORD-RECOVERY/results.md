# M2 – Password Recovery Results

## 1. Overview

This document records the outcomes of the password-recovery assessment performed against the three encrypted PDF documents retrieved during M1.

All three documents were successfully accessed after password recovery.

No recovered passwords, original hashes, or confidential patient information are included.

## 2. Summary of Results

| Document | Initial Approach | Final Result |
|---|---|---|
| PDF 1 | NetworkWalks password-cracking tools | Recovered |
| PDF 2 | NetworkWalks password-cracking tools | Recovered |
| PDF 3 | Johnny, followed by Hashcat | Recovered |

## 3. PDF 1

**Result:** Successful password recovery.

The password was recovered using the password-recovery tools provided during the internship.

The document was subsequently opened and inspected.

## 4. PDF 2

**Result:** Successful password recovery.

The password was recovered using the internship password-recovery tools.

The document was subsequently opened and inspected.

## 5. PDF 3

**Result:** Successful password recovery.

### Initial Attempt

Johnny was used during the initial recovery attempt, but the password was not recovered.

### Alternative Approach

Hashcat 7.1.2 was selected for a dictionary-based attack.

The extracted PDF hash was identified as compatible with mode 10500.

The RockYou wordlist was used as the dictionary source.

### Hashcat Output Summary

| Parameter | Result |
|---|---|
| Hashcat version | 7.1.2 |
| Hash mode | 10500 |
| Attack mode | Dictionary (0) |
| Wordlist | RockYou |
| Hashes recovered | 1/1 |
| Recovery status | Cracked |
| Reported recovery time | Approximately 3 seconds |

The recovered password was subsequently accepted by PDF inspection utilities.

## 6. Verification

The following utilities were used to verify access and inspect PDF properties:

- `pdfinfo`
- `pdftotext`
- `qpdf`

The third document was successfully inspected after password recovery.

Its contents were confirmed to be a pathology laboratory report.

## 7. Key Observations

- Different documents may require different password-recovery approaches.
- An unsuccessful attempt with one tool does not establish that a password is unrecoverable.
- Correct hash-format identification is important when configuring Hashcat.
- Dictionary attacks can recover passwords that appear in the selected wordlist.
- Successful password recovery demonstrates the importance of strong and unique document passwords.

## 8. Conclusion

The M2 objective was completed successfully.

All three encrypted PDF documents were recovered and verified, demonstrating the practical importance of password strength and appropriate document-protection mechanisms.