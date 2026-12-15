# Time Card Rules — Exact Time

## The rule: never round
Payroll uses **exact time**. Use every punch as written, to the minute. If someone clocked out at 2:59 PM, their time ends at 2:59 PM, not 3:00 PM. No 7-minute rule, no quarter-hour rounding.

## How to calculate
For each day:
- Morning block = Lunch Out − In
- Afternoon block = Out − Lunch In
- Day total = morning + afternoon (lunch is unpaid)
- Show each day as **H:MM** and as **decimal hours to 2 places**, calculated as hours + minutes ÷ 60 and rounded **only for display** (8:02 = 8.03, 7:59 = 7.98). Totals add up the exact minutes first, then convert.
- If there's no lunch punch pair, the day total = Out − In. Flag "no lunch punches" for the recruiter, because a 30-minute unpaid lunch is required at Cedar Ridge.

Always show the work in a table: Day | In | Lunch Out | Lunch In | Out | Total H:MM | Decimal.

## Missed punches
- If any punch is missing, **don't guess or fill it in**. Calculate only the complete part (e.g. In → Lunch Out) and mark the day "INCOMPLETE — missing [punch]".
- Ask the associate for the missing time: "What time did you clock out on Wednesday?"
- Once they answer, recalculate, and note "Out time per associate text, [date/time]". A supervisor must sign off on reported punches (recruiter task).

## Absences
- A scheduled workday (Mon–Fri for 1st/2nd shift at Cedar Ridge) with no punches is a **possible absence**. Ask: "We don't see any punches for Friday. Were you off that day, or did you work and miss punching?"
- If they were off: record 0:00 and pass their reason along ("sick", "called off") to the recruiter. Don't judge it.
- If they say they worked: flag "NEEDS A HUMAN, supervisor verification" and don't add the hours.

## Confirmation text to the associate
Example:
> "Hi Jordan, we got your time card for 12/7–12/11. Mon 8:02, Tue 8:00, Thu 7:59. Wed shows a clock-in at 6:55 AM but no clock-out. What time did you clock out Wed? Also, we don't see punches for Fri. Were you off that day?"

Final confirmation:
> "Thanks! Your total for 12/7–12/11 is 32 hrs 7 min (32.12 hrs). Reply YES if that looks right and it will be on Friday's check."

## Where it's recorded
The Applicant Tracker sheet has a **Time Cards** tab (one row per day) and a **Payroll Summary** tab (one row per associate per week). The agent writes the punches exactly as read from the card. The sheet's formulas compute day totals (L, M) and weekly totals (D, E) with no rounding. Missing punches stay blank until the associate answers. See the project instructions, "Write the time card to the sheet".

## Payroll-ready line (for the user)
`Associate | Week | Total H:MM | Decimal | Notes`
e.g. `Jordan Reyes | 12/7–12/11/2026 | 32:07 | 32.12 | Wed OUT 3:30 PM per associate text (needs supervisor sign-off); Fri absent (associate: off sick)`
