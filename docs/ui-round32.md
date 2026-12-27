# UI round 32 — random picks name their pool, last same-tab external links fixed

Date: 2026-12-27

Scope: navigation and structure only. The established paper
catalogue-card language, squared chrome, gold primary action, and
tabular numerals stay as they are. Catalog: 7,043 items (repo and
live browse.json agreed at verification; wave 53 landed before and
during the round, STA-6954–STA-7053, with accession gaps held).

Tree check first: the tree was clean at the round's start with
seven wave-53 batch commits unpushed and the Sheldon batch still
running; it and the wave's tagging, phase-3, and queue-marking
commits landed while the round worked. Nothing else touched
index.html or vr.html, so the round proceeded, committing with
--only pathspecs so no other job's files could be swept in. The
push was a plain fast-forward carrying the wave-53 commits with
this round's five, as in rounds 24 and 26–31.

## Paths walked

Source audit of both pages against the round-15/17–31 holds,
following the round-28/29/30/31 naming family to its remaining
members (the random picks and the flat Browse button) and the
round-15/31 new-tab family to the last same-tab external links,
plus the live site's served HTML before and after the push. No
live browser walk this round; the phone steps stay covered by the
harness regression checks, as in earlier rounds.

## Friction found

- "Surprise me" named no pool: after a search or filter, nothing
  said whether the random card came from those results or the
  whole catalog. It picks from the current list.
- The catalogue record's license link was the one external link
  that navigated in the same tab, leaving the viewer and the card
  behind; source, full resolution, and Research Notes all open a
  new tab and say so (round 31).
- The wiggle speed slider's value is a bare interval in
  milliseconds, so a screen reader heard only "170" with no unit
  or meaning.
- The Parlor flat Browse button named neither the set whose
  shelves it opens nor the card "Back to the card" returns to,
  and Random named no pool — the last flat buttons naming no
  destination after round 31.
- The Parlor landing's projector-sound credit links navigated in
  the same tab, leaving the landing and the card behind.

## Gallery changes shipped

1. "Surprise me" names its pool and size for assistive tech
   ("Surprise me: open a random item from <context> (N items)",
   or "no items to pick from" on its disabled empty state),
   synced in render beside its disabled state. Visible text is
   unchanged.
2. The catalogue record's license link opens a new tab and says
   so ("License: <license> (opens in a new tab)").
3. The wiggle speed slider carries a value text naming its unit
   ("170 milliseconds between halves"), refreshed in spd on
   every change.

## Parlor changes shipped

4. The flat Browse and Random buttons name their destination:
   "Browse the shelves of <set>" while reading, "Back to the
   card: <title>" while browsing, and "Open a random card from
   <set> (N cards)". Synced in syncFlatWallButtons with the nav
   destinations, so they follow every card and set change.
   Visible text is unchanged. No comfort invariant touched:
   angular size caps, the projector dip, RECORD starting hidden,
   and the sound toggle are unchanged.
5. The landing credit links (the freesound page and the CC BY
   4.0 license) open a new tab and announce it in their labels.
   Visible text is unchanged.

## Deliberately not changed

- The round-15/17/18/19/20/21/22/23/24/25/26/27/28/29/30/31
  deliberately-not-changed lists still stand in full.
- No bigger change was needed: the audit found small clear wins,
  so the Nov 1 bigger-change latitude was not invoked. Both
  queued bigger changes stay queued for their own rounds: the
  Timeline decade jump and carrying a viewer search into the
  Parlor (?search=, with the three traps named in round 25).
- The Parlor sound buttons still read only "Sound: On/Off"
  without naming the projector sound, and the catalogue-card
  toggle names no card; noted and left unbundled for a later
  round rather than widening this one past five changes.
- Multi-word search staying exact-phrase only is a semantics
  change, not a small win; not bundled.
- The viewer still has no copy-link button (round 15 holds) and
  no "show all" control (round 21 holds).

## Verification

Headless harness, gallery: the real index.html in jsdom with a
fetch stub serving the repo's browse.json, data.json, search
chunks, and per-item records from disk, and an Image stub that
fires onload (harness at
~/workspace/goals/stereograph-archive/hidden_files/ui-round32-jsdom.cjs,
which supersedes the round-31 gallery harness).

- 186 checks, 0 failures: the round-17–31 suite still holds in
  full; the round-32 checks hold: Surprise me names its pool
  ("All items (7043 items)" at the walk), the wiggle slider
  names its unit, and the open record's license link opens a new
  tab with the announcement.

Headless harness, Parlor: the shipped functions are extracted
from vr.html (not copied) and executed against stubbed state
(harness at
~/workspace/goals/stereograph-archive/hidden_files/ui-round32-parlor-check.mjs,
which supersedes the round-31 Parlor harness; its Browse stub
gained the attribute support the new label needs).

- 244 checks, 0 failures: the round-17–31 suite still holds; the
  round-32 checks hold: Browse names the set while reading and
  the card while browsing, Random names its pool and size, and
  both landing credit links open a new tab and say so. Both
  pages' scripts pass node --check (the vr.html importmap is
  JSON, not a script).

Live verification: after push, curl confirmed the new code
served once the deploy landed (about a minute): both pages 200
on vrparlor.com, index.html carries the Surprise pool, the
license new-tab label, and the wiggle unit; vr.html carries the
Browse/Random destinations and the credit new-tab labels;
browse.json serves 7,043 items.

What only a headset can judge: nothing new this round — the
Parlor changes are flat-button labels and landing credit links,
and the in-room row is untouched. The held items from round 10
(in-room control row, eight-pill reading row) remain Clay's
call in the headset.

## Commits (one per change, each revertible on its own)

1. `09c24947` — Gallery: Surprise me names the pool it picks from
2. `9b5cc471` — Gallery: catalogue record license link opens a new tab and says so
3. `2422e7c1` — Gallery: wiggle speed slider names its unit
4. `762f3b10` — Parlor: flat Browse and Random buttons name their destination
5. `c5bb4fd5` — Parlor: landing credit links open a new tab and say so

## Veto list

1. Gallery Surprise me: it now names the pool it picks from and
   its size for assistive tech, instead of leaving a filtered
   visitor unsure whether the random card comes from their
   results or the whole catalog.
2. Gallery license link: the catalogue record's license link now
   opens a new tab and says so, instead of leaving the viewer
   and the card behind in the same tab.
3. Gallery wiggle speed: the slider now speaks its value with
   its unit ("170 milliseconds between halves"), instead of a
   bare number.
4. Parlor flat Browse and Random: Browse now names the set (or
   the card it returns to) and Random names its pool and size
   for assistive tech, instead of naming no destination.
5. Parlor landing credits: the projector-sound credit links now
   open a new tab and say so, instead of leaving the landing
   behind in the same tab.
