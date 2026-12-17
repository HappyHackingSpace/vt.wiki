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
│  - Loads templates from ~/vt-templates/                  │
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
│   ├── cli/                  # Cobra command handlers
│   ├── banner/               # ASCII art banner with reticle pattern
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
        ├── provider.go       # Provider interface: Start, Stop, List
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
    Start(template *tmpl.Template) error
    Stop(template *tmpl.Template) error
    List() ([]ListDeployment, error)
}
```

Currently only `docker-compose` is implemented. The interface makes it straightforward to add Kubernetes or cloud providers later.

**Template loader (`pkg/template/loader.go`)**

- Clones `vt-templates` on first run if the local directory doesn't exist.
- Scans top-level category dirs (`labs/`, `cves/`, etc.), then recursively walks each with `filepath.WalkDir` looking for directories that contain an `index.yaml`.
- Playbooks are loaded from the `playbooks/` dir as a special case; all other top-level dirs are treated as template categories.
- A template's `id` must match its directory name. An invalid template is skipped with a warning. When two templates share an ID, the first one found is used and the other is skipped with a warning.

**Docker Compose provider (`pkg/provider/dockercompose`)**

- Uses `docker/compose` v2 Go library directly (no shell-out).
- Injects `vt.template-id` (plus standard `com.docker.compose.*`) labels into every service at load time via `loadComposeProject`.
- Binds every published port without a host address to `127.0.0.1`.
- `Stop()` finds the deployment by its Compose project name and does not read the template files. It removes containers, networks, and volumes.
- `List()` discovers deployments, also stopped ones, by listing all Docker Compose stacks whose project name starts with `vt-`, then reads the `vt.template-id` label from containers to get the canonical template ID.

---

## Rules of the Code

- Only the commands that need a template load the templates repository. `stop`, `ps`, `--help`, and `--version` work without it.
- An invalid template or playbook is skipped with a warning and does not block the others.
- A command that fails, also in part, returns an error, and `main` exits with code 1.
- The provider map key, `Provider.Name()`, and the provider key in `index.yaml` are the same name: `docker-compose`.
- Dependencies go from `cmd` to `internal` to `pkg`. One exception: `pkg/provider/dockercompose/utils.go` imports `internal/app`, so Compose paths always use `~/vt-templates`. A provider imports `pkg/provider`, never the reverse.

In releases after `v0.0.13`:

- A template ID starts with `vt-` and is also the Compose project name.
- `ps`, `start`, and `stop` touch only containers that carry the `vt.template-id` label. A lab that plain `docker compose` started is left alone.
- A template or playbook that holds control characters, or is a link out of its directory, is invalid.
- stdout holds tables, post-install instructions, and addresses. Logs go to stderr, and the banner too when stderr is a terminal.

---

## What VT Changes on Your Machine

| Where | Effect |
|---|---|
| `~/vt-templates` | The first command that needs a template makes a shallow clone. `vt template --update` moves it to the remote HEAD and keeps untracked files |
| `~/vt-templates.partial` | A clone is prepared here and then renamed, so an interrupted clone never looks complete |
| Docker, on `start` | Builds images, pulls the missing ones, and creates the containers, networks, and volumes. A stopped container with the same configuration is kept |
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
| Language | Go 1.25.6 (as declared in `go.mod`) |
| CLI framework | [Cobra](https://github.com/spf13/cobra) v1.10.2 |
| Logging | [zerolog](https://github.com/rs/zerolog) v1.34.0 |
| Table output | [go-pretty](https://github.com/jedib0t/go-pretty) v6.7.8 |
| YAML parsing | [gopkg.in/yaml.v3](https://pkg.go.dev/gopkg.in/yaml.v3) |
| Git operations | [go-git](https://github.com/go-git/go-git) v5.19.2 |
| Docker integration | [docker/compose](https://github.com/docker/compose) v2.40.3 |
| Testing | [testify](https://github.com/stretchr/testify) v1.11.1 |

---

## Default File Locations

| Path | Purpose |
|---|---|
| `~/vt-templates/` | Local clone of the vt-templates repository |

---

## CI/CD

The main `vt` repo uses GitHub Actions for:
- Linting (`golangci-lint`, `yamllint`, `go vet`, `typos`)
- Security checks (`gosec`, `trufflehog`)
- Build and tests (`go test -race ./...`), also against a real Docker daemon
- Releases: a `v*` tag builds the binaries for Linux, macOS, and Windows. Each release has a codename in the `CODENAMES` file.

The `vt-templates` repo uses GitHub Actions to:
- Generate `templates.json` (consumed by vt-site)
- Validate YAML against the schema

The pre-commit hooks of the `vt` repo run `gofmt`, `golangci-lint`, `gosec`, `yamllint`, `hadolint`, and `trufflehog` locally.
