---
name: gh-stack
description: >-
  Manage local stacked branches and pull requests using git and gh stack.
  Activate whenever creating, inspecting, rebasing, or updating a stack of
  branches or PRs.
---

# Stacked PR Workflow (`gh stack`)

Follow these rules whenever working with stacked branches or `gh stack`:

1. **Avoid interactive TUI hangs:** Never run `gh stack view` or interactive `git rebase -i` without `GIT_SEQUENCE_EDITOR=true`; they block non-TTY shells. Inspect stack topology with:
   - `git log --oneline --graph --decorate main..HEAD`
   - `gh pr list --author "@me"` (when checking open remote PR mappings)
2. **Stay local by default:** Never run `git push`, `gh stack push`, `gh stack submit`, or `gh stack sync` unless the user explicitly asks to push or sync remote PRs.
3. **Preserve branch names in place:** When updating or rebuilding a stack that already has local or open PR branches, reuse the **exact existing branch names** in place rather than inventing renamed branches (unless the user explicitly asks for a separate parallel stack).
4. **Review commits vs. history rewrites:** During review iterations on an existing branch, add new commits on top and rebase upper stack branches cleanly rather than amending or squashing commits, unless the user explicitly asks to amend/squash or rebuild cleanly from `main`.
