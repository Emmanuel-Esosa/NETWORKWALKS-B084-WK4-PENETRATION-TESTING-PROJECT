# NETWORKWALKS-B084-WK4-PENETRATION-TESTING-PROJECT

# PENETRATION TESTING REPORT

## MEDIROZA GENERAL HOSPITAL – FULL PENETRATION TESTING PROJECT

### W4-PM-FINAL | CYBERSECURITY | NETWORKWALKS

### Project Information Details

| Field | Detail |
|---|---|
| Pentester Name | Emmanuel-Osagie Esosa Ifeoluwa |
| Program/Batch | Networkwalks – B084 |
| Date | 25 November 2026 |
| Project Week 4 | Penetration Testing Project |
| Client/Target | Mediroza General Hospital |
| Target Domain | [https://medirozahospital.com](https://medirozahospital.com) |
| Testing Type | Black-box Penetration Testing |
| Permission | Educational testing environment, as authorized by the internship |
| Phases Covered | M1: Initial Access; M2: Data Extraction; M3: Further Data Exposure; M4: Reporting |
| Status | Completed |

---

## 1. Liability Disclaimer

This penetration-testing project was conducted as part of the Networkwalks Cybersecurity Internship in an educational and authorized testing environment. The activities described in this report were performed within the assigned project scope for learning and research purposes. The findings and recommendations are intended to demonstrate practical cybersecurity skills and improve understanding of common web application and infrastructure security weaknesses.

This report is intended for educational and security assessment purposes only. The information contained herein should not be used to access, modify or disclose information belonging to systems without appropriate authorization. The author, instructor and Networkwalks are not responsible for unauthorized use or misuse of the techniques described in this report.

## 2. Introduction

This report presents the findings from the Week 4 Penetration Testing Project conducted as part of the Networkwalks Cybersecurity Internship, Batch B084. The project involved conducting a black-box penetration test against a simulated hospital environment, Mediroza General Hospital, using the assigned target domain. The main objective was to identify security weaknesses in the web application, investigate authentication mechanisms, examine protected PDF documents and identify exposed information that could affect the confidentiality of hospital records.

The assessment was divided into four milestones:
- **M1 – Initial Access:** Investigating the website's authentication mechanisms and identifying weaknesses that could allow unauthorized access to the patient portal.
- **M2 – Data Extraction:** Examining the recovered PDF reports and investigating their password protection.
- **M3 – Further Data Exposure:** Investigating an exposed database backup containing employee salary and shareholder information.
- **M4 – Penetration Testing Report:** Documenting the findings, their potential impact, risk ratings and recommended security improvements.

The assessment involved Kali Linux, command-line reconnaissance utilities, PDF analysis tools and MySQL/SQL backup inspection. Evidence was collected throughout the project to support the findings presented in this report.

## 3. Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Operating system used for penetration-testing activities. |
| WHOIS | Obtaining publicly available domain registration information. |
| NSLookup | Used to retrieve DNS information about the target domain. |
| WhatWeb | Identifying web technologies, server headers and redirect behaviour. |
| Wafw00f | Used to identify whether the target website was protected by a Web Application Firewall (WAF). |
| cURL | Inspecting raw HTTP response headers for both HTTP and HTTPS. |
| Nmap | Discovering open ports and identifying running services. |
| Browser (Firefox, Kali) | Accessing the target website, examining its web pages and login forms, and performing the SQL injection authentication bypass. |
| Browser (macOS) | Re-accessing the patient portal to re-download the recovered PDFs directly to the host machine, for faster password recovery via the Networkwalks Password Cracker. |
| ExifTool | Examining PDF document metadata. |
| Networkwalks Hash Calculator / Password Cracker | Recovering the passwords protecting all three patient lab-report PDFs. |
| qpdf | Removing password-based encryption from the recovered PDF files, to allow full metadata inspection via ExifTool. |
| wget | Retrieving the exposed SQL database backup directly from the server. |
| Claude | AI-assisted technical guidance, troubleshooting, interpretation of findings, and report documentation during the penetration testing exercise. |

## 4. Scope and Methodology

**Target:** `https://medirozahospital.com`. Testing was limited to the target domain only, per the Rules of Engagement: no social engineering, no denial-of-service testing, and no testing outside the agreed scope.

### 4.1 Reconnaissance

I began the assessment by conducting footprinting and reconnaissance against the authorised target to gather information about its domain registration, DNS configuration, web technologies, security controls and externally accessible services.

I used several tools in Kali Linux, including WHOIS, NSLookup, WhatWeb, Wafw00f, cURL and Nmap. Each tool was used to examine a different aspect of the target's externally visible environment.

**WHOIS**:

I first used WHOIS to obtain publicly available domain registration information. The results showed that the domain was registered through NameCheap, Inc., while the registrant's details were redacted through a privacy protection service. No useful registrant information was obtained from the lookup.
**NSLookup** 
I then used NSLookup to resolve the target domain to its corresponding IP address. The query successfully returned an IP address, establishing the network address associated with the domain.

**WhatWeb:**

Next, I used WhatWeb to identify the technologies and server information associated with the website. The results identified HTML5 and LiteSpeed. I also observed differences in the HTTP responses, including a redirect from HTTP to HTTPS and varying responses when accessing the website. The root page returned a successful response, while another request returned a forbidden response.

**Wafw00f**:

I used Wafw00f to investigate whether the website was protected by a Web Application Firewall (WAF). The results identified a LiteSpeed WAF. This provided an indication of the security layer protecting the web application. However, the subsequent assessment showed that the presence of a WAF did not eliminate all application-level vulnerabilities.

**cURL**:

I used cURL with the -I option to inspect the website's HTTP response headers. The response identified LiteSpeed as the web server. I also observed that some recommended security headers, including Strict-Transport-Security, X-Frame-Options and Content-Security-Policy, were absent from the inspected response.

**Nmap**:

Finally, I used Nmap with service detection to examine the target's externally accessible ports and identify the services running on them. The scan revealed several services associated with web hosting, email, DNS and file transfer. Service information also provided further insight into the hosting environment and its externally exposed network services.

The reconnaissance findings provided an initial picture of the target's domain registration, DNS resolution, web technologies, WAF presence, HTTP security headers and exposed services. These observations helped establish the testing scope and informed the subsequent penetration-testing activities.

## 5. Activities Performed

### 5.1 M1 – Initial Access

Reconnaissance identified two authentication entry points:
- `/patient/login.php`
- `/staff/login.php`

A baseline request with invalid credentials returned a generic "Username not found" message. Submitting a single apostrophe (`'`) in the Username field produced a raw database error:

```
Warning: mysqli_query(): You have an error in your SQL syntax; check the manual
that corresponds to your MySQL server version for the right syntax to use near "'" at line 1
```

This confirmed the login query concatenates user input directly into a SQL statement with no sanitization — a classic SQL Injection vulnerability (CWE-89). The payload `admin'-- -` was submitted in the Username field, closing the quoted string and commenting out the password check, resulting in authenticated access as `admin` with no valid password.

This granted access to the "My lab reports" page, listing three password-protected patient pathology reports:
- Pathology Report – S. Dlamini (Lab Ref LR-2024-1187, 2024-11-04)
- Pathology Report – P. Reddy (Lab Ref LR-2024-1192, 2024-11-05)
- Pathology Report – E. Thompson (Lab Ref LR-2024-1205, 2024-11-06)

All three PDFs were downloaded, completing the M1 objective.

### 5.2 M2 – Data Extraction

ExifTool confirmed all three PDFs used Standard V2.3 (128-bit RC4) encryption. To recover the passwords, the Networkwalks Hash Calculator / Password Cracker tool was used in place of a terminal-based cracking tool, as it offered faster recovery than running a cracker directly in the Kali terminal.

To use this tool, the three PDFs first needed to be accessible on the local host machine (rather than only inside the Kali VM). The patient portal was therefore re-accessed — repeating the same SQL injection authentication bypass (`admin'-- -`) on `https://medirozahospital.com` — this time from a standard macOS browser rather than Kali's Firefox, and the three reports were re-downloaded directly to the host machine's Downloads/Documents folder. From there, the Networkwalks Password Cracker was used to recover all three passwords.

All three passwords were weak, dictionary-guessable values. Each PDF was then opened directly using its recovered password to confirm access and review its clinical content: Dlamini's report flagged HIGH Platelet Count; Reddy's Lipid Profile flagged HIGH Total Cholesterol/LDL; Thompson's FBC flagged LOW Haemoglobin, Ferritin, and Vitamin D.

Separately, back on the Kali machine, `qpdf --decrypt` was used to strip the encryption from each PDF (using the same recovered passwords) so that ExifTool could be run against fully unlocked copies and extract their complete internal metadata — this is what surfaced the Finding 3 lead described below.

### 5.3 M3 – Further Data Exposure

Re-running ExifTool against the decrypted PDFs revealed custom metadata on report 3 that reports 1 and 2 didn't have:

```
Author       : j.malik
Comments     : DB backup moved to /old before site migration, do not delete
```

This internal note, left behind unintentionally by IT staff, directly named a server path. Browsing to `https://medirozahospital.com/old/` returned a full directory listing exposing:

```
mediroza_db_backup_2019.sql   (7 KB, last modified 2026-09-04)
```

Retrieved cleanly via `wget` (HTTP 200 OK, 6,346 bytes). The dump's own header warned: *"contains confidential staff and shareholder records."* Two tables were directly relevant:

**A. `staff` table** — 30 records: `id`, `full_name`, `job_title`, `department`, `email`, `phone`, `national_id` (South African ID number), `monthly_salary_zar`, `date_joined`. Salaries ranged from R19,000 to R160,000. National ID numbers alongside salary data escalate this well beyond a pay leak into identity-theft-enabling territory.

**B. `shareholders` table** — 10 records: `shareholder_name`, `share_percent`, `shares_held`, `share_class`. Largest holder: Dr. Rajesh Naidoo (18%, 180,000 Ordinary shares), followed by Cedar Health Holdings (Pty) Ltd (15%), Dr. Johan van der Merwe (12%), Reddy Family Trust (11%), among others.

The discovery chain for this milestone — PDF metadata inspection → named internal path → public directory listing → downloadable confidential database backup — demonstrates how a single careless internal note can cascade into a critical, organisation-wide data breach.

## 6. Risk Analysis / Impact

| No. | Risk / Finding | Evidence / Observation | Potential Impact | Risk Level |
|---|---|---|---|---|
| 1 | SQL injection in patient authentication | Raw `mysqli_query()` SQL syntax error exposed during authentication testing; confirmed exploitable via `admin'-- -` auth bypass. Exploited despite an active LiteSpeed WAF. | Allows unauthorized access to any patient account, including admin-level access; confirms the app is vulnerable to further database manipulation. | **High** |
| 2 | Weak PDF password protection | All three recovered PDFs used Standard V2.3 (128-bit RC4) encryption with weak, dictionary-guessable passwords, cracked in minutes. | Confidential patient clinical data can be trivially recovered by anyone who obtains the file. | **High** |
| 3 | Misconfigured directory listing (`/old/`) | The `/old/` directory returned a full, unauthenticated file index, discovered via an internal note left in PDF metadata. | Allows any visitor to browse and download files never intended for public access. | **High** |
| 4 | Exposed HR database backup | `mediroza_db_backup_2019.sql`, publicly downloadable, containing staff (names, national IDs, salaries) and shareholder (ownership) tables. | Severe privacy violation — national ID + salary data enables identity theft and targeted fraud; exposes sensitive ownership/financial structure. | **Critical** |
| 5 | Verbose application error disclosure | Raw PHP/MySQL error messages returned directly to unauthenticated users during login testing. | Reveals internal technology stack and database structure, aiding further attack planning; was the initial signal leading to the SQLi finding. | **Medium** |

**Risk level key:**
- **Critical** – severe, organisation-wide impact requiring immediate remediation.
- **High** – significant security weakness with a clear, demonstrated path to sensitive data or unauthorized access.
- **Medium** – moderate concern that aids attackers but is not independently exploitable to a severe outcome.
- **Low** – limited security impact.

The exposed HR database backup (Finding 4) was rated **Critical** because it combined multiple categories of highly sensitive information — government ID numbers, compensation data, and corporate ownership records — in a single, unauthenticated, publicly downloadable file.

## 7. Recommendations

1. **Prevent SQL injection** — Replace all direct string-concatenated SQL queries with prepared statements / parameterized queries, particularly on the patient and staff login forms.
2. **Harden authentication** — Implement input validation, account lockout / rate limiting, and secure (salted + hashed) password storage.
3. **Review WAF rules** — Investigate why the LiteSpeed WAF did not flag or block the SQLi payloads, and tighten rules for authentication endpoints specifically.
4. **Strengthen PDF password policy** — Generate strong, unique, non-dictionary passwords; consider upgrading to AES-256 rather than RC4.
5. **Disable directory listing** — Turn off directory browsing (autoindex), particularly for legacy, backup, or staging paths such as `/old/`.
6. **Remove and relocate backups** — Immediately remove `mediroza_db_backup_2019.sql` and similar files from the public web root. Store backups outside the web-accessible directory tree, access-restricted and encrypted at rest.
7. **Sanitize document metadata** — Strip or review custom Author/Comment metadata fields from internally generated documents before they reach an external-facing portal.
8. **Suppress verbose error messages** — Disable raw PHP/MySQL error display to end users in production; log errors server-side only.
9. **Add missing security headers** — Deploy `Strict-Transport-Security`, `X-Frame-Options`, and a `Content-Security-Policy` on all application responses, not only the root page.
10. **Review hosting architecture** — Evaluate whether sensitive patient and HR data should remain on shared, multi-service hosting versus a dedicated, isolated environment appropriate for healthcare data.
11. **Conduct regular security assessments** — Periodically re-test the web application, authentication mechanisms, server configuration, and backup-storage practices.
12. **Implement access monitoring** — Monitor and alert on access to sensitive files, directories, and database backups; investigate anomalous access patterns.

## 8. Conclusion

During Week 4 of my Networkwalks Cybersecurity Internship, I completed a practical penetration-testing project against the simulated Mediroza General Hospital environment, covering reconnaissance, initial access, data extraction, further data exposure, and professional reporting.

Reconnaissance (WHOIS, DNS, WhatWeb, Wafw00f, cURL, Nmap) established the target's hosting environment, confirmed HTTPS enforcement, identified an active LiteSpeed WAF, and mapped the open service footprint. During M1, I identified and exploited a SQL injection vulnerability in the patient authentication mechanism to bypass login entirely — despite the WAF being active — gaining admin-level access to three confidential patient pathology reports. During M2, I cracked all three reports' weak PDF passwords using the Networkwalks Password Cracker, exposing their full clinical contents.

During M3, metadata analysis of the unlocked PDFs uncovered an internal note referencing a legacy backup path, which led directly to a misconfigured, publicly accessible `/old/` directory containing a complete HR database backup — exposing the salaries, national ID numbers, and contact details of 30 staff members, along with the hospital's full shareholder ownership structure.

Finally, I documented the findings, assessed their potential impact, and developed recommendations to address the identified weaknesses. This project reinforced how individually moderate weaknesses — a SQL error message, a weak password, a stray metadata comment — can combine into a critical, organisation-wide data breach. It also reinforced the importance of a structured testing methodology, careful evidence collection, and responsible handling of sensitive information during cybersecurity assessments.

## 9. Evidences Collected

### M1 – Initial Access

Reconnaissance output.

<img width="1440" height="774" alt="whois" src="https://github.com/user-attachments/assets/5ffdd597-9486-4f0c-a0aa-bd84d9542db9" />

<img width="1430" height="240" alt="nslookup" src="https://github.com/user-attachments/assets/71557f15-4b3a-4868-a535-c5332afcfba8" />

<img width="1428" height="231" alt="whatweb" src="https://github.com/user-attachments/assets/764eb7be-3264-4688-b64b-8e2bf342b8bf" />

<img width="1426" height="342" alt="wafwoof" src="https://github.com/user-attachments/assets/d7748f63-97c1-4348-b0a1-757481eab3e9" />

<img width="1433" height="278" alt="curl" src="https://github.com/user-attachments/assets/4cc4a3c2-8753-495b-8da4-e2f7a5bc5db9" />

<img width="1437" height="554" alt="nmap" src="https://github.com/user-attachments/assets/eda1b735-c227-4eb7-a162-dd2cd10c1cdb" />


Single-quote test triggering SQL syntax error.

<img width="1427" height="780" alt="Single quote &#39; test login" src="https://github.com/user-attachments/assets/2b43b741-b3b3-48c8-8a5f-2e0bd0b1a7a1" />


Successful authentication bypass — patient portal logged in.

<img width="1440" height="900" alt="Patient portal" src="https://github.com/user-attachments/assets/611f2f52-e913-449e-b9d4-4adc1deaa5b3" />


### M2 – Data Extraction

Patient reports 1, 2 and 3 — recovered password answers.

<img width="1440" height="900" alt="Patient report 1 pdf password cracked" src="https://github.com/user-attachments/assets/31d74a56-6a54-4a1e-88ab-c3f345237ed2" />

<img width="1440" height="900" alt="patient report 2 pdf password cracked" src="https://github.com/user-attachments/assets/f139dc2b-e6b8-44bd-9043-82429e9f5be7" />

<img width="1440" height="900" alt="patient report 3 pdf password cracked" src="https://github.com/user-attachments/assets/e1faa4e4-7926-48c6-b0a2-5413fcd30fa0" />


Patient reports 1, 2 and 3 — opened/unlocked with recovered passwords.

<img width="624" height="877" alt="patient report 1 opened" src="https://github.com/user-attachments/assets/e5166497-f357-4868-bd99-51e0d48eaecd" />

<img width="624" height="877" alt="patient report 2 pdf opened" src="https://github.com/user-attachments/assets/2440ba51-58e0-4e1f-9413-5a031338b66b" />

<img width="624" height="877" alt="patient report 3 pdf cracked" src="https://github.com/user-attachments/assets/46df5bc5-c8ba-4994-8948-e700a2de89cf" />


ExifTool metadata examination while PDFs were still encrypted.

<img width="1440" height="774" alt="exiftool command on encrypted pdfs metadata examination" src="https://github.com/user-attachments/assets/6b7c2082-d70b-40bc-81cc-aa02ee142e19" />


Installing qpdf.

<img width="1440" height="774" alt="installing qpdf to dencrypt the pdfs" src="https://github.com/user-attachments/assets/ed1a499f-62ed-4708-9425-801e16a1f14f" />


qpdf decrypting the PDFs, with ExifTool then run on the unlocked copies.

<img width="1440" height="774" alt="qpdf deencrypting end exiftool for metadata" src="https://github.com/user-attachments/assets/088337af-8f2e-419e-b86c-4afe50286ec9" />


ExifTool metadata on report 3 — the lead: `Author: j.malik` and the `/old` migration note.

<img width="1440" height="774" alt="exiftool meta data examination for patient report 3 showing author name and old path" src="https://github.com/user-attachments/assets/a7f53612-51f9-4a34-8d7a-72a2c709c7ca" />


### M3 – Further Data Exposure

Index of `/old/` directory listing.

<img width="1440" height="737" alt="index of old file path" src="https://github.com/user-attachments/assets/c7f87d02-7c82-46cb-b6ce-81e6bed30f48" />


Sensitive data exposed after opening the backup file.

<img width="1440" height="774" alt="sensitive data exposed after clicking on file from old path" src="https://github.com/user-attachments/assets/509bfcb8-3e9e-42ca-9eb0-c1cccb531e32" />

<img width="1440" height="774" alt="continuation of exposed data" src="https://github.com/user-attachments/assets/3781bf69-1a1c-4986-82da-04a8e77bc14b" />

<img width="1440" height="774" alt="last part of eposed data" src="https://github.com/user-attachments/assets/4e2f990d-5a68-4298-bf1b-0203f5c8a7f4" />

---

END OF REPORT

## Author

**Emmanuel-Osagie Esosa Ifeoluwa*
Cybersecurity Intern, Batch B084
Networkwalks Academy

LinkedIn: [https://www.linkedin.com/in/esosa-ifeoluwa-emmanuel-4b2364349]



| Project: | Week 4 – Penetration Testing Project |
| Organization: | Networkwalks |
