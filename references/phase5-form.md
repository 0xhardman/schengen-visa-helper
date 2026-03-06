# Phase 5: Fill Application Form & Itinerary

## Goal

Generate a Markdown filling guide so the user can hand-fill the application form accurately. Also generate the day-by-day itinerary.

## Application Form Guide

Read `application-form.md` (created in Phase 0) and cross-reference with all collected materials to produce `application-form-guide.md`:

```markdown
# Application Form Filling Guide

> Print this and fill the form field by field.

## Page 1

| # | Field | Value |
|---|-------|-------|
| 1 | Surname | [from passport] |
| 2 | Surname at birth | [if different] |
| 3 | First name(s) | [from passport] |
| 4 | Date of birth | [DD-MM-YYYY] |
| ... | ... | ... |

## Page 2
...
```

### Key Principles
- Extract exact values from collected materials (passport, bookings, employer info)
- Dates always in DD-MM-YYYY format
- Arrival/departure dates must match flight bookings exactly
- Hotel names and addresses must match accommodation confirmations
- Occupation and employer must match employment certificate
- Check `checklist.md` for consulate-specific form requirements (e.g., signature rules, language)
- Mark fields to fill on submission day (date, signature) with clear reminders

## Itinerary

Generate a day-by-day travel itinerary matching flights and hotel bookings:
- Each day: date, city, key activities/attractions
- Route must be logically consistent with transport
- Output as CSV then convert to Word (python-docx with styled formatting)
- Save as `material/[N]-itinerary.docx` (N = checklist item number for itinerary)

## Checklist After This Phase

- [ ] `application-form-guide.md` generated with all field values
- [ ] Itinerary covers every day from arrival to departure
- [ ] Itinerary cities match hotel bookings
- [ ] All dates consistent across form guide, itinerary, and bookings
