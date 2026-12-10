# Day 2: Automated DAST & Container Image Vulnerability Scanning

## Objective
Deploy an intentionally vulnerable application (**OWASP Juice Shop**) in Docker and perform automated Dynamic Application Security Testing (**OWASP ZAP**) alongside container image vulnerability scanning (**Trivy**) to identify web and supply-chain risks.

## Tools & Commands Used
- **Target:** `bkimminich/juice-shop:latest` (running on `localhost:3000`)
- **DAST Scanner:** `ghcr.io/zaproxy/zaproxy:stable` (`zap-baseline.py`)
- **Container / SCA Scanner:** `aquasec/trivy:latest` (`image --severity HIGH,CRITICAL`)

---

## Key Findings & Remediation

### 1. Missing Content Security Policy (CSP) Header (DAST - OWASP ZAP)
- **Risk:** Medium — Without a strict `Content-Security-Policy` header, the browser permits inline scripts and untrusted external script sources, dramatically increasing the impact of Cross-Site Scripting (XSS) attacks.
- **Remediation:** Configure the web server or reverse proxy (e.g., Nginx/Helmet.js) to return a strict CSP header restricting script execution to trusted origins:
  ```http
  Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none';
