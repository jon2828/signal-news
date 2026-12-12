---
title: Nano Banana 3 turns flat images into editable layers
date: 2026-12-09
topic: ai
story: nano-banana-3
score: 8
candidate_id: e57e32f7c1be4f9e
sources: ["https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/", "https://techcrunch.com/2026/12/08/googles-new-image-model-nano-banana-3-brings-non-destructive-editing-chops-with-support-for-layers/", "https://tldr.tech/ai/2026-12-09"]
triage_reason: "A frontier lab's new image model release, corroborated by three sources, is a frontier-shifting AI event."
---

Google released Nano Banana 3 on Tuesday, and the pitch this time is editing, not generation. The model can break a flat image into editable layers, isolate individual objects, and export files you can actually work with, per TechCrunch's coverage of the launch.

## What it does

The headline feature is layers. Nano Banana 3 can separate an image into multiple layers, generate transparent backgrounds, or pull a subject out into icons and stickers. Google says the model is better than its predecessors at telling objects apart, so you can select something by tapping, sketching, or prompting, then change its color or restyle its text without touching the rest of the image.

It also exports SVG files, which means text inside an image can be rewritten as vectors. Shadows adjust dynamically when you move or reshape an object. According to TLDR's summary, the model supports upscaling up to 8K.

This is the feature set of a photo editor, not a meme machine. TechCrunch frames the release as taking aim at the professional image editing market, and that framing fits.

## Where it lives

The distribution list is long. Nano Banana 3 is available in the Gemini app, Google Search, Google Antigravity, and Gemini Notebook. Ultra and Pro subscribers get it in Google Pics, Docs, and Slides. It is also in Flow, Google's creative tool, and through the Gemini API in AI Studio.

The part I find more interesting: it is shipping inside Adobe, Figma, Comfy, and Unreal Engine too. Google is not trying to pull professionals out of their existing tools. It is putting its model inside those tools and letting the distribution do the work. That is probably the right call, and it says something about how confident Google is that the model can compete on capability rather than lock-in.

Google also says it is building a redesigned editor inside the Gemini app to expose the model's full capabilities, with side-by-side version comparison and custom styles you can recall later by mentioning them by name.

## The numbers and the caveats

Users have generated more than 50 billion images with the Nano Banana models since the first version launched in August 2025, according to Google. That is a company number, so apply the usual discount, but even a discounted version of it is a lot of images.

Every image the new model generates carries a SynthID watermark. Good. If 50 billion is even close to true, provenance metadata is the minimum responsible move.

What we do not have yet is independent evaluation. Google's claims about better knowledge of real-world objects and improved style adherence are just claims until people who edit images for a living get their hands on it. The layer separation will either hold up on messy real photos or it will not, and that is the whole ballgame for the pro market Google is clearly aiming at.

I keep coming back to the name. This is a tool Google wants inside Figma and Unreal Engine, and it is called Nano Banana. Naming aside, layers are the right feature to build. Generation was the demo. Editing is the product.

## Sources

- [Google: Nano Banana 3 brings precise creative control to your images](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)
- [TechCrunch: Google's new image model Nano Banana 3 brings non-destructive editing chops with support for layers](https://techcrunch.com/2026/12/08/googles-new-image-model-nano-banana-3-brings-non-destructive-editing-chops-with-support-for-layers/)
- [TLDR AI: Nano Banana 3, Muse Ember 1.1, State of AI](https://tldr.tech/ai/2026-12-09)
