---
title: Solana and Injective set quantum defense timelines after NSA warning
date: 2026-12-03
topic: both
story: quantum-defense-timelines
score: 7
candidate_id: 97e9384337877c28
sources: ["https://cointelegraph.com/news/crypto-protocols-accelerate-post-quantum-upgrades-nsa-warning?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound"]
triage_reason: "Concrete industry response to the NSA warning with specific timelines, representing a significant infrastructure shift."
---

Solana plans to let users register quantum-resistant recovery keys on mainnet by March 31, 2027. It is not the only network that picked a date this week. The Solana Foundation's announcement came a day after the NSA, in a joint statement with two other US agencies, urged the owners and operators of national security systems, as well as the vendors of those systems, to accelerate their move to post-quantum cryptography.

## The timelines

Per [Cointelegraph's report](https://cointelegraph.com/news/crypto-protocols-accelerate-post-quantum-upgrades-nsa-warning), Solana's roadmap has two parts. Recovery keys first, by the end of March 2027. Then a separate upgrade to the signatures validators use to reach consensus, targeted for the end of 2027.

Injective said it will secure its network with lattice-based cryptography standardized by NIST. Zcash development team Zakura proposed Bonsai, a hash-based signature scheme for transparent transactions, and said it aims to deliver "within weeks." NEAR Protocol reiterated its goal of quantum-resistant signatures for validators and chunk producers by the end of 2027, and noted that account holders can already sign transactions with ML-DSA. Algorand said users can open post-quantum accounts through the Pera wallet. The Stellar Development Foundation outlined plans in June to let users add a quantum-resistant signer to any existing account by the end of 2027, keeping addresses and transaction histories intact.

That is a lot of end-of-2027 deadlines landing at once. I notice these things cluster.

## The alarmed and the skeptical

The NSA's actual statement was measured. The agencies said recent AI advances affected some cryptography already in use but posed no "immediate and widespread threat" to those systems. What "affected" means in practice, the statement did not say, at least in Cointelegraph's account.

Jihan Wu, who co-founded Bitcoin mining and AI infrastructure company Bitdeer and serves as its CEO, took the alarmed side. He urged crypto companies to take "immediate action" and complete a "proper migration" over the next 18 months, according to a Thursday X post.

Adam Back took the other side. The Blockstream CEO said that even if AI can simulate quantum computers on today's hardware, the memory and computing costs would likely outweigh the advantages offered by quantum algorithms. NEAR made a similar point on Tuesday, saying Anthropic's research on lattice-based cryptography posed no practical threat to its systems or to ML-DSA.

## My read

Two things stand out to me.

First, the threat framing has shifted. For years the quantum conversation was about future quantum computers breaking the signatures blockchains rely on. Now the trigger is AI research: Anthropic's lattice work, the NSA citing AI advances. The danger is fuzzier and the timelines are longer, which is a strange combination. Nobody in this story claims a break is imminent. The NSA explicitly said there is no immediate and widespread threat. Yet within 48 hours, half a dozen networks had dates, proposals or wallet features ready to announce.

Second, the split between Wu and Back is the real story. Wu sells infrastructure and wants the industry migrated in 18 months. Back, who has been around Bitcoin longer than almost anyone, thinks the costs of simulating quantum machines don't work in the attacker's favor. Both can be partly right. Migration is slow and messy, so starting early is cheap insurance. But the breathless version of this story, where AI eats cryptography next quarter, has no support in anything published here.

What I keep coming back to is the clustering. Either these teams were sitting on finished plans waiting for a news hook, or the warning genuinely moved roadmaps. I suspect the former, and honestly that is fine. Post-quantum migration is the kind of unglamorous work that benefits from a forcing function.

Whether the 2027 dates hold is another matter. Crypto roadmaps slip. Nobody knows how this plays out, but at least the deadlines are on the record now.

## Sources

- [Cointelegraph: Crypto teams set timelines for quantum defenses after NSA warning](https://cointelegraph.com/news/crypto-protocols-accelerate-post-quantum-upgrades-nsa-warning)
