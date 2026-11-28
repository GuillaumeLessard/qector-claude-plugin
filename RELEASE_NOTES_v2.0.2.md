# QECTOR Claude Plugin 2.0.2 - release notes

**Maintenance release.** 2.0.2 replaces 2.0.1, which is withdrawn. The code,
the 12 default tools, the schemas and the pinned backend
(`qector-decoder-v3==1.0.1`) are the same as in 2.0.1; see
[RELEASE_NOTES_v2.0.1.md](RELEASE_NOTES_v2.0.1.md) for what 2.0.1 changed.

## What changed

- The history of `main` was rewritten on 2026-11-27 to remove one document
  that was not meant for publication. If you cloned the repository before
  that date, clone it again or run
  `git fetch origin && git reset --hard origin/main`.
- Version strings and artifact names are 2.0.2.

## Install and verify

- Claude Code: `qector-claude-plugin-2.0.2.zip`; Claude Desktop:
  `qector-claude-desktop-2.0.2.mcpb` (or the bundled Linux x86-64 build).
- Verify the release: `sha256sum -c SHA256SUMS`, then
  `python scripts/sign_release.py --verify . --pubkey kYwkMApz4zMgQmJsOya1UZuByvnuikzlxQkQiA8NOJg=`
  (full key and fingerprint `6726953d...99dc` in `release-manifest.json`).
