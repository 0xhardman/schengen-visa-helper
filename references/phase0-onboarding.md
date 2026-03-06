# Phase 0: Onboarding

## Goal

Collect the user's basic situation and two essential reference documents before any preparation begins.

## Step 1: User Situation

Ask the user to briefly describe:

1. **Nationality** - Which country's passport do they hold?
2. **Residence** - Where do they currently live?
3. **Employment** - What is their current occupation? (employed / student / freelance / retired / other)
4. **Target country** - Which Schengen country are they applying to?
5. **Travel history** - Have they had a Schengen visa before? Any other international travel?
6. **Companions** - Traveling alone or with others?

This info shapes the entire preparation (which documents to collect, whether an explanation letter is needed, etc.).

## Step 2: Upload Consulate Checklist

Ask the user to provide their consulate's official checklist (review sheet). This is the numbered document list that the consulate uses to verify submissions.

- Usually a PDF downloaded from the consulate or VFS website
- Different consulates have different checklists (Italy vs France vs Germany, etc.)
- Even the same country may have different versions for different visa types

**How to process**: Read the PDF, then convert it to `<country>/checklist.md` in a structured format:

```markdown
# [Country] Schengen Visa Checklist - Tourism (Individual)

Source: [consulate name / VFS website]

## Document List

### 01 - [Document name]
- [Requirement details from the checklist]
- [Notes / special conditions]

### 02 - [Document name]
...
```

This `checklist.md` becomes the single source of truth for all subsequent phases.

## Step 3: Upload Application Form

Ask the user to provide the Schengen visa application form (usually a PDF). Read it and convert the field structure to `<country>/application-form.md`:

```markdown
# Schengen Visa Application Form - Field Reference

## Page 1
| # | Field | Description |
|---|-------|-------------|
| 1 | Surname | Family name as in passport |
| 2 | Surname at birth | If different from current |
...
```

This serves as the reference for Phase 5 (form filling guide).

## Step 4: Initialize Project Folder

Create the country folder with initial structure:

```
<country>/
  checklist.md
  application-form.md
  user-profile.md
  material/
  TODO.md
```

Save the user's situation from Step 1 to `<country>/user-profile.md`:

```markdown
# Applicant Profile

- **Nationality**: [country]
- **Residence**: [city, country]
- **Employment**: [occupation type and details]
- **Target country**: [Schengen country]
- **Travel history**: [summary]
- **Companions**: [alone / with whom]
```

This file is referenced by Phase 3 (document collection), Phase 4 (explanation letter), and Phase 6 (review).

Initialize `TODO.md` with the checklist items as a tracking list.

## Output

After onboarding, we have:
- `user-profile.md` - user's personal situation, structured and persistent
- `checklist.md` - the consulate's requirements, structured and readable
- `application-form.md` - the form fields, structured and readable
- `TODO.md` - initial progress tracker
- Ready to proceed to Phase 1 (Planning)
