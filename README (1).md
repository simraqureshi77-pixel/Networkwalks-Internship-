# Mediroza Hospital -- Patient Portal Vulnerability Assessment

![Security
Assessment](https://img.shields.io/badge/Project-Security%20Assessment-blue)
![Critical Finding](https://img.shields.io/badge/Critical-1-red) ![High
Finding](https://img.shields.io/badge/High-1-orange) ![Informational
Finding](https://img.shields.io/badge/Informational-1-lightgrey)

A web application and document security assessment of the Mediroza
Hospital patient portal, completed as part of the **NetworkWalks
Cybersecurity Internship**.

> **Publication note:** This repository README is a sanitized project
> summary. Do not publish the original confidential report, patient
> records, recovered passwords, report PDFs, screenshots containing
> personal or medical information, or other sensitive evidence in a
> public repository.

## Project Overview

The assessment reviewed the Mediroza Hospital patient portal, with a
focus on the patient lab-report workflow and the security of
password-protected PDF pathology reports.

The review identified weaknesses in PDF password protection that allowed
all three sampled reports to be decrypted using a common-password
dictionary. The resulting documents contained Protected Health
Information (PHI). A possible SQL injection issue was also noted in the
login form, but it was **not confirmed**.

**Assessment date:** November 26, 2026\
**Prepared by:** Simra Akbar\
**Program:** NetworkWalks Cybersecurity Internship\
**Assessment type:** Web Application & Document Security Assessment\
**Target recorded in report:** `medirozahospital.com` -- Patient Portal

## Objectives

-   Review the patient portal's lab-report access and
    document-protection workflow.
-   Assess the strength of password protection applied to downloaded PDF
    reports.
-   Determine the potential confidentiality impact of weak document
    passwords.
-   Record input-handling observations from the portal login form.
-   Recommend practical security improvements.

## Scope and Methodology

The assessment covered the patient portal's **My lab reports** page,
three available encrypted PDF lab reports, and an initial input-handling
observation on the login form.

The report describes the following workflow:

1.  Review the patient portal interface and obtain the three available
    encrypted sample reports.
2.  Use `pdf2john` to extract password hashes from the PDFs.
3.  Use `hashcat` in PDF mode against the `rockyou.txt` dictionary to
    assess password strength.
4.  Open the recovered sample documents to verify the type of
    information exposed.
5.  Enter a basic SQL-injection-style test string into the login
    username field and record the observation.

**Test environment:** Kali Linux\
**Tools:** `pdf2john`, `hashcat`, and the `rockyou.txt` wordlist.

The report states that the recovered documents were used only to confirm
impact and that no data was exfiltrated or distributed outside the
assessment.

## Findings Summary

  -----------------------------------------------------------------------
  \#                Finding           Severity          Status
  ----------------- ----------------- ----------------- -----------------
  1                 Weak, crackable   **Critical**      Confirmed
                    password                            
                    protection on                       
                    encrypted patient                   
                    PDF reports                         

  2                 Exposure of       **High**          Confirmed
                    Protected Health                    
                    Information (PHI)                   
                    through decrypted                   
                    reports                             

  3                 Possible SQL      Informational     Unconfirmed --
                    injection in the                    requires
                    patient portal                      retesting
                    login form                          
  -----------------------------------------------------------------------

### 1. Weak Password Protection on Encrypted PDF Reports

**Severity:** Critical\
**CWE references:** CWE-521 -- Weak Password Requirements; CWE-326 --
Inadequate Encryption Strength

The three sampled PDF reports used passwords that were recoverable
through a dictionary attack with `hashcat` and the publicly available
`rockyou.txt` wordlist.

This demonstrated that the password protection did not provide
meaningful confidentiality once a PDF was obtained by an unauthorized
party.

**Impact:** An individual who obtains a copy of a report may be able to
bypass its password protection and access its contents.

### 2. Exposure of Protected Health Information

**Severity:** High\
**CWE reference:** CWE-359 -- Exposure of Private Information

After the sample PDF passwords were recovered, the reports exposed
categories of sensitive information, including:

-   Patient identifying and demographic information.
-   Referring and reporting physician details.
-   Specimen and laboratory reference information.
-   Pathology test results and reference ranges.

**Impact:** Unauthorized disclosure of clinical information can affect
patient privacy and create data-protection and compliance risks.

### 3. Possible SQL Injection in the Login Form

**Severity:** Informational\
**CWE reference:** CWE-89 -- Improper Neutralization of Special Elements
Used in an SQL Command

A SQL-injection-style test string was entered into the portal's username
field. The field accepted the input without client-side filtering.

**Important:** The assessment did not establish whether the input caused
an authentication bypass, a database error, or any other server-side
effect. This is an unconfirmed observation, not a confirmed exploitable
vulnerability. Further testing should only be performed with explicit
authorization and an agreed scope.

## Recommendations

### PDF Password Protection

-   Do not rely on PDF passwords as the sole confidentiality control for
    patient information.
-   Prefer providing reports through an authenticated patient portal.
-   If PDF encryption is required, use long, randomly generated, unique
    passwords for each patient.
-   Deliver passwords through a separate authenticated channel.
-   Consider modern AES-256 PDF encryption and disable legacy or weak
    encryption modes.

### Patient Information Protection

-   Enforce least-privilege access to patient reports.
-   Verify report access against the authenticated user's session and
    patient identity.
-   Avoid relying on predictable filenames or static links as access
    controls.
-   Review access logging and document-retention practices.
-   Treat the issue as both a technical security concern and a
    data-protection concern.

### Login Form Security

-   Conduct authorized follow-up testing to confirm or rule out SQL
    injection.
-   Use parameterized queries or prepared statements for database
    operations.
-   Validate input on the server side.
-   Return generic error messages that do not expose database details.
-   Apply rate limiting and appropriate account-lockout protections.

## Tools Used

  Tool            Purpose
  --------------- -------------------------------------------------------
  Kali Linux      Security assessment environment
  `pdf2john`      Extract PDF password hashes for assessment
  `hashcat`       Evaluate password strength through dictionary testing
  `rockyou.txt`   Common-password dictionary used in the assessment

## Conclusion

The assessment found that the password protection applied to the three
sampled patient PDF reports was insufficient to protect their contents.
All three sample reports were successfully decrypted using a
common-password dictionary, exposing sensitive clinical information.

The PDF protection and PHI exposure findings were classified as
**Critical** and **High**, respectively. The login-form observation
remains **unconfirmed** and requires authorized retesting before any
conclusion about exploitability can be made.

The most important remediation priority is to strengthen access controls
around patient reports and stop relying on weak PDF passwords as the
primary protection for sensitive health information.

## Disclaimer

This project summary documents an internship security assessment for
educational and training purposes. Testing should only be conducted on
systems for which explicit authorization has been granted and within the
agreed assessment scope.

This public README intentionally excludes patient-specific data,
recovered passwords, and confidential evidence. The original assessment
report is marked confidential and should not be uploaded to a public
repository without appropriate authorization and sanitization.

## Author

**Simra Akbar**\
NetworkWalks Cybersecurity Internship\
Web Application & Document Security Assessment\
November 26, 2026
