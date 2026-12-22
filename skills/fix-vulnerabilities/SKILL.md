---
name: fix-vulnerabilities
description: Upgrade the vulnerable dependencies Revix found in this repository, in one change. Use when the user asks to fix vulnerabilities, CVEs, security alerts or insecure dependencies that Revix reports.
argument-hint: "[minimum severity: critical, high, medium or low]"
---

# Fix vulnerable dependencies

Minimum severity: $ARGUMENTS. If empty, use `medium`.

1. Run `git remote get-url origin` and call the Revix tool `resolve_repository` with the result. If Revix asks the user to sign in, tell them to run `/mcp`, pick `revix` and authenticate, then stop.
2. Call `list_vulnerabilities` with that repository and `min_severity`. Keep calling with `offset` until `next_offset` is null.
3. If a package is marked `is_malicious`, tell the user first, then remove it.
4. Upgrade each package to its `fixed_version`:
   - Direct dependency: change the version in its manifest.
   - Transitive dependency: upgrade the direct dependency that brings it in. If that isn't possible, use the package manager's override or resolution.
   - No `fixed_version`: leave it and report it.
   - Major version upgrade: read the changelog for breaking changes, and ask the user if the code needs more than small edits.
5. Regenerate every lockfile in `lockfile_paths` with the project's own package manager. Never edit a lockfile by hand.
6. Build the project and run its tests.
7. Summarize what you upgraded, what you skipped and why. Commit, push or open a pull request only if the user asked. Revix marks the vulnerabilities fixed on its next scan.

Never call `dismiss_vulnerability` unless the user decided that a vulnerability doesn't apply and said why.
