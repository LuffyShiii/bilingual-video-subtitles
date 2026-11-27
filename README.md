# Bilingual Video Subtitles

A Codex skill for adding or resynchronizing bilingual subtitles against actual spoken audio.

## Install

Copy the `bilingual-video-subtitles` folder into your Codex skills directory. Keep the `agents` and `references` folders beside `SKILL.md`.

## Use

Ask Codex to use `$bilingual-video-subtitles` and provide the video plus any transcript or manuscript. The skill uses the actual speech for subtitle timing and treats the manuscript as a text-correction reference.

The workflow does not assume a specific video aspect ratio or subtitle order; follow the request for each video.
