---
title: Attacker mints septillions of fake DOGE on doge.gay bridge, walks off with $4.9 million
date: 2026-12-22
topic: bitcoin
story: doge-bridge-exploit
score: 7
candidate_id: ca04c7890e8ab29d
sources: ["https://www.theblock.co/news/defi/2026-12-20-attacker-mints-two-septillion-fake-doge-on-doge-gay-bridge-walks-off-with-5-million-456245"]
triage_reason: "Concrete security breach with a specific protocol, an eye-catching mint figure, and a named source, though the $5M haul keeps it below frontier-shifti"
---

# Attacker mints septillions of fake DOGE on doge.gay bridge, walks off with $4.9 million

**Date:** 2026-12-22

An attacker made off with about **$4.9 million** on Sunday after minting roughly a septillion unbacked DOGE tokens on each of Ethereum and BNB Chain through an exploit of a third‑party Dogecoin bridge called **doge.gay**, according to The Block's analysis of on‑chain data.

A septillion is a one followed by 24 zeros. The attacker minted the first batch on Ethereum at **9:50:59 a.m. ET** and the second on BNB Chain six seconds later. Less than three minutes later, **100 billion** of the fake tokens were sold through UniswapX for **1,353.18 ETH**, worth about **$2.1 million**. The same wallet sold another **trillion** tokens on BNB Chain 38 seconds later for **1,846.66 BNB**, roughly **$835,000**. Pseudonymous X user **dealer.eth** flagged both sales Sunday morning, and security firm **Blockaid** later put the proceeds from the Ethereum sale alone at about **$2.08 million**.

---

## Valid signatures, which is the bad part

The bridge's token contract only creates new tokens when a request carries a signature from a wallet the bridge has approved as a minter. The attacker's requests carried valid signatures, meaning the attacker either held one of the bridge's signing keys or used another method to get the bridge's signing system to approve the mints. Neither option is good.

There is no indication the Dogecoin network itself was compromised; the exploit affected only the bridge's wrapped tokens.

---

## Real Dogecoin also left the bridge

Before the large mints, at **9:49 a.m. ET**, the attacker minted **100 million DOGE** on BNB Chain and sent it back to the bridge within a minute in five batches of **20 million**. At **9:55 a.m.**, wallets belonging to the bridge sent two payments of exactly **20 million DOGE** each to a newly created Dogecoin address.

The bridge's operator confirmed to The Block by email that those payments went to the attacker:
> "The attacker did steal some actual Doge," the operator said, adding that the attacker "attempted to drain the whole reserve and failed at that."

The operator said most of the bridge's Dogecoin was kept in offline wallets, limiting the total loss to about **$4.9 million**.

The stolen **40 million DOGE** sat untouched until **10:14 a.m.**, when it was moved to a second address. At **3:21 p.m.**, that address split the coins into two lots of about **20 million** each. One lot went to an address that blockchain‑analytics firm **Arkham** labels as belonging to instant exchange **ChangeNOW**, which forwarded the coins five minutes later to an unlabeled address that received the other lot directly.

The attacker's Ethereum and BNB Chain wallets still held all of their ETH and BNB as of **1:45 p.m.**.

---

## Bridge status and remediation

The operator said the bridge has been shut down and that the USDT, ETH and BNB taken from trading pools belonged almost entirely to the operator, not to users. Users who bridged Dogecoin before the hack can reach out to be repaid in real Dogecoin. "Investigations are ongoing," the operator added.

Around **6 p.m. ET** on Sunday, the bridge's wallets were emptied into a single address that now holds about **49.7 million DOGE**; the operator described this as moving the remaining funds into offline storage.

---

## Similar recent bridge attacks

The Block frames this as the latest in a recent spate of bridge attacks involving unbacked mints. Last month, an attacker minted quintillions of unbacked **ACE** through Fusionist's bridge and sold them for about **$2 million**, after which traders emptied the bridge of **$3.7 million** in real ACE. On Friday, a hacker netted **$4.5 million** from Gala Games' bridges.

---

**Sources**
- [The Block: Attacker mints two septillion fake DOGE on doge.gay bridge, walks off with $5 million](https://www.theblock.co/news/defi/2026-12-20-attacker-mints-two-septillion-fake-doge-on-doge-gay-bridge-walks-off-with-5-million-456245)
