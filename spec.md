# Daily Briefing Agent — Design Spec

## Overview

A scheduled remote agent that runs daily at a fixed local time. It pulls today's calendar events and yesterday's emails from one or more Gmail accounts, filters and ranks them by importance, generates a styled HTML briefing, emails it to the recipient, and commits the HTML file to a private GitHub archive repo.

The agent is *one prompt*. There is no Python, no JavaScript, no orchestration code. The "engineering" lives in the prompt's classification rules, the inline CSS template, the multi-source MCP wiring, and the dual-write delivery (email + git) with explicit error-handling clauses.

## Accounts

The reference implementation uses two accounts; the design is N-account.

| Account | Connector | Role |
|---|---|---|
| `{{PRIMARY_EMAIL}}` | claude.ai native Gmail connector | Read emails, send the briefing |
| `{{SECONDARY_EMAIL}}` | Composio Gmail custom connector | Read emails only |

The split exists because the native claude.ai Gmail connector is one-account-per-user. To read from a second Gmail without disconnecting the first, the second goes through Composio's tool-router pattern, which supports multiple Gmail accounts addressed by alias.

## Schedule

- **Cron:** `0 12 * * *` (12:00 UTC = 8:00 am America/New_York during EDT)
- **Runs on:** Anthropic cloud as a scheduled remote agent
- The agent's only input is the prompt — there is no surrounding system prompt, no CLAUDE.md, no prior conversation. The prompt must be fully self-contained and include all context needed for classification.

## Briefing Structure

The briefing has two parts. **Calendar comes first** (it's about today and shapes the next 12 hours), **email summary comes second** (it's about yesterday and is reactive).

### Part 1 — Today's Calendar

Three segments, each omitted if empty:

1. **Assignments Due This Week** — calendar events sourced from LMS calendar sync. Sorted by due date. Items due today or tomorrow are visually flagged with red left-border + `Today` / `Tomorrow` badge.
2. **Today's Classes / Standing Meetings** — recurring calendar entries with course codes, times, locations.
3. **Other Events Today** — meetings, social, appointments, anything else.

### Part 2 — Yesterday's Email Summary

#### Tier 1 — Action Required
- Pinned category (e.g. package pickups from your dorm/mail center) — always Tier 1, always listed first within the tier
- Emails requiring a real-world response, decision, or action with a deadline
- Emails from authority senders (professors, supervisors, managers) addressed directly to the recipient — not mass announcements
- Excludes marketing CTAs, website signups, subscription prompts

#### Tier 2 — High Priority
- Personal emails from known contacts
- University administration / institution-level offices
- Direct messages from peers about coursework or projects

#### Tier 3 — Notable
- Class-wide announcements from professors or TAs
- Organizational emails (clubs, university events)
- System notifications (grades, registration, financial aid)

#### Filtered out (not included)
- Newsletters and mailing lists
- Promotional emails and marketing
- Automated notifications (social media, app alerts, shipping updates) — with documented exceptions (e.g. dorm package notices)
- Spam
- Institution-specific noise (e.g. forum-thread notifications from your LMS)

## Output — HTML Email

- Subject: `Daily Briefing — [Month Day, Year]`
- Body: full HTML, sent as `text/html` (not plain-text)
- Inline CSS for email-client compatibility
- Aesthetic: warm parchment background (`#faf8f5`), serif type stack (Georgia / Times New Roman fallback), restrained color, generous leading. Each entry has a left-border that color-codes severity (red for action-required and same-day deadlines, brown for high-priority, gray for the rest)
- Responsive — readable on mobile (single-column max-width 680px, breakpoints at 480px)

## Archive

- Private GitHub repo with `YYYY/MM/DD.html` layout
- Agent commits one HTML file per run with message `briefing: YYYY-MM-DD`
- Optional shell alias on the local machine for pulling the archive on demand:
  ```bash
  alias briefings="cd ~/Documents/Daily/Briefings && git pull"
  ```

## Components

| Component | What | Where |
|---|---|---|
| Scheduled remote agent | Fetch, classify, render, email, commit | Anthropic cloud |
| Native Gmail connector | Read primary inbox, send briefing | claude.ai Connectors |
| Composio Gmail connector | Read secondary inbox | Composio |
| Google Calendar connector | Read today's events | claude.ai Connectors |
| Private archive repo | Date-organized HTML archive | GitHub |
| Optional shell alias | One-keystroke local pull | `~/.zshrc` |

## Delivery flow

1. Agent wakes at 8:00 am local time
2. Queries Google Calendar for today's events
3. Queries each Gmail account for emails received between 00:00 and 23:59 local time of the previous calendar day (converted to UTC for Gmail's `after:` / `before:` operators)
4. Filters out the noise tier entirely
5. Classifies surviving emails into tiers 1–3
6. Generates the styled HTML
7. Sends as HTML email via the primary Gmail connector
8. Commits `YYYY/MM/DD.html` to the archive repo and pushes

## Error handling

Three independent failure modes, each handled non-destructively:

- **Calendar fetch fails** → still process emails, note failure in footer
- **One email account fails** → process the others, note failure in footer
- **Email send fails** → still commit to archive (delivery is independent of archival)
- **Git push fails** → email was already sent; surface the error, do not retry

Principle: a partial briefing is more useful than no briefing, and the archive should not block delivery.

## Out of scope

- Email reply, drafting, or any write-back to inbox
- Attachment processing (subject + snippet only)
- Real-time notifications
- LLM-based summarization quality benchmarking
