# AI Shorts Factory — Phase 1: Script & Prompt Generator

An automated pipeline that reads football-themed YouTube Shorts ideas from Google Sheets
and fills them with AI-generated scripts, image prompts, video prompts, titles, descriptions,
and hashtags — all using fictional characters, zero real player names or club names.

---

## What This Does

You add a row to Google Sheets with a **Theme** and a **Character**.
n8n picks it up, sends it to OpenAI, gets back a full content package,
and writes it back to the same row. Status changes from `new` → `script_ready`.

---

## Quick Start (Step by Step)

### Step 1 — Create the Google Sheet

1. Go to [sheets.google.com](https://sheets.google.com) and create a new spreadsheet.
2. Name it **AI Shorts Factory**.
3. In **Row 1**, type these headers exactly (one per column, A through J):

```
A: ID
B: Theme
C: Character
D: Script
E: Image Prompt
F: Video Prompt
G: YouTube Title
H: YouTube Description
I: Hashtags
J: Status
```

4. Add a test row in **Row 2**:

```
A: 1
B: Football revenge moment
C: Leon, young fictional football player
D: (leave blank)
E: (leave blank)
F: (leave blank)
G: (leave blank)
H: (leave blank)
I: (leave blank)
J: new
```

5. Copy the **Spreadsheet ID** from the URL bar.
   URL looks like: `https://docs.google.com/spreadsheets/d/YOUR_SPREADSHEET_ID/edit`
   The long string between `/d/` and `/edit` is your ID.

---

### Step 2 — Connect Google Sheets to n8n

1. Open your n8n instance (local: `http://localhost:5678` or your cloud URL).
2. Go to **Settings → Credentials → Add Credential**.
3. Search for **Google Sheets OAuth2 API** and click it.
4. Follow the OAuth flow:
   - You'll need a Google Cloud project with the Sheets API enabled.
   - Create OAuth 2.0 credentials (Web application type).
   - Set the redirect URI to: `https://your-n8n-domain.com/rest/oauth2-credential/callback`
   - For localhost: `http://localhost:5678/rest/oauth2-credential/callback`
5. Save the credential as **"Google Sheets account"**.

---

### Step 3 — Add Your OpenAI API Key to n8n

1. Go to **Settings → Credentials → Add Credential**.
2. Search for **OpenAI API** and click it.
3. Paste your OpenAI API key (starts with `sk-...`).
4. Save the credential as **"OpenAI account"**.

---

### Step 4 — Import the Workflow into n8n

1. In n8n, click **Workflows** in the left menu.
2. Click **Add Workflow → Import from File**.
3. Select the file: `n8n/ai-shorts-generator.workflow.json`
4. The workflow opens in the editor.

**Configure the two Google Sheets nodes:**

5. Click the **"Read Google Sheet"** node.
   - Click the **Document** field and paste your Spreadsheet ID.
   - Set Sheet Name to **Sheet1**.
   - Under Credentials, select **"Google Sheets account"**.

6. Click the **"Update Google Sheet Row"** node.
   - Do the same: paste your Spreadsheet ID and set Sheet Name.
   - Under Credentials, select **"Google Sheets account"**.

7. Click the **"Call OpenAI API"** node.
   - Under Credentials, select **"OpenAI account"**.

8. Click **Save** (top right).

---

### Step 5 — Test the Workflow

1. Make sure your Google Sheet has at least one row with Status = `new`.
2. In n8n, click the **"Manual Trigger"** node.
3. Click **"Execute Workflow"** (the play button in the top right).
4. Watch the nodes light up green one by one.
5. When done, open your Google Sheet — the row should now be filled with a script,
   image prompt, video prompt, title, description, hashtags, and Status = `script_ready`.

---

### Step 6 — What to Do After the First Test Works

1. **Add more rows** to the sheet with new themes and characters. Set Status = `new`.
2. **Run the workflow again** — it will process only the new rows.
3. **Enable the Schedule trigger** (inside the workflow, there is a commented Schedule node):
   - Click the Schedule node, set it to run every hour or every day.
   - Activate the workflow using the toggle at the top right.
4. From now on, just add rows to the sheet — the workflow runs automatically.

---

## Project Files

```
ai-shorts-factory/
├── README.md                          ← You are here
├── .env.example                       ← Environment variables reference
├── n8n/
│   └── ai-shorts-generator.workflow.json   ← Import this into n8n
├── data/
│   └── sample_rows.csv                ← Sample data to paste into your sheet
├── prompts/
│   └── script_generation_prompt.txt   ← The exact prompt sent to OpenAI
└── docs/
    ├── setup_steps.md                 ← Detailed setup with screenshots guide
    └── pipeline_explanation.md        ← How the pipeline works internally
```

---

## Important Rules

- All characters must be **fictional**.
- Never use real footballer names, real club names, or real match footage.
- This is Phase 1 — script and prompt generation only.
- Video generation and YouTube upload are Phase 2 (not included here).

---

## Need Help?

- Check `docs/setup_steps.md` for detailed step-by-step instructions with what to click.
- Check `docs/pipeline_explanation.md` to understand how each node works.
- The AI prompt template is in `prompts/script_generation_prompt.txt`.
