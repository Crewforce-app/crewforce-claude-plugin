---
name: book-time-off
description: Guide the user through checking their leave balance and submitting a time-off request in Crewforce. Use when the user asks to book holiday, take PTO, or request leave.
---

# Book Time Off

When the user wants to book time off:

1. Call `get_my_balance` to check their remaining allowance for the relevant year.
2. Call `who_is_off` for the requested window and `list_locked_dates` so the user can see any team overlaps or blackout dates before submitting.
3. Confirm the exact `from`, `to`, half-day options (`fromTime` / `toTime`), and optional `reason` with the user if any detail is ambiguous.
4. Call `request_leave` to submit the booking.
5. Report the resulting booking status (`Approved`, `Pending`, or `Blocked`) and surface `suggestedNextAvailableFrom` if a clash prevented booking.
