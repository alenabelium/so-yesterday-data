---
video_id: AXOGHQcxBY0
template_id: opinion-essay
template_version: 1
source_summary: ../summaries/2026-12-13-you-cant-vibe-code-your-business-rules-into-lean.md
source_transcript: ../transcripts/2026-12-13-you-cant-vibe-code-your-business-rules-into-lean.md
source_summary_hash: sha256:9e277ead693dd8cd9c55be978ce2c5d6016b91b66a57f7d426d7eeba93395c07
source_transcript_hash: sha256:4e0955532b5f3cf0b758ef95337e80862bd0ac04953143bb0a002e876fafcd02
fill_id: a1a89c34-cb9a-4dd9-a120-4da44bb13721
published_at: '2026-12-13T23:05:15.533562'
key_points_suppressed: false
provenance: agent:template-fill-v1
---

## Thesis

Formal verification tools like Lean can't solve the business-rules problem: without human consensus on what terms like 'order' mean, proofs verify the wrong intent.

## Argument

The excitement around Lean and similar tools is justified—they can verify code and even compress a 17-million-line Riemann hypothesis proof to 300,000 lines, checked independently in a day. But that success hides a critical assumption: the formal specification must match what the business actually intends. In math, the goal is unambiguous; in business, it isn't. Ask different departments to define 'order' and you'll get conflicting answers—customer, finance, and warehouse each have their own. Formalizing code doesn't resolve these conflicts; it just makes them precise enough to be wrong. AWS's Project C2 found 800+ bugs, but it also misreads intent. The real bottleneck is the specification problem: you can't prove a rule that was never clearly defined. Take 'never charge a customer twice'—a system that charges no one satisfies it but bankrupts you. Add 'collect payment when order is approved,' and you need to define 'approved order,' handle duplicate clicks, and decide what to show during a timeout. These decisions are shaped by promises, systems, and trust—and they're often undocumented, living in support workarounds. AI can read code and draft specs, but it can't reconstruct a business decision that was never made. Without that groundwork, you formalize the old system's quirks as rules, proving your software does the wrong thing correctly. The fix is human: gather domain experts across departments, surface disagreements, and document the actual business intent before formalizing. That's the hard, unglamorous work that makes Lean valuable.

## Counterpoints

- Lean's success with the Riemann hypothesis proof shows formal verification can handle complex, unambiguous problems—but business rules lack that clarity.
- Tools like AWS's Project C2 can find bugs and deduce intent from code and docs, yet they still misread intent, proving the specification gap remains.
- Some argue formal verification alone makes software safer, but it can't address the business-specific rules that vary by company and context.

## Concepts surfaced

[[formal-verification]] · [[business-rules]] · [[specification-problem]] · [[domain-experts]] · [[lean-proof-assistant]] · [[ai-agents]]
