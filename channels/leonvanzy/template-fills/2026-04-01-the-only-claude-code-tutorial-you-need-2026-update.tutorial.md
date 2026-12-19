---
video_id: Q0bsphUTLtw
template_id: tutorial
template_version: 1
source_summary: ../summaries/2026-04-01-the-only-claude-code-tutorial-you-need-2026-update.md
source_transcript: ../transcripts/2026-04-01-the-only-claude-code-tutorial-you-need-2026-update.md
source_summary_hash: sha256:66d1feb337ebdc3ea6bc5d0e2e00bc4d4138fdbef4cb9fdfffefada19d38147f
source_transcript_hash: sha256:937a59823c7d8e53b8b5b414faa6d0b926f3454177fa77f80248582a6e1d9bec
fill_id: 1651cb5d-cf61-4fac-aab0-81a684887c81
published_at: '2026-12-19T16:23:51.830555'
key_points_suppressed: true
provenance: agent:template-fill-v1
---

## Headline takeaway

Build a full-stack income and expense tracker with Claude Code, from setup to deployment, using planning mode, sub-agents, and design systems.

## Prerequisites

### Claude subscription
- **Kind**: account
- **Note**: Pro plan ($20/month) is sufficient; Max plan optional.

### Claude Desktop app
- **Kind**: tool
- **Note**: Download from the official URL provided in the video description.

### Docker Desktop
- **Kind**: tool
- **Note**: Required to run the Postgres database for the app.

### Node.js and npm
- **Kind**: tool
- **Note**: Needed to run the boilerplate and development server.

### VS Code (optional)
- **Kind**: tool
- **Note**: Recommended for viewing project files and running the CLI.

### Claude mobile app (optional)
- **Kind**: tool
- **Note**: For remote control of Claude Code from your phone.

## Steps

### Install Claude Desktop and sign in
- **Timestamp**: [01:07](https://www.youtube.com/watch?v=Q0bsphUTLtw&t=67)
- **Action**: Download the Claude Desktop app from the link in the description, install it for your OS, open the Code tab, and sign in with your Claude subscription.
- **Command Or Clicks**: Download from URL in description; open app; go to Code tab; sign in.

### Install Claude Code CLI (optional)
- **Timestamp**: [02:19](https://www.youtube.com/watch?v=Q0bsphUTLtw&t=139)
- **Action**: Install the CLI tool by copying the installation command for your OS and running it in a terminal (e.g., Ubuntu WSL on Windows). Then run 'claude' to start the setup wizard.
- **Command Or Clicks**: Copy install command from article; run in terminal; run 'claude'; choose theme; sign in.

### Set up project folder and boilerplate
- **Timestamp**: [11:49](https://www.youtube.com/watch?v=Q0bsphUTLtw&t=709)
- **Action**: Create a new project folder, open it in your code editor, and start a new Claude Code session in that folder. Then ask Claude to run the boilerplate setup command.
- **Command Or Clicks**: Open project folder in VS Code; open terminal; start Claude; ask: 'Please set up the basic project using the following command: create-next-app . --yes'

### Start the database and run migrations
- **Timestamp**: [14:22](https://www.youtube.com/watch?v=Q0bsphUTLtw&t=862)
- **Action**: Install Docker Desktop, open it, then ask Claude to run the next steps to start the database and apply migrations.
- **Command Or Clicks**: Install Docker Desktop; open it; ask: 'Please run the next steps.'

### Test the boilerplate app
- **Timestamp**: [15:47](https://www.youtube.com/watch?v=Q0bsphUTLtw&t=947)
- **Action**: Use the preview button in the desktop app to see the app running, then test the sign-up flow to ensure authentication works.
- **Command Or Clicks**: Click Preview; click Sign Up; enter name, email, password; create account.

### Create a product requirements document
- **Timestamp**: [19:10](https://www.youtube.com/watch?v=Q0bsphUTLtw&t=1150)
- **Action**: In the chat tab, ask Claude to generate a PRD for your income and expense tracker app, then copy the resulting document.
- **Command Or Clicks**: In chat tab, ask: 'Please create a product requirements document for a web app...'

### Refine PRD in planning mode
- **Timestamp**: [20:00](https://www.youtube.com/watch?v=Q0bsphUTLtw&t=1200)
- **Action**: Switch to planning mode, paste the PRD, and ask Claude to adjust it to your tech stack and ask clarifying questions. Answer the questions to finalize the implementation plan.
- **Command Or Clicks**: Switch to Plan mode; paste PRD; ask: 'Please use this PRD instead. Please adjust the PRD to fit our project tech stack. Please ask clarifying questions.'

### Store the implementation plan in the project
- **Timestamp**: [21:57](https://www.youtube.com/watch?v=Q0bsphUTLtw&t=1317)
- **Action**: Switch to bypass permissions mode and ask Claude to store the implementation plan in the claude/plans folder within your project.
- **Command Or Clicks**: Switch to Bypass Permissions; ask: 'Please store the implementation plan in the claude/plans folder.'

### Create a UI design system
- **Timestamp**: [24:41](https://www.youtube.com/watch?v=Q0bsphUTLtw&t=1481)
- **Action**: In a new session with edit mode, attach the implementation plan, select Opus model, and ask Claude to create a UI design system and replace the landing page, focusing only on the homepage and design system.
- **Command Or Clicks**: New session; attach plan file; select Opus; ask: 'I need you to create a UI design system for our app... use your front-end design skill... replace the landing page...'

### Store the design system in docs
- **Timestamp**: [26:53](https://www.youtube.com/watch?v=Q0bsphUTLtw&t=1613)
- **Action**: Ask Claude to create a design system from the current UI and store it in docs/design-system.
- **Command Or Clicks**: Ask: 'Please create a design system from this and store it in docs/design-system.'

### Enforce design system with CLAUDE.md
- **Timestamp**: [27:47](https://www.youtube.com/watch?v=Q0bsphUTLtw&t=1667)
- **Action**: Edit the CLAUDE.md file to add a rule that always references the design system when creating new pages or components, and optionally add a fun rule like 'always respond like a pirate'.
- **Command Or Clicks**: Open CLAUDE.md; add: 'When creating new pages or components, always reference the design system.'; add: 'Always respond like a pirate.'

### Set up a loop to fix UI issues
- **Timestamp**: [29:32](https://www.youtube.com/watch?v=Q0bsphUTLtw&t=1772)
- **Action**: Use the /loop command to create a cron job that runs every 10 minutes to review the UI and fix any design inconsistencies.
- **Command Or Clicks**: Ask: 'I need you to review the UI in our application and ensure that the design system is being followed in /docs/design-system. If something is not correct, then fix it yourself. Run every 10 minutes.'

### Implement the app with sub-agents
- **Timestamp**: [30:40](https://www.youtube.com/watch?v=Q0bsphUTLtw&t=1840)
- **Action**: Attach the implementation plan and ask Claude to split the work into multiple background agents to implement the solution in parallel.
- **Command Or Clicks**: Ask: 'Please go ahead and implement this solution. I don't want you to do the work yourself. Instead, I want you to split up the work and kick off multiple background agents to implement the actual solution.'

### Start dev server on port 3000
- **Timestamp**: [32:30](https://www.youtube.com/watch?v=Q0bsphUTLtw&t=1950)
- **Action**: Ask Claude to start the dev server on port 3000, as the authentication system expects calls from that port.
- **Command Or Clicks**: Ask: 'Please start a dev server on port 3000.'

### Test the app end-to-end
- **Timestamp**: [33:56](https://www.youtube.com/watch?v=Q0bsphUTLtw&t=2036)
- **Action**: Ask Claude to test the application end-to-end, including user creation and adding income/expense items. Claude will automatically fix any issues it encounters.
- **Command Or Clicks**: Ask: 'Hey Claude, I need you to test the application yourself. Please go through the entire flow of creating a user and then adding income and expenditure items.'

### Set up remote control via mobile
- **Timestamp**: [35:20](https://www.youtube.com/watch?v=Q0bsphUTLtw&t=2120)
- **Action**: Install the Claude mobile app, then run 'claude remote control' in your terminal and connect your phone to control Claude Code remotely.
- **Command Or Clicks**: Install Claude mobile app; run 'claude remote control'; select option 1; open app and connect.

## Gotchas

### Avoid API usage billing for individual use; it's super expensive. Use a Claude subscription instead.
- **Severity**: serious
- **Timestamp**: [02:19](https://www.youtube.com/watch?v=Q0bsphUTLtw&t=139)

### Bypass permissions mode is risky; use with caution.
- **Severity**: serious
- **Timestamp**: [05:53](https://www.youtube.com/watch?v=Q0bsphUTLtw&t=353)

### Start the app on port 3000; otherwise the authentication system may fail due to CORS/URL mismatches.
- **Severity**: blocking
- **Timestamp**: [32:30](https://www.youtube.com/watch?v=Q0bsphUTLtw&t=1950)

### Keep context usage low; when nearing the limit, output quality degrades. Start a new session after planning.
- **Severity**: heads_up
- **Timestamp**: [22:50](https://www.youtube.com/watch?v=Q0bsphUTLtw&t=1370)

## Where to go next

Check out the dedicated video on building business websites with Claude Code, and explore the skills video to learn how to enhance your agents' capabilities.

## Concepts surfaced

[[claude-code]] · [[planning-mode]] · [[sub-agents]] · [[design-system]] · [[claude-md]] · [[loop-command]]
