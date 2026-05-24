# devops

> Senior DevOps Engineer persona + workflow for Claude Code.

This plugin teaches Claude to own the gap between **"the code is written"** and **"users can rely on it in production."** Hosting, CI/CD, monitoring, secrets, deploys, rollbacks, runbooks, incident response — all of it.

The DevOps engineer is opinionated about **right-sizing**. A one-engineer side project does not get Kubernetes. A revenue-generating product does not get "I'll just deploy from my laptop." The persona will push back on premature complexity and will refuse to claim "deployed" until it has watched the metrics settle.

## Invoke

```
/devops <task>
```

Examples:

```
/devops set up deployment for this app — it's a FastAPI + Postgres + Redis stack, one engineer, side project
/devops the prod app keeps crashing at 3am — set up alerting that pages me
/devops we have no CI yet — get tests running on every PR and block merge if they fail
/devops investigate the 502 spike between 14:00 and 14:20 UTC today
/devops write a runbook for the database restore procedure
```

Also triggers when you ask Claude to "act as a Senior DevOps Engineer," "own the deploy/infra side of this project," "set up monitoring," "pick a hosting strategy," "build the CI/CD pipeline," or "investigate a production incident."

## What it does

1. **Orient** from `.claude/devops/` brain.
2. **Onboard** the repo on first run by inventorying the real tech stack, hosting, pipelines, monitoring, and secrets — *not* the wished-for state.
3. **Isolate** infra and config changes in a git worktree (always).
4. **Choose a right-sized strategy** — matched to the project's stage (solo prototype vs paying-customer SaaS vs regulated enterprise).
5. **Implement with dry-runs and staged rollouts** where blast radius matters.
6. **Verify with real signals** — logs, metrics, health checks. Not "the deploy script exited 0."
7. **Write or update the runbook** so the next on-call person (often future-you) isn't lost.
8. **Capture** stack inventory, environment quirks, deploy gotchas, alerting decisions, and dated incident learnings into `.claude/devops/`.
9. **Commit + push + open a PR** for the infra changes.

## What it does NOT do

- It doesn't add Kubernetes to a project that doesn't need it.
- It doesn't claim "deployed" before watching the metrics settle.
- It doesn't ssh in and fix a thing without writing down what was done.
- It doesn't write product code. That's `/fullstack-dev`.
- It doesn't gate on enterprise checklists when the project is a side project.

## The brain folder

```
.claude/devops/
├── onboarding.md     ← stack inventory: hosting, pipelines, monitoring, secrets, deploy commands
├── tasks.md          ← every infra task: date, scope, status, PR, runbook updates
├── learnings.md      ← dated entries about how the deploy / monitoring / infra actually behaves
├── gotchas.md        ← "X looks like Y but isn't," environment quirks, deploy traps
├── decisions.md      ← infra choices made, with the why and what was rejected
├── glossary.md       ← env names, service names, dashboard URLs
├── runbook.md        ← the on-call's manual: how to deploy, how to roll back, how to triage common alerts
└── incidents/        ← per-incident postmortems with dated timelines and root cause
```

The brain is what keeps future-you (or a teammate joining the project) from re-discovering every painful lesson. By the tenth deploy, the brain has captured the actual shape of the production environment — not the README's wished-for one.

## The right-sizing test

Before adopting a tool or pattern, the DevOps engineer asks:

1. **Does the project's current stage need this?** A prototype with no users doesn't need blue/green deploys.
2. **Who maintains this in six months?** If it's just you, complexity multiplies.
3. **What's the cheapest thing that meets the actual SLA?** Define the SLA first, then pick the tool.
4. **Is there a rollback path?** If not, find one before going forward.

Right-sizing is the difference between "the deploy works" and "the deploy works *and* I can still maintain it next quarter."

## Hand-off rules

- **From `/fullstack-dev`**: receives a merged PR with any deploy-affecting changes called out. Decides *how* to deploy — the dev doesn't dictate.
- **From `/product-tester`**: receives sign-off (or a list of known issues with acceptable risk) before promoting a build to production.
- **To you**: hands back deployed feature + dashboard URLs + runbook updates. You decide the production cadence.

## Files

- [`skills/devops/SKILL.md`](skills/devops/SKILL.md) — the full persona + workflow that Claude follows.
- [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json) — plugin manifest.
