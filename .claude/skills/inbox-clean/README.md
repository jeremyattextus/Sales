# Inbox Clean

A Claude Code skill that triages your Gmail inbox through the Gmail connector.

| What it finds | What it does |
|---|---|
| Cold outreach & vendor sales pitches | Archives + labels `Inbox Cleaner/Sales Outreach` |
| Threads waiting on a reply from you | Stars + labels `Inbox Cleaner/Follow Up` |
| Conversations that are wrapped up | Archives + labels `Inbox Cleaner/Closed` |
| Anything uncertain, calendar, security, receipts, contracts | Leaves alone |

It never deletes, trashes, marks spam or sends anything. Threads you've already starred are skipped.
Prospects or customers replying to *your* outreach are never treated as cold outreach.

## Run it

In Claude Code, from this repo, with the Gmail connector connected:

```
/inbox-clean dry-run          # preview only, changes nothing
/inbox-clean                  # last 30 days of inbox
/inbox-clean days=7 max=100   # narrower window
```

## Undo

Search Gmail for `label:inbox-cleaner-sales-outreach` or `label:inbox-cleaner-closed`,
select the threads and click **Move to Inbox**.

## Tuning

Edit the rules in `SKILL.md` (sections A–D) — e.g. add vendor domains you always want archived,
or people whose mail should always be protected.
