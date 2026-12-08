# Planet Zoo 2 -- Mechanics Reference

**status:** research-integrated
**last_reconciled:** 2026-12-08
**research_run:** P1 2026-10-19

Universal core file. Every claim carries its own metadata line directly beneath it. Default confidence is medium: the game launched 2026-10-13, Update 1.0.4 (14 Oct) changed many values, and most facts rest on one wiki family. No fact has reached the 5-independent-source "confirmed" floor, so no `[Confirmed: ...]` line is used. Where a fact is carried over from the first Planet Zoo (2019) it is marked as such; none are used here.

## Game modes
Career, Sandbox, Franchise (official Game Modes page, fetched 2026-10-19). Career: new Conservation Coordinator at FEN across Wildlife Reserves, zoos and scenarios; Bronze/Silver/Gold objectives (see `sections/career_progression.md`). Sandbox: free building with a selectable simulation/challenge level. Franchise: a network of interconnected zoos and Wildlife Reserves, animal trading and community conservation.
_source: Stage 0 + P1 result 2026-10-19 [official game-modes page] · capture: browser_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ (official page plus wiki and reviews agree; wording only)

### Career mode rules
See `sections/career_progression.md` (difficulty per level, settings that switch on at medals, staff-hiring limits).

### Sandbox
- Starts on Medium difficulty; has presets (named on Wikily: "Default" and "Creative") with unlimited Conservation Credits [refs 5, 8]. The full preset settings list was not read.
  _source: P1 result 2026-10-19 [ref 5 (wikily.gg/planet-zoo-2/game-modes); ref 8 (wikily.gg/planet-zoo-2/conservation-projects)] · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:community-wiki]`
- Highly configurable, including build costs and how strict ratings are ("Bewertungsstrenge") [ref 34, translated from: German].
  _source: P1 result 2026-10-19 [ref 34 (gameswelt.de review)] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:editorial-non-en]`
- Excluded from the achievements "Credit Where It's Due" and "Lessons Learned" (both say non-Sandbox) [refs 3, 29].
  _source: P1 result 2026-10-19 [ref 3 (wikily.gg/planet-zoo-2/achievements); ref 29 (destructoid.com achievements list)] · capture: browser_fetch (ref 3) / web_fetch (ref 29) · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Corroborated: 2 sources, 1 language -- below 5-source floor]`
- Career and Franchise zoos can be exported as Sandbox maps; Update 1.0.4 fixed terrestrial animals being removed on export [ref 27].
  _source: P1 result 2026-10-19 [ref 27 (insider-gaming.com, Update 1.0.4 notes)] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:editorial-en]`
- Count of distinct Sandbox maps: not found `[location inventory incomplete]`.
  _source: P1 result 2026-10-19 [absence statement; no read source gives the count] · capture: browser_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

### Franchise
| Setting | Franchise zoo | Franchise Wildlife Reserve |
|---|---|---|
| Starting cash | $45,000 | Unlimited |
| Starting Conservation Credits | 300 | 0 |
| CC per reputation star | 0 stars 0 CC; 1 star 30; 2 stars 60; 3 stars 90; 4 stars 120; 5 stars 150 (period not stated) | none |
| Guest cap | 4,000 on consoles; no cap on PC | 2,000 |
| Inspections | On, every 8 seasons | Off |
| Habitat barriers | allowed | cannot be built |

_source: P1 result 2026-10-19 [ref 5 (wikily.gg/planet-zoo-2/game-modes)] · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:community-wiki]`
- **Platform exception:** the PC Franchise zoo has no guest cap; consoles cap at 4,000 [ref 5].
  _source: P1 result 2026-10-19 [ref 5 (wikily.gg/planet-zoo-2/game-modes)] · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:community-wiki]`
- Franchise is online: a network of zoos and reserves with Community Challenges; trading animals with other players; credits are **not shared** between Franchise and offline modes [refs 5, 8, 35].
  _source: P1 result 2026-10-19 [ref 5 (wikily.gg/planet-zoo-2/game-modes); ref 8 (wikily.gg/planet-zoo-2/conservation-projects); ref 35 (xboxygen.com review)] · capture: browser_fetch (refs 5, 8) / web_fetch (ref 35) · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Corroborated: 2 sources, 2 languages -- below 5-source floor]`
- Ways to earn CC in Franchise: releasing animals (Release Groups into a reserve pay well; any animal can be "quick released" but cannot then be followed); greeting VIP visitors who represent friends' or other players' avatars; Community Challenge rewards; selling animals for CC on the market (best value for endangered animals and rare albino or leucistic variants) [refs 8, 32].
  _source: P1 result 2026-10-19 [ref 8 (wikily.gg/planet-zoo-2/conservation-projects); ref 32 (primagames.com, 13 Oct 2026)] · capture: browser_fetch (ref 8) / web_fetch (ref 32) · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Corroborated: 2 sources, 1 language -- below 5-source floor]`

> **Cross-system dependency** -- see `dependencies.md` PON-001.

- Higher-interest, prime-age, better-gene animals earn more CC on release [ref 8].
  _source: P1 result 2026-10-19 [ref 8 (wikily.gg/planet-zoo-2/conservation-projects)] · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:community-wiki]`
- Update 1.0.4: greater access to initial trading volumes; fix for listing juvenile Shoals; fix for release groups showing the wrong CC reward; PS5 fix for player info missing from Animal Trading [ref 27, web_fetch].
  _source: P1 result 2026-10-19 [ref 27 (insider-gaming.com, Update 1.0.4 notes)] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:editorial-en]`
- Insider Gaming notes that Franchise lets research be split across several zoos (relevant to the achievement "Professor") [ref 28].
  _source: P1 result 2026-10-19 [ref 28 (insider-gaming.com achievement list)] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:editorial-en]`

> **Cross-system dependency** -- see `dependencies.md` DEP-008: in Franchise, research is shared across zoos through the Planet Hub.

## Planet Hub
New global menu available in all modes: progress, performance data, switching between sites, research and conservation decisions (official page). Shared research, storage and animal exchange across zoos and reserves; see `sections/career_progression.md` "Hub and site switching" for the Hub name clash and patch fixes.
_source: Stage 0 + P1 result 2026-10-19 [official game-modes page] · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

> **Cross-system dependency** -- see `dependencies.md` DEP-015.

## Animal welfare and habitats
Species needs, habitat building, aquariums (freshwater, brackish, saltwater) and aviaries. Full coverage in `animals/welfare_breeding_release.md` and `animals/aquariums_and_aviaries.md`; species roster in `animals/roster.md`.

## Research and conservation
Research trees (217 topics), field research in Wildlife Reserves and conservation projects: `items/upgrades.md`. Conservation Credits (CC) are spent on higher-tier animals and pay project requirements (they pay for an animal; they do not unlock its Accreditation tier -- see `animals/accreditation.md`); earned from releases, quick releases and project rewards; in Franchise also from trading and Community Challenges [refs 8, 32]. Starting CC: Franchise 300; Sandbox Default and Creative presets unlimited [ref 8].
_source: P1 result 2026-10-19 [ref 8 (wikily.gg/planet-zoo-2/conservation-projects); ref 32 (primagames.com, 13 Oct 2026)] · capture: browser_fetch (ref 8) / web_fetch (ref 32) · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Corroborated: 2 sources, 1 language -- below 5-source floor]`

## Wildlife Reserves
- Rules: unlimited cash, 0 starting CC, 2,000-guest cap, inspections off, habitat barriers cannot be built [ref 5].
  _source: P1 result 2026-10-19 [ref 5 (wikily.gg/planet-zoo-2/game-modes)] · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:community-wiki]`
- The player restores land and builds ecosystems; terrain composition, vegetation, water and altitude matter; pollution and invasive plants work against the player; each reserve has biodiversity and research indicators; monitoring tools are observation platforms, camera traps and acoustic devices [ref 35, translated from: French]. Invasive plants are removed with the bulldozer [ref 31].
  _source: P1 result 2026-10-19 [ref 35 (xboxygen.com review); ref 31 (finalboss.io chapter 1 walkthrough)] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Corroborated: 2 sources, 2 languages -- below 5-source floor]`
- Ratings used by Career objectives: Biodiversity Rating, Ecosystem Rating, ecosystems "Established". 32 ecosystems and 104 release groups exist (Wikily navigation counts) [ref 1]. Named ecosystems seen: Montane Forest, Moorland, Lowland Rainforest, Peatland, River, Fen Wetland [refs 14, 16, 23].
  _source: P1 result 2026-10-19 [ref 1 (wikily.gg/planet-zoo-2); refs 14, 16, 23 (wikily.gg/planet-zoo-2/career per-level pages)] · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:community-wiki]`
- Reserves are explored on foot or in a drivable Research Vehicle (achievement "Where Am I?": drive 10 km) [refs 3, 35]. vector: nav (local to one reserve).
  _source: P1 result 2026-10-19 [ref 3 (wikily.gg/planet-zoo-2/achievements); ref 35 (xboxygen.com review)] · capture: browser_fetch (ref 3) / web_fetch (ref 35) · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Corroborated: 2 sources, 2 languages -- below 5-source floor]`
- Photographing released animals earns Conservation Credits [ref 31].
  _source: P1 result 2026-10-19 [ref 31 (finalboss.io chapter 1 walkthrough)] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:editorial-en]`
- Which species each reserve can release: `animals/reserve_releases.md`.
- Update 1.0.4: fixed juvenile birds stuck in nests after a reserve group migrated, animals teleporting, and zoo-only blueprints appearing in the reserve object browser [ref 27].
  _source: P1 result 2026-10-19 [ref 27 (insider-gaming.com, Update 1.0.4 notes)] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:editorial-en]`

> **Cross-system dependency** -- see `dependencies.md` DEP-006: birds and egg-laying reptiles need a nest per breeding pair.

- **Zoo versus reserve are different site types with different rules.** Reserves are rated on biodiversity and ecosystems, not zoo reputation [refs 20, 23].
  _source: P1 result 2026-10-19 [ref 20 (wikily.gg/planet-zoo-2/career/sweden-reserve); ref 23 (wikily.gg/planet-zoo-2/career/poland-reserve)] · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:community-wiki]`

## Economy and guests
- Income: tickets, shops, souvenirs, donations; marketing campaigns; loans [refs 34, 36]. Marketing campaigns start from the finance menu [ref 34]; tiers go up to Gold Tier (Level 3) (achievement "Show-Pony") [ref 3]. Settings reach down to ATM fees [ref 34].
  _source: P1 result 2026-10-19 [ref 34 (gameswelt.de review); ref 36 (securitylab.ru blog review); ref 3 (wikily.gg/planet-zoo-2/achievements)] · capture: web_fetch (refs 34, 36) / browser_fetch (ref 3) · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Corroborated: 3 sources, 2 languages -- below 5-source floor]`
- Loans exist from the start of some levels ("Nest Eggs", $10,000, in a Chapter 2 zoo; see `sections/chapter_2_paws_on_the_path.md`); Update 1.0.4 reduced interest on low-level loans [refs 13, 27].
  _source: P1 result 2026-10-19 [ref 13 (wikily.gg/planet-zoo-2/career/new-england); ref 27 (insider-gaming.com, Update 1.0.4 notes)] · capture: browser_fetch (ref 13) / web_fetch (ref 27) · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:community-wiki]`

> **Cross-system dependency** -- see `dependencies.md` SEQ-004: repaying the starting loan before operating cash is built risks stalling.

- Ticket prices are set separately for adults and children (a Chapter 2 zoo asks for $10 / $8; see `sections/chapter_2_paws_on_the_path.md`) [ref 12].
  _source: P1 result 2026-10-19 [ref 12 (wikily.gg/planet-zoo-2/career/south-east-wales)] · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:community-wiki]`
- Donation-led models: Donation Bins near viewing, Nature's Keepers (Adoption) Shop, seasonal donation targets ($5,000 in a Chapter 2 zoo; $10,000 in a Chapter 3 "Free" zoo; see the chapter files) [refs 13, 18]. Thriving animals raise donations [refs 26, 36].
  _source: P1 result 2026-10-19 [ref 13 (wikily.gg/planet-zoo-2/career/new-england); ref 18 (wikily.gg/planet-zoo-2/career/rural-france); ref 26 (thegameswiki.com animals-and-welfare); ref 36 (securitylab.ru blog review)] · capture: browser_fetch (refs 13, 18, 26) / web_fetch (ref 36) · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:community-wiki]`
- Difficulty effects (Easy / Medium / Hard) [ref 6]: guest learning x1.75 / x1 / x0.8; happiness loss slower / standard / faster; **guests request refunds only on Hard**; spending more / standard / less; average happiness for a 5-star Guest Happiness Rating 80% / 85% / 90%; staff tire slower / standard / faster; staff move faster on Easy; animals get bored of enrichment **only on Hard**; animal stress and death-when-critical scale the same way.
  _source: P1 result 2026-10-19 [ref 6 (wikily.gg/planet-zoo-2/difficulty)] · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:community-wiki]`
- Failure states seen in sources: negative cash and loans (a Chapter 2 zoo; see `sections/chapter_2_paws_on_the_path.md`) [ref 13]; inspections with star reports [ref 22]; escapes (animals clipping through fences is a reported bug, not only a management failure) [refs 27, 35]; refunds on Hard [ref 6]. A protester-based failure state is recorded in the late-game line below.
  _source: P1 result 2026-10-19 [ref 13 (wikily.gg/planet-zoo-2/career/new-england); ref 22 (wikily.gg/planet-zoo-2/career/channel-islands); ref 27 (insider-gaming.com, Update 1.0.4 notes); ref 35 (xboxygen.com review); ref 6 (wikily.gg/planet-zoo-2/difficulty)] · capture: browser_fetch (refs 13, 22, 6) / web_fetch (refs 27, 35) · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:community-wiki]`
- Failure state from a chapter-4 level (late-game, puzzle-tier 2): protesters (Channel Islands "no protesters for a season") [ref 22].
  _source: P1 result 2026-10-19 [ref 22 (wikily.gg/planet-zoo-2/career/channel-islands)] · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ `[Single source -- verify · class:community-wiki]`
- Staff (role split with `items/support_items.md`, zipper 2026-10-19: that file owns the staff and facility lists; this line keeps the operating rules): 6 types per Wikily [ref 1]; read sources name Keeper, Vet, Mechanic, Caretaker, Educator [refs 10, 11, 12, 18], and the French review lists vendors [ref 35]. Staff train to stars, tire, have pay and conditions; Staff Rooms carry perks (e.g. Learning Resources) [refs 12, 15, 35].
  _source: P1 result 2026-10-19 [ref 1 (wikily.gg/planet-zoo-2); refs 10, 11, 12, 15, 18 (wikily.gg career per-level pages); ref 35 (xboxygen.com review)] · capture: browser_fetch (refs 1, 10, 11, 12, 15, 18) / web_fetch (ref 35) · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Corroborated: 2 sources, 2 languages -- below 5-source floor]`
- Heat maps show shortages of food, rest or education; guest thoughts explain complaints [ref 36, translated from: Russian]. Economy described as largely unchanged from the first game [ref 36].
  _source: P1 result 2026-10-19 [ref 36 (securitylab.ru blog review)] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:editorial-non-en]`

## Frontier Workshop
- Workshop opens from the build menu and is cross-platform [ref 36]; the Xbox review confirms creations download and share across platforms [ref 35].
  _source: P1 result 2026-10-19 [ref 36 (securitylab.ru blog review); ref 35 (xboxygen.com review)] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Corroborated: 2 sources, 2 languages -- below 5-source floor]`
- Update 1.0.4: fixed creator profiles not viewable from the object browser in Career; fixed upload thumbnails; fixed blueprints with locked enrichment items appearing before their research was done [ref 27]. So blueprint items are gated by the player's research.
  _source: P1 result 2026-10-19 [ref 27 (insider-gaming.com, Update 1.0.4 notes)] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:editorial-en]`
- No co-op; single-player with online Franchise and Workshop [ref 36].
  _source: P1 result 2026-10-19 [ref 36 (securitylab.ru blog review)] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:editorial-non-en]`
- Franchise trading mechanics: a trading-specific guide was not found.
  _source: P1 result 2026-10-19 [absence statement; no read source covers it] · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

## Franchise accreditation gates (P2)
Franchise and Sandbox have no authored scenarios; gating is the Accreditation ladder and Conservation Credits. Career and Franchise Accreditation are separate tracks: Career medals do not raise Franchise tier (P2 refs 20, 25, 26, 35; four sources, below the 5-source floor). "P2 ref N" numbers are in `research_briefs/source_register.md`.
_source: P2 result 2026-10-19 [Wikily P2 ref 20; planetzoo-2.wiki P2 ref 25; Whisper of the House P2 ref 26; GamerBlurb P2 ref 35] · capture: browser_fetch (P2 ref 20) / web_fetch (P2 refs 25, 26, 35) · confidence: medium · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: progression_ `[Single source -- verify · class:editorial-en]`

| # | Gate | Detail |
|---|---|---|
| F1 | Online requirement | Franchise is online-only; an "offline"/"can't connect to the server" state blocked many players at launch (P2 refs 21, 35, 40) `[Single source -- verify · class:forum]` |
| F2 | Start | First zoo starts at Tier 1 (32 species in trading in Franchise; 33 in Career), $45,000, 300 Conservation Credits; reserves start with unlimited cash and 0 credits (P2 refs 20, 21, 32) |
| F3 | Tier 2 | 1 zoo at 3 Reputation stars: +33 species, Camera Trap, +2 Bronze marketing slots (P2 refs 32, 33) |
| F4 | Second zoo | Opening a second zoo costs Conservation Credits; the price is unknown (P2 ref 33) |
| F5 | Tier 3 | 2 zoos at 3 Reputation stars AND 1 Wildlife Reserve at 2 Biodiversity stars (Update 1.0.6, 23 Oct 2026, lowered this from 3): +31 species, Acoustic Monitor, +1 Bronze and +1 Silver marketing slot |
| F8 | Species total | 32+33+31+30+10 = 136, matching the roster count (P2 refs 20, 32, 33) |
| F9 | Reserve release | A reserve takes a Release Group once it meets that species' release requirements (P2 ref 21) |
| F10 | Launch shortage | Tier-1 animals were bought up at launch so players waited for Tier 2 (player report; patch 1.0.4 "greater access to initial animal trading volumes") (P2 refs 36, 40) |

_source: P2 result 2026-10-19 [P2 refs 20, 21, 31-33, 35, 36, 40 as shown in each row] · capture: browser_fetch (ref 21) / web_fetch (others) · confidence: medium · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: progression_ `[Single source -- verify · class:editorial-en]` (F3-F8 corroborated by two guides: P2 refs 32, 33; the per-tier species counts in F2, F3, F5 and F8 are counted once across the guide at 8 publications, see the F6-F7 tag below and `animals/accreditation.md`). The F5 reserve star level is from the official Update 1.0.6 notes (https://www.planetzoogame.com/en-US/2/updates/1-0-6, capture: browser_fetch, read 2026-12-08, `[Single source -- verify · class:official-pr]`); the other F-rows keep their P2 sources.

> **Cross-system dependency** -- see `dependencies.md` DEP-016: a reserve takes a Release Group only while that species' release requirements are met.

> **Cross-system dependency** -- see `dependencies.md` DEP-024: each Accreditation tier adds species to Animal Trading, and a species is buyable only once its tier is unlocked.

> **Cross-system dependency** -- see `dependencies.md` DEP-026: Accreditation tiers hand out the Research Network pieces.

- Update 1.0.10 (9 Nov 2026): Deluxe animals now only need Level 1 Accreditation to purchase in Franchise mode; the developer is investigating Franchise settings that would let players choose their own accreditation challenge and animal gating in a future update. This replaces the earlier reading that owning Deluxe does not skip tiers (`animals/accreditation.md`).
  _source: official Update 1.0.10 notes, planetzoogame.com, 2026-11-09, read 2026-12-08 (https://www.planetzoogame.com/en-US/2/updates/1-0-10) · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: progression_ `[Single source -- verify · class:official-pr]`
- Update 1.0.6 (23 Oct 2026) also ran a balancing pass on animal Accreditation tier requirements, aimed at species whose unlock level did not match how common or easy to keep they are (easy-to-keep exhibits and fish in particular), "bringing some more variety into the first tier". The notes do not list which species moved, so the per-species tiers in `animals/accreditation.md` may be out of date.
  _source: official Update 1.0.6 notes, planetzoogame.com, 2026-10-23, read 2026-12-08 (https://www.planetzoogame.com/en-US/2/updates/1-0-6) · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: progression_ `[Single source -- verify · class:official-pr]`

Late-game gates (F6, F7; puzzle-tier 2):

| # | Gate | Detail |
|---|---|---|
| F6 | Tier 4 | 2 zoos at 3 Reputation AND 2 reserves at 3 Biodiversity (Update 1.0.6 says Tier 4 now needs 3-star reserves, "was 4"; the count of reserves is not restated): +30 species, +1 Bronze, +1 Silver marketing, +50 Animal Storage (spoiler late-game) |
| F7 | Tier 5 | 1 zoo at 3 Reputation AND 2 reserves at 3 Biodiversity (Update 1.0.6, 23 Oct 2026: one fewer zoo and one fewer reserve than the earlier 2 zoos and 3 reserves; the star levels are not restated): +10 species including lions and elephants, +1 Silver, +1 Gold marketing (spoiler late-game) |

_source: P2 result 2026-10-19 [Primagames P2 ref 32; PowerUp Gaming (powerupgaming.co.uk) P2 ref 33; Wikily P2 ref 20] · capture: web_fetch (P2 refs 32, 33) / browser_fetch (P2 ref 20) · confidence: medium · enemy-tier: 0 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ `[Corroborated: 8 sources, 1 language]` (this tag is for the species counts per tier, +30 and +10 here and 32 / 33 / 31 / 30 / 10 = 136 in F8: 8 distinct publications, listed in `animals/accreditation.md` under "Sources that give counts but no names". The zoo and reserve conditions in the F6 and F7 rows rest on the three sources named above: Primagames, PowerUp Gaming, Wikily. The "Update 1.0.6" parts of the F6 and F7 rows come from the official notes, see the line below.)
- Update 1.0.6 (23 Oct 2026) lowered the zoo and reserve requirements for Accreditation tiers 3, 4 and 5: Tier 3 now needs a 2-star Wildlife Reserve (was 3); Tier 4 now needs 3-star Wildlife Reserves (was 4); Tier 5 needs one fewer Zoo and one fewer Wildlife Reserve (was 2 Zoos and 3 Wildlife Reserves). The P2 guides' Tier 4 value (3 stars) already equals the post-patch value in the notes, so one of the two is mis-stated; the notes say nothing else about star levels for Tier 5.
  _source: official Update 1.0.6 notes, planetzoogame.com, 2026-10-23, read 2026-12-08 (https://www.planetzoogame.com/en-US/2/updates/1-0-6) · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ `[Single source -- verify · class:official-pr]`
- **Species counts per tier differ between modes:** Career lists 33 / 38 / 35 / 30 species per tier (see `sections/career_progression.md`), Franchise 32 / 33 / 31 / 30 / 10; two different totals are in circulation, both summing to 136.
  _source: P2 result 2026-10-19 [Wikily P2 ref 20; Prima P2 refs 32, 33; P1 ref 2] · capture: browser_fetch (P2 ref 20, P1 ref 2) / web_fetch (P2 refs 32, 33) · confidence: low · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: progression_ `[Contradicted across sources -- see notes]`
- Expected number of Franchise sites: unknown. The only fixed reserve set is the six named reserves (P2 ref 39), and Prima says the best route is "the three European reserves" (P2 ref 32); whether Franchise can create exactly these six was not confirmed `[location inventory incomplete]`.
  _source: P2 result 2026-10-19 [Insider Gaming P2 ref 39; Prima P2 ref 32] · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: progression_ `[Single source -- verify · class:editorial-en]`
- Sandbox has no gates: no money restrictions, unlimited adoptable animals, settings (breeding/ageing off) editable; creations can be saved as Blueprints for use in other modes "assuming you have the required funds" (P2 ref 31). "Credit Where It's Due" cannot be earned in Sandbox (P2 refs 20, 22).
  _source: P2 result 2026-10-19 [Prima P2 ref 31; Wikily P2 refs 20, 22] · capture: web_fetch (P2 ref 31) / browser_fetch (P2 refs 20, 22) · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:editorial-en]`

## Source cautions (P2)
- P2 found two different sites that look like "the Planet Zoo 2 wiki": planetzoo-2.wiki (a fan wiki consistent with other sources, P2 ref 25) and planet-zoo2.wiki (P2 ref 46), which calls Franchise "multiplayer co-op", cites an "official Player Guides" page nobody else found, and gives save-slot figures. Treat the second as low reliability; its numbers are hypotheses only.
  _source: P2 result 2026-10-19 [planetzoo-2.wiki P2 ref 25; planet-zoo2.wiki P2 ref 46] · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Contradicted across sources -- see notes]`
- First-game (2019) pages surface in searches for "Planet Zoo 2" (Frontier CMS update notes, the first game's help centre, Steam app 703080 threads); none are used here. "Challenge Mode" existed in the first game; Planet Zoo 2 modes found are Career, Sandbox and Franchise only (a Prima page title asks the question; not read).
  _source: P2 result 2026-10-19 [search results seen during P2; pages read and discarded as wrong game (see `research_briefs/source_register.md`)] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_
- Patch state: P1 and P2 (2026-10-19) found notes only up to Update 1.0.4 (14 Oct 2026). The official notes for 1.0.5 through 1.0.14 were read on 2026-12-08 (next section); the newest is Update 1.0.14 (7 Dec 2026). There is no 1.0.12 (the official site returns not found for it and its own update list skips from 1.0.11 to 1.0.13). Corpus values that rest on 1.0.4-era sources can be older than this; the values this run could correct are marked "Update 1.0.x" in place.
  _source: official update notes 1.0.5 to 1.0.14, planetzoogame.com/en-US/2/updates/, read 2026-12-08 · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:official-pr]`
- Deluxe Edition: an edition, not DLC; no DLC found shipped by either phase; Insider Gaming speculates that new reserves "could be featured in future DLC packs" (speculation, not an announcement).
  _source: P2 result 2026-10-19 [Insider Gaming P2 ref 39; absence statement for shipped DLC] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

## Patch changes after Update 1.0.4 (official notes, read 2026-12-08)
Official notes read: 1.0.5 (16 Oct), 1.0.6 and Hotfix 1.0.7 (23 Oct), 1.0.8 (29 Oct), 1.0.9 (5 Nov), 1.0.10 (9 Nov), 1.0.11 (12 Nov), Free Update 1 = 1.0.13 (2 Dec), 1.0.14 (7 Dec 2026). Accreditation changes are in "Franchise accreditation gates" above; settings and saves are in `settings.md` and `sections/career_progression.md`.
_source: official update notes 1.0.5 to 1.0.14, planetzoogame.com/en-US/2/updates/, read 2026-12-08 · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:official-pr]`
- Franchise trading and Conservation Credits: 1.0.5 raised the balance of male and female animals offered for cash on the trading market and of animals born in Franchise, fixed Wildlife Reserves costing the wrong amount of Conservation Credits, and noted more animals on the market and more server capacity. 1.0.8 replaced animals lost from release groups when a crash or disconnect hit mid-release, and reset a large negative Conservation Credits balance to 10,000. 1.0.13 fixed the quick release option showing 0 credits.
  _source: official Update 1.0.5, 1.0.8 and 1.0.13 notes, planetzoogame.com, read 2026-12-08 · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:official-pr]`
- Breeding and exhibit animals: 1.0.6 reduced fertility rates for exhibit animals; 1.0.8 staggered exhibit breeding through the season instead of all at the start; 1.0.11 improved breeding for species with no specific season and fixed animals wrongly expecting an alpha animal (the notes name four species, a primate, a pufferfish and two crocodilians; see the 1.0.11 notes). 1.0.13 fixed Career animals not ageing or giving birth, and animals claiming nests after failed mating. Facts about fertility and breeding speed recorded before these dates may be stale.
  _source: official Update 1.0.6, 1.0.8, 1.0.11 and 1.0.13 notes, planetzoogame.com, read 2026-12-08 · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:official-pr]`
- Aquariums: 1.0.6 says aquarium temperature is no longer affected by coolers or heaters; 1.0.8 fixed disease spreading faster than intended in aquariums and marks unpowered aquariums clearly; 1.0.13 stopped carcasses causing disease in clean aquariums. The aquarium temperature objective in the Career chapter files was recorded before the cooler and heater change.
  _source: official Update 1.0.6, 1.0.8 and 1.0.13 notes, planetzoogame.com, read 2026-12-08 · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:official-pr]`
- Habitat requirements: 1.0.10 fixed terrain requirements getting stuck at a set value and deep-water space requirements not calculating (noted for the Eurasian Beaver); 1.0.13 replaced the feeder thriving requirement for the Gemsbok; 1.0.6 adjusted how liana vines count toward foliage meters. Per-species requirement values captured earlier may differ from the current game.
  _source: official Update 1.0.6, 1.0.10 and 1.0.13 notes, planetzoogame.com, read 2026-12-08 · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:official-pr]`
- Sandbox and zoo tools: 1.0.6 fixed the Sandbox settings for animal ageing and birthing, plant need, predation and fear, and defecation; 1.0.8 added a Sandbox setting to disable injuries for arriving animals; 1.0.13 stopped conservation projects appearing in Sandbox and added a Sandbox seasonal slider that changes visuals only. 1.0.10 made Conservation Projects reachable from the HUD inside a zoo, and 1.0.8 allowed retaking loans after they are paid off.
  _source: official Update 1.0.6, 1.0.8, 1.0.10 and 1.0.13 notes, planetzoogame.com, read 2026-12-08 · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:official-pr]`
- Free Update 1 (1.0.13, 2 Dec 2026) added: automatic exhibit population management (a maximum population per exhibit, with store, sell or release for the surplus); the Cheetah (a new animal with a Community Challenge costume reward); two new Sandbox and Franchise grassland maps (Eurasian Grasslands, North America Grasslands) and a choice of any suitable Sculpted terrain type when creating a zoo; biome-appropriate clothing for guests and staff; seasonal coat colour changes for two species (a wild horse and a hare); Phobia settings (hide insects, snakes, spiders); festive scenery. Their rules, tiers and release details are not yet researched.
  _source: official Update 1.0.13 notes, planetzoogame.com, 2026-12-02, read 2026-12-08 (https://www.planetzoogame.com/en-US/2/updates/1-0-13) · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:official-pr]`
- Update 1.0.14 (7 Dec 2026) fixed a crash for players with many Workshop items, the Common Hippopotamus not swimming, and phobia-filtered animal icons still showing in the accreditation menu. Known issues it lists: a launch error for some PC players with Smart App Control, the Manage Species button not filtering the animal list, and the Franchise Trading and Storage list refreshing on every search keystroke on PC.
  _source: official Update 1.0.14 notes, planetzoogame.com, 2026-12-07, read 2026-12-08 (https://www.planetzoogame.com/en-US/2/updates/1-0-14) · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:official-pr]`

## Achievement-bound claims
Aggregated in `achievements.md`.
- A photo scoring 10,000 in any Wildlife Reserve.
  _source: P1 result 2026-10-19 [refs 3, 29, 35] · capture: browser_fetch (ref 3) / web_fetch (refs 29, 35) · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none · achievement: snap · achievement-hidden: yes · trigger_type: mastery_
- Plant 1,000 trees in Wildlife Reserves.
  _source: P1 result 2026-10-19 [refs 3, 29] · capture: browser_fetch (ref 3) / web_fetch (ref 29) · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none · achievement: green_thumb · achievement-hidden: yes · trigger_type: threshold_
- Drive 10 km in the Research Vehicle (reserve).
  _source: P1 result 2026-10-19 [refs 3, 28] · capture: browser_fetch (ref 3) / web_fetch (ref 28) · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none · achievement: where_am_i · achievement-hidden: yes · trigger_type: threshold_
- Release 20 release groups (reserve release).
  _source: P1 result 2026-10-19 [refs 3, 28] · capture: browser_fetch (ref 3) / web_fetch (ref 28) · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none · achievement: job_well_done · achievement-hidden: yes · trigger_type: threshold_
- Establish 10 ecosystems.
  _source: P1 result 2026-10-19 [refs 3, 28] · capture: browser_fetch (ref 3) / web_fetch (ref 28) · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none · achievement: naturalist · achievement-hidden: yes · trigger_type: threshold_
- 5-star rating in a Wildlife Reserve.
  _source: P1 result 2026-10-19 [refs 3, 28] · capture: browser_fetch (ref 3) / web_fetch (ref 28) · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none · achievement: paradise · achievement-hidden: yes · trigger_type: mastery_
- Earn 10,000 Conservation Credits.
  _source: P1 result 2026-10-19 [refs 3, 28] · capture: browser_fetch (ref 3) / web_fetch (ref 28) · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none · achievement: conservation_aire · achievement-hidden: yes · trigger_type: threshold_
- Start a Gold Tier (Level 3) marketing campaign for an animal.
  _source: P1 result 2026-10-19 [refs 3, 28] · capture: browser_fetch (ref 3) / web_fetch (ref 28) · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none · achievement: show_pony · achievement-hidden: yes · trigger_type: progression_
- 5-star reputation in a zoo.
  _source: P1 result 2026-10-19 [refs 3, 28, 29] · capture: browser_fetch (ref 3) / web_fetch (refs 28, 29) · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none · achievement: goodwin_park · achievement-hidden: yes · trigger_type: mastery_
