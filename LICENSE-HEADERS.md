---
asset: operator-guide
status: active
organization: "ZeroOverhead.ai"
file: LICENSE-HEADERS.md
module: GitHub / Organization License Header Forms
copyright: "Copyright 2026 ZeroOverhead.ai"
license: Apache-2.0
---

# License header forms

All ZeroOverhead.ai files use the Apache License 2.0 and one copyright notice,
`Copyright 2026 ZeroOverhead.ai`. Do not add "All rights reserved", `@author`,
or `@maintainer` fields.

| Where | Form |
| --- | --- |
| JSDoc / TSDoc file header | `@copyright Copyright 2026 ZeroOverhead.ai` and `@license SPDX-License-Identifier: Apache-2.0` |
| Markdown frontmatter | `copyright: "Copyright 2026 ZeroOverhead.ai"` and `license: Apache-2.0` |
| HTML-comment, hash, and other comment headers | `Copyright 2026 ZeroOverhead.ai` and `SPDX-License-Identifier: Apache-2.0` |
| `package.json`, plugin and registry manifests, schemas, pyproject | `"license": "Apache-2.0"` (every `package.json` carries the field) |
| Docker / OCI label | `org.opencontainers.image.licenses` = `Apache-2.0` |

## Repository files

- Root `LICENSE`: the unmodified Apache License 2.0 text. Nested package
  `LICENSE` files use the same text.
- Root `NOTICE`: start from `templates/NOTICE` in `zerooverhead-ai/.github`. Add a
  "Third-party notices" section only when third-party material requires one.
- Published packages include `LICENSE` and `NOTICE` in their tarball
  (`files`).
- `CONTRIBUTING.md`: states the Apache-2.0 inbound terms and the Developer
  Certificate of Origin sign-off, and points to the organization policy.
- `README.md`: a "License" section naming Apache-2.0 with links to `LICENSE`
  and `NOTICE`.
