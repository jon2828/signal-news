---
title: Anthropic bans using Claude to break widely used cryptography
date: 2026-12-08
topic: both
story: anthropic-crypto-ban
score: 7
candidate_id: 9e5d683e023b351b
sources: ["https://claude.com/changelog/cyber-safeguards-cryptanalysis"]
triage_reason: "Official policy update from a frontier lab restricting cryptanalysis, directly impacting the AI-security intersection."
---

Anthropic updated its Usage Policy on Tuesday to ban using Claude for developing new or improved methods to break widely used cryptography, and it shipped expanded cyber safeguards to match.

## What changed

The policy now prohibits using Claude "to develop novel or improved methods to break widely used cryptography," along with work on solving the mathematical problems that cryptography's security relies on. Anthropic says the change responds to the "accelerating mathematical capabilities of advanced models."

The safeguards are live on Claude Opus 5.5, Fable 5.2, and Mythos 5.2. They cover research into new attacks on today's standard algorithms, their post-quantum replacements, and the design of secure communication protocols. Requests caught by the filter will soon show up under a new "cryptanalysis" category, and the rules apply to all customers, including those in the Cyber Verification Program.

Anthropic expects the safeguards to affect less than 0.006% of sessions on Opus.

## What is still allowed

Ordinary defensive work is supposed to be untouched. Adding encryption to an app, developing non-cryptographic quantum algorithms, and finding bugs in cryptography code all remain fine. Customers should still be able to fix outdated cipher suites and weak random seeds, and to update code to current best practices.

The company is candid about the collateral damage. The safeguards "may block some non-violative work," including the design of new cryptography and math research that overlaps with it, like number theory and computational complexity theory. They may also flag permitted work by mistake. Anthropic says it will keep refining the filters, and asks users to report false positives with /feedback in Claude Code.

## My read

The 0.006% figure is the least interesting part of this announcement. The interesting part is the phrase "accelerating mathematical capabilities." Companies do not write usage policies against capabilities their models do not have. In the flat language of a changelog, Anthropic is saying it thinks Claude is getting close enough to useful cryptanalysis to need rules.

That is why this post exists on a Bitcoin site. If you hold any, you already know what "widely used cryptography" secures, and you do not need the lecture.

The false positive admission deserves a second look. The people most likely to trip a cryptanalysis filter are cryptographers, including the ones doing defensive and academic work. Number theory getting flagged as collateral damage is a strange sentence to read, but here we are. Credit to Anthropic for saying the quiet part out loud. Plenty of labs would not.

How close these models are to breaking something that actually matters, the changelog does not say. I am not going to pretend to know. But a frontier lab just spent a policy update on the possibility, and that by itself is information.

## Sources

- [Updates to our Usage Policy and cyber safeguards for cryptanalysis](https://claude.com/changelog/cyber-safeguards-cryptanalysis)
