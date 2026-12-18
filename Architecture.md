The VT ecosystem is split across four repositories that work together.

---

## Repository Overview

| Repo | Role |
|---|---|
| [vt](https://github.com/HappyHackingSpace/vt) | Go CLI tool — the main user-facing binary |
| [vt-templates](https://github.com/HappyHackingSpace/vt-templates) | YAML template definitions + Docker Compose files |
| [vt-site](https://github.com/HappyHackingSpace/vt-site) | Static website at vulnerabletarget.com |
| [vt.wiki](https://github.com/HappyHackingSpace/vt/wiki) | This documentation |

---

## High-Level Data Flow

```
┌──────────────────────────────────────────────────────────┐
│                      vt-templates                        │
│  labs/ · cves/ · benchmarks/ · http/ · playbooks/       │
│  index.yaml + docker-compose.yaml per template           │
└────────────────────┬─────────────────────────────────────┘
                     │  git clone / git pull
                     ▼
┌──────────────────────────────────────────────────────────┐
│                     vt CLI                               │
│  - Loads templates from the templates directory          │
│  - Keeps no state of its own, reads it from Docker       │
│  - Delegates deployments to providers                    │
└───────────┬────────────────────────┬─────────────────────┘
            │ Docker Compose library  │ queries Docker API
            ▼                        ▼
┌────────────────────┐     ┌──────────────────────────────┐
│  Docker containers │     │  vt ps / vt stop             │
│  (labeled with     │     │  (reads vt.template-id label)│
│   vt.template-id)  │     └──────────────────────────────┘
└────────────────────┘

                     GitHub Actions
                     │  generate templates.json
                     ▼
┌──────────────────────────────────────────────────────────┐
│                      vt-site                             │
│  vulnerabletarget.com — searchable catalog               │
└──────────────────────────────────────────────────────────┘
```

---

## Startup

`cmd/vt/main.go` only wires the parts, in this order: `app.DefaultConfig` → `logger.NewWithLevel` and `logger.SetGlobal` → `registry.NewProviders` → `app.NewApp` → `cli.New(application).Run`. A command that needs a template calls `App.LoadTemplates`, finds the template or playbook, and gives it to a `provider.Provider`.

---

## VT CLI Internal Structure

```
vt/
├── cmd/vt/
│   └── main.go               # Entry point, wires App and CLI
├── internal/
│   ├── app/                  # App struct (templates, playbooks, providers, config)
│   ├── cli/                  # Cobra command handlers and the screen of vt ui
│   ├── ui/                   # Colors, tables and detail lists of the output
│   ├── banner/               # Logo and version, shown by vt --help
│   └── logger/               # zerolog wrapper
└── pkg/
    ├── template/             # Template & playbook loading, parsing, validation
    │   ├── template.go
    │   ├── playbook.go
    │   ├── parser.go
    │   ├── filter.go         # Search by ID, name, and tag
    │   ├── loader.go         # Recursively walks vt-templates dir
    │   ├── downloader.go     # git clone / update via go-git
    │   └── validator.go
    └── provider/
        ├── provider.go       # Provider interface: Start, Stop, List; LogReader
        ├── registry/         # Returns map of registered providers
        └── dockercompose/    # Docker Compose v2 implementation
```

### Key Components

**App container (`internal/app`)**

Holds all runtime state. Templates and playbooks are loaded only by the commands that need them, so `vt stop` and `vt ps` work also when the templates are broken or missing.

- `Templates map[string]template.Template`
- `Playbooks map[string]template.Playbook`
- `Providers map[string]provider.Provider`
- `Config *Config` (template path, log level)

**Provider interface (`pkg/provider`)**

```go
type Provider interface {
    Name() string
    Start(ctx context.Context, template *tmpl.Template) error
    Stop(ctx context.Context, template *tmpl.Template) error
    List(ctx context.Context) ([]ListDeployment, error)
}
```

A provider that can read the output of a deployment also implements `LogReader`, which `vt logs` uses. Canceling `ctx`, for example with `Ctrl-C`, stops the command.

Currently only `docker-compose` is implemented. The interface makes it straightforward to add Kubernetes or cloud providers later.

**Template loader (`pkg/template/loader.go`)**

- Clones `vt-templates` on first run if the local directory doesn't exist.
- Scans top-level category dirs (`labs/`, `cves/`, etc.), then recursively walks each with `filepath.WalkDir` looking for directories that contain an `index.yaml`.
- Playbooks are loaded from the `playbooks/` dir as a special case; all other top-level dirs are treated as template categories.
- A template's `id` must match its directory name. An invalid template is skipped with a warning. When two templates share an ID, the first one found is used and the other is skipped with a warning.

**Docker Compose provider (`pkg/provider/dockercompose`)**

- Uses `docker/compose` v2 Go library directly (no shell-out).
- Injects `vt.template-id` (plus standard `com.docker.compose.*`) labels into every service at load time via `loadComposeProject`.
- Binds every published port to `127.0.0.1`, also when the template names another address. A loopback address stays as it is.
- Warns when a service can reach the host: a privileged container, the host network or process list, the Docker socket, a mount from outside the lab directory, or a build that uses the SSH agent, a secret, or a context outside the lab directory. The lab still starts.
- `Start()` removes what it created when it fails or is canceled. It waits up to 2 minutes for the health checks. A container that exits with an error right after the start is an error, and the deployment stays for its logs.
- `Stop()` finds the deployment by its Compose project name and does not read the template files. It removes containers, networks, and volumes.
- `List()` discovers deployments, also stopped ones, by listing all Docker Compose stacks whose project name starts with `vt-`, then reads the `vt.template-id` label from containers to get the canonical template ID.

---

## Rules of the Code

- Only the commands that need a template load the templates repository. `stop`, `ps`, `--help`, and `--version` work without it.
- An invalid template or playbook is skipped with a warning and does not block the others.
- A command that fails, also in part, returns an error, and `main` exits with code 1.
- A command checks its input before it runs: a wrong flag or argument prints the usage, a failure after that prints only the error.
- The provider map key, `Provider.Name()`, and the provider key in `index.yaml` are the same name: `docker-compose`.
- Dependencies go from `cmd` to `internal` to `pkg`. One exception: `pkg/provider/dockercompose/utils.go` imports `internal/app`, so Compose paths always use the templates directory. A provider imports `pkg/provider`, never the reverse.
- A template ID starts with `vt-` and is also the Compose project name.
- `ps`, `start`, and `stop` touch only containers that carry the `vt.template-id` label. A lab that plain `docker compose` started is left alone.
- A template or playbook that holds control characters, or is a link out of its directory, is invalid.
- stdout holds tables, post-install instructions, and addresses. Logs go to stderr, and the banner too when stderr is a terminal.

---

## What VT Changes on Your Machine

| Where | Effect |
|---|---|
| Templates directory | `~/.local/share/vt/templates` (or `$XDG_DATA_HOME/vt/templates`), and `~/vt-templates` when that older directory exists. The first command that needs a template makes a shallow clone. `vt template update` moves it to the remote HEAD and keeps untracked files |
| `<templates>.partial` | A clone is prepared here and then renamed, so an interrupted clone never looks complete |
| Docker, on `start` | Builds images, pulls the missing ones, and creates the containers, networks, and volumes. A stopped container with the same configuration is kept. A start that fails or is canceled removes what it created |
| Docker, on `stop` | Removes the containers, networks, and **volumes** of the lab |

---

## Tests

```bash
make test                                                # unit tests with the race detector
go test -tags docker ./pkg/provider/dockercompose/       # needs a Docker daemon
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Go 1.26 (as declared in `go.mod`) |
| CLI framework | [Cobra](https://github.com/spf13/cobra) v1.10.2 |
| Logging | [zerolog](https://github.com/rs/zerolog) v1.35.1 |
| Table output | [go-pretty](https://github.com/jedib0t/go-pretty) v6.9.6 |
| Screen of `vt ui` | [Bubble Tea](https://github.com/charmbracelet/bubbletea) v2.4.1 |
| YAML parsing | [gopkg.in/yaml.v3](https://pkg.go.dev/gopkg.in/yaml.v3) |
| Git operations | [go-git](https://github.com/go-git/go-git) v5.19.2 |
| Docker integration | [docker/compose](https://github.com/docker/compose) v2.40.3 |
| Testing | [testify](https://github.com/stretchr/testify) v1.12.1 |

---

## Default File Locations

| Path | Purpose |
|---|---|
| `~/.local/share/vt/templates/` | Local clone of the vt-templates repository (`$XDG_DATA_HOME/vt/templates/` when set) |
| `~/vt-templates/` | The location of older installs, still used when it exists |

---

## CI/CD

The main `vt` repo uses GitHub Actions for:
- Linting (`golangci-lint`, `yamllint`, `go vet`, `typos`)
- Security checks (`gosec`, `trufflehog`)
- Build and tests (`go test -race ./...`), also against a real Docker daemon
- Releases: a `v*` tag builds the binaries for Linux, macOS, and Windows. Each release has a codename in the `CODENAMES` file, and the release notes start with it. A link in the `CODENAMES` line becomes the link of the name.
- Dependency updates: Dependabot opens pull requests to `main`. They get the same lint, security and test checks, and a guard that verifies the modules and that `go.mod` is tidy.

Every action is pinned to a commit hash, with its version as a comment.

The `vt-templates` repo uses GitHub Actions to:
- Generate `templates.json` (consumed by vt-site)
- Validate YAML against the schema

The pre-commit hooks of the `vt` repo run `gofmt`, `golangci-lint`, `gosec`, `yamllint`, `hadolint`, and `trufflehog` locally.
