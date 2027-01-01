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

`verify` checks JSON and Markdown formatting with Biome, lints Markdown and TSDoc
headers with `zo-biome`, validates REUSE 3.3 compliance, and checks the BOM and
tooling declarations, names and the portability of `bun.lock`. Markdown lines are limited to 100 characters (`lineWidth`).
The repository has no plugin manifests yet; manifest schema validation is added
with `zerooverhead-ai/portfolio#457`.

## Public repository

Keep credentials, internal addresses, private links, and customer data out of
every file, test, example, and manifest in this repository.

## License

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE). Contributions require
a Developer Certificate of Origin sign-off; see [CONTRIBUTING.md](CONTRIBUTING.md).
