---
title: OpenAI loosens guardrails for vetted security pros with GPT-6.2 Cyber
date: 2026-12-21
topic: ai
story: openai-cyber-model
score: 7
candidate_id: 3dba3987313eb997
sources: ["https://techcrunch.com/2026/12/21/openai-is-loosening-restrictions-on-its-models-for-cybersecurity-pros/"]
triage_reason: "OpenAI releasing a specialized cybersecurity model is a significant product and policy shift."
---

OpenAI released a new cybersecurity model on Monday and relaxed the guardrails that have kept security professionals from using its models for defensive work. The model, GPT-6.2 Cyber, is available to select teams in Daybreak Red, the company's program tier for vetted defenders, [per TechCrunch](https://techcrunch.com/2026/12/21/openai-is-loosening-restrictions-on-its-models-for-cybersecurity-pros/).

## What OpenAI is claiming

In OpenAI's own evaluation, GPT-6.2 Cyber beat GPT-6.3 Astra, Google's Gemini Titanium, and Anthropic's Claude Mythos 5.2 on ExploitBench Plus, a benchmark that tests whether a model can turn a known software flaw into a working attack against part of Chrome. The company says the model can operate with very little human direction. It also says an early precursor uncovered "multiple vulnerabilities in a major mobile operating system," and that GPT-6.2 Cyber and Astra each found Windows kernel vulnerabilities worth more than $1 million in estimated bounties on DeepBinary.

One caveat: every one of those claims comes from OpenAI. A lab grading its own homework deserves a discount, and I'd want independent replication before treating the numbers as settled.

## Why defenders wanted this

The change answers a complaint security teams have had for a while. Attackers can reach for open-weight models, which may be less capable but carry few or no restrictions. Defenders using frontier models kept hitting refusals. OpenAI says GPT-6.2 Cyber is built to help with the kind of red-teaming, simulated attacks that find weak spots, which Astra typically refuses to touch.

The company also plans to expand Daybreak Blue, its lower-tier partnership program, and launch a pilot called Daybreak for Cryptography for hand-picked researchers. That last piece follows pushback against new restrictions on cryptography research. Researchers argue that open work in that field draws more scrutiny and ends up safer, and the restrictions came after still-vague announcements of discoveries by frontier labs.

## The arsonist's fire extinguisher

The backdrop here is grim for the people paying the bills. Security teams are dealing with a flood of LLM-enabled exploit attempts, and the cost of defense keeps climbing. JPMorgan CEO Jamie Dimon reportedly compared paying AI companies for protection to "buying a fire extinguisher from the arsonists." Microsoft CEO Satya Nadella made the same point in politer language, writing on social media that businesses shouldn't have to pay more each time a frontier lab ships a stronger model "just to be as secure as it was the day before."

They're both right, and the structure is hard to unsee. The labs build models that make offense cheaper, then sell defenders access to stronger models so they can keep up. OpenAI won't say what GPT-6.2 Cyber costs. Its own benchmark data shows the model used twice as many tokens as Astra to complete ExploitBench Plus, which hints it won't be cheap. In September the company pledged $1 billion in subsidized Daybreak access for under-resourced defenders like critical infrastructure operators. It didn't say how much of that has actually been spent.

I keep coming back to the asymmetry. Loosening restrictions for vetted defenders is sensible, probably overdue. But "vetted" means OpenAI decides who gets the good tools, and plenty of the security research community stays on the outside while open-weight models keep improving for anyone who wants them. Whether tiered access makes the internet safer, or just turns defense into another subscription, nobody knows yet.

## Sources

- [TechCrunch: OpenAI is loosening restrictions on its models for cybersecurity pros](https://techcrunch.com/2026/12/21/openai-is-loosening-restrictions-on-its-models-for-cybersecurity-pros/)
