---
video_id: lGWFlpffWk4
template_id: tutorial
template_version: 1
source_summary: ../summaries/2026-01-05-stop-using-claude-code-the-normal-way.md
source_transcript: ../transcripts/2026-01-05-stop-using-claude-code-the-normal-way.md
source_summary_hash: sha256:64f56f6941725b47fec534f74fda68fdb90d618f83884b9a6ac53542d565640b
source_transcript_hash: sha256:bb226e6c74a52600dbc47b985f752ca94700d33f17c31fcfb58fcf8b0454a46c
fill_id: 99b9e931-e3a0-4567-8793-15f1ff9efa78
published_at: '2026-12-19T17:52:47.029951'
key_points_suppressed: true
provenance: agent:template-fill-v1
---

## Headline takeaway

Build a polished, fully-featured app from a single prompt by running Claude Code as a long-running agent harness that splits work into hundreds of tested features.

## Prerequisites

### Claude Code CLI
- **Kind**: tool
- **Note**: Install and authenticate via `claude` command. Requires a Claude subscription or Anthropic API key.

### Claude subscription or API key
- **Kind**: account
- **Note**: Needed for authentication. The $20 plan works but hits usage limits quickly; resets automatically.

### Python environment
- **Kind**: tool
- **Note**: The harness sets up a Python environment and installs dependencies automatically when you run the start script.

### Operating system
- **Kind**: os
- **Note**: Windows, Mac, or Linux supported. Use start_ui.bat on Windows, start_ui.sh on Mac/Linux.

## Steps

### Download and extract the harness repository
- **Timestamp**: [17:15](https://www.youtube.com/watch?v=lGWFlpffWk4&t=1035)
- **Action**: Go to the linked repository, click Code, then Download ZIP. Extract the contents anywhere on your machine.
- **Command Or Clicks**: Click Code → Download ZIP → Extract

### Launch the UI
- **Timestamp**: [18:16](https://www.youtube.com/watch?v=lGWFlpffWk4&t=1096)
- **Action**: Double-click the start script for your OS. This sets up the Python environment, installs dependencies, and prints a URL to open the UI.
- **Command Or Clicks**: Windows: start_ui.bat
Mac/Linux: start_ui.sh

### Create a new project
- **Timestamp**: [19:52](https://www.youtube.com/watch?v=lGWFlpffWk4&t=1192)
- **Action**: In the UI, click the dropdown, select New Project, name it, and choose a folder. Then choose to generate the app spec with Claude.
- **Command Or Clicks**: Dropdown → New Project → Name → Next → Select folder

### Generate the app spec via conversation
- **Timestamp**: [19:52](https://www.youtube.com/watch?v=lGWFlpffWk4&t=1192)
- **Action**: Claude asks basic questions about the project. Answer naturally or paste a prompt. Choose Quick Mode to let the agent decide tech stack, or Detailed Mode for more control.
- **Command Or Clicks**: Chat with agent → Quick Mode / Detailed Mode

### Review and confirm the feature breakdown
- **Timestamp**: [21:56](https://www.youtube.com/watch?v=lGWFlpffWk4&t=1316)
- **Action**: The agent presents a list of features (e.g., 174). Review, add, or remove features, then confirm. The agent creates the app spec file and updates the initializer prompt.
- **Command Or Clicks**: Review features → Confirm → Agent creates files

### Run the initializer agent
- **Timestamp**: [22:00](https://www.youtube.com/watch?v=lGWFlpffWk4&t=1320)
- **Action**: Click Continue to Project. The initializer agent sets up the project structure and creates a feature list (e.g., 190 features). Monitor progress via the debug window (press D).
- **Command Or Clicks**: Continue to Project → Watch initializer → Press D for debug

### Let coding agents implement and test features
- **Timestamp**: [25:10](https://www.youtube.com/watch?v=lGWFlpffWk4&t=1510)
- **Action**: Coding agents pick the next feature, implement it, and run regression tests on three random completed features. They open a real browser to test the UI, fixing bugs as they go.
- **Command Or Clicks**: Agents run automatically

### Use YOLO mode for speed (optional)
- **Timestamp**: [26:56](https://www.youtube.com/watch?v=lGWFlpffWk4&t=1616)
- **Action**: Stop the server, select YOLO mode, and start the agent. It implements features blindly without UI testing, only lint and type checks.
- **Command Or Clicks**: Stop server → YOLO mode → Start agent

## Gotchas

### Running the harness with testing consumes a lot of tokens; on the $20 plan you'll hit usage limits quickly, but the agent auto-continues after reset.
- **Severity**: heads_up
- **Timestamp**: [26:56](https://www.youtube.com/watch?v=lGWFlpffWk4&t=1616)

### The initializer agent may create more features than agreed (e.g., 190 vs 174) because it identifies gaps for complete test coverage.
- **Severity**: heads_up
- **Timestamp**: [23:54](https://www.youtube.com/watch?v=lGWFlpffWk4&t=1434)

### The initializer step can take a few minutes to complete; be patient.
- **Severity**: heads_up
- **Timestamp**: [21:56](https://www.youtube.com/watch?v=lGWFlpffWk4&t=1316)

## Where to go next

Check out Automaker by Webdev Cody for a more feature-rich UI, or read Anthropic's effective harness article for deeper theory. Join the community for help.

## Concepts surfaced

[[long-running-agents]] · [[agentic-coding]] · [[test-driven-development]] · [[sqlite-database]] · [[mcp-server]]
