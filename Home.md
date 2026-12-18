<p align="center">
  <a href="https://vulnerabletarget.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/HappyHackingSpace/vt/main/assets/brand/onion-cross-dark.svg">
      <img src="https://raw.githubusercontent.com/HappyHackingSpace/vt/main/assets/brand/onion-cross-light.svg" alt="Vulnerable Target" width="200" height="200">
    </picture>
  </a>
</p>

## Overview

**Vulnerable Target (VT)** is a CLI tool for security researchers and penetration testers to instantly deploy vulnerable environments. It uses Docker Compose under the hood and provides a single interface to list, start, stop, inspect, and group vulnerable applications — covering CVE proof-of-concepts, intentionally vulnerable labs, and security benchmarks.

Browse the full template catalog at [vulnerabletarget.com](https://vulnerabletarget.com).

> [!CAUTION]
> VT starts software that is vulnerable on purpose. Published ports listen on `127.0.0.1`, also when a template names another address. Run VT on an isolated machine and never expose a lab to the internet.

---

## Purpose & Use Cases

| Use Case | Description |
|---|---|
| Security Education | Learn ethical hacking and penetration testing techniques |
| Vulnerability Research | Reproduce and study real-world CVEs in an isolated environment |
| CTF Preparation | Practice Capture The Flag challenges |
| Security Tool Development | Validate scanners, fuzzers, and security automation |

Good first targets:

| Goal | Template |
|---|---|
| SQL injection and XSS | [vt-dvwa](https://github.com/HappyHackingSpace/vt-templates/tree/main/labs/vt-dvwa) |
| OWASP Top 10 | [vt-juice-shop](https://github.com/HappyHackingSpace/vt-templates/tree/main/labs/vt-juice-shop) |
| Guided lessons | [vt-webgoat](https://github.com/HappyHackingSpace/vt-templates/tree/main/labs/vt-webgoat) |
| Team training | [vt-mutillidae-ii](https://github.com/HappyHackingSpace/vt-templates/tree/main/labs/vt-mutillidae-ii) |
| A real CVE | [vt-2025-29927](https://github.com/HappyHackingSpace/vt-templates/tree/main/cves/vt-2025-29927) |

---

## Prerequisites

| Requirement | Version |
|---|---|
| Go | 1.26+ |
| Docker | Latest stable |
| Docker Compose | v2 (included with Docker Desktop) |
| Git | Any recent version |

---

## Installation

### Via `go install` (recommended)

```bash
go install github.com/happyhackingspace/vt/cmd/vt@latest
```

### Build from source

```bash
git clone https://github.com/HappyHackingSpace/vt.git
cd vt
go build -o vt cmd/vt/main.go
```

### Download a binary

Binaries for Linux, macOS, and Windows are on the [releases page](https://github.com/HappyHackingSpace/vt/releases).

---

## Quick Start

```bash
# 1. Browse the templates (the first run downloads the catalog)
vt list

# 2. Start a vulnerable environment; the last lines show its address
vt start --id vt-juice-shop

# 3. Check what is running and where it listens
vt ps

# 4. Remove it when finished
vt stop --id vt-juice-shop
```

---

## Wiki Contents

| Page | Description |
|---|---|
| [Usage](Usage) | All commands with flags, examples, and output |
| [Template-Structure](Template-Structure) | `index.yaml` and `docker-compose.yaml` format reference |
| [Playbooks](Playbooks) | Grouping and running multiple templates together |
| [Templates](Templates) | Catalog of all available templates |
| [Architecture](Architecture) | How the repos and components fit together |
| [Contributing](Contributing) | How to create and submit a new template |
