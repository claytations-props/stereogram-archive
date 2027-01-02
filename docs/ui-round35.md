# UI round 35 — search boxes, dropdowns, modes, and the Parlor link name their scope

Date: 2027-01-02

Scope: navigation and structure only. The established paper
catalogue-card language, squared chrome, gold primary action, and
tabular numerals stay as they are. Catalog: 7,654 items (repo and
live browse.json agreed at verification; wave 59 landed before the
round, STA-7560–STA-7664, with accession gaps held).

Tree check first: the tree was clean at the round's start with
thirteen wave-59 commits unpushed. Nothing else touched index.html
or vr.html, so the round proceeded, committing with --only pathspecs
so no other job's files could be swept in. The push was a plain
fast-forward carrying the wave-59 commits with this round's five,
as in rounds 24 and 26–34.

## Paths walked

Source audit of both pages against the round-15/17–34 holds,
following the round-28–34 naming family to its remaining members
(the two search boxes, the era and sort dropdowns, the viewer mode
buttons, and the toolbar Parlor link), plus the live site's served
HTML before and after the push. No live browser walk this round;
the phone steps stay covered by the harness regression checks, as
in earlier rounds.

## Friction found

- The gallery search box read only "Search the archive", naming
  neither the fields it searches nor how much archive it covers.
  The Parlor Find button shed that fault in round 34; its gallery
  counterpart had not.
- The era and sort dropdowns read only "Filter by era" and "Sort
  items". Their options carry counts and names, but the controls
  themselves never named the choice in force, so landing on one
  gave the choice without the current filter or order.
- The five viewer mode buttons named only their mode. They were
  the last viewer controls naming no card after rounds 28–34
  named Save, the step arrows, the jumps, full screen, and the
  close.
- The Parlor Find box still read only "Search the parlor by
  title, place or year" after round 34 named the Find button and
  its clear. It named neither the full fields Find searches
  (accession number, collection, and series too) nor how many
  cards it covers.
- The toolbar's "Enter the VR Parlor" link named no size, so the
  choice to leave the gallery for the room was made without
  knowing whether it held a shelf or the whole catalog.

## Gallery changes shipped

1. The search box names its fields and scope ("Search the archive
   by title, place, year, accession number, collection or series
   (N items)", and while a query is in force, the query and how
   many items the list is showing), synced in render beside the
   other context labels. Visible text is unchanged.
2. The era and sort dropdowns name the choice in force ("Filter
   by era (currently <era>, showing N items)" / "Sort items
   (currently <sort>, N items)"; the sort names the Timeline date
   order while that view disables it), synced in render. Visible
   text is unchanged.
3. The five view-mode buttons name the card they would show
   ("Original Pair: <title>", and so on), synced in showCurrent
   on every card change. Visible text is unchanged.
4. The toolbar Parlor link names the catalog size ("Enter the VR
   Parlor (N cards)"), synced in render. Visible text is
   unchanged.

## Parlor changes shipped

5. The Find box names its full fields and scope ("Search the
   parlor by title, place, year, accession number, collection or
   series (N cards)", and the query while one is in the box),
   through syncParlorSearchLabels, which the catalog load now
   calls as well as input, a run search, clear, and set switches.
   Visible text is unchanged. No comfort invariant touched:
   angular size caps, the projector dip, RECORD starting hidden,
   and the sound toggle are unchanged.

## Deliberately not changed

- The round-15/17/18/19/20/21/22/23/24/25/26/27/28/29/30/31/32/33/34
  deliberately-not-changed lists still stand in full.
- No bigger change was needed: the audit found small clear wins,
  so the Nov 1 bigger-change latitude was not invoked. Both
  queued bigger changes stay queued for their own rounds: the
  Timeline decade jump and carrying a viewer search into the
  Parlor (?search=, with the three traps named in round 25).
- Multi-word search staying exact-phrase only is a semantics
  change, not a small win; not bundled.
- The viewer still has no copy-link button (round 15 holds) and
  no "show all" control (round 21 holds).

## Verification

Headless harness, gallery: the real index.html in jsdom with a
fetch stub serving the repo's browse.json, data.json, search
chunks, and per-item records from disk, and an Image stub that
fires onload (harness at
~/workspace/goals/stereograph-archive/hidden_files/ui-round35-jsdom.cjs,
which supersedes the round-34 gallery harness).

- 206 checks, 0 failures: the round-17–34 suite still holds in
  full; the round-35 checks hold: the search box names its fields
  and the 7,654 items, follows a "niagara" query (46 showing),
  and resets after clearing; the era and sort dropdowns name the
  choice in force and follow a change; the mode buttons name the
  open card and follow a step; the Parlor link names 7,654 cards.

Headless harness, Parlor: the shipped functions are extracted
from vr.html (not copied) and executed against stubbed state
(harness at
~/workspace/goals/stereograph-archive/hidden_files/ui-round35-parlor-check.mjs,
which supersedes the round-34 Parlor harness; its Find-box stub
gained attribute support, and its static search-input check now
expects the full field list).

- 259 checks, 0 failures: the round-17–34 suite still holds; the
  round-35 checks hold: the Find box names its fields and the
  five stub cards, names the query while one is in the box,
  resets after clearing, and the catalog load syncs the label.
  Both pages' scripts pass node --check (the vr.html importmap
  is JSON, not a script).

Live verification: after push, curl confirmed the new code
served once the deploy landed (about forty-five seconds; the
first checks caught the previous deploy): both pages 200 on
vrparlor.com, index.html carries the search fields, the era and
sort choices, the mode card names, and the Parlor size; vr.html
carries the Find box fields and the load-time label sync;
browse.json serves 7,654 items.

What only a headset can judge: nothing new this round — the
Parlor change is a flat-control label, and the in-room row is
untouched. The held items from round 10 (in-room control row,
eight-pill reading row) remain Clay's call in the headset.

## Commits (one per change, each revertible on its own)

1. `c8e98f83` — Gallery: search box names its fields and scope
2. `90df4c70` — Gallery: era and sort dropdowns name the choice in force
3. `4a387a12` — Gallery: viewer mode buttons name the card
4. `4b09ff48` — Gallery: Parlor link names the catalog size
5. `482d7e3b` — Parlor: Find box names its fields and scope

## Veto list

1. Gallery search box: it now names the fields it searches and
   the catalog size (and the query and showing count while a
   search is in force) for assistive tech, instead of only
   "Search the archive".
2. Gallery era and sort dropdowns: they now name the choice in
   force and the list size, instead of only "Filter by era" and
   "Sort items".
3. Gallery viewer modes: Original Pair, Parallel, Cross-Eye,
   Wiggle, and Anaglyph now name the card they would show,
   instead of naming no card.
4. Gallery Parlor link: "Enter the VR Parlor" now names how many
   cards the room holds, instead of naming no size.
5. Parlor Find box: it now names the full fields Find searches
   and the catalog size (and the query while one is in the box),
   instead of only "Search the parlor by title, place or year".
