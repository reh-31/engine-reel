---
name: viral
description: Use when the user wants a short-form video (Instagram Reel, Short, TikTok) that should reach new people or bring customers, leads or sales for a brand; when they ask which video to make next or what's working; when they add a video type or audience notes to the playbook; or when they paste video insights (views, watch time, shares, comments, DMs) to learn from. Use for "/viral".
---

# /viral: the playbook decides what to make

`/viral` decides **which** video to make, for **whom**, with **which hook**, and learns from what happened after posting. It plans and writes; you (or your video tool) make the video.
Its memory is the `playbook/` folder. The user writes in it; so do you.
Look for `playbook/` in the user's project first. If there isn't one, use the `playbook/` inside this skill's own folder. If you can't save files (for example on claude.ai), show the updated rows and notes in your reply so the user can keep them.

| File | Holds | Who writes |
|---|---|---|
| `playbook/formats.md` | Video types: what each is good for, its structure, its score | User adds types; you update scores |
| `playbook/audiences/<brand>.md` | Who the customers are, their words, pains, behaviour, offer, CTA, banned claims | User; you add what you learn |
| `playbook/hooks.md` | What makes hooks work, with the research behind each principle and how strong it is | You add evidence only with a source |
| `playbook/results.md` | One row per posted video with its numbers, then Lessons | You add rows; user pastes numbers |

No guarantee of virality exists. The playbook raises the odds and the results log makes each video better than the last. Say so once if the user expects a promise.

## Mode 1: plan a video (`/viral <brand> <goal>`, e.g. `/viral bakery leads`)

1. **Read** `playbook/audiences/<brand>.md`, `playbook/formats.md`, `playbook/hooks.md`, and the Lessons in `playbook/results.md`.
   No audience file: copy `playbook/audiences/_template.md` to `<brand>.md` first. Then fill every gap (empty field or `TO FILL`) by the file's **Owner** line:
   - **Owner: ours** (the user's own product or brand): don't stop to ask. Make a reasonable assumption for each missing field, write it into the file marked `ASSUMED:`, and list every assumption at the top of the brief so the user can correct it.
   - **Owner: client** (or no Owner line): ask the user for the fields marked REQUIRED, in one message.
   Assumptions cover the audience, their pains and behaviour, tone, length and CTA. They never cover facts a viewer would take as true: customer counts, results, prices, testimonials, quotes from real people. Those stay out of the video until real ones exist.
2. **One problem, one promise.** From the audience file's pains, objections and Learned notes (real ones first; for Owner: ours, `ASSUMED:` ones too, named as assumed in the brief), score the candidates 1-10 on how often it happens, how strongly they feel it, and how easily a 30 s video can show it. Take the single highest. Write the **promise**: one sentence saying what the viewer gets by watching ("you'll see why your weekend orders go wrong"). The whole video serves that one problem; other problems become other videos.
3. **Choose the format.** Goal decides the shortlist (each format lists the goals it serves). Then:
   - a format with good results for this brand wins;
   - every 4th or 5th video for a brand, pick one untried or low-data format (explore), and say that it's a test;
   - a reference video from the user overrides the choice: copy its structure (shot count, hook, pacing, where the cuts fall), never its content.
4. **Write 3 hooks** in the audience's own words (their pains and phrases from the audience file), each built on a **different principle from `hooks.md`**, at least 2 of them from its Proven table. Name the principle next to each hook. The on-screen text shows the spoken words. Each hook passes: concrete (names the topic; no "you won't believe…"), no fear framing, under 2 s, understandable with sound off.
   The script also carries **one punchline**: a short line worth quoting, that sums up the video. It's the line people send.
   A video over 20 s also carries a **re-hook** near the middle: a line that opens a new question or new stakes before the first one is answered. Over 30 s, two. Mark it in the script.
   Then the **send test**: would a viewer DM this video to a friend? If not, add the laugh, the surprise or the relatable moment before going on (Instagram says sends per reach matter most for reaching new people).
5. **Score before showing.** Rate 1-10: hook, clarity (one problem, said simply), specificity, send-ability, CTA. Anything under 7: fix it now and re-score. Show the scores in the brief.
6. **Brief for approval.** Show the user, in this order: the problem and promise, format and why (one line, citing a result or lesson if one exists), the 3 hooks with your pick, the scene-by-scene script (what is said = what is on screen, plus what is shown) with the punchline and re-hook marked, the CTA, the run length, the scores. Wait for approval or edits.
7. **Make** the video with whatever tool the user has. Every scene's background shows what its line is about. Check before calling it done: 9:16, the length in the brief, text readable and clear of the top and bottom of the screen (the app's buttons sit there), voice understandable, music under the voice, the first 2 seconds would stop a scroll.
8. **Package.** A caption whose first line carries the one ask (matching the audience file's CTA) and the search words a customer would type, plus any credit a music or image licence needs. Also: **cover text** (3-5 words, readable as a grid thumbnail), a **pinned comment** that answers the obvious question or repeats the keyword ask, and **one alternative ending** (a different CTA or punchline) to post as a trial.
9. **Log** a new row in `playbook/results.md` with date, brand, name, format, hook used, its principle, and `posted?` in the numbers columns. Offer the other 2 hooks as variants to post as trial reels.

## Mode 2: learn (`/viral results` or the user pastes insights)

1. Fill the video's row: views, skip rate (% who swiped away in the first 3 s, if insights show it), 3-second hold %, average watch %, shares, saves, comments, follows, DMs/leads. A number the user doesn't have is written `n/a`, never guessed.
2. Compare with the brand's other rows (not with other brands, and not with "good" numbers from the internet: audiences differ).
   **A video far below the brand's usual: diagnose it.** Walk these in order and stop at the first one the numbers explain. Fixing the ending is wasted if the hook lost everyone.
   0. **Account Status.** Ask the user to check Account Status in Instagram settings. Reposted, unedited content can be kept out of recommendations.
   1. **Originality.** Is it original, or close to something already posted?
   2. **Hook.** High skip rate or low hold: the first 3 s failed.
   3. **Middle.** Good hold, then the retention graph drops: no re-hook, or a slow scene.
   4. **Topic.** Watched but few saves or follows: the one problem or promise wasn't clear.
   5. **Shares.** Watched but not sent: it fails the send test.
   6. **Audio.** Voice unclear, music too loud, or no sound hook.
   7. **Caption.** The first line doesn't match the video, or there's no single ask.
   Give **one** fix, with the numbers that point to it, and offer it as a recut to post as a **trial reel** (shown to non-followers first; a new cut, not the same file). Read the trial against earlier trials after 24 h: share to everyone, wait, or recut. If every step looks healthy, say so: one weak video is not a reason to change the format.
3. Write a dated Lesson in `results.md` only when a pattern repeats in 2+ videos, or one video is far above/below the rest. A lesson is one line: what, evidence (names), what to do next time. Lessons about hook principles also note whether the numbers agree with `hooks.md` for this brand.
4. Update the format's **Score** line in `formats.md` (videos made, best result, verdict: keep / test more / drop for this brand).
5. Add anything new you learned about the audience (a comment that names a pain, the words they use) to their audience file under **Learned**.

## Mode 3: next video (`/viral next <brand>`)

Read the three files and propose the next 3 videos: one proven format, one variation of the best performer, one test. One line each with the reason.

## Rules

- **Customers over views.** For a business, a video with fewer views but more DMs/leads wins. Rank results by the brand's goal metric in their audience file.
- **Evidence only.** Never quote a stat from the ❌ list in `hooks.md`, and add new hook advice there only with a source and a strength rating.
- **Assumed is not proven.** An `ASSUMED:` line is a guess to test, never a claim in the video. When results or real customers confirm or contradict it, replace it with the real fact and drop the mark.
- **Real only.** Never fake testimonials, customer counts, reviews, results or prices. Proof in a video comes from the audience file's Proof section or from the user.
- **Text matches voice.** What's on screen says what's spoken. When they differ, viewers feel something is off.
- **Copy structure, never content** of other people's videos (footage, music, faces, words).
- **Licences:** stock and music cleared for commercial use, credited when needed. No identifiable real people from stock.
- **The user posts.** Never post anything.
