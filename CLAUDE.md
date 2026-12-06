# landgroup
_Last verified: 2026-12-06._

landgroup is a static tour site; its live pages and assets are on `gh-pages`.
Product: Landgroup; unit: WorldEnterpriseGroup, WEG portfolio.

## Build, test, run, ship
- `gh-pages` defines Grunt tasks `dev`, `dist`, and `sftp`; `package.json` has no npm scripts or test task.
- CI on `gh-pages` runs `check:local-refs`, which calls `scripts/check-new-missing-refs.sh`; it checks local references and does not build.
- The site is published by GitHub Pages from `gh-pages`; the SFTP task's settings are in `grunt-settings.js`.

## Layout and traps
- Default branch `main` contains only README.md and LICENSE; the site, CI config, and separate `CLAUDE.md` are on `gh-pages`.
- `Gruntfile.js` and its settings are also on `gh-pages`; do not expect their files on `main`.

See fleet standards at `~/.claude/CLAUDE.md` and ownership at `hypervoid/hyperharness/src/hyperharness/prompts/ownership.md`.
