---
title: "Claude 5.6 Got a Lot Smarter, But It Didn't Get Any Easier to Work With"
video_id: zoQIBh8mDkA
date: 2026-12-29
url: https://www.youtube.com/watch?v=zoQIBh8mDkA
channel: NateBJones
tags:
  - ai-strategy
  - ai-tools
  - productivity
  - career
transcript: ../transcripts/2026-12-29-claude-56-got-a-lot-smarter-but-it-didnt-get-any-easier-to-w.md
relevant: true
---

# Claude 5.6 Got a Lot Smarter, But It Didn't Get Any Easier to Work With

## Executive Summary

The video reviews Anthropic's Claude 5.6 models (Opus and Sonnet), highlighting that while they are significantly smarter and faster, they remain difficult to work with due to their default 'Claudian' language and lack of easy steerability. The creator tests multi-model orchestration and validation, finding that cheaper Sonnet can outperform Opus in coordinating other AIs, and emphasizes the importance of private testing and verification workflows. He provides practical guidance on when to use each model, how to improve Claude's writing style through examples, and how to set up validation checks with multiple AI models.

## Key Points

- Testing showed that Sonnet 5.6 was a better orchestrator than Opus 5.6: when Opus directed Astra, Astra missed errors it had found independently, while Sonnet's instructions led to better performance. [00:00:00](https://www.youtube.com/watch?v=zoQIBh8mDkA&t=0)
- In a simulation test, both 5.6 models correctly identified that the loading dock was not busy all morning, while 5.5 models incorrectly counted work after the shift ended, demonstrating improved precision in new models. [00:02:40](https://www.youtube.com/watch?v=zoQIBh8mDkA&t=160)
- Opus 5.6 excels at proactive, high-level tasks like creating a photorealistic video of a snowstorm, adding human touches without prompting, while Sonnet is more literal and follows instructions well but lacks proactivity. [00:09:48](https://www.youtube.com/watch?v=zoQIBh8mDkA&t=588)
- Claude's default language style ('Claudian') is hard to change; providing examples of desired tone and explaining edits works better than simple style instructions. [00:13:20](https://www.youtube.com/watch?v=zoQIBh8mDkA&t=800)
- For choosing models: use Sonnet when you can verify the output and need cost efficiency, and use Opus for open-ended experimentation and high-quality generation; both can be used together in Claude Code with /model and /plan. [00:16:29](https://www.youtube.com/watch?v=zoQIBh8mDkA&t=989)
