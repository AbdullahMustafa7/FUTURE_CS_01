# OWASP Juice Shop Security Assessment

## 1. Project Overview
This project documents a hands-on security assessment of the OWASP Juice Shop, a deliberately vulnerable web application. The assessment was conducted using manual ethical hacking techniques to identify and exploit common web application vulnerabilities aligned with the OWASP Top 10.

## 2. Scope
- **Target Application:** OWASP Juice Shop (Local Deployment)
- **Testing Approach:** Manual Penetration Testing
- **Environment:** Kali Linux, Mozilla Firefox

## 3. Vulnerabilities Identified
The following security issues were successfully identified and exploited:

### Broken Access Control
Gaining unauthorized access to the administrative section of the application.

### DOM-Based Cross-Site Scripting (XSS)
Executing client-side scripts through unsafe handling of the Document Object Model (DOM).

### Confidential Data Exposure
Accessing sensitive documents and internal information not intended for public view.

### Improper Error Handling
Triggering unhandled errors that reveal internal application logic and system behavior.

### Security Misconfigurations
Identifying weak or missing security controls that leave the system vulnerable.

## 4. OWASP Top 10 Mapping

| Vulnerability | OWASP Top 10 Category |
|--------------|----------------------|
| DOM-Based XSS | A03:2021 – Injection |
| Broken Access Control | A01:2021 – Broken Access Control |
| Confidential Data Exposure | A02:2021 – Cryptographic Failures |
| Improper Error Handling | A05:2021 – Security Misconfiguration |

## 5. Evidence & Documentation
Detailed findings are documented in the attached PDF report, including:
- Proof-of-Concept (PoC)
- Screenshots
- Risk and impact analysis
- Remediation recommendations

## 6. Tools Used
- **Vulnerable Application:** OWASP Juice Shop
- **Operating System:** Kali Linux
- **Browser:** Mozilla Firefox
- **Methodology:** Manual Penetration Testing

## 7. Disclaimer
This project was conducted strictly for educational purposes on a deliberately vulnerable application. No real-world systems were targeted.
