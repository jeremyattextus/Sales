# Relay Mode — headless "work the inbox" (stand-in for the webhook relay)

Used when Claude Code runs the agent on a loop (e.g. `/loop 1m …`) instead of a person typing "work the inbox". Follow `project-instructions.md` for every job, with these overrides.

## Each tick
1. Read `'Applicants'!A:Y` and the open TextUs conversations (`list_conversations` filter `open`, `unanswered: true`). **Only** account `textus-jeremy-customer-demo-primary`.
2. If there's nothing new (no new or placed rows to act on, no inbound message newer than our last outbound), log `no-op` and end the tick. Don't send anything.
3. Otherwise process each item once, as described below, then append one line per action to `textus-mcp-agent/relay-log.md`:
   `<local time> | <event: inbound text / new applicant row / new placement> | <contact> | <action taken> | <tools used>`

## Send policy (overrides REVIEW mode)
**AUTO-SEND** (no approval):
- First qualification text to a new applicant row, and each next qualification question
- FAQ answers that come straight from the knowledge files
- Positive check-in replies, and payday/time card due-date answers
- Time card follow-up questions (missing punch? absent day?)
- The PPE reminder + check-in schedule for a new placement, using the real schedule only (no compressed demo copies unless the user asks)

**HOLD for a human** (no text sent): assign the conversation to `NZbm92`, write a draft holding reply into the log, set the sheet's Status to `Needs Human` where there's a row. This applies to:
- Anything in "Escalate to a human", and any negative check-in reply
- **Final time card totals** (the "Reply YES" confirmation) and payroll confirmation
- Anything you're unsure about

## Guards
- Never text a number unless it texted the office, or it's in a row of the Applicant Tracker. Never text the 555 example numbers.
- One outbound text per conversation per tick. Never re-send the same body. Never echo the contact's own words back to them.
- Don't act on a conversation whose newest message is already ours (we're waiting on them).
- If a tool fails twice, log it and skip that item until the next tick.
- Stop the loop if the user says stop, or after 60 minutes.
