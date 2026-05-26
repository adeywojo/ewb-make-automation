# 🌿 The Empowered Woman Blog — Make.com Automation Setup Guide

## Overview

5 Make.com scenarios that automate your entire content pipeline. Pinterest excluded (manual).

---

## WHAT EACH SCENARIO DOES

| # | Scenario | Trigger | What It Does |
|---|----------|---------|-------------|
| 1 | Weekly Content Brain | Every Monday 7am | Claude generates 14 ideas → saves to Notion calendar |
| 2 | Asset Generation Engine | New Notion entry (Status: Idea) | Claude writes script, caption, hashtags, thumbnail text → updates Notion |
| 3 | Social Publisher | Notion Status → "Ready to Publish" | Posts image to Instagram + text to Facebook automatically |
| 4 | YouTube Scheduler | New video file in Google Drive folder | Uploads to YouTube as Private + saves URL to Notion |
| 5 | Blog + Newsletter | Notion Status → "Ready to Publish" + Blog entry | Claude writes full post → WordPress publishes → Mailerlite sends newsletter |

---

## STEP 1 — GET YOUR API KEYS

| Service | Where to Get It |
|---------|----------------|
| **Anthropic (Claude)** | https://console.anthropic.com → API Keys |
| **Mailerlite** | app.mailerlite.com → Integrations → API → Generate new token |
| **WordPress** | Your WP Admin → Users → Application Passwords |

---

## STEP 2 — SET UP CONNECTIONS IN MAKE.COM

Go to Make.com → Connections → Add and connect:

1. **Notion** — Click "Add" → sign in with your Notion account → grant access
2. **Google (for Drive + YouTube)** — Click "Add" → sign in with Google → grant Drive + YouTube scopes
3. **Instagram Business** — Requires Meta Business Manager. Connect via Facebook Business
4. **Facebook Pages** — Connect via your Facebook account → select your page
5. **WordPress** — Enter your site URL, username, and Application Password

After each connection is made, **note the Connection ID** — you'll need it when importing the blueprints.

---

## STEP 3 — IMPORT THE BLUEPRINTS

For each of the 5 JSON files:

1. Go to Make.com → **Scenarios** → **New Scenario**
2. Click the **three dots (...)** menu → **Import Blueprint**
3. Upload the JSON file
4. The scenario will load with placeholder values you need to fill in

---

## STEP 4 — REPLACE ALL PLACEHOLDERS

Search each scenario for these placeholders and replace them:

| Placeholder | Replace With |
|-------------|-------------|
| `REPLACE_WITH_YOUR_ANTHROPIC_API_KEY` | Your Anthropic API key |
| `REPLACE_WITH_YOUR_NOTION_CONNECTION_ID` | Your Make.com Notion connection ID |
| `REPLACE_WITH_YOUR_INSTAGRAM_CONNECTION_ID` | Your Make.com Instagram connection ID |
| `REPLACE_WITH_YOUR_FACEBOOK_CONNECTION_ID` | Your Make.com Facebook connection ID |
| `REPLACE_WITH_YOUR_FACEBOOK_PAGE_ID` | Your Facebook Page numeric ID |
| `REPLACE_WITH_YOUR_YOUTUBE_CONNECTION_ID` | Your Make.com Google/YouTube connection ID |
| `REPLACE_WITH_YOUR_GOOGLE_CONNECTION_ID` | Your Make.com Google Drive connection ID |
| `REPLACE_WITH_YOUR_GOOGLE_DRIVE_FOLDER_ID` | The Google Drive folder ID for video uploads |
| `REPLACE_WITH_YOUR_WORDPRESS_CONNECTION_ID` | Your Make.com WordPress connection ID |
| `REPLACE_WITH_YOUR_MAILERLITE_API_KEY` | Your Mailerlite API key |
| `REPLACE_WITH_YOUR_EMAIL@theempoweredwomanblog.com` | Your actual sending email address |
| `REPLACE_WITH_YOUR_MAILERLITE_GROUP_ID` | Your Mailerlite subscriber group/list ID |

---

## STEP 5 — YOUR WEEKLY WORKFLOW

```
Monday 7am  →  Scenario 1 runs automatically
               Claude generates 14 content ideas
               All saved to your Notion Content Calendar
                              ↓
               Scenario 2 runs automatically for each new entry
               Claude writes full scripts, captions, hashtags
               Everything saved back to Notion
                              ↓
You review the entries in Notion (takes ~15 min)
Check captions, approve scripts, add Canva design URL
                              ↓
For IMAGE POSTS (Instagram/Facebook):
  → Upload your Canva design → get public link → paste in Notion URL field
  → Change Status to "Ready to Publish"
  → Scenario 3 posts to Instagram + Facebook automatically ✅

For YOUTUBE VIDEOS:
  → Film + edit your video
  → Name the file to match the Notion entry title
  → Drop it into your Google Drive "EWB YouTube Uploads" folder
  → Scenario 4 uploads to YouTube as Private + saves URL to Notion ✅
  → Go to YouTube Studio → review → click Publish when ready

For BLOG POSTS:
  → Change Notion Status to "Ready to Publish" on Blog entry
  → Scenario 5 writes the full post → publishes to WordPress → sends newsletter ✅

Pinterest:  Manual (you're handling this yourself)
```

---

## NOTION CONTENT CALENDAR

Your Content Calendar database ID: `2c7aa883-be58-81d3-85f1-000bfba8bde3`

The **Status workflow** drives all automations:
```
Idea → Developing Idea → Ready to Publish → Published
```

- **Idea** → Triggers Scenario 2 (asset generation)
- **Ready to Publish** → Triggers Scenario 3 (social), Scenario 5 (blog)
- **Published** → Final state, updated automatically

---

## ESTIMATED MONTHLY COST

| Tool | Cost |
|------|------|
| Make.com Core | $9/mo |
| Claude API (Opus 4.7, ~56 calls/week) | ~$10-20/mo |
| Canva Pro | $15/mo |
| Mailerlite (up to 1,000 subs) | Free |
| **Total** | **~$34-44/mo** |

---

## TROUBLESHOOTING

**Scenario 2 not triggering?**
Notion webhooks can take 1-2 minutes. If it still doesn't trigger, switch to "Watch Records" polling (set to every 15 minutes) instead of instant trigger.

**Instagram posts failing?**
Make sure your Instagram account is a Business Account connected to a Facebook Page. Personal accounts cannot use the Graph API.

**Claude API returning empty?**
Check your API key and make sure the `anthropic-version` header is set to `2023-06-01`.

**WordPress publish failing?**
Generate an Application Password in WP Admin → Users → Your Profile → Application Passwords.
