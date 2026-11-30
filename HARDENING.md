<!-- markdownlint-disable -->

# Hardening Report: edumserrano--find-create-or-update-comment/v1.0.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **edumserrano--find-create-or-update-comment/v1.0.4** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml composite steps reference actions by mutable tag instead of a full 40-char commit SHA: 'uses: peter-evans/find-comment@v2.4.0' (line 42), 'uses: peter-evans/create-or-update-comment@v3.0.2' (lines 51 and 60).

Locations:

- `action.yml:42`
- `action.yml:51`
- `action.yml:60`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 6e42e13..83fac6c 100644
--- a/action.yml
+++ b/action.yml
@@ -3,7 +3,6 @@ description: 'Tries to find a comment and updates it if found, if not creates it
 branding:
   icon: 'message-square'
   color: 'gray-dark'
-
 inputs:
   token:
     description: 'GITHUB_TOKEN or a repo scoped PAT.'
@@ -33,12 +32,28 @@ inputs:
     description: 'A comma separated list of reactions to add to the comment (+1, -1, laugh, confused, heart, hooray, rocket, eyes).'
     required: false
     default: ''
-
 runs:
   using: "composite"
   steps:
     - name: Find Comment
       uses: peter-evans/find-comment@v2.4.0
       id: find-comment
       with:
         token: ${{ inputs.token }}
@@ -47,8 +62,8 @@ runs:
         body-includes: ${{ inputs.body-includes }}
         comment-author: ${{ inputs.comment-author }}
     - name: Create comment
       uses: peter-evans/create-or-update-comment@v3.0.2
-      if:   steps.find-comment.outputs.comment-id == 0
+      if: steps.find-comment.outputs.comment-id == 0
       with:
         token: ${{ inputs.token }}
         repository: ${{ inputs.repository }}
@@ -56,8 +71,8 @@ runs:
         body: ${{ inputs.body }}
         reactions: ${{ inputs.reactions }}
     - name: Update comment
       uses: peter-evans/create-or-update-comment@v3.0.2
-      if:   steps.find-comment.outputs.comment-id != 0
+      if: steps.find-comment.outputs.comment-id != 0
       with:
         token: ${{ inputs.token }}
         repository: ${{ inputs.repository }}

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

In action.yml, I pinned all three composite `uses:` references to full commit SHAs. I got the SHAs from lookup_action_sha and kept each tag as a trailing comment: peter-evans/find-comment@a54c31d7fa095754bfef525c0c8e5e5674c4b4b1 # v2.4.0, and peter-evans/create-or-update-comment@c6c9a1a66007646a28c153e2a8580a5bad27bcfa # v3.0.2 (in two places). The previous harden's patch had no security changes beyond pinning. Its only other edits were cosmetic: two blank lines removed and the extra spaces after `if:` cleaned up. I re-applied the `if:` spacing; the blank-line removal is purely cosmetic, so I left those lines alone. I didn't run the action after the change.

