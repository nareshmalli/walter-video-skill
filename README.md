# Skills For Real Faceless Creators

**walter-video**: the Claude Code skill behind *The Retirement Bias — with Walter* (@WalterRetirement)

My agent skill that I use every week to make real YouTube videos, not AI slop.

Making a faceless channel that grows is hard. Tools like "AI video generators" and one-click script writers try to help by owning the whole process. But while doing so, they take away your control, copy what everyone else is making, and put wrong numbers in front of viewers who trust you with their money.

This skill is small, easy to adapt and built around one channel's SOP. It works with any model that runs in Claude Code. It's based on a real operating manual: one main content lane with suggested-first rules, a 13-step idea gate, audience listening (vidIQ comments + Reddit), an emotion map, a fixed script structure and a mandatory fact-check. It's also updated with lessons from real published videos. Hack around with it. Make it your own. Enjoy.

---

## Installation (30-second setup)

### 1. Get the skill

**Claude Code: personal (all your projects)**
```bash
git clone https://github.com/nareshmalli/walter-video-skill.git
mkdir -p ~/.claude/skills
cp -r walter-video-skill/walter-video ~/.claude/skills/
```

**Claude Code: one project only**
```bash
mkdir -p .claude/skills
cp -r walter-video-skill/walter-video .claude/skills/
```

**Any other agent:** copy `walter-video/SKILL.md` into wherever your agent reads instructions from. It's plain Markdown.

Updates are manual: `git pull`, then copy again. Pick one install location, because installing in both gives you the skill twice.

### 2. Make a channel folder and start

```bash
mkdir walter-channel && cd walter-channel
claude
```

Then run `/skills` to check `walter-video` is listed. If it isn't, run `/reload-skills`.

### 3. Bam, you're ready to go.

```
/walter-video idea
```

---

## Why This Skill Exists

I built this skill to fix the failure modes I kept hitting when I asked AI to "make me a YouTube video".

### #1: Nobody Searches For The Video I Made

> "An idea is scripted only when it passes all five checks."
>
> — Channel SOP v2.0, Idea gate

**The Problem.** The most common failure on a new channel is making videos nobody is looking for. AI is happy to brainstorm 50 ideas. Most of them have no search demand, or they sit in keywords so crowded a new channel can't rank.

**The Fix** is to start from proven demand, never from a blank page:

- `/walter-video idea` runs every topic through the idea gate: real search demand with competition ≤ 40, recent breakout videos (last 90 days, at least one from the last 30, still gaining views) at ≥ 3× their channel's baseline, and a bias, story and official rule that check out. Only ideas that pass go into the backlog.

It's the step I run most. It stops and waits for you to choose, because the topic is your call, not the agent's.

### #2: Viewers Leave Before The Good Part

> "Other channels explain the retirement rule. Walter shows why smart people break it, and how not to."
>
> — Channel SOP v2.0, Identity

**The Problem.** Ask an agent for a script and you get "In this video, let's dive in…" followed by ten generic tips. It sounds like every other faceless channel. And on a long video, most viewers leave before the payoff.

**The Fix** is a locked identity, a locked structure and a loop rhythm:

- One narrator voice (second person, "you"), one cast (Walter, June, Gary, Danny), one behavioural bias and one named trap per video.
- `/walter-video script` writes to a fixed beat sheet: cold open → myth → escalation → empathy break → temptation → "What would you do?" → Bias Reveal → caveats → close.
- Calm curiosity loops: one big loop paid off at the Bias Reveal, a re-hook or reward about every 30 seconds and a useful mini-payoff by 3:00. The script ends with a loop map you can check against your retention graph.
- A pre-voice checklist the script must pass before it's marked done. Word counts are measured, not guessed.

### #3: One Wrong Number Kills Trust

> "Every rule verified on IRS.gov, SSA.gov, Medicare.gov, CMS.gov, Fed SCF or BLS."
>
> — Channel SOP v2.0, Fact-check

**The Problem.** Retirement viewers act on what you tell them. Agents state last year's IRMAA bracket or the wrong RMD age with total confidence. And a typo on publish day ("$1 1 Million") looks just as careless.

**The Fix:**

- A mandatory fact-check before any voiceover. Every rule and number gets an official source URL, a retrieval date and its data year in `02-sources.md`. Anything that can't be verified is rewritten or cut, never left in.
- A blocking proofread before Publish. The title, description, thumbnail text and every on-screen number are printed exactly as typed and checked against the script.

### #4: My Channel Looks Like Everyone Else's

> "One locked voice and one locked Walter design keep every video recognisable."
>
> — Channel SOP v2.0, Voiceover and visuals

**The Problem.** AI image tools drift. Walter's face changes every scene, and thumbnails start looking like the competitors' mascots.

**The Fix:**

- `/walter-video flow` prefixes every Google Flow scene prompt with the locked Walter prompt, plans shot sizes and camera angles for every key moment, and the build puts every spoken number on screen.
- `/walter-video thumbnail` makes two A/B versions with one concept that shows the conflict, not just the subject. Walter is labelled "YOU", there are 2–4 words of text, and the mood is set by the story type.
- Hard "never use" rules keep Walter visually distinct from competitor mascots.

### #5: Publish And Forget

> "The thumbnail is the first thing to change when a video underperforms; the title stays."
>
> — Channel SOP v2.0, After publishing

**The Problem.** Most creators upload and move on, so the channel never learns.

**The Fix:** `/walter-video review` runs the 1-hour, 48-hour, day-7 and day-28 checks. It applies the **lane check** (3 videos in a row with 0 suggested views triggers a review) and **double-up** (a video over 3× the median gets a sequel within 14 days). Results are logged to `tracker.csv`.

---

## Summary

YouTube fundamentals matter more than ever in the AI age: real demand, a distinct identity, honest numbers and a feedback loop. This skill is my best effort at turning one channel's SOP into repeatable steps, with a human directing every one of them. Enjoy.

---

## Reference

One skill, thirteen modes (SOP v2.7). You call it as `/walter-video <mode> <topic>`. Claude can also pick it up on its own when you ask about a Walter video.

### Commands

| Command | What it does |
|---|---|
| `/walter-video idea` | Runs the idea gate on a topic, or makes gated ideas in the main lane (default 5), each with a ride target, and adds them to `backlog.md`. |
| `/walter-video pain <topic>` | Pain points, audience listening and an emotion map for a locked idea |
| `/walter-video outlier <topic>` | Teardown of the strongest outlier video for that idea |
| `/walter-video package <topic>` | Packaging lock: title + 2 alternates and thumbnails A/B, written **before** the script |
| `/walter-video script <topic>` | Script + loop map + official-source fact-check + pre-voice checklist |
| `/walter-video voice <topic>` | ElevenLabs v4 chunks with audio tags, plus the same chunks as plain text |
| `/walter-video route <topic>` | Asks one question: visuals in code only (FFmpeg, Remotion, three.js), or Google Flow plus code |
| `/walter-video flow <topic>` | Google Flow Agent instructions with all four characters locked, and one Agent message per voiceover chunk |
| `/walter-video build <topic>` | Directs and builds the finished video in code from your Drive folder of voiceovers, script chunks and Flow images: shot list, camera plan, sound and a quality check, after a 30-second preview. Also called `edit` |
| `/walter-video thumbnail <topic>` | Generate, score or redo the A/B thumbnails locked at `package` |
| `/walter-video metadata <topic>` | One packaging file: title and score, thumbnails, description with trust block, chapters, tags, playlist, pinned comment, end screen, posting schedule, SRT |
| `/walter-video review <title>` | Post-publish checks and next actions from your numbers, ending with a LESSONS line |
| `/walter-video full` | idea gate → pain points → outlier teardown → packaging lock → script → voice → route → flow → build → metadata → review. Stops for your approval after the idea gate and after the script |

Add `step` to `full` to stop after every stage, or `auto to <stage>` to run straight through to that stage. Every mode reads `channel-state.md` first and ends with a self-audit line (`Audit: n fixes`).

### What's new in v2.7

- **An expert role for every step**, each with a pass bar, from trend strategist to film director. The fact-checker can overrule every other role.
- **Recent breakouts first:** fresh videos that are still gaining views lead the research. Older hits are backup proof only.
- **A directed build:** 12 shot types, a camera plan for each story beat, and a quality check on the rendered file.
- **Competitor lessons (Dec 2026):** start from a visible habit, open on a small everyday scene, and test a large-Walter thumbnail as version B.

### What it writes

Each video gets its own folder: `videos/YYYY-MM-DD-<slug>/`

| File | Use it for |
|---|---|
| `00-brief.md` | Ride target, bias, trap, keyword, idea-gate results |
| `00-pain-points.md` | Audience pain points, the gap, where they go in the script |
| `00-outlier.md` | Teardown of the strongest outlier |
| `01-script.md` | The full script with on-screen notes, checklist and loop map |
| `01-voiceover.txt` | Paste into ElevenLabs v4, one chunk at a time |
| `01-script-chunks.txt` | The same chunks without tags, for the build and subtitles |
| `02-sources.md` | Proof for every rule and number |
| `03-flow-prompts.md` | Google Flow Agent instructions and one message per chunk |
| `03-shotlist.csv` | Shot sizes, angles, moves and sound cues for the build |
| `04-thumbnails.md` | Locked title + alternates, thumbnail versions A and B |
| `05-metadata.md` | Everything you paste into YouTube Studio |
| `captions.srt` | Captions timed to the recorded voiceover |
| `render/final.mp4` | The finished video |

Plus, in the channel root: `channel-state.md` (video number, averages, last bias, real links, lessons), `backlog.md` (gated ideas) and `tracker.csv` (every published video).

### Works best with

- **Claude Code** on a paid Claude plan
- **vidIQ MCP**: optional. Without it, the skill asks you to paste the numbers and never makes them up.
- **ElevenLabs** for voice and **Google Flow** for stickman visuals. The skill writes the direction; you do the generating. Claude then builds the video in code with **FFmpeg**, **Remotion** and **three.js**, with files handed over through a **Google Drive** folder.

### Make it your own

Running a different channel? Fork it and edit these sections of `walter-video/SKILL.md`:

1. **Identity**: promise, viewer, narrator, cast, tone, payoff line
2. **Main lane**: your own lane, title formats and suggested-first rules
3. **Bias and trap banks**: your niche's recurring themes
4. **Locked character prompt**: your mascot's look
5. **Fact-check sources**: the official sites your niche relies on

---

⚠️ For education and entertainment only. Videos made with this skill are not financial, tax, legal or investment advice. A human directs every step: the skill drafts, you decide.

## License

MIT. See [LICENSE](LICENSE).
