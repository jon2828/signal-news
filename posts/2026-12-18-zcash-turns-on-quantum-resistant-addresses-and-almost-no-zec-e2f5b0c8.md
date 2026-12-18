---
title: Zcash turns on quantum-resistant addresses, and almost no ZEC has moved in
date: 2026-12-18
topic: bitcoin
story: zcash-quantum-upgrade
score: 7
candidate_id: e2f5b0c8406b9ae5
sources: ["https://www.theblock.co/news/ecosystems/2026-12-17-zcash-launches-quantum-resistant-transparent-addresses-ahead-of-planned-upgrade-for-shielded-transactions-455903"]
triage_reason: "Same Zcash quantum-resistant upgrade event as the Cointelegraph report, corroborated by a second source."
---

# Zcash turns on quantum‑resistant addresses, and almost no ZEC has moved in

**Date:** 2026‑12‑18

Zcash activated Network Upgrade 8 on Thursday, adding a new transparent‑address type secured by post‑quantum signatures, as reported by **The Block**.

- **NU8 launch:** went live on mainnet at block 3,685,000 at 03:33 UTC, according to blockchain data cited by The Block.
- **New signature scheme:** the addresses swap out elliptic‑curve cryptography for a hash‑based scheme called **Bonsai**. Bonsai is derived from SPHINCS+, targets 160‑bit security, and produces signatures of 7,812 bytes - less than half the 16,224 bytes of the scheme it builds on.
- **Sapling pool:** the upgrade also closes the Sapling shielded pool to new deposits.
- **Current adoption:** of the roughly 12.1 million ZEC in the transparent pool, exactly **2.64 ZEC** were held in post‑quantum addresses as of 10:55 UTC on Thursday (ZecBlock data). That's a tiny fraction - a single modest transfer would increase the figure a hundred‑fold.

---

## The catch

A privacy‑focused coin just shipped quantum resistance for the transactions that *aren't* private. The new hash‑based signatures are easier to bolt onto transparent payments than onto shielded ones, and closing Sapling suggests the shielded side is undergoing a larger overhaul. What actually launched is protection for the transparent pool, not for the shielded balances that give Zcash its unique value proposition.

---

## Why I still like the move

- **No quantum threat today:** No sufficiently powerful quantum computer exists yet, and the risk may remain hypothetical for decades. Implementing protection now avoids a panic‑driven key rotation later.
- **Slow migration:** The 2.64 ZEC figure shows adoption is still minimal, even with press coverage. Early, calm migration is the only realistic path.
- **Industry momentum:** The Block also reported that **Bittensor** has moved its validators to post‑quantum signatures and can trigger an emergency switch in under five minutes (see The Block's Bittensor article). Post‑quantum migration is becoming a concrete roadmap item across crypto, not just a conference‑talk idea.

Whether a machine capable of breaking elliptic‑curve signatures ever arrives is still an open question. Zcash has chosen to be early rather than sorry, and watching how long opt‑in adoption takes will be an interesting experiment.

---

## Sources

- The Block: *Zcash launches quantum‑resistant transparent addresses ahead of planned upgrade for shielded transactions* (2026‑12‑17) - https://www.theblock.co/news/ecosystems/2026-12-17-zcash-launches-quantum-resistant-transparent-addresses-ahead-of-planned-upgrade-for-shielded-transactions-455903
- The Block: *Bittensor moves validators to post‑quantum signatures, can activate emergency switch in under five minutes* (2026‑12‑18) - https://www.theblock.co/news/ecosystems/2026-12-18-bittensor-moves-validators-to-post-quantum-signatures
