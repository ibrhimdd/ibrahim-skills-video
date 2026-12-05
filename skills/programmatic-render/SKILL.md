---
name: programmatic-render
description: Generate and render videos through Gemini Omni API, React-based Remotion, Python MoviePy, or Shotstack's cloud JSON API.
---

# Programmatic Video Render

## Choose the renderer
- **Gemini Omni Flash:** AI-generated video with audio through the Gemini API; check current model availability, duration, pricing, and billing.
- **Remotion:** React and web technologies for code-driven compositions and repeatable rendering.
- **MoviePy:** Python editing, compositing, and audio/video processing.
- **Shotstack:** Cloud rendering from a JSON edit timeline through its REST API.

## Workflow
1. Choose the renderer based on whether the task needs AI generation, deterministic graphics, Python editing, or cloud rendering.
2. Read the current official setup, API, and license documentation.
3. Confirm runtime requirements, credentials, output format, and expected cost.
4. Build a minimal proof with one scene before scaling to a full production.
5. Keep assets, timing, aspect ratio, and audio tracks explicit and reproducible.
6. Render to a new output path; never overwrite source assets.
7. Inspect the actual rendered video and audio, not just the API response or successful exit code.
8. Record model/version, render settings, and any paid usage in the delivery notes.

## Notes
- Google announced Gemini Omni 1.2 Flash with 3–15 second video generation; verify API model IDs and current documentation before coding.
- Remotion has a special license; check whether the project qualifies for its free license or needs a company license.
- MoviePy requires Python 3.9+ and uses FFmpeg for media operations.
- Shotstack requires an API key; sandbox and production rendering have different limits and billing.

## References
- https://ai.google.dev/gemini-api/docs/video
- https://blog.google/innovation-and-ai/technology/developers-tools/introducing-gemini-omni-1-2-flash/
- https://github.com/remotion-dev/remotion
- https://www.remotion.dev/docs/license/pricing
- https://github.com/Zulko/moviepy
- https://shotstack.io/docs/api/
