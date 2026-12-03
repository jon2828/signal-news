---
title: Ripple's lending system clears the vote to bring interest to XRP Ledger
date: 2026-11-30
topic: bitcoin
story: xrp-lending-upgrade
score: 7
candidate_id: 8b45bf427a8f0c64
sources: ["https://www.coindesk.com/tech/2026/11/30/ripple-s-lending-system-wins-enough-votes-to-bring-interest-payments-to-xrp-ledger"]
triage_reason: "Significant protocol adoption milestone for XRP Ledger with named implementation details."
---

# Ripple's lending system clears the vote to bring interest to XRP Ledger

*Date: 2026‑11‑30*  
*Topic: Bitcoin*  
*Source: [CoinDesk](https://www.coindesk.com/tech/2026/11/30/ripple-s-lending-system-wins-enough-votes-to-bring-interest-payments-to-xrp-ledger)*

Ripple's plan to bring bank‑style lending to the XRP Ledger has secured enough validator support to go live as early as **Dec. 11**, according to CoinDesk. The upgrade would allow the **more than $820 million** in stablecoins currently on the network to earn interest, and the article notes that the first lenders are already lined up.

---

## How it works

The XRP Ledger only changes its rules when **at least 80 % of its trusted validators** back a proposal for two straight weeks. Two lending proposals met that threshold on Friday - the core lending system and a follow‑up fix for loan‑interest handling - and both showed **30 votes** as of the following Monday (XRP Ledger voting data). A third upgrade that creates the funding pools, called *vaults*, is slated to activate on **Dec. 9**, two days before lending can start.

**Vaults** accept deposits of XRP or stablecoins and pay interest from loans arranged by off‑chain brokers. Borrowers do not post collateral on‑chain; instead, the broker performs an off‑chain credit check and may provide its own capital to cover the first losses if a borrower defaults. Any loss beyond that broker‑provided cushion would be borne by depositors.

---

## The catch

1. **Lock‑up period** - Depositors cannot withdraw their funds while a loan is outstanding. This means money is tied up until the loan is repaid or written off.
2. **Risk allocation** - The broker decides which borrowers are approved and how much loss‑absorption capital to post. Depositors absorb any losses that exceed the broker's cushion, while the broker's downside is capped at the amount it commits.

---

## My read

The design resembles a traditional bank built on blockchain components: off‑chain credit checks, a middle‑man broker, and interest‑bearing deposits. The key differences are the lack of deposit insurance and the inability to withdraw on demand. While the broker's own capital provides a "skin‑in‑the‑game" incentive, the promise that "the broker checked" the borrower is not enforceable on‑chain.

The governance process appears robust - an 80 % validator threshold held for two weeks is a high bar, and the proposals have cleared it. It seems reasonable to assume that validators see value in the upgrade, and market participants may be looking for yield opportunities on the $820 million of stablecoins, but these expectations are not confirmed in the source material.

Whether the brokers can effectively assess credit risk remains an open question that will only be answered once the first loans are issued and their performance becomes observable.

---

## Sources

- [CoinDesk: Ripple's lending proposal wins enough votes to bring interest payments to XRP Ledger](https://www.coindesk.com/tech/2026/11/30/ripple-s-lending-system-wins-enough-votes-to-bring-interest-payments-to-xrp-ledger)
