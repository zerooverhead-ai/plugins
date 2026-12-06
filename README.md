---
asset: user-guide
status: active
organization: "ZeroOverhead.ai"
file: README.md
module: ZeroOverhead.ai Official Plugins
copyright: "Copyright 2026 ZeroOverhead.ai"
license: Apache-2.0
---

# ZeroOverhead.ai Plugins

This is the public repository of ZeroOverhead.ai's official AI-tool plugin
marketplace. Its one plugin, `zerooverhead`, connects supported AI tools to Mind
and registers the hooks defined by the approved design. It contains no rules,
skills, or agents; Mind serves those.

The implementation has not started. `zerooverhead-ai/portfolio#456` owns the
design and `zerooverhead-ai/portfolio#457` owns the plugin implementation.

## Verification

```bash
bun install && bun run verify
```

`verify` checks JSON and Markdown formatting with Biome and lints every Markdown
file with markdownlint-cli2 using its default rules. Markdown lines are limited
to 100 characters, the line width of the organization's shared Biome policy
(`lineWidth`). Both tools come from the public npm registry, so outside
contributors can run it. The repository has no plugin manifests yet; manifest
schema validation is added with `zerooverhead-ai/portfolio#457`.

## Public repository

Keep credentials, internal addresses, private links, and customer data out of
every file, test, example, and manifest in this repository.

## License

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE). Contributions require
a Developer Certificate of Origin sign-off; see [CONTRIBUTING.md](CONTRIBUTING.md).
