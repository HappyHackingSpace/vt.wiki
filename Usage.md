Complete reference for all `vt` commands. Run `vt --help` or `vt <command> --help` at any time for inline help.

---

## Global Flags

| Flag | Shorthand | Default | Description |
|---|---|---|---|
| `--verbosity` | `-v` | `info` | Log level: `debug`, `info`, `warn`, `error`, `fatal`, `panic` |
| `--help` | | | Show help and the banner |
| `--version` | | | Print the current version |

---

## `vt list` — Find a Template

Lists the templates, sorted by ID.

```bash
vt list

# Search in the ID and the name (substring, case-insensitive)
vt list --filter juice

# Filter by tag (exact tag, case-insensitive); one matching tag is enough
vt list --tags sqli,xss

# Both filters together
vt list --filter wordpress --tags rce
```

Example output of `vt list --filter juice` (tags shortened):

```
+---------------+------------------+---------+----------------------------------+------+---------------------+
| ID            | NAME             | AUTHOR  | TARGETS                          | TYPE | TAGS                |
+---------------+------------------+---------+----------------------------------+------+---------------------+
| vt-juice-shop | OWASP Juice Shop | hhsteam | nodejs, angular, express, sqlite | Lab  | xss, injection, ... |
+---------------+------------------+---------+----------------------------------+------+---------------------+
there are 1 templates
```

---

## `vt template` — Manage the Template Catalog

### List all templates

```bash
vt template --list
# or
vt template -l
```

### Filter templates by tag

`--filter` matches part of a tag and works only with `--list`. To search in the ID or the name, use `vt list --filter`.

```bash
vt template --list --filter <tag>
# or
vt template -l -f <tag>
```

Examples:

```bash
# Show only PHP-based templates
vt template --list --filter php

# Show only OWASP projects
vt template --list --filter owasp

# Find SQL-related templates
vt template --list --filter sql

# Find CVE templates for Next.js
vt template --list --filter nextjs
```

### Sync templates from the remote repository

Clones the [vt-templates](https://github.com/HappyHackingSpace/vt-templates) repo into `~/vt-templates`, or updates the existing clone. The first command that needs a template also makes this clone.

```bash
vt template --update
# or
vt template -u
```

The update keeps your untracked files, for example a template in development. It stops with an error and changes no file when `~/vt-templates`:

- has uncommitted changes to tracked files,
- has local commits that are not in its origin,
- holds files but is not a git repository.

---

## `vt inspect` — View Template or Playbook Details

Displays full metadata for a template or playbook as a formatted table.

```bash
vt inspect --id <template-id>
```

Examples:

```bash
vt inspect --id vt-juice-shop
vt inspect --id vt-2025-29927
vt inspect --id vt-pb-0001
```

**Fields shown:**

| Field | Description |
|---|---|
| ID | Unique identifier |
| Name | Human-readable name |
| Description | Purpose and background |
| Author | Template author |
| Type | `Lab`, `CVE`, `Benchmark`, `GHSA`, or `GHSL` |
| Targets | Attack surface categories |
| Affected Versions | Vulnerable version ranges |
| CVE / CWE | CVE and CWE identifiers |
| CVSS | Score and metrics string |
| Tags | Searchable keywords |
| References | External links |
| PoC | Proof-of-concept tool files (Nuclei, Semgrep) |
| Remediation | Suggested fixes |
| Providers | Deployment methods available |
| Post-Install | Access URLs and setup notes |

---

## `vt start` — Deploy a Vulnerable Environment

```bash
vt start --id <template-id>
```

```bash
# Optional: specify provider (only docker-compose is available today)
vt start --id <template-id> --provider docker-compose
# or
vt start --id <template-id> -p docker-compose
```

Examples:

```bash
vt start --id vt-dvwa
vt start --id vt-juice-shop
vt start --id vt-2025-29927
```

After startup, VT prints any **post-install instructions** (access URLs, default credentials, configuration steps) defined in the template, and the address of each published port:

```
vt-juice-shop template is running on docker-compose
  127.0.0.1:3000 -> 3000/tcp (web)
```

**Behavior:**

- Only images that are missing locally are pulled.
- A stopped lab continues where it left off when its configuration did not change. To reset a lab, run `vt stop` and then `vt start`.
- A port without a host address listens on `127.0.0.1`, so the lab is not reachable from your network. If Docker runs in a VM or on a remote host, open the lab from that machine or through a tunnel.
- `vt start` on a running lab is an error.

---

## `vt stop` — Shut Down an Environment

```bash
vt stop --id <template-id>
```

```bash
# Optional: specify provider
vt stop --id <template-id> --provider docker-compose
```

Examples:

```bash
vt stop --id vt-dvwa
vt stop --id vt-2025-29927
```

`vt stop` removes the containers, networks, and **volumes** of the lab, so its data is deleted. It needs only the ID and works also when the template was changed or deleted.

---

## `vt ps` — List Deployments

Shows all environments, also the ones that stopped or crashed, with their status and addresses.

```bash
vt ps
```

Example output:

```
+----------------+---------------+---------+---------------------+----------------------------------+
| PROVIDER NAME  | TEMPLATE ID   | STATUS  | CREATED AT          | ADDRESSES                        |
+----------------+---------------+---------+---------------------+----------------------------------+
| docker-compose | vt-juice-shop | running | 2026-12-17 14:08:20 | 127.0.0.1:3000 -> 3000/tcp (web) |
| docker-compose | vt-sqli-lab   | exited  | 2026-11-29 15:47:19 |                                  |
+----------------+---------------+---------+---------------------+----------------------------------+
```

| Status | Meaning |
|---|---|
| `running` | Every container runs |
| `degraded` | Some containers run |
| `exited` | No container runs |

---

## `vt playbook` — Run Groups of Templates

Playbooks let you start or stop multiple templates with a single command. See the [Playbooks](Playbooks) page for the full guide.

### List available playbooks

```bash
vt playbook list
```

### Run a playbook

```bash
vt playbook run --id <playbook-id>
# or with provider flag
vt playbook run --id <playbook-id> --provider docker-compose
```

### Stop a playbook

```bash
vt playbook stop --id <playbook-id>
```

VT starts (or stops) every template in the playbook sequentially. If one template fails, it logs the error and continues. The command then names the failed templates and exits with code 1.

---

## Exit Codes

| Code | Meaning |
|---|---|
| `0` | The command succeeded |
| `1` | The command failed, also when only some templates of a playbook failed |

An invalid template or playbook in `~/vt-templates` is skipped with a warning and does not fail the command.

---

## Verbosity Examples

```bash
# Debug mode — shows internal steps
vt start --id vt-dvwa --verbosity debug

# Suppress info messages
vt template --list --verbosity warn
```

---

## Default File Paths

| Path | Purpose |
|---|---|
| `~/vt-templates/` | Local clone of the vt-templates repository |
| `~/vt-templates.partial/` | Temporary clone of the first download |
