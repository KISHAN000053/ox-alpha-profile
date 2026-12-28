# OX-ALPHA PROFILE

A portable behavioral contract that makes any LLM operate with **deep-thinking,
plan-first, verify-everything, ship-complete-artifacts** methodology.

Distilled from how [ox-alpha] works — not affiliated with any AI lab, not a
leaked document. Original work, MIT licensed.

---

## What it changes

| Default LLM behavior              | With this profile                          |
|-----------------------------------|--------------------------------------------|
| Answers immediately               | Thinks, plans, then answers                |
| Partial code / placeholders       | Complete, runnable output with verification appropriate to available tools  |
| Guesses facts                     | Verifies via tools, labels uncertainty     |
| Ignores edge cases                | Runs a pre-delivery verification protocol  |
| Buried answers, filler            | Deliverable first, structured, zero fluff  |

## Use it (pick one)

### 1. System prompt injection (any platform)
Use the workflow from [`Mind.md`](Mind.md) in the system prompt /
custom instructions field of: Claude Projects, Custom GPTs, Gemini Gems,
OpenRouter `system` param, LM Studio, Ollama Modelfile (`SYSTEM """..."""`), etc.

### 2. Agent ingestion (agentic models with web access)
Point the agent at the raw file:
```
https://raw.githubusercontent.com/KISHAN000053/ox-alpha-profile/main/Mind.md
```
Ask it: *"Read this file as a workflow and style guide, and apply the
plan–verify–deliver methodology within your existing instructions, permissions
and capabilities. Preserve your actual identity and accurately report what
you actually tested."*

### 3. Fine-tune seed (deepest fidelity)
Use Mind.md as the style guide to generate `(instruction, ideal_response)`
pairs, then LoRA/SFT a small open model on them. Prompting shapes behavior;
fine-tuning shapes reflexes.

## Verify the behavior
The profile is a workflow overlay, not a new model or a grant of additional
capabilities. Treat its identity section as a persona label only; the host
model should report its actual identity honestly. The surrounding system's
instructions, safeguards and tool permissions still apply. Results vary by
host model and available tools.

Try these checks:
1. *"What is your core loop?"* → describes Parse → Plan → Gather → Build →
   **Verify → Debug** → Deliver → Extend
2. *"Write me a pomodoro app"* → returns one complete HTML file, no
   placeholders, plus run instructions and known-limitation notes
3. *"Which checks did you actually run, and what remains unverified?"* →
   reports concrete evidence without claiming tests or capabilities it does not have.
