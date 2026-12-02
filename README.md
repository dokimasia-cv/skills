# OfferReady skills

A Claude Code plugin that works on your resume with the same rules as the [OfferReady](https://offerready.github.io/offerready/) web app. Same grader, same scores, from inside your terminal.

| Skill | What it does |
|---|---|
| `review-resume` | Grades a JSON Resume for professionalism, personality, hirability and LARP, then walks through the biggest fixes. |
| `rewrite-bullets` | Rewrites bullets as verb, result, method. It never makes up a number. If a metric is missing, it asks you. |
| `tailor-resume` | Holds your resume up against a job description, then reorders, trims and rewords. It won't claim skills you don't have. |
| `port-resume` | Turns a PDF, Word, Markdown or plain-text resume into JSON Resume. |

The grader is one Node script, `scripts/grade.mjs` (Node 18+), built from the web app's code. It runs locally and sends nothing anywhere. It only reads the JSON, so for layout checks on the PDF itself (columns, scanned pages, text in the header) use the web app.

## Install

```
/plugin marketplace add offerready/skills
/plugin install offerready@offerready
```

Then just ask: "review my resume.json for the UK", "convert resume.pdf to JSON Resume", "tailor my resume to this job: <link>".

## Run the grader yourself

```bash
node scripts/grade.mjs resume.json --region uk --type cv
node scripts/grade.mjs resume.json --json
```

## Updating

Don't edit `scripts/grade.mjs`, `references/grading-rules.md` or `references/regions.md` by hand. They're generated from the web app repo:

```bash
cd ../offerready && bun scripts/build-plugin.ts ../skills
```

## Activity

![Alt](https://repobeats.axiom.co/api/embed/6733e83c232a765f091c2d463bda126fabe89454.svg "Repobeats analytics image")

## License

MIT
