# Agent guide

This repo is a Claude Code plugin: seven skills that review, tailor, rewrite and convert resumes, write cover letters, find matching jobs and prepare behavioral stories, using the Dokimasia grader. Read this before changing anything.

## Hard rules

- **Generated files are not edited here.** `scripts/grade.mjs`, `references/grading-rules.md`, `references/regions.md` and `references/research.md` come from the [dokimasia](https://github.com/dokimasia-cv/dokimasia) repo. Change the grader there, then regenerate:
  ```sh
  cd ../dokimasia && bun scripts/build-plugin.ts ../skills
  ```
- **The resume never leaves the machine.** The grader's one network call is `fits` downloading the public listings file; it sends nothing. Skills must not tell Claude to upload a resume or letter anywhere.
- **Never invent facts about the person.** The skills ask for missing numbers, dates and skills. They never make them up. Keep that in any skill you edit.
- **No real resumes** in the repo, examples or tests.

## Map

| Path | What's there |
|---|---|
| `.claude-plugin/plugin.json` | Plugin name, version, description. Bump `version` on every release. |
| `.claude-plugin/marketplace.json` | Lets `/plugin marketplace add dokimasia-cv/skills` find the plugin. |
| `skills/<name>/SKILL.md` | One skill each: `review-resume`, `rewrite-bullets`, `tailor-resume`, `write-cover-letter`, `find-jobs`, `prep-behavioral`, `port-resume`. |
| `references/` | Shared reference text the skills load: rules, regions, research, the JSON Resume fields used. |
| `scripts/grade.mjs` | The bundled CLI: grade (default), `match`, `fits`, `letter`, `skim`, `stories`, `answer`. Usage is in the README. |

## Writing a skill

- The `description` in the frontmatter decides when Claude uses the skill. Say what it does and list the phrases a user would type.
- Steps are numbered and imperative. Paths are relative to the skill's own folder (`../../scripts/grade.mjs`).
- Ask the user only for what changes the result (region, resume or CV), and give the default.
- Plain language, no em dashes, no filler.

## Checking a change

```sh
node --check scripts/grade.mjs
node -e "JSON.parse(require('fs').readFileSync('.claude-plugin/plugin.json'))"
claude --plugin-dir .    # try the skills in a real session
```
