---
title: Bitcoin miners are losing hashrate to a hijacking attack, Braiins warns
date: 2026-11-25
topic: bitcoin
story: braiins-mining-attack
score: 8
candidate_id: 676a93d5845b1c5d
sources: ["https://www.theblock.co/news/ecosystems/2026-11-25-bitcoin-miners-hit-hashrate-hijacking-attack-exploiting-unencrypted-connections-446723"]
triage_reason: "Duplicate of recent coverage regarding the same Braiins mining attack incident."
---

An attacker is hijacking Bitcoin miners' compute power and stealing their mining rewards by exploiting unencrypted connections, according to a warning from Braiins reported by The Block.

## What Braiins is saying

The summary is short and the details are shorter. Braiins says an attacker is "redirecting miners' compute power to steal bitcoin mining rewards." The vector, per The Block's report, is unencrypted connections. That is the whole of what's public right now. No figure for how much hashrate is affected. No named victims. No word on how long it's been running or who might be behind it.

I'd rather give you a short post that says what's known than a long one that pretends otherwise.

## How the attack works

The mechanics, as described, are not exotic. A mining rig does work and submits it over a network connection. If that connection is unencrypted, someone positioned to intercept the traffic can tamper with it, pointing the rig's work at a destination the attacker controls. The machine keeps hashing. The power bill stays the same. The rewards land somewhere else.

From the miner's side, everything can look normal. The rigs are on, the fans are spinning, the dashboard shows activity. The only symptom is payouts that don't match the work, and depending on how the theft is paced, that could take a while to notice. That last part is my inference, not something Braiins has said, but it fits the shape of the attack as described.

## The embarrassing part

It's 2026. The fact that enough mining traffic still moves over unencrypted connections to make this worth an attacker's time is the real story here. The fix is not mysterious. Encrypt the connection between the miner and wherever its work goes, and this entire category of attack dies. Braiins' warning exists because that apparently hasn't happened widely enough.

If you mine, the practical takeaway is simple: check whether your rigs' connection is encrypted. If it isn't, you are trusting everyone sitting between you and the other end not to rewrite your traffic. This attacker, whoever they are, is demonstrating why that's a bad bet.

## What we don't know

Almost everything that would make this a bigger story. The scale of the theft, how long it's been running, who's responsible. Braiins has warned, The Block has carried the warning, and that's where the public record stops for now.

If Braiins publishes numbers or a technical writeup, this is worth a follow-up. Until then, treat it as what it is: a real warning about a real attack, short on specifics.

## Sources

- [Bitcoin miners hit by hashrate hijacking attack exploiting unencrypted connections (The Block)](https://www.theblock.co/news/ecosystems/2026-11-25-bitcoin-miners-hit-hashrate-hijacking-attack-exploiting-unencrypted-connections-446723)
