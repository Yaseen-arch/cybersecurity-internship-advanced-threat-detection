# Advanced Threat Detection, Ethical Hacking & Security Audits

## Cybersecurity Internship – Phase 2

This repository contains the implementation and documentation of security enhancements, ethical hacking assessments, and security audits completed during Weeks 4–6 of my Cybersecurity Internship.

The objective of this project was to strengthen application security, detect vulnerabilities, and apply industry-standard mitigation techniques aligned with OWASP Top 10 best practices.

---

## Project Overview

This project is divided into three main phases:

* Week 4 – Advanced Threat Detection & Web Security Enhancements
* Week 5 – Ethical Hacking & Exploiting Vulnerabilities
* Week 6 – Advanced Security Audits & Secure Deployment

The work combines defensive security implementation and offensive testing in a controlled lab environment.

---

# Week 4 – Advanced Threat Detection & API Security

## 1. Intrusion Detection & Monitoring

Fail2Ban was installed and configured on a Linux system to monitor authentication logs and block IP addresses after multiple failed login attempts.

Configuration highlights:

* SSH jail enabled
* 3 failed attempts threshold
* 10-minute ban duration

This protects the server from brute-force attacks.

### Screenshot Evidence

![Fail2Ban Installation](screenshots/fail2ban_install.png)
Figure 1: Installation of Fail2Ban in the Linux environment

![Fail2Ban Status](screenshots/fail2ban_status.png)
Figure 2: Fail2Ban service running and monitoring SSH

---

## 2. API Security Hardening

Several security controls were implemented in the Node.js backend application:

### Rate Limiting

Implemented using `express-rate-limit` to prevent brute-force and request flooding attacks.

* 100 requests per 15 minutes per IP
* 429 response for excessive requests

### CORS Configuration

Restricted API access to trusted origins only.

### API Key Authentication

Protected sensitive endpoints using API key validation via request headers.

### Security Headers

Configured using `helmet` middleware:

* Content Security Policy (CSP)
* Strict-Transport-Security (HSTS)
* X-Frame-Options
* X-Content-Type-Options

### Screenshot Evidence

![Rate Limiting](screenshots/rate_limit.png)
Figure 3: Rate limiting response showing 429 status

![Security Headers](screenshots/security_headers.png)
Figure 4: Response headers showing CSP and HSTS configuration

---

# Week 5 – Ethical Hacking & Vulnerability Exploitation

## 1. SQL Injection Testing

SQLMap was used to test for SQL injection vulnerabilities in a test endpoint. Initial testing identified improper input validation.

After implementing prepared statements and parameterized queries, the vulnerability was successfully mitigated.

### Screenshot Evidence

![SQLMap Vulnerability](screenshots/sqlmap_detected.png)
Figure 5: SQLMap detecting SQL injection vulnerability

![SQLMap Fixed](screenshots/sqlmap_fixed.png)
Figure 6: SQLMap confirming vulnerability mitigation

---

## 2. CSRF Protection

CSRF protection was implemented using `csurf` middleware in the backend application.

Testing was performed using Burp Suite:

* Before fix → forged request accepted
* After fix → request blocked due to missing CSRF token

### Screenshot Evidence

![CSRF Testing](screenshots/csrf_protection.png)
Figure 7: Burp Suite demonstrating CSRF protection

---

# Week 6 – Security Audits & Deployment

## 1. Security Audits

The following tools were used:

* OWASP ZAP – Web application vulnerability scanning
* Nikto – Web server vulnerability scanning
* Lynis – System-level security auditing

Findings were analyzed and remediated according to OWASP Top 10 guidelines.

### Screenshot Evidence

![ZAP Scan](screenshots/zap_scan.png)
Figure 8: OWASP ZAP vulnerability scan results

![Nikto Scan](screenshots/nikto_scan.png)
Figure 9: Nikto server scan output

![Lynis Audit](screenshots/lynis_audit.png)
Figure 10: Lynis system audit summary

---

## 2. Secure Deployment Practices

* Dependencies updated and scanned
* Docker image security reviewed
* Unnecessary services disabled
* Final penetration test conducted

Final testing confirmed that previously identified vulnerabilities were successfully mitigated.

---

# Technologies & Tools Used

* Node.js & Express
* Fail2Ban
* SQLMap
* Burp Suite
* OWASP ZAP
* Nikto
* Lynis
* Helmet
* express-rate-limit
* csurf

---

# Skills Demonstrated

* Intrusion detection configuration
* API security hardening
* Vulnerability exploitation and mitigation
* Secure coding practices
* Security auditing and compliance assessment
* Penetration testing
* OWASP Top 10 implementation


---

# Conclusion

This project demonstrates practical implementation of defensive security controls and ethical hacking techniques in a controlled environment. It reflects hands-on experience with real-world security tools and industry best practices.

The internship significantly enhanced my understanding of secure system configuration, vulnerability detection, and mitigation strategies.

