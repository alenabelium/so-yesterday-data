---
video_id: SkMIF2PeIGI
template_id: tutorial
template_version: 1
source_summary: ../summaries/2026-12-02-master-hermes-agent-in-26-minutes-from-scratch.md
source_transcript: ../transcripts/2026-12-02-master-hermes-agent-in-26-minutes-from-scratch.md
source_summary_hash: sha256:fd3a166b2387b897700a58461a9eb80cd54d38f249d6462ba6d181684b988891
source_transcript_hash: sha256:c8e5b9051b49774e027c06a471bd87e8f8bcae451c4e7f010aef3dcb7f6c86c4
fill_id: 8077c509-ea61-4e81-9044-3459574ebdb7
published_at: '2026-12-04T20:15:40.108040'
key_points_suppressed: true
provenance: agent:template-fill-v1
---

## Headline takeaway

By the end of this video, you'll have a fully configured Hermes Agent on a VPS, connected to messaging apps, with memory, skills, scheduled tasks, and a team of bots.

## Prerequisites

### Hostinger VPS
- **Kind**: account
- **Note**: A VPS with Hermes Agent deployed via one-click; optional but recommended for 24/7 operation.

### ChatGPT or Claude subscription
- **Kind**: account
- **Note**: Needed to provide an AI model for the agent; can also use free local models.

### Google account
- **Kind**: account
- **Note**: Required for connecting Gmail and other Google services via OAuth.

### Telegram account
- **Kind**: account
- **Note**: Used to connect the agent to Telegram for messaging.

### Windows PC
- **Kind**: os
- **Note**: Used for local installation and desktop app; other OSes supported.

### PowerShell
- **Kind**: tool
- **Note**: Used for local installation via terminal command.

### Docker Manager
- **Kind**: tool
- **Note**: Accessible from Hostinger control panel to manage the Hermes container.

### Basic familiarity with ChatGPT/Claude
- **Kind**: knowledge
- **Note**: Assumes you've used AI assistants before; no programming experience needed.

## Steps

### Install Hermes Agent locally (optional)
- **Timestamp**: [05:47](https://www.youtube.com/watch?v=SkMIF2PeIGI&t=347)
- **Action**: If you prefer to run Hermes on your own computer, use the terminal command from the Hermes website. On Windows, open PowerShell and paste the command.
- **Command Or Clicks**: Open PowerShell and paste the install command from hermes.ai
- **Choice Branch**: Alternatively, skip to VPS deployment for 24/7 operation.

### Deploy Hermes Agent on Hostinger VPS
- **Timestamp**: [06:43](https://www.youtube.com/watch?v=SkMIF2PeIGI&t=403)
- **Action**: From the Hostinger control panel, deploy Hermes Agent with one click. Choose your plan, validity period, and location. Apply coupon code 'Leon' for 10% discount.
- **Command Or Clicks**: Select plan → choose validity → ensure Hermes Agent is selected → enter coupon 'Leon' → deploy
- **Choice Branch**: You can also select a ready-to-use AI provider for free credits.

### Log in to Hermes web app
- **Timestamp**: [07:39](https://www.youtube.com/watch?v=SkMIF2PeIGI&t=459)
- **Action**: Open the Hermes app from Hostinger control panel. Retrieve username and password from Docker Manager → Hermes container → Manage → Environment section.
- **Command Or Clicks**: Control Panel → Docker Manager → Applications → Hermes container → Manage → Environment → copy credentials → login

### Connect an AI model via terminal
- **Timestamp**: [08:37](https://www.youtube.com/watch?v=SkMIF2PeIGI&t=517)
- **Action**: In the web terminal, run 'hermes model' to select a provider. Choose OpenAI and use your ChatGPT subscription. Open the provided URL to authorize.
- **Command Or Clicks**: In terminal: hermes model → select OpenAI → open URL → authorize
- **Choice Branch**: For Claude, install Claude Code first, then run 'hermes model' and select Anthropic.

### Install Claude Code (optional)
- **Timestamp**: [09:30](https://www.youtube.com/watch?v=SkMIF2PeIGI&t=570)
- **Action**: To use Claude models, install Claude Code via the command from the Hermes docs. Then run 'hermes model' again and select Anthropic to authorize.
- **Command Or Clicks**: Copy install command from docs → paste in terminal → run 'hermes model' → select Anthropic → authorize

### Connect desktop app to VPS gateway
- **Timestamp**: [10:59](https://www.youtube.com/watch?v=SkMIF2PeIGI&t=659)
- **Action**: Download and install the Hermes desktop app. Go to Settings → Gateways → Remote Gateway. Enter the VPS URL (everything before '/chat') and your credentials.
- **Command Or Clicks**: Settings → Gateways → Remote Gateway → paste URL → enter username/password → Test remote connection → Save and reconnect

### Connect Telegram via QR code
- **Timestamp**: [12:43](https://www.youtube.com/watch?v=SkMIF2PeIGI&t=763)
- **Action**: In the Hermes web app, go to Messaging → Telegram → Create via QR. Scan the QR code in Telegram to instantly create the bot.
- **Command Or Clicks**: Messaging → Telegram → Create via QR → scan in Telegram

### Install speech-to-text tool
- **Timestamp**: [13:30](https://www.youtube.com/watch?v=SkMIF2PeIGI&t=810)
- **Action**: Ask the agent to install a speech-to-text tool. It will install it and ask you to restart the gateway. Send the restart command.
- **Command Or Clicks**: Ask: 'Can you please set up a speech-to-text tool?' → send restart command

### Set up memory and user profile
- **Timestamp**: [14:32](https://www.youtube.com/watch?v=SkMIF2PeIGI&t=872)
- **Action**: Send a message with your preferences (name, time zone, response style). The agent saves these to memory. View memory files in Control Center → Maintenance.
- **Command Or Clicks**: Send message with preferences → Control Center → Maintenance → view memory files

### Add a memory file
- **Timestamp**: [16:24](https://www.youtube.com/watch?v=SkMIF2PeIGI&t=984)
- **Action**: Ask the agent to add a rule to memory, e.g., 'Never send emails without asking first.' The agent updates the appropriate memory file.
- **Command Or Clicks**: Ask: 'Please add this to your .md file: Never send emails...'

### Connect Gmail and Google services
- **Timestamp**: [17:35](https://www.youtube.com/watch?v=SkMIF2PeIGI&t=1055)
- **Action**: Ask the agent to manage your Gmail. Choose 'full workspace' to connect Gmail, calendar, drive, etc. Follow the Google Cloud Platform setup steps.
- **Command Or Clicks**: Ask: 'I need you to manage my Gmail' → choose 'full workspace' → confirm

### Set up Google Cloud project and OAuth
- **Timestamp**: [18:40](https://www.youtube.com/watch?v=SkMIF2PeIGI&t=1120)
- **Action**: In Google Cloud Console, create a project, enable Gmail and other APIs, configure OAuth consent screen, create OAuth client ID, and download JSON.
- **Command Or Clicks**: console.cloud.google.com → create project → enable APIs → credentials → OAuth client ID → consent screen → create client → download JSON

### Authorize Google account
- **Timestamp**: [19:53](https://www.youtube.com/watch?v=SkMIF2PeIGI&t=1193)
- **Action**: Drag the JSON file into the chat. Add your email as a test user. Open the link, approve permissions, and copy the URL from the address bar to give to the agent.
- **Command Or Clicks**: Drag JSON into chat → add test user → open link → approve → copy URL → send to agent

### Test email management and prompt injection defense
- **Timestamp**: [20:50](https://www.youtube.com/watch?v=SkMIF2PeIGI&t=1250)
- **Action**: Ask the agent to generalize your mailbox. It will summarize emails and flag a prompt injection attempt, demonstrating its security.
- **Command Or Clicks**: Ask: 'Please generalize my mailbox'

### Create drafts and calendar events
- **Timestamp**: [21:38](https://www.youtube.com/watch?v=SkMIF2PeIGI&t=1298)
- **Action**: Ask the agent to prepare email drafts and schedule a focus work session. It saves drafts and creates calendar events.
- **Command Or Clicks**: Ask: 'Can you also prepare drafts...' → 'What does my schedule look like for tomorrow?'

### Turn conversation into a reusable skill
- **Timestamp**: [22:44](https://www.youtube.com/watch?v=SkMIF2PeIGI&t=1364)
- **Action**: Ask the agent to turn the conversation into a reusable skill. It will create a skill that can be reused for similar tasks.
- **Command Or Clicks**: Ask: 'Turn this conversation into a reusable skill'

### Schedule a morning briefing
- **Timestamp**: [23:30](https://www.youtube.com/watch?v=SkMIF2PeIGI&t=1410)
- **Action**: Ask the agent to run a morning briefing every weekday at 7:00 AM and send it to Telegram. The agent schedules the task.
- **Command Or Clicks**: Ask: 'Every weekday at 7:00 am my time, launch my morning briefing and send it to me on Telegram'

### Create a team of bots
- **Timestamp**: [24:17](https://www.youtube.com/watch?v=SkMIF2PeIGI&t=1457)
- **Action**: In the Bots section, create a new bot (e.g., 'Sam' as YouTube Manager). Create a group chat and invite the bot and Hermes agent to collaborate.
- **Command Or Clicks**: Bots → Create bot → name 'Sam' → set role → create group → invite bots

### Run a free local model
- **Timestamp**: [25:28](https://www.youtube.com/watch?v=SkMIF2PeIGI&t=1528)
- **Action**: Switch to the local Hermes instance. Go to Settings → Providers → Run models locally. Choose a model (e.g., Queen 3.8) and load it.
- **Command Or Clicks**: Settings → Providers → Run models locally → select model → load

## Gotchas

### If you run Hermes on your laptop, it stops working when the laptop sleeps or turns off.
- **Severity**: heads_up
- **Timestamp**: [04:21](https://www.youtube.com/watch?v=SkMIF2PeIGI&t=261)

### You can't configure Anthropic or OpenAI through the web app; you must use the terminal.
- **Severity**: blocking
- **Timestamp**: [08:37](https://www.youtube.com/watch?v=SkMIF2PeIGI&t=517)

### Claude setup may show errors; install Claude Code first to fix.
- **Severity**: serious
- **Timestamp**: [09:30](https://www.youtube.com/watch?v=SkMIF2PeIGI&t=570)

### Speech-to-text tool requires a gateway restart to take effect.
- **Severity**: blocking
- **Timestamp**: [13:30](https://www.youtube.com/watch?v=SkMIF2PeIGI&t=810)

### When authorizing Google, you may see an error page on localhost—that's expected, just copy the URL.
- **Severity**: heads_up
- **Timestamp**: [19:53](https://www.youtube.com/watch?v=SkMIF2PeIGI&t=1193)

### Local model runs on your computer; turning it off stops the agent.
- **Severity**: heads_up
- **Timestamp**: [25:28](https://www.youtube.com/watch?v=SkMIF2PeIGI&t=1528)

## Where to go next

Now that you've mastered Hermes Agent, explore the skills marketplace and create your own custom bots. Check out my video on Not for an easier alternative to connect Google services.

## Concepts surfaced

[[ai-agents]] · [[open-source-ai]] · [[vps-hosting]] · [[memory-management]] · [[prompt-injection]] · [[autonomous-bots]]
