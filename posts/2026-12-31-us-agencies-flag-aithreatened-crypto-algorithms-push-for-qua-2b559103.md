---
title: US agencies flag AI‑threatened crypto algorithms, push for quantum‑resistant upgrades
date: 2026-12-31
topic: both
story: nsa-ai-crypto-risk
score: 7
candidate_id: 2b55910352f6af57
sources: ["https://cointelegraph.com/news/us-agencies-identify-cryptography-at-risk-from-ai-advances?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound"]
triage_reason: "NSA identifying cryptographic algorithms at risk from AI advances is a major frontier-shifting security development."
---

# US agencies flag AI‑threatened crypto algorithms, push for quantum‑resistant upgrades

**Date:** 2026‑12‑31

Five U.S. agencies, including the NSA and NIST, have publicly named cryptographic algorithms they consider vulnerable to AI‑driven attacks. The joint statement urges organizations to move away from pairing‑based cryptography, the Digital Signature Algorithm (DSA), and deprecated Diffie‑Hellman groups immediately. It also calls for a rapid transition away from prime‑field elliptic curves other than P‑384 and P‑521, singling out ECDH P‑256, ECDSA P‑256 and Ed25519 as examples【https://cointelegraph.com/news/us-agencies-identify-cryptography-at-risk-from-ai-advances】.

The warning arrives as blockchain projects are already working to harden their signature schemes. Ethereum's validator signatures rely on pairing‑based BLS cryptography, a design choice now labeled "at risk" by the agencies. Matthew Green, a cryptography professor at Johns Hopkins, described the notice as "understated" but urgent, noting that the NSA rarely dramatizes its alerts【https://cointelegraph.com/news/us-agencies-identify-cryptography-at-risk-from-ai-advances】.

Ethereum's response is already in motion. The foundation has proposed swapping BLS signatures for hash‑based, quantum‑resistant alternatives. Green said the move is especially important for staked ETH, which could be exposed to a theoretical attack on the pairing scheme. "The major theoretical risk is to staked ETH, not ordinary ETH held by users," he told Cointelegraph【https://cointelegraph.com/news/us-agencies-identify-cryptography-at-risk-from-ai-advances】. He added that the Ethereum community "needs to get this done in January."

Other chains are not idle. Solana uses Ed25519 for transaction signatures, and Sui relies on ECDSA P‑256, both algorithms named in the guidance. Solana's roadmap now includes quantum‑resistant block finality slated for early 2027, while Sui introduced optional post‑quantum signatures on mainnet on Dec. 9【https://cointelegraph.com/news/us-agencies-identify-cryptography-at-risk-from-ai-advances】.

Bitcoin's situation is slightly different. The network's secp256k1 curve falls within the broader category flagged by the agencies, but it was not explicitly named. Green reassured users that "both Ethereum and Bitcoin have good developers and good upgrade plans." He emphasized that as long as upgrades happen quickly and without endless debate, "everyone will be fine"【https://cointelegraph.com/news/us-agencies-identify-cryptography-at-risk-from-ai-advances】.

NIST's parallel announcement tightens the schedule further. Curves smaller than 384 bits will be disallowed for new signatures or keys after Dec. 31, 2027. Larger curves, including RSA and the P‑384/P‑521 families, will be deprecated after Dec. 31, 2028 and generally barred after 2032【https://cointelegraph.com/news/us-agencies-identify-cryptography-at-risk-from-ai-advances】.

Ledger's outgoing CTO, Charles Guillemet, warned that many details remain unknown. "What we still don't know: how weak these curves are, what an attack costs, and how much time we have," he posted on X【https://cointelegraph.com/news/us-agencies-identify-cryptography-at-risk-from-ai-advances】.

For the average holder, the headline may sound alarming, but the practical impact is limited for now. Most wallets abstract away the underlying signature algorithm. The real risk lies with validators, node operators, and developers who control the cryptographic primitives. If they adopt the recommended upgrades before the end‑of‑year deadlines, the immediate threat should be mitigated.

The broader takeaway is that AI‑assisted cryptanalysis is prompting policy shifts. Agencies are moving from vague warnings to concrete algorithm recommendations, and the crypto industry is responding with concrete roadmaps. Whether the upgrades will be smooth, or whether future AI breakthroughs will outpace them, remains to be seen.

---

**Sources**
- [US agencies identify cryptography at risk from AI advances - Cointelegraph](https://cointelegraph.com/news/us-agencies-identify-cryptography-at-risk-from-ai-advances)
