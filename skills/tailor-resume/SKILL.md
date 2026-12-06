---
name: tailor-resume
description: Tailor a JSON Resume to a specific job description by reordering, emphasising and trimming, without adding skills the person lacks. Use when the user shares a job posting or link and wants their resume adjusted for it, or asks how well they match a role.
---

# Tailor a resume to a job

1. Get the job description (pasted text, a file, or a URL you can fetch) and the JSON Resume.
2. Save the posting as text and score the fit, from this skill's base directory:

   ```bash
   node ../../scripts/grade.mjs match <resume.json> --job <job.txt> --company "<Company>"
   ```

   It lists the required and nice-to-have skills it found, years asked, and which skills the resume shows in experience, only in the skills list, through a related skill (Bun for Node.js) or not at all. Then pull out of the posting what the script can't: required skills, nice-to-have skills, years of experience asked for, seniority, location or remote rules, and the two or three problems the team is hiring to solve.
3. Compare against the resume and report:
   - Required skills found in the resume, and where (a bullet beats a skills-list mention).
   - Required skills missing. For each, say whether the resume shows something adjacent.
   - Years and seniority fit, and location fit.
   - Skills only in the skills list: the fastest win is a bullet that shows one in use, if the user has done it.
4. Propose changes, then apply them once the user agrees:
   - Reorder work highlights and projects so the most relevant come first.
   - Rewrite a few bullets to use the posting's wording **only where the experience is real** (use the `rewrite-bullets` rules).
   - Adjust `basics.label` toward the role title if it is honest.
   - Trim skills and bullets that are irrelevant to this role to keep length in check.
   - Add the posting's key terms to `meta.dokimasia.emphasis` if the user wants them bold.
5. Never add a skill, tool or responsibility the person does not have. If a required skill is missing, say so plainly and suggest how they could address it (a project, a course, a cover-letter line). Re-run `match` after the edits to show the change, and offer `write-cover-letter` for the same job.
6. Save the tailored version as a new file (for example `resume-<company>.json`) unless the user asks to overwrite, then offer to run `review-resume` on it.
