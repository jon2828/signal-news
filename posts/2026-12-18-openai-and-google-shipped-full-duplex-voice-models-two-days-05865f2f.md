---
title: OpenAI and Google shipped full-duplex voice models two days apart
date: 2026-12-18
topic: ai
story: gemini-live-duplex
score: 7
candidate_id: 05865f2fd7b53585
sources: ["https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/", "https://openai.com/index/introducing-gpt-live-1-2"]
triage_reason: "Significant frontier model release from Google introducing full-duplex video capabilities."
---

OpenAI recently introduced GPT‑Live‑1.2, a voice model that can capture audio, produce speech, and process your camera feed simultaneously. Google announced Gemini Live Duplex 1 a short time earlier, calling it a full‑duplex model that can process video, capture audio, and generate speech at the same time.

## What OpenAI shipped

GPT‑Live‑1.2 extends the full‑duplex audio architecture from GPT‑Live‑1 to video. The model continuously processes speech and video frames from your camera or shared phone screen, decides when to speak, and can delegate more complex reasoning tasks to OpenAI's frontier models. It is now the default voice model for Plus, Pro, Business, Enterprise users in ChatGPT, and includes live video and screen‑sharing on iOS and Android. For Free and Go users, the default voice model is GPT‑Live‑1.2 Quip.

The use‑case list OpenAI lists includes pointing the camera at furniture you're assembling for step‑by‑step guidance, translating street signs while traveling, and sharing your screen to get help filling out a form or navigating a new app. As the blog notes, the camera is only active when you turn on live video, keeping the interaction opt‑in.

**Numbers:**
- 15 new voices covering English (UK, India, Australia, Ireland), Egyptian Arabic, Mandarin Chinese, Spanish (Spain), and Turkish, bringing the total to 41 unique voices across 11 languages.
- 10 additional voices in the API, raising the total API voice count to 40.
- A new `speech_eagerness` parameter that lets developers adjust how quickly the model responds.

**Benchmarks:** OpenAI reports that GPT‑Live‑1.2 "scored higher than or tied every other model we evaluated on 4 out of 5 video benchmarks" and "scored higher than every other model on 4 out of 5 voice benchmarks."

## What Google shipped

Google's announcement is brief. It describes Gemini Live Duplex 1 as "our full‑duplex model that can see, listen, and talk at once," while Gemini Live 1 upgrades the production engine "for global scale." The post does not include benchmark results, a detailed feature list, or availability information.

## The yoga example

OpenAI's blog includes a speculative scenario: during an intensive yoga session, the model could react the moment your form in a specific pose starts to waver. This illustrates the proactive feedback capability that comes with a model that can watch and listen continuously, though the default remains opt‑in.

## Takeaway

Both companies are pushing the frontier of real‑time, multimodal AI. The key question is how the default interaction model will evolve, whether continuous listening and watching will remain strictly user‑initiated or become more automatic over time.

## Sources
- [Gemini Live 1 and Gemini Live Duplex 1 (Google)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/)
- [Introducing GPT‑Live‑1.2 (OpenAI)](https://openai.com/index/introducing-gpt-live-1-2)
