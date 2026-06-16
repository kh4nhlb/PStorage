# 🛡️ Pentest Methodology

![Methodology](https://img.shields.io/badge/Type-Web%20%7C%20Infra-blue?style=flat-square)
![OWASP](https://img.shields.io/badge/Based%20on-OWASP%20Top%2010-red?style=flat-square)
![CVSS](https://img.shields.io/badge/Scoring-CVSS%20v3.1-orange?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=flat-square)

---

## 📋 Overview

```
[Recon] → [Scan] → [Vuln Assessment] → [Exploit] → [Post-Exploit] → [Report]
```

---

## 1. 🔍 Reconnaissance

<details>
<summary><b>Passive Recon</b> — click to expand</summary>

| Target | Tools / Technique |
|--------|-------------------|
| WHOIS / DNS | `whois`, `dig`, `dnsx` |
| Google Dorks | `site:`, `filetype:`, `inurl:` |
| Shodan / Censys | Exposed services, banners |
| Certificates | [crt.sh](https://crt.sh) — subdomain leak |
| Wayback / Crawl | `waybackurls`, `gau` |
| Code / Paste | GitHub, Pastebin — secrets leak |

</details>

<details>
<summary><b>Active Recon</b> — click to expand</summary>

```bash
# Subdomain enum
subfinder -d target.com | httpx -silent
amass enum -d target.com

# Port scan
nmap -sC -sV -p- --min-rate 5000 -oN nmap.txt target.com

# Web fingerprint
whatweb https://target.com

# Dir brute
ffuf -u https://target.com/FUZZ -w wordlist.txt -mc 200,301,302,403
```

</details>

---

## 2. 🔭 Scanning & Enumeration

<details>
<summary><b>Web Enumeration</b> — click to expand</summary>

```bash
# Crawl
katana -u https://target.com -d 5 -o crawl.txt

# JS analysis
linkfinder -i https://target.com/app.js -o cli
secretfinder -i https://target.com/app.js

# Parameter discovery
arjun -u https://target.com/api/endpoint
```

</details>

---

## 3. ⚡ Vulnerability Assessment

| Category | Tools |
|----------|-------|
| CVE scan | `nuclei -t cves/` |
| Web generic | `nikto`, `whatweb` |
| Manual | Burp Suite, browser devtools |
| Secrets | `trufflehog`, `gitleaks` |

> **Ưu tiên thứ tự:** Authentication → Authorization → Input Validation → Business Logic → Infra

---

## 4. 💥 Exploitation

<details>
<summary><b>Web Vulnerabilities</b> — click to expand</summary>

| Vulnerability | Severity | Notes |
|---------------|----------|-------|
| SQL Injection | 🔴 Critical | `sqlmap`, manual bypass |
| Command Injection | 🔴 Critical | blind vs. reflected |
| SSTI | 🔴 Critical | Jinja2, Twig, Freemarker |
| XXE | 🟠 High | external entity, OOB |
| SSRF | 🟠 High | cloud metadata, internal scan |
| IDOR | 🟠 High | horizontal & vertical privesc |
| Auth Bypass | 🟠 High | JWT none, OAuth misconfig |
| File Upload | 🟠 High | extension bypass, MIME spoof |
| Path Traversal | 🟡 Medium | `../`, URL encode |
| XSS | 🟡 Medium | reflected, stored, DOM |
| CSRF | 🟡 Medium | SameSite check |

</details>

<details>
<summary><b>Infrastructure</b> — click to expand</summary>

- Default credentials (admin/admin, root/root)
- Misconfigured cloud: S3 public bucket, open Redis, Elasticsearch
- Unpatched services — match CVE với version từ nmap

</details>

---

## 5. 🎯 Post-Exploitation

> ⚠️ Chỉ thực hiện trong scope đã được phê duyệt

- [ ] Privilege escalation (local → root/admin)
- [ ] Lateral movement mapping
- [ ] Sensitive data discovery (PoC screenshot only)
- [ ] Persistence demo (nếu trong scope)

---

## 6. 📝 Reporting

### Finding Template

```
Title     : [VulnType] - [Location]
Severity  : Critical / High / Medium / Low / Info
CVSS      : 9.8 (AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H)
CWE       : CWE-89

Description:
  ...

Steps to Reproduce:
  1.
  2.
  3.

Impact:
  ...

Recommendation:
  ...

References:
  - https://owasp.org/...
```

### Severity Scale

| Level | Color | CVSS |
|-------|-------|------|
| Critical | 🔴 | 9.0 – 10.0 |
| High | 🟠 | 7.0 – 8.9 |
| Medium | 🟡 | 4.0 – 6.9 |
| Low | 🟢 | 0.1 – 3.9 |
| Info | ⚪ | 0.0 |

---

## 7. ✅ Checklist

### Pre-Engagement
- [ ] Scope xác nhận (in-scope / out-of-scope)
- [ ] Rules of Engagement đã ký
- [ ] Môi trường test vs. production rõ ràng

### During Test
- [ ] Recon hoàn tất
- [ ] Subdomain + port scan xong
- [ ] Web crawl + JS analysis xong
- [ ] Nuclei scan xong
- [ ] Manual test OWASP Top 10
- [ ] Mọi finding đã reproduce + screenshot + request/response lưu lại

### Reporting
- [ ] Draft report xong
- [ ] CVSS scored cho từng finding
- [ ] Peer review report
- [ ] Deliverable gửi client
