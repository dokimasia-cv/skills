---
name: review-resume
description: Grade a JSON Resume with the OfferReady rules and explain what to fix. Use when the user asks to review, grade, score, critique or check a resume or CV, or asks how it would do with recruiters or an ATS.
---

# Review a resume

1. Find the resume. It should be a JSON Resume file. If the user only has a PDF, Word file or Markdown, run the `port-resume` skill first.
2. Ask only if unknown and it matters: the target region (default `us`) and whether it is a resume or a CV (default `resume`). See `../../references/regions.md` for region keys.
3. Run the grader from this skill's base directory:

   ```bash
   node ../../scripts/grade.mjs <resume.json> --region <key> --type resume
   ```

   Add `--json` for machine-readable output. The grader needs Node 18+. It cannot check ATS layout (columns, hidden text, photos), because it only sees JSON; for that, point the user to https://offerready.github.io/offerready/ with the PDF.

4. Report back:
   - The four scores (LARP is lower-is-better: it measures inflation and unbacked claims).
   - The three to five changes that would move the scores most, each quoting the line it is about.
   - Flags, worded as things a recruiter might ask about, not accusations.
5. Read `../../references/grading-rules.md` when you need to explain why a rule exists.
6. Offer to apply fixes. When you edit the file, keep it valid JSON Resume (`../../references/json-resume.md`) and re-run the grader to show the new scores.

Do not invent numbers or achievements to raise a score. Where a bullet lacks a metric, ask the user for it.
