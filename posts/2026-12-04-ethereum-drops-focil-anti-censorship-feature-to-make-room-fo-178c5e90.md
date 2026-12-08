---
title: Ethereum drops FOCIL anti-censorship feature to make room for post-quantum signatures
date: 2026-12-04
topic: both
story: ethereum-quantum-upgrade
score: 9
candidate_id: 178c5e90655bf2e4
sources: ["https://www.coindesk.com/tech/2026/12/04/ethereum-puts-quantum-security-first-shelves-centerpiece-of-its-2027-upgrade"]
triage_reason: "Shelving a core feature of a major protocol upgrade due to AI-assisted cryptographic threats is a frontier-shifting protocol change."
---

Ethereum's developers have agreed to drop FOCIL, the anti-censorship feature they picked in April as the headline of the Hegotá upgrade, and replace it with groundwork for post-quantum transaction signatures. [CoinDesk reports](https://www.coindesk.com/tech/2026/12/04/ethereum-puts-quantum-security-first-shelves-centerpiece-of-its-2027-upgrade) the decision came on the All Core Devs call, with formal sign-off expected next week.

## What got cut

FOCIL was meant to make censorship harder. Every 12 seconds, a single party assembles the next Ethereum block and can, in principle, leave anyone out. FOCIL would have let a rotating group of validators, the computers that secure the network, insist that certain transactions get in.

Its two key proposers, Ethereum Foundation researcher Thomas Thiery and core protocol developer Jihoon Song, withdrew their support on the call. They cited "new classical attacks on cryptography from frontier AI labs," according to the meeting summary. Every client team agreed to drop the feature, "with some expressing regret about losing this feature."

## What replaces it

In FOCIL's place, developers want frame transactions, a change that lets each Ethereum account choose how it approves payments. Accounts could then move to post-quantum signatures, built on math that has nothing to do with the elliptic curves AI labs have reportedly found new ways to attack.

"Classical" means the attack runs on ordinary computers. No quantum machine required. That detail is what turned a someday problem into a roadmap problem.

Here's the part worth sitting with. The evidence that today's signatures can actually be broken "remains thin," per CoinDesk's summary. Ethereum is trading its planned anti-censorship tool for insurance against that attack. That might be the right call. Insurance is cheapest before you need it. But censorship resistance is the thing being spent, and it was the headline feature eight months ago.

## The timeline

Glamsterdam, the upgrade before Hegotá, could go live Jan. 26, 2027, if a Dec. 15 test goes smoothly. Hegotá, now smaller, could follow in March or April.

## Why I'm watching this

The AI angle makes this stranger than a routine roadmap shuffle. The claim on the table is that frontier AI labs have found classical attacks on the signature math Ethereum uses today. If that holds up, the exposure doesn't stop at one chain. If it doesn't, Ethereum will have spent its anti-censorship feature on a false alarm. Either way, the network just repriced a threat based on evidence that, by CoinDesk's account, remains thin. I can't tell whether that's discipline or jitters. We'll find out when someone publishes the attack, or doesn't.

## Sources

- [CoinDesk: Ethereum puts quantum security first, shelves centerpiece of its 2027 upgrade](https://www.coindesk.com/tech/2026/12/04/ethereum-puts-quantum-security-first-shelves-centerpiece-of-its-2027-upgrade)
