---
video_id: HN6Zd6sZT-A
template_id: tutorial
template_version: 1
source_summary: ../summaries/2026-04-14-claude-code-just-became-your-personal-ai-assistant.md
source_transcript: ../transcripts/2026-04-14-claude-code-just-became-your-personal-ai-assistant.md
source_summary_hash: sha256:f6df91a1a4efb47f093d963477019d566a7a59a79643e1d1730633abf2ca72dd
source_transcript_hash: sha256:b8f388498522d4dc4417267a04243c809f9747d5c0c89b738259a3d53291daeb
fill_id: c5593a1c-ec0f-4339-ad82-39a6ea0e77fc
published_at: '2026-12-19T16:02:17.201780'
key_points_suppressed: true
provenance: agent:template-fill-v1
---

## Headline takeaway

Use Claude Code channels to turn your Claude subscription into a personal AI assistant reachable from Telegram.

## Prerequisites

### Claude Code subscription
- **Kind**: account
- **Note**: Active Claude subscription to use channels without API costs.

### Telegram
- **Kind**: tool
- **Note**: Desktop or mobile app for messaging the bot.

### Claude Code CLI
- **Kind**: tool
- **Note**: Installed and configured on your PC.

## Steps

### Install Telegram and open BotFather
- **Timestamp**: [05:03](https://www.youtube.com/watch?v=HN6Zd6sZT-A&t=303)
- **Action**: Install Telegram on desktop or mobile, then open BotFather to create a new bot.
- **Command Or Clicks**: Google 'Telegram botfather' and open the first link.

### Create your Telegram bot
- **Timestamp**: [05:03](https://www.youtube.com/watch?v=HN6Zd6sZT-A&t=303)
- **Action**: In BotFather, use /newbot, name it (e.g., Luna Coding Assistant), and choose a username ending in 'bot'. Save the access token.
- **Command Or Clicks**: /newbot

### Install the Telegram plugin
- **Timestamp**: [06:02](https://www.youtube.com/watch?v=HN6Zd6sZT-A&t=362)
- **Action**: Open a terminal in your project folder, run 'claude', go to plugins, ensure the official marketplace is installed, search for the Telegram plugin, and install it at user level.
- **Command Or Clicks**: claude
/plugins
search 'telegram'
install at user level

### Configure the Telegram plugin
- **Timestamp**: [06:02](https://www.youtube.com/watch?v=HN6Zd6sZT-A&t=362)
- **Action**: Exit Claude Code, run 'telegram:configure', accept defaults, and provide your bot's access token when asked. Reset state if needed.
- **Command Or Clicks**: telegram:configure

### Pair your bot with Claude Code
- **Timestamp**: [07:00](https://www.youtube.com/watch?v=HN6Zd6sZT-A&t=420)
- **Action**: Restart Claude Code, send any message to your bot in Telegram to get a pairing code, copy it, resume the Claude conversation, and paste the code. Run the command Claude suggests.
- **Command Or Clicks**: paste pairing code

### Restrict access to your bot
- **Timestamp**: [08:00](https://www.youtube.com/watch?v=HN6Zd6sZT-A&t=480)
- **Action**: Run the access policy command to add your user to the allow list, preventing others from messaging your bot.
- **Command Or Clicks**: telegram access policy allow list

### Start Claude Code on channels
- **Timestamp**: [08:39](https://www.youtube.com/watch?v=HN6Zd6sZT-A&t=519)
- **Action**: Run the channels command with the Telegram plugin to start listening for messages. Optionally add 'dangerously skip permissions' to avoid permission prompts.
- **Command Or Clicks**: d- channels plugin:telegram at claude plugins official

## Gotchas

### Claude now blocks using claw subscriptions with AI assistant tools like OpenClaw, forcing API costs.
- **Severity**: serious
- **Timestamp**: [00:00](https://www.youtube.com/watch?v=HN6Zd6sZT-A&t=0)

### Revoke your Telegram bot token after the video; do not share it.
- **Severity**: serious
- **Timestamp**: [07:00](https://www.youtube.com/watch?v=HN6Zd6sZT-A&t=420)

### Prevent other users from messaging your bot by adding your user to the allow list.
- **Severity**: blocking
- **Timestamp**: [08:00](https://www.youtube.com/watch?v=HN6Zd6sZT-A&t=480)

## Where to go next

Join the Gentic Labs community for more Claude Code tips and the agent coding master class.

## Concepts surfaced

[[claude-code]] · [[telegram-bot]] · [[ai-agents]] · [[mcp-server]]
