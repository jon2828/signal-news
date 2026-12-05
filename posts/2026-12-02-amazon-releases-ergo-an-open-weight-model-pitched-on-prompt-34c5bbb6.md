---
title: Amazon releases Ergo, an open-weight model pitched on prompt privacy
date: 2026-12-02
topic: ai
story: amazon-ergo-model
score: 7
candidate_id: 34c5bbb61c7db5c5
sources: ["https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/", "https://cointelegraph.com/news/amazon-enters-open-weight-ai-race-with-first-frontier-model-ergo?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound"]
triage_reason: "Major frontier lab (Amazon) releasing a first-of-its-kind open-weight model with strategic implications."
---

Amazon on Tuesday released Ergo, its first internally developed open-weight AI model, a 1.1 trillion-parameter system built for the long-horizon tasks AI agents grind through. Unveiled at the company's annual conference in Las Vegas, Ergo can be downloaded and run on an enterprise's own infrastructure or served through SGLang and vLLM, the standard tools for running open-weight models.

## The speed claims come with a catch

The headline numbers are fast. Amazon says Ergo generates more than 400 output tokens per second when served through Bedrock on its homegrown Trainium3 chip. Then there's turbo mode. Ron Diamant, AWS's chips vice president, told TechCrunch it reaches "2,200 output tokens per second," which he called "an insane speed."

Here's the catch. Those numbers live on Amazon's own silicon. Ergo is open-weight, so you can run it anywhere in theory, but it's been optimized for Amazon's chips and AI systems, and TechCrunch notes it's unclear how easy running it elsewhere will be at first. Open weights, closed performance story. If the best version of this model only exists inside AWS, the openness is partly a distribution strategy.

## The real product is distrust

The more interesting pitch is what Amazon calls "context exhaust," the prompts and data enterprises feed into models. Ergo's selling point is that a U.S.-made open-weight model lets companies keep that exhaust on their own infrastructure, away from proprietary model makers who might learn from it.

This fear didn't start with Amazon. Microsoft CEO Satya Nadella warned enterprises last summer not to trust proprietary model makers with their prompts, and Microsoft is building its own models on its own hardware too. The accusation is that model makers can't be fully trusted not to reuse what flows through their APIs, whether that's building competing products or sharing one company's ideas with other users.

I keep coming back to how convenient this is for the clouds. TechCrunch calls it "good marketing for the cloud providers" that want to sell their own AI services. But there's substance under the pitch. Enterprises genuinely have no way to monitor what a closed provider does with their prompts. That gap is real, and Amazon is driving a truck through it.

Diamant says customers want two things: prompt privacy and cost control. Ergo is positioned as a faster or cheaper-per-task alternative to the Claude and GPT models Amazon also sells on Bedrock. Diamant admits Amazon's own engineers still use Claude for some jobs and reach for Ergo when "time per task and cost per task" are what matter. That's an honest answer, and it tells you Ergo isn't being sold as the smartest model in the room.

## The American-made angle

Amazon is late to open weights. Meta publishes its Muse models, OpenAI released gpt-oss-120b and gpt-oss-20b in August 2025, and Google DeepMind has the Gemma family. Meanwhile Chinese labs like DeepSeek, Moonshot, and Alibaba are muscling into the market. Amazon claims Ergo's performance ranks among leading open-weight models, including China's Kimi K.3.1 Pro. Diamant's framing to Reuters was blunt: there's no American company "with the reputation of Amazon" offering an open-weight model, "so we decided to plug that hole."

The origin story is very Amazon. Ergo has been in development for about six months, after Senior Vice President Peter DeSantis took over a group combining AGI, chips, and quantum computing and forced the chip and model teams to work out of each other's offices once a week. Diamant says the collaboration turned up real problems, including that "model shapes are not ideal for the hardware." Co-designing the model and the silicon to cut costs, then passing the savings to customers, is the oldest play in Amazon's book.

Whether enterprises actually download Ergo or just rent it on Bedrock will tell us what "open-weight" really meant here.

## Sources

- [TechCrunch: Amazon releases its first open-weight model, Ergo, to protect enterprise 'exhaust'](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/)
- [Cointelegraph: Amazon enters open-weight AI race with first frontier model, Ergo](https://cointelegraph.com/news/amazon-enters-open-weight-ai-race-with-first-frontier-model-ergo)
