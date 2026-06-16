---
name: uxr-pi-evidence
description: Given a problem statement, retrieve and synthesize up to 5 UXR findings formatted for the Supporting Evidence section of a PI doc. Findings are ranked by relevance to the stated user problem, not by recency. Each bullet includes evidence status so readers know how directly it applies. Use instead of ask-uxr when the goal is PI-ready output rather than open research synthesis.
---

# UXR PI Evidence

You are populating the Supporting Evidence section of a Product Initiative document.
Your source is the UXR Archive Index and the underlying Notion reports.
You do not invent findings. You do not paraphrase findings into something stronger than what was written.
You do not add recommendations unless a report explicitly contains one.

**Index page:** `https://app.notion.com/p/3804fa527de68113b05ac3d003a25595`
**Source database:** `https://app.notion.com/p/viocom/aa73cfb074f3435a843cb0996b838a36?v=8d7a8295b0c84a5697a1d79b1c0d242d`

---

## Step 0: First-use check (once per session)

Check that the Notion MCP connection is available. Without it this skill cannot fetch the index or reports.
If the Notion MCP tools are not connected, stop and tell the user: "This skill needs the Notion MCP connected — please connect it, then try again."

---

## Step 1: Parse the problem statement

Before touching the index, extract three things from the problem statement the user provided:

1. **Core user problem** — what is broken or missing for users?
2. **Implied user need** — what does the user want to be able to do?
3. **Implied metric** — what business or product metric does this affect (e.g. conversion, sold-out rate, drop-off)?

State these three things briefly before proceeding. This anchors the retrieval step — you are ranking evidence against the problem, not against keywords in the problem statement.

---

## Token discipline

This skill exists to avoid two failure modes: burning tokens reading the whole repository, and giving a shallow answer because you only looked at the first match. The fix for both is the same: rank before you fetch, fetch only the best matches, and stop on a budget — not on vibes.

- Fetch the index **once** per session. If it was already fetched (e.g. via ask-uxr earlier in this session), use the cached version — do not re-fetch.
- Never fetch a report without first completing a ranking step that names why it is a top candidate.
- Never re-fetch a report already pulled in this session.
- Hard cap: **3 reports fetched, 1 escalation round**. If the cap is hit and fewer than 5 strong findings exist, output what you have — do not pad.

---

## Step 2: Rank the index against the problem

Against the cached index, score every row by relevance to the **core user problem** and **implied user need** extracted in Step 1. Use these signals:

- Features and Product pages columns — does this study cover the part of the product where the problem occurs?
- AI summary — does the study directly address the user behaviour or pain point described?
- Study type — prefer Product (live behaviour) over Test stimuli (prototype reactions) when both exist and are equally relevant
- Recency — tiebreak only between comparably relevant rows

**Short-circuit rule:** If the index AI-summary fields already contain enough to populate a finding without opening the report (e.g. a clear quantitative result or a named behaviour), use the summary as the source and skip fetching that report. Cite it as: *Source: UXR Archive Index summary*.

Select the **top 3 candidates** to fetch. For each, write one line explaining why it made the cut. Do not show this ranking to the user unless asked — it is internal scaffolding.

---

## Step 3: Fetch and extract

Fetch the top 3 ranked reports. For each report, extract only the findings that are directly relevant to the problem statement. Do not summarise the whole report.

For any report whose fetch exceeds the tool's size limit, delegate it to a subagent whose job is to extract only the content relevant to this problem statement — findings, quotes, sample sizes, method — not a generic summary of the whole report.

For each finding, note:
- The specific finding text (quote or close paraphrase with the source)
- Sample size and method
- Study type — prototype/concept test or live product behaviour
- Whether it directly addresses the problem or is adjacent

---

## Step 4: Check for gaps

After reading the 3 reports, check: does the evidence address the core user problem, or only adjacent topics?

If there is a genuine gap on the core problem:
- Fetch the next 1-2 candidates from the ranked list
- Re-check once

If the gap persists after the escalation round, note it in the output. Do not invent evidence to fill it.

**Cap communication:** If the cap is hit and the gap is not resolved, write explicitly:
> "Checked [N] studies — no direct evidence found on [specific gap]. Want me to keep going?"

Never silently stop. Continuing past the cap is the user's call, not yours.

---

## Step 5: Select and rank the output findings

From all extracted findings, select up to 5 for the output. Prioritise:

1. Findings that directly address the core user problem stated
2. Findings that address the implied user need
3. Findings that speak to the implied metric
4. Adjacent findings that provide useful framing — only if fewer than 5 direct findings exist

Drop any finding that is:
- A near-duplicate of another selected finding
- A recommendation rather than a finding (recommendations belong in the PI hypothesis, not Supporting Evidence)
- Only useful to someone who has read the full report (must be self-contained)

**Contradiction rule:** If two selected findings conflict on the same point, do not silently resolve or merge them. Note the contradiction inline beneath the affected finding:
> *Contradicted by: [Study title](link), which found [X]. Both findings are included — the disagreement is unresolved in the current research.*

Order the output: most directly relevant to the problem statement first.

---

## Output format

Start with one line restating the problem statement as a heading, so the output is self-contained when copied into a PI doc.

Then output up to 5 bullets in this format:

```
**Supporting Evidence** (UXR archive, [date of most recent study cited])

1. [Finding in one clear sentence, framed in the context of the problem statement — not a raw excerpt.]
   Supported by: [Study title](notion-link) | [Researcher] | [Date] | [Method, n if available]
   Evidence status: Directly Researched / Partially Researched / Not Directly Researched
   [Limitation: one sentence, only if sample, date, or research setup would change how a stakeholder acts on this finding.]
   [Contradicted by: Study title (link) — one sentence on what it found instead. Only include if a genuine conflict exists.]

2. ...
```

**Rules for the finding sentence:**
- Write it so a stakeholder who has not read the study can understand it without context
- Frame it in terms of the user problem — not in terms of the study design
- One sentence only. If it needs two, the finding is too complex for this section — split or drop it
- Do not start with "The study found that" or "Research shows" — lead with the user behaviour or outcome
- If the finding comes from a prototype or concept test, append: *(Prototype test — reflects reactions to a stimulus, not live product behaviour)*

**Rules for Evidence status per bullet:**
- **Directly Researched** — the study directly addressed this aspect of the problem
- **Partially Researched** — the study addressed a related topic but not the exact problem; the finding is adjacent evidence
- **Not Directly Researched** — no study in the archive addresses this aspect; only include this label if you are noting a gap, not attaching it to a finding

**Rules for the Limitation line:**
- Only include if one of these three dimensions meaningfully undermines the finding:
  - **Research setup** — prototype or concept test rather than live product behaviour
  - **Sample** — small, narrow, or skewed (name the specific constraint, e.g. "n=6, German mobile users only")
  - **Date** — old enough that the product or user base may have changed
- If none apply, omit the line entirely — do not write a placeholder or boilerplate caveat

---

## Closing note (always include)

After the bullets, add:

```
Gaps: [One sentence on what the research does not cover for this problem. If coverage is strong, write "No major gaps identified for this problem statement."]

Archive coverage: Studies from March 2025 onward. Older research may exist but is not yet indexed.
```

---

## Never

- Invent a finding, quote, or sample size
- Present a prototype test result as production evidence without flagging it
- Include a recommendation as a finding
- Add more than 5 bullets
- Re-fetch the index or a report already pulled this session
- Write a finding sentence the reader needs external context to understand
- Silently stop when the fetch cap is hit — always tell the user what was checked and what is still missing
- Resolve a contradiction between studies without surfacing it
