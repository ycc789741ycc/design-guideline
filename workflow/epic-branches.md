# Epic Branches

> **Applies to:** all repositories

Some work is planned in several stages or phases, each made of features orthogonal enough to be
built, reviewed, and tested on different branches, but not meant to reach mainline piecemeal. That
work gets one **epic branch** for the whole plan, with each orthogonal piece on its own sub-branch
beneath it. A single branch for the whole plan would grow into one unreviewable change; merging
each piece to mainline as it lands would ship half a plan. The epic keeps each review small while
mainline only ever sees the finished whole.

## Rules

### When to use one
- **MUST** give work an epic branch when the plan has multiple stages or phases, the features inside
  them are orthogonal enough to develop on separate branches (in parallel or in sequence), and the
  pieces shouldn't reach mainline one at a time, because partially landed they'd leave mainline
  inconsistent or expose an unfinished capability.
- **MUST NOT** give an epic to a change that fits one ticket and one branch.
- **MUST NOT** use an epic when each piece is independently shippable: branch each one off mainline
  as usual.

### Flow
1. **Cut the epic from mainline.** **MUST** fetch, then create the epic branch on `origin` straight
   from the fetched mainline ref. Nothing is modified, so no worktree is needed.
2. **Cut each sub-branch from the epic.** **MUST** use one sub-branch per orthogonal feature or
   phase, named by the normal convention with its own child ticket, cut as a worktree from the
   fetched epic ref. All the rules in [worktrees.md](worktrees.md) apply unchanged, including
   removing the worktree as soon as the sub-branch's work is pushed.
3. **Merge each sub-branch back into the epic** locally; no PR is needed. **MUST** wait until the
   sub-branch passes both test tiers and the gates, then pull the epic, merge the sub-branch into
   it with `--no-ff`, and push the epic. Review happens once, on the epic's PR into mainline, which
   keeps the phases moving quickly. A later phase that depends on an earlier one **MUST** be cut
   from the epic after the earlier phase has merged into it.
4. **Merge the epic into mainline** once every sub-branch has landed, as a single PR from the epic
   branch. It **MUST** pass both test tiers like any other PR. **MUST** delete the epic branch after
   the merge.

### Epic branch rules
- **MUST NOT** commit directly on an epic branch. Every change arrives as a merge of a sub-branch;
  the only other commits are merges from mainline.
- **MUST** keep the epic current: merge mainline into it regularly, and always before opening the
  final PR, so conflicts surface early and in small pieces.
- **MUST NOT** rebase or force-push an epic branch, because other sub-branches are built on top of it.
- Sub-branches **MUST** follow [branching.md](branching.md) "Before modifying a branch" against the
  epic: fetch and pull the epic before modifying, and pull its latest changes into the sub-branch
  when another sub-branch has landed and you need them.
- **MUST** fix a defect in epic work found before the epic merges on a `bugfix` sub-branch off the
  epic, not on mainline, because the code it fixes doesn't exist on mainline yet.
- Hotfixes are unaffected: they still branch from the release and merge back into mainline, and
  reach open epics on their next merge from mainline (see [hotfixes.md](hotfixes.md)).

## Examples
✅ Shape of an epic:
```
develop (mainline)
└── epic/PROJ-1200/billing-rewrite
    ├── feature/PROJ-1201/invoice-model
    ├── feature/PROJ-1202/invoice-api
    └── test/PROJ-1203/invoice-e2e
```

✅ Step 1, cut the epic from mainline:
```
git fetch origin
git push origin origin/develop:refs/heads/epic/PROJ-1200/billing-rewrite
```

✅ Step 2, cut a sub-branch from the epic:
```
git fetch origin
git worktree add ../<repo>-PROJ-1201 -b feature/PROJ-1201/invoice-model origin/epic/PROJ-1200/billing-rewrite
```

✅ Step 3, merge a sub-branch back into the epic:
```
git fetch origin
git worktree add ../<repo>-PROJ-1200 epic/PROJ-1200/billing-rewrite
cd ../<repo>-PROJ-1200
git pull --ff-only origin epic/PROJ-1200/billing-rewrite
git merge --no-ff origin/feature/PROJ-1201/invoice-model
git push origin epic/PROJ-1200/billing-rewrite
```

## How it's checked
- Both test tiers and the gates on each sub-branch before it merges into the epic, and on the
  epic's PR into mainline (see [../testing/strategy.md](../testing/strategy.md)).
- Review, once, on the epic's PR into mainline.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [branching.md](branching.md)
- [worktrees.md](worktrees.md)
- [hotfixes.md](hotfixes.md)
