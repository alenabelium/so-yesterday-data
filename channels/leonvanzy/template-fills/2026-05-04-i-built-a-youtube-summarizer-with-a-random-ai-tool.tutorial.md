---
video_id: xA7DG6QAVtc
template_id: tutorial
template_version: 1
source_summary: ../summaries/2026-05-04-i-built-a-youtube-summarizer-with-a-random-ai-tool.md
source_transcript: ../transcripts/2026-05-04-i-built-a-youtube-summarizer-with-a-random-ai-tool.md
source_summary_hash: sha256:8a38b0edcb5ac67437fa32ce5ab25c3aef7c9e939354f0531f3c0a2eeefb5d1e
source_transcript_hash: sha256:f018aa2dca6b0f7076061e529f7091a0718148dfeda2b389b334d73bfc397ff7
fill_id: cd755a6b-7254-40a8-b77a-e2cb6e9df204
published_at: '2026-12-19T15:52:52.197690'
key_points_suppressed: true
provenance: agent:template-fill-v1
---

## Headline takeaway

Build a working YouTube summarizer with Cursor's Composer 2 agent, using the AI SDK for structured outputs and OpenRouter for model inference.

## Prerequisites

### Cursor
- **Kind**: tool
- **Note**: AI code editor with agent view, embedded browser, and skills support.

### OpenRouter
- **Kind**: account
- **Note**: API key for LLM inference; supports free and paid models.

### Node.js
- **Kind**: tool
- **Note**: Required to run Next.js and npm commands.

### Next.js
- **Kind**: knowledge
- **Note**: Basic familiarity with Next.js project structure and route handlers.

## Steps

### Scaffold a Next.js project
- **Timestamp**: [01:35](https://www.youtube.com/watch?v=xA7DG6QAVtc&t=95)
- **Action**: Open the terminal in Cursor and run the create-next-app command to scaffold a new Next.js project with recommended defaults.
- **Command Or Clicks**: npx create-next-app@latest

### Install shadcn, Next.js, and front-end design skills
- **Timestamp**: [01:40](https://www.youtube.com/watch?v=xA7DG6QAVtc&t=100)
- **Action**: Use the skills feature to install shadcn, Next.js, and front-end design skills into the project. Copy the commands from the skills panel and run them in the terminal.
- **Command Or Clicks**: Run the copied skill install commands in the terminal.

### Create the UI with Composer 2
- **Timestamp**: [04:37](https://www.youtube.com/watch?v=xA7DG6QAVtc&t=277)
- **Action**: Switch to Composer 2 and ask it to create a basic landing page using the front-end design skill. Provide the requirements and let the agent generate the UI.
- **Command Or Clicks**: Prompt: 'Use your front-end design skill to create a basic landing page...'

### Test the UI in the embedded browser
- **Timestamp**: [05:00](https://www.youtube.com/watch?v=xA7DG6QAVtc&t=300)
- **Action**: Ask the agent to start a dev server and open the page in the integrated browser. Paste a YouTube URL and click generate to see the mock output.
- **Command Or Clicks**: Click 'Start dev server' and open the page in the integrated browser.

### Commit the UI changes
- **Timestamp**: [06:30](https://www.youtube.com/watch?v=xA7DG6QAVtc&t=390)
- **Action**: Review the changes and ask the agent to commit them. Note that push won't work because the repo isn't connected to a remote.
- **Command Or Clicks**: Prompt: 'Please create a commit.'

### Implement transcript retrieval
- **Timestamp**: [07:24](https://www.youtube.com/watch?v=xA7DG6QAVtc&t=444)
- **Action**: In a new session, ask the agent to use the YouTube Transcript library to fetch transcripts. Use planning mode to evaluate the library and then implement it.
- **Command Or Clicks**: Prompt: 'Use the YouTube Transcript library to retrieve transcripts.'

### Test transcript retrieval end-to-end
- **Timestamp**: [08:20](https://www.youtube.com/watch?v=xA7DG6QAVtc&t=500)
- **Action**: Ask the agent to test the transcript retrieval using the embedded browser with a provided YouTube URL. The agent scrolls to the transcript and confirms it works.
- **Command Or Clicks**: Prompt: 'I need you to do end-to-end testing using the browser, please.'

### Install AI SDK skill
- **Timestamp**: [10:03](https://www.youtube.com/watch?v=xA7DG6QAVtc&t=603)
- **Action**: In a new session, ask the agent to install the AI SDK skill from the skills panel to enable structured outputs.
- **Command Or Clicks**: Run the AI SDK skill install command in the terminal.

### Set up OpenRouter API key
- **Timestamp**: [11:20](https://www.youtube.com/watch?v=xA7DG6QAVtc&t=680)
- **Action**: Create an API key on OpenRouter and add it to a .env file in the project root. Never pass the key directly to the agent.
- **Command Or Clicks**: Create .env file and add OPENROUTER_API_KEY=<your-key>

### Implement AI-powered summaries
- **Timestamp**: [12:18](https://www.youtube.com/watch?v=xA7DG6QAVtc&t=738)
- **Action**: Prompt the agent to use the AI SDK and OpenRouter to generate structured outputs (TLDR, key takeaways, watch moments) from the transcript. Specify the model as Anthropic Claude Sonnet.
- **Command Or Clicks**: Prompt: 'Use the AI SDK... use open router for inference... For the model, use anthropic/claude-sonnet-4'

### Test the full app end-to-end
- **Timestamp**: [13:23](https://www.youtube.com/watch?v=xA7DG6QAVtc&t=803)
- **Action**: Ask the agent to test the complete app using the embedded browser with a YouTube URL. The agent generates the TLDR, key takeaways, and watch moments.
- **Command Or Clicks**: Prompt: 'You can use this YouTube URL to perform end-to-end testing. Please use your embedded browser to test this.'

## Gotchas

### Never pass API keys directly to the agent; store them in a .env file.
- **Severity**: serious
- **Timestamp**: [11:20](https://www.youtube.com/watch?v=xA7DG6QAVtc&t=680)

### Push won't work if the repo isn't connected to a remote; only commit locally.
- **Severity**: heads_up
- **Timestamp**: [09:30](https://www.youtube.com/watch?v=xA7DG6QAVtc&t=570)

## Where to go next

Join the weekly build challenges at Gentic Labs to practice agentic coding. Check out the Gentic Coding Masterclass for deeper learning on building real-world solutions with coding agents.

## Concepts surfaced

[[cursor]] · [[composer-2]] · [[ai-sdk]] · [[openrouter]] · [[structured-outputs]] · [[nextjs]]
