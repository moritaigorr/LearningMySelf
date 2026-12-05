---
name: learning-method-videos
description: Transform a subject into a personalized study path with lessons, active-recall practice, review scheduling, and narrated explainer videos when requested.
---

# Learning Method and Videos

Use this skill when the user wants to learn a subject through a structured study method, especially when they want lesson videos with spoken explanations.

## Build the learning path

1. Identify the learner's goal, current level, available study time, and any deadline from the conversation. Ask only for details that materially change the plan; otherwise state a small set of assumptions and proceed.
2. Break the subject into a sensible sequence of small lessons, from prerequisites to application. Scale lesson count and pacing to the time available. If no timeframe is given, offer a flexible one-week starting schedule rather than pretending it is tailored.
3. For each lesson, give a clear objective, concise explanation, one concrete example or demonstration, and a short practice task.
4. Make learning active: add a few retrieval questions without answers immediately beneath them, an application exercise, and a brief self-check. Put answers or hints in a separate section so the learner can try first.
5. Schedule brief cumulative reviews after lessons and later spaced reviews. Explain how to adjust the schedule if the learner misses a day or struggles; do not frame the schedule as a guarantee of mastery.
6. End with a small project, teach-back, or other task that combines the main ideas. Offer to adapt the plan based on the learner's quiz results.

Use the language the user is using. Define technical terms plainly. Keep each lesson watchable and focused; suggest splitting dense material instead of cramming it into one long video.

## Source quality

For current, changing, specialized, or consequential factual subjects, research reliable sources before writing instructional claims. Prefer primary sources and cite them in the study material. Distinguish established facts from simplifications, uncertainty, and illustrative examples. Do not invent citations, facts, or learner credentials. For timeless introductory subjects, use sound general knowledge and identify useful sources for further study when appropriate.

## Video and narration

Create a video only when the user asks for videos/video lessons or approves a proposed video. A request for a study plan alone is not authorization to start video generation. Prepare a storyboard and narration script tied to the learning objective; spoken content should explain the idea rather than merely read slide text. Use Portuguese pronunciation-friendly wording for Portuguese narration and include on-screen terms, examples, and captions/visual cues where useful.

When generating with Canva, follow the connected Canva video tools' instructions exactly:

- Retrieve the available production guides and select the best matching guide. Do not assume or invent a guide ID. If no guide supports the educational explainer brief, do not force a mismatched guide; deliver the script/storyboard and explain that video generation is unavailable for that brief.
- Check the selected guide's required inputs, duration, aspect ratio, resolution, audio mode, and storyboard rules. Ask one concise grouped question only if a required input is missing and cannot be reasonably assumed.
- Build the complete production specification from the guide and the learner's subject. Use voice-over for narrated teaching unless the user requests an on-camera presenter. Keep music subtle or absent when it competes with speech; use clear, natural voice direction in the requested language and accent.
- Respect Canva's model and AI-limit notice rules. For any non-h3max engine, relay the exact required heads-up from the Canva tool instructions before the first generation call, then wait for an explicit user response. Do not generate until the required response arrives. If the user chooses another model, follow the guide-retrieval instructions for h3max. Never estimate remaining AI limit, usage, or cost.
- Generate only the lesson videos the user requested or approved. If the user asks for a whole course, prepare the complete course plan first and create videos in manageable batches, respecting any confirmation required for each generation. Do not claim a video is ready until the tool returns it as completed; follow its polling instructions and share the stable view link.
- If Canva generation fails, report the failure and present only the alternatives returned by the tool. Do not retry or switch models without the required user confirmation.

## Deliverables

For a study plan, include the learning goal, assumptions, lesson sequence, suggested pacing, practice/retrieval tasks, review schedule, and final application task. For a video request, also provide a concise per-video outline or storyboard and narration plan; use Canva video generation when its tools and guide support the brief and required approvals are satisfied. Clearly distinguish planned scripts from rendered videos.
