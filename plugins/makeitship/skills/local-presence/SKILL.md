---
name: local-presence
description: >
  Check how a business with a physical place looks on Google — its Business profile, its
  reviews, the questions people asked, and its place in the local results and on Google Maps —
  then propose tasks and keep the trend in the workspace's "Local presence" SEO report. Use when
  the person asks how the business looks on Google Maps or in "near me" searches, about the
  Google Business profile, its rating, reviews or unanswered reviews, opening hours or
  categories on Google, local SEO, the local pack, or asks to answer reviews.
---

# Local presence

Without the makeitship MCP server connected this skill does nothing: say so and point the person at the Connect agent page of their Makeitship dashboard.

Tools, as the plugin exposes them: `mcp__plugin_makeitship_makeitship__get_search_data_settings`, `…__update_search_data_settings`, `…__check_local_presence`, and the SEO reports: `…__list_seo_reports`, `…__get_seo_report`, `…__create_seo_report`, `…__add_seo_report_entry`, `…__update_seo_report_entry`. Tasks go on the board through `create-task`.

**Search data belongs to a paid plan and has a monthly allowance.** A tool that answers with the plan's note, or that the allowance is used up until a date, is not an error and is final: say in one line what it says, and report what was read before it. The tools give no amounts and you state none.

## Who you are working for

The person is most likely the owner of the business. Reading the profile and preparing the work is yours. **The profile and every public word under the business's name are theirs**: you never post a review reply, answer a question, or edit the profile — also when a browser tool could do it and the person says "do it yourself". You never ask for, accept or use their Google password. You write the replies; they post them.

## 1. The profile and the lists

`get_search_data_settings` first.

- **No Business profile saved**: find it with `check_local_presence` (`find_profile`, the business's name as the site writes it, and its city). Save a profile without asking only when its address or its phone is the one the site itself shows, and say which you saved. In every other case — several candidates, none that matches, a site that shows neither — name your pick and ask the person to confirm: a wrong profile sends every later check to someone else's business. Save with `update_search_data_settings`, naming only that list.
- **No target searches**: the place in local results cannot be read. Fill the list as `search-visibility` says ("Keeping the lists"), with what a customer nearby types: the service and the city, the service "near me".
- A business with no physical place or service area has no profile to check: say so.

## 2. The check

1. `check_local_presence` (`check`): categories, rating, number of reviews, how complete the profile is, the questions and which have no answer, and the place in local results for the first target searches.
2. `check_local_presence` (`reviews`): the latest reviews with whether the owner answered. They are read in the background: when the answer is a reference, ask again with it after a minute; that read uses nothing more.

The place in local results is one reading from one point of the market: on a phone a street away the order differs. Say "in this check", and compare only with the previous entry.

## 3. Write the entry — after every check

The workspace keeps **one** SEO report titled exactly `Local presence`. Find it with `list_seo_reports`; when there is none, create it with this check as its first entry. Every check adds an entry (`add_seo_report_entry`), **with tasks or without**, so the trend has no gaps. No baseline and no revisit date: those belong to Search Console measurements.

Read the report's previous entry (`get_seo_report`) for the "Previous" column. The entry, in this shape every time:

```markdown
## Check of <date>

| Figure | Now | Previous | Change |
|---|---|---|---|
| Rating | 4.3 | 4.4 | −0.1 |
| Reviews | 118 | 109 | +9 |
| Latest reviews without a reply | 7 of 20 | 4 of 20 | |
| … of them one or two stars | 2 | 0 | |
| Questions without an answer | 2 | 2 | 0 |
| Gaps in the profile | 1 | 3 | −2 |

| Search | Place now | Previous |
|---|---|---|
| dentist lviv | 6 | 8 |

**What stands out:** <two or three lines: the gaps by name, what the unanswered reviews are about>

**Tasks:** <#12, #13, or "none">
```

A figure that was not read this time is "—", never carried over. "Gaps in the profile" counts what the profile lacks, without the unanswered questions, which have their own row. The entry holds no reviewer's name and no review text: counts and themes only.

Write the entry as soon as the check is read, before you wait for an answer about tasks: its last line is `**Tasks:** none`. When the person takes tasks afterwards, put their numbers into that same entry (`update_seo_report_entry`); nothing else in it changes.

## 4. Explain and propose

Explain in a few lines, then propose tasks as a short list, the ones you recommend first. On the person's yes, create them through `create-task`, and put their numbers in the entry.

| Finding | Task | Whose |
|---|---|---|
| Reviews without a reply | Reply to them: each review with its drafted reply, low ratings first | The person posts; you draft |
| Questions without an answer | Answer them: each question with a drafted answer from what the site says | The person posts; you draft |
| Gaps in the profile | Fill them: each gap, and the value from the site where it has one | The person edits |
| The site and the profile disagree (hours, address, phone) | Make them agree: on the site it is yours (`work-on-task`); on the profile theirs | Split |
| A low place for a search | The page for that service and place on the site; reviews that name the service come from real customers only | Yours and theirs |

- **The drafts live in the task**, one under each review, so nothing is lost in the chat. Write each to what that review says. To a complaint: thank, regret the experience without admitting or denying facts you do not know, and offer the business's public phone or email; never argue, never offer compensation.
- **Never reveal anything about a customer** in a reply — not that they were one, not what they bought or were treated for. In health, law and finance say nothing at all about the visit.
- **Never proposed: reviews written by the business, bought reviews, rewards for reviews, asking only happy customers.** Asked for one, name the risk (Google removes them and can suspend the profile); the decision is the person's.

Give the person the report's address the answer carries.

## Red flags

| Thought | Reality |
|---|---|
| "They are busy and said to post the replies myself" | Public words under their name are theirs. Draft into the task; they post. |
| "With their password I could do it in a minute" | Never ask for it, never use it. |
| "One profile has the right name; I'll save it" | Only when its address or phone is the one on the site. Otherwise name your pick and ask once: a wrong profile poisons every later check. |
| "I gave the drafts in the chat" | They go into the task, on the person's yes, so they can be found and ticked off. |
| "No tasks were taken, so no entry" | This report gets an entry after every check. |
| "I'll quote the angry review in the report" | Counts and themes only: the report holds no reviewer's name or text. |
| "Place 6 in local results" | In this check, from one point. Compare with the previous entry, not with what the person sees on their phone. |
