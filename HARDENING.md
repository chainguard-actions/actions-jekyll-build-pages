<!-- markdownlint-disable -->

# Hardening Report: actions--jekyll-build-pages/v1.0.12

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **actions--jekyll-build-pages/v1.0.12** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action runs.image references a mutable tag instead of a SHA digest: `image: 'docker://ghcr.io/actions/jekyll-build-pages:v1.0.12'`. Pin it to an @sha256:<digest> reference.

Locations:

- `action.yml:31`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 05cf38a..8e30840 100644
--- a/action.yml
+++ b/action.yml
@@ -28,4 +28,4 @@ inputs:
     default: ${{ github.token }}
 runs:
   using: 'docker'
-  image: 'docker://ghcr.io/actions/jekyll-build-pages:v1.0.12'
+  image: 'docker://ghcr.io/actions/jekyll-build-pages:v1.0.12@sha256:6d640f98eee14dd0998b7387470f0dfb4bc064a53f605ba2427786bc8462631e'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image in action.yml to docker://ghcr.io/actions/jekyll-build-pages:v1.0.12@sha256:6d640f98eee14dd0998b7387470f0dfb4bc064a53f605ba2427786bc8462631e. I got the digest from the registry with lookup_container_digest, and it is the same one the previous harden used. The docker:// scheme and the v1.0.12 tag are kept in the reference. I haven't run the action.

