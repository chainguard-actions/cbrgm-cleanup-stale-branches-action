<!-- markdownlint-disable -->

# Hardening Report: cbrgm--cleanup-stale-branches-action/v1.2.16

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cbrgm--cleanup-stale-branches-action/v1.2.16** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag instead of a SHA digest: `image: 'docker://ghcr.io/cbrgm/cleanup-stale-branches-action:v1'`. Whoever controls the tag can move it to a different image. Pin it to a digest instead, e.g. `docker://ghcr.io/cbrgm/cleanup-stale-branches-action@sha256:<digest> # v1`.

Locations:

- `action.yml:44`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index dd590f0..d5dea05 100644
--- a/action.yml
+++ b/action.yml
@@ -40,7 +40,7 @@ inputs:
 
 runs:
   using: 'docker'
-  image: 'docker://ghcr.io/cbrgm/cleanup-stale-branches-action:v1'
+  image: 'docker://ghcr.io/cbrgm/cleanup-stale-branches-action:v1@sha256:dcc45a27efaf2e5f2e83687aa87c3a7f218c437417496ed056cee9e05c176bcc'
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

Pinned runs.image in action.yml to its digest. The reference is now docker://ghcr.io/cbrgm/cleanup-stale-branches-action:v1@sha256:dcc45a27efaf2e5f2e83687aa87c3a7f218c437417496ed056cee9e05c176bcc. I resolved the digest with a lookup, and it matches the previous harden. The docker:// scheme and the v1 tag stay in place. I left the args alone because this is a Docker action and the runner passes them without a shell.

