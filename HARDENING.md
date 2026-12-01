<!-- markdownlint-disable -->

# Hardening Report: cbrgm--cleanup-stale-branches-action/v1.2.16

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cbrgm--cleanup-stale-branches-action/v1.2.16** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action pulls its image by a mutable tag instead of a SHA digest: `image: 'docker://ghcr.io/cbrgm/cleanup-stale-branches-action:v1'`. Whoever controls the registry can re-point `v1` to a different image. Pin it by digest instead, e.g. `docker://ghcr.io/cbrgm/cleanup-stale-branches-action@sha256:<digest> # v1`.

Locations:

- `action.yml:43`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/cbrgm/cleanup-stale-branches-action:v1@sha256:dcc45a27efaf2e5f2e83687aa87c3a7f218c437417496ed056cee9e05c176bcc (same digest as the v1.2.16 tag). Kept the docker:// scheme and the inline tag; args unchanged.

