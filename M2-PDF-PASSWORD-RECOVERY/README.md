# M2 – Data Extraction: PDF Password Recovery

## Overview

The objective of Milestone 2 was to analyze the encryption protecting the three PDF documents retrieved during M1 and recover their passwords.

The exercise demonstrated the importance of evaluating password strength and selecting appropriate tools for different recovery scenarios.

## 1. Documents Examined

Three encrypted pathology laboratory reports were examined.

For confidentiality, patient names, identifiers, medical information, original PDFs, and recovered passwords are excluded from this repository.

## 2. Tools Used

| Tool                          | Purpose                                    |
| ----------------------------- | ------------------------------------------ |
| NetworkWalks Password Cracker | Initial password recovery attempts         |
| Hash Calculator               | Hash analysis and preparation              |
| John the Ripper               | Password recovery                          |
| Johnny                        | Graphical interface for John the Ripper    |
| pdf2john.py                   | PDF hash extraction                        |
| Hashcat 7.1.2                 | Dictionary-based password recovery         |
| RockYou                       | Password wordlist                          |
| pdfinfo                       | PDF properties inspection                  |
| qpdf                          | PDF encryption and structural verification |

## 3. Methodology

### PDF 1 and PDF 2

The first two documents were examined using the password recovery tools provided during the internship.

Their passwords were successfully recovered.

### PDF 3

Initial attempts using Johnny did not recover the third document's password.

An alternative approach was then selected.

The investigation involved:

1. Locating the PDF hash extraction utility.
2. Preparing a Python virtual environment.
3. Installing the required pyHanko dependency.
4. Extracting the PDF password hash.
5. Identifying the appropriate Hashcat format.
6. Selecting Hashcat mode 10500 for the PDF 1.4–1.6 format.
7. Performing a dictionary attack using RockYou.

## 4. Results

| Document | Recovery method    | Result    |
| -------- | ------------------ | --------- |
| PDF 1    | NetworkWalks tools | Recovered |
| PDF 2    | NetworkWalks tools | Recovered |
| PDF 3    | Hashcat 7.1.2      | Recovered |

For PDF 3, Hashcat reported:

- Hash mode: 10500.
- Attack type: Dictionary.
- Wordlist: RockYou.
- Hashes recovered: 1/1.
- Reported recovery time: approximately 3 seconds.

The successful result was subsequently verified using PDF inspection tools.

## 5. Security Impact

The successful recovery of all three PDF passwords demonstrates that the documents' password protection was insufficient to resist the tested password-recovery techniques.

A person obtaining the encrypted files could potentially recover their passwords and access confidential information.

## 6. Recommendations

- Enforce strong, randomly generated passwords.
- Avoid common or predictable password patterns.
- Use modern encryption standards.
- Apply access controls to confidential documents.
- Review password-protection practices periodically.

## 7. Evidence

Sanitized screenshots of the recovery process are available in the `evidence/` directory.

No original hashes, passwords, patient documents, or medical information are included.

## Conclusion

Milestone 2 successfully recovered the passwords of all three encrypted PDF documents.

When the initial recovery approach failed for the third document, an alternative tool and method were selected, demonstrating the importance of adapting the technical approach to the problem.
