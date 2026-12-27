---
name: check-team-availability
description: Check who is off and whether any blackout locked dates affect a date window in Crewforce. Use when the user asks who is out, team coverage, or availability for upcoming dates.
---

# Check Team Availability

When the user asks about team availability, coverage, or who is off:

1. Resolve the requested date range into `YYYY-MM-DD` `start` and `end` dates (defaulting to today through +14 days if unspecified).
2. Call `who_is_off` with `start`, `end`, and optional `departmentId`.
3. If the user is planning a release, freeze, or new time off, also call `list_locked_dates` to flag any overlapping blackout periods.
4. Present a concise summary grouped by person or date, noting booking status (`Approved`, `Pending`) and any overlapping locked dates.
