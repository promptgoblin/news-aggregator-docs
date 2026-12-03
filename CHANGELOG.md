# Change and Decision Log

One place for what shipped and what was decided, newest first. Agents: add an
entry in the same change as the work (see the rule in the global `CLAUDE.md`).

- **Changes**: one line per user-visible change, fix, data change on prod, or
  infrastructure change, with the commit hash (app repo). Say what changed for
  readers or operators, not which files.
- **Decisions**: a choice that someone could later question or undo. Date,
  what was decided, why, who made the call. If the detail is long, link to a
  doc in `knowledge/` or `features/`.

Entries dated before 2026-12-03 were backfilled on 2026-12-03 from git history
and session notes; the decision list for that period is the ones on record, not
necessarily every decision made. The oldest months (March-June 2026) are coarser
than the rest. Dates are commit dates, so a change may have reached prod a day
or so later.

## Decisions

- **2026-12-03: Harness audit fixes shipped in three steps; tuning only by side-by-side test.** Safe fixes and the thinking-setting cleanup go in first; effort level, batch size and folding the subagents change only after a side-by-side run with `scripts/sdk_ab/` (about $5 per comparison). The October "thinking off" saving was found to be the Haiku 4.5 to 5.5 switch on 10-19, not the setting, which the CLI ignores on the 5.5 models; effort (the CLI sends `medium` today) is the remaining cost lever. Mike's call, on Claude's recommendation.
- **2026-12-03: Single-source, lowest-score stories leave the sitemap but stay indexable.** 3,988 of 10,816 live stories had one source and a score of 6. Both audits said these make the site look like mass-produced summaries. Options were: sitemap only, also mark not-for-indexing, or leave. Mike chose sitemap only (Claude's recommendation), so no long-tail is given up. Reversible in `sitemap_entries` in the events API.
- **2026-12-03: No personal name on the site yet.** The "How Goblin News is made" page names Prompt Goblins as the operator and the forum feedback topic for corrections. Naming Mike as editor is waiting on his explicit yes.
- **2026-12-03: Search plan for Goblin News: topic pages, keep every event indexable, no manual indexing requests.** Google had indexed 8 of about 10,800 pages and was fetching about 6 a day; nothing was technically blocked. Decided: build one always-updating page per company, product and theme (`/topic/<tag>`); do not hide old events from Google (age is where long-tail searches land, and nothing below score 6 is live, so there is no junk to hide); stop crawlers walking filter links. Mike's call ("go ahead on the whole plan"), on Claude's recommendation. Mike also wants an email digest and is considering ads on X; neither is started. Two independent audits were commissioned the same day: `outbox/seo-audit-site-2026-12-03.md` and `outbox/seo-growth-strategy-2026-12-03.md`.
- **2026-12-03: Midjourney Updates switched off as a source.** Its updates site went behind a login page around 2026-11-10 and there is no public replacement feed. Mike's call.
- **2026-11-23: SDK upgrades get a side-by-side quality check before deploy.** The same story clusters are run on the old and the candidate SDK and judged blind (`scripts/sdk_ab/run_on_server.sh`); bump only if there is no regression. Asked for by Mike; run by hand for now.
- **2026-11-13: Releases: model-family pages stay off until seeded entries get an editor pass.** The register seeds model changes with the raw news headline as title, all at score 9, and includes rumours; they need retitling, rescoring and dropping non-releases first. The five tools were widened and forum replies posted with Mike's approval the same day. Agent's call on the hold; Mike approved the rest. Detail: [features/capability_tracker.md](features/capability_tracker.md).
- **2026-11-11: Trend work means insights inside our curated data, and the theme queue is reviewed by a strong-model session.** Trends are about movement in entities, roles, numbers and claims in the curated corpus, not a generic trending score that assumes a full firehose; and pre-registered stop conditions in a plan are honoured, not patched around. The theme-proposal queue (`/admin/tags`) gets no automation and no clicking by Mike: when it piles up, a session with a strong model reviews, activates, merges or retires, and reports (first done 2026-11-11: 17 proposals, 3 activated, 3 merged, 11 retired). Mike's rule, after he said too many decisions were landing on him without strong backing.
- **2026-11-11: Guides live inside Goblin News.** The certification guides moved from the separate content hub into the news app (`/guides`), and the content hub was retired. Done with the Releases launch the same day.
- **2026-11-09: Stay on the current Claude plan; do not restore a 2-hourly pipeline; never depend on subscription headroom.** The Jev fast lane already publishes anything time-sensitive, so the extra runs are not worth the cost. The release tracker and the capability tracker run on the same dedicated account. Mike is wary of building on the headroom because Anthropic could withdraw subscription access for agents. Mike's call.
- **2026-11-08: Trend ranking and badge rules.** Rank by heat; badge from momentum plus z-score; a flat key is at most two burst episodes a month; the rogue-agent wave gets a narrower incident theme or storyline key. Agreed by Mike. Detail in the trend engine design notes in `plan/`.
- **2026-11-02: Reddit AI stays as a source.** In two weeks it had 157 processed articles and 50+ events where Reddit was the only source, including three 8s, for roughly 1-4 MB/day of paid fetch. Mike asked for a recommendation; the evidence above backed keeping it.
- **2026-10-11: Outbound fetches: research goes direct from dev01, pipelines go through load.party with no fallback.** The point is dev/prod parity for pipeline code, not banning research traffic. Mike's rule, written into his global instructions the same day.
- **2026-10-11: Any shipped model version from a major lab can score 9.** No 8 gate on these: a lab shipping a model people switch to is the story of its day. Previews, features and price changes stay 7-8. Mike's call; this relaxed the 2026-09-04 flagship-only bar.
- **2026-10-11: Tags are two classes: fixed themes and open entities.** Themes are rare and admin-approved from proposals; entities go live on first sighting with aliases and roles. Reason: the tagger had died on a 7.5k-tag prompt. Detail: [knowledge/_index.md](knowledge/_index.md) lists the related gotchas.
- **2026-10-11: Capability tracker (now Releases) is a second content type in the same app and DB.** Vendor sources only, changelog plus docs diff, Jev-tiered, Sonnet writer with validators. Mike asked for "another tab" with the same mechanics as news. Plan in `plan/`; feature doc [features/capability_tracker.md](features/capability_tracker.md).
- **2026-09-17: Threshold-calibrated classifiers are pinned; LLM aliases float.** Jev (TypeSafe) is pinned to an exact version because a new release can shift the calibration behind a fixed probability cutoff. Upgrade path is re-running the bench and re-picking the threshold. Mike's exception to the next entry.
- **2026-09-11: Landing tagline is "AI news, distilled."** No article/source/event counts as proof, no intro strip, no on-site scoring rubric. Reason: a newcomer should realise it is a distiller, not another feed. Mike's call.
- **2026-09-04: Fetch service on a non-Hetzner VPS with a residential proxy rung; no Zyte; no $29 bridge month on scrape.do.** Hetzner abuse handling is account-level and its IPs are bot-flagged; the measured problem was IP reputation. This became load.party (live 2026-09-14, primary fetcher 2026-09-15, scrape.do outage-only from 2026-09-16). Mike's call.
- **2026-09-04: Scorer gets a closed definition of 9 and week-context anchors, not a quota; editor feedback is distilled into rules, never pasted into prompts.** A 9 is flagship-level (about one a week). Reason: raw adjustment reasons piped into the scorer had inflated scores from mid-August. Mike asked to be challenged on per-day weighting; the closed definition was the agent's recommendation, the no-pasting rule is Mike's.
- **2026-09-01: Pipeline cadence stays at 06/14/22 UTC; ask before changing cadence, model tier or budgets.** A 2-hourly cadence was shipped without asking and reverted the same night: about $1.07 fixed per run plus $0.19 per event, roughly +$9/day. Mike's rule: measure the dollar delta and ask first.
- **2026-08-27: Model aliases stay floating; enforce output shape in code and watch for drift.** Mike is drift-tolerant and wants new-model benefits automatically; the June 2026 silent model swap that caused verbosity drift also cut cost per event by about 45%. Drift is made visible with alerts (style drift, model change), not prevented by pinning. Mike's call.
- **2026-04-07: Event calendar feature killed.** It ate the weekly Sonnet quota; the lesson is to budget any new SDK pipeline against the weekly Sonnet quota before building it. Archive: [features/event_calendar.md](features/event_calendar.md).

## Changes

### 2026-12-03
- The news and Releases feeds no longer load forever on scroll: the first 200 rows load by themselves, then a "Load more" button appears, so readers can reach the footer links. Mike spotted that the footer was unreachable. (5185326)
- Pipeline agent fixes from the harness audit (da8dd78; pushed 12-03, agent deploy pending Mike): source text that the writer and checker subagents read now says when it was cut at 4,000 characters; rejected event writes are flagged as errors to the agent; the usage log now records spend per model (main agent and each subagent), not just the total; the agent has a `report_problem` tool that DMs Mike when a task or tool looks broken; the dead "thinking off" setting was removed (a wire capture showed the request is identical without it). Report: workspace `outbox/harness-audit-2026-12-03.md`.
- Search fixes, round 2, from the two audits (cba753e): story and release headlines in the feeds are now real links (the homepage had no link to any story; a click still opens the story in place); topic pages have numbered pages; merged stories redirect to the story they were folded into; Releases titles say "changelog and release notes"; a new "How Goblin News is made" page (`/methodology`) is linked from every footer; the logo went from 647 KB to 38 KB; Bing is told about new and changed stories every 30 minutes (IndexNow, first batch of 85 accepted).
- The events sitemap now lists 6,835 stories, not 10,816: those with more than one source or a score of 7+. The rest stay live, linked and indexable. (cba753e)
- Prod data fix: 9 live stories had a blank title, summary or "why it matters" (two showed a title of two quote marks). Each was rebuilt from its own remaining text. Old values are in `outbox/blank-events-backup-2026-12-03.json`. The health check that should catch this now does, but only after the next full deploy that rebuilds the pipeline container. (cba753e)
- Real pages no longer go out as "404 not found" when the API is busy or restarting. Page renders all shared one 120-requests-a-minute API allowance, so crawler bursts and every deploy made story, release and product pages answer 404 and "do not index", and the Releases page and homepage showed up empty; that tells Google to drop pages. Renders are now exempt from the allowance, and a failed API call gives a temporary server error (with a "try again" page) that crawlers retry. Checked with 240 story pages in a burst: all loaded. Found by the 2026-12-03 SEO audit. (20c3618)
- Cloudflare (promptgoblins.ai zone): SE Ranking's backlink crawler is blocked by user agent, added to the existing rule that blocks training crawlers (it made about 232,000 requests in two weeks and sends no visitors). The cached robots.txt was purged so the new filter rules are live for crawlers now. Done by Claude with a one-day token from Mike. (no commit; Cloudflare dashboard, Security > WAF > Custom rules)
- Topic pages: every company, model, product and theme now has its own page at `/topic/<name>` listing all its stories, newest first, with the biggest ones on top (233 topics with 10 or more stories are in a new `/sitemap-topics.xml`; smaller ones work but are marked not for indexing). Tag links on story pages and the Topics index (`/tags`, now showing the 414 topics with 5+ stories and their counts) go to these pages. (3360ab4)
- Crawlers no longer loop on filter links: robots.txt now disallows filter and sort addresses, the tool checkboxes on "This week in releases" are marked do-not-follow and give one address per selection. Bots had made about a million requests in two weeks on those combinations. Cloudflare caches robots.txt for a day, so the new rules reach crawlers by 2026-12-04. (3360ab4)
- Every page has a footer with plain links to News, Topics, Releases, Guides, About, RSS and the forum. (3360ab4)
- Anthropic Engineering posts are picked up again: their links had moved and the source had never ingested a post. The 20 posts already on the page were recorded as seen so old posts do not flood in (prod data change). (`e994a78`)
- Thinking Machines is read from its blog page; its RSS feed was removed in mid-November (prod data change). (`e994a78`)
- Midjourney Updates deactivated (prod data change). See Decisions. (`e994a78`)

### 2026-11-23
- Claude Agent SDK 0.2.173 -> 0.2.183 (bundled Claude Code 2.1.309 -> 2.1.326). Same models on both; blind comparison on 30 stories showed no regression (6.93 -> 7.10). (`7c0474e`)
- Releases: a stage that reports its errors as a count no longer crashes the run summary, and an editor reply that fails once and succeeds on retry is no longer reported as an error. (`5e4f310`)

### 2026-11-18
- Guides: exam names and codes in titles, breadcrumbs, study-guide structured data, per-exam deep links and PDF canonicals, with a build-time check. (`fb9a6ac`)
- Guides: both certification exam blueprints updated for the December 7, 2026 revisions. (`5e63032`)

### 2026-11-14
- Releases: a "This week" view built from the tools the reader has selected. (`d4952d9`)
- SEO: Content-Signal moved inside the robots group; /about and /tags get their own OpenGraph tags; the sitemap index no longer carries a made-up last-modified date. (`7e9eede`)

### 2026-11-13
- Releases writer: briefs rewritten from admin feedback. Entries now speak from the reader's side, settings are framed as "Turn it on if / Leave it off if", alias-type terms are explained, vendor docs links in release notes are followed, and there are three entry shapes (feature, FYI, model) with a spec table for models. (`26fdfdb`, `dbfa09c`, `7d6882d`, `d703829`)
- Releases: a failed rewrite keeps the entry readers already have; admin notes survive rewrites; flagged sentences are cut instead of hiding the whole entry; source-talk is rejected; "vendor has not documented" is no longer treated as a claim to check. (`4765207`, `ebfc506`, `fb15a87`, `9658413`)
- Releases admin: feedback, score, rewrite and hide happen in an in-page dialog instead of browser prompts. (`0087984`)
- Releases: editor pass for model changes seeded from news (retitle, rescore, hide non-releases). (`53c86dd`)
- Guides: back to the original guide design with a plain-prose pass; PDFs now printed with WeasyPrint. (`29f19d0`)
- Header: only the current section tab is bold. (`7f271a2`)

### 2026-11-11
- New Releases tab: tracks Claude Code, Codex, Cursor, Devin/Windsurf, Gemini CLI and Copilot. Feed, permalinks, per-product timeline, RSS, weekly digest and sitemap, with admin steering. Pipeline: poll, editor, writer with source-quote validators, blind QC, runner, alerts and cron; X reaction passes (shown only with at least 3 valid posts), a news register and the weekly digest. (`68a9361`, `2017962`, `f7afdfc`, `a997c2c`, `6b58983`, `b79b681`, `02109d2`, `b50d389`, `666d76c`, `0904a01`, `39f16f9`, `3bd2181`, `81e75fa`, `499001d`, `e895015`)
- Releases: fixes from the first live runs, vendor launch posts used as writer sources, model releases found in model docs by name, editor threshold set back to 6. (`c152e57`, `aeec79a`, `ba646f1`, `43a5b85`, `f54a122`, `f0d700d`, `e2baea6`)
- New Guides section: `/guides` index and article pages; the three certification guides (CCA-F v1.5, Builder Track v1.2, Associate v1.2) migrated from the content hub, updated for currency, with PDFs printed from the site pages. (`1169fec`, `d874b49`, `7fdadfe`, `7b0a3ff`, `9ea95d1`, `0f361e0`, `0c6442a`, `d0ee89a`, `919377c`)
- Sitemap is now an index with one child per section (news, releases, guides), with a test that fails when a route is missing; Guides sitemap rendered at build time; robots updated. (`2598832`, `19b0b06`, `88c1466`, `5f616d5`)
- Trend insights: separate lists, model-free insights, null calibration and number ranges. (`0c3abd9`, `fb60ae1`)
- Storyline judge evaluation harness (offline tooling). (`0937ce5`)

### 2026-11-10
- Trend gate: a brand-new key cannot trend; the backtest also evaluates the US-CA key. (`a53eccf`)
- Enrichment v2: stricter jurisdiction rule, with a re-pass over existing events (prod data change). (`ae46b66`, `b1f2336`)
- Theme history backfill script, run after themes are activated. (`473cdb5`, `9f3f38a`)

### 2026-11-09
- SEO basics: each page has its own canonical (the site-wide canonical pointing at the homepage is gone), plus sitemap, robots.txt and NewsArticle structured data. (`72c40ce`)
- Claude subscription quota readings are stored and shown on a "Sub quota" tab in /admin/usage. (`a670cbd`, `47c29d8`)
- Enrichment backfill gets a 240s per-call timeout. (`53b586b`)

### 2026-11-02
- Trend engine live: per-event enrichment layer, daily trend index with momentum gate, backtest harness, and a nightly job at 23:30 UTC with log rotation. (`9f6ce67`, `c351a94`, `4fbd9b9`, `54e1674`, `c8c4df8`)
- Agent SDK 0.1.81 -> 0.2.173 running its own bundled Claude Code; the old symlink is gone. (`7972807`)
- Event distiller and quality checker now read the source articles themselves instead of paraphrases (A/B 8-2, about 12% cheaper per event). (`0e82de2`)
- Fix: an empty "what it means" tier-2 list from the agent no longer counts as provided. (`052f685`)
- Dedup: the high-confidence merge respects the 14-day age guard. (`0756ee6`)
- Source count recomputed after skip flips; distiller gets an orientation row for lesser-known subjects. (`184e57d`)

### 2026-10-19
- Dedup: auto-merge only within 14 days; older look-alikes go to the reviewer. Clustering stops post-publication duplicates before Event Intelligence. (`1e40b1d`, `a364a25`, `f3926e4`)
- Ingestion: curated stories are never dropped and what happens to them is counted; Reddit feeds fetched through load.party; fastlane log rotated. (`501ab59`, `b707742`, `d123a5f`)
- Admin page for tag proposals at /admin/tags. (`a2a94d3`, `25f324b`)
- Extended thinking turned off for event intelligence, normalize and newsletter SDK calls (backtested). (`f20af85`)
- Feed range labels read "Last 7 Days" / "Last 30 Days" (the windows were always rolling). (`043ce17`)
- Canary warns when the agent container predates the deploy. (`b6bbe2e`)

### 2026-10-17
- Backup staleness check keys on borg's completion line and watches every app's dumps. (`fbd3577`)

### 2026-10-16
- Grok sweep switched off; per-event run-cost alert; "what this means" band follows Sonnet 5.5. (`06b5780`)

### 2026-10-11
- Tag system rebuilt: fixed themes plus open entities with aliases and roles, admin-activated themes, acronym and title-case display rules, scorer labels stored on events, retag script. Backfill over existing events (about $54). (`994950f`, `99a1180`, `5c7cfb9`, `5030ec8`, `0d4f8a5`, `0ced185`, `b50068a`, `ae5b4ee`, `55f5d67`)
- Scorer retuned for Sonnet 5.5 (explicit 8 test, class ceilings, scale applied in code); today's date is authoritative; any shipped top-lab model version can be a 9. (`cd298ee`, `58a5bf6`, `57f3c19`)
- Publish gate: no sole-source events from content farms, non-official X posts or fabricated links; research re-points weak discovery links to a verified outlet. (`fe45042`, `85f835e`)
- Grok sweep rejects fabricated example paths and listing/roundup pages; TechMeme, HN and Reddit carry dates and fallback summaries. (`601c2f5`, `63838b4`, `c59232f`)
- Full-text feed bodies are used as article text and paid research is refused when text exists. (`b2a57ba`)
- Event Intelligence uses a 5-minute prompt cache instead of the subscription's 1-hour default. (`23bccb1`)

### 2026-10-09
- Grok sweep daily cap raised $0.50 -> $1.00, alert at $0.90 (real cost is $0.37-0.59/day). (`c87814f`)

### 2026-10-08
- Weekly Agent SDK release DM and per-model cost lines in the run report. (`59ae02d`)
- Claude Code installed from the stable channel and floated past the dependency lock, so "sonnet" no longer stays frozen on an old model; subagent handling fixed for the newer CLI. (`7c588d9`, `7faf3dd`, `093b6ba`, `c55773d`)

### 2026-10-06
- Related stories re-ranked by Jev, with stored picks and typed labels (useful links 73% -> 92% in eval). (`def3c69`, `86bc87f`)
- Jev match gate live at clustering: distinct developments are no longer folded into the same event. (`d6ceae7`)
- Fast lane counts specialty model releases, from Mike's labels on 90 days of lab posts; RSS sources can filter by title regex and prefix titles (GitHub release feeds). (`f73f610`, `028c41b`)

### 2026-10-05 and earlier in October
- Jev match gate built in shadow mode. (`eaca3b9`)
- Dedup: Sonnet with the product-definition prompt decides the middle similarity band. (`853da5f`)

### 2026-09-29
- Ingestion: lab scrapers record the index as seen exactly once; ten lab sources had ingested nothing for 3 weeks (prod fix). (`e6b1051`)
- Tool to undo one wrong merge of any kind. (`3cf5a88`)
- Dedup cascade: Jev keeps pairs below 0.2 and merges at 0.7 or above; middle band shadowed with Haiku and Sonnet. (`d4d5f88`)
- Fix: migration chain repaired after two heads broke a morning deploy. (`1213d54`)

### 2026-09-26
- Grok cost: authoritative xAI cost used everywhere; x_search tuned for per-post billing. (`41d42f9`)

### 2026-09-24
- Fast lane asks one question: is this a lab releasing a new flagship model or version? (`fdb3a7b`, `8f64df2`)

### 2026-09-22
- Breaking-news fast lane: polls the labs' own posts every 15 minutes, gated by Jev, publishing single-story runs. (`42e54d8`, `067815f`, `d756bea`)
- Anthropic sitemap discoverer: the index scrape had missed every model launch. Novelty comes from the URL set, not last-modified. (`6f22bad`, `d54995e`)
- Event Intelligence gets a 25-minute per-batch timeout after a stalled stream held a batch 61 minutes. (`805c6a2`)

### 2026-09-23
- A fast-lane tick with no trigger skips the finalizer; sitemap last-modified becomes the published time. (`643227b`)

### 2026-09-20
- Dedup: Jev keeps gray-band pairs below 0.05 on its own and Haiku decides the rest; Haiku dedup calls dropped from about 4,500 to about 300 a day. (`98de07d`)

### 2026-09-17
- Dedup verdicts are persisted (unchanged keeps are not re-reviewed) with a record-only Jev shadow; Jev eval tooling. (`5af7b36`, `71bd9da`, `c354722`)

### 2026-09-14 to 2026-09-16
- load.party becomes the primary article fetcher; scrape.do is an outage-only fallback; policy refusals (hard paywall, unsafe URL) are final, not outages. (`bcb7854`, `2207582`, `f82dcee`, `337dfa9`, `6a2d78b`)

### 2026-09-11
- Landing page reads "AI news, distilled." and drops the count line and intro strip. (`cb94693`, `f6304d1`, `46e1fa9`)

### 2026-09-07 to 2026-09-08
- Scorer rewritten as a single rubric with a closed 9 gate, curated exemplars and week anchors; calibrated against a replay, then tightened for research, loans, incidents and statements. (`3d7afeb`, `3fecadd`, `5a318c8`, `390befa`)
- 31 missing sources added (Cognition/Devin, Cursor, GitHub, labs, infra, builder blogs). (`8bb0f59`)
- First poll of a lab scraper or RSS feed records older entries as seen instead of ingesting history; DeepMind is no longer re-ingested every run. (`19143c4`, `5f11a0f`, `bfdab32`, `25de966`, `0cc8f15`)
- Orchestrator backs off when the Claude 5-hour window is exhausted instead of stalling. (`905aa8c`)

### 2026-09-03
- The "stale" merge verdict is removed and its 46 merges are reverted; revert script follows update history. (`9c9292a`, `43eb62a`, `b241edf`, `b869d45`)

### 2026-09-01 to 2026-09-03
- Post-deploy canary, runtime batch test and a "ZERO stories" alert; ruff gate in CI after a missing import stopped Event Intelligence for about 28 hours (prod incident, fixed 09-03). (`63c1a39`, `f2ce95a`)
- Log redaction scrubs tokens inside tracebacks. (`c71a8cb`)
- Stale-story guards: Grok sweep is date-gated and agents get a clock; scorer anti-inflation rules; the 2-hourly cron was shipped then reverted to 06/14/22. (`72d93a9`, `cc14dc3`, `859662f`)

### 2026-08
- 08-27: verbosity guards: bullet cap, tweet excerpts, drift tripwires. (`165af44`)
- 08-23/24: usage monitoring reads unified rate-limit headers; four new integrity checks; scrape.do tries without rendering first (about 5x fewer credits). (`9e8e7d0`, `ac0930a`, `72eae04`, `2925342`, `b23eaff`)
- 08-23: reliability: dedup fail-open fixed, stalled-batch guard, orphan sweep, real quota monitoring. (`74899d0`)
- 08-19: nightly invariant DM stops crying wolf. (`399422e`)
- 08-14: hotfix scoping the cluster summary to its batch. (`edc24d9`)
- 08-13: review fixes: scorer calibrated from Mike's 38 steering adjustments, merges move child rows to the survivor, remaining silent story-droppers closed, agent update tools hardened and EI budget enforced, loud migrations and backup alerting, feed list payload slimmed with prefetch, event updates legible to returning readers, dark mode restored. (`b7cddcb`, `4655615`, `e94d8ac`, `613f3a8`, `ea138da`, `3bf067e`, `a4b7cad`, `4212a20`, `de8508d`, `219453a`)
- 08-09 to 08-13: compose pins project name and database volume after prod came up on an empty volume; deploy verifies the data, not just health. (`9eb11af`, `1530fca`, `5082dfb`, `47c63c6`)
- 08-09: progressive Claude token expiry reminders. (`aabe9ac`)
- 08-11/12: event updates become append-only with a separate edit log; revisions are recorded, not just new facts. (`22f08d4`, `ff2a84e`)
- 08-04: deploy refuses to run while a pipeline run is in flight. (`46e3dd7`)
- 08-03: dated Updates section and "Update history" on events; Grok live-research fallback for content-starved clusters; curator-summary fallback so blocked publishers are not dropped; scrape.do allowlist and quota-recovery alert. (`3dcec90`, `2a4fe89`, `76b8ae0`, `bb4c84c`, `fcc0264`, `86c2a9d`, `d9948c0`, `319471f`, `79ff0dd`)

### 2026-07
- 07-27: ingestion falls back to the curator summary instead of dropping unfetchable stories. (`1cb2f23`)
- 07-26: scrape.do discipline: paywall skip-list and quota alert. (`fea4ea4`)
- 07-20 to 07-22: hardening and coverage: dedup window, run telemetry, alerts, new sources, CNBC fallback, Meta/NYT dropped; Grok x_search sweep adapter; one global AI-policy query replaces regional GNews feeds; dependency tree locked after a lost numpy silently broke clustering. (`d7c7219`, `7ee5f13`, `3065b99`, `029bb27`, `ad7cbe7`, `8593966`, `ec85384`, `4026a98`, `c012981`)
- 07-20: Umami analytics variables forwarded to the web build. (`62efabd`)
- 07-07: Daily Top groups by the viewer's timezone, not UTC. (`6da53f8`)
- 07-04: security and infra audit fixes: pipeline lock and SSRF guard, API rate-limit IPs and cache scoping, frontend XSS/crash guards, container log and resource caps. (`b9236ce`, `c8a4e3c`, `71e39b2`, `ae2159f`)

### 2026-05 and 2026-06
- 06-06: ingestion no longer holds database transactions across HTTP calls; dedup runs without extended thinking. (`2ffab41`, `9be59a6`)
- 06-05: SDK overhead cut on dedup and event intelligence. (`12b53d4`)
- 05-13: /admin/health diagnostics and Umami analytics tracker. (`03ac2be`, `508438f`)
- 05-11: scrape.do fallback on 403 and Alpha Signal newsletter reactivated. (`1aad669`, `3403884`)
- 05-01: event modal navigation by arrows, swipe or chevrons. (`c2c4c05`, `21f0c57`, `ec39640`)

### 2026-04
- 04-06/07: LLM usage tracking and admin usage dashboard (date range, Grok cost from the authoritative figure); event calendar killed (see Decisions). (`0ce897b`, `bba6cf4`, `294df52`, `9cc4e1d`, `26ea977`)
- 04-07/08: ghost-cluster re-scoring leak fixed; invariant checker and runbook; Daily Top gets Outlook-style day buckets. (`6033520`, `9bb1a37`, `798fb90`, `8d9dda7`)

### 2026-03
- 03-28 to 03-31: AI event calendar built (submission, admin approval, Luma ingestion, geocoding, Sonnet page enrichment). Removed 04-07. (`2c3cd5b`, `abe4428`, `4d20763`, `eb5c9d7`)
- 03-30: contextual "Updated Xh ago" timestamps; admin delete for events. (`c7cf9dd`, `41afce6`)
- 03-26: rebrand to Goblin News with new header, OG tags and about page. (`17bf77a`)
- 03-23 to 03-25: community voting with reputation-weighted scores; admin score adjust, category change and share; sentiment re-check pass; opinion-vs-fact guardrails; admin auth from the Discourse admin flag; security hardening. (`0990568`, `4617810`, `ca9f885`, `2768d3c`, `d5f55f7`, `876f91f`, `2d36607`)
- 03-16: bookmarks, day-group headers with infinite scroll, signal-score filter, full-content RSS feed. (`550142c`, `ec9349a`, `111fd37`, `46f4208`)
- 03-15: default sort is daily top. (`3f36ba9`)
- 03-12/13: pipeline audit fixes (advisory lock, cluster ID collisions, post-clustering embedding verification), Google News URL decoding, security hardening. (`f33a4c0`, `ec2942a`, `990692c`, `ecd61a5`, `045a857`, `e8b84fb`)
- 03-11: login via Discourse SSO with read-state tracking, discuss flow creating forum topics, related events, RSS endpoint, mobile fixes, pipeline v2 source-quality overhaul (extraction chain, quality gate, URL dedup, source expansion). (`09fbff5`, `63a3ec3`, `6e92e4b`, `ebbee7f`, `e085db4`, `0d3c9d7`)
- 03-10: initial commit and first production deployment on Hetzner; header, sidebar and mascot polish. (`aa40158`, `93fb18a`, `cee291e`)
