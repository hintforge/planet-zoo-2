# Planet Zoo 2 -- Architecture manifest (nav skipped)

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-25
**research_run:** P1 + P2 2026-10-19

Root manifest for a sanctioned nav-skip corpus (Stage 0 game-type signal: narrative-no-nav; localization class: none). The five spatial primitives (zone graph, chapter-zone mapping, optional content, support topology, locks and keys) are intentionally absent, not missing.

## Hintforge manifest

```
corpus-core-version: 6
game-version: "1.0.14"
game-version-platform: "PC / Steam"
game-version-as-of: 2026-12-08
vector-extensions: animals
```

## Vector extensions

- `animals/` -- corpus-declared extension: species care, habitat needs and welfare facts, one file per species or species group, indexed by `animals/index.md`

## Zone Graph

**Game-type label:** narrative-no-nav (closest available label; the game is a zoo-management sim). P1 re-checked it: the structure is a hub with spokes (the Planet Hub menu opens each site as a separate level; Career sites unlock by medal count, not traversal), so no label fits well and `narrative-no-nav` is kept for routing. The zone graph lives in `sections/career_progression.md` (model recommendation, P1 result 2026-10-19).
**Localization-mechanism class:** none (settled, model decision 2026-12-25), for zoos and Wildlife Reserves alike, so there is no `nav/localization.md`. The class exists so the reader can work out where a player is standing. Here the player opens each site by name from the Planet Hub menu, so the site is always known, and the Observation Platforms inside a reserve are placed by the player, so a written list of landmarks would be wrong for the next player. The compass P1 found points at things inside a reserve: to give a direction, use the compass and the objective's own marker, or ask what the player has built nearby.
**Source-language set:** English (developer, UK); German, French, Russian as the non-English source floor. Read at P1: Gameswelt (German), Xboxygen (French), SecurityLab.ru blog (Russian); at P2 the DE, FR, RU, JA and PT-BR pages of Wikily (the same wiki, not independent). Spanish, Italian and Japanese editorial sources were not searched.
