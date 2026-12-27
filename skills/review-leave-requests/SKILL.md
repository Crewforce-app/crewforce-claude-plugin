---
name: review-leave-requests
description: Review pending leave requests and help managers approve or decline them in Crewforce. Use when a manager asks to check pending requests, approve time off, or clear their approval queue.
---

# Review Leave Requests

When a manager or admin wants to review pending time-off requests:

1. Call `list_pending_requests` (with optional `departmentId`).
2. If there are pending requests, optionally call `who_is_off` covering the requested dates so the manager can see team coverage overlaps.
3. Present each pending request clearly with requester name, leave type, dates, duration, and reason.
4. Before calling `action_leave_request`, always confirm with the user which request IDs to `Approve`, `Decline`, or `Cancel` and whether to include a reason.
5. Execute `action_leave_request` for confirmed items and summarize the results.
