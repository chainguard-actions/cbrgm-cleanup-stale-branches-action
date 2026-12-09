<!-- markdownlint-disable -->

# Hardening Report: cbrgm--cleanup-stale-branches-action/v1.2.15

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cbrgm--cleanup-stale-branches-action/v1.2.15** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action runs.image uses a mutable tag instead of a SHA digest: `image: 'docker://ghcr.io/cbrgm/cleanup-stale-branches-action:v1'`. Pin to an immutable digest (e.g. ghcr.io/cbrgm/cleanup-stale-branches-action@sha256:<digest> # v1).

Locations:

- `action.yml:43`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index dd590f0..be344bf 100644
--- a/action.yml
+++ b/action.yml
@@ -40,7 +40,7 @@ inputs:
 
 runs:
   using: 'docker'
-  image: 'docker://ghcr.io/cbrgm/cleanup-stale-branches-action:v1'
+  image: 'docker://ghcr.io/cbrgm/cleanup-stale-branches-action:v1@sha256:fbb4c85e7e83af78681f87b807a696df7d28eaaffed7bffbb7fdb5aba016a8df'
   args:
     - --github-token
     - ${{ inputs.token }}

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://ghcr.io/cbrgm/cleanup-stale-branches-action:v1.2.15@sha256:fbb4c85e7e83af78681f87b807a696df7d28eaaffed7bffbb7fdb5aba016a8df. The floating v1 tag has since moved (now sha256:dcc45a27...); the v1.2.15 tag resolves to the same digest the previous harden used, matching upstream_version. docker:// scheme kept; args left unchanged.

