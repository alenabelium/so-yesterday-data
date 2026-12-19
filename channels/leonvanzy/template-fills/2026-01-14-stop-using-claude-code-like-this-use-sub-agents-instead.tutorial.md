---
video_id: P60LqQg1RH8
template_id: tutorial
template_version: 1
source_summary: ../summaries/2026-01-14-stop-using-claude-code-like-this-use-sub-agents-instead.md
source_transcript: ../transcripts/2026-01-14-stop-using-claude-code-like-this-use-sub-agents-instead.md
source_summary_hash: sha256:4a690c14f07952f30760d5a8a8407b722c2cc4cb591bf7bb2af690c8c89ea8d2
source_transcript_hash: sha256:298d55131bc8ab82d46afd1f5353adb5c58b5e7b7e0292262447d04d78aeb141
fill_id: f352fdb9-4676-4818-b357-80b20e285dff
published_at: '2026-12-19T17:42:33.413837'
key_points_suppressed: true
provenance: agent:template-fill-v1
---

## Headline takeaway

Learn to create and orchestrate Claude Code sub-agents to protect the main context window and implement complex full-stack apps without compaction.

## Prerequisites

### Claude Code
- **Kind**: tool
- **Note**: The AI coding assistant used throughout the tutorial.

### Node.js and npm
- **Kind**: tool
- **Note**: Required to create a Next.js project and run the dev server.

### Docker
- **Kind**: tool
- **Note**: Used to run the Postgres database for the demo app.

### Basic understanding of AI agents and context windows
- **Kind**: knowledge
- **Note**: Helpful for grasping the benefits of sub-agents.

## Steps

### List built-in sub-agents in planning mode
- **Timestamp**: [00:00](https://www.youtube.com/watch?v=P60LqQg1RH8&t=0)
- **Action**: Switch to planning mode and ask the agent to list all available sub-agents. The host explains the built-in agents: bash, general purpose, status line, explore, planning, and Claude Code guide.
- **Command Or Clicks**: In planning mode, ask: "Please can you list all the sub agents that you have access to?"

### Invoke a sub-agent directly with @
- **Timestamp**: [01:30](https://www.youtube.com/watch?v=P60LqQg1RH8&t=90)
- **Action**: Type @ followed by the agent name to call it directly. Select the Claude Code guide agent and ask it to explain hooks.
- **Command Or Clicks**: Type @agent, select 'claude code guide', ask: "Can you explain what hooks are?"

### Run sub-agents in the background with Ctrl+B
- **Timestamp**: [02:00](https://www.youtube.com/watch?v=P60LqQg1RH8&t=120)
- **Action**: Press Ctrl+B to run the sub-agent in the background, freeing the main agent to continue the conversation while the background agent works.
- **Command Or Clicks**: Press Ctrl+B

### Create a Next.js boilerplate project
- **Timestamp**: [02:25](https://www.youtube.com/watch?v=P60LqQg1RH8&t=145)
- **Action**: In a separate terminal, create a new Next.js app and start the dev server to verify it works.
- **Command Or Clicks**: npx create-next-app@latest .

### Use explore agents to analyze the codebase
- **Timestamp**: [03:45](https://www.youtube.com/watch?v=P60LqQg1RH8&t=225)
- **Action**: Ask the main agent to use two explore agents in parallel to summarize the tech stack and core features. Observe the context usage difference.
- **Command Or Clicks**: Prompt: "Please use two explore agents to assist you."

### Create a custom UI expert agent
- **Timestamp**: [07:02](https://www.youtube.com/watch?v=P60LqQg1RH8&t=422)
- **Action**: Run /agents to open the agent management interface. Create a new agent at project level, describe it as a UI/UX expert with neo-brutalism design rules, select tools, model (Opus), and color.
- **Command Or Clicks**: /agents

### Rename the agent file to UI expert
- **Timestamp**: [08:30](https://www.youtube.com/watch?v=P60LqQg1RH8&t=510)
- **Action**: After creation, rename the agent file and the internal name to 'UI expert' to fix the too-short name error.
- **Command Or Clicks**: Rename file in .claude folder to 'UI expert'

### Invoke the UI expert agent
- **Timestamp**: [09:16](https://www.youtube.com/watch?v=P60LqQg1RH8&t=556)
- **Action**: Ask the main agent to orchestrate the UI expert to review and make changes without making code changes itself. Run it in the background with Ctrl+B.
- **Command Or Clicks**: Prompt: "Hey, please can you kick off the UI expert to review our application... Do not make any code changes yourself."

### Create a coder agent
- **Timestamp**: [14:30](https://www.youtube.com/watch?v=P60LqQg1RH8&t=870)
- **Action**: Create another project-level agent named 'coder' with a system prompt for an experienced developer. Select all tools, model Sonnet (or Opus), and color orange.
- **Command Or Clicks**: /agents, create agent, name 'coder'

### Create a code reviewer agent
- **Timestamp**: [15:30](https://www.youtube.com/watch?v=P60LqQg1RH8&t=930)
- **Action**: Create a personal-level agent named 'code reviewer' with a system prompt for code review. Select all tools, model Haiku, and color green.
- **Command Or Clicks**: /agents, create agent, name 'code reviewer'

### Plan a complex feature with planning agents
- **Timestamp**: [17:34](https://www.youtube.com/watch?v=P60LqQg1RH8&t=1054)
- **Action**: Switch to planning mode and ask the main agent to use three planning agents in parallel to create an implementation plan for a complex to-do list app with kanban, auth, and Postgres.
- **Command Or Clicks**: Prompt: "Please use three planning agents to help you come up with an implementation plan for the following."

### Store the implementation plan in a spec folder
- **Timestamp**: [20:30](https://www.youtube.com/watch?v=P60LqQg1RH8&t=1230)
- **Action**: Create a 'spec' folder in the project root, then ask the agent to create a detailed implementation plan split into phases and actionable tasks, saved in that folder.
- **Command Or Clicks**: mkdir spec; prompt: "Create a subfolder within that spec folder and create an implementation plan in that folder."

### Parallelize writing plan files with general purpose agents
- **Timestamp**: [22:00](https://www.youtube.com/watch?v=P60LqQg1RH8&t=1320)
- **Action**: Stop the sequential file writing and ask the main agent to kick off multiple general purpose agents in parallel to write the remaining plan files.
- **Command Or Clicks**: Prompt: "Please can you kick off multiple general purpose agents to run in the background and in parallel to write the remaining files?"

### Implement the feature using coder and code reviewer agents
- **Timestamp**: [24:09](https://www.youtube.com/watch?v=P60LqQg1RH8&t=1449)
- **Action**: Clear the conversation, pull in the implementation plan, and instruct the main agent to coordinate coding agents and code review agents in parallel tracks, iterating until complete.
- **Command Or Clicks**: Prompt: "I need you to implement this feature... Your role is to coordinate the efforts between coding agents and code review agents."

### Fix critical issues with coder agents
- **Timestamp**: [28:12](https://www.youtube.com/watch?v=P60LqQg1RH8&t=1692)
- **Action**: Ask the main agent to kick off coder sub-agents to fix the critical issues identified in the final code review, without making changes itself.
- **Command Or Clicks**: Prompt: "Let's address these critical issues. Please kick off coder sub agents to fix these issues in parallel."

### Start the database and run migrations
- **Timestamp**: [29:00](https://www.youtube.com/watch?v=P60LqQg1RH8&t=1740)
- **Action**: Run docker compose up to start the Postgres database, then push the database migrations using the provided command.
- **Command Or Clicks**: docker compose up; npm db push

### Run the dev server and test the app
- **Timestamp**: [29:43](https://www.youtube.com/watch?v=P60LqQg1RH8&t=1783)
- **Action**: Start the dev server, sign up, create a to-do, and verify the app works including drag-and-drop and calendar view.
- **Command Or Clicks**: npm run dev

## Gotchas

### The agent name must be at least a few characters long; 'UI' was too short and caused an error.
- **Severity**: blocking
- **Timestamp**: [08:30](https://www.youtube.com/watch?v=P60LqQg1RH8&t=510)

### Sub-agents are not there to reduce overall token usage; they only protect the main conversation context.
- **Severity**: heads_up
- **Timestamp**: [13:12](https://www.youtube.com/watch?v=P60LqQg1RH8&t=792)

### The IDE terminal tends to crash; running code in a separate terminal window is more reliable.
- **Severity**: heads_up
- **Timestamp**: [27:01](https://www.youtube.com/watch?v=P60LqQg1RH8&t=1621)

## Where to go next

Now that you've mastered sub-agents, try creating a testing sub-agent with access to unit tests or an MCP server like Playwright to catch bugs before they reach production.

## Concepts surfaced

[[sub-agents]] · [[context-window]] · [[orchestration]] · [[parallel-agents]] · [[claude-code]]
