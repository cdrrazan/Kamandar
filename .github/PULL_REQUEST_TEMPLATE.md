## Summary

<!-- What does this change, and why? Link the issue it closes, e.g. "Closes #12". -->

## Type of change

- [ ] `feat` — new feature (bucket, flag, surface, config key)
- [ ] `fix` — bug fix
- [ ] `refactor` — no behaviour change
- [ ] `docs` — documentation only
- [ ] `chore` / `ci` / `build` — tooling, config, CI

## Checklist

- [ ] `ruby test/test_kamandar.rb` passes (`0 failed`); new behaviour has a test
- [ ] `standardrb` is clean
- [ ] Still stdlib-only: no gem, `Gemfile` or bundler added
- [ ] No token or secret can reach any rendered output (HTML, server page, email, menu bar)
- [ ] README / `CLAUDE.md` / in-file header updated if flags, config or behaviour changed
- [ ] `CHANGELOG.md` `Unreleased` entry added for user-facing changes
- [ ] Test count updated in README (badge, layout tree, Tests section) if the suite grew
