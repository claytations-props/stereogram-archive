# UI round 29 — toggles name their boxes, the Parlor tab names its card

Date: 2026-12-21

Scope: navigation and structure only. The established paper
catalogue-card language, squared chrome, gold primary action, and
tabular numerals stay as they are. Catalog: 6,443 items (repo
browse.json; wave 47 landed before the round, STA-6354–STA-6453).

Tree check first: the tree was clean at the round's start, with
fifteen wave-47 batch commits unpushed and zero incoming commits on
fetch. The push was a plain fast-forward carrying the wave-47
commits with this round's five, as in rounds 24, 26, 27, and 28.

## Paths walked

Source audit of both pages against the round-15/17–28 holds, plus
the live site's served HTML after the push. No live browser walk
this round; the phone steps stay covered by the harness regression
checks, as in earlier rounds.

## Friction found

- The How to view and Finding Aid toggles carried aria-expanded but
  named no region, so assistive tech heard the state change with no
  pointer to what changed. Round 28 deferred this; it ships here.
- The hero's two actions named no card: a screen reader heard "Open
  the record" and "View in the VR Parlor" with the Item of the Day's
  title only in the heading above them — the fault the grid cards
  and Featured items shed in round 28.
- The grid heart's tooltip said "Save to reading list" even on a
  saved card, where pressing it removes the card. The aria-label
  named the true action all along; a mouse visitor hovering a filled
  heart was told the opposite of what the click does.
- The Parlor hash names the card (#STA-####) but the tab and history
  title stayed the generic Parlor title, so two open cards were two
  identical tabs — the fault the gallery viewer shed in round 28.
- The Parlor landing picture's alt stayed generic ("The current
  stereograph pair") whatever card it showed. Round 28 left it
  unbundled from the Save label; it ships here.

## Gallery changes shipped

1. The How to view toggle carries aria-controls="how"; the Finding
   Aid toggle names the two columns and the note it shows and hides
   on phones (aidColl, aidSeries, aidNote — ids added to those three
   elements).
2. The hero actions name the Item of the Day ("Open the record for
   <title>", "View <title> in the VR Parlor"), set with setAttribute
   so quoted titles cannot break the label.
3. The grid heart tooltip follows the saved state ("Remove from
   reading list" on a saved card), synced where its aria-label
   already syncs.

## Parlor changes shipped

4. The document title follows the card on display
   ("STA-#### · Title — The VR Parlor"), set in drawCaption beside
   the back-link and hash sync, so stepping and set switches carry
   it. No comfort invariant touched: angular size caps, the
   projector dip, RECORD starting hidden, and the sound toggle are
   unchanged.
5. The landing picture's alt names the card ("<title> stereograph
   pair"), set in updateLanding wherever the picture itself swaps.

## Deliberately not changed

- The round-15/17/18/19/20/21/22/23/24/25/26/27/28
  deliberately-not-changed lists still stand in full, including the
  count line's "Showing N of M" reading (round 19 hold, re-checked
  this round and left standing).
- No bigger change was needed: the audit found small clear wins,
  so the Nov 1 bigger-change latitude was not invoked. Both queued
  bigger changes stay queued for their own rounds: the Timeline
  decade jump and carrying a viewer search into the Parlor
  (?search=, with the three traps named in round 25).
- Multi-word search staying exact-phrase only is a semantics
  change, not a small win; not bundled.
- The viewer still has no copy-link button (round 15 holds) and
  no "show all" control (round 21 holds).

## Verification

Headless harness, gallery: the real index.html in jsdom with a
fetch stub serving the repo's browse.json, data.json, search
chunks, and per-item records from disk, and an Image stub that
fires onload (harness at
~/workspace/goals/stereograph-archive/hidden_files/ui-round29-jsdom.cjs,
which supersedes the round-28 gallery harness).

- 170 checks, 0 failures: the round-17–28 suite still holds in
  full; the round-29 checks hold: both toggles name their regions
  and every named id exists, both hero actions name the Item of the
  Day, and the heart tooltip matches and flips with the saved
  state.

Headless harness, Parlor: the shipped functions are extracted
from vr.html (not copied) and executed against stubbed state
(harness at
~/workspace/goals/stereograph-archive/hidden_files/ui-round29-parlor-check.mjs,
which supersedes the round-28 Parlor harness).

- 224 checks, 0 failures: the round-17–28 suite still holds; the
  round-29 checks hold: drawCaption sets the document title from
  the card, and updateLanding names the card in the picture alt.
  Both pages' scripts pass node --check (the vr.html importmap is
  JSON, not a script).

Live verification: after push, curl confirmed the new code
served once the deploy landed: both pages 200 on vrparlor.com,
index.html carries the aria-controls wiring, the hero labels, and
the heart tooltip sync; vr.html carries the title follow and the
landing alt; browse.json serves 6,443 items.

What only a headset can judge: nothing new this round — the
Parlor changes are the flat document title and the landing alt,
and the in-room row is untouched. The held items from round 10
(in-room control row, eight-pill reading row) remain Clay's call
in the headset.

## Commits (one per change, each revertible on its own)

1. `253b0934` — Gallery: How to view and Finding Aid toggles name the region they open
2. `6e0cb92d` — Gallery: hero actions name the Item of the Day
3. `e6b53e3e` — Gallery: grid heart tooltip follows the saved state
4. `67da65e6` — Parlor: document title follows the card on display
5. `317b3553` — Parlor: landing picture alt names the card

## Veto list

1. Gallery toggle regions: the How to view and Finding Aid toggles
   now name the box they open for assistive tech (aria-controls),
   instead of announcing only open/closed with no pointer to what
   changed.
2. Gallery hero actions: "Open the record" and "View in the VR
   Parlor" now name the Item of the Day for assistive tech, instead
   of naming no card.
3. Gallery heart tooltip: hovering a saved card's heart now reads
   "Remove from reading list", instead of "Save to reading list"
   on a click that removes it.
4. Parlor tab title: the document title now reads
   "STA-#### · Title — The VR Parlor" for the card on display,
   instead of every open card being an identical generic tab.
5. Parlor landing alt: the landing picture's alt text now names
   the card it shows, instead of staying "The current stereograph
   pair" for every card.
