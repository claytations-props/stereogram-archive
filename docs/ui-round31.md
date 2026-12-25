# UI round 31 — jumps and flat nav name their destination, new tabs say so

Date: 2026-12-25

Scope: navigation and structure only. The established paper
catalogue-card language, squared chrome, gold primary action, and
tabular numerals stay as they are. Catalog: 6,843 items (repo and
live browse.json agreed at verification; wave 51 landed before and
during the round, STA-6754–STA-6853, with accession gaps held).

Tree check first: the tree was clean at the round's start with
fourteen wave-51 batch commits unpushed; one batch (STA-6851–6853)
landed dirty mid-check and committed a minute later, completing the
wave's hundred cards, and its tagging and phase-3 commits followed
while the round worked. Nothing else touched index.html or vr.html,
so the round proceeded, committing with --only pathspecs so no
other job's files could be swept in. The push was a plain
fast-forward carrying the wave-51 commits with this round's five,
as in rounds 24 and 26–30.

## Paths walked

Source audit of both pages against the round-15/17–30 holds,
following the round-28/29/30 naming family to its remaining members
(the two items round 30 deliberately left unbundled first), plus
the live site's served HTML before and after the push. No live
browser walk this round; the phone steps stay covered by the
harness regression checks, as in earlier rounds.

## Friction found

- The viewer's ten-item jumps named no destination: the step
  arrows learned theirs in round 30, so a screen reader jumping
  ten still learned the card only after landing on it.
- The viewer's source and full-resolution links named no card
  (round 30's deferral) and opened a new tab without saying so.
- Every Finding Aid "Browse in VR" link and the viewer's Research
  Notes link have opened a new tab since round 15 without saying
  so — a screen reader visitor got a fresh tab with no warning and
  no word that the gallery stayed behind.
- The Parlor Enter VR button named neither the card nor the
  shelves it opens on (round 30's other deferral); the landing
  text beside it says, but the button itself heard only "Enter VR".
- The Parlor flat row named the action in force (round 23) but no
  destination: stepping cards heard "Prev card" / "Next card" and
  learned the card after landing, and paging the wall heard no
  page number at all.

## Gallery changes shipped

1. The viewer ten-item jumps name the card they land on ("Jump
   back/forward ten items to: <title>", wrapping as the jump
   itself does). A list of ten or fewer keeps the generic name on
   its disabled jumps.
2. The source and full-resolution links name the card and the new
   tab ("View source for <title> on Wikimedia Commons (opens in a
   new tab)", "Full resolution image of <title> (opens in a new
   tab)"), set in fillRecord beside their hrefs; showCurrent
   clears the labels with the hrefs so a stepping visitor never
   hears the previous card's name on a dead link.
3. Each Finding Aid "Browse in VR" link and the Research Notes
   link announce the new tab in their label ("… (opens in a new
   tab)"). Visible text is unchanged.

## Parlor changes shipped

4. The Enter VR button names its destination ("Enter VR on
   <title>" while reading, "Enter VR browsing <set>" while
   browsing), synced in updateLanding beside the landSet line that
   already says it in prose. Visible text is unchanged. No comfort
   invariant touched: angular size caps, the projector dip, RECORD
   starting hidden, and the sound toggle are unchanged.
5. The flat nav buttons name where they land: the neighbouring
   card and the cards ten away while reading (wrapping as navShow
   does), the wall page number while browsing ("Previous wall
   page: page N of M", first/last page for the jumps). Spent
   buttons keep the generic name. drawCaption now calls
   syncFlatWallButtons on every card change, so the destinations
   can never lag the card on display, including after a set switch
   that lands on the same card.

## Deliberately not changed

- The round-15/17/18/19/20/21/22/23/24/25/26/27/28/29/30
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
~/workspace/goals/stereograph-archive/hidden_files/ui-round31-jsdom.cjs,
which supersedes the round-30 gallery harness; its round-30
Finding Aid label check now allows the new-tab suffix).

- 183 checks, 0 failures: the round-17–30 suite still holds in
  full; the round-31 checks hold: every Finding Aid VR link and
  Research Notes announce the new tab, the source and
  full-resolution links name the open card, both ten-item jumps
  name a destination, the forward jump's named destination is the
  card actually landed on, and the source label follows the jump.

Headless harness, Parlor: the shipped functions are extracted
from vr.html (not copied) and executed against stubbed state
(harness at
~/workspace/goals/stereograph-archive/hidden_files/ui-round31-parlor-check.mjs,
which supersedes the round-30 Parlor harness; its stub set gained
the landing elements and updateLanding, and its round-23 jump-label
check now expects the page-numbered label).

- 240 checks, 0 failures: the round-17–30 suite still holds; the
  round-31 checks hold: reading Prev/Next and jumps name the
  neighbouring and ten-away cards wrapping, destinations follow
  the card on display, browsing buttons name the wall page they
  land on with spent ends generic, a one-card set keeps generic
  names, drawCaption syncs the flat nav, and Enter VR names the
  card reading and the set browsing. Both pages' scripts pass
  node --check (the vr.html importmap is JSON, not a script).

Live verification: after push, curl confirmed the new code
served once the deploy landed (about a minute): both pages 200 on
vrparlor.com, index.html carries the jump destinations and the
new-tab labels, vr.html carries the Enter VR destination and the
flat-nav destinations; browse.json serves 6,843 items.

What only a headset can judge: nothing new this round — the
Parlor changes are the landing button's label and the flat nav
labels, and the in-room row is untouched. The held items from
round 10 (in-room control row, eight-pill reading row) remain
Clay's call in the headset.

## Commits (one per change, each revertible on its own)

1. `5a041156` — Gallery: viewer ten-item jumps name the card they land on
2. `85d0321e` — Gallery: source and full-resolution links name the card and the new tab
3. `141cdfae` — Gallery: Finding Aid VR and Research Notes links announce the new tab
4. `1823398f` — Parlor: Enter VR button names the card or shelves it opens on
5. `bca041cd` — Parlor: flat nav buttons name the card or wall page they land on

## Veto list

1. Gallery viewer jumps: the « 10 / 10 » buttons now name the card
   they land on for assistive tech, instead of naming no
   destination.
2. Gallery source links: "View source" and "Full resolution" now
   name the card and say they open a new tab, instead of naming
   neither.
3. Gallery new-tab links: each Finding Aid "Browse in VR" link and
   Research Notes now announce "(opens in a new tab)", instead of
   opening one without warning.
4. Parlor Enter VR: the button now names the card (or the shelves
   and set) it opens on for assistive tech, instead of only
   "Enter VR".
5. Parlor flat nav: Prev/Next and the double arrows now name the
   card or wall page they land on, instead of naming only the
   action.
