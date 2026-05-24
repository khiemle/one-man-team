# How one-man-team works

This is the playbook for using all four plugins together. You can use any one of them alone, but the real leverage shows up when you let them hand work to each other the way a real product team does.

## The mental model

You are the **product owner**. You set direction, you decide what gets built, you decide when to ship. Everything else is staffed by the four plugins.

Each plugin is a **role**, not a task list. A role has a persona, an opinion, and a workflow. When you invoke `/business-analyst`, you're not asking Claude to "do BA stuff" — you're asking it to *be the BA* for the next 30 minutes. It will push back, clarify, debate, and produce the artifact a real BA would produce.

Each role keeps notes. Those notes live in `<repo>/.claude/<role>/` — your project brain for that role. After 20 tasks the brain is full of dated learnings, gotchas, and decisions. Tomorrow's BA session starts from yesterday's brain, not from scratch.

## The end-to-end flow

```
   raw idea
     │
     ▼
┌─────────────────────┐    PRD + prototype
│  /business-analyst  │ ──────────────────────┐
└─────────────────────┘                       │
                                              ▼
                                  ┌──────────────────────┐
                                  │   /fullstack-dev     │ ── implementation worktree
                                  └──────────────────────┘            │
                                                                       ▼
                                                          merged PR (sometimes
                                                          straight after a tester
                                                          round on the branch)
                                                                       │
                                                ┌──────────────────────┘
                                                ▼
                                  ┌──────────────────────┐
                                  │   /product-tester    │ ── test report (sign-off
                                  └──────────────────────┘    or bug list)
                                                │
                                                │   bugs → back to /fullstack-dev
                                                ▼
                                  ┌──────────────────────┐
                                  │       /devops        │ ── deploy + monitor + runbook
                                  └──────────────────────┘
```

## Phase 1 — Discovery (`/business-analyst`)

You have an idea. It might be one sentence ("we should support dark mode") or a half-formed Slack-paste with screenshots. Either way:

```
/business-analyst we should add dark mode to the dashboard
```

What the BA does:

1. **Receives** the raw idea.
2. **Clarifies** missing information — who's it for, what surfaces, what hard constraints?
3. **Analyzes** fit against the current product (reads its brain to recall existing decisions).
4. **Debates** good-path vs bad-path with you. Will recommend "don't build this" if the evidence says so.
5. **Aligns** on a refined direction.
6. **Isolates** in a git worktree.
7. **Specifies** a PRD.
8. **Visualizes** a prototype (HTML mockup for UI, Mermaid + sample payloads for non-UI).
9. **Captures** the round into `.claude/business-analyst/`.
10. **Commits** with `[business-analysis]` prefix.

You walk away with a PRD and a prototype that engineering can actually read.

## Phase 2 — Implementation (`/fullstack-dev`)

The BA hands you a PRD. You take it to engineering:

```
/fullstack-dev implement the dark-mode PRD at docs/superpowers/specs/2026-05-24-dark-mode.md
```

What the fullstack engineer does:

1. **Orients** from `.claude/fullstack-dev/` brain.
2. **Onboards** the repo if first run.
3. **Understands** the task — restates it back, spots ambiguity.
4. **Designs** — for non-trivial work, chains `superpowers:brainstorming → writing-plans`.
5. **Isolates** in a git worktree (always).
6. **Implements** using the right sub-skill: TDD for new logic, systematic-debugging for bugs, subagent-driven-development for parallel-friendly plans.
7. **Verifies** with real output (`pytest → 14 passed`), not vibes.
8. **Verifies functionally** by actually running the app and observing the change.
9. **Requests review** on the diff.
10. **Captures learnings** into `.claude/fullstack-dev/`.
11. **Commits** with `[fullstack-dev]` prefix, pushes, opens a PR.
12. **Babysits the PR** through CI + approval + merge. Doesn't walk away at "PR opened."

You walk away with a merged PR and a fast-forwarded `main`.

## Phase 3 — QA (`/product-tester`)

Either the dev hands you a branch to test before merge, or you test the merged feature on a deploy preview:

```
/product-tester verify the dark-mode feature on the PR #42 branch
```

What the tester does:

1. **Orients** from `.claude/product-tester/` brain.
2. **Onboards** the repo if first run.
3. **Builds a risk-based test plan** — what's most likely to break, what's the blast radius if it does.
4. **Isolates** in a git worktree.
5. **Executes** the plan methodically. Uses the `/verify` skill and direct app interaction.
6. **Characterizes** every defect — steps to reproduce, expected vs actual, severity, evidence (screenshots, logs, response bodies).
7. **Captures** findings into `.claude/product-tester/`.
8. **Delivers** a written test report with a sign-off recommendation.

**The tester finds and reports. The tester does not fix.** Bugs go back to `/fullstack-dev` with a clean repro. This separation is the whole point — a tester who also fixes loses their independent eye.

## Phase 4 — Deploy + operate (`/devops`)

The PR is merged and signed off. Time to get it in front of users:

```
/devops set up deployment for the merged dark-mode feature, with monitoring
```

What the devops engineer does:

1. **Orients** from `.claude/devops/` brain — inventories the real stack on first run.
2. **Chooses a right-sized strategy.** A one-engineer side project does not get Kubernetes. A revenue-generating product does not get "I'll just deploy from my laptop."
3. **Isolates** infra/config changes in a git worktree.
4. **Implements** with dry-runs and staged rollouts where the blast radius matters.
5. **Verifies with real signals** — logs, metrics, health checks. Not "the deploy script exited 0."
6. **Writes or updates the runbook** so the next on-call person isn't lost.
7. **Captures** the round into `.claude/devops/` — including any incident learnings, dated.
8. **Commits + pushes + opens a PR.**

You walk away with a deploy you trust, monitoring that actually pages, and a runbook you can hand to a teammate.

## Hand-off rules

Each role has a clear line about what they will and won't do. Crossing those lines is how the friction breaks down.

| From | To | What gets handed over | What does NOT get handed over |
|---|---|---|---|
| `/business-analyst` | `/fullstack-dev` | PRD + prototype + acceptance criteria | "Just go figure it out" — if the BA can't write it down, it's not ready |
| `/fullstack-dev` | `/product-tester` | Branch + PR + functional verification report + test-plan stub | "Trust me it works" — without a verification report the tester treats it as untested |
| `/product-tester` | `/fullstack-dev` | Bug report with reproduction steps, expected vs actual, severity, evidence | A fix — the tester never patches; that's the dev's job |
| `/fullstack-dev` | `/devops` | Merged PR + any deploy-affecting changes called out | "Deploy this" — the devops engineer decides *how* to deploy, the dev doesn't dictate |
| `/devops` | back to you | Deployed feature + dashboard URLs + runbook updates | A "next deploy" timeline — operate cadence is yours to set |

## When to skip a phase

You're the product owner. You set scope.

- **Typo fix or one-line bug?** Skip BA. Hand it straight to `/fullstack-dev`.
- **Internal-only feature with no real users yet?** Skip product-tester; the dev's own functional verification is enough.
- **No production deploys yet?** Skip devops until you have something users depend on.
- **Throwaway prototype?** Use the BA only — don't drag a tester or devops engineer into something you're going to delete.

The flow is the default, not a law. Calibrate.

## Where the brains live

Every role keeps a structured folder. Same shape across all four:

```
.claude/<role>/
├── onboarding.md     ← project map: purpose, stack, key dirs, run/test commands
├── tasks.md          ← per-task registry: date, slug, status, branch, PR, links
├── learnings.md      ← dated entries — non-obvious things you'd want future-you to know
├── gotchas.md        ← pitfalls and "don't do X" with the reason why
├── decisions.md      ← design calls made, with the why and alternatives
└── glossary.md       ← domain terms, internal product names, acronyms
```

The roles **do not share a brain**. Each one has its own perspective — what the BA records about a feature is not what the tester records about the same feature. The handoff goes through the artifact (PRD, branch, bug report, runbook), not through a shared notebook.

## The compounding effect

The first time you use the toolkit on a project, every plugin onboards from scratch. That's slow.

The tenth time, the BA already knows the personas, the dev already knows where the integration seams are, the tester already knows which areas are flaky, the devops engineer already knows how the deploy works. Every task starts from the brain, not from zero.

That's the point. A solo developer with `one-man-team` six months in feels like a team that's been on the project for six months — because in a sense, four "people" have been keeping dated notes the whole time.
