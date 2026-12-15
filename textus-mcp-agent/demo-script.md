# TextUs MCP Agent — Video Run-of-Show

**Length:** about 8–10 minutes. **Screen:** the Claude Project chat on the left, the TextUs inbox (720-637-5932 account) and the Google Sheet in tabs on the right. **Phone:** your cell, which plays the candidate and then the associate.

> Your phone is one TextUs contact, so it plays one person at a time. Do the **reset** (end of this doc) between Scene 2 and Scene 4. If you can borrow a second phone, use it for the associate in Scenes 4–5 and skip the mid-video reset.

---

## Scene 0 — Cold open (30 sec)
**Say:** "Paul, you told us you'd rather plug your own agent into your messaging platform than be locked into one vendor's built-in AI, and that it protects your data. This is that model. It's Claude, but it could be Copilot or ChatGPT. It's connected to TextUs through an MCP and to a Google Sheet standing in for your ATS. It isn't trained inside TextUs. It runs from instructions and files you control."

Show: the Project instructions and the 5 knowledge files for about 3 seconds each.

## Scene 1 — A new applicant lands in the sheet (2 min)
**Before recording:** add a row to the Applicant Tracker:
`A-1003 | 12/15/2026 | <your first name> | <your last name> | <your cell> | Forklift Operator - 2nd Shift | Cedar Ridge Packaging | Indeed | New`

**Type in Claude:**
> Work the inbox.

**Expect:** Claude reads the sheet, finds A-1003 as a NEW APPLICANT, and drafts the first qualification text in an Inbox Plan table → "Send these?" → **you say "Yes, send it."**
Your phone gets: "Hi [Name], this is the Morristown Staffing Office. Thanks for applying for Forklift Operator - 2nd Shift at Cedar Ridge Packaging!…"
Show the sheet: Status = **Texted**, Texted At and TextUs Contact ID are filled.

**Say:** "Nobody built an integration between the sheet and TextUs. The agent is the glue."

## Scene 2 — Candidate qualification by text (3 min)
Reply from your phone (one text at a time, then "work the inbox" after each, or send 2–3 and run it once):
1. `I drove sit down forklift at a distribution center for about 3 years, left in October`
2. *(Claude asks the forklift follow-ups and work history)* `Stand up and sit down. My cert expired last year. Before that I was at Walmart unloading trucks for a year and a half`
3. *(Claude asks pay and shift)* `Looking for 18 an hour, 2nd shift is perfect`
4. *(Claude asks area and transportation)* `I live in West Morristown and have my own truck`
5. *(Claude asks what other work you're open to)* `Shipping and receiving or loading would be fine too`

**Expect after the last pass:**
- Sheet row K–T filled, Status = **Ready for Call**, Follow-up = "YES - call to validate", AI Summary written
- TextUs: contact named, added to **MCP Agent - Ready for Recruiter**, conversation **assigned to you**
- Candidate gets the "a recruiter will call you shortly" text
- Claude shows a **Recruiter Handoff Card** matching the candidate to Cedar Ridge Forklift 2nd shift ($18.50)

**Say:** "That's Paul's inquiry call: type of work, pay, shift, East vs West Morristown, 2 years of history. Then it goes to the recruiter's queue, in TextUs and in the 'ATS'."

**Bonus line to try:** reply `do I need steel toes for that job?` → Claude answers from the Cedar Ridge orientation file (yes, ASTM safety-toe, sent home without them).

## Scene 3 — Suggested replies, "peas or corn" (1 min)
**Type:**
> What should I say back to [your name]? He's asking when he can start.

*(First text from your phone: `when can I start?`)*
**Expect:** options A / B / C. **Type:** `Send B.`
**Say:** "That's Paul's suggested prompts for employment specialists. Click, don't type."

## Scene 4 — Placed: PPE reminder + check-ins (1.5 min)
**On camera, in the sheet:** on your A-1003 row, set Status = **Placed**, **W Start Date** = tomorrow, **X Shift Start Time** = `3:00 PM` (2nd shift forklift). *(Say: "The recruiter places him. That's the only thing they touch.")*
**Type:**
> Work the inbox.

**Expect:** "NEW PLACEMENT" in the Inbox Plan, then a schedule table. Row 1 is the **PPE reminder** pulled from the Cedar Ridge file (steel-toe boots required, arrive 2:30 at Door 1, ask for Dana Whitfield), followed by the check-ins.
**Type:**
> Approve. For the demo, also send a compressed copy now: the PPE reminder and the first 2 check-ins, 2 minutes apart.

**Expect:** `schedule_message` ids, contact added to **New Placements (Check-ins)**, and column **Y** filled. Your phone gets the PPE text within about 2 minutes.
Reply from your phone: `Found her, all good. When is payday?`
**Type:** `Work the inbox.` → Claude answers "Every Friday, direct deposit…" from the FAQ.
Optional escalation: reply `my supervisor yelled at me and I don't think I'm coming back` → Claude puts it at the top as **NEEDS A HUMAN**, assigns it to you, and drafts a holding reply.

**Say:** "That's the first-day / lunch / end-of-day / end-of-week cadence Paul described, plus triage. Happy replies get handled, and risky ones come to a person."

## Scene 5 — Time card, exact time (2 min)
From your phone, **text `assets/mock-timecard.jpg`** to (720) 637-5932 with: `here's my time card`
**Type:** `Work the inbox.`
**Expect:** Claude detects the time card. If it can't open the image from TextUs, it asks you to drag it in, so drag `mock-timecard.jpg` into the chat. It matches **Jordan Reyes (A-0998)** in Applicants and writes 5 rows to the **Time Cards** tab: Wed OUT blank and flagged, Fri flagged as a possible absence. Then it adds a **Payroll Summary** row showing **24:01 so far** (computed by the sheet). *(Show the sheet: "The AI reads the photo. The spreadsheet does the payroll math, so it's auditable.")* It also notes you texted from a different number than Jordan's on file, which is expected. To skip that note, put your cell in A-0998 column E before recording. Then it drafts:
> "Mon 8:02, Tue 8:00, Thu 7:59. Wed shows a clock-in at 6:55 AM but no clock-out. What time did you clock out Wed? Also, we don't see punches for Fri. Were you off that day?"

Reply from your phone: `clocked out at 3:30 wed. I was sick friday`
**Work the inbox** → Claude writes `3:30 PM` into Wed's Out cell and marks Fri `Absent - associate: sick`. Payroll Summary now reads **32:07 / 32.12**, and Claude texts "Total 32 hrs 7 min (32.12). Reply YES…". Reply `YES` → **work the inbox** → Payroll Summary Status = **Confirmed** (green) + payroll line.

**Answer key (check Claude's math):**
| Day | In | Lunch out | Lunch in | Out | Total | Decimal |
|---|---|---|---|---|---|---|
| Mon 12/7 | 6:58 AM | 11:02 AM | 11:31 AM | 3:29 PM | 8:02 | 8.03 |
| Tue 12/8 | 7:01 AM | 11:00 AM | 11:30 AM | 3:31 PM | 8:00 | 8.00 |
| Wed 12/9 | 6:55 AM | 11:05 AM | 11:34 AM | *(missing → 3:30 PM per text)* | 4:10 so far → 8:06 | 8.10 |
| Thu 12/10 | 7:00 AM | 10:59 AM | 11:29 AM | 3:29 PM | 7:59 | 7.98 |
| Fri 12/11 | — | — | — | — | absent (sick) | 0.00 |
| **Week** | | | | | **32:07** | **32.12** |
Before Wednesday is answered: confirmed days = 24:01 (24.02), plus Wed morning 4:10.

**Say:** "Thursday is 7:59, not 8:00. Exact time, the way Paul's payroll needs it. And the associate confirms before Friday, so there are fewer 'why is my check short' calls."

## Scene 6 — Close (30 sec)
**Say:** "Every step used TextUs tools through the MCP (send, schedule, update contact, assign, groups) plus a sheet. Swap the sheet for Avionte, swap Claude for Copilot, and the workflow stays the same. In production, 'work the inbox' runs on a schedule instead of on request."

---

## Exact prompts cheat sheet
- `Work the inbox.`
- `What should I say back to <name>?` → `Send B.`
- `<name> starts at Cedar Ridge <day> on 1st shift at 7 AM. Set up the first-week check-ins.`
- `Show me everyone in Ready for Recruiter.`
- `Read the Applicant Tracker and tell me who still needs a call.`

## Reset between takes
Paste this into the Project chat:
> Demo reset: for my contact (<your cell>), set these contact data keys to null: qual_name, qual_work_type, qual_experience, qual_work_history, qual_pay, qual_shift, qual_location, qual_other_skills, qual_status, qual_summary, tc_week, tc_hours_confirmed_so_far, tc_open_items, tc_status, placement_client, placement_start, placement_shift. Remove me from groups Y3nMe2, NP2Jb8, Y16jan. Unassign me from the conversation. Cancel any scheduled messages to my number. Don't send any texts.

Then reset the sheet row (Claude can do it, so add this to the same message):
> In the Applicant Tracker: on my A-1003 row clear J:V and Y, and set Status (I) back to New. In Time Cards, clear A:K and N:P for Jordan's rows (don't touch L:M). In Payroll Summary, clear A:C and F:I for Jordan's row (don't touch D:E).

Or delete the row and re-add it on camera, which looks better for Scene 1. In the TextUs web app, close the conversation so the next take starts clean.

## Troubleshooting
| Symptom | Fix |
|---|---|
| Claude says it can't write to the sheet | Google Sheets connector not connected or off in this chat (README step 1/5) |
| Permission pop-up on every tool | Set the connector tools to "Always allow" in Settings → Connectors |
| Claude can't see the time card image | Expected fallback: drag `mock-timecard.jpg` into the chat. It's fine on camera ("the agent flagged it, I hand it the photo") |
| A reply didn't show up | TextUs can take a few seconds. Say "work the inbox" again |
| Scheduled check-in didn't fire | Check `scheduled_at` was in UTC and in the future. EST = local + 5 hours |
| Claude re-asks something already answered | Say "Re-read the timeline and contact data before asking." This is also covered in the instructions |
