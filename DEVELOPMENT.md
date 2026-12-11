# Development

## Deployment

CNCF Netlify deploys the site on every merge to `main`, and posts a deploy preview with a unique
URL on every pull request. A local setup is optional: it is for previewing changes before
pushing and for running the same checks as CI.

## Environment

Install [Devbox](https://www.jetify.com/docs/devbox/installing_devbox), then run:

```bash
devbox shell
task setup
```

Devbox provides the tools declared in `devbox.json`, with package resolutions
pinned in `devbox.lock`. `task setup` installs Node.js dependencies from
`package-lock.json` and both prek Git hooks. Run the commands below inside the
Devbox shell, or prefix them with `devbox run`, for example `devbox run task lychee`.

Hugo, Dart Sass and the Docsy theme have to be upgraded together: Docsy 0.18
needs Hugo 0.160.1 or later and compiles its SCSS with Dart Sass, which Hugo
looks up as the `sass` command (Devbox provides `dart-sass`, Netlify the
`sass-embedded` npm package). Docsy is the `github.com/docsy/docsy/theme` Hugo
module, and its npm dependencies (Bootstrap and Font Awesome) are listed in
`packages/hugoautogen`, which `hugo mod npm pack` generates. After updating
Docsy or editing `package.json`, run `hugo mod npm pack` and `npm install`;
Hugo warns at build time when the two are out of sync. CI uses the same tools
and committed Go modules. Hugo 0.170 folded the extended edition into the
standard one, so Devbox sets `HUGO_NO_EXTENDED=1` to make the `hugo-extended`
package download the standard Hugo archive.

## Tasks

Run `task --list` to see the available tasks.

| Command | Description |
|---------|-------------|
| `task serve` | Start the Hugo development server at <http://localhost:1313> |
| `task build` | Build the production site into `public/` |
| `task lychee` | Check documentation links using the same configuration as CI |
| `task docs-lint` | Check documentation spelling |
| `task apidocs` | Regenerate Capsule and Capsule Proxy API docs |
| `task apidocs:capsule` | Regenerate only Capsule API docs |
| `task apidocs:proxy` | Regenerate only Capsule Proxy API docs |
| `task apidocs:check` | Compare generated API docs without changing source files |
| `task lint:zizmor` | Security-lint the GitHub Actions workflows |
| `task hooks:install` | Install the commit and push hooks |
| `task hooks` | Run commit hooks against all files |

The API docs tasks clone the upstream `main` branches by default and install the
pinned crdoc generator into `bin/` as needed. Override the upstream ref or URL
when necessary:

```bash
task apidocs:capsule REF=v0.12.0
task apidocs:proxy REPO_URL=https://github.com/projectcapsule/capsule-proxy.git REF=main
```

Pass extra command arguments after `--`:

```bash
task serve -- --bind 0.0.0.0
task lychee -- --offline
```

Outside the shell, keep Devbox's argument separator when forwarding flags:

```bash
devbox run -- task lychee -- --offline
```

Lychee uses `config/lychee.toml` for concurrency, retries, accepted status codes,
timeouts, and exclusions. Private addresses are excluded, matching CI. The
task temporarily copies static images into the content tree to resolve Hugo
image links and cleans them up afterward. Set `GITHUB_TOKEN` if needed for GitHub
link checks.

## Git hooks

This repository already uses [prek](https://prek.j178.dev/) with `prek.toml`.
`task setup` or `task hooks:install` installs both the `pre-commit` and `pre-push`
hooks. The push hooks invoke tasks through Devbox so their tools are available
outside an interactive Devbox shell.

Run hooks manually:

```bash
prek run                                      # staged files
task hooks                                    # all files, commit stage
prek run trailing-whitespace                   # one commit hook
prek run --hook-stage pre-push lychee          # link check at push stage
prek run --hook-stage pre-push apidocs-check   # API docs check
```

| Hook | Stage | Description |
|------|-------|-------------|
| `check-executables-have-shebangs` | commit | Check executable shebangs |
| `end-of-file-fixer` | commit | Ensure files end with a newline |
| `trailing-whitespace` | commit | Remove trailing whitespace |
| `check-yaml` | commit | Validate YAML syntax |
| `check-merge-conflict` | commit | Detect merge conflict markers |
| `yamllint` | commit | Lint YAML style |
| `lychee` | push | Check documentation links |
| `apidocs-check` | push | Check generated API docs |

Formatting and YAML hooks run only against `content/`, excluding the generated
API reference files. The link check and the API docs check run only at push time.

Update pinned hook repository revisions with:

```bash
prek update
```

## Agent-friendly outputs

The site publishes a Markdown rendition of every page and an `llms.txt` index so that AI coding agents, and the [AFDocs](https://afdocs.dev) checks behind CLOMonitor's *agent readiness* section, can read the documentation without scraping HTML.

| Piece | Where |
|-------|-------|
| `markdown` and `llms` output formats | `config/_default/hugo.yaml` (`outputFormats`, `outputs`) |
| Markdown page templates | `layouts/_default/single.markdown.md`, `layouts/_default/list.markdown.md`, `layouts/partials/markdown/` |
| Markdown variants of Docsy shortcodes | `layouts/shortcodes/*.markdown.md` (`tabpane`, `tab`, `alert`, `pageinfo`) |
| `/llms.txt` | `layouts/index.llms.txt`, `layouts/partials/llms/entries.llms.txt` |
| Hidden pointer to `llms.txt` at the top of every HTML page | `layouts/partials/llms-directive.html`, which replaces Docsy's partial of the same name; Docsy's `baseof.html` templates and `layouts/single/` render it right after `<body>` |
| `.md` URLs and `Accept: text/markdown` negotiation | `netlify/edge-functions/markdown.ts` plus the `Vary` header rules in `netlify.toml` (Netlify only) |
| CLOMonitor target URL | `.clomonitor.yml` |

Every page is written as `index.md` next to its `index.html`, so `hugo server` serves `/llms.txt` and `/docs/overview/index.md` locally. The `/docs/overview.md` rewrite and the `Accept: text/markdown` negotiation only exist on Netlify. Shortcodes without a `.markdown.md` variant fall back to their HTML template, so their output appears as HTML fragments inside the Markdown.
