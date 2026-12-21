---
title: Ethereum strips the Hegotá upgrade down to post-quantum security
date: 2026-12-18
topic: bitcoin
story: ethereum-post-quantum
score: 7
candidate_id: 22887545355e223e
sources: ["https://www.theblock.co/news/ecosystems/2026-12-18-ethereum-developers-dump-20-hegota-proposals-prioritize-post-quantum-security-456159"]
triage_reason: "Ethereum developers deprioritizing 20 proposals to prioritize post-quantum security is a significant protocol-direction change."
---

# Ethereum strips the Hegotá upgrade down to post‑quantum security

*Date: 2026‑12‑18*  
*Topic: Ethereum (post‑quantum security)*

Ethereum's core developers removed 20 proposals from the upcoming Hegotá upgrade, keeping only the work that advances the network toward quantum‑resistant signatures. The Block reports that the decision was made during the All Core Developers meeting, with details confirmed in a Friday overview from Ethereum Institutional.

## What survived

The two proposals that remain are **EIP‑7851** and **EIP‑8151**. Together they enable existing accounts to migrate away from quantum‑vulnerable signing keys and modify how signatures from those accounts are verified. In addition, developers agreed on a separate change that will allow users to create quantum‑resistant accounts without relying on smart‑contract wallets. These items together form the core of the Hegotá upgrade.

## Timeline

- **Devnet launch:** Monday, Dec 21
- **Specification freeze (tentative):** Dec 29
- **Mainnet rollout:** No date announced yet

## Signature scheme

The upgrade will introduce a hash‑based signature scheme called **leanSPHINCS**, designed specifically for Ethereum. Developers are also evaluating two additional post‑quantum signature schemes from the U.S. National Institute of Standards and Technology, with a decision expected on Dec 21 or Dec 22. This means the devnet could go live before the final signature set is selected.

## Addressing the custodian challenge

A key improvement is the ability for users to hold quantum‑resistant accounts without needing a smart‑contract wallet. Earlier post‑quantum roadmaps relied on contract‑based solutions, which have been a pain point for institutional custodians, according to The Block.

## Analysis

The removal of 20 proposals signals a sharper focus on post‑quantum security, but it also raises questions about the work that was set aside. While the urgency of quantum‑resistant cryptography is clear, the timeline remains tight, and the final choice of signature schemes could affect the rollout schedule.

The broader uncertainty around when practical quantum computers will threaten current Ethereum signatures remains. Nonetheless, the decision to prioritize these changes suggests the core development team views the risk as significant enough to act now rather than wait.

**Key takeaways:**
- Two EIPs and a custodial‑friendly account model are the primary components of the upcoming upgrade.
- leanSPHINCS is the leading candidate for the new signature scheme, with two NIST candidates under review.
- A devnet is expected on Dec 21, with a tentative spec freeze on Dec 29; the mainnet date is still pending.

---

**Sources**
- [The Block: Ethereum developers dump 20 Hegotá proposals to prioritize post‑quantum security](https://www.theblock.co/news/ecosystems/2026-12-18-ethereum-developers-dump-20-hegota-proposals-prioritize-post-quantum-security-456159)
