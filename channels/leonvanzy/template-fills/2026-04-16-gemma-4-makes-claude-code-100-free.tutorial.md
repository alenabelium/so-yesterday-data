---
video_id: -kA-8QJXY1g
template_id: tutorial
template_version: 1
source_summary: ../summaries/2026-04-16-gemma-4-makes-claude-code-100-free.md
source_transcript: ../transcripts/2026-04-16-gemma-4-makes-claude-code-100-free.md
source_summary_hash: sha256:2846cfe66f62a1c621b7891ed61869563d8718797a89fe9217e52f2a1b9f89a5
source_transcript_hash: sha256:7d5f0ab04358c5cff42ebb6cb9285a68b311bfa1194a0412f776750b5ad458dd
fill_id: df08913a-26a5-4813-a717-79e2352a4582
published_at: '2026-12-19T16:02:14.610105'
key_points_suppressed: true
provenance: agent:template-fill-v1
---

## Headline takeaway

Run Google's open-weight Gemma 4 locally with Claude Code for a free, fast coding agent on consumer hardware.

## Prerequisites

### LM Studio
- **Kind**: tool
- **Note**: Download for your OS; used to run Gemma 4 on GPU.

### NVIDIA GPU with 16GB VRAM
- **Kind**: hardware
- **Note**: Recommended for the 26B model; smaller models work with less.

### Claude Code
- **Kind**: tool
- **Note**: The coding agent you'll configure to use Gemma 4.

### Gemma 4 model
- **Kind**: tool
- **Note**: Download via LM Studio; 26B A4B recommended.

## Steps

### Download and install LM Studio
- **Timestamp**: [08:00](https://www.youtube.com/watch?v=-kA-8QJXY1g&t=480)
- **Action**: Go to LM Studio's website and download the installer for your operating system. Install it and launch the application.
- **Command Or Clicks**: Visit lmstudio.ai, download for your OS, install, and open.

### Search and download Gemma 4 model
- **Timestamp**: [08:30](https://www.youtube.com/watch?v=-kA-8QJXY1g&t=510)
- **Action**: In LM Studio, use the model search to find 'Gemma 4 26B A4B'. Click the download button to fetch the model. Note the mixture-of-experts architecture that loads only ~4B parameters for speed.
- **Command Or Clicks**: Model search → 'Gemma 4 26B A4B' → Download.

### Load the model and enable server
- **Timestamp**: [09:12](https://www.youtube.com/watch?v=-kA-8QJXY1g&t=552)
- **Action**: After downloading, load the model in LM Studio. Go to the Developer tab, wait for it to load, then enable the local server (off by default). Copy the server URL.
- **Command Or Clicks**: Developer tab → Enable server → Copy URL.

### Configure Claude Code settings
- **Timestamp**: [09:40](https://www.youtube.com/watch?v=-kA-8QJXY1g&t=580)
- **Action**: In your project folder, create a `.claude` folder with a `settings.json` file. Paste the configuration that changes the base URL to your LM Studio server and sets the active model to the Gemma 4 model name.
- **Command Or Clicks**: Create `.claude/settings.json` with `baseUrl` and `model` fields.

### Test Claude Code with Gemma 4
- **Timestamp**: [10:00](https://www.youtube.com/watch?v=-kA-8QJXY1g&t=600)
- **Action**: Start Claude Code in your terminal. Send a message like 'hey' and observe the model processing on the right. Ask 'what model are you?' to confirm it's using Gemma 4. Run a coding task to see speed and instruction-following.
- **Command Or Clicks**: Run `claude` in terminal, then send prompts.

## Gotchas

### Ollama currently has a bug that runs Gemma 4 on CPU instead of GPU, making it too slow. Use LM Studio instead.
- **Severity**: blocking
- **Timestamp**: [05:01](https://www.youtube.com/watch?v=-kA-8QJXY1g&t=301)

### The 26B model requires about 16GB VRAM; if you have less, choose a smaller model for acceptable performance.
- **Severity**: heads_up
- **Timestamp**: [06:19](https://www.youtube.com/watch?v=-kA-8QJXY1g&t=379)

### Open-source models may need reprompting a few times for best results; results vary with hardware.
- **Severity**: heads_up
- **Timestamp**: [06:19](https://www.youtube.com/watch?v=-kA-8QJXY1g&t=379)

## Where to go next

Check out the dedicated video on Claude Code channels for mobile interaction, and join Agentic Labs for courses on Claude Code and agentic coding.

## Concepts surfaced

[[claude-code]] · [[gemma-4]] · [[lm-studio]] · [[local-llm]] · [[mixture-of-experts]]
