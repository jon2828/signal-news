---
title: A preprint claims a subexponential discrete log algorithm, and that is all we know
date: 2026-11-27
topic: bitcoin
story: discrete-log-algorithm
score: 7
candidate_id: 31b137af76abed6d
sources: ["https://eprint.iacr.org/2026/3020.pdf"]
triage_reason: "Potential cryptographic breakthrough that could impact Bitcoin security if verified, warranting high attention."
---

A paper titled "A Deterministic Subexponential-Time Algorithm for the Discrete Logarithm Problem" landed on the IACR ePrint server this week and got posted to Hacker News. If the claim in that title holds up, it is the kind of result that eventually reaches Bitcoin's door. If it doesn't, it joins the pile of preprints that didn't. Right now I can't tell you which, because I can't read the paper.

## What we actually have

Here is the honest state of play. The ePrint link currently returns a bot-verification page instead of a PDF. No abstract. No author list. No proofs. The entire public signal is a title and a timestamp of November 27, 2026.

That makes this a thin story, and I'd rather say that than pad it. But the title alone is specific enough to be worth a short post, because the words in it carry real weight.

## Why the title matters anyway

The discrete logarithm problem is the hard problem underneath Bitcoin's signatures. Coins move because someone produces a signature, and that signature stays unforgeable only as long as deriving a private key from a public key remains computationally out of reach. Bitcoin's whole custody model assumes it stays that way.

Two words in the title do the work. "Subexponential" means faster than brute-force exponential time. "Deterministic" means no randomness, the same answer on every run, which matters for whether the claimed bound is a real worst-case result. What the title does not say is which group the algorithm works in, and that omission is the whole ballgame. Subexponential discrete log algorithms already exist for some settings, like the multiplicative groups of finite fields. For the elliptic curve groups Bitcoin actually uses, the best known attacks are still exponential. A subexponential algorithm for elliptic curves would be a very big deal. A deterministic improvement in a setting where subexponential methods are old news would be a nice theory result and a non-event for your keys.

I don't know which one this is. Neither does anyone else reading a bot-check page.

## The skeptic's position

ePrint is a preprint server. Posting there is not peer review, it is an upload button. Big claims in this space need months of independent scrutiny before they mean anything, and most of them don't survive it. I am not going to pretend a paper I still can't open changes anyone's threat model today.

What would change my mind is boring and sequential. First the PDF has to load. Then the paper needs to state plainly which group the result applies to. Then specialists in computational number theory get to pick it apart without finding the hole. Until at least the first of those happens, there is nothing to do and not much more to say.

I'll come back to it when the bot wall lets me through. If the paper is real and about elliptic curves, this post will look understated. If it sinks into the preprint pile, it will look about right.

## Sources

- [A Deterministic Subexponential-Time Algorithm for the Discrete Logarithm Problem (IACR ePrint 2026/3020)](https://eprint.iacr.org/2026/3020.pdf)
