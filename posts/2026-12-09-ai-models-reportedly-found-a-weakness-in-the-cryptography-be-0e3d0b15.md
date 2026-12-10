---
title: AI models reportedly found a weakness in the cryptography behind Bitcoin
date: 2026-12-09
topic: both
story: ecc-crypto-flaw
score: 9
candidate_id: 0e3d0b15df40fa59
sources: ["https://www.theblock.co/news/web3/2026-12-08-anthropic-openai-weakness-elliptic-curve-cryptography-nyt-451185"]
triage_reason: "Discovery of a serious cryptographic weakness by frontier AI labs is a critical security and market-moving event."
---

Models built by Anthropic and OpenAI have found a weakness in elliptic-curve cryptography, the encryption standard used by Bitcoin, Ethereum, and numerous other internet systems, according to a New York Times report covered by The Block.

The timeline, per The Block's writeup: Anthropic identified the weakness in October. OpenAI replicated it in November. The NYT, citing people familiar with the matter, describes the finding as a "serious mathematical attack" on elliptic-curve cryptography, a standard built on the difficulty of certain problems involving curves over finite fields.

## What we actually know

Very little, and I want to be precise about that.

The NYT said the severity of the flaw "could not be determined." Some of the paper's sources called it a practical threat, one that would not require a quantum computer to launch an attack. That last detail is the one that matters. Quantum machines have been the standing worry for this kind of cryptography. The same Block page carrying this story also ran headlines about Sen. Lummis pushing crypto ETF protections amid warnings over future quantum threats, and CryptoQuant tying bitcoin's price outlook to progress on quantum resistance. A flaw that needs no quantum computer at all is a different category of problem.

But "some sources said" is doing heavy lifting in that paragraph. No named cryptographer has confirmed anything in what has been published so far. No paper, no proof of concept, no named curve, no word on whether anyone maintaining these systems has been told. The Block's article is a summary of someone else's reporting, and that reporting rests on people who would not go on the record.

## What we don't know

Whether the attack is practical or theoretical. Whether it hits the specific curves Bitcoin and Ethereum rely on, or elliptic-curve cryptography in some weaker, general sense. Whether it has ever been used. Whether it is even new.

That is a long list. Until it gets shorter, I am not moving any coins.

## My read

Two things can be true at once. AI models finding real weaknesses in widely deployed cryptography would be a genuine milestone, and it would matter far beyond crypto. At the same time, both labs benefit when the story is that their model broke the math behind Bitcoin, and a scary, vague version of that story travels further than a precise one. I am not saying that is what happened here. I am saying the information available is consistent with a historic breakthrough and with a misunderstood result that got passed through anonymous sources into a frightening headline.

If the practical-threat version is right, this is the biggest story Bitcoin has ever had. If the severity really is undetermined, then the honest version is that something happened and the details are unclear. That is where I land until a named cryptographer or a published paper says otherwise.

What would change my mind: a paper from either lab, specifics from the NYT, or one of those unnamed sources attaching a name to the claim. Until then, this stays filed under serious if true.

## Sources

- [The Block: Anthropic, OpenAI discover 'serious' weakness in elliptic-curve cryptography: NYT](https://www.theblock.co/news/web3/2026-12-08-anthropic-openai-weakness-elliptic-curve-cryptography-nyt-451185)
