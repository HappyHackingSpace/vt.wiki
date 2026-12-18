New templates are added to the [vt-templates](https://github.com/HappyHackingSpace/vt-templates) repository. Follow the steps below to create and submit one.

---

## Before You Start

- Check [vulnerabletarget.com](https://vulnerabletarget.com) or run `vt list` to make sure the target doesn't already exist.
- Choose the right category: `labs/`, `cves/`, `benchmarks/`, or `http/`.
- Read the [Template-Structure](Template-Structure) page for the full `index.yaml` and `docker-compose.yaml` spec.

---

## Step 1 — Fork and Clone

```bash
git clone https://github.com/HappyHackingSpace/vt-templates.git
cd vt-templates
git checkout -b feat/add-<template-id>
```

---

## Step 2 — Create the Template Directory

```bash
mkdir -p cves/vt-2025-99999
```

Use the correct naming convention:

| Type | Pattern | Example |
|---|---|---|
| CVE | `vt-<year>-<cve-number>` | `vt-2025-99999` |
| Lab | `vt-<name>` | `vt-myapp` |
| Benchmark | `vt-xbow-<number>` | `vt-xbow-105` |
| HTTP/Other | `vt-<name>` | `vt-myservice` |

---

## Step 3 — Write `index.yaml`

Minimum required fields:

```yaml
id: vt-2025-99999

info:
  name: "My Vulnerable App"
  author: your-github-username
  targets:
    - "web-application"
  type: CVE
  tags:
    - "sqli"

providers:
  docker-compose:
    path: "docker-compose.yaml"
```

Add optional fields (CVE, CVSS, references, PoC, remediation, post-install) where available. See [Template-Structure](Template-Structure) for the full field reference.

---

## Step 4 — Write `docker-compose.yaml`

```yaml
services:
  app:
    image: ghcr.io/happyhackingspace/vt-2025-99999:latest
    ports:
      - "8080:8080"
    networks:
      - vt-network

networks:
  vt-network:
    driver: bridge
```

**Guidelines:**
- Prefer images from `ghcr.io/happyhackingspace/` so users don't need to build locally.
- Publish only the ports needed for exploitation or access, without a host address. VT binds them to `127.0.0.1`.
- Keep environment variables minimal and document any required ones in `post-install`.
- Never embed real secrets or credentials in plain text.

---

## Step 5 — Test Locally

Point your local `vt` install at your working branch:

```bash
# Copy your new template into the local templates directory.
# It is ~/.local/share/vt/templates, or ~/vt-templates when that older directory exists.
cp -r cves/vt-2025-99999 ~/.local/share/vt/templates/cves/

# Verify vt can load and inspect it
vt list --plain --filter 2025-99999
vt inspect vt-2025-99999

# See what a start would do, then start and verify it works
vt start vt-2025-99999 --dry-run
vt start vt-2025-99999
vt ps --plain
vt stop vt-2025-99999
```

To check `index.yaml` in an editor or in CI, use the schema that `vt template schema` prints.

If `vt list` does not show the template, look for a `skipping template` warning in its output: it names the reason. `vt template update` keeps your new directory.

---

## Step 6 — Validate YAML

Install `yamllint` and run it before committing:

```bash
yamllint cves/vt-2025-99999/index.yaml
yamllint cves/vt-2025-99999/docker-compose.yaml
```

---

## Step 7 — Open a Pull Request

```bash
git add cves/vt-2025-99999/
git commit -m "feat: add vt-2025-99999 (My Vulnerable App)"
git push origin feat/add-vt-2025-99999
```

Then open a PR on GitHub against the `main` branch of `vt-templates`. The CI pipeline will validate your YAML and run lint checks automatically.

---

## Checklist

- [ ] Unique ID that doesn't already exist in the catalog
- [ ] `index.yaml` has all required fields: `id`, `info.name`, `info.author`, `info.targets`, `info.type`, `info.tags`, `providers`
- [ ] `docker-compose.yaml` starts cleanly with `docker compose up`
- [ ] Application is accessible at the address that `vt start` prints
- [ ] `post-install` includes the access URL and any required setup steps
- [ ] `yamllint` passes on both files
- [ ] Tested locally with `vt start` / `vt stop`

---

## Adding a Playbook

Playbook files go directly in the `playbooks/` directory at the repo root.

```bash
# Create a new playbook
cat > playbooks/vt-pb-0002.yaml << 'EOF'
id: vt-pb-0002

info:
  name: "My Custom Suite"
  description: "A custom set of related targets."
  author: your-github-username

templates:
  - vt-dvwa
  - vt-2025-29927
EOF
```

The playbook ID must match the pattern `vt-pb-\d+` and must be unique.
