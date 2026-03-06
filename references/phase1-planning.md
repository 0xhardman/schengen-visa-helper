# Phase 1: Trip Planning

## Goal

Help user form a concrete trip plan: destination country, cities, dates, route, budget.

## Key Decisions

### Destination & Route
- Which Schengen country to apply to (must be the main destination or first entry country)
- City sequence - should be geographically logical (no backtracking)
- Number of days per city - realistic sightseeing time

### Dates
- Total trip duration (typical tourist visa: 7-21 days)
- Consider seasonal factors (weather, peak/off-peak pricing, public holidays)
- Allow buffer for visa processing time (apply at least 15 working days before departure, up to 6 months in advance)

### Budget Estimate
- Flights: check rough prices on Trip.com
- Hotels: estimate per-night cost by city
- Daily expenses: meals, transport, entrance fees
- Total should be well within the applicant's bank balance (rule of thumb: balance should be 1.5-2x total trip cost)

## Output

A trip plan summary that will serve as the foundation for all subsequent phases. This can be a simple note or section in TODO.md:

```
Destination: [countries]
Dates: [start] - [end] ([N] nights)
Route: [City (Nights)] → [City (Nights)] → ...
Budget: ~[amount in local currency]
Apply to: [consulate] (main destination / first entry)
```
