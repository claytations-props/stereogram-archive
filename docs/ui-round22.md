# UI round 22 — the chip that toggles off, the button that says it is open, and arrows that step after Find

Date: 2026-12-03

Scope: navigation and structure only. The round-21 paper catalogue-card
language, squared chrome, gold primary action, tabular numerals, and
two-column phone grid stay as they are. Catalog: 4,651 items (repo
browse.json; the live site showed 4,551 at the audit walk — wave29's
100 items were committed but not yet deployed — and 4,651 at
verification once this round's push carried them).

Tree check first: at the round's start the tree was clean (HEAD
4f00e09f, wave29 tagging) and no import process was running. Nothing
staged but my own files; the four UI commits went up with a
pull --rebase reporting nothing incoming.

## Paths walked

Live browser walk of vrparlor.com (02:42–02:47 CST, ~1920px viewport)
plus source audit: gallery landing → chip filter → chip again; the How
to view button; Parlor flat page load, Find search (a match), set
switching, arrow stepping with focus in the Find box and on the set
dropdown. The phone steps were not executed live — the walk browser
provides no way to resize to ~390px — so the phone CSS rules stay
covered by the harness regression checks, as in earlier rounds. A
source-level probe settled one walk observation before the ship list
was settled (see below).

## Gallery friction found

- The series chips did not toggle off. They called setCat(k)
  outright, so clicking the active chip did nothing — the ♥ Reading
  List chip could not be toggled off (live walk, round 21), and
  neither could any series chip. The Finding Aid rows already toggle
  (setCat(state.cat===k?"all":k)); the chips simply did not. The
  only ways back to all items were the "All" chip or "Clear search &
  filters".
- The How to view button never said whether the box was open. It read
  "How to view" either way, while the Finding Aid toggle next to it
  says "tap to open" / "tap to close" (live walk, round 21). A
  visitor who opened the box had no label telling them the button
  closes it again.

## Parlor friction found

- Arrow keys stayed dead after a Find or a set change. parlorKey
  ignores arrows while focus sits in an input or select, and the Find
  box kept focus after Enter while the set dropdown kept focus after
  a change — so the arrows did nothing right after the two actions a
  keyboard visitor uses most (round 21 deferral). Worse, with focus
  on the dropdown, an arrow press moved the dropdown's own selection
  instead of stepping the card — the walk watched Right arrow switch
  the set back to the search set instead of stepping. The kbdhint's
  "Arrow keys step" promise is the thing that makes this live.
- The Find box kept a stale query after switching sets. selectSet
  never cleared it, so after switching away from a search set the box
  still showed the old query, with its ✕ still visible, while no
  search was running (round 21 deferral). The box named a search
  that was no longer in force.

## Walk observations that are not defects

- The chips DO show counts at load. The walk reported "Falls &
  Rivers shows no count; it only becomes 'Falls & Rivers · 1077'
  after clicking" — but a jsdom probe of the shipped page reads
  "All · 4651", "Falls & Rivers · 1101", "♥ Reading List · 1" the
  moment the grid renders (init calls updateChipCounts once the
  catalog loads; the walk's own report has the Reading List chip
  showing "· 1" on arrival). The walk read the chips before the
  catalog fetch resolved, when they still carry their plain pre-init
  labels; the count "appeared after clicking" because init had run
  by then. Not a defect. The walk's 1,077 is the live-site count at
  4,551 items; the repo count is 1,101 at 4,651.
- The walk read the Reading List chip's label as "▼ Reading List · 2"
  after clicking it. No ▼ exists anywhere in index.html or vr.html,
  and the chip's label is rebuilt only from the CATS label ("♥
  Reading List") plus its count — most likely a misread of the ♥
  glyph in the walk's screenshots. Not a defect; nothing to change.
- The three position displays do not disagree in the code. The walk
  reported the status saying "CARD 1 OF 46" while the card shown was
  STA-0002 and the caption said "Card 2 of 4551 · All cards", and a
  Find re-run leaving the card on STA-0002 while everything said
  "Card 1 of 46". The paths are self-consistent: selectSet goes
  through showPos, which draws the caption, the flat card info, and
  the crumb for the incoming card at once (round 21), and a Find
  re-run sets curPos=0 and shows the first match. The walk's
  sequence is best explained by focus sitting on the set dropdown:
  Enter on a select does not run Find, so the "re-run" never ran,
  and arrows on the dropdown move its selection natively — which is
  exactly the fault change 3 fixes (the dropdown is blurred after a
  change now, so the next arrow steps the card). The "‹ PREV was
  disabled because the counter believed it was card 1" is correct
  browse-mode behaviour: while browsing, PREV pages the wall, and
  it reads disabled on wall page 1 (rounds 7/17).
- The wall is not on the wrong page at load. The walk reported the
  Parlor loading on wall page 5 of 190 (cards 97–120) while the
  current card was STA-0001. The restore path derives the wall page
  from the restored card position (setState('browse') sets
  wallPage=Math.floor(curPos/PAGE)), and wallPage is never persisted
  on its own, so no load can land the wall away from its card. Most
  likely the walk browser's persisted parlorState from the round-21
  walk (a card in the 97–120 range) with the current card misread.
  Not reproduced from source; no change.
- The flat Prev/Next buttons mean different things by state — they
  page the wall while browsing and step cards while reading — and
  nothing on the buttons says so. That is the established round-17
  design, and relabelling them per state ("Prev page" / "Prev card")
  is a design decision, not a small win; deferred as a candidate for
  a later round, not shipped here.

## Gallery changes shipped

1. The series chips toggle off on a second tap. Clicking the active
   chip — Reading List, or any series chip — returns to All, the way
   the Finding Aid rows already toggle. Clicking "All" while already
   on All still just sets All. This supersedes the round-21 walk
   observation ("clicking the '♥ Reading List' chip a second time
   did not toggle it off").
2. The How to view button names its open state. It now reads "How to
   view · tap to close" while the box is open, with aria-expanded to
   match, instead of reading "How to view" either way. This
   supersedes the round-21 walk observation (the button "does not
   change its label when the box is open").

## Parlor changes shipped

3. Arrow keys step at once after a Find or a set change. A match
   blurs the Find box and a set switch blurs the set dropdown, so
   focus returns to the page and the arrows step the cards instead
   of doing nothing (or, on the dropdown, moving its selection). A
   no-match keeps focus in the box, so the failed query can be
   corrected in place (round 19). The blur lives in the named
   functions (runParlorSearch's match path, selectSet), so the
   harness tests it behaviourally; blurring when the control is not
   focused — the Find button path, the cabinet path — is a no-op. The
   fix is a blur, not a jump to the Next button, so the Tab order is
   not hijacked to the middle of the control bar. This supersedes
   the round-21 deferral ("Arrow-key stepping stays dead right after
   using Find (Enter) or the set dropdown").
4. The Find box follows the active set. Switching away from a search
   set empties the box and hides the ✕; switching back to the search
   set puts its query back in, so the box always names the search in
   force. The query is recovered from the search set's key
   ('search:' + the query). The search set itself survives the
   switch, so it stays in the dropdown and can be switched back to.
   runParlorSearch sets the set directly, not through selectSet, so
   a fresh search is untouched. This supersedes the round-21
   deferral ("The Find box keeps a stale query after switching away
   from a search set").

## Deliberately not changed

- The round-15/17/18/19/20/21 deliberately-not-changed lists still
  stand in full, except where this round supersedes three lines: the
  chips now toggle (change 1 amends the round-21 walk observation),
  the How to view button now names its open state (change 2 amends
  the round-21 walk observation), the arrows step after Find and set
  changes and the Find box follows the active set (changes 3 and 4
  amend the two round-21 deferrals).
- No bigger change was needed: the audit found small clear wins, so
  the Nov 1 bigger-change latitude was not invoked. The Timeline
  decade jump stays queued (round 21): reaching the 1900s band takes
  75 Show-more clicks, and a jump would have to expand the list to
  reach its decade — a bigger change needing its own design.
- No "show all" control was added (round 21 holds): rendering the
  whole catalog at once would put 4,651 cards in the DOM.
- The flat Prev/Next buttons keep their state-dependent meaning
  without per-state labels (see the walk observations above);
  relabelling them is deferred as a design candidate.
- The viewer still has no copy-link button (round 15 holds): the
  address bar carries the #STA-#### link.
- Clearing a Parlor search still returns to All cards on the same
  card, not the pre-search set (round 11 design).

## Verification

Headless harness, gallery: the managed Chromium in this VM refuses
direct startup (as in rounds 7–21), so the round-22 harness runs the
real index.html in jsdom with a fetch stub serving the repo's
browse.json, data.json, search chunks, and per-item records from
disk, and an Image stub that fires onload (harness at
~/workspace/goals/stereograph-archive/hidden_files/ui-round22-jsdom.cjs).
Expectations are computed from the repo's own browse.json, so a
catalog import between rounds does not stale them.

- 128 checks, 0 failures: the round-17/18/19/20/21 suite still holds
  in full (full catalog renders, newest-first default, full-screen
  focus mode, viewer keyboard paths, Featured shelf, search
  narrowing, reveal on the toolbar, back-to-top, view switches
  keeping the Show-more expansion, How to view under the toolbar,
  "/" focusing the search box, Timeline "In date order", viewer VR
  Parlor link keeping the browsing context); the round-22 checks
  hold: the Reading List chip filters to the one saved card and a
  second tap returns to all 4,651 with the chip unpressed, the Falls
  & Rivers chip filters to its 1,101 and a second tap returns to
  all, clicking All while on All stays on All, and the How to view
  button starts "How to view" / aria-expanded false, opens as "How
  to view · tap to close" / true, and closes back again. (The jsdom
  scrollIntoView TypeError in the harness output is the known jsdom
  limitation, as in rounds 20–21: the How to view toggle it follows
  still passes.)

Headless harness, Parlor: the full vr.html needs CDN three.js, so
the shipped functions are extracted from vr.html (not copied) and
executed against stubbed state (harness at
~/workspace/goals/stereograph-archive/hidden_files/ui-round22-parlor-check.mjs,
which supersedes the round-21 Parlor harness).

- 174 checks, 0 failures: the round-17/18/19/20/21 suite still holds
  in full (search, save, keyboard, wall jump, cabinet labels, Random
  opening the random card, flat wall buttons, selector agreeing at
  once, "/" focusing Find, caption naming the incoming card at once,
  Find always clearable, intro naming the shelf behaviour); the
  round-22 checks hold: a match blurs the Find box, a no-match keeps
  focus in the box, re-running the same query still blurs on the
  match, switching sets blurs the dropdown and the arrows step right
  after (next fires once on ArrowRight), the Find blur sits on the
  match path after the no-match branch, the set switch blurs the
  dropdown, a search leaves its query in the box, switching away
  empties the box and hides the ✕, switching back restores the
  query, switching to a collection also empties the box, the search
  set survives the switch, and selectSet restores the query from the
  search set key. The vr.html module script passes node --check.

Live verification: after push, curl confirmed the new code served
(both pages 200; index.html carries the chip toggle and the "tap to
close" label; vr.html carries the Find blur and the query restore
from the search set key; browse.json serves 4,651 items — GitHub
Pages served the new deploy at once this time, no lag as in round
19).

Live verification walk (desktop, 1920px, 02:55–02:57 CST, after a
hard refresh): all four changes confirmed as seen live. (1) The
Reading List chip filtered to its 2 saved cards and a second tap
returned to all 4,651, with "All" pressed again; the Falls & Rivers
chip did the same from its 1,101. (2) The How to view button read
"How to view · tap to close" while open and "How to view" again
once closed. (3) In reading view, after Find "niagara", Right arrow
stepped STA-0001 → STA-0002; after switching the set dropdown to All
cards, Right arrow with no click in between stepped STA-0002 →
STA-0003 while the set stayed "All cards · 4651" — the dropdown
selection no longer moves. (4) Switching the dropdown to All cards
left the Find box empty with the ✕ hidden; switching back to the
search set put "niagara" back in the box with the ✕ visible again.
No console errors were checked (DevTools not opened).

A first verification walk (02:51–02:55) reported all four changes
failed — it was testing the previous deploy: the site serves its
pages with Cache-Control: max-age=600, and the audit walk had loaded
the old HTML ~9 minutes earlier, inside the cache window, while
browse.json came back fresh (hence the new 4,651 count beside old
behaviour). The hard-refresh re-walk above is the valid one. Lesson
for later rounds: a verification walk must hard-refresh pages the
audit walk already loaded, or the 10-minute cache makes the new
deploy untestable. That walk also mis-tested change 3 in wall view,
where arrows page the wall by design — the re-walk tested it in
reading view, where arrows step cards.

What only a headset can judge: whether the in-room control row still
reads clearly in VR now that it shows only inside a session, and
whether the eight-pill reading row still feels uncrowded at arm's
length (held from round 10). Those are Clay's call in the headset.

## Commits (one per change, each revertible on its own)

1. `a0e0b418` — Gallery: series chips toggle off on a second tap
2. `f78c01ba` — Gallery: How to view button names its open state
3. `239bc066` — Parlor: arrow keys step at once after a Find or a set change
4. `dcd980cf` — Parlor: Find box follows the active set

## Veto list

1. Gallery series chips: clicking the active chip — Reading List or
   any series chip — now returns to All items, instead of doing
   nothing on a second tap; the only ways back were the "All" chip
   or "Clear search & filters".
2. Gallery How to view button: it now reads "How to view · tap to
   close" while the box is open, instead of reading "How to view"
   either way with nothing saying it closes the box.
3. Parlor arrow keys: after a Find match, or after changing the set,
   the arrow keys now step through the cards at once, instead of
   doing nothing while the Find box or the dropdown kept focus — or,
   on the dropdown, moving its selection instead of stepping; after
   a no-match search the Find box still keeps focus so the failed
   query can be corrected in place.
4. Parlor Find box: it now follows the active set — empty when no
   search is running, with its query back in place when the search
   set is switched back to — instead of keeping a stale query after
   switching away from a search set.
