# Inbox Clean

A Claude Code skill that triages your Gmail inbox through the Gmail connector.

| What it finds | What it does |
|---|---|
| Anything from `billing@textus.com` | Archives, marks read, files in `Filed/TextUs Billing` (hidden label) |
| Calendar invites, accepts/declines, updates | Archives, files in `Filed/Calendar` |
| Receipts, invoices, renewals, expenses | Archives, files in `Filed/Receipts & Billing` |
| DocuSign / PandaDoc / signed contracts | Archives, files in `Filed/Contracts` (also stars it if your signature is still needed) |
| Payroll, benefits, PTO | Archives, files in `Filed/HR & Benefits` |
| Tool notifications (HubSpot, Gong, Zoom, Drive, etc.) | Archives, files in `Filed/Notifications` |
| Cold outreach and vendor sales pitches | Archives, labels `Inbox Cleaner/Sales Outreach` |
| Threads waiting on a reply from you | Stars, labels `Inbox Cleaner/Follow Up` |
| Conversations that are wrapped up | Archives, labels `Inbox Cleaner/Closed` |
| Anything uncertain, fresh 2FA/security codes, `Live Opps` threads | Leaves alone |

If you already have a label for one of these (e.g. your own "Receipts"), it uses yours instead
of creating a `Filed/…` one. It never deletes, trashes, marks spam or sends anything, and skips
threads you've already starred. Prospects or customers replying to *your* outreach are never
treated as cold outreach.

## Run it

In Claude Code, from this repo, with the Gmail connector connected:

```
/inbox-clean dry-run          # preview only, changes nothing
/inbox-clean                  # last 30 days of inbox
/inbox-clean days=all max=500 # work through the backlog
```

## Keep TextUs Billing out of your inbox for good (optional, 1 minute)

The skill clears billing emails each time it runs. To stop them ever landing in your inbox,
add a Gmail filter:

1. In Gmail search, type `from:billing@textus.com` and click the filter icon on the right of the search bar → **Create filter**.
2. Tick **Skip the Inbox**, **Mark as read**, **Apply the label: Filed/TextUs Billing**, and **Also apply filter to matching conversations**.
3. Click **Create filter**.

## Undo

Search Gmail for the label (e.g. `label:filed-calendar`, `label:inbox-cleaner-sales-outreach`),
select the threads and click **Move to Inbox**.

## Tuning

Edit `SKILL.md`: add "never show me this" senders to the table in Step 2, or adjust the
rules in Step 4 (sections A–E).
