---
video_id: CQeKmG1o85E
template_id: tutorial
template_version: 1
source_summary: ../summaries/2026-02-23-stop-using-claude-code-without-this-tool.md
source_transcript: ../transcripts/2026-02-23-stop-using-claude-code-without-this-tool.md
source_summary_hash: sha256:47ecdbb31e138954c8716f897f1ddb4a9da4572885bc5f24ddfa23b46535a824
source_transcript_hash: sha256:4c897486006f02bad47e01f4e17181195ccde9dd32cc8277ceb4fd4dce4c3ddf
fill_id: 9c4437e6-f2e9-41de-87d8-45c6d7d882cf
published_at: '2026-12-19T17:02:31.099830'
key_points_suppressed: true
provenance: agent:template-fill-v1
---

## Headline takeaway

Pair N8N with Claude Code to prototype, build, and notify—turning workflows into apps, MCP servers, and phone alerts.

## Prerequisites

### N8N instance
- **Kind**: tool
- **Note**: Self-hosted or cloud N8N instance to create and run workflows.

### Claude Code
- **Kind**: tool
- **Note**: Claude Code CLI installed and configured in your project.

### Telegram account
- **Kind**: account
- **Note**: For receiving notifications from Claude Code via N8N webhook.

### Hostinger account
- **Kind**: account
- **Note**: Recommended for self-hosting N8N at a lower cost.

## Steps

### Download N8N workflow and convert to Next.js app
- **Timestamp**: [01:14](https://www.youtube.com/watch?v=CQeKmG1o85E&t=74)
- **Action**: Download the N8N workflow, add it to a docs folder in your Claude Code project, and ask Claude Code to convert it into a Next.js application.
- **Command Or Clicks**: Download workflow → create docs folder → add workflow → prompt Claude Code: 'Convert this N8N workflow into a Next.js application.'

### Add webhook trigger to N8N workflow
- **Timestamp**: [03:27](https://www.youtube.com/watch?v=CQeKmG1o85E&t=207)
- **Action**: Add a webhook trigger to the first node of your N8N workflow, then copy the webhook URL.
- **Command Or Clicks**: In N8N: add Webhook trigger → connect to first node → copy production URL.

### Build UI with Claude Code using N8N backend
- **Timestamp**: [04:00](https://www.youtube.com/watch?v=CQeKmG1o85E&t=240)
- **Action**: In Claude Code, prompt it to create a web app that uses the N8N webhook as backend logic, then paste the webhook URL.
- **Command Or Clicks**: Prompt: 'Create a web app that generates Sora 2 videos and uploads to YouTube, using N8N webhook for backend.' → paste webhook URL.

### Expose N8N data table as MCP server
- **Timestamp**: [07:22](https://www.youtube.com/watch?v=CQeKmG1o85E&t=442)
- **Action**: Create a data table in N8N, then create a new workflow with an MCP server trigger and add data table operations to expose as tools.
- **Command Or Clicks**: N8N: Data Tables → create to-do table → New Workflow → MCP Server trigger → add Data Table nodes (get, insert) → publish.

### Connect Claude Code to MCP server
- **Timestamp**: [09:17](https://www.youtube.com/watch?v=CQeKmG1o85E&t=557)
- **Action**: Run the MCP add command in Claude Code to connect to the N8N MCP server, then verify tools are available.
- **Command Or Clicks**: claude mcp add --transport sse --scope project n8n-todos <URL>

### Test MCP tool with Claude Code
- **Timestamp**: [10:00](https://www.youtube.com/watch?v=CQeKmG1o85E&t=600)
- **Action**: Ask Claude Code to retrieve your to-dos to verify the MCP integration works.
- **Command Or Clicks**: Prompt: 'Please retrieve my to-dos.'

### Set up N8N webhook for notifications
- **Timestamp**: [10:29](https://www.youtube.com/watch?v=CQeKmG1o85E&t=629)
- **Action**: Create a new N8N workflow with a webhook trigger and a Telegram node to send notifications.
- **Command Or Clicks**: N8N: New Workflow → Webhook trigger → Telegram node → configure.

### Configure Claude Code hooks
- **Timestamp**: [12:30](https://www.youtube.com/watch?v=CQeKmG1o85E&t=750)
- **Action**: Use the hooks command in Claude Code to add a stop hook, then replace the command with a call to the N8N webhook.
- **Command Or Clicks**: claude hooks → add stop hook → edit settings.json → replace command with webhook call.

### Test Telegram notification
- **Timestamp**: [13:24](https://www.youtube.com/watch?v=CQeKmG1o85E&t=804)
- **Action**: Send a message to Claude Code and verify you receive a Telegram notification when it completes.
- **Command Or Clicks**: Send a message to Claude Code → check Telegram.

### Use Claude browser extension to create N8N workflow
- **Timestamp**: [14:27](https://www.youtube.com/watch?v=CQeKmG1o85E&t=867)
- **Action**: Install the Claude browser extension and prompt it to create an N8N workflow with a chat trigger, AI agent, and memory.
- **Command Or Clicks**: Install Claude browser extension → prompt: 'Create an N8N workflow with chat trigger, AI agent, memory, OpenAI inference, pirate system prompt.'

## Gotchas

### The conversion technique builds its own solution and does not use the N8N workflow at all.
- **Severity**: heads_up
- **Timestamp**: [03:27](https://www.youtube.com/watch?v=CQeKmG1o85E&t=207)

### For reliable Telegram communication, you need to run N8N in the cloud, not locally.
- **Severity**: blocking
- **Timestamp**: [10:29](https://www.youtube.com/watch?v=CQeKmG1o85E&t=629)

### N8N cloud service costs $24 per month; self-hosting with Hostinger is cheaper.
- **Severity**: heads_up
- **Timestamp**: [11:00](https://www.youtube.com/watch?v=CQeKmG1o85E&t=660)

## Where to go next

Check out the linked videos for building customer support chatbots and setting up Telegram notifications. Join Agentic Labs for structured N8N and Claude Code courses.

## Concepts surfaced

[[mcp-server]] · [[webhooks]] · [[claude-code]] · [[n8n]] · [[telegram-notifications]] · [[nextjs]]
