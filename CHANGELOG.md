# Changelog

All notable changes to Kamandar are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

No release has been tagged yet. The code declares `VERSION = "1.0.0"`
(`lib/kamandar.rb`); the first tag will open a versioned section below.
Until then, see the [commit history](https://github.com/cdrrazan/Kamandar/commits/main)
for what shipped before this file existed.

## [Unreleased]

### Added

- Standard repo files: `CODE_OF_CONDUCT.md`, `CHANGELOG.md`, issue forms,
  pull request template, `CODEOWNERS`, `.editorconfig`, `.gitattributes`.
- `.ruby-version` pinning the development Ruby.
- Standard Ruby (`standardrb`) as the linter, with a `.standard_todo.yml` for
  offenses that safe autocorrect can't fix.
- GitHub Actions CI: lint plus the acceptance suite on Ruby 3.2, 3.3 and 3.4.
- Dependabot for GitHub Actions updates.

### Changed

- Ruby sources reformatted with `standardrb --fix` (safe autocorrect only; no
  behaviour change, suite still green).
- `CONTRIBUTING.md` brought up to date with the current feature set, branch
  naming, Conventional Commits and the lint step.
- `CLAUDE.md` merged with the standard project template.

[Unreleased]: https://github.com/cdrrazan/Kamandar/commits/main
