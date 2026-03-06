# Phase 4: Explanation Letter (if needed)

## Goal

Determine if an Explanation Letter is needed based on the user's situation (read `user-profile.md` and collected materials), and if so, draft it in Markdown.

## When is it Needed?

Two main triggers:

### 1. Missing Materials
User cannot provide a required document, or the document they have is weak/meaningless:
- Cannot provide a business license (employer doesn't have one, or freelance)
- No employment certificate (between jobs, freelance, non-standard work)
- Bank statement exists but balance is low relative to trip cost
- Any checklist item marked as unavailable

### 2. Anomalies Detected
Something in the materials raises questions that can be proactively addressed:
- Large unexplained deposits in bank statement
- Employment type doesn't match income level
- Gaps in employment history
- First-time Schengen applicant with weak home ties (young, single, no property)
- Complex travel route that may look suspicious without context
- Income from non-obvious sources

### Not Needed
- All checklist items provided with strong, consistent documents
- Standard employed applicant with clear salary, employer letter, business license
- Strong travel history with previous Schengen visas

## Structure

Draft as `<country>/Explanation Letter.md`. Typical sections:

### 1. Occupation & Income
- Current position, employer, how long
- Why no business license (if applicable)
- Income sources and amounts
- Reference to bank statement as evidence

### 2. Financial Capacity
- Current bank balance
- Trip budget breakdown
- Conclusion: balance is sufficient, no external support needed

### 3. Ties to Home Country
- Family situation
- Property ownership
- Career / ongoing work commitments
- All finances are domestic

### 4. Travel Purpose
- Specific cities and what to see
- Travel companions (if any)
- Previous travel history showing pattern of compliance

### 5. Closing
- Confirm will abide by visa terms and return on schedule
- Applicant name, phone, date

## Writing Guidelines

- Address to "Dear Visa Officer of the [Country] Embassy/Consulate in [User's country]"
- Be factual and specific (exact amounts, dates, addresses)
- Don't over-explain or sound defensive - keep it professional
- Reference specific documents that support each claim
- Keep it to 1-2 pages
- Write in English (or the consulate's accepted language per checklist)

## Output

Save as `<country>/Explanation Letter.md`. When finalized, convert to PDF and save as `material/[N]-explanation-letter.pdf` (N = the checklist item number for employment/supplementary docs).
