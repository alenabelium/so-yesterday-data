---
video_id: revreN8LZ_M
template_id: opinion-essay
template_version: 1
source_summary: ../summaries/2026-08-10-ai-is-learning-at-the-wrong-level-of-abstraction-matthieu-wy.md
source_transcript: ../transcripts/2026-08-10-ai-is-learning-at-the-wrong-level-of-abstraction-matthieu-wy.md
source_summary_hash: sha256:01287f5ad3bc1541149eb269497a3710c946163691e1eb8a4d9a13ffa609dbe0
source_transcript_hash: sha256:ed49f83a2d2ef1d6ee85b16c12608f32439377ab56596c96e6de7c32565c3133
fill_id: d6c10324-5413-4a74-802d-0b96b1bcc454
published_at: '2026-12-19T15:22:19.477945'
key_points_suppressed: false
provenance: agent:template-fill-v1
---

## Thesis

Current AI models learn at the wrong level of abstraction by predicting low-level tokens or pixels, but introspective algorithms that predict in latent space are far more sample-efficient and can overcome the curse of dimensionality.

## Argument

The mechanism is the curse of dimensionality. In high-dimensional spaces, data points are exponentially far apart, making generalization impossible without structure. The only way to escape is if the world has a hierarchical hidden structure, which deep architectures can detect. As Wyart explains, deep networks have an implicit bias toward building coarse-grained variables, like a physicist's pressure or velocity fields, that summarize the data. This is why shallow networks fail and deep ones succeed: they learn the hidden hierarchy from statistics, grouping configurations that predict similar contexts. But predicting at the token level is noisy for high-level abstractions, requiring exponentially more data with tree depth. Introspective algorithms, which predict in latent space, correlate concepts more directly, making the signal stronger and reducing sample complexity. This is the key to overcoming the curse of dimensionality and achieving creativity with far less data.

## Counterpoints

- Chomsky's poverty of the stimulus argument: creativity cannot be learned from examples, but deep architectures show an implicit bias for hierarchical variables, making it a counterexample.
- The objection that LLMs are just memorizing: Wyart argues they must understand the hidden hierarchy to predict next tokens, but the signal for high-level abstractions is noisy, making them harder to learn.
- The concern that introspective algorithms may not be generative: Wyart admits it's an open question whether you can decode latent representations back to token-level predictions.
- The practical barrier to new architectures: the ecosystem around transformers (hardware, optimizers, compilers) makes it hard to switch, even if latent-space methods are more efficient.

## Concepts surfaced

[[curse-of-dimensionality]] · [[hierarchical-abstractions]] · [[latent-space-prediction]] · [[scaling-laws]] · [[poverty-of-the-stimulus]]
