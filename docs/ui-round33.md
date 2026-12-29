# UI round 33 — Clear and Shuffle name their scope, last toggles name their card

Date: 2026-12-29

Scope: navigation and structure only. The established paper
catalogue-card language, squared chrome, gold primary action, and
tabular numerals stay as they are. Catalog: 7,245 items (repo and
live browse.json agreed at verification; wave 55 landed before the
round, STA-7155–STA-7255, with accession gaps held).

Tree check first: the tree was clean at the round's start with
nine wave-55 commits unpushed. Nothing else touched index.html or
vr.html, so the round proceeded, committing with --only pathspecs
so no other job's files could be swept in. The push was a plain
fast-forward carrying the wave-55 commits with this round's five,
as in rounds 24 and 26–32.

## Paths walked

Source audit of both pages against the round-15/17–32 holds,
following the round-28–32 naming family to its remaining members
(the two items round 32 deliberately left unbundled first), plus
the live site's served HTML before and after the push. No live
browser walk this round; the phone steps stay covered by the
harness regression checks, as in earlier rounds.

## Friction found

- Both Clear buttons read only "Clear search & filters", naming
  none of what they would clear: a visitor who had stacked a
  collection, an era, and a search heard the same words as one
  with a search alone.
- "Shuffle again" named no pool, the same fault "Surprise me"
  shed in round 32, one button over. It reshuffles the current
  list.
- The viewer's Full screen button and its floating exit named no
  card, the last viewer controls naming neither the card nor a
  destination after rounds 28–31.
- The Parlor sound buttons still read only "Sound: On/Off"
  without naming the projector sound (round 32 deferral); on the
  flat page nothing beside the button names it at all.
- The Parlor catalogue-card toggle named no card (round 32
  deferral), while Save beside it has named its card since
  round 28.

## Gallery changes shipped

1. Both Clear buttons name the context in force ("Clear search &
   filters (currently: <context>)"), synced in render beside the
   toolbar button's hidden state. Visible text is unchanged.
2. "Shuffle again" names the list it reshuffles and its size
   ("Shuffle again: reshuffle <context> (N items)"), synced in
   render beside its hidden state. Visible text is unchanged.
3. The Full screen button and its floating exit name the card on
   display ("Full screen: <title>" / "Exit full screen:
   <title>"), synced by a new syncFsLabels on every card change
   and every full-screen toggle. Visible text is unchanged.

## Parlor changes shipped

4. Both sound buttons name the slide projector sound ("Slide
   projector sound: on/off"), synced in syncSoundBtn with their
   text and pressed state. Visible text is unchanged. No comfort
   invariant touched: angular size caps, the projector dip,
   RECORD starting hidden, and the sound toggle are unchanged.
5. The catalogue-card toggle names the card and its state
   ("Catalogue card for <title>: on/off") through a new
   syncRecBtn, called on the toggle and from syncFlatWallButtons
   on every card change. Visible text is unchanged; RECORD still
   starts hidden.

## Deliberately not changed

- The round-15/17/18/19/20/21/22/23/24/25/26/27/28/29/30/31/32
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
~/workspace/goals/stereograph-archive/hidden_files/ui-round33-jsdom.cjs,
which supersedes the round-32 gallery harness).

- 191 checks, 0 failures: the round-17–32 suite still holds in
  full; the round-33 checks hold: both Clear buttons name the
  searched context, Shuffle again names its pool ("All items
  (7245 items)" at the walk), and the full screen labels name
  the open card and follow the toggle on and off.

Headless harness, Parlor: the shipped functions are extracted
from vr.html (not copied) and executed against stubbed state
(harness at
~/workspace/goals/stereograph-archive/hidden_files/ui-round33-parlor-check.mjs,
which supersedes the round-32 Parlor harness; its stub set gained
the catalogue-card button and recordOn state, and its round-26
toggleRecord check now follows the syncRecBtn delegation).

- 248 checks, 0 failures: the round-17–32 suite still holds; the
  round-33 checks hold: both sound buttons name the projector
  sound and follow the toggle, and the catalogue-card label
  names the card and follows card and toggle state. Both pages'
  scripts pass node --check (the vr.html importmap is JSON, not
  a script).

Live verification: after push, curl confirmed the new code
served once the deploy landed (about a minute and a half; the
first check caught a partial deploy): both pages 200 on
vrparlor.com, index.html carries the Clear context, the Shuffle
pool, and syncFsLabels; vr.html carries the projector-sound
label and the catalogue-card card name; browse.json serves
7,245 items.

What only a headset can judge: nothing new this round — the
Parlor changes are flat-button labels, and the in-room row is
untouched. The held items from round 10 (in-room control row,
eight-pill reading row) remain Clay's call in the headset.

## Commits (one per change, each revertible on its own)

1. `a7c8d0e0` — Gallery: Clear buttons name the search and filters in force
2. `a2b91b44` — Gallery: Shuffle again names the list it reshuffles
3. `54556c9f` — Gallery: viewer full screen buttons name the card
4. `c8decdfe` — Parlor: sound buttons name the slide projector sound
5. `3f0efca0` — Parlor: catalogue card toggle names the card

## Veto list

1. Gallery Clear buttons: they now name the search and filters
   in force for assistive tech, instead of leaving a visitor to
   guess what clearing would drop.
2. Gallery Shuffle again: it now names the list it reshuffles
   and its size, instead of leaving a filtered visitor unsure
   whether the shuffle covers their results or the whole catalog.
3. Gallery full screen: the Full screen button and its exit now
   name the card on display, instead of naming no card.
4. Parlor sound buttons: they now name the slide projector
   sound for assistive tech, instead of only "Sound: On/Off".
5. Parlor catalogue card: the toggle now names the card whose
   catalogue card it shows or hides, instead of naming no card.
