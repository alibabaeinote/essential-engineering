# Essential Engineering

**Version 1.1.0** · A small engineering policy and a reusable agent skill.

Essential Engineering guides coding agents toward the simplest sufficient professional solution. It asks them to establish the actual outcome, inspect relevant evidence, choose the least complex viable change, preserve quality safeguards, and verify the result. It is a decision aid, not a mandate to minimize lines of code or perform a fixed ceremony.

## Contents

- [`AGENTS.md`](AGENTS.md) is the exact Essential Engineering v1.1.0 policy block extracted from the installed Codex global instructions. It contains no other instructions from that file.
- [`SKILL.md`](SKILL.md) is the unchanged installed v1.1.0 skill, including its metadata, workflow, and examples.
- [`CHANGELOG.md`](CHANGELOG.md) records this public release.

The policy supplies short, persistent guidance. The skill supplies the detailed workflow when a task calls for it. Installing the skill alone does not make the policy persistent; install both if you want both behaviors.

## Install

Download or clone this repository, then copy the files into the locations supported by your tool. The examples below use a local checkout named `essential-engineering`; replace that path if yours differs. Review existing instruction files before adding the policy so you preserve your own instructions.

### Codex

Add the contents of this repository's `AGENTS.md` to `~/.codex/AGENTS.md` for personal instructions, or to a project's `AGENTS.md` for project instructions. Copy `SKILL.md` to `~/.agents/skills/essential-engineering/SKILL.md` for a personal skill, or `.agents/skills/essential-engineering/SKILL.md` in a project. Start a new session and check that the skill is listed before relying on native discovery. [Codex instruction loading](https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide#using-agentsmd) · [Skill installation paths](https://developers.openai.com/api/reference/cli#installation)

### Claude Code

Add the policy to `~/.claude/CLAUDE.md` or a project's `CLAUDE.md` (or use a supported project `AGENTS.md`). Copy the skill to `~/.claude/skills/essential-engineering/SKILL.md` or `.claude/skills/essential-engineering/SKILL.md`. Start a new session and invoke `/essential-engineering` when needed. [Instruction files](https://code.claude.com/docs/en/memory) · [Skills](https://code.claude.com/docs/en/skills)

### Cursor

Add the policy to Cursor User Rules for personal use, or a project rule for a project. Copy the skill to `~/.cursor/skills/essential-engineering/SKILL.md`, `~/.agents/skills/essential-engineering/SKILL.md`, or the corresponding project directory. Local personal skills are not automatically available to Cursor Cloud Agents; follow Cursor's sync guidance if you need that. [Rules](https://cursor.com/docs/rules) · [Skills](https://cursor.com/help/customization/skills)

### GitHub Copilot CLI

Add the policy to your applicable Copilot custom instructions. Copy the skill to `~/.copilot/skills/essential-engineering/SKILL.md` or `~/.agents/skills/essential-engineering/SKILL.md` for personal use, or `.github/skills/essential-engineering/SKILL.md` or `.agents/skills/essential-engineering/SKILL.md` in a project. Reload skills or start a new session, then check the discovered skill. [Custom instructions](https://docs.github.com/en/copilot/reference/customization-cheat-sheet) · [Agent skills](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills)

### Gemini CLI

Add the policy to `~/.gemini/GEMINI.md` or a project's `GEMINI.md`. Copy the skill to `~/.gemini/skills/essential-engineering/SKILL.md` or `~/.agents/skills/essential-engineering/SKILL.md` for personal use, or the matching project directory. Use `/skills list` or `/skills reload` to check discovery. [Skills](https://geminicli.com/docs/cli/creating-skills/) · [CLI skills commands](https://geminicli.com/docs/cli/skills/)

### Lovable

Add the policy text to Personal or Workspace Instructions, depending on who should receive it. For the skill, use **Workspace settings → Skills → Add → Import from GitHub** with this repository URL, or add it as a personal skill in Account settings. Workspace skills are shared within that workspace; personal skills are private to you there. [Instructions](https://docs.lovable.dev/features/knowledge) · [Skills and GitHub import](https://docs.lovable.dev/features/skills)

Tool discovery and instruction scope can change with product versions. The paths and controls above follow the linked vendor documentation checked for this release; verify in your target environment after installation.

## Scope and license

This repository contains guidance, not executable enforcement. It does not guarantee an agent will follow every instruction or that a change is safe without review and appropriate verification.

Released under the [MIT License](LICENSE).
