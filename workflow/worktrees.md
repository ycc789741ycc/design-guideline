# Worktrees

> **Applies to:** all repositories

A new branch is cut as a git worktree, not by switching branches in a shared clone. A clone has one
working tree, and `git switch` moves it for everyone and everything pointed at that directory; when
more than one worker (two people, or several coding agents running concurrently) is active in the
same checkout, that single tree is shared mutable state. A worktree gives each task its own
directory with its own checked-out branch, sharing one object store and one set of refs.

## Rules

### Cutting the branch
- **MUST** create a new branch cut from the current one as a **git worktree**, rather than switching
  branches in the shared clone, because a switch:
  - pulls the files out from under another worker mid-edit, mid-build, or mid-test-run, and the
    failure looks like a code bug rather than a checkout race;
  - gets uncommitted work from one task committed onto the other's branch, or stashed and lost;
  - rebuilds build output, caches, and test databases in the tree against whichever branch won the
    race.
- **MUST** use one worktree per branch or task. Git refuses to check the same branch out in two
  worktrees: lean on that, and **MUST NOT** work around it with `--force`.
- **MUST** create it from the freshly fetched remote ref, the same as any other branch, and name the
  branch by the normal convention (see [branching.md](branching.md) "Where a branch comes from" and
  "Branch naming").
- **MUST** put worktrees in a sibling directory outside the repository (`../<repo>-<ticket>`), not
  nested inside the working tree, so builds, test discovery, linters, or an accidental `git add`
  can't pick them up. If a nested location is unavoidable, **MUST** git-ignore it.
- **MUST** re-create git-ignored local setup in the new worktree per the repo's normal setup steps:
  `.env`, installed dependencies, virtualenvs, and local data do **not** come along. Copy `.env`
  from your existing checkout or regenerate it from `.env.example`; it stays local and git-ignored
  in the new worktree too, exactly as in the old one.
- **MAY** switch in place only in a checkout you are certain is yours alone at that moment. Whenever
  concurrent work is possible (and it always is when an agent is running in the repo), **MUST** cut
  a worktree instead.

### Removing the worktree when the work is done
- **MUST** remove the worktree as soon as you finish modifying its branch (the work is committed
  and pushed), every time, not when the branch is later merged and without waiting for review:
  `git worktree remove <path>`, then `git worktree prune`. Worktrees left around until merge pile
  up: each holds its own copy of `.env` and installed dependencies, goes stale against `origin`,
  and keeps its branch checked out so nobody else can check it out elsewhere.
- "Done" means the modifications are committed and pushed to `origin` (or the branch is
  abandoned). **MUST** check with `git status`, and that the branch has no commits ahead of its
  upstream, before removing.
- **MUST NOT** pass `--force` to get past a refusal. `git worktree remove` refuses when there are
  uncommitted or untracked changes: commit and push them, or deliberately discard them, then remove.
- **MUST** remove the worktree, not the branch. The branch stays on `origin` (and locally) for
  review and merge; deleting the branch is a separate step after merge.
- If more changes are needed later (review feedback, a failing CI run), **MUST** fetch, cut a fresh
  worktree from the pushed branch, pull, re-create its git-ignored setup, and remove it again when
  that round of changes is pushed.
- An agent that created a worktree **MUST** remove it before it reports the task finished; leaving
  one behind is an unfinished task.

## Examples
✅ Cut a branch as a worktree:
```
git fetch origin
git worktree add ../<repo>-PROJ-1234 -b feature/PROJ-1234/user-export origin/develop
```

✅ Remove it once the work is pushed:
```
git -C ../<repo>-PROJ-1234 status        # nothing uncommitted
git -C ../<repo>-PROJ-1234 push          # nothing unpushed
git worktree remove ../<repo>-PROJ-1234
git worktree prune
```

✅ Cut a fresh worktree from the pushed branch for a later round of changes:
```
git worktree add ../<repo>-PROJ-1234 feature/PROJ-1234/user-export
```

## How it's checked
- Git refuses to check the same branch out in two worktrees, and `git worktree remove` refuses
  while there are uncommitted or untracked changes.
- Review.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [branching.md](branching.md)
- [epic-branches.md](epic-branches.md)
