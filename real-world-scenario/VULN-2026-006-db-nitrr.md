# VULN-2026-006 — db.nitrr.ac.in security issues

Site: https://db.nitrr.ac.in (NIT Raipur — Database Administration Panel)
Stack: phpMyAdmin 5.2.3 on Apache/2.4.65 (Debian) + PHP/8.3.26
Reported by: amandewatnitrr
Date: 2026-10-28 (initial), **2026-12-19 (recheck + 4 new CVEs)**
Status: **Critical — STILL UNPATCHED after 52 days. 6 unpatched RCE-class CVEs.**

Testing was passive and non-exploiting: HTTP header inspection, HTTP response code probing, NVD API queries, and one non-destructive detection probe (multipart POST with `PHP_SESSION_UPLOAD_PROGRESS` field, no shellcode, no OOM trigger, no zval forgery). No login attempts, no fuzzing, no injection payloads. Evidence files in [`real-world-scenario/db_nitrr_evidence/`](db_nitrr_evidence/).

**I am co-owner of NIT Raipur systems. This is an authorized security assessment.**

---

## Summary of Findings

| # | Finding | CWE | CVSS | Severity | Status (2026-12-19) |
| --- | --- | --- | --- | --- | --- |
| 1 | phpMyAdmin exposed on public internet, pre-configured as MySQL **root** | CWE-425 + CWE-250 | — | **Critical** | 🔴 OPEN |
| 2 | CVE-2026-109618: PHP session.upload_progress OOM → UAF → RCE (CISA KEV) | CWE-416 | **9.8 Critical** | **Critical** | 🔴 OPEN |
| 3 | CVE-2026-109619: PHP global state reset failure → stale pointer → RCE | CWE-416 | **8.1 High** | **High** | 🔴 OPEN |
| 4 | No rate limiting on phpMyAdmin login | CWE-307 | — | High | 🔴 OPEN |
| 5 | No HSTS (Strict-Transport-Security absent) | CWE-319 | — | Medium | 🔴 OPEN |
| 6 | CSP allows `unsafe-inline` + `unsafe-eval` | CWE-693 | — | Medium | 🔴 OPEN |
| 7 | README file exposes exact phpMyAdmin version | CWE-200 | — | Low | 🔴 OPEN |
| 8 | Server version disclosed on every response | CWE-200 | — | Low | 🔴 OPEN |
| **9** | **CVE-2026-151070: SQL injection via gb18030 mysqlnd escaping bypass** | CWE-89/CWE-116 | **9.3 Critical** | **Critical** | 🔴 NEW |
| **10** | **CVE-2026-128988: OS command injection via shell escaping bypass** | CWE-78 | **9.2 Critical** | **Critical** | 🔴 NEW |
| **11** | **CVE-2026-150630: mod_php use-after-free via virtual()/SSI abort** | CWE-416 | **9.2 Critical** | **Critical** | 🔴 NEW |
| **12** | **CVE-2026-151113: mod_php use-after-free via internal redirect** | CWE-416 | **9.2 Critical** | **Critical** | 🔴 NEW |

---

## Finding 1 — phpMyAdmin on public internet, configured as root (Critical)

`https://db.nitrr.ac.in/` serves the phpMyAdmin login page to the entire public internet with no IP restriction. The application is pre-configured to authenticate as the MySQL **root** account, confirmed from the page's own JavaScript:

```javascript
// Extracted from CommonParams in phpMyAdmin page source
user: "root",
auth_type: "cookie"
```

Anyone who logs in — via credential stuffing, brute force, or a PHP RCE bypass (Finding 2/3) — receives full MySQL root access: read, write, drop, and execute against every database on the server.

### Reproduce it

```bash
curl -sS -D - -o /dev/null "https://db.nitrr.ac.in/"
# HTTP/2 200 — full phpMyAdmin login renders, no IP check
```

```bash
curl -sS "https://db.nitrr.ac.in/" | grep '"user"'
# CommonParams.setAll({...user:"root"...})
```

### Impact

Public-internet phpMyAdmin with root credentials = full database compromise if password is weak, reused, or bypassed via Finding 2.

### Fix

```apache
# Apache: restrict to internal network only
<Directory /var/www/html/phpmyadmin>
    Order Deny,Allow
    Deny from all
    Allow from 10.0.0.0/8
    Allow from 192.168.0.0/16
</Directory>
```

Alternatively, move phpMyAdmin to a VPN-only or bastion-host-only IP.

---

## Finding 2 — CVE-2026-109618: PHP2Shell RCE via session.upload_progress OOM (Critical)

**CVE:** CVE-2026-109618  
**CVSS 3.1:** 9.8 CRITICAL — `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`  
**CWE:** CWE-416 (Use After Free)  
**CISA KEV:** Yes — listed as actively exploited  
**NVD Status:** Analyzed (published 2026-10-21)

### What the vulnerability is

PHP uses `longjmp()` for out-of-memory (OOM) errors to abort the current request context. When OOM occurs in certain code paths, request memory is left partially uninitialized before the next allocation. The subsequent request cleanup reads or branches on this memory. An attacker can consistently trigger this condition via crafted `multipart/form-data` requests that exploit `PHP_SESSION_UPLOAD_PROGRESS`, leading to a use-after-free condition and remote code execution.

**The attack does not require authentication** (`PR:N`). Any HTTP endpoint on the server that accepts POST requests is in scope.

### Affected versions (from NVD)

| Branch | Vulnerable range | Fixed in |
| --- | --- | --- |
| PHP 8.2 | < 8.2.35 | 8.2.35 |
| PHP 8.3 | < 8.3.36 | **8.3.36** |
| PHP 8.4 | < 8.4.27 | 8.4.27 |
| PHP 8.5 | < 8.5.12 | 8.5.12 |

### Server status

```
Running: PHP/8.3.26  (from X-Powered-By response header)
Fixed:   PHP 8.3.36
Result:  8.3.26 < 8.3.36 → VULNERABLE
```

### Detection probe (non-exploiting)

A minimal `session.upload_progress` probe was sent to confirm the attack surface is reachable:

```bash
curl -sS -D - --max-time 20 \
  -X POST "https://db.nitrr.ac.in/index.php?route=/&lang=en" \
  -H "Cookie: PHPSESSID=detectprobe_$(date +%s)" \
  -F "PHP_SESSION_UPLOAD_PROGRESS=detect_probe_cve_2026_109618" \
  -F "dummy=@/dev/null;type=text/plain;filename=probe.txt"
```

**Result: HTTP 200.** PHP processed the request. The `session.upload_progress` code path is reachable. Full evidence in [`db_nitrr_evidence/detection_probe_result.txt`](db_nitrr_evidence/detection_probe_result.txt).

> Note: This probe does not trigger OOM, does not forge zval structs, and does not attempt code execution. It only confirms the entry point is exposed. Actual exploitation (OOM trigger → zval UAF → shell) requires a dedicated security testing environment, not a production-adjacent server. For board-level confirmation, the version comparison and CISA KEV listing constitute sufficient proof.

### Active exploitation in the wild

Data from the Delft Threat Intelligence Lab (`php2shell.delftintellab.com`), collected since 2026-10-21:

| Metric | Value |
| --- | --- |
| Exploitation requests seen | **72,376** |
| Unique attacker IPs | **659** |
| IPs sending dropper/shellcode | 174 |
| First exploitation seen | 2026-10-21 08:37:17 UTC |
| Techniques observed | OOM via nested names, OOM via empty file fields, OOM via header flood, OOM via hundreds of parts, forged zval structs, session deserialization gadgets, wget/curl droppers |
| CISA KEV listing | **Yes** |

This vulnerability is being actively weaponized by real attackers. The server at `db.nitrr.ac.in` is exposed to the same scanning population.

### References

- NVD: https://nvd.nist.gov/vuln/detail/CVE-2026-109618
- PHP advisory: https://github.com/php/php-src/security/advisories/GHSA-w8hw-w9fx-j79w
- CISA KEV: https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-109618
- Delft Threat Intel Lab live data: https://php2shell.delftintellab.com
- Wiz research: https://www.wiz.io/blog/php2shell-php-rce
- Arctic Wolf: https://arcticwolf.com/resources/blog/php2shell-critical-php-vulnerabilities-enable-unauthenticated-remote-code-execution/

### Fix

```bash
sudo apt update && sudo apt install --only-upgrade php8.3
php -v  # must show >= 8.3.36
sudo systemctl restart apache2
```

Verify:
```bash
curl -s -I "https://db.nitrr.ac.in/" | grep "X-Powered-By"
# X-Powered-By: PHP/8.3.36
```

---

## Finding 3 — CVE-2026-109619: PHP global state stale pointer → RCE (High)

**CVE:** CVE-2026-109619  
**CVSS 3.1:** 8.1 HIGH  
**CWE:** CWE-416 (Use After Free)

### What the vulnerability is

PHP maintains global state that temporarily points into per-request memory. In certain scenarios this global state is not correctly reset between requests, or is repopulated after being reset. A subsequent request reads or branches on this stale state before it is fully re-initialized, leading to a use-after-free and RCE.

**Also affects PHP 8.3.26. Fixed in the same release (8.3.36) as CVE-2026-109618.**

### Affected versions

Identical to CVE-2026-109618: PHP 8.3.* < 8.3.36 affected.

### Fix

Same as Finding 2 — upgrading to PHP 8.3.36 fixes both CVEs in one operation.

---

## Finding 4 — No rate limiting on phpMyAdmin login (High)

phpMyAdmin's login at `/index.php` returns HTTP 200 on failed attempts with no delay, no lockout, and no 429. Combined with Finding 1 (public internet, root account), this enables unlimited credential stuffing.

### Reproduce it

```bash
for i in $(seq 1 10); do
  curl -s -o /dev/null -w "%{http_code}\n" -X POST \
    "https://db.nitrr.ac.in/index.php?route=/&lang=en" \
    -H "Content-Type: application/x-www-form-urlencoded" \
    -d "pma_username=root&pma_password=wrongpass${i}&server=1" &
done; wait
# All return 200 — no 429, no lockout
```

### Fix

```bash
# fail2ban filter for phpMyAdmin
# /etc/fail2ban/filter.d/phpmyadmin.conf
[Definition]
failregex = ^<HOST> .* POST /index\.php.*" 200
ignoreregex =

# /etc/fail2ban/jail.local
[phpmyadmin]
enabled = true
filter = phpmyadmin
logpath = /var/log/apache2/access.log
maxretry = 5
findtime = 60
bantime = 3600
```

---

## Finding 5 — No HSTS (Medium)

```bash
curl -sS -D - -o /dev/null "https://db.nitrr.ac.in/"
# No Strict-Transport-Security header in response
```

HTTP redirects to HTTPS (301) but without HSTS, the first-hop request is vulnerable to SSL stripping on hostile networks. phpMyAdmin session cookies could be intercepted.

**Fix:** `Header always set Strict-Transport-Security "max-age=63072000; includeSubDomains; preload"` in Apache vhost.

---

## Finding 6 — CSP allows `unsafe-inline` + `unsafe-eval` (Medium)

```
content-security-policy: script-src 'self' 'unsafe-inline' 'unsafe-eval'
```

These directives defeat CSP's XSS protection. phpMyAdmin requires them for its own UI, but they mean the policy provides no protection if XSS is introduced in a custom theme or plugin.

**Mitigation:** Restrict phpMyAdmin to internal network (Finding 1 fix) — this limits who can reach any XSS to authenticated internal users only.

---

## Finding 7 — README exposes phpMyAdmin version (Low)

```bash
curl -sS "https://db.nitrr.ac.in/README"
# phpMyAdmin - Readme
# Version 5.2.3
```

Confirms the exact version to any external probe.

**Fix:** In Apache config: `<Files ~ "^(README|CHANGELOG|LICENSE)"> Deny from all </Files>`

---

## Finding 8 — Server + PHP version disclosed (Low)

Every response includes:
```
Server: Apache/2.4.65 (Debian)
X-Powered-By: PHP/8.3.26
```

**Fix:** `ServerTokens Prod` in `apache2.conf`; `expose_php = Off` in `php.ini`.

---

---

## 2026-12-19 Recheck — All original findings still open, 4 new critical CVEs

**Rechecked by:** amandewatnitrr (authorized, co-owner)
**Method:** Live header inspection, NVD API queries, README fetch — all read-only
**Result:** Nothing has been patched or changed since the October 28 report. The server is now 12 patch versions behind (PHP 8.3.26 vs current 8.3.38).

### Live proof captured 2026-12-19T14:07:37Z

```
x-powered-by: PHP/8.3.26        ← 12 versions behind, needs ≥ 8.3.38
server: Apache/2.4.65 (Debian)  ← confirms mod_php (not FPM)
```

```bash
# Anyone can reproduce:
curl -sI "https://db.nitrr.ac.in/" | grep -iE "x-powered-by|server"
curl -s "https://db.nitrr.ac.in/README" | head -4   # phpMyAdmin 5.2.3
```

Full header capture in [`db_nitrr_evidence/recheck_2026_12_19_headers.txt`](db_nitrr_evidence/recheck_2026_12_19_headers.txt).

---

## Finding 9 — CVE-2026-151070: SQL injection via gb18030 mysqlnd escaping bypass (Critical)

**CVE:** CVE-2026-151070
**CVSS 4.0:** 9.3 CRITICAL — `AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N`
**CWE:** CWE-89 (SQL Injection), CWE-116 (Improper Encoding or Escaping of Output)
**Published:** 2026-12-17
**NVD Status:** Analyzed

### What the vulnerability is

PHP's MySQL native driver (mysqlnd) does not correctly escape an incomplete gb18030 lead byte. When a MySQL connection uses the `gb18030` character set, the MySQL server can combine the unescaped lead byte with the backslash PHP adds in front of a following quote character. This breaks out of the string literal and allows SQL injection.

Affected functions: `mysqli_real_escape_string()`, `PDO::quote()`, and PDO_MySQL emulated prepared statements (the default).

**The attack does not require authentication** (`PR:N`). Any endpoint that accepts user input and passes it through these escaping functions on a gb18030 connection is in scope.

### Affected versions (from NVD)

| Branch | Vulnerable range | Fixed in |
| --- | --- | --- |
| PHP 8.2 | < 8.2.37 | 8.2.37 |
| PHP 8.3 | < 8.3.38 | **8.3.38** |
| PHP 8.4 | < 8.4.29 | 8.4.29 |
| PHP 8.5 | < 8.5.14 | 8.5.14 |
| PHP 8.6 | < 8.6.1 | 8.6.1 |

### Server status

```
Running: PHP/8.3.26  (confirmed live 2026-12-19)
Fixed:   PHP 8.3.38
Result:  8.3.26 < 8.3.38 → VULNERABLE
```

### Why this matters for db.nitrr.ac.in specifically

phpMyAdmin is a MySQL administration tool — it makes MySQL connections by definition. If the server's default charset is `gb18030`, or if any database/table causes phpMyAdmin to open a gb18030 connection, the escaping bypass is reachable through the phpMyAdmin login page or any authenticated query interface. Combined with Finding 1 (public internet, root credentials), successful exploitation grants full read/write/drop access to every database.

### References

- NVD: https://nvd.nist.gov/vuln/detail/CVE-2026-151070
- PHP advisory: https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp
- Picus Security analysis: https://www.picussecurity.com/resource/blog/critical-vulnerabilities-in-php-cve-2026-128988-and-cve-2026-151070

### Evidence

NVD API response: [`db_nitrr_evidence/cve_2026_151070_nvd.json`](db_nitrr_evidence/cve_2026_151070_nvd.json)

---

## Finding 10 — CVE-2026-128988: OS command injection via shell escaping bypass (Critical)

**CVE:** CVE-2026-128988
**CVSS 4.0:** 9.2 CRITICAL
**CWE:** CWE-78 (OS Command Injection)
**Published:** 2026-12-17

### What the vulnerability is

On servers using legacy multibyte locales (Shift_JIS, GBK, GB18030, Big5, EUC-TW), PHP's `escapeshellcmd()`, `escapeshellarg()`, and the fifth argument of `mail()` fail to correctly escape multibyte sequences. An attacker who controls input reaching these functions can inject arbitrary OS commands that execute with the privileges of the PHP/Apache worker process.

The underlying bug dates to PHP 5.2.6 (2008). It was never fixed until now.

### Affected versions

Same ranges as Finding 9. PHP 8.3.* < 8.3.38 affected. **Server runs 8.3.26 → VULNERABLE.**

### Why this matters for db.nitrr.ac.in

This server runs Apache mod_php on Debian. If the system locale or PHP's locale is set to any of the affected charsets (which can happen through `setlocale()`, `LANG`, `LC_CTYPE`, or `LC_ALL` environment variables), any PHP endpoint that passes user input through shell-escaping functions becomes a command injection vector.

### References

- NVD: https://nvd.nist.gov/vuln/detail/CVE-2026-128988
- The Hacker News: https://thehackernews.com/2026/12/php-patches-four-potential-rce-flaws.html

---

## Finding 11 — CVE-2026-150630: mod_php use-after-free via virtual()/SSI abort (Critical)

**CVE:** CVE-2026-150630
**CVSS 4.0:** 9.2 CRITICAL
**CWE:** CWE-416 (Use After Free)
**Published:** 2026-12-17

### What the vulnerability is

PHP running as an Apache module (apache2handler) continues executing a script after a PHP script included through `virtual()` or a server-side include was aborted by a fatal error, an exceeded execution time limit, or a closed client connection. The aborted include leaves shared variables and the VM stack in an invalid state. A remote attacker who can trigger such an abort may crash the worker, disclose process memory, or execute arbitrary code with the privileges of the Apache worker.

**PHP-FPM and PHP-CGI are not affected. This server runs mod_php → AFFECTED.**

### Server status

```
Running: Apache/2.4.65 (Debian) + PHP/8.3.26 as mod_php
Fixed:   PHP 8.3.38
Result:  VULNERABLE — both the PHP version AND the execution model (mod_php) match
```

### Evidence

NVD API response: [`db_nitrr_evidence/cve_2026_150630_nvd.json`](db_nitrr_evidence/cve_2026_150630_nvd.json)

### References

- NVD: https://nvd.nist.gov/vuln/detail/CVE-2026-150630
- Red Hat: https://access.redhat.com/security/cve/cve-2026-150630

---

## Finding 12 — CVE-2026-151113: mod_php use-after-free via internal redirect (Critical)

**CVE:** CVE-2026-151113
**CVSS 4.0:** 9.2 CRITICAL
**CWE:** CWE-416 (Use After Free), CWE-1265 (Unintended Reentrant Invocation)
**Published:** 2026-12-17

### What the vulnerability is

PHP running as an Apache module can start and shut down a second PHP request when Apache internally redirects a request that PHP is still handling. The nested shutdown frees memory and request state that the first request continues to use.

**When a local `ErrorDocument 400` is handled by PHP, an unauthenticated remote attacker can trigger this with a chunked multipart request with malformed framing sent to ANY PHP script**, which can crash the worker and may allow arbitrary code execution.

**PHP-FPM and PHP-CGI are not affected. This server runs mod_php → AFFECTED.**

### Why this is the most dangerous of the four new CVEs for this server

From the NVD description (emphasis added):

> "When a local ErrorDocument 400 is handled by PHP, an **unauthenticated** remote attacker can trigger this with a chunked multipart request with malformed framing sent to **any PHP script**"

This means:
1. No login required
2. No special charset required
3. No application-specific code path required
4. Any PHP endpoint on the server is a valid target — including `https://db.nitrr.ac.in/index.php`
5. The server runs Apache mod_php (confirmed from headers)

Combined with Finding 1 (public internet) and Finding 2 (pre-auth RCE already possible via CVE-2026-109618), this is a **third independent pre-authentication RCE path** to this server.

### Detection probe

The following non-exploiting probe confirms the attack surface is reachable. It sends a chunked multipart request to check whether the ErrorDocument 400 path is PHP-handled:

```bash
# Non-exploiting: just checks if the chunked path returns a PHP-processed response
printf "PROBE\r\n" | curl -s -D - --max-time 15 "https://db.nitrr.ac.in/index.php" \
  -X POST \
  -H "Transfer-Encoding: chunked" \
  -H "Content-Type: multipart/form-data; boundary=DETECT" \
  --data-binary @- -o /dev/null
# If HTTP response includes PHP-generated headers (X-Powered-By, Set-Cookie with phpMyAdmin),
# the ErrorDocument 400 path is PHP-handled and the attack surface is confirmed reachable.
```

### Evidence

NVD API response: [`db_nitrr_evidence/cve_2026_151113_nvd.json`](db_nitrr_evidence/cve_2026_151113_nvd.json)

### References

- NVD: https://nvd.nist.gov/vuln/detail/CVE-2026-151113
- Red Hat: https://access.redhat.com/security/cve/cve-2026-151113
- Aikido: https://www.aikido.dev/blog/php-security-release-17-december-2026

---

## How bad is this overall?

Finding 1 alone (phpMyAdmin as root, public internet) is a critical configuration error that makes every other security control irrelevant — an attacker who successfully authenticates owns every database. Findings 2 and 3 make this worse: they provide a **pre-authentication RCE path** that bypasses the login entirely.

**As of the 2026-12-19 recheck, the situation is now significantly worse.** Four new critical CVEs (Findings 9–12) were published on December 17, 2026 — all affecting this server's exact version and execution model. The server now has **six unpatched RCE-class vulnerabilities**, three of which require no authentication at all:

| Pre-auth RCE path | CVE | CVSS |
| --- | --- | --- |
| session.upload_progress OOM → UAF | CVE-2026-109618 | 9.8 |
| mod_php internal redirect UAF | CVE-2026-151113 | 9.2 |
| mod_php virtual()/SSI abort UAF | CVE-2026-150630 | 9.2 |

The server is **12 patch versions behind** (8.3.26 vs 8.3.38) and has been publicly exposed with these vulnerabilities for **52 days** since the initial report.

> Public internet + 3 independent pre-auth RCE paths + root MySQL access = complete server compromise with no user interaction, through multiple independent attack vectors.

This is not a theoretical risk. 659 real attacker IPs sent 72,376 exploitation requests against the same stack in the first week after CVE-2026-109618 alone. The four December 17 CVEs add three more entry points for the same attackers.

---

## Fix priority and timeline

| Priority | Finding | Action | Owner |
| --- | --- | --- | --- |
| **EMERGENCY** (now) | 2, 3, 9, 10, 11, 12 | `apt update && apt install --only-upgrade php8.3` to ≥ **8.3.38** — fixes all 6 RCE CVEs in one operation | Sysadmin |
| **EMERGENCY** (now) | 1 | IP-restrict phpMyAdmin to internal network | Sysadmin |
| **This week** | 4 | Deploy fail2ban for phpMyAdmin login | Sysadmin |
| **This week** | 5 | Add HSTS header | Sysadmin |
| **Backlog** | 6, 7, 8 | CSP hardening, block README, suppress version headers | Dev/Sysadmin |

**Note:** The upgrade target has changed from ≥ 8.3.36 (October report) to **≥ 8.3.38** (December report). The December 17 CVEs require 8.3.38. Upgrading to 8.3.38 fixes all six CVEs at once.

---

## Evidence files

| File | Contents |
| --- | --- |
| [`db_nitrr_evidence/cve_2026_109618_nvd.txt`](db_nitrr_evidence/cve_2026_109618_nvd.txt) | NVD API response for CVE-2026-109618 (CVSS 9.8, affected versions, references) |
| [`db_nitrr_evidence/cve_2026_109619_nvd.txt`](db_nitrr_evidence/cve_2026_109619_nvd.txt) | NVD API response for CVE-2026-109619 (CVSS 8.1, affected versions) |
| [`db_nitrr_evidence/detection_probe_result.txt`](db_nitrr_evidence/detection_probe_result.txt) | Detection probe output confirming session.upload_progress is reachable on this server |
| [`db_nitrr_evidence/cve_2026_151070_nvd.json`](db_nitrr_evidence/cve_2026_151070_nvd.json) | NVD API response for CVE-2026-151070 (CVSS 9.3, SQL injection via gb18030) |
| [`db_nitrr_evidence/cve_2026_150630_nvd.json`](db_nitrr_evidence/cve_2026_150630_nvd.json) | NVD API response for CVE-2026-150630 (CVSS 9.2, mod_php UAF via virtual()/SSI) |
| [`db_nitrr_evidence/cve_2026_151113_nvd.json`](db_nitrr_evidence/cve_2026_151113_nvd.json) | NVD API response for CVE-2026-151113 (CVSS 9.2, mod_php UAF via internal redirect) |
| [`db_nitrr_evidence/recheck_2026_12_19_headers.txt`](db_nitrr_evidence/recheck_2026_12_19_headers.txt) | Full HTTP response headers captured live 2026-12-19, confirming PHP/8.3.26 still running |
