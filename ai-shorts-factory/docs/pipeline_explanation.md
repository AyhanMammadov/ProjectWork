# Pipeline Explanation — How It Works Inside

This document explains what each node does and why it's there.

---

## Overview

```
[Manual Trigger]
        |
[Read Google Sheet]  ← reads ALL rows from the sheet
        |
[Is Status New?]     ← filters: only rows where Status = "new" pass through
        |  (true branch)
[Prepare AI Prompt]  ← builds the OpenAI request body using Theme + Character
        |
[Call OpenAI API]    ← sends the request to OpenAI, gets JSON back
        |
[Parse AI Response]  ← extracts script, prompts, title, etc. from AI output
        |
[Update Google Sheet Row]  ← writes all fields back and sets Status = "script_ready"
```

Rows where Status is NOT "new" (e.g. `script_ready`, `error`) are silently skipped.

---

## Node 1 — Manual Trigger

**What it does:** Starts the whole workflow when you click "Execute Workflow" in n8n.

**Why it's there:** For Phase 1, manual control is safer. You run it when you're ready.
There is also a Schedule Trigger node (disabled by default) that you can enable
to run the workflow automatically every 6 hours.

**Output:** A single empty item that kicks off the chain.

---

## Node 2 — Read Google Sheet

**What it does:** Reads every row from your spreadsheet and returns them as individual items.

**Why it's there:** The workflow needs to know what content to generate.
All content ideas live in the sheet.

**Output:** One item per row. Each item looks like:
```json
{
  "ID": "1",
  "Theme": "Football revenge moment",
  "Character": "Leon, young fictional football player",
  "Script": "",
  "Image Prompt": "",
  "Status": "new",
  ...
}
```

**Important:** All rows are read — including already-processed ones.
The next node filters down to only the new ones.

---

## Node 3 — Is Status New? (IF node)

**What it does:** Checks if `Status` equals `"new"` for each item.

**Why it's there:** Without this filter, the workflow would re-generate content
for rows that are already done, wasting API calls and overwriting good content.

**Output:**
- **True branch (green):** Items where Status = "new" → continue to generation
- **False branch (red):** Everything else → the workflow ends here for those items

This is the key "idempotency guard" — running the workflow twice is safe
because already-processed rows are skipped.

---

## Node 4 — Prepare AI Prompt (Code node)

**What it does:** Takes the row's Theme and Character and assembles the full
OpenAI API request body (a structured JSON object with model, messages, etc.).

**Why it's there:** The OpenAI API requires a specific request format with
a system message and a user message. This node builds that format cleanly
in JavaScript rather than trying to write a nested JSON inside the HTTP Request node.

**Key decisions made here:**
- Model: `gpt-4o` (best quality, reasonable cost)
- Temperature: `0.8` (creative but consistent)
- `response_format: { type: "json_object" }` — forces OpenAI to always return valid JSON
- Max tokens: 1200 (enough for all 6 fields)

**Output:** An item with a new field `api_request_body` containing the full request.

---

## Node 5 — Call OpenAI API (HTTP Request node)

**What it does:** Sends the prepared request body to OpenAI's chat completions endpoint
and returns the raw API response.

**Why HTTP Request instead of the OpenAI node?**
The generic HTTP Request node gives more control and works with any
API-compatible service (Azure OpenAI, Mistral, Ollama, etc.)
without changing the workflow structure. Swap the URL and you can use any provider.

**Endpoint:** `https://api.openai.com/v1/chat/completions`

**Output:** The raw OpenAI API response, which looks like:
```json
{
  "choices": [
    {
      "message": {
        "content": "{\"script\": \"...\", \"image_prompt\": \"...\", ...}"
      }
    }
  ],
  "usage": { "total_tokens": 847 }
}
```

---

## Node 6 — Parse AI Response (Code node)

**What it does:**
1. Extracts `choices[0].message.content` from the OpenAI response
2. Parses it as JSON
3. Retrieves the original row data (ID) from the "Prepare AI Prompt" node
4. Fills in any missing fields with a placeholder
5. Prepares the final object to write back to Google Sheets

**Why it's there:** The HTTP Request node returns a complex nested object.
This node flattens it into a clean, flat object matching the Google Sheet's columns.

**Paired item access:** n8n pairs each item flowing through the workflow.
`$('Prepare AI Prompt').item.json` retrieves the data from that exact row's
run through the Prepare AI Prompt node — not from a different row.

**Output:**
```json
{
  "ID": "1",
  "Script": "[0-3s HOOK] The stadium roars...",
  "Image Prompt": "Cinematic low-angle shot...",
  "Video Prompt": "Open on extreme close-up...",
  "YouTube Title": "They Rejected Him. He Came Back.",
  "YouTube Description": "They told Leon he wasn't good enough at 16...",
  "Hashtags": "#FootballShorts #Shorts ...",
  "Status": "script_ready"
}
```

---

## Node 7 — Update Google Sheet Row

**What it does:** Finds the row where column A (ID) matches `$json.ID` and
overwrites the empty columns D–J with the AI-generated content.
Sets Status to `script_ready`.

**Why match by ID?** Row numbers can shift if rows are inserted or deleted.
Matching by the ID value in column A is more reliable.

**Matching column:** `ID` (column A) is used as the lookup key.
Every row in your sheet MUST have a unique ID for this to work correctly.

---

## AI Output Format

The AI is instructed to return this exact JSON structure:

```json
{
  "script": "Complete 30-second script with timestamps",
  "image_prompt": "Detailed AI image generation prompt",
  "video_prompt": "Detailed AI video generation prompt",
  "youtube_title": "Catchy title under 60 characters",
  "youtube_description": "2-3 sentence description",
  "hashtags": "#tag1 #tag2 #tag3"
}
```

Using `response_format: { type: "json_object" }` ensures OpenAI always
returns parseable JSON, eliminating most parsing errors.

---

## Status Flow

```
[new] → workflow picks it up → AI generates content → [script_ready]

[script_ready] → workflow skips it (IF node filters it out)
```

Future phases will add more statuses:
- `image_pending` → image being generated
- `video_pending` → video being generated
- `upload_pending` → ready to upload to YouTube
- `published` → live on YouTube
- `error` → something failed, needs manual review

---

## Cost Estimate (OpenAI gpt-4o)

Each row uses approximately 400–800 tokens input + 600–900 tokens output.
At gpt-4o pricing (as of 2024):
- ~$0.005 to $0.012 per row

For 10 rows: ~$0.05–$0.12
For 100 rows: ~$0.50–$1.20

To reduce costs, swap `gpt-4o` for `gpt-4o-mini` in the Prepare AI Prompt
node — quality will be slightly lower but the cost drops by ~85%.

---

## Security Notes

- Never share your OpenAI API key publicly.
- Never commit your `.env` file to git.
- The Google Sheets OAuth token is stored securely inside n8n's credential vault.
- This workflow only reads and writes to the one spreadsheet you configure.
