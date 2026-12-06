---
asset: user-guide
status: active
organization: "ZeroOverhead.ai"
file: CONTRIBUTING.md
module: ZeroOverhead.ai Plugins / Contributing
copyright: "Copyright 2026 ZeroOverhead.ai"
license: Apache-2.0
---

# Contributing

These rules follow the ZeroOverhead.ai organization contribution policy. This
repository MAY add stricter rules in its own `AGENTS.md`; it MUST NOT weaken
these.

## License of contributions

ZeroOverhead.ai projects are licensed under the
[Apache License 2.0](LICENSE). By contributing you agree your contribution is
licensed under the same terms (inbound = outbound), as Apache-2.0 section 5
provides.

## Developer Certificate of Origin

Every commit MUST carry a `Signed-off-by` trailer whose name and email match
the commit author, certifying the
[Developer Certificate of Origin 1.1](https://developercertificate.org/):

```bash
git commit -s -m "Add feature"
```

Add the trailer to existing commits on your branch with
`git rebase --signoff <base>` before review (only on a branch you own). The
[DCO GitHub App](https://github.com/apps/dco) reports a check named `DCO` on
every pull request. It requires the `Signed-off-by` email to match the commit
author and skips merge commits and bots. Do not add `Co-Authored-By` trailers
to satisfy it.

## Proposing a change

1. Open an issue first; describe the outcome and acceptance criteria.
2. Work on a branch linked to that issue (`feature/<id>-<slug>`,
   `fix/<id>-<slug>`, or `chore/<id>-<slug>`), ideally in its own worktree.
3. Keep commits focused and the change small; update tests, docs, and the
   changelog with the change.
4. Open a review change (pull request) against the default branch. Start it as
   Draft and mark it Ready only when verification and review are complete.
5. Merges use squash unless the repository's merge policy says otherwise.

`AGENTS.md` is the entry point for this repository's conventions and its
verification; read it before changing code.

## File headers

New source and documentation files carry the Apache-2.0 header forms in
[LICENSE-HEADERS.md](LICENSE-HEADERS.md).

## Trademarks and security

Trademark rules are in [TRADEMARKS.md](TRADEMARKS.md). Report vulnerabilities
privately as described in [SECURITY.md](SECURITY.md), not in a public issue.
