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

- Read the governing issue and the approved design before implementing product behavior. `zerooverhead-ai/portfolio#457` depends on the approved design in `zerooverhead-ai/portfolio#456`; this repository's bootstrap is not product authorization.
- The plugin installs only the approved Mind connection and hook integration. Do not add rules, skills, agents, or reference files; Mind serves those.
- Use TypeScript for new code. Do not add standalone scripts or duplicate product behavior in installer shims.
- This repository is public: no credentials, private links, internal addresses, or customer data in files, tests, examples, or metadata.
- Contribution, security, trademark, and DCO rules are in the files at the repository root: `CONTRIBUTING.md`, `SECURITY.md`, `TRADEMARKS.md`, `LICENSE-HEADERS.md`, and `.github/workflows/dco.yml`.

## Verification

This repository has no `package.json` yet, so it has no `verify` script. Add one with the first TypeScript code, using direct `bun` lifecycle calls and `bun:test` as the only test runner. Until then a change is checked by the DCO workflow and a review of the Markdown and YAML files.
