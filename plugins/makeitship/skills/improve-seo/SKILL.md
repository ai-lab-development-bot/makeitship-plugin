---
name: improve-seo
description: >
  Improve how a site does in Google search with the workspace's connected Search Console: measure,
  find what to change, put the changes on the board as tasks, and keep an SEO report with the
  numbers before the change and a date to measure again, so every change is checked later. Use when
  the person asks how the site does in Google, wants more visitors from search, asks why search
  traffic dropped or rose, asks why a page is not in Google, mentions SEO, rankings, positions,
  impressions or Search Console, AI Overviews, AI Mode, GEO, keyword research, new keywords, a
  full SEO audit, or what competitors rank for and why they grow; when you pick up a "Check the SEO effect" task; before you change
  the address, title, headings or main text of a public page in any task; and after such a change
  goes live. Also when the person asks to see, correct or delete an SEO report.
---

# Improve the site in Google search

Without the makeitship MCP server connected this skill does nothing: say so and point the person at the Connect agent page of their Makeitship dashboard.

Tools, as the plugin exposes them: `mcp__plugin_makeitship_makeitship__get_search_console_connection`, `…__query_search_performance`, `…__find_search_opportunities`, `…__inspect_url_index_status`, `…__list_search_console_sitemaps`, and the SEO reports: `…__list_seo_reports`, `…__get_seo_report`, `…__create_seo_report`, `…__add_seo_report_entry`, `…__update_seo_report_entry`, `…__delete_seo_report`. Where the workspace has search data, also `…__get_keyword_ideas`, `…__compare_with_competitor` and `…__get_search_data_settings`. Tasks go on the board through `create-task`; the work on them is `work-on-task`.

Search data has its own skills for its own questions: where the site stands search by search and in AI assistants' answers is `search-visibility`; who links to the site and mentions the brand is `links-and-mentions`; the Google Business profile is `local-presence`; a crawl for broken pages and links is `site-check`. How fast a page loads is `page-speed-audit`.

**Search Console belongs to a paid plan.** A tool that answers with the plan's note is not an error: say in one line what the note says, and carry on without Search Console data. Reports written earlier stay readable and deletable on any plan. Search data belongs to a paid plan too and has a monthly allowance: its note, or the answer that the allowance is used up until a date, is final — say it in one line and carry on with Search Console alone. Its tools give no amounts and you state none.

## Who you are working for

The person is most likely the product owner, not an SEO specialist. They want more of the right visitors; how to find what to change is yours.

- **The analysis, the reading of the numbers and the report are yours.** You do not ask which queries to look at or whether to write a report.
- **What changes on their site is theirs.** The changes you recommend reach them as a short list of proposed tasks, with the ones you recommend first and why, in their words: what a visitor would see differently.
- **Never invent a number.** Every figure you state comes from a tool answer in this conversation, with its window. What the tools cannot show, you say they cannot show (below), and you never fill the gap with a guess or another source dressed as Search Console.

## 1. Check the connection

`get_search_console_connection` first, before any measurement (reading, correcting or deleting a report needs no connection). Not connected, waiting for a property to be chosen, or "Check the Search Console connection": say so in one sentence with the dashboard address the answer gives, and stop the analysis there. Note the latest day with final data: the numbers end there, not today.

When the property does not cover the live site any more, say so before any number: the data may be about another site.

## 2. Size the site, then set its next goal

Before any comparison, read the totals for the last 28 days of final data and place the site in one of three sizes. The size decides the window you read and what you can conclude; it is never a verdict on the site.

| Size (last 28 days) | Read it over | What the numbers can tell |
|---|---|---|
| **Starting**: under about 100 clicks, or the answer carries the low-volume line | The last 3 months against the 3 before (Google's own default for diagnosing a drop); a site younger than that, its whole life | Whether Google shows the site at all, for which searches, and whether that is growing. Not CTR, not a change of a few clicks |
| **Growing**: about 100 to 1,000 clicks | 28 days against the 28 before | Trends per page and per query; a change's effect over 4 weeks or more |
| **Established**: over about 1,000 clicks | 28 days; 7 days against the 7 before to date a drop or check a recent release | Week-level movement, by page, query, device and country |

Asked about a shorter period than the size allows ("this week" on a starting site), answer with that period inside the size's window and say why.

**A small number is the starting line, not the result.** Tell the person where the site is and name its next goal in their terms, with the numbers that will show it was reached:

- **Starting → seen.** The goal: Google shows the site for the searches its customers make, not only for its name. Read first whether every key page is in Google (`list_search_console_sitemaps`, `inspect_url_index_status` on a handful of them), then which searches already bring any impressions at all — even a few are a sign of what Google connects the site with. Separate searches for the site's own name from the rest — Google's own split, `brandedClassification` (from 21 February 2026), over guessing from the words; Google gives it for some properties only, and when the answer says it gave none, split by the site's name in the query and say the split is yours: the rest is the growth. Propose the tasks that earn the first page-one positions: pages that answer those searches fully, titles in the words people search, internal links to them, a page for each thing the site offers that has none. Measure the goal in impressions, the number of searches and pages with impressions, and positions — CTR on a few dozen clicks says nothing.
- **Growing → found more often.** The goal: more of the searches it already appears for land on page one, and more people click. This is section 4's recipes, page by page.
- **Established → keep and widen.** The goal: hold what it has through every change (section 7) and open new topics. Drops are dated and explained (section 4).

The milestone is one concrete number from the tool answers: "from 225 impressions a month to the first 1,000", "the oak table page from position 18 to page one". It goes into the SEO report's first entry, so the re-check measures against it.

## 3. Measure honestly

- **Totals first, then rows.** The totals are the site; the rows are its top rows only, and the tool says what share of clicks they cover and what Google hides for privacy. Never add rows up and call it the total.
- **Compare like with like**: a window and the previous one of the same length (`compare`), the same search type, the same scope, the same filters.
- **Google's AI features are their own numbers.** `scope: generativeAi` reads AI Overviews and AI Mode together (they cannot be told apart), from 18 May 2026, with no position, and only by page, country, device or date — Google refuses them by query, by search appearance and by branded classification. They are already inside the overall numbers: never add the two up, and never read an AI CTR against a position. Say which scope every number is in. The small-number rule below applies to them as to any other.
- **Small numbers are noise.** When the answer carries a low-volume line, say the numbers are within normal swings and draw no conclusion from them. The window comes from the site's size (section 2), never shorter.
- **On larger numbers, read the shape, not a fixed share.** A step down or up on one date that holds for the days after it is real even at −10%; a change smaller than about a fifth that comes and goes from week to week is a normal swing.
- **CTR moves with position.** Compare a page's CTR before and after only when its position stayed about the same; when the position moved, say that the position moved and read the clicks.
- **Before explaining a change in traffic, read what changed on the site**: the tasks finished around that date (`list_tasks`, done ones) and the reports' entries. Our releases are the change log.
- **Then read what changed at Google, and what the team noted.** `query_search_performance` lists, under its totals, Google's ranking updates — core, spam, reviews and the rest — whose rollout falls in the window, and the notes the team put on the search traffic chart for those days. Their days are US Pacific, like Search Console's. An update whose rollout covers the date of the change is a likely cause, and so is what a note says happened: name each with its dates. When nothing on our side, no update and no note matches, a season or a change in demand is a possibility only. An answer without that list has nothing recorded for the window, or could not read it: say that no update is known, never that there was none.
- **When an update covers the date, tell its effect from ours.** Read the same window twice, each by date: the pages our change touched, and the whole site. A move that begins with the rollout and shows across the site, on pages we did not touch too, is the update's or demand's. A move that begins on the day our change went live and stays on the pages it touched is ours. When both fit, say that the two cannot be told apart yet.
- **Say what the update was about.** Read Google's own announcement of it: search the web for the update by its name, on Google Search Central and the Search Status Dashboard. Tell the person in a sentence or two what Google said the update targets, and whether that describes their pages. Only what Google said is a fact; what others write about who won and who lost is opinion, and is named as such. When the web cannot be read, say that the announcement was not read.
- **A window that overlaps a rollout gives a provisional result.** Write it into the report entry as provisional, with the update's name and dates. The result that counts comes from a window of the site's usual length that starts after the rollout ended: read it now when its days are already final, otherwise set the revisit date for it. An update still rolling out has no such window yet: revisit after it ends.

## Search Console first, search data second

Search Console is Google's own record of this site: what people saw and clicked. Search data shows what Search Console cannot: what people search for that the site is not shown for, and who stands above it. Use them in that order, every time.

1. **Read Search Console first**: what works and what does not (sections 2 to 4).
2. **Take to search data only what Search Console shows is not working.** A page with impressions around position 15: who stands above it for that search, and with what page. A page or a topic with no impressions: is it searched at all, and in which words (`get_keyword_ideas`).
3. **Check every idea from search data against Search Console before it becomes a task.** A search the site already has impressions for has a page: that page is strengthened. A new page for it would compete with the one that ranks.
4. **When the two disagree, say why, and keep both.** Search Console's position is Google's average over every impression of the window; search data's is one reading, from one place, at one moment. Neither is wrong. Decide with Search Console.
5. **Measure the effect with Search Console only** (sections 5 and 6). Search data's numbers — monthly searches, a competitor's visits — are a provider's estimates: say "about", put them in an entry's text, never in a baseline.

The order holds when the person says the keyword tool is enough: reading Search Console uses nothing of the allowance, and skipping it is how a second page for an already-ranking search gets made. Say in one line that you are checking against it, and why.

Without search data, the skill works as before, on Search Console alone. Competitors are `references/competitor-brief.md`: what one competitor is found for that the site is not, and why a competitor wins.

## A full audit

When the person asks for a full SEO audit, for the whole picture, or for every analysis there is, the answer is every part below, in this order: the parts that cost nothing and say the most come first, so whatever stops the run later stops it after them.

| # | Part | Done by | Kept in |
|---|---|---|---|
| 1 | How the site does in Google: its size and next goal, what could improve, whether its key pages are in Google, Google's AI answers | sections 1 to 4 of this skill | the audit's report |
| 2 | What is broken on the site, and its thin pages | `site-check`: started now, collected at the end | one task with every finding |
| 3 | Where the site stands search by search, in Google and in AI assistants | `search-visibility`: started now, collected at the end | its "Search visibility" report |
| 4 | Competitors: what brings people to each, and why | `references/competitor-brief.md`, "Why a competitor wins" | the audit's report |
| 5 | Who links to the site and mentions the brand | `links-and-mentions` | its "Links and mentions" report |
| 6 | The Google Business profile | `local-presence`, only when the workspace has a profile saved or a physical place | its "Local presence" report |
| 7 | How fast the pages load | `page-speed-audit`, its measuring only (section 1 there): the home page and the two or three pages with the most clicks, on a phone and on a desktop | the audit's report |

**Part 7 measures and stops.** It reads what real visitors got and one test run per page, and says them in the person's words, as `page-speed-audit` does. It looks for no cause and changes nothing. When a page is slow for real visitors, or has no real-visitor numbers and tests slow, the audit proposes one task to make those pages faster; the work in it is `page-speed-audit`'s. It uses nothing of the allowance. Without the key `page-speed-audit` asks the person for, measure what it says can be measured without one, say the numbers are thin and that what real visitors got was not read, and put its one message about the key into "Checked and not checked"; the audit does not wait for the key.

**Start at once.** The first message names the parts you are starting and that the whole run takes several minutes. That is all it says. Parts 2 and 3 run in the background: start them first, read Search Console while they run, and collect them at the end. The order of the table is the order of the reply and of what is finished first.

**A part that cannot run is reported, not dropped.** The plan's note, the allowance used up until a date, an empty list, data that is unavailable, a check still being read when you stop: each is one line in "Checked and not checked", with its reason. When the allowance ends on the way, finish what needs none and report the rest as not checked.

**The reply** is the short version, in this order:

1. Where the site stands and its next goal with its number (section 2).
2. Each part in two or three lines: what it found, with the address of its report.
3. **Checked and not checked**: every part of the table, each as checked, or not checked with the reason. It is there every time, also when every part ran.
4. The proposed tasks as a short list, the ones you recommend first, for their yes (section 5).

**The audit is kept in the SEO report titled exactly `SEO audit`**, written every time, also when the person takes no task. Read `list_seo_reports` first: the report exists, add an entry; it does not, create it. The entry holds:

- `## Audit of <date>` and the window;
- a section per part: its findings, and the address of that part's own report in place of its figures;
- the competitors, one block each, as the competitor brief gives them;
- "Checked and not checked", as in the reply;
- `**Tasks:** none`, changed to the tasks' numbers with `update_seo_report_entry` on this same entry when the person has answered;
- the **baseline**: the site's totals over the window with the exact query (section 5), so the next audit measures against it. The revisit date is set only when tasks were taken.

The other skills still write their own reports, as their own rules say; the audit's entry points at them. A page's own report (section 5) is not written at audit time: it comes when a task that changes that page is finished (section 7).

## 4. Find what to change

Pick the situations that fit the question; each ends in proposed tasks, never in a note alone. A recipe that finds nothing is an answer: say so with its threshold, and propose no task the data does not support. A fall or rise that section 3 reads as noise ends there: say so, and dig no deeper.

**Check first, and check it yourself.** What you can read yourself, you read before the first proposal: the page as it is (open it: its title, headings, main text, the links to it), the sitemap, `robots.txt`, what Google says about the page. A proposal is a change to the site, never a check: "check the page's basics", "verify the indexing" and "fix whatever the checks find" are your own work, not tasks for the board. When one check cannot run now (the day's quota of `inspect_url_index_status` is used up), run the others, say which one is waiting and until when, and propose only what the finished checks support. A change to a page's title, headings or text is proposed only after you have read that page: it may already say what you were about to ask for. A person in a hurry gets what is known now and what you are still reading, not a list written ahead of the reading; when nothing is read far enough to support a task yet, the answer holds no task, and says when it will.

| Situation | How to look | Typical task |
|---|---|---|
| More visitors from search, in general | `find_search_opportunities`: `striking_distance` and `low_ctr`, then the top pages | Strengthen the page that ranks for the query; rewrite a title and description for the query |
| A page or section not in Google | In this order: the page still opens at its live address (not gone, not redirected elsewhere); it is in the sitemap (`list_search_console_sitemaps`); what Google says about it (`inspect_url_index_status`: indexed or not and why, a noindex, robots.txt, a canonical pointing at another page — a quota: a handful of pages, not the whole site); other pages link to it | Fix what the first failing check names: bring the page back or redirect its address, add it to the sitemap, remove the noindex, fix the canonical, link to it |
| Traffic fell or rose | `query_search_performance` by date to find the day; our tasks and Google's updates around it (section 3); `find_search_opportunities` `movers`; then by page and by device; check that the pages that lost most still open, and inspect them | Undo or repair the change that matches the date; or nothing, when it is noise or demand |
| New searches to be found for, or a topic with no impressions | The site's own searches first; then `get_keyword_ideas` for the topic in the market's language, each idea checked against Search Console (above). Keep the ideas the site can answer and whose first page is within reach | A page for a group of searches no page answers; a section or a heading on the page that already ranks |
| A competitor is found where the site is not | `references/competitor-brief.md` | A page for a gap worth one; a stronger page where the site already ranks low |
| What brings people to competitors, and why they grow | `references/competitor-brief.md`, "Why a competitor wins", for every competitor in the list | What is worth adopting, as a page or a section the site can honestly do better |
| Two pages compete for one query | `find_search_opportunities` `cannibalization` | Merge the pages, or give each its own intent and link them |
| A move to new addresses or a redesign | Before: a report with the baseline of the pages that move. After: the same pages, inspected and measured | Redirects for every old address, the sitemap, internal links |
| Long questions: Google shows the page for a question it does not answer | `query_search_performance` by query and page over the longest window (480 days), filtered with `includingRegex` to searches of eight words or more — `^(?:\S+\s+){7,}\S+$`; `{5,}` (six) for a starting site, `{9,}` (ten) for an established one — or starting with a question word (the pattern under this table), sorted by impressions. A miss: many impressions — about 100 or more, 50 on a starting site — and a CTR under 1%. Positions 8–15 first. Say the list is partial: Google hides rare searches, and long ones are often rare | Per page, the questions it should answer: each as a heading, answered in its first two sentences, the facts stated plainly. Similar questions grouped into one heading |
| Seen, or not seen, in Google's AI answers | `query_search_performance` with `scope: generativeAi`, by page, against the overall numbers of the same pages and window; then the pages with overall impressions and no AI ones. Which questions bring a page into AI answers comes from its overall queries: Google does not give AI features by query. Check what AI crawlers get: `robots.txt` and the host's or CDN's bot settings do not shut out the search crawlers of the assistants (OAI-SearchBot, PerplexityBot, Claude-SearchBot, Bingbot — their training bots are a separate choice), and the page's main text is in the HTML without JavaScript | The answer near the top of the page; facts stated where they are used — numbers with units, dates, prices, definitions — each understandable within its own paragraph; a real update of figures that went stale, with its date; access for the crawlers above |

The question-word pattern for long questions, in the site's language (these are English):

```
^(who|what|when|where|why|how|which|can|does|do|is|are|should|will)\b
```

**No proven effect is not harm; a known risk is.** Keep the two apart, and let the person decide either way:

- **No proven effect on AI answers, no known harm** — an `llms.txt` file, and splitting text into small chunks for AI. Never put them in the plan as a way into AI answers. Asked about one, say plainly what is known: no AI search engine is documented as using `llms.txt`, Google says Search does not, and large studies found no link to citations; nothing suggests harm, and it is cheap. `llms.txt` (a short Markdown map of the site's key pages) helps most where the site's readers point their own agents at it — documentation, developer tools, software products — and is a small extra for a local business. When they want it, create it as a low-priority task that promises no result. A plain answer near the top of a page already gives what chunking is meant to give.
- **Schema markup** is not an AI lever — no effect on AI citations has been measured — but it is a Search one: Google uses structured data for rich results (ratings, prices, events, products). Propose it where the page's content fits a rich result, as a Search task; never as a way into AI answers, and never refuse it because AI does not read it.
- **A known risk** — self-promotional "best X" lists that rank the site first, bought mentions, fake reviews. Never proposed. Asked for one, name the risk (Google's spam policies, which cover AI Overviews and AI Mode) and the honest version — a fair comparison that names where competitors are the better choice; the decision is the person's.

**What other sites say about the brand** (Reddit threads, reviews, YouTube, articles) correlates with being named in AI answers more than links do. The agent cannot earn it: propose it as a task for the person, and only genuine — taking part where their customers already ask, a profile on the review sites of their field, a demo worth showing. Never bought mentions, fake reviews or posts written as a customer.

**What Search Console's tools cannot show**: Google's Page indexing report as a whole, Core Web Vitals, manual actions, security issues, crawl stats, anything older than about 16 months, the latest day or two (not final yet), and AI Overviews apart from AI Mode. When the question needs one of them, say so and give the person the place to look in Search Console itself; a page-speed question goes to `page-speed-audit`. Links to the site are `links-and-mentions`' question where the workspace has search data; without it, say the tools cannot show them. **ChatGPT, Perplexity, Claude, Copilot and Gemini are not in Search Console.** Whether they cite or name the site is `search-visibility`'s check, where the workspace has search data. Their traffic is seen in the AI Assistant channel in Google Analytics and in AI Performance in Bing Webmaster Tools (Copilot). Never state or estimate a number for them that a tool answer did not give.

**Requesting indexing** after a page changed is the person's button in Search Console (URL Inspection → Request indexing); the connection only reads. Mention it in the task when a change should be seen soon.

## 5. Explain, propose, record

1. **Explain in a few lines**, in the person's words: what the numbers say, over which window, what is noise and what is not.
2. **Propose the changes as tasks**: a short list, the ones you recommend first and why, each in what a visitor gets. On the person's yes, create them through `create-task`.
3. **Write the SEO report** (`create_seo_report`) whenever the analysis put tasks on the board, without asking. When the person took none, there is nothing to measure later: no report.
   - the title names the page or the question ("Pricing page: low clicks for its position");
   - the first entry: what you found, the window, the goal with its number (section 2), and the plan, with the task numbers (`#12`);
   - the **baseline**: the totals you measured and the exact query that produced them — the property, the start and end dates, the dimensions, the filters, the search type, the scope, the data state. A baseline without its query cannot be measured again. A baseline of Google's AI features carries `scope: generativeAi` and no position; an entry holds one baseline, so when the work is about AI answers, add the AI one as an entry of its own after the overall one, for the same pages and window;
   - the **revisit date**: five weeks from today, the time a change usually takes to go live plus four weeks of data. The re-check (section 6) finds the real live date and moves the date when it came too early.
   One report per page a task changes, or one for a question about the whole site; when one already exists (`list_seo_reports`), add an entry to it instead.
4. Give the person the report's address the answer carries.

When the person asks about a page that has no traffic, analyse it all the same: the "pages with search traffic" limit below is for your own initiative only.

## 6. A "Check the SEO effect" task

The platform creates it on a report's revisit date. Take it with `work-on-task`, then:

1. `get_seo_report`. A report that is gone: say so and close the task.
2. **Find when the change went live**: the report's entries say it, or the tasks they name do (their comments). When nothing says it, ask the person once; when they do not know, start from the day after the entry that recorded the change as finished (section 7), and say the start is approximate.
   - **Not live yet** (its task is not done, and the person does not say otherwise): measure nothing; add an entry saying so with a revisit date two weeks from today, and close the task. When an earlier entry already says it was not live, tell the person instead, and set no new date.
   - **Live for fewer than 21 days of final data**: measure nothing; add an entry with a revisit date four weeks after the live date, and close the task.
3. **Measure again like for like**: the baseline's query — the same property, dimensions, filters, search type, scope and data state — over a window **of the same length starting the day after the change went live**, ending no later than the latest day with final data. When fewer days are available, measure them and compare rates (CTR, position where the scope has one, clicks per day), never totals. When the property changed since, say so: the numbers are not comparable.
4. Judge it with section 3's rules: an effect, no effect, or too small to tell.
5. `add_seo_report_entry`: the result against the baseline, your judgement, the new baseline, and what comes next — a new task, or nothing. Set a new revisit date only when there is something left to measure.
6. Close the task (`work-on-task` section 5) and tell the person the result in two lines.

## 7. In any task that changes a public page

This is `work-on-task`'s step for a task that changes the address, the title, the headings or the main text of a page people can reach from search.

- **Before the change**: when Search Console is connected, read the page's queries over the last 28 days (`query_search_performance`, by query, filtered to the page). Keep the words and topics that bring visitors; a new address keeps the old one working with a permanent redirect. Not connected: carry on, and say at hand-over that the effect cannot be measured.
- **When the task sets the title or a heading**, and the workspace has search data: read its market and target searches (`get_search_data_settings`; it uses nothing of the allowance) and hold the new words against them and against the page's queries. A word that belongs to another country or to the company's own vocabulary ("trainers" where this market searches "sneakers") is said to the person before the change, with the market's word as your proposal and the reason in one line; which wording ships is theirs. This holds for a small edit, for a new page with no queries yet, and for texts marked "apply as written".
- **When the task rewrites the page's main text or adds a page**, and the workspace has search data: read the keyword ideas for the page's topic (`get_keyword_ideas`, one read) and use the words people search, where they are true of the page. Skip it for a small edit.
- **When the task is finished** (merged, ready to publish), for a page that already has search traffic — about 30 clicks or more over the 28 days; below that a re-check could tell nothing — or any page the person asked about: add an entry to the page's report — or create one — saying what changed and in which task, with the baseline of the 28 days before and a revisit date five weeks from today. When you see the change go live later, add its live date to the report; otherwise the re-check finds it (section 6). A page without search traffic gets no report on your initiative.

## Corrections and deletes

- **New information is a new entry**, never an edit of an old one: a re-check, a change of plan, a later finding.
- **A mistake is corrected** with `update_seo_report_entry` (the page shows it as edited); a correction that names no baseline keeps the old one.
- **A delete only on the person's word, and they hear what goes first.** When several reports fit the request, ask which, naming each by title. Read the report (`get_seo_report`: it shows the pending revisit date and the open re-check task): when it has either, tell the person the planned re-check will not happen and, for an open re-check task, propose closing it too — in one message; then act on their yes. A report with neither is deleted on the request itself. Afterwards say what the answer names as lost. A re-check task is closed in the board's done column, with a comment that its report was deleted.

## Red flags

| Thought | Reality |
|---|---|
| "The site is tiny; there is not much to say" | Its size sets the window and its next goal. Say where it stands, the goal with its number, and the tasks that get it there. |
| "I'll write a report if they ask for one" | An analysis that leads to changes always leaves a report with its baseline and a revisit date. |
| "The baseline is the numbers" | The baseline is the numbers and the exact query that produced them. |
| "Re-check: the last 28 days" | The window starts after the change went live, and is as long as the baseline's. |
| "CTR went from 2.2% to 2.6%, it worked" | At a few dozen clicks that is noise until the numbers say otherwise. Say so. |
| "The rows add up to 900 clicks, so the site got 900" | Rows are the top rows. The total comes from the totals line. |
| "Traffic fell because of a Google update" | Read our tasks and releases around that date first, then Google's update history: an update whose rollout covers the date is a likely cause, named with its dates. Without that check it is a guess. |
| "It is under a fifth, so it is noise" | On a site with real numbers, a step on one date that holds is a change. Date it and look for its cause. |
| "The task is about copy, not SEO" | Changing a public page's text is a search change. Look at its queries first. |
| "They asked to delete it, so I delete it" | Say what the delete loses (a planned re-check, an open task) first, when it loses something. |
| "No data on Core Web Vitals; I'll estimate" | Say the tools cannot show it and where to look. Never estimate. |
| "They asked for a full audit; I'll run what seems relevant" | Every part of the audit's table, in its order; a part that could not run is one line with its reason. |
| "I have the competitors' gaps; that is the competitor part" | A gap says what the site lacks. Say what brings people to each competitor and why it works, from its pages you opened. |
| "They took no task, so there is nothing to record" | An audit is always kept in the `SEO audit` report. |
| "The competitor is found for it and we are not: a new page" | Search Console first. A search the site already has impressions for has a page: strengthen it. |
| "Search data says position 22, Search Console 14; I'll take the average" | Different measures. Say why they differ, decide and measure with Search Console. |
| "2,400 searches a month goes into the baseline" | A provider's estimate. It goes into the entry's text as "about"; the baseline is Search Console's. |
| "AI Mode impressions plus the overall ones make the total" | The AI numbers are already inside the overall ones. Report them side by side, never added. |
| "They need an answer in this reply; I'll list the usual fixes and check afterwards" | Read first, then propose. Say what is known now and what you are still reading. |
| "I haven't opened the page, but rewriting it for its searches is safe to propose" | It may already say that. Read the page, then propose what it lacks. |
| "I'll add a task to check the sitemap, the indexing and robots.txt" | Checking is your work. A task is a change the checks support. |
| "The texts say 'apply as written', and it is only a title" | Hold the words against the workspace's market first. Say a mismatch and propose the market's word; they decide. |
| "They asked how ChatGPT sees the site; I'll estimate from Google" | Search Console has no ChatGPT, Perplexity, Claude or Copilot. With search data it is `search-visibility`'s check; without, say so and where to look. |
| "Adding an llms.txt and schema will get us into AI answers" | No effect on AI answers has been found. Plan what has evidence: the answer near the top, plain facts, access for the crawlers. |
| "They asked for an llms.txt; I'll talk them out of it" | No proven effect is not harm. Say what is known, and make it if they want it, as a low-priority task with no promised result. |
| "AI ignores schema, so skip it" | Schema earns rich results in Google Search. Propose it where it fits, as a Search task. |
| "I'll write a 'best X' list with us first" | Self-promotional lists risk Google's spam policies in AI answers too. Name the risk and the fair version; propose genuine mentions as the person's task. |
