# 📊 SAP Training Feedback Loop Tracker — N8N Automation Workflow

An AI-powered automated feedback tracking system for SAP training programs, built using N8N, OpenAI GPT-4o-mini, Google Sheets, and Gmail.

---

## 🚨 Problem Statement

After SAP training sessions, feedback comes in through Google Forms but nobody systematically tracks it or acts on it in real time. Low scores go unnoticed, learning gaps are never addressed, and there is no weekly visibility into training effectiveness.

---

## ✅ Solution

This N8N workflow automatically:
- Monitors Google Form responses in real time
- Flags low scores (≤ 3/5) instantly
- Uses OpenAI to analyze sentiment, identify learning gaps, and recommend interventions
- Logs all responses to a Google Sheets dashboard
- Sends instant Gmail alerts for low scores
- Delivers a professional AI-generated Weekly Digest every Monday at 9 AM

---

## 🏗️ Workflow Architecture

```
Google Sheets Trigger (New Form Response)
        ↓
Filter — Is Rating ≤ 3?
        ↓
OpenAI GPT-4o-mini — Analyze Feedback
        ↓
Code Node — Parse & Merge Data
        ↓
Google Sheets — Log to AM Dashboard
        ↓
IF — Low Score Alert Needed?
        ↓
Gmail — Instant Low Score Alert
```

**Weekly Digest (Parallel Flow):**
```
Schedule — Every Monday 9 AM
        ↓
Google Sheets — Read Last 7 Days
        ↓
Code — Aggregate Weekly Stats
        ↓
OpenAI — Generate Weekly Summary
        ↓
Gmail — Weekly Digest Email
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| N8N Cloud | Workflow automation engine |
| Google Forms | Feedback collection |
| Google Sheets | Response storage & AM Dashboard |
| OpenAI GPT-4o-mini | Sentiment analysis & gap identification |
| Gmail | Alert & digest delivery |
| JavaScript | Data parsing & transformation |

---

## 📧 Sample Weekly Digest Output

- **Total Responses:** 3
- **Average Score:** 3.0 / 5
- **Low Score Alerts:** 1
- **High Urgency Flags:** 1
- **AI Summary:** Identifies key gaps, flags low-scoring modules, recommends interventions

---

## 🤖 AI Analysis Fields Generated

| Field | Description |
|---|---|
| `ai_sentiment` | Positive / Neutral / Negative |
| `ai_key_gap` | Identified learning gap |
| `ai_intervention` | Recommended training intervention |
| `ai_urgency` | Low / Medium / High |

---

## 🚀 Setup Instructions

### Prerequisites
- N8N Cloud account (free tier works)
- Google account (Forms + Sheets + Gmail)
- OpenAI API key

### Steps

1. **Import the workflow**
   - Download `n8n-feedback-tracker-workflow.json`
   - In N8N → Add Workflow → Import from File

2. **Set up Google Form**
   - Create a form with these fields:
     - Learner Name (Short answer)
     - SAP Module (Dropdown: MM, SD, FI, CO, HCM)
     - Delivery Mode (Dropdown: ILT, WBT, Blended)
     - Overall Training Rating (Linear scale 1-5)
     - Was content relevant? (Linear scale 1-5)
     - Was trainer effective? (Linear scale 1-5)
     - What was most useful? (Paragraph)
     - What could be improved? (Paragraph)
   - Link form to Google Sheets

3. **Configure credentials in N8N**
   - Google Sheets OAuth2
   - OpenAI API Key
   - Gmail OAuth2

4. **Update node settings**
   - Google Sheets Trigger → select your spreadsheet
   - Gmail nodes → update recipient email
   - Activate the workflow

---

## 📁 Files in This Repository

| File | Description |
|---|---|
| `n8n-feedback-tracker-workflow.json` | Importable N8N workflow |
| `README.md` | Project documentation |

---

## 👤 Author

**Suresh**
- Building AI-powered automation workflows for L&D and SAP training
- Tools: N8N, Python, OpenAI, Streamlit, Google Workspace

---

## 📄 License

MIT License — free to use and modify
