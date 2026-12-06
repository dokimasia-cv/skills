---
name: find-jobs
description: Rank real, current engineering job listings by how well a JSON Resume fits them, and say what each one is missing. Use when the user asks what jobs they fit, which roles to apply for, for best matches, or for openings that suit their resume.
---

# Find the jobs a resume fits

1. Get the JSON Resume (run `port-resume` first if needed).
2. Run from this skill's base directory:

   ```bash
   node ../../scripts/grade.mjs fits <resume.json> --n 10
   ```

   This downloads Dokimasia's public snapshot of listings (https://dokimasia.cc/data/listings.json, refreshed weekly from public Greenhouse, Ashby and Lever boards) and scores each one on the machine. The resume is never sent anywhere. Offline, or to pin a snapshot, pass `--listings <file>`.
3. Report the top matches: score, title, company, location, link, and the gap line for each ("missing X", "only in your skills list: Y", the level gap).
4. Point out patterns across the list: a skill that keeps showing as "only in your skills list" is worth a bullet that shows it in use; a skill missing everywhere is worth learning or a project.
5. When the user picks one, save the posting's text and hand off to `tailor-resume` and `write-cover-letter` with it.

Scores weigh required skills (half), years, level, and nice-to-haves. Listings with fewer than two required skills are left out, since there is nothing to measure.
