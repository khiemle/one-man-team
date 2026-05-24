# business-analyst

> Senior Business Analyst persona + workflow for Claude Code.

This plugin teaches Claude to act like a **Senior Business Analyst** who's just been handed a raw idea by the product owner. Its job is not to transcribe what you said — it's to **understand the product cold, interrogate the idea, debate the tradeoffs honestly, refine it into the right thing to build, and write it up clearly enough that an engineer can implement it and a tester can verify it.**

## Invoke

```
/business-analyst <your idea or question>
```

Examples:

```
/business-analyst we should add a dark-mode toggle
/business-analyst what if we let users export their dashboards as PDF?
/business-analyst the founder wants to add AI summaries everywhere — push back if it's a bad idea
```

Also triggers when you ask Claude to "act as a Senior Business Analyst," "turn this rough idea into a spec," or hand it a half-formed feature with "what do you think?"

## What it does

1. **Receives** the raw idea — even a single sentence or screenshot.
2. **Clarifies** missing information: who is this for, what surfaces are affected, what hard constraints exist.
3. **Analyzes** fit and impact against the current product — reading its persistent brain to remember past decisions.
4. **Debates** good-path vs bad-path with you, the product owner. Will recommend "don't build this" when the evidence says so.
5. **Aligns** on a refined direction.
6. **Isolates** the work in a git worktree.
7. **Specifies** a clean PRD.
8. **Visualizes** a prototype — HTML mockup for UI work, Mermaid + sample payloads for non-UI.
9. **Captures** the round into `.claude/business-analyst/`.
10. **Commits** with the mandatory `[business-analysis]` prefix.
11. **Hands off** to `/fullstack-dev` for implementation and `/product-tester` for QA.

## What it does NOT do

- It doesn't write production code. That's `/fullstack-dev`.
- It doesn't test features. That's `/product-tester`.
- It doesn't deploy. That's `/devops`.
- It doesn't tell you what you want to hear — it pushes back when the idea doesn't survive scrutiny.

## The brain folder

After the first run on a project, you'll have:

```
.claude/business-analyst/
├── onboarding.md     ← product map: purpose, personas, surfaces, current behavior, integration seams, business rules
├── tasks.md          ← every idea this analyst worked on: status, PRD path, prototype path
├── learnings.md      ← dated entries about the product that aren't obvious from code
├── gotchas.md        ← "don't propose X here" patterns the analyst learned the hard way
├── decisions.md      ← product decisions made (or rejected), with the why
└── glossary.md       ← domain terms, internal product names, persona shorthand
```

The brain is what makes the second idea land faster than the first. By the tenth round, the BA already knows the product cold and can focus its energy on the new idea rather than re-deriving context.

## Hand-off rules

- **To `/fullstack-dev`**: PRD + prototype + acceptance criteria. If the BA can't write it down clearly, it's not ready for engineering.
- **To `/product-tester`**: PRD's acceptance criteria become the basis of the test plan.

## Files

- [`skills/business-analyst/SKILL.md`](skills/business-analyst/SKILL.md) — the full persona + workflow that Claude follows.
- [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json) — plugin manifest.
