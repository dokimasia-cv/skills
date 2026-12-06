# Dokimasia grading rules

Generated from dokimasia-cv/dokimasia. Point values are starting weights; findings in the app quote the line that caused them.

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
- **No icon-font glyphs** (`icon-glyphs`): Icon fonts put private-use characters in the text layer. A parser reads them as junk next to your phone number and email. Points: icon-glyphs -3. Source: Research: ATS Internals.
- **Standard heading names** (`odd-heading`): Parsers file content by heading. Under a heading they do not know, the content lands in the previous section or is dropped. Points: odd-heading -2, odd-heading-cap -4. Source: Research: ATS Internals.

## professionalism

- **Email address** (`email`): An address on your own domain signals care; joke handles and dated providers cost credibility. Points: email-missing -15, email-handle -10, email-legacy -5, email-own-domain +10, email-matches-site +5, email-syntax -8, email-school -2.
- **Contact details** (`contact`): Recruiters need a way to reach you and somewhere to look. Points: contact-margin -10.
- **Real links** (`placeholder-link`): Template placeholders left in links look careless. Points: placeholder-link -5.
- **Dialable phone number** (`phone-format`): E.164 allows at most 15 digits, and a number with letters or too few digits cannot be dialled. US and Canadian numbers have 10 digits. Points: phone-format -3.
- **Links that work** (`links`): A recruiter clicks at most once. A broken, duplicated or insecure link wastes that click. Points: links +5.
- **Profile links point at you** (`profile-shape`): A LinkedIn link should be linkedin.com/in/name and a GitHub link github.com/name. Anything else lands on a login page or someone else's profile. Points: profile-shape -2.
- **City, not street address** (`street-address`): A full street address adds nothing a recruiter needs and exposes where you live. City and country are enough; some regions still expect more. Points: street-address -3. Source: Research: Grading Evidence (region norms).
- **Photo matches region** (`photo-rule`): Photos are expected in German and French CVs and a liability in US, UK, Australian and Singapore applications. Source: Research: Grading Evidence (region norms).
- **Personal data** (`personal-data`): Where employers cannot legally ask, including it invites bias and looks out of touch. Points: personal-data -8. Source: Research: Grading Evidence (region norms).
- **Length fits stage and region** (`length`): US early-career resumes are expected on one page; longer only with 10+ years. Points: length -5, length-words -5. Source: Research: Grading Evidence (region norms).
- **One date style** (`date-mixed`): Mixed date formats read as copy-pasted. Points: date-mixed -3. Source: Research: Grading Evidence.
- **Readable dates** (`date-format`): A date that is not year or year-month cannot be sorted or checked, by this grader or by an ATS. Points: date-format -2, date-format-cap -6. Source: Research: Grading Evidence.
- **End after start** (`date-order`): An end date before the start date is a typo a recruiter will notice in the first scan. Points: date-order -4, date-order-cap -8. Source: Ladders eye-tracking (2018).
- **No future start dates** (`date-future`): A job that starts in the future has not happened yet. Label it 'incoming' or leave it off. Points: date-future -3. Source: Research: Grading Evidence.
- **Newest first** (`chronology`): Recruiters read the top entry as your current level. Reverse-chronological order is the convention in every region covered. Points: chronology -3. Source: Ladders eye-tracking (2018).
- **No I/me/my** (`first-person`): Resume bullets start with the verb; pronouns waste the first word. Points: first-person -5. Source: Research: Static Text Heuristics.
- **Active voice** (`passive`): Passive bullets hide who did the work. Points: passive -1, passive-cap -4. Source: Research: Static Text Heuristics.
- **Consistent tense** (`tense`): Past tense for finished roles, present for the current one. Past tense in a current role is left alone: finished work there is normally written that way. Points: tense-mixed -3. Source: Research: Static Text Heuristics.
- **Spelling** (`spelling`): Typos are the fastest way to lose a careful reader. Points: spelling-variant -2. Source: Research: Static Text Heuristics.
- **One spelling variant** (`spelling-variant`): Mixing US and UK spelling looks unedited. Points: spelling-variant -2. Source: Research: Static Text Heuristics.
- **Reading level (info)** (`reading-level`): Flesch-Kincaid is built for prose, not bullets, so this is shown for interest only. Source: Research: Static Text Heuristics.
- **Bullet punctuation** (`trailing-period`): Some bullets ending in a period and others not is the most visible consistency slip on a page. Points: trailing-period -2. Source: Research: Static Text Heuristics.
- **No repeated bullets** (`duplicate-bullet`): The same bullet under two roles reads as copy-paste and wastes a line. Points: duplicate-bullet -3, duplicate-bullet-cap -6. Source: Research: Static Text Heuristics.
- **Grades** (`gpa`): Show grades only when they help: students and new grads with 3.5+ of 4, a First or 2:1, 7.5+ of 10 or 75%+. After a first job nobody reads them. Points: gpa -3, gpa-stale -1, gpa-strong +2. Source: Research: Grading Evidence.
- **No self-rated levels** (`skill-levels`): 'Python: 4/5' is a self-assessment nobody can check, and readers discount it. Show the level through what you built. Source: Research: Grading Evidence.
- **Skills worth the space** (`trivial-skill`): Word, email and web browsing are assumed of every applicant. Listing them suggests there was nothing stronger to list. Points: trivial-skill -1, trivial-skill-cap -3. Source: Research: Grading Evidence.
- **Tech names spelled right** (`skill-casing`): 'Javascript' and 'Github' are small tells that someone has not spent much time around the tool. The canonical names are JavaScript and GitHub. Points: skill-casing -1, skill-casing-cap -3. Source: Research: Grading Evidence.
- **Each skill once** (`skill-duplicate`): A skill listed twice pads the list and looks unedited. Points: skill-duplicate -1. Source: Research: Grading Evidence.
- **Strongest section first** (`section-order`): The top third of page one gets most of the reading time. With real work history, experience goes above education; students lead with education. Points: section-order -2. Source: Ladders eye-tracking (2018).
- **Length in words** (`word-count`): Without a PDF the page count is unknown, so length is judged by words: about 650 fit a dense page. Under 60 words leaves a reader nothing to go on. Source: Research: Grading Evidence.
- **Core sections present** (`sections`): Readers look for skills and education by heading. From a PDF this is scored under ATS instead. Source: Research: ATS Internals.
- **No empty entries** (`empty-entry`): An entry with no title or organisation is a leftover from a template or a parsing slip, and it renders as a blank line. Points: empty-entry -2, empty-entry-cap -4. Source: Research: Grading Evidence.
- **Drop high school** (`high-school`): Once a degree is listed, high school adds a line and no information. Points: high-school -2. Source: Research: Grading Evidence.
- **Job titles capitalised alike** (`title-case`): 'Software Engineer' in one entry and 'software engineer' in the next looks unedited. Titles are scanned first, so the slip is seen. Points: title-case -2. Source: Ladders eye-tracking (2018).
- **Locations written alike** (`location-format`): 'Austin, TX' beside 'Seattle, Washington' or a bare 'Boston' is a small slip that a careful reader counts. Points: location-format -1. Source: Research: Static Text Heuristics.
- **Plain characters** (`odd-chars`): Zero-width characters, ligatures and icon glyphs come along when text is copied from a PDF or a design tool. They break search and keyword matching. Points: odd-chars -1. Source: Research: ATS Internals.
- **Certs still current** (`cert-expired`): Many certs lapse unless renewed (CompTIA and ISC2 every 3 years, AWS every 3, GitHub every 2). A lapsed cert listed as held reads as careless or misleading, and a posting that requires it is not met. Points: cert-expired -2, cert-expired-cap -4. Source: Research: Certifications.
- **Certs name the issuer and date** (`cert-undated`): A reader checks a cert by issuer and year, and a date shows whether it is current. Without them a cert is hard to believe. Points: cert-undated -1, cert-undated-cap -3. Source: Research: Certifications.
- **Certs in progress have a date** (`cert-in-progress`): "In progress" with no exam date can mean years away. A target month tells the reader it is real. Points: cert-in-progress -1. Source: Research: Certifications.
- **Required certs near the top** (`cert-buried`): Early in a career a licence or required cert is often the strongest thing on the page, and postings that require one are screened for it first. Points: cert-buried 0. Source: Deming et al. (2016).

## flag

- **Overlapping roles** (`overlap`): Two full-time roles at once invite a question. Say which one was part-time, contract or a side business.
- **Several current roles** (`multi-present`): Three or more roles marked present usually means an end date is missing.
- **Plausible timeline** (`timeline`): Dates far outside a working life, or one degree that runs for a decade, are almost always typos.
- **Founder figures** (`founder-no-figures`): Recruiters will ask about revenue, users or clients.
- **Employment gaps** (`gap`): Gaps over 6 months get asked about; have the answer ready. Time in education counts as explained.
- **Scanned PDF** (`scanned`): Nothing could be read.
- **Personal data** (`personal-data-flag`): Shown everywhere so you can decide per application.
- **Photo** (`photo-neutral`): Photo norms vary in this region.
- **Overused phrasing** (`ai-tell`): Several stock phrases plus uniform bullets read as template text. Never scored: false positives are common. Source: Research: Static Text Heuristics.
- **Hidden text** (`hidden-text-flag`): Integrity: hidden keywords are spotted and held against you.

## hirability

- **Bullet length** (`bullet-length`): Under 6 words says nothing; over 40 words runs past three lines and gets skipped. Points: bullet-length -1, bullet-length-cap -4. Source: Research: Static Text Heuristics.
- **Verbs, not -ing forms** (`gerund-opener`): 'Developing features' in a finished role reads as a duty list. The past-tense verb says it got done. Points: gerund-opener -1, gerund-opener-cap -3. Source: Research: Static Text Heuristics.
- **Bullets per role** (`bullets-per-role`): Recent roles carry the weight: one bullet undersells them, more than seven buries the best one, and old roles need the fewest. Source: Gergely Orosz, The Tech Resume Inside Out.
- **Has experience** (`no-work`): Recruiters scan titles and dates first. Points: no-work -10, no-work-hire -10. Source: Ladders eye-tracking (2018).
- **Impact bullets (XYZ)** (`xyz`): Accomplished X, measured by Y, by doing Z. A number plus how you got it beats a number alone. Points: xyz +4. Source: Laszlo Bock, XYZ formula (2014).
- **Revenue, users, clients** (`real-figures`): Real figures are checkable and rare, more so early in a career. Points: real-figures +5, real-figures-cap +15. Source: Research: Grading Evidence.
- **Strong openers** (`verbs`): Bullets that start with what you did read faster than ones that start with a duty. Source: Research: Static Text Heuristics.
- **Shipped work** (`live-links`): A live link is proof. Points: live-links +5. Source: Research: Grading Evidence.
- **Skills** (`skills-listed`): Hard skills count for more than soft skills, about three to one.
- **Title fits experience** (`seniority`): A senior title with under 3 years reads as inflated. Points: seniority -10. Source: Research: Grading Evidence.
- **Beyond tutorials** (`tutorial-clone`): Clone projects with no users or scale look like coursework. Points: tutorial-clone -3. Source: Research: Grading Evidence.
- **Scope at seniority** (`scope`): Experienced candidates are judged on scope: team size, systems owned, people led. Points: scope-missing -5. Source: Gergely Orosz, The Tech Resume Inside Out.
- **Skills section matches the work** (`missing-skill`): Recruiters and keyword filters read the skills section first. A tool you describe using in a bullet should be listed there too. A tip only: no points. Source: Research: Grading Evidence.
- **Projects name their stack** (`project-no-tech`): A project is evidence for a skill only when it says what it was built with. Points: project-no-tech -1, project-no-tech-cap -3. Source: Research: Grading Evidence.

## personality

- **Varied verbs** (`repeated-verb`): Starting every bullet with the same verb reads as a template. Points: repeated-verb -3. Source: Research: Static Text Heuristics.
- **No filler words** (`filler`): 'Successfully', 'utilized' and 'in order to' add length and no information. Cutting them makes room for the result. Points: filler -1, filler-cap -4. Source: Research: Static Text Heuristics.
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
- **Believable numbers** (`implausible-metric`): Nothing can be cut by more than 100%, and a 1000% gain or a 100x multiple needs a baseline to be believed. One such figure makes a reader doubt the rest. Points: implausible-metric +4, implausible-metric-cap +8. Source: Research: Grading Evidence.
- **Numbers that differ** (`metric-reused`): The same percentage in three or more bullets looks estimated, not measured. Points: metric-reused +2, metric-reused-cap +4. Source: Research: Grading Evidence.

## Career stages

- `student`: Student
- `new-grad`: New grad
- `early`: Early career
- `changer`: Career changer
- `founder`: Founder / self-employed
- `experienced`: Experienced (8+ years)
