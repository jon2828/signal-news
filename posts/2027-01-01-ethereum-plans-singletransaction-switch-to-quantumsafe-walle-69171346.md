---
title: Ethereum plans single‑transaction switch to quantum‑safe wallets
date: 2027-01-01
topic: both
story: ethereum-quantum-upgrade
score: 8
candidate_id: 6917134645dc39eb
sources: ["https://www.theblock.co/news/ecosystems/2026-12-30-all-done-behind-the-scenes-vitalik-buterin-details-ethereums-planned-switch-to-quantum-safe-wallets-458064"]
triage_reason: "Vitalik Buterin detailing the specific technical implementation of quantum-safe wallets is a major protocol development."
---

Ethereum users can switch to quantum‑safe wallets in a single transaction, according to Vitalik Buterin 【source】. The change will happen behind the scenes: the first transaction carries signatures from the old ECDSA key and the new leanSPHINCS key, then the old key is disabled 【source】.

### What the upgrade does

ECDSA, the elliptic‑curve scheme used by Ethereum and Bitcoin, is vulnerable to future quantum attacks. Buterin has warned that "whisper networks" suggest the curves are "significantly weakened" 【source】. The Ethereum Improvement Proposal 8141, nicknamed Frames, introduces a hash‑based signature scheme called leanSPHINCS to replace ECDSA 【source】. In practice, a user sends one transaction that includes both signatures. After that, the wallet becomes a "default account" that only needs the new key 【source】. Users setting up a new wallet could dispense with the ECDSA key altogether 【source】.

A second test network, hegota‑devnet‑1, went live at 10:01 a.m. ET on Tuesday, and its block explorer shows the dual‑signature transaction working as described 【source】. WalletChan developer Apoorv Lathey confirmed on X that "you can now change the signing key controlling your account while retaining the same Ethereum address" 【source】.

### How validators fit in

The upgrade is split into two parts. The Heze upgrade will let validators, the computers that stake ETH to secure the chain, register new keys 【source】. Buterin said the cryptography validators use to vote on blocks is in a "significantly worse place" than the one protecting user accounts 【source】. The second part, Bogotá, contains the wallet changes and is still slated for the end of Q1 or early Q2 2027, according to Ansgar Dietrichs of the Ethereum Foundation 【source】.

Validators will actually start using the new keys in a later upgrade called Izar, whose timing is still undecided 【source】. Lido's head of engineering, Dima Gusakov, warned that giving stakers only a week to register keys would be "absolutely, like, horrifically terrible" 【source】. Lido aims to be ready by Jan 20, leaving a narrow window if the upgrade lands on Jan 7 【source】. Potuz, a pseudonymous developer, pushed back, saying operators could prepare before the Lido governance vote and even pre‑sign the transaction 【source】.

### Timeline and market reaction

The testnet launch suggests the core code is ready, but the coordination of validator key registration remains a risk. If validators miss the deadline, they will have to wait for a subsequent upgrade to rejoin the network 【source】. The market barely noticed the announcement; ETH traded around $1,564 on Wednesday, up about 1.6% in the previous 24 hours 【source】.

I keep coming back to the fact that the upgrade can happen without moving funds. That's a clever way to avoid the usual "swap‑and‑move" headaches. At the same time, the leanSPHINCS scheme is new, and its real‑world robustness will only be proven as it is deployed.

The plan is ambitious, and the timeline is tight for validators. If the community can pull together the necessary tooling before the Jan 7 deadline, the switch could be a smooth proof‑of‑concept for quantum‑resistant crypto. If not, we may see another hard‑fork delay. Only time will tell.
---
