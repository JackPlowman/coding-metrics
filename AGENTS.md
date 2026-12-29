# coding-metrics — AI Agent Instructions

## Project Overview

Docker-based GitHub Action written in **Go `1.27.5`** (`go.mod`) that checks GitHub API rate limits, fetches user coding statistics via GitHub REST and GraphQL APIs, renders a `1000x550` SVG metrics card (including an isometric contribution calendar and stats), and commits the result to a target repository.

## Architecture & Execution Flow (`src/`)

Main execution path in `src/main.go`:

1. `init()` initializes the global `go.uber.org/zap` logger.
2. `checkGitHubRateLimits()` checks startup API quotas.
3. `initColourProfile()` selects the active colour profile.
4. `generateSVGContent()` builds SVG elements.
5. `createSVG()` wraps elements into the `1000x550` SVG root.
6. `createLocalFile()` writes `output.svg` into `os.TempDir()`.
7. `commitSVGChanges()` commits the SVG via the GitHub API (skipped in test mode).

Key files:

- `src/github_rate_limits.go` (+ `src/github_rate_limits_test.go`): startup snapshot check against `/rate_limit` verifying both `core` and `graphql` remaining quotas are above `0`.
- `src/colour_profiles.go` (+ `src/colour_profiles_test.go`): defines 4 implemented profiles (`default`, `dark`, `ocean`, `sunset`; unknown names log a warning and fall back to `default`). Applies GitHub's seasonal Halloween contribution palette on **October 31 UTC** for `default` and `dark` profiles only. (Note: `action.yml` also mentions `light`, `github`, `forest`, and `purple` in its description, which are not currently implemented in `colourProfiles` and fall back to `default`.)
- `src/github_queries.go` (+ `src/github_queries_test.go`): REST API calls (`/user` or `/users/<INPUT_GITHUB_USERNAME>`), paginated GraphQL stat queries (`after: $after` cursor), and avatar fetching/normalization (`normalizeAvatarURL`, 2 MiB limit).
- `src/github_graphql.go`: `GitHubGraphQLClient` (`30s` HTTP timeout) wrapping `https://api.github.com/graphql`.
- `src/svg_content.go` (+ `src/contribution_rendering_test.go`): builds SVG sections using `github.com/twpayne/go-svg`—profile header, stat cards, streak/average metrics (`contributionCalendarStats`), and isometric contribution graph (`isometricLayout`).
- `src/svg.go`: sets hardcoded canvas dimensions (`svgWidth = 1000`, `svgHeight = 550`), prepends the profile background `<rect>`, and writes `output.svg` to `os.TempDir()`.
- `src/commit.go`: commits `output.svg` using `github.com/google/go-github/v93` (skipped when `INPUT_TEST_MODE=true`). Intentionally leaves `Author`/`Committer` `nil` in `github.RepositoryContentFileOptions` so GitHub signs the commit as bot-verified.

## Action Inputs & Environment Variables (`action.yml`)

GitHub Actions maps inputs to `INPUT_<UPPERCASE_NAME>`:

- `INPUT_GITHUB_TOKEN` (required): token used to fetch user data.
- `INPUT_GITHUB_USERNAME`: target GitHub login (defaults to authenticated user).
- `INPUT_WORKFLOW_GITHUB_TOKEN`: token used to commit the generated SVG.
- `INPUT_DEBUG`: `"true"` enables `zap.NewDevelopment()`.
- `INPUT_TEST_MODE`: `"true"` skips committing in `src/commit.go` (use for local testing).
- `INPUT_REPOSITORY`: target `owner/repo`.
- `INPUT_OUTPUT_BRANCH`: branch to commit the SVG to (default `"main"`).
- `INPUT_OUTPUT_FILE_NAME`: output file path/name (default `"output.svg"`).
- `INPUT_COMMIT_MESSAGE`: commit message (default `"Update Coding Metrics"`).
- `INPUT_COLOUR_PROFILE`: colour profile name (default `"default"`).

## Commands & Workflows

Run commands from the repository root (`Justfile`).

### Go Build, Test, Lint & Docker

```bash
just build         # Build ./coding-metrics binary
just run           # Run locally via go run ./src (set INPUT_TEST_MODE=true)
go test ./src/...  # Run unit tests (also executed by CI go-test job)
just lint          # golangci-lint run ./src/...
just lint-fix      # golangci-lint run --fix ./src/... (alias: just fmt)
just vulncheck     # govulncheck ./src/...
just docker-build  # docker buildx build -t coding-metrics:latest .
```

### Repo-Wide Checks

```bash
just prettier-check       # Check formatting across the repo
just prettier-format      # Format files with Prettier
just format               # Format Justfile
just format-check         # Check Justfile formatting
just editorconfig-check   # Validate .editorconfig compliance
just gitleaks-detect      # Secret scanning
just actionlint-check     # GitHub Actions syntax/lint checks
just zizmor-check         # GitHub Actions security audit (--persona=auditor)
just prek-check           # Validate .pre-commit-config.yaml
just actions-lock-check   # Verify .github/workflows/actions.lock
just install-git-hooks    # Install git hooks via prek
just update               # Relock actions and update prek hooks
```

## Go Conventions, Docker & Gotchas

- **`.golangci.yml` (v2):** enables `errcheck`, `govet`, `ineffassign`, `staticcheck`, `unused`, and `gosec`, plus formatters `gofmt`, `gofumpt` (`extra-rules: true`), `goimports`, and `golines`. `.go` files use tabs per `.editorconfig`.
- **Logging & error handling:** Use global `go.uber.org/zap` (`zap.L()`). Most runtime failures call `zap.L().Fatal(...)` to stop the Action immediately; close response bodies and files with error checks.
- **Security:** Mark intentional `gosec` exceptions with justified `#nosec` comments (for example, controlled temp file creation in `src/svg.go`). Read tokens only from environment variables—never hardcode credentials.
- **Docker:** Multi-stage `Dockerfile` with SHA-pinned images:
  1. `builder`: `golang:1.27.5-alpine` building a static binary (`CGO_ENABLED=0 GOOS=linux -trimpath -ldflags="-s -w"`).
  2. `runner`: `alpine:3.25` running as non-root `appuser` (UID `10001`) with `HEALTHCHECK` via `pidof`.
- **SVG geometry:** Canvas dimensions are hardcoded to `1000x550` in `src/svg.go`; keep coordinate calculations in `src/svg_content.go` within bounds.
- **PR title check (required):** `.github/workflows/pull-request-tasks.yml` enforces Conventional Commit prefixes (`feat:`, `fix:`, `bug:`, `ci:`, `refactor:`, `docs:`, `build:`, `chore:`, `chore(`, `deps(`, `feat!:`, `fix!:`, `refactor!:`, `test:`, `build(deps):`, with a trailing space after `:`). See `docs/CONVENTIONAL_COMMITS.md`.
- **CI end-to-end test:** `code-checks.yml` runs a `test-action` job executing `uses: ./` with `test_mode: "true"` and `TMPDIR: /github/workspace/.test-output` and uploads the generated `output.svg` artifact.
- **Repository hygiene:** SHA-pinned GitHub Actions tracked in `.github/workflows/actions.lock`, LF (`\n`) line endings with a single trailing newline, signed commits, and squash-merge PRs.
