# UI round 30 — links name their shelf and card, spent wall buttons hand focus on

Date: 2026-12-23

Scope: navigation and structure only. The established paper
catalogue-card language, squared chrome, gold primary action, and
tabular numerals stay as they are. Catalog: 6,643 items (repo
browse.json; wave 49 landed before the round, STA-6554–STA-6653,
with accession gaps held).

Tree check first: the tree was clean at the round's start, with
twelve wave-49 batch commits unpushed and zero incoming commits on
fetch. The push was a plain fast-forward carrying the wave-49
commits with this round's five, as in rounds 24 and 26–29.

## Paths walked

Source audit of both pages against the round-15/17–29 holds,
following the round-28/29 naming family (cards, hero actions, Save,
landing alt) to its remaining members and the round-26/27
spent-button family to the Parlor flat row, plus the live site's
served HTML before and after the push. No live browser walk this
round; the phone steps stay covered by the harness regression
checks, as in earlier rounds.

## Friction found

- Every Finding Aid row carried an identical "Browse in VR" link,
  so a screen reader's link list was a column of the same words
  with no collection or series named.
- The viewer Parlor link read only "VR Parlor" for assistive
  tech, naming no card — the fault the hero actions shed in
  round 29, one screen later.
- The viewer step arrows named no destination: a screen reader
  stepping a result list heard only "Previous item" / "Next
  item" and learned the card after landing on it.
- Paging the Parlor wall to its first or last page by repeated
  Enter disabled the flat button under keyboard focus, and focus
  fell to the body — the spent-button fault the gallery shelf
  arrows shed in round 27, in the flat Parlor row.
- The Parlor back link lands on the card's gallery record but
  named no card: "Back to the flat gallery" for every card.

## Gallery changes shipped

1. Each Finding Aid "Browse in VR" link names its shelf for
   assistive tech ("Browse <collection or series> in VR"), set
   with the label escaped for the attribute. Visible text is
   unchanged.
2. The viewer Parlor link names the card on display ("View
   <title> in the VR Parlor"), synced in showCurrent beside its
   href.
3. The viewer step arrows name the card they step to
   ("Previous item: <title>" / "Next item: <title>", wrapping as
   the step itself does). A one-item list keeps the generic name
   on its disabled arrows.

## Parlor changes shipped

4. A flat wall-paging button that disables itself under keyboard
   focus (first/last wall page, or a one-card reading set) hands
   focus to its counterpart, or to Browse the shelves when both
   directions are spent. The hand-off sits in
   syncFlatWallButtons, so it holds however the wall reached its
   end. No comfort invariant touched: angular size caps, the
   projector dip, RECORD starting hidden, and the sound toggle
   are unchanged.
5. The back link names the card it returns to ("Back to the flat
   gallery record for <title>"), synced in drawCaption beside
   its href.

## Deliberately not changed

- The round-15/17/18/19/20/21/22/23/24/25/26/27/28/29
  deliberately-not-changed lists still stand in full.
- No bigger change was needed: the audit found small clear wins,
  so the Nov 1 bigger-change latitude was not invoked. Both
  queued bigger changes stay queued for their own rounds: the
  Timeline decade jump and carrying a viewer search into the
  Parlor (?search=, with the three traps named in round 25).
- The Parlor Enter VR button still names no card, and the viewer
  source/full-resolution links still name no card; both were
  noted and left unbundled for a later round rather than
  widening this one past five changes.
- Multi-word search staying exact-phrase only is a semantics
  change, not a small win; not bundled.
- The viewer still has no copy-link button (round 15 holds) and
  no "show all" control (round 21 holds).

## Verification

Headless harness, gallery: the real index.html in jsdom with a
fetch stub serving the repo's browse.json, data.json, search
chunks, and per-item records from disk, and an Image stub that
fires onload (harness at
~/workspace/goals/stereograph-archive/hidden_files/ui-round30-jsdom.cjs,
which supersedes the round-29 gallery harness).

- 176 checks, 0 failures: the round-17–29 suite still holds in
  full; the round-30 checks hold: all 17 Finding Aid VR links
  name a distinct shelf, the viewer Parlor link names the open
  card, both step arrows name a destination, and the next
  arrow's named destination is the card actually stepped to.

Headless harness, Parlor: the shipped functions are extracted
from vr.html (not copied) and executed against stubbed state
(harness at
~/workspace/goals/stereograph-archive/hidden_files/ui-round30-parlor-check.mjs,
which supersedes the round-29 Parlor harness; its flat-button
stub gained a focus() for the hand-off checks).

- 229 checks, 0 failures: the round-17–29 suite still holds; the
  round-30 checks hold: spent Next on the last wall page hands
  focus to Prev, spent Prev on the first page hands it to Next,
  both directions spent hands it to Browse, and the back link
  names the card. Both pages' scripts pass node --check (the
  vr.html importmap is JSON, not a script).

Live verification: after push, curl confirmed the new code
served once the deploy landed: both pages 200 on vrparlor.com,
index.html carries the shelf-named VR links, the viewer Parlor
label, and the step destinations; vr.html carries the spent-
button hand-off and the back-link label; browse.json serves
6,643 items.

What only a headset can judge: nothing new this round — the
Parlor changes are the flat paging buttons' focus and the flat
back link's label, and the in-room row is untouched. The held
items from round 10 (in-room control row, eight-pill reading
row) remain Clay's call in the headset.

## Commits (one per change, each revertible on its own)

1. `0f754344` — Gallery: Finding Aid Browse in VR links name their shelf
2. `bb5db326` — Gallery: viewer Parlor link names the card on display
3. `8ab3982e` — Gallery: viewer step arrows name the card they step to
4. `ab83bdda` — Parlor: spent wall-paging buttons hand keyboard focus onward
5. `8cc104fa` — Parlor: back link names the card it returns to

## Veto list

1. Gallery Finding Aid links: each "Browse in VR" link now names
   its collection or series for assistive tech, instead of every
   row's link reading identically.
2. Gallery viewer Parlor link: it now names the card on display
   for assistive tech, instead of only "VR Parlor".
3. Gallery viewer step arrows: Previous/Next now name the card
   they step to for assistive tech, instead of naming no
   destination.
4. Parlor wall paging: a paging button that reaches the first or
   last wall page under keyboard focus now hands focus to its
   counterpart (or Browse when both are spent), instead of
   focus dropping to the top of the page.
5. Parlor back link: it now names the card whose gallery record
   it returns to, instead of "Back to the flat gallery" for
   every card.
