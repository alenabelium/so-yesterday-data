---
video_id: KCJsdQpcfic
template_id: tutorial
template_version: 1
source_summary: ../summaries/2026-02-10-i-gave-opus-46-an-entire-dev-team-claude-code-agent-teams.md
source_transcript: ../transcripts/2026-02-10-i-gave-opus-46-an-entire-dev-team-claude-code-agent-teams.md
source_summary_hash: sha256:a015509d27650ab675e0e2560019534f5e247ff2afd30bfe2f6ead47e2ec788a
source_transcript_hash: sha256:7ffba4d4289731e9f3e7a885464f2410aad0f1850bc4c1a408660c63b47a55d0
fill_id: 66f303f0-843d-4b69-a031-e91589f66207
published_at: '2026-12-19T17:12:18.315295'
key_points_suppressed: true
provenance: agent:template-fill-v1
---

## Headline takeaway

Build a fitness tracker with a five-member Claude Code agent team that coordinates peer-to-peer, shares a task list, and supports human-in-the-loop control.

## Prerequisites

### Claude Code
- **Kind**: tool
- **Note**: Installed CLI tool for AI-assisted coding.

### Claude Code settings.json
- **Kind**: tool
- **Note**: Configuration file in the project's .claude folder.

### Opus 4.6
- **Kind**: knowledge
- **Note**: Model used for team members; experimental agent teams feature.

## Steps

### Send the agent team prompt
- **Timestamp**: [00:00](https://www.youtube.com/watch?v=KCJsdQpcfic&t=0)
- **Action**: Give Claude a prompt to build a fitness tracker app called Claude Fit, specifying team members and models.
- **Command Or Clicks**: Create an agent team to implement this from different angles. Team members: UX/UI designer, back-end developer, technical architect, database expert, devil's advocate. Use Opus for each team member.

### Interact with individual team members
- **Timestamp**: [01:19](https://www.youtube.com/watch?v=KCJsdQpcfic&t=79)
- **Action**: Access any team member's chat interface by pressing enter, interrupt them with escape, and send individual instructions.
- **Command Or Clicks**: Press Enter on a team member, then Escape to interrupt, then type message.

### Enable agent teams in settings
- **Timestamp**: [04:23](https://www.youtube.com/watch?v=KCJsdQpcfic&t=263)
- **Action**: Add the experimental agent teams property to the settings.json file in the project's .claude folder.
- **Command Or Clicks**: Create .claude folder, create settings.json, paste property.

### Customize team behavior
- **Timestamp**: [05:16](https://www.youtube.com/watch?v=KCJsdQpcfic&t=316)
- **Action**: Add instructions to your prompt to specify team members, models, approval requirements, and delegation mode.
- **Command Or Clicks**: Add to prompt: 'Create an agent team to explore this from different angles.' Specify models, approval, delegation.

### Use delegation mode and chat shortcuts
- **Timestamp**: [06:22](https://www.youtube.com/watch?v=KCJsdQpcfic&t=382)
- **Action**: Press Shift+Tab to enable delegation mode, and Shift+Up/Down to cycle between teammates.
- **Command Or Clicks**: Shift+Tab for delegation, Shift+Up/Down to cycle, Enter to send message.

### Run the app
- **Timestamp**: [07:00](https://www.youtube.com/watch?v=KCJsdQpcfic&t=420)
- **Action**: Start the development server to see the finished fitness tracker app.
- **Command Or Clicks**: npm run dev

## Gotchas

### Agent teams is experimental; use sub-agents for simple one-off tasks.
- **Severity**: heads_up
- **Timestamp**: [03:20](https://www.youtube.com/watch?v=KCJsdQpcfic&t=200)

### If the team lead doesn't shut down members, manually prompt to shut down.
- **Severity**: heads_up
- **Timestamp**: [06:22](https://www.youtube.com/watch?v=KCJsdQpcfic&t=382)

## Where to go next

Learn more about Claude Code agent teams in the linked article, and explore Agentic Labs for structured courses and community support.

## Concepts surfaced

[[claude-code]] · [[agent-teams]] · [[sub-agents]] · [[human-in-the-loop]] · [[delegation-mode]]
