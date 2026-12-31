# UI round 34 — close, view, shelf, Find, and set picker name their context

Date: 2026-12-31

Scope: navigation and structure only. The established paper
catalogue-card language, squared chrome, gold primary action, and
tabular numerals stay as they are. Catalog: 7,450 items (repo and
live browse.json agreed at verification; wave 57 landed before the
round, STA-7360–STA-7460, with accession gaps held).

Tree check first: the tree was clean at the round's start with ten
wave-57 commits unpushed. Nothing else touched index.html or
vr.html, so the round proceeded, committing with --only pathspecs
so no other job's files could be swept in. The push was a plain
fast-forward carrying the wave-57 commits with this round's five,
as in rounds 24 and 26–33.

## Paths walked

Source audit of both pages against the round-15/17–33 holds,
following the round-28–33 naming family to its remaining members
(the viewer close, the view toggle, the Featured arrows, the
Parlor Find pair, and the Parlor set picker), plus the live
site's served HTML before and after the push. No live browser
walk this round; the phone steps stay covered by the harness
regression checks, as in earlier rounds.

## Friction found

- The viewer close button named its kind of destination
  (round 25) but not the list itself: a visitor deep in a search
  heard only "Back to results", with no word which results or
  how many.
- The view toggle named only its three words. A screen reader
  heard "Shelves / Register / Timeline" with nothing saying what
  each shows or how much of the current list it would present.
- The Featured shelf arrows named no size, so scrolling the
  strip gave no sense whether it held four cards or forty.
- The Parlor Find button read only "Find" and its clear only
  "Clear the search", naming neither the query nor the scope —
  the fault the gallery Clear buttons shed in round 33, in the
  Parlor's own search.
- The Parlor set picker read only "Choose a set". Its options
  carry counts, but the control itself never named the set in
  force, so landing on it gave the choice without the current
  shelf.

## Gallery changes shipped

1. The viewer close button names the list it returns to
   ("Back to results: <context> (N items)", or "Close: back to
   the gallery (All items, N items)" for from-all opens), synced
   in showCurrent so an unsave that shrinks the list cannot
   leave a stale count. Visible text is unchanged.
2. The view toggle buttons name the list, its size, and their
   presentation ("Shelves view: <context> (N items) as catalogue
   cards", Register as a table, Timeline in date order by
   decade), synced in render beside the other context labels.
   Visible text is unchanged.
3. The Featured shelf arrows name the number of featured items
   actually on the shelf ("Scroll featured items forward (12
   featured items)"), set in buildFeatured from the rendered
   items. Visible text is unchanged.

## Parlor changes shipped

4. Find and its clear name the query: "Find cards matching
   "<query>" in the whole archive" (or the fields Find searches
   while the box is empty, also the static label from load) and
   "Clear the search "<query>"", through a new
   syncParlorSearchLabels called on input, on a run search
   (match or no-match), on clear, and when switching sets
   restores or empties the box. Visible text is unchanged. No
   comfort invariant touched: angular size caps, the projector
   dip, RECORD starting hidden, and the sound toggle are
   unchanged.
5. The set picker names the set in force ("Choose a set
   (currently <set>, N cards)") through a new
   syncSetSelectLabel, called wherever the options or the
   selection are rebuilt. Visible text is unchanged.

## Deliberately not changed

- The round-15/17/18/19/20/21/22/23/24/25/26/27/28/29/30/31/32/33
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
~/workspace/goals/stereograph-archive/hidden_files/ui-round34-jsdom.cjs,
which supersedes the round-33 gallery harness; its round-14
Featured-arrow check now allows the count suffix).

- 196 checks, 0 failures: the round-17–33 suite still holds in
  full; the round-34 checks hold: the view toggles name the list
  and presentation and follow a search context, the Featured
  arrows name the 12 featured items, and the viewer close names
  the gallery for a hero open and the searched results (46
  items) for a result open.

Headless harness, Parlor: the shipped functions are extracted
from vr.html (not copied) and executed against stubbed state
(harness at
~/workspace/goals/stereograph-archive/hidden_files/ui-round34-parlor-check.mjs,
which supersedes the round-33 Parlor harness; its stub set gained
the Find button, attribute support on the clear button and the
set picker, and its round-11 Find-button check now expects the
static label).

- 255 checks, 0 failures: the round-17–33 suite still holds; the
  round-34 checks hold: Find names the query and scope, the
  clear names the query it drops, both follow a run search and
  reset after clearing, and the set picker names the search set,
  All cards after clearing, and a one-card set in the singular.
  Both pages' scripts pass node --check (the vr.html importmap
  is JSON, not a script).

Live verification: after push, curl confirmed the new code
served once the deploy landed (about forty seconds; the first
checks caught the previous deploy): both pages 200 on
vrparlor.com, index.html carries the close destination, the view
toggle descriptions, and the Featured count; vr.html carries
syncParlorSearchLabels, syncSetSelectLabel, and the static Find
label; browse.json serves 7,450 items.

What only a headset can judge: nothing new this round — the
Parlor changes are flat-control labels, and the in-room row is
untouched. The held items from round 10 (in-room control row,
eight-pill reading row) remain Clay's call in the headset.

## Commits (one per change, each revertible on its own)

1. `e8623f12` — Gallery: viewer close button names the list it returns to
2. `238c1ed8` — Gallery: view toggle buttons name the list and presentation
3. `77d3a728` — Gallery: Featured shelf arrows name how many items they scroll
4. `3008d310` — Parlor: Find and its clear name the query
5. `8ee03296` — Parlor: set picker names the set in force

## Veto list

1. Gallery viewer close: it now names the list it returns to
   and its size for assistive tech, instead of only "Back to
   results" or "Close".
2. Gallery view toggle: Shelves, Register, and Timeline now
   name the current list, its size, and what each view shows,
   instead of only their three words.
3. Gallery Featured shelf: the scroll arrows now name how many
   featured items they scroll through, instead of naming no
   size.
4. Parlor Find: Find and its clear now name the query (and
   Find's scope) for assistive tech, instead of only "Find"
   and "Clear the search".
5. Parlor set picker: it now names the set in force and its
   size, instead of only "Choose a set".
