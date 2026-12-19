---
video_id: HIaRu-_Gmno
template_id: tutorial
template_version: 1
source_summary: ../summaries/2026-03-16-your-computer-doesnt-matter-anymore-claude-code-ssh.md
source_transcript: ../transcripts/2026-03-16-your-computer-doesnt-matter-anymore-claude-code-ssh.md
source_summary_hash: sha256:42d72ec8b6bf838655bc6797dfd4d8008afd33c1e1716aa4ccdefb50df156aa2
source_transcript_hash: sha256:4a50d992757af681b639c1cfd2861a625a822616a02f02ede960cdeade24e390
fill_id: 71788498-052b-457f-8fd2-4aeb1baaf7e5
published_at: '2026-12-19T16:42:29.374277'
key_points_suppressed: true
provenance: agent:template-fill-v1
---

## Headline takeaway

Run Claude Code on a remote VPS via SSH so your code, dependencies, and AI agent live in the cloud, accessible from any device.

## Prerequisites

### Hostinger account
- **Kind**: account
- **Note**: To spin up a VPS with the N8N one-click template.

### Claude Code subscription or API token
- **Kind**: account
- **Note**: Needed to sign in to Claude Code on the VPS; subscription recommended to avoid high API costs.

### SSH key pair
- **Kind**: tool
- **Note**: Generate locally with ssh-keygen; the public key is added to the VPS.

### Command line access
- **Kind**: knowledge
- **Note**: Basic familiarity with terminal commands on both local machine and VPS.

## Steps

### Start a new session and add SSH connection
- **Timestamp**: [03:20](https://www.youtube.com/watch?v=HIaRu-_Gmno&t=200)
- **Action**: In Claude Code Desktop, go to the code tab, start a new session, and click 'add SSH connection' to begin configuring a remote server connection.
- **Command Or Clicks**: Code tab > New session > Add SSH connection

### Deploy a VPS on Hostinger
- **Timestamp**: [04:03](https://www.youtube.com/watch?v=HIaRu-_Gmno&t=243)
- **Action**: Use the provided Hostinger link to deploy a VPS with the N8N one-click template. Select a plan (KVM2 recommended), apply coupon code 'Leon' for 10% off, and complete checkout. Set your root password.
- **Command Or Clicks**: Select plan (KVM2) > Enter coupon 'Leon' > Checkout > Set root password

### Install Claude Code on the VPS
- **Timestamp**: [04:50](https://www.youtube.com/watch?v=HIaRu-_Gmno&t=290)
- **Action**: In the Hostinger terminal, run the installation command, set up the PATH variable, and source the profile. Then run 'claude' to start Claude Code and sign in with your subscription or API token.
- **Command Or Clicks**: curl -fsSL https://claude.ai/install.sh | bash
export PATH="$PATH:$HOME/.local/bin"
source ~/.profile
claude

### Generate an SSH key pair locally
- **Timestamp**: [06:20](https://www.youtube.com/watch?v=HIaRu-_Gmno&t=380)
- **Action**: On your local machine, open a terminal and run ssh-keygen to create a key pair. Provide a name (e.g., hostingervp) and press Enter for passphrase. Then copy the public key to your clipboard.
- **Command Or Clicks**: ssh-keygen -t ed25519 -C "your_email@example.com"
# Name: hostingervp
# Copy public key: cat ~/.ssh/hostingervp.pub | pbcopy (Mac) or clip (Windows)

### Add the public key to the VPS
- **Timestamp**: [07:21](https://www.youtube.com/watch?v=HIaRu-_Gmno&t=441)
- **Action**: On the VPS, create the .ssh directory, append the public key to authorized_keys, and set correct permissions.
- **Command Or Clicks**: mkdir -p ~/.ssh
echo "<your-public-key>" >> ~/.ssh/authorized_keys
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys

### Configure the SSH connection in Claude Code Desktop
- **Timestamp**: [08:02](https://www.youtube.com/watch?v=HIaRu-_Gmno&t=482)
- **Action**: In Claude Code Desktop, fill in the SSH connection details: user (from 'whoami' on VPS), server host (IPv4 address), port 22, and identity file path (e.g., ~/.ssh/hostingervp). Test the connection.
- **Command Or Clicks**: User: root
Host: <IPv4>
Port: 22
Identity file: ~/.ssh/hostingervp

### Create a project folder on the remote server
- **Timestamp**: [08:40](https://www.youtube.com/watch?v=HIaRu-_Gmno&t=520)
- **Action**: In Claude Code Desktop, create a new session, select the remote server, and create a subdirectory (e.g., projects) using the mkdir command. Then select that folder and trust the workspace.
- **Command Or Clicks**: mkdir projects
Select folder > Trust workspace

## Gotchas

### Copying the public key directly from the terminal output doesn't work; you must copy the file contents (e.g., with pbcopy or clip).
- **Severity**: blocking
- **Timestamp**: [06:50](https://www.youtube.com/watch?v=HIaRu-_Gmno&t=410)

### Use the subscription plan for Claude Code, as API tokens can get really expensive.
- **Severity**: serious
- **Timestamp**: [05:30](https://www.youtube.com/watch?v=HIaRu-_Gmno&t=330)

### The identity file path must exclude the .pub extension.
- **Severity**: blocking
- **Timestamp**: [08:10](https://www.youtube.com/watch?v=HIaRu-_Gmno&t=490)

## Where to go next

For more advanced Claude Code tips and tricks, join the Agentic Labs community with weekly Q&A sessions and specialized classrooms. Check out the next recommended video on YouTube.

## Concepts surfaced

[[ssh]] · [[vps]] · [[claude-code]] · [[remote-development]]
