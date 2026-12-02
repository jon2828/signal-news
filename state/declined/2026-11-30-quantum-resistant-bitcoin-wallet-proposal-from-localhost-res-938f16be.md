---
title: Quantum-resistant Bitcoin wallet proposal from Localhost Research is short on details
date: 2026-11-30
topic: bitcoin
story: bitcoin-quantum-signature-proposal
score: 7
candidate_id: 938f16be009de1ec
sources: ["https://www.coindesk.com/markets/2026/11/30/do-not-publish-quantum-resistant-signatures-for-bitcoin-wallets-proposed-by-localhost"]
triage_reason: "A concrete quantum-resistant signature proposal for Bitcoin wallets is an important protocol-level development with a named source."
---

A proposal called NAEST from Localhost Research would bring quantum-resistant signatures to Bitcoin wallets, according to a [CoinDesk summary](https://www.coindesk.com/markets/2026/11/30/do-not-publish-quantum-resistant-signatures-for-bitcoin-wallets-proposed-by-localhost), and that summary is close to all the public information there is.

## What the proposal claims

Per CoinDesk, NAEST would let users monitor their funds with spending keys kept offline, and receive payments through reusable stealth addresses. Two features, one sentence each. That is the whole spec as it stands.

The first part reads like a watch-only wallet treated as a core design goal. The appeal is obvious: check a balance without exposing the keys that can move the coins. If NAEST delivers that under a quantum-resistant scheme, it is a real improvement. If.

The second part, reusable stealth addresses, is the kind of thing that sounds minor until you have posted the same address in public a few dozen times. A stealth design that makes reuse safer would be genuinely useful for the donation-and-invoice crowd. I like the goal. I have seen nothing yet to evaluate beyond the goal.

## What we do not know

Almost everything. The summary names no authors and links no paper. There is no code and no BIP number. Nothing on which signature scheme NAEST uses or how the stealth addresses work. Nothing on whether this requires consensus changes or slots into today's rules. Quantum resistance is a claim that lives or dies in the math, and the math is not in the article.

I cannot verify a single technical claim here, and neither can you.

One more oddity. The CoinDesk URL slug contains the words "do-not-publish." Probably an internal flag that slipped into the slug by accident. Possibly nothing. But it is right there in the link, and it gives the whole thing the feel of a placeholder that escaped.

## Why I am writing about it anyway

The two design goals are the right ones. Watching your coins without touching spending keys, and receiving payments without generating a fresh address every time, are things Bitcoin wallets should do better. Combining those with quantum resistance in one proposal is ambitious, and ambitious is fine, as long as the cryptography eventually shows up.

But a summary without a paper is marketing until proven otherwise. When Localhost Research publishes the scheme, I will read it. Until then, this is a headline, not a story, and nobody outside the authors knows whether NAEST is real cryptography or a name in search of a paper.

## Sources

- [CoinDesk: Quantum-resistant signatures for bitcoin wallets proposed by Localhost](https://www.coindesk.com/markets/2026/11/30/do-not-publish-quantum-resistant-signatures-for-bitcoin-wallets-proposed-by-localhost)
