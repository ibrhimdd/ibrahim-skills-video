---
name: ffmpeg-assembly
description: Assemble, trim, concatenate, crop, resize, mix audio, and burn subtitles into video files using the FFmpeg command-line tools.
---

# FFmpeg Assembly

## Workflow
1. Check availability with ffmpeg -version and inspect inputs with ffprobe.
2. Keep source files unchanged; write outputs to a separate folder.
3. Trim with accurate input/output timestamps and choose stream copy or re-encoding deliberately.
4. Concatenate clips only after checking compatible codecs, dimensions, frame rates, and time bases; normalize when needed.
5. For vertical 9:16 output, crop or scale intentionally and keep important content inside safe areas.
6. Add narration, music, and effects on separate inputs; control volume and map the intended audio streams.
7. Burn subtitles only when requested; check font availability, Arabic shaping, right-to-left order, and contrast.
8. Export with an appropriate video/audio codec and pixel format.
9. Inspect the final file with ffprobe and watch/listen to the complete export.

## Example: vertical H.264 export
~~~bash
ffmpeg -i input.mp4 -vf "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920" -c:v libx264 -pix_fmt yuv420p -c:a aac -movflags +faststart output-9x16.mp4
~~~

## Quality checks
- Verify duration, resolution, frame rate, audio streams, and subtitle timing.
- Do not overwrite source media.
- Confirm the installed FFmpeg build supports the required codecs and filters.

## References
- https://ffmpeg.org/documentation.html
- https://ffmpeg.org/ffmpeg-filters.html
