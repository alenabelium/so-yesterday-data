---
video_id: OASdadLGW4s
template_id: tutorial
template_version: 1
source_summary: ../summaries/2026-02-18-dont-build-another-openclaw-agent-until-you-watch-this.md
source_transcript: ../transcripts/2026-02-18-dont-build-another-openclaw-agent-until-you-watch-this.md
source_summary_hash: sha256:48609ba7da532cfb67f9d01b0627588f2332c3c349ecfb21a4343834ca35face
source_transcript_hash: sha256:77de5a6035213c433570db5611ff33fedb19816d7744dfefa63ae54f4614a1df
fill_id: 136460da-03db-400d-bfb4-23a7f9442ed2
published_at: '2026-12-19T17:12:15.819118'
key_points_suppressed: true
provenance: agent:template-fill-v1
---

## Headline takeaway

Set up a fresh OpenClaw agent on a VPS and automate daily GitHub backups of its entire workspace using an SSH deploy key.

## Prerequisites

### Hostinger VPS
- **Kind**: account
- **Note**: A virtual private server (KVM2) with Ubuntu and Docker Manager selected during setup.

### GitHub account
- **Kind**: account
- **Note**: Required to create a repository for storing the agent's backups.

### Telegram account
- **Kind**: account
- **Note**: Used to create a bot via BotFather for interacting with the agent.

### Claude subscription
- **Kind**: account
- **Note**: Anthropic provider with a Claude subscription for the agent's model.

## Steps

### Provision a VPS on Hostinger
- **Timestamp**: [04:09](https://www.youtube.com/watch?v=OASdadLGW4s&t=249)
- **Action**: Select a server plan (KVM2), term (24 months), OS (Ubuntu), and enable Docker Manager. Enter a root password and save it securely.
- **Command Or Clicks**: Hostinger → KVM2 → 24 months → Plain OS → Ubuntu → Confirm → Docker Manager → Finish setup

### Run the OpenClaw installer
- **Timestamp**: [05:36](https://www.youtube.com/watch?v=OASdadLGW4s&t=336)
- **Action**: Open the terminal in the VPS control panel, copy the install command from the OpenClaw documentation, and paste it into the terminal. Confirm the prompt and choose quick start.
- **Command Or Clicks**: Terminal → paste install command → Enter → Yes → Quick start

### Configure the provider and model
- **Timestamp**: [06:32](https://www.youtube.com/watch?v=OASdadLGW4s&t=392)
- **Action**: Select Anthropic as the provider, run 'claude setup token' to obtain a setup token, paste it, and choose the model (Claude Opus 4.6).
- **Command Or Clicks**: Anthropic → claude setup token → paste token → Claude Opus 4.6

### Connect Telegram and create a bot
- **Timestamp**: [07:25](https://www.youtube.com/watch?v=OASdadLGW4s&t=445)
- **Action**: Choose Telegram as the channel, open BotFather in Telegram, create a new bot, copy the API key, and paste it into the installer. Decline skills setup, install all hooks, and select the recommended hatcher option.
- **Command Or Clicks**: Telegram → BotFather → /newbot → name → copy key → paste → No skills → Install all hooks → Recommended

### Complete setup via Telegram
- **Timestamp**: [08:17](https://www.youtube.com/watch?v=OASdadLGW4s&t=497)
- **Action**: Send a message to the bot, copy the setup prompt, paste it back, and confirm the agent is integrated.
- **Command Or Clicks**: Telegram → send message → copy setup prompt → paste → send

### Create a GitHub repository
- **Timestamp**: [10:06](https://www.youtube.com/watch?v=OASdadLGW4s&t=606)
- **Action**: Create a new repository on GitHub (e.g., 'openclaw backup tutorial'), make it public, and copy the repo URL.
- **Command Or Clicks**: GitHub → New repository → name → Public → Create → copy URL

### Add an SSH deploy key
- **Timestamp**: [11:23](https://www.youtube.com/watch?v=OASdadLGW4s&t=683)
- **Action**: Ask the agent to use an SSH deploy key instead of a personal access token. Copy the public key from the agent, go to repo settings, add a deploy key with write access.
- **Command Or Clicks**: Repo → Settings → Deploy keys → Add deploy key → paste key → Allow write access → Add key

### Trigger the first backup
- **Timestamp**: [12:38](https://www.youtube.com/watch?v=OASdadLGW4s&t=758)
- **Action**: Ask the agent to push its first backup to the repository, then refresh the repo to verify the files were added.
- **Command Or Clicks**: Telegram → 'Please can you try to push your very first backup?'

### Schedule daily backups
- **Timestamp**: [13:20](https://www.youtube.com/watch?v=OASdadLGW4s&t=800)
- **Action**: Ask the agent to run the backup every day at midnight, collecting all changes and pushing them to GitHub automatically.
- **Command Or Clicks**: Telegram → 'We need to run this backup every day at midnight...'

## Gotchas

### Avoid using a personal access token for the backup; it gives the agent access to more repos than needed. Use an SSH deploy key instead.
- **Severity**: serious
- **Timestamp**: [11:23](https://www.youtube.com/watch?v=OASdadLGW4s&t=683)

### Save the root password for your VPS in a safe place; you will need it later.
- **Severity**: blocking
- **Timestamp**: [05:36](https://www.youtube.com/watch?v=OASdadLGW4s&t=336)

## Where to go next

For deeper setup details, watch the previous OpenClaw tutorial covering Telegram and skills. Join the Agentic Labs community for weekly Q&A and access to the lab.

## Concepts surfaced

[[persistent-memory]] · [[ssh-deploy-key]] · [[github-backup]] · [[telegram-bot]] · [[vps-setup]]
