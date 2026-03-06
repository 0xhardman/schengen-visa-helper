# Schengen Visa Helper

A Claude Code skill that guides you through preparing a Schengen tourism visa application, from zero to submission-ready.

Works with **any Schengen country** — you provide your consulate's checklist and application form, and the skill adapts to their specific requirements.

## What It Does

The skill walks you through 7 phases of visa preparation:

| Phase | Name | What Happens |
|-------|------|-------------|
| 0 | Onboarding | Collect your info, upload consulate checklist & application form |
| 1 | Planning | Decide cities, dates, route, and budget |
| 2 | Booking | Book refundable flights & hotels, download confirmation PDFs |
| 3 | Collect | Get a tailored to-do list of documents to gather offline |
| 4 | Explanation Letter | Draft a letter if you have missing docs or anomalies |
| 5 | Fill Form | Generate a field-by-field form filling guide + day-by-day itinerary |
| 6 | Review | Consular-officer-style pre-check with actionable issue report |

The skill auto-detects your current phase based on what's already in your project folder, so you can pick up where you left off.

If you already have all materials ready, jump straight to Phase 6 by saying **"check my visa materials"**.

## Project Structure

Each visa application lives in a country-named folder:

```
<country>/
  checklist.md                 # Consulate's checklist (converted from PDF)
  application-form.md          # Application form fields (converted from PDF)
  user-profile.md              # Your personal situation
  material/                    # Submission-ready files, prefixed by checklist item number
  Explanation Letter.md        # Draft if needed
  TODO.md                      # Progress tracker
  PRECHECK.md                  # Final review report (Phase 6 output)
  application-form-guide.md    # Field-by-field filling guide
```

## Usage

Install as a Claude Code skill, then trigger it with phrases like:

- "prepare visa"
- "Schengen visa"
- "check my visa materials"
- "pre-check"
- "review my materials"

## Scope

- **Tourism visa** only (not work, study, or family reunion)
- **Individual applicants** (not group applications)
- Any Schengen member state
