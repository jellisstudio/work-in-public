---
name: "aeo-max"
description: "Baseline how AI answer engines describe a brand or person, ship one fix, then recheck later against the saved baseline, with results on a dashboard. Use for a new AEO baseline or an AEO recheck."
---

# AEO-Max: from search to answer engines

SEO asked "do we rank?" AEO asks "when someone asks an AI, are we in the answer, is it right, and whose words is it using?" This skill runs a repeatable baseline, finds the gaps, picks one fix, and sets up a recheck so the result can be measured. Results go on a dashboard that the recheck updates.

**Two modes.** Start by asking which one this is:

- **Baseline**: first run for a subject. Follow Steps 1 to 8.
- **Recheck**: a baseline already exists (the user says "recheck", "rerun", "check again", or names a subject with a saved baseline record). Skip to the Recheck section near the end. Do not rebuild the questions or change the engines.

## How answer engines get their answers

Keep this in mind when diagnosing gaps and choosing fixes:

- **Training recall**: what the model learned in training. It updates slowly (months) and is shaped mostly by what many other sites say about the subject.
- **Live retrieval**: the engine searches the web at answer time and cites pages. It reacts within days to changes on pages it can find.

A fix to your own pages shows up first in engines that retrieve live and cite sources. Changing what a model "just knows" is slow and depends on coverage elsewhere.

## Step 1. Pick the subject, and whether you can fix it

Ask the user what they are testing and sort it into one of two kinds:

- **Studied subject**: a brand or person the user does not control (a public brand, a competitor, a former employer). The output is a diagnosis and a recommended fix.
- **Owned subject**: something the user can change (their own brand, their company, their personal name and profiles). The output is a diagnosis plus a fix they ship and recheck.

Recommend pairing one studied subject with one owned subject. The studied one makes the story interesting, and the owned one gives a fix you can measure. Use public information only. Never use confidential employer material.

Capture: subject name, any other names it goes by, what it actually is (one line of ground truth), main competitors or peers, and two or three facts that recently changed (leadership, launches, rebrands, a new role). Changed facts are the best freshness tests.

Also ask who the subject's partners are: wholesale or retail accounts, distributors, agencies, event hosts, employers. Their pages often feed AI answers, and the user knows this better than any search.

## Step 2. Build ten questions

Write ten questions the way a real person would type or speak them. Cover these buckets, about one or two each:

| Bucket | What it tests | Brand example | Person example |
|---|---|---|---|
| Identity | Does it know who you are? | What is [brand] known for? | Who is [name]? |
| Freshness | Is it current? | Who is the CEO of [brand]? | What does [name] do now? |
| Disambiguation | Is it confusing you with something else? | [bare brand name] | [name] + field |
| Unbranded category | Do you show up when no one names you? | Best [category] for [need] | Brand leaders in [city] who [specialty] |
| Comparison | How are you framed against peers? | [brand] vs [competitor] | (optional) |
| Trust and value | What is the verdict? | Is [brand] worth it? | Is [name] good at [skill]? |
| How-to or proof | Who is cited as the authority? | How do I tell if [brand] is real? | What has [name] worked on? |
| Shopping or hiring intent | Does it recommend you? | Best [product] gift under $[x] | Who should I hire for [role]? |

Unbranded questions matter most, because that is where new demand finds you. Show the list to the user and let them edit it before running anything. Keep the final list fixed so the recheck is a fair comparison.

## Step 3. Choose engines and set conditions

Default to these five, picked by the role each plays rather than by market-share figures, which vary widely between studies:

| Engine | Why test it |
|---|---|
| ChatGPT | The largest; where most people ask first |
| Google AI Overviews and AI Mode | The answers people get without trying; huge reach, few click-throughs, and not separated out in analytics |
| Gemini | Fast-growing, with a different audience from ChatGPT's |
| Perplexity | Small audience, but it cites almost every answer, so it shows which sources feed the answers |
| Claude | Growing fast in B2B and professional use |

Optional: Microsoft Copilot (workplace users), Grok, Meta AI. Add one only if the subject's audience is likely there.

Record conditions for each run so the recheck can match them: date, signed in or out, location, mode or model if shown, and whether web search was on.

Honesty rule: Claude can run its own web search as one engine, and can run others in a browser only when browser tools are available and the user agrees. For any engine Claude did not actually query, the user runs it and pastes or screenshots the answer. Never invent or predict another engine's answer. Mark anything not run as "not run."

Answers vary between runs. Run each question twice per engine when time allows, or note that the result came from one run.

## Step 4. Log every answer

Put the log in a table, using the Sheets artifact type when available. One row per question per engine:

- Question, bucket, engine, date, conditions
- Mentioned? (yes / no / only when named)
- Position (first, in a list, a passing mention)
- Accuracy (correct / outdated / wrong / confused with another entity)
- What it got wrong, in a few words
- Sources cited, each tagged with a source type:
  - **Owned**: the subject's own site and profiles
  - **Partners**: retail or wholesale accounts, distributors, event and speaker pages, employers: pages the subject can influence through a relationship
  - **Resale and marketplaces**: resale sites, marketplaces, Q&A pages on them
  - **Editorial and reference**: press, trade publications, gift guides, review sites, Wikipedia
  - **Social and forums**: social platforms, video, forums, review apps
  Propose the tags, then let the user correct them, especially which sites are partners.
- Other brands or people named, each tagged **direct competitor** (same offer, same channels) or **category alternative** (wins the question without being a peer). The user confirms the split.
- Tone (positive / neutral / negative)

## Step 5. Score and find the gaps

Work out these numbers and run the arithmetic in code instead of estimating it:

- **Visibility**: share of answers that mention the subject, overall and for unbranded questions only
- **Accuracy**: share of mentions that are correct
- **Owned citation share**: share of cited sources the subject controls
- **Source mix**: share of cited sources by type (owned, partners, resale, editorial, social)
- **Competitor presence**: who appears where the subject does not, split into direct competitors and category alternatives

Then sort what you found into gap types:

1. **Missing**: not in unbranded answers
2. **Stale**: old facts (former leaders, discontinued products, an old job)
3. **Wrong**: false claims
4. **Confused**: mixed up with another entity that has the same or a similar name
5. **Borrowed voice**: correct, but described entirely through third-party sources
6. **Outranked**: a peer is recommended instead

## Step 6. Pick one fix

Rank the gaps by how much they matter and how easy they are to fix. Choose from these levers, listed roughly by impact:

1. **Third-party mentions** (usually the biggest lever): press, partner and event pages, podcasts, reviews, retailer and marketplace listings. Most brand mentions in AI answers come from pages the brand does not own. When partners already supply many of the sources, the fix is often to equip them: an AI-ready fact sheet (leadership, how and where the product is made, how to verify it, key products) they can use on their own pages.
2. **Consistent entity facts** everywhere: the same name, one-line description, leadership, location and dates on the site and every profile. This fixes Stale and Confused gaps. Add a short disambiguation line when the name collides with something else.
3. **Answer-first content**: the question as a heading, a direct two-sentence answer, then detail. Engines pull out passages, not whole pages.
4. **Cover the follow-up questions**: engines quietly split one prompt into smaller searches (comparison, price, best-for-X, current year, risks). Make sure each has a clear answer somewhere.
5. **Freshness**: dated pages, current stats, updated "best of [year]" content.
6. **Structured data** (Organization, Person, Product, FAQ schema with sameAs links): optional. Experts disagree on how much it affects citations, so don't make it the headline fix.

For people and professional queries, LinkedIn is among the most-cited sources, so an answer-first LinkedIn headline and About section, plus speaker and partner bios that match it, is often the highest-leverage owned fix.

Pick one fix and make it concrete. For a studied subject, write it as a recommendation with the evidence behind it. For an owned subject, draft the actual copy or markup and let the user ship it.

## Step 7. Build the dashboard

Make the dashboard from the dashboard artifact type when the session lists one (it may be called Data or Dashboard), otherwise as a single self-contained HTML page. Build it from the log and the Step 5 numbers only, and make every number traceable to the log rows behind it. Sections, top to bottom:

1. **Header**: subject, one-line ground truth, run date, engines tested, and a note on anything marked "not run"
2. **Score tiles**: visibility, unbranded visibility, accuracy, owned citation share. On a recheck each tile shows baseline, latest and the change.
3. **Question by engine grid**: ten questions down the side, engines across the top, each cell colored by result (mentioned and correct / mentioned with an error / not mentioned / not run). On a recheck, cells that changed are marked gained or lost.
4. **Who tells the story**: cited sources grouped by source type
5. **Brands named in the same answers**: split into direct competitors and category alternatives
6. **Top gaps**: the top three, each with its gap type and a paraphrased example answer
7. **The fix**: what changed, where, the ship date, and the recheck date
8. **What Claude did vs. what I decided**

Use plain labels a non-specialist can read, since the dashboard may be shared or screenshotted for a post. One dashboard per subject.

## Step 8. Save the baseline record and set the recheck

A recheck is only fair if it repeats the baseline exactly, so save everything it needs in one place: a project doc if a project is attached, otherwise a doc the user keeps. Name it "AEO baseline record: [subject]". It holds:

- Subject, other names, one-line ground truth, peers, and the confirmed partner list
- The ten questions, word for word, with their bucket
- Engines and the conditions for each (signed in or out, location, mode or model, web search on or off)
- Links to the log and the dashboard
- Baseline scores from Step 5, and the top gaps
- The fix: what changed, where, and the ship date
- Recheck date, at least three to six weeks after the fix ships

Offer to set a scheduled task for the recheck date that reminds the user and starts a recheck.

## Recheck

1. **Load the baseline record.** If it can't be found, ask for it. Without the original questions and conditions, run a fresh baseline instead and say the two can't be compared.
2. **Confirm what changed since the baseline**: the fix and its ship date, plus anything else that could move results (news, launches, a new role, other content shipped).
3. **Rerun the same ten questions on the same engines under the same conditions.** Same honesty rule: Claude runs only what it can actually run; the user runs the rest; anything not run is marked "not run" and left out of the comparison.
4. **Add the rows to the same log** with a Run column ("Baseline", "Recheck 1", ...). Never overwrite the baseline rows.
5. **Compare, in code**: each score from Step 5, baseline vs. recheck, overall and by engine and bucket. Then per question per engine, label each change:
   - **Gained**: now mentioned, now correct, or now citing an owned source
   - **Lost**: the reverse
   - **Same**
   - **Noise**: the two baseline runs for that question disagreed, so a change there isn't meaningful
6. **Check the fix directly**: is the changed page or profile now cited anywhere? Did the specific gap it targeted (a stale fact, a name mix-up) close?
7. **Update the same dashboard** rather than making a new one: tiles show baseline, latest and change; the grid marks gained and lost cells; add a short "What moved" section with three to five specific shifts, whether the fix's page shows up as a source, what didn't move, and other explanations. Expect live-retrieval engines (Perplexity, Google AI Mode) to move first. Don't claim the fix caused a change based on one recheck; say "moved after the fix" rather than "because of the fix."
8. **Update the baseline record** with the recheck date, the scores, and a next step: keep, extend the fix, try another lever, or set another recheck.

## Deliverables

1. **Baseline log**: the table from Step 4, with a Run column so rechecks add to it
2. **Dashboard**: from Step 7, updated in place on each recheck
3. **Baseline record**: the saved setup from Step 8
4. **What Claude did vs. what I decided**: a short list separating what Claude drafted or ran from what the user chose (which questions, which gap mattered, which fix). Include this whenever the work will be shared publicly.

## Guardrails

- Treat AI answers as data about perception, not as facts. Check claims against primary sources before repeating them.
- Much published AEO data comes from vendors and disagrees between studies. Cite figures with their source and don't present them as settled.
- When sharing results about a brand you don't own, frame gaps as opportunities, and consider giving the brand a heads-up first if there's a relationship.
- Paraphrase engine answers in public posts rather than pasting long passages.