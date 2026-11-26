# M2 – Tools and Commands

## Overview

This document describes the tools used during the PDF password-recovery assessment and explains their roles in the investigation.

Sensitive password values and complete hash strings are intentionally excluded.

## 1. pdfinfo

**Purpose:** Inspect PDF properties and encryption status.

Example:

```bash
pdfinfo patient_report_3.pdf
```

With a recovered password:

```bash
pdfinfo -upw '<RECOVERED_PASSWORD>' patient_report_3.pdf
```

Information inspected included PDF version, encryption status, page count, and document metadata.

## 2. pdf2john.py

**Purpose:** Extract password hashes from supported PDF documents for password-recovery analysis.

The utility was located at:

```text
/usr/share/john/pdf2john.py
```

Example:

```bash
python3 /usr/share/john/pdf2john.py patient_report_3.pdf > pdf3.hash
```

The resulting hash was prepared for the appropriate password-recovery tool.

## 3. Python Virtual Environment

**Purpose:** Install the missing Python dependency without modifying Kali Linux's system-managed Python environment.

Example:

```bash
python3 -m venv pdf-cracker-venv
```

Activate:

```bash
source pdf-cracker-venv/bin/activate
```

Install the required dependency:

```bash
pip install pyhanko
```

The virtual environment was used because Kali Linux restricts direct installation of externally managed Python packages.

## 4. Hashcat

**Purpose:** Perform dictionary-based password recovery.

Version:

```bash
hashcat --version
```

The third PDF used mode 10500, corresponding to PDF 1.4–1.6 (Acrobat 5–8).

Dictionary attack command structure:

```bash
hashcat -m 10500 -a 0 <HASH_FILE> <WORDLIST>
```

The assessment used the RockYou wordlist.

To display previously recovered results:

```bash
hashcat -m 10500 <HASH_FILE> --show
```

The third document was successfully recovered.

## 5. John the Ripper / Johnny

**Purpose:** Initial password-recovery attempts.

Johnny was used during the investigation of the third PDF.

The initial attempt did not recover the password, which led to selecting Hashcat as an alternative.

## 6. Hash Calculator

**Purpose:** Calculate and examine hash values as part of the initial PDF password-recovery workflow.

The tool was used during the examination of the first two documents.

## 7. pdftotext

**Purpose:** Extract readable text from an accessible PDF.

Example:

```bash
pdftotext -upw '<RECOVERED_PASSWORD>' patient_report_3.pdf -
```

This was used to verify that the recovered password permitted document-content extraction.

## 8. qpdf

**Purpose:** Inspect PDF encryption and document structure.

Example:

```bash
qpdf --password='<RECOVERED_PASSWORD>' --check patient_report_3.pdf
```

The command was used to verify that the supplied password was accepted and inspect the document's encryption properties.

## 9. ExifTool

**Purpose:** Examine available PDF metadata.

Example:

```bash
exiftool -a -u -g1 patient_report_3.pdf
```

The initial examination indicated that the document was password-protected.

## 10. Tool Selection Lessons

The investigation demonstrated that:

- Password-recovery tools have different supported formats.
- Hash extraction is an important preparation step.
- Selecting the correct Hashcat mode is essential.
- A dedicated Python virtual environment helps maintain a clean testing environment.
- Verification is necessary after a password has been recovered.

## Security Note

These commands are documented for the authorized educational assessment. No original password hashes, recovered passwords, patient documents, or confidential records are included in this repository.