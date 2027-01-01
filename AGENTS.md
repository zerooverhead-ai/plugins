---
asset: tool-instruction
status: active
scope: repository-defaults
organization: "ZeroOverhead.ai"
file: AGENTS.md
module: ZeroOverhead.ai Plugins / Agent Instructions
copyright: "Copyright 2026 ZeroOverhead.ai"
license: Apache-2.0
---

# ZeroOverhead.ai Plugins Agent Instructions

- Read the governing issue and the approved design before implementing product
  behavior. `zerooverhead-ai/portfolio#457` depends on the approved design in
  `zerooverhead-ai/portfolio#456`; this repository's bootstrap is not product
  authorization.
- The plugin installs only the approved Mind connection and hook integration.
  Do not add rules, skills, agents, or reference files; Mind serves those.
- Use TypeScript for new code. Do not add standalone scripts or duplicate
  product behavior in installer shims.
- This repository is public: no credentials, private links, internal
  addresses, or customer data in files, tests, examples, or metadata.
- Contribution, security, trademark, and DCO rules are in the files at the
  repository root: `CONTRIBUTING.md`, `SECURITY.md`, `TRADEMARKS.md`,
  `LICENSE-HEADERS.md`. The DCO check is the DCO GitHub App (check name
  `DCO`).

## Verification

Run `bun install && bun run verify`. `verify` runs Biome CI, `zo-biome markdown`,
REUSE license/header checks (`mise exec -- reuse lint`), TSDoc/conformance checks,
`bom-node check`, `zo-tooling check`, and `zo-tooling lock portable`. Manifest schema validation is added with
`zerooverhead-ai/portfolio#457`.
