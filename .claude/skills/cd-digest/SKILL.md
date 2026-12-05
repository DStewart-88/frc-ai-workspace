---
name: "cd-digest"
description: "Make the Chief Delphi digest: read recent CD threads, sort signal from noise, check claims, and write a commentable Claude Doc for Doug, tuned by his comments on the previous digest. Use for scheduled digest runs and when asked to run the CD digest."
---

# Chief Delphi digest

Chief Delphi (CD) is busy and repetitive. This digest reads it so Doug doesn't have to: the threads worth his time, what they claim, who added real information, and what touches Team 88's open questions. His comments on each digest tune the next one.

Follow `CLAUDE.md` in DStewart-88/frc-ai-workspace.

## Where things live

- **Tuning doc** (private Claude Doc): https://claude.ai/artifact/Y6wXKoX6eKwoZPovqXo4o8. It holds followed contributors with their CD usernames, topic weights, keywords, format and cadence, and the digest log with each digest's link.
- **Digests:** one Claude Doc per run, listed in the tuning doc's digest log.
- **Summaries:** one name-free markdown file per run in `analyses/cd-digest/`, committed to this repo so Project chats can search past findings (step 6).
- **This repo is public.** Never commit digests, people's names, the follow list, source weights or judgments about posters to it. Those stay in the tuning doc.
- **Source weights stay private.** Use the follow list and topic weights only to decide what to read. Never show them in a digest: no "followed" marks, no ratings or rankings of people. Digests may be shared with the team.

## 0. Read the tuning doc and apply feedback

1. Read the tuning doc in full with the Claude Docs tools. **If it can't be read (connector missing, an error, no access), stop:** send Doug a message saying so, and make no digest. Never run without his weights.
2. Open the newest digest in its log whose "Feedback applied" is not "Yes". List every comment thread on it.
3. Apply each comment of Doug's to the tuning doc:
   - Keep, More, Less or Drop on a topic: add or update a row in Topic weights.
   - Follow, or an opinion about a poster: add or update their row in Followed contributors, with their CD username. Opinions go only in the tuning doc.
   - Anything else: apply it where it fits and say what you did.
4. Reply in each thread with one short line saying what changed. Don't resolve his threads.
5. Mark that log row "Yes" and summarize what was applied. If a comment is unclear, leave it, and list it at the top of the new digest under "Questions for you".

## 1. Collect

**Find threads with web search, then fetch only the links it returns.** In a scheduled run, WebFetch opens a link without asking only when the link came from the person or from a search in that run. A link the run builds itself (CD's `top.json`, or `search.json` with a date filter) asks for approval, and nobody is there to give it. That failed the 2026-12-05 run. The shell can't reach CD either: the proxy blocks it.

- **Window:** from the previous digest's date to now. In season (Jan–Apr) that's about 2 days; otherwise about 7.
- **Search:** WebSearch with `allowed_domains: ["chiefdelphi.com"]`. Run one search per keyword line in the tuning doc, one for each followed contributor's name, and a few general ones ("Chief Delphi <this week's month and year>", the season's game name in season). Keep the thread links (`/t/<slug>/<id>`) and their titles.
- **Popular list (optional):** if the task prompt gives the `top.json` link word for word, fetch it once. If it asks for approval or fails, skip it and say so under "How this run worked". Never build other JSON links.
- **Fetching:** use WebFetch **one request at a time**, because CD rate-limits parallel requests. Fetch only the exact URLs that search returned (or the prompt gave). Don't add `.json`, `?page=`, or post numbers to them. If a later page you need wasn't returned, note it as a gap.
- Search results can lag new posts by a few days. Check each thread's latest post date, and keep threads with posts in the window. A thread that is new to the digest but slightly older than the window is fine; mark it "late".
- Drop any topic already covered in the previous digest unless it has new substance since. Say so in one line.

## 2. Choose what to read

Read about 10–15 threads in full, using the thread links from step 1. Choose them in this order:

1. Threads with a followed contributor's post, or a keyword match.
2. Topics weighted More or Keep.
3. Technical or strategy threads with real content. Likes help less than you'd think: the test run found 4 of its 5 picks at 8th to 19th by likes.
4. Skip Drop topics. Give Less topics one line.
5. Fetch failures: if a fetch asks for approval or fails, don't retry it or route around it. Skip it, list it under "How this run worked", and move on. Only if nothing can be fetched at all is CD "unreachable".

For each thread read, record: the claims, with numbers and units; who made them, with team and role; where people disagree, and which side the thread favored; and links to the specific posts.

## 3. Check claims

- Re-derive any number that matters (unit conversions, reflected inertia, gearing). Show the sum.
- Check rule, legality and vendor claims against a primary source: FIRST blogs and the game manual, vendor docs.
- Label each claim **Checked** (with how) or **Forum claim**. Never present a forum claim as fact.
- Images and plots can't be read through WebFetch. Say so rather than guess.

## 4. Write the digest Doc

Make a new Claude Doc titled `Chief Delphi Digest — <date range>`. Birth the skeleton first, then fill one section per call. The sections, in order:

1. **How to use this**: one paragraph, plus the feedback words Keep / More / Less / Drop / Follow, plus what was applied from last time.
2. **The five worth reading**: why each one matters, with the post to open.
3. **Topic groups**: Software & tools; Motors, mechanics & physics; Strategy & game design; Rules & Q&A (in season). Leave out empty groups.
4. **Build threads & releases**: a table, marking each as read or not read.
5. **Skimmed**: noise in a few lines, grouped.
6. **For Team 88**: match findings against open items in `knowledge/` (especially the "to check" lists in `logging.md` and `control-system.md`) and against `knowledge/decisions.md`. Give a next step for each.
7. **How this run worked**: coverage counts, gaps, anything skipped.

Attribute claims where they're made: name and team number where the post shows one, for example "Name (3476)", with a link to the post. Attribution says who said it, never how much to trust them: no section about contributors, no ratings, no "followed" marks.

Write plainly, with short sentences. Give numbers with units and their source. Link to specific posts.

## 5. Close out

- Add the new digest to the top of the tuning doc's digest log, with "Feedback applied" set to "No".
- If a run finds something that changes a decision or an open question in `knowledge/`, say so in the digest. Don't edit `knowledge/` from a scheduled run; offer it instead.
- If CD can't be reached or nothing is new, say so in the message, and don't make an empty digest or summary.

## 6. Commit the name-free summary

Write `analyses/cd-digest/<YYYY-MM-DD>.md` (the run date) and commit only that file to `main`. Use the repo's frontmatter: `status: reference`, and `source:` "Chief Delphi, <date range>". The body holds:

- **Topics:** a line per thread that was read, with its link.
- **Findings:** the claims that matter, labeled Checked (with how) or Forum claim, each with its thread link.
- **For Team 88:** the same items as the digest.

**Before committing, check it:** no people's names, no usernames, no follow list or weights, no judgments about anyone, no claude.ai links. Team numbers are fine; a claim is sourced by its link, not its author. If a finding can't be stated without a name, leave it out of the summary. If the push fails, say so in the message; the digest still stands.

Then send Doug a short message with the digest link and the one or two items most worth his time.
