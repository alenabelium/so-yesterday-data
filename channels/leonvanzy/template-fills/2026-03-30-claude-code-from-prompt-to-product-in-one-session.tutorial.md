---
video_id: sZPG0weEjw8
template_id: tutorial
template_version: 1
source_summary: ../summaries/2026-03-30-claude-code-from-prompt-to-product-in-one-session.md
source_transcript: ../transcripts/2026-03-30-claude-code-from-prompt-to-product-in-one-session.md
source_summary_hash: sha256:21e3d440b27508f8674ebe4196e0c7fc7ddd9c3a3bee98b080f1a82e95282cee
source_transcript_hash: sha256:91796f1deccee1e4d61924237f9194f4f9f2dbbc71fe2dafafc09f339769c47d
fill_id: 5b6774f0-2df9-44cd-8e16-3c731f1ceebb
published_at: '2026-12-19T16:32:38.034742'
key_points_suppressed: true
provenance: agent:template-fill-v1
---

## Headline takeaway

Build a production-ready AI brand monitor that scrapes user-facing LLM responses and runs reliably at scale with background queues.

## Prerequisites

### Bright Data account
- **Kind**: account
- **Note**: Free trial available; use coupon code 'LeonFunSale' for $20 credit.

### Node.js
- **Kind**: tool
- **Note**: Required to run npm install and the Next.js dev server.

### Code editor
- **Kind**: tool
- **Note**: VS Code or Cursor; any editor with a terminal works.

### Coding agent
- **Kind**: tool
- **Note**: Claude Code or Cursor; the tutorial uses Cursor with Opus 4.6.

### Basic Next.js knowledge
- **Kind**: knowledge
- **Note**: Familiarity with React, SQLite, and Drizzle ORM helps.

## Steps

### Set up the boilerplate project
- **Timestamp**: [06:43](https://www.youtube.com/watch?v=sZPG0weEjw8&t=403)
- **Action**: Clone the boilerplate repository from the description, open it in your code editor, and install dependencies with npm install.
- **Command Or Clicks**: npm install

### Start the dev server and explore the app
- **Timestamp**: [07:30](https://www.youtube.com/watch?v=sZPG0weEjw8&t=450)
- **Action**: Run the dev server and open the app to see the basic UI with projects, prompts, and providers. The run scan button does nothing yet.
- **Command Or Clicks**: npm run dev

### Sign up for Bright Data and get API key
- **Timestamp**: [14:50](https://www.youtube.com/watch?v=sZPG0weEjw8&t=890)
- **Action**: Sign up for a free Bright Data trial, go to account settings, users and API keys, and refresh/copy the API key.
- **Command Or Clicks**: Account Settings > Users and API Keys > Refresh Key

### Configure environment variables
- **Timestamp**: [14:50](https://www.youtube.com/watch?v=sZPG0weEjw8&t=890)
- **Action**: Rename the env.example file to .env and paste your Bright Data API key. The template already includes dataset IDs for all providers.
- **Command Or Clicks**: Rename env.example to .env

### Find dataset IDs in Bright Data scraper library
- **Timestamp**: [16:18](https://www.youtube.com/watch?v=sZPG0weEjw8&t=978)
- **Action**: In the Bright Data dashboard, go to web scrapers, search for a provider like ChatGPT, and copy the dataset ID from the URL (the value starting with 'gd_').
- **Command Or Clicks**: Web Scrapers > Scraper Library > ChatGPT > Copy dataset ID from URL

### Provide context to the coding agent
- **Timestamp**: [17:57](https://www.youtube.com/watch?v=sZPG0weEjw8&t=1077)
- **Action**: Switch to plan mode and paste the relevant Bright Data documentation (intro to AI scrapers, synchronous requests, monitor progress, snapshot data) into the chat to give the agent context.
- **Command Or Clicks**: Switch to Plan Mode

### Request an implementation plan
- **Timestamp**: [20:11](https://www.youtube.com/watch?v=sZPG0weEjw8&t=1211)
- **Action**: Describe the desired workflow: trigger, poll, and download results for each provider, show progress cards, and display whether the brand was mentioned. Mention that providers may require different inputs and return different response shapes.

### Implement the run scan button
- **Timestamp**: [21:29](https://www.youtube.com/watch?v=sZPG0weEjw8&t=1289)
- **Action**: Switch to agent mode and let the coding agent implement the scan functionality. Restart the dev server and test with SER API only, then with ChatGPT and Copilot.
- **Command Or Clicks**: Ctrl+E to switch to Agent Mode

### Fix Copilot scraping failure
- **Timestamp**: [23:29](https://www.youtube.com/watch?v=sZPG0weEjw8&t=1409)
- **Action**: When Copilot fails, copy the example request from Bright Data's Copilot scraper page and paste it into the chat. The agent fixes the URL and makes the country field optional.
- **Command Or Clicks**: Copy example request from Bright Data Copilot scraper

### Add background queue with Inngest
- **Timestamp**: [27:55](https://www.youtube.com/watch?v=sZPG0weEjw8&t=1675)
- **Action**: Start a new session and instruct the agent to move the scan functionality into an asynchronous process using Inngest, allowing parallel runs, retries, and concurrency limits.
- **Command Or Clicks**: npm dlx ingest@latest dev

### Test the Inngest integration
- **Timestamp**: [30:14](https://www.youtube.com/watch?v=sZPG0weEjw8&t=1814)
- **Action**: Start the Inngest dev server, open the dashboard, create a new project, run a scan, and verify that jobs appear and complete. Test that jobs can be rerun on failure.
- **Command Or Clicks**: npm dlx ingest@latest dev

## Gotchas

### Claude Code CLI may have a bug or downtime; if you get an error, switch to Cursor or another agent.
- **Severity**: heads_up
- **Timestamp**: [07:30](https://www.youtube.com/watch?v=sZPG0weEjw8&t=450)

### Do not hard-code the country field; some providers don't support it and it can cause validation errors.
- **Severity**: blocking
- **Timestamp**: [23:29](https://www.youtube.com/watch?v=sZPG0weEjw8&t=1409)

### Use your own Bright Data API key; the one shown in the video will be deleted after recording.
- **Severity**: serious
- **Timestamp**: [14:50](https://www.youtube.com/watch?v=sZPG0weEjw8&t=890)

## Where to go next

Next, add scheduled scans with Inngest to track drift in LLM responses, and set up alerts for when your brand's mentions change. Check out the video on building beautiful UIs with Stitch and Claude Code.

## Concepts surfaced

[[ai-agents]] · [[web-scraping]] · [[background-jobs]] · [[brand-monitoring]] · [[context-engineering]]
