PENETRATION TESTING REPORT
BLACK-BOX WEB APPLICATION SECURITY ASSESSMENT
WEEK 4 PENTESTING PROJECT | CYBERSECURITY | NETWORKWALKS

<div align="center">

# WEEK 4 PENTESTING PROJECT | CYBERSECURITY | NETWORKWALKS

</div>

| Item | Details |
| --- | --- |
| **Pentester Name (Cybersecurity Professional)** | **Aaron Ofosu Kwakye** |
| **Program/Batch** | NetworkWalks Cybersecurity Program |
| **Project** | Week 4 Penetration Testing Project |
| **Client/Target** | Mediroza General Hospital |
| **Assessment Type** | Black-Box Penetration Test |
| **Permission Secured?** | Yes (Educational Lab Environment) |
| **Phases Covered** | Reconnaissance, Discovery, Access Validation, Data Exposure Analysis, Reporting |


## 1.  Liability Disclaimer
This assessment was performed solely within the authorized scope of the NetworkWalks educational cybersecurity program. All testing activities were conducted in a controlled lab environment with authorization provided by the project owner. The information presented in this report is intended strictly for education, research, and security improvement purposes. Any attempt to use similar techniques against systems without authorization may violate applicable laws and regulations.


 ## 2. Executive Summary
This report documents the findings from a black-box penetration test conducted against the Mediroza General Hospital web application as part of the Week 4 NetworkWalks practical project.
The objective was to assess the security posture of the target application from the perspective of an external user with no prior access or internal knowledge of the environment.
Throughout the assessment, several weaknesses were identified which resulted in the exposure of sensitive information and internal resources. The testing demonstrated that information disclosed through publicly accessible resources, document metadata, legacy content, and application behavior could be leveraged to gain insight into internal systems and organizational data.
The overall security risk identified during this assessment is:
Overall Risk Rating: HIGH


 ## 3.  Scope and Methodology
### Scope

The assessment was limited to:

  Publicly accessible web application resources<br>
  Publicly available application content<br>
  Accessible documents and metadata<br>
  Information disclosed through application responses<br>
  Legacy and publicly discoverable resources<br>
  
No denial-of-service, destructive actions, privilege escalation attempts, or service-disrupting activities were performed.

### Methodology

The following approach was used:

Phase 1 – Reconnaissance
  Public resource discovery<br>
  Site mapping<br>
  Content enumeration<br>
  
Phase 2 – Information Gathering
  Review of publicly available files<br>
  Discovery of hidden resources<br>
  Metadata analysis<br>
  
Phase 3 – Access Validation
  Authentication workflow assessment<br>
  Authorization validation<br>
  Protected resource verification<br>
  
Phase 4 – Exposure Analysis
  Sensitive file review<br>
  Metadata examination<br>
  Information disclosure analysis<br>
  
  Phase 5 – Reporting
    Risk analysis<br>
    Documentation<br>
    Recommendation development<br>


 ## 4. Tools Used

| Tool | Purpose |
| --- | --- |
| Kali Linux | Security testing platform |
| Curl | Web content retrieval and analysis |
| Browser Developer Tools | Application inspection |
| PDF Analysis Utilities | Document review |
| Metadata Analysis Tools | Information disclosure review |
| QPDF | Validation of protected PDF documents |
| ExifTool | Metadata extraction and examination |


 ## 5. Activities Performed
### 5.1 Public Resource Discovery
Public resources and application files were reviewed to identify directories, application structure, and publicly exposed components.
The assessment identified publicly disclosed paths and resources that revealed portions of the application's internal structure.

### Evidence
  Public configuration files discovered<br>
  Hidden application directories identified<br>
  Legacy content references observed<br>

### 5.2 Authentication and Access Review
Authentication controls were assessed to determine whether protected content could be reached through publicly accessible workflows.
Testing confirmed that restricted application resources could be identified and analyzed.

### Evidence
  Restricted resources identified<br>
  Protected report files located<br>
  Access validation completed<br>

### 5.3 Document Review and Metadata Analysis
Multiple PDF documents were analyzed to determine whether information disclosure existed through document properties or embedded metadata.
The assessment revealed the presence of sensitive internal information contained within document metadata.

### Evidence
  Internal application references discovered<br>
  Administrative comments identified<br>
  Legacy operational information exposed<br>

### 5.4 Legacy Resource Analysis
Legacy application content and archived material were reviewed to determine whether historical information remained publicly accessible.
The assessment identified evidence of retained content that should not have remained publicly available.

### Evidence
  Backup-related references identified<br>
  Legacy content disclosures observed<br>
  Historical application information exposed<br>

 ## 6. Findings and Risk Analysis

| # | Finding | Impact | Risk Level |
| --- | --- | --- | --- |
| 1 | Sensitive Directory Disclosure | Assists attacker reconnaissance and resource discovery | Medium |
| 2 | Application Information Leakage | Reveals internal application behavior and structure | High |
| 3 | Authentication Control Weakness | Increases likelihood of unauthorized access | High |
| 4 | Exposure of Protected Documents | May expose confidential information | High |
| 5 | Metadata Disclosure | Provides intelligence regarding internal systems | Medium |
| 6 | Legacy Backup Resource Exposure | May reveal historical sensitive data | Critical |
| 7 | Internal Business Information Exposure | May affect confidentiality, compliance and reputation | Critical |

### Risk Level Key

🔴 Critical

🟠 High

🟡 Medium

🟢 Low

 ## 7. Recommendations
Based on the assessment findings, the following actions are recommended:

### Recommendation 1
Review all publicly accessible directories and remove unnecessary disclosures.

### Recommendation 2
Implement centralized error handling and prevent detailed application errors from being displayed to users.

### Recommendation 3
Strengthen authentication and authorization controls across all application components.

### Recommendation 4
Review document management practices and validate access permissions before publishing files.

### Recommendation 5
Remove sensitive metadata from documents before publication.

### Recommendation 6
Store backup files outside publicly accessible web directories.

### Recommendation 7
Perform periodic web application security reviews and vulnerability assessments.

### Recommendation 8
Implement secure data classification and document retention procedures.

 ## 8. Conclusion
During Week 4 of the NetworkWalks Cybersecurity Program, a black-box penetration test was conducted against the Mediroza General Hospital web application.

The assessment demonstrated how publicly available information, application behavior, document metadata, and legacy resources can contribute to security exposure. Multiple findings were documented and categorized according to risk level.

The most significant observations involved legacy resource exposure and disclosure of sensitive organizational information. Addressing these findings should be considered a high priority.

This project reinforced the importance of secure application configuration, strong access controls, proper document management, metadata sanitization, and continuous security testing.

The assessment also demonstrated the importance of professional documentation and reporting within penetration testing engagements.

 ## 9. Evidence Collected
The following evidence was retained and reviewed during the assessment:<br>
  1.Public resource enumeration screenshots<br>
  2.Application discovery screenshots<br>
  3.Authentication validation screenshots<br>
  4.Protected document access confirmation<br>
  5.PDF analysis screenshots<br>
  6.Metadata review screenshots<br>
  7.Legacy content review screenshots<br>
  8.Information disclosure evidence<br>
  9.Final validation screenshots<br>
  

 
 

 



## Author

Aaron Ofosu Kwakye

Cybersecurity Professional (Trainee)

NetworkWalks Cybersecurity Program

Week 4 – Penetration Testing Project
