---
title: Git hooks
status: active
owner: Federation Steward
---

# Git hooks

Per-clone git hook, kept here. `.git/hooks/` isn't tracked by git, so the hook lives here and `scripts/install-hooks.sh` copies it into `.git/hooks/` of each clone.

## What's here

| File | Role |
|---|---|
| `pre-commit` | Checks any staged `assets-manifest.yml` / `image-library.yml` with `scripts/check_asset_manifests.rb`. |

There is no author-identity hook: this repo has many contributors, so it keeps no list of allowed authors.

## Installing

After a fresh clone (or `git worktree add`):

```bash
./scripts/install-hooks.sh
```

Idempotent — re-run any time the hook changes.

The check blocks the commit on any finding. Set `ASSET_MANIFEST_STRICT=0` to get warnings only.
