---
title: OpenAI's Skydive is a much faster computer-use agent for the Mac
date: 2026-12-14
topic: ai
story: openai-skydive
score: 7
candidate_id: 250fe17bbcbb989e
sources: ["https://openai.com/index/meet-skydive", "https://openai.com/index/meet-skydive/"]
triage_reason: "A new OpenAI agent product that lets ChatGPT operate a Mac in real time is a notable frontier-lab release, corroborated by two sources."
---

[OpenAI has launched Skydive](https://openai.com/index/meet-skydive), a computer-use agent built into the ChatGPT desktop app for macOS that it says runs more than 10× faster than its existing computer-use feature. You talk or type, it clicks and types its way through your apps while you watch.

## What it does

Skydive sees your screen and operates your desktop. You can give feedback or change direction mid-task, and OpenAI says it will often start on the first step while you are still describing the full request. It can also draw on an overlay above your screen, circling where to click in a photo-editing tool, for instance, or replying with on-screen text instead of voice for faster back-and-forth.

The rollout is limited. Pro users get it today, but not in the European Economic Area, the UK, or Switzerland. Business Premium users get it globally. Windows is "soon," per OpenAI. Mac only for now.

## The speed claims

The headline numbers come from OpenAI's own testing, so apply the usual discount. Response time, measured as how fast the model sees new information and clicks based on it, is 17× faster on the Default tier and 26× faster on the Fastest tier compared to the same model (GPT-6.1 Terra) in the existing computer-use feature.

On OSWorld 2.1, a benchmark of tasks in desktop software, Skydive averaged about 2 minutes per task versus 11 minutes for the previous setup, a bit over 5× faster, with similar accuracy. OpenAI also notes the reported median human time on these tasks is 1.6 hours.

That last comparison is the one I keep coming back to. Two minutes against 1.6 hours sounds absurd until you remember these are benchmark tasks with defined success criteria, not your actual messy work. Still, even with a heavy discount, the gap is large.

## How they got the speed

The old approach was a loop: take a screenshot, send it to the model, act, take another screenshot to see what happened. Skydive instead streams a live video feed of the entire desktop to the model continuously, even while actions are running. Voice goes straight in as a stream of audio tokens. OpenAI says the images, video, and audio from the Skydive app are never stored or retained.

One side effect worth noting: the model now has a sense of time passing, which matters for anything involving waiting or loading states.

## The catch: your allowance

Skydive pulls from your existing ChatGPT and Codex usage limits while it acts and while it listens. If you spent your entire allowance on it, [here is what you get](https://openai.com/index/meet-skydive):

- Pro 100: 5 hours/week
- Pro 200: 10 hours/week
- Pro 500 (Default): 25 hours/week
- Pro 500 (Fastest): 2.7 hours/week
- Business Premium: 5 hours/week

Read that Fastest number again. The top tier, run at maximum speed, gets you 2.7 hours a week. Speed burns allowance roughly nine times faster than Default. This is a very impressive feature with a meter running.

## My take

The honest summary: accuracy didn't move, speed did. OpenAI rebuilt the plumbing, live video instead of screenshots and a reworked inference stack, and the result is an agent that behaves less like a batch job and more like someone sitting next to you. The overlay tricks, circling buttons and annotating apps, are a genuinely new interaction surface.

What I don't know yet is how it fails. OpenAI says it redesigned its safety systems because Skydive acts so quickly, but the announcement is thin on what that means in practice. An agent reacting 26× faster on your real desktop is a different risk profile than a slow one, and the main mitigation on offer is literal: an on-screen stop button, or hitting escape twice.

The screenshot loop is dead. What replaces it is now a question of trust, and nobody knows how that plays out.

## Sources

- [Meet Skydive, OpenAI](https://openai.com/index/meet-skydive)
