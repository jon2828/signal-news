---
title: Anthropic's lattice papers are real math, not a real threat
date: 2026-12-03
topic: ai
story: post-quantum-crypto
score: 7
candidate_id: 7bf28fedb3c0e380
sources: ["https://blog.cloudflare.com/pq-is-still-safe/", "https://openai.com/index/joint-statement-post-quantum-cryptography", "https://openai.com/index/joint-statement-post-quantum-cryptography/"]
triage_reason: "Joint statement from major tech and AI companies on post-quantum security is highly relevant to Bitcoin and AI infrastructure."
---

Anthropic published four math papers on November 30 describing new attacks on the lattice problems behind widely used post-quantum cryptography, and the honest summary is that the math is real and the threat is not.

## What Anthropic actually found

The papers target Module-LWE and Module-SIS, the computational problems underpinning ML-KEM and ML-DSA, the encryption and signature schemes at the center of the post-quantum migration. An efficient solver for these would break the schemes. Anthropic's solvers are not efficient. [Cloudflare's writeup](https://blog.cloudflare.com/pq-is-still-safe/) gives two reasons.

First, hardware. The attacks need a quantum computer with billions of logical qubits. Today's machines have thousands. Cloudflare notes a 10x to 100x scaling is needed just to break classical cryptography, which means RSA and elliptic curves fall long before lattices do.

Second, runtime. The speed-up only shows up at absurd scale, what theorists call a galactic algorithm. Attacking ML-DSA with the new method would be orders of magnitude slower than the best known classical attacks. The paper's own estimate puts complexity around 2^x where x exceeds a thousand, against a target security level of 2^128 for the smallest ML-DSA instance. Numbers that big stop being numbers and start being astronomy.

## The part I find more interesting

The attack is a dud. The method is not. These papers are AI-assisted research producing genuinely new mathematical techniques, formalized in Lean, applying tools from different fields in a new context. Cloudflare's framing is that modern AI systems work as aggregators of human knowledge: no human can read every math or cryptography paper, but AI can, and it uncovers ideas we didn't know were there.

That cuts both ways, and Cloudflare admits it. AI-assisted cryptanalysis will improve known attacks and discover new ones. Their counter is that standards are deliberately chosen with security margins for exactly this reason, and that more scrutiny builds confidence rather than eroding it. Their line: "AI doesn't change whether a cryptographic system is secure. It changes how quickly we understand its exact security level."

I want to believe that, and the track record of lattice crypto supports it so far. Still, worth remembering who is talking. Cloudflare's business runs on this infrastructure, so of course their risk analysis says the sky is intact. The saving grace is that the papers are public and the claims are checkable, which is more than you get from most "everything is fine" statements.

## Meanwhile, the migration accelerates

The timing is worth watching. Cloudflare says it moved its fully post-quantum deadline from 2029 up to 2027, citing its own risk analysis and an NSA joint statement. It began migrating in 2019, enabled post-quantum encryption for all websites and APIs in 2022, and says 73% of human traffic to its network is now post-quantum encrypted.

OpenAI put out a [short joint statement](https://openai.com/index/joint-statement-post-quantum-cryptography) the same week backing the US government's guidance to move to the NIST post-quantum standards "as soon as possible." The statement is two sentences long and says almost nothing, but the signal is that the big AI labs now treat quantum migration as a policy position, not an engineering detail.

The pattern is the thing to file away. AI is starting to produce original offensive research against the cryptography everyone is racing to deploy, and the defense absorbed this round without flinching. Nobody knows how this plays out when the models get better at math.

## Sources

- [Post-quantum cryptography is still safe, Cloudflare](https://blog.cloudflare.com/pq-is-still-safe/)
- [Joint statement on transition to post-quantum cryptography, OpenAI](https://openai.com/index/joint-statement-post-quantum-cryptography)
