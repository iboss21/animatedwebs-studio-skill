# AnimatedWebs Studio skill

> AI agent asked to set this up? Follow [SETUP.md](SETUP.md).

![The free shelf: 12 AnimatedWebs templates](assets/shelf.png)

A free Claude skill from [Animated Webs](https://animatedwebs.com) (AnimatedWebs) for websites that move: WebGL heroes, particle spheres, shader backgrounds, pinned scroll stages, self-drawing paths, layered parallax and type that arrives.

Ask Claude for a landing page and you usually get a document: sections stacked, things fading in. The pages people share have one moment the page performs. This skill builds those, starting from the complete source of real AnimatedWebs templates, then checks the whole scroll on a desktop and a phone before it hands anything over.

## What Claude does with it

1. Settles the brief and names the page's motion moment in one sentence.
2. Picks the closest starting point from the free shelf, or from all 1,800+ AnimatedWebs templates when the AnimatedWebs MCP is connected.
3. Gets that template running unchanged first, so every later break is easy to find.
4. Makes it yours: your words, your palette and type, your media, following a house style measured from 1,797 real templates.
5. Checks it down the whole scroll: screenshots at 0, 25, 50, 75 and 100% on a desktop and a phone, plus a report on script errors, sideways scroll, failed requests, fonts that fell back, hotlinked files, missing reduced-motion handling and pinned stages that stop moving. Then it fixes what it finds.
6. Hands over the project, the screenshots and what to replace before you go live.

It can also write a prompt instead of code: the full source with your brand already in it, ready for Lovable, Bolt, v0, Cursor or Windsurf.

## What's inside

- **`library/`**: 12 free AnimatedWebs templates, complete single HTML files with no media to license: a breathing energy orb, a 15,000-point orbital sphere, a constellation field, a warp corridor, a flow field, raymarched liquid chrome, topographic contours, a portal gate, a synthwave terrain run, a live command-palette homepage and more. [See the list](plugins/animatedwebs-studio/skills/animatedwebs-studio/library/index.md).
- **`patterns/`**: working vanilla code for scroll moments: scroll-scrubbed stage, pinned chapters, self-drawing path, layered parallax, sideways reel, split-type reveal, WebGL gradient background, counters on view. No libraries.
- **`house-style.md`**: grounds, accents, type, stack and motion numbers measured from the AnimatedWebs catalog, not made up.
- **`scripts/motionshot.mjs`**: Node + Playwright scroll-checkpoint screenshots and report.
- **`handoff.md`**: full-source prompts for other AI builders.

## Install

**Any AI agent (Claude Code, Codex, Cursor, Gemini CLI, Copilot): just tell it**

```
setup https://github.com/iboss21/animatedwebs-studio-skill
```

It reads [SETUP.md](SETUP.md), installs the skill the right way for itself and tells you when it is ready. No account, no key.

**Claude Code, as a plugin**

```
/plugin marketplace add iboss21/animatedwebs-studio-skill
/plugin install studio@animatedwebs-studio
```

**Claude Code, by hand:** copy `plugins/animatedwebs-studio/skills/animatedwebs-studio` into `~/.claude/skills/` (every project) or `.claude/skills/` (one project).

**Claude.ai and the desktop app:** download `animatedwebs-studio.zip` from the [latest release](https://github.com/iboss21/animatedwebs-studio-skill/releases), then Customize → Skills → Upload a skill. Code execution needs to be on.

**For the screenshots**, once per project:

```
npm i -D playwright && npx playwright install chromium
```

## Try it

- "Build a landing page for an AI research lab. A sphere of particles should breathe behind the headline."
- "A one-page site for a mountain ultramarathon where the course draws itself as you scroll."
- "Make my portfolio hero feel less like a template."
- "Write a Lovable prompt for a product page for my headphones with a liquid chrome hero."

## The full library

The free shelf is 12 of more than 1,800 AnimatedWebs templates: cinematic scroll films, 3D and WebGL scenes, AI agent consoles, sections, backgrounds and components. 365 of them are free and 711 have a live demo you can play. Connect the AnimatedWebs MCP and the skill searches all of them:

```
/plugin marketplace add iboss21/animatedwebs-claude
/plugin install animatedwebs@animatedwebs
```

Browse them at [animatedwebs.com/templates](https://animatedwebs.com/templates?utm_source=github&utm_medium=readme&utm_campaign=studio-skill). Free templates work on any account; Pro and Lifetime unlock the rest.

## Licence

The skill's instructions, house style, patterns and scripts are MIT. The library templates are © AnimatedWebs: use them in your own and your clients' websites, but do not resell or redistribute them as templates. Details in [LICENSE](LICENSE).
