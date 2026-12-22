# AGENTS.md

Guidance for AI coding agents working in this repo. `CLAUDE.md` only imports
this file, so every agent reads the same instructions.

## Project

`sci-disclose` measures the **Software Carbon Intensity** (Green Software
Foundation spec, ISO/IEC 21031:2024) of something you can point at: a command,
a script, a function, a repo, or a manifest you declare. Go, `cmd/sci-disclose` +
`internal/`, binary named `sci-disclose`. `gopkg.in/yaml.v3` is the only dependency, and
it exists for the manifest targets alone.

Where things live:

```text
cmd/sci-disclose/              the CLI: flags, subcommand dispatch, exit codes
internal/coefficients published constants, each with its source
internal/config       Config: the boundary, grid, hardware and functional unit
internal/fetch        the one HTTP client (timeout, bounded read, User-Agent)
internal/energy       E: RAPL and modelled backends, Sample, process usage
internal/grid         I: intensity lookup, cache, offline fallback
internal/sci          the equation and the Report types (M lives here too)
internal/manifest     declared deployments (sci.yaml)
internal/report       text/JSON/Markdown disclosures and compare
internal/units        R: counting functional units
internal/discover     finding a repo's own workload; k8s/Terraform scan
internal/harness      per-language function harnesses
internal/testutil     helpers and API fixtures shared by several test packages
```

**The import graph is a DAG and must stay one.** `coefficients` imports
nothing; `config` imports only `coefficients`; `energy` and `grid` sit above
those; `sci` imports `energy` and `grid` because `SCIReport` resolves both;
`manifest` and `report` sit above `sci`; `cmd/sci-disclose` imports everything. Anything
shared lower down belongs in `coefficients` or `config`, never in a new
dependency pointing back up.

A test that needs more than one branch of that graph — say grid *and* report —
cannot live in either package. Those go in `cmd/sci-disclose/crosscutting_test.go`,
which is `package main` and may import them all.

## Project commands

What the shared verbs do in this repo, and the ones only it has. `make help`,
`make setup` and `make lint` are as described under `## Commands`.

```sh
make build      # Compile ./sci-disclose
make install    # Install the binary
make uninstall  # Remove the installed binary
make test       # Run tests with the race detector
make cover      # Run tests and write coverage.out, printing the total
make fmt        # Rewrite with gofmt
make check      # Run all pre-commit checks on the whole tree
make clean      # Remove the binary
make run        # Run the binary
make format     # Rewrite the sources to gofmt form
make analyze    # Lint with the house rule set
```

## Project conventions

- SCI is a **rate**, not a total. Nothing here infers carbon from source code
  alone — a target either runs a workload and is measured, or declares one in a
  manifest. Don't add a path that guesses.
- Every number in a report carries its provenance (`[measured]`, `[model]`,
  the API reading and its window). A new coefficient or backend ships with the
  source it came from, and `sci-disclose coefficients` prints it.
- Every assumption is overridable by a flag, and the report states the value it
  used. The physical world needs tuning a model cannot see.
- `CHANGELOG.md` and `version.txt` are written by release-please from the commit
  messages (`feat:`/`fix:` set the version bump). Don't edit either by hand: the
  `[Unreleased]` rule in the shared conventions does not apply here.

## Releases

release-please runs in **manifest mode**: `release-please-config.json` lists
every file that carries the version, so merging the release PR moves
`version.txt`, `CHANGELOG.md` and `internal/coefficients/coefficients.go`
together. A version string added anywhere else needs an
`x-release-please-version` annotation on its line and an entry in
`extra-files`, or it will silently drift from the tag.

The first release was pinned to 0.2.0 with `release-as`, because release-please
defaults an untagged repo to 1.0.0. That pin is gone now that `v0.2.0` exists —
left in place it would have pinned every later release to the same number
and stopped `feat:` bumping anything. Versions are ordinary semver from
here: `fix:` patch, `feat:` minor, and while this is 0.x a breaking change
does not need a major bump.

## Guardrails

- Don't add dependencies. The one that exists is already one more than ideal.
- The RAPL counter arithmetic is tested against a fake `powercap` tree and has
  never read a real one — see the roadmap. Don't claim otherwise in docs.
- Ask before large refactors or destructive operations.

<!-- BEGIN MANAGED — do not edit below this line. -->
<!-- Synced from the shared config. The drift check diffs this region only;
     everything above it is yours. A local edit below this marker is drift and
     the next sync overwrites it. -->

## Commands

FC-GEN-057: the same eight verbs in every repo, so `make test` means the same
thing everywhere. FC-GEN-058: a verb this repo cannot support must **fail** —
`ci.yml` runs `make test`, and a stub that exits 0 is a green badge measuring
nothing. Wire it, or declare it under `## Not applicable` in README.md.

```sh
make help     # Show this help
make setup    # Install the pre-commit hook
make lint     # Run all pre-commit checks on the whole tree — the gate
make format   # Rewrite what the gate can fix
make install  # (wire this up)
make build    # (wire this up)
make run      # (wire this up)
make test     # (wire this up — ci.yml runs it)
make analyze  # (wire this up)
```

All eight verbs ship here (FC-GEN-057). The unwired ones fail with a message
saying so; wire them, or turn them into declared no-ops that exit 0 and print
why they do not apply, listed under "Not applicable" in the README
(FC-GEN-058).

## Tooling

Shared config — the GitHub workflows, `.pre-commit-config.yaml`,
`.editorconfig`, `.hadolint.yaml`, the managed region of `SECURITY.md` — is
managed centrally. Edit it there, not here; a local edit is drift and the next
sync overwrites it. A project's own security sections (a trust model, how to
verify a release) go below `SECURITY.md`'s `END MANAGED` marker, where the sync
never reaches.

- `make setup` installs the pre-commit hook, and that is the whole of it.
  Don't add a `.githooks/` directory: `core.hooksPath` replaces `.git/hooks/`
  wholesale, so setting it silently stops every pre-commit hook from running.
- Hooks are pinned by commit SHA with the tag in a trailing comment. A tag can
  be moved, a SHA cannot.
- **`make lint` is the gate, and it must stay the whole gate.** It runs
  `pre-commit run --all-files`, nothing narrower. `ruff check .` here while
  `.pre-commit-config.yaml` also pins `ruff-format` means the target stops
  predicting CI, which is its only job.
- **The `quality` job is a checkout plus `pre-commit/action`.** `actionlint`,
  `editorconfig-checker` and `typos` used to run there as CI-only steps ahead of
  pre-commit, fail-fast — so nothing local reproduced them and a typo meant the
  hooks never ran at all. All three are pre-commit hooks now. Add a step to the
  workflow only for something that genuinely has no hook.
- **`_typos.toml` is where a false positive gets recorded**, with a comment
  explaining why the word is real — never `extend-exclude` on a whole file.
  `typos` reads a release-please CHANGELOG link label (`[e93ba88]`) as prose,
  and rejects real words like `noet` (the vim modeline) and `enew` (Neovim's
  empty buffer).
- **Tool versions are pinned here, and your host's may differ.** If a check
  passes locally and fails in CI, suspect version skew first and reproduce with
  the pinned one (`uvx ruff@<pinned rev>`).
- **Dependabot is the only bot watching dependencies.** Renovate was removed:
  both watched `github-actions`, which meant two pull requests per bump, one
  auto-merged and one going stale. Dependabot *alerts* are a separate product
  and stay on, managed by `apply-settings.sh`.

## Conventions

- Match existing style; don't reformat unrelated code.
- Conventional Commits for messages (see CONTRIBUTING.md).
- Update CHANGELOG.md (`## [Unreleased]`), docs/, and examples/ with behavior changes.
- Never commit secrets; CI runs gitleaks. Keep `.env` out of git.
- 120 columns, enforced by `.editorconfig` and `editorconfig-checker`. Markdown
  is exempt: prose reflows, a table row does not.

## Landing page (`docs/index.html`)

Every shipping repo carries one: a single self-contained page served by GitHub
Pages next to the mkdocs build. `docs/index.html` in the skeleton is the
template — the fill-in order, the accent palette per cluster, and the rules are
in the comment at the top of that file. The parts that are not style
preferences:

- **`site_description` in `mkdocs.yml` is the tagline.** Reuse it verbatim so
  the landing page, the docs site and the GitHub description cannot drift.
- **The description comes from the README preamble** — the paragraphs before the
  first `##`. Lifting from further down is how a pasted terminal table ends up
  as the page description.
- **Accent colour comes from the cluster** (platform blue, security orange-red,
  CLI cyan-indigo, GreenOps green), not from taste. A project takes its own
  colour only when the colour means something.
- **No external requests** — no CDN, no font, no analytics.
- **Claim only what the repo backs.** If the image is not published yet, show
  the local `make build`, not a `docker pull` that 404s.

Skip it entirely for repos with no implementation: a landing page with an
install command for code that does not exist is the worst kind of claim.

<!-- END MANAGED -->
