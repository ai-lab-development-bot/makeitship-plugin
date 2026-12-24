---
name: site-check
description: >
  Crawl the live site and report what is broken for visitors and for search engines: pages and
  links that do not open, redirect chains, pages kept out of the index, repeated or missing
  titles and descriptions, pages without a main heading, pages no link leads to, pages with
  almost no text. Use when the person asks to check the site for broken links or pages, to run a
  site check, a crawl or a technical SEO audit, asks whether anything broke after a release or a
  redesign, mentions 404s, redirects, duplicate titles, missing descriptions, orphan or thin
  pages, or asks for the result of a check started earlier. Not for page speed
  (`page-speed-audit`) or for whether Google indexed a page (`improve-seo`).
---

# Site check

Without the makeitship MCP server connected this skill does nothing: say so and point the person at the Connect agent page of their Makeitship dashboard.

Tools, as the plugin exposes them: `mcp__plugin_makeitship_makeitship__start_site_crawl`, `…__get_site_crawl_results`, `…__list_releases` (the release a check follows), and for the board `…__list_tasks`, `…__get_task`, `…__add_task_relation`. The task is created through `create-task`.

**Search data belongs to a paid plan and has a monthly allowance.** A tool that answers with the plan's note, or that the allowance is used up until a date, is not an error and is final: say in one line what it says. The tools give no amounts and you state none.

## Who you are working for

The person is most likely the product owner. How to run the check and how to read it is yours. What goes on their board is theirs: the check ends in **one proposed task**, created on their yes.

## 1. Start the check

The check reads the workspace's live site. It runs when the person asks, never on your own initiative and not as a step of a release.

- **How many pages**: enough for the whole site when you know its size (its sitemap, its page list), up to the maximum the tool states. When the site is larger than the maximum, say before you start that the check covers a part.
- **With scripts run or without**: without, by default. Ask for the rendered read only when the pages' own HTML is empty without scripts — look at one page's source first. It uses the allowance much faster: say so, without amounts, before you choose it.
- **After a release**: when the person says the check follows a release, name that release in the call, so the check is tied to it.
- A check that is already running or finished today is read, not started again: ask `get_site_crawl_results` for the latest one first when the person asks "what did the check find".

Tell the person it takes a few minutes.

## 2. Collect the result

`get_site_crawl_results` answers how far the check is, or what it found. Reading it uses nothing more of the allowance.

- Ask again after a minute or two, a few times. Do the board reading of section 3 while you wait.
- When you cannot wait in this conversation, say that the check is running and that its result stays stored: asked again later, read the latest check.
- A finding is what the crawl saw at that moment. Before you put a page that "does not open" into a task, open it once yourself.

### The pages with the least text

The result ends with the pages that have the fewest words, each with its count. It is a count of the whole page, its menu and footer included, and not a finding: the platform calls no page thin. Whether a page is thin is yours to judge, in this order:

1. **Nearly every page has almost no words**: the site builds its content with scripts, and the count says nothing. Say so, and offer the check that runs the scripts (section 1). No page goes into the task as thin.
2. **Open each page you would call thin** and look at what a visitor gets. A page goes into the task only when it should answer a search and gives almost nothing: a category or filter page with one or two products, a product without a description, a page of a few lines made automatically.
3. **A page that is short by nature is not thin**: contact, sign-in, cart, legal pages, a page that only lists links to others. Leave it out without a word.
4. **Group the thin pages by what they share** (the same kind of automatic page, the same template), each group with its addresses and one line on what would make these pages worth finding: more content, or keeping them out of search.

When the list holds no thin page, say nothing about it in the task.

## 3. One task with every finding

1. **Read the board first**: open tasks that came from an earlier site check (`list_tasks`, then `get_task` for their lists).
2. **Leave out what an open task already lists.** A finding that is in an open earlier site-check task is not listed again and that task is not edited: the new task names it in one line ("22 pages without a description are already in #48") and is related to it (`add_task_relation`, `related`).
3. **Propose one task** holding every remaining finding, grouped by kind, each with its addresses, in this order: pages that do not open; links that lead nowhere (the page they are on and where they point); redirect chains (each chain, start to end); pages kept out of the index that should be in it; repeated titles and descriptions (the pages that share each); pages without a title, a description or a main heading; pages no link leads to; thin pages, in their groups (section 2). For each kind, what a visitor or a search engine gets after the fix. Create it through `create-task` on the person's yes.
4. **Nothing new found**: say so, with what was checked and how many pages, and create no task. Nothing left after step 2: say that everything found is already in the earlier task, and create no task.

- One task, also when the kinds differ in urgency: the order above is the order of work, and the person can split it.
- The check writes no SEO report. A report belongs to a change that is measured in Search Console (`improve-seo`).
- After a release, a finding is "seen after the release", not "caused by it", until the release's own changes show the cause.
- Fixing is the task's work (`work-on-task`). "Check and get it fixed" is a yes to the work, not to a task the person has not seen: show the one task, create it on their yes, then start on it without asking again.
- `create-task` asks whether to add to an open task that covers the same request. Here the answer is already given: the earlier site-check task is never added to.

## Red flags

| Thought | Reality |
|---|---|
| "Broken pages are urgent; they get their own task, redirects another" | One task with every finding, in order of work. |
| "#48 has ten of these links; I'll add the four new ones to it" | The earlier task is not edited. The new task lists the four, names #48 and is related to it. |
| "They said get it fixed, so I create the tasks and start" | Propose the one task, create it on their yes, then work on it. |
| "I'll save the result as an SEO report with a baseline" | The site check writes no report. Its outcome is the task. |
| "The release went out yesterday; I'll run a check to be safe" | The check runs when the person asks. |
| "Rendered is more thorough; I'll use it" | Only when pages are empty without scripts. It uses the allowance much faster. |
| "The crawl is still running; I'll keep the conversation waiting" | Say it is running and stored; read the latest check when asked again. |
| "Nothing was found; a task records that the check ran" | Nothing found is an answer, not a task. |
