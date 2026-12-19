---
video_id: BYPlfLQm0CQ
template_id: tech-overview
template_version: 1
source_summary: ../summaries/2026-01-25-realtime-ai-voices-ai-livestreamers-blender-3d-agents-realti.md
source_transcript: ../transcripts/2026-01-25-realtime-ai-voices-ai-livestreamers-blender-3d-agents-realti.md
source_summary_hash: sha256:deb907924ce0ca49ba07aedf0d4cfb3639839e6324a4e7dbb69a250962ab15a8
source_transcript_hash: sha256:f20a72d79520f9e7c9633b243e0b395c60e968bf93d812c5fd41ba16966f7725
fill_id: db11d5c8-a25f-4ade-b6eb-0d87573130c9
published_at: '2026-12-19T14:31:16.818683'
key_points_suppressed: true
provenance: agent:template-fill-v1
---

## Headline takeaway

This week's AI news is dominated by four new voice AIs, including Nvidia's open-source PersonaPlex and Microsoft's Vibe Voice ASR, plus a wave of video, 3D, and OCR breakthroughs.

## Tools covered

### Vega
- **Vendor**: Nvidia
- **Timestamp**: [00:00](https://www.youtube.com/watch?v=BYPlfLQm0CQ&t=0)
- **Why It Matters**: Vision-as-inverse-graphics agent that turns a single image into an editable 3D scene in Blender, handling reflective materials and object interactions.
- **Sota Comparison**: Outperforms other AI Blender agents on average across benchmarks.
- **Sota Band**: beats
- **Access Constraint**: Open-source, requires CUDA GPU

### Video Mama
- **Vendor**: Unknown
- **Category**: video
- **Timestamp**: [02:34](https://www.youtube.com/watch?v=BYPlfLQm0CQ&t=154)
- **Why It Matters**: State-of-the-art video segmentation that separates objects from backgrounds with high accuracy, even on challenging hair and smoke.
- **Sota Comparison**: Performs best on multiple benchmark scores.
- **Sota Band**: beats
- **Access Constraint**: Open-source

### Light-on OCR
- **Vendor**: Unknown
- **Category**: other
- **Timestamp**: [04:44](https://www.youtube.com/watch?v=BYPlfLQm0CQ&t=284)
- **Why It Matters**: A tiny 1B parameter OCR model that parses complex images, tables, and scans with high accuracy, running on consumer hardware.
- **Sota Comparison**: Beats DeepSeek OCR and Baidu Paddle OCR, which are much larger.
- **Sota Band**: beats
- **Access Constraint**: Open-source, ~2GB total size

### PersonaPlex
- **Vendor**: Nvidia
- **Timestamp**: [06:40](https://www.youtube.com/watch?v=BYPlfLQm0CQ&t=400)
- **Why It Matters**: Free, open-source real-time conversational AI with system prompts for role-playing, such as customer service or receptionist scenarios.
- **Sota Band**: new
- **Access Constraint**: Open-source, ~17GB, 7B parameters

### CoDance
- **Vendor**: Alibaba
- **Category**: video
- **Timestamp**: [11:52](https://www.youtube.com/watch?v=BYPlfLQm0CQ&t=712)
- **Why It Matters**: Animates multiple characters in an image from a pose skeleton, handling anime, 3D, and non-human proportions consistently.
- **Sota Comparison**: Outperforms Animate Anyone, Mimic Motion, and UniAnimate, especially with multiple characters.
- **Sota Band**: beats
- **Access Constraint**: Technical paper only

### Waypoint 1
- **Vendor**: Unknown
- **Category**: world-model
- **Timestamp**: [13:11](https://www.youtube.com/watch?v=BYPlfLQm0CQ&t=791)
- **Why It Matters**: Real-time interactive video generator with near-zero latency, allowing users to explore scenes by moving the mouse and pressing arrow keys.
- **Sota Band**: new
- **Access Constraint**: Open-source small model, ~25.2GB

### OmniTransfer
- **Vendor**: Unknown
- **Category**: video
- **Timestamp**: [15:13](https://www.youtube.com/watch?v=BYPlfLQm0CQ&t=913)
- **Why It Matters**: Transfers VFX, pose, camera motion, character, and style from a reference video to a new video, with high consistency.
- **Sota Comparison**: Beats other video generators in VFX, expression, and style transfer.
- **Sota Band**: beats
- **Access Constraint**: Technical paper and GitHub repo, no release indication

### Qwen-3-TTS
- **Vendor**: Alibaba
- **Category**: audio
- **Timestamp**: [20:35](https://www.youtube.com/watch?v=BYPlfLQm0CQ&t=1235)
- **Why It Matters**: State-of-the-art text-to-speech with voice cloning from a few seconds of audio and emotion control, plus prompt-based voice design.
- **Sota Band**: new
- **Access Constraint**: Open-source

### Lux-TTS
- **Vendor**: Unknown
- **Category**: audio
- **Timestamp**: [21:32](https://www.youtube.com/watch?v=BYPlfLQm0CQ&t=1292)
- **Why It Matters**: Ultra-lightweight 1GB text-to-speech that runs 250x real-time on a GPU and real-time on a CPU, with a free online demo.
- **Sota Comparison**: Voice cloning quality is not as good as Qwen-3-TTS or Vibe Voice, but it's much lighter.
- **Sota Band**: behind
- **Access Constraint**: Open-source, ~1.18GB

### Vibe Voice ASR
- **Vendor**: Microsoft
- **Category**: asr
- **Timestamp**: [23:22](https://www.youtube.com/watch?v=BYPlfLQm0CQ&t=1402)
- **Why It Matters**: State-of-the-art speech-to-text supporting 100+ languages, with fast transcription and speaker tracking, even for long audio.
- **Sota Comparison**: Lowest error rate compared to other open-source models like Whisper.
- **Sota Band**: beats
- **Access Constraint**: Open-source, supports fine-tuning LoRAs

### FrankenMotion
- **Vendor**: Unknown
- **Category**: video
- **Timestamp**: [26:28](https://www.youtube.com/watch?v=BYPlfLQm0CQ&t=1588)
- **Why It Matters**: Generates realistic human motions from text prompts, breaking down complex sequences into individual actions and body part control.
- **Sota Comparison**: More realistic than UniMotion and Dark Controller STM-C.
- **Sota Band**: beats
- **Access Constraint**: Open-source, code and models to be released

### FlowAct R1
- **Vendor**: Unknown
- **Category**: video
- **Timestamp**: [28:52](https://www.youtube.com/watch?v=BYPlfLQm0CQ&t=1732)
- **Why It Matters**: Generates infinite-length, real-time videos of people talking at 25fps 480p with natural head and hand movements, ideal for AI livestreamers.
- **Sota Comparison**: Wins majority of comparisons against Kling Avatar, Live Avatar, and OmniHuman 1.5.
- **Sota Band**: beats
- **Access Constraint**: Technical report only

### Linum V2
- **Vendor**: Unknown
- **Category**: video
- **Timestamp**: [33:29](https://www.youtube.com/watch?v=BYPlfLQm0CQ&t=2009)
- **Why It Matters**: Open-source text-to-video model trained from scratch by two brothers, generating 2-5 second clips at up to 720p.
- **Sota Comparison**: Quality not as good as leading open-source generators like 1.2.2 or LTX2.
- **Sota Band**: behind
- **Access Constraint**: Open-source, 2B parameters, ~18GB

### Motion 3 to 4
- **Vendor**: Unknown
- **Category**: video
- **Timestamp**: [35:02](https://www.youtube.com/watch?v=BYPlfLQm0CQ&t=2102)
- **Why It Matters**: Turns a character from a video into a 4D scene (3D + time), with motion transfer to other objects.
- **Sota Band**: new
- **Access Constraint**: Open-source, code and training code released

### Step 3 VL 10B
- **Vendor**: Step Fun
- **Category**: multimodal
- **Timestamp**: [35:57](https://www.youtube.com/watch?v=BYPlfLQm0CQ&t=2157)
- **Why It Matters**: A 10B parameter vision-language model that performs on par with much larger models on reasoning, graph analysis, and visual QA.
- **Sota Comparison**: Matches or beats larger models like Gemini 2.5 on average.
- **Sota Band**: parity
- **Access Constraint**: Open-source, ~20GB, fits on a 4090

### Motive
- **Vendor**: Nvidia
- **Category**: video
- **Timestamp**: [38:41](https://www.youtube.com/watch?v=BYPlfLQm0CQ&t=2321)
- **Why It Matters**: Improves AI video quality by selecting the most relevant training clips for specific motions, boosting generation quality by 8%.
- **Sota Comparison**: 74% win rate versus base model.
- **Sota Band**: beats
- **Access Constraint**: Technical paper, code coming soon



## Wider context

This week's releases show a clear trend: real-time and lightweight models are becoming the norm, from voice (Lux-TTS, PersonaPlex) to video (Waypoint 1, FlowAct R1). Open-source options are closing the gap with proprietary tools, as seen in OCR and ASR. The focus is shifting from raw quality to efficiency and interactivity, enabling new use cases like AI livestreamers and real-time world exploration.

## Read next

[[real-time-ai]] · [[open-source-ai]] · [[voice-cloning]] · [[video-generation]] · [[3d-reconstruction]] · [[ocr]]
