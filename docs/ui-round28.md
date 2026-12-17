# UI round 28 — a front door for the keyboard, cards that name themselves

Date: 2026-12-17

Scope: navigation and structure only. The established paper
catalogue-card language, squared chrome, gold primary action, and
tabular numerals stay as they are. Catalog: 6,043 items (repo
browse.json and live site agreed at verification; wave 43 landed
before the round, STA-5954–STA-6053, with accession gaps held).

Tree check first: the tree was clean at the round's start, with
twelve wave-43 batch commits unpushed and zero incoming commits on
fetch. The push was a plain fast-forward carrying the wave-43
commits with this round's five, as in rounds 24, 26, and 27.

## Paths walked

Source audit of both pages against the round-15/17–27 holds, plus
the live site's served HTML before and after the push. No live
browser walk this round; the phone steps stay covered by the
harness regression checks, as in earlier rounds.

## Friction found

- A keyboard visitor's first Tab stops were the hero buttons and
  all twelve Featured shelf items before the search box — the
  gallery's front door was about sixteen stops in. The "/" shortcut
  exists, but nothing on screen names it.
- A grid card and a Featured item are role=button divs whose
  accessible name was everything inside read in a row — image,
  accession number, title, place, series, heart — with no word that
  pressing one opens the record.
- The viewer hash already names the card (#STA-####), but the tab
  and history title stayed the generic site title, so two open
  cards were two identical tabs.
- Parlor Random was the last flat button that could be a live
  no-op: while reading a one-card set (a one-match search, a
  one-card Reading List) it could only land on the card already
  showing — the round-25 fault the step buttons shed.
- The Parlor flat Save named no card; a screen reader heard only
  "Save", while the gallery viewer's Save has named its card since
  round 10.

## Gallery changes shipped

1. A skip link ("Skip to search") is the first Tab stop, hidden
   until focused in the brass/gold language, and lands focus in
   the search box (focus first, then a guarded smooth scroll, so
   focus lands even where scrollIntoView is unavailable).
2. Grid cards and Featured items name themselves in one line —
   "Title — Place, Year. Open the record" — set with setAttribute
   so titles carrying quotes cannot break the label. The heart
   inside a card keeps its own label. Register rows are unchanged:
   round 20 deliberately kept the table row's own semantics.
3. The document title follows the open card
   ("STA-#### · Title — The Stereograph Archive") while the viewer
   is open, stepping included, and the site title is restored on
   close.

## Parlor changes shipped

4. Random reads disabled while reading a one-card set. While
   browsing it stays live, because there it still opens the card.
   If it disables itself under focus (Random pressed on the shelves
   of a one-card set opens the card and spends itself), focus hands
   to Browse the shelves, the way back. No comfort invariant
   touched: angular size caps, the projector dip, RECORD starting
   hidden, and the sound toggle are unchanged.
5. The flat Save button names the card on display
   ("Save <title> to the reading list" / "Remove <title> from the
   reading list"), synced in syncSaveUI wherever its text and
   pressed state already sync.

## Deliberately not changed

- The round-15/17/18/19/20/21/22/23/24/25/26/27
  deliberately-not-changed lists still stand in full.
- No bigger change was needed: the audit found small clear wins,
  so the Nov 1 bigger-change latitude was not invoked. Both queued
  bigger changes stay queued for their own rounds: the Timeline
  decade jump (renders ~4,700 cards to reach the 1900s band) and
  carrying a viewer search into the Parlor (?search=, with the
  three traps named in round 25).
- The Parlor landing image alt stays generic ("The current
  stereograph pair"); the landing title beside it already names
  the card, and alt naming was not bundled into change 5.
- aria-controls on the Finding Aid and How to view toggles was
  considered and left for a later round; aria-expanded already
  names their state.
- Multi-word search staying exact-phrase only is a semantics
  change, not a small win; not bundled.
- The viewer still has no copy-link button (round 15 holds) and
  no "show all" control (round 21 holds).

## Verification

Headless harness, gallery: the real index.html in jsdom with a
fetch stub serving the repo's browse.json, data.json, search
chunks, and per-item records from disk, and an Image stub that
fires onload (harness at
~/workspace/goals/stereograph-archive/hidden_files/ui-round28-jsdom.cjs).

- 164 checks, 0 failures: the round-17–27 suite still holds in
  full; the round-28 checks hold: the skip link is first in the
  body and points at the search box, pressing it lands focus in
  the box, a grid card and a Featured item each name themselves
  ending "Open the record", the document title is the site title
  before opening, follows the open card and a step, and is
  restored on close. One harness finding was fixed before push:
  jsdom has no scrollIntoView, which exposed that the skip handler
  scrolled before focusing; it focuses first now.

Headless harness, Parlor: the shipped functions are extracted
from vr.html (not copied) and executed against stubbed state
(harness at
~/workspace/goals/stereograph-archive/hidden_files/ui-round28-parlor-check.mjs,
which supersedes the round-27 Parlor harness).

- 222 checks, 0 failures: the round-17–27 suite still holds; the
  round-28 checks hold: Random is spent reading a one-card set,
  live browsing a one-card set and reading a two-card set, hands
  focus to Browse when it spends itself under focus, and the Save
  sync names the card. Both pages' scripts pass node --check
  (the vr.html importmap is JSON, not a script).

Live verification: after push, curl confirmed the new code
served once the deploy landed (about a minute): both pages 200
on vrparlor.com, index.html carries the skip link, the card
labels, and the title follow; vr.html carries the Random spent
rule and the Save label; browse.json serves 6,043 items.

What only a headset can judge: nothing new this round — the
Parlor changes are the flat Random and Save buttons, and the
in-room row is untouched. The held items from round 10 (in-room
control row, eight-pill reading row) remain Clay's call in the
headset.

## Commits (one per change, each revertible on its own)

1. `8fa5f332` — Gallery: skip link takes keyboard visitors straight to search
2. `c8b105da` — Gallery: cards and Featured items name themselves for assistive tech
3. `400b5a39` — Gallery: document title follows the open card
4. `55fecdef` — Parlor: Random reads disabled while reading a one-card set
5. `1071db52` — Parlor: Save button names the card on display

## Veto list

1. Gallery skip link: the first keyboard Tab stop is now a
   "Skip to search" link, hidden until focused, landing focus in
   the search box instead of tabbing past the hero and all twelve
   Featured items first.
2. Gallery card names: grid cards and Featured items now name
   themselves "Title — Place, Year. Open the record" for assistive
   tech, instead of the whole card being read out as the button's
   name with no word that it opens.
3. Gallery tab title: while a card is open the document title
   reads "STA-#### · Title — The Stereograph Archive" and returns
   to the site title on close, instead of every open card being an
   identical generic tab.
4. Parlor Random: it now reads disabled while reading a one-card
   set, where it could only land on the card already showing;
   browsing a one-card set it stays live because it opens the
   card, and spending itself under focus hands focus to Browse.
5. Parlor Save: the flat Save button now names the card on
   display for assistive tech, instead of only "Save".
