---
name: stickman-video-director
description: Create narrated, captioned stickman and illustrated videos from topics, articles, briefs, or scripts. Use for faceless YouTube videos, Shorts, Instagram Reels, TikTok, explainers, and short visual stories. Integrates the upstream Stickman Video Director project with an AI coding agent such as Codex or Claude Code.
---

# Stickman Video Director

## Purpose

Use the open-source **Stickman Video Director** project to turn a topic, article, or script into a planned and rendered animated video with visuals, narration, captions, music, and sound effects where the selected workflow and configured tools support them.

This repository contains an integration guide, not a copied or modified version of the upstream software. Always consult the upstream project's current instructions and license.

- Upstream: https://github.com/kaomei/stickman-video-director
- Upstream skill: https://github.com/kaomei/stickman-video-director/blob/main/skills/directing-stickman-videos/SKILL.md
- License: MIT (verify the current upstream LICENSE and retain notices when redistributing upstream code/assets)

## When to use

Use this skill when the user wants:
- A faceless stickman or illustrated explainer.
- A narrated story or educational video.
- A short-form vertical video for Reels, Shorts, or TikTok.
- A longer landscape video for YouTube.
- A repeatable script-to-video workflow with a consistent visual style.

Do not assume that every tool can automatically publish or render a finished video. Confirm the available agent, local runtime, media tools, and any external service costs.

## Important distinction: two production modes

The upstream project documents two approaches:

- **Model Engine (A):** develops the story, storyboard, and standalone prompts for video-generation models. Browser-assisted generation may be possible when the agent has authorized browser access and the chosen platform is supported. Video generation credits may cost extra.
- **Code Engine (B):** prepares visual assets and code-driven animation, then renders locally. It may avoid video-model credits, but still depends on local tools and may use image or voice-generation services with their own limits or costs.

Choose a mode based on the user's available tools and budget. Never promise that the workflow is completely free simply because the Skill is MIT-licensed.

## Workflow

### 1. Understand the brief
Collect the topic/script, target platform, language, duration, aspect ratio, audience, tone, and any required facts. Ask only for missing details that materially affect production.

### 2. Confirm the creative direction
Offer suitable visual styles from the upstream style picker. Confirm:
- Style and visual references
- Landscape (16:9) or portrait (9:16)
- Target runtime
- Narration language and voice preference
- Caption language and treatment
- Music and sound-effect direction

Do not invent a style ID. Use the current upstream style list.

### 3. Prepare the story
Create a concise hook, story outline, script, scene plan, and audio plan. Keep one central message and make each scene advance the story. Verify factual claims before scripting.

### 4. Produce a short proof
For a new style or workflow, create a short representative preview when practical. Check character consistency, readable captions, motion, pacing, voice pronunciation, music level, and sound effects. Get user approval before expensive or long generation unless the user has already authorized full production.

### 5. Render and review
Follow the selected style's current upstream production and acceptance instructions. Review the actual rendered video, not only prompts, still frames, or a successful render log. Check:
- Correct aspect ratio and safe areas
- Consistent characters and art direction
- Clear action and scene transitions
- Captions synchronized to speech and readable on a phone
- Narration clarity and balanced audio
- No missing, corrupted, or silent segments
- Runtime close to the requested duration

Repair failed sections and review the changed output again.

### 6. Prepare publishing assets
When requested, create platform-specific:
- Titles and descriptions
- Thumbnail concept
- Caption text and hashtags
- Cover frame
- Call to action

Do not claim a video is uploaded or published unless the user explicitly authorized that action and the platform confirms success.

## Codex / Claude Code handoff

When the upstream project is not installed, tell the coding agent to read its official installation instructions first:

```text
Please install and inspect the official Stickman Video Director skill:
https://github.com/kaomei/stickman-video-director

Read its SKILL.md and the setup instructions it references. Check the available local tools and explain which production modes and styles this environment can actually run. Do not start a paid generation or long render until I approve the plan and any expected costs.
```

After installation, the agent must follow the upstream Skill and the references for the selected style. Do not reproduce its large reference library in this repository; link to the source so updates and style-specific requirements remain authoritative.

## Instagram / short-form guidance

For Reels and other vertical formats:
- Prefer 9:16 composition and keep key action inside platform-safe areas.
- Make the opening visual understandable immediately.
- Use concise captions with strong contrast and phone-size legibility.
- Avoid placing important text at the extreme top or bottom where interface elements may cover it.
- Deliver a clean master without platform UI overlays.
- Prepare a separate cover frame and concise caption copy when requested.

The upstream project's style-specific portrait requirements take precedence over these general tips.

## Safety, rights, and transparency

- Use only media the user owns, has permission to use, or that is appropriately licensed.
- Check music, sound effects, fonts, and generated assets for their own license/attribution terms; the upstream MIT license does not automatically cover every bundled asset or third-party service.
- Do not imitate a living creator's exact distinctive style; describe broad visual attributes instead.
- Do not fabricate quotes, evidence, statistics, or endorsements.
- Clearly disclose external API usage, quotas, and costs before proceeding.
- Keep credentials and API keys out of prompts, source control, and rendered deliverables.

## Final delivery checklist

Provide:
1. The rendered video file or an honest explanation of what remains.
2. The script and scene plan when useful.
3. Aspect ratio and duration.
4. Voice, caption, and audio details.
5. Any external costs or limitations encountered.
6. Publishing copy only if requested.

A render completing successfully is not, by itself, proof of visual or audio quality.
