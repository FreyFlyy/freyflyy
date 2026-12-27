# What I learned (by episodes)

**Git switch modifies the working directory**

- **Lesson type**: Hard-way
- **When**: 26/12/26
- **What happened**: Switched branches while having uncommitted/staged changes, causing unexpected file modifications and confusion in the local directory.
- **Proof**: https://github.com/FreyFlyy/Redoubt/pull/15
- **Lesson**: Do not work across two branches in the same directory without committing or stashing first. Staged changes (git add) stay in the index and can carry over or block a git switch. Always commit (or git stash / use git worktree) before switching branches.

**Good software is modularized**

- **Lesson type**: Reflection from experience
- **When**: 27/12/26
- **What happened**: After having 3 PRs open at the same time on my own software (already modularized, a codebase I know well), I realized it is nearly impossible to contribute and review PRs on monolithic, untested code, as every step forward requires painful manual merges.
- **Lesson**: Always decouple and encapsulate modules with clear boundaries, and write automated tests for every edge case to ensure changes don't silently break the rest of the software.

# Mantras

- *We're in a rush to release* -> **you'll also be in a rush to fix**
  - Cutting corners on quality doesn't save time; it just sets a timer for a midnight hotfix or an emergency rollback (which costs three times as much).
- *Senior tech lead has submitted it, it must be good* -> **With that title comes no excuse for bad PRs**
  - Being a Senior or Tech Lead means protecting system stability and leading by example. If the lead pushes a 3,000-line untested PR, they legitimize everyone else doing the same.
- *Too many lines changed, LGTM and good night* -> **PRs are free to split**
  - Code review is not an act of heroism or endurance. If a PR doesn't fit in a single mental screen, the rule is simple: don't read it, reject it before even starting.
