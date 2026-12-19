---
video_id: zrT5wPwwQ60
template_id: tutorial
template_version: 1
source_summary: ../summaries/2026-02-26-claude-code-just-became-a-full-ide.md
source_transcript: ../transcripts/2026-02-26-claude-code-just-became-a-full-ide.md
source_summary_hash: sha256:d6945786904a0ed72de32a6874502663e5b59d66972d57cc55353f53c3c46f4e
source_transcript_hash: sha256:830f4c8981b19d744384adc205b46f2d059c1b06476ebf7b9ba3783c160336ab
fill_id: b280386b-628e-41c0-83ae-1df3d35b8eba
published_at: '2026-12-19T16:52:26.145441'
key_points_suppressed: true
provenance: agent:template-fill-v1
---

## Headline takeaway

By the end, you'll have built a thumbnail generator app entirely inside the Claude Code desktop app, using its planning mode, live preview, auto-verify, and parallel local/cloud agents.

## Prerequisites

### Claude Code Desktop
- **Kind**: tool
- **Note**: Available on macOS and Windows. Download and install from the official URL.

### GitHub account
- **Kind**: account
- **Note**: Required to push code and create pull requests for cloud agent workflows.

### Gemini API key
- **Kind**: account
- **Note**: Needed for image generation with the Nano Banana Pro model.

### VS Code (optional)
- **Kind**: tool
- **Note**: Used to edit the .env.local file and to view files created by the agent.

## Steps

### Download and install Claude Code Desktop
- **Timestamp**: [00:00](https://www.youtube.com/watch?v=zrT5wPwwQ60&t=0)
- **Action**: Go to the official URL and download the installer for macOS or Windows. Run the installer and launch the app.
- **Command Or Clicks**: Visit the URL, download, and install.

### Explore the interface and start a new session
- **Timestamp**: [00:00](https://www.youtube.com/watch?v=zrT5wPwwQ60&t=0)
- **Action**: Use the sidebar button to show/hide the sidebar. Click 'New Session' to start a fresh project.
- **Command Or Clicks**: Click sidebar toggle, then 'New Session'.

### Set permissions mode
- **Timestamp**: [01:30](https://www.youtube.com/watch?v=zrT5wPwwQ60&t=90)
- **Action**: Choose a permissions mode: 'Ask permissions' (default), 'Auto accept edits', 'Planning mode' (no changes), or 'Bypass permissions' (yolo mode).
- **Command Or Clicks**: Click the permissions dropdown and select a mode.

### Enable bypass permissions mode (if needed)
- **Timestamp**: [02:16](https://www.youtube.com/watch?v=zrT5wPwwQ60&t=136)
- **Action**: If 'Bypass permissions' is not visible, go to Settings > Claude Code and enable 'Allow bypass permissions mode'.
- **Command Or Clicks**: Settings > Claude Code > toggle 'Allow bypass permissions mode'.

### Create a new project and brainstorm with chat
- **Timestamp**: [05:15](https://www.youtube.com/watch?v=zrT5wPwwQ60&t=315)
- **Action**: Open a new project folder. Use the chat interface to brainstorm and generate a PRD for your app.
- **Command Or Clicks**: Type: 'I need you to come up with a product requirements document for this app idea...'

### Switch to planning mode and paste the PRD
- **Timestamp**: [05:15](https://www.youtube.com/watch?v=zrT5wPwwQ60&t=315)
- **Action**: Change to planning mode, paste the PRD, and ask Claude to build the app. Approve the workspace permission.
- **Command Or Clicks**: Click 'Planning mode', paste PRD, send, approve workspace.

### Provide context for the correct model
- **Timestamp**: [06:49](https://www.youtube.com/watch?v=zrT5wPwwQ60&t=409)
- **Action**: When Claude suggests an outdated model, test the correct model in AI Studio and copy an example code snippet. Paste the snippet as context.
- **Command Or Clicks**: Copy code from AI Studio, paste into chat with: 'We should definitely go with Gemini 3 Pro...'

### Approve the implementation plan
- **Timestamp**: [08:14](https://www.youtube.com/watch?v=zrT5wPwwQ60&t=494)
- **Action**: Review the full implementation plan, expand it for a better view, and click 'Approve Claude's plan and start coding'.
- **Command Or Clicks**: Click 'Approve Claude's plan and start coding'.

### Switch to bypass permissions mode
- **Timestamp**: [09:07](https://www.youtube.com/watch?v=zrT5wPwwQ60&t=547)
- **Action**: Switch to 'Bypass permissions' to let Claude work without asking. Note the high-risk banner.
- **Command Or Clicks**: Click permissions dropdown > 'Bypass permissions'.

### Rename session and use preview pane
- **Timestamp**: [09:07](https://www.youtube.com/watch?v=zrT5wPwwQ60&t=547)
- **Action**: Rename the session to 'build thumbnail generator'. Use the preview button to see the live app once it's running.
- **Command Or Clicks**: Click session name to rename, click preview button.

### View code changes and give feedback
- **Timestamp**: [10:36](https://www.youtube.com/watch?v=zrT5wPwwQ60&t=636)
- **Action**: Click on any 'write' entry to see the diff. Use the orange button next to a line to give Claude feedback.
- **Command Or Clicks**: Click write entry, click orange button, type feedback.

### Enable auto-verify
- **Timestamp**: [10:36](https://www.youtube.com/watch?v=zrT5wPwwQ60&t=636)
- **Action**: Under the dropdown, enable 'autoverify' so Claude takes screenshots of the app and reviews it in real time.
- **Command Or Clicks**: Click dropdown > enable 'autoverify'.

### Add your Gemini API key
- **Timestamp**: [11:44](https://www.youtube.com/watch?v=zrT5wPwwQ60&t=704)
- **Action**: Open the .env.local file in VS Code and replace the placeholder with your actual API key. Save the file.
- **Command Or Clicks**: Open .env.local, replace key, save.

### Run end-to-end tests with preview
- **Timestamp**: [11:44](https://www.youtube.com/watch?v=zrT5wPwwQ60&t=704)
- **Action**: Ask Claude to use the preview window to run through the entire process and check the app works. Claude will fix any errors it finds.
- **Command Or Clicks**: Type: 'Please can you use the preview window to run through this entire process end to end...'

### Push code to GitHub
- **Timestamp**: [12:47](https://www.youtube.com/watch?v=zrT5wPwwQ60&t=767)
- **Action**: Create a private GitHub repository, copy its URL, and ask Claude to push all the code.
- **Command Or Clicks**: Create repo, copy URL, type: 'Please can you push all of this code up to our GitHub repository?'

### Run a local agent to redesign UI
- **Timestamp**: [15:03](https://www.youtube.com/watch?v=zrT5wPwwQ60&t=903)
- **Action**: Start a new session, select the project folder, add the 'front-end design skill' plugin, and ask the agent to redesign the UI.
- **Command Or Clicks**: New session > select folder > add plugin > type: 'Please use your front-end design skill to redesign the look and feel of this app.'

### Run a cloud agent in parallel
- **Timestamp**: [15:03](https://www.youtube.com/watch?v=zrT5wPwwQ60&t=903)
- **Action**: Start another session, switch from local to cloud environment, select the repository, and ask the agent to make a change (e.g., use 1K resolution).
- **Command Or Clicks**: New session > switch to cloud > select repo > type: 'For generating thumbnails, we need to be careful about the resolution...'

### Merge cloud agent changes via PR
- **Timestamp**: [15:03](https://www.youtube.com/watch?v=zrT5wPwwQ60&t=903)
- **Action**: When the cloud agent finishes, click 'Create PR', merge the pull request, delete the branch, and archive the session.
- **Command Or Clicks**: Click 'Create PR', merge, delete branch, archive session.

## Gotchas

### Bypass permissions mode is high risk and can take actions without asking.
- **Severity**: serious
- **Timestamp**: [09:07](https://www.youtube.com/watch?v=zrT5wPwwQ60&t=547)

### Do not give your Gemini API key directly to Claude; edit the .env file yourself for security.
- **Severity**: serious
- **Timestamp**: [11:44](https://www.youtube.com/watch?v=zrT5wPwwQ60&t=704)

### Claude may suggest outdated model names from training data; always verify with current docs.
- **Severity**: heads_up
- **Timestamp**: [06:49](https://www.youtube.com/watch?v=zrT5wPwwQ60&t=409)

### Zooming out to fit the preview window breaks the preview; hide it instead.
- **Severity**: heads_up
- **Timestamp**: [10:36](https://www.youtube.com/watch?v=zrT5wPwwQ60&t=636)

## Where to go next

If you want to take your Claude Code skills further, consider joining the Gentic Labs community for structured courses, live Q&A every Wednesday, and a community of AI builders. First 1,000 members get $7/month.

## Concepts surfaced

[[claude-code]] · [[ai-agents]] · [[mcp-servers]] · [[plugin-marketplace]] · [[cloud-agents]] · [[frontend-design]]
