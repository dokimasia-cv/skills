# OfferReady grading rules

Generated from offerready/offerready. Point values are starting weights; findings in the app quote the line that caused them.

Bases: ATS 100, professionalism 60, personality 40, hirability 40, LARP 0 (lower is better). Scores clamp to 0..100. Flags never change a score.

## ats

- **Selectable text** (`image-only`): Scanned or image-only PDFs read as blank to every parser. Points: image-only -60. Source: Research: ATS Internals.
- **Single column** (`columns`): Multi-column layouts are the most common parse failure. Points: columns -20. Source: Research: ATS Internals.
- **Contact outside header/footer** (`contact-margin`): Some parsers skip the page header and footer zones. Points: contact-margin -10. Source: Research: ATS Internals.
- **Page count** (`pages`): Very long files get truncated or skimmed. Points: pages -5. Source: Research: ATS Internals.
- **No images** (`photo`): Images can confuse parsers. Points: photo -5, photo-avoid -8, photo-expected -8. Source: Research: ATS Internals.
- **No hidden text** (`hidden-text`): Tiny or off-page text is a known keyword-stuffing trick and recruiters treat it as dishonest. Points: hidden-text -15. Source: Research: Grading Evidence.
- **No skill graphics** (`skill-graphics`): Bars and dots carry no text, so a parser reads nothing. Points: skill-graphics -5. Source: Research: ATS Internals.
- **Standard sections** (`sections-found`): Parsers look for standard headings like Experience, Education, Skills. Source: Research: ATS Internals.

## professionalism

- **Email address** (`email`): An address on your own domain signals care; joke handles and dated providers cost credibility. Points: email-missing -15, email-handle -10, email-legacy -5, email-own-domain +10, email-matches-site +5.
- **Contact details** (`contact`): Recruiters need a way to reach you and somewhere to look. Points: contact-margin -10.
- **Real links** (`placeholder-link`): Template placeholders left in links look careless. Points: placeholder-link -5.
- **Photo matches region** (`photo-rule`): Photos are expected in German and French CVs and a liability in US, UK, Australian and Singapore applications. Source: Research: Grading Evidence (region norms).
- **Personal data** (`personal-data`): Where employers cannot legally ask, including it invites bias and looks out of touch. Points: personal-data -8. Source: Research: Grading Evidence (region norms).
- **Length fits stage and region** (`length`): US early-career resumes are expected on one page; longer only with 10+ years. Points: length -5. Source: Research: Grading Evidence (region norms).
- **One date style** (`date-mixed`): Mixed date formats read as copy-pasted. Points: date-mixed -3. Source: Research: Grading Evidence.
- **No I/me/my** (`first-person`): Resume bullets start with the verb; pronouns waste the first word. Points: first-person -5. Source: Research: Static Text Heuristics.
- **Active voice** (`passive`): Passive bullets hide who did the work. Points: passive -1, passive-cap -4. Source: Research: Static Text Heuristics.
- **Consistent tense** (`tense`): Past tense for finished roles, present for the current one. Points: tense-mixed -3. Source: Research: Static Text Heuristics.
- **Spelling** (`spelling`): Typos are the fastest way to lose a careful reader. Points: spelling-variant -2. Source: Research: Static Text Heuristics.
- **One spelling variant** (`spelling-variant`): Mixing US and UK spelling looks unedited. Points: spelling-variant -2. Source: Research: Static Text Heuristics.
- **Reading level (info)** (`reading-level`): Flesch-Kincaid is built for prose, not bullets, so this is shown for interest only. Source: Research: Static Text Heuristics.
- **GPA** (`gpa`): Show GPA only when it helps: students and new grads with 3.5+. Points: gpa -3, gpa-strong +2. Source: Research: Grading Evidence.

## hirability

- **Bullet length** (`bullet-length`): Under 6 words says nothing; over 40 words gets skipped. Points: bullet-length -1, bullet-length-cap -4. Source: Research: Static Text Heuristics.
- **Has experience** (`no-work`): Recruiters scan titles and dates first. Points: no-work -10, no-work-hire -10. Source: Ladders eye-tracking (2018).
- **Impact bullets (XYZ)** (`xyz`): Accomplished X, measured by Y, by doing Z. A number plus how you got it beats a number alone. Points: xyz +4. Source: Laszlo Bock, XYZ formula (2014).
- **Revenue, users, clients** (`real-figures`): Real figures are checkable and rare, more so early in a career. Points: real-figures +5, real-figures-cap +15. Source: Research: Grading Evidence.
- **Strong openers** (`verbs`): Bullets that start with what you did read faster than ones that start with a duty. Source: Research: Static Text Heuristics.
- **Shipped work** (`live-links`): A live link is proof. Points: live-links +5. Source: Research: Grading Evidence.
- **Skills** (`skills-listed`): Hard skills count for more than soft skills, about three to one.
- **Title fits experience** (`seniority`): A senior title with under 3 years reads as inflated. Points: seniority -10. Source: Research: Grading Evidence.
- **Beyond tutorials** (`tutorial-clone`): Clone projects with no users or scale look like coursework. Points: tutorial-clone -3. Source: Research: Grading Evidence.
- **Scope at seniority** (`scope`): Experienced candidates are judged on scope: team size, systems owned, people led. Points: scope-missing -5. Source: Gergely Orosz, The Tech Resume Inside Out.

## personality

- **Varied verbs** (`repeated-verb`): Starting every bullet with the same verb reads as a template. Points: repeated-verb -3. Source: Research: Static Text Heuristics.
- **Summary fits the document** (`summary`): A one-page resume says who you are in the headline; a summary paragraph belongs on a CV, or on a resume for a career change. Points: summary-missing -5, summary +10, summary-concrete +15, summary-buzz -4, summary-resume -3.
- **Headline, projects, links** (`identity`): Named, clickable work makes you memorable.
- **Soft skills shown, not listed** (`soft-standalone`): Adjectives like 'team player' in a list carry no evidence; show them in a bullet instead. Points: soft-standalone -2, soft-standalone-cap -8. Source: Research: Grading Evidence.

## larp

- **Skill count** (`skill-count`): Nobody is fluent in 40 tools. Long lists dilute the ones that matter. Points: skill-count +1, skill-count-cap +40. Source: Research: Grading Evidence.
- **Expert in everything** (`expert-everything`): Self-rated expertise on many skills is a known inflation tell. Points: expert-everything +10. Source: Research: Grading Evidence.
- **Skills backed by experience** (`unused-skills`): A skill that never appears in a job or project is a claim with no evidence. Source: Research: Grading Evidence.
- **Title backed by skills** (`title-mismatch`): Claiming a specialty with none of its tools anywhere is the clearest LARP signal. Points: title-mismatch +15.
- **Years vs tool age** (`tool-age`): Ten years of a tool released three years ago is not possible. Points: tool-age +15.
- **Vague impact** (`vague`): 'Significantly improved' with no number reads as filler. Points: vague +2, vague-cap +10. Source: Research: Static Text Heuristics.
- **Numbers with context** (`no-baseline`): 'Improved performance by 40%' with no baseline or timeframe cannot be judged. Points: no-baseline +1, no-baseline-cap +5. Source: Research: Grading Evidence.
- **Hard over soft** (`soft-heavy`): More soft skills than hard skills on a technical resume reads as padding. Points: soft-heavy +10.
- **Focused skills** (`scattered`): Five unrelated specialties at once is rarely real depth. Points: scattered +8.
- **Senior title, senior scope** (`title-scope`): Lead/Senior with under 2 years in the role and no scope words looks inflated. Points: title-scope +10. Source: Research: Grading Evidence.
- **Checkable founder claims** (`founder-entity`): Recruiters verify founder claims through a company name, domain or named clients. Specifics help; vagueness hurts. Points: founder-entity +12. Source: Research: Grading Evidence.

## flag

- **Founder figures** (`founder-no-figures`): Recruiters will ask about revenue, users or clients.
- **Employment gaps** (`gap`): Gaps over 6 months get asked about; have the answer ready.
- **Scanned PDF** (`scanned`): Nothing could be read.
- **Personal data** (`personal-data-flag`): Shown everywhere so you can decide per application.
- **Photo** (`photo-neutral`): Photo norms vary in this region.
- **Overused phrasing** (`ai-tell`): Several stock phrases plus uniform bullets read as template text. Never scored: false positives are common. Source: Research: Static Text Heuristics.
- **Hidden text** (`hidden-text-flag`): Integrity: hidden keywords are spotted and held against you.

## Career stages

- `student`: Student
- `new-grad`: New grad
- `early`: Early career
- `changer`: Career changer
- `founder`: Founder / self-employed
- `experienced`: Experienced (8+ years)
