# UI round 21 — the sort that says its order, "/" in the Parlor, and a Find that clears

Date: 2026-11-29

Scope: navigation and structure only. The round-20 paper catalogue-card
language, squared chrome, gold primary action, tabular numerals, and
two-column phone grid stay as they are. Catalog: 4,236 items (repo
browse.json; the live site showed 4,133 at the audit walk — wave25's
103 items were committed but not yet deployed — and 4,236 at
verification once this round's push carried them).

Tree check first: at the round's start the tree was clean (HEAD
132191a6, wave25 phase 3) and no import process was running; the
wave25 nightly import had finished committing before the round began.
Nothing staged but my own files; the seven UI commits went up with a
pull --rebase reporting nothing incoming.

## Paths walked

Live browser walk of vrparlor.com (02:41–02:51 CST, ~1920px viewport)
plus source audit: gallery landing → shelf/collection → card → step
→ back; search → result → card → back to the same results; Show
more and the view switches; the How to view button; Parlor flat page
load, wall paging, Find search (a match and a no-match), Random in
browse, keyboard stepping, set switching. The phone steps were not
executed live — the walk browser provides no way to resize to ~390px
— so the phone CSS rules stay covered by the harness regression
checks, as in earlier rounds. A source-level audit subagent ranked
candidates against the round-15/17/18/19/20 holds before the ship
list was settled.

## Gallery friction found

- The Timeline sort control showed a stale value while disabled. Sort
  by Shuffle, switch to Timeline, and the disabled control still read
  "Shuffle" while the list was in date order; from the default it read
  "Recently added". The count line already names the order ("In date
  order"), but the control itself contradicted it — the round-15 hold's
  premise was true yet did not cure the control lying.
- The viewer "VR Parlor" link dropped the browsing context. It always
  opened the card in its first series set, whatever the visitor was
  browsing — from the Reading List, or a collection filter, Prev/Next
  in the Parlor then stepped through that series instead of the list
  they were browsing. The Parlor already accepts ?set=favs and
  ?set=coll:<name>, so the context was expressible and simply was not
  carried.

## Parlor friction found

- "/" did nothing in the Parlor. A visitor who learns "/" in the
  gallery (rounds 19–20) tries it in the Parlor's Find and gets
  silence. Round 20 deferred this on "Find is Tab-reachable with its
  button beside it" — but that reasoning applies equally to the gallery
  search box, which got "/" anyway, so consistency governs now.
- The caption lagged the card change. After a Find jump (or any step
  on a slow connection) the large scene heading and the flat card info
  kept naming the previous card until the new texture landed, while the
  status line already said "Loading card: <new>". Round 20 flagged it
  as a later-round candidate over dip-timing worries; checking the code,
  drawCaption never writes statusEl or projValue, and paintedIdx still
  flips only when the texture lands, so drawing the caption early does
  not disturb the shutter.
- Find could not always be cleared. After a first-search no-match the
  ✕ clear button never appeared, so there was no one-tap way to clear
  the failed query. And the Find box had no input listener, so the
  native (x) on a type="search" box emptied the box while the search
  set stayed in place — box and set disagreed.
- The intro panel misdescribed the double arrows. It said they "jump
  ten cards", which is true while reading but not while browsing, where
  they jump to the first and last wall page (round-17 design). A
  visitor on the shelves was told the buttons do something they do not.

## Walk observations that are not defects

- Clearing a gallery search resets the Show-more expansion to 48
  cards: the round-18 design (the expansion resets when the list
  itself changes; a clear changes the list back to the full catalog).
  The walk re-flagged it as lost state; the reading stands.
- A Parlor Find/clear resets the wall page to 1: the wall follows the
  card (round 19 — going back to the shelves lands the wall on that
  card's page), and the card after a clear is on page 1.
- The Timeline decade headings state totals (e.g. "1850s 359 items")
  with no indication of how much of the decade is rendered: the
  round-9 design (the heading names the decade's full filtered count,
  so its size is visible before Show more fills it), and the Show more
  button names what remains.
- The count line reads "SHOWING 4133 OF 4133 ITEMS" while only 48
  cards are rendered: the count names the filtered total, and the
  Show more button names what remains (round 5/19 holds).
- The depth words on cards (Gentle, Moderate, Deep) are still not
  explained on the page: the data dictionary defines depth only as
  derived from the measured range, with no published thresholds or
  plain-language meaning to quote, so no legend was invented
  (round 20 holds).
- The Featured shelf's › arrow overlaps the seventh tile at desktop
  width: the edge buttons ride the shelf by design (round 14), and
  the tile is reachable by scrolling.
- The viewer briefly shows the previous card's image on a step: the
  old image fades out over 250ms while the new one loads (round 11
  design). Wall tiles and grid cards briefly show as black
  rectangles while they load: network loading (round 15 holds).
- The Finding Aid panels' "Browse in VR" links open in a new tab
  (round 15); the Parlor cabinet's page 2 is reached through its own
  in-room arrows, which are clickable on the flat page too.
- The hero says "1840S — 1920S" while the Finding Aid span reads
  "1820–1928": the 1820 is the same birth-year-derived sort-year
  issue as STA-2489 (round 20 holds — a catalog-data matter, not a
  label).
- The walk reported a "CLOSE" button on the How to view box and a
  mode hint reading "Arrow keys step between results · Esc closes ·
  Drag the image to move within it". Neither exists in the source:
  the box closes by clicking HOW TO VIEW again, and the hint lines
  are the round-17 viewer kbdhint and the per-mode hints. The HOW TO
  VIEW button does not change its label when the box is open, unlike
  the Finding Aid toggle ("tap to close") — a candidate for a later
  round, not a fifth-minute add-on here.
- Switching to Register moved the page further down in the walk:
  view switches reveal the toolbar (round 15/18 design); the 450px
  shift was not reproduced as a defect in source, so it is recorded,
  not changed.

## Gallery changes shipped

1. The Timeline sort control reads "In date order" while Timeline is
   active. A hidden "In date order" option is the value while Timeline
   is active, so the control names the order in force; leaving Timeline
   restores the visitor's own sort. The option is hidden, never a
   choice, and the select is disabled in Timeline, so no change event
   can fire from it. This supersedes the round-15 hold ("the Timeline
   sort control still shows the stale sort value while disabled").
2. The viewer "VR Parlor" link keeps the browsing context. It carries
   the open-time context across: the Reading List (?set=favs), the
   collection filter (?set=coll:<name>), or the series chip
   (?set=series:<k>), in that order. From-all opens (hero, Featured
   shelf, #STA-#### hash) and searches fall back to the card's first
   series, as before. The set is keyed off the open-time context, not
   raw state, because from-all opens leave state holding a stale
   filter while the viewer context is "All items".

## Parlor changes shipped

3. "/" focuses the Find box. Pressing "/" anywhere outside a text
   field puts the cursor in Find, including from the set dropdown (a
   select takes no text, the round-20 gallery precedent); inside the
   Find box, or any input, "/" types as itself. The Find box names the
   key in its title ("Press / to focus Find") and the keyboard hint
   line names it too. This supersedes the round-20 deferral.
4. The caption names the incoming card at once. showPos draws the
   caption — plaque, flat title and meta, crumb, wall highlight — for
   the incoming card before the texture load, instead of only inside
   the load callback; the callback still redraws both as an idempotent
   refresh. The projector dip is untouched: drawCaption never writes
   statusEl or projValue, and paintedIdx still flips only when the
   texture is really on the planes.
5. Find can always be cleared. The × follows the box (visible whenever
   it holds text, including after a no-match search); emptying the box
   clears the search at once, so the native (x) or select-all-delete
   cannot leave the box and the set disagreeing; and clearing always
   empties the box and hides the × even with no search running. The
   failed query still stays in the box for correction (round 19) — the
   × is the one-tap way out of it.
6. The intro text names the shelf behaviour of the double arrows. The
   line now reads "its double arrows jump ten cards — or to the first
   and last page on the shelves", instead of promising ten cards in
   both states.
7. The clear-search button uses a glyph every font has. The live
   verification walk found the ✕ (U+2715) rendering as a hollow
   square in screenshots — and the button's whole visible affordance
   is that one glyph, so on a machine without a font carrying it the
   button reads as an empty box. It now shows × (U+00D7), which is
   in Inter and already used elsewhere in vr.html. Same button, same
   label, same behaviour; only the drawn mark changes.

## Deliberately not changed

- The round-15/17/18/19/20 deliberately-not-changed lists still stand
  in full, except where this round supersedes two lines: the Timeline
  sort control now reads "In date order" while Timeline is active
  (change 1 amends the round-15 hold), and "/" now reaches the Parlor
  Find box (change 2 amends the round-20 deferral).
- No bigger change was needed: the audit found small clear wins, so
  the Nov 1 bigger-change latitude was not invoked. A Places view
  was considered and rejected again: places are free text with
  near-duplicate variants (307 distinct place strings; "Niagara
  Falls", "Niagara Falls, New York", "Niagara Falls, Ontario" are
  three rows for one falls), so a list would show the same place
  three times unless the catalog data were normalized, which bigger
  changes never touch.
- The Timeline decade jump was considered and deferred again: reaching
  the 1900s band in Timeline view takes 75 Show-more clicks (the
  1900s band starts at card 3,636 of 4,236), and a jump would have to
  expand the list to reach its decade — a bigger change needing its own
  design, not a small win. The design is feasible (set `shown` far
  enough, then scroll to the band heading) and stays queued.
- No "show all" control was added: reaching all 4,236 items would take
  about 87 further Show-more clicks, but rendering the whole catalog
  at once would put 4,236 cards in the DOM; the incremental Show more
  is the established design.
- Arrow-key stepping stays dead right after using Find (Enter) or the
  set dropdown: parlorKey correctly ignores arrows while focus sits
  in an input or select, and the fix (moving focus to the Next button
  after the action) trades the dead arrows for a Tab order that
  restarts from the card controls — a deliberate call for a later
  round, not a silent change. The kbdhint's "Arrow keys step" promise
  is the thing that makes this a live candidate.
- The Find box keeps a stale query after switching away from a search
  set (selectSet never clears it): the stale text is also a re-runnable
  query (press Enter to re-run it), so this is a mild lie, not a dead
  end; deferred below the clear-affordance fix.
- The HOW TO VIEW button does not change its label when the box is
  open (see the walk observations above); the Finding Aid toggle does.
  Deferred, with the precedent named.
- The viewer still has no copy-link button (round 15 holds): the
  address bar carries the #STA-#### link, and the viewer already
  offers Save, VR Parlor, and the source links.
- Clearing a Parlor search still returns to All cards on the same
  card, not the pre-search set (round 11 design).
- The Timeline sort control's stale value is fixed by change 1; the
  sort control still reads disabled in Timeline (round 9 design).

## Verification

Headless harness, gallery: the managed Chromium in this VM refuses
direct startup (as in rounds 7–20), so the round-21 harness runs the
real index.html in jsdom with a fetch stub serving the repo's
browse.json, data.json, search chunks, and per-item records from
disk, and an Image stub that fires onload (harness at
~/workspace/goals/stereograph-archive/hidden_files/ui-round21-jsdom.cjs).
Expectations are computed from the repo's own browse.json, so a
catalog import between rounds does not stale them.

- 120 checks, 0 failures: the round-17/18/19/20 suite still holds in
  full (full catalog renders, newest-first default, full-screen
  focus mode, viewer keyboard paths, Featured shelf, search
  narrowing, reveal on the toolbar, back-to-top, view switches
  keeping the Show-more expansion, How to view under the toolbar,
  "/" focusing the search box); the round-21 checks hold: the hidden
  "In date order" option exists and is never a choice, the visible
  sort labels are unchanged, Timeline disables the sort control and
  reads "In date order" from both Shuffle and Recently added (the
  count line still names the date order), leaving Timeline restores
  Shuffle and Recently added each in turn; saving a card grows the
  Reading List, and the viewer "VR Parlor" link from the Reading List
  opens ?set=favs, from the Rijksmuseum filter opens
  ?set=coll%3ARijksmuseum, from the Falls & Rivers chip opens
  ?set=series%3Awater, and from the Featured shelf and from a search
  falls back to the card's first series (?set=series%3Awater). The
  edited script passes node --check. (The jsdom scrollIntoView
  TypeError in the harness output is the known jsdom limitation, as
  in round 20: the How to view toggle it follows still passes.)

Headless harness, Parlor: the full vr.html needs CDN three.js, so
the shipped functions are extracted from vr.html (not copied) and
executed against stubbed state (harness at
~/workspace/goals/stereograph-archive/hidden_files/ui-round21-parlor-check.mjs,
which supersedes the round-20 Parlor harness).

- 161 checks, 0 failures: the round-17/18/19/20 suite still holds in
  full (search, save, keyboard, wall jump, cabinet labels, Random
  opening the random card, flat wall buttons, selector agreeing at
  once); the round-21 checks hold: "/" focuses Find from the page,
  from the set dropdown, and while browsing, types as itself inside
  the Find box, is handled before the input guard, is allowed from a
  select, and is named in the Find box's title and the keyboard hint
  line; the caption is drawn for the incoming card before the texture
  load (caption at offset 998, load at 1034 in showPos), sits on the
  card-change path after the card is set, is still redrawn when the
  texture lands, the wall highlight moves with it, and drawing the
  caption never touches projValue or statusEl; a no-match search shows
  the clear button, clearing with no search still clears the box and
  hides its button and leaves the set alone, the Find box has an input
  listener that clears the search when the box empties and shows the
  button while the box holds text, and the box-clearing in
  clearParlorSearch runs before the no-search return; the intro text
  names the shelf behaviour of the double arrows and the old one-sided
  wording is gone. The vr.html module script passes node --check.

Live verification: after push, curl confirmed the new code served
(both pages 200; index.html carries the hidden timeline option and
viewerParlorSet; vr.html carries "Press / to focus Find", the input
listener, and "first and last page on the shelves"; browse.json
serves 4,236 items — GitHub Pages served the new deploy at once this
time, no lag as in round 19). The glyph fix (change 7) went up after
the walk and was curl-confirmed in the live vr.html once its deploy
landed (a couple of minutes behind the push, this time).

Live verification walk (desktop, 1920px, 03:13–03:20 CST, after the
new deploy): all six changes confirmed as seen live. (1) In Timeline
the disabled sort control showed "In date order", and back on Shelves
it showed "Recently added"; from Shuffle, Timeline again showed "In
date order" and Shelves restored "Shuffle". (2) From the Reading List
the viewer "VR Parlor" link was vr.html?set=favs#STA-1326; from the
Rijksmuseum filter it was vr.html?set=coll%3ARijksmuseum#STA-0890.
(3) "/" from the page background and from the set dropdown put the
cursor in Find (typing "/" inside Find typed as itself), and the hint
line now ends "/ focuses Find". (4) Find "niagara" changed the card
info at once to STA-0001 "Niagara Falls. (American Falls.)" while the
wall thumbnails were still loading slots. (5) A no-match "zzzqqq"
showed the clear button; clicking it returned to "All cards · 4236";
selecting all in the box and pressing Delete cleared the search the
same way. (6) The intro panel now reads "…its double arrows jump ten
cards — or to the first and last page on the shelves." No console
errors were visible. The walk left three regression checks unfinished
— gallery search "niagara" still narrowing to 46, Show more still
expanding 48 → 96, Parlor Random while browsing still opening a card
— those stand on the headless harness, which covers the search,
Show-more, and Random paths and passed in full. Two incidental
observations, both candidates for a later round, not defects in this
round's changes: clicking the "♥ Reading List" chip a second time did
not toggle it off (it stayed pressed, showing 0 items until "CLEAR
SEARCH & FILTERS" cleared it — that may have been the combined
Rijksmuseum filter, so it needs a clean re-check before anyone calls
it a bug); and the clear button's ✕ rendered as a hollow square in
the walk's screenshots, fixed as change 7 below. The walk also
confirms the live counts after wave 25: Holdings 4,236 items, Falls &
Rivers 943, Rijksmuseum 93.

What only a headset can judge: whether the in-room control row still
reads clearly in VR now that it shows only inside a session, and
whether the eight-pill reading row still feels uncrowded at arm's
length (held from round 10). Those are Clay's call in the headset.

## Commits (one per change, each revertible on its own)

1. `74665cba` — Gallery: Timeline sort control reads 'In date order' while Timeline is active
2. `138bf0d1` — Parlor: '/' focuses the Find box
3. `24c32e1e` — Gallery: viewer 'VR Parlor' link keeps the browsing context
4. `a44c5c09` — Parlor: caption names the incoming card at once
5. `e638e4b0` — Parlor: Find can always be cleared
6. `e7377558` — Parlor: intro text names what the double arrows do on the shelves
7. `fe488101` — Parlor: clear-search button uses a glyph every font has

## Veto list

1. Gallery Timeline sort: while Timeline is active the sort control
   now reads "In date order", instead of showing the stale sort
   ("Recently added", or "Shuffle" after a shuffle) while the list is
   in date order; leaving Timeline restores the visitor's own sort.
2. Parlor Find key: pressing "/" now puts the cursor in the Find box,
   including from the set dropdown, instead of doing nothing there;
   inside the Find box, or any input, "/" still types as itself.
3. Gallery viewer Parlor link: it now opens the Parlor in the set
   being browsed — the Reading List, the collection filter, or the
   series chip — instead of always opening the card in its first
   series set; from-all opens and searches still fall back to the
   card's first series.
4. Parlor caption: the heading, flat card info, and wall highlight
   now name the incoming card at once, instead of naming the previous
   card until the new picture loads; the picture itself still loads
   as before, and the projector dip is unchanged.
5. Parlor Find clear: the × clear button now appears whenever the
   Find box holds text (including after a no-match search), and
   emptying the box clears the search at once, instead of the button
   never appearing after a first-search no-match and the native (x)
   leaving the box and the set disagreeing.
6. Parlor intro text: the panel now says the double arrows jump ten
   cards "or to the first and last page on the shelves", instead of
   promising ten cards while browsing, where they jump to the first
   and last wall page.
7. Parlor clear button glyph: the button now shows × instead of ✕,
   because ✕ rendered as a hollow square in the verification walk;
   same button, same label, same behaviour, only the drawn mark
   changes.
