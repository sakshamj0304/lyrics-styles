# lyrics-styles

A Claude Code skill: a library of 26 lyric-video styles, each with its look, colours, fonts, motion, what it needs and which songs it suits. Descriptions are in English; style names are in Hinglish.

The full list is in [references/styles.md](references/styles.md).

## Good to know

- These are **recipes**, not finished templates. None of the 26 has been built and marked as tested yet.
- The looks were read from Pinterest and YouTube thumbnails in December 2026. Colours and fonts are estimated by eye, and the motion is a proposal.
- Each style links to its reference pin or video. Those belong to their creators: copy the style, not the artwork.

## Install

Copy `SKILL.md` and `references/` to `~/.claude/skills/lyrics-styles/`, then run `/lyrics-styles 17` in Claude Code with a song and its lyrics.

`SKILL.md` was written for one Windows PC. Change these for yours:

- The output folder, `E:\Claude data\lyrics-styles\`.
- The helper scripts it reuses from a separate `spotify-particle-lyrics` skill, which is not in this repository. Without it, Claude has to write its own word-timing and rendering scripts.
