---
title: "Bay Ballot Design"
type: concept
domain: side-projects
created: 2026-10-05
updated: 2026-11-10
status: active
next-action: "Cut the post-election issue list (start with issue 342, local refresh follow-ups)"
sources: []
related:
  - "~/cortex/system/archive/side-projects-overview.md"
tags: [bay-ballot, voting, elections, nextjs, claude-api, voter-guides]
---

# Bay Ballot Design

**What:** bayballot.com, a public site that aggregates Bay Area voter-guide endorsements into one filterable list. Each contest collapses to a single line ("Prop C — Yes 100% (6 of 6)") and expands to every guide's pick with quoted rationale.

**Repo:** `~/code/projects/bay-ballot` (mockups in `mockups/index.html`).

**Origin:** Sean's personal "Voting" Google Sheet (tabs back to 2016) compares 5–6 guides per election. The Nov 2026 tab was built on 2026-10-05; the research behind it is in `drafts/sf-nov-2026-guides.md`.

## Goals and scope

- **Launch:** SF only, Nov 3 2026 general election, live on bayballot.com by **Fri 2026-10-16**.
- **Audience:** public. Neutral labels, every quote linked to its source.
- **Guides:** all ~38 that sfendorsements.com tracks, plus any more found by search.
- **After launch:** address/ZIP filter first (replaces the removed district pickers), a layout and spacing pass on the guide and contest pages, guide favicons next to guide names, a unanimous vs. contested filter, a coverage map page, then Trust/Avoid per guide (mockup view C), then the whole Bay Area (lead with all regions in one list; narrow by ZIP or by clicking a district map).

## Prior art

- **sfendorsements.com** (Peter Xu): SF-only, ~38 orgs, one table per race, an org-level `hasReasoning` flag, no quotes, no summary %. Code is public on [GitLab](https://gitlab.com/peterxu/sf-endorsements) but has **no license** (all rights reserved): read it, don't copy it. Data flow: Google Sheet filled by hand → .xlsx → import script → `client/data/2026Nov.ts`. Runs as an Express server on a VPS; data is bundled, no runtime DB.
- **sfvoterguide.com:** open-source table of ~30 orgs, June 2026 primary only.
- **Blue Voter Guide, Bay Rising Action:** cover several counties, but progressive-only.
- **Gap Bay Ballot fills:** summary-first scoring, a per-guide filter, quoted rationale, and (later) non-partisan Bay-wide coverage.

## Decisions

| Decision | Choice | Why |
|---|---|---|
| Scoring view | **A. Customize** for launch; **C. Trust/Avoid** as fast-follow | Sean preferred A+C after mockups; C reuses A's data |
| Denominator | Only guides that took a position | No-pick guides are neither counted nor listed |
| Ranked picks | #1 counts, marked `*`; full ranking on hover/tap | Keeps the headline simple without hiding the ranking |
| Unpublished guides | Footnote: "3 guides haven't published yet" | Distinguishes "not yet" from "skipped this race" |
| Data flow | AI extracts, Sean reviews the git diff | Scales to the Bay; wrong picks never ship unreviewed |
| Architecture | Static Next.js on Vercel, YAML data in repo | Fast, free, survives traffic; can move to Supabase later without changing the model |
| Layout | One list, everything is a filter | Guides, guide types, districts now; ZIP and region later |

## Data model

```
data/
  guides/<guide>.yml                     # name, description, type, homepage, previousElectionLink
  2026-11/ballot.yml                     # contests
  2026-11/endorsements/<guide>.yml       # one file per guide per election
  2026-11/sources/*.pdf                  # official voter pamphlets
```

- **Contest:** id, section, title, kind (`candidate | measure | retention`), candidates, seats (Board of Ed = 3), one-line description + official link (measures), and a **jurisdiction tag** (state / county / city / district) so the later Bay-wide list is a filter, not a rewrite.
- **Endorsement file:** source URL, fetched-at, `hasReasoning`, status (`published | pending`), and per contest: pick (`Y | N | name | names[] | ranked[]`) plus 0–3 **verbatim** quotes with a source link.
- **Guide types** (for bulk toggles): newspaper, party, Democratic club, union, advocacy, civic/nonpartisan.

**Scoring:**
- Measures: `Yes 83% (5 of 6)`, counting guides that said Yes or No.
- Single-seat races: share of positioned guides backing the leader.
- Multi-seat races: each candidate's share of guides that endorsed in that race.
- Ties: "Split", never a winner.

## Extraction pipeline

`bayballot discover → bayballot extract <guide> → validate → git diff → Sean commits → Vercel deploys`

1. **discover:** find this election's endorsement page from `previousElectionLink` and the homepage; mark `pending` if none.
2. **extract:** fetch the page or PDF (Playwright fallback for pages that need JS or block bots), send text + `ballot.yml` to Claude Sonnet 5.5, get picks per contest plus up to 3 quotes.
3. **validate:** contest IDs and candidate names must match `ballot.yml` (accent variants flagged, not guessed). **Every quote must appear word-for-word in the fetched text, or it's dropped.** Changed picks are listed.
4. **review:** Sean reads the YAML diff and commits.
5. **refresh:** `extract --all` daily through Nov 3; only real changes show in the diff.
6. **manual fallback:** guides that publish only an image or a social post get hand-entered YAML.

## Site

- `/` → the current election (later: the Bay-wide list).
- `/2026-11` → the full ballot; past elections stay up as an archive.
- `/2026-11/prop-b` → one page per contest (shareable, searchable).
- `/guides/growsf` → guide description, type, link and full slate.

**Ballot list:**
- Collapsed row: title, measure description, headline %, `*` on ranked picks, runners-up underneath.
- Expanded row: positioned guides only, grouped by pick, with quoted bullets and source links, a "list only" marker, and the unpublished footnote.
- Guide panel: all on by default, bulk toggles by type, "only guides that explain their picks" filter.
- ~~District picker~~ removed 2026-10-05 (confusing, little value); replaced post-launch by an address/ZIP filter.
- Settings saved in the URL (shareable) and localStorage (persist).
- Mobile first.

## Testing

- Unit tests: scoring (ranked, multi-seat, pending, ties, toggled-off guides) and the validator (verbatim quotes, name matching).
- Schema validation on every push; invalid YAML blocks the deploy.
- Playwright smoke test of the ballot page at phone width.

## Failure handling

- Guide page down: keep last good data, show "as of <date>" on that guide.
- Wrong pick: a "report a mistake" link per guide emails Sean.
- Neutrality: footer says not affiliated with any guide; every quote links to its source.

## Timeline

| By | Milestone |
|---|---|
| Sun 2026-10-11 | Data model, SF `ballot.yml`, pipeline, all guides extracted and reviewed, search for extra guides |
| Fri 2026-10-16 | Site live on bayballot.com |
| Through 2026-11-03 | Daily refresh + review |
