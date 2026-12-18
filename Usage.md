Complete reference for all `vt` commands. Run `vt --help` or `vt <command> --help` at any time for inline help.

---

## Global Flags

| Flag | Shorthand | Default | Description |
|---|---|---|---|
| `--verbosity` | `-v` | `info` | Log level: `debug`, `info`, `warn`, `error`, `fatal`, `panic` |
| `--help` | | | Show help. The help of `vt` itself also shows the banner |
| `--version` | | | Print the current version |

Tables, details and addresses go to stdout. Logs and warnings go to stderr, so a pipe gets only the data.

---

## The ID of a Lab

`start`, `stop`, `inspect` and `logs` take the ID as their argument or with `--id`. Both forms do the same:

```bash
vt start vt-juice-shop
vt start --id vt-juice-shop
```

A command accepts one ID. An ID that is given twice, as the argument and with `--id`, is an error.

---

## `vt list` — Find a Template

Lists the templates, sorted by ID. On a terminal the list opens as a screen, see [`vt ui`](#vt-ui--one-screen-for-everything). Output that goes to a pipe or a file is a plain table.

```bash
vt list

# The plain table, also on a terminal
vt list --plain

# Search in the ID, the name and the tags (substring, case-insensitive)
vt list --filter juice

# Filter by tag (exact tag, case-insensitive); one matching tag is enough
vt list --tags sqli,xss

# Both filters together
vt list --filter wordpress --tags rce
```

Example output of `vt list --plain --filter juice` (tags shortened):

```
ID             NAME              TYPE  TAGS
vt-juice-shop  OWASP Juice Shop  Lab   xss, injection, ...
1 templates
```

---

## `vt ui` — One Screen for Everything

Find, start and stop labs on one screen. `vt list` and `vt ps` open the same screen on a terminal.

```bash
vt ui
```

| Key | Action |
|---|---|
| Type | Search |
| Up, Down | Move in the list |
| Enter | Actions of the selected lab: start, stop, logs, open in the browser, copy the address |
| Tab | Switch between the templates, the running labs and the playbooks |
| Right, Left | Open and close the details of the selected lab |
| `ctrl+d`, `ctrl+u` | Scroll the details and the logs |
| `ctrl+s` | Sort by severity |
| `ctrl+r` | Download the newest templates |

The search looks for each word in the ID, the name and the tags. A word can also name one field:

| Field | Example |
|---|---|
| `severity` | `severity:high` |
| `difficulty` | `difficulty:easy` |
| `type` | `type:lab` |
| `cve` | `cve:cve-2025` |
| `status` | `status:running` |
| `health` | `health:unhealthy` |

The screen stays open while a lab starts or stops. Leaving the screen cancels a start that is not finished.

`vt ui` needs a terminal. In a script use `vt list --plain` and `vt ps --plain`. The screen also stays closed when `CI` or `VT_NO_TUI` is set.

---

## `vt template` — Manage the Template Catalog

### Download the newest templates

The first command that needs a template downloads the [vt-templates](https://github.com/HappyHackingSpace/vt-templates) repository. To get the newest templates later:

```bash
vt template update
# or
vt template --update
```

The update says what it did: the commit it moved from and to, or that the templates are already up to date.

The update keeps your untracked files, for example a template in development. It stops with an error and changes no file when the templates directory:

- has uncommitted changes to tracked files,
- has local commits that are not in its origin,
- holds files but is not a git repository.

An update that was interrupted is undone by the next update.

### Print the schema of a template file

```bash
vt template schema > index.schema.json
```

The JSON Schema describes `index.yaml`. Use it in an editor or in CI.

### List the templates

`vt template --list` and `vt template --list --filter <text>` still work. Prefer [`vt list`](#vt-list--find-a-template), which has the same filter and also `--tags`.

---

## `vt inspect` — View Template or Playbook Details

Shows the details of a template or playbook.

```bash
vt inspect vt-juice-shop
vt inspect vt-2025-29927
vt inspect vt-pb-0001
vt inspect                 # list the deployments
```

The details of a template start with its status: the status that `vt ps` shows, `stopped` when the template has no deployment, or `unknown` when Docker does not answer. A running lab also shows its health and addresses. A playbook has no status.

**Fields shown:**

| Field | Description |
|---|---|
| Status | `running`, `degraded`, `exited`, `stopped` or `unknown` |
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

A field without a value is left out.

---

## `vt start` — Deploy a Vulnerable Environment

```bash
vt start vt-dvwa
vt start vt-juice-shop
vt start vt-2025-29927
```

After the start, `vt` prints the address of each published port, the post-install notes of the template (default credentials, setup steps) and the command that stops the lab.

### Start by tag

```bash
vt start --tags sqli,xss             # more than one match: only lists them
vt start --tags sqli,xss --dry-run   # lists them and starts nothing
vt start --tags sqli,xss --yes       # starts all of them
```

A tag matches as a whole word, case-insensitive, and one matching tag is enough. When the tags match more than one template, `vt` lists them and starts nothing until you add `--yes`: one tag can match a hundred vulnerable labs. A lab that already runs is skipped.

`--dry-run` works with an ID and with tags. It prints the plan and changes nothing:

```
ID             NAME                            TYPE  ACTION
vt-dvwa        Damn Vulnerable Web App (DVWA)  Lab   · already runs
vt-juice-shop  OWASP Juice Shop                Lab   + start
```

With more than one lab, `vt` shows the position of each one (`[1/3]`) and ends with a count. A failure does not block the next lab. The command then names the labs that failed and exits with code 1.

**Behavior:**

- Only images that are missing locally are pulled.
- `vt start` waits for the health checks of the containers, for up to 2 minutes. A lab that is not healthy then still runs, and `vt` prints a warning.
- A container that exits with an error right after the start is an error. The deployment stays, so that you can read `vt logs`.
- `Ctrl-C` during a start removes what the start created. A deployment and a volume that were there before stay.
- A stopped lab continues where it left off when its configuration did not change. To reset a lab, run `vt stop` and then `vt start`.
- Every published port listens on `127.0.0.1`, also when the template names another address, so the lab is not reachable from your network. If Docker runs in a VM or on a remote host, open the lab from that machine or through a tunnel.
- `vt` warns when a lab can reach the host: a privileged container, the host network, the Docker socket, a mount from outside the lab directory, or a build that uses your SSH agent or a secret. The lab still starts, because some vulnerabilities need this access.
- `vt start` on a running lab is an error.

`--provider` (`-p`) selects the provider. Only `docker-compose` is available today.

---

## `vt stop` — Shut Down an Environment

```bash
vt stop vt-dvwa
vt stop --tags sqli --dry-run   # lists what it would stop and stops nothing
vt stop --tags sqli --yes
```

`vt stop` removes the containers, networks, and **volumes** of the lab, so its data is deleted. It needs only the ID and works also when the template was changed or deleted.

With `--tags`, `vt stop` selects only labs that are deployed. `--yes` and `--dry-run` work as in `vt start`.

---

## `vt ps` — List Deployments

Shows all environments, also the ones that stopped or crashed, with their status, health and addresses. On a terminal the list opens as a screen that refreshes by itself.

```bash
vt ps
vt ps --plain    # the table, also on a terminal
```

`vt status` is another name for `vt ps`.

Example output of `vt ps --plain`:

```
TEMPLATE ID    STATUS    HEALTH   ADDRESSES                         CREATED            PROVIDER
vt-dvwa        running   -        127.0.0.1:80 -> 80/tcp (web)      About an hour ago  docker-compose
vt-juice-shop  running   -        127.0.0.1:3000 -> 3000/tcp (web)  About an hour ago  docker-compose
vt-xbow-076    running   healthy  127.0.0.1:32920 -> 5000/tcp (web) 12 hours ago       docker-compose
```

| Status | Meaning |
|---|---|
| `running` | Every container runs |
| `degraded` | Some containers run |
| `exited` | No container runs |

| Health | Meaning |
|---|---|
| `healthy` | The health checks pass |
| `starting` | A health check did not finish yet |
| `unhealthy` | A health check fails, read `vt logs` |
| `-` | The lab has no health check |

---

## `vt logs` — Read the Output of a Lab

Shows the last log lines of a deployment, also of one that exited. Each line starts with the name of its container.

```bash
vt logs vt-juice-shop
vt logs vt-juice-shop --lines 20
vt logs                            # list the deployments
```

`--lines` (`-n`) sets the number of lines for each container. The default is 200.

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

## `vt completion` — Complete Commands with the Tab Key

`vt` completes commands, flags, template IDs, playbook IDs and tags.

```bash
# fish
vt completion fish > ~/.config/fish/completions/vt.fish

# zsh
vt completion zsh > "${fpath[1]}/_vt"

# bash
vt completion bash > /etc/bash_completion.d/vt
```

Run `vt completion <shell> --help` for the other ways to load the script. PowerShell is supported too.

---

## Exit Codes

| Code | Meaning |
|---|---|
| `0` | The command succeeded |
| `1` | The command failed, also when only some templates of a playbook or of `--tags` failed |

`vt inspect` and `vt logs` without an ID list the deployments and exit with code 0.

An invalid template or playbook is skipped with a warning and does not fail the command.

---

## Verbosity Examples

```bash
# Debug mode — shows internal steps
vt start vt-dvwa --verbosity debug

# Suppress info messages
vt list --plain --verbosity warn
```

---

## Default File Paths

| Path | Purpose |
|---|---|
| `~/.local/share/vt/templates/` | Local clone of the vt-templates repository. `$XDG_DATA_HOME/vt/templates/` when that variable is set |
| `~/vt-templates/` | The location of older installs. `vt` keeps using it when it exists |
| `<templates>.partial/` | Temporary clone of the first download |
