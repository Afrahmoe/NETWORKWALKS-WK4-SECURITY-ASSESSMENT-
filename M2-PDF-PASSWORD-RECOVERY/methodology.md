# M2 – Methodology

## 1. Objective

The objective of Milestone 2 was to analyze the encryption protecting all three PDF documents retrieved during M1 and recover their passwords.

The assignment required examining each document independently and selecting suitable password-recovery techniques.

## 2. Testing Environment

- Operating System: Kali Linux
- Working Directory: `~/Mediroza-Pentest`
- Python Environment: `pdf-cracker-venv`
- Password Recovery Tool: Hashcat 7.1.2
- Wordlist: RockYou

## 3. Initial Document Examination

The three downloaded PDF files were identified and examined individually.

The `pdfinfo` utility was used to inspect document properties, including:

- PDF version.
- Encryption status.
- Page count.
- Document metadata.
- Encryption permissions.

All three documents were confirmed to be encrypted.

## 4. Password Recovery – PDF 1 and PDF 2

The first two documents were examined using the password-cracking and hash-calculation tools provided during the internship.

The password recovery process was successful for both documents.

Their contents were subsequently verified using PDF inspection utilities.

## 5. Password Recovery – PDF 3

The third document required an alternative approach.

Initial attempts using Johnny did not recover its password.

The investigation then moved to Hashcat.

### Dependency Preparation

The available `pdf2john.py` utility was located under the John the Ripper installation directory.

The initial execution reported a missing pyHanko dependency.

Kali Linux prevented installation through the system-managed Python environment.

A dedicated Python virtual environment was therefore used to install the required dependency without modifying the system Python installation.

### Hash Extraction

The PDF hash was extracted and prepared in a format suitable for Hashcat.

The extracted hash was stored in a local working file.

### Hashcat Configuration

The PDF format was identified as compatible with Hashcat mode 10500.

A dictionary attack was selected using the RockYou wordlist.

### Recovery Verification

Hashcat successfully recovered the third PDF password.

The result was subsequently verified using `pdfinfo`, `pdftotext`, and `qpdf`.

## 6. Document Content Verification

After recovering the passwords, the documents were examined to verify successful access.

The third PDF was confirmed to contain a pathology laboratory report.

Its metadata and encryption properties were also examined.

Confidential patient information is intentionally excluded from this repository.

## 7. Evidence Collection

Sanitized screenshots document:

- Hash calculator usage.
- Password recovery for PDFs 1 and 2.
- Hashcat version and configuration.
- Successful recovery of PDF 3.

## 8. Limitations

The successful recovery of a password demonstrates weakness against the tested recovery approach. It does not independently establish that every possible encryption implementation or password would be vulnerable.

## Conclusion

All three PDF passwords were successfully recovered.

The third document required an alternative tool and dictionary-based approach after the initial Johnny attempts were unsuccessful.

This milestone demonstrated the importance of understanding file encryption formats and adapting recovery techniques when an initial approach fails.