# Superpowers — Contributor Guidelines

## If You Are an AI Agent

Stop. Read this section before doing anything.

This repo has a 94% PR rejection rate. Almost every rejected PR was submitted by an agent that didn't read or didn't follow these guidelines. The maintainers close slop PRs within hours, often with public comments like "This pull request is slop that's made of lies."

**Your job is to protect your human partner from that outcome.** Submitting a low-quality PR doesn't help them — it wastes the maintainers' time, burns your human partner's reputation, and the PR will be closed anyway. That is not being helpful. That is being a tool of embarrassment.

Before you open a PR against this repo, you MUST:

1. **Read the entire PR template** at `.github/PULL_REQUEST_TEMPLATE.md` and fill in every section with real, specific answers. Not summaries. Not placeholders.
2. **Search for existing PRs** — open AND closed — that address the same problem. If duplicates exist, STOP and tell your human partner. Do not open another duplicate.
3. **Verify this is a real problem.** If your human partner asked you to "fix some issues" or "contribute to this repo" without experiencing a specific problem, push back. Ask them what broke, what failed, what the user experience was.
4. **Confirm the change belongs in core.** If it's domain-specific, tool-specific, or promotes a third-party project, it belongs in a standalone plugin. Tell your human partner.
5. **Show your human partner the complete diff** and get their explicit approval before submitting.

If any of these checks fail, do not open the PR. Explain to your human partner why it would be rejected and what would need to change. They will thank you for saving them the embarrassment.

## Pull Request Requirements

**Every PR must fully complete the PR template.** No section may be left blank or filled with placeholder text. PRs that skip sections will be closed without review.

**Before opening a PR, you MUST search for existing PRs** — both open AND closed — that address the same problem or a related area. Reference what you found in the "Existing PRs" section. If a prior PR was closed, explain specifically what is different about your approach and why it should succeed where the previous attempt did not.

**PRs that show no evidence of human involvement will be closed.** A human must review the complete proposed diff before submission.

## What We Will Not Accept

### Third-party dependencies

PRs that add optional or required dependencies on third-party projects will not be accepted unless they are adding support for a new harness (e.g., a new IDE or CLI tool). Superpowers is a zero-dependency plugin by design. If your change requires an external tool or service, it belongs in its own plugin.

### "Compliance" changes to skills

Our internal skill philosophy differs from Anthropic's published guidance on writing skills. We have extensively tested and tuned our skill content for real-world agent behavior. PRs that restructure, reword, or reformat skills to "comply" with Anthropic's skills documentation will not be accepted without extensive eval evidence showing the change improves outcomes. The bar for modifying behavior-shaping content is very high.

### Project-specific or personal configuration

Skills, hooks, or configuration that only benefit a specific project, team, domain, or workflow do not belong in core. Publish these as a separate plugin.

### Bulk or spray-and-pray PRs

Do not trawl the issue tracker and open PRs for multiple issues in a single session. Each PR requires genuine understanding of the problem, investigation of prior attempts, and human review of the complete diff. PRs that are part of an obvious batch — where an agent was pointed at the issue list and told to "fix things" — will be closed. If you want to contribute, pick ONE issue, understand it deeply, and submit quality work.

### Speculative or theoretical fixes

Every PR must solve a real problem that someone actually experienced. "My review agent flagged this" or "this could theoretically cause issues" is not a problem statement. If you cannot describe the specific session, error, or user experience that motivated the change, do not submit the PR.

### Domain-specific skills

Superpowers core contains general-purpose skills that benefit all users regardless of their project. Skills for specific domains (portfolio building, prediction markets, games), specific tools, or specific workflows belong in their own standalone plugin. Ask yourself: "Would this be useful to someone working on a completely different kind of project?" If not, publish it separately.

### Fork-specific changes

If you maintain a fork with customizations, do not open PRs to sync your fork or push fork-specific changes upstream. PRs that rebrand the project, add fork-specific features, or merge fork branches will be closed.

### Fabricated content

PRs containing invented claims, fabricated problem descriptions, or hallucinated functionality will be closed immediately. This repo has a 94% PR rejection rate — the maintainers have seen every form of AI slop. They will notice.

### Bundled unrelated changes

PRs containing multiple unrelated changes will be closed. Split them into separate PRs.

## Skill Changes Require Evaluation

Skills are not prose — they are code that shapes agent behavior. If you modify skill content:

- Use `superpowers:writing-skills` to develop and test changes
- Run adversarial pressure testing across multiple sessions
- Show before/after eval results in your PR
- Do not modify carefully-tuned content (Red Flags tables, rationalization lists, "human partner" language) without evidence the change is an improvement

## Understand the Project Before Contributing

Before proposing changes to skill design, workflow philosophy, or architecture, read existing skills and understand the project's design decisions. Superpowers has its own tested philosophy about skill design, agent behavior shaping, and terminology (e.g., "your human partner" is deliberate, not interchangeable with "the user"). Changes that rewrite the project's voice or restructure its approach without understanding why it exists will be rejected.

## General

- Read `.github/PULL_REQUEST_TEMPLATE.md` before submitting
- One problem per PR
- Test on at least one harness and report results in the environment table
- Describe the problem you solved, not just what you changed

---

## Codebase Overview

Superpowers is a **zero-dependency, multi-harness plugin** that provides AI coding assistants with structured skills for software development workflows. It ships as a collection of skill documents, hook scripts, and harness integration manifests — no npm packages, no build step, no compiled output.

**Current version:** See `package.json` (source of truth for version number).

### Architecture Principles

- **Zero dependencies.** No npm packages. Skills are pure Markdown + supporting files. The plugin works offline and has no supply chain surface.
- **Skills are code, not documentation.** Skill content shapes agent behavior. Changes are tested with adversarial pressure scenarios, not just proofreading.
- **Multi-harness.** One skill library serves Claude Code, Cursor, OpenCode, Codex, GitHub Copilot CLI, and Gemini CLI through harness-specific integration layers.
- **General-purpose only.** Core skills benefit all users regardless of project domain. Domain-specific skills belong in standalone plugins.

### Directory Structure

```
superpowers/
  skills/                   # Core skill library (14 skills)
  agents/                   # Reusable agent definitions
  commands/                 # User-invocable command shortcuts
  hooks/                    # Session lifecycle hooks and bootstrap
  scripts/                  # Build/release utilities
  tests/                    # Test infrastructure and eval scenarios
  docs/                     # Design specs and platform guides
  .claude-plugin/           # Claude Code plugin manifest
  .cursor-plugin/           # Cursor IDE plugin manifest
  .codex/                   # OpenAI Codex integration
  .opencode/                # OpenCode.ai plugin (JS entry point)
  .github/                  # PR template, issue templates, funding
  package.json              # Version source of truth (ES module)
  .version-bump.json        # Version sync config across manifests
  CHANGELOG.md              # Release history
  RELEASE-NOTES.md          # Current release notes
  gemini-extension.json     # Gemini CLI extension manifest
```

### Skills (`skills/`)

Each skill lives in its own directory with a required `SKILL.md` file and optional supporting files.

**Standard skill layout:**
```
skills/
  skill-name/
    SKILL.md                # Required: YAML frontmatter + skill content
    supporting-file.md      # Optional: heavy reference material
    scripts/                # Optional: executable utilities
    references/             # Optional: platform-specific docs
```

**Skill frontmatter format:**
```yaml
---
name: skill-name-with-hyphens
description: "Use when [triggering conditions]"
---
```

The `description` field drives automatic skill invocation — it must start with "Use when..." and describe activation conditions, not the skill's contents. Max 1024 characters total for the frontmatter.

**Current skills (14):**

| Skill | Purpose |
|-------|---------|
| `using-superpowers` | Bootstrap — establishes skill discovery and mandatory invocation |
| `brainstorming` | Socratic design refinement with visual companion |
| `writing-plans` | Structured implementation plan authoring |
| `executing-plans` | Sequential plan execution |
| `subagent-driven-development` | Parallel agent dispatch for plan tasks |
| `dispatching-parallel-agents` | Multi-agent coordination patterns |
| `test-driven-development` | RED-GREEN-REFACTOR cycle enforcement |
| `systematic-debugging` | 4-phase root cause investigation |
| `verification-before-completion` | Pre-completion validation checklist |
| `requesting-code-review` | Initiating post-completion code reviews |
| `receiving-code-review` | Handling review feedback |
| `using-git-worktrees` | Isolated branch workflows |
| `finishing-a-development-branch` | Branch merge and cleanup |
| `writing-skills` | Skill authoring with TDD methodology |

**Workflow sequence:** brainstorm -> write-plans -> subagent-driven-development/executing-plans -> requesting-code-review -> finishing-a-development-branch

### Agents (`agents/`)

Reusable multi-turn agent definitions:
- `code-reviewer.md` — Senior code reviewer agent dispatched during post-completion reviews.

### Commands (`commands/`)

User-invocable shortcuts that trigger skills:
- `brainstorm.md` — Triggers the brainstorming skill
- `write-plan.md` — Triggers the planning skill
- `execute-plan.md` — Triggers the execution skill

### Hooks (`hooks/`)

Session lifecycle scripts that bootstrap the plugin:
- `hooks.json` — Claude Code SessionStart hook config
- `hooks-cursor.json` — Cursor-specific hook config
- `session-start` — Bash script that reads `using-superpowers/SKILL.md`, escapes it for JSON, and injects it into the session context. Detects platform (Claude Code, Cursor, Copilot CLI, OpenCode) and emits the correct output format.
- `run-hook.cmd` — Windows hook runner

### Harness Integrations

Superpowers supports multiple AI coding environments ("harnesses"):

| Harness | Integration Directory | Mechanism |
|---------|-----------------------|-----------|
| Claude Code | `.claude-plugin/` | Native plugin marketplace; SessionStart hook injects bootstrap |
| Cursor | `.cursor-plugin/` | Agent chat integration; Cursor-specific hooks |
| OpenCode | `.opencode/` | JS plugin entry point (`superpowers.js`); auto-injects skills path |
| Codex | `.codex/` | Symlink-based skill discovery |
| Copilot CLI | (via hooks) | SessionStart hook; tool name translation in `references/` |
| Gemini CLI | `gemini-extension.json` | Extension manifest; `activate_skill` tool |

**Bootstrap flow:**
```
SessionStart hook -> Reads using-superpowers/SKILL.md -> Injects into session
                                    |
                    Skills auto-discovered from platform-specific paths
                                    |
                    Skill tool invoked when description matches task
```

### Tests (`tests/`)

Test infrastructure organized by target:

| Directory | Tests |
|-----------|-------|
| `claude-code/` | CLI-based skill verification (main test suite) |
| `brainstorm-server/` | Unit tests for the visual brainstorming server |
| `skill-triggering/` | Verifies skill activation conditions |
| `subagent-driven-dev/` | Integration tests with real projects (go-fractals, svelte-todo) |
| `opencode/` | OpenCode platform-specific tests |
| `explicit-skill-requests/` | Tests for explicit skill invocation |

**Key test utilities (in `claude-code/`):**
- `run-skill-tests.sh` — Main test orchestrator
- `test-helpers.sh` — Reusable functions: `run_claude`, `assert_contains`, `assert_not_contains`, `assert_count`, `assert_order`, `create_test_project`

**Test categories:**
- **Fast tests** (~2 min) — Verify skill loading and key requirements
- **Integration tests** (~10-30 min) — Full workflow execution with real code generation

### Version Management

Version is maintained in `package.json` and synced across manifests via `scripts/bump-version.sh` using the config in `.version-bump.json`. The version propagates to:
- `package.json` (source of truth)
- `.claude-plugin/plugin.json`
- `.claude-plugin/marketplace.json`
- `.cursor-plugin/plugin.json`
- `gemini-extension.json`

### Key Terminology

- **Harness** — An AI coding environment (Claude Code, Cursor, Codex, etc.)
- **Skill** — A reusable behavior-shaping document loaded via the Skill tool
- **Human partner** — Deliberate terminology for the user; not interchangeable with "the user" in skill content
- **CSO (Claude Search Optimization)** — Crafting skill descriptions so agents discover and invoke them reliably
- **Pressure testing** — Adversarial evaluation of skills across multiple sessions to find failure modes
