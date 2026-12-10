---
title: Bitcoin developers propose post-quantum output type as institutions pledge support
date: 2026-12-08
topic: bitcoin
story: bitcoin-quantum-upgrade
score: 9
candidate_id: aa9f5062ab444ed1
sources: ["https://www.theblock.co/news/ecosystems/2026-12-08-bitcoin-developers-post-quantum-upgrade-proposal-451186"]
triage_reason: "Detailed technical design for Bitcoin's post-quantum upgrade is a high-importance protocol development."
---

A group of Bitcoin developers has proposed a new output type for a post-quantum cryptography upgrade, and the Bitcoin Security Consortium, whose members include BlackRock, Fidelity Digital Assets, Coinbase, and Strategy, pledged support for the work on Monday. [The Block](https://www.theblock.co/news/ecosystems/2026-12-08-bitcoin-developers-post-quantum-upgrade-proposal-451186) reported both the proposal and the pledge.

## What the design does

The design, outlined in a Monday post, is built around a Merkle tree of Tapscript-like scripts. The cornerstone is SHRINCS, a hash-based signature scheme that offers compact, quantum-resistant signatures under conservative cryptographic assumptions. According to a separate GitHub post from the team, SHRINCS relies solely on the security of its underlying hash function. "SHRINCS is intended as a permanent foundation for Bitcoin's signature security," the developers said.

The second piece is P-521, the largest standardized prime-field elliptic curve. It would complement SHRINCS for as long as elliptic curves remain secure, giving the ecosystem a more familiar option during the transition. "Using a standardized curve reduces migration friction," the team wrote.

## Why now

The developers framed the proposal as a response to renewed concerns over threats posed by AI and quantum computing. The consortium's pledge landed the same day, which suggests coordination, or at least very good timing.

## My take

I keep coming back to the timing problem. Nobody knows when a quantum computer will be capable of breaking Bitcoin's signatures. Could be years away. Could be much longer. But migrating a network this size takes years too, and the people arguing for early work have a point: you do not want to start the migration after the threat becomes obvious.

The P-521 option is the interesting part to me. It reads as an admission that asking users to jump straight to hash-based signatures is a hard sell, so the design lets people keep one foot in classical curve cryptography while it still holds. Pragmatic. Also a little awkward, since the whole point of the exercise is that curves eventually fail.

As for the consortium, a pledge of support is cheap. BlackRock and Fidelity Digital Assets lending their names costs them nothing today. What matters is whether this proposal turns into reviewed code, survives Bitcoin's consensus process, and gets adopted by node operators. That is a multi-year path with plenty of ways to die quietly.

Still, this is the right kind of work to see happening out in the open. Whether it ever ships is another question, and nobody knows the answer yet.

## Sources

- [The Block: Bitcoin developers detail post-quantum upgrade as industry giants pledge support for security efforts](https://www.theblock.co/news/ecosystems/2026-12-08-bitcoin-developers-post-quantum-upgrade-proposal-451186)
