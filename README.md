# Dokimasia skills

A Claude Code plugin that works on your resume with the same rules as the [Dokimasia](https://dokimasia.cc/) web app. Same grader, same scores, from inside your terminal.

| Skill | What it does |
|---|---|
| `review-resume` | Grades a JSON Resume for professionalism, personality, hirability and LARP, shows what a 7-second recruiter skim catches, then walks through the biggest fixes. |
| `rewrite-bullets` | Rewrites bullets as verb, result, method. It never makes up a number. If a metric is missing, it asks you. |
| `tailor-resume` | Scores your resume against a job post, then reorders, trims and rewords. It won't claim skills you don't have. |
| `write-cover-letter` | Drafts a cover letter from your resume and the job, leaves blanks for what only you know, then checks it: company named, skills backed up, no stock phrases. |
| `find-jobs` | Ranks real, current engineering listings by how well you fit, and says what each one is missing. |
| `prep-behavioral` | Turns your bullets into STAR stories for "tell me about a time" questions and checks your answers. |
| `port-resume` | Turns a PDF, Word, Markdown or plain-text resume into JSON Resume. |

The grader is one Node script, `scripts/grade.mjs` (Node 18+), built from the web app's code. It runs locally and never sends your resume anywhere. The only download is `find-jobs` fetching the public listings file. It only reads the JSON, so for layout checks on the PDF itself (columns, scanned pages, text in the header) use the web app.

## Install

```
/plugin marketplace add dokimasia-cv/skills
/plugin install dokimasia@dokimasia
```

Then just ask: "review my resume.json for the UK", "convert resume.pdf to JSON Resume", "tailor my resume to this job: <link>", "write a cover letter for this job", "what jobs do I fit?", "help me prep STAR stories".

## Run the grader yourself

```bash
node scripts/grade.mjs resume.json --region uk --type cv
node scripts/grade.mjs resume.json --json
node scripts/grade.mjs resume.json --field general --stage student   # override the guessed field and stage
node scripts/grade.mjs resume.json --job job.txt            # adds a match score
node scripts/grade.mjs match   resume.json --job job.txt --company Acme
node scripts/grade.mjs fits    resume.json --n 10           # best fits from the public listings
node scripts/grade.mjs letter  resume.json --job job.txt --draft
node scripts/grade.mjs letter  resume.json --job job.txt --letter letter.txt
node scripts/grade.mjs skim    resume.json                  # the 7-second view
node scripts/grade.mjs stories resume.json                  # STAR story ideas
node scripts/grade.mjs answer  answer.txt --theme failure --level mid
```

The grader guesses the field (software, design or general) and career stage, and prints both. Outside software, GitHub and projects stop counting and volunteer and leadership roles count instead; students can earn the project points through clubs and activities.

A job is a text file with the posting, or a JSON Resume job file. `references/research.md` lists the studies behind the rules.

## Updating

Don't edit `scripts/grade.mjs` or the generated references (`grading-rules.md`, `regions.md`, `research.md`) by hand. They're generated from the web app repo:

```bash
cd ../dokimasia && bun scripts/build-plugin.ts ../skills
```

## Activity

![Alt](https://repobeats.axiom.co/api/embed/a4530c4d903c37652621c1c0c37c3ac5de3f0720.svg "Repobeats analytics image")

## License

MIT
