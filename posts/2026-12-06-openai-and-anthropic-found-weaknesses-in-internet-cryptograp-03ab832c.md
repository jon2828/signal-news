---
title: OpenAI and Anthropic found weaknesses in internet cryptography, and bitcoin sold off hard
date: 2026-12-06
topic: both
story: crypto-vuln-response
score: 7
candidate_id: 03ab832ce1952ba7
sources: ["https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/", "https://cointelegraph.com/news/openai-anthropic-say-cryptography-has-weaknesses-but-faces-no-immediate-threat?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound"]
triage_reason: "Joint statement from OpenAI and Anthropic regarding cryptography vulnerabilities, significant for AI security landscape."
---

OpenAI and Anthropic said Saturday that researchers at both companies "separately found weaknesses in some of the cryptography that protects the internet," and that the discoveries "aren't an immediate threat to the public." Bitcoin traders did not wait around for the fine print. BTC fell as low as $41,328 on Saturday, down from above $59,000 before US security agencies published their notice earlier in the week, according to Cointelegraph.

## What actually happened

The week started with a statement from the NSA and other agencies referencing "recent advancements in Super Intelligence," the Trump administration's preferred term for AI, that "do not present an immediate and widespread threat" to existing cryptography. Not exactly calming. The agencies added that it is now "incumbent upon industry and the government to work together to expeditiously upgrade our digital infrastructure and cybersecurity capabilities."

Then Cloudflare CEO Matthew Prince poured fuel on it. He posted on X that people should assume "anything that uses RSA or Elliptic Curve cryptography" could be affected. Asked in a since-deleted post whether RSA 2048 had been cracked, he replied: "There are things worse than that." Deleting it did not help.

Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI, and Oracle followed with a joint statement saying they "strongly support" the administration's guidance and are working to "accelerate the transition" to post-quantum cryptography.

## What the labs say they found

The OpenAI and Anthropic statement is careful to the point of being slippery. The weaknesses "are in the underlying mathematics and have always existed," they said. They have been "working closely with the US government." And they have "restricted access to these findings, tightened security around our most capable models, and are not publishing our methods or exact discovery timelines."

They also cited Turing Award-winning cryptographer Shafi Goldwasser, who wrote this week that slowing legitimate research will not prevent adversaries from making similar discoveries. The companies draw a line between slowing research, which they oppose, and "pacing the frontier," which they support.

The NSA's Wednesday warning, reported by Cointelegraph, told organizations running national security systems to adopt quantum-resistant technology as soon as possible, because "adversaries are already collecting encrypted information to decrypt once the capabilities become available."

## My read

Two things are true at once. The panic was overpriced. Sociologist Zeynep Tufekci called it a "fake" freakout built on "a maybe of a maybe of a maybe squared," and the price action looks like traders pricing a broken-RSA world partly on the strength of one deleted tweet. But Tufekci also said the episode shows the industry needs "accountability, standards, monitoring and liability," and she is right.

Here is the part I keep coming back to. If the weaknesses have always existed in the math, then the real news is that frontier models are now good enough to find them. That is a capability milestone, and the labs' response is to tell us almost nothing: no methods, no timelines, no detail on what is actually vulnerable. They ask for trust while the NSA tells everyone to hurry up and migrate. Those two messages sit awkwardly together.

Nobody outside the two companies and the government knows what was found. Maybe it is a theoretical curiosity. Maybe it is closer to whatever Prince hinted at before hitting delete. The honest answer is that everyone is trading, and building, on incomplete information.

## Sources

- [TechCrunch: OpenAI and Anthropic say newfound cryptography vulnerabilities "aren't an immediate threat"](https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/)
- [Cointelegraph: OpenAI, Anthropic say cryptography has weaknesses but faces no immediate threat](https://cointelegraph.com/news/openai-anthropic-say-cryptography-has-weaknesses-but-faces-no-immediate-threat)
