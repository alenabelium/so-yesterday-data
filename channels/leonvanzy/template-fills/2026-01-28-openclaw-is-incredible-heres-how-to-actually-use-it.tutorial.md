---
video_id: XH0pVKjnmww
template_id: tutorial
template_version: 1
source_summary: ../summaries/2026-01-28-openclaw-is-incredible-heres-how-to-actually-use-it.md
source_transcript: ../transcripts/2026-01-28-openclaw-is-incredible-heres-how-to-actually-use-it.md
source_summary_hash: sha256:488c0fb26f77a739eaf7eabe5c90826d21d5facc7a70f43826b2380924da8d1c
source_transcript_hash: sha256:7ac10698d150c94ed6f981e925b864398f1360f5f35e22ab1ac49e9a73146a06
fill_id: 59ddf0fb-b2f2-4e5c-b772-3afa57ae47df
published_at: '2026-12-19T17:32:57.893101'
key_points_suppressed: true
provenance: agent:template-fill-v1
---

## Headline takeaway

Set up OpenClaw (formerly Moldbot) on a VPS with Telegram, skills, and a sandboxed user for safer persistent AI assistance.

## Prerequisites

### VPS with Ubuntu
- **Kind**: hardware
- **Note**: Recommended for isolation; KVM1 plan on Hostinger is sufficient.

### Anthropic Claude subscription
- **Kind**: account
- **Note**: Use existing subscription for inference to avoid API costs.

### Telegram account
- **Kind**: account
- **Note**: Needed to create a bot via BotFather for the chat channel.

### OpenAI API key (optional)
- **Kind**: account
- **Note**: Required for Whisper audio transcription feature.

### ElevenLabs API key (optional)
- **Kind**: account
- **Note**: Enables voice responses from the agent.

### Gemini API key (optional)
- **Kind**: account
- **Note**: Needed for Nano Banana Pro image generation skill.

## Steps

### Provision a VPS with Ubuntu
- **Timestamp**: [05:30](https://www.youtube.com/watch?v=XH0pVKjnmww&t=330)
- **Action**: Set up a VPS on Hostinger, selecting Ubuntu as the OS. Save the root password securely. Access the server via the terminal button.
- **Command Or Clicks**: Select KVM1 plan → choose period → select Ubuntu → enter code 'Leon' for 10% off → checkout → save root password → click terminal button

### Install OpenClaw on the VPS
- **Timestamp**: [06:26](https://www.youtube.com/watch?v=XH0pVKjnmww&t=386)
- **Action**: Run the installation command provided on the OpenClaw website. The host notes that this gives root access by default, but he proceeds in a sandbox environment.
- **Command Or Clicks**: Copy install command from openclaw website → paste in VPS terminal → run

### Acknowledge the security warning
- **Timestamp**: [08:40](https://www.youtube.com/watch?v=XH0pVKjnmww&t=520)
- **Action**: After installation, a warning appears about the agent's capabilities. The host accepts it and proceeds with quick start onboarding.
- **Command Or Clicks**: Type 'yes' to accept warning → select 'quick start' for onboarding mode

### Select LLM provider and authenticate
- **Timestamp**: [09:00](https://www.youtube.com/watch?v=XH0pVKjnmww&t=540)
- **Action**: Choose Anthropic as the LLM provider to use an existing Claude subscription. Run the token setup command locally to obtain an authentication token.
- **Command Or Clicks**: Select 'Anthropic' → run 'cla setup token' locally → authenticate in browser → copy token → paste into VPS terminal → press enter

### Configure Telegram channel
- **Timestamp**: [10:20](https://www.youtube.com/watch?v=XH0pVKjnmww&t=620)
- **Action**: Select Telegram as the channel. Create a bot via BotFather, copy the bot token, and paste it into the terminal.
- **Command Or Clicks**: Select 'Telegram' → open BotFather → /newbot → name bot → copy token → paste in terminal → press enter

### Install skills during onboarding
- **Timestamp**: [11:00](https://www.youtube.com/watch?v=XH0pVKjnmww&t=660)
- **Action**: Choose to configure skills. Enable Claude Hub (marketplace) and optionally Nano Banana Pro for image generation. Disable Cog for Google services if not needed.
- **Command Or Clicks**: Press spacebar to select skills → enable 'Claude Hub' → optionally enable 'Nano Banana Pro' → press enter

### Provide optional API keys
- **Timestamp**: [12:12](https://www.youtube.com/watch?v=XH0pVKjnmww&t=732)
- **Action**: Enter API keys for Whisper (audio transcription) and ElevenLabs (voice responses) if desired. The host enables Whisper and provides keys.
- **Command Or Clicks**: For Whisper: create API key at platform.openai.com → paste → enter. For ElevenLabs: create key at 11labs.io → paste → enter

### Complete onboarding and hatch the bot
- **Timestamp**: [13:00](https://www.youtube.com/watch?v=XH0pVKjnmww&t=780)
- **Action**: Select all hooks and choose the recommended option to start the bot. Provide personal details and name the agent (e.g., Luna).
- **Command Or Clicks**: Select all hooks → choose first option to hatch bot → provide details → name agent 'Luna' → set timezone → connect Telegram

### Connect Telegram and test
- **Timestamp**: [13:32](https://www.youtube.com/watch?v=XH0pVKjnmww&t=812)
- **Action**: Open the Telegram bot, copy the connection code, and paste it into the agent to complete the Telegram setup. Test with a message.
- **Command Or Clicks**: Open Telegram bot → copy code → send 'please complete the Telegram setup' with code → send 'Hello' to test

### Run security audit
- **Timestamp**: [14:30](https://www.youtube.com/watch?v=XH0pVKjnmww&t=870)
- **Action**: Run the security audit command to check for vulnerabilities. The agent can run it and fix issues automatically.
- **Command Or Clicks**: Ask agent: 'Please run a security audit' → paste 'moldbot security audit' command

### Update OpenClaw via agent
- **Timestamp**: [15:17](https://www.youtube.com/watch?v=XH0pVKjnmww&t=917)
- **Action**: Use the built-in updater command to update the agent to the latest version.
- **Command Or Clicks**: Ask agent: 'Please can you update your own instance using this command?' → paste update command → run

### Run diagnostic doctor command
- **Timestamp**: [15:50](https://www.youtube.com/watch?v=XH0pVKjnmww&t=950)
- **Action**: Execute the doctor command to check the health of the instance.
- **Command Or Clicks**: Ask agent: 'Please run the doctor command' → paste 'moldbot doctor'

### Install additional skills from marketplace
- **Timestamp**: [16:00](https://www.youtube.com/watch?v=XH0pVKjnmww&t=960)
- **Action**: Browse the marketplace at claudehub.com or moldhub.com and install skills by providing the URL to the agent.
- **Command Or Clicks**: Go to marketplace → copy skill URL → ask agent: 'Please install the resume builder skill'

### Use slash commands
- **Timestamp**: [16:23](https://www.youtube.com/watch?v=XH0pVKjnmww&t=983)
- **Action**: Press slash in the conversation to see available commands like /reset, /think, and /kill to list skills.
- **Command Or Clicks**: Press '/' → select command (e.g., '/reset', '/think', '/kill')

## Gotchas

### Default installation gives the agent root access to your server, allowing it to run any command.
- **Severity**: blocking
- **Timestamp**: [06:26](https://www.youtube.com/watch?v=XH0pVKjnmww&t=386)

### Using API keys for inference can be very expensive; use a subscription instead.
- **Severity**: serious
- **Timestamp**: [09:00](https://www.youtube.com/watch?v=XH0pVKjnmww&t=540)

### Less intelligent models may ignore guardrails and cause harm to your machine.
- **Severity**: serious
- **Timestamp**: [03:04](https://www.youtube.com/watch?v=XH0pVKjnmww&t=184)

### If a chat channel is compromised, the attacker could run malicious commands on your server.
- **Severity**: serious
- **Timestamp**: [06:26](https://www.youtube.com/watch?v=XH0pVKjnmww&t=386)

## Where to go next

For a safer alternative without file system access, consider N8N for building AI assistants with workflows, memory, and integrations. Check the channel for N8N tutorials.

## Concepts surfaced

[[ai-agents]] · [[persistent-memory]] · [[sandboxing]] · [[security-audit]] · [[telegram-bot]] · [[skills-marketplace]]
