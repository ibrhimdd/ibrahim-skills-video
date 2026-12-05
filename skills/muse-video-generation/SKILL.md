---
name: muse-video-generation
description: Plan and create image or video requests with Meta Muse, then inspect the generated result. Use when a user asks for Muse Image, Muse Video, or a Muse-based creative workflow.
---

# Muse Video Generation

## Workflow
1. Confirm the requested output: image, video clip, or a sequence of clips.
2. Collect the subject, action, setting, visual direction, aspect ratio, duration, and spoken line when relevant.
3. Check the user's Muse account and current product availability; do not assume access to video generation.
4. Write a clear prompt describing subject, action, camera, lighting, style, and audio intent.
5. If using a third-party integration, identify it as third party and confirm its token, permissions, limits, and possible costs.
6. Generate a short test when practical; obtain approval before repeated or costly generation.
7. Inspect the actual output for visual consistency, motion, audio, and requested duration.
8. Deliver the asset and note any limitations or edits still needed.

## Constraints
- Do not claim Meta provides a public video-generation API unless current official documentation confirms it.
- The useapi integration documents 10-second clips with sound; treat this as a third-party integration capability, not a universal Muse guarantee.
- Do not expose account credentials or API tokens.
- Follow Meta's current product availability and content policies.

## References
- https://muse.ai/
- https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/
- https://github.com/useapi/muse-api
