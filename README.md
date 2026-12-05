# Gamebred: running a gym on a crew of AI bots

Public showcase. Written 6 December 2026, Australia/Brisbane. The crew runs every day at a working gym. It is not a finished product.

Status words used below:

- **Built**: it runs today and has been used for real work.
- **In progress**: built or approved, waiting on a step from me or on a date.
- **Planned**: written in a plan only.

## Why I am building this

I own Gamebred Academy in Eagle Farm, Brisbane. This winter was our hardest in 13 years.

I coach on the floor most of the day. Running a small gym means I can't hire a big office team. If I'm stuck in admin all day, the floor suffers.

So I split the desk work across a crew of bots. One bot, one narrow job. None of them spend money or talk to a member without my yes.

I still run consults and onboarding start to finish. Every new member talks to me, not a bot. The bots handle the admin around it.

The bots used to ask me about everything, even things I'd already said yes to. So I split it. Owner calls wait for my yes. I read them between classes, on one page.

A mistake caught as a draft costs nothing. Caught after it's live, it costs trust. I only want honest replies. We don't make up procedures just to respond.

AI doesn't coach a class or hold a pad. It just keeps the back office moving while I'm on the mat.

## Who it is for, and the problem

It is for a small gym owner who is also the head coach. The owner is the bottleneck. Leads need follow-up, members need admin, ads and the website need care, and content has to go out on a dozen channels. All of it competes with coaching.

The crew takes the desk work and brings back one clear question at a time. The owner keeps every decision that matters.

## The scope in one table

| Job at the gym | What the crew does | Status |
|---|---|---|
| Decisions | One approval queue for the owner. Each card has the context, the options, a recommendation and what a tick does. | Built |
| Leads | Follow-up through GoHighLevel, with approved wording only | Built |
| Ads and tracking | An audit found none of our tracking was connected correctly. It was torn down and rebuilt. | Built |
| Members | Holds, cancellations, failed payments and the new-member journey, as admin only | Built |
| Content | Weekly plans, scripts, cloned-voice voiceover, builds, quality checks, scheduling | Built |
| Website and search | Weekly search checks, page design, fixes | Built |
| Money checks | Cash checks on the 10th and 25th, and the gym plans | Built |
| Consults | I run them myself. There is no bot for this and none is planned. | Owner only |

## The full feature list

| Feature | What it does | Status |
|---|---|---|
| Rm, front door and strategy | Coordination, the Monday 7am planning session, money checks, the morning approval sweep, the decisions register | Built |
| Mia, leads, ads and tracking | Lead follow-up, ads, website changes, corporate HYROX outreach, comments and DMs on the gym's Instagram | Built |
| Ace, members and inbox | Holds, cancellations, defaulted payments, new-member journey | Built |
| Quill, content strategy | One plan per brand per week, with times, formats, captions and a cap budget | Built |
| Ruby, social | Builds the week's media, runs voiceover and video jobs, schedules after my yes | Built |
| QC, quality checks | One checklist, one batch per brand-week, before I see the work | Built |
| Sage, SEO | Weekly search checks and fix verification | Built |
| Kit, page design | Website and landing page design, handed over for implementation | Built |
| Approval queue | One Todoist project. A tick means yes to what the card says. | Built |
| Decisions register | A settled call is logged once and not asked again | Built |
| SOP library | 24 written procedures in 7 sections. A v1.0 working draft from 3 December 2026. | Built |
| Injection protection | Only my own words in my chat are instructions. Emails, web pages, files and other bots are information. | Built |
| Weekly content line | Plan, script, voiceover, build, quality check, my watch, schedule | Built |
| Media rotation | No clip, session or shoot reused within four weeks, and no photo on two brands | Built |
| Lead reactivation pilot | Reawaken v1: 41 enrolled, 38 first texts, 4 replies that stopped the sequence, as of 8:00am on 4 November 2026 | Built |
| Website fix check | After a 5 December fix, a live read-back found 18 of 18 pages returning status 200 and layout shift under 0.1 on four pages | Built |
| Personal Brand week of 14 to 20 December | Plan approved 5 December. 11 of 11 planned items passed the build. Waiting on my watch and yes before scheduling. | In progress |
| Warrior Doctrine, Academy and UFE plans for 14 to 20 December | Approval cards set for 9 to 11 December | In progress |
| X ramp for the personal brand | From the week of 7 December | In progress |
| Academy YouTube Shorts, two to three a week | From the week of 7 December | In progress |
| Personal TikTok | From the week of 14 December | Planned |
| Other brands' social channels | Product brands have no active social channels yet | Planned |

## How it works

One content week, step by step. The detail and the numbers are in [CAPABILITIES.md](CAPABILITIES.md).

1. **Plan.** Monday 7am I sit with Rm. Quill then writes one plan per brand.
2. **Script.** Real stories only. No invented facts. No member names.
3. **Voiceover.** One whole-script take of my cloned voice for Warrior Doctrine and my personal brand. Pace at 170 words a minute or under. I keep a locked list of settings so the voice stays the same.
4. **Build.** After my yes on the plan, Ruby runs one headless Grok Build job per brand-week on an always-on Linux machine.
5. **Quality check.** QC checks the whole week in one batch. A fail is fixed once and rechecked.
6. **I watch every final.** A plan tick or a QC pass is not enough for video.
7. **Schedule.** Ruby books the week once, through BulkPublish, a direct YouTube route on our own Google app, or GoHighLevel.

And one decision, step by step:

1. A bot never asks me in chat. It sends one complete request to Rm.
2. Rm writes one card: what it is, why now, the options, a recommendation, and what a tick does.
3. I tick it, or comment with my answer or changes.
4. The next morning's sweep logs it and tells the owning bot.

## Tech stack and architecture

- **Coordinator and planning:** Grok Bot.
- **Heavy builds:** headless Grok Build on my own always-on Linux machine, so each bot stays light.
- **Leads and automations:** GoHighLevel. 87 workflows, 39 published and 48 draft, counted on 6 December 2026.
- **Memberships:** Membr.
- **Scheduling:** BulkPublish, GoHighLevel Social Planner, a direct YouTube route, and Buffer.
- **Voice:** ElevenLabs cloned voice.
- **Approvals:** Todoist. 27 open cards on 6 December 2026.
- **Procedures:** a Git-tracked SOP library.
- **Activity record:** 489 sign-on, sign-off and handoff events in the crew log between 20 November and 5 December 2026. The log covers the wider crew, not only the gym lanes.
- **Decisions:** 155 dated decisions logged between 21 November and 5 December 2026.
- **Servers:** touched only by a separate builder, with my yes for each action.

```mermaid
flowchart TD
    J[Jason, owner<br/>coaching on the floor] --> T[Todoist: Only Jason<br/>one approval queue]
    T -- tick or comment --> R[Rm: coordinator<br/>decisions register]
    R --> A[Ace: members]
    R --> M[Mia: leads and ads]
    R --> Q[Quill: plans and copy]
    Q --> QC[QC: one checklist]
    QC --> RU[Ruby: build and schedule]
    R --> S[Sage: search]
    R --> K[Kit: page design]
    A --> MB[(Membr)]
    M --> G[(GoHighLevel)]
    RU --> SC[(Schedulers)]
    RU --> D[Own machine<br/>headless Grok Build]
    SOP[(SOP library)] -. rules for .-> R
```

## What makes it different

- It is a working gym, not a demo. Every number here comes from a dated source.
- One bot has one narrow job. Nothing spends or sends without my yes.
- A mistake is caught as a draft, before it costs trust.
- I still run every consult myself. The bots do the admin around it.
- It is honest about its gaps. There are 137 open confirmation items in the SOP library, and they are tracked, not hidden.

## Roadmap

1. **This week:** my watch and yes on the 14 to 20 December Personal Brand videos, then scheduling.
2. **9 to 11 December:** approvals for the other brands' plans for that week.
3. **From 7 December:** the X ramp and Academy YouTube Shorts.
4. **From 14 December:** personal TikTok.
5. **Ongoing:** close the open confirmation items, and keep the SOP library current.

## Where Grok fits

- **Planning and decisions** run on Grok Bot. My public post of 2 December 2026 says seven Grok Bots run the back office.
- **Builds:** I recently moved my building to Cursor cloud agents. Weekly content production still runs as headless Grok Build on my always-on OmarchyDesktop machine. Which model each headless job uses is not stated here.
- **The constraint:** I have to balance building against running the gym day to day, because of weekly usage limits. Builder credits would let me build faster without that trade-off. Grok Bot still handles planning and decisions, so each bot stays light.

Profile: https://github.com/gamebredacademy-rgb
