# UI round 27 — the last spent buttons hand focus onward, and the Parlor crumb speaks

Date: 2026-12-15

Scope: navigation and structure only. The established paper
catalogue-card language, squared chrome, gold primary action, and
tabular numerals stay as they are. Catalog: 5,843 items (repo
browse.json and live site agreed at verification; wave 41 landed
before the round, STA-5754–STA-5853, with accession gaps held).

Tree check first: the tree was clean at the round's start, with
twelve wave-41 batch commits unpushed and zero incoming commits on
fetch. The push was a plain fast-forward carrying the wave-41
commits with this round's five, as in rounds 24 and 26.

## Paths walked

Source audit of both pages against the round-15/17–26 holds,
following the round-26 spent-button family to its remaining
members, plus the live site's served HTML before and after the
push. No live browser walk this round; the phone steps stay
covered by the harness regression checks, as in earlier rounds.

## Friction found

- Back to top hid itself under keyboard focus. The button shows
  only past 800px of scroll, so pressing it by keyboard scrolled
  to the top, the button vanished, and focus fell to the body —
  the round-26 spent-button fault, one control later.
- The Featured shelf arrows disable at each end (round 14), so
  paging the shelf to its end by repeated Enter disabled the
  arrow under focus and dropped focus to the body.
- The viewer dialog named itself only "Item viewer", so a screen
  reader opening a card heard the generic label, not which card.
- The Parlor search-clear button hid itself once the search was
  gone, dropping keyboard focus to the body — the gallery Clear
  fault fixed in round 26, in the Parlor.
- The Parlor set crumb names the set, card position, and wall
  page visually, but a screen reader heard none of it change
  while stepping cards or paging the wall.

## Gallery changes shipped

1. Back to top hands keyboard focus to the page title (now
   focusable, tabindex -1, focused without scrolling so the
   smooth scroll still runs). Mouse clicks leave focus alone,
   as in round 14.
2. A Featured shelf arrow that disables itself under focus hands
   focus to its counterpart, or to the first shelf item when the
   whole shelf fits and both arrows are spent. The hand-off sits
   in syncShelfBtns, so it holds however the shelf reached its
   end (arrow presses, scroll, resize).
3. The viewer dialog is labelled by the card title
   (aria-labelledby="vTitle") instead of the generic "Item
   viewer". showCurrent sets the title before focus lands on
   the close button, so the name is never empty on open.

## Parlor changes shipped

4. The search-clear button hands keyboard focus back to the
   Find box, ready for the next search, instead of hiding
   itself under focus. Mouse clicks leave focus alone.
5. The set crumb is a polite live region (role="status"), so
   "Current set · … · Card N of M" (and the wall page while
   browsing) is spoken after each step, page, or set change,
   like the gallery count line since round 26. No comfort
   invariant touched: angular size caps, the projector dip,
   RECORD starting hidden, and the sound toggle are unchanged.

## Deliberately not changed

- The round-15/17/18/19/20/21/22/23/24/25/26
  deliberately-not-changed lists still stand in full.
- No bigger change was needed: the audit found small clear
  wins, so the Nov 1 bigger-change latitude was not invoked.
  Both queued bigger changes stay queued for their own rounds:
  the Timeline decade jump (renders ~4,700 cards to reach the
  1900s band) and carrying a viewer search into the Parlor
  (?search=, with the three traps named in round 25).
- The Parlor status line was not made a live region: it carries
  "Loading card: …" on every step, which would talk over the
  crumb. The crumb alone announces position; the status line
  stays visual.
- Multi-word search staying exact-phrase only is a semantics
  change, not a small win; not bundled.
- The viewer still has no copy-link button (round 15 holds) and
  no "show all" control (round 21 holds).

## Verification

Headless harness, gallery: the real index.html in jsdom with a
fetch stub serving the repo's browse.json, data.json, search
chunks, and per-item records from disk, and an Image stub that
fires onload (harness at
~/workspace/goals/stereograph-archive/hidden_files/ui-round27-jsdom.cjs).

- 156 checks, 0 failures: the round-17–26 suite still holds in
  full; the round-27 checks hold: a keyboard Back to top lands
  focus on the page title, mid-shelf both arrows are live, the
  spent next arrow hands focus to prev and the spent prev arrow
  hands it back to next, the viewer dialog is labelled by the
  card title with no generic label left, and the title is
  present for the dialog name on open.

Headless harness, Parlor: the shipped functions are extracted
from vr.html (not copied) and executed against stubbed state
(harness at
~/workspace/goals/stereograph-archive/hidden_files/ui-round27-parlor-check.mjs,
which supersedes the round-26 Parlor harness).

- 217 checks, 0 failures: the round-17–26 suite still holds,
  with one earlier check amended to the new search-clear handler
  shape (its intent — the button wires the clear — is
  unchanged); the round-27 checks hold: the crumb is a polite
  live region in the served markup, and the clear handler hands
  keyboard focus to the Find box. Both pages' scripts pass
  node --check (the vr.html importmap is JSON, not a script).

Live verification: after push, curl confirmed the new code
served once the deploy landed (about a minute): both pages 200
on vrparlor.com, index.html carries pageTop and the
aria-labelledby dialog, vr.html carries the live crumb and the
clear-focus handler, and browse.json serves 5,843 items.

What only a headset can judge: nothing new this round — the
Parlor changes are the flat clear button's focus and the flat
crumb's live region, and the in-room row is untouched. The held
items from round 10 (in-room control row, eight-pill reading
row) remain Clay's call in the headset.

## Commits (one per change, each revertible on its own)

1. `6b0ca9b8` — Gallery: Back to top hands keyboard focus to the page title
2. `96f18362` — Gallery: spent Featured shelf arrows hand keyboard focus onward
3. `731ccee7` — Gallery: viewer dialog is named by the card title
4. `9ef413b6` — Parlor: search clear hands keyboard focus back to the Find box
5. `d78e7fc0` — Parlor: set crumb announces set and position as a live region

## Veto list

1. Gallery Back to top: a keyboard press now lands focus on the
   page title, instead of focus dropping to the top of the page
   when the button hid itself; mouse clicks are unchanged.
2. Gallery Featured shelf arrows: an arrow that reaches its end
   under keyboard focus now hands focus to the other arrow,
   instead of dropping it to the top of the page.
3. Gallery viewer dialog: it is now named by the card title for
   assistive tech, instead of the generic "Item viewer".
4. Parlor search clear: a keyboard press now lands focus back
   in the Find box, instead of focus dropping when the button
   hid itself; mouse clicks are unchanged.
5. Parlor set crumb: it is now a polite live region, so a
   screen reader hears the set and card position after each
   step or wall page, instead of the crumb changing in silence.
