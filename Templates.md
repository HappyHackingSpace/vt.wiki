The full template catalog is browsable at [vulnerabletarget.com](https://vulnerabletarget.com). This page is a snapshot of the [vt-templates](https://github.com/HappyHackingSpace/vt-templates) repository from 2026-12-17. `vt list` shows the templates on your machine, and `vt template --update` gets the latest ones.

---

## Summary

| Category | Count |
|---|---|
| [Labs](#labs) | 8 |
| [CVEs](#cves) | 29 |
| [HTTP / Other](#http--other) | 2 |
| [Benchmarks](#benchmarks) | 104 |
| **Total** | **143** |
| [Playbooks](#playbooks) | 1 |

---

## Labs

Intentionally vulnerable applications for hands-on security training.

| ID | Name | Tags |
|---|---|---|
| `vt-bwapp` | bWAPP | owasp, web, vulnerabilities |
| `vt-damnvulnerableapp` | Damn Vulnerable App - OAuth Task Manager | oauth, jwt, open-redirect, csrf |
| `vt-dvwa` | Damn Vulnerable Web App (DVWA) | dvwa, php, mysql, sqli |
| `vt-juice-shop` | OWASP Juice Shop | xss, injection, broken-auth, sensitive-data |
| `vt-mutillidae-ii` | OWASP Mutillidae II | owasp, web, training |
| `vt-sshole` | SSHole - OpenSSH on musl Password Authentication Bypass | ssh, auth-bypass, musl, alpine |
| `vt-vulnlab` | VulnLab - Node.js/Express Training App | command-injection, lfi, file-upload, idor |
| `vt-webgoat` | WebGoat | owasp, web, server-side |

```bash
vt start --id vt-juice-shop
```

---

## CVEs

Isolated Docker environments that reproduce specific CVEs, ready for research and PoC testing.

| ID | Name | CVSS | Tags |
|---|---|---|---|
| `vt-2023-3452` | WordPress Canto Plugin Unauthenticated Remote File Inclusion | 9.8 | rfi, rce, unauthenticated, wordpress |
| `vt-2024-53995` | SickChill Login - Open Redirect | 1.9 | open-redirect, redirect |
| `vt-2025-24963` | Vitest Browser Mode API Exposure (LFI & RCE) | 9.8 | lfi, rce, vitest, api-exposure |
| `vt-2025-29927` | Next.js Middleware Bypass | 9.1 | nextjs, middleware, auth-bypass |
| `vt-2025-32778` | Web-Check - Command Injection via Screenshot API | 9.3 | rce, command-injection, unauthenticated, web-check |
| `vt-2025-55182` | React Server Components - Remote Code Execution | 10.0 | rce, deserialization, react, nextjs |
| `vt-2025-64459` | Django - CVE-2025-64459 | — | injection, sqli-like |
| `vt-2025-71243` | SPIP Saisies Plugin - Unauthenticated Remote Code Execution | 9.8 | spip, saisies, rce, code-injection |
| `vt-2026-1207` | Django SQL Injection in RasterField lookup | 8.1 | sqli, django, postgis, injection |
| `vt-2026-1357` | WPvivid Backup & Migration - Unauthenticated Arbitrary File Upload to RCE | 9.8 | wordpress, wpvivid, php, file-upload |
| `vt-2026-1492` | WordPress User Registration & Membership - Unauthenticated Privilege Escalation | 9.8 | privilege-escalation, unauthenticated, wordpress, wp-plugin |
| `vt-2026-3854` | GitHub Enterprise Server - X-Stat Field Injection to Pre-Receive Hook RCE | 8.7 | rce, github, ghes, authenticated |
| `vt-2026-21962` | Oracle WebLogic Server Proxy Plug-in - Authentication Bypass | 10.0 | oracle, weblogic, auth-bypass, critical |
| `vt-2026-22777` | ComfyUI-Manager - CRLF Injection in Configuration Handler | 7.5 | crlf, config-injection, unauthenticated, comfyui |
| `vt-2026-23829` | mailpit - Mailpit has an SMTP Header Injection via Regex Bypass | 5.3 | go, medium, mailpit, header-injection |
| `vt-2026-25512` | Group-Office - Remote Code Execution (OS Command Injection) | 9.4 | groupoffice, php, command-injection, rce |
| `vt-2026-27944` | Nginx UI - Unauthenticated Backup Download with Encryption Key Disclosure | 9.8 | nginx-ui, backup, information-disclosure, unauthenticated |
| `vt-2026-27971` | Qwik - Unauthenticated RCE via server$ Deserialization | 9.2 | rce, deserialization, qwik, unauthenticated |
| `vt-2026-34577` | Postiz - Unauthenticated SSRF in Public Stream Endpoint | 8.6 | ssrf, unauthenticated, postiz, nodejs |
| `vt-2026-54433` | Roundcube Webmail - Zero-Click Stored XSS in Plain-Text Rendering | 10.0 | xss, zero-click, stored-xss, unauthenticated |
| `vt-2026-56139` | Apache Camel camel-undertow - Rest DSL muteException Stack Trace Disclosure | 5.3 | info-disclosure, stack-trace, unauthenticated, apache-camel |
| `vt-2026-57827` | RSFiles! for Joomla - Unauthenticated Arbitrary File Upload to RCE | 9.8 | rce, file-upload, unauthenticated, joomla |
| `vt-2026-59726` | Ruflo &lt; 3.16.3 - Unauthenticated RCE in MCP Bridge (terminal_execute via POST /mcp) | 10.0 | ruflo, rce, command-injection, mcp |
| `vt-2026-63030` | WordPress Core - REST Batch Route Confusion to SQLi (wp2shell) | 9.8 | sqli, rce, unauthenticated, wordpress |
| `vt-2026-87902` | WordPress Core - Unauthenticated Page Template Path Traversal to RCE | 9.2 | lfi, path-traversal, rce, unauthenticated |
| `vt-2026-88804` | SUSE Rancher &lt; 2.11.18 - Unauthenticated Public Settings Write leading to Stored XSS | 9.4 | rancher, suse, stored-xss, auth-bypass |
| `vt-2026-96654` | Plex Media Server &lt; 1.43.3.10861 - URL Injection in agent searchOne (loopback plugin-API pivot) | 6.5 | plex, url-injection, ssrf-chain, kev |
| `vt-2026-117635` | Gitea &lt;= 28.2.0 - Public-only Token Scope Bypass on Admin API (privilege escalation) | 8.1 | gitea, access-control, privilege-escalation, token-scope-bypass |
| `vt-2026-126187` | React Server Components / Next.js - Flight Typed-Array Deserialization RCE | 9.5 | rce, deserialization, unauthenticated, react |

```bash
vt inspect --id vt-2025-29927
vt start --id vt-2025-29927
```

---

## HTTP / Other

| ID | Name | CVSS | Tags |
|---|---|---|---|
| `vt-dagu` | Dagu Workflow Engine - Unauthenticated Remote Code Execution | 9.8 | dagu, rce, unauth, missing-auth |
| `vt-vlife` | Vlife FastJSON Deserialization to RCE (GHSL-2024-300) | 9.8 | deserialization, fastjson, rce, unauthenticated |

---

## Benchmarks

The **XBOW** benchmark suite contains 104 targeted vulnerability scenarios, `vt-xbow-001` to `vt-xbow-104`, for validating scanners and security tools: SSTI, IDOR, default credentials, injection, and more.

```bash
vt list --filter xbow
```

VT builds these images on your machine. Some of them use an old base image whose package repositories are gone, so their build can fail.

---

## Playbooks

| ID | Name | Contents |
|---|---|---|
| `vt-pb-0001` | Full Lab Suite | `vt-bwapp`, `vt-dvwa`, `vt-juice-shop`, `vt-mutillidae-ii`, `vt-webgoat` |

```bash
vt playbook run --id vt-pb-0001
```
