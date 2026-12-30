# Game Slop Check

**50 game development checks for Codex, Claude Code and Claude Desktop.** Give the skill a screenshot, a gameplay clip, a design idea or a build. It identifies the most consequential problem it can support with evidence and suggests a test you can run next.

These 50 checks come from *Is Your Game Slop?* by **David Norman** ([@1DavidNorman](https://x.com/1DavidNorman)). [Read the original post on X](https://x.com/1DavidNorman/status/2138325847056544116).

[Install with npx](#install) · [Download the skill ZIP](https://github.com/robertparkergames/game-slop-check/releases/download/v1.0.0/game-slop-check.zip) · [Read the skill](skills/game-slop-check/SKILL.md) · [Browse the checks](#the-50-checks)

## Try a review

> Players say the beam goes straight through enemies. Compare the gameplay frame with the collision overlay. What should we test before changing the weapon?

![Worked example for check 050. The beam reaches the drone, but the attack box and the target box are 24 world pixels apart.](skills/game-slop-check/assets/050-contact.png)

**Example finding · 050 · Issue**

At tick 18 the beam visibly touches the drone. The damage region ends 24 world pixels before the target box. A player aiming by the beam tip can miss a shot that looks like a hit. Confirm the intended range, then align the art or the collision shape. Replay at the intended boundary and one pixel to either side.

A screenshot can support a finding about a visible mismatch. It cannot tell you how many players noticed it. The skill keeps those questions separate.

## Install

### Codex and Claude Code with npx

With Node.js and npm installed, run the [`npx skills`](https://github.com/vercel-labs/skills/blob/main/docs/commands.md) command for your client from the project root. These commands pin the skill to v1.0.0. For Claude Desktop, [use the ZIP](#claude-desktop-and-manual-installation).

**Preview available skills without installing**

```sh
npx skills add robertparkergames/game-slop-check@v1.0.0 --list
```

**Codex**

```sh
npx skills add robertparkergames/game-slop-check@v1.0.0 --skill game-slop-check --agent codex
```

**Claude Code**

```sh
npx skills add robertparkergames/game-slop-check@v1.0.0 --skill game-slop-check --agent claude-code
```

For both clients, use `--agent codex --agent claude-code` in the same command. Start a fresh session in the project and try the prompt below for your client.

### Claude Desktop and manual installation

Download [**game-slop-check.zip**](https://github.com/robertparkergames/game-slop-check/releases/download/v1.0.0/game-slop-check.zip). Claude Desktop uses the intact ZIP. For a manual Codex or Claude Code installation, extract it as shown below.

| Client | Setup | Start a review |
|---|---|---|
| [Codex](https://developers.openai.com/codex/skills/) | Extract the ZIP into the project’s `.agents/skills/` directory. | `$game-slop-check Review the first encounter.` |
| [Claude Code](https://code.claude.com/docs/en/skills) | Extract into the project’s `.claude/skills/` directory. | `/game-slop-check Review the first encounter.` |
| [Claude Desktop and Claude.ai](https://support.claude.com/en/articles/12512180-use-skills-in-claude) | Enable file creation and skills. Under **Plugins → Add → Upload plugin**, upload the intact ZIP and enable the skill. | “Use game-slop-check on this clip.” |

After extraction, look for exactly one `game-slop-check/` folder containing `SKILL.md`. Start a fresh session in the project. If Claude shows the older sidebar, use **Customize → Skills → + → Create skill → Upload a skill**. Cowork uses skills enabled in your Claude account.

## The 50 checks

| IDs | Area | Example question |
|---|---|---|
| 001–008 | [Design](skills/game-slop-check/references/design.md) | Once dodging is easy, what decision still matters? |
| 009–014 | [Marketing](skills/game-slop-check/references/marketing.md) | How soon can a new player do what the trailer shows? |
| 015–018 | [Planning](skills/game-slop-check/references/planning.md) | What result would make us drop this prototype? |
| 019–026 | [Technical](skills/game-slop-check/references/technical.md) | Can an old save collect a quest reward twice? |
| 027–032 | [Testing](skills/game-slop-check/references/testing.md) | Can players distinguish pickups in grayscale? |
| 033–038 | [Communication](skills/game-slop-check/references/communication.md) | What does a disabled button tell the player to do next? |
| 039–044 | [Scope](skills/game-slop-check/references/scope.md) | Will cutting a side area break the main route? |
| 045–050 | [Tools](skills/game-slop-check/references/tools.md) | Where does the visible strike end compared with its hitbox? |

## Other ways to use it

- **Focus on one risk.** “Look at the opening minute. Which cues might steer players away from the exit? Separate what you see from what needs a playtest.”
- **Plan a test.** “We want to cut crafting. Give me the shortest run that could expose a progression block.”
- **Audit the demo.** “Run all 50 checks. Rank the top three problems and group the rest by evidence status.”

A full audit accounts for all 50 IDs as **Issue**, **Supported**, **Untested** or **N/A**. Missing evidence stays visible. The three diagrams illustrate [collision between frames](skills/game-slop-check/assets/026-sweep.png), [icon legibility](skills/game-slop-check/assets/028-icons.png) and [attack reach](skills/game-slop-check/assets/050-contact.png).

## Credits

Adapted from David Norman’s *Is Your Game Slop?* guide, headed *50 checks for game developers*. The numbering follows the guide. This repository contains newly written review procedures and three original diagrams. The source PDF and its illustrations are excluded.

[MIT License](LICENSE) · Robert Parker Games
