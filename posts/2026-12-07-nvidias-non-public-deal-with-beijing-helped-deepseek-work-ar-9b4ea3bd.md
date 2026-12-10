---
title: Nvidia's non-public deal with Beijing helped DeepSeek work around chip export controls
date: 2026-12-07
topic: ai
story: nvidia-china-deal
score: 7
candidate_id: 9b4ea3bd6d90950a
sources: ["https://techcrunch.com/2026/12/07/nvidias-secret-deal-with-beijing-regulators-helped-chinese-ai-labs-catch-up/"]
triage_reason: "Reported secret Nvidia-Beijing arrangement and DeepSeek's use of covered technology is significant, sourced AI-industry news with geopolitical and mar"
---

A nonpublic agreement between Nvidia and Chinese regulators is attracting new scrutiny this week, after reporting connected it to possible export-control violations and to DeepSeek's ability to train a frontier AI model on hardware the U.S. had deliberately weakened.

Grilled by lawmakers last week, Nvidia CEO Jensen Huang insisted the arrangement wasn't a secret. His preferred phrase: a "non-public agreement." I keep turning that line over. It is the kind of distinction that sounds clever in a boardroom and damning in a hearing room.

## The deal

In 2019, Nvidia moved to acquire Mellanox, an Israeli firm whose InfiniBand gear provides the ultrafast connections between GPU servers, in a $6.9 billion deal. China's antitrust regulators would only approve the purchase with several nonpublic conditions attached. One said Mellanox's critical technology could not be moved to the United States, where American regulators might be able to block its export abroad.

Read that again. Beijing's condition for approving an American company's acquisition was that the technology stay out of Washington's reach. Nvidia agreed.

The company says it did nothing wrong. Spokesperson Chris Martin told TechCrunch the acquisition accelerated development of new technologies for U.S. customers, and that supporting Mellanox's roadmap and its Israel offices "was the plan all along and benefitted America."

## The workaround

Fast forward to 2024. DeepSeek, a Chinese lab building a rival to ChatGPT, released its V3 model at a reported training cost of just under $6 million. Andrej Karpathy called it a "frontier-grade LLM trained on a joke of a budget."

The budget was a joke partly because of the hardware. DeepSeek trained on Nvidia's H800, an export-approved version of the H100 with slower communication links between chips. Even those cut-down chips were restricted from export to China in 2023. American labs at the time were mostly running full H100s.

The H800's weakness was bandwidth. DeepSeek's own report on V3 describes the fix: each node carried "eight 400G InfiniBand (IB) CX7 NICs" to compensate for the GPU-to-GPU bandwidth deficit. InfiniBand is Mellanox technology, the same technology Beijing insisted stay beyond the reach of U.S. export rules. CBS News first reported the connection.

This is the part I find genuinely impressive and kind of galling. Washington restricted the chips. DeepSeek's engineers rebuilt the network around the restriction. The rules squeezed the silicon and left the plumbing wide open, and a Chinese lab noticed.

## The other holes

The Mellanox condition may not even be the biggest gap in the export regime. Until last month, Chinese labs could access the most advanced U.S. chips remotely, in data centers built around Southeast Asia, particularly in Malaysia. TechCrunch also cites reports that advanced Nvidia GPUs have been diverted from apparently legitimate buyers into Chinese data centers, and an analysis published last month that found most frontier open-weight Chinese models carried signatures consistent with at least some training on Nvidia's advanced GB200 chips.

How much of DeepSeek's efficiency came from Mellanox's networking versus plain good engineering, the reporting does not settle. Probably both. What seems clear is the pattern: every time Washington closes a door, a window shows up in the reporting a year later. Controlling a supply chain this determined to route around you may require controlling the whole stack, from the silicon to the data centers renting it out by the hour. Nobody has figured out how to do that.

## Sources

- [TechCrunch: Nvidia's secret deal with Beijing regulators helped Chinese AI labs catch up](https://techcrunch.com/2026/12/07/nvidias-secret-deal-with-beijing-regulators-helped-chinese-ai-labs-catch-up/)
