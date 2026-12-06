# NETWORKWALKS-VUYANI-MKHIZE-B084-WK4-CYBERSECURITY-WEB-APPLICATION-SECURITY-ASSESSMENT


# Mediroza Hospital – Web Application Security Assessment

**NetworkWalks – Week 4 Practical Assignment**

**Assessment Target:** https://medirozahospital.com  
**Assessment Environment:** Kali Linux  
**Scope:** Milestones 1–4

---

## 1. Introduction

This report documents the security assessment conducted against the Mediroza Hospital website as part of the NetworkWalks Week 4 cybersecurity practical assignment.

The assessment focused on identifying potential security weaknesses, examining accessible resources, evaluating password protection on PDF documents and investigating exposed database information.

The practical work was divided into three milestones:

- **Milestone 1:** Initial Access and Reconnaissance.
- **Milestone 2:** Data Extraction and PDF Password Recovery.
- **Milestone 3:** Database Analysis and Sensitive Information Exposure.

The assessment was performed using cybersecurity tools and techniques within the assigned practical exercise.

---

# 2. Milestone 1 – Initial Access and Reconnaissance

## 2.1 Objective

The objective of this milestone was to conduct initial reconnaissance against the Mediroza Hospital website to understand its infrastructure, identify publicly accessible resources and investigate potential entry points.

## 2.2 Tools and Techniques Used

| Tool | Purpose |
|---|---|
| WHOIS | Obtain domain registration information |
| DIG | Investigate DNS records |
| CURL | Examine HTTP responses and server headers |
| Browser | Inspect publicly accessible website resources |
| WhatWeb | Attempt to identify web technologies |

## 2.3 Activities Performed

### 1. Domain and DNS Reconnaissance

WHOIS and DIG were used to investigate the domain and retrieve DNS information.

The DNS investigation identified the website's A record, which resolved to `199.188.201.16`. The nameservers and other DNS records, including MX and TXT records, were also examined.

Commands used included:

```bash
whois medirozahospital.com

dig medirozahospital.com A

dig medirozahospital.com MX
```

### 2. Website and Server Inspection

CURL was used to examine the website's HTTP response and server information.

The website returned an HTTP 200 response, indicating that the requested resource was accessible.

The response headers also revealed information about the hosting environment, including LiteSpeed.

### 3. Website Directory Investigation

The `robots.txt` file was examined to identify paths that website administrators had listed for search engine crawlers.

The investigation identified references to directories including:

- `/patient/`
- `/staff/`
- `/old/`

The sitemap was also inspected to identify publicly listed website pages.

### 4. Technology Identification

WhatWeb was used to attempt to identify the technologies running on the website. However, the requests timed out during testing, preventing a complete technology fingerprint through this tool.

## 2.4 Findings

The reconnaissance activities established the following:

- The website had an accessible public-facing interface.
- DNS records provided information about its hosting infrastructure.
- Server response headers disclosed hosting technology information.
- The robots.txt file referenced patient, staff and old directories.
- The sitemap provided additional information about the website's structure.
- WhatWeb did not complete successfully because of connection timeouts.

These findings provided information for the subsequent investigation.

---

# 3. Milestone 2 – Data Extraction and PDF Password Recovery

## 3.1 Objective

The objective of this milestone was to examine three PDF documents associated with the practical exercise and investigate their password protection.

The milestone involved extracting the documents' cryptographic hashes and using password-recovery techniques to evaluate their protection.

## 3.2 Tools Used

| Tool | Purpose |
|---|---|
| NetworkWalks Hash Calculator | Calculate and extract PDF password hashes |
| NetworkWalks Password Cracker | Attempt password recovery |
| Wordlists | Supply candidate passwords for dictionary-based testing |
| Kali Linux | Provide the working environment |

## 3.3 Activities Performed

### 1. PDF Hash Extraction

The three PDF documents were examined using the NetworkWalks Hash Calculator.

The tool was used to generate the hashes required for the subsequent password-recovery process.

### 2. Password Recovery

The extracted hashes were submitted to the NetworkWalks Password Cracker.

Password-recovery attempts were conducted against the documents, and two documents were successfully recovered.

### 3. Wordlist-Based Password Testing

Wordlists were used as part of the dictionary-based password-recovery process. These files contain collections of commonly used passwords and possible password combinations that can be tested against password-protected documents.

After extracting the PDF hash, I used a wordlist containing approximately 10,000 password candidates with the NetworkWalks Password Cracker.

The purpose was to automate the process of testing multiple password possibilities rather than attempting to guess the password manually. Each candidate in the wordlist was tested against the extracted hash to determine whether it matched the document's password.

---

# 4. Milestone 3 – Database Analysis and Sensitive Information Exposure

## 4.1 Objective

The objective of this milestone was to investigate exposed database information and determine whether sensitive organisational information could be accessed through the resources provided in the practical exercise.

The investigation focused on employee salary information and hospital shareholder details.

## 4.2 Database Investigation

During this milestone, the database backup file named:

`mediroza_db_backup_2019.sql`

was examined.

The database contained tables relating to staff and shareholders.

The investigation involved examining the database structure, identifying relevant tables and extracting records for analysis.

## 4.3 Data Identified

The investigation identified two relevant datasets:

### Staff Information

- 30 staff salary records were identified.
- The records contained employee-related salary information.
- The information demonstrated the potential exposure of internal employee financial data.

### Shareholder Information

- 10 shareholder records were identified.
- The records contained information relating to the hospital's shareholding structure.
- The information demonstrated that internal ownership information was accessible through the database backup.

## 4.4 Summary of Findings

| Dataset | Records Identified | Security Concern |
|---|---:|---|
| Staff | 30 | Exposure of employee salary information |
| Shareholders | 10 | Exposure of internal ownership information |

## 4.5 Security Implications

The discovery of the database backup raised several security concerns:

1. **Confidentiality:** Internal employee and organisational information was accessible through the backup.
2. **Data Exposure:** A database backup containing sensitive information could potentially expose information beyond what is intended for public access.
3. **Access Control:** Database backup files should not be publicly accessible without appropriate authorisation.
4. **Data Protection:** Sensitive records should be protected through appropriate access restrictions, encryption and secure storage.

**Milestone Outcome:** The investigation successfully identified and examined staff and shareholder datasets within the database backup.

---

# 5. Evidence and Screenshots

The following screenshots provide supporting evidence of the activities performed during the three milestones.

To maintain confidentiality, the original PDF documents, patient records, passwords and identifiable personal information are not included in this report.

### Figure 1: Milestone 1 – Initial Access and Reconnaissance

<img width="1917" height="900" alt="M1" src="https://github.com/user-attachments/assets/8d1c2c0c-4e2e-4a5a-a044-fbb1e28d7932" />


### Figure 2: Milestone 2 – PDF Hash Extraction and Password Recovery

<img width="1337" height="871" alt="M2" src="https://github.com/user-attachments/assets/aef2fc5e-665f-49a7-8c3f-678090c4d51e" />


### Figure 3: Milestone 3 – Database Analysis

<img width="1277" height="762" alt="M3" src="https://github.com/user-attachments/assets/13fad961-cfcb-4e05-bd0a-867bb9e84c6c" />


---

# 6. Conclusion

The first three milestones of the Mediroza Hospital security assessment provided practical exposure to website reconnaissance, PDF password-recovery techniques and database analysis.

During Milestone 1, reconnaissance activities provided insight into the website's DNS configuration, server information and publicly referenced directories.

Milestone 2 demonstrated the use of hash extraction and dictionary-based password-recovery techniques. Two PDF documents were successfully recovered, while the third remained password-protected despite additional wordlist testing.

Milestone 3 involved examining a database backup and identifying staff salary and shareholder information, highlighting the risks associated with inadequate protection of sensitive database files.

Overall, the assessment demonstrated the importance of securing publicly accessible resources, implementing appropriate access controls, protecting sensitive documents and ensuring that database backups are stored securely.

**Confidentiality Statement:** No patient records, PDF contents, passwords, employee names, personal identifiers or individual shareholder details have been reproduced in this report. The accompanying screenshots are intended solely to demonstrate the technical activities performed during the assessment.
