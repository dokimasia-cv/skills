---
name: prep-behavioral
description: Turn resume bullets into STAR stories for behavioral interviews ("tell me about a time...") and check answers. Use when the user is preparing for an interview, behavioral or culture-fit round, or asks for STAR stories from their resume.
---

# Prepare behavioral stories

1. Get the JSON Resume and, if there is one, the job post (it tells you which themes the team cares about).
2. Find the bullets most likely to hold a story, from this skill's base directory:

   ```bash
   node ../../scripts/grade.mjs stories <resume.json>
   ```

   Each idea comes with the themes it could answer (conflict, failure, deadline, ambiguity, ownership, impact, influence, feedback) and a first split into action and result.
3. Pick five or six that together cover the most themes. Prefer stories with a number and with the user's own decisions in them.
4. For each, ask the user for what the bullet doesn't say, then write it as STAR:
   - **Situation:** where, when, what was at stake. Two sentences.
   - **Task:** what they were responsible for.
   - **Action:** what they did, in order. Most of the answer. Say "I", not "we".
   - **Result:** how it turned out, with the number from the resume.
   - **Learning:** what they do differently since.
   Never add details the user didn't give.
5. Map stories to common questions so each question has at least one answer, and flag themes with no story (often conflict and failure).
6. Have the user type an answer the way they would say it, save it, and check it:

   ```bash
   node ../../scripts/grade.mjs answer <answer.txt> --theme <conflict|failure|deadline|ambiguity|ownership|impact|influence|feedback|motivation> --level <"new grad"|mid|senior|staff>
   ```

   It checks spoken length (two to three minutes is the target), "I" over "we", a result with a number, and a learning. Work through what it flags with the user, in their words.

The web app's behavioral page (https://dokimasia.cc/behavioral/) does the same in the browser and keeps the stories there.
