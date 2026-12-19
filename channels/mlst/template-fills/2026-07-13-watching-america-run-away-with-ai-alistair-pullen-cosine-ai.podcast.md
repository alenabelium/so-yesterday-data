---
video_id: JTHmrELSfvk
template_id: podcast
template_version: 1
source_summary: ../summaries/2026-07-13-watching-america-run-away-with-ai-alistair-pullen-cosine-ai.md
source_transcript: ../transcripts/2026-07-13-watching-america-run-away-with-ai-alistair-pullen-cosine-ai.md
source_summary_hash: sha256:f0130497c3a8d6a132738a3a4819cadafabc6aab9633c0b54f1e834f44428ed3
source_transcript_hash: sha256:e5023e08deae997e132699c2fbec5d86ed29f50fd29d1ac1f035ccf378342cbe
fill_id: df31648f-0b91-458e-bca7-6b5f68a4fa79
published_at: '2026-12-19T15:32:22.000615'
key_points_suppressed: false
provenance: agent:template-fill-v1
---

## Guest

- **Name**: Alistair Pullen
- **Title**: Co-founder, Cosine AI
- **Org**: Cosine AI
- **Bio Oneliner**: Co-founder of Cosine AI, building the UK's first sovereign LLM with limited compute.
- **Platform**: duo

## Cold open

### We have been mandated to create the first of its kind sovereign LLM in the UK. How can you do with millions what they do with billions?
- **Attribution**: Alistair Pullen
- **Timestamp**: [00:00](https://www.youtube.com/watch?v=JTHmrELSfvk&t=0)

### Agent harnesses become less important over time. The model can probably do almost any task these days with just bash.
- **Attribution**: Alistair Pullen
- **Timestamp**: [00:00](https://www.youtube.com/watch?v=JTHmrELSfvk&t=0)

### For the first time, I feel like a second-class citizen because they're moving faster than me, and I really hate that thing that makes my blood boil more than anyone else.
- **Attribution**: Alistair Pullen
- **Timestamp**: [00:00](https://www.youtube.com/watch?v=JTHmrELSfvk&t=0)

## Key arguments

### Sovereign AI with a licensing model
- **Timestamp**: [04:02](https://www.youtube.com/watch?v=JTHmrELSfvk&t=242)
- **Summary**: Cosine licenses its models rather than serving inference, so it avoids the massive inference compute costs that burden US labs. This lets them compete with billions in funding using millions, focusing spend on training and data.
- **Anchor Quotes**: [0]

### Architecture and active parameters matter
- **Timestamp**: [08:20](https://www.youtube.com/watch?v=JTHmrELSfvk&t=500)
- **Summary**: Pullen argues that total parameter count and active parameters are key. He cites estimates that Sonnet has 1.1-1.5T total with over 100B active, and Opus 1.5-1.8T with 150-180B active. Open-source models often limit size for deployment, capping performance.

### Post-training data and RL with credit attribution
- **Timestamp**: [13:33](https://www.youtube.com/watch?v=JTHmrELSfvk&t=813)
- **Summary**: Post-training data and large-scale RL are key differentiators. Pullen emphasizes credit attribution within trajectories—identifying high-entropy decision points and rewarding them appropriately—to make RL more efficient and avoid rewarding junk code.

### Agent harnesses diminish, but swarm scales
- **Timestamp**: [38:10](https://www.youtube.com/watch?v=JTHmrELSfvk&t=2290)
- **Summary**: Pullen argues that as models improve, harnesses become less important—models can do most tasks with bash. However, swarm orchestration with many sub-agents can tackle complex problems, as demonstrated by building a mechanical watch compiler with 253 sub-agents.
- **Anchor Quotes**: [1]

### Synthetic data for real-world tasks
- **Timestamp**: [48:44](https://www.youtube.com/watch?v=JTHmrELSfvk&t=2924)
- **Summary**: Cosine generates synthetic data for RL, focusing on real tasks rather than invented problems. They synthesize evaluators to verify completion, enabling training across languages and domains, even where test suites don't exist.

## Quotes to remember

### How can you do with millions what they do with billions?
- **Speaker**: Alistair Pullen
- **Timestamp**: [04:02](https://www.youtube.com/watch?v=JTHmrELSfvk&t=242)

### Agent harnesses become less important over time. The model can probably do almost any task these days with just bash.
- **Speaker**: Alistair Pullen
- **Timestamp**: [38:10](https://www.youtube.com/watch?v=JTHmrELSfvk&t=2290)

### After Claude deletes your production database, it says, 'Oh, you're right to point that out.'
- **Speaker**: Alistair Pullen
- **Timestamp**: [36:25](https://www.youtube.com/watch?v=JTHmrELSfvk&t=2185)

### For the first time, I feel like a second-class citizen because they're moving faster than me, and I really hate that thing that makes my blood boil more than anyone else.
- **Speaker**: Alistair Pullen
- **Timestamp**: [55:19](https://www.youtube.com/watch?v=JTHmrELSfvk&t=3319)

## Predictions

### The UK's sovereign AI initiative will succeed in creating a competitive LLM by the end of the year.
- **Hedge**: We have no choice but to make this a reality.
- **Timestamp**: [55:19](https://www.youtube.com/watch?v=JTHmrELSfvk&t=3319)

## Lightning round

- **Motto**: We have no choice but to make this a reality.
- **Advice**: Focus on post-training data and RL with credit attribution to get more from limited compute.

## Concepts surfaced

[[sovereign-ai]] · [[mixture-of-experts]] · [[reinforcement-learning]] · [[credit-attribution]] · [[agent-engineering]] · [[synthetic-data]] · [[code-review]] · [[swarm-orchestration]]
