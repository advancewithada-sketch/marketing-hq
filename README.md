# Marketing HQ

Every marketing agent you run reports to ONE place. Marketing HQ is the dashboard they all write into, so you stop checking five tools to find out what happened this week. Each section has its own scheduled Claude job doing the busywork: a content calendar, an idea bank, comment triage, outreach trackers and a sync log. You open one page and see what's done, what's due and what needs *you*. You decide what gets made and sent; the jobs keep the lists fed.

**Don't switch it all on at once.** Start with one section, run it for a week, then add the next. Open the **Start here** tab first: five easy steps, how to read the page, and prompts you paste into Claude to fit the dashboard to your business. Every section also opens with a **Start here** card: what it does, why it matters, the one thing to do first, and a **Make it yours** prompt. Hide the card once you've got it.

It is a single file, [`dashboard.html`](dashboard.html). No build step, no server.

## Use it

**As a Claude artifact (your real data).** Publish `dashboard.html` as an artifact in Claude with the database capability turned on. The page reads and writes the collections listed below, and every scheduled job you point at the same artifact writes into them. Changes save for everyone who has access to the page.

**Opened locally (demo data).** Open `dashboard.html` in a browser. With no database, it loads a small, clearly fictional sample set and shows a "Demo data" banner. You can click around and try every button, but nothing is saved.

## The sections

| Section | What it shows | Fed by |
| --- | --- | --- |
| Calendar | Every piece by the day it goes out, with status chips, a status pie and a weekly "getting to 100%" bar. Add, edit and tick steps on any piece. Symposium video cards show here too. | You, plus the video schedule check |
| Tasks | The next open step on every piece, grouped by posting day. Ticking a step can move the piece's status. | You |
| Trend ideas | Trends you shared with your agent, each with how to film it and what to say. Put one on the calendar or dismiss it. | Trend shortlist job |
| Start here | The first tab: five easy steps to start using the dashboard, how to read the page, and copy-ready prompts that tailor it to your business. Below that, your playbook: how a piece moves through its statuses, the weekly rhythm, the weekly log and newsletter images. | You, plus the weekly log job |
| Idea Symposium | The idea bank, grouped and filtered by lane, uniqueness and timing, with overlapping ideas side by side. Also the week's picks with voice-note questions, the video calendar with card stages, Trending on Google with Add to Bank, charts, a bench for testing new ideas, a lane map, your charter, what has shipped, and what you have built. | Sheet sync, nightly scoring, Sunday picker, Trending on Google, video schedule check (the Idea Symposium jobs) |
| Comments | Comments across platforms with a needs-reply filter and your keyword automations. | Comment check job |
| Outreach tracker | Daily and weekly outreach goals with counts pulled from the other outreach tabs, week-by-week progress and the DM journey. | Outreach daily read job |
| Outreach email drafts | One business and one podcast outline a weekday. You write and send; press Sent it to log it. | Email outline and podcast outline jobs |
| Social media outreach | Everyone you are warming up on LinkedIn and Instagram, who is due today, and buttons that move them along and set the next date. | DM script writer job |
| Podcast bank | Shows to pitch, with an angle, a pitch route and a status. | Podcast outline job, plus shows you add |
| Businesses bank | Agencies and niche businesses you cold-email, with status. | Outreach research job |
| Networking calendar | In-person rooms by month, with Going, Went and Skip. | Networking scan job |
| Jobs tracker | Part-time and fractional roles with fit checks, a morning reminder and a cold outreach log. | Job scan job |
| UGC | Work in progress: spec ads, a brand pipeline, your rates, a quick quote and deals. | You |
| Syncs | Every job's reports, the schedule of jobs and the idea sheet sync status. | Every job |

## Collections and docs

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
| `settings/sync_schedule` | Syncs, "Automations running here" notes | `tasks[{name, when, tab or tabs[], job, does, quiet}]` |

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

- Content types, platforms, owners and step checklists are at the top of the Calendar script. Edit the lists.
- Timing moments (seasons that boost a topic) are at the top of the Symposium script.
- Weekly outreach goals live in `settings/outreach_goals`, so you can change them without touching the page.
- Delete any section you don't use: remove its tab button, its `<section>` and its render function.

## Shared as-is

This is the dashboard as it runs for one Fractional COO, with every personal detail taken out. No support, no roadmap. Fork it and make it yours.

Made by Ada from [theoptimized.ceo](https://www.theoptimized.ceo).
