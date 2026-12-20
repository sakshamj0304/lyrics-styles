---
name: lyrics-styles
description: Library of 26 saved viral lyric-video styles (glitter stars, leaf shadow, cutout and flowers, duotone split, line-art couple, brat, curve lyrics, oil painting romance, neon road, desi carpet collage and more), researched on Pinterest and YouTube in Dec 2026. Lists the styles, recommends one for a song, and makes a lyric video in the chosen one from a song MP3 and its lyrics. Use when the user runs /lyrics-styles, names one of these styles or its number, asks which lyric styles are saved, or wants a trending lyric video look.
---

# Lyrics styles

The styles are in `references/styles.md`. Read it before answering or building.

The user writes Hinglish; answer the same way.

## Pick

- A number or name was given: use that style. Numbers are the ones in `styles.md`.
- "Which styles are saved": list number, name, best-for.
- A song but no style: recommend one for its mood, with two alternatives, and wait for the pick.
- A style that has its own skill (anime doodle, breakup chat, laal khat, night glow, red silhouette, red sun,
  split screen LDR, Spotify particle, vinyl scrapbook): use that skill instead.

## Know what is verified

The look of each style was read from a thumbnail; nobody watched the videos. The **Motion** lines are proposals,
not observations. Before the first build of a style, ask the user for the reference video or a screen recording,
or whether the proposed motion is fine. Save/view counts are from 20 Dec 2026 and go stale: do not quote them
as current.

## Inputs

Song MP3/WAV (30-60 s cut works), lyrics (one sung line per row, never corrected or re-split), aspect
(default 16:9; also offer 9:16), plus whatever the style's **Needs** line says. Ask for what is missing.

## Build

1. Output in `E:\Claude data\lyrics-styles\<style-slug>\<song-slug>\`, scratch in its `work\`. Never on C:.
   Never overwrite an existing folder without asking.
2. Word timings: forced alignment, never guessed. Reuse `../spotify-particle-lyrics/scripts/analyze_audio.py`
   and the Python environment described in `../spotify-particle-lyrics/SKILL.md`. If a word fails to align, say
   which line.
3. Draw on an HTML canvas with a deterministic `renderFrame(t)` (seeded noise only), capture frames in headless
   Chrome, encode with ffmpeg at 1920x1080 or 1080x1920, 30 fps. Use
   `../spotify-particle-lyrics/scripts/render.py` as the pattern. Copy scripts into `work\`; never edit that
   skill's own files.
4. Bundle OFL fonts locally. Hindi text needs a font that covers Devanagari; check that matras render.
5. Show 4-6 stills and get an OK before the full render.
6. Check the result: audio in sync at start, middle and end, no text cut off, every lyric line present.

## Rules

- Copy the style, not the pin: no creator's photo, artwork, logo or watermark.
- Photos and clips come from the user, or are drawn in code. Cutting out, recolouring and framing a photo is
  fine; do not alter a real person's face or body.
- Lyrics must stay readable: each line on screen until it has been sung, strong contrast.

## Add or finish a style

To add a style, append an entry to `styles.md` in the same format with the next number; never renumber. After a
build the user approves, record its final colours, fonts and motion in that entry and mark it **Built**.
