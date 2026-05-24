# fullstack-dev

> Senior Fullstack Engineer persona + workflow for Claude Code.

This plugin teaches Claude to take a task end-to-end like a **Senior Fullstack Engineer** — from understanding the ask, through implementation in a git worktree, through automated and functional verification, through code review, through a committed PR, and all the way through babysitting the PR until it merges and `main` is fast-forwarded.

It does *not* stop at "the code compiles." It stops at "the user can use it, the change is reviewed, the PR is merged, and the brain has captured what was learned."

## Invoke

```
/fullstack-dev <task>
```

Examples:

```
/fullstack-dev implement the dark-mode PRD at docs/superpowers/specs/2026-05-24-dark-mode.md
/fullstack-dev fix the login redirect bug — users land on /admin after sign-in instead of /home
/fullstack-dev add a /api/health endpoint that returns DB + Redis status
```

Also triggers when you ask Claude to "act as a fullstack senior engineer" or "take this ticket end-to-end."

## What it does

For every task:

1. **Orient** from `.claude/fullstack-dev/` brain.
2. **Onboard** the repo if first run (writes `onboarding.md`).
3. **Understand** the task — restates it, spots ambiguity, decides if it's trivial or non-trivial.
4. **Design** — for non-trivial work, chains `superpowers:brainstorming → writing-plans`. For trivial work, states the plan inline.
5. **Isolate** in a git worktree (always — even for one-line changes).
6. **Implement** — picks the right sub-skill:
   - Has plan → `subagent-driven-development` (or `executing-plans` for gated phases)
   - Bug, no plan → `systematic-debugging`
   - New logic, no plan → TDD
   - Trivial → just do it carefully
7. **Verify (automated)** — quotes real test/build/typecheck/lint output, not vibes.
8. **Verify (functional)** — invokes the `/verify` skill to actually run the app and observe the change.
9. **Review** — invokes `superpowers:requesting-code-review` on the diff.
10. **Capture learnings** into `.claude/fullstack-dev/`.
11. **Finish the branch** — `superpowers:finishing-a-development-branch`.
12. **Ship** — commits (titles prefixed with `[fullstack-dev]`), pushes, opens a PR.
13. **Babysit the PR** — `/compact`, switch to haiku, `/loop 10m` to watch CI + approval + new comments.
14. **Address PR feedback** — switch back to sonnet, fix, push, loop back.
15. **Finalize** when CI is green and approved — squash-merge, fast-forward local main with `--ff-only`, clean up the worktree, mark `tasks.md` as shipped.

## What it does NOT do

- It doesn't write product specs. That's `/business-analyst`.
- It doesn't independently test features. That's `/product-tester`. (It does functionally verify its own changes — that's not the same as a QA pass.)
- It doesn't deploy. That's `/devops`.
- It doesn't skip the worktree. Even for a typo fix.
- It doesn't claim done at "PR opened." The task is done at "merged + main fast-forwarded + brain updated."

## The brain folder

```
.claude/fullstack-dev/
├── onboarding.md     ← project map: stack, run/test commands, CI surface, deploy surface
├── tasks.md          ← every task: date, slug, status, branch, PR URL, spec/plan paths, verification report
├── learnings.md      ← dated entries — non-obvious facts about the code
├── gotchas.md        ← pitfalls, "don't do X," environment quirks
├── decisions.md      ← design calls made, with the why
├── glossary.md       ← domain terms, internal product names, acronyms
└── verifications/    ← per-task evidence: screenshots, test output, response bodies, report.md
```

`tasks.md` is the registry that links every shipped piece of work back to its design, plan, and verification evidence. When git blame isn't enough six months later, `tasks.md` is.

## Commit convention

Every commit produced by this skill starts with the `[fullstack-dev]` prefix in the title:

```
[fullstack-dev] feat(auth): add JWT refresh endpoint
[fullstack-dev] fix(api): return 404 instead of 500 when user not found
[fullstack-dev] chore(deps): bump fastapi 0.104 → 0.110
```

This makes work done under the skill easy to grep, audit, and separate from human or other-skill commits.

## Hand-off rules

- **From `/business-analyst`**: takes the PRD + prototype as the spec. If the PRD is unclear, pushes back to the BA before implementing.
- **To `/product-tester`**: hands over branch + PR + functional verification report + test-plan stub. Without the verification report, the tester treats the change as untested.
- **From `/product-tester` (bugs)**: takes the bug report with reproduction steps, reproduces locally, writes a regression test, fixes, ships.
- **To `/devops`**: hands over merged PR with any deploy-affecting changes called out. Doesn't dictate *how* to deploy — that's the devops engineer's call.

## Files

- [`skills/fullstack-dev/SKILL.md`](skills/fullstack-dev/SKILL.md) — the full persona + workflow that Claude follows.
- [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json) — plugin manifest.
