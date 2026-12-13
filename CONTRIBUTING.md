# Contributing to Kamandar

Thanks for your interest! Kamandar is a small, deliberately minimal personal
tool. Contributions that keep it small, dependency-free and well-tested are very
welcome. By taking part you agree to the [Code of Conduct](CODE_OF_CONDUCT.md).

## Ground rules

These constraints are the whole point of the project. Please preserve them:

- **Stdlib only.** No gems, no `Gemfile`, no `bundler` at runtime. Only
  `net/http`, `net/smtp`, `json`, `socket`, `cgi`, `date`, `time`, `tmpdir`,
  `rbconfig` and friends.
- **No backend.** No database, no OAuth flow, no hosted service. The only
  network listener is the opt-in `--serve` web app, bound to `127.0.0.1`.
- **Ruby 3.2+.**
- **No secrets in output.** The token must never reach the browser page, the
  `--serve` response, the email digest or the menu-bar document. Acceptance
  tests enforce this; keep them green.
- **Keep the layering.** Engine → buckets → Surface:
  - The **Engine** is pure and side-effect-free (no network, no ENV, no I/O,
    no `Time.now`; `today:` and `mode:` are injected). New classification,
    time or query-building logic goes here and must be unit-testable offline.
  - **Surfaces** only consume the buckets hash; they never re-query or
    re-classify. A new output is a new surface, not an engine change.

## Development setup

```sh
git clone https://github.com/cdrrazan/Kamandar.git
cd Kamandar
ruby -wc lib/kamandar.rb        # syntax check
ruby test/test_kamandar.rb      # acceptance suite (zero network)
gem install standard            # linter: a dev tool, not a project dependency
standardrb lib test             # lint
ruby lib/kamandar.rb --serve --demo   # try the web app with fake data, no token
```

The pinned development Ruby is in `.ruby-version`; CI also tests 3.2 and 3.3.

### Layout

```text
lib/kamandar.rb        # engine, surfaces, GitHub/Mailer/Server, Config, CLI (single file)
test/test_kamandar.rb  # acceptance suite: the spec of record
service/               # launchd agents for --serve and the daily --email digest
menubar/               # SwiftBar plugin wrapper + install scripts
install.sh             # symlinks the CLI to ~/.local/bin/kamandar
```

No build step.

## Tests

`test/test_kamandar.rb` is the spec of record. It's a hand-rolled harness
(`check` / `ok` helpers), not Minitest or RSpec, so the project stays
stdlib-only. It uses a fixed "today" (Monday 2026-06-22) and fabricated GraphQL
hashes, so it runs offline with no token.

- Every behaviour change **must** come with a test, written first.
- Prefer adding a focused fixture plus a `check`/`ok` assertion over reworking
  existing cases.
- `ruby test/test_kamandar.rb` must print `0 failed`.
- When the suite grows, update the test count in the README badge, the
  project-layout tree and the Tests section.

## Code style

- Lint with [Standard Ruby](https://github.com/standardrb/standard):
  `standardrb lib test`, and `standardrb --fix lib test` for safe autocorrect.
  Offenses that can't be fixed safely live in `.standard_todo.yml`; remove an
  entry once you fix it.
- `# frozen_string_literal: true`, two-space indentation (see `.editorconfig`),
  `module_function` for stateless modules.
- Naming: `snake_case` methods and variables, `CamelCase` modules and classes,
  `SCREAMING_SNAKE_CASE` constants, predicates end in `?`.
- YARD-style comments (`@param`, `@return`, `@raise`) on modules and public
  methods. Inline comments explain *why*, not *what*.
- Keep the in-file header of `lib/kamandar.rb`, the README and `CLAUDE.md` in
  sync with any config, flag or behaviour change.

## Branches and commits

- Branch from `main` as `type/short-desc` (e.g. `feat/linear-provider`,
  `fix/stale-weekend-math`), where `type` is a Conventional Commit type.
- Use [Conventional Commits](https://www.conventionalcommits.org/):
  `feat:` `fix:` `refactor:` `test:` `docs:` `style:` `chore:` `build:` `ci:`
  `perf:`, e.g. `feat(serve): add keyboard shortcuts`.
- One concern per commit. Explain the *why* in the body when it isn't obvious.

## Pull requests

- Fill in the PR template: what changed, why, and any new config or flags.
- CI (lint + tests on Ruby 3.2–3.4) must be green.
- Add an entry under `Unreleased` in [CHANGELOG.md](CHANGELOG.md) for
  user-facing changes.
- Keep PRs focused: one logical change per PR.

## Reporting bugs

Open an issue using the bug form. Include the command you ran, the relevant
non-secret config, what you expected vs. what happened, and `ruby -v`.

**Never paste your `GITHUB_TOKEN`, SMTP password or any other secret** into an
issue, PR or log. Security problems go privately to the address in
[SECURITY.md](SECURITY.md).

## Supporting the project

If Kamandar saves you time, see [FUNDING.md](FUNDING.md) for ways to support it,
including GitHub Sponsors.
