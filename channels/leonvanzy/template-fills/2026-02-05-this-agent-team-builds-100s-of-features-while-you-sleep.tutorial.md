---
video_id: nKiPOxDpcJY
template_id: tutorial
template_version: 1
source_summary: ../summaries/2026-02-05-this-agent-team-builds-100s-of-features-while-you-sleep.md
source_transcript: ../transcripts/2026-02-05-this-agent-team-builds-100s-of-features-while-you-sleep.md
source_summary_hash: sha256:982852ef68d3700ac272088f061e3edc3307640797e65b3ed70a0463a0463d2c
source_transcript_hash: sha256:1dba95b2e72655f155ab5e69c91c66aeb2bf3d1a685a4a7b59bbcdc220794c3e
fill_id: 9e333125-8e30-4bba-8397-87b381ce0b67
published_at: '2026-12-19T17:22:34.229456'
key_points_suppressed: true
provenance: agent:template-fill-v1
---

## Headline takeaway

Set up AutoForge, a free open-source platform that runs concurrent coding agents to implement hundreds of features unattended, with a kanban UI, spec generation, and regression testing.

## Prerequisites

### Node.js
- **Kind**: tool
- **Note**: Required to run AutoForge and its dependencies.

### Claude Code CLI
- **Kind**: tool
- **Note**: Needed for the default coding agents; sign in with your Claude account.

### Python
- **Kind**: tool
- **Note**: Required for the project setup.

### Claude account
- **Kind**: account
- **Note**: For using Claude models; alternatively, use GLM or Ollama with API keys.

## Steps

### Install AutoForge via npm
- **Timestamp**: [02:47](https://www.youtube.com/watch?v=nKiPOxDpcJY&t=167)
- **Action**: Run the one-line installer in your terminal to install AutoForge globally. This installs all dependencies and starts the app automatically.
- **Command Or Clicks**: npm install -g autoforge-ai

### Start AutoForge
- **Timestamp**: [03:20](https://www.youtube.com/watch?v=nKiPOxDpcJY&t=200)
- **Action**: Launch AutoForge by running the command. It will open in your browser after setup.
- **Command Or Clicks**: autoforge

### Create a new project
- **Timestamp**: [05:00](https://www.youtube.com/watch?v=nKiPOxDpcJY&t=300)
- **Action**: In the AutoForge UI, click to create a new project, enter a lowercase name, and select a folder on your machine. You can use a new or existing project folder.
- **Command Or Clicks**: Click 'New Project' → enter name → click 'Next' → select folder → click 'Select this folder'

### Define features with Claude
- **Timestamp**: [06:41](https://www.youtube.com/watch?v=nKiPOxDpcJY&t=401)
- **Action**: Choose to define features via Claude conversation. Describe your app, select quick or detailed mode, and let Claude generate a feature list. You can attach design images.
- **Command Or Clicks**: Select 'Claude' → describe app → choose 'Quick mode' → review features → confirm

### Generate specification files
- **Timestamp**: [08:20](https://www.youtube.com/watch?v=nKiPOxDpcJY&t=500)
- **Action**: Confirm to generate the app_spec file and prompts. This creates an autoforge subfolder with feature definitions and agent prompts.
- **Command Or Clicks**: Click 'Yes' to generate spec files

### Configure agents and settings
- **Timestamp**: [10:06](https://www.youtube.com/watch?v=nKiPOxDpcJY&t=606)
- **Action**: Set concurrency (1-5 agents), schedule, YOLO mode, headless mode, model (Opus/Sonnet), regression testers, and features per agent. Then start the run.
- **Command Or Clicks**: Adjust sliders → click 'Run'

### Monitor agent activity
- **Timestamp**: [13:00](https://www.youtube.com/watch?v=nKiPOxDpcJY&t=780)
- **Action**: Use the debug window (press D) to view agent thought processes, open the dev server, and watch logs in real time.
- **Command Or Clicks**: Press D → view debug panel → click log buttons

### Add features manually or via AI
- **Timestamp**: [15:44](https://www.youtube.com/watch?v=nKiPOxDpcJY&t=944)
- **Action**: Add a feature manually with the plus button, or use the AI chat to add multiple features. You can also ask the assistant about the codebase.
- **Command Or Clicks**: Click '+' → fill details → create; or click chat icon → describe feature

### Switch to GLM or Ollama models
- **Timestamp**: [18:11](https://www.youtube.com/watch?v=nKiPOxDpcJY&t=1091)
- **Action**: Edit the .env file in your autoforge folder to uncomment GLM or Ollama variables, add API keys, and restart AutoForge to use alternative models.
- **Command Or Clicks**: Edit ~/.autoforge/.env → uncomment GLM lines → paste API key → save → restart autoforge

### Set up webhook notifications
- **Timestamp**: [20:30](https://www.youtube.com/watch?v=nKiPOxDpcJY&t=1230)
- **Action**: Uncomment the webhook line in the .env file and provide a POST endpoint to receive JSON updates, e.g., for Telegram notifications.
- **Command Or Clicks**: Edit .env → uncomment webhook line → paste endpoint → save

## Gotchas

### Project names must be lowercase and kebab-case; otherwise, creation may fail.
- **Severity**: blocking
- **Timestamp**: [05:00](https://www.youtube.com/watch?v=nKiPOxDpcJY&t=300)

### Haiku model is not supported because it's not good enough for coding.
- **Severity**: heads_up
- **Timestamp**: [11:22](https://www.youtube.com/watch?v=nKiPOxDpcJY&t=682)

### When using GLM or Ollama, the UI still shows Opus/Sonnet but actually uses the alternative models.
- **Severity**: heads_up
- **Timestamp**: [18:11](https://www.youtube.com/watch?v=nKiPOxDpcJY&t=1091)

### If you use Ollama, you must download the models locally and update the model name in the .env file.
- **Severity**: blocking
- **Timestamp**: [19:53](https://www.youtube.com/watch?v=nKiPOxDpcJY&t=1193)

## Where to go next

Check out Agentic Labs, the host's community for AI builders, to share ideas and learn to build real-world applications with the latest AI tech.

## Concepts surfaced

[[ai-agents]] · [[coding-agents]] · [[open-source]] · [[kanban-board]] · [[sqlite]] · [[playwright-mcp]]
