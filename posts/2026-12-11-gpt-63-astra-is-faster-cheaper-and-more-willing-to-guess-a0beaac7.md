---
title: GPT-6.3 Astra is faster, cheaper, and more willing to guess
date: 2026-12-11
topic: ai
story: gpt-6-astra-release
score: 9
candidate_id: a0beaac744c1327e
sources: ["https://openai.com/index/introducing-gpt-6-3-astra", "https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence", "https://openai.com/index/introducing-gpt-6-3-astra/"]
triage_reason: "Frontier lab flagship model release, corroborated by four sources including independent benchmarks."
---

OpenAI released GPT-6.3 Astra on December 11, calling it "our new flagship model for your hardest work," and the pitch is the usual one: smarter, faster, cheaper. This time the cost claim mostly survives contact with independent testing. Some of the rest of it deserves a closer read.

## What OpenAI says

According to the [announcement](https://openai.com/index/introducing-gpt-6-3-astra), Astra beats Gemini 4 Neon and Claude Fable 5.2 on Terminal-Bench 4.1 at one-tenth of Fable's cost per task. It scores 89.6% on the Vals AI Code Migration benchmark, and reviewers preferred its frontend designs over GPT-6.2 Astra's in nearly four of five comparisons across 855 website prompts. ChatGPT Plus, Pro, and Business users get 3x the usage they had with 6.2, and API serving speeds rise 25%.

The flashier claim is perception. Astra processes sound directly as tokens instead of transcribing it first, and it compresses video by encoding frames together, then decides on its own when to rewatch a few seconds at a higher frame rate. In OpenAI's demo, it took an AI-generated tennis rally from a single camera angle and reconstructed the ball's path in 3D, net clearance and bounce locations included. Cute demo. Also a demo, chosen by the company selling the model.

## What the independent numbers say

[Artificial Analysis](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence) puts Astra at number two in its Intelligence Index with a score of 64, one point behind Claude Fable 5.2 and two ahead of Gemini 4 Neon. Note the gap with OpenAI's framing. The "beats Fable" claim rests on one benchmark, Terminal-Bench 4.1. On the broader index, Fable still leads.

The cost advantage is real, though smaller than advertised. OpenAI's one-tenth figure is specific to Terminal-Bench 4.1. On the Artificial Analysis index, Astra runs $6.13 per task at max effort against $26.54 for Fable, roughly 4x cheaper, and it uses about 6x fewer output tokens to get there. It leads Terminal-Bench-Science at 83%, and its Briefcase Elo of 1755 is the highest of any non-Anthropic model. In coding, Codex with Astra climbs to fifth on the Coding Agent Index, still behind Antigravity CLI with Gemini 4 Neon and Claude Code with Fable.

The part OpenAI's announcement skips is the hallucination number. On AA-Omniscience, a benchmark that rewards abstaining when you don't know, Astra's hallucination rate rose 5 points to 64%, worse than both GPT-6.2 Astra and Fable at 59%. The Artificial Analysis read: the model knows slightly less than its predecessor and abstains less often, so more of its answers are confident guesses that turn out wrong. In the same week, its personality scores jumped, Warmth from the 63rd to the 81st percentile, Imagination from the 59th to the 83rd.

I keep coming back to that pairing. A model that feels warmer and more imaginative while guessing more confidently is not a neutral upgrade. It is easier to trust and slightly less trustworthy. For casual chat, fine. For the legal and financial modeling work OpenAI is pitching it for, that trade deserved more than the zero sentences it got.

## The genuinely new thing

Persistent reasoning replaces effort levels with a deadline, letting the model work a task for up to 24 hours at about 3x the cost of max effort. The early results are mixed in a way I find honest. It helps coding, up 3 points to 48 on FrontierCode-AA, and it hurts science, dropping Terminal-Bench-Science from 83% to 79%. A mode that sometimes makes the model worse is at least a real experiment and not a marketing knob.

Whether anyone needs a model that thinks for a full day, and what it costs when it spends 23 of those hours confidently wrong, nobody knows yet.

## Sources

- [OpenAI: Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra)
- [Artificial Analysis: GPT-6.3 Astra is 1 point behind Claude Fable 5.2 at ~4x lower Cost per Task](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence)
