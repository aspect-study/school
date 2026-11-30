# Handoff

Where the project stands. Updated 2026-11-07. Working rules are in `CLAUDE.md`; what the app does is in `README.md`.
Keep this page current: when a feature lands, move it to "Built", and add new ideas under "Parked" or "Next".

## Project

`C:\Users\ADMIN\IdeaProjects\school` holds study games for two sisters (Grade 2 and Grade 5): 17 subject games, two
lobbies with a campus map, a parent phone page, points, coins and a reward shop, cloud sync, and a walkable Three.js 3D
world (`web/world`). The repo is private; pushing to `main` deploys `web/` on Vercel (GitHub Pages is no longer used).

## Built (all on `main`)

Do not redo, re-plan or overwrite these. Each one has a spec and a plan in `docs/superpowers/` with the same date.

**Study games and lobby**
- 17 games (10 Grade 5, 7 Grade 2); lesson counts are in `README.md`.
- Fair points (3-day question rest, type-it-first), power-ups, coin shop with parent PIN, coin milestones, date guard.
- Spaced review (Leitner boxes), lesson medals, celebrations, daily quests + gentle streak, weekly boss + boss army.
- Nav bar, lesson search, reviewer lock (no timer), map guide + lesson path, campus map lobby, family presence
  (sister cheers).
- Parent panel tabs: Focus (Fixed / Still missing, Practice these, This week), phone parent page with recent history.
- Learner profiles, cloud sync (Firebase), PWA offline cache.
- Family account (2026-10-09): the start page has Sign in, Create family account (then add each child with the grade,
  then "Who uses this tablet?") and Play without an account; Forgot password. `index.html?account=1` (👤 Account in
  the lobby Settings tab and on the phone page) changes the family password and the parent PIN (no longer fixed at
  0108; synced newest-wins through `families/{uid}/settings/pin`) and adds a child. Spec and plan:
  `docs/superpowers/specs/2026-10-09-family-account-design.md`, `docs/superpowers/plans/2026-10-09-family-account.md`.
  - The phone parent page keeps its PIN pad disabled ("Checking the PIN…") until the family PIN has synced, for at
    most 5 s. The lobby syncs the PIN after each good cloud round without waiting on it. Add children and Who uses
    this tablet? have a Back button; Sign out works offline.
  - Play without an account opens the 3D world for the picked grade (a returning device still goes to its lobby).
- Start page backdrop (2026-10-09): animated 3D Play World (random town, kids and pets walking, camera circling one
  kid at a time) in a click-through iframe, `web/world/backdrop*.js`; falls back to the plain page without WebGL;
  owner tablet and phone check pending. Spec and plan: `docs/superpowers/specs/2026-10-09-start-page-backdrop-design.md`,
  `docs/superpowers/plans/2026-10-09-start-page-backdrop.md`.
- Boy players (2026-10-09): `profile_v1` may carry `boy: true` (absent = girl, so existing children are unchanged;
  the sync merge keeps it). Girl/Boy is asked on Add child and set in the lobby's Learner settings. Family wording
  follows it: Ate/Kuya, sister/brother, his/him in the buddy, cheers and the 3D world (visit button by relation); the
  Ask Family helper shows Kuya when every older sibling is a boy (id stays `ate`); a boy's unmade character starts as a
  boy with short hair and his first room has the free blue walls. Play World button and world badge are sky blue / 🌍.
  Accepted gaps: anyone can still pick any body in the character maker; the coin guide and parent history say "Ate or
  Kuya". Spec and plan: `docs/superpowers/specs/2026-10-09-boy-players-design.md`,
  `docs/superpowers/plans/2026-10-09-boy-players.md`.
  - Known gaps: newest-wins compares each device's own clock, so a tablet whose clock runs ahead wins over later real
    changes; a phone parent page left open picks up a PIN changed elsewhere only after it signs in again or is reopened. `index.html?account=1` now asks for the parent PIN first (`lock-view`, 2026-10-09).
- Light theme everywhere (2026-10-11): the 17 games and both lobbies are always light (no dark-mode CSS;
  `color-scheme: light`), so a dark-mode tablet no longer turns them into dark dashboards; the phone parent page and
  `/admin/` still follow the phone's dark mode. Grade 5 games share `web/subjects/grade-5/polish.css`: lesson rows and
  answers have a thick border tinted with the game's colour and a press-down edge. `tests/light-theme.test.js` guards
  both. Spec and plan: `docs/superpowers/specs/2026-10-11-light-theme-design.md`,
  `docs/superpowers/plans/2026-10-11-light-theme.md`.

**3D world** (`web/world`, opened from 🌸 Play World in each lobby)
- Phases 1-4: character maker, a building per game with medal decorations, Mayor Mimi + sparkle trail, subject buddies
  with Ask me!, Professor Hoot, Bunny's shop, talking trees, Jesus's garden (daily greeting, comfort on hard days),
  sister at the gate, playground rides, 10-minute nudge.
- Boss + army at the Boss Fort, with the once-a-week finale and chest.
- Wardrobe (Shop Plaza stalls, same coin wallet as real rewards):
  - 1: Lola Lana's boutique (clothes, hats, accessories, face extras, special hair, shimmer).
  - 2a/2b: Mang Kiko's pet stall (13 pets, pet gear, tricks, toys, fetch, Play button).
  - 3a: Kuya Pilo's toy stall (12 props, 8 emotes). 3b: world sounds (footsteps, pet voices). 3c: ride sounds.
- Sound packs (2026-10-09): Happy Chimes (original clips from `tools/kid-sounds.js`, the default) and Battle announcer
  (the MOBA/Valorant/LoL clips, kept). Chosen in the ☰ menu of every game and in the world's ⚙️ Settings; one
  device-level key `study_fx_pack_v1`, `Fx.pack/setPack`. The world's own sounds are unchanged. Spec and plan:
  `docs/superpowers/specs/2026-10-09-sound-packs-design.md`, `docs/superpowers/plans/2026-10-09-sound-packs.md`.
- English first (2026-10-09): outside the Filipino, Makabansa and Araling Panlipunan games, Grade 2 text (messages, talks, labels, shop) shows English only. The 🇵🇭 Filipino switch (lobby, ☰ menu, world Settings; `study_fil_helper_v1`, `web/engine/lang.js`) brings the Filipino pairs back. Modules get their words through `Lang.localize` / `Lang.both()`; `tests/e2e/english-first-e2e.js` scans for leftover Filipino.
- Play World is the lobby hero button (2026-10-09); on a phone the world's action buttons sit in one right-hand column (`.w-rail`).
- World controls: 🏃 run button (a tap makes her 40% faster: while she stands it arms the run, which starts when she moves; acts on pointer-down so a tap beside a held joystick works on iOS; running too long fills a heart; see the next bullet), looping rides with a Stop pill (the slide stays one run), pinch / wheel zoom.
- HUD tidy-up and stamina (2026-10-11, sub-project D part 1): on a touch device the zoom slider is gone (she pinches);
  ⚙️ has a Zoom row with − and +. 🏃 can be armed while she stands (changed 2026-10-11) and still stops
  with her. Running fills a heart (`web/world/stamina.js`): about 8 s of running fills it, walking calms it in about
  6 s, standing in about 3 s. A ❤️ pill by 🏃 shows while the heart is above 0 and pulses faster as it fills, the
  existing heartbeat sound plays quietly in the last third, and at full she walks ("Catching breath", 🏃 greyed) until
  it is at or below 0.3. It also runs in the playground games (tag, hide-and-seek, Patintero) since 2026-10-12. Spec and plan:
  `docs/superpowers/specs/2026-10-11-hud-tidy-design.md`, `docs/superpowers/plans/2026-10-11-hud-tidy.md`. Tablet
  check pending (no slider on the real tablet, how the heart timing feels).
- Playground playmates: 6 named friends + 3 new kids each visit; they ride, join her rides, follow when invited, roam
  the whole map, and ask one study or fun question per talk (study answers saved with 0 points).
- Character chatter A1 (2026-10-13): pets and playmates say short pre-written lines in word bubbles near her, and a
  playmate's 💬 Chat button opens a tap chat with reply buttons. Pure `web/world/speech.js` (line picking), `chatter.js`
  (scheduler), `speechctx.js` (facts), `speechchat.js` (tap chat), view `bubbles.js`; lines in `web/world/speech/pets.js`
  and `kids.js`. A Chatter setting in the world's ⚙️ (Quiet, Calm default, Chatty; device only). Review sheets are
  generated into `docs/lines/` by `node tools/line-sheet.js`; run it after editing lines. Cosmetic only. Spec and plan:
  `docs/superpowers/specs/2026-10-13-character-chatter-design.md`, `docs/superpowers/plans/2026-10-13-character-chatter-a1.md`.
  Owner checked on the tablets and read the lines (2026-10-13): no changes asked.
- Character chatter A2 (2026-10-13): the town characters (Mimi, Hoot, Bunny, Lana, Kiko, Pilo, Tasyo) and the 17
  subject buddies at their doors now say ambient word bubbles with the A1 engine and rules. Lines in
  `web/world/speech/town.js` (181 lines, 24-30 per character) and `buddies.js` (42 shared + 13 per buddy = 263);
  review sheets `docs/lines/town.md` and `docs/lines/buddies.md`. Ambient only, no tap chat. The owner reviews both
  sheets. Doubts the buddy writer listed: word-train asking voice, history-explorers balangay line, net-navigators
  grown-up line, block-bot seesaw, craft-corner cooking. The e2e chatter case checks a bubble shows at the Plaza in
  Chatty. Spec and plan: `docs/superpowers/specs/2026-10-13-character-chatter-a2-design.md`,
  `docs/superpowers/plans/2026-10-13-character-chatter-a2.md`.
- Focus music (2026-10-13): a cheerful music-box style tune plays while a lesson is open (cards and quiz), different for every lesson.
  `web/engine/focus.js` composes it from the seed `<game id>:<lesson title>` (major or pentatonic, key, 80-100 BPM, one of four
  bright voices, a bouncy arpeggio under a hummable melody that ends on the home note, second pass drops a note) and plays it with Web Audio; no audio files. Each of
  the 17 games calls `Focus.start` for a lesson, the final exam and a review round; `Nav.screen` calls `Focus.screen`,
  which switches to the game's own theme (`Focus.home(SH_APP)`, called once per game) on any screen that is not the cards or the quiz, so no screen is silent. `fx.js` ducks it under voice clips and speech. A
  ☰ menu item (🎶) toggles it, saved per device in `study_focus_v1`; Sound off silences it too. Tests:
  `tests/focus.test.js`, `tests/focus-wiring.test.js`. Tablet listening check pending (volume against the voice clips,
  stutter; the reverb is the first thing to drop). Spec and plan: `docs/superpowers/specs/2026-10-13-focus-music-design.md`,
  `docs/superpowers/plans/2026-10-13-focus-music.md`.
- Living world (2026-10-09): world characters no longer stand still. Buddies, Hoot, Bunny, Mimi and the four shop
  owners each run small routines (sweep, read, water, serve, hammer, hop, short flights, Mimi's stroll) inside a
  leash of 2-3 squares around their spot; they wave when she walks close, stop and face her when she talks to them,
  and carry on 2 s after. 11 unique pets (5 on playmates: Tagpi, Lila, Kidlat, Pandesal, Mingming; Hoot's parrot
  Kwento, Bunny's turtle Tagal, Mimi's unicorn Bituin; three on buddies) follow their owner, do 2 species behaviors
  each (parrot talks, fox pounces, dragon-style breathe, turtle shell...), sit and cheer when their kid rides, nap
  when the owner is still, greet her once every 30 s, play with another pet, and startle (a turtle hides) when
  someone runs or she sprints past. Pure engine `web/world/routines.js` + tables `lifedata.js`, view `life.js`;
  cosmetic only (no coins, points or saved data); far characters (40+) stand still and at most 12 act at once.
  Spec and plan: `docs/superpowers/specs/2026-10-09-living-world-design.md`,
  `docs/superpowers/plans/2026-10-09-living-world.md`. Tablet smoothness check pending.
- Playground games: tag, hide-and-seek and Patintero (Games board by the playground entrance; pure play, no coins).
  - Tuning (2026-10-08): hide-and-seek covers her eyes while she counts, the kids hide all over the map far from her,
    hints name only the place in the last 90 s; tag chasers are faster and lunge, with a red edge and heartbeat when
    close; her sister joins every game.
  - Game groups and Patintero (2026-10-08): the board and a kid's 🎲 Let's play! offer 🏃 Tag & Chase (tag,
    Patintero) and 🙈 Hide & Seek, and a friend may invite her to any of the three; Patintero on a big court (30 by 60)
    on the open lawn west of the school street, 4 against 4, she runs first and guards the middle line when her team
    is tagged, first to 5 points or 4 minutes.
  - Playground games polish (2026-10-12): the stamina heart runs in all three games, and hide-and-seek thumps when the
    seeker is close; a roster row (face chips and names, two rows in Patintero, "it" highlighted) and floating name tags
    show who plays; a tag chaser who cannot catch her gives up after 8 s, tries another kid, and chases her again once
    she is within 10 units (3 s hold); Patintero players wear blue and red bibs, every tag plays a slow-motion replay
    (last 2.5 s at 0.3 speed, about 8 s, 🎬 Replay bar with Skip ⏭; the game clock waits; `web/world/replay.js`), and
    her guard lane is random each round (middle or one of the three cross lines, never the same twice in a row; the
    hint names it). Spec and plan: `docs/superpowers/specs/2026-10-12-playground-games-polish-design.md`,
    `docs/superpowers/plans/2026-10-12-playground-games-polish.md`. Tablet check pending (replay smoothness and kids'
    legs in it, bib and name-tag sizes, roster on a phone, how the tired heart feels in tag).
- Pet teacher: her pet explains every wrong answer in the world step by step.
- Performance (2026-10-08): the HUD only writes values that change, the danger edge pulses by opacity, one failing
  frame cannot freeze the world, and the music skips ahead after a throttled timer.
- My Room, wardrobe 5a (2026-10-08): walk into My Little House; a room that grows with medals (4×4 up to 8×8, 2026-10-08: Grade 5 at 8/20/40/70, Grade 2 at 5/12/25/40); the
  🛠️ Decorate view (squares, move, turn, put away, buy with a see-through preview); Tito Tasyo's workshop (fourth
  Shop Plaza stall); earned-only pieces; the study desk (Ask me!, 3 a visit); the trophy shelf; the mirror moved
  inside; the window seat from 6×6 up; her sister's room, view only, with a cheer. Data in `house_v1` (synced, backed up).
  Done and tested 2026-10-08 with the review fixes: square (5,5) stays clear at 6×6 for 🪑 Sit, the mirror's "More at
  …" takes her out before the Shop Plaza trail, the doorstep (48.3, 54) is past 🚪 Go in's reach, her pet sits on the
  walkway in Decorate (she stays hidden) and at the desk hops onto it at shoulder size if small or sits by the stool,
  and a Grade 2 trophy bubble is one line. Owner decisions: keep `noRoom` "para dito"; keep the inside camera (looks
  down, walls in its way see-through). Merged into `main` 2026-10-08.
- Term 2 (2026-11-07): a lesson file tagged `term: 2` (`exam: true` for summative practice) joins Term 2; untagged =
  Term 1. The engine reads `?term=` (`StudyKit.pick/lessons/all/term/examView`); the final exam best is kept per view;
  review and boss ask the viewed term's due questions. In the world every subject building is one floor taller: the
  ground door opens `&term=1`; spiral stairs at its north front corner (⬆️ Go up to Term 2, the sparkle hop) lead to a
  balcony with the 🌟 Term 2 door (`&term=2`; 🌱 greyed with "coming soon" until the game has Term 2 lessons) and the
  📝 exam board (`&term=2&exam=1`). A guide step to a Term 2 lesson opens upstairs and Mimi's trail ends at the
  stairs; review, boss, the Boss Fort and quests keep both terms; a buddy opens Term 2 once it is ready. The Study
  Loft, its ladder and the Old lessons bookcase were removed the same day (the owner wanted Term 2 in each building).
  `web/world/term-lessons.js` (counts and Term 2 lesson ids) is generated. Pending: tablet check (balcony camera,
  including when she turns to face the street and her own roof may block the view, stairs reach, plaque readability,
  Grade 2 tap-to-walk on the balcony). Specs and plans:
  `docs/superpowers/specs/2026-11-07-term-2-upper-floors-design.md` (engine part:
  `2026-11-07-term-2-study-loft-design.md` section 1) and their plans in `docs/superpowers/plans/`.
- Games inside the world (2026-10-11): a door, a buddy's "Let's go" or the Boss Fort opens the real game page in a
  framed iframe over the paused, blurred town (`web/world/portal.js`); the game runs with `?embed=1` (`Nav.embedded`):
  ←/🏠 on the game home, the menu's 🏠 Back to town and the lesson path's home stop close the frame, ☰ Shop closes it
  and opens the lobby shop, and the game is locked to light inside. Closing replays her pet's welcome without a reload
  and steps back over every history entry the game added. The lobby and the phone page still open games as pages.
  Accepted gap: offline with a game not cached shows the browser's offline page inside the frame (✕ closes it). Spec
  and plan: `docs/superpowers/specs/2026-10-11-games-in-world-design.md`, `docs/superpowers/plans/2026-10-11-games-in-world.md`.
  Tablet check pending (glide smoothness, frame size on phone and tablet, the back gesture after a quiz, the pet's welcome).
- World as home (2026-10-11): a lobby page forwards to the world when 3D can run (`web/engine/home.js`; never inside
  the frame, with `?stay=1`, for a lobby section, or on `file:` pages). The world syncs (`cloud.js`, held while a frame
  is open via `Cloud.hold`) and runs the lobby's daily upkeep (`Quests.pick`, `Boss.ensure`, `Quests.check`). HUD: 🪙
  coins (opens the coin guide) and 🎯 quests with the streak (opens a quests card whose links open the game in the
  frame); the 🏠 Lobby pill is gone. Bunny's counter opens the reward shop and ⚙️ → 🔒 For parents the PIN-gated parent
  area, both as lobby sections in the frame (`?embed=1#shop|#coins|#parent`, `web/engine/lobby-embed.js`); the parent
  area's Account and 🏫 Open the lobby page leave the frame. A different child picked in the parent area reloads the
  world. Embed helpers live in `web/engine/embed.js`. Spec and plan: `docs/superpowers/specs/2026-10-11-world-as-home-design.md`,
  `docs/superpowers/plans/2026-10-11-world-as-home.md`. Tablet check pending (sign-in lands in the world, the home-screen
  icon, the shop's phone request from the world, a sync seen on the phone page while she stays in the world).
- Gifts and monsters at the hangout places: question-gated, 1/2/3 coins, at most 15 world coins a day, found-only
  wardrobe items for Hard questions.
- Customizable reward shop (2026-10-12): per child, a parent hides, renames and reprices the built-in rewards, adds up to
  40 of their own (10 to 10000 coins, optional note and 1 to 3 a day) and resets, in the Parent panel's Rewards tab
  (`web/engine/shop-editor.js`, mounted by `parent-panel.js`; works on the tablet lobbies and the phone page). The
  settings are `shop_items_v1` (`{ v: 1, items: { id: { at, hidden?, coins?, name?, emoji?, note?, perDay?, custom?,
  deleted? } } }`), read by `web/engine/wallet.js` (`effectiveCatalog`, `wallet.catalog` as a getter, `wallet.shop`
  edit API, `wallet.current(id)`) and synced by the `shopItems` merge in `sync-core.js` (later change per reward
  wins; a delete is final and kept as a marker). The coin guide drops the ML sections while those rewards are hidden.
  A request whose reward was hidden, deleted or repriced after the child asked ends as `short` with a neutral message
  (`ShopRequests.isStale`); on the phone it shows "Changed since asked" with Dismiss (a cancel, never a refusal).
  The 3D world's own stalls and the power-up prices are not affected. Accepted gap: a reward name starting with
  `=`, `+`, `-` or `@` is not guarded in the shop-history CSV (only a parent can type names). Spec and plan:
  `docs/superpowers/specs/2026-10-12-custom-shop-design.md`, `docs/superpowers/plans/2026-10-12-custom-shop.md`. Owner
  check pending: the editor on the phone page (no browser test) and on a real tablet.
- Original lesson writing (2026-10-11): lessons keep the deck's facts and terms, every sentence fresh
  (`docs/lesson-writing.md`); `tools/source-overlap.js` checks lesson text against `sources/` (7-word runs, whole
  4-word sentences); a reworded question's `was` field carries its review box over (`Recall.renamesOf`). Spec and
  plan: `docs/superpowers/specs/2026-10-11-original-lesson-writing-design.md`,
  `docs/superpowers/plans/2026-10-11-original-lesson-writing.md`.
- Owner dashboard (sub-project 1 of 3): built, a private page at `/admin/` (`web/admin/`) showing families, children,
  activity, questions per day, subjects and last sync, read from Firebase through the owner clause in the rules and
  `FirebaseRemote.adminRemote()`. Live since 2026-10-09 (owner UID set in `admin-config.js` and the published rules).
  Still unchecked: a wrong password is refused, a family account sees "Not allowed". Still to do: error
  reporting hook, Vercel Web Analytics link, parent progress dashboard, play-world time tracking.
- Longer quiz explanations, Term 2 (2026-11-26, the sisters found them too short): every Term 2 question in all 17
  apps. A wrong pick's `why` says what that option really is, then the right idea in plain words, then a small
  example from the lesson or kid life when it helps; right answers (`explain`/`good`) add an example. Grade 5 keeps
  sentences under 25 words, Grade 2 under 15. Facts stay on the lesson's own cards. Filipino lessons update the
  English helper too (`en` on quiz items, `whyEn`, `badEn`). Math wrong answers name the slip and show the working
  with checked numbers. Math Mastery 18's first-step questions now start with enough money (a ₱1,500 option). New
  Term 2 lessons should be written in this style. Term 1 lessons still have the older short explanations.
- Close confirmation (2026-11-30, the sisters asked after accidental closes): the world frame ✕ (`portal.js` view,
  words from `text.js` closeAsk/closeBody) asks "Close {name}?" with Keep playing / Close; leaving a game from its bar
  (← on the game home, 🏠, Lobby, Shop in `nav.js`) always asks "Leave the game?", and during a quiz still asks
  "Leave the quiz?". The back gesture on the game home, Escape in the world and small message popups do not ask.
- Grade 2 fixes from the sisters' screenshots (2026-11-30): Kuwentista 19's Wasto/Di-Wasto and "Ano ang mali"
  helpers (`qen`) showed the corrected English sentence after "=", giving the answer away; they now read "Is the
  sentence written correctly? (meaning: the children are playing)", lower case, no end mark. Block Bot 18 keeps
  the Practice 9 addition parts (in the book) and gained a card: "fewer" means subtract, "in total" and
  "altogether" mean add, with the syrup problem worked out.

## Parked or excluded (ask the owner before starting)

- **Wardrobe 4, particle trails and auras:** excluded by the owner 2026-10-07. Do not build.
- **On-device AI helper (parked 2026-10-11):** Gemma 4 E2B in the tablet browser (WebGPU), "Explain it another way" after a
  wrong answer, parent switch in the lobby Settings tab, English only. Spec and plan are written, no code yet; resume at
  plan Task 1 (the spike page, run on the girls' tablets). Sub-project 2 (pet teacher chat in the world) comes after.
  `docs/superpowers/specs/2026-10-11-on-device-ai-design.md`, `docs/superpowers/plans/2026-10-11-on-device-ai.md`.

## Next

- **Term 2 lessons, one subject per commit** (sub-project 2 of the Term 2 spec; tag each file `term: 2`, see README "Adding content"). Sources received: Grade 5 Computer, Math, Science, Filipino, English, Araling Panlipunan, GMRC, Music & Arts, P.E. & Health, TLE; Grade 2 GMRC, Math, Makabansa, Filipino. Done: Grade 5 Araling Panlipunan (History Explorers 30-38, 2026-11-07: kolonyalismo through bandala/galyon/tabako; 39-40, 2026-11-21: Pagbabagong Pampolitika and Anyo at Sining; 41-42, 2026-11-24: Papel ng Kababaihan sa Panahon ng Kolonyalismong Espanyol and Gampaning Pangkasarian sa Pilipinas, from the two decks of the 2026-11-24 zip; the Gawain situations 1, 2 and 5 have no key, so only the teleserye (midya) and aplikante (paggawa) items are quizzed; 43-44, 2026-11-28: Pagtugon sa Pueblo at ang mga Taga-labas and Pagtugon ng mga Muslim at mga Taga-Cordillera, from textbook photos pp.167-170 (saved in sources TERM 2/Textbook pp167-170); p.170 stops inside the Sabwatan sa Tondo paragraph, so the Pag-aalsa section waits for the next pages; where deck and textbook disagree the teacher's deck is keyed and the textbook figure is noted on the card; the Kristiyanismo method, textbook pp.140-146, and Real Compania were left out by the owner). Done: Grade 5 English (Page Turners 24-28, 2026-11-07: action verbs, linking and helping verbs, explanation texts, news reports, writing and delivering a news report; the deck says a news report is written in the past tense but a report delivered orally uses the present tense, so each is quizzed only in its own context; 29-32, 2026-11-29: Identifying the Author’s Purpose (persuade, inform, entertain, express, the four practices and five seatwork items keyed by the deck rules), Elements of Narrative Texts (He Rescues the Birds, kinds of characters, setting, theme), Plot, Freytag’s Pyramid and Flashback, Sequencing Events (signal words, The Missing Science Project eight events, A Day at the Beach); from the two 2026-11-29 decks; Term 1 lesson 13 taught inform/entertain/describe and lesson 2 says the conflict is being solved in the falling action, so the new cards note the Term 2 wording and no old key changed; the What Happened First? picture slide has no key and is not quizzed; 33, 2026-11-30: First Summative Test, Second Term (all 20 items verbatim from the graded paper, 20/20, keyed from her answers; Part III sentences quizzed by verb kind; can dance and must finish keyed HELPING as the test does; photos in sources TERM 2/Summative Test 1)). Done: Grade 5 TLE (Craft Corner 10-15, 2026-11-07: wood and bamboo, metals and their properties, common damages, safety rules and measuring tools, cutting/driving/boring/finishing tools, repair materials; the deck lists Apitong, Tanguile and Lauan as softwoods and is keyed that way). Done: Grade 5 Computer (Net Navigators 9-13, 2026-11-07: the MS Word window, managing documents, pictures, shapes, SmartArt; from the Unit 2 Lesson 1-4 deck plus 18 textbook photos; the deck's newer tab names (Picture Format, Shape Format, SmartArt Design) are taught with the book's Word 2013 names on the cards; the book's own Lesson 1 pages were not photographed, only its "Let's Browse Back" summary; 14-20, 2026-11-24: charts (column, line, pie, bar; Insert → Chart, worksheet, Edit Data on Chart Tools Design), tables (Insert → Table, Table Design and Layout groups), flyers and posters (handbill, the four flyer jobs, flyers vs posters), creating and printing them (template and from-scratch steps, the Print pane), the PowerPoint window and saving, slides, text, pictures and cropping, SmartArt in PowerPoint; from the Unit 2 Lesson 5-6 and 7-8 decks and the Unit 3 Lesson 1-3 deck; the Layout tab picture reads "View Onlines" and is taught as View Gridlines; the mock exam drops to 2 questions per lesson (40)). Done: Grade 5 GMRC (Rise & Shine 14-15, 2026-11-07: caring for others and compassion, showing compassion to the sick, the elderly and persons with disabilities; from the one "caring for others" deck, its role-play situations and seatwork prompts quizzed as situations; the deck defines PWDs by "a mental or sensory condition" and is taught that way; 16-18, 2026-11-29: Joy in the Family (what a family is, roles, the five characteristics, respect, the five ways of showing respect to family members) and the Migrant Workers on the Go deck in two lessons (migrant workers, OFWs as modern-day heroes, five ways to support OFW family members; five ways citizens show gratitude, four kinds of government help); the five respect slides give only a title and a picture, so their questions use what each title plainly means, and look-alike pairs are never offered together; the OFW slide heading "One will family celebrations" is taught as Family Celebrations; the mock exam drops to 2 questions per lesson (36)). Done: Grade 5 Science (Life Lab 19-31, 2026-11-07: the circulatory, respiratory, digestive, nervous, urinary and endocrine, skeletal and muscular, and reproductive systems, organ systems of frogs and birds, animal reproduction and the human life cycle, life cycles of dogs, insects and frogs, camouflage and mimicry, plant and bird life cycles; from the Science Term 2 decks; incomplete metamorphosis is not in the deck and is not taught). Done: Grade 5 P.E. & Health (Rally Ready 19-24, 2026-11-07: badminton and its basic skills, medicine uses, types and safe use, gateway drugs and their effects; from the decks only, the owner OK without textbook photos). Done: Grade 5 Filipino (Wikaharian 21-24, 2026-11-07: the children’s poem "Mundo sa Laro" by Boquiren, denotasyon and konotasyon in personipikasyon, the four kinds of audio, almanac and atlas; 25-27, 2026-11-21: panlapi and pang-abay na kondisyunal, pandiwang pokus sa layon, and the play "Reyna Danaya" by Sayuno (Flores de Mayo, Santacruzan, Flores de Maria); 28, 2026-11-28: elemento ng tekstong multimedia (imahen, layon, paksa) from book page 152; 29, 2026-11-29: the story "Manghahabi ng Pangarap" by Christopher S. Rosales (book pp.189-190, read from the Nov. 23-27 deck slides), with the deck lines lesson 28 lacked (magkakaugnay, the three Tandaan questions, the four sample topics) added to lesson 28 as a card and two new questions; the teacher worksheet is not in the deck; from the one Week 2 deck plus a textbook photo of p.137; the p.115 drawing task and the p.120 denotasyon/konotasyon items have no answer key, so p.120 is shown on a card and only its personified subject is quizzed). Done: Grade 5 Music & Arts (Rhythm & Hues 13-17, 2026-11-07: precolonial vocal music, Hudhud and Darangen, precolonial drama forms and elements, recorder technique, playing with expression; from the Term 2 overview, Week 1 and Flute Recorder decks; the deck fingerings match lessons 11-12 and were not repeated; 18-20, 2026-11-21: mediums of precolonial visual arts (rock and wood, metal, mud and clay, plant fibers; kulaman jar, hagabi, pasiking), patterns from nature and okir (representational and abstract, male curvilinear and female geometric designs, the 15 motif names, langkit), techniques (incision, impression, inlay, filigree, ikat, batik, backstrap loom); from the MA5 Lesson 2 Term 2 deck; its typos speciman, sych, cottn and formes intro are taught as specimen, such, cotton and formed into; 21, 2026-11-29: song practice We Wish You a Merry Christmas from the Flute Recorder Song deck (the 7 notes C D E F G A B-flat in the key of F, B-flat fingering 0 1 3 4 drawn in SVG, the four lines with their solfege and the deck practice tips); 22, 2026-11-30: Review for Summative Test 1 from the graded First Summative Test photos (the 15 items verbatim with the teacher keys and A-D order; the dance types life-cycle (marriage) and game (bamboo stilts) are not in any deck, so they are taught on a card as the test keys them)). Done: Grade 5 Math (Math Mastery 15-19, 2026-11-07: multi-step adding and subtracting money problems, estimating products, multiplying decimals (by 10s, by 0.1s, by whole numbers and decimals), multi-step problems with multiplication, estimating quotients with dividend/divisor/quotient; generated like the other math lessons, from the four Term 2 decks; Week 1 Day 1 was already lesson 14; the quotient deck's "8.4 ÷ 6.6 ≈ 4" typo is taught as 28.4; the textbook pages the decks assign (MATH 5B pp. 24, 29, 45) were not received). Math Mastery 20 (2026-11-24): GMDAS rule for fractions and decimals from the Week 6 deck (the rules, both worked examples, the guided practice and the challenge worked out on cards; generated expressions in the deck's eight shapes with the real slips as wrong choices: left to right, skipped parentheses, adding before subtracting, multiplying by 0.5 instead of dividing); the deck says five challenge items but shows three. Done: Grade 2 Computer (Byte Buddies 11-12, 2026-11-08: using the Internet browser (what a browser does, Edge/Chrome/Firefox/Safari, three ways to open Edge, tabs, +, search bar, back/forward/refresh, favorites and close) and surfing the web (the WWW, Tim Berners-Lee, website and web page, safe educational websites); from the one Unit 4 Lesson 4&5 deck; the deck never says in words what + does, only "Try back, forward, refresh & new tab" and "What does + do?", so + is taught as opening a new tab; the unlabelled scroll arrows on the parts slide are not taught. Grade 2 lesson files have no id, so tools/lesson-files.js lists a Term 2 Grade 2 lesson by its plain title, the id its game keys it by). Done: Byte Buddies 13-15 (2026-11-24: using hyperlinks (blue underlined words, pictures, buttons, the pointer turns into a hand, point → hand → click, My Animal Page and Class Pet Page), searching online (search engine, keywords cats/weather/space games, reading the baby penguins results), staying safe online (the four rules and the Do/Don't lists); from the one Unit 4 Lesson 6,7 & 8 deck; the deck lists no examples of private info, so none are taught). Done: Byte Buddies 16-19 (2026-11-29: the Microsoft Office GUI (GUI meaning, the eight labelled parts), the active window (minimize, maximize, close, resize and the Which Button or Action? matching), the Ribbon and Quick Access Toolbar (toolbar, tabs, Clipboard/Font/Paragraph groups, customizing, add and remove), more Word tools (Mini toolbar, shortcut menu, Navigation pane, Backstage view and Save As); from the Unit 2 Lesson 1-2 and Lesson 3-8 decks; the Point and Name slide has no answer key, so the parts are quizzed on drawn Word windows placed like the labelled GUI slide; the Keep it / Hide it tabs are an example, not quizzed). Done: Grade 2 English (Word Train 14-16, 2026-11-08: synonyms and antonyms, telling and asking sentences, commanding and requesting sentences; from the Week 1-2 and Week 3 Term 2 decks; Weeks 1-2 Days 1-2 are spelling tests and recitation with no word list, so nothing was made from them; the "Let's try" antonym items have no answer key and are keyed slow-fast (from the deck's own list), enemy-friend, difficult-easy, awake-asleep, late-early; the photo "Let's try" slides and the book's Task 2 p.234 have no key and are not quizzed; the deck says asking sentences start with a question word, so asking examples in the new lesson all start with one). Done: Grade 2 English Weeks 4-6 (Word Train 17-22, 2026-11-28: exclamatory sentences with the book Task 2 situations as pick-the-sentence items, Sentence Detectives (the ten game sentences with the BLUE/YELLOW/RED/GREEN cards), elements of a story with the deck's Three Little Pigs (a fox, not a wolf), Little Ant's Big Plan by Candice Dingwall with the Seatwork No. 2 questions keyed from the story, character traits, and relating story events with My Father's Tool Box; from the Week 4-5 and Week 6 decks; the Word of the Day slides name no words, the Good-or-Villain slides are cartoon pictures, Activity No. 1, Summative No. 1 and book Task 1 p.245 are not in the decks, and the performance task and rubric are not quizzed). Done: Grade 2 GMRC (Growing Good 9-11, 2026-11-08: We Build Good Relationships (accountability and its seven skills, the two What-would-you-do situations, the 15 word-search traits of p.137), We Care for Public Properties (public properties, self-discipline and compassion, six ways to care, tax, the p.204 Show of Discipline pictures quizzed as situations except the unclear playground picture), I Have Patience (the Manners Song, patience, politeness, the LISTEN steps, peacemaker, the p.85 checklist on a card); from the Term 2 intro, Accountability, Compassion and Patience decks; the Picture-Perfect places are on a card only; the deck slide "what you would to happen" is taught as "would like to happen"; the other six Term 2 lessons in the intro (I Am Honest, I Believe, I Am Clean and Orderly, I Am Friendly, We Are Loving, We Are Grateful) have no deck yet; Growing Good 14-15, 2026-11-27, from the 2026-11-27 zip: I Am Clean and Orderly (the Catching Colds story, cleanliness and its habits, CLAYGO, orderliness and its steps, both Remember slides, the Custodian Checklist, and the Activity 1 house quizzed only on the items with one clear room: toys, television, dining table, frying pan, knives, plant pots, shoes; cups, pail and pillows are left out; 13 cards, 39 questions) and I Believe (faith, religion, Christianity, the three persons in one God, the Ten Commandments picture slide, parables, Holy Bible, Islam, Qur'an, Mecca, mosques, the Remember and Keep in Mind slides, Activity 2 Living the Belief sorted from the deck's own facts with Vatican City, Mohammad and giving alms left out; 15 cards, 36 questions); the FAITH.mp4 narration could not be heard, so its card and two questions describe only what the pictures show (dry cracked ground, the old man praying, seeds, rain, green fields); the deck's "India and Indonesia are the countries with most Muslims" is taught as written; I Am Friendly, We Are Loving and We Are Grateful still have no deck; the exam is now 45 questions). Done: Grade 2 Makabansa (Batang Bayani 15-19, 2026-11-08: ano ang kultura (kaugalian, paniniwala, tradisyon), katangian ng kultura (natututuhan, ibinabahagi, gumagamit ng simbolo, pinagsama-sama, nagbabago, with the picture-only noon/ngayon pairs), kulturang materyal (bahay, kasuotan, palamuti, pagkain, produkto, kagamitan, instrumento), kulturang di-materyal (wika, baybayin, kaugalian, bayanihan, relihiyon, anito, babaylan and katalonan), laro, panitikan, at awit; from the one Week 1-2 Term 2 deck, kultura.pdf being its Day 1; the deck puts the babaylan in Luzon and the katalonan in the Visayas and is keyed that way ("ayon sa aralin"); the Day 5 review slide that calls the "hindi nakikita" definition kulturang materyal is a slip and is not taught; 20-23, 2026-11-27, from the two decks of the 2026-11-27 zip: Mga Pagdiriwang sa Ating Bansa (pagdiriwang, pista, Ati-Atihan, MassKara, Panagbenga, Sinulog, Water Lily Festival) and the 50-slide Katutubong Pamayanan deck split in three (the definition and the two kinds; Luzon: Ivatan, Ifugao, Mangyan; Visayas and Mindanao: Waray, Sulod, T'boli, Badjao, with Tausug and Manobo named from their pictures); Ati-Atihan and Sinulog are both for the Santo Niño, so neither is offered as a wrong choice for the other; bahag (Ifugao) and ba-ag (Mangyan), and ramit and T'nalak (both cloth), are never offered together; the Mangyan clothing names come from the labelled photo, and the capiz shell card describes its picture; the five YouTube slides at the end of the festival deck are not quizzed; 24, 2026-11-30: Balik-Aral: Unang Lagumang Pagsusulit, the 10 multiple-choice items of her graded Term 2 ST1 (2 photographed pages, kultura lessons 15-18) with the test's own four choices and wording, plus items 11-15, the Pag-uuri part (Kanin, Parol, Pagmano, Wika, Pagdarasal sorted as kulturang materyal or di-materyal, each picture described in the stem, two choices); 6 review cards, 15 questions). Done: Grade 2 Math (Block Bot 13-17, 2026-11-08: circles, half circles and quarter circles; composite figures, compose and decompose (flower, rocket, ice cream, house, the two decompose figures, sides and corners); subtract on a number line (2-digit by 1-digit, hop back, subtraction as the opposite of addition); subtraction without regrouping; subtraction with regrouping; from the five Math 2 Week 1-3 Term 2 decks, all pictures drawn in SVG; the deck shows no hop method on its number lines, so hop back is taught from its circled answers; the six number-line practice items and the Math 2A Practice 6 items have no key and are keyed by working them out; the house picture keys "How many rectangles?" as Two (door and body), so no option counts the square windows; 18-20, 2026-11-24: subtraction word problems with UPAC and bar models (the orchid sample, the four practice problems, Math 2A Practice 9 pp.57-59 keyed by working them out, including its addition parts), measuring length in meters (taller than, shorter than, about; Practice 1 a-c and p.65 Nos. 3-4; the Practice 1 deer is left out because the picture sits between about and shorter than), measuring length in centimeters (zero mark, objects not starting at 0, comparing and ordering, choosing centimeters or meters, p.69 No. 3 and p.72 Practice 3 Nos. 1-2, the two Let's Think About It items); from the Week 4, 5 and 5.1 decks; 21, 2026-11-27: identifying patterns from the Week 6 deck (a pattern is a sequence that follows a rule; the four find-the-missing-shape pictures drawn in SVG; letters in alphabet order, Add 1, letter-number patterns split into two rules, letters that skip one, Add 2; the unkeyed practice 10, 20, 30, 40 / A, 5, B, 10 / A1, A2, A3, A4 keyed by working it out; 11 cards, 23 questions)). Done: Grade 2 Science (Science Detectives 7-9, 2026-11-08: plant parts (roots, stem, leaves, flower, fruit) with the vocab reproduce, photosynthesis and pollinator, and why plants and trees are important; everybody needs plants (herbivores, calamities, nutrients, weeds; plants give humans food, medicine, oxygen, wood and protection from floods and landslides, and give animals food, oxygen and shelter); plants need us too (water, sunlight, air, nutrients and space, and the five simple ways to care for a plant, read from picture-only slides: water it, let it get sunlight, pull out weeds, loosen the soil, do not pick the flowers); from the Week 2 deck; the Week 1 deck is only the two performance tasks; the Plant Helpers Mystery Bag sort has no answer key and is not quizzed; the Activity #1 B questions (Sci-Assess p.136-137) were not received, only their answers). Done: Grade 2 Filipino (Kuwentista 16-18, 2026-11-09: reaksiyon sa tagpuan (tagpuan as the place where the story happens, bahay/gubat/paaralan/bundok, Ang Malakas na Ulan, "Saan naganap ang kuwento?", say a reaction with respect), tambalang pangungusap (two payak sentences, paksa and panaguri, the joining words habang/at/o/pero), tekstong impormatibo (true information, its goals, Ang Puno ng Mangga, Oo/Hindi information items); from the T2 Week 1 and Week 2 decks; the deck defines tagpuan as the place only, while lesson 8 teaches where and when, so the new lesson asks only for the place; the p.111-112 completion items have no key, so only their joining words are quizzed; the deck answer slide lists "bunga" among the mango tree parts where its text says "puno", so only "ugat" is quizzed; the Pagsasanay typo "mag mga dahon" is taught as "may mga dahon"; 19-21, 2026-11-28, from the three decks of the 2026-11-28 zip (T2 Week 3-4): wasto at di-wastong pangungusap (malaking titik, buong diwa, bantas; the five keyed Pagsasanay items, the ten Pang-upuang Gawain #4 items keyed from the deck rules, the three halimbawa fixed; 8 cards, 31 questions), angkop na pananalita (po at opo, pakiusap, makikiraan po, salamat, paumanhin, maaari po ba; the three keyed situations, Pang-upuang Gawain #5, the Tandaan lines, the picture slides as text; "Pakiusap" and "Maaari po ba?" are never offered together; 10 cards, 23 questions), pangngalang lansakan (the Lita and Lucio dialogue, the five halimbawa, the five circled Pagsasanay items, book pp.133-134 Nos. 1, 2, 3 and 5; the deck labels the "bunton ng aklat" example "pulutong" and it is taught as bunton; book No. 4 is on the card only because "pamahalaan" and "mag-anak" could both be circled; 7 cards, 23 questions); the mock exam drops to 2 questions per lesson (42); 2026-11-30, the graded Unang Lagumang Pagsusulit sa Filipino 2, Ikalawang Termino (15 items): Nos. 1, 4, 6 added to lesson 17, No. 5 and the Ang Mansanas text with Nos. 7-11 added to lesson 18 (one new card), and Nos. 2, 3, 12-15 became lesson 22 Pautos, Padamdam, at Pakiusap (5 cards, 12 questions; no deck was received for this topic, so the three meanings are plain definitions and every example is a test sentence; the question-form requests "Pwede mo bang..." and "Maaari mo bang..." are choices only, never classified); the text typos "maaring" and "gawaing juice" are taught as maaaring and gawing juice; exam now 44. Grade 2 Science Week 6 (Science Detectives 13, 2026-11-27: Yes, I Can See the Difference! with movement, point of reference, position words, the boy and refrigerator and car and tree pictures as text; lesson 11 gained 6 Activity 3 GREEN or RED items; the deck has no key for the car picture, the tree is keyed; position word meanings are plain definitions, not from the deck).
- **Character chatter, what is left:** A3 is done (2026-10-13): her own pet speaks ambient bubbles while it walks, with the shared pet lines and no `{pet}` lines (`Speech.without`). The owner decided to SKIP Jesus's and her sister's chatter (both are sensitive; do not propose them). Later and optional: pet tap chat, `studied` and `medal` tags, reply chats for town characters, chat memory (remember reply taps; needs one synced key), Part B (characters talking to each other).
- **Lesson audit (SUPERSEDED 2026-10-14: the project is private, new lessons follow the source wording; ignore this item and its `source-overlap.js` rule)** (rewrite text that copies a source; `docs/lesson-writing.md`, "Rewording an existing question"),
  one game per commit, hits at the start in brackets (3356 in all on 2026-10-11).
  **Stopped 2026-10-12** by the owner (token cost). The unticked games stay as they are; don't audit them, not even
  when a new deck arrives. The rule applies to new lessons only: new lesson files must pass
  `node tools/source-overlap.js <new files>`. Open owner questions: Wikaharian dagat vs ilog (Mang Felipe) and "Nagmamahal," lagda vs bating
  pangwakas; Craft Corner half double crochet steps (deck = single crochet) and the "twisted twice" line in double
  treble.
  - [x] Net Navigators (Computer 5) [240]
  - [x] Wikaharian (Filipino 5) [364]
  - [x] Rise & Shine (GMRC 5) [121]
  - [x] Craft Corner (TLE 5) [149]
  - [ ] Life Lab (Science 5) [344]
  - [ ] History Explorers (AP 5) [406]
  - [ ] Page Turners (English 5) [302]
  - [ ] Kuwentista (Filipino 2) [121]
  - [ ] Word Train (English 2) [104]
  - [ ] Growing Good (GMRC 2) [246]
  - [ ] Rhythm & Hues (Music & Arts 5) [275]
  - [ ] Byte Buddies (Computer 2) [208]
  - [ ] Rally Ready (P.E. & Health 5) [168]
  - [ ] Batang Bayani (Makabansa 2) [99]
  - [ ] Science Detectives (Science 2) [81]
  - [ ] Math Mastery (Math 5) [81]
  - [ ] Block Bot (Math 2) [47]
- **Lazy loading, sub-project D part 2 (parked 2026-10-11):** no slowness has been felt on the tablet, so nothing to
  fix yet. The world page loads 97 scripts, about 1.7 MB of JS (three.min.js 608 KB, world-main.js 80 KB) and 2.8 MB of
  sounds; the service worker precaches them, so after the first visit the cost is parse and start-up. Decided in the
  brainstorm: measure before changing anything. Proposed, not yet approved: a `?perf=1` panel on the world page (time
  to first screen and to world-ready, script time, average and worst frame rate over 10 s, slowest scripts, cached or
  not; no storage, no effect without the flag), with the alternatives of saving the numbers in the parent area or
  syncing them to the cloud. Resume at that question if the world ever feels slow.
- **Wardrobe 5b, My Yard:** the same square-and-place system outdoors around My Little House (split from 5 on
  2026-10-08). Brainstorm first.
- Account hardening (2026-10-12): strict Firestore rules with emulator tests, PIN and consent at registration, privacy notice, email verification (advisory), 8-character passwords, delete family account, App Check support (key still to be registered, see README).

New subject lessons arrive as class decks and summative tests.

## Still pending on the owner's side (not code)

- App Check key + Enforce, email enumeration protection, password policy (README, Account hardening): only needed if other families ever sign up on this site; the school app is private and unlisted, and the public project has its own repo and session. The new Firestore rules are deployed (owner, 2026-10-13).
- Set the privacy contact email in `web/privacy.html` (it still contains CONTACT_EMAIL) and remove the skip in `tests/privacy.test.js` before other families use the app.
- Firestore rules republished with the history-entry cap of 100000 (owner, 2026-10-13; a long Mock Exam entry lists every wrong answer). Measured 2026-10-12 on a used tablet: `review_v1` 125659 characters (cap 500000), `mastery_v1` 16667, `history_v1` 268777 in total but synced as one small document per entry. Re-measure (`learner/` keys in localStorage) once a term; if `review_v1` passes 350000, raise the state cap in the rules and in `tests/rules/families.rules.js`.
- Family account live check: done by the owner (2026-10-13). Anyone can still register on `study-game`; turn Email/Password sign-up off in the Firebase console if that becomes a problem.
- Tablet checks of the 3D world: music after the first tap, smoothness, Mimi's greeting and trail, the shop hop and
  back, the boss strip, playmates, playground games, gifts and monsters.
- Patintero on the tablet: the court on the west lawn (moved from beside the playground and made 30 by 60 on
  2026-10-08 so everyone has room to run; first to 5 points because 3 came too fast on the big court) and the view
  of it, the kids' play pace, her guarding on the middle line, Sprint having to be pressed again after each
  "Ready… Set… Go!", and any stutter when the teams swap (8 sparkles at once).
- A live cheer test between the two tablets.
- Living world on the tablet: smoothness with everyone moving, pets keeping up when a kid runs, and whether the pets' sizes next to the characters look right.
- My Room on the tablet: Decorate taps on squares and pieces, the panel size, Tito Tasyo's preview, the desk (the
  camera there looks past her head, which hides most of the desk top and a small pet sitting on it), the trophy
  bubble, and a sister visit once both tablets have synced.
