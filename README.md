# /viral: a Claude skill that plans short-form videos with evidence, not guesses

`/viral` helps Claude decide **which** short video to make (Reels, Shorts, TikTok), for **whom**, with **which hook**, and learn from the numbers after you post.
It plans and writes the script; you make the video with whatever tool you use.

What makes it different from "write me a viral hook":

- **Hooks come from research.** `playbook/hooks.md` lists hook principles with the study behind each one and how strong that proof is, plus popular "stats" with no traceable source that it refuses to quote.
- **It can't make things up.** No invented numbers, reviews or testimonials. If it doesn't know something about your audience, it writes it down as `ASSUMED:` so you can correct it.
- **3 hooks, scored, before anything gets made.** Each from a different principle, plus a punchline, a mid-video re-hook and a "would someone send this to a friend?" check. Nothing is made until you approve the brief.
- **On-screen text matches the voice.**
- **When a video flops, it finds the first problem, not every problem**, and suggests one fix to test as a trial reel.

No skill can promise a viral video, and this one says so. It raises the odds and learns from your own results.

## Install (Claude Code)

Copy this folder so the skill sits at:

```
~/.claude/skills/viral/SKILL.md
```

Then put the `playbook/` folder at the root of the project you work in (Claude reads and writes it there).

**claude.ai:** zip this folder and upload it under Settings → Capabilities → Skills. The skill then uses its own `playbook/`; claude.ai can't save files, so it shows your results and notes in the chat for you to keep.

## Use

```
/viral <brand> <goal>      plan a video, e.g. /viral bakery leads
/viral results             paste your insights; it logs them and diagnoses flops
/viral next <brand>        proposes the next 3 videos
```

The first time you plan for a brand, it copies `playbook/audiences/_template.md` to `<brand>.md` and fills it with you. Mark your own brand `Owner: ours` if you'd rather it assume than ask.

## Files

| File | What it holds |
|---|---|
| `SKILL.md` | The skill: three modes and the rules |
| `playbook/hooks.md` | Hook principles with sources and strength ratings |
| `playbook/formats.md` | 9 video formats with structure, length and when to use each |
| `playbook/audiences/_template.md` | The audience form, one copy per brand |
| `playbook/results.md` | Your results log and lessons (starts empty) |

## Credits

- The flop-diagnosis order (check originality, hook, middle, topic, shares, audio, caption, and stop at the first problem) is adapted from the `viral-instagram-reels` skill in Vyral Content's open-source [content-skills](https://github.com/vyralcontent/content-skills) pack (MIT).
- Research behind the hooks is cited in `playbook/hooks.md`.
