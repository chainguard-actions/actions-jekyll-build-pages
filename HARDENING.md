<!-- markdownlint-disable -->

# Hardening Report: actions--jekyll-build-pages/v1.0.11

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **actions--jekyll-build-pages/v1.0.11** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action runs.image uses a mutable tag instead of a SHA digest: `image: 'docker://ghcr.io/actions/jekyll-build-pages:v1.0.11'`. Pin to ghcr.io/actions/jekyll-build-pages@sha256:<digest> # v1.0.11.

Locations:

- `action.yml:31`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 30f08a8..52ef245 100644
--- a/action.yml
+++ b/action.yml
@@ -28,4 +28,4 @@ inputs:
     default: ${{ github.token }}
 runs:
   using: 'docker'
-  image: 'docker://ghcr.io/actions/jekyll-build-pages:v1.0.11'
+  image: 'docker://ghcr.io/actions/jekyll-build-pages:v1.0.11@sha256:95257bba091ab696903356491d35da5e27a335895dc234fff0cb4e6383277f47'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://ghcr.io/actions/jekyll-build-pages:v1.0.11@sha256:95257bba091ab696903356491d35da5e27a335895dc234fff0cb4e6383277f47 (digest from registry lookup; matches the previous harden). Kept the docker:// scheme and the inline tag.

