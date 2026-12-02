# JSON Resume as OfferReady uses it

OfferReady reads and writes [JSON Resume](https://jsonresume.org/schema) v1. Every file it exports opens in any JSON Resume tool. Fields it uses:

- `basics`: `name`, `label` (the headline under the name), `email`, `phone`, `url`, `summary`, `location.address` or `location.city`, `profiles[]` (`network`, `username`, `url`).
- `work[]`: `name` (company), `position`, `location`, `url`, `startDate`, `endDate` (omit for a current role), `summary`, `highlights[]`.
- `education[]`: `institution`, `area`, `studyType`, `startDate`, `endDate`, `score` (GPA).
- `skills[]`: `name` (group label such as "Languages"), `keywords[]`.
- `projects[]`: `name`, `url`, `description`, `keywords[]` (tech), `highlights[]`.
- `awards[]`, `certificates[]`, `languages[]`, `interests[]`.

Dates are `YYYY-MM` or `YYYY`.

## OfferReady extensions

Other tools ignore these.

- `work[].engagements[]`: client work nested under a consultancy, agency or freelance role. Each item has the same shape as a `work` entry (usually `name`, dates, `summary`, `url`, no `position`).
- `work[].engagementsTitle`: heading shown above the engagements, for example "Select Client Engagements".
- `meta.offerready.emphasis[]`: keywords rendered bold wherever they appear as a whole word in prose. Keep the strings themselves plain; do not write `**markdown**` into summaries or highlights.
- `meta.offerready.docType`: `"resume"` or `"cv"`.
- `meta.offerready.region`: a key from `regions.md`.
- `meta.offerready.stage`: a career stage key from `grading-rules.md`. Omit to let the grader detect it.

## Writing rules for this format

- A resume (not a CV) leads with `basics.label` and usually has no `basics.summary`. Career changers are the exception.
- Bullets go in `highlights`; a one-line description of the role or client goes in `summary`.
- Never invent numbers, tools, team sizes or outcomes. Ask the person instead.
