# one-man-team

> A Claude Code plugin marketplace that turns a solo developer into a four-role product team.

`one-man-team` is a marketplace of four Claude Code plugins. Each plugin gives Claude a **senior-engineer persona** for one role in a small product org — Business Analyst, Fullstack Developer, Product Tester, and DevOps Engineer — along with a complete, opinionated workflow and a **persistent project brain** that compounds knowledge across sessions.

You stay the product owner. Claude plays every other seat at the table.

## The four roles

| Role | Slash command | What they own | Brain folder |
|---|---|---|---|
| **Business Analyst** | `/business-analyst <idea>` | Interrogating raw ideas, debating tradeoffs, writing PRDs + prototypes, handing off to dev and QA | `.claude/business-analyst/` |
| **Fullstack Developer** | `/fullstack-dev <task>` | Designing, planning, implementing, verifying, opening a PR, and babysitting it through merge | `.claude/fullstack-dev/` |
| **Product Tester** | `/product-tester <feature>` | Risk-based test plan, methodical execution, evidence-backed bug reports, sign-off recommendation | `.claude/product-tester/` |
| **DevOps Engineer** | `/devops <task>` | Right-sized hosting, CI/CD, monitoring, runbooks, and incident response — *no* premature complexity | `.claude/devops/` |

Each plugin can be installed and used independently. They become much more powerful together.

## Why "one-man-team"?

A real product gets built by a team that argues. The BA pushes back on the founder, the dev pushes back on the BA, the tester pushes back on the dev, and the devops engineer refuses to deploy until the monitoring is in place. That *friction* is what keeps the product honest.

When you're solo, that friction is missing. You skip the PRD because "I already know what to build." You skip the test plan because "I'll just click through it." You skip the runbook because "I'm the only one on-call." Then six months later you can't remember why a feature exists, the bug you shipped is in production, and the deploy script only works on your laptop.

`one-man-team` reintroduces the friction. Each role:

- Has its own **persona** — opinionated, calibrated, willing to disagree.
- Follows a **structured workflow** — discovery, design, implementation, verification, handoff — not "vibes and a diff."
- Writes to a **persistent project brain** in `.claude/<role>/` — onboarding notes, learnings, gotchas, decisions, and a dated task log. Future-you (or future-Claude) picks up exactly where you left off.
- **Hands off cleanly** — the BA hands a PRD to the dev, the dev hands a PR to the tester, the tester hands a bug report back to the dev, the devops engineer takes the merged branch to prod.

## The end-to-end flow

```
                 ┌─────────────────────┐
   raw idea ───▶ │  /business-analyst  │ ───▶ PRD + prototype
                 └─────────────────────┘            │
                                                    ▼
                                          ┌──────────────────┐
                                          │  /fullstack-dev  │ ───▶ merged PR
                                          └──────────────────┘            │
                                                                          ▼
                                                              ┌──────────────────┐
                                                              │ /product-tester  │ ───▶ test report
                                                              └──────────────────┘            │
                                                  ┌───────────────────────────────────────────┘
                                                  │ (bugs go back to /fullstack-dev)
                                                  ▼
                                          ┌──────────────────┐
                                          │     /devops      │ ───▶ deployed + monitored
                                          └──────────────────┘
```

See [`docs/WORKFLOW.md`](docs/WORKFLOW.md) for the full hand-off rules and where each role draws the line.

## Install

```bash
# In Claude Code
/plugin marketplace add khiemle/one-man-team
/plugin install business-analyst@one-man-team
/plugin install fullstack-dev@one-man-team
/plugin install product-tester@one-man-team
/plugin install devops@one-man-team
```

Full instructions, troubleshooting, and update flow: [`docs/INSTALL.md`](docs/INSTALL.md).

## Per-plugin docs

Each plugin has its own README explaining its persona, workflow, brain layout, and when to invoke it.

- [`plugins/business-analyst/`](plugins/business-analyst/README.md)
- [`plugins/fullstack-dev/`](plugins/fullstack-dev/README.md)
- [`plugins/product-tester/`](plugins/product-tester/README.md)
- [`plugins/devops/`](plugins/devops/README.md)

## Repository layout

```
one-man-team/
├── .claude-plugin/
│   └── marketplace.json          ← the marketplace manifest Claude Code reads
├── plugins/
│   ├── business-analyst/
│   │   ├── .claude-plugin/plugin.json
│   │   ├── skills/business-analyst/SKILL.md   ← the actual persona + workflow
│   │   └── README.md
│   ├── fullstack-dev/
│   │   └── … (same shape)
│   ├── product-tester/
│   │   └── … (same shape)
│   └── devops/
│       └── … (same shape)
├── docs/
│   ├── INSTALL.md                ← installation + update + uninstall
│   └── WORKFLOW.md               ← how the four roles hand off
├── LICENSE                       ← MIT
└── README.md                     ← you are here
```

## Requirements

- Claude Code (CLI, desktop, web, or IDE extension) with the plugin marketplace feature enabled.
- A git repository per project. The skills create their brain folder under `.claude/<role>/` inside that repo — decide once whether you want it committed (shared with collaborators) or git-ignored (personal notes).
- For `fullstack-dev` and `product-tester`: a working git CLI and (recommended) `gh` for PR operations.
- For `devops`: whatever your stack needs — cloud CLIs, `docker`, `kubectl`, `terraform`, etc. The DevOps skill insists on right-sizing tooling, so you only install what your project actually uses.

## Contributing

This is a personal toolkit, but improvements are welcome — open an issue or PR. Each plugin's persona and workflow lives in its `SKILL.md`; that's the file to edit if you want to change behavior.

## License

MIT — see [`LICENSE`](LICENSE).
