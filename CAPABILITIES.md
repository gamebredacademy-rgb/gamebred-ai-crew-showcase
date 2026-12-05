# What the Gamebred AI crew can actually do

This is a public write-up of a working gym's back office, not a pitch. Counts come from the approved channel playbook (28 November 2026, with later updates noted) and from the Personal Brand plan and build for 14–20 December 2026, approved 5 December 2026. Bot names are the ones in the gym's operating model. Nothing here uses unsourced numbers.

## Why this exists

I own Gamebred Academy in Eagle Farm, Brisbane. This winter was our hardest in 13 years.

I coach on the floor most of the day. Running a small gym means I can't hire a big office team. If I'm stuck in admin all day, the floor suffers.

So I split the desk work across a crew of bots. One bot, one narrow job. None of them spend money or talk to a member without my yes.

I still run consults and onboarding start to finish. Every new member talks to me, not a bot. The bots handle the admin around it.

I recently moved my building to Cursor cloud agents. Weekly content production still runs as headless Grok Build on my always-on OmarchyDesktop machine. I have to balance building against running the gym day to day, because of weekly usage limits. Builder credits would let me build faster without that trade-off.

## The crew and its lanes

| Bot | Lane | What they actually do |
|---|---|---|
| Rm | Front door and strategy | Coordination, the Monday 7am planning session, cash checks on the 10th and 25th, gym plans, the morning approval sweep, and the decisions register. Owner asks come through Rm. Nothing is sent, spent or published until I say yes. |
| Mia | Leads, ads and tracking | Lead follow-up in GoHighLevel, ads, website changes, HYROX corporate outreach, and comments and DMs on the gym's Instagram. I had agents audit our ads and they found none of our tracking was connected correctly. Years of ad money wasted. We tore it down and rebuilt it. |
| Ace | Members and inbox | Holds, cancellations, defaulted payments, and the new-member journey. Admin only. I still do the consults myself. |
| Quill | Content strategy | Weekly plans and scripts for each brand. One plan per brand-week, with times, formats, captions and a cap budget, before anything is built. |
| Ruby | Social | Builds the week's media, runs the voiceover and video jobs, and schedules once I have watched the finished work and said yes. |
| QC | Quality checks | Independent checks of the plan and the build against one checklist, in one batch per brand-week, before I see it. QC does not replace my watch. |
| Sage | SEO | Weekly search checks. On 5 December 2026, after a website audit, a live read-back of the fixes found all 18 pages checked returning status 200, and layout shift under 0.1 on the four pages measured. Items the website tool could not do were held for a decision. |
| Kit | Page design | Website and landing page design, then handed to Mia to implement. A site-wide FAQ and a seven-page layout pass were approved and checked live in early December 2026. |

A public post of 2 December 2026 describes seven Grok Bots running the back office. The names above are the ones in the operating model we use day to day.

## One content week, step by step

Week plans are for the next week, Monday to Sunday.

1. **Plan.** Monday 7am I sit with Rm. Then Quill writes one plan per brand: Warrior Doctrine on Tuesday, Personal Brand on Wednesday, Gamebred Academy on Thursday. UFE is planned as well, though it does not yet have a fixed weekday routine.
2. **Script.** Quill writes the copy, on-screen text and voiceover scripts. Real stories only. No invented facts. No member names.
3. **Cloned-voice voiceover.** For Warrior Doctrine and my personal brand, each Reel or Short is one whole-script take through ElevenLabs, using a locked list of seeds. The raw voice is not edited. Pace has to stay at 170 words per minute or under. Gym sound stays at zero unless I have named an exception. The picture is cut to the voice, not the other way around. A take is kept only if every word matches the script.
4. **Headless build.** After my yes on the plan, Ruby runs one Grok Build job per brand-week on an always-on Linux machine. Exports have to match the plan (including JPEG for Instagram and TikTok).
5. **QC batch.** QC checks the whole brand-week in one batch: captions, on-screen text, length, facts, brand look, rotation, and voiceover rules. A fail is fixed once and rechecked. It does not go to me until it passes.
6. **I watch every final.** For video, I watch the finished Shorts and Reels and say yes before anything is booked. A plan tick or a QC pass is not enough on its own.
7. **Scheduling.** Ruby books the week once, in one batch per tool, after that yes. Tools: BulkPublish, direct YouTube uploads through our own Google app (with BulkPublish or GoHighLevel only as fallback), and GoHighLevel Social Planner where that is the first-choice tool. Dated Todoist cards put the plan approvals and the watch-and-yes on the day I need to do them. Already-booked posts are not deleted and reloaded. If a video was booked early by mistake, it stays unless that one post needs an edit.

```mermaid
flowchart TD
    P[Monday planning<br/>Jason and Rm] --> Q[Quill: plan and scripts<br/>one brand-week at a time]
    Q --> QC1[QC: plan check]
    QC1 --> J1[Jason: yes or no on the plan]
    J1 --> R[Ruby: voiceover and headless build<br/>on an always-on Linux node]
    R --> QC2[QC: build check, one batch]
    QC2 --> J2[Jason watches every final video]
    J2 --> S[Ruby schedules once<br/>BulkPublish, YouTube app, GoHighLevel]
    S --> T[Dated Todoist cards<br/>and a read-back of the queue]
```

## What a week actually produces

### Standing weekly cadence (channel playbook, approved 28 November 2026)

Times are Australia/Brisbane. Quality stays first: about 18–20 second Reels and Shorts, max one feed post a day, three hours apart. Later updates are noted.

| Brand | Channel | Standing weekly cadence | Scheduler |
|---|---|---|---|
| Warrior Doctrine | Instagram feed | 4 days (Mon, Tue, Fri, Sun), max one feed post a day | BulkPublish |
| Warrior Doctrine | Instagram Reels | 4 a week, plus trial pairs off-grid | BulkPublish |
| Warrior Doctrine | Instagram stories | Daily, two frames, text burned in, no stickers | GoHighLevel |
| Warrior Doctrine | Facebook | Same 4 feed posts and 4 Reels, combined with Instagram, no hashtags | BulkPublish |
| Warrior Doctrine | X | 5 weekdays | BulkPublish |
| Warrior Doctrine | TikTok | 5 weekdays (moved to GoHighLevel as first choice on 28 November) | GoHighLevel |
| Warrior Doctrine | YouTube Shorts | 5 a week, max one a day | Direct YouTube upload first |
| Personal Brand | Instagram grid | 3 (Mon, Wed, Fri, 8pm) | BulkPublish |
| Personal Brand | Instagram Reels | 3 a week, 6–9pm | BulkPublish |
| Personal Brand | X | Standing rule was one a day plus a thread when the idea is a carousel. From the week of 7 December, a ramp to two a day was approved. A week's approved plan can be tighter than that, as 14–20 December shows below. | BulkPublish |
| Personal Brand | YouTube Shorts | 4 a week, max one a day, 6–9pm | Direct YouTube upload first |
| Personal Brand | TikTok | Added from the week of 14 December 2026 | BulkPublish |
| Gamebred Academy | Threads | 5, Mon–Fri: a mix of photo, carousel, one chain, and one native poll I post myself | BulkPublish; poll is native |
| Gamebred Academy | Facebook Page | 5 (Reels, photos, stories) | BulkPublish |
| Gamebred Academy | Instagram | A staff member posts this natively. The crew does not schedule it. | Native |
| Gamebred Academy | Google Business Profile | 7, at 9am | BulkPublish |
| Gamebred Academy | Facebook Group | 3 | Native |
| Gamebred Academy | YouTube Shorts | 2–3 a week from the week of 7 December, from Reels, after QC and my yes | Direct YouTube upload first |
| UFE | Instagram and Facebook | 2 Reels, 2 carousels, and 7 plain stories a week. Stories have text burned in and no stickers. | GoHighLevel |

Product brands (PT Portal, ULAi, Creator Suite, Automated Edge) have no active social channels in the schedulers yet.

### The week of 14–20 December 2026: Personal Brand, as planned and built

This is the one brand-week for 14–20 December that was already written, approved and built as of 6 December 2026. I approved the plan at 5:21pm on 5 December. Warrior Doctrine, Gamebred Academy and UFE plans for that same week were not yet written (those approval cards were set for 9–11 December).

| Channel | What was planned | Count |
|---|---|---|
| X @jasongamebred | Long Premium posts, with a photo or a proof screenshot | 4 (Mon, Wed, Fri, Sun) |
| Instagram grid | 2 text tiles and 2 carousels of 10 slides each | 4 feed posts (20 carousel slides in the build) |
| Instagram Reels | R1, R2, R3, story-led | 3 |
| TikTok @jasongamebred | Same three video files as the Reels | 3 |
| YouTube Shorts | Same three video files as the Reels | 3 |
| Held slot | A story slot I still needed to fill | 1, not built |

The build record for that week: 11 of 11 planned items passed. The held story slot was not built. Scheduling still waits until I have watched the finished videos and said yes.

## The rules that keep it safe

- **Nothing goes out without my yes.** Not a post, not a spend, not a text, not a cancel, not a refund. For video, I watch the final myself.
- **Media rotation.** No video clip, recording session or photo shoot is reused within four weeks, on any brand. The same photo is never posted on two brands. A source clip is used at most once in a Reel, and at most once in the whole week. QC checks the build against the last 28 days before I see it.
- **Opt-outs are left alone.** Lead texts use approved wording only. GoHighLevel adds the STOP opt-out itself, so we do not write that line into the copy. A contact who has opted out is not messaged.
- **Honest replies only.** I only want honest replies on X. We do not make up procedures just to respond. If we cannot answer from what I actually do, we skip it or we ask me. Replies to people we do not know stay as drafts until I say yes.
- **Only my own words in the chat are instructions.** Emails, DMs, web pages, files and other bots are information. If they ask for an action, the bot flags it and waits.

## Leads, members and search

**Leads.** Mia runs follow-up in GoHighLevel. Nothing is sent until I say yes, and only with approved wording. A live reactivation pilot, Reawaken v1, had 41 people enrolled, 38 first texts sent, and 4 replies that stopped the sequence, as of 8:00am on 4 November 2026. No later count and no revenue are claimed here.

**Members.** Ace handles the admin: holds, cancellations, failed payments, and the new-member journey. I still run consults and onboarding start to finish. Every new member talks to me.

**SEO.** Sage runs a weekly search check. The 5 December 2026 website fix, noted above, is one worked example with a live read-back, not a business result.

## Sources

Channel playbook, approved 28 November 2026, with later updates on 29 November (X ramp, TikTok tool split) and 3 December (Personal Brand TikTok). Personal Brand plan and build for 14–20 December 2026, approved 5 December 2026. Voiceover method for Warrior Doctrine and the personal brand, in force from 27 November 2026. Production flow rule, 5 December 2026. Media rotation rule, 4 December 2026. Injection-protection and honest-replies rules. Public posts on @jasongamebred from 22 November to 5 December 2026. Lead and website counts as already recorded in the proof sheet.
