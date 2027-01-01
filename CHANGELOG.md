# Changelog

All notable changes are recorded here. Product changes begin only after the
`zerooverhead-ai/portfolio#456` design is approved.

## Unreleased

### Added

- Add the repository governance files: `AGENTS.md`, `CONTRIBUTING.md`,
  `SECURITY.md`, `TRADEMARKS.md`, `LICENSE-HEADERS.md`, `NOTICE`, and the
  README (plugins#2).
- Document the DCO GitHub App check (`DCO`) as the pull request sign-off
  check (plugins#2).
- Add `bun run verify`, which checks formatting with Biome and lints Markdown
  with markdownlint-cli2, using public npm packages only (plugins#2).

### Changed

- Adopt BOM `0.1.0-rc.20261231221226` and development tooling (`biome` and `tooling`)
  `0.1.0-rc.20270101123531`. `bun run verify` now also checks that `bun.lock` is portable, and
  `verify:ci` runs the same checks as `verify` (plugins#16).
- Remove the front matter from the root README so the repository page shows no
  metadata table above the title (plugins#9, portfolio#510).
- Rebuild `.gitignore` from the standard Node ignore rules plus `.worktrees/`,
  `HANDOFF.md`, and `.DS_Store` (plugins#2).
