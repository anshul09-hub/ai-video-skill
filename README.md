# AI video skill for Claude Code

A free Claude Code skill that makes AI videos that don't look like AI: brand ads, UGC ads, remakes of trending reels,
and videos with your own avatar or a new character. You say what you want in a few sentences. Claude starts from a real
reference ad, plans the shots, makes stills in Google Flow (Nano Banana), animates them with Omni 1.2 Flash, throws
out every frame a viewer would call fake, cuts the best seconds on the music and hands you the mp4.

Shown in this video: https://youtu.be/yDSoV5COvv8

## Install
Copy the `ai-video` folder into your skills folder:
- Claude Code: `~/.claude/skills/ai-video/`
- Any agent that reads skills: its skills folder.

Then type `/ai-video` and say what you want. On the first run Claude sets up what it needs by itself (the
browser it drives, ffmpeg, yt-dlp), opens Google Flow for you to sign in, and asks two or three quick questions.

## What you need
- Claude Code, or another agent that runs skills.
- A Google account with access to Google Flow. You sign in yourself; the skill never types passwords.
- Optional: a BytePlus account for free Seedance video credits.

## What's new (Dec 2026)
- Omni 1.2 Flash is the default video model, picked shot by shot, with real credit costs and a credit plan before
  any click.
- A "dismiss it first" table: the seven things that make viewers call an ad fake (place, person, acting, camera,
  physics, sound, text) and what to do about each.
- The replica method: start every ad from a real ad by a brand that pays for craft, copy its grammar, never its brand.
- Drafts at 360p, free upscale of the picks, variants that test the hook.
- Notes on how Kaye, who grew past a million Instagram followers with AI videos, thinks: format, childhood ideas, location sheets, fixing
  one flaw at a time.
- First-run setup installs the browser tools, ffmpeg and yt-dlp for you.

## What's inside
- `ai-video/SKILL.md`: the full workflow.
- `ai-video/references/`: how a top AI creator thinks, camera angles, shot types, camera moves, transitions and the
  many-angle "commercial cut".

MIT licence. Made by Anshul (YouTube: Anshul AI).
