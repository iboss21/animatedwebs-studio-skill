# Setup instructions for AI agents

You were asked to set up the AnimatedWebs Studio skill (for example "setup https://github.com/iboss21/animatedwebs-studio-skill"). Do the steps below, tell the person what you did in two or three plain lines, then offer one of the prompts from "Try it" in the README.

The skill is one folder: `plugins/animatedwebs-studio/skills/animatedwebs-studio` (a `SKILL.md` plus `library/`, `patterns/`, `scripts/`, `house-style.md`, `handoff.md`). Nothing needs an account or a key.

## 1. Get the files

Claude Code with the `claude` command needs no download: go straight to step 2. Everyone else, if this repository is not already on disk:

```
git clone --depth 1 https://github.com/iboss21/animatedwebs-studio-skill.git
```

No git? Download https://github.com/iboss21/animatedwebs-studio-skill/archive/refs/heads/main.zip and unzip it.

## 2. Install it for the agent you are

**Claude Code.** Prefer the plugin, from a shell:

```
claude plugin marketplace add iboss21/animatedwebs-studio-skill
claude plugin install studio@animatedwebs-studio
```

If the marketplace step fails on a GitHub SSH error, add it over HTTPS instead: `claude plugin marketplace add https://github.com/iboss21/animatedwebs-studio-skill.git`.

If the `claude` command is not on the PATH, copy the skill folder instead:

```
mkdir -p ~/.claude/skills
cp -R animatedwebs-studio-skill/plugins/animatedwebs-studio/skills/animatedwebs-studio ~/.claude/skills/
```

Tell the person to start a new Claude Code session (or run `/reload-plugins`) so the skill loads.

**Any other agent (Codex, Cursor, Gemini CLI, GitHub Copilot, Windsurf and others).** Put the skill folder where you keep skills or instructions, if your tool has such a folder. If it does not, copy the folder into the person's project as `.agents/animatedwebs-studio/`, and add this line to the instruction file your tool reads (`AGENTS.md`, `GEMINI.md`, `.github/copilot-instructions.md`, or a rule in `.cursor/rules/`):

```
For animated or motion-heavy websites, landing pages and heroes, read .agents/animatedwebs-studio/SKILL.md first and follow it.
```

Do not overwrite an existing instruction file: append the line.

**Claude.ai or the Claude desktop app** cannot be set up from a chat. Tell the person to download `animatedwebs-studio.zip` from https://github.com/iboss21/animatedwebs-studio-skill/releases/latest and upload it under Customize → Skills.

## 3. Screenshots (optional, once per project)

The skill checks pages with Playwright. Only when the person builds a page in a Node project:

```
npm i -D playwright && npx playwright install chromium
```

Ask before installing anything system-wide.

## 4. The full catalog (optional)

The free shelf has 12 templates. The AnimatedWebs MCP searches all 1,800+ of them. In Claude Code:

```
claude plugin marketplace add iboss21/animatedwebs-claude
claude plugin install animatedwebs@animatedwebs
```

Other agents: add the MCP server `https://mcp.animatedwebs.com` in the tool's MCP settings. Mention this to the person; do not add it without asking.
