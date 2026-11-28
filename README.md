# NetworkWalks Week 4 — Mediroza General Hospital
## Black-box penetration testing lab write-up

> **Lab / training environment only.** This repository documents an authorised, controlled NetworkWalks educational assessment. Do not reproduce these techniques against any system without explicit written permission and a defined scope.

**Target:** `https://medirozahospital.com`  
**Assessment type:** Black-box web application penetration test  
**Engagement duration in the supplied brief:** 5 days  
**Platform:** Kali Linux  
**Primary objectives:** discover exposed services and application weaknesses; access the three password-protected PDF reports; recover their passwords; investigate the information exposure and document the impact.

---

## Contents

- [1. Executive summary](#1-executive-summary)
- [2. Scope and rules of engagement](#2-scope-and-rules-of-engagement)
- [3. Lab environment and tools](#3-lab-environment-and-tools)
- [4. Methodology and findings](#4-methodology-and-findings)
  - [4.1 Reconnaissance and service enumeration](#41-reconnaissance-and-service-enumeration)
  - [4.2 Web technology and content discovery](#42-web-technology-and-content-discovery)
  - [4.3 Exposed database backup](#43-exposed-database-backup)
  - [4.4 Login testing and SQL error disclosure](#44-login-testing-and-sql-error-disclosure)
  - [4.5 Patient portal access and report retrieval](#45-patient-portal-access-and-report-retrieval)
  - [4.6 PDF encryption analysis and hash extraction](#46-pdf-encryption-analysis-and-hash-extraction)
  - [4.7 Password recovery — Reports 1 and 2](#47-password-recovery--reports-1-and-2)
  - [4.8 Password recovery — Report 3](#48-password-recovery--report-3)
  - [4.9 Verification and decryption](#49-verification-and-decryption)
  - [4.10 Further information exposure: staff and shareholders](#410-further-information-exposure-staff-and-shareholders)
- [5. Challenge answers / recovered results](#5-challenge-answers--recovered-results)
- [6. Findings and risk assessment](#6-findings-and-risk-assessment)
- [7. Remediation recommendations](#7-remediation-recommendations)
- [8. Lessons learned and operational considerations](#8-lessons-learned-and-operational-considerations)
- [9. Evidence index](#9-evidence-index)
- [10. Limitations and items requiring confirmation](#10-limitations-and-items-requiring-confirmation)

---

## 1. Executive summary

The assessment identified several security weaknesses in the supplied training target:

1. Network services were exposed on multiple ports and disclosed an externally reachable attack surface.
2. Web content discovery identified an exposed `/old/` directory containing a database backup file.
3. The backup contained employee and shareholder information, including salary-related records. This represents a significant confidentiality failure.
4. The patient portal displayed verbose SQL error information. Testing of the login workflow subsequently demonstrated an authentication bypass consistent with SQL injection.
5. Successful portal access exposed links to three encrypted laboratory-report PDFs.
6. The PDFs used Standard Security Handler revision 3 with 128-bit encryption. Password recovery succeeded for all three reports.
7. Hashcat's RockYou dictionary attempt did not recover Report 3. John the Ripper, using its PDF format and the same RockYou list, recovered it rapidly.

The findings demonstrate how weaknesses in access control, error handling, backup-file management, and password practices can combine to expose confidential information.

**Publication note:** This write-up deliberately does not reproduce patient identifiers, clinical results, national identity numbers, personal phone numbers, or the raw database dump. The screenshots supplied for this write-up have been selected and redacted accordingly. The recovered lab passwords are included as challenge answers; do not reuse them as real credentials.

---

## 2. Scope and rules of engagement

### In scope

- The training target supplied in the Week 4 brief: `medirozahospital.com`.
- Publicly reachable services and web application functionality on that target.
- The patient portal and its three linked encrypted PDF reports.
- Publicly exposed files and metadata relevant to the exercise.

### Out of scope / constraints

- Denial-of-service or stress testing.
- Social engineering or phishing.
- Testing unrelated domains, third-party systems, or infrastructure.
- Accessing, retaining, or publishing real patient information beyond what was required to validate the lab objective.
- Publishing raw credentials, session cookies, unredacted patient reports, or personal employee identifiers.

Testing should only be performed under the written authorisation and rules of engagement provided by the training provider. The screenshots identify this as a controlled educational project; retain the authorisation separately from the public repository.

---

## 3. Lab environment and tools

| Tool | Purpose |
|---|---|
| Kali Linux | Testing workstation |
| Nmap | Port and service enumeration |
| WhatWeb | Web technology fingerprinting |
| Gobuster | Directory/content discovery |
| `curl` | HTTP requests, response headers, session testing |
| Browser developer tools | Inspect application workflow and portal responses |
| ExifTool | PDF metadata and encryption inspection |
| `pdfinfo` | PDF properties (requires a password for encrypted files) |
| QPDF | Inspect PDF encryption and decrypt after password recovery |
| `strings` | Basic structural inspection of PDF objects |
| NetworkWalks Hash Calculator / Password Cracker | Training-platform PDF hash extraction and dictionary testing |
| Hashcat | PDF hash dictionary attack |
| John the Ripper | Independent PDF password recovery |
| pyHanko | Python dependency used by the installed `pdf2john.py` extractor |

### Working directory

The commands below assume the files are in `~/Downloads`:

```bash
cd ~/Downloads
```

Keep original evidence files unchanged. Work on copies when decrypting or transforming files.

---

## 4. Methodology and findings

### 4.1 Reconnaissance and service enumeration

**Objective:** identify the reachable host, exposed TCP services, and initial attack surface.

The initial scan identified the target IP as `199.188.201.16`. The top-50-port scan reported the following open services:

| Port | Service identified |
|---:|---|
| 21 | FTP |
| 25 | SMTP |
| 26 | rsftp (service identification from scan output) |
| 53 | DNS |
| 80 | HTTP |
| 110 | POP3 |
| 143 | IMAP |
| 443 | HTTPS |
| 465 | SMTPS |
| 587 | SMTP submission |
| 993 | IMAPS |
| 995 | POP3S |

A large number of other scanned ports were filtered. Port/service identification is a fingerprint, not proof that a service is vulnerable.

**Representative command:**

```bash
nmap -sV --top-ports 50 medirozahospital.com
```

- `nmap` starts the network scan.
- `-sV` asks Nmap to identify service versions where possible.
- `--top-ports 50` scans the 50 most common TCP ports.
- The hostname is the authorised target.

**What to record:** scan date, target, exact command, open ports, service/version strings, and any filtered ports. Avoid assuming a service is exploitable solely because its port is open.

**Evidence:** `02-initial-reconnaissance.png`, `03-port-enumeration.png`.

### 4.2 Web technology and content discovery

**Objective:** identify the web server/application technologies and discover unlinked or forgotten paths.

WhatWeb identified a LiteSpeed web server and PHP-based application indicators. Directory discovery identified application paths including:

- `/patient/`
- `/patient/reports/`
- `/patient/download.php`
- `/patient/login.php`
- `/patient/logout.php`
- `/patient/portal.php`
- `/old/`

The `/patient/reports/` path returned HTTP 403 when accessed without the required session. This is an access-control response; it does not establish that the underlying files are safely protected through every application route.

**Representative commands:**

```bash
whatweb https://medirozahospital.com
```

```bash
gobuster dir -u https://medirozahospital.com \
  -w /usr/share/wordlists/dirb/common.txt \
  -t 10
```

- `whatweb` fingerprints technologies and HTTP headers.
- `gobuster dir` tests candidate paths against the target.
- `-u` sets the target URL.
- `-w` supplies a wordlist.
- `-t` sets the number of concurrent workers.

Use a wordlist appropriate to the lab and keep request rates conservative. The command above is a reproducible example; retain the exact wordlist and options from your terminal history if they differ from this example.

**Evidence:** `04-web-fingerprinting-and-content-discovery.png`.

### 4.3 Exposed database backup

**Objective:** determine whether forgotten or backup files disclose sensitive information.

The `/old/` directory was browsable and exposed a file named:

```text
mediroza_db_backup_2019.sql
```

The SQL file was accessible without application authentication. Its header identified it as a database backup for the `mediroza_hr` database, generated on `2019-08-27`. The dump contained a `staff` table with employee records and salary-related fields, as well as shareholder records.

**Security impact:** a publicly accessible database backup bypasses the application's normal authentication and authorisation controls. Depending on its contents, it can expose personal information, employment information, salary data, business records, and information useful for further attacks.

**Safe evidence handling:** do not commit the raw `.sql` file to GitHub. Do not publish names, phone numbers, email addresses, national IDs, or a row-by-row employee salary listing. In a real engagement, store evidence in the approved encrypted evidence repository and disclose it only to authorised stakeholders.

**Evidence:** `05-exposed-backup-directory.png`. The screenshot demonstrates the exposed directory and backup filename; the raw dump is intentionally not included.

### 4.4 Login testing and SQL error disclosure

**Objective:** evaluate the patient portal's login handling and determine whether user input is safely processed.

The patient portal displayed a verbose MySQL error after a malformed test input. The error included SQL syntax context and echoed part of the supplied input. This disclosed implementation details and indicated that user-controlled input was reaching a database query without safe error handling.

The login workflow was then tested with a controlled SQL injection authentication-bypass input:

```text
admin' -- 
```

The test resulted in a redirect to `portal.php`, and the authenticated portal returned HTTP 200. This demonstrated that the login control could be bypassed in the lab environment.

**Why this matters:** an authentication bypass can expose data intended only for authenticated users. The visible SQL error is supporting evidence of unsafe query construction, while the successful transition into the portal is the stronger proof of impact.

**Illustrative HTTP workflow using curl:**

```bash
curl -i -c cookies.txt \
  -d "username=admin' -- &password=test" \
  https://medirozahospital.com/patient/login.php
```

Then, using the session cookie saved by curl:

```bash
curl -i -b cookies.txt \
  https://medirozahospital.com/patient/portal.php
```

- `-i` includes response headers.
- `-c cookies.txt` saves cookies returned by the server.
- `-b cookies.txt` sends the saved cookies on the next request.
- `-d` submits form data using POST.

**Important:** the exact field names and URL must match the observed form. The example reproduces the lab flow; do not use it against any system without authorisation. Never publish `cookies.txt`, PHP session identifiers, or other session tokens.

**Evidence:** `06-staff-login-test.png`, `07-patient-portal-sql-error.png`, `08-http-session-and-response.png`.

### 4.5 Patient portal access and report retrieval

After the successful login test, the portal listed three password-protected PDF reports and provided download links through the application's download endpoint. The files were saved locally for the password-recovery portion of the lab.

The three files used in the exercise were:

```text
patient_report_1.pdf
patient_report_2.pdf
patient_report_3.pdf
```

**Evidence handling:** the portal screenshot supplied with the lab includes patient-identifying details. The public copy of that screenshot has been redacted. The original reports must not be committed to this repository or hosted on GitHub Pages.

**Evidence:** `09-authenticated-portal-redacted.png`.

### 4.6 PDF encryption analysis and hash extraction

**Objective:** identify the PDF encryption scheme and obtain a password-verification hash suitable for offline recovery.

Initial inspection of Report 3:

```bash
pdfinfo patient_report_3.pdf
```

The command returned `Incorrect password` because the file was encrypted and no password had been supplied.

ExifTool provided the following useful properties:

```bash
exiftool -a -u -g1 patient_report_3.pdf
```

Observed:
- PDF version: 1.4
- Encryption: Standard V2.3 (128-bit)
- User access flags included printing, copying, annotation, form filling, and extraction permissions.

QPDF confirmed the encryption information:

```bash
qpdf --show-encryption patient_report_3.pdf
```

It reported revision `R = 3`, 128-bit encryption, and permission value `P = -4`. QPDF also reported that an incorrect password had been supplied; this is expected before successful decryption.

A basic structural check was also performed:

```bash
strings -n 5 patient_report_3.pdf | head -80
```

This displayed PDF object structure and encrypted metadata strings. The hexadecimal-looking metadata values were not plaintext password clues.

**Hash extraction:** the NetworkWalks Hash Calculator was used to extract a PDF hash in a Hashcat-compatible format. The hash itself is intentionally omitted from this public write-up.

**Evidence:** `10-networkwalks-pdf-hash-tool.png`, `11-pdf-hash-extraction-redacted.png`.

### 4.7 Password recovery — Reports 1 and 2

The NetworkWalks password-cracking tool was used to test the extracted PDF hashes against its built-in dictionary.

Recovered challenge answers:

| File | Result |
|---|---|
| `patient_report_1.pdf` | `123456` |
| `patient_report_2.pdf` | `password` |

The screenshots show successful recovery for each report. These are weak, commonly used passwords and illustrate why encrypting a document is not sufficient if the password is easily guessed.

**Evidence:** `12-report-one-password-recovery.png`, `13-report-two-password-recovery.png`.

### 4.8 Password recovery — Report 3

Report 3 required a different approach.

#### Attempt 1: Hashcat with RockYou

The PDF hash was saved as `report3.hash`. Hashcat mode `10500` was used for PDF 1.4–1.6 files:

```bash
hashcat -m 10500 -a 0 --self-test-disable \
  report3.hash /usr/share/wordlists/rockyou.txt
```

- `-m 10500` selects the PDF 1.4–1.6 (Acrobat 5–8) hash mode.
- `-a 0` selects a straight/dictionary attack.
- `--self-test-disable` was used because the installed PoCL/OpenCL CPU environment failed Hashcat's kernel self-test.
- The final argument is the RockYou wordlist.

The attack tested the complete 14,344,392-candidate wordlist and recovered `0/1` hashes. This was a completed unsuccessful dictionary attempt, not proof that the password was uncrackable.

A rules-based Hashcat attempt using `best64.rule` was considered but was not needed after John the Ripper recovered the password.

#### Attempt 2: John the Ripper

The `pdf2john.py` extractor initially failed because `pyHanko` was missing from the system Python environment.

Installing Python packages directly into Kali's externally managed system Python was avoided. An isolated virtual environment was created instead:

```bash
python3 -m venv ~/pdfcrack-env
```

Install the required dependency inside that environment:

```bash
~/pdfcrack-env/bin/pip install pyHanko
```

The first retry still used the system `python3` interpreter and therefore continued to report that pyHanko was missing. The successful command explicitly used the virtual-environment interpreter:

```bash
~/pdfcrack-env/bin/python \
  /usr/share/john/pdf2john.py \
  patient_report_3.pdf > report3-john.hash
```

The extracted file was checked:

```bash
wc -c report3-john.hash
```

It contained 230 bytes.

John the Ripper was then run with its PDF format:

```bash
john --format=PDF \
  --wordlist=/usr/share/wordlists/rockyou.txt \
  report3-john.hash
```

John reported one password hash cracked. The result was confirmed with:

```bash
john --show --format=PDF report3-john.hash
```

**Recovered Report 3 password:** `!@#$%^&`

John completed this attempt in approximately two seconds on the recorded Kali environment. This is a useful reminder that different cracking implementations can behave differently; a failed attempt with one tool does not establish that another tool will fail.

**Evidence:** `14-john-the-ripper-success-redacted.png`.

### 4.9 Verification and decryption

After recovery, verify that the password actually opens the PDF. Do not rely only on the cracking tool's success message.

For Report 3:

```bash
qpdf --password='!@#$%^&' \
  --decrypt patient_report_3.pdf \
  patient_report_3_unlocked.pdf
```

Then inspect the decrypted copy:

```bash
pdfinfo patient_report_3_unlocked.pdf
```

Extract text for local review:

```bash
pdftotext patient_report_3_unlocked.pdf -
```

Repeat with the corresponding recovered passwords for Reports 1 and 2 if verification has not already been recorded. Keep decrypted copies private and out of the public repository.

### 4.10 Further information exposure: staff and shareholders

The publicly accessible SQL backup exposed a staff table and shareholder-related records. The assessment notes recorded the following aggregate figures from the dump:

| Measure | Observed value |
|---|---:|
| Staff records | 30 |
| Monthly payroll total | 2,027,000 |
| Average monthly salary | 67,566.67 |
| Highest monthly salary | 160,000 |
| Lowest monthly salary | 19,000 |
| Annualised payroll total | 24,324,000 |
| Shareholder records | 10 |
| Total shares represented | 1,000,000 |
| Ownership represented | 100% |

The dump's currency context should be confirmed from the source application/database before adding a currency symbol to these figures.

**Data-quality observation:** the backup header indicated generation on 27 August 2019, while at least one staff record had a start date in February 2020. This date inconsistency should be recorded as an observation, not treated as proof of tampering without further validation.

**Shareholder limitation:** the available evidence supports the count of 10 shareholder records, 1,000,000 total shares, and 100% represented ownership. It does not provide a verified per-shareholder allocation in this public write-up. Do not infer equal ownership or invent names/percentages. Add the verified breakdown only if the original authorised lab evidence confirms it.

---

## 5. Challenge answers / recovered results

| Requirement | Result |
|---|---|
| Identify exposed database backup | `/old/mediroza_db_backup_2019.sql` |
| Demonstrate patient portal authentication weakness | SQL injection authentication bypass demonstrated |
| Retrieve the three encrypted PDF reports | Completed |
| Recover Report 1 password | `123456` |
| Recover Report 2 password | `password` |
| Recover Report 3 password | `!@#$%^&` |
| Identify staff salary exposure | 30 staff records; aggregate figures documented above |
| Identify shareholder exposure | 10 shareholder records; 1,000,000 shares / 100% represented |
| Produce final professional assessment | To be completed as the final report deliverable |

---

## 6. Findings and risk assessment

The ratings below are suggested lab-report ratings based on the observed impact. A formal client report should confirm them against the organisation's risk methodology and business context.

| ID | Finding | Suggested severity | Rationale |
|---|---|---|---|
| F-01 | SQL injection / authentication bypass in patient portal | Critical | Unauthenticated access to a restricted portal and its report links |
| F-02 | Publicly accessible database backup | Critical | Direct exposure of staff and shareholder information outside application controls |
| F-03 | Weak passwords protecting confidential PDFs | High | All three PDF passwords were recovered; two were common dictionary passwords and the third was recovered with John |
| F-04 | Verbose SQL error disclosure | Medium | Reveals database technology and query-processing details useful for further testing |
| F-05 | Directory listing / backup hygiene weakness | High | Makes sensitive backup material discoverable and downloadable |
| F-06 | Multiple externally reachable services | Informational / context-dependent | Expands attack surface; service exposure alone is not proof of a vulnerability |

Severity should reflect likelihood, impact, data sensitivity, exploitability, and compensating controls. Do not present the suggested ratings as a certified risk score.

---

## 7. Remediation recommendations

### SQL injection and authentication bypass
- Use parameterised queries or prepared statements for every database operation.
- Do not concatenate user input into SQL statements.
- Apply server-side authentication and authorisation checks to every protected route and download endpoint.
- Add regression tests for malformed input and common SQL injection patterns.
- Use a least-privilege database account.

### Public backup exposure
- Remove database backups from the web document root.
- Deny web-server access to backup, archive, dump, and temporary file extensions.
- Store backups in private, access-controlled storage.
- Encrypt backups at rest and restrict decryption keys.
- Establish backup retention, rotation, and secure deletion procedures.
- Review web-server access logs for prior access to exposed backup files.

### PDF password protection
- Do not use common or predictable passwords.
- Prefer managed document access controls and strong, unique, randomly generated secrets where password-based encryption is required.
- Deliver passwords through a separate secure channel.
- Consider whether sensitive reports should be accessible through authenticated portals rather than downloadable files protected only by weak passwords.
- Test the effective security of document encryption and password policies.

### Error handling
- Return generic error messages to end users.
- Log detailed database errors securely on the server.
- Disable production debug output and ensure stack traces and SQL statements are not disclosed.

### Directory listing and service exposure
- Disable directory indexing unless explicitly required.
- Remove obsolete directories and files.
- Restrict administrative and mail services to required networks and hosts.
- Patch and harden exposed services; monitor them and periodically review external attack surface.

### Data protection and incident response
- Treat the exposed backup as a potential data disclosure incident.
- Determine what information was accessible, for how long, and whether it was downloaded.
- Follow applicable privacy, contractual, and regulatory notification requirements.
- Rotate credentials and secrets that may have been exposed.
- Preserve logs and evidence under an approved chain-of-custody process.

---

## 8. Lessons learned and operational considerations

1. **A filtered directory is not proof of safe file handling.** A direct download endpoint may still expose files if authorisation is not checked correctly.
2. **Verbose errors are useful evidence, not the complete exploit.** The successful authenticated response demonstrated the actual impact.
3. **Backups must be treated as sensitive production data.** A forgotten SQL dump can bypass the entire application security model.
4. **Encrypted PDFs can still be weakly protected.** Encryption strength and password strength are separate considerations.
5. **A failed dictionary attack is not a failed assessment.** Hashcat exhausted RockYou without a match; John the Ripper subsequently recovered the password.
6. **Python environment isolation matters on Kali.** Use a virtual environment for packages such as pyHanko rather than forcing installation into the externally managed system interpreter.
7. **Verify decryption.** A recovered password should be validated by opening or decrypting a copy of the original file.
8. **Protect evidence.** Do not publish patient PDFs, database dumps, session cookies, hashes, or personally identifying data in a public repository.
9. **Keep exact notes.** Record tool versions, exact commands, timestamps, target scope, output, and any deviations from the planned methodology.

---

## 9. Evidence index

Place the PNG screenshots in the **repository root**, alongside `README.md` and `index.html`. No `screenshots/` or `assets/` folder is required.

| Evidence file | What it demonstrates |
|---|---|
| `01-project-overview.png` | Week 4 project and target context |
| `02-initial-reconnaissance.png` | Initial reconnaissance activity |
| `03-port-enumeration.png` | Nmap service enumeration |
| `04-web-fingerprinting-and-content-discovery.png` | Web fingerprinting and content discovery |
| `05-exposed-backup-directory.png` | Public `/old/` directory and SQL backup filename |
| `06-staff-login-test.png` | Login form testing |
| `07-patient-portal-sql-error.png` | Verbose SQL error disclosure |
| `08-http-session-and-response.png` | HTTP request/response and session workflow |
| `09-authenticated-portal-redacted.png` | Authenticated portal access; patient details redacted |
| `10-networkwalks-pdf-hash-tool.png` | NetworkWalks PDF hash extraction tool |
| `11-pdf-hash-extraction-redacted.png` | Hash extraction result; hash redacted |
| `12-report-one-password-recovery.png` | Report 1 password recovery |
| `13-report-two-password-recovery.png` | Report 2 password recovery |
| `14-john-the-ripper-success-redacted.png` | John the Ripper recovery result; hash material redacted |

The source screenshot PDF is retained separately by the author. Only selected and sanitised screenshots belong in this public repository.

---

## 10. Limitations and items requiring confirmation

- Confirm the exact versions of Nmap, WhatWeb, Gobuster, Hashcat, John the Ripper, QPDF, and ExifTool from the assessment workstation before publishing a final version.
- The Gobuster command shown is a reproducible example; replace it with the exact command from shell history if different.
- Confirm the currency context of the salary figures before using a currency symbol.
- Add per-shareholder names and allocations only if they are verified from authorised source evidence and approved for disclosure. This public write-up intentionally avoids personal identifiers.
- The available evidence establishes the exposed backup and its aggregate data, but does not establish whether an unauthorised third party accessed or downloaded it before the test.
- The final PDF decryption commands should be run and their success recorded for all three reports if not already captured in the lab notes.

---

## Disclaimer

This repository is a learning record for an authorised NetworkWalks training exercise. It is not an assertion that the named organisation has been independently assessed outside that exercise. All testing must remain within written authorisation and the agreed scope.
