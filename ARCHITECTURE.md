# Architecture

How this repository is put together: the PowerShell modules, the docs site, and the
Python tooling that lints and publishes them. Read this when you modify module
structure, hooks, the build pipeline, or the docs layout. For day-to-day rules see
[`AGENTS.md`](AGENTS.md); for the review rules, see [`REVIEW.md`](REVIEW.md).

The section identifiers below (`powershell_module`, `docs_site`, `hook_inventory`,
`skills_catalog`, `build_pipeline`) are anchors for a reviewer - human or agent - to
jump straight to the area a change touches; no tooling parses them. The `/prepare-pr`
skill (installed globally, symlinked into `~/.claude/skills/`, carrying no repo-local
config) reviews this file against a branch's changed files at its plan gate and edits
whatever section the branch invalidated. Keep the headings and the paths they name in
sync when you edit them.

## 1. Repository layout

```text
modules/<name>/                PowerShell modules (one subfolder per module)
  <name>.psd1                  manifest (FunctionsToExport, AliasesToExport, RequiredModules)
  <name>.psm1                  root module: dot-sources Functions/*.ps1, then Export-ModuleMember
  Functions/*.ps1              function definitions, grouped by concern
docs/                          MkDocs site source (one subfolder per module + index.md)
  <module>/                    index.md overview, plus subpages for larger modules
hooks/                         custom pre-commit hook scripts (Python)
tests/                         Pester tests (Invoke-Pester ./tests)
REVIEW.md                      review rules (symlink to .github/copilot-instructions.md)
module_manage.ps1              install / remove / scaffold modules
Makefile                       primary entry point (make = help)
pyproject.toml + uv.lock       Python deps (mkdocs, ruff, prek) managed by uv
mkdocs.yml                     MkDocs Material config
.pre-commit-config.yaml        hook definitions (run via prek)
```

## 2. Module system (`powershell_module`)

Each module under `modules/<name>/` is an **independently versioned artifact**: it
has its own `ModuleVersion` in the manifest and its own release cadence, tracked
via commit history on the manifest (§ 2c). Each module has three moving parts that
must stay in sync:

- **`<name>.psd1`** - the manifest. `FunctionsToExport` and `AliasesToExport` list the
  public surface; `RequiredModules` / `#Requires` declare dependencies.
- **`<name>.psm1`** - the root module. It dot-sources every `Functions/*.ps1` file at the
  top, then calls `Export-ModuleMember` with an explicit `Function` + `Alias` list (never a
  `*` wildcard - the explicit list keeps the public surface auditable and matched to the
  manifest).
- **`Functions/*.ps1`** - the actual function definitions, grouped by concern (e.g.
  `certs.ps1`, `net.ps1`, `python.ps1`).

### 2a. Module inventory

| Module            | Function files | Purpose                                                            |
| ----------------- | -------------- | ------------------------------------------------------------------ |
| `aliases-git`     | 6              | 200+ `git`/`gh` alias functions built on `Invoke-WriteExecCommand` |
| `aliases-kubectl` | 6              | 790+ composable `kubectl` aliases from a strict naming pattern     |
| `do-az`           | 4              | Azure: subscriptions, Key Vault, AKS, Resource Graph, MS Graph     |
| `do-common`       | 7              | Cross-platform, dependency-free: encoding, certs, venvs, net       |
| `do-linux`        | 2              | Linux/WSL system info and sudo wrappers                            |
| `do-win`          | 3              | Windows utilities (Linux-like commands, PATH, winget)              |
| `psm-windows`     | 1              | Windows PowerShell (5.1) helpers                                   |

Current versions live in each `<name>.psd1`; the release ledger is
`git log --oneline -- modules/<name>/<name>.psd1`.

### 2b. The three-file sync invariant

Adding, renaming, or removing a public function or alias must touch all three places or the
module ships broken:

1. the function body in `Functions/<file>.ps1`,
2. the export list in `<name>.psm1` (plus a `. $PSScriptRoot/Functions/<file>.ps1`
   dot-source line if the file is new),
3. `FunctionsToExport` / `AliasesToExport` in `<name>.psd1`.

A symptom of a broken invariant: an export listed in the manifest/psm1 but not defined (or
vice versa), a new `Functions/*.ps1` never dot-sourced, or a `Set-Alias` whose alias is
missing from the export lists. Each module's public surface is also documented under
`docs/<module>/`; changing exports usually needs a matching docs edit.

### 2c. Versioning and commit convention

Every module under `modules/<name>/` carries a `ModuleVersion` in `<name>.psd1`,
and any change to that module **must** bump `ModuleVersion` in the **same,
module-only** commit. Never mix a module change with a docs, hook, or tooling
change in one commit - two concerns, two commits. Files that only *use* the
module (nothing under `modules/<name>/`) do not trigger a bump.

**Bump only against released code.** A version increment corresponds to a change
from what is on `main`. If you are fixing module code that was **introduced
earlier on the same branch** (a `feat: <name> vX.Y.0` commit not yet merged),
fold the fix into that commit and keep its version - do **not** stack a second
`fix: <name> vX.Y.1` on top. A branch that adds a function at `v1.24.0` and
corrects it before merge ships as one `v1.24.0`. Only increment when the code
you are changing already exists on `main`. Check with
`git log --oneline main..HEAD -- modules/<name>/` (or `-S '<symbol>'`).

SemVer (`MAJOR.MINOR.PATCH`), by the largest change in the commit:

| Bump    | When                                                                        | Prefix         |
| ------- | --------------------------------------------------------------------------- | -------------- |
| `MINOR` | New exported function / variable / alias, or backward-compatible capability | `feat:`        |
| `PATCH` | Bug fix in existing behavior                                                | `fix:`         |
| `PATCH` | Behavior-preserving cleanup (rename, move between files, refactor)          | `refactor:`    |
| `MAJOR` | Breaking change to an existing export's contract                            | `feat:`/`fix:` |

Commit message format is `<prefix>: <module-name> vX.Y.Z` (e.g.
`feat: do-common v1.9.0`, `refactor: aliases-git v1.23.1`,
`fix: do-az v1.22.5`). Confirm the current version and prior style with
`git log --oneline -- modules/<name>/<name>.psd1` before choosing the next
number. This is the effective release ledger for each module - `git log` on the
manifest is the changelog.

Occasionally a batch commit touches manifests across every module together
(`fix: modules manifests`); those are cleanup passes that do not increment
individual versions. Do not model new work on them - the per-module
`<prefix>: <name> vX.Y.Z` form is the norm.

### 2d. Alias-function pattern

The alias modules (`aliases-git`, `aliases-kubectl`) build every alias on
`Invoke-WriteExecCommand` (defined in `Functions/internal.ps1`), which prints the command in
magenta then executes it via `Invoke-Expression`. All aliases support `-WhatIf` (preview)
and `-Quiet` (silent) parameter sets.

```powershell
function gexample {
    [CmdletBinding(DefaultParameterSetName = 'Default')]
    param (
        [Parameter(ValueFromRemainingArguments)]
        [string[]]$Xargs,

        [Parameter(ParameterSetName = 'whatif')]
        [switch]$WhatIf,

        [Parameter(ParameterSetName = 'quiet')]
        [switch]$Quiet
    )

    Invoke-WriteExecCommand -Command 'git example' @PSBoundParameters
}
```

Omit the `$Xargs` param only when the command takes no extra arguments (e.g.
`git restore --staged .`).

`aliases-kubectl` aliases call `Invoke-WriteExecKubectl` with the kubectl arguments as a
constant array (`$cmnd = @('get', 'deployment')`), and `aliases-kubectl.psm1` lists them in
`$aliasFunctions` instead of the main `Function` export list. That list both exports them
and registers `ArgK8sKubectlComplete` on their `$Xargs`, which tab-completes through
`kubectl __complete`. A new alias in `Functions/alias.ps1` therefore goes in
`$aliasFunctions` and in the manifest's `FunctionsToExport` (§ 2b), and its arguments must
stay a constant array, since the completer reads them from the function body.

### 2e. Managing modules

`module_manage.ps1` installs, removes, and scaffolds modules; the Makefile wraps common
invocations (`make install-common-do`, `make install-git-aliases`, etc.). Elevated sessions
install to the AllUsers scope automatically. Requires PowerShell 7+.

## 3. Pre-commit hooks (`hook_inventory`)

`make lint` runs the hooks via `prek` (a `pre-commit` wrapper), configured in
`.pre-commit-config.yaml`. Do not run the underlying tools individually.

### Custom hooks (3 Python scripts in `hooks/`)

| Hook                  | What it does                                                                                                                                                       |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `gremlins-check`      | Auto-fixes smart quotes and most invisibles; markup files (`.md`/`.html`/`.htm`) get a relaxed pass (EM DASH, NBSP, HORIZONTAL ELLIPSIS, MIDDLE DOT allowed there) |
| `align-tables`        | Auto-aligns markdown table columns so every row's pipes share a column (MD060)                                                                                     |
| `validate-docs-words` | Prunes unused words from `project-words.txt`, writes back sorted + deduplicated                                                                                    |

### Vendored hooks

`mkdocs-build` (`mkdocs build --strict`), `ruff-check`, `ruff-format` (both scoped to
`^hooks/` - the only Python source dir left in-tree), `check-executables-have-shebangs`,
`check-shebang-scripts-are-executable`, `end-of-file-fixer`, `mixed-line-ending`,
`trailing-whitespace`, `markdownlint-cli2` (all `.md`), and `cspell` (docs + commit
messages).

## 4. Build and docs pipeline (`docs_site`)

- **Docs**: MkDocs with the Material theme. Config in `mkdocs.yml`, deps in `pyproject.toml`.
- **Preview**: `make mkdocs-serve` (live reload). **Build**: `make mkdocs-build`
  (`--strict`; strict-mode warnings fail the build).
- **Deploy**: `.github/workflows/gh-pages.yml` runs `mkdocs gh-deploy`; `make mkdocs-pages`
  does it locally.
- **CI**: `.github/workflows/repo_checks.yml` runs the prek hooks against the PR diff on
  every pull request.
- Doc filenames use hyphens (`aliases-git/`, not `aliases_git/`). Each module gets its own
  folder under `docs/`; small modules use a single `index.md`, larger ones split into pages
  by function group.

### MkDocs / Markdown conventions

- **Emojis** in titles: `:material-git:`, `:octicons-mark-github-16:`, etc.
- **Admonitions**: `!!! note`, `!!! tip`, `!!! warning`, `!!! danger`, `!!! example`, `!!! info`.
- **Collapsible blocks**: `??? info "Title"` (content indented 4 spaces).
- Tables inside admonitions/collapsible blocks need a blank line after the opener and
  4-space indentation.
- **`.markdownlint.yml`**: MD013 (line length) disabled, MD024 siblings_only, MD046
  disabled. Do not create alternative markdownlint config files - edit `.markdownlint.yml`
  only.
- Custom spelling words go in `project-words.txt` (lowercase, sorted); the
  `validate-docs-words` hook removes unused entries automatically.

## 5. Tooling and workflow (`build_pipeline`)

- **Package manager**: `uv` (not pip/poetry) - deps in `pyproject.toml`, lockfile `uv.lock`.
- **Python version**: `~=3.14.0`.
- **Pre-commit runner**: `prek`, invoked via `uv run --frozen prek`. All `lint*` targets
  accept `HOOK=<id>` to run a single hook (e.g. `make lint HOOK=gremlins-check`).
- **`PREK_RUN` staging isolation**: the Makefile stages into a disposable scratch index
  via `GIT_INDEX_FILE=<git-dir>/index.prek`, so `make lint` never touches the user's real
  staging state. Auto-fixes land in the working tree for review.
- **Conventional Commits** for messages (`feat:`, `fix:`, `docs:`, `chore:`, `test:`,
  `refactor:`). Scope module docs commits: `docs(do-common)`, `chore(hooks)`.
- During branch consolidation: never `git add .` / `git add -A` (use explicit file lists),
  and force-push only with `--force-with-lease`.

## 6. Agent skills (`skills_catalog`)

Skills are **global**: they live in `~/.claude/skills/` (symlinked from a
separate skills repository), so the same skill works unmodified across every project.
The only per-repo piece is `REVIEW.md`, a symlink to `.github/copilot-instructions.md`:
the review rules that Copilot code review, `second-opinion` and Claude Code Review all
read (defect definition, focus areas, do-not-report patterns, and the "Premium review
triggers" globs that pick the premium reviewer model). The skills supply the output
format and bias-control rules; `/bootstrap-review audit` prunes stale rules. There is no skill config file - a skill that needs other repo facts (commit convention, lint
command, architecture doc) derives them from the live repo at run time.

| Skill               | Bundled script(s)                                        | Purpose                                                                                                        |
| ------------------- | -------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `second-opinion`    | `scripts/review_brief.py`                                | Heterogeneous-model review via the GitHub Copilot CLI (GPT)                                                    |
| `address-pr-review` | `scripts/pr_review.py`                                   | Standalone: drive a server-side Copilot PR review to a clean state                                             |
| `prepare-pr`        | `scripts/prepare_pr.py`, vendored `scripts/pr_review.py` | Deterministic PR pipeline (consolidate, lint, push, create/update the PR) with an optional Copilot review coda |

### 6a. Interaction

`prepare-pr` is a headless driver that stops at two gates for the agent to decide what
machine judgment can't: the commit/PR plan, then a final eyeball before pushing.

```text
prepare_pr.py start
  └─ headless: env check, trunk sync, safety guards, lint, detect conventions
  └─ GATE plan   → agent authors plan.json (commit groups, PR title/body)
prepare_pr.py resume
  └─ headless: soft-reset, recut commits, lint
  └─ GATE push   → agent eyeballs commits and PR body
prepare_pr.py resume
  └─ headless: push, PR create-or-update
     ── optional coda, only with --copilot-review ──
     pr_review.py trigger/wait → agent triages comments → resolve → recut → push
```

`address-pr-review` and `second-opinion` are self-contained and run standalone;
`prepare-pr` is the only one that knows about the others - it vendors its own copy of
`pr_review.py` for the coda rather than depending on the `address-pr-review` skill.

### 6b. Portability

Because skills live outside this repository, porting one means nothing here - there
is no config to retune. `prepare-pr` derives every repo-specific fact (commit
convention, PR-title convention, lint command, merge strategy, architecture doc) from
the live repo at run time and hands it to the agent in one payload; it never reads a
config file.
