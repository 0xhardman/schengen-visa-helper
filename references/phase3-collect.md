# Phase 3: Collect Documents

## Goal

Generate a tailored to-do list of documents the user needs to gather offline, based on `checklist.md` and the user's personal situation.

## How It Works

1. Read `checklist.md` to get the consulate's required document list
2. Read `user-profile.md` and cross-reference with user's situation
3. For each checklist item, determine:
   - Is it something the user can generate digitally? (itinerary, explanation letter - handled in later phases)
   - Is it something already obtained? (flight/hotel bookings from Phase 2)
   - Is it something the user must obtain offline? (passport, ID, bank statement, etc.)
4. Output a to-do list of only the offline items the user still needs

## Output: To-Do List

Generate as checkboxes in `TODO.md`, grouped by effort type:

```markdown
# Document Collection To-Do

## From Government / Bank / Institution
- [ ] **[N] Bank statement** - Print last 3 months, get stamped
- [ ] **[N] ID / residence proof** - Copy as specified in checklist
- [ ] ...

## From Employer / School
- [ ] **[N] Employment certificate** - Request from HR on letterhead with stamp
- [ ] **[N] Business license** - Sealed copy (if required by checklist)
- [ ] ...

## Photo Studio
- [ ] **[N] Photo** - ICAO format as specified in checklist

## Insurance
- [ ] **[N] Travel insurance** - Purchase Schengen-valid policy (check checklist for minimum coverage amount and date requirements)

## Already Have / Will Generate Later
- [x] Flight bookings (Phase 2)
- [x] Hotel bookings (Phase 2)
- [ ] Itinerary (Phase 5)
- [ ] Application form (Phase 5)
- [ ] Explanation letter (Phase 4, if needed)
```

## Key Principle

Do NOT hardcode a fixed document list. Always derive from the user's `checklist.md`. Different consulates require different documents, different formats, and different numbers of copies.

Refer to `checklist.md` for:
- Exact document names and item numbers
- Whether originals or copies are needed
- Special notes (e.g., notarization, Apostille, translation requirements)
- Which items are conditional (e.g., minors only, married couples only)
