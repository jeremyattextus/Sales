# TextUs MCP Agent — Express Pros Demo

A Claude Project that uses the TextUs MCP connector (Kevin's Internal MCP Connector) and Google Sheets to show the staffing workflows Paul Rumberger (Express Pros) described:

| Paul's ask (call, Dec 2026) | Demo job |
|---|---|
| "When someone applies… qualify skills and work history" (sheet = ATS stand-in) | **Job 0**: Applicant Tracker sheet → text → write answers back → "Ready for Call" |
| Basic inquiry call: type of work, pay, shifts, area (East vs West Morristown), 2 years of work history, then hand to a recruiter's queue | **Job 1**: qualification + handoff (TextUs group + assignment) |
| Answer basic questions and client questions after hours ("Do I need steel toes?") | **Job 2**: FAQ + client orientation knowledge |
| Suggested prompts for recruiters ("peas or corn") | **Job 3**: A/B/C reply options |
| Time cards by text, exact time (no rounding), missed punches and absences, confirm with the associate | **Job 4**: read the photo → write punches to the **Time Cards** tab (sheet formulas do the exact math) → **Payroll Summary** → confirmation text |
| QC check-ins: day 1 morning/lunch/end of day, day 2, end of week, then weekly (+ first-day PPE reminder) | **Job 5**: start date from **Applicants W/X** → PPE reminder from the client file → `schedule_message` sequence → reply triage |

## What's already set up
- **TextUs account:** `textus-jeremy-customer-demo-primary`, texting number **(720) 637-5932**
- **TextUs groups created:** `MCP Agent - Ready for Recruiter` (Y3nMe2), `MCP Agent - New Placements (Check-ins)` (NP2Jb8), `MCP Agent - Time Card Follow-up` (Y16jan)
- **Google Sheet:** [TextUs MCP Agent - Applicant Tracker (Demo)](https://docs.google.com/spreadsheets/d/1Mk4QFkxA79N0xl4eEKcf0D_6iXKz3izDwkmycH-xhCY/edit), 3 tabs:
  - `Applicants`: A–Y. Status dropdown (New → Texted → Qualifying → Ready for Call → Called → Placed / Needs Human). **W Start Date** and **X Shift Start Time** are filled by the recruiter, and **Y Check-ins Scheduled** by the agent. Seed rows: Marcus (Ready for Call), Tasha (Called), and **Jordan Reyes A-0998 (Placed, started 12/7)**, the associate on the mock time card. All use fake 555 numbers.
  - `Time Cards`: one row per day. The agent writes punches, and **L/M are formulas** for exact day totals.
  - `Payroll Summary`: one row per associate-week. **D/E are formulas** (SUMIFS over Time Cards). Formulas were tested with the mock card's punches and give 32:07 / 32.12.
- **Do PPE reminders need a database?** No. PPE and first-day details are per-client reference info, so they live in the client knowledge file, which the agent picks using Applicants column G (Client). Scheduled check-ins live in TextUs itself, and the agent notes them in column Y.
- **Verified:** the connector is an org-level claude.ai connector (not Claude Code-only), so it works in claude.ai chats and Projects. Contact custom fields (`data`) save via `update_contact`, and setting a key to `null` clears it.

## One-time setup (about 10 minutes)
1. **Google Sheets connector:** connected ✅ (Claude needs it to write rows. Drive alone is read-only for this).
2. In claude.ai, create a **Project** named **TextUs MCP Agent**.
3. Open `project-instructions.md` and paste everything below the line into the Project's **Instructions**.
4. Upload the 5 files in `knowledge/` to the Project's **Files**.
5. Start a chat in the Project. In the chat's tools menu (the sliders icon / "+"), make sure **Kevin's Internal MCP Connector**, **Google Sheets** and **Google Drive** are on.
6. Smoke test: ask "List my TextUs accounts and read the Applicant Tracker." You should see the demo account and the 2 example rows.
7. Optional: in Settings, set the connector's tools to "Always allow" so you don't get a permission click for every tool call on camera. Leave `send_message` on "Ask" if you want the approval moment visible.

## Files
- `project-instructions.md`: the agent's system prompt (config, the 6 jobs, compliance and style rules)
- `knowledge/01-office-faq.md`: office hours, applying, payday, time card due date (demo content)
- `knowledge/02-client-cedar-ridge-orientation.md`: **fictional** client (steel toes, check-in, parking, positions)
- `knowledge/03-qualification-playbook.md`: inquiry-call questions and decision trees
- `knowledge/04-timecard-rules.md`: exact-time rules
- `knowledge/05-checkin-cadence.md`: first-week check-in schedule
- `assets/mock-timecard.jpg`: time card photo to text in from your phone (answer key in `demo-script.md`)
- `demo-script.md`: video run-of-show, talk track, reset steps, troubleshooting

## Live build for Paul (later)
- Swap the config table (account slug, recruiter user ids, office name) and the knowledge files for real Express Pros content.
- Switch **Send mode** to AUTO for the FAQ and qualification texts only, and keep REVIEW for time cards and anything escalated.
- Run "work the inbox" on a schedule (e.g. a scheduled task every 15–30 minutes during office hours) instead of on demand.
- Replace the Google Sheet with the real ATS once Avionte is available. The agent logic stays the same, and only the connector changes.
