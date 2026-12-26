---
title: Coinbase's Christmas Day hack cost more than last quarter's operating income
date: 2026-12-26
topic: bitcoin
story: coinbase-christmas-hack
score: 8
candidate_id: 41a75fb43d1a0c97
sources: ["https://www.theblock.co/news/business/2026-12-26-coinbase-loses-86-million-more-than-last-quarters-operating-income-to-christmas-day-hack-onchain-data-457852"]
triage_reason: "Large confirmed-scale theft from a top exchange backed by onchain data, though single-source and partially inferential."
---

Coinbase confirmed on Christmas Day that attackers exploited a bug in how the exchange processed deposits and stole roughly $86 million, according to onchain data analyzed by The Block.

Chief security officer Jeff Lunglhofer called it "a small amount of our corporate cash" and said the hack had "no impact to customer funds." He said the bug is patched and Coinbase is pursuing the attackers, though a spokesperson declined to confirm the exact figure. The Block's analysis across Ethereum, Base, Arbitrum, and Optimism found 43 wallets withdrew about $81.4 million in USDC and $5 million in cbBTC, Coinbase's wrapped bitcoin token.

## A small amount of corporate cash

I keep coming back to that phrase. Eighty-six million dollars is more than Coinbase's operating income last quarter, which was $61.7 million. The company reported $719 million in net income for the quarter, but $715 million of that was a gain on its crypto investments. For the first nine months of the year, Coinbase posted a net loss of $34.9 million.

That framing does a lot of work. The loss is corporate cash rather than customer money, and Coinbase is a big company. But when a single bug costs more than your core business earned in a quarter, "small" is a choice of words, not a description.

## The rehearsals are the unsettling part

Pseudonymous onchain investigator r00k found that two wallets later used in the theft withdrew about $150,000 from Coinbase on Dec. 20 and $400,000 on Dec. 23. Coinbase has not said whether those withdrawals exploited the same bug.

The pattern r00k identified is mechanical. The attacker, likely running an automated script, withdrew 99% of an account's balance each time new credits of $380,000 to $400,000 appeared. When the credits stopped, the script took 99% of what was left, then 99% of that, until the account was empty. On Dec. 23, a wallet Etherscan labels "Coinbase Exploiter 23" received 396,005.71 USDC, then 3,959.96 USDC five minutes later. The Block found the Christmas withdrawals to all 43 wallets fit the same formula.

Analyst Delta Team said 32 of the 35 wallets it traced had received small withdrawals from Coinbase months earlier, starting with 2.176 USDC on Aug. 13. Whether those were tests of the bug is unclear.

If the wallets were seeded in August, someone may have known about this bug for months, rehearsed it twice in December, and picked Christmas morning to execute. That is patience, and it means the window to catch this was open for a long time.

## Where the money went

The attacker swapped most of the funds through CoW Protocol, a decentralized trading service, into ether and DAI. Those funds have not moved since the theft. Darcy Niu, a VP at security firm Salus, said his firm coordinated with Bybit to freeze about 604,095 USDC that attacker-linked wallets sent to the exchange. Bybit has not publicly confirmed the freeze.

Trading was thin over the holiday, but Hyperliquid's contract on Coinbase's stock price fell about 5% after the confirmation, compared with a 2% drop in bitcoin. Volume on the contract spiked to $30 million on Friday, about 12 times Thursday's figure.

## A $9 billion year

The theft comes two months after hackers took about $6.3 billion from Binance, the largest crypto hack on record. Chainalysis said Friday that the Coinbase theft brings total crypto stolen from exchanges and services in 2026 to nearly $9 billion, more than triple the 2025 total.

Customer funds are fine, apparently, and the bug is patched. What nobody at Coinbase has explained is how credits kept landing in an account while a script drained it 99% at a time, or how wallets funded back in August went unnoticed. Those answers matter more than the reassurance.

## Sources

- [The Block: Coinbase loses $86 million, more than last quarter's operating income, to Christmas Day hack: onchain data](https://www.theblock.co/news/business/2026-12-26-coinbase-loses-86-million-more-than-last-quarters-operating-income-to-christmas-day-hack-onchain-data-457852)
