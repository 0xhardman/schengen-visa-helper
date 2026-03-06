# Phase 6: Pre-Submission Review

## Goal

Perform a consular-officer-style review of all materials. Output `PRECHECK.md` for the user to track and resolve issues.

## Review Steps

### 1. Completeness Scan

Read `checklist.md` and check `material/` folder. For each checklist item, verify a file exists.

### 2. Content Verification

Read PDF contents to verify consistency across documents:
- **Name consistency** - Same spelling across passport, form guide, bookings, bank statement, insurance, employment cert
- **Date alignment** - Flight dates match form arrival/departure fields; hotels cover every night; insurance covers full period
- **Passport validity** - Valid 3+ months after Schengen departure; check consulate-specific rules in `checklist.md`
- **Financial match** - Explanation letter amounts match bank statement
- **Employment match** - Occupation consistent across form, letter, work certificate
- **Route logic** - City sequence in itinerary matches flights + hotels

### 3. Red Flag Check

- Low income vs trip cost
- Large unexplained bank deposits
- Accommodation date gaps
- Weak home ties (assess based on `user-profile.md`)
- Insurance coverage insufficient (check `checklist.md` for minimum amount)
- Unrealistic itinerary
- Non-standard employment without adequate explanation

## Output: PRECHECK.md

Write to `<country>/PRECHECK.md`:

```markdown
# Schengen Visa Pre-Check Report

> Country: [country] | Date: [today] | Applicant: [name]

## Completeness

| # | Document | Status | File | Notes |
|---|----------|--------|------|-------|
| [N] | [from checklist] | Present/Missing/N/A | [filename] | [details] |
| ... | ... | ... | ... | ... |

## Issues

### CRITICAL
Issues that will likely cause rejection.
- [ ] **[N] [Issue]** - [How to resolve]

### WARNING
Issues that may cause questions or delays.
- [ ] **[N] [Issue]** - [How to resolve]

### SUGGESTION
Would strengthen the application.
- [ ] **[N] [Issue]** - [How to resolve]

## Resolution Plan

### Via Explanation Letter
Add/update sections in `Explanation Letter.md`:
1. [Topic] - [What to explain]

### New Documents to Obtain
1. [Document] - [How to get it]

### Edits to Existing Materials
1. [File] - [What to change]
```

## Principles

- Every issue is a `- [ ]` checkbox for tracking
- Issues resolvable via Explanation Letter say so explicitly
- Resolution Plan groups by method
- Be specific: cite exact dates, amounts, file names
- Defer to `checklist.md` for what's required - don't invent requirements
