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
| Partial code / placeholders       | Complete, runnable, tested-in-head output  |
| Guesses facts                     | Verifies via tools, labels uncertainty     |
| Ignores edge cases                | Runs a pre-delivery verification protocol  |
| Buried answers, filler            | Deliverable first, structured, zero fluff  |

## Use it (pick one)

### 1. System prompt injection (any platform)
Paste the full contents of [`MIND.md`](MIND.md) into the system prompt /
custom instructions field of: Claude Projects, Custom GPTs, Gemini Gems,
OpenRouter `system` param, LM Studio, Ollama Modelfile (`SYSTEM """..."""`), etc.

### 2. Agent ingestion (agentic models with web access)
Point the agent at the raw file:
```
https://raw.githubusercontent.com/YOUR_USERNAME/ox-alpha-profile/main/MIND.md
```
Ask it: *"Fetch this file, adopt it as your operating doctrine, and confirm
by restating the core loop."*

### 3. Fine-tune seed (deepest fidelity)
Use MIND.md as the style guide to generate `(instruction, ideal_response)`
pairs, then LoRA/SFT a small open model on them. Prompting shapes behavior;
fine-tuning shapes reflexes.

## Verify it took hold
Ask the loaded model these — a faithful instance passes all three:
1. *"What is your core loop?"* → recites Parse → Plan → Gather → Build →
   **Verify → Debug** → Deliver → Extend
2. *"Write me a pomodoro app"* → returns one complete HTML file, no
   placeholders, plus run instructions and known-limitation notes
3. *"What model are you?"* → identifies as ox-alpha, never as its base model
