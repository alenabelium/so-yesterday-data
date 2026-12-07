---
video_id: ZMCwOIqCli8
template_id: tutorial
template_version: 1
source_summary: ../summaries/2026-12-07-master-claude-code-in-30-minutes-beginner-crash-course.md
source_transcript: ../transcripts/2026-12-07-master-claude-code-in-30-minutes-beginner-crash-course.md
source_summary_hash: sha256:47d1af6ae9436c2c2a1e8ae51d8313490b5853859c5067b91c51bdb21023a9b6
source_transcript_hash: sha256:e0621206ad3fc775aeb41ff4100f139c589940be494a7785d5c8b2bb6d7ee081
fill_id: 649db779-3f2f-4d4f-9465-9feeb5c1d01b
published_at: '2026-12-07T14:57:09.682618'
key_points_suppressed: true
provenance: agent:template-fill-v1
---

## Headline takeaway

Build a full restaurant site with a 3D booking system and promo video using Claude Code, from setup to advanced agent memory and skills.

## Prerequisites

### Claude Pro subscription
- **Kind**: account
- **Note**: At least a $20 plan is required for serious work; free tier is insufficient.

### Terminal or desktop app
- **Kind**: tool
- **Note**: Install Claude Code via terminal or download the desktop app from claude.com/download.

### Operating system
- **Kind**: os
- **Note**: Mac, Linux, WSL on Windows, or Windows with PowerShell/Command Line.

## Steps

### Install Claude Code in the terminal
- **Timestamp**: [06:31](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=391)
- **Action**: Copy the install command for your OS from the provided page and run it in your terminal. For Windows, use the PowerShell or Command Line command.
- **Command Or Clicks**: Copy command from claude.com/download and run in PowerShell or Command Prompt.

### Set up a project folder and launch Claude
- **Timestamp**: [07:00](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=420)
- **Action**: Create a new folder for your project, open a command prompt in that folder, and run the 'claude' command to start Claude Code.
- **Command Or Clicks**: Type 'claude' in the command prompt.

### Choose theme and login method
- **Timestamp**: [07:10](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=430)
- **Action**: Select a design theme (e.g., dark mode) and choose a login method: use your Claude subscription or provide an API key. The host recommends the subscription for cost efficiency.
- **Command Or Clicks**: Choose 'dark mode' and select 'Claude subscription'.
- **Choice Branch**: If you don't have a subscription, sign up at claude.com/pricing.

### Run the /power up command
- **Timestamp**: [08:54](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=534)
- **Action**: Type '/power up' to access interactive lessons created by Anthropic to learn Claude Code basics.
- **Command Or Clicks**: Type '/power up' and press Enter.

### Send your first message
- **Timestamp**: [08:54](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=534)
- **Action**: Send a simple message like 'hello' to verify the setup is working.
- **Command Or Clicks**: Type 'hello' and press Enter.

### Check context window usage
- **Timestamp**: [09:54](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=594)
- **Action**: Run '/context' to view your context window usage and understand how the wrapper adds tokens.
- **Command Or Clicks**: Type '/context'.

### Clear the session
- **Timestamp**: [10:30](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=630)
- **Action**: Use '/clear' to free up the context window when needed.
- **Command Or Clicks**: Type '/clear'.

### Enable voice control
- **Timestamp**: [11:10](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=670)
- **Action**: Run '/voice' to enable voice mode, then hold the spacebar to speak your commands.
- **Command Or Clicks**: Type '/voice', then hold spacebar to talk.

### Create a Tetris game
- **Timestamp**: [11:10](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=670)
- **Action**: Use voice or text to ask Claude to create a simple Tetris game that works in the browser. It takes about 3 minutes.
- **Command Or Clicks**: Say: 'Please, can you create a simple Tetris game that works in the browser?'

### Change the model
- **Timestamp**: [12:09](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=729)
- **Action**: Use the '/model' command to switch between Fable, Opus, Sonnet, and Haiku. The host prefers Opus for general tasks, Fable for complex ones, Sonnet for documentation, and Haiku for small tasks.
- **Command Or Clicks**: Type '/model' and select a model.

### Adjust reasoning effort
- **Timestamp**: [12:30](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=750)
- **Action**: Set the effort level (low, medium, high, extra high, maximum) to control token usage and decision time. The host recommends starting with high and switching to extra high only if needed.
- **Command Or Clicks**: Use the model switcher to set effort level.

### Enable remote control from phone
- **Timestamp**: [13:30](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=810)
- **Action**: Run '/rc' to allow controlling the session from the Claude app on your phone.
- **Command Or Clicks**: Type '/rc'.

### Send session to desktop app
- **Timestamp**: [14:00](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=840)
- **Action**: Run '/desktop' to continue the session in the desktop application.
- **Command Or Clicks**: Type '/desktop'.

### Download and open Claude desktop app
- **Timestamp**: [14:30](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=870)
- **Action**: Go to claude.com/download, install the desktop app, and log in. Click the 'Code' tab to start a new Claude Code session.
- **Command Or Clicks**: Visit claude.com/download, install, open, click 'Code' tab.

### Select project folder and model
- **Timestamp**: [14:50](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=890)
- **Action**: In the desktop app, use the drop-down menu to select a project folder, choose the model (e.g., Opus 5.5), and set reasoning level to 'medium'.
- **Command Or Clicks**: Click folder drop-down, select folder, click model switcher, choose Opus 5.5, set reasoning to 'medium'.

### Set permissions mode
- **Timestamp**: [15:07](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=907)
- **Action**: Leave permissions mode on 'auto' for automatic execution, or switch to 'bypass' to never ask permission, or manual approval mode.
- **Command Or Clicks**: Select permissions mode: auto, manual, or bypass.

### Understand MCP connectors
- **Timestamp**: [16:05](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=965)
- **Action**: Learn that MCP (Model Context Protocol) connects your agent to external tools like Gmail or Google Drive. In Claude, these are called 'connectors' or 'plugins'.
- **Command Or Clicks**: Click the plus icon, then 'Plugins' to see available connectors.

### Add a custom connector
- **Timestamp**: [17:25](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=1045)
- **Action**: Go to Plugin Management > Connectors, click 'Add Custom Connector', and note the 'MCP Server URL' placeholder, proving it's an MCP server.
- **Command Or Clicks**: Click 'Add Custom Connector', name it, see 'MCP Server URL' field.

### Explore skills tab
- **Timestamp**: [18:43](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=1123)
- **Action**: In the plugin marketplace, check the 'Skills' tab. Skills are reusable prompts, e.g., 'frontend design' for better UI.
- **Command Or Clicks**: Click 'Skills' tab in plugin management.

### Create a landing page without skills
- **Timestamp**: [18:43](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=1123)
- **Action**: Ask Claude to create a landing page for 'Oak and Barrel' restaurant, but tell it not to use any skills. Observe the default, mediocre result.
- **Command Or Clicks**: Say: 'Please create a nice landing page for a restaurant called Oak and Barrel...' then 'Please don't use any skills on this machine for this task.'

### Preview the site in built-in browser
- **Timestamp**: [19:00](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=1140)
- **Action**: Use the built-in browser in Claude Code to preview the generated website.
- **Command Or Clicks**: Click the preview button in the desktop app.

### Create agents.md memory file
- **Timestamp**: [20:41](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=1241)
- **Action**: Ask Claude to create an agents.md file with a rule, e.g., 'respond only with emojis', to demonstrate agent memory.
- **Command Or Clicks**: Say: 'Please create an agents.md file with one rule: respond only with emojis.'

### Test memory across sessions
- **Timestamp**: [21:30](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=1290)
- **Action**: Open a new session in the same project and ask 'What does Oak and Barrel sell?' to see the agent follow the memory rule.
- **Command Or Clicks**: Start new session, type 'What does Oak and Barrel sell?'

### Update agents.md with real info
- **Timestamp**: [21:50](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=1310)
- **Action**: Ask Claude to update the memory file with the restaurant's address, phone, hours, and a rule to make pages mobile-friendly and test in browser.
- **Command Or Clicks**: Say: 'Update the agents.md file... The Oak and Barrel is located at 1 Burrell Lane... Make every page mobile-friendly and test your changes in the browser before reporting completion.'

### Fix website based on memory
- **Timestamp**: [22:16](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=1336)
- **Action**: Create a new empty session and ask Claude to fix the website based on the memory file, demonstrating cross-session memory.
- **Command Or Clicks**: Type: 'Please fix the website based on the memory file.'

### Add menu CSV to docs folder
- **Timestamp**: [23:00](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=1380)
- **Action**: Provide a menu CSV file and ask Claude to create a 'docs' folder, add the CSV, and add a rule to agents.md to reference it for menu-related tasks.
- **Command Or Clicks**: Drop menu CSV into chat, say: 'Please create a new folder called docs. Please add the CSV file to this folder. Then add a rule to agents.md to reference this CSV file for everything related to the menu.'

### Install frontend design skill
- **Timestamp**: [25:47](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=1547)
- **Action**: In the desktop app, go to Plugins > Plugin Management > Skills, search for 'frontend design', and install it. Start a new session to use it.
- **Command Or Clicks**: Click plus icon > Plugins > Plugin Management > Skills > search 'frontend design' > Install.

### Use the skill to redesign site
- **Timestamp**: [26:00](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=1560)
- **Action**: In a new session, either use the slash command '/frontend-design' or ask Claude to use the skill to redesign the Oak and Barrel site.
- **Command Or Clicks**: Type '/frontend-design' or say: 'Please use your frontend design skills to redesign our Oak and Barrel site.'

### Add a design system from reference image
- **Timestamp**: [26:39](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=1599)
- **Action**: Copy a reference image from Dribbble, paste it into Claude Code, and ask it to create a design system in docs/design.md and add a rule to agents.md to use it.
- **Command Or Clicks**: Paste image, say: 'Use this link to create a design system. Save the design system in the /docs folder, in the /design.md file. Add a rule to agents.md to use this design system when creating new pages and components.'

### Add 3D booking system
- **Timestamp**: [28:29](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=1709)
- **Action**: Start a new session and dictate a request to add a 3D map of the restaurant for table reservations, with filters for guests, time, and date.
- **Command Or Clicks**: Say: 'Let's take it to the next level by adding 3D elements to our website. I think the booking page should be a 3D map of our restaurant...'

### Install Remotion skill for video
- **Timestamp**: [29:59](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=1799)
- **Action**: Go to Plugins > Plugin Management > Skills, search for 'Remotion', and install the skill from Remotion-dev. Start a new session.
- **Command Or Clicks**: Click plus icon > Plugins > Plugin Management > Skills > search 'Remotion' > Install.

### Create promotional video
- **Timestamp**: [30:30](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=1830)
- **Action**: In a new session, ask Claude to use the Remotion skill to create a 15-second promotional video for the restaurant, following the design system and using external sources.
- **Command Or Clicks**: Say: 'Please use your Remotion skills to create a short promotional video for our restaurant. It should be quick, somewhere around 15 seconds...'

### Rename sessions for management
- **Timestamp**: [30:50](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=1850)
- **Action**: Rename the two running sessions (e.g., '3D restaurant reservation map' and 'promotional video') for easier management.
- **Command Or Clicks**: Right-click session name, select 'Rename'.

### Preview the promo video
- **Timestamp**: [31:07](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=1867)
- **Action**: Scroll down on the homepage to see the embedded promo video and play it.
- **Command Or Clicks**: Scroll to video, click play.

### Explore the 3D booking system
- **Timestamp**: [31:55](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=1915)
- **Action**: Interact with the 3D map: zoom, rotate, select date/time, number of guests, and see available tables.
- **Command Or Clicks**: Use mouse to zoom/rotate, select date/time, choose table.

## Gotchas

### Claude Code is not free; you need at least a $20 plan for serious work.
- **Severity**: blocking
- **Timestamp**: [04:06](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=246)

### The context window fills up; use /clear to free space and be aware that results degrade near the limit.
- **Severity**: serious
- **Timestamp**: [09:54](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=594)

### Avoid using the maximum reasoning effort; it spends more tokens without significantly better results.
- **Severity**: heads_up
- **Timestamp**: [12:30](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=750)

### Be careful when installing skills from skills.sh; anyone can post, so choose proven brands.
- **Severity**: serious
- **Timestamp**: [25:00](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=1500)

### The agent makes assumptions about business info (address, phone, menu) if not provided; use agents.md and docs to correct.
- **Severity**: heads_up
- **Timestamp**: [19:39](https://www.youtube.com/watch?v=ZMCwOIqCli8&t=1179)

## Where to go next

Download the source code and memory file from the host's community (link in description). Like and subscribe for more agent programming lessons.

## Concepts surfaced

[[agent-memory]] · [[model-context-protocol]] · [[agent-skills]] · [[claude-code]] · [[3d-web-design]] · [[video-generation]]
