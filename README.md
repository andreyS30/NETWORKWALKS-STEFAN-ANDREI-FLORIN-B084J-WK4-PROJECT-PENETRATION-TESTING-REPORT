🔐 Week 4 --- Authorized Web Application Penetration Testing

NetworkWalks Cybersecurity Internship · Batch B084J
Author: Stefan Andrei Florin
Target: Mediroza General Hospital ---

Assessment type: Black-box web application security assessment
Project: NETWORKWALKS-B084-WK4-PENETRATION-TESTING-PROJECT

⚠️ Authorized educational assessment. The project material states
that written authorization was provided for the target. Testing must
remain within the approved scope and must never be repeated against
systems without explicit written permission.

📌 Project overview
This repository documents my Week 4 penetration-testing project. The
exercise follows a structured workflow covering reconnaissance, web
enumeration, authentication assessment, review of exposed document and
backup risks, risk rating, and remediation planning.

The project reference describes a training assessment of the Mediroza
Hospital web application. This public README is intentionally sanitized:
it does not contain patient records, staff personal information, salary
or shareholder details, credentials, session tokens, recovered PDF
files, hashes, or raw database backups.

🎯 Objectives
- Perform authorized reconnaissance and technology fingerprinting.
- Review public web metadata, including robots.txt and
  sitemap.xml.
- Identify application paths that are not visible through ordinary
  navigation.
- Assess authentication behaviour and input-handling weaknesses.
- Evaluate document-protection and backup-exposure risks.
- Record findings, assess severity, and recommend practical
  remediation.
- Maintain clear, evidence-based technical documentation.

🧭 Assessment workflow
1. Reconnaissance: WHOIS, WhatWeb, DNS lookups, HTTP headers, WAF
   identification and DNS enumeration.
2. Network/service discovery: Nmap scans within the approved scope.
3. Web enumeration: review of links, robots.txt, sitemap.xml
   and discovered application paths.
4. Authentication assessment: review of login responses,
   username-enumeration indicators and SQL-injection behaviour, where
   validated by the assessment evidence.
5. Document-security review: assessment of encrypted PDF protection
   using the assigned NetworkWalks tools.
6. Exposure review: assessment of legacy paths and backup-file
   exposure.
7. Reporting: risk rating, remediation priorities and evidence
   organization.
   
🛠️ Tools and technologies
- Kali Linux
- WHOIS
- WhatWeb
- Nslookup
- cURL
- Wafw00f
- DNSRecon
- Nmap
- Browser Developer Tools / Burp Suite
- NetworkWalks Hash Calculator
- NetworkWalks Password Cracker

🔎 Findings summary
The supplied Week 4 project reference describes the following findings.


  Finding                                                   Reference severity
  SQL injection affecting patient-portal authentication               Critical
Publicly accessible legacy database backup                          Critical
Unauthorized access risk to patient reports                         Critical
Weak protection of encrypted report PDFs                            Critical
Insufficient login rate limiting                                        High
Username enumeration through authentication messages                    High
Directory listing on a patient portal path                              High
Sensitive paths disclosed in robots.txt                             Medium
🛡️ Remediation priorities
1. Remove database backups and sensitive documents from public web
   directories.
2. Fix SQL injection using parameterized queries / prepared statements.
3. Enforce server-side authorization for every patient-report request.
4. Rotate any credentials or secrets that may have been exposed.
5. Disable directory listing and review legacy web-root content.
6. Use generic authentication errors, rate limiting, monitoring and
   MFA.
7. Review access logs and conduct an authorized retest after
   remediation.


⚖️ Responsible use and data handling
This repository is for educational and portfolio documentation. All
testing must be explicitly authorized and limited to the agreed target
and rules of engagement. Do not use the techniques against third-party
systems. Sensitive data encountered during testing must be minimized,
securely stored, reported through the approved channel, and excluded
from public GitHub.

📚 References
- PTES --- Penetration Testing Execution
  Standard
- OWASP Top 10
- OWASP Risk Rating
  Methodology
- NetworkWalks Week 4 project
  brief
  
👤 Author
Stefan Andrei Florin
Cybersecurity Intern --- NetworkWalks | Batch B084J
- LinkedIn: https://www.linkedin.com/in/stefan-andrei-b91223155/
