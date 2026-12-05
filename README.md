# Skills Video

A practical, tool-agnostic skill library for planning, creating, editing, and publishing video content — with workflows designed to be reusable alongside **Muse** and **Instagram**.

> This repository is an evolving toolkit. Each skill lives in its own folder and contains a `SKILL.md` with clear triggers, inputs, workflow, quality checks, and reusable outputs.

## Included skills

| Skill | Purpose |
|---|---|
| [Video Strategy](skills/video-strategy/SKILL.md) | Turn an idea into a clear audience, objective, format, and creative direction. |
| [Short-Form Scriptwriting](skills/short-form-scriptwriting/SKILL.md) | Write strong hooks, concise scripts, and calls to action for short videos. |
| [Storyboard & Shot Planning](skills/storyboard-shot-planning/SKILL.md) | Convert scripts into scenes, shots, and production instructions. |
| [AI Video Prompt Engineering](skills/ai-video-prompt-engineering/SKILL.md) | Create precise prompts for AI-generated video and maintain visual continuity. |
| [Editing & Pacing](skills/editing-and-pacing/SKILL.md) | Build a clear, engaging edit with intentional rhythm and transitions. |
| [Audio & Captions](skills/audio-and-captions/SKILL.md) | Plan voice, music, sound effects, subtitles, and accessibility. |
| [Social Video QA & Publishing](skills/social-video-qa-publishing/SKILL.md) | Check platform readiness and prepare Instagram publishing assets. |
| [Stickman Video Director](skills/stickman-video-director/SKILL.md) | Integrate an open-source script-to-stickman-video workflow with AI coding agents. |

## Suggested workflow

1. Start with **Video Strategy**.
2. Write the script and define the key message.
3. Build the storyboard and shot plan.
4. Generate or capture footage using the appropriate tools.
5. Edit for clarity, rhythm, and transitions.
6. Finish audio, captions, and platform checks.
7. Prepare the final publishing package for Instagram, YouTube, or TikTok.

Use only the steps that fit the project. A simple video does not need a heavyweight production process.

## External tools and integrations

- **Stickman Video Director:** https://github.com/kaomei/stickman-video-director
  - The integration guide in this repository links to the upstream Skill rather than copying its extensive style references and runtime.
  - The upstream project is MIT-licensed; external APIs, model credits, fonts, music, and bundled assets may have separate costs or licenses.

## Skill format

Each skill uses a standalone `SKILL.md` file. New skills should:
- State exactly when they should be used.
- Request only information needed to do the task.
- Give a repeatable, step-by-step workflow.
- Include quality checks and a useful output format.
- Avoid assuming access to a particular app or feature unless it is confirmed.

## Adding skills

Place each new skill in `skills/<skill-name>/SKILL.md`, then add it to the table above. Preserve existing skills; extend or refine them rather than replacing unrelated work.

## Language

The repository documentation is primarily English for portability. Skills should support Arabic and English deliverables when requested.
