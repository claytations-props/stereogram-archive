# UI round 23 — the buttons that say page or card, and a grouped set list

Date: 2026-12-05

Scope: navigation and structure only. The round-22 paper catalogue-card
language, squared chrome, gold primary action, tabular numerals, and
two-column phone grid stay as they are. Catalog: 4,834 items (repo
browse.json at verification; 4,807 at the audit's start — wave 31 was
mid-import — and the live site showed 4,771 at the audit walk, 4,792
at the re-checks, and 4,834 at verification once this round's push
carried wave 31's commits through STA-4844).

Tree check first: at the round's start the tree was clean (HEAD
ba6fb97e, wave31 tagging fix) and the nightly growth import was
running (wave31-shawsgarden batch engine, then Louisiana), but the
batch engine never writes index.html or vr.html (its own header says
so) and it works in staging/ and records/, so the round proceeded:
no other job touched the round's files. The import committed twice
mid-round (STA-4818–STA-4844); nothing staged but my own files; the
two UI commits went up with a pull --rebase reporting nothing
incoming, and the push carried the wave31 commits with them, as in
round 22.

## Paths walked

Live browser walk of vrparlor.com (02:41–02:45 CST, ~1680px viewport)
plus source audit: gallery landing → chip filter → chip again; the How
to view button; search → result → card → step → back; Timeline bands
and the era filter; the viewer modes and VR Parlor link; Parlor flat
page load, Find search (a match), arrow stepping, set switching, wall
paging. A source-level audit subagent ranked candidates against the
round-15/17/18/19/20/21/22 holds before the ship list was settled.
Two walk observations that contradicted the source were re-checked
live in a second browser task (02:47–02:50 CST) before the ship list
was settled — see the walk observations below. The phone steps were
not executed live — the walk browser provides no way to resize to
~390px — so the phone CSS rules stay covered by the harness
regression checks, as in earlier rounds.

## Gallery friction found

- None that ships. The walk's two gallery candidates did not survive
  the re-checks (see below), and the era filter's leak is catalog
  data, not UI.

## Parlor friction found

- The flat Prev/Next buttons (and the «/» jumps, and the keyboard
  hint) did not say whether they page the wall or step cards. They
  read only "‹ Prev" / "Next ›" and "«" / "»" in both states, and the
  hint said "Arrow keys step" unconditionally — while the walk watched
  "NEXT ›" go disabled at wall page 2 of 2 with 45 cards in the set
  still unstepped and read it as a dead end. The buttons do different
  things by state (round-17 design) and nothing on them said so;
  round 22 deferred relabelling them as a design decision, and this
  is now the oldest open deferred item, with fresh live evidence that
  the confusion is real.
- The set dropdown ran all ~19 sets together in one flat list, while
  the in-room cabinet groups the identical sets under Start /
  Collections / Series headings. The dropdown was the only place the
  sets ran together ungrouped (new finding, source audit).

## Walk observations that are not defects

- The gallery search DOES scroll to the results. The first walk
  reported "searching does not scroll to the results — the page
  stayed at the top", but the code sets revealNext on the debounced
  search input and the grid branch calls maybeReveal, and the
  re-check from a fresh load saw the page move: hero out of view,
  toolbar at the top, count line "SHOWING 46 OF 4771 ITEMS · SEARCH:
  "NIAGARA"" with the first row of result cards visible. The first
  walk most likely read the page before the smooth scroll finished.
  Not a defect; nothing to change.
- The Parlor search-set wall tiles DO all load. The first walk saw
  only about 6–7 thumbnails on a search-set wall page after about a
  minute, against all 24 on the All-cards wall. The re-check waited
  60 seconds and counted 24 of 24 pictures in the search set and
  24 of 24 in All cards, no difference — the first read was loading
  timing, and several of the pictures are dark photographs that read
  as empty rectangles at a glance. Not a defect; nothing to change.
- Right arrow after a Find pages the wall instead of stepping the
  card — because a Find leaves the Parlor in browse state.
  runParlorSearch never calls setState: a Find from the shelves
  stays on the shelves, a Find while reading stays reading. Round
  22's arrow fix was verified in reading view, where arrows step;
  on the shelves arrows page the wall, by the round-17 design. The
  walk's "dead end" reading is the same confusion change 1 cures:
  with the buttons and the hint naming the page action, the spent
  direction reads as the last wall page, not a dead end. No state
  change was made to Find.
- The era filter is leaky, and that is catalog data. Selecting
  "1900s–1920s · 142" shows four pre-1900 cards first (STA-4699,
  1882; STA-4670 and STA-4680, c. 1890; STA-3376, 1893) because
  their stored era field says "late" while their sort years are
  1882/1890/1893 — the same birth-year-derived sort-year family as
  the STA-2489 note in rounds 20/21. filtered() reads the stored
  era field, so no UI code can fix it without touching catalog
  data, which bigger changes never do. Noted here for the
  growth/tagging pipeline; the import's own commit this round
  (162897af) fixed one such record (STA-4835 sy/era to 1904/late).
- The viewer image area is black with "Loading the full record…"
  on first opening: network loading (rounds 11/15 holds).
- The chips DO toggle off (round 22, re-confirmed live), the How
  to view button DOES name its open state (round 22, re-confirmed
  live), the Find box DOES follow the active set (round 22,
  re-confirmed live: empty on switching to All cards, "niagara"
  back on switching to the search set), and search state DOES
  survive a viewer round trip (box still "niagara", count still
  "SHOWING 46 OF 4771 ITEMS · SEARCH: "NIAGARA"").

## Parlor changes shipped

1. The flat controls name what they do in the current state. While
   browsing, Prev/Next read "‹ Prev page" / "Next page ›", «/»
   carry "First wall page" / "Last wall page", and the hint reads
   "Arrow keys turn pages · Shift + Arrow jumps · Home / End first
   / last · / focuses Find"; while reading they read "‹ Prev card"
   / "Next card ›", "Jump back 10 cards" / "Jump forward 10 cards",
   and "Arrow keys step · …". The labels are set by
   syncFlatWallButtons, the same sync that sets the disabled states
   and that already runs on every state change and wall page
   (setState, renderWall), so they can never disagree with the
   state. The in-room 3D buttons stay glyph-only; the intro panel
   already explains them. This supersedes the round-22 deferral
   ("relabelling them per state is a design decision, not a small
   win").
2. The set dropdown groups the sets like the cabinet. Its options
   now sit under Start / Collections / Series headings, in the
   cabinet's own order (All cards, Reading List, Recent Accessions,
   the search set, then Collections, then Series); empty groups are
   omitted. sel.options still counts every option across the groups,
   so syncSetSwitcher's length check is unchanged.

## Deliberately not changed

- The round-15/17/18/19/20/21/22 deliberately-not-changed lists
  still stand in full, except where this round supersedes one line:
  the flat Parlor controls now name their per-state meaning (change
  1 amends the round-22 deferral).
- No bigger change was needed: the audit found small clear wins, so
  the Nov 1 bigger-change latitude was not invoked. Two bigger
  changes stay queued. The Timeline decade jump: reaching the 1900s
  band still takes 85 Show-more clicks at 4,807 items (first 1900s
  card at index 4,098 in Timeline order; 84 at the live 4,771),
  and the design is feasible (set `shown` far enough, then scroll
  to the band heading) but needs its own round. The viewer "VR
  Parlor" link still drops a search: from a "niagara" result it
  opens vr.html?set=series%3ACities#STA-3763, stepping the Cities
  series instead of the 46 matches — carrying the search needs a
  `?search=` parameter and boot support, a bigger change (round 21
  left the search fallback in place explicitly).
- The era filter's four pre-1900 cards stay as stored (see above):
  catalog data, not a label.
- The viewer still has no copy-link button (round 15 holds): the
  address bar carries the #STA-#### link.
- No "show all" control was added (round 21 holds): rendering the
  whole catalog at once would put 4,834 cards in the DOM.
- Clearing a Parlor search still returns to All cards on the same
  card, not the pre-search set (round 11 design).
- A Find still leaves the Parlor in its current state (see above):
  browse stays browse, reading stays reading.

## Verification

Headless harness, gallery: the managed Chromium in this VM refuses
direct startup (as in rounds 7–22), so the round-23 harness runs the
real index.html in jsdom with a fetch stub serving the repo's
browse.json, data.json, search chunks, and per-item records from
disk, and an Image stub that fires onload (harness at
~/workspace/goals/stereograph-archive/hidden_files/ui-round23-jsdom.cjs).
Expectations are computed from the repo's own browse.json, so a
catalog import between rounds does not stale them.

- 128 checks, 0 failures: the round-17/18/19/20/21/22 suite still
  holds in full (full catalog renders, newest-first default,
  full-screen focus mode, viewer keyboard paths, Featured shelf,
  search narrowing, reveal on the toolbar, back-to-top, view
  switches keeping the Show-more expansion, How to view under the
  toolbar, "/" focusing the search box, Timeline "In date order",
  viewer VR Parlor link keeping the browsing context, chips
  toggling off, How to view naming its open state). index.html was
  not edited this round, so no new gallery checks were added. (The
  jsdom scrollIntoView TypeError in the harness output is the known
  jsdom limitation, as in rounds 20–22.)

Headless harness, Parlor: the full vr.html needs CDN three.js, so
the shipped functions are extracted from vr.html (not copied) and
executed against stubbed state (harness at
~/workspace/goals/stereograph-archive/hidden_files/ui-round23-parlor-check.mjs,
which supersedes the round-22 Parlor harness).

- 190 checks, 0 failures: the round-17/18/19/20/21/22 suite still
  holds in full (search, save, keyboard, wall jump, cabinet labels,
  Random opening the random card, flat wall buttons, selector
  agreeing at once, "/" focusing Find, caption naming the incoming
  card at once, Find always clearable, intro naming the shelf
  behaviour, arrows stepping after Find/set change, Find box
  following the active set); the round-23 checks hold: browsing
  reads "‹ Prev page" / "Next page ›" with «/» naming first/last
  wall page and the hint saying the arrows turn pages, reading
  reads "‹ Prev card" / "Next card ›" with «/» naming ten-card
  jumps and the hint saying the arrows step, paging to wall page 2
  keeps the page labels with both buttons live, the dropdown groups
  Start / Collections / Series in order with the cabinet's Start
  order (All, Reading List, Recent Accessions, search set last),
  the flat option list still counts every option, and the selector
  still names the search set after grouping. The vr.html module
  script passes node --check.

Live verification: after push, curl confirmed the new code served
(both pages 200; vr.html carries the per-state labels and the
optgroup; browse.json serves 4,834 items — the first curl right
after the push still showed the old deploy, as in rounds 19/21;
the new deploy landed about two minutes later).

Live verification walk (desktop, 1680px, 02:57–02:59 CST, after a
hard refresh): both changes confirmed as seen live. (1) On the
shelves the buttons read "‹ PREV PAGE" / "NEXT PAGE ›" (the page's
own all-caps button styling; the underlying wording is "Prev
page" / "Next page"), «/» carry "First wall page" / "Last wall
page" as accessible names, and the hint reads "Arrow keys turn
pages · …"; after opening a wall tile the same controls read "‹
PREV CARD" / "NEXT CARD ›", «/» carry "Jump back 10 cards" /
"Jump forward 10 cards", and the hint reads "Arrow keys step ·
…". (2) The Set dropdown showed exactly three group headings in
order — Start (All cards · 4834, Reading List · 2, Recent
Accessions · 10), Collections (9, Robert N. Dennis Collection ·
2650 first), Series (7, Falls & Rivers · 1159 first). No console
errors were checked (DevTools not opened).

What only a headset can judge: whether the in-room control row still
reads clearly in VR now that it shows only inside a session, and
whether the eight-pill reading row still feels uncrowded at arm's
length (held from round 10). Those are Clay's call in the headset.

## Commits (one per change, each revertible on its own)

1. `e843b375` — Parlor: flat Prev/Next and keyboard hint name what they do in the current state
2. `d76c518f` — Parlor: group the set dropdown under Start / Collections / Series like the cabinet

## Veto list

1. Parlor flat controls: Prev/Next now read "Prev page" / "Next
   page" on the shelves and "Prev card" / "Next card" while
   reading, the «/» buttons now name first/last wall page or a
   ten-card jump by state, and the keyboard hint now says the
   arrows turn pages on the shelves and step while reading —
   instead of reading only "‹ Prev" / "Next ›" and "Arrow keys
   step" in both states, which read as a dead end at the last wall
   page.
2. Parlor set dropdown: the sets are now grouped under Start /
   Collections / Series headings, in the same order as the in-room
   cabinet — instead of running all ~19 sets together in one flat
   list.
