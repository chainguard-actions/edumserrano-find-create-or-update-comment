<!-- markdownlint-disable -->

# Hardening Report: edumserrano--find-create-or-update-comment/v3.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **edumserrano--find-create-or-update-comment/v3.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml references composite step actions by mutable tag rather than a full 40-char commit SHA: 'uses: peter-evans/find-comment@v3.0.0', 'uses: peter-evans/create-or-update-comment@v4.0.0' (Create comment), 'uses: peter-evans/create-or-update-comment@v4.0.0' (Update comment).

Locations:

- `action.yml:66`
- `action.yml:78`
- `action.yml:89`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 8e77569..892a43a 100644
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
@@ -56,12 +55,28 @@ inputs:
     description: 'The mode when updating comment reactions, replace or append.'
     required: false
     default: 'append'
-
 runs:
   using: "composite"
   steps:
     - name: Find Comment
       uses: peter-evans/find-comment@v3.0.0
       id: find-comment
       with:
         token: ${{ inputs.token }}
@@ -73,8 +88,8 @@ runs:
         direction: ${{ inputs.direction }}
         nth: ${{ inputs.nth }}
     - name: Create comment
       uses: peter-evans/create-or-update-comment@v4.0.0
-      if:   steps.find-comment.outputs.comment-id == 0
+      if: steps.find-comment.outputs.comment-id == 0
       with:
         token: ${{ inputs.token }}
         repository: ${{ inputs.repository }}
@@ -84,8 +99,8 @@ runs:
         reactions: ${{ inputs.reactions }}
         reactions-edit-mode: ${{ inputs.reactions-edit-mode }}
     - name: Update comment
       uses: peter-evans/create-or-update-comment@v4.0.0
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

I pinned all three composite step actions to full commit SHAs and kept the tag as a comment: peter-evans/find-comment v3.0.0 is now d5fe37641ad8451bdd80312415672ba26c86575e, and both peter-evans/create-or-update-comment v4.0.0 steps are now 71345be0265236311c031f5c7866368bd1eff043. The earlier patch also only changed how some if: conditions were spaced, which doesn't affect security; I matched that formatting. No script-injection or permissions issues apply here, because the action has no run: steps.

