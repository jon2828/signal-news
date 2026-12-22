---
title: Bitcoin developers split over rival quantum upgrade proposals
date: 2026-12-20
topic: bitcoin
story: hashstone-quantum-debate
score: 8
candidate_id: 722b21cd11206fe6
sources: ["https://www.theblock.co/news/ecosystems/2026-12-20-bitcoin-developers-clash-over-hashstone-quantum-upgrade-as-waystone-co-author-warns-of-systemic-risk-456236"]
triage_reason: "An open clash between competing Bitcoin quantum-safety proposals with a named co-author warning of systemic risk is a significant protocol-level devel"
---

Bitcoin developer James O'Beirne on Saturday unveiled Hashstone, a rival to the Waystone upgrade proposal published two days earlier, and the argument between the two camps is now fully public. Both proposals try to give Bitcoin a path to quantum-resistant spending. They disagree on one thing that turns out to matter a lot: whether users should keep the option of signing with Bitcoin's existing cryptography alone.

The backdrop is a pair of disclosures from earlier this month. Anthropic and OpenAI each said their researchers had independently found weaknesses in some of the cryptography securing the internet. Neither company said its findings apply to Bitcoin's signature schemes. That is worth stating plainly, because everything below is a fight over how to hedge a risk that has not actually materialized.

## What both proposals would do

Both would add a new address type starting with "bc1z" and two new ways to sign transactions. One uses P-521, a larger elliptic curve that Waystone's authors chose in response to recent advances in AI-assisted cryptography research. The other, SHRINCS, is hash-based and built to resist quantum attacks, since P-521 itself is not quantum-resistant. Nobody would be forced to move coins. If you want the new protections, you transfer to a bc1z address.

The split is over secp256k1, Bitcoin's current curve. Hashstone lets you keep spending with it alone from the new addresses, with SHRINCS as a fallback if confidence in the old scheme collapses. Waystone removes that option entirely. Wallet developer Nunchuk demonstrated a proof of concept on Sunday: a low-fee mode with a SHRINCS backup, and a mode requiring all three signatures on every transaction, which it estimated would cost about 10 times as much in fees.

## The argument

O'Beirne argues that removing bare use of secp256k1, "Bitcoin's original workhorse," carries "various potential unintended consequences," and called Waystone "over-constrained and over-complicated." Longtime developer Greg Maxwell backed keeping the cheap signatures, citing payment channels and "petty cash" as places where fees can outweigh security.

Bitcoin Core developer Pieter Wuille, who published Waystone, counters with address reuse. Reusing an address exposes your public key, and an exposed secp256k1 key is stealable by anyone who can break the curve, quantum backup or not. He told [The Block](https://www.theblock.co/news/ecosystems/2026-12-20-bitcoin-developers-clash-over-hashstone-quantum-upgrade-as-waystone-co-author-warns-of-systemic-risk-456236) he has "no hope that this practice changes significantly in the short to medium term," and that while individuals can accept that risk, at scale it "creates a systemic risk." He conceded higher fees will keep some users on old addresses regardless, but argues Waystone leaves far fewer keys exposed.

Matt Corallo went further. Hardware wallets routinely share public keys with the computers they connect to, he pointed out, and so do multisig co-signers. He called Hashstone's security pitch "snake oil."

## Who lines up where

Lyn Alden and Swan Bitcoin's Cory Klippsten backed Hashstone. Bull Bitcoin's Francis Pouliot endorsed it Saturday, then qualified Sunday: he opposes activating it any time soon "because I think secp256k1 is perfectly fine." Michael Saylor argued for voluntary post-quantum signatures without naming either proposal. AnchorWatch's Rob Hamilton said Hashstone is "closer to where I fall today," while admitting he has no good answer for why one group's risk assessment should be "protocol enshrined" over another's.

## What I make of it

The technical gap between these proposals is narrow. The philosophical gap is not. Hashstone trusts users to price their own risk. Waystone assumes they will price it badly, and that the failure, at scale, becomes everyone's problem.

I think Wuille has the strongest single point. A backup signature does nothing for coins sitting behind a public key that has been exposed for years, and address reuse will not stop because a BIP says it should. But the Waystone side has its own behavior problem: if the safer option costs meaningfully more, people skip it. Wuille admitted as much. Nunchuk's 10x fee estimate for the full triple-signature mode is the number in this story that will actually shape what users do.

O'Beirne says draft BIPs are nearly finished, with test software for Bitcoin Core and two other node implementations coming. Nobody knows whether secp256k1 falls in five years or fifty. The fight over who gets to decide how much that risk is worth has already started.

## Sources

- [The Block: Bitcoin developers clash over Hashstone quantum upgrade as Waystone co-author warns of 'systemic risk'](https://www.theblock.co/news/ecosystems/2026-12-20-bitcoin-developers-clash-over-hashstone-quantum-upgrade-as-waystone-co-author-warns-of-systemic-risk-456236)
