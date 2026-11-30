<!-- markdownlint-disable -->

# Hardening Report: edumserrano--find-create-or-update-comment/v2.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **edumserrano--find-create-or-update-comment/v2.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml has composite steps whose uses: refs are version tags, not full 40-character commit SHAs: 'uses: peter-evans/find-comment@v2.4.0', 'uses: peter-evans/create-or-update-comment@v3.1.0' (Create comment step) and 'uses: peter-evans/create-or-update-comment@v3.1.0' (Update comment step). Pin each one to a commit SHA.

Locations:

- `action.yml:64`
- `action.yml:76`
- `action.yml:87`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index a2dd494..d540c20 100644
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
       uses: peter-evans/find-comment@v2.4.0
       id: find-comment
       with:
         token: ${{ inputs.token }}
@@ -73,8 +88,8 @@ runs:
         direction: ${{ inputs.direction }}
         nth: ${{ inputs.nth }}
     - name: Create comment
       uses: peter-evans/create-or-update-comment@v3.1.0
-      if:   steps.find-comment.outputs.comment-id == 0
+      if: steps.find-comment.outputs.comment-id == 0
       with:
         token: ${{ inputs.token }}
         repository: ${{ inputs.repository }}
@@ -84,8 +99,8 @@ runs:
         reactions: ${{ inputs.reactions }}
         reactions-edit-mode: ${{ inputs.reactions-edit-mode }}
     - name: Update comment
       uses: peter-evans/create-or-update-comment@v3.1.0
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

In action.yml, I pinned all three `uses:` refs to their full commit SHAs, looked up with lookup_action_sha. Each line keeps the original tag in a comment: peter-evans/find-comment@a54c31d7fa095754bfef525c0c8e5e5674c4b4b1 # v2.4.0, and peter-evans/create-or-update-comment@23ff15729ef2fc348714a3bb66d2f655ca9066f2 # v3.1.0 in both the Create and Update steps. The previous patch was partly cut off; what it showed was only formatting, so I re-applied the part I could see: the extra spaces after `if:` are now single spaces. I left the blank lines in place because removing them changes nothing. I couldn't see whether the cut-off part had other security changes, but the pinning above is what this analysis reported. Nothing was run to test the change.

