# Spec: webhook relay inside the TextUs MCP server

**For:** Kevin (and engineering, as a reference)
**From:** Jeremy (TextUs MCP Agent demo for Express Pros)
**Goal:** when someone texts the demo number, the agent replies on its own within seconds, with nobody typing a prompt.

## Why put it in Kevin's server

Kevin's MCP server already:
- is hosted at a public HTTPS address
- holds the TextUs credentials
- has every tool the agent uses (`get_conversation_timeline`, `send_message`, `update_contact`, `assign_user`, …)

So the relay can be **one new endpoint in the same app**. It needs no Zapier, no Claude Console agent setup, and no second system. The only new things are an Anthropic API key and a few environment variables.

```
Phone ──text──▶ TextUs ──webhook──▶ Kevin's server  POST /webhooks/textus
                                          │ 1. verify signature
                                          │ 2. keep inbound texts only
                                          │ 3. de-duplicate by message id
                                          │ 4. respond 200 immediately
                                          │ 5. wait ~15s, one run per conversation
                                          ▼
                                    Claude Messages API (Opus 5.5)
                                    system = agent instructions + knowledge
                                    tools  = this server's own MCP endpoint
                                          │
                                          ▼ (Anthropic calls the MCP tools)
                                    Kevin's server  /mcp  ──▶ TextUs API ──▶ reply text
```

---

## 1. New endpoint: `POST /webhooks/textus`

**Configure in TextUs:** point the demo account's inbound-message webhook at `https://<kevin-server>/webhooks/textus`.

> **[Confirm with TextUs engineering]** I have not seen the webhook docs. Fill in:
> - The event type(s) for an inbound message.
> - The payload fields for direction, conversation ID, message ID and account.
> - How requests are signed (header name, algorithm, secret).
>
> The code below uses placeholder names marked `TODO`.

What the handler must do:

| Step | Why |
|---|---|
| **Verify the signature.** Reject anything unsigned with 401. | Otherwise anyone who finds the URL can make the agent text people. |
| **Only `direction: in` messages from allowed accounts.** | The agent's own replies are outbound. Ignoring them prevents reply loops. Allow only the demo account to start with. |
| **De-duplicate by message ID** (remember the last ~1,000 IDs for 1 hour). | Webhooks can be delivered more than once. |
| **Respond 200 within ~1 second, then do the work in the background.** | A slow response makes TextUs retry. |
| **Debounce per conversation:** wait ~15s after the last inbound text, then run once. If a run is in progress, run once more after it ends. | Someone who sends three texts in a row gets one answer, not three. |
| **Kill switch:** `RELAY_ENABLED=false` turns it off without a redeploy. | Safety during demos. |

> **Hosting note:** "respond, then keep working" depends on where the server runs. A normal Node server or container (Render, Fly, Railway, ECS) can just do it. Serverless platforms need their own mechanism: Vercel `waitUntil`, Cloudflare `ctx.waitUntil`, or hand off to a queue on AWS Lambda. With several instances, move the de-duplicate and debounce state from memory into Redis or similar.

## 2. The agent run: one Claude API call per conversation

Use the Claude **Messages API with the MCP connector**. Anthropic connects to Kevin's own `/mcp` endpoint and runs the whole tool loop: read the conversation, decide, send, update, assign. It all happens in one streamed request, so **no tool-loop code is needed in the relay**.

- **Model:** `claude-opus-5-5`
- **System prompt:**
  - the text below the `---` in `project-instructions.md`
  - plus `relay-mode.md` (auto-send vs hold rules), edited for this setup: drop the Claude Code parts (60-minute stop, `relay-log.md`) and instead end each run with a short summary of the actions taken
  - plus the five `knowledge/*.md` files

  It's about the same every call, so it's **cached** (cheaper and faster).
- **User message:** `"RELAY EVENT: new inbound text. Account: <slug>. Conversation: <id>. Latest message: <id>. Handle it per your instructions, then reply with a 1–3 line summary of what you did."`
- **MCP auth:** the API sends a bearer token (`authorization_token`) to `/mcp`. Kevin's `/mcp` must accept a **static relay token** from an env var, in addition to whatever sign-in claude.ai uses today. Give that token the narrowest access possible: the demo account only, if the server supports per-token limits.
- **Tool allowlist:** turn off the tools the relay must never call (campaigns, deletes, opt-out changes) with the toolset's `default_config` and `configs` fields. See the code.

### Code (TypeScript, `@anthropic-ai/sdk`)

Written for a Node/Express server. If the server is Python, the same request shape works with the `anthropic` Python SDK. This hasn't been run; treat it as a reference implementation.

```ts
import express from "express";
import crypto from "node:crypto";
import Anthropic from "@anthropic-ai/sdk";
import fs from "node:fs";

const anthropic = new Anthropic(); // reads ANTHROPIC_API_KEY
const SYSTEM_PROMPT = fs.readFileSync("relay/system-prompt.md", "utf8"); // instructions + relay rules + knowledge

const ALLOWED_ACCOUNTS = new Set((process.env.RELAY_ALLOWED_ACCOUNTS ?? "").split(","));
const seen = new Map<string, number>();                 // messageId -> timestamp (dedupe)
const timers = new Map<string, NodeJS.Timeout>();       // conversationId -> debounce timer
const running = new Set<string>();                       // conversations with a run in progress
const rerun = new Set<string>();                         // conversations that got texts mid-run

const router = express.Router();

router.post("/webhooks/textus", express.raw({ type: "*/*" }), (req, res) => {
  if (process.env.RELAY_ENABLED !== "true") return res.sendStatus(200);

  // 1. Verify. TODO: confirm header name and algorithm with TextUs engineering
  const sig = req.header("X-TextUs-Signature") ?? "";
  const expected = crypto.createHmac("sha256", process.env.TEXTUS_WEBHOOK_SECRET!)
    .update(req.body).digest("hex");
  if (sig.length !== expected.length ||
      !crypto.timingSafeEqual(Buffer.from(sig), Buffer.from(expected))) {
    return res.sendStatus(401);
  }

  const event = JSON.parse(req.body.toString("utf8"));
  // TODO: map to real payload fields once a sample webhook is captured
  const direction = event.direction;
  const account = event.account;           // account slug
  const conversationId = event.conversation;
  const messageId = event.id;

  // 2. Filter, 3. dedupe
  if (direction !== "in" || !ALLOWED_ACCOUNTS.has(account)) return res.sendStatus(200);
  if (seen.has(messageId)) return res.sendStatus(200);
  seen.set(messageId, Date.now());
  for (const [id, t] of seen) if (Date.now() - t > 3_600_000) seen.delete(id);

  // 4. Respond now, 5. debounce per conversation
  res.sendStatus(200);
  clearTimeout(timers.get(conversationId));
  timers.set(conversationId, setTimeout(
    () => schedule(account, conversationId, messageId), 15_000));
});

async function schedule(account: string, conversationId: string, messageId: string) {
  timers.delete(conversationId);
  if (running.has(conversationId)) { rerun.add(conversationId); return; }
  running.add(conversationId);
  try {
    do {
      rerun.delete(conversationId);
      await runAgent(account, conversationId, messageId);
    } while (rerun.has(conversationId));
  } catch (err) {
    console.error("relay run failed", conversationId, err);
  } finally {
    running.delete(conversationId);
  }
}

async function runAgent(account: string, conversationId: string, messageId: string) {
  const messages: Anthropic.Beta.BetaMessageParam[] = [{
    role: "user",
    content: `RELAY EVENT: new inbound text. Account: ${account}. ` +
      `Conversation: ${conversationId}. Latest message: ${messageId}. ` +
      `Handle it per your instructions, then reply with a 1-3 line summary of what you did.`,
  }];

  let response: Anthropic.Beta.BetaMessage;
  for (let i = 0; ; i++) {
    response = await anthropic.beta.messages.stream({
      model: "claude-opus-5-5",
      max_tokens: 16000,
      output_config: { effort: "medium" },
      betas: ["mcp-client-2025-11-20", "server-side-fallback-2026-07-01"],
      fallbacks: "default",                              // retry on another model if one declines
      cache_control: { type: "ephemeral" },              // cache the big system prompt
      system: SYSTEM_PROMPT,
      mcp_servers: [{
        type: "url",
        name: "textus",
        url: process.env.PUBLIC_MCP_URL!,                // e.g. https://<kevin-server>/mcp
        authorization_token: process.env.RELAY_MCP_TOKEN!,
      }],
      tools: [{
        type: "mcp_toolset",
        mcp_server_name: "textus",
        configs: {                                       // tools the relay may never use
          create_campaign: { enabled: false }, update_campaign: { enabled: false },
          cancel_campaign: { enabled: false }, delete_campaign: { enabled: false },
          block_campaign_recipients: { enabled: false },
          delete_message: { enabled: false }, delete_group: { enabled: false },
        },
      }],
      messages,
    }).finalMessage();

    // Long tool loops can pause; resume by sending the paused turn back unchanged
    if (response.stop_reason !== "pause_turn" || i >= 4) break;
    messages.push({ role: "assistant", content: response.content });
  }

  if (response.stop_reason === "refusal") {
    console.warn("relay: model declined", conversationId);
    return;
  }
  const summary = response.content.filter(b => b.type === "text").map(b => b.text).join("\n");
  console.log(`[relay] ${conversationId}: ${summary}`);  // optional: also post to Slack
}

export default router;
```

**Environment variables**

| Name | Value |
|---|---|
| `ANTHROPIC_API_KEY` | From the Claude Console (platform.claude.com) |
| `TEXTUS_WEBHOOK_SECRET` | The webhook signing secret from TextUs |
| `RELAY_MCP_TOKEN` | A new random secret. `/mcp` must accept it as `Authorization: Bearer …` |
| `PUBLIC_MCP_URL` | This server's public `/mcp` URL |
| `RELAY_ALLOWED_ACCOUNTS` | `textus-jeremy-customer-demo-primary` |
| `RELAY_ENABLED` | `true` / `false` (kill switch) |

## 3. Google Sheets (applicant tracker)

The agent instructions read and write the Applicant Tracker sheet. Pick one:

- **Phase 1:** leave Sheets out. Inbound replies (FAQs, qualification, check-ins, time card questions) work with TextUs alone, and qualification answers go into TextUs contact fields. Tell the agent in the relay prompt to skip the sheet steps.
- **Phase 2:** add 2–3 tools to the MCP server using a Google service account that has edit access to the sheet:
  - `read_applicants`
  - `update_applicant_row(row, values)`
  - `append_timecard_rows(rows)`
- **Phase 2b:** a second trigger for new applicant rows. Have an Apps Script `onChange` on the sheet POST to `/webhooks/sheet`, which starts a run with "new applicant in row N."

## 4. Pairs well with: `get_message_attachment`

Add the attachment tool from `kevin-attachment-tool-request.md` too. Then a texted time card photo goes end to end with nobody touching it. The agent reads the photo, asks about missing punches and writes the time card, holding only the final total for a recruiter to approve.

## 5. Testing order

1. Call `runAgent()` by hand with a real conversation ID (no webhook yet) and check the agent's summary and the reply on the phone.
2. Send a signed test webhook with `curl`. Check that an unsigned one gets 401.
3. Send the same webhook twice and check that it runs once.
4. Text the demo number 3 times quickly and check that you get one reply.
5. Text "I got hurt at work" and check that it isn't answered automatically, is assigned to Jeremy, and has a holding reply drafted.
6. Text STOP and check that no further texts go out.

## 6. Rough effort and cost (estimates, not measured)

- **Effort:** the webhook route and debounce are about 100 lines. Static-token support on `/mcp` depends on how its auth is built today. Kevin's call: likely a day or less for the demo version, more if it moves to Redis or a queue.
- **Cost per inbound text:** one Opus 5.5 run with a cached system prompt and a few tool calls. Probably cents to low tens of cents per text, mostly tool results. Check the Console usage page after the first day.
- **Speed:** debounce (15s) plus the agent run (often 15–45s), so replies arrive in about 30–60 seconds. Lower the debounce for a snappier demo.

## 7. What changes for production

This is the demo version. For customers, engineering would add:
- per-customer tokens and account scoping
- Redis or a queue instead of in-memory state
- retries and alerts
- an audit log of every run
- a dedicated "automated assistant" sender, so agent messages are labeled in TextUs
- an admin toggle per account

It's also a working prototype of a TextUs "connect your own agent" feature, where TextUs hosts the trigger and the customer brings the agent and its instructions.
