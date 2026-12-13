# UI round 26 — states a screen reader can hear, and focus handed onward

Date: 2026-12-13

Scope: navigation and structure only. The established paper
catalogue-card language, squared chrome, gold primary action, and
tabular numerals stay as they are. Catalog: 5,643 items (repo
browse.json and live site agreed at verification; wave 39 landed
before the round, STA-5554–STA-5653, with accession gaps held).

Tree check first: at the round's start the tree was dirty with
docs/harvest-queue.md modified and tagging/run-wave39.json untracked,
both from the nightly growth job minutes before, and nine wave-39
batch commits were unpushed. Neither file touches index.html or
vr.html, so the round proceeded, as in rounds 23–25: nothing staged
but my own files, the growth job's files left exactly as found. A
fetch showed zero incoming commits, so the push was a plain
fast-forward carrying the wave-39 batch commits with this round's
five, as in round 24.

## Paths walked

Source audit against the round-25 queued candidates, plus the live
site's served HTML before and after the push. The round-25 queue was
the audit's starting point: focus dropped when a focused Clear or
Show more button hides itself, Finding Aid rows not naming their
active state, the count line not being a live region, the wiggle
slider unnamed, and the Parlor record/sound toggles lacking
aria-pressed. All five were still true in the source and all five
ship this round. No live browser walk this round; the phone steps
stay covered by the harness regression checks, as in earlier rounds.

## Friction found

- A finding-aid row's active state was class-only. The chips carry
  aria-pressed, but a screen reader heard every collection and series
  row as an unpressed button even while it was the filter in force.
- The count line announced results only visually. A screen reader
  heard the grid rebuild after a search or filter with no result
  count spoken.
- The wiggle speed slider had a visible caption but no accessible
  name; the caption span is not a label.
- Show more and the Clear buttons hide themselves when their work is
  done — the last Show more reveals the final cards and vanishes,
  Clear vanishes once nothing is filtered — and a keyboard visitor
  standing on the button lost focus to the body, so the next Tab
  restarted at the top of the page. The round-14/24/25 focus family,
  deferred in round 25.
- The Parlor sound and catalogue-card toggles named their state in
  text only, with no pressed state for assistive tech, unlike Save
  beside them.

## Gallery changes shipped

1. Finding Aid rows carry aria-pressed, synced in render() so the
   rows stay honest however the filter changed (row tap, chip, or
   Clear), with the initial state set when each row is built.
2. The count line is a polite live region (role="status"), so
   "Showing N of M" is spoken after each search or filter change.
3. The wiggle speed slider gets aria-label="Wiggle speed".
4. Spent buttons hand keyboard focus onward. A keyboard Show more
   that reveals the last cards lands focus on the first newly
   revealed card (or register row); a keyboard Clear (toolbar or
   empty-state) lands focus back in the search box. Mouse clicks
   leave focus alone, as in round 14.

## Parlor changes shipped

5. The sound buttons (landing and flat) and the catalogue-card button
   carry aria-pressed, synced wherever their text is synced, so the
   pressed state can never disagree with the label. Defaults are
   unchanged: sound On, catalogue card off and hidden until toggled
   (RECORD still starts hidden; no comfort invariant touched).

## Deliberately not changed

- The round-15/17/18/19/20/21/22/23/24/25 deliberately-not-changed
  lists still stand in full.
- No bigger change was needed: the audit found small clear wins, so
  the Nov 1 bigger-change latitude was not invoked. Both queued
  bigger changes were re-assessed and stay queued for their own
  rounds: the Timeline decade jump (renders ~4,700 cards to reach
  the 1900s band) and carrying a viewer search into the Parlor
  (?search=, with the three traps named in round 25).
- Multi-word search staying exact-phrase only is a semantics change,
  not a small win; not bundled.
- The viewer still has no copy-link button (round 15 holds) and no
  "show all" control (round 21 holds).

## Verification

Headless harness, gallery: the real index.html in jsdom with a fetch
stub serving the repo's browse.json, data.json, search chunks, and
per-item records from disk, and an Image stub that fires onload
(harness at
~/workspace/goals/stereograph-archive/hidden_files/ui-round26-jsdom.cjs).
Expectations are computed from the repo's own browse.json.

- 150 checks, 0 failures: the round-17–25 suite still holds in full;
  the round-26 checks hold: the count line is a polite live region,
  the wiggle slider is named, All holdings starts pressed with every
  other row unpressed, a series row presses when chosen and unpresses
  when toggled off, a collection row presses while All holdings
  unpresses, a keyboard Clear lands focus in the search box and
  restores All holdings pressed, and a keyboard Show more on a
  66-item collection (Keystone View Company) hides itself and hands
  focus to the first newly revealed card, index 48.

Headless harness, Parlor: the shipped functions are extracted from
vr.html (not copied) and executed against stubbed state (harness at
~/workspace/goals/stereograph-archive/hidden_files/ui-round26-parlor-check.mjs,
which supersedes the round-25 Parlor harness).

- 215 checks, 0 failures: the round-17–25 suite still holds, with
  three round-19/24 checks amended to the new static button markup
  (their intent — the flat sound button's place in the bar — is
  unchanged); the round-26 checks hold: the three static toggles
  carry aria-pressed, sound on presses both sound buttons, toggling
  off unpresses both, and toggleRecord syncs aria-pressed with its
  text. Both pages' scripts pass node --check (the vr.html importmap
  is JSON, not a script).

Live verification: after push, curl confirmed the new code served
once the deploy landed (about a minute): both pages 200 on
vrparlor.com, index.html carries syncAidPressed, the live region, and
the wiggle label, vr.html carries the aria-pressed toggles, and
browse.json serves 5,643 items.

What only a headset can judge: nothing new this round — the Parlor
change is the flat/landing buttons' pressed state only, and the
in-room row is untouched. The held items from round 10 (in-room
control row, eight-pill reading row) remain Clay's call in the
headset.

## Commits (one per change, each revertible on its own)

1. `cd25b2b1` — Gallery: finding aid rows name their active state to assistive tech
2. `12e5746e` — Gallery: count line announces result counts as a live region
3. `6f502af9` — Gallery: wiggle speed slider gets an accessible name
4. `da0aef7d` — Gallery: spent Show more and Clear buttons hand keyboard focus onward
5. `f513420e` — Parlor: sound and catalogue-card toggles carry aria-pressed

## Veto list

1. Gallery Finding Aid: collection and series rows now report their
   pressed state to assistive tech, instead of every row sounding
   unpressed even while it was the filter in force.
2. Gallery count line: it is now a polite live region, so a screen
   reader hears "Showing N of M" after a search or filter, instead
   of the grid rebuilding in silence.
3. Gallery wiggle slider: it now has the accessible name "Wiggle
   speed", matching its visible caption.
4. Gallery spent buttons: a keyboard Show more that reveals the last
   cards now lands focus on the first newly revealed card, and a
   keyboard Clear lands focus back in the search box, instead of
   focus dropping to the top of the page when the button hid itself;
   mouse clicks are unchanged.
5. Parlor toggles: the sound buttons and the catalogue-card button
   now carry aria-pressed synced with their labels, instead of
   naming their state in text only; defaults are unchanged.
