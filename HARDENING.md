<!-- markdownlint-disable -->

# Hardening Report: cbrgm--cleanup-stale-branches-action/v1.2.14

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cbrgm--cleanup-stale-branches-action/v1.2.14** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action image points to a mutable tag instead of a SHA digest: `image: 'docker://ghcr.io/cbrgm/cleanup-stale-branches-action:v1'`. Pin it to an @sha256:<digest> reference.

Locations:

- `action.yml:43`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index dd590f0..84f9d53 100644
--- a/action.yml
+++ b/action.yml
@@ -40,7 +40,7 @@ inputs:
 
 runs:
   using: 'docker'
-  image: 'docker://ghcr.io/cbrgm/cleanup-stale-branches-action:v1'
+  image: 'docker://ghcr.io/cbrgm/cleanup-stale-branches-action:v1@sha256:e0c9d2760d7ef3fa37768116552326a8797fac0e939aed1223d16e9882575a56'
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

Pinned runs.image to docker://ghcr.io/cbrgm/cleanup-stale-branches-action:v1@sha256:e0c9d276... and kept the docker:// scheme and the v1 tag. The floating v1 tag has since moved to sha256:dcc45a27..., so I used the digest that the v1.2.14 tag resolves to. That is the image this release shipped, and it matches the previous harden's patch. The Docker args are unchanged, since they are passed as an argv array and can't be injected.

