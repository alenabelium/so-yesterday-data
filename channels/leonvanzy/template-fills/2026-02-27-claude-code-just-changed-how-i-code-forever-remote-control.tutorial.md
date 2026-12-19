---
video_id: u7gx6_LXdnI
template_id: tutorial
template_version: 1
source_summary: ../summaries/2026-02-27-claude-code-just-changed-how-i-code-forever-remote-control.md
source_transcript: ../transcripts/2026-02-27-claude-code-just-changed-how-i-code-forever-remote-control.md
source_summary_hash: sha256:f95bb7654ad84476d98f819c91c11c4ea9c687e65789a84b40a04aa19bee858e
source_transcript_hash: sha256:3a44fe9eaf78034d3aba35adb55ed8f48d63dec46fcc8e6d353a8381841821eb
fill_id: 65e62b49-e38c-4785-b933-e7af4acf809a
published_at: '2026-12-19T16:52:23.483092'
key_points_suppressed: true
provenance: agent:template-fill-v1
---

## Headline takeaway

Control local Claude Code sessions from your phone via the Claude mobile app, with code staying on your machine.

## Prerequisites

### Claude Code
- **Kind**: tool
- **Note**: CLI tool installed on your machine, with the project folder trusted when starting Claude.

### Claude mobile app
- **Kind**: tool
- **Note**: iOS or Android app to control remote sessions.

### Claude Desktop app
- **Kind**: tool
- **Note**: Optional, to view and manage remote sessions from your computer.

## Steps

### Open your project folder
- **Timestamp**: [00:20](https://www.youtube.com/watch?v=u7gx6_LXdnI&t=20)
- **Action**: Open the project folder where you want to use Claude Code. It can be blank or an existing project. When starting Claude, ensure you enable 'yes, I trust this folder'.
- **Command Or Clicks**: Open your project folder

### Run the remote control command
- **Timestamp**: [00:40](https://www.youtube.com/watch?v=u7gx6_LXdnI&t=40)
- **Action**: Exit Claude Code and run the command to start a remote control session. You'll get a URL or a QR code by pressing spacebar.
- **Command Or Clicks**: claude remote control

### Connect via the mobile app
- **Timestamp**: [01:10](https://www.youtube.com/watch?v=u7gx6_LXdnI&t=70)
- **Action**: Open the Claude app on your mobile device, go to the Code section, and select the remote connection you just created.
- **Command Or Clicks**: Open Claude app > Code > Select remote connection

### Send a prompt and approve permissions
- **Timestamp**: [01:20](https://www.youtube.com/watch?v=u7gx6_LXdnI&t=80)
- **Action**: Send a message like 'create a simple vit app'. Claude will ask clarifying questions; select your choice and allow all permissions to proceed.
- **Command Or Clicks**: Send message, select option, allow permissions

### Monitor progress and files
- **Timestamp**: [01:40](https://www.youtube.com/watch?v=u7gx6_LXdnI&t=100)
- **Action**: Watch Claude work on your phone while files appear in the folder structure on your machine. The code stays local, no cloud deployment needed.
- **Command Or Clicks**: Observe file creation in project folder

### Rename the session in Desktop app
- **Timestamp**: [02:00](https://www.youtube.com/watch?v=u7gx6_LXdnI&t=120)
- **Action**: Open the Claude Desktop app, go to Code, see the remote session, and rename it. The change syncs back to your mobile app after refreshing.
- **Command Or Clicks**: Claude Desktop > Code > Rename session

## Gotchas

### You must enable 'yes, I trust this folder' when starting Claude, otherwise remote control won't work.
- **Severity**: blocking
- **Timestamp**: [00:20](https://www.youtube.com/watch?v=u7gx6_LXdnI&t=20)

## Where to go next

Claude is adding features fast. If you feel overwhelmed, join the Aentic Lab community for classrooms on AI tooling including Claude Code. First 1,000 members get $7/month.

## Concepts surfaced

[[claude-code]] · [[remote-control]] · [[mobile-app]] · [[local-development]]
