---
title: Flash loan attack drains $9.86 million from Solana DeFi protocol Hylo
date: 2026-12-12
topic: bitcoin
story: hylo-exploit
score: 7
candidate_id: 96e3d7f792770e12
sources: ["https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033"]
triage_reason: "Confirmed $5.2 million exploit of a named protocol with onchain evidence is clearly publishable security news."
---

Solana DeFi protocol Hylo lost about $9.86 million of its hyUSD stablecoin on Friday after an attacker used a flash loan to exploit a gap between two exchange rates the protocol used to value its hyloSOL token, according to Hylo's incident report, [covered by The Block](https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033).

The speed is the story. Hylo said the attack started at 5:16 p.m. ET and ran through 11 flash loan transactions from a single wallet, all inside 12 seconds. The protocol hit its emergency pause at 5:29 p.m., 13 minutes after the first transaction. By then the money was gone.

Flash loans are a DeFi-only tool. They let anyone borrow uncollateralized sums, sometimes worth tens of millions of dollars, as long as the loan is repaid within the same blockchain transaction. That design has legitimate uses. It is also, as Friday showed, a way to rent an enormous amount of capital for exactly long enough to break a pricing mechanism.

Hylo estimates the attacker netted about $5.2 million. Depositors are out close to $10 million. At 5:57 p.m. ET, the attacker's wallet posted an onchain message reading "gg no re see you on x.com." The Block translates the slang as "good game, no rematch," which tells you how the attacker rates the odds of a rematch.

## The audit flagged the flaw

This is the part that should embarrass someone. A security audit from July flagged the pricing flaw at the heart of the exploit, according to The Block's report. Hylo acknowledged the finding and did not fix it.

I keep coming back to this pattern in DeFi. Protocols commission audits, publish them as a trust signal, and then treat the findings as a suggestion box. An ignored audit is not a security measure. It is marketing with a PDF attached. When the exact flagged issue gets exploited five months later, depositors have every right to ask what the audit was for.

## The aftermath

The damage spread past the initial hole. Hylo's hyUSD stablecoin depegged after the attack, and the protocol's Earn Pool tokens are down about 78%, The Block reports.

Hylo's response is the familiar DeFi move: offering the attacker a 10% bounty if 90% of the stolen funds come back within 48 hours. I understand the logic. Getting most of the money back beats getting none of it. But the arrangement means the expected outcome of draining a protocol is a paid negotiation, with the attacker setting the terms while depositors wait.

Whether this one takes the deal is an open question. The onchain taunt reads like someone who wants an audience more than a quiet settlement. We will find out soon enough.

## Sources

- [The Block: "'gg no re': Hacker nets $5.2 million from Solana protocol Hylo in 12 seconds"](https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033)
