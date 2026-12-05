---
name: ai-video-prompt-engineering
description: Write structured prompts for AI video generation and image-to-video while preserving subject identity, motion intent, and visual continuity.
---
# AI Video Prompt Engineering

## Goal
Create controllable, unambiguous prompts without assuming a particular provider's syntax or capabilities.

## Prompt structure
1. **Subject:** identity, appearance, clothing, and important distinguishing details.
2. **Setting:** location, background, time, and atmosphere.
3. **Action:** one primary action, with a clear beginning and end.
4. **Composition:** shot size, angle, subject placement, and depth.
5. **Camera:** static, pan, tilt, tracking, or other motivated movement.
6. **Look:** lighting, palette, texture, and visual medium.
7. **Continuity:** details that must remain unchanged from reference material.
8. **Constraints:** unwanted artifacts or prohibited changes, phrased positively where possible.

## Workflow
- Read the storyboard and identify the purpose of the shot.
- Check the selected model's actual input and duration limits.
- Keep each shot focused on one principal action.
- Use supplied reference images only with permission.
- Generate a short test when useful, then refine the prompt based on observed output.
- Review the actual clip for identity drift, malformed motion, and scene continuity.

## Output
Provide a ready-to-use prompt, optional negative constraints if supported, reference guidance, expected duration/aspect ratio, and a short review checklist.

## Quality checks
Do not promise deterministic results. Do not combine contradictory camera instructions. Never claim a prompt guarantees identity or exact motion.
