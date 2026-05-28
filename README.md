# Host Header Injection – BurpSuite Testing (PortSwigger Labs)

**Author:** Vignesh S | Cybersecurity Analyst Intern @ First Quadrant Labs  
**Tools:** BurpSuite Community Edition, PortSwigger Web Security Academy  
**CVSS Score:** 9.1 (Critical)

## Overview
Security assessment of HTTP Host Header Injection vulnerabilities using BurpSuite 
in a controlled lab environment. Three real-world attack scenarios demonstrated 
with full proof-of-concept evidence.

## Labs Completed
| Lab | Vulnerability | Severity |
|-----|--------------|----------|
| Lab 1 | Basic Password Reset Poisoning | Critical |
| Lab 2 | Host Header Authentication Bypass | Critical |
| Lab 3 | Password Reset Poisoning via Dangling Markup | High–Critical |

## Attack Scenarios Demonstrated
- **Password Reset Poisoning** – Manipulated Host header redirects reset token to attacker domain → full account takeover
- **Authentication Bypass** – Changed Host to `localhost` to bypass access controls → unauthorized admin access
- **Dangling Markup Injection** – HTML injection via Host header exfiltrates reset tokens from victim's email

## Tools & Environment
- BurpSuite Community Edition (Proxy + Repeater modules)
- PortSwigger Web Security Academy (sandboxed labs)
- Windows 11, Chrome, local proxy on 127.0.0.1:8080

## Key Findings
- CVSS v3.1 Base Score: **9.1 Critical** — `AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:L`
- All three labs solved with full exploitation proof
- Video demonstration included (see report appendix)

## Mitigation Recommendations
- Whitelist trusted domains server-side; reject unexpected Host headers
- Hardcode base URLs for password reset and auth flows — never use raw Host header
- Configure reverse proxies to strip/validate `X-Forwarded-Host`
- Implement proper cache key separation

## Report
Full technical report with screenshots, request/response logs, and reproduction 
steps included as PDF in this repository.

## References
- [PortSwigger – HTTP Host Header Attacks](https://portswigger.net/web-security/host-header)
- [OWASP – Testing for Host Header Injection](https://owasp.org)
- [CVSS v3.1 Specification](https://www.first.org/cvss/)
