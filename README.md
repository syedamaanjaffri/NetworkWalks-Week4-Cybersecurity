# Week 4 – Network Walks & Penetration Testing Report
## Mediroza General Hospital

An authorized penetration-testing assessment was carried out against Mediroza General Hospital as part of the Week 4 educational lab.

```text
Week: Week 4 (Milestone 4)
Batch: B084
Target: https://medirozahospital.com
Environment: Authorized educational penetration-testing lab (controlled scope)
```

## 1. Project Overview

This assessment covered Milestones 1–4 and focused on the security of Mediroza General Hospital's web application. The testing examined patient-portal authentication, access to pathology reports, PDF encryption and metadata, staff-login behavior, and the availability of legacy directories.

The assessment identified an exposed database backup at `/old/mediroza_db_backup_2019.sql`. According to the original findings, the file contained 27 staff salary records denominated in ZAR, along with shareholder ownership information.

The reported application environment included Mediroza CMS 1.4.2, LiteSpeed, and PHP 8.2.36.

## 2. Scope, Tools, Methodology, and Limitations

### Scope and Authorization

Testing was performed within an authorized, controlled educational lab environment. The assessment covered the target website, including `/patient/`, `/staff/`, `/old/`, and publicly accessible web pages. Systems outside the approved scope were not tested.

### Tools Used

- Kali Linux running in VirtualBox
- Web browser
- `curl`
- `pdfinfo`
- `strings`
- PDF password/decryption workflow
- Standard Linux utilities: `mkdir`, `grep`, `awk`, `tee`, and `ls`

### Methodology

1. Performed initial reconnaissance by reviewing `robots.txt`, HTML source, HTTP headers, and directory accessibility.
2. Examined authentication behavior and conducted SQL-injection tests against `/patient/login.php` and `/staff/login.php`.
3. Reviewed retrieved patient reports, PDF metadata, encryption behavior, and exposed files or backups.
4. Saved command output and screenshots in `~/mediroza_m3/` as supporting evidence.

### Limitations and Lab Notes

The VirtualBox virtual machine experienced freezes and display interruptions during the assessment. Available command outputs were saved locally in `~/mediroza_m3/`. Shareholder-related information was captured in a screenshot before the virtual machine became unresponsive.

## 3. Commands and Testing Process

The following commands were used during the assessment:

```bash
mkdir -p ~/mediroza_m3

curl -sSL -b cookies.txt 'https://medirozahospital.com/patient/portal.php'

pdfinfo -upw 'testabc' ~/Downloads/patient_report_1.pdf ~/Downloads/patient_report_2.pdf

curl -isSL 'https://medirozahospital.com/staff/login.php' | tee ~/mediroza_m3/staff_login_full.txt

curl -isS -c ~/mediroza_m3/staff_cookies.txt -X POST 'https://medirozahospital.com/staff/login.php' --data-urlencode "username=admin' -- -" --data-urlencode "password=test" | tee ~/mediroza_m3/staff_sqli_test.txt

curl -sSL 'https://medirozahospital.com/robots.txt'

curl -isSL 'https://medirozahospital.com/old/' | tee ~/mediroza_m3/old_dir_index.txt

curl -sSL 'https://medirozahospital.com/old/mediroza_db_backup_2019.sql' -o ~/mediroza_m3/mediroza_db_backup_2019.sql

grep -A 15 -E "INSERT INTO \`(staff|shareholders)\`" ~/mediroza_m3/mediroza_db_backup_2019.sql
```

## 4. Troubleshooting

- **Output directory missing:** Created the required directory before saving command output by running `mkdir -p ~/mediroza_m3`.
- **Encrypted PDF metadata and password errors:** Used the `-upw 'testabc'` option with `pdfinfo` for the applicable PDF files instead of attempting to interpret raw encrypted hexadecimal metadata.
- **SQL records spanning multiple lines:** Used `grep -A` to display additional lines and capture the relevant multi-line `INSERT` statements in the SQL backup.
- **Virtual machine freezes:** Saved command output to `~/mediroza_m3/`, captured screenshots when possible, and restarted the VM using **Machine → Reset** when it became unresponsive.

## 5. Evidence

### Milestones 1 and 2 – Patient Portal Access and Pathology Reports

<img width="1366" height="643" alt="Patient portal testing evidence 1" src="https://github.com/user-attachments/assets/946a546d-8a3b-436a-ac98-aacbdadd2f00" />
<img width="1366" height="643" alt="Patient portal testing evidence 2" src="https://github.com/user-attachments/assets/6f53e237-d079-48c4-89e4-5c84553572aa" />

### Milestones 2 and 3 – PDF Decryption and Metadata Review

<img width="1366" height="643" alt="PDF testing evidence 1" src="https://github.com/user-attachments/assets/a335443d-3341-4692-b978-8d349595ac58" />
<img width="1366" height="643" alt="PDF testing evidence 2" src="https://github.com/user-attachments/assets/fb545dca-b67f-4607-aa2a-25a2a22f5164" />
<img width="1366" height="643" alt="PDF testing evidence 3" src="https://github.com/user-attachments/assets/4f0d3c73-77b4-4b57-ae78-ce528b302e6e" />
<img width="1366" height="643" alt="PDF testing evidence 4" src="https://github.com/user-attachments/assets/3b72304c-3545-42f6-9273-623c42c91199" />
<img width="1366" height="643" alt="PDF testing evidence 5" src="https://github.com/user-attachments/assets/eac8efdf-eba2-48d6-8b20-dba2372fc595" />
<img width="1366" height="643" alt="PDF testing evidence 6" src="https://github.com/user-attachments/assets/db92f139-d2d8-488c-a011-3cb365f7ba8b" />

### Milestone 3 – Staff Login Portal and Version Information

<img width="1366" height="643" alt="Staff portal evidence 1" src="https://github.com/user-attachments/assets/8858bd57-7e3b-4217-88d4-014be0b409a2" />
<img width="1366" height="643" alt="Staff portal evidence 2" src="https://github.com/user-attachments/assets/e5d3f3cf-9e5e-4985-958d-3c9ca4616a73" />
<img width="1366" height="643" alt="Staff portal evidence 3" src="https://github.com/user-attachments/assets/f1e0d12b-8f1e-47fe-8868-29f0f7a37a6a" />


## 6. Risk Ratings and Findings

- **Critical – Exposed database backup:** The SQL backup was accessible through `/old/` and reportedly contained 27 staff salary records in ZAR, personal identifiers, and hospital shareholder information.
- **Critical – Patient portal vulnerabilities:** The assessment reported SQL-injection exposure and unauthorized access to confidential pathology reports.
- **Medium – Directory listing and path disclosure:** Directory indexing was enabled under `/old/`, and `robots.txt` disclosed sensitive paths.
- **Low – Technology information disclosure:** Server responses revealed Mediroza CMS 1.4.2, PHP 8.2.36, and LiteSpeed version information.

## 7. Recommendations and Remediation

1. Remove `mediroza_db_backup_2019.sql` from the publicly accessible `/old/` directory. Store database backups outside web-accessible locations.
2. Turn off directory indexing for `/old/` and restrict access to sensitive and legacy directories.
3. Address SQL-injection vulnerabilities by using parameterized queries or prepared statements.
4. Strengthen authentication and authorization controls to prevent unauthorized access to patient and staff resources.
5. Apply appropriate document-protection measures and enforce access controls for confidential reports.
6. Hide unnecessary server and CMS version information from public responses.

## 8. Author and Disclaimer

**Author:** Syed Amaan Jaffri  
**Week / Batch:** Week 4 | Batch B084  
**LinkedIn:** https://www.linkedin.com/in/syed-amaan-jaffri-571577291/

**Disclaimer:** This report was prepared solely for educational purposes and authorized security testing within the stated lab scope. The findings and commands are documented for defensive learning and remediation. Do not test any system without explicit authorization.

