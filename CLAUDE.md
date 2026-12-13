# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository. It follows Rajan's standard project template (`~/.claude/templates/CLAUDE.md`), merged with the repo-specific notes below. Personal, uncommitted overrides go in `CLAUDE.local.md` (gitignored).

## Project

- **Name:** Kamandar
- **What it is:** a personal, single-user GitHub command center: one command shows your review/WIP/assigned/stale work queue in the terminal, a TUI, a static page, a local web app, the macOS menu bar or a daily email
- **Repo:** `cdrrazan/Kamandar` · **Visibility:** public · **License:** MIT
- **Stack:** Ruby 3.2+ (dev: 3.4.13, `.ruby-version`) · stdlib only · Standard Ruby for lint · GitHub Actions CI
- **Live / demo:** https://kamandar.hubaru.com (repo homepage)
- **Author:** Rajan Bhattarai (@cdrrazan) · github@rajan.dev · security/CoC contact: irajanbhattarai@gmail.com
- **Tickets:** GitHub issues

## What this is

Kamandar — a personal, single-user GitHub "command center" CLI. One command prints your current GitHub work queue (reviews owed, draft WIP, assigned-not-started issues, stale PRs). Ruby, **stdlib only — no gems, no Gemfile, no bundler**. Requires Ruby 3.2+. No backend: no DB, no OAuth; the only listener is the opt-in `--serve`, bound to `127.0.0.1`.

## Commands

```sh
ruby test/test_kamandar.rb          # run the full acceptance suite (zero network)
ruby -wc lib/kamandar.rb            # syntax check
standardrb lib test                 # lint (gem install standard — dev tool, not a dependency)
standardrb --fix lib test           # safe autocorrect only
./install.sh                        # symlink CLI to ~/.local/bin/kamandar (run from anywhere)
ruby lib/kamandar.rb --init         # first-run wizard: verify + save token/login to config file
ruby lib/kamandar.rb                # run CLI, terminal output (needs env vars or --init below)
ruby lib/kamandar.rb --serve        # live web app on http://127.0.0.1:4567 (--port N to change)
ruby lib/kamandar.rb --serve --tunnel  # also spawn a Cloudflare Tunnel child (implies --serve)
ruby lib/kamandar.rb --menubar      # print a SwiftBar/xbar plugin document (one shot, stdout)
ruby lib/kamandar.rb --email        # send the daily-summary email via SMTP (needs SMTP_* config)
ruby lib/kamandar.rb --email --demo # print the digest to stdout, no SMTP send (preview)
ruby lib/kamandar.rb --dashboard    # full-screen Matrix TUI (rain splash; r=refresh, q=quit)
ruby lib/kamandar.rb --browser      # render + open static HTML page
ruby lib/kamandar.rb -b --watch 60  # live browser tab, re-fetch every 60s
ruby lib/kamandar.rb --serve --demo # fabricated data (no token) — screenshots/offline trials
ruby lib/kamandar.rb --serve --no-open # serve headless — don't auto-open a browser tab
./service/install-service.sh        # persist --serve as a launchd LaunchAgent (macOS; always-on)
./service/uninstall-service.sh      # stop + remove that LaunchAgent
./menubar/install-menubar.sh [5m]   # install as a SwiftBar menu-bar plugin (needs SwiftBar)
./menubar/uninstall-menubar.sh      # remove the SwiftBar plugin
./service/install-digest.sh [22:00] # schedule the daily --email summary via launchd (default 10 PM)
./service/uninstall-digest.sh       # unschedule + remove that LaunchAgent
```

`--serve` can run as an always-on macOS service: `service/install-service.sh` renders `service/com.kamandar.serve.plist` (filling in this machine's repo/ruby/home) into `~/Library/LaunchAgents`, then `bootstrap`s it with `RunAtLoad` + `KeepAlive`. The agent runs `--serve --no-open --tunnel` (headless) with `KAMANDAR_CONFIG` → repo `.env` (git-ignored; holds the token) and `HOME` set so cloudflared finds `~/.cloudflared`. The Ruby server binds `127.0.0.1`; the `cloudflared tunnel run kamandar` child publishes it at the hostname in `~/.cloudflared/config.yml` (`kamandar.byaru.com`), which **must** sit behind Cloudflare Access (it's a live PAT-backed queue). `run_server` traps `SIGTERM` → `Interrupt` so a launchd stop runs the `ensure` and reaps the tunnel child instead of orphaning it; the service scripts also `pkill` a stray `cloudflared tunnel run kamandar` as a backstop. Logs: `~/Library/Logs/kamandar.{out,err}.log`.

Required config to actually run (not needed for tests): `GITHUB_TOKEN` (classic PAT: `repo, read:org, read:project`), `GH_LOGIN`. Optional: `PROJECT_URL` (enables bucket #3), `STALE_DAYS` (age gate for bucket #7; **default `0` = show every gone-quiet PR**, `N>=1` = only those quiet `>= N` days, negatives clamped to 0; `--init` prompts for it; `--serve` has a live **Stale after** field → `?stale=N` per-request override for `N>=1`, folded into config in `serve_queue`), `SMTP_HOST`/`SMTP_PORT`/`SMTP_USER`/`SMTP_PASS`/`SMTP_TLS`/`MAIL_FROM`/`MAIL_TO` (for `--email`; resolved into `config[:mail]`), `IGNORE_OLDER_THAN` (`/--ignore-older-than N`: hide any issue/PR untouched for > N calendar days; `0`/unset = show all — applied uniformly in `Engine.classify`, so every surface inherits it), `DAY_MODE`, `NOT_STARTED_STATUSES`, `ITERATION_FILTER`, `ITERATION_FIELD`. Supply via shell env **or** a persisted config file (`--init` writes it). See the README config table or the header comment in `lib/kamandar.rb`.

**Config resolution** (`Config.from`): precedence is **CLI flags > real ENV > config file**. The config file is a flat `KEY=VALUE` list (same names as the ENV vars; `#` comments, optional `export ` prefix, quotes stripped — parsed by hand, no dotenv gem). Path: `$KAMANDAR_CONFIG`, else `$XDG_CONFIG_HOME/kamandar/config`, else `~/.config/kamandar/config`. `Config.load_file`/`config_path`/`render_file` are pure + unit-tested; the wizard (`CLI.run_init`) and `0600` write are the only side effects. `--init` verifies the token via `GitHub.viewer_login` (Engine.build_viewer_query) before saving. Tests stay hermetic by pointing `KAMANDAR_CONFIG` at a tempfile. `install.sh` symlinks `lib/kamandar.rb` → `~/.local/bin/kamandar` (symlink, so `git pull` updates in place).

No single-test runner — the suite is a hand-rolled harness (`check`/`ok` helpers), not Minitest/RSpec. Comment out cases or add a guard to isolate one.

## Architecture

Everything lives in one file: `lib/kamandar.rb`. Layers are Ruby modules, ordered **Engine → buckets → Surface**:

- **`Engine`** — pure, side-effect-free: no network, no ENV, no I/O. Time math, GraphQL query *strings*, and all classification. Operates on **raw GraphQL node hashes (string keys)** so the same code classifies fixtures and live data. This is the unit-testable core.
- **buckets** — a plain hash `Engine.classify` returns. **The bucket set depends on scope** (`config[:scope][:mode]`): `project` is board-driven (`classify_project` → `{reviews_owed, wip, assigned_not_started, in_review, in_qa, blocked, stale, forgot_reviewer}`); every other scope is issue+PR driven (`classify_issue` → `{reviews_owed, assigned_todo, assigned_wip, assigned_review, assigned_no_reviewer, stale}`, classified by each assigned issue's linked-PR state via `issue_pr_state`; **`assigned_no_reviewer` additionally folds in your own ready PRs with no reviewer requested** — `my_prs.select(&forgot_reviewer?)`, deduped by PR url against issue-linked ones — so a standalone PR isn't invisible in global the way it's caught by project's `forgot_reviewer`). `Engine.bucket_meta(mode)` returns the ordered metadata for that mode (`BUCKETS_PROJECT` / `BUCKETS_ISSUE`); both surfaces iterate it. `Engine::BUCKETS` aliases the project set.
- **`Surface` / `TerminalSurface` / `DashboardSurface` / `BrowserSurface` / `ServerSurface` / `MenubarSurface`** — consume buckets only; never re-query or re-classify. Contract is `render`/`page(buckets, ...) -> String` + `emit`. `MailSurface` (`--email`) is that "adding email = one more surface, **no engine change**" claim made real: pure, builds a plain-text digest + RFC-822 message (`subject`/`text_body`/`message`) from buckets, token never in output; the SMTP send lives in `Mailer` (see below). `service/install-digest.sh` schedules `--email` as a launchd agent (default 22:00). `ServerSurface` is a self-contained, data-honest 3-column dashboard (ported from a Claude Design mockup — Instrument Sans/JetBrains Mono, oklch palette, own `extra_css`, no `BrowserSurface.css`): a glass header with the scope segmented control, a left rail of anchor-linked bucket lanes, a KPI row + one anchored `<section>` per bucket in the main column, and a right rail (queue-at-a-glance bars + oldest-waiting + focus card). **Every panel is computed from the real buckets** — no fabricated CI/diff/velocity data. `MenubarSurface` (`--menubar`) is the proof of that extensibility: it emits a **SwiftBar/xbar plugin document** to stdout (first line = bar title, `---` = dropdown, `--` = submenu item, ` | href= color=` = params), pure and token-free; `menubar/` ships a plugin-wrapper template + install/uninstall scripts that render it into the SwiftBar plugin folder (interval in the filename). SwiftBar is an external app (like cloudflared), not a Ruby dep.
- **`GitHub`** — the *only* outbound GraphQL layer (`Net::HTTP`). **`Mailer`** — the *only* outbound SMTP layer (`Net::SMTP`, STARTTLS): `deliver(message, config[:mail])`, raises `Mailer::Error`; knows nothing about buckets. **`Server`** is the *only* inbound one: a minimal stdlib `TCPServer` HTTP/1.1 loop for `--serve`, bound to `127.0.0.1`. Its pure helpers (`parse_request`, `http_response`, `resolve_scope`) are unit-tested; the accept loop lives in `CLI.run_server`. `Config` resolves ENV + CLI flags (flags win). `CLI` is the only place with side effects + ENV.
- **`--tunnel`** (optional): `CLI.start_tunnel`/`stop_tunnel` spawn `cloudflared tunnel run <name>` (default `kamandar`, or `--tunnel <name>`/`$KAMANDAR_TUNNEL`) as a child of `run_server` and TERM+reap it in the `ensure`, so one Ctrl-C stops both. cloudflared is an external binary (not a Ruby dep), dials the unchanged `127.0.0.1` bind, and falls back to local-only with a warning if absent. `--tunnel` implies `--serve`. The public hostname lives in the user's `~/.cloudflared/config.yml`, not in this repo.
- **`Demo`** — pure, deterministic fake-data generator (`Demo.buckets(mode)`): 15–20 rows/bucket shaped exactly like `Engine.classify` output. `--demo` short-circuits `fetch_and_classify` (and skips `validate!`), so any surface renders offline with no token — used for screenshots. `ServerSurface` renders every bucket as a full section (all rows, no pagination); relative ages ("2d ago") come from each row's `updated_at`.

The whole file is guarded by `if __FILE__ == $PROGRAM_NAME` at the bottom, so `test/` can `require` it without running or reading ENV.

## Conventions specific to this repo

- **Keep the engine pure.** `today:` and `mode:` are injected as args (never `Time.now` inside Engine) — that's what makes the suite deterministic with a fixed "today" (Monday 2026-06-22). Preserve that when editing classification.
- **Stdlib only.** Do not add gems or a Gemfile. A new dependency breaks the project's core constraint.
- Tests are the **spec of record** (`test/test_kamandar.rb` header says so). Behavior changes should update tests alongside.
- The browser surface renders **one self-contained HTML file** (inline CSS, no CDN/external assets, no `<script src>`, works over `file://`). Tests assert these properties (#13f–h) and that **no token ever reaches the HTML** (#14). Don't introduce external assets or pass secrets into `render`. The same **token-never-in-output** guarantee covers `ServerSurface.page`/`error_page` and the live `--serve` response (tests assert it on all three). The server binds `127.0.0.1` only — never `0.0.0.0`.

## Bucket #7 (stale PRs) — the non-obvious logic

Don't key staleness off `reviewDecision` — it stays `CHANGES_REQUESTED` after the author pushes fixes, dropping the PR you most want flagged. Instead a **timestamp race** decides who holds the ball:

`handoff_at = max(last review-requested, last push, PR created)` vs `reviewer_last_action_at` (latest APPROVED/CHANGES_REQUESTED; plain COMMENTED ignored). Ball is on reviewer when `handoff > action` (or they never acted); stale when that's true, not a draft, and `days_since(handoff) >= STALE_DAYS` (so `STALE_DAYS=0`, the default, flags every gone-quiet PR). Any push resets the clock by design (see `Engine.handoff_at` to change that).

## Docs

`V2.md` is a design-only roadmap (multi-provider: GitLab/Jira/Linear) — not implemented. `SECURITY.md` covers the token-never-in-HTML guarantee **and** the `KAMANDAR_HOST` opt-out (the `Dockerfile` sets `0.0.0.0` so a reverse proxy can reach `--serve` in a container; the app has no auth of its own). `FUNDING.md` + `.github/FUNDING.yml` cover sponsorship; maintainer contact is `irajanbhattarai@gmail.com` (also the security-report address). Test count is currently **313** — the README badge, the layout tree comment, and the Tests section all quote it, so update all three when the suite grows.

## How to work in this repo

1. **Test first.** Write the failing case in `test/test_kamandar.rb` (the hand-rolled `check`/`ok` harness: this repo's stand-in for RSpec, because it is stdlib-only), then the implementation, then refactor. No feature or bug fix lands without a test.
2. **Before finishing any task:** `ruby test/test_kamandar.rb` prints `0 failed`, `standardrb lib test` is clean, and docs are updated (README, the in-file header of `lib/kamandar.rb`, this file, CHANGELOG `Unreleased`) if behaviour, config, flags or commands changed.
3. **Commit only when Rajan asks**, then in small atomic Conventional Commits (`feat:` `fix:` `refactor:` `test:` `docs:` `style:` `chore:` `build:` `ci:` `perf:`), one concern each. "Don't commit" / "I'll commit" / "review only" → leave changes unstaged and hand back suggested commit messages.
4. **Branches:** base is `develop` if it exists on origin, else `main` (today: `main`). Never commit directly to the base; branch as `type/desc`, push and open a PR only with Rajan's OK. Never force-push, never merge a PR.
5. **Ask before:** adding any dependency (the answer is almost always no: stdlib only), changing CLI flags, env var names or bucket keys, or changing the layering.
6. **Don't guess.** Never invent URLs, version history or features in docs.

## Code standards

- **Naming:** `snake_case` methods/variables/files · `CamelCase` modules/classes · `SCREAMING_SNAKE_CASE` constants · predicates end in `?` · dangerous methods end in `!`.
- **Style:** Standard Ruby (`.standard.yml`, Ruby 3.2 target). Offenses that need unsafe fixes are parked in `.standard_todo.yml`; remove an entry once fixed. `# frozen_string_literal: true`, two-space indent (`.editorconfig`), `module_function` for stateless modules.
- **Comments:** YARD-style (`@param`, `@return`, `@raise`, `@example` where non-obvious) on modules and public methods. Inline comments explain *why*. No commented-out code. Update comments in the same commit as the code.

## Required repo files

Keep present and accurate: `README.md` (test-count badge, layout tree and Tests section quote the suite size) · `LICENSE` (MIT) · `CONTRIBUTING.md` · `CODE_OF_CONDUCT.md` · `SECURITY.md` · `CHANGELOG.md` (Keep a Changelog; add to `Unreleased` as you go) · `FUNDING.md` + `.github/FUNDING.yml` · `.github/` (`workflows/ci.yml`, `dependabot.yml`, issue forms, PR template, `CODEOWNERS`) · `.editorconfig` · `.gitattributes` · `.gitignore` · `.ruby-version` · `.standard.yml`.

## Definition of done

- [ ] Test written first and the suite passes (`0 failed`)
- [ ] `standardrb lib test` clean
- [ ] Public methods documented (YARD)
- [ ] README / in-file header / this file updated if behaviour, config or commands changed
- [ ] `CHANGELOG.md` `Unreleased` entry for user-facing changes
- [ ] No token or secret reachable from any output (HTML, server, email, menu bar)
- [ ] Atomic Conventional Commits; CI green

## Never

- Add a gem, `Gemfile` or bundler
- Commit secrets, `.env` or tokens; let a token reach any rendered output
- Bind `--serve` to anything but `127.0.0.1` by default
- Call `Time.now`, read ENV or do I/O inside `Engine`
- Force-push, or commit directly to `main` / `develop` (unless Rajan explicitly says "commit to main")
- Mix unrelated changes in one commit
- Write placeholder images, fake badges or invented docs content
- Start, stop or restart the app, the launchd services, Docker or tunnels unless asked
