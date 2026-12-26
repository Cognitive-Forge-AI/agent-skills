# Blueprints

**Spec-driven graph memory for teams building with AI agents.**

Blueprints records what your project should do, and why, as a directed graph of small Markdown files in your Git repository. Your team and its agents share one source of truth. It works across agents like Claude Code, Codex, and GitHub Copilot, and each one can load only the context a task needs.

**Specs capture current intent. Decisions preserve the reasoning behind it.**

Strict by default, minimal by design: adopt only the extensions your project needs, and their rules apply across the board.

## What's under the hood?

Blueprints is modular, built from these parts:

- **Core** gives every item a stable identity and common graph mechanics.
- **Project Memory** adds durable Specs and Decisions.
- **Working Memory** (optional) holds temporary context in Explorations you can delete once the lasting parts are recorded.
- The **Markdown binding** keeps the memory portable and reviewable like code, by humans and agents.

## Get started

Install the plugin from the Agent Skills marketplace.

Claude Code:

```sh
claude plugin marketplace add Cognitive-Forge-AI/agent-skills
claude plugin install blueprints@agent-skills
```

Codex:

```sh
codex plugin marketplace add Cognitive-Forge-AI/agent-skills
codex plugin add blueprints@agent-skills
```

GitHub Copilot CLI:

```sh
copilot plugin marketplace add Cognitive-Forge-AI/agent-skills
copilot plugin install blueprints@agent-skills
```

Start a new session in your repository, then send one of these prompts. The agent asks its questions first, so you can answer them and leave it to work.

| Goal | Claude Code | Any agent |
| --- | --- | --- |
| Choose extensions when asked | `/blueprints:initialize-blueprints` | `Set up Blueprints in this repository.` |
| Enable a specific extension | `/blueprints:initialize-blueprints with Working Memory` | `Set up Blueprints in this repository with Working Memory.` |

The agent confirms the project name, asks which extensions to enable, and asks whether to add a line to `AGENTS.md` or `CLAUDE.md` that reminds future sessions to use Blueprints. It then creates `.blueprints/config.json` and a draft root Spec describing your project. Review the Spec, edit anything it got wrong, and commit the files.

To bring in existing specs, ADRs, or design notes, run `migrate-to-blueprints`.

## Skills

| Skill | What it does | When it runs |
| --- | --- | --- |
| [initialize-blueprints](skills/initialize-blueprints/SKILL.md) | Creates a new store in a repository that has none. | When you ask to set up Blueprints |
| [use-blueprints](skills/use-blueprints/SKILL.md) | Keeps Specs, Decisions, and optional Explorations current as the project changes. | During repository work in a project that uses Blueprints |
| [migrate-to-blueprints](skills/migrate-to-blueprints/SKILL.md) | Imports intent and reasoning from existing project documents and leaves the originals intact. | When you run it by name |
| [upgrade-blueprints](skills/upgrade-blueprints/SKILL.md) | Moves an existing store to a newer framework version, preserving IDs, provenance, and valid approvals. | When you run it by name |

Run the last two explicitly:

| Harness | Command |
| --- | --- |
| Claude Code | `/blueprints:<skill>` |
| Codex | `$<skill>` |
| GitHub Copilot CLI | `/<skill>` |

## How it works

Your choice of extensions lives in `.blueprints/config.json`, and each one adds its own kind of memory:

| Item | Holds | Extension |
| --- | --- | --- |
| Spec | Current desired behavior, updated in place as intent evolves | Project Memory |
| Decision | An important choice and the reasoning behind it | Project Memory |
| Exploration | Unresolved implementation context, deleted once it stops being useful | Working Memory (optional) |

New Specs and Decisions start as drafts or proposals, and approving one is a separate, explicit step. An accepted Decision stays in place until a replacement is approved.

A few habits keep the memory useful:

- Describe what the project should do in Specs, keep important reasoning in Decisions, and link the two.
- Move anything lasting out of an Exploration before deleting it.
- Keep task progress and check output in your normal task and review records.

The packaged definitions cover the details: [Core](skills/use-blueprints/references/blueprints/core.md), the [Markdown binding](skills/use-blueprints/references/blueprints/markdown-based-implementation.md), [Project Memory](skills/use-blueprints/references/blueprints/extensions/project-memory.md), and [Working Memory](skills/use-blueprints/references/blueprints/extensions/working-memory.md).

## Updates and other harnesses

This plugin bundles Blueprints 0.2.0-preview.1. The plugin has its own version number, so the two are independent.

Updating the plugin doesn't change your store. Your project keeps its declared version until you run `upgrade-blueprints`, which moves older stores up to the bundled version.

The [plugin changelog](CHANGELOG.md) lists changes to the skills and packaging, and the [Blueprints changelog](skills/use-blueprints/references/blueprints/CHANGELOG.md) lists changes to the framework.

The [marketplace README](https://github.com/Cognitive-Forge-AI/agent-skills#install) covers update commands, plus setup for VS Code, Cursor, OpenCode, and other harnesses that read skill directories.
