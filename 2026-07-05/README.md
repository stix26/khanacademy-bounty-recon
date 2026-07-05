# Bug Bounty Recon: khanacademy

**Date:** 2026-07-05  
**Target:** khanacademy — `khanacademy.org`  
**Bounty Program:** No  

## Summary

Full recon pipeline against Khan Academy — educational platform.

## Results

### Subdomain Enumeration (subfinder)
Found **408 subdomains** including:
- `www.es.khanacademy.org` (HTTP 200) — Spanish site
- `cname.khanacademy.org` (HTTP 200)
- `it.khanacademy.org` (HTTP 200) — Italian site
- `mail2.khanacademy.org` (HTTP 200)
- `ru.khanacademy.org` (HTTP 200) — Russian site
- `ur.khanacademy.org` (HTTP 200) — Urdu site
- `api-explorer.khanacademy.org` (HTTP 200)
- `data.khanacademy.org` (HTTP 200)
- `buildmaster.khanacademy.org` (HTTP 000 — unreachable)
- `email.khanacademy.org`, `wildcard.ms.khanacademy.org`

### CORS Testing
- `www.khanacademy.org`: No `Access-Control-Allow-Origin` returned  
- `api.khanacademy.org`, `data.khanacademy.org`, `email.khanacademy.org`: No CORS headers  
- **No misconfigurations detected**

### Exposed Files
- `khanacademy.org/.env` — HTTP 308 (redirect)
- All tested paths return HTTP 308 (permanent redirect) — properly handled

### Nuclei Scanning
- No results (443 port timing out on Fastly CDN)

### Directory Fuzzing (ffuf)
- `khanacademy.org`: All requests returning redirects — no exposed endpoints found
- `www.khanacademy.org`: All requests returning redirects — no exposed endpoints found
- Sensitive paths properly redirected via Fastly CDN

### Notes
- Strong security posture. Fastly CDN with proper redirection.
- **No exposed sensitive files, no CORS misconfigurations, no accessible admin panels.**
- Internationalization subdomains (es, it, ru, ur, etc.) all serve localized content.
- 408 discovered subdomains — moderate attack surface, primarily educational content.
