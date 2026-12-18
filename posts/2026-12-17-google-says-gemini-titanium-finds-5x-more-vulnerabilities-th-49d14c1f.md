---
title: Google says Gemini Titanium finds 5x more vulnerabilities than rival models
date: 2026-12-17
topic: ai
story: gemini-titanium
score: 7
candidate_id: 49d14c1f92e54aec
sources: ["https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/", "https://tldr.tech/ai/2026-12-17"]
triage_reason: "A frontier-lab model release in cyber defense with two independent sources, squarely relevant to AI-security readers."
---

Google announced Gemini Titanium on December 16, a model built specifically for cyber defense, and it arrives with a big number attached: in tests on Chrome's code, it found 5x more verified vulnerabilities than competing models in its class, according to TLDR AI's summary of the announcement.

The [Google blog post](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) is by Raluca Ada Popa, a Distinguished Research Scientist at Google DeepMind, who describes Titanium as the company's "frontier cybersecurity model" with state-of-the-art performance for cyber defense. Google says it is already using the model internally and with outside security researchers.

## About that 5x

Two words in the claim do most of the work. "Verified" means the vulnerabilities were confirmed, not just flagged. That matters, because false positives are the tax every automated bug finder charges the humans who triage its output. "Chrome's code" means Google tested its own model on its own codebase, the one it knows better than anyone else on earth. That is a home game. It doesn't make the result fake, but the scorekeeper works for the team.

The summary doesn't name the competing models or say what "its class" covers. Google's post is where the methodology would live. Until someone outside the company runs Titanium against code Google didn't write, the multiplier is marketing.

## The timing is funny

The same edition of TLDR AI that carried the Titanium item also links to a 32-minute read titled "Lies, Damned Lies, and AI Benchmarks." The argument, per the newsletter's summary: public benchmarks have outsized influence on AI spending and on public perception of who is winning, researchers keep finding serious flaws in the popular ones, and there are real incentives for benchmarks to be intentionally misleading. The advice it lands on is blunt. Never rely on a single third-party benchmark score, especially when comparing models that are close in performance, and looking at the data yourself is the highest ROI activity in AI.

To be fair, the Chrome result is an internal test, not a public benchmark. The skepticism transfers anyway. A vendor grading its own homework is still a vendor grading its own homework.

## Everyone is buying bug finders

One more item from the same newsletter. Cognition is acquiring Zellic and V12. Zellic is known for a team of top competitive hackers and for crypto security work, with finds that include remote code execution bugs in Telegram and Signal. V12 grew out of Zellic's DARPA research and does autonomous vulnerability research. Cognition says it will power future services like Devin Security and Red Teaming.

Put the items together and the direction is clear enough: Google and Cognition both think automated vulnerability discovery is a near-term product, not a science project. I keep coming back to the word "defense," though. A model that finds real, verified bugs in shipped code is useful to whoever is holding it, and the same capability that patches Chrome can be pointed at software nobody is rushing to patch. Google is careful to frame Titanium as defense, and rolling it out through security researchers suggests they know how the other framing reads. Whether the 5x survives contact with code that isn't Chrome's, nobody outside Google knows yet.

## Sources

- [Advancing frontier cyber defense with Gemini Titanium (Google)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)
- [TLDR AI, December 17, 2026](https://tldr.tech/ai/2026-12-17)
