---
video_id: fiZfVTsPy-w
template_id: tutorial
template_version: 1
source_summary: ../summaries/2026-01-08-your-claude-code-terminal-should-look-like-this.md
source_transcript: ../transcripts/2026-01-08-your-claude-code-terminal-should-look-like-this.md
source_summary_hash: sha256:6c66369a44081e06ba0fc40fa23b3e9fd1b5a0661af5e2d78d3185a302c520dd
source_transcript_hash: sha256:d7bcc36adb00a6f622eb193761013b4e9288fc5db486c5f925100c48bcf638b6
fill_id: 45a0f786-901d-461f-b448-bf435d3f57a1
published_at: '2026-12-19T17:42:35.107695'
key_points_suppressed: true
provenance: agent:template-fill-v1
---

## Headline takeaway

Turn your plain Claude Code terminal into a dashboard showing model, context usage, git branch, and project folder with a built-in command.

## Prerequisites

### Claude Code
- **Kind**: tool
- **Note**: The AI coding assistant whose built-in /status-line command is configured in this tutorial.

### JQ (Linux/Mac/WSL)
- **Kind**: tool
- **Note**: Required on Linux, Mac, and WSL to parse JSON and display status line info; not needed on Windows.

## Steps

### Start Claude Code in your terminal
- **Timestamp**: [01:50](https://www.youtube.com/watch?v=fiZfVTsPy-w&t=110)
- **Action**: Open a terminal (PowerShell on Windows, or your preferred shell on Mac/Linux/WSL) and launch Claude Code to see the default view.
- **Command Or Clicks**: cla

### Run the /status-line command with environment context
- **Timestamp**: [02:46](https://www.youtube.com/watch?v=fiZfVTsPy-w&t=166)
- **Action**: Invoke the built-in status-line command. Before sending, tell the agent your operating system (Windows, Linux, Mac, or WSL) to avoid wrong command assumptions. Also request a separate script file (PS1 for Windows, sh for others) so the global settings file only references it.
- **Command Or Clicks**: /status-line
- **Choice Branch**: On Windows: 'I am using Windows. Please use a separate PS1 file for the script.' On Linux/Mac/WSL: 'I am using Linux/Mac/WSL. Please use a separate sh file for the script.'

### Fix the user folder if the agent gets it wrong
- **Timestamp**: [04:24](https://www.youtube.com/watch?v=fiZfVTsPy-w&t=264)
- **Action**: If the status-line agent writes files to an incorrect user folder (common on Windows), copy the correct path to your actual user folder and tell Claude to use it.
- **Command Or Clicks**: I think you added the files to the wrong folder. This is the correct user folder: <paste path>

### Customize the status line data points
- **Timestamp**: [05:00](https://www.youtube.com/watch?v=fiZfVTsPy-w&t=300)
- **Action**: Ask the status-line agent to add specific data points in order: model name, a progress bar with percentage of context tokens used, the git branch, and the project name.
- **Command Or Clicks**: Please add these to the status line in order: model name, progress bar percentage context used tokens, git branch, project name.

### Debug incorrect values with a log file
- **Timestamp**: [06:00](https://www.youtube.com/watch?v=fiZfVTsPy-w&t=360)
- **Action**: If the progress bar or percentage is wrong, ask the agent to write the status line structure to a debug file, then reference that file to fix the issue.
- **Command Or Clicks**: Write the status line structure to a debug file and use it to fix the progress bar and percentage.

### Assign colors to each data point
- **Timestamp**: [07:00](https://www.youtube.com/watch?v=fiZfVTsPy-w&t=420)
- **Action**: Ask the agent to improve the look by assigning different colors to each data point in the status line.
- **Command Or Clicks**: Please make the status line look better by assigning different colors to each data point.

### Install JQ on Linux/Mac/WSL
- **Timestamp**: [08:12](https://www.youtube.com/watch?v=fiZfVTsPy-w&t=492)
- **Action**: On Linux, Mac, or WSL, install JQ using the appropriate package manager command for your OS.
- **Command Or Clicks**: sudo apt-get install jq  # example for Debian/Ubuntu

### Set up status line on Linux/Mac/WSL
- **Timestamp**: [08:30](https://www.youtube.com/watch?v=fiZfVTsPy-w&t=510)
- **Action**: Run /status-line again, specify your environment (WSL, Linux, or Mac), request a separate sh file, and then repeat the customization steps used on Windows.
- **Command Or Clicks**: /status-line

## Gotchas

### Always tell the status-line agent your actual operating system; otherwise it may assume Linux and produce errors.
- **Severity**: blocking
- **Timestamp**: [02:46](https://www.youtube.com/watch?v=fiZfVTsPy-w&t=166)

### On Windows, the status-line agent may write files to the wrong user folder; verify and correct the path.
- **Severity**: blocking
- **Timestamp**: [04:24](https://www.youtube.com/watch?v=fiZfVTsPy-w&t=264)

### On Linux/Mac/WSL, JQ must be installed or the status line won't display information.
- **Severity**: blocking
- **Timestamp**: [08:12](https://www.youtube.com/watch?v=fiZfVTsPy-w&t=492)

## Where to go next

Check the community link for ready-made status line scripts, and watch for more Claude Code tips in upcoming videos.

## Concepts surfaced

[[claude-code]] · [[status-line]] · [[terminal-dashboard]]
