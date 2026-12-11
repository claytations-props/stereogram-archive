# UI round 25 — spent arrows, dead jumps, and focus that stays in the room

Date: 2026-12-11

Scope: navigation and structure only. The established paper
catalogue-card language, squared chrome, gold primary action, and
tabular numerals stay as they are. Catalog: 5,443 items (repo
browse.json and live site agreed at the audit walk and at
verification; wave 37 landed before the round, STA-5354–STA-5453,
with 10 accession gaps held).

Tree check first: at the round's start the only dirty file was
docs/harvest-queue.md, modified minutes before by the nightly growth
job, and the wave-37 masters upload was running. Neither touches
index.html or vr.html, so the round proceeded, as in rounds 23 and
24: nothing staged but my own files, the harvest-queue change left
exactly as found. A pull --rebase before pushing was refused over
that unstaged file; a fetch showed zero incoming commits, so the push
was a plain fast-forward carrying only this round's five commits.

## Paths walked

Live browser walk of vrparlor.com (02:41–02:45 CST, 1680px viewport)
plus source audit: gallery landing, search "niagara" (46) → card →
step → wrap → back; chip intersection to an empty state and its
clear; view switches and sort; the viewer "VR Parlor" link; Parlor
flat page, Find "yosemite" (51), wall paging, tile opening, card
stepping, sound and catalogue-card toggles, exit to the gallery,
reload. A source-level audit subagent ranked candidates against the
round-15/17–24 holds before the ship list was settled. The phone
steps were not executed live — the walk browser provides no way to
resize to ~390px — so the phone CSS rules stay covered by the
harness regression checks, as in earlier rounds.

## Friction found

- The Parlor wall's own page arrows never showed a spent end. They
  are the last arrow pair without one: the flat buttons disable at
  the ends (round 7) and the cabinet arrows dim (round 24), but a
  tap on the wall's ‹ on page 1 or › on the last page silently did
  nothing with both arrows looking live.
- The Parlor flat step buttons were live no-ops in small sets while
  reading. In a one-card set (a one-match search, a one-card Reading
  List) Prev/Next/«/» all wrap onto the same card; in any set of ten
  or fewer the ten-card jumps land exactly where they started — and
  Recent Accessions is always exactly ten, so its jump buttons were
  permanently dead while looking live. The gallery viewer had the
  one-item half since round 12, but its ten-item jumps had the same
  fault in a list of ten or fewer.
- Full screen broke the viewer's focus trap. Entering hides the
  header, including the focused Full screen button; leaving hides
  the floating exit button. Either way keyboard focus fell to the
  body, and the next Tab walked into the background page behind the
  modal viewer — the round-8 trap only cycles while focus is already
  inside.
- The viewer close button mislabelled its destination for from-all
  opens. It always read "✕ Back to results", but the hero, the
  Featured shelf, and a #STA-#### link open into All items — the
  walk arrived from the Parlor's back link and was offered a return
  to "results" it never saw.

## Walk observations that are not defects

- The gallery search DOES scroll to the results (rounds 23/24
  timing read, third round running): the code sets revealNext on the
  debounced input and the harness asserts the reveal landing on the
  toolbar. The walk read the page before the smooth scroll finished.
- The count line's "Showing N of M" reading stands (round 19 hold):
  N is the filtered total, and Show more names what is left to
  render. Chip and era counts staying catalog-wide, viewer stepping
  wrapping, "VR NOT SUPPORTED" being three.js's own disabled state,
  the Timeline sort reading "In date order" while disabled (round
  21), and series counts summing past the catalog total (membership,
  not a partition) are all held designs the walk re-flagged.
- The Timeline decade grouping still files STA-2489 under "1830s"
  (creator birth year as sort year): catalog data, recorded in
  rounds 18/20, not UI.
- The viewer title updating before the new image arrives, and wall
  tiles filling in as dark rectangles, are network loading (rounds
  11/15 holds).
- Reloading vr.html after a search restores the card in All cards,
  not the search set: search sets are not persisted (round 11
  design, noted again in the bigger-change assessment below).
- The flat control bar wrapping "Sound: On/Off" to a second row at
  1680px is the bar's flex wrap doing its job; no control was cut
  off or unreachable. Not changed.

## Parlor changes shipped

1. The wall page arrows dim at the spent end. renderWall sets the
   arrow at a spent end to a third of its brightness (vis material
   opacity 0.35, the round-24 cabinet treatment), and renderWall
   already runs on every page, set, and search change, so the
   dimming can never disagree with the page. Hover scale is
   untouched (setHover touches scale only).
2. The flat step and jump buttons disable in small sets while
   reading. Prev/Next read disabled in a one-card set, «/» in a set
   of ten or fewer, instead of wrapping silently onto the same card.
   Browsing behaviour is unchanged (wall-page ends, round 7), the
   keyboard still wraps, and syncFlatWallButtons already runs on
   every state, set, search, and save change via setState and
   renderWall, so the states can never disagree with the set.

## Gallery changes shipped

3. The viewer's ten-item jumps disable in lists of ten or fewer,
   where they landed exactly where they started. The one-item step
   arrows keep their round-12 behaviour; the keyboard still wraps.
4. Full screen keeps keyboard focus inside the viewer. setFs moves
   focus to the control that replaces the hidden one — the floating
   exit button on the way in, the Full screen button on the way
   out — when focus was stranded (on the body or inside the part
   being hidden). Focus that stays visible, such as the stage
   arrows, is left where it is.
5. The viewer close button names its destination. From-all opens
   (hero, Featured shelf, #STA-#### link) read "✕ Close"; opens from
   a browsed list keep "✕ Back to results".

## Deliberately not changed

- The round-15/17/18/19/20/21/22/23/24 deliberately-not-changed
  lists still stand in full.
- No bigger change was needed: the audit found small clear wins, so
  the Nov 1 bigger-change latitude was not invoked. Both queued
  bigger changes were re-assessed. The Timeline decade jump still
  renders ~4,700 cards to reach the 1900s band. Carrying a viewer
  search into the Parlor (?search=) is feasible but medium risk:
  the Parlor haystack has no blurb or creator text, so a card found
  by a blurb-only word would not be in the Parlor search set and
  needs a fallback; drawCaption's replaceState strips the query, so
  reload would lose the search unless that changes too (which also
  newly preserves ?set=); and a search set saved by persist() is
  forgotten on the next plain visit (round 11 semantics). It stays
  queued for its own round with those three traps named.
- Focus dropped when a focused Clear or Show more button hides
  itself (audit candidate 3) is deferred to a later round: the fix
  needs a deliberate focus target per button, and this round already
  carries one focus change.
- Finding Aid rows not naming their active state to assistive tech,
  the count line not being a live region, the wiggle slider being
  unnamed, and the Parlor record/sound toggles lacking aria-pressed
  (audit candidates 5, 8, 10) stay queued below the shipped wins.
- Multi-word search staying exact-phrase only ("falls niagara"
  finds nothing) is a semantics change, not a small win; not
  bundled.
- The viewer still has no copy-link button (round 15 holds), no
  "show all" control (round 21 holds), and clearing a Parlor search
  still returns to All cards on the same card (round 11 design).

## Verification

Headless harness, gallery: the real index.html in jsdom with a fetch
stub serving the repo's browse.json, data.json, search chunks, and
per-item records from disk, and an Image stub that fires onload
(harness at
~/workspace/goals/stereograph-archive/hidden_files/ui-round25-jsdom.cjs).
Expectations are computed from the repo's own browse.json.

- 139 checks, 0 failures: the round-17–24 suite still holds in full
  (full catalog renders, search narrowing and reveal, viewer
  keyboard paths, Featured shelf, chips toggling, How to view naming
  its state, loading count line, focus returning on viewer close);
  the round-25 checks hold: in the two-card Reading List the
  ten-item jumps are disabled with the step arrows live and the
  close button reads "✕ Back to results", a hero open reads
  "✕ Close" with the jumps live in the full catalog, entering full
  screen moves focus to the exit button, and leaving returns it to
  the Full screen button.

Headless harness, Parlor: the shipped functions are extracted from
vr.html (not copied) and executed against stubbed state (harness at
~/workspace/goals/stereograph-archive/hidden_files/ui-round25-parlor-check.mjs,
which supersedes the round-24 Parlor harness).

- 211 checks, 0 failures: the round-17–24 suite still holds (search,
  save, keyboard, wall jump, cabinet labels and arrow dimming, flat
  labels per state, grouped dropdown, flat sound toggle), with one
  round-19 check amended to the new rule (reading a one-card set now
  spends all four buttons; its intent — the buttons name their state
  honestly — is unchanged). The round-25 checks hold: renderWall
  carries the spent-end dimming for both wall arrows, reading a
  ten-card set spends the jumps with the steps live, an eleven-card
  set keeps all four live, and a two-card set spends only the jumps.
  The wall-arrow dimming itself stands on the extracted-source check
  plus the identical round-24 cabinet mechanism, since renderWall's
  tile building is stubbed in the harness. Both pages' scripts pass
  node --check.

Live verification: after push, curl confirmed the new code served
(both pages 200 on vrparlor.com after the deploy landed about a
minute later; index.html carries the ≤10 jump rule, the focus move,
and the close label; vr.html carries the wall-arrow dimming and the
small-set rule; browse.json serves 5,443 items).

Live verification walk (desktop, 1680px, 02:50–02:53 CST, after a
hard refresh): changes 2, 3, and 5 confirmed as seen live, change 4
confirmed in behaviour. (5) The Item of the Day open (STA-4480,
"Result 4470 of 5443 · All items") read "✕ CLOSE"; a Reading List
card (3 saved) read "✕ BACK TO RESULTS" and returned to the list.
(3) In that 3-card list « 10 and 10 » were disabled and greyed with
the step arrows live; in the full catalog the jumps were enabled.
(2) In the Parlor, Recent Accessions (10) while reading showed «
and » disabled with "‹ PREV CARD" / "NEXT CARD ›" enabled, and a
one-match Find ("lawler", Card 1 of 1) disabled all four. (4) Full
screen showed the floating "✕ EXIT FULL SCREEN" button and exit
returned to the normal viewer; no focus outline was visible around
it, which matches the :focus-visible styling after a mouse click —
the focus move itself stands on the harness, which asserts
activeElement on both transitions. (1) The wall-arrow dimming
cannot be judged reliably from the flat view (round 24's cabinet
note applies); it stands on the harness source check and the
identical cabinet mechanism. The walk browser's screenshot font
rendered ✕ as a hollow box while the page text and accessible label
carry the real character; earlier rounds saw the glyph render
normally, so this reads as the walk browser's font, not the page.
Catalog count 5,443 agreed on both pages. No console errors were
checked (DevTools not opened).

What only a headset can judge: whether the wall page arrows' dimmed
state reads clearly at arm's length in the room, and the held items
from round 10 (in-room control row, eight-pill reading row). Those
are Clay's call in the headset.

## Commits (one per change, each revertible on its own)

1. `fb2c396b` — Parlor: wall page arrows dim at the spent end
2. `d1082b07` — Parlor: flat step and jump buttons disable in small sets while reading
3. `54169f8b` — Gallery: viewer ten-item jumps disable in lists of ten or fewer
4. `b233907c` — Gallery: full screen keeps keyboard focus inside the viewer
5. `193912b4` — Gallery: viewer close button names its destination

## Veto list

1. Parlor wall page arrows: the arrow at a spent end now dims to a
   third of its brightness, instead of both arrows looking live at
   both ends while a tap at either end silently did nothing.
2. Parlor flat buttons while reading: Prev/Next now read disabled in
   a one-card set and «/» in a set of ten or fewer (Recent
   Accessions included), instead of wrapping silently onto the same
   card; browsing and the keyboard are unchanged.
3. Gallery viewer jumps: « 10 and 10 » now read disabled in a list of
   ten or fewer, where they landed exactly where they started; the
   step arrows and keyboard are unchanged.
4. Gallery full screen: entering or leaving full screen now moves
   keyboard focus to the exit or Full screen button, instead of
   dropping it to the page behind the viewer so the next Tab walked
   the background gallery.
5. Gallery viewer close button: opens with no results behind them
   (Item of the Day, Featured shelf, a card link, the Parlor's back
   link) now read "✕ Close" instead of "✕ Back to results"; opens
   from a browsed list are unchanged.
