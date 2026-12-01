# Review rules

Project context for code reviewers: Copilot code review, `/second-opinion` and Claude Code Review.
`REVIEW.md` at the repo root links here.

## Project

A collection of cross-platform PowerShell modules, plus the tooling that packages and documents them. Three concerns
in one repo:

1. **PowerShell modules** (`modules/<name>/`) - the primary content. Eight modules:
   `aliases-git`, `aliases-kubectl` (composable `git`/`gh` and `kubectl` alias functions),
   `do-az` (Azure: subscriptions, Key Vault, AKS, Resource Graph, MS Graph),
   `do-common` (cross-platform, dependency-free: encoding, certs, Python venvs, shell helpers, networking),
   `do-linux`, `do-unix` (Linux and macOS), `do-win` (OS-specific utilities), `psm-windows`.
2. **Python pre-commit hooks** (`hooks/`) - `align_tables.py`, `gremlins.py`, `validate_docs_words.py`.
3. **Docs** (`docs/`) - one folder per module, published as a static site via `mkdocs-material`
   (`mkdocs build --strict`).

Modules require PowerShell 7+ (`psm-windows` targets Windows PowerShell 5.1). Modules are installed and scaffolded
via `module_manage.ps1`. Pester tests live in `tests/`.

### Module layout and invariants

Each module is `modules/<name>/` with:

- `<name>.psd1` - manifest; `ModuleVersion`, `FunctionsToExport` and `AliasesToExport` lists.
- `<name>.psm1` - root module; dot-sources each of its own function files, then `Export-ModuleMember` with an
  explicit `Function` + `Alias` list.
- `modules/*/Functions/*.ps1` - the actual function definitions.

**Three-file sync invariant (highest-value thing to check).** Adding, renaming, or removing a public function
or alias must be reflected in all three places, or the module ships broken:

1. the function body in `Functions/<file>.ps1`,
2. the export list in `<name>.psm1` (plus a `. $PSScriptRoot/Functions/<file>.ps1` dot-source line if the file is new),
3. `FunctionsToExport` / `AliasesToExport` in `<name>.psd1`.

A function present in a psd1/psm1 export list but not defined (or vice versa), a new `modules/*/Functions/*.ps1` file that
`<name>.psm1` never dot-sources, or a `Set-Alias` whose alias is missing from the export lists - all are real bugs.

**Version bump.** Any change under `modules/<name>/` bumps `ModuleVersion` in `<name>.psd1` (SemVer: new export is
MINOR, fix or refactor is PATCH). A module change with no bump is a defect, unless the branch already bumped that
module for code not yet on `main` (see `ARCHITECTURE.md` section 2c).

**Docs correspondence.** Each module's public surface is documented under `docs/<module>/`. A new, renamed or
removed public function usually needs a matching docs edit; a diff that changes exports but not docs is worth a nit.

## What counts as a defect here

- **Important** - wrong behaviour, a security hole, a stated requirement not met,
  or a rule in this file, `AGENTS.md` or `CLAUDE.md` broken. Only these block a merge.
- **Nit** - style, naming, clarity. Report at most five per review.
- **Evidence** - a claim about behaviour cites the `file:line` it rests on, not an
  inference from a name.
- **Out of scope** - hardening against a case that cannot happen here: extra
  validation of a trusted internal source, a new abstraction layer, defensive code
  or tests for an input that cannot occur. These are interactive shell helpers run by their author, not a service
  taking untrusted input. Bugs the change did not introduce are out of scope too; mention one once, as a follow-up.

## Focus areas (ordered by importance)

1. **PowerShell correctness** - logic errors in module functions. Watch for: pipeline `begin`/`process`/`end`
   misuse (per-item work in `begin`), unhandled `$null`, missing `[CmdletBinding()]`/`param` blocks, wrong
   `ParameterSetName` wiring, `$PSBoundParameters` splatting that forwards params the callee doesn't accept,
   undisposed `IDisposable` objects (streams, TCP clients), swallowed errors, and `Throw`/`Write-Error` where a
   terminating `$PSCmdlet.ThrowTerminatingError(...)` would give a cleaner call site. Verify string interpolation,
   regex, and `-match`/`-replace` patterns.
2. **Export / manifest integrity** - the three-file sync invariant and the version bump above. Also `#Requires`
   statements and `RequiredModules` in manifests that don't match actual usage.
3. **Alias-function pattern** - alias modules (`aliases-git`, `aliases-kubectl`) build on `Invoke-WriteExecCommand`
   (see `modules/aliases-git/Functions/internal.ps1`), which prints the command then runs it. Check that `-WhatIf`/`-Quiet` parameter
   sets are wired correctly and `[Parameter(ValueFromRemainingArguments)]$Xargs` is present unless the command
   takes no extra args. `aliases-kubectl` aliases go in `$aliasFunctions` in the psm1 and keep their kubectl
   arguments a constant array, since the completer reads them from the function body.
4. **Python correctness** - logic errors in `hooks/`. Edge cases, unchecked returns, subprocess error handling,
   regex bugs, unintended file mutation.
5. **Docs & Markdown** - content that breaks `mkdocs build --strict` (bad relative links, missing nav targets),
   and docs that disagree with the code they describe.

## Premium review triggers

A diff touching any of these is reviewed with the premium model. They run code as root, handle credentials or
TLS trust, or delete files on the user's machine.

- `modules/do-linux/Functions/common.ps1`
- `modules/do-unix/Functions/common.ps1`
- `modules/do-common/Functions/certs.ps1`
- `modules/do-az/Functions/az.ps1`
- `modules/aliases-kubectl/Functions/secrets.ps1`
- `module_manage.ps1`

## Do not report

### Enforced by tooling

The prek hooks (`align-tables`, `gremlins-check`, `validate-docs-words`, `markdownlint-cli2`, `cspell`,
`mkdocs-build`, `ruff-check`, `ruff-format`, `end-of-file-fixer`, `mixed-line-ending`, `trailing-whitespace`,
the shebang checks) run locally via `make lint` and in CI (`Preflight Checks`). Table alignment, punctuation,
spelling, Markdown style and Python formatting are theirs.

### Vendored or generated

- `uv.lock`
- `project-words.txt` - the `validate-docs-words` hook rewrites it (prunes unused words, sorts, lowercases,
  deduplicates). Mutating that file is the hook's job, not a bug.

### Author decisions

- **`prek` instead of `pre-commit`** - `prek` is the pre-commit runner used in this project (via `make lint`).
- **Mostly-ASCII punctuation (hyphens, straight quotes)** - enforced by `hooks/gremlins.py`, which auto-fixes
  smart quotes and most invisibles. Markup files (`.md`/`.html`/`.htm`) get a relaxed pass: EM DASH, NBSP,
  HORIZONTAL ELLIPSIS, and MIDDLE DOT are allowed there. Everywhere else plain `-` and straight quotes are correct.
- **`ubuntu-slim` as a GitHub Actions runner** - valid GitHub-hosted runner, used intentionally.
- **Explicit per-module `Export-ModuleMember` lists** (rather than `*` wildcards) - intentional; keeps
  the public surface auditable and matches `FunctionsToExport` in the manifest.
- **`Invoke-Expression` inside `Invoke-WriteExecCommand`** - intentional design of the alias modules (the command
  string is printed then executed); not an injection oversight in this context.
