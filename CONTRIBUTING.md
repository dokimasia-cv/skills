# Contributing to the Dokimasia skills

The [org-wide guidelines](https://github.com/dokimasia-cv/.github/blob/main/CONTRIBUTING.md) apply. This repo has two kinds of content, and they're changed in different places.

- **Skill instructions** (`skills/*/SKILL.md`, `references/json-resume.md`): edit them here. Try the change with `claude --plugin-dir .` on a made-up resume, and in the PR describe what you asked and what came back.
- **The grader and its rule lists** (`scripts/grade.mjs`, `references/grading-rules.md`, `references/regions.md`): these are generated. Open the PR in [dokimasia](https://github.com/dokimasia-cv/dokimasia) instead; maintainers regenerate this repo after it merges.

Every release bumps `version` in `.claude-plugin/plugin.json`.

If you use an AI coding agent, point it at [AGENTS.md](AGENTS.md).
