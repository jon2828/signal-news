---
title: Anthropic ships Opus 5.6 and Sonnet 5.6, with a pretraining ban attached
date: 2026-12-22
topic: ai
story: claude-5-6-release
score: 8
candidate_id: 945597f48594e545
sources: ["https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6", "https://techcrunch.com/2026/12/21/anthropic-releases-new-sonnet-and-opus-models-with-enhanced-3d-skills/", "https://simonwillison.net/2026/Dec/21/claude-5-6/"]
triage_reason: "Release of new frontier models from Anthropic is a major AI development."
---

Anthropic released Claude Opus 5.6 and Sonnet 5.6 on December 21, roughly three months after the 5.5 generation, at the same prices. The announcement claims big gains in coding, legal work, and visual reasoning, and Anthropic's own benchmark table puts Opus 5.6 ahead of GPT-6.3 Astra and Gemini 4 Neon in most categories. FrontierCode 2.0 Main: 57.6% for Opus at xhigh effort, versus 44.1% for Astra and 46.2% for Neon. Terminal-Bench 4.1: 73%.

Worth noting the caveats. These are self-reported numbers, and Gemini 4 Neon still beats Opus 5.6 on AutomationBench 1.5, 71% to 63%. The frontier is crowded and the gaps are small.

## The safeguard is the story

The more interesting news is what the models won't do. Anthropic has added safeguards covering biology, cybersecurity, cryptography, and a narrow slice of AI research: LLM pretraining. Requests in those areas get redirected to an earlier model. Anthropic says it held back Opus 5.6's general release to strengthen these protections, and admits the filters are conservative enough to block legitimate work.

The pretraining block is the one that matters. Anthropic co-founder Sam McCandlish framed it in a tweet as a defense against runaway recursive self-improvement. Models are getting good at finding "compute multipliers," he wrote, and he doesn't want Claude to "feed an intelligence explosion that humans can't control."

Simon Willison's read is less charitable. He points out that Anthropic's own research models carry no such limits, and calls it "pulling up the ladder behind them," ensuring outside researchers can't use Claude to catch up. I keep coming back to that detail. Anthropic gets the acceleration. You get a redirect to an older model.

The backlash has been quick. Willison reports that a source-available license called MITNC-1.0, short for "MIT + NO CLAUDE," is circulating and has apparently shown up in 11,000 repos already. Whether that number holds or it's a protest fad, the sentiment is real.

## 3D builds and mechs

The consumer-facing addition is 3D Builds, a new artifact type where Claude generates editable 3D models you can export to CAD software. TechCrunch reports that Unity Technologies used a prerelease Opus 5.6 to build a real-time model of its Montreal office, and floats the possibility that tools like this could eventually threaten companies like Autodesk. That remains to be seen, as they put it.

Willison, meanwhile, did what he always does: ran the model through his personal gauntlet. From a departure lounge at SFO, he got Opus 5.6 to research airport diagrams and animate the terminals standing up into a giant stomping mech, complete with a center-of-mass overlay, because he asked for credible physics. His "make the most AI-slop video you possibly can" prompt ran for 50 minutes at Max effort. The best detail: at one point Opus rendered its generated sound as an image so it could use vision to check whether the levels looked right. That's creative problem-solving, and also a little unsettling.

## The free tier and the calendar

Sonnet 5.6 is now the default model on Claude's free plan, which Willison believes makes it the best freely available model anywhere. Paid subscribers also get up to 2x usage limits from December 21 to January 3, a holiday sweetener that conveniently encourages everyone to spend their break benchmarking.

One more thing to watch. Willison notes that DeepSeek launched v3 on Christmas day 2024 and has a habit of holiday releases. If they repeat the trick, Anthropic's week at the top of its own benchmark table could be short. Nobody knows how that plays out.

## Sources

- [Anthropic: Opus 5.6 and Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
- [TechCrunch: Anthropic releases new Sonnet and Opus models with enhanced 3D skills](https://techcrunch.com/2026/12/21/anthropic-releases-new-sonnet-and-opus-models-with-enhanced-3d-skills/)
- [Simon Willison: Claude 5.6 Sonnet and Opus, provided Anthropic will let them work for you](https://simonwillison.net/2026/Dec/21/claude-5-6/)
