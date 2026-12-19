---
video_id: YGP706Fcggo
template_id: tutorial
template_version: 1
source_summary: ../summaries/2026-04-07-claude-cowork-turns-your-pc-into-an-ai-assistant.md
source_transcript: ../transcripts/2026-04-07-claude-cowork-turns-your-pc-into-an-ai-assistant.md
source_summary_hash: sha256:41e483e8d20203276552ab47e8c3f2b16662a65ff7281940a087f1f2b3a01f9d
source_transcript_hash: sha256:2a38db4c3857f524c1323117e0c01e67fc2f6dcacd3e7fa66035b70cef4a79df
fill_id: 4156321c-1a29-4ad2-a4fd-ce15be232bce
published_at: '2026-12-19T16:12:38.730240'
key_points_suppressed: true
provenance: agent:template-fill-v1
---

## Headline takeaway

Turn your PC into a remote-controlled AI assistant with Claude Cowork, able to browse, organize files, and auto-respond to emails.

## Prerequisites

### Claude Desktop
- **Kind**: tool
- **Note**: Download and install from claude.com/download for your operating system.

### Paid Claude plan
- **Kind**: account
- **Note**: Required to use Cowork; upgrade via your profile in the app.

### Chrome browser
- **Kind**: tool
- **Note**: Needed for the Claude in Chrome extension to give Cowork browser access.

### Gmail account
- **Kind**: account
- **Note**: Connect via the Gmail connector to let Cowork read and draft emails.

### Claude mobile app
- **Kind**: tool
- **Note**: Install on Android or iOS and sign in with the same account to use Dispatch.

## Steps

### Download and install Claude Desktop
- **Timestamp**: [00:00](https://www.youtube.com/watch?v=YGP706Fcggo&t=0)
- **Action**: Go to claude.com/download and download Claude Desktop for your operating system, then open the app.
- **Command Or Clicks**: claude.com/download

### Select a folder for Cowork access
- **Timestamp**: [02:20](https://www.youtube.com/watch?v=YGP706Fcggo&t=140)
- **Action**: In the Cowork tab, select a folder on your machine to grant Claude permission to make changes to files in that folder.
- **Command Or Clicks**: Cowork tab > Select folder

### Create a project with folder and context
- **Timestamp**: [04:28](https://www.youtube.com/watch?v=YGP706Fcggo&t=268)
- **Action**: Create a new project, choose an existing folder, add instructions and context files, and optionally set a schedule.
- **Command Or Clicks**: Projects > New project > Select folder > Add context > Create

### Install Claude in Chrome extension
- **Timestamp**: [08:15](https://www.youtube.com/watch?v=YGP706Fcggo&t=495)
- **Action**: In Claude Desktop settings, go to connectors, find Claude in Chrome, and configure it. Then install the official Anthropic extension from the Chrome Web Store.
- **Command Or Clicks**: Settings > Connectors > Claude in Chrome > Configure; Chrome > Extensions > Chrome Web Store > Search 'Claude' > Install

### Connect Gmail connector
- **Timestamp**: [11:24](https://www.youtube.com/watch?v=YGP706Fcggo&t=684)
- **Action**: In Cowork, open connectors, browse plugins, search for Gmail, and connect your Gmail account to allow Claude to read and respond to emails.
- **Command Or Clicks**: Plus > Connectors > Manage connectors > Browse plugins > Search 'Gmail' > Connect

### Create a custom skill
- **Timestamp**: [14:16](https://www.youtube.com/watch?v=YGP706Fcggo&t=856)
- **Action**: Open skills, click add, choose create skill, and describe the skill to Claude, including context like menu and operating hours.
- **Command Or Clicks**: Skills > Add > Create skill > Describe skill

### Test the skill with a new session
- **Timestamp**: [18:58](https://www.youtube.com/watch?v=YGP706Fcggo&t=1138)
- **Action**: Start a new session, select the created skill, and ask Claude to respond to unread customer inquiries using that skill.
- **Command Or Clicks**: New session > Skills > Oak and Barrel Responder > Prompt

### Schedule the email response task
- **Timestamp**: [21:21](https://www.youtube.com/watch?v=YGP706Fcggo&t=1281)
- **Action**: Copy the prompt, go to Scheduled, create a new task, paste the prompt, set frequency (e.g., hourly, daily), and save.
- **Command Or Clicks**: Scheduled > New task > Paste prompt > Set frequency > Save

### Set up Dispatch for mobile control
- **Timestamp**: [21:21](https://www.youtube.com/watch?v=YGP706Fcggo&t=1281)
- **Action**: Install the Claude mobile app, sign in with the same account, pair your phone via Dispatch, and keep your PC awake to control Cowork remotely.
- **Command Or Clicks**: Claude Desktop > Dispatch > Get started > Pair phone

## Gotchas

### Claude can only modify files in folders you explicitly grant access to; it will ask permission before accessing new folders.
- **Severity**: blocking
- **Timestamp**: [02:20](https://www.youtube.com/watch?v=YGP706Fcggo&t=140)

### Only grant full permission to trusted sites when enabling browser tools.
- **Severity**: serious
- **Timestamp**: [08:15](https://www.youtube.com/watch?v=YGP706Fcggo&t=495)

### You must be on a paid plan to use Cowork.
- **Severity**: blocking
- **Timestamp**: [05:47](https://www.youtube.com/watch?v=YGP706Fcggo&t=347)

### Keep your PC awake and powered on to use Dispatch from your phone; if it sleeps or shuts down, you lose control.
- **Severity**: blocking
- **Timestamp**: [21:21](https://www.youtube.com/watch?v=YGP706Fcggo&t=1281)

## Where to go next

Check out the Claude Code masterclass for building websites, dashboards, and web apps. Join the Gentic Labs community for more AI tutorials and live Q&A.

## Concepts surfaced

[[claude-cowork]] · [[claude-desktop]] · [[ai-assistant]] · [[automation]] · [[gmail-integration]] · [[mobile-control]]
