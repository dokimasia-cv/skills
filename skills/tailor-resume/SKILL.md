---
name: tailor-resume
description: Tailor a JSON Resume to a specific job description by reordering, emphasising and trimming, without adding skills the person lacks. Use when the user shares a job posting or link and wants their resume adjusted for it, or asks how well they match a role.
---

# Tailor a resume to a job

1. Get the job description (pasted text, a file, or a URL you can fetch) and the JSON Resume.
2. Pull out of the posting: required skills, nice-to-have skills, years of experience asked for, seniority, location or remote rules, and the two or three problems the team is hiring to solve.
3. Compare against the resume and report:
   - Required skills found in the resume, and where (a bullet beats a skills-list mention).
   - Required skills missing. For each, say whether the resume shows something adjacent.
   - Years and seniority fit, and location fit.
4. Propose changes, then apply them once the user agrees:
   - Reorder work highlights and projects so the most relevant come first.
   - Rewrite a few bullets to use the posting's wording **only where the experience is real** (use the `rewrite-bullets` rules).
   - Adjust `basics.label` toward the role title if it is honest.
   - Trim skills and bullets that are irrelevant to this role to keep length in check.
   - Add the posting's key terms to `meta.offerready.emphasis` if the user wants them bold.
5. Never add a skill, tool or responsibility the person does not have. If a required skill is missing, say so plainly and suggest how they could address it (a project, a course, a cover-letter line).
6. Save the tailored version as a new file (for example `resume-<company>.json`) unless the user asks to overwrite, then offer to run `review-resume` on it.
