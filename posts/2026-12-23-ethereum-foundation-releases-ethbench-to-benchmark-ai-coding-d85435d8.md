---
title: Ethereum Foundation releases EthBench to benchmark AI coding agents
date: 2026-12-23
topic: ai
story: ethereum-ai-upgrades
score: 7
candidate_id: d85435d8cb4c8b19
sources: ["https://www.theblock.co/news/ecosystems/2026-12-23-ethereum-foundation-tests-whether-ai-can-handle-networks-future-upgrades-456647"]
triage_reason: "Ethereum Foundation benchmarking 17 AI models across core clients sits exactly at the AI-crypto intersection with a named, primary source."
---

The Ethereum Foundation on Wednesday released EthBench, a research benchmark designed to measure how well AI coding agents handle custom changes to Ethereum's protocol, per [The Block's report](https://www.theblock.co/news/ecosystems/2026-12-23-ethereum-foundation-tests-whether-ai-can-handle-networks-future-upgrades-456647) on the Foundation's blog post.

The first release runs 17 widely used AI models against 195 custom protocol specifications across five clients. Geth, Reth and Nethermind cover execution. Prysm and Lighthouse cover consensus. The tasks span transaction execution, network consensus, and coordination between the two layers, split into 75 small, 75 medium and 45 large tasks.

## What counts as passing

EthBench includes 51,612 checks covering network state changes, communication between clients, performance, and multi-node operations. Producing code that compiles is not enough. An implementation has to clear the client's existing test suite plus every hidden check across the relevant components.

Two design choices stand out. First, the benchmark avoids historical Ethereum Improvement Proposals and previously published client changes, since those may already sit in models' training data. Second, the task specs and client code are public, but the verification tests are private. The Foundation says that is deliberate, so developers cannot train their models against the answers.

That second part is the one I keep coming back to. Every public coding benchmark eventually leaks into training runs, and the EF is essentially saying that out loud by building the anti-leak version from the start. Good instinct. The tradeoff is that private checks make independent verification harder, and nobody enjoys talking about that.

## What the Foundation says it is for

The Foundation frames benchmarks as serving two groups: people building on Ethereum who need to know how their tools hold up, and AI researchers who now get what it calls a "concrete, verifiable set of Ethereum problems" to measure models against. In an X post, the EF went further, describing evals as "a bridge to a new wave of talent."

That is a recruiting pitch wearing a lab coat. Not necessarily a bad thing, but worth naming for what it is.

One thing missing from the coverage: results. The Block's report does not name the 17 models or say how any of them scored. That is the number everyone actually wants, and it is not public yet.

## The timing is not subtle

The release lands about a week after Justin Drake said Foundation researchers had found a "much more devastating attack" on elliptic curve cryptography than a theoretical advance disclosed earlier this month. Separately, the Foundation is targeting the first quarter of 2027 for the Hegotá upgrade, which adds post-quantum account protections.

Read those together. Ethereum is preparing to swap out core cryptography at the same time it is measuring whether AI agents can implement protocol changes. If these agents get genuinely capable, the obvious application is exactly the kind of large, delicate upgrade work Hegotá represents. If they only get good at passing hidden checks, that is a different and less useful outcome. Code that clears a benchmark is not code you would bet a network on, and right now there is no public scorecard to tell us which situation we are in.

## Sources

- [The Block: Ethereum Foundation tests whether AI can handle the network's future upgrades](https://www.theblock.co/news/ecosystems/2026-12-23-ethereum-foundation-tests-whether-ai-can-handle-networks-future-upgrades-456647)
