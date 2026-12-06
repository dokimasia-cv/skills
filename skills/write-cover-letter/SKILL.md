---
name: write-cover-letter
description: Draft and check a cover letter for one job, built only from facts on the person's JSON Resume. Use when the user asks for a cover letter, a motivation letter, an application letter or a "why this company" note, or wants an existing letter reviewed against a job post.
---

# Write a cover letter

The letter is for one job. Everything in it comes from the resume or from the user. Never invent a reason, a result or a skill.

1. Get the JSON Resume (run `port-resume` first if it is a PDF or Word file) and the job: pasted text saved to a file, a URL you fetch and save as text, or a JSON Resume job file. Ask for the hiring manager's name only if the user knows it; it is optional.
2. Check the fit first, from this skill's base directory:

   ```bash
   node ../../scripts/grade.mjs match <resume.json> --job <job.txt> --company "<Company>"
   ```

   Note which required skills the resume shows in experience, which only in the skills list, and which are missing. A related skill counts in part and is named as such (Bun for Node.js).
3. Get a skeleton:

   ```bash
   node ../../scripts/grade.mjs letter <resume.json> --job <job.txt> --company "<Company>" --draft [--manager "Jane Doe"]
   ```

   It names the role and company, pairs two or three required skills with the bullet that proves each, and leaves `[blanks]` for what only the user knows.
4. Fill the blanks with the user. Ask them, in one message:
   - Why this company or team, in one specific line (a product, a problem, something they read). Don't write it for them.
   - Anything the resume can't say: relocation, a referral, a gap, a career change.
5. Write the letter: three or four short paragraphs, 250 to 400 words. Open with the role and why this team. Middle: the strongest proof, each with its number from the resume. Close: ask for a conversation. Use the post's words for skills only where the resume backs them.
6. Save it as text (for example `cover-letter-<company>.txt`) and grade it:

   ```bash
   node ../../scripts/grade.mjs letter <resume.json> --job <job.txt> --company "<Company>" --letter cover-letter-<company>.txt
   ```

   Fix what it flags: blanks left in, company or role not named, skills claimed that the resume never shows, no numbers, stock openers ("I am writing to apply", "To whom it may concern"), filler words, pasting the resume word for word, too many sentences starting with "I", no ask at the end. Re-run until nothing large is left.
7. For a PDF with the same header and look as the resume, point the user to the letter tab at https://dokimasia.cc/ (it runs in the browser and uploads nothing).

If a required skill is missing, don't paper over it. Leave it out, or let the user say in their own words how they are closing the gap.
