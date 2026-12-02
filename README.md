# OfferReady skills

A Claude Code plugin for working on a resume with the same rules as the [OfferReady](https://offerready.github.io/offerready/) web app.

| Skill | What it does |
|---|---|
| `review-resume` | Grades a JSON Resume (professionalism, personality, hirability, LARP) and explains the biggest fixes. |
| `rewrite-bullets` | Rewrites bullets as verb + result + method without inventing numbers, and asks for missing metrics. |
| `tailor-resume` | Matches a resume against a job description and reorders, trims and rewords honestly. |
| `port-resume` | Converts a PDF, Word, Markdown or plain-text resume into JSON Resume. |

Everything runs on your machine. The grader is a single Node script (`scripts/grade.mjs`, Node 18+) built from the web app's code, so scores match. It grades the JSON only; for ATS layout checks on the PDF, use the web app.

## Install

```
/plugin marketplace add offerready/skills
/plugin install offerready@offerready
```

Then ask Claude things like "review my resume.json for the UK", "convert resume.pdf to JSON Resume" or "tailor my resume to this job: <link>".

## Run the grader directly

```bash
node scripts/grade.mjs resume.json --region uk --type cv
node scripts/grade.mjs resume.json --json
```

## Updating

`scripts/grade.mjs` and `references/grading-rules.md` and `references/regions.md` are generated from the web app repo:

```bash
cd ../offerready && bun scripts/build-plugin.ts ../skills
```

## License

MIT
