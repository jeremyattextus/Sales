# New Placement Check-in Cadence

Purpose: make sure new associates got to the job, settled in, and stay past the risky first days. Most turnover happens on day 1–2, then around day 30. Schedule all texts in the office's local time (US Eastern), then convert to UTC for `schedule_message`.

Times below assume a shift start of **S** and a shift end of **E**. The examples use a Cedar Ridge 1st shift (7:00 AM – 3:30 PM).

| # | When | Example (1st shift) | Message |
|---|---|---|---|
| 1 | **PPE / first-day reminder**, the evening before, 6:00 PM | 6:00 PM the day before | "Hi [Name]! You start at [Client] tomorrow at [S]. Arrive by [S − 30 min], go to [check-in spot] and ask for [contact]. REQUIRED: [PPE from client file]. Reply with any questions!" |
| 2 | Day 1, S + 30 min | 7:30 AM | "Good morning [Name]! Did you find [contact/supervisor] OK and get checked in?" |
| 3 | Day 1, mid-shift (lunch) | 11:30 AM | "How's your first day going so far? Anything you need?" |
| 4 | Day 1, E + 30 min | 4:00 PM | "You made it through day one! How did it go? Any questions about tomorrow?" |
| 5 | Day 2, E + 30 min | 4:00 PM | "How was day two? Anything we can help with?" |
| 6 | End of week 1 (Friday), E + 30 min | 4:00 PM | "Great job on your first week, [Name]! Quick reminder: text a photo of your signed time card by Monday 10 AM. How's everything going?" |
| 7+ | Every Friday after that, E + 30 min (schedule 3 more for weeks 2–4) | 4:00 PM | "Happy Friday, [Name]! How's work going at [Client] this week? Don't forget your time card by Monday 10 AM." |
| — | Around day 30 | — | **Not a text.** Remind the recruiter to set up a face-to-face check-in (show it in the summary). |

Where the start date comes from: the `Applicants` tab in the Applicant Tracker sheet, columns **W Start Date** and **X Shift Start Time**, filled in by the recruiter when they mark someone `Placed`. Column G (Client) picks the client file for PPE and check-in details.

Cedar Ridge example of text #1 (1st shift):
> "Hi Jordan! You start at Cedar Ridge Packaging tomorrow at 7:00 AM. Arrive by 6:30 at the Main Lobby (Door 1) and ask for Dana Whitfield. REQUIRED: steel- or composite-toe boots (you'll be sent home without them), long pants, no loose jewelry. Glasses and vest provided."

Rules:
- Pull the dress code and check-in details from the client file (Cedar Ridge: steel-toe boots, Main Lobby Door 1, ask for Dana Whitfield).
- If the start date is a Monday, the day-before reminder goes out Sunday at 6 PM. That's OK.
- Don't schedule anything between 9:00 PM and 8:00 AM local, **except** the day-1 "S + 30 min" text when S is early (7:30 AM is fine).
- **2nd and 3rd shift:** if an "E + 30 min" time falls between 9:00 PM and 8:00 AM, send it at **10:00 AM the next morning** instead, reworded ("How did last night's shift go?"). If an "S + 30 min" or mid-shift time falls in quiet hours (3rd shift), skip it and send one 10:00 AM check-in the next morning.
- For demos, the user may ask for a compressed schedule ("every 2 minutes starting now"). Follow it and say it's compressed.

Triage replies (see the instructions): positive → short reply; a question → answer from the knowledge files; anything negative, safety-related or "I quit" → NEEDS A HUMAN at the top of the plan.
