---
title: Coinbase is sprinting to finish its post-quantum vault
date: 2026-12-17
topic: bitcoin
story: coinbase-post-quantum
score: 7
candidate_id: a73518c95199b896
sources: ["https://www.theblock.co/news/ecosystems/2026-12-15-coinbase-fast-tracks-post-quantum-vault-upgrade-cryptography-chief-says-all-hands-on-deck-455628"]
triage_reason: "A major exchange accelerating post-quantum migration with a named cryptography chief is a significant security-infrastructure story."
---

# Coinbase is sprinting to finish its post‑quantum vault

*Date: 2026‑12‑17*

Coinbase is getting close to rolling out a post‑quantum version of the vault it uses to protect customer assets, and its cryptography chief says the final push has become a sprint. Yehuda Lindell, the exchange's head of cryptography, told The Block's *The Starting Block* podcast on Tuesday that Coinbase was "quite ready" for the shift, and that even so the work has been "all hands on deck."

What changed this month was the National Security Agency. The NSA warned organizations earlier this month to move quickly in migrating their systems to post‑quantum cryptography. Coinbase, to its credit, was not starting from zero. It had been preparing for a post‑quantum migration for roughly 18 months before the warning landed, with designs and migration plans already in place. Lindell said he briefed Coinbase's leadership after assessing the NSA guidance.

---

## What the upgrade involves

Two things, per The Block's report:

1. **Rotating cryptographic keys.**
2. **Building an upgraded vault that supports a wider variety of signature schemes.**

The point of the second part is flexibility. Individual blockchains will run their own security migrations on their own schedules, and a custodian holding many different assets has to support all of them, whatever each chain settles on.

That is sensible architecture. If Coinbase believed there was one obvious post‑quantum scheme every chain would adopt, it would build for that one scheme. Building for many means the industry has not converged yet, and it's unclear which migrations will actually happen or when.

---

## The Bitcoin claim

The boldest line in the interview is about Bitcoin itself. Lindell said he is confident Bitcoin can implement a quantum security upgrade as early as **March**.

I would not schedule anything around that date. Perhaps March is when the cryptography is ready, and that part I can believe. Getting a decentralized network to actually adopt a new signature scheme is a different problem, and it is the slower one. Confidence from a cryptographer about the math is valuable; confidence about Bitcoin's timeline, from anyone, is less certain.

It remains uncertain when, if ever, a quantum computer will be capable of breaking the cryptographic signatures that protect today's coins; nevertheless, organizations with significant exposure are treating the NSA's warning as an immediate deadline. That tells you more than any timeline prediction does.

---

## Sources

- [The Block: *Coinbase fast‑tracks post‑quantum vault upgrade, cryptography chief says it's 'all hands on deck'*](https://www.theblock.co/news/ecosystems/2026-12-15-coinbase-fast-tracks-post-quantum-vault-upgrade-cryptography-chief-says-all-hands-on-deck-455628)
