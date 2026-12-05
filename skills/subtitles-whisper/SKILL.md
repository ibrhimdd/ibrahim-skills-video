---
name: subtitles-whisper
description: Transcribe speech with OpenAI Whisper and export or refine subtitle files such as SRT and VTT, including Arabic transcription.
---

# Whisper Subtitles

## Workflow
1. Install Whisper using the official instructions and install FFmpeg separately.
2. Identify the spoken language; set Arabic explicitly when the audio is Arabic.
3. Select a model based on accuracy, speed, and available hardware.
4. Transcribe the final approved audio, not an earlier audio draft.
5. Export SRT or VTT using Whisper's supported output options.
6. Review Arabic spelling, names, punctuation, dialect, and speaker changes manually.
7. Correct subtitle segmentation and timestamps; keep each caption readable on a phone.
8. If translation is requested, treat it as a separate translation task and review meaning against the source.
9. Test subtitle rendering with the target player or FFmpeg, especially Arabic shaping and right-to-left layout.

## Example
~~~bash
whisper voiceover.mp3 --language Arabic --model medium --output_format srt
~~~

## Constraints
Whisper is speech recognition, not a guarantee of perfect transcription or translation. Human review is required for names, numbers, dialect, and critical content.

## References
- https://github.com/openai/whisper
