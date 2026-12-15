# Using Zapier as the relay

**Goal:** someone texts the demo number, and the agent replies on its own within about a minute. Nobody types "work the inbox."

**How it works:**

```
Phone texts (720) 637-5932
   → TextUs sends a webhook to Zapier
   → Zapier checks it's an inbound text
   → Zapier starts a Claude agent session (Claude API) and tells it "new text in conversation X"
   → The agent uses Kevin's TextUs MCP (and Google Sheets) to read, reply and update
   → Reply lands on the phone
```

Zapier is the relay: it receives the webhook and starts the agent. The agent itself runs on Anthropic's servers as a **Claude Managed Agent**. That's a separate product from the claude.ai Project, set up once in the Claude Console.

---

## What you need

| Need | Notes |
|---|---|
| Zapier plan that includes **Webhooks by Zapier** | Webhooks is a premium app. A free plan won't work. |
| **Claude Console account** (platform.claude.com) with an API key and billing | Separate from your claude.ai login. You're billed per use: tokens plus agent session time. |
| **A URL and token for Kevin's MCP server** | ⚠️ **The blocker.** claude.ai signs into Kevin's connector for you. The API needs the server URL plus a token it can send. Ask Kevin for both. |
| **The TextUs webhook pointed at Zapier** | You said the demo account has webhooks. You need to set the inbound-message webhook URL (in settings, or through support). |
| **Google Sheets access for the agent** (optional) | Needed only for the applicant-sheet steps. See step 2. |

---

## Step 1: Create the agent (one time, in the Claude Console)

You create three things once and then reuse them. In the Console, open **Managed Agents** and create these, or have someone run the commands in the appendix:

1. **Environment:** "TextUs relay," limited networking, MCP servers allowed.
2. **Vault:** "TextUs demo." Add one credential:
   - type **static bearer**
   - MCP server URL = Kevin's server URL
   - token = Kevin's token
3. **Agent:** "TextUs MCP Agent (relay)."
   - **Model:** Claude Opus 5.5
   - **System prompt:**
     - the text below the `---` in `project-instructions.md`
     - then the contents of `relay-mode.md`
     - then the five `knowledge/` files, pasted at the end. They're short.
   - **MCP server:** Kevin's URL, named `textus`
   - **Tools:** the `textus` MCP toolset, set to **always allow**. Nobody is watching to approve, so a paused call would wait forever. Turn off the tools the relay should never use, such as the campaign and delete tools (see the appendix).

Write down the three IDs: `env_…`, `vlt_…` and `agent_…`. Zapier needs them.

**Make one edit to `relay-mode.md` before pasting it:** remove the Claude Code parts (the 60-minute stop and the `relay-log.md` file). Instead, have the agent end each run with a one-paragraph summary. That summary shows up in the Console's session view, which is your log.

## Step 2: Google Sheets for the agent (optional)

The claude.ai Sheets connector isn't available to an API agent. Pick one:

- **Simplest for a first test:** skip Sheets. Inbound replies (FAQs, check-ins, time card questions) work with just TextUs. Qualification answers still go into the TextUs contact fields.
- **Zapier MCP:** Zapier offers an MCP server that exposes your Zapier-connected apps, Google Sheets included, as tools. Add it as a second MCP server on the agent, with its URL and token in the same vault. Check the current Zapier MCP setup steps; I haven't tested this.

## Step 3: Build the Zap: "Inbound text → agent"

**Trigger: Webhooks by Zapier → Catch Hook**
1. Copy the custom webhook URL Zapier gives you.
2. Paste it into the demo account's TextUs inbound-message webhook settings.
3. Text the demo number from your phone. Back in Zapier, click **Test trigger** and you'll see a sample. Note which fields hold the **direction** (inbound vs outbound), the **conversation ID** and the **message ID**. I didn't guess the field names; use whatever the sample shows.

**Action 1: Filter by Zapier**
- Only continue if the direction field **(Text) Exactly matches** `in`, or whatever value the sample shows for inbound.
- This step matters. Without it, the agent's own replies trigger the Zap and the agent answers itself in a loop.

**Action 2: Webhooks by Zapier → Custom Request** (starts the agent session)
- **Method:** `POST`
- **URL:** `https://api.anthropic.com/v1/sessions`
- **Data:**
  ```json
  {
    "agent": "agent_YOUR_ID",
    "environment_id": "env_YOUR_ID",
    "vault_ids": ["vlt_YOUR_ID"],
    "async_tools": { "type": "enabled" }
  }
  ```
- **Headers** (the same four on every Anthropic request):

  | Key | Value |
  |---|---|
  | `x-api-key` | your Console API key |
  | `anthropic-version` | `2026-10-21` |
  | `anthropic-beta` | `managed-agents-2026-04-01` |
  | `Content-Type` | `application/json` |

- Test it. The response includes `id`, which looks like `sesn_…`.

**Action 3: Webhooks by Zapier → Custom Request** (tells the agent what happened)
- **Method:** `POST`
- **URL:** `https://api.anthropic.com/v1/sessions/{{id from Action 2}}/events`
- **Headers:** same as Action 2
- **Data:**
  ```json
  {
    "events": [
      {
        "type": "user.message",
        "content": [
          {
            "type": "text",
            "text": "RELAY EVENT: new inbound text. Account: textus-jeremy-customer-demo-primary. Conversation: {{conversation id}}. Message: {{message id}}. Read the conversation through the textus tools and handle it per your instructions."
          }
        ]
      }
    ]
  }
  ```

Turn the Zap on. Zapier is done in a couple of seconds; the agent keeps working on Anthropic's side, and the reply goes out through TextUs.

## Step 4 (optional): Build the Zap: "New applicant row → agent"

This replaces "look at the sheet."

- **Trigger:** Google Sheets → **New Spreadsheet Row**, on the Applicant Tracker, tab Applicants.
- **Actions:** the same as Action 2 and Action 3 above, with this text:
  > "RELAY EVENT: new applicant row {{row number}}: {{First}} {{Last}}, {{Phone}}, applied for {{Job}}. Send the first qualification text per your instructions."

Note: Zapier's Sheets trigger checks for new rows on a timer, every 1–15 minutes depending on your plan. It isn't instant.

---

## Test it

1. Text the demo number "what time is payday?" → you should get an answer in under a minute or two.
2. Text "I got hurt at work" → you should get **no** automatic answer. The conversation should be assigned to you, with a holding reply drafted.
3. Text twice quickly → you may get two sessions. That's fine for the demo; see Limits.
4. In the Console, open **Sessions** to watch what the agent did, tool call by tool call. That's a good screen for the video.

## Limits for a demo

- **A fresh session for every text.** Each session starts with no memory, but it reads the full conversation from TextUs, so this is fine.
- **No de-duplication.** If TextUs retries a webhook, or someone sends three texts fast, Zapier starts several sessions. A production relay would de-duplicate and queue per conversation. That's in the relay guide; for the demo, just text one at a time.
- **Cost:** each inbound text is a short agent run. That's cheap per text, but leave the Zap off when you aren't demoing.
- **Kevin's connector is a prototype.** If it's down, the agent can't act.

---

## Appendix: one-time setup by command line

For whoever sets this up. Run in a terminal with `ANTHROPIC_API_KEY` set. Replace `KEVIN_MCP_URL`.

```bash
H=(-H "Content-Type: application/json" -H "x-api-key: $ANTHROPIC_API_KEY" -H "anthropic-version: 2026-10-21" -H "anthropic-beta: managed-agents-2026-04-01")

# 1. Environment
curl -s -X POST https://api.anthropic.com/v1/environments "${H[@]}" -d '{
  "name": "TextUs relay",
  "config": { "type": "cloud", "networking": { "type": "limited", "allow_package_managers": false, "allow_mcp_servers": true } }
}'

# 2. Vault, then the credential for Kevin's MCP server
curl -s -X POST https://api.anthropic.com/v1/vaults "${H[@]}" -d '{ "display_name": "TextUs demo" }'
read -rs KEVIN_TOKEN   # paste Kevin's token; it won't echo
curl -s -X POST https://api.anthropic.com/v1/vaults/VLT_ID/credentials "${H[@]}" -d "{
  \"display_name\": \"Kevin TextUs MCP\",
  \"auth\": { \"type\": \"static_bearer\", \"mcp_server_url\": \"KEVIN_MCP_URL\", \"token\": \"$KEVIN_TOKEN\" }
}"

# 3. Agent: build system.txt from project-instructions.md + relay-mode.md + knowledge/*.md first
jq -n --rawfile sys system.txt '{
  name: "TextUs MCP Agent (relay)",
  model: "claude-opus-5-5",
  system: $sys,
  mcp_servers: [ { type: "url", name: "textus", url: "KEVIN_MCP_URL" } ],
  tools: [ {
    type: "mcp_toolset", mcp_server_name: "textus",
    default_config: { permission_policy: { type: "always_allow" } },
    configs: [
      { name: "delete_message", enabled: false }, { name: "delete_group", enabled: false },
      { name: "create_campaign", enabled: false }, { name: "update_campaign", enabled: false },
      { name: "cancel_campaign", enabled: false }, { name: "delete_campaign", enabled: false },
      { name: "block_campaign_recipients", enabled: false }
    ]
  } ]
}' | curl -s -X POST https://api.anthropic.com/v1/agents "${H[@]}" -d @-
```

If the API rejects turning off individual MCP tools, remove the `configs` list and rely on the instructions instead.
