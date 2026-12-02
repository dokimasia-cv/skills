---
name: port-resume
description: Convert a resume or CV from PDF, Word, Markdown, LinkedIn text or plain text into a JSON Resume file OfferReady can grade and edit. Use when the user has a resume that is not yet JSON Resume, or asks to import or convert one.
---

# Port a resume to JSON Resume

1. Read the source file. For a PDF, read it directly; keep the reading order of columns (left column, then right) and do not merge text from side-by-side columns.
2. Map it to JSON Resume following `../../references/json-resume.md`:
   - Name, headline, contact details and profile links into `basics`.
   - Each role into `work[]` with `position`, `name`, dates as `YYYY-MM`, a one-line `summary` and the bullets as `highlights`.
   - Client lists under a freelance or agency role into that role's `engagements[]`, keeping the original heading in `engagementsTitle`.
   - Bold keywords inside sentences into `meta.offerready.emphasis` (plain strings in the text).
   - Skills grouped as in the source into `skills[]` with `name` and `keywords`.
   - Education, projects, awards, certificates and languages into their sections.
3. Copy text faithfully. Fix only obvious extraction damage (broken hyphenation, merged words). Do not improve wording here; that is `rewrite-bullets`.
4. Leave out anything you cannot place rather than guessing, and list it for the user.
5. Write the file (default `resume.json`), validate it with `node ../../scripts/grade.mjs resume.json` from this skill's base directory (it errors on invalid files), and offer to run `review-resume`.
6. Tell the user they can open the file in https://offerready.github.io/offerready/ to edit it with a live PDF preview and export PDF or Markdown.
