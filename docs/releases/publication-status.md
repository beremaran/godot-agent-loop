# Publication status

> Verified 2026-12-15 against the live GitHub API, the npm registry, and the
> MCP Registry. Every row below was checked at that moment; re-verify before
> relying on it.

This file used to be a "1.0 publication playbook" describing an unexecuted plan
to take version 1.0.0 public across nine target surfaces — repository, tag, npm,
MCP Registry, four agent-client marketplaces, and AssetLib. That plan is obsolete:
1.0.0 can never be published to npm again, and the live version is now 3.0.3. The
waves and their evidence have been removed rather than annotated, because most of
their cited commits no longer exist in this repository — see the note at the
bottom.

## What is public

| Surface | State |
| --- | --- |
| GitHub repository `beremaran/godot-agent-loop` | **public** |
| npm `@beremaran/godot-agent-loop` | **live**; `latest` → 3.0.3, with 3.0.2 still resolvable |
| Provenance attestation on 3.0.3 | present, SLSA v1, verifiable via `npm audit signatures` |
| Trusted publishing | configured and validated for `publish-npm.yml`, environment `npm` |
| Release tag signing | SSH Ed25519; all 14 annotated tags verify against `beremaran@beremaran.com` (`v0.1.0` is lightweight and predates signing) |
| Dependabot alerts | 0 open |
| `main` protection | ruleset 29552529 blocks force pushes and branch deletion for everyone, including the owner (`current_user_can_bypass: never`); no review or status-check requirements, so direct pushes are unaffected |

## What is not public

| Surface | State |
| --- | --- |
| MCP Registry `io.github.beremaran/godot-agent-loop` | **no records** (search returns an empty list, direct lookup 404s); submission prepared, see below |
| Godot AssetLib asset `23661` | the page resolves, but its moderation status could not be verified from the command line — the response is behind a bot challenge |

All 15 tags now have GitHub Releases. The five that were missing — `v0.1.0` and
`v3.0.0` through `v3.0.3` — were created on 2026-12-15, and the `Latest` marker
moved from `v2.0.0` to `v3.0.3` so GitHub agrees with npm's `latest`. Those five
carry notes only: no tarball, AssetLib zip, launch video, manifest, or
`SHA256SUMS`. The older releases ship those assets, produced by
`npm run release:candidate <40-character-commit>`, which refuses to run unless
the tree is clean and `HEAD` matches the commit you pass.

## MCP Registry — prepared, not submitted

Everything that does not need a human is done and verified:

- `server.json` passes the registry's own validator (`mcp-publisher validate`,
  v1.8.31) against the live endpoint, and separately conforms to the
  2025-12-11 JSON schema. Its description is 67 characters, inside the 100 that
  the registry allows.
- The ownership marker exists where the registry looks for it: `package.json`
  carries `"mcpName": "io.github.beremaran/godot-agent-loop"`, propagated from
  `product.json`'s `mcp.registryName` by `scripts/sync-product-metadata.js`. It
  is present in the **published** 3.0.3 tarball, which is what the registry
  actually checks — so no further npm release is needed before publishing.

Two steps remain, both interactive because the namespace `io.github.beremaran/*`
is granted by GitHub authentication as that user:

```bash
mcp-publisher login github   # device flow; prints a code and opens a browser
mcp-publisher publish        # publishes the 3.0.3 metadata
```

Then confirm it took:

```bash
curl "https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.beremaran/godot-agent-loop"
```

The registry is in preview; breaking changes and data resets are possible before
general availability, so a record published today may need republishing later.

## The npm version constraint — permanent, plan around it

Versions **1.0.0, 1.0.1, 1.1.0 through 1.1.6, 3.0.0, and 3.0.1** were published
between July and October 2026 — their publish timestamps are still visible in the
registry's `time` field — and were then unpublished together in late October
2026. npm treats a version that was ever published as spent:

> Once `package@version` has been used, you can never use it again. You must
> publish a new version even if you unpublished the old one.

There is no workaround and no support ticket that reverses it. The signature of
the burn is still visible today: those eleven versions appear in `time` but not
in `versions`, and each one 404s when fetched directly. Those numbers are gone
for the lifetime of this package name. **Nothing at or below 3.0.1 can be
installed**; 3.0.2 was republished on 2026-12-15 after the burn and is the
current floor, superseded by 3.0.3. Any document, script, or announcement that
pins one of the eleven is pointing at something unreachable.

Two further consequences worth recording:

- The registry still remembers the unpublished versions — name, maintainer, and
  full version history — while serving none of them. That is why republishing
  under the same name works and why those numbers stay burned. npm dropped the
  `time.unpublished` field once new versions were published again, so the exact
  instant is no longer retrievable from the registry itself.
- `0.0.0-stage` also appears on the registry. It is **not** a release anyone
  made. npm's staged publishing creates that placeholder automatically when you
  stage a package that does not yet exist, marked `"stub": true`. It carries no
  dist-tag, so nothing resolves to it accidentally.

## How a release publishes now

Publication goes through the `Publish npm release` workflow, which is
`workflow_dispatch`-only and requires an exact confirmation string. It verifies
the signed tag, rebuilds from that exact commit, and publishes with
`--provenance`.

```bash
# 1. bump versions, write docs/releases/X.Y.Z.md, then tag
git tag -s -m "Godot Agent Loop X.Y.Z" vX.Y.Z
git push github vX.Y.Z && git push origin vX.Y.Z

# 2. publish; the confirmation must be the package name plus the bare version
gh workflow run publish-npm.yml -R beremaran/godot-agent-loop \
  -f tag=vX.Y.Z \
  -f confirmation='publish-@beremaran/godot-agent-loop@X.Y.Z'
```

A newly created trusted publisher configuration must complete its first
successful publish within 2 days; that publish validates it and binds it to the
repository's immutable identity, after which it is exempt from expiry. 3.0.3
published through this configuration, so it is validated — the window is closed
and does not need to be raced again. Note also that `check:built` runs lint and
the unit suite only; the E2E suite does not gate publication.

## Before trusting this file again

The version of this document that preceded it cited three GitHub Actions runs
and four commit SHAs as evidence for completed publication waves:

```text
75f8241d7975f3142eebd80a1d5d694e2069caec   047bf711d4eb55009d217895fa82a2
6c28c5b994722f0d77887c5cac9b12             dc576948024cbef039b01e9aca71464a550fd268
```

**None of those commits is reachable from `main`.** The repository history was
rewritten on 2026-12-15 to replace a work-email identity, which re-parented
every commit after the fork point. The runs still resolve in GitHub's UI, but
the commits they describe are gone from this history. Treat any claim that rests
on them as unevidenced.

This is the reason the waves were deleted instead of corrected: the underlying
work could not be re-verified against a history that no longer contains it.
