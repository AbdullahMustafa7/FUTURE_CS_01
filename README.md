OWASP Juice Shop Security Assessment
Project Overview

This project documents a hands-on security assessment of the OWASP Juice Shop vulnerable web application. The assessment was conducted using manual ethical hacking techniques to identify and exploit common web application vulnerabilities aligned with the OWASP Top 10.

Scope

Target Application: OWASP Juice Shop (local deployment)

Testing Approach: Manual penetration testing

Environment: Kali Linux, Firefox

Vulnerabilities Identified

The following security issues were successfully identified and exploited:

Broken Access Control (Admin section access)

DOM-Based Cross-Site Scripting (XSS)

Confidential Data Exposure

Improper Error Handling

Security Misconfigurations

OWASP Top 10 Mapping

A03: Injection – DOM-Based XSS

A05: Security Misconfiguration – Improper error handling

A01: Broken Access Control – Unauthorized admin access

A02: Cryptographic Failures – Sensitive data exposure

Evidence

All findings are documented in the attached PDF security report, which includes:

Proof-of-concept exploitation

Screenshots

Impact analysis

Remediation recommendations

Tools Used

OWASP Juice Shop

Mozilla Firefox

Kali Linux

Manual testing techniques

Disclaimer

This project was conducted strictly for educational purposes on a deliberately vulnerable application. No real-world systems were targeted.
