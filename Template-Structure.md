Every template in [vt-templates](https://github.com/HappyHackingSpace/vt-templates) lives in its own directory and contains two files.

---

## Directory Layout

```
vt-templates/
├── labs/
│   └── vt-dvwa/
│       ├── index.yaml           # Template metadata (required)
│       └── docker-compose.yaml  # Container definitions (required for docker-compose provider)
├── cves/
│   └── vt-2025-29927/
│       ├── index.yaml
│       └── docker-compose.yaml
├── benchmarks/
│   └── xbow/
│       └── vt-xbow-001/
│           ├── index.yaml
│           └── docker-compose.yaml
├── http/
│   └── vt-dagu/
│       ├── index.yaml
│       └── docker-compose.yaml
└── playbooks/
    └── vt-pb-0001.yaml
```

**Categories:**

| Category | Description |
|---|---|
| `labs/` | Pre-built intentionally vulnerable applications (DVWA, Juice Shop, etc.) |
| `cves/` | Isolated environments reproducing specific CVEs |
| `benchmarks/` | Security testing benchmark suites (XBow) |
| `http/` | HTTP/API-specific vulnerability targets |
| `playbooks/` | YAML files grouping multiple templates into a single deployment |

---

## `index.yaml` Format

```yaml
id: vt-2025-29927                      # required — must be unique across all templates

info:
  name: "Next.js Middleware Bypass"    # required
  author: omarkurt                     # required
  description: |                       # required
    Detailed multi-line description of the vulnerability,
    how it works, and what makes it interesting.
  targets:                             # required — at least one
    - "web-application"
    - "middleware"
  type: CVE                            # required — Lab | CVE | Benchmark | GHSA | GHSL
  affected_versions:                   # optional
    - "11.1.4"
  fixed_version: "15.2.3"             # optional
  cve: "CVE-2025-29927"               # optional
  cvss:                               # optional
    score: "9.1"
    metrics: "CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N"
  tags:                               # required — at least one
    - "nextjs"
    - "middleware"
    - "auth-bypass"
  references:                         # optional
    - "https://nvd.nist.gov/vuln/detail/CVE-2025-29927"
    - "https://github.com/advisories/GHSA-..."

technical: |                          # required for CVE, GHSA and GHSL
  How the flaw works in the code.
impact: |                             # required for CVE, GHSA and GHSL
  What an attacker gets.

vulnerabilities:                      # required for CVE, GHSA and GHSL, one item per flaw
  - id: middleware_bypass             # required, unique in the template
    name: "Middleware bypass through the x-middleware-subrequest header"  # required
    cwe: CWE-287                      # optional
    method: GET                       # for HTTP, together with endpoint
    endpoint: /api/secret
    param: x-middleware-subrequest    # optional, together with location
    location: header                  # query | body | header | cookie | path
    auth_required: false              # required, true when the request needs a session
    request: |                        # optional, plain text
      GET /api/secret HTTP/1.1
      x-middleware-subrequest: middleware

poc:                                  # required for CVE, GHSA and GHSL: nuclei or manual
  nuclei:                             # Nuclei template files (relative paths)
    - "nuclei_template.yaml"
  semgrep:                            # Semgrep rule files (relative paths)
    - "semgrep_rule.yaml"
  manual:                             # Steps, always a list
    - "Open /api/secret. The page redirects to /unauthorized."

remediation:                          # optional
  - "Upgrade Next.js to 15.2.3 or later."
  - "Block the x-middleware-subrequest header at the WAF or reverse proxy."

providers:                            # required — at least one
  docker-compose:
    path: "docker-compose.yaml"

post-install:                         # optional
  - "Access the application at http://localhost:3000"
  - "Default credentials: admin / password"
  - "Run the PoC: nuclei -t nuclei_template.yaml -u http://localhost:3000"
```

### Field Reference

| Field | Required | Description |
|---|---|---|
| `id` | Yes | Unique ID, the same as the directory name. Convention: `vt-<year>-<cve-number>` for CVEs, `vt-<name>` for labs, `vt-xbow-<number>` for benchmarks |
| `info.name` | Yes | Human-readable name |
| `info.author` | Yes | GitHub username or team name |
| `info.description` | Yes | Multi-line description of the target |
| `info.targets` | Yes | At least one target surface (e.g. `web-application`, `api`, `login-system`) |
| `info.type` | Yes | `Lab`, `CVE`, `Benchmark`, `GHSA`, or `GHSL` |
| `info.affected_versions` | No | Versions where the vulnerability exists |
| `info.fixed_version` | No | Version where the vulnerability was patched |
| `info.cve` | No | CVE identifier (e.g. `CVE-2025-29927`) |
| `info.cvss.score` | No | CVSS score, as a number or as text (e.g. `9.1` or `"9.1"`) |
| `info.cvss.metrics` | No | Full CVSS vector string |
| `info.tags` | Yes | At least one searchable tag |
| `info.references` | No | External links (NVD, GitHub, blog posts) |
| `technical`, `impact` | CVE, GHSA, GHSL | How the flaw works and what an attacker gets |
| `vulnerabilities` | CVE, GHSA, GHSL | List of findings, one per flaw |
| `vulnerabilities[].id`, `name` | Yes | Short unique ID and a title |
| `vulnerabilities[].cwe` | No | CWE identifier of this flaw (e.g. `CWE-287`) |
| `vulnerabilities[].method`, `endpoint` | No | The HTTP request. Write both or none |
| `vulnerabilities[].param`, `location` | No | The vulnerable parameter and its place: `query`, `body`, `header`, `cookie` or `path`. Write both or none |
| `vulnerabilities[].auth_required` | Yes | `true` when the request needs a session |
| `vulnerabilities[].vulnerable` | No | `false` for a negative control: a place that is not vulnerable, to measure false positives |
| `poc.manual` | No | List of steps to reproduce the flaw by hand |
| `poc.nuclei` | No | Relative paths to Nuclei template files |
| `poc.semgrep` | No | Relative paths to Semgrep rule files |
| `remediation` | No | Ordered list of remediation steps |
| `providers` | Yes | At least one deployment provider |
| `providers.docker-compose.path` | Yes (if using docker-compose) | Relative path to the compose file |
| `post-install` | No | Instructions shown to the user after `vt start` |

---

## `docker-compose.yaml` Format

Standard Docker Compose v2 format. The VT CLI injects a label (`vt.template-id`) automatically at runtime so `vt ps` can track state — you don't need to add it manually.

```yaml
services:
  app:
    image: ghcr.io/happyhackingspace/vt-2025-29927:latest
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
    networks:
      - vt-network

networks:
  vt-network:
    driver: bridge
```

**Guidelines:**
- Use images from `ghcr.io/happyhackingspace/` when possible for consistency.
- Publish only the ports needed for exploitation.
- Do not set a host address: VT binds `"3000:3000"` to `127.0.0.1:3000`. An address such as `0.0.0.0` opens the lab to the network.
- Use `"80"` without a host port when any free port is fine. `vt start` and `vt ps` show the chosen port.
- Prefer bridge networks scoped to the template.
- Do not include secrets or real credentials in plain text.

---

## Playbook Format

Playbook files live in `playbooks/` at the repo root (not inside a subdirectory).

```yaml
id: vt-pb-0001                         # required — must match pattern vt-pb-\d+

info:
  name: "Full Lab Suite"               # required
  description: "Runs all 5 training labs together."  # optional
  author: hhsteam                      # required

templates:                             # required — ordered list of template IDs
  - vt-bwapp
  - vt-dvwa
  - vt-juice-shop
  - vt-mutillidae-ii
  - vt-webgoat
```

---

## ID Naming Conventions

| Type | Pattern | Example |
|---|---|---|
| CVE template | `vt-<year>-<cve-number>` | `vt-2025-29927` |
| Lab template | `vt-<app-name>` | `vt-dvwa`, `vt-juice-shop` |
| Benchmark | `vt-xbow-<number>` | `vt-xbow-042` |
| HTTP/Other | `vt-<name>` | `vt-dagu` |
| Playbook | `vt-pb-<number>` | `vt-pb-0001` |
