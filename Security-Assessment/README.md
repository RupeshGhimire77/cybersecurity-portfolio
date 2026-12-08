
# End-to-End Security Assessment and Penetration Testing

## Project Overview

This project documents a hands-on security assessment conducted as part of my cybersecurity training and practical learning.

The objective was to understand and perform the different stages of a security assessment, including reconnaissance, vulnerability scanning, exploitation, password auditing, and security remediation.

The assessment was conducted exclusively in authorized, deliberately vulnerable lab environments, including OWASP Juice Shop, DVWA (Damn Vulnerable Web Application), and Metasploitable2.

The project helped me gain practical experience with common security tools, identify vulnerabilities, understand their potential impact, and explore appropriate remediation techniques.

## Objectives

- Understand the fundamentals of ethical hacking and penetration testing.
- Perform passive and active reconnaissance.
- Identify potential vulnerabilities through automated scanning.
- Demonstrate selected vulnerabilities in controlled lab environments.
- Perform password security auditing using sample password hashes.
- Understand the impact of common web application vulnerabilities.
- Recommend security improvements and verify selected remediations.

## Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Kali Linux | Security testing environment |
| Nmap | Port scanning and service/version detection |
| Whois | Domain registration information gathering |
| Nslookup / Dig | DNS enumeration |
| Shodan | Passive reconnaissance and service discovery |
| OpenVAS / Greenbone | Automated vulnerability scanning |
| Metasploit Framework | Controlled vulnerability exploitation |
| John the Ripper | Dictionary-based password hash auditing |
| Hashcat | Attempted password hash auditing |
| OWASP Juice Shop | Web application security testing |
| DVWA | Practicing common web vulnerabilities |
| Metasploitable2 | Vulnerable machine for exploitation practice |

## Assessment Methodology

The project followed a structured penetration-testing workflow:

### 1. Research and Planning
- Reviewed cybersecurity fundamentals, including the CIA Triad.
- Studied common attack categories and ethical hacking principles.
- Established the scope and authorization boundaries of the assessment.

### 2. Reconnaissance
- Used Whois and DNS lookup utilities to gather domain-related information.
- Used Shodan for passive reconnaissance.
- Used Nmap for active reconnaissance, port scanning, and service identification.

### 3. Vulnerability Scanning
- Performed automated vulnerability scanning using OpenVAS / Greenbone.
- Reviewed scan results to identify potential security weaknesses.
- Examined vulnerability severity and associated risks.

### 4. Vulnerability Exploitation
- Used Metasploit Framework to demonstrate a known vulnerable service in the Metasploitable2 lab.
- Practiced web application vulnerabilities using OWASP Juice Shop and DVWA.
- Demonstrated the potential impact of identified vulnerabilities in controlled environments.

### 5. Password Security Auditing
- Used John the Ripper to perform a dictionary attack against intentionally weak sample password hashes.
- Examined why weak passwords and unsuitable password-hashing practices create security risks.
- Attempted to use Hashcat, but the lab environment lacked the required OpenCL/GPU support.

### 6. Remediation and Verification
- Documented recommended fixes for the identified vulnerabilities.
- Explored secure coding practices and configuration improvements.
- Re-tested selected vulnerabilities against hardened configurations, including DVWA's High security level.

## Key Findings and Practical Exercises

| Finding / Exercise | Description |
|---|---|
| Weak TLS Configuration | OpenVAS identified a Medium-severity weak TLS cipher configuration. |
| vsftpd 2.3.4 Backdoor | Demonstrated the Critical unauthenticated remote-root vulnerability in the deliberately vulnerable Metasploitable2 environment. |
| SQL Injection | Practiced SQL injection against a vulnerable web application. |
| Cross-Site Scripting (XSS) | Demonstrated stored and DOM-based XSS in the training applications. |
| Cross-Site Request Forgery (CSRF) | Explored how unauthorized state-changing requests can be triggered through a vulnerable application. |
| Password Hash Auditing | Cracked intentionally weak sample password hashes using a dictionary attack. |

## Security Recommendations

Based on the exercises and findings, the project explored several security improvements:

- Replace outdated and vulnerable software with maintained, patched versions.
- Use secure TLS configurations and disable weak cipher suites.
- Use parameterized queries and prepared statements to prevent SQL injection.
- Apply context-aware output encoding and Content Security Policy to reduce XSS risks.
- Implement CSRF tokens and appropriate cookie security attributes.
- Store passwords using modern password-hashing algorithms such as bcrypt, scrypt, or Argon2 with unique salts.
- Enforce strong authentication practices and MFA for privileged accounts.
- Validate input on the server side and enforce proper authorization checks.
- Monitor and log security-relevant events.
- Perform regular vulnerability scanning and security assessments.

## Key Learning Outcomes

Through this project, I gained practical exposure to:

- Passive and active reconnaissance techniques.
- Network scanning and service enumeration.
- Automated vulnerability assessment.
- Basic exploitation techniques in controlled environments.
- Common web application vulnerabilities and their impact.
- Password security and hash auditing.
- Vulnerability analysis, reporting, and remediation.
- Ethical hacking practices and responsible testing boundaries.

## Project Report

The complete security assessment report, including methodology, practical exercises, evidence, findings, and remediation recommendations, is available in this repository.

**Report:** `Security_Assessment_Report.pdf`

## Ethical and Legal Disclaimer

All practical exercises were performed within deliberately vulnerable, authorized training environments or designated public testing sites.

No production systems, unauthorized third-party infrastructure, or real user data were targeted during this project.

This project is intended for educational purposes and demonstrates practical cybersecurity learning in a controlled environment.

---

**Project Category:** Cybersecurity | Vulnerability Assessment | Penetration Testing  
**Environment:** Kali Linux  
**Focus Areas:** Reconnaissance, Vulnerability Scanning, Exploitation, Web Application Security, Password Auditing, and Remediation
