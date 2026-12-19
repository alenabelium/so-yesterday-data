---
video_id: kddjxKEeCuM
template_id: tutorial
template_version: 1
source_summary: ../summaries/2026-01-07-how-to-set-up-claude-code-in-2026-beginner-tutorial.md
source_transcript: ../transcripts/2026-01-07-how-to-set-up-claude-code-in-2026-beginner-tutorial.md
source_summary_hash: sha256:ab176a829375032df02db411372b46ecac88e126d6f4ae117df8fb419e5fcb52
source_transcript_hash: sha256:74545e9ce32ecdaeb7433900e5969a8a76b5fa8c40209b3745b0ab8bcfe14e78
fill_id: 9fa14090-462e-4597-adde-02358eeb7d90
published_at: '2026-12-19T17:52:44.352580'
key_points_suppressed: true
provenance: agent:template-fill-v1
---

## Headline takeaway

By the end of this video, you'll have Claude Code installed, configured, and ready to build a kanban to-do app, with a plan file and deep-dive review workflow.

## Prerequisites

### Claude account or Anthropic API key
- **Kind**: account
- **Note**: A Claude subscription is recommended for fixed costs; an API key requires loading credit at console.anthropic.com.

### Windows, macOS, or Linux
- **Kind**: os
- **Note**: Native install commands vary by OS; Windows uses PowerShell, others use a curl command.

### VS Code or Cursor
- **Kind**: tool
- **Note**: Recommended IDEs for running Claude Code with a graphical interface and extensions.

### Terminal access
- **Kind**: tool
- **Note**: PowerShell, Command Prompt, or WSL terminal for installation and running commands.

## Steps

### Install Claude Code via native installer
- **Timestamp**: [01:16](https://www.youtube.com/watch?v=kddjxKEeCuM&t=76)
- **Action**: Copy the native install command from the Claude Code website or documentation, then paste it into your terminal (PowerShell on Windows, or the appropriate command for macOS/Linux/WSL).
- **Command Or Clicks**: Copy the command from the website; open PowerShell; paste and run.
- **Choice Branch**: If using Command Prompt, use the alternative command shown on the site.

### Open Claude Code in a project folder
- **Timestamp**: [02:09](https://www.youtube.com/watch?v=kddjxKEeCuM&t=129)
- **Action**: Create or navigate to a project folder, then start your terminal in that folder to run Claude Code.
- **Command Or Clicks**: cd into your project folder, then run: claude

### Complete initial setup and login
- **Timestamp**: [02:09](https://www.youtube.com/watch?v=kddjxKEeCuM&t=129)
- **Action**: Select your theme, then choose between logging in with a Claude subscription or providing an Anthropic API key. Authorize the connection.
- **Command Or Clicks**: Select theme; choose login method; click Authorize.
- **Choice Branch**: If using API key, load credit at console.anthropic.com under Billing > Buy Credits (min $5).

### Install and open an IDE
- **Timestamp**: [04:35](https://www.youtube.com/watch?v=kddjxKEeCuM&t=275)
- **Action**: Download and install VS Code or Cursor, then open your project folder in the IDE.
- **Command Or Clicks**: Download VS Code or Cursor; open the IDE; File > Open Folder.

### Open terminal and run Claude Code
- **Timestamp**: [05:34](https://www.youtube.com/watch?v=kddjxKEeCuM&t=334)
- **Action**: Open a new terminal in the IDE and run the 'claude' command to start a session.
- **Command Or Clicks**: Terminal > New Terminal, or press Ctrl+`; run: claude

### Enable new lines with terminal setup
- **Timestamp**: [06:20](https://www.youtube.com/watch?v=kddjxKEeCuM&t=380)
- **Action**: Run the '/terminal-setup' command to allow Shift+Enter to create new lines in the terminal.
- **Command Or Clicks**: Type /terminal-setup and press Enter.

### Check context usage
- **Timestamp**: [07:00](https://www.youtube.com/watch?v=kddjxKEeCuM&t=420)
- **Action**: Use the '/context' command to view token utilization and other session details.
- **Command Or Clicks**: Type /context and press Enter.

### Clear conversation and resume
- **Timestamp**: [08:20](https://www.youtube.com/watch?v=kddjxKEeCuM&t=500)
- **Action**: Use '/clear' to start fresh, '/exit' to close, and 'resume' to return to previous conversations.
- **Command Or Clicks**: Type /clear, /exit, or resume

### Install Claude Code extension in IDE
- **Timestamp**: [09:00](https://www.youtube.com/watch?v=kddjxKEeCuM&t=540)
- **Action**: Search for the 'Claude Code' extension in your IDE's extensions tab and install it for a more user-friendly interface.
- **Command Or Clicks**: Extensions tab > search 'Claude Code' > Install.

### Change model and toggle thinking mode
- **Timestamp**: [09:34](https://www.youtube.com/watch?v=kddjxKEeCuM&t=574)
- **Action**: Use '/model' to switch between Haiku, Sonnet, and Opus. Toggle thinking mode with Alt+T.
- **Command Or Clicks**: Type /model; press Alt+T to toggle thinking.

### Switch to accept edits mode
- **Timestamp**: [10:30](https://www.youtube.com/watch?v=kddjxKEeCuM&t=630)
- **Action**: Press Shift+Tab to cycle through permission modes, including 'accept edits' which auto-accepts file changes but still asks for risky commands.
- **Command Or Clicks**: Press Shift+Tab to switch modes.

### Use planning mode to design the app
- **Timestamp**: [11:00](https://www.youtube.com/watch?v=kddjxKEeCuM&t=660)
- **Action**: Enter planning mode (Shift+Tab) and describe your app idea. Claude will ask clarifying questions and create an implementation plan.
- **Command Or Clicks**: Press Shift+Tab to enter planning mode; describe the app; answer questions.

### Review and save the implementation plan
- **Timestamp**: [13:30](https://www.youtube.com/watch?v=kddjxKEeCuM&t=810)
- **Action**: After Claude creates the plan, press Escape and run '/plan' to see the file location. Review the plan and optionally open the file.
- **Command Or Clicks**: Press Escape; type /plan; open the plan file.

### Implement the plan in accept edits mode
- **Timestamp**: [14:29](https://www.youtube.com/watch?v=kddjxKEeCuM&t=869)
- **Action**: Switch to accept edits mode (Ctrl+Tab) and tell Claude to implement the plan. Monitor progress with the to-do list (Ctrl+T).
- **Command Or Clicks**: Press Ctrl+Tab; type 'I really like this plan. Please go ahead and implement it.'

### Run in YOLO mode (optional)
- **Timestamp**: [15:00](https://www.youtube.com/watch?v=kddjxKEeCuM&t=900)
- **Action**: Start Claude Code with the '--dangerously-skip-permissions' flag to bypass all permission prompts. Not recommended for beginners.
- **Command Or Clicks**: claude --dangerously-skip-permissions

### Test the app and fix persistence
- **Timestamp**: [16:34](https://www.youtube.com/watch?v=kddjxKEeCuM&t=994)
- **Action**: After Claude starts the dev server, test the app. If data doesn't persist, report the issue to Claude and let it fix it.
- **Command Or Clicks**: Open the dev server URL; add a to-do; refresh; report issue.

### Use deep dive agents to review code
- **Timestamp**: [17:30](https://www.youtube.com/watch?v=kddjxKEeCuM&t=1050)
- **Action**: In a new session, drag the plan file into the conversation, then ask Claude to use three deep dive agents to review the implementation for bugs.
- **Command Or Clicks**: Drag plan file; type 'Use three deep dive agents to review your implementation.'

### Fix critical bugs from review
- **Timestamp**: [19:00](https://www.youtube.com/watch?v=kddjxKEeCuM&t=1140)
- **Action**: After the deep dive agents report, tell Claude to fix all critical bugs. It will create a new plan for the fixes.
- **Command Or Clicks**: Type 'Fix all critical bugs.'

## Gotchas

### New lines don't work by default; you must run /terminal-setup to enable Shift+Enter for new lines.
- **Severity**: blocking
- **Timestamp**: [06:20](https://www.youtube.com/watch?v=kddjxKEeCuM&t=380)

### Exceeding the 200k token context limit compacts the conversation, losing details; keep context lean by implementing small features and clearing when needed.
- **Severity**: serious
- **Timestamp**: [07:49](https://www.youtube.com/watch?v=kddjxKEeCuM&t=469)

### Disabling thinking mode makes code quality worse; keep it enabled for better results.
- **Severity**: heads_up
- **Timestamp**: [10:00](https://www.youtube.com/watch?v=kddjxKEeCuM&t=600)

### YOLO mode (--dangerously-skip-permissions) bypasses all permission prompts; not recommended for beginners.
- **Severity**: serious
- **Timestamp**: [15:00](https://www.youtube.com/watch?v=kddjxKEeCuM&t=900)

### API costs can get expensive quickly; a Claude subscription is recommended for fixed costs.
- **Severity**: serious
- **Timestamp**: [03:35](https://www.youtube.com/watch?v=kddjxKEeCuM&t=215)

## Where to go next

This series will dive deeper into MCP tools, skills, sub-agents, and background agents. Subscribe to get notified when new videos drop.

## Concepts surfaced

[[claude-code]] · [[planning-mode]] · [[deep-dive-agents]] · [[yolo-mode]] · [[context-window]]
