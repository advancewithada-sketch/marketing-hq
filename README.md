# The Optimized Marketing HQ

Every marketing agent you run reports to ONE place. The Optimized Marketing HQ is the dashboard they all write into, so you stop checking five tools to find out what happened this week. Each section can have a scheduled agent in your chosen AI workspace (ChatGPT, Claude, or another tool offering compatible scheduling and approved connectors) to handle the recurring work: a content calendar, an idea bank, comment triage, outreach trackers and a sync log. You open one page and see what's done, what's due and what needs *you*. You decide what gets made and sent; the jobs keep the lists fed.

**Guided setup is designed to take under 2 hours.** The four steps provide estimates; connecting and testing real platforms and scheduled tasks may take longer.

**Don't switch it all on at once.** Start with one section, run it for a week, then add the next. Open the **Start here** tab first: five easy steps, how to read the page, and prompts you paste into your preferred AI assistant to fit the dashboard to your business. Every section also opens with an **About this section** card (what it does, why it matters, the one thing to do first) and, under it, the section's setup status. Hide the card once you've got it.

[Try the interactive public preview](https://optimized-marketing-hq-preview.udowogu80.chatgpt.site) before connecting anything. To get your own copy, select **Code → Download ZIP**, unzip the folder, and open [`dashboard.html`](dashboard.html) in a browser. It is a single file. No build step, no server.

## Use it

**Build this with AI.** Open the header button in the demo or downloaded dashboard to preview and copy a setup prompt for ChatGPT, Claude, or another compatible AI assistant. It links to this repo and guides you to a separate private copy with your own Google Sheet as the canonical source of truth. Connect only your selected, authorized workbook; the public template does not currently provide live OAuth, shared persistence, or automatic synchronization. The prompt contains no dashboard data or credentials and does not send anything automatically. Open your chosen AI workspace and paste it yourself.


**As a private dashboard (your real data).** In your chosen AI workspace, attach the downloaded `dashboard.html` and ask it to help create a private copy with your own Google Sheet as the source of truth. A private Claude artifact with database access is one possible implementation when supported; ChatGPT or another AI workspace may use a different authorized data path. Verify a dummy record first and point scheduled jobs at your own approved data source and private dashboard, not the public preview. Keep your real business data and keys private; each connection and schedule needs separate setup.

**Opened locally (setup view).** Open `dashboard.html` in a browser. It opens in **setup view**: the board as it looks before anything is connected, where every empty part shows what it needs and a **Get the setup prompt** button. Switch to **Sample data** in the top bar to see a finished board with clearly fictional data. Sample data is fictional and never becomes your business data. Without a supported database connection, standalone demo records are kept in memory and reset on refresh or a view switch (the view preference may persist). Do not use this standalone view as a durable record keeper, shared database, or connected agent system.

**Setup bar.** Across the top: how much of the board is set up, a **Minimum** line, and four **must-dos** (connect your platforms, make the Calendar yours, put pieces on it, get one automation reporting in Syncs). The minimum only counts as reached when every must-do is done, whatever the percentage says. **Next** always points at the most important step left.

**Three action buttons per section.** Every setup button has the same dashed blue outline. Each section has **Make it yours** (a short quiz: your brands, platforms, days, goals, which returns a prompt that reshapes the section), **Fill it** (add by hand, or a prompt that adds what you already have) and **Automate it** (the scheduled-task prompt, which reports to Syncs). Each says why it's there and what you gain.

**Connect my platforms.** The button at the top runs a two-minute quiz (what you want help with, where you post, your email tool, where your to-dos live, how much time you have) and returns a setup plan: which parts to switch on first, which tools your chosen assistant needs authorized access to, and one prompt to paste into it that sets them up in order. The same setup panels and prompts show on a real board for any section that has no data yet.

## The sections

| Section | What it shows | Fed by |
| --- | --- | --- |
| Calendar | Every piece by the day it goes out, with status chips, a status pie and a weekly "getting to 100%" bar. Add, edit and tick steps on any piece. Symposium video cards show here too. | You, plus the video schedule check |
| Tasks | The next open step on every piece, grouped by posting day. Ticking a step can move the piece's status. | You |
| Trend ideas | Trends you shared with your agent, each with how to film it and what to say. Put one on the calendar or dismiss it. | Trend shortlist job |
| Start here | The first tab: five easy steps to start using the dashboard, how to read the page, and copy-ready prompts that tailor it to your business. Below that, your playbook: how a piece moves through its statuses, the weekly rhythm, the weekly log and newsletter images. | You, plus the weekly log job |
| Idea Symposium | The idea bank, grouped and filtered by lane, uniqueness and timing, with overlapping ideas side by side. Also the week's picks with voice-note questions, the video calendar with card stages, Trending on Google with Add to Bank, charts, a bench for testing new ideas, a lane map, your charter, what has shipped, and what you have built. | Sheet sync, nightly scoring, Sunday picker, Trending on Google, video schedule check (the Idea Symposium jobs) |
| Comments | Comments across platforms with a needs-reply filter and your keyword automations. | Comment check job |
| Outreach tracker | Daily and weekly outreach goals with counts pulled from the other outreach tabs, week-by-week progress, a running total against goal pace, this week day by day, editable goals and daily targets, and the DM journey. | Outreach daily read job |
| Social media outreach | Everyone you are warming up on LinkedIn and Instagram, who is due today, and buttons that move them along and set the next date. | DM script writer job |
| Networking calendar | In-person rooms by month, with Going, Went and Skip. | Networking scan job |
| Jobs tracker | Part-time and fractional roles with fit checks, a morning reminder and a cold outreach log. | Job scan job |
| Syncs | The last run with a 24-hour tally, an hour-by-hour check of the last 12 hours (runs that finished completely against runs scheduled; tap an hour for each run), the schedules that failed a run this week and why, every job's latest report, the schedule of jobs, the idea sheet sync status and the full feed. | Every job |

## Automations running here, and run checks

Every section opens with an **Automations running here** box listing the jobs that write into it, read from `settings/sync_schedule`. Each job shows how many of its recent runs worked, a tick or cross for each of the last four, and what failed with how to fix it. If a job has an `automation_health/<job>` doc (written by a run-history check job), the box uses it; otherwise it works the numbers out from that job's reports in `sync_feed`.

The header carries a live sync panel: complete runs over scheduled runs for each of the last 12 hours, the latest Workday Nudge (tap to expand) and the newest reports, each opening its full report. A run counts as complete only if it reported in and its own summary and detail admit no gap (words like "couldn't", "skipped", "timed out", or a warning or error status). To get the hour check, give each scheduled task `days` (weekday digits, 0 is Sunday, e.g. `"12345"`) and `times` (`["07:00","19:00"]`). A task marked `quiet` only reports when something changed, so a missing report from it is not counted as a miss. A report belongs to a scheduled slot when it lands from 5 minutes early to 50 minutes late.

The header can also show a **Jump to** row of your own links from `settings/links`.

## Collections and docs

The current public navigation is listed above. Some collection definitions below are retained for compatibility with earlier board versions; do not set up a legacy section or agent unless you deliberately add it back. Read the downloaded file and verify which collection your current section uses.

Point every job at the same artifact and use these names. Settings docs live in the `settings` collection.

| Name | Used by | Shape (main fields) |
| --- | --- | --- |
| `items` | Calendar, Tasks | `title, type, platform, date, owner, status, steps{}, optional, link, notes` |
| `settings/post_times` | Calendar | `{ "<content type>": "9:00am" }` |
| `trend_shortlists` | Trend ideas | `date, kind: "bank", items[{title, format, why, how, say, sources[], added, dismissed}]` |
| `weekly_log` | Playbook | `week_start, hours{content, target}, planned{total, done}, platforms{}, highlights[], notes` |
| `newsletter_images` | Playbook | `date, role, url, alt, note` |
| `sym_ideas` | Idea bank | `title, summary, angles, category, tags, status, notes, origin, added, sheet_key, moments[], timing, heat, lane, format` |
| `sym_days` | Video calendar | `date, kind (story, product, carousel, other), title, source{kind,id,title}, state, outline, transcript, caption, filmed, edited, cstage, notes, cta, posts[], url, yt_url` |
| `sym_sources` | Sources shelf | `title, author, url, belief, used_by, removed` |
| `sym_perf` | Instagram snapshots | One doc per post, written by the nightly scoring job |
| `settings/sym_sync` | Sheet sync status | `last_sync, last_check, sheet_rows, warning, note` |
| `settings/sym_lanes` | Content lanes | `lanes[{key, name, keywords[]}], principle` |
| `settings/sym_charter` | The Charter | `in[], edge[], out[]` of `{text, keywords[]}`, plus `tests[]` |
| `settings/sym_picks` | The Desk | `week, based_on, style, videos[], carousel[], carousel_bench[], carousel_rule, nixed[]` (one video is shaped like the Idea Symposium's `pick.example.json`) |
| `settings/sym_scores` | The Desk, Charts | `early_signal, warning, formats[{key,label,posts,reach,per_post}], lanes[{key,name,posts,per_post}]` |
| `settings/sym_gravity` | Gravity sentence | `statement, expansion` |
| `settings/google_trending` | Trending on Google | `updated, items[{q, dir, from, to, also[], note, hook, added, dismissed}]` |
| `settings/sym_products` | What you built | `items[{id, name, replaces, status, price, link, last_pushed}]` |
| `platform_comments` | Comments | `platform, account, author, text, post, post_url, at, handled` |
| `keyword_automations` | Comments | `keyword, status (published or draft), platforms[]` |
| `platform_comments_meta/last` | Comments | `at` |
| `people` | Social media outreach | `name, biz, platform, link, niche, found, stage, next, note, dm_script, log[{date, what}]` |
| `added_shows` | Podcast bank | `show, host, niche, link, route, likelihood, angle, last_ep` |
| `pitches` | Podcast bank | Doc `p<show id>`: `status, at` |
| `podcast_drafts` | Email drafts | `show, host, show_id, kind: "outline", to, subject, body, status, sent` |
| `targets` | Businesses bank: agencies | `name, kind, area, site, who, angle, hiring, sources[], status, sent` |
| `niche_targets` | Businesses bank, Email drafts | `name, niche, ceo, site, status, sent, next, fu, fus, draft_kind, draft_date, draft_to, draft_subject, draft_body, draft_status` |
| `events` | Networking calendar | `name, date, time, venue, area, track, fit, price, link, status (posted or projected), plan, rejected, reason` |
| `jobs` | Jobs tracker | `title, company, location, posted, salary, pay_note, fit, fit_check, url, status, applied, acked, resume_url, cover_letter` |
| `job_outreach` | Jobs tracker | `date, to_name, company, role, status, source_url` |
| `settings/job_scan`, `settings/job_profile`, `settings/job_outreach_run` | Jobs tracker | Last scan, your pay bar and resume questions, last outreach run |
| `outreach_weeks` | Outreach tracker | Doc per Monday date: `adj{}` manual corrections |
| `outreach_days` | Outreach tracker | Doc per date: `adj{}` daily counts |
| `settings/outreach_goals` | Outreach tracker | `roles, businesses, events, podcasts, dms` (weekly targets) |
| `settings/outreach_insight` | Outreach tracker | `text, at` |
| `settings/outreach_schedule` | Outreach tracker | `t_follows, t_comments, t_dms` (daily targets) |
| `ugc_specs`, `ugc_targets`, `ugc_deals` | UGC | Spec ads, brand pipeline, deals |
| `settings/ugc_rates`, `settings/ugc_notes` | UGC | Your rates, your notes |
| `sync_feed` | Syncs, header | One doc per job run: `at, by, job, status (ok, warning, error), summary, detail, changed[{n, what}]` |
| `settings/sync_schedule` | Syncs, header, "Automations running here" boxes | `tasks[{name, when, tab or tabs[], job, does, quiet, days, times[], url}]` (`days`, `times` and `url` are optional: the first two turn on the hour-by-hour run check, `url` links the job's name) |
| `automation_health` | "Automations running here" boxes | Doc per job id: `total, ok, failed, window ("recent" or "all"), last4[{at, ok, note, url}], issues[{status ("now", "recent" or "old"), what, fix, count, first_at, last_at}]` |
| `automation_health_meta/last` | "Automations running here" boxes | `checkedAt` |
| `story_plans` | Stories | Doc per Monday date: `week, at, based_on, days[{kind ("nurture", "list" or "call"), title, why, frames[{shot, text, sticker}]}]` (7 days, Monday first; put `<fill in ...>` in a frame's text where a real number or quote belongs) |
| `story_log` | Stories | Doc per date: `posted, at` |
| `settings/story_links` | Stories | `links[{label, url, note}]` |
| `settings/links` | Header | `links[{label, url}]` |

### Idea Symposium placeholders

If you use the Idea Symposium prompts, fill its placeholders with these names:

| Placeholder in `PROMPT.md` | Use |
| --- | --- |
| The "ideas" collection, `[YOUR IDEA BANK COLLECTION]` | `sym_ideas` |
| The "settings/sync" doc | `settings/sym_sync` |
| `[YOUR CALENDAR COLLECTION]`, the calendar | `sym_days` |
| `[YOUR TRENDING DOC]` | `settings/google_trending` |
| `[YOUR ACTIVITY LOG COLLECTION]` | `sync_feed` |
| The lanes, the picks, the scores, the snapshots | `settings/sym_lanes`, `settings/sym_picks`, `settings/sym_scores`, `sym_perf` |
| The nixed list | `settings/sym_picks` field `nixed` |

## Make it yours

Copy this into your preferred AI assistant after downloading the file:

> I downloaded The Optimized Marketing HQ from https://github.com/advancewithada-sketch/marketing-hq. Read the dashboard.html file I attach from my extracted folder (or the file available in my private AI workspace, if supported) and help me customize a private copy. Start with one section, use my own authorized tools and private files, keep the existing collection names and Syncs reporting, and test one dummy or read-only run before scheduling an agent. Never write or send content for me without my approval, expose real records in a public artifact, or put credentials in the repository. Tell me which connections are still missing.


- Content types, platforms, owners and step checklists are at the top of the Calendar script. Edit the lists.
- Timing moments (seasons that boost a topic) are at the top of the Symposium script.
- Weekly outreach goals live in `settings/outreach_goals`, so you can change them without touching the page.
- Delete any section you don't use: remove its tab button, its `<section>` and its render function.

## Shared as-is

This is the dashboard as it runs for one Fractional COO, with every personal detail taken out. No support, no roadmap. Fork it and make it yours.

Made by Ada from [theoptimized.ceo](https://www.theoptimized.ceo).

The rotating black wireframe octahedron offers practical setup guidance in speech bubbles. Use the green **Done** control to hide setup markers and **Show setup** to bring the guides back; hiding them never verifies a connection or changes your data.


Fresh visits open in fictional Sample data. The octahedron guide’s **Set up my dashboard** starts the real setup quiz. Your own local setup is separate and resumes after returning; sample records are never copied into your setup.