---
video_id: 7zcfc0TbCj8
template_id: tutorial
template_version: 1
source_summary: ../summaries/2026-12-10-master-ollama-and-qwen-4-in-one-video-from-scratch.md
source_transcript: ../transcripts/2026-12-10-master-ollama-and-qwen-4-in-one-video-from-scratch.md
source_summary_hash: sha256:334c955a6ddc65b73972ca72f005c94dbcaea90389a54ab2fdb781ccd4b3b56e
source_transcript_hash: sha256:6b9cebb8312741b8b838131717799ad58db4b9638e6aeb220a833e94e538f2a4
fill_id: ccd5a6e4-52ad-4fe6-a394-08f5a852c2f9
published_at: '2026-12-11T04:50:08.730779'
key_points_suppressed: true
provenance: agent:template-fill-v1
---

## Headline takeaway

Run Qwen 4 locally with Ollama, analyze sensitive documents, and build a free invoice-checking web app.

## Prerequisites

### Ollama
- **Kind**: tool
- **Note**: Install from ollama.com; choose local mode on first run.

### Sufficient VRAM/RAM
- **Kind**: hardware
- **Note**: Qwen 4 needs ~24GB VRAM or 16GB VRAM with 32GB RAM; Mac needs ~48GB unified memory.

### Small Coder
- **Kind**: tool
- **Note**: A tiny programming agent optimized for local models; install via command from the video description.

### Node.js
- **Kind**: tool
- **Note**: Required for the web app example; the agent will create the necessary files.

## Steps

### Install Ollama and select local mode
- **Timestamp**: [02:21](https://www.youtube.com/watch?v=7zcfc0TbCj8&t=141)
- **Action**: Go to ollama.com, click download, and install. On first open, choose local mode. In settings, turn off cloud, enable automatic updates, and set the context window to 64,000 tokens.
- **Command Or Clicks**: Download from ollama.com; select local mode; adjust context window in settings.

### Download Qwen 4 model
- **Timestamp**: [03:35](https://www.youtube.com/watch?v=7zcfc0TbCj8&t=215)
- **Action**: In the Ollama chat tab, find Qwen 4 in the model list and click the download button. Alternatively, use the terminal command to pull the model.
- **Command Or Clicks**: ollama pull qwen4

### Install Small Coder agent
- **Timestamp**: [04:45](https://www.youtube.com/watch?v=7zcfc0TbCj8&t=285)
- **Action**: Copy the install command from the video description and run it in PowerShell or Terminal to install Small Coder, a programming agent optimized for local models.
- **Command Or Clicks**: Run the install command from the description.

### Run Qwen 4 and test with a prompt
- **Timestamp**: [06:58](https://www.youtube.com/watch?v=7zcfc0TbCj8&t=418)
- **Action**: Use the terminal or Ollama chat to run Qwen 4. Send a simple 'hello' message, then a more meaningful request like generating weekend specials for a restaurant.
- **Command Or Clicks**: ollama run qwen4

### Check performance with verbose mode
- **Timestamp**: [08:08](https://www.youtube.com/watch?v=7zcfc0TbCj8&t=488)
- **Action**: If responses are slow, run the model with --verbose to see eval rate (tokens per second). Use 'ollama ps' to check if the model fits entirely on GPU.
- **Command Or Clicks**: ollama run qwen4 --verbose; ollama ps

### Optimize context window and create custom model
- **Timestamp**: [09:21](https://www.youtube.com/watch?v=7zcfc0TbCj8&t=561)
- **Action**: Reduce context window to 32,000 tokens if memory is low. For further optimization, create a custom model variant by editing a Modelfile to change prediction settings.
- **Command Or Clicks**: Create Modelfile; ollama create qwen4-fast -f Modelfile

### Reduce reasoning effort
- **Timestamp**: [12:30](https://www.youtube.com/watch?v=7zcfc0TbCj8&t=750)
- **Action**: If still slow, lower the reasoning effort level using the --think flag set to low, medium, or high.
- **Command Or Clicks**: ollama run qwen4 --think low

### Analyze a lease document
- **Timestamp**: [13:18](https://www.youtube.com/watch?v=7zcfc0TbCj8&t=798)
- **Action**: Start a new chat, upload a lease document, and ask Qwen 4 to list every item that could cost money or trap the tenant, with risk levels.
- **Command Or Clicks**: Upload lease; prompt: 'You are reviewing this lease for the tenant...'

### Process invoice images
- **Timestamp**: [14:57](https://www.youtube.com/watch?v=7zcfc0TbCj8&t=897)
- **Action**: Upload three invoice images and ask Qwen 4 to consolidate them into a table, check calculations, and flag any discrepancies.
- **Command Or Clicks**: Upload invoices; prompt: 'Consolidate all items into one table...'

### Use Small Coder to generate a report
- **Timestamp**: [16:15](https://www.youtube.com/watch?v=7zcfc0TbCj8&t=975)
- **Action**: Open Small Coder in a folder with a CSV of reviews, select Qwen 4, and ask it to read the file, identify complaints, and create a report.html.
- **Command Or Clicks**: small; /models; prompt: 'read openbarrelreviews.csv...'
- **Choice Branch**: Use 'small --web' for a web interface.

### Build a web app with Small Coder
- **Timestamp**: [18:30](https://www.youtube.com/watch?v=7zcfc0TbCj8&t=1110)
- **Action**: Create a new folder for an invoicing app, run Small Coder in web mode, and paste a prompt to build a Node.js app that uses Ollama to check invoices.
- **Command Or Clicks**: small --web; paste prompt from description

### Test the invoice checking app
- **Timestamp**: [19:42](https://www.youtube.com/watch?v=7zcfc0TbCj8&t=1182)
- **Action**: Run the generated startup file, open the app in a browser, and drag and drop an invoice image to verify it flags errors.
- **Command Or Clicks**: Run startup file; open localhost URL

## Gotchas

### If you get an error creating a custom model on Windows, the Modelfile likely still has a .txt extension. Rename it to remove .txt.
- **Severity**: blocking
- **Timestamp**: [11:52](https://www.youtube.com/watch?v=7zcfc0TbCj8&t=712)

### The model may not fit entirely on GPU; check 'ollama ps' for distribution. If part is in RAM, performance drops significantly.
- **Severity**: serious
- **Timestamp**: [08:08](https://www.youtube.com/watch?v=7zcfc0TbCj8&t=488)

### Reducing the context window can make the model seem 'inattentive' if set too low.
- **Severity**: heads_up
- **Timestamp**: [03:35](https://www.youtube.com/watch?v=7zcfc0TbCj8&t=215)

## Where to go next

Learn how to set up your own personal AI assistant using Hermes, Agent, and Ollama in the next video.

## Concepts surfaced

[[local-llm]] · [[ollama]] · [[qwen4]] · [[coding-agent]] · [[context-window]] · [[vram]]
