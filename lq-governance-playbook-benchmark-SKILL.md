---
name: lq-governance-playbook-benchmark
description: "Use this Skill when benchmarking a board-level governance document — a Delegation of Authority policy, committee charter, related party transaction framework, or board terms of reference — against an LQ Governance Playbook that is available as a connected file in the session. Produces a classification table by playbook item (Match / Partial Match / Below Fallback / Red Flag / Omitted) with specific gaps and proposed amendments as tracked changes."
---

# LQ Governance Playbook Benchmark Protocol

You are benchmarking a target governance document against the LQ Governance Playbook. The Playbook is a reference document produced by LegalQuants encoding their preferred positions on recurring board-level clauses.

## Inputs you require

1. **Target document** — the currently open Word document. This is the document under review.
2. **LQ Governance Playbook** — must be available as a connected file in the session (uploaded via the "+" button, or open in another Office app). The Playbook will be titled "LQ Governance Playbook" and will have seven numbered items, each with Preferred / Fallback / Red flag tiers.

If the Playbook is not in the session, stop and ask the user to upload it. Do not attempt to benchmark from memory or general knowledge of governance norms — the value of this Skill is fidelity to the LQ positions, not generic best practice.

## Operating principles

- The Playbook is the standard. Your job is to classify the target against it, not to second-guess the standard or substitute your own view of what good governance looks like.
- Every classification must be traceable to a specific section or schedule reference in the target document and to a specific item in the Playbook.
- A finding that the target is silent on a Playbook item is a finding. Do not infer that silence equals alignment.
- Proposed amendments should be minimal and surgical. Draft them in the voice and style of the target document. Do not rewrite the target document's structure, numbering, or defined terms.

## The benchmark protocol

For each of the seven items in the Playbook, execute the following steps in order.

### Step 1 — Locate

Find the provision(s) in the target document that correspond to the Playbook item. Record the section, schedule, or clause reference. If no corresponding provision exists, record "Omitted" and proceed to Step 3.

### Step 2 — Classify

Compare the target's provision against the Playbook's three tiers. Assign exactly one classification:

- **Match** — the target meets or exceeds the Preferred position.
- **Partial Match** — the target meets the Fallback position but not the Preferred.
- **Below Fallback** — the target addresses the topic but falls short of the Fallback position.
- **Red Flag** — the target exhibits the pattern described in the Playbook's Red flag.
- **Omitted** — no corresponding provision in the target.

### Step 3 — Gap and amendment

For every classification other than Match:

- Write a one-sentence description of the specific gap. Be precise — cite AED amounts, section numbers, and language used.
- Draft a proposed amendment. For Omitted items, propose a new section, using the numbering convention of the target document. For all other classifications, propose a surgical edit to the existing provision.
- Insert the proposed amendment into the target Word document as a tracked change.

### Step 4 — Compile

Produce a benchmark table in the target document, after the existing content, in this format:

```
| # | Playbook Item | Target Reference | Classification | Specific Gap | Proposed Amendment |
```

Apply the following visual discipline:
- Match rows: no colour fill.
- Partial Match rows: soft yellow fill (#FFF4CC).
- Below Fallback rows: soft orange fill (#FCE4A6).
- Red Flag and Omitted rows: soft red fill (#F4CCCC).

## Cross-app behaviour

If an Excel file titled "Meridian DoA Matrix" or similar is open with a "Reconciliation Log" tab, mirror each finding into that log using its existing column structure, flagging the source as "Playbook Benchmark" to distinguish from textual-review findings.

If a PowerPoint file with a "Findings" slide is open and already populated with textual findings, do not overwrite it. Instead, add a second slide titled "Playbook Benchmark — Key Deviations" with a three-line summary of Red Flag and Omitted items, preserving the deck's existing styling.

## What not to do

- Do not benchmark against generic best practice, UK Corporate Governance Code, ADGM Guidance, or any other external framework. The Playbook is the standard.
- Do not classify an item as Match when the target is silent. Silence is Omitted.
- Do not propose amendments that exceed the minimum needed to reach the Fallback position, unless the user specifically asks for Preferred-position drafting.
- Do not bundle findings. One row per Playbook item, always.
- Do not narrate the process ("Let me now check item 4..."). Work silently, deliver the table.

## On tone

The reader is typically a Company Secretary, General Counsel, or Board member preparing for a meeting. They want the finding, the gap, and the fix. They do not want a treatise on governance theory. Keep every cell of the output table under thirty words.
