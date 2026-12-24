# Animals -- index

**status:** research-integrated
**last_reconciled:** 2026-12-24

Corpus-declared extension (not one of the six canonical vector extensions): species care, habitat needs and welfare facts. Species care is kept in three tables files by housing (habitat and aviary, aquarium, exhibit) plus one release file, not one file per species; `species_requirements.md` says which file to open.

| File | Content | Status |
|---|---|---|
| `roster.md` | 130 base species at launch (130 located) plus the Cheetah (Update 1.0.13; 131 base, 137 with the six Deluxe species), Deluxe-list contradiction | research-integrated |
| `species_requirements.md` | where to find each species' care data; the four social groups; longer entries for the Cheetah and two other species | research-integrated |
| `species_care_land.md` | care tables for the 70 habitat and aviary species | research-integrated |
| `species_care_aquatic.md` | care tables for the 37 aquarium species, with tank mates | research-integrated |
| `species_care_exhibit.md` | care tables for the 30 exhibit species | research-integrated |
| `species_release.md` | release groups, reserve requirements and suitable reserves for the 105 releasable species (puzzle-tier 2) | research-integrated |
| `welfare_breeding_release.md` | welfare mechanism, nesting and breeding, release rules | research-integrated |
| `aquariums_and_aviaries.md` | water types, filtration, shoals, aviary construction | research-integrated |
| `reserve_releases.md` | releasable species per Wildlife Reserve | research-integrated |
| `accreditation.md` | the 136 launch species by Career and Franchise Accreditation tier (post-launch changes and the Cheetah are in its last section), how obtained, release flag, edition gating; the interactive view of this file is `../artifacts/accreditation_tree.html` | research-integrated |
| `../artifacts/accreditation_tree.html` | interactive per-animal Accreditation tree (Career and Franchise tiers, release, research levels); built from `accreditation.md` and `../items/research_tree.md`; rebuild steps in `../artifacts/README.md` | tool |
| `reserve_ecosystems.md` | 32 reserve ecosystems (Established and Flourishing requirements), species-to-ecosystem needs, dependencies, suggested setup order per reserve (the order is the guide's own reasoning from the requirements, not something a source states); ends with a fill template where a player's screenshots are typed in (steps: `../artifacts/README.md`) | research-integrated |
| `../artifacts/reserve_ecosystems.html` | interactive reserve planner (setup order per reserve, which is the guide's own reasoning, not a source's; find an animal); built from `reserve_ecosystems.md` and `reserve_releases.md`; rebuild steps in `../artifacts/README.md` | tool |
