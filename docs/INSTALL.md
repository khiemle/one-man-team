# Installing one-man-team

This guide walks through installing the `one-man-team` marketplace and its four plugins into Claude Code.

## Prerequisites

- **Claude Code** installed. Any surface works — CLI, desktop app (macOS/Windows), web app (`claude.ai/code`), or an IDE extension (VS Code / JetBrains). The plugin marketplace feature must be available on your version.
- **Git** installed and on your PATH. The fullstack and BA workflows use `git worktree`, so make sure `git --version` returns ≥ 2.20.
- **`gh` CLI** (recommended). Required for the `fullstack-dev` plugin's PR open / babysit / merge flow. Without it, you can still use the plugin but you'll need to open and merge PRs manually.
- A **GitHub account** if you plan to install from the upstream repo at `github.com/khiemle/one-man-team`.

## 1. Add the marketplace

In Claude Code, run:

```
/plugin marketplace add khiemle/one-man-team
```

That tells Claude Code to fetch `https://github.com/khiemle/one-man-team` and read its `.claude-plugin/marketplace.json`. You should see the four plugins (`business-analyst`, `fullstack-dev`, `product-tester`, `devops`) listed.

If your environment requires the full URL form, use:

```
/plugin marketplace add https://github.com/khiemle/one-man-team.git
```

## 2. Install the plugins

Install whichever roles you want. You can start with one and add the others later — each plugin is self-contained.

```
/plugin install business-analyst@one-man-team
/plugin install fullstack-dev@one-man-team
/plugin install product-tester@one-man-team
/plugin install devops@one-man-team
```

After install, the slash commands `/business-analyst`, `/fullstack-dev`, `/product-tester`, and `/devops` become available in any project.

### One-at-a-time recommendation

If you've never used a senior-engineer style skill before, install **`fullstack-dev` first** and use it on one real task. The persona is the most familiar (ticket → PR → merge), and you'll get a feel for how the brain folder builds up over time. Then layer the other three in as you see where the gaps are in your solo workflow.

## 3. First run in a project

When you invoke a plugin for the first time inside a new repo, the skill **onboards itself** — it reads `CLAUDE.md` / `README.md`, walks the repo, then writes its findings to `<repo>/.claude/<role>/onboarding.md`. This takes ~5–10 minutes the first time and 5 seconds every subsequent invocation.

You'll be asked once: **should `.claude/<role>/` be committed or git-ignored?**

- **Committed** — the brain is shared with collaborators. Good for teams or for projects where future-you will be reading on a different machine.
- **Git-ignored** — the brain is your personal scratchpad. Good for solo work where you don't want notes leaking into PRs.

Either choice is fine. You can change your mind later by editing `.gitignore`.

## 4. Verify the install

In any repo:

```
/business-analyst help me think through adding dark mode
```

You should see the BA skill activate, restate the idea, and start clarifying questions. If it doesn't activate, see [Troubleshooting](#troubleshooting).

## Updating

When the upstream marketplace publishes new versions of the skills:

```
/plugin marketplace update one-man-team
/plugin update business-analyst@one-man-team
/plugin update fullstack-dev@one-man-team
/plugin update product-tester@one-man-team
/plugin update devops@one-man-team
```

The brain folders (`.claude/<role>/`) are yours — updates to the skill don't touch them.

## Uninstall

```
/plugin uninstall business-analyst@one-man-team
/plugin uninstall fullstack-dev@one-man-team
/plugin uninstall product-tester@one-man-team
/plugin uninstall devops@one-man-team
/plugin marketplace remove one-man-team
```

Your `.claude/<role>/` folders stay on disk — delete them manually if you no longer want the project brains.

## Troubleshooting

**`/plugin marketplace add` says "not found"**
Check that you have the latest Claude Code version. Plugin marketplaces are a recent feature.

**`/business-analyst` (or any other) does nothing when typed**
- Run `/plugin list` to confirm the plugin is installed.
- Restart your Claude Code session — slash commands are loaded at session start.
- Type the command on its own line (no surrounding quotes).

**The skill keeps re-onboarding every session**
- Check that `<repo>/.claude/<role>/onboarding.md` was actually written and isn't empty.
- If the brain folder is `.gitignore`d and you switched machines, that's expected — onboarding runs once per machine per repo.

**Git worktree errors during `/fullstack-dev`**
- The skill expects to create branches under names like `fullstack-dev/<slug>`. Make sure your repo doesn't have a branch protection rule that blocks that prefix.
- If you're on a very old git, upgrade to ≥ 2.20.

**`gh` is missing during PR open / merge**
Install GitHub CLI: <https://cli.github.com/>. Then `gh auth login`.

## Installing manually (without the marketplace command)

If you want to install without `/plugin marketplace add` — for testing, for offline use, or because your Claude Code surface doesn't yet support marketplaces — clone the repo and point Claude Code at it directly:

```bash
git clone git@github.com:khiemle/one-man-team.git ~/path/to/one-man-team
```

Then either:

- Copy the `SKILL.md` files into your local Claude skills directory (e.g. `~/.claude/skills/<role>/SKILL.md`), or
- Point Claude Code's plugin loader at the cloned path per its docs.

The skill files in this repo are self-contained Markdown with frontmatter — they work as plain Claude Code skills outside of the plugin packaging.
