---
name: review-resume
description: Grade a JSON Resume with the Dokimasia rules and explain what to fix. Use when the user asks to review, grade, score, critique or check a resume or CV, or asks how it would do with recruiters or an ATS.
---

# Review a resume

1. Find the resume. It should be a JSON Resume file. If the user only has a PDF, Word file or Markdown, run the `port-resume` skill first.
2. Ask only if unknown and it matters: the target region (default `us`) and whether it is a resume or a CV (default `resume`). See `../../references/regions.md` for region keys. The grader guesses the field (`software`, `design`, `general`) and career stage from the titles and dates and prints both on its first line. If either is wrong, pass `--field` or `--stage` (see the Fields and Career stages sections of `../../references/grading-rules.md`). Outside software, GitHub, projects and live links stop counting, and volunteer and leadership roles count instead.
3. Run the grader from this skill's base directory:

   ```bash
   node ../../scripts/grade.mjs <resume.json> --region <key> --type resume [--field general] [--stage student]
   ```

   Add `--json` for machine-readable output. The grader needs Node 18+. It cannot check ATS layout (columns, hidden text, photos), because it only sees JSON; for that, point the user to https://dokimasia.cc/ with the PDF.

4. Report back:
   - The four scores, plus match if the user gave a job (`--job <file>`) (LARP is lower-is-better: it measures inflation and unbacked claims).
   - The three to five changes that would move the scores most, each quoting the line it is about.
   - Flags, worded as things a recruiter might ask about, not accusations.
5. Show what a recruiter's first skim catches (about 7 seconds: name, the two latest titles and companies with dates, education):

   ```bash
   node ../../scripts/grade.mjs skim <resume.json>
   ```

   Mention anything that skim gets wrong, like a missing title or dates.
6. Read `../../references/grading-rules.md` when you need to explain why a rule exists, and `../../references/research.md` for the study behind it. Cite a study only for what its finding says.
7. Offer to apply fixes. `--fix out.json` applies the mechanical ones (dates, casing, punctuation, order, links) and grades the result. When you edit the file, keep it valid JSON Resume (`../../references/json-resume.md`) and re-run the grader to show the new scores.

For a student, clubs, volunteering, sports and informal work (babysitting, tutoring, a family business) are real experience: list each with the role held. Credit the role, never the activity's prestige.

Do not invent numbers or achievements to raise a score. Where a bullet lacks a metric, ask the user for it.
