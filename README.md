# Crewforce for Claude

Manage staff leave, check who is off, inspect holiday allowances, spot burnout risk, and approve time-off requests directly inside Claude.

## Features

- **Team Wallchart (`who_is_off`)** — See who is on holiday, sick leave, or public holiday across any date window or department.
- **Leave Balances (`get_my_balance`)** — Inspect contractual allowance, carry-forward, TOIL, booked days/hours, and remaining balance.
- **Book Time Off (`request_leave`)** — Submit leave requests with automatic validation against balances, locked dates, notice rules, and team clashes.
- **Manager Approvals (`list_pending_requests`, `action_leave_request`)** — Review pending requests and approve, decline, or cancel with an optional note.
- **Burnout Board (`get_burnout_board`)** — Surface burnout risk scores, unused leave percentages, and Bradford Factor metrics.
- **Locked Dates (`list_locked_dates`, `create_locked_date`, `delete_locked_date`)** — View or manage blackout date rules (Admin role required for writes).

## Included Skills

- `check-team-availability` — Quickly check who is off and whether locked dates affect a proposed date window.
- `book-time-off` — Check balance, verify clashes/locked dates, and submit a leave request cleanly.
- `review-leave-requests` — Triage pending leave requests with team clash and burnout context before approving or declining.

## Authentication & Permissions

Crewforce uses **OAuth 2.1 with PKCE (`S256`)** at `https://mcp.crewforce.app/mcp`. When you connect Crewforce in Claude, you will sign in with your Crewforce account (or API key). Every action enforces your existing Crewforce role permissions (`Standard`, `Manager`, `Director`, `Admin`), privacy settings, and audit logging.

## Links

- Website: https://crewforce.app
- MCP Documentation: https://crewforce.app/mcp
- Privacy Policy: https://crewforce.app/privacy
- Terms of Service: https://crewforce.app/terms
- Support: support@crewforce.app
