# UI round 24 — the loading line, the focus that comes back, the flat sound switch, and arrows that dim

Date: 2026-12-09

Scope: navigation and structure only. The round-23 paper catalogue-card
language, squared chrome, gold primary action, tabular numerals, and
two-column phone grid stay as they are. Catalog: 5,172 items (repo
browse.json at verification; 5,161 at the audit walk — the
wave35-glenellis import committed mid-round, STA-5172–STA-5182 — and
the live site showed 5,161 at the audit walk, 5,141 in one stale tab;
see below).

Tree check first: at the round's start the tree was clean (HEAD
58d14017, wave35 phase 3) and the nightly growth import was running
(wave35-glenellis batch engine), but the batch engine never writes
index.html or vr.html (its own header says so) and it works in
staging/ and records/, so the round proceeded: no other job touched
the round's files. The import committed twice mid-round
(STA-5172–STA-5182); nothing staged but my own files; the four UI
commits went up with a pull --rebase reporting nothing incoming, and
the push carried the wave35-glenellis commits with them, as in round
23.

## Paths walked

Live browser walk of vrparlor.com (02:41–02:51 CST, ~1680px viewport)
plus source audit: gallery landing → Timeline bands and the era
filter; search → result → card → step → back; the viewer "VR Parlor"
link; Parlor flat page load, Find search, set switching, wall paging,
tile opening, card stepping, catalogue card, exit to the gallery. A
source-level audit subagent ranked candidates against the
round-15/17/18/19/20/21/22/23 holds before the ship list was settled.
The phone steps were not executed live — the walk browser provides no
way to resize to ~390px — so the phone CSS rules stay covered by the
harness regression checks, as in earlier rounds.

## Gallery friction found

- A fresh load shows the header, empty Featured/Finding Aid panels, no
  counts and a truncated hero line for a few seconds while the catalog
  loads, with nothing saying it is loading. The count line is empty in
  the static HTML until the first render fills it.
- Closing the viewer can lose keyboard focus when the grid rebuilt
  underneath. Saving from the viewer calls toggleFav, which renders
  the grid wholesale; closeViewer then focused lastFocus, which may
  now be a detached node — a silent no-op, so focus fell to the body
  and Tab restarted at the top. It only bites keyboard visitors who
  save or unsave from the viewer before closing. The grid's own save
  toggle already re-focuses this way (round 14); the viewer close did
  not.

## Parlor friction found

- The flat page has no sound toggle. The projector slide-change sound
  fires on the flat page too — startProjChange calls ensureProjAudio
  and playProjSound on every card step — but its only mute control
  lives inside the VR landing, which startFlat hides. A flat visitor
  hears the clunk from the second step onward with no way to silence
  it short of muting the browser tab.
- The cabinet page arrows show no spent state. setPanelGo clamps at
  the first/last cabinet page but the arrows never dim or disable, so
  a tap at either end silently does nothing. The flat wall buttons
  disable at the ends (round 7) and got per-state labels (round 23);
  the in-room cabinet arrows had no equivalent.

## Walk observations that are not defects

- The gallery search DOES scroll to the results. The walk reported
  "searching does not scroll to the results — the page stayed at the
  top", but the code sets revealNext on the debounced search input and
  the grid branch calls maybeReveal, and the harness asserts exactly
  one reveal landing on the toolbar after a typed search (round 18
  checks, re-run this round). The walk read the page before the smooth
  scroll finished — the same timing read as round 23's first walk.
  Not a defect; nothing to change.
- The last All-cards wall page label is not wrong. The walk read page
  216 as "Cards 5001–5161 of 5161", but the shipped range comes from
  the wall page itself (a = wallPage*24+1, b = min(wallPage*24+24,
  total)), and at 24 cards a page the last page of 5,161 holds exactly
  one card: 5161–5161. The walk's range matches no wall page the code
  can draw; the single tile it saw as a dark rectangle is the one card
  still loading. Not a defect; the harness now asserts the arithmetic.
- "VR NOT SUPPORTED" is the standard WebXR entry button, not a dead
  control. On a browser that supports immersive VR it reads ENTER VR;
  on desktop it correctly reports the state, and its click primes the
  projector audio (ensureProjAudio). Nothing to change.
- One gallery tab kept the stale 5,141-item catalog through repeated
  hard refreshes while new tabs and vr.html served 5,161. Both pages
  already fetch their catalog with cache:'no-cache', so there is no
  code change in the round's files that would make the gallery
  fresher — this is deploy/edge propagation in that tab, not UI.
  Noted here; nothing to change.
- The viewer image area is black with "Loading the full record…" on
  first opening, and wall tiles fill in as dark rectangles over
  ~30 seconds: network loading (rounds 11/15 holds).
- The era filter is leaky, and that is catalog data. The
  "1900s–1920s · 161" filter includes 1880s and 1890s bands (STA-4699,
  1882; STA-4698, 1887) because their stored era field disagrees with
  their sort years — the same birth-year-derived sort-year family as
  the STA-2489 note in rounds 20/21. No UI code can fix it without
  touching catalog data, which bigger changes never do. Noted here
  for the growth/tagging pipeline.
- The viewer "RESEARCH NOTES" link goes to the generic blog home:
  there are no per-item research notes to link to, so an item-specific
  link does not exist to carry. Out of scope.
- No missing-glyph rendering was observed anywhere: the ♥ ♡ « » ‹ ›
  ⛶ ↑ ✕ marks all rendered normally at 1680px.
- The walk confirmed the round-23 changes live: the flat buttons read
  "‹ PREV PAGE" / "NEXT PAGE ›" on the shelves and "‹ PREV CARD" /
  "NEXT CARD ›" while reading, with the hint naming the arrows' action
  per state; the set dropdown groups Start / Collections / Series;
  search state survives a viewer round trip; the Find box follows the
  active set.

## Gallery changes shipped

1. The count line names the loading state. It reads "Loading the
   archive…" in the static HTML until the first render overwrites it
   with the count, so a fresh load says it is loading instead of
   showing empty panels. The load-failure path already overwrites the
   line with its own message, so the loading text can never stick
   around.
2. Closing the viewer returns keyboard focus to the current card when
   the opener was detached. If lastFocus is no longer connected,
   closeViewer focuses the current card in the current view's own
   container (Timeline bands keep their cards in the DOM while hidden,
   so the lookup stays scoped, as in round 14), or the card that slid
   into its place when the card left the list. A connected opener is
   focused exactly as before.

## Parlor changes shipped

3. The flat control bar gets the sound toggle. A "Sound: On/Off"
   button sits after Save, wired to the same toggle as the landing
   button, on the same localStorage key (stereoSound), so the two
   buttons can never disagree. The landing button is unchanged, and
   the default stays On.
4. The cabinet page arrows dim at the spent end. drawSetPanel sets the
   arrow at a spent end to a third of its brightness (vis material
   opacity 0.35), and drawSetPanel already runs on every page change,
   so the dimming can never disagree with the page. The disc style is
   untouched, and hovering still scales the arrow as before (setHover
   touches scale only, never opacity).

## Deliberately not changed

- The round-15/17/18/19/20/21/22/23 deliberately-not-changed lists
  still stand in full.
- No bigger change was needed: the audit found small clear wins, so
  the Nov 1 bigger-change latitude was not invoked. Two bigger
  changes stay queued. The Timeline decade jump: reaching the 1900s
  band still takes 92 Show-more clicks at 5,161 items (first 1900s
  card at Timeline index 4,422; bands 1850s 497, 1860s 2,405, 1870s
  1,123, 1880s 233, 1890s 158, 1900s 118, 1910s 18, 1920s 20, 1930s 1,
  Undated 582), and the design is feasible (a jump strip over the
  existing fullCounts map, set `shown` far enough, scroll to the band
  heading) but needs its own round — and a jump to the 1900s renders
  ~4,470 cards into the DOM at once, nearly the whole-catalog weight
  the round-21 no-show-all hold rejects. The viewer "VR Parlor" link
  still drops a search: from a "niagara" result it opens
  vr.html?set=series%3Awater#STA-3764, stepping the Falls & Rivers
  series instead of the 46 matches — carrying the search needs a
  `?search=` parameter and boot support, a bigger change (round 21
  left the search fallback in place explicitly).
- The viewer still has no copy-link button (round 15 holds): the
  address bar carries the #STA-#### link.
- No "show all" control was added (round 21 holds): rendering the
  whole catalog at once would put 5,172 cards in the DOM.
- Clearing a Parlor search still returns to All cards on the same
  card, not the pre-search set (round 11 design).
- A Find still leaves the Parlor in its current state (round 23
  design): browse stays browse, reading stays reading.

## Verification

Headless harness, gallery: the managed Chromium in this VM refuses
direct startup (as in rounds 7–23), so the round-24 harness runs the
real index.html in jsdom with a fetch stub serving the repo's
browse.json, data.json, search chunks, and per-item records from
disk, and an Image stub that fires onload (harness at
~/workspace/goals/stereograph-archive/hidden_files/ui-round24-jsdom.cjs).
Expectations are computed from the repo's own browse.json, so a
catalog import between rounds does not stale them.

- 133 checks, 0 failures: the round-17/18/19/20/21/22/23 suite still
  holds in full (full catalog renders, newest-first default,
  full-screen focus mode, viewer keyboard paths, Featured shelf,
  search narrowing, reveal on the toolbar, back-to-top, view
  switches keeping the Show-more expansion, How to view under the
  toolbar, "/" focusing the search box, Timeline "In date order",
  viewer VR Parlor link keeping the browsing context, chips
  toggling off, How to view naming its open state); the round-24
  checks hold: the count line reads "Loading the archive…" before
  the catalog lands and "Showing 5172 of 5172 items" after it, the
  viewer opens from a focused grid card, saving from the viewer
  detaches the opener and grows the Reading List to 2, and closing
  the viewer returns focus to the rebuilt card with the same id.
  (The jsdom scrollIntoView TypeError in the harness output is the
  known jsdom limitation, as in rounds 20–23.)

Headless harness, Parlor: the full vr.html needs CDN three.js, so
the shipped functions are extracted from vr.html (not copied) and
executed against stubbed state (harness at
~/workspace/goals/stereograph-archive/hidden_files/ui-round24-parlor-check.mjs,
which supersedes the round-23 Parlor harness).

- 207 checks, 0 failures: the round-17/18/19/20/21/22/23 suite still
  holds in full (search, save, keyboard, wall jump, cabinet labels,
  Random opening the random card, flat wall buttons, selector
  agreeing at once, "/" focusing Find, caption naming the incoming
  card at once, Find always clearable, intro naming the shelf
  behaviour, arrows stepping after Find/set change, Find box
  following the active set, flat controls naming their per-state
  meaning, grouped set dropdown); the round-24 checks hold: the
  flat sound button exists after Save, both buttons wire the same
  toggle on the same key, one toggle stores off and both read
  "Sound: Off", a second toggle stores on and both read "Sound:
  On", a stored off survives a fresh sync on both, the slide change
  still sounds through the shared toggle, the cabinet arrows dim to
  0.35 at the spent end (both on a single-page cabinet, only the
  spent one on the first/last page of a two-page cabinet), and the
  last wall page of 5,161 labels its one card 5161–5161. The vr.html
  module script passes node --check, as does the edited index.html
  inline script. (One round-19 regression check was updated in the
  harness to name the flat sound button as the last control before
  the keyboard hint; its intent — the hint sits after the controls —
  is unchanged.)

Live verification: after push, curl confirmed the new code served
(both pages 200; index.html carries "Loading the archive…" and the
isConnected focus fallback; vr.html carries the flat sound button
and the 0.35 arrow dimming; browse.json serves 5,172 items).

Live verification walk (desktop, 1680px, 03:03–03:07 CST, after a
hard refresh): changes 1–3 confirmed as seen live. (1) On a fresh
load the count line read "LOADING THE ARCHIVE…" with no grid yet,
then "SHOWING 5172 OF 5172 ITEMS" once the catalog landed. (2) After
opening STA-5182, saving it from the viewer ("♥ SAVED", Reading
List 2 → 3), and closing with "✕ BACK TO RESULTS", the page returned
scrolled to the grid with a visible focus outline on the STA-5182
card, and one Tab press kept focus on that same card instead of the
top of the page. (3) The flat control bar showed "SOUND: ON" after
Save; clicking it read "SOUND: OFF", clicking again "SOUND: ON", and
stepping to the next card while Off advanced cleanly with no error
and the button still reading Off. (The walk browser cannot hear
audio, so the silence itself is unconfirmed by ear; the button state
and the shared toggle are what was seen.) (4) The cabinet dimming
could not be judged from the flat view: the cabinet reads "PAGE 1 OF
2", but its left page arrow is largely obscured by the "CURRENT SET"
info panel overlay in the flat view and both visible arrows read
faint, so no reliable dimming comparison could be made — the
dimming stands on the headless harness, which asserts the 0.35
opacity at the spent end on one-page, first-page, middle-page, and
last-page cabinets. No console errors were checked (DevTools not
opened).

What only a headset can judge: whether the in-room control row still
reads clearly in VR now that it shows only inside a session, and
whether the eight-pill reading row still feels uncrowded at arm's
length (held from round 10). Those are Clay's call in the headset.

## Commits (one per change, each revertible on its own)

1. `ddae09f7` — Gallery: count line names the loading state before the catalog lands
2. `95393f59` — Gallery: closing the viewer returns keyboard focus to the current card
3. `435d251e` — Parlor: flat control bar gets the sound toggle
4. `de7188fc` — Parlor: cabinet page arrows dim at the spent end

## Veto list

1. Gallery count line: it now reads "Loading the archive…" until the
   catalog lands, instead of showing empty panels with no counts and
   nothing saying it is loading; the first render replaces it with
   the count as before.
2. Gallery viewer close: when the card the viewer opened from was
   detached by a grid rebuild (for example after saving from the
   viewer), closing the viewer now returns keyboard focus to the
   current card, instead of silently dropping focus to the top of the
   page so the next Tab restarts there.
3. Parlor flat sound toggle: the flat control bar now has a "Sound:
   On/Off" button after Save, on the same switch as the VR landing
   button, instead of the projector slide-change sound playing on
   every flat card step with its only mute control hidden inside the
   landing; the default is still On.
4. Parlor cabinet page arrows: the arrow at a spent end now dims to a
   third of its brightness, instead of both arrows looking live at
   both ends while a tap at either end silently did nothing; the disc
   style is unchanged.
