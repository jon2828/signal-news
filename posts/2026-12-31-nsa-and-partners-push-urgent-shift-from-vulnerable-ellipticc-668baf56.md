---
title: NSA and partners push urgent shift from vulnerable elliptic‑curve crypto
date: 2026-12-31
topic: both
story: nsa-ai-crypto-risk
score: 8
candidate_id: 668baf567c9ffdb2
sources: ["https://www.theblock.co/news/defi/2026-12-31-nsa-follow-up-notice-post-quantum-migration-458072"]
triage_reason: "NSA follow-up urging urgent post-quantum migration adds critical urgency and detail to the AI/crypto security threat."
---

The NSA and other U.S. agencies issued a follow‑up notice on Dec. 31 urging an urgent migration away from several elliptic‑curve algorithms toward post‑quantum cryptography. The joint statement builds on a Dec. 2 warning that frontier AI labs are accelerating mathematical breakthroughs that could weaken today's public‑key crypto [source](https://www.theblock.co/news/defi/2026-12-31-nsa-follow-up-notice-post-quantum-migration-458072).

The agencies listed four families that should be tackled first: the Digital Signature Algorithm (DSA), deprecated Diffie‑Hellman groups, elliptic‑curve pairing‑based schemes, and prime‑field elliptic curves that are **not** P‑384 or P‑521. They singled out DSA, the old Diffie‑Hellman groups, and pairing‑based crypto as the most vulnerable, demanding immediate mitigation through configuration changes, compensating controls, or added layers of protection. The remaining elliptic‑curve algorithms, including the ubiquitous secp256k1 curve, should be transitioned quickly, with high‑value assets taking priority [source](https://www.theblock.co/news/defi/2026-12-31-nsa-follow-up-notice-post-quantum-migration-458072).

Bitcoin is directly in the crosshairs. The network still uses ECDSA and Schnorr signatures over secp256k1, a 256‑bit prime‑field curve. The statement notes that "non‑P‑384 and P‑521 prime‑field elliptic curves are most tightly linked to cryptocurrencies" [source](https://www.theblock.co/news/defi/2026-12-31-nsa-follow-up-notice-post-quantum-migration-458072). At the time of writing, Bitcoin trades around $51,221, a price that makes any security shift costly in terms of developer time and network risk.

Developers have already started to sketch alternatives. The Waystone proposal, backed by Matt Corallo and Pieter Wuille, introduces a new Pay‑to‑Merkle‑Root output type that can carry Schnorr signatures on the larger P‑521 curve, a SHA‑256‑based hash signature scheme called **SHRINCS**, or hybrids that still allow secp256k1. **SHRINCS** is designed to remain secure against quantum attacks, while P‑521 simply raises the difficulty of breaking the curve compared with 256‑bit alternatives. The latest revision adds a standalone secp256k1 option to broaden consensus, but it still recommends the stronger schemes. The draft has no activation timeline yet [source](https://www.theblock.co/news/defi/2026-12-31-nsa-follow-up-notice-post-quantum-migration-458072).

I keep coming back to the tension between speed and safety. On one hand, the agencies are clear: "We strongly encourage and advocate for accelerated migration from these algorithms to NIST's PQC standards when securing sensitive information or systems," they wrote [source](https://www.theblock.co/news/defi/2026-12-31-nsa-follow-up-notice-post-quantum-migration-458072). On the other hand, the crypto community has always moved at its own pace, wary of hard forks that could split the network. The Waystone draft shows a willingness to experiment, but without a firm deadline the upgrade could linger for years.

What does this mean for everyday users? If Bitcoin eventually adopts P‑521 or **SHRINCS**, wallets will need updates and miners will have to validate new signature types. That could introduce temporary friction, but the alternative, waiting for a quantum breakthrough that renders secp256k1 obsolete, might be far worse. The real unknown is how quickly quantum‑resistant hardware will become affordable enough to run NIST's PQC algorithms at scale. Nobody knows how this plays out, and the timeline could stretch well beyond the next few election cycles.

For now, the message is simple: the crypto world should start treating post‑quantum migration as a priority, not an optional research project. The agencies emphasize urgency, and the market is likely to feel the pressure as the conversation continues.

## Sources
- [NSA follow‑up notice flags elliptic‑curve algorithms for urgent post‑quantum migration](https://www.theblock.co/news/defi/2026-12-31-nsa-follow-up-notice-post-quantum-migration-458072)
