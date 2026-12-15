# Request: add a `get_message_attachment` tool to the TextUs MCP connector

**For:** Kevin
**From:** Jeremy (Express Pros demo / TextUs MCP Agent)
**Effort:** small, one new tool. No new TextUs API needed.

## The problem

When someone texts a photo (for example a time card), the agent can see the attachment in `get_message` or `get_conversation_timeline`, but it can't look at the image. Those tools return links (`url` on CloudFront, `downloadUrl` on S3), and claude.ai won't open links from inside a chat. Today the agent has to ask a person to drag the photo into the chat by hand.

## The fix

Add one tool that downloads the image **on the MCP server** and returns it as an MCP **image** result, not a link. The agent then sees the photo directly in the tool result.

All the data is already there. Here is the attachment as `get_message` returns it today (message `g4xkw0D` in the demo account, URLs shortened):

```json
"attachments": {
  "members": [
    {
      "@type": "Attachment",
      "id": "/attachments/P2aqE8",
      "url": "https://d102db3xk128jm.cloudfront.net/eyJidWNrZXQiOi...",
      "downloadUrl": "https://s3.amazonaws.com/attachments.next.textus.com/62b8...jpeg?X-Amz-...",
      "contentType": "image/jpeg",
      "size": 117318,
      "width": 1080,
      "height": 1440,
      "originalFilename": null
    }
  ],
  "totalItems": 1
}
```

## Tool spec

- **Name:** `get_message_attachment`
- **Description (the agent reads this):** "Download an image attached to a TextUs message and return it so you can see it. Use this when a message has attachments, e.g. a texted time card photo. Takes the message id; optionally which attachment (0-based index, default 0)."
- **Inputs:**
  - `message_id` (string, required). Same format `get_message` accepts: `'g4xkw0D'` or `'/messages/g4xkw0D'`.
  - `index` (integer, optional, default 0)
- **Steps:**
  1. Fetch the message with the same code `get_message` uses. Fetch fresh every time, because `downloadUrl` is signed and expires after a few hours.
  2. Pick `attachments.members[index]`. If there's none, return a text error.
  3. If `contentType` doesn't start with `image/`, return a text result with the filename, type and size, not the file.
  4. Download the bytes. Try `downloadUrl` first and fall back to `url`.
  5. Return **two** content items:
     - an `image` item with the base64 data and `mimeType`
     - a short `text` item, e.g. `"image/jpeg, 1080x1440, 117 KB, from message g4xkw0D"`
- **Size:** keep images reasonably small. If an image is over about 1 MB or 2000 px on a side, shrink it before returning it. Phone photos can be several MB, and AI platforms cap image size.
- **Errors:** return a text result saying what failed (no attachment, download failed, not an image) instead of throwing, so the agent can tell the user.

## Sample code: TypeScript (`@modelcontextprotocol/sdk`)

`getMessage` stands for whatever helper `get_message` already uses to call TextUs.

```ts
import { z } from "zod";

server.registerTool(
  "get_message_attachment",
  {
    title: "Get message attachment",
    description:
      "Download an image attached to a TextUs message and return it so you can see it. " +
      "Use when a message has attachments, e.g. a texted time card photo.",
    inputSchema: {
      message_id: z.string().describe("Message slug/id, e.g. 'g4xkw0D' or '/messages/g4xkw0D'"),
      index: z.number().int().min(0).default(0).describe("Which attachment (0-based)"),
    },
  },
  async ({ message_id, index }) => {
    const id = message_id.replace(/^\/?messages\//, "");
    const msg = await getMessage(id); // existing helper used by get_message
    const att = msg?.attachments?.members?.[index];
    if (!att) {
      return { content: [{ type: "text", text: `No attachment #${index} on message ${id}.` }] };
    }
    const kb = Math.round(att.size / 1024);
    if (!att.contentType?.startsWith("image/")) {
      return {
        content: [{ type: "text", text: `Attachment is ${att.contentType} (${kb} KB), not an image.` }],
      };
    }

    let res = await fetch(att.downloadUrl);
    if (!res.ok) res = await fetch(att.url);
    if (!res.ok) {
      return { content: [{ type: "text", text: `Download failed (HTTP ${res.status}).` }] };
    }
    const bytes = Buffer.from(await res.arrayBuffer());
    // Optional: shrink large images (e.g. with sharp) before encoding.

    return {
      content: [
        { type: "image", data: bytes.toString("base64"), mimeType: att.contentType },
        { type: "text", text: `${att.contentType}, ${att.width}x${att.height}, ${kb} KB, from message ${id}` },
      ],
    };
  }
);
```

## Sample code: Python (FastMCP)

```python
import httpx
from mcp.server.fastmcp import FastMCP, Image

@mcp.tool()
async def get_message_attachment(message_id: str, index: int = 0):
    """Download an image attached to a TextUs message and return it so you can see it.
    Use when a message has attachments, e.g. a texted time card photo."""
    mid = message_id.removeprefix("/").removeprefix("messages/")
    msg = await get_message_raw(mid)  # existing helper used by get_message
    members = (msg.get("attachments") or {}).get("members") or []
    if index >= len(members):
        return f"No attachment #{index} on message {mid}."
    att = members[index]
    ctype = att.get("contentType") or ""
    if not ctype.startswith("image/"):
        return f"Attachment is {ctype} ({att.get('size', 0) // 1024} KB), not an image."

    async with httpx.AsyncClient(timeout=30) as client:
        r = await client.get(att["downloadUrl"])
        if r.status_code != 200:
            r = await client.get(att["url"])
        if r.status_code != 200:
            return f"Download failed (HTTP {r.status_code})."
    # Optional: shrink large images (e.g. with Pillow) before returning.
    return Image(data=r.content, format=ctype.split("/")[1])
```

## How to test

1. Redeploy the connector.
2. In a claude.ai chat with the connector on, ask: *"Use get_message_attachment on message g4xkw0D in textus-jeremy-customer-demo-primary and tell me what you see."*
3. Expected result: Claude describes a handwritten-style weekly time card for **Jordan Reyes, badge 40718, week of 12/7/26**, with the Wednesday clock-out missing and no Friday punches.

## Notes

- **Permissions:** the tool only reads. It's as safe as `get_message`.
- **Other platforms:** Claude handles image results from MCP tools. Before we tell customers this works in other platforms, check that Copilot Studio and ChatGPT do too.
- **Demo agent:** once this is live, I'll update the TextUs MCP Agent instructions to call `get_message_attachment` first and only ask for a drag-in if it fails.
