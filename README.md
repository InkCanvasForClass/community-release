# community-release

This repository is the update-distribution repository for InkCanvasForClass CE
versions after the migration bridge releases.

## Repository responsibilities

- Source code remains in `InkCanvasForClass/community`.
- `1.8.1.8` (net6) and `1.8.1.9` (net10) remain the final migration bridge
  releases in `community`.
- Policy-controlled releases from `1.8.1.10` onward, including stable, beta,
  preview, setup files, ZIP packages, and unified update manifests, are
  distributed here.
- The former `community-update` repository is frozen. It must not receive new
  release versions because already-published migration clients know that name.

## Update policy branch

The orphan/update branch named `update-policy` stores small routing documents:

```text
stable/net6.json
stable/net10.json
beta/net6.json
beta/net10.json
preview/net6.json
preview/net10.json
```

These documents define the exact next update step, severity, rollout, revoked
versions, and verified manifest hashes. Update assets must never be published
to a new version unless the matching package manifest is available and its
SHA-256 is recorded here first.

## Release rules

1. Use normal semantic version tags in this repository.
2. Publish immutable GitHub Releases; do not rewrite published tags or assets.
3. Publish releases only after the source commit is recorded in release notes.
4. Verify GitHub assets and CNB mirror assets before advancing policy pointers.
5. Legacy `AutomaticUpdateVersionControl.txt` pointers are not maintained here.