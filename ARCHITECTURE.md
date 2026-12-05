# Gamebred crew: architecture (high level)

One owner, one coordinator, narrow lane bots, one approval queue. Bots read live systems through approved connectors. Nothing goes out before the owner's yes.

```mermaid
flowchart TD
    J[Jason, owner<br/>coaching on the floor] --> T[Todoist: Only Jason<br/>one approval queue]
    T -- tick or comment --> R[Coordinator<br/>decisions register]
    R --> A[Members]
    R --> M[Leads and ads]
    R --> Q[Plans and copy]
    Q --> QC[Quality checks<br/>one checklist]
    QC --> RU[Social: build and schedule]
    R --> S[Search checks]
    A --> MB[(Membr)]
    M --> G[(GoHighLevel)]
    RU --> SC[(Schedulers<br/>BulkPublish, GHL, Buffer)]
    RU --> D[Own machine<br/>heavy builds]
    R --> T
    SOP[(SOP library)] -. rules for .-> R
```

## Key design points
- **One approval queue.** Cards carry the full context, so I can decide from the card alone.
- **A decisions register.** A settled call is logged once and not asked again.
- **Quality checks between builders and me.** Every caption, clip, source, date and brand rule is checked before I see it.
- **Injection protection.** Only my own words in my chat are instructions.
- **Separation.** Planning in Grok Bot. Production and timers on my own machine. Servers only through a separate builder, with a yes for each action.
- **No member data in files.** Member and lead data stays in Membr and GoHighLevel.

Sources: the gym SOP for the AI crew operating model, and the written approval, injection-protection and quality-check rules, read 6 December 2026.
