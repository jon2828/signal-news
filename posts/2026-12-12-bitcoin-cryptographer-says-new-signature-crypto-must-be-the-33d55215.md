---
title: "Bitcoin cryptographer says new signature crypto must be the network's top priority"
date: 2026-12-12
topic: both
story: bitcoin-signature-attack
score: 9
candidate_id: 33d552150978d9d8
sources: ["https://www.theblock.co/news/ecosystems/2026-12-12-bitcoin-cryptographer-says-moving-to-new-signature-cryptography-has-to-be-bitcoins-top-priority-455046"]
triage_reason: "Frontier labs discovering an attack on Bitcoin signatures and a named cryptographer calling for a protocol-priority migration is frontier-shifting for"
---

Tim Ruffing, the cryptographer who co-authored the proposal that brought Schnorr signatures to Bitcoin, says replacing the network's signature cryptography "has to be Bitcoin's top priority."

Ruffing, a maintainer of Bitcoin's signature library, made the case in a Saturday post on the developer forum Delving Bitcoin, [reported by The Block](https://www.theblock.co/news/ecosystems/2026-12-12-bitcoin-cryptographer-says-moving-to-new-signature-cryptography-has-to-be-bitcoins-top-priority-455046). He urged developers to move quickly on replacing secp256k1, the elliptic curve behind both types of signatures that authorize bitcoin transactions.

The trigger isn't quantum computing, the threat everyone had priced in. It's AI. Recent cryptography discoveries by Anthropic and OpenAI have shaken the crypto market in recent weeks and rattled developers as prominent as Ethereum co-founder Vitalik Buterin. Neither lab has said whether its findings apply to Bitcoin. Ruffing's post is a worst-case scenario built on what little they've disclosed, and his worst case is stark: someone could plausibly start breaking private keys as early as next year, no quantum computer required.

## The detail that matters

Until about a week ago, the biggest threat Ruffing saw to the cryptography he helped bring to Bitcoin was a sufficiently powerful quantum computer, technology believed to be years, if not decades, away. The new worry has a different shape. He said the attack the AI labs found may carry a big one-time cost, after which breaking each key could be cheap.

That's the part I keep coming back to. Most people picture cryptographic attacks as per-key grinding, expensive every single time, so only the fattest targets are worth hitting. A large upfront cost followed by cheap breaks flips that model. Pay once, then harvest keys at scale. If that's even close to right, the economics of attacking Bitcoin change completely, and so does the timeline for defending it.

To be fair, Ruffing is reasoning from limited public information and says so himself. He framed the post as a worst case, not a prediction.

## The black box problem

This is where the story gets uncomfortable. Two AI labs found something in cryptography serious enough to move markets and spook core developers. Neither will say what it is or whether it touches the curve Bitcoin depends on. According to The Block, that silence has frustrated developers, and I can't blame them. Bitcoin is being asked to assess a threat it cannot see, disclosed by organizations that won't show their work.

Ruffing's answer is to treat the ambiguity itself as the risk. Start the slow, conservative work of replacing the curve now, before anyone knows whether it's strictly necessary. The alternative is waiting for certainty that may arrive too late to act on.

The market, at least, seems to be hedging already. In the days after Ruffing's post, The Block's news rail included RedStone and Securitize testing post-quantum signatures for tokenized fund data on Ethereum, and Swiss bank Swissquote signing a USDC transfer with a NIST post-quantum algorithm. Whether those projects are reacting to the same findings or just to the general mood, the direction of travel is obvious.

Whether the labs' findings actually apply to secp256k1, nobody outside those companies knows. Ruffing's point is that Bitcoin can't afford to wait around and find out.

## Sources

- [Bitcoin cryptographer says moving to new signature cryptography 'has to be Bitcoin's top priority' (The Block)](https://www.theblock.co/news/ecosystems/2026-12-12-bitcoin-cryptographer-says-moving-to-new-signature-cryptography-has-to-be-bitcoins-top-priority-455046)
