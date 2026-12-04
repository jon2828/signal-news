---
title: Anthropic's quantum lattice attack poses no practical threat today
date: 2026-12-01
topic: both
story: lattice-crypto-research
score: 7
candidate_id: 4debd8bd01343095
sources: ["https://cirg.org/statements/1/", "https://www.theblock.co/news/ecosystems/2026-12-01-a-complete-nothingburger-anthropic-releases-lattice-cryptography-research-says-findings-pose-no-practical-threat-today-448218"]
triage_reason: "Initial assessment of Anthropic's lattice cryptography findings is critical for understanding Bitcoin's long-term security."
---

Anthropic published four papers on lattice cryptography Monday night, and the headline result is a new quantum algorithm for some of the math problems underneath ML-KEM and ML-DSA, the two NIST post-quantum standards built on structured lattices. The algorithm is asymptotically faster than anything previously known. It is also, at any key size anyone actually uses, completely impractical.

## What Anthropic actually found

The attack runs in quasi-polynomial time against certain module-lattice problems, including versions of Ring- and Module-LWE, according to the [Cryptography Incident Review Group's assessment](https://cirg.org/statements/1/) (CIRG). The speedup comes from exploiting the algebraic structure that makes these schemes efficient, and it only appears as the degree of each structured component grows. ML-KEM and ML-DSA scale up security by adding components while holding that degree fixed at 256, which is exactly the axis the attack does not exploit.

CIRG, an independent group that received Anthropic's results on November 16, put the cost in perspective. Even 2^1000 quantum operations would fall far short of breaking the smallest parameter sets, ML-KEM-512 and ML-DSA-44, under assumptions favorable to the attacker. Anthropic's own framing, [per The Block](https://www.theblock.co/news/ecosystems/2026-12-01-a-complete-nothingburger-anthropic-releases-lattice-cryptography-research-says-findings-pose-no-practical-threat-today-448218): at real-world key sizes the method is "dramatically slower" than attacks that already exist, and those existing attacks are already far beyond reach.

The more interesting finding may be the negative one. Anthropic reported no improvement in classical attacks on any mainstream lattice system, and no quantum improvement against unstructured lattices. Other results in its report actually strengthen the theoretical case for unstructured designs. Still, Anthropic said the work lowered its long-term confidence in structured lattices, calling the attack "a limited signal that weaknesses in structured lattices could be found in the future."

One more detail worth sitting with. The results were found using unreleased Claude models, and CIRG used AI models to help optimize the attack and estimate its cost. AI doing real cryptanalysis is the part of this story I keep coming back to.

## The weekend fear cycle

The release was heavily anticipated, and speculation about what Anthropic had found built through the weekend. CIRG itself launched on Sunday amid the rumors. Applied cryptographer Nadim Kobeissi, who had a draft, disclosed early "to help defuse economic uncertainty," saying the result does not affect Bitcoin or Ethereum as they are deployed today.

He was right, and once the papers were out he was annoyed. Kobeissi asked why Anthropic had allowed an "uncontrolled fear cycle regarding the security of deployed cryptography," and why it fell to "random folks like me" to post assurances. Helius CEO Mert Mumtaz was blunter, calling the whole thing "a complete NOTHINGBURGER that scared a bunch of people for no reason."

My take: both things are true. Anthropic did responsible disclosure, shared drafts with external cryptographers and the US government, and stated plainly that the results "do not have practical, real-world consequences for today's security systems." It also let the speculation run for days. Those are compatible facts, and the second one is worth remembering the next time a frontier lab teases a security finding.

## What it means for Bitcoin and Ethereum

Neither chain uses lattice-based signatures today, so there is nothing to patch. The open question is what they migrate to when quantum resistance becomes urgent, and this result nudges that debate away from lattices.

Ethereum researcher Justin Drake said the release vindicated the cautious hash-only roadmaps both chains have been following, and invited other chains to "rally around an optimised leanSPHINCS" as a post-quantum successor to secp256k1. He called the attack's constants "impractical, even galactic," then added the caveat that matters: "history points to large constants melting." The Ethereum Foundation has already brought forward its target for quantum- and AI-resistant Layer 1 security to mid-2028, and Drake said it is ready to accelerate further.

Vitalik Buterin pointed at a different gap, urging researchers to find "alternative programmable-cryptography-friendly primitives" for systems that compute on encrypted data, at least as a backup. On the Bitcoin side, Localhost Research proposed NAEST on Monday, a signature design built on AES rather than lattices, which it says could preserve watch-only wallets and stealth addresses.

CIRG's recommendations are boring and correct. Keep migrating to post-quantum schemes, since delaying prolongs reliance on existing systems that fall to far smaller quantum computers than this attack needs. Pick the highest security level each application can support. Build hybrids across different mathematical foundations, and make systems agile enough to swap schemes quickly.

Whether the constants melt is the open question. The panic was never the story. The melting might be.

## Sources

- [CIRG: Initial Assessment of Anthropic's Findings on Lattice Cryptography](https://cirg.org/statements/1/)
- [The Block: "A complete nothingburger": Anthropic releases lattice cryptography research, says findings pose no practical threat today](https://www.theblock.co/news/ecosystems/2026-12-01-a-complete-nothingburger-anthropic-releases-lattice-cryptography-research-says-findings-pose-no-practical-threat-today-448218)
