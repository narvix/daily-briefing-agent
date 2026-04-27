# Daily Briefing Agent

A scheduled LLM agent that delivers a single, well-typeset email every morning. It reads today's calendar and yesterday's mail across multiple Gmail accounts, classifies the inbox by importance, drops the noise, renders an HTML briefing, sends it to me, and commits it to a private archive.

It is one prompt. There is no Python, no Node, no orchestration code — the engineering lives in the prompt design, the multi-source MCP wiring, and an inline-CSS HTML template tuned for legibility and visual hierarchy.

I built it because I receive mail across two accounts (university and personal), and triage was eating the first thirty minutes of every day. It runs at 8:00 am local time. I wake up to one email instead of fifty.

![Sample briefing output](samples/briefing.png)

> Sample output. All senders, classes, and contents above are fabricated for illustration.

## Architecture

```
                  ┌────────────────────────────────────┐
                  │   Scheduled remote agent (8am ET)  │
                  │       Claude Opus 4.7 in cloud     │
                  └─────────────────┬──────────────────┘
                                    │
        ┌───────────────────────────┼─────────────────────────────┐
        │                           │                             │
        ▼                           ▼                             ▼
 ┌──────────────┐           ┌──────────────┐             ┌──────────────────┐
 │ Google Cal   │           │   Gmail #1   │             │   Gmail #2       │
 │   (today)    │           │  native MCP  │             │  Composio MCP    │
 └──────┬───────┘           └──────┬───────┘             └────────┬─────────┘
        │                          │                              │
        └──────────────┬───────────┴──────────────────────────────┘
                       ▼
              ┌──────────────────┐
              │  classify, rank, │
              │  render HTML     │
              └────────┬─────────┘
                       │
            ┌──────────┴──────────┐
            ▼                     ▼
    ┌───────────────┐     ┌────────────────────┐
    │  Email send   │     │  git commit + push │
    │  (HTML body)  │     │  YYYY/MM/DD.html   │
    └───────────────┘     └────────────────────┘
```

The two-Gmail split is forced by a real constraint: the native claude.ai Gmail connector is one-account-per-user. To read from a second Gmail without disconnecting the first, I route the second through Composio's tool-router pattern, which addresses multiple Gmail accounts by alias. Most off-the-shelf "AI inbox" demos handwave this. The agent has to fan out across two different MCP transports and merge results before classification.

## What lives in this repo

| File | Purpose |
|---|---|
| [`prompt.md`](prompt.md) | The full agent prompt, parameterized with `{{PLACEHOLDERS}}`. This is the entire program. |
| [`spec.md`](spec.md) | Design spec — what it does, why each decision was made, what's deliberately out of scope. |
| [`routine-config.example.json`](routine-config.example.json) | Example `RemoteTrigger` payload for scheduling on Anthropic's cloud. |
| [`samples/briefing.html`](samples/briefing.html) | A fully fabricated sample briefing — open in a browser to see the rendered output. |
| [`samples/briefing.png`](samples/briefing.png) | Screenshot of the above, embedded at the top of this README. |

## Design decisions worth explaining

### Why a routine, not a script
Two reasons. First, the work is inherently classification — deciding what counts as "action required" versus "noise" — and that's exactly what an LLM is for. Hand-coded rules would either over-filter (drop the package notice from the dorm) or under-filter (let through every "Spring Sale" subject line). Second, treating the agent as a *scheduled prompt* rather than a script collapses the entire orchestration layer into something I can edit in a text file. There is no deployment, no container, no cron daemon to babysit.

### Why HTML, not plain text
Two visual cues do most of the work in the briefing — left-border color (red = action required) and the `Today` / `Tomorrow` deadline badges. Both are dead in plain text. Inline CSS is ugly to write but trivially supported by every Gmail client. The aesthetic — parchment background, serifs, restrained palette — is deliberate: I want this email to feel like something I want to read, not a SaaS digest.

### Why the calendar comes first, the email second
Calendar is *forward-looking* (today's deadlines, today's classes) and email is *reverse-looking* (yesterday's incoming). The deadlines I haven't met yet are higher-priority than the requests I haven't answered yet. The earlier version of this agent reversed the order; I switched it after a week and the briefing became materially more useful.

### Why dual-write delivery (email + archive)
Email is the channel I'll actually read. The git archive exists because (a) I want a searchable record of what I've been triaging — useful when a professor asks "did you see the email I sent two weeks ago?", (b) it lets me iterate on classification quality by reviewing past briefings, and (c) the two writes are independent: if email fails, I still have the archive; if git push fails, I still have the email. The agent's error handling is built around this independence — see `spec.md`.

### Why classification is hand-written, not learned
I considered keeping a set of training examples and few-shotting, but the rules I actually want are easier to *write* than to *demonstrate*: "package notices from the dorm are always Tier 1," "forum-thread notifications from the LMS are always filtered out," "professors writing to me directly is Tier 1, professors writing to the whole class is Tier 3." These are crisp policies, not fuzzy patterns. The prompt encodes them as explicit rules, with the LLM doing the actual matching.

## Configuration surface

The prompt template parameterizes everything that's personal:

- `{{RECIPIENT_CONTEXT}}` — 1–3 sentences about who you are; helps the agent classify (e.g. distinguish your advisor from a vendor)
- `{{PRIMARY_EMAIL}}`, `{{SECONDARY_EMAIL}}`, `{{DELIVERY_EMAIL}}` — accounts to read from and send to
- `{{TIMEZONE}}` — for "today" and "yesterday" date math
- `{{TIER_1_PINNED_CATEGORY}}` — the one thing that always goes to the top (for me, dorm package notices; for you, perhaps payment alerts or oncall pages)
- `{{INSTITUTION_SPECIFIC_FILTERS}}` — your one-off noise sources to drop entirely
- `{{COMPOSIO_ACCOUNT_ALIAS}}` — only if you're using Composio for the second Gmail

The full list and example fill-ins are in `prompt.md` itself.

## Running it yourself

You'll need:

- A Claude account that supports scheduled remote agents
- Google Calendar and at least one Gmail connected via [claude.ai Connectors](https://claude.ai/settings/connectors)
- A Composio account if you want a second Gmail — see [composio.dev](https://composio.dev)
- A private GitHub repo for the archive

Steps:

1. Fill in every `{{PLACEHOLDER}}` in `prompt.md` with your values.
2. Create a private archive repo: `gh repo create your-briefings-archive --private`.
3. Use `routine-config.example.json` as the body of a `RemoteTrigger` call to schedule the agent. You'll need to substitute the connector UUIDs and your environment ID, both of which you can find in the claude.ai Connectors and Routines settings.
4. Trigger a manual run first to verify the email arrives and the archive commit lands. Iterate on the prompt until the classification matches your intuition.

Expect to spend an hour tuning the classification rules to your particular inbox. That's the actual work.

## What I learned

Specifying agent behavior is closer to writing a functional spec than to writing code. The discipline that mattered most was the *error-handling clauses at the bottom of the prompt* — "if calendar fetch fails, still process emails," "if email send fails, still commit to archive." Without them, the agent failed silently the first time Composio rate-limited me. With them, it now degrades gracefully and tells me exactly what broke in the briefing footer.

The other lesson: visual hierarchy *is* the product. The classification quality is necessary but not sufficient — if the briefing's three tiers don't read as visibly distinct at a glance, I scan past the urgent items and the agent has failed. Most of the iteration time went into the CSS, not the prompt logic.

## License

MIT — see [`LICENSE`](LICENSE).
