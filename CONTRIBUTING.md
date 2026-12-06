# Contributing to fidan.dev

Thank you for contributing to **fidan.dev**. This repository contains the
marketing site and documentation platform for the Fidan programming language.

The goal here is not just to make the site look good. It is to make the first
experience with Fidan feel clear, fast, and trustworthy.

## What Belongs Here

Good contributions for this repo include:

- landing-page improvements
- documentation content and structure
- design system and layout refinements
- accessibility fixes
- SEO and metadata improvements
- Cloudflare Pages / deployment configuration
- performance and content-loading improvements
- docs search, navigation, and content tooling

Changes to the compiler, runtime, language server, formatter, or package
manager belong in the main Fidan repository instead.

## Development Setup

### 1. Clone the repository

```bash
git clone https://github.com/fidan-lang/fidan.dev.git
cd fidan.dev
```

### 2. Install dependencies

Use Node 24, matching the documentation workflow, before running `npm ci`.

```bash
npm ci
```

### 3. Start local development

```bash
npm run dev
```

### 4. Run formatting and verification

```bash
npm run format:all
npm run check
npm run build
npm run e2e
```

If you only want to verify formatting without writing changes, run:

```bash
npm run format:all:check
```

Git hooks are installed automatically via `npm ci` or `npm install` and run the formatter before each commit.

### Compiler-backed documentation checks

Ordinary website work does not need a Fidan compiler. After `npm ci`, the content, link, lint, typecheck, build, and browser checks can run on their own:

```sh
npm run docs:check:links
npm run lint
npm run check
npm run build
# On a fresh machine, install the browser binaries once; npm ci does not do this.
npx playwright install chromium
npm run e2e
```

The `docs:test` and `docs:check:fidan` gates are different: they execute real Fidan examples and therefore fail closed when the candidate inputs are missing. Do not substitute the latest release, a moving branch, or a compiler found on `PATH`. The required immutable revisions are recorded in `ci/compiler-candidate.json`.

From the website checkout, use the following commands to create sibling checkouts at the exact compiler, args, and audited setup revisions. The build also requires Rust/Cargo; on Linux, install the compiler repository's documented native packages, including `libdbus-1-dev` and `pkg-config`.

```sh
COMPILER_SHA="$(node -p "JSON.parse(require('fs').readFileSync('ci/compiler-candidate.json', 'utf8')).compiler_sha")"
ARGS_SHA="$(node -p "JSON.parse(require('fs').readFileSync('ci/compiler-candidate.json', 'utf8')).args_sha")"
SETUP_SHA="$(node -p "JSON.parse(require('fs').readFileSync('ci/compiler-candidate.json', 'utf8')).setup_sha")"

git clone https://github.com/fidan-lang/fidan.git ../fidan
git -C ../fidan checkout "$COMPILER_SHA"
git clone https://github.com/fidan-lang/args.git ../args
git -C ../args checkout "$ARGS_SHA"
git clone https://github.com/fidan-lang/fidan-actions.git ../fidan-actions
git -C ../fidan-actions checkout "$SETUP_SHA"

node ../fidan-actions/scripts/verify-candidate.mjs \
  ci/compiler-candidate.json ../fidan-actions ../fidan
node scripts/verify-doc-dependencies.mjs \
  ci/compiler-candidate.json ../fidan-actions ../args
cargo build --locked --release --manifest-path ../fidan/Cargo.toml -p fidan-cli

export FIDAN_BIN="$PWD/../fidan/target/release/fidan"
export FIDAN_ARGS_ROOT="$PWD/../args"
export FIDAN_SETUP_ROOT="$PWD/../fidan-actions"
export FIDAN_EXPECTED_VERSION="$(node -p "JSON.parse(require('fs').readFileSync('ci/compiler-candidate.json', 'utf8')).compiler_version")"

npm run docs:test
npm run docs:check:fidan
```

PowerShell uses the same revisions and absolute paths:

```powershell
$Candidate = Get-Content ci/compiler-candidate.json -Raw | ConvertFrom-Json

git clone https://github.com/fidan-lang/fidan.git ../fidan
git -C ../fidan checkout $Candidate.compiler_sha
git clone https://github.com/fidan-lang/args.git ../args
git -C ../args checkout $Candidate.args_sha
git clone https://github.com/fidan-lang/fidan-actions.git ../fidan-actions
git -C ../fidan-actions checkout $Candidate.setup_sha

node ../fidan-actions/scripts/verify-candidate.mjs `
  ci/compiler-candidate.json ../fidan-actions ../fidan
node scripts/verify-doc-dependencies.mjs `
  ci/compiler-candidate.json ../fidan-actions ../args
cargo build --locked --release --manifest-path ../fidan/Cargo.toml -p fidan-cli

$env:FIDAN_BIN = (Resolve-Path ../fidan/target/release/fidan.exe).Path
$env:FIDAN_ARGS_ROOT = (Resolve-Path ../args).Path
$env:FIDAN_SETUP_ROOT = (Resolve-Path ../fidan-actions).Path
$env:FIDAN_EXPECTED_VERSION = $Candidate.compiler_version

npm run docs:test
npm run docs:check:fidan
```

`FIDAN_ARGS_ROOT` supplies the reviewed package source needed by DAL/args examples. `FIDAN_SETUP_ROOT` is used by the dependency-contract tests in `docs:test`. A `dal` checkout is not needed for these two commands; the registry-reference drift check in CI uses the exact `dal_sha` from the same candidate file separately.

For interpreter/JIT work, CI additionally runs `node scripts/check-fidan-docs.mjs --jit-threshold 1`. Cranelift and LLVM/native execution are optional separate validation paths: build the corresponding runtime prerequisites from the exact compiler checkout, then pass `--backend cranelift` or `--backend llvm` to `scripts/check-fidan-docs.mjs`. They are not required for an ordinary documentation-only change unless the changed examples use those paths.

The published-incompatible-compiler negative control is also optional. Set `FIDAN_INCOMPATIBLE_BIN` to the absolute path of that separate released binary to run its regression; when it is unset, that one test reports a skip. Never point `FIDAN_BIN` at the incompatible control.

Before opening a pull request, make sure the relevant checks pass.

## Project Structure

The app is a SvelteKit project deployed to Cloudflare Pages.

Important areas:

```text
src/
  lib/
    components/   reusable UI components
    content/      structured docs/release content
    data/         shared site data and marketing copy
    server/       server-side loaders and integrations
    utils/        shared content/navigation helpers

  routes/         site, docs, releases, install endpoints

static/           static assets
e2e/              browser smoke tests
```

## Contribution Guidelines

Please keep contributions:

- focused
- well-structured
- easy to review
- aligned with the current design system

When working in this repo:

- avoid introducing one-off visual patterns when a shared component is better
- prefer shared data/config over duplicated literals
- keep copy clear and intentional
- preserve the visual relationship between `fidan.dev`, `docs.fidan.dev`, and
  `dal.fidan.dev`
- make sure changes work on mobile as well as desktop
- keep the repo formatted with `npm run format:all` before committing

## Design Expectations

This site should feel modern, polished, and branded.

Please preserve:

- the green-led Fidan/Dal visual identity
- the dark-first design direction
- a clean, premium docs experience
- restrained, meaningful animation

Do not introduce:

- generic bootstrap-looking layouts
- inconsistent spacing systems
- random accent colors that fight the existing brand
- large visual rewrites unrelated to the contribution

## Pull Requests

Recommended process:

1. create a focused branch
2. make the smallest coherent change that solves the problem
3. run the relevant checks
4. open a pull request with clear context

A good pull request should explain:

- what changed
- why it changed
- whether content, design, or behavior changed
- any follow-up work still worth doing

## Content Changes

For docs and marketing copy:

- prefer concrete, useful language over vague slogans
- avoid overclaiming performance or ecosystem maturity
- keep examples aligned with the actual Fidan language/toolchain behavior
- update related sections if navigation or terminology changes

## Security

If you discover a security issue, do not post exploit details publicly.

See [SECURITY.md](SECURITY.md) for reporting guidance.

## Code of Conduct

Please keep collaboration respectful and constructive.

See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
