# 🤖 AI-Powered RSS → LinkedIn & Gmail Auto-Publisher

> **Built with n8n** — A fully automated content pipeline that reads RSS feeds, rewrites articles into polished LinkedIn posts using AI, publishes them, and keeps you notified via Gmail. Set it once, let it run forever.

---

## 🖼️ Workflow Preview

![n8n Workflow Screenshot](workflow-screenshot.png)

---

## ✨ Overview

Staying active on LinkedIn takes time — finding content, writing posts, formatting, publishing. This workflow eliminates all of that. It wakes up on a schedule, grabs fresh articles from any RSS feed, hands them to an AI agent that rewrites them in your voice, pushes the post to LinkedIn, and fires off a Gmail confirmation so you always know what went live.

No manual work. No missed days. Just consistent, high-quality content on autopilot.

---

## 🔁 How It Works — Step by Step

| Step | Node | What Happens |
|------|------|-------------|
| 1 | **Schedule Trigger** | Wakes the workflow on your chosen interval (hourly, daily, etc.) |
| 2 | **RSS Read** | Fetches up to 20 latest items from your configured RSS feed |
| 3 | **Limit** | Keeps only the 2 freshest articles to prevent over-posting |
| 4 | **AI Agent** | Rewrites each article into an engaging, human-sounding LinkedIn post |
| 5 | **OpenRouter Chat Model** | Powers the AI Agent (supports GPT-4, Claude, Mistral, and more) |
| 6 | **HTTP Request** | POSTs the generated content to LinkedIn via the official API |
| 7 | **Code in JavaScript** | Handles custom formatting or data transformation before emailing |
| 8 | **Send a message (Gmail)** | Sends you a summary of what was published |

---

## 🗺️ Workflow Architecture

```
┌─────────────────┐
│ Schedule Trigger│
└────────┬────────┘
         │ 1 item
         ▼
┌─────────────────┐
│    RSS Read     │  ← Fetches 20 items
└────────┬────────┘
         │ 20 items
         ▼
┌─────────────────┐
│     Limit       │  ← Filters to 2 items
└────────┬────────┘
         │ 2 items
         ▼
┌─────────────────┐     ┌──────────────────────┐
│    AI Agent     │◄────│ OpenRouter Chat Model │
└────────┬────────┘     └──────────────────────┘
         │ 2 items
    ┌────┴────┐
    │         │
    ▼         ▼
┌────────┐  ┌───────────────────┐
│LinkedIn│  │ Code in JavaScript│
│  POST  │  └────────┬──────────┘
└────────┘           │ 1 item
                     ▼
              ┌─────────────┐
              │    Gmail    │
              │  Notify Me  │
              └─────────────┘
```

---

## ⚙️ Prerequisites

Make sure these are ready before you import the workflow:

- **n8n** v1.0+ — self-hosted or cloud (n8n.cloud)
- **OpenRouter account** — grab your API key at [openrouter.ai](https://openrouter.ai)
- **LinkedIn Developer App** — OAuth2 credentials (Client ID + Secret) from [LinkedIn Developers](https://www.linkedin.com/developers/)
- **Google account** — Gmail connected via OAuth2 in n8n
- **An RSS feed URL** — any blog, news site, or newsletter you want to pull from

---

## 🚀 Setup Guide

### Step 1 — Import the Workflow

1. Open your n8n instance
2. Click **Workflows** → **Import from file**
3. Upload `workflow.json` from this repo

### Step 2 — Add Your Credentials

Go to **Settings → Credentials** in n8n and create the following:

| Credential Type | Node That Uses It |
|----------------|-------------------|
| OpenRouter API Key | OpenRouter Chat Model |
| LinkedIn OAuth2 API | HTTP Request (LinkedIn) |
| Gmail OAuth2 API | Send a message |

### Step 3 — Set Your RSS Feed URL

Open the **RSS Read** node → paste your feed URL in the **Feed URL** field.

Some ideas:
- `https://feeds.feedburner.com/TechCrunch` — TechCrunch
- `https://hnrss.org/frontpage` — Hacker News
- Any Medium publication, Substack, or company blog feed

### Step 4 — Tune the AI Prompt

Open the **AI Agent** node and customize the system prompt to match your tone. For example:

```
You are a LinkedIn thought leader in the AI and tech space.
Rewrite the following article as a punchy, insightful LinkedIn post
in first person. Keep it under 200 words. End with a question to
drive engagement. No hashtags.
```

### Step 5 — Configure the Schedule

Open **Schedule Trigger** → set your preferred run time. Suggestions:

- **Daily at 8:00 AM** — great for morning content
- **Every weekday** — keeps weekends free
- **Every 6 hours** — for high-volume feeds

### Step 6 — Test & Activate

1. Click **Execute Workflow** to do a dry run
2. Check LinkedIn and your Gmail inbox to verify
3. Toggle the workflow to **Active** ✅

---

## 🛠️ Customization Ideas

**Change the AI model** — In the OpenRouter Chat Model node, swap to any supported model: `gpt-4o`, `claude-3-5-sonnet`, `mistral-large`, etc.

**Post to multiple platforms** — Duplicate the HTTP Request node and point it to Twitter/X, Facebook, or a Webflow CMS endpoint.

**Add a human approval step** — Insert a **Wait** node between the AI Agent and LinkedIn POST so you can review before it goes live.

**Filter by keyword** — Add an **IF** node after RSS Read to only process articles containing specific keywords relevant to your niche.

**Slack/Discord instead of Gmail** — Swap the Gmail node for a Slack or Discord notification to get alerts in your team channel.

---

## 📂 Repository Structure

```
├── workflow.json            # Import this into n8n
├── workflow-screenshot.png  # Workflow canvas preview
└── README.md                # You're reading it
```

---

## 🤝 Contributing

Got improvements? Found a bug? Open a PR or raise an issue. Contributions are welcome — especially better AI prompts, new output channels, or error-handling improvements.


---

## 💬 Questions?

Open an issue in this repo and I'll get back to you. If this workflow saved you time, consider leaving a ⭐ — it helps others find it too.
