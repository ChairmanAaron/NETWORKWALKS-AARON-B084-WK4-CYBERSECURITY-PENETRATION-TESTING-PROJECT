# NETWORKWALKS-AARON-B084-WK4-CYBERSECURITY-PENETRATION-TESTING-PROJECT
PENETRATION TESTING REPORT
Mediroza Hospital
Milestone 4 (M4) - Final Report

Target: https://medirozahospital.com
Engagement Type: Web Application Penetration Test
Environment: Controlled lab environment for educational purposes only. Target authorised for security testing.
Date: November 2026
Prepared by: Aaron Ofosu Kwakye
Classification: CONFIDENTIAL - For Instructor / Client Use Only


1. EXECUTIVE SUMMARY

A penetration test was conducted against the Mediroza Hospital web application to identify vulnerabilities that could lead to unauthorised disclosure of sensitive patient, staff, and corporate data.

The engagement identified a “CRITICAL data exposure chain” that allowed an unauthenticated attacker to download a full database backup containing confidential staff and shareholder records, without any login, brute-force, or advanced exploitation.

The root cause was a combination of poor information handling practices:
1. Sensitive metadata left inside a publicly accessible PDF
2. An exposed, directory-listed backup folder (`/old/`)
3. An unprotected SQL database backup left on the production web server

Overall Risk to the Client: CRITICAL

If this were a live production hospital, this single chain would expose the organisation to identity theft, fraud, regulatory breach (POPIA / GDPR / HIPAA-equivalent), reputational damage, and targeted phishing / social engineering against staff and shareholders.

No patient medical records were required to prove impact - the staff and shareholder data alone is sufficient to demonstrate full confidentiality failure.

**Key Finding at a Glance:**

| ID | FINDING | SEVERITY |
| --- | --- | --- |
| M4-01 | Sensitive database backup publicly accessible in `/old/` | Critical |
| M4-02 | Directory listing enabled on `/old/` | High |
| M4-03 | Sensitive metadata / internal comments in public PDF | Medium |
| M4-04 | Failure to remove legacy / migration files from production | High |


2.SCOPE AND METHODOLOGY

2.1 Scope

In Scope:
Domain: `medirozahospital.com`
Public web application and publicly accessible directories / files
Publicly downloadable documents (PDFs)

Out of Scope:
Denial-of-service attacks
Physical / social engineering against staff
Any system without explicit written permission

### 2.2 Tools Used

| TOOL | PURPOSE |
| --- | --- |
| Kali Linux | Attacker operating system |
| Web Browser | Manual browsing, directory enumeration |
| `wget` | Downloading exposed files for analysis |
| `cat`, `grep` | Analyzing SQL backup contents |
| PDF Metadata viewer | Extracting Author / Comment fields from PDF |
| Manual Analysis | Verifying tables, salaries, shareholder data |

2.3 Approach Taken

A manual, evidence-driven methodology was followed, aligned to OWASP Testing Guide principles:

1. Reconnaissance: Enumerate public site, files, and directories
2. Information Gathering: Inspect public documents for metadata leakage
3. Discovery: Follow internal comments / hints to hidden locations
4. Exploitation: Download exposed backup without authentication
5. Impact Analysis: Parse backup to confirm sensitivity of data exposed
6. Reporting: Document chain with proof and remediation

Limitations Encountered:
None that prevented exploitation. The vulnerability was publicly accessible and required no authentication bypass.


3.FINDINGS AND PROOF OF EXPLOITATION

Finding M4-01: [CRITICAL] Sensitive Database Backup Publicly Accessible

Location:
`https://medirozahospital.com/old/mediroza_db_backup_2019.sql`
File Size: 7k
Backup Date: 2019-08-27

Description:

A full SQL database backup was left in a publicly accessible directory on the production web server. Any unauthenticated internet user could download it with a single request.

Proof of Exploitation:

cd "/home/kali/Documents/Week 4/Mediroza"

wget https://medirozahospital.com/old/mediroza_db_backup_2019.sql

ls -lh
cat mediroza_db_backup_2019.sql

https://github.com/ChairmanAaron/NETWORKWALKS-AARON-B084-WK4-CYBERSECURITY-PENETRATION-TESTING-PROJECT/blob/8834f9b7be14311050c025ed42bef52f7adeb3a8/Screenshot%202026-11-27%20165716.png

https://github.com/ChairmanAaron/NETWORKWALKS-AARON-B084-WK4-CYBERSECURITY-PENETRATION-TESTING-PROJECT/blob/07629c461a99d7e45009c998999da00cd9e56017/Screenshot%202026-11-29%20234448.png

The file contains an explicit warning at the top:

WARNING: contains confidential staff and shareholder records`
Backup date: 2019-08-27`

https://github.com/ChairmanAaron/NETWORKWALKS-AARON-B084-WK4-CYBERSECURITY-PENETRATION-TESTING-PROJECT/blob/c5a1838c333721b3d4cb929665ed74e199d89b92/Screenshot%202026-11-29%20234614.png

It contains at least two highly sensitive tables:

A) Table staff
CREATE TABLE `staff` (
  `id`, `full_name`, `job_title`, `department`, `email`, `phone`,
  `national_id`, `monthly_salary_zar`, `date_joined`
)


Confirmed records extracted:

| Name | Job Title | Department | Monthly Salary (ZAR) | Date Joined |
| --- | --- | --- | --- | --- |
| Deepak Pillay | Lab Technologist | Diagnostics Lab | 41,000 | 20/05/2015 |
| Kavitha Govender | Lab Technician | Diagnostics Lab | 35,000 | 06/08/2018 |




This table exposes: Full names, job titles, departments, email addresses, phone numbers, *South African National IDs*, *monthly salaries in ZAR*, and dates joined.

B) Table `shareholders`
CREATE TABLE `shareholders` (
  `id`, `shareholder_name`, `share_percent`, `shares_held`, `share_class`
)

Confirmed full list extracted:

| # | Shareholder | Share % | Shares Held |
| --- | --- | --- | --- |
| 1 | Rajesh Naidoo | 18.00% | 180,000 |
| 2 | Cedar Health Holdings (Pty) Ltd | 15.00% | 150,000 |
| 3 | Dr. Johan van der Merwe | 12.00% | 120,000 |
| 4 | Reddy Family Trust | 11.00% | 110,000 |
| 5 | Thabo Molefe | 10.00% | 100,000 |
| 6 | Sarah Botha | 9.00% | 90,000 |
| 7 | Dr. Ahmed Kara | 8.00% | 80,000 |
| 8 | Naledi Zulu | 7.00% | 70,000 |
| 9 | Michael Roberts | 6.00% | 60,000 |
| 10 | Dr. Vikram Chetty | 4.00% | 40,000 |

**Impact:** Complete loss of confidentiality for staff HR data and corporate ownership data.


Finding M4-02: [HIGH] Directory Listing Enabled on `/old/`

Location: https://medirozahospital.com/old/

Description:

The /old/ directory had directory listing enabled, allowing anyone to browse its contents without knowing the filename in advance.

Proof:

Navigating to /old/ returned:
Index of /old/
mediroza_db_backup_2019.sql    2026-09-04 02:02    7k

https://github.com/ChairmanAaron/NETWORKWALKS-AARON-B084-WK4-CYBERSECURITY-PENETRATION-TESTING-PROJECT/blob/6c5a35a492de0ef4e83e33d54e1a1c8e7c3570c7/Screenshot%202026-11-29%20234655.png



An attacker did not need to guess the backup name - the server listed it for them.

Finding M4-03: [MEDIUM] Sensitive Metadata / Internal Comments in Public PDF

File: patient_report_3_UNLOCKED.pdf

Description:

A publicly accessible PDF contained internal metadata that directly led to the backup discovery.

Proof - Metadata Found:

Author: J.malik
Comment: DB backup moved to /old before site migration, do not delete

This comment tells an attacker where to look.

Attack Chain:

Public PDF (metadata) 
  -> DB backup moved to /old" 
  -> Browse to /old/ (directory listing) 
  -> Download mediroza_db_backup_2019.sql 
  -> Extract staff salaries + shareholder data

  https://github.com/ChairmanAaron/NETWORKWALKS-AARON-B084-WK4-CYBERSECURITY-PENETRATION-TESTING-PROJECT/blob/a100c139c9d58db17b9fc5da443bee128bd41541/Screenshot%202026-11-29%20234727.png
  

This demonstrates how a single piece of seemingly harmless metadata can compromise an entire database.

Finding M4-04: [HIGH] Legacy / Migration Files Left on Production

Description:

The backup was left on the server during a site migration and never removed. The comment "do not delete" suggests it was intentionally kept for convenience, without considering security risk.

Legacy files, old backups, and migration artefacts should never remain on a production web server.


4.RISK RATING

Ratings use Risk Rating impact assessment: Likelihood x Impact, considering that no authentication was required.

M4-01 - Database Backup Exposure - CRITICAL

Justification:
Likelihood: Very High - Publicly accessible, indexed by directory listing, no login required
Impact: Very High - National IDs + salaries + phones + emails = full identity theft kit. Shareholder data = corporate espionage / fraud risk.
Result: An attacker can automate this in seconds. Data is already considered compromised once downloaded.

M4-02 - Directory Listing Enabled - HIGH

Justification:
Exposes all files in directory, removes need for guessing
Enables attackers to discover other backups / sensitive files quickly

M4-03 - Sensitive Metadata in PDF - MEDIUM

Justification:
Alone, metadata is low risk, but in this case it was the direct pointer to the critical finding
Shows lack of document sanitisation process before publishing

M4-04 - Legacy Files on Production - HIGH

Justification:
Systemic issue - if one backup was left, others likely exist
Indicates no decommissioning / cleanup checklist for migrations
 
**Overall Risk Summary:**

| Severity | Count |
| --- | --- |
| Critical | 1 |
| High | 2 |
| Medium | 1 |
| Low | 0 |


5. RECOMMENDATIONS AND REMEDIATION

Immediate Actions (Within 24 Hours)

1. Remove the backup immediately:
rm /var/www/html/old/mediroza_db_backup_2019.sql

And remove the entire `/old/` directory if not required.

2. Assume breach: Treat all staff national IDs, salaries, emails, phones, and shareholder data in that backup as compromised. Notify affected individuals per POPIA / internal breach policy.

3. Disable directory listing on the web server.

For Apache - in .htaccess or apache2.conf:
Options -Indexes

For Nginx:
Ensure autoindex off; (default) and remove any autoindex on;

4. Force password resets for any staff whose emails were in the backup, and enable MFA.

Short-Term Fixes (Within 7 Days)

5. Audit the entire server for other backups:
find /var/www -type f \( -name "*.sql" -o -name "*.bak" -o -name "*.zip" -o -name "*.old" -o -name "*backup*" \)

Delete or move all results off the web root to encrypted, access-controlled storage.

6. Sanitize all public documents before publishing:
Remove Author, Comments, Revision history, Hidden sheets, Track Changes
Use: exiftool -all= file.pdf or PDF sanitization tool
Implement a pre-publish checklist

7. Block sensitive file types at web server / WAF level:
Deny direct access to `.sql`, `.bak`, `.env`, `.zip`, `.tar.gz` in public directories.

Long-Term / Strategic Fixes (Within 30 Days)

8. Implement a Secure Migration Checklist: No migration is complete until old files, backups, and test files are removed and verified.

9. Least Privilege + Segmentation: Database backups should only be stored in encrypted, offline / private storage with restricted access, never in `/var/www/html`.

10.Regular Vulnerability Scanning: Run weekly automated scans + quarterly manual pentests. Specifically scan for exposed backups, directory listing, and metadata leakage.

11. Staff Training: Train developers / content managers on:
Why metadata matters
Why backups must never be on web servers
How to safely publish documents

12. Incident Response & Monitoring: Enable logging and alerting for access to `/old/`, `*.sql` files, and unusual bulk downloads. Review logs to see if the backup was accessed by unauthorised IPs before removal.


5.CONCLUSION

The Mediroza engagement demonstrates that the most damaging breaches do not always require sophisticated exploits. In this case, a single comment in a PDF, an open directory listing, and a forgotten backup file led to full exposure of confidential HR and shareholder data.

Remediating the four findings above - removing the backup, disabling directory listing, sanitising documents, and implementing a migration cleanup process - would prevent this entire attack chain from recurring.

Overall Security Posture: Requires immediate remediation before the site can be considered safe for production use.


APPENDIX

Commands Used for Verification:
wget https://medirozahospital.com/old/mediroza_db_backup_2019.sql
cat mediroza_db_backup_2019.sql
grep -i "CREATE TABLE" mediroza_db_backup_2019.sql
grep "INSERT INTO \`staff\`" mediroza_db_backup_2019.sql
grep "INSERT INTO \`shareholders\`" mediroza_db_backup_2019.sql


Evidence Files:
mediroza_db_backup_2019.sql` (7k, 2019-08-27)
patient_report_3_UNLOCKED.pdf` (metadata source)
Screenshots: Index of /old/, wget download, staff table, shareholders table
