# Setup Steps — Detailed Guide

This guide walks you through every click needed to get the AI Shorts Factory running.

---

## Prerequisites

Before you start, make sure you have:

- [ ] An n8n instance running (local or cloud)
  - Local install: `npx n8n` or `docker run -it --rm --name n8n -p 5678:5678 docker.n8n.io/n8nio/n8n`
  - Cloud: [n8n.cloud](https://n8n.cloud)
- [ ] An OpenAI account with API access ([platform.openai.com](https://platform.openai.com))
- [ ] A Google account

---

## Part 1 — Create Your Google Sheet

### 1.1 Create the Spreadsheet

1. Go to [sheets.google.com](https://sheets.google.com)
2. Click the **+ Blank** button to create a new spreadsheet
3. Click the title "Untitled spreadsheet" at the top and rename it to: `AI Shorts Factory`

### 1.2 Add Column Headers

Click cell **A1** and type the following headers across the first row:

| Cell | Column Header |
|------|--------------|
| A1   | ID           |
| B1   | Theme        |
| C1   | Character    |
| D1   | Script       |
| E1   | Image Prompt |
| F1   | Video Prompt |
| G1   | YouTube Title |
| H1   | YouTube Description |
| I1   | Hashtags     |
| J1   | Status       |

**Tip:** You can copy the first line from `data/sample_rows.csv` and paste it directly into A1.

### 1.3 Add Your First Test Row

In **Row 2**, add:

| Column | Value |
|--------|-------|
| A2     | 1     |
| B2     | Football revenge moment |
| C2     | Leon, young fictional football player |
| D2–I2  | (leave blank — the workflow fills these) |
| J2     | new   |

### 1.4 Copy Your Spreadsheet ID

Look at the URL in your browser. It will look like:
```
https://docs.google.com/spreadsheets/d/1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgVE2upms/edit
```

The long string between `/d/` and `/edit` is your **Spreadsheet ID**.
Copy it — you'll need it when configuring the n8n nodes.

---

## Part 2 — Set Up n8n Credentials

### 2.1 Google Sheets OAuth2 Credential

**First, create a Google Cloud project:**

1. Go to [console.cloud.google.com](https://console.cloud.google.com)
2. Click **Select a project** → **New Project**
3. Name it `n8n-ai-shorts` and click **Create**
4. In the search bar, search for **"Google Sheets API"** and click **Enable**
5. Go to **APIs & Services → Credentials**
6. Click **+ Create Credentials → OAuth 2.0 Client IDs**
7. Application type: **Web application**
8. Under **Authorized redirect URIs**, add:
   - For local n8n: `http://localhost:5678/rest/oauth2-credential/callback`
   - For cloud n8n: `https://YOUR-N8N-DOMAIN/rest/oauth2-credential/callback`
9. Click **Create** — copy your **Client ID** and **Client Secret**

**Now add the credential in n8n:**

1. In n8n, click **Settings** (gear icon, bottom left) → **Credentials**
2. Click **+ Add Credential**
3. Search for `Google Sheets OAuth2 API` and click it
4. Paste your **Client ID** and **Client Secret**
5. Click **Connect my account** and follow the Google sign-in flow
6. Make sure the credential name is exactly: `Google Sheets account`
7. Click **Save**

### 2.2 OpenAI API Credential

1. In n8n, go to **Settings → Credentials → + Add Credential**
2. Search for `OpenAI` and select **OpenAI API**
3. Go to [platform.openai.com/api-keys](https://platform.openai.com/api-keys)
4. Click **+ Create new secret key**, name it `n8n-ai-shorts`, copy the key
5. Paste the API key into n8n
6. Make sure the credential name is exactly: `OpenAI account`
7. Click **Save**

---

## Part 3 — Import and Configure the Workflow

### 3.1 Import the Workflow

1. In n8n, click **Workflows** in the left sidebar
2. Click the **+** button or **Add Workflow**
3. Click **Import from File**
4. Select: `ai-shorts-factory/n8n/ai-shorts-generator.workflow.json`
5. The workflow opens with 7 nodes visible

### 3.2 Configure the Google Sheets Nodes

**You need to do this for TWO nodes: "Read Google Sheet" and "Update Google Sheet Row"**

For each of these nodes:
1. Double-click the node to open it
2. In the **Document** field: click the dropdown, select **By ID**, paste your Spreadsheet ID
3. In the **Sheet Name** field: type `Sheet1` (or the exact tab name in your spreadsheet)
4. Under **Credential to connect with**: select `Google Sheets account`
5. Click **Close** or **Save**

### 3.3 Configure the OpenAI Node

1. Double-click the **"Call OpenAI API"** node
2. Under **Credential to connect with**: select `OpenAI account`
3. Click **Close**

### 3.4 Save the Workflow

Click **Save** in the top right corner.

---

## Part 4 — Run Your First Test

1. Make sure your Google Sheet has at least one row with `Status = new`
2. In n8n, with the workflow open, click the **"Manual Trigger"** node
3. Click **"Execute Workflow"** (the play button in the top right toolbar)
4. Watch the nodes light up:
   - Green = success
   - Red = error (click the node to see the error message)
5. The workflow processes one row at a time. For 4 "new" rows, it runs 4 times.
6. After execution: open your Google Sheet
7. The blank columns D–J should now be filled in
8. Column J (Status) should now show `script_ready`

---

## Part 5 — Enable Automatic Scheduling (Optional)

Once the manual test works:

1. In the workflow editor, find the **"Schedule Trigger (Optional)"** node (it's greyed out/disabled)
2. Double-click it to open
3. Change the interval to your preference (every 6 hours is the default)
4. Click the three-dot menu on the node → **Enable**
5. Right-click the **"Manual Trigger"** node → **Disable** (or just leave both active)
6. Click the **Active** toggle in the top right of the workflow editor
7. The workflow will now run automatically on schedule

---

## Troubleshooting

### "The workflow did not find any rows with Status = new"
- Make sure the Status column contains exactly `new` (lowercase, no spaces)
- Check that the column header in your sheet is exactly `Status`

### "Google Sheets credential error"
- Re-check that your Spreadsheet ID is correct (no extra spaces)
- Make sure the sheet tab is named exactly `Sheet1`
- Try reconnecting the Google OAuth credential

### "OpenAI error 401 Unauthorized"
- Your API key is wrong or has expired — generate a new one
- Make sure there are no extra spaces when pasting the key

### "OpenAI error 429 Too Many Requests"
- You've hit the rate limit. Wait 60 seconds and try again.
- Consider upgrading your OpenAI plan if this happens often.

### "Could not parse AI JSON response"
- This rarely happens but means OpenAI didn't return valid JSON.
- Re-run the workflow — it will retry that row since it's still `new`.

### The workflow runs but nothing changes in Google Sheets
- Check the "Update Google Sheet Row" node — the ID must match exactly.
- Make sure the ID in your sheet (column A) is a plain number, not formatted.
