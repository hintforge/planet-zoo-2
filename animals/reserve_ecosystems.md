# Planet Zoo 2 -- Wildlife Reserve ecosystems (requirements, species, dependencies, setup order)

**status:** research-integrated
**last_reconciled:** 2026-12-25
**research_run:** doctor Branch C 2026-10-19

Built for an interactive reserve-planner tool. Every claim carries its own `_source:` line. Spoiler layout: general ecosystem rules and the ecosystem tables name no reserve (tier 0); the four chapter 1-3 reserves are in the tier 1 section; Tanzania and Poland (chapter 4) are in the last section at tier 2. Companion file: `reserve_releases.md` (releasable species per reserve).

**Coverage (located vs total):** 32 of 32 ecosystems read (Wikily: "32 ecosystems", 4 biomes: Grassland 10, Temperate 6, Taiga 9, Tropical 7) with Established requirements and Flourishing roles. Species-to-ecosystem needs are read for all 32 ecosystems from the ecosystem side ("animals that need it") and cross-checked against the species side for all 105 releasable species, whose own rows ("either" or "all", Established or Flourishing, required roles) are in `species_release.md`. Which species fill the Medium Prey and Small Prey roles was not read. Which of a biome's ecosystems can actually be painted in a given reserve is not stated by any source read (reserve-to-ecosystem mapping goes through the biome and is a hypothesis).
_source: doctor Branch C 2026-10-19 [wikily.gg/planet-zoo-2/ecosystems; wikily.gg/planet-zoo-2/release-groups (104 species)] · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:community-wiki]`

## How ecosystems work

An Ecosystem is an area you paint with the Ecosystem Brush inside a Wildlife Reserve; each Ecosystem Type needs its own mix of terrain and plants, and when its Area, Terrain and Nature requirements are met it moves from Invalid to Established. Some ecosystems also need water, or a highland or lowland area.
_source: doctor Branch C 2026-10-19 [https://www.planetzoogame.com/en-US/2/player-guides/wildlife-reserves (official guide, Frontier); https://wikily.gg/planet-zoo-2/ecosystems; https://www.dtgre.com/2026/10/planet-zoo-2-ecosystem-not-established-fix.html; https://primagames.com/gaming/planet-zoo-2-flourishing-ecosystem] · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Corroborated: 4 sources, 1 language -- below 5-source floor]`

An Ecosystem can only become Flourishing after it is Established, and it needs released animals that provide the right Ecosystem Roles; each Release Group lists the roles it provides, and once all of an ecosystem's roles are filled it begins Flourishing. Flourishing is required for certain Release Groups and raises the reserve's Ecosystem Rating.
_source: doctor Branch C 2026-10-19 [https://www.planetzoogame.com/en-US/2/player-guides/wildlife-reserves; https://primagames.com/gaming/planet-zoo-2-flourishing-ecosystem; https://www.dtgre.com/2026/10/planet-zoo-2-ecosystem-not-established-fix.html; https://wikily.gg/planet-zoo-2/ecosystems] · capture: browser_fetch (official, Prima, DTG, Wikily) · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Corroborated: 4 sources, 1 language -- below 5-source floor]`

The game shows the missing item: select the ecosystem in the Ecosystem panel, then select an unmet requirement to filter the brush or category (Nature Requirement selection filters the object browser). "Too Small" means the painted area is below the displayed size requirement; expand it before adding features. There is no universal checklist: requirements differ per ecosystem.
_source: doctor Branch C 2026-10-19 [https://www.dtgre.com/2026/10/planet-zoo-2-ecosystem-not-established-fix.html; https://www.planetzoogame.com/en-US/2/player-guides/wildlife-reserves] · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Corroborated: 2 sources, 1 language -- below 5-source floor]`

To check what a Flourishing ecosystem is missing: open the Ecosystem Brush, pick the ecosystem, select the pawprint at the top of the right-hand pop-up, read the listed Species Roles, then trade for or breed animals that provide them and release them into the reserve.
_source: doctor Branch C 2026-10-19 [https://primagames.com/gaming/planet-zoo-2-flourishing-ecosystem] · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:editorial-en]`

Reserve Biodiversity Rating = Ecosystem Rating + Research Rating. Ecosystem Rating rises with Established and Flourishing ecosystems, removing Environmental Pollution and Invasive Flora, and Species Diversity (more different species released).
_source: doctor Branch C 2026-10-19 [https://www.planetzoogame.com/en-US/2/player-guides/wildlife-reserves] · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:editorial-en]`

> **Cross-system dependency** -- see `../dependencies.md` DEP-030.

A Release Group for a species may need that species researched in a zoo first. Release Groups take only animals already in Animal Storage; once finalised the animals go to acclimatisation and cannot return to the zoo.
_source: doctor Branch C 2026-10-19 [https://www.planetzoogame.com/en-US/2/player-guides/wildlife-reserves] · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:editorial-en]`

## Ecosystem requirements by biome

Established requirements are painted terrain, nature objects (minimum counts, or ranges) and, for some, water or an elevation condition. Flourishing needs released animals filling the listed roles (who can fill each role: see "Role-fill lists"). "Species that list it" are the species whose release requirements name that ecosystem (see the next section for what that means). Counts of nature objects are as published; the unit is not stated.

### Grassland biome (10 ecosystems)

| Ecosystem | Terrain | Also needs | Nature objects (Established) | Flourishing roles | Species that list it |
|---|---|---|---|---|---|
| Dense Forest | Grass, Soil, Detritus | -- | Tree Litter at least 125; Medium Rocky Cover at least 30; Spreading Crown Trees at least 300; Dense Crown Trees at least 170 | High Browsers; Terrestrial Seed Dispersers | African Leopard, Cape Buffalo, Masai Giraffe, Nyala, Reticulated Giraffe |
| Grassland | Grass, Scrub Grass | -- | Bushes at least 125; Trees 75 to 400 | Grazers; Soil Rooters | Black Rhinoceros, Black Wildebeest, Blue Wildebeest, Common Ostrich, Common Warthog, Plains Zebra, Sable Antelope, Secretarybird, Springbok, Thomson's Gazelle |
| Riverine | Grass, Soil, Wetland Sediment, Sand, Waterlogged | Water area | Small Rocky Cover at least 75; Semi-Aquatic Plants at least 200 | Wetland Engineers; Underwater Grazers | African Leopard, African Savannah Elephant, African Wild Dog, Greater Flamingo, Lion, Nile Monitor, Spotted Hyena |
| Rocky Hills | Grass, Soil, Rock | Area with elevation above 15m | Medium Rocky Cover at least 50; Large Rocky Cover at least 60 | Grazers; Low Browsers | Lion |
| Sandy Plain | Soil, Sand | Limited water area | Small Rocky Cover at least 80; Medium Rocky Cover at least 40; Bushes 150 to 400 | Scavengers; Low Browsers; Terrestrial Foragers | African Wild Dog, Spotted Hyena |
| Savannah | Grass, Scrub Grass, Detritus | Limited water area | Pyrophyte Plants at least 175; Tree Litter at least 125; Termite Mounds at least 5; Acacia Trees at least 35 | Scavengers; Low Browsers; Terrestrial Seed Dispersers | Aardvark, African Savannah Elephant, African Wild Dog, Common Ostrich, Gemsbok, Lion, Meerkat, Sable Antelope, Springbok, White-Backed Vulture |
| Shrubland | Scrub Grass, Soil, Detritus | Limited water area | Small Rocky Cover at least 100; Flowers at least 250; Bushes at least 700; Trees 20 to 250 | Low Browsers; Soil Rooters; Terrestrial Foragers | Aardvark, Common Ostrich, Common Warthog |
| Swamp | Grass, Soil, Wetland Sediment, Waterlogged | Water area | Freshwater Bed Plants at least 175; Semi-Aquatic Plants at least 450; Bushes at least 100; Semi-Aquatic Trees at least 20 | Aerial Seed Dispersers; Wetland Engineers; Underwater Grazers | African Tigerfish, Blunthead Cichlid, Common Hippopotamus, Greater Flamingo, Nile Monitor, Shoebill |
| Watering Hole | Grass, Wetland Sediment | Water area | none listed ("No entries") | Wetland Engineers | Greater Flamingo, Plains Zebra |
| Wetland | Grass, Wild Grass, Wetland Sediment, Waterlogged | Water area | Semi-Aquatic Plants at least 325 | Wetland Engineers; Underwater Grazers | African Leopard, African Savannah Elephant, Greater Flamingo, Nile Monitor |

_source: doctor Branch C 2026-10-19 [https://wikily.gg/planet-zoo-2/ecosystems/dense-forest; .../grassland; .../riverine; .../rocky-hills; .../sandy-plain; .../savannah; .../shrubland; .../swamp; .../watering-hole; .../wetland (all under https://wikily.gg/planet-zoo-2/ecosystems/)] · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:community-wiki]`

### Temperate biome (6 ecosystems)

| Ecosystem | Terrain | Also needs | Nature objects (Established) | Flourishing roles | Species that list it |
|---|---|---|---|---|---|
| Closed Canopy Forest | Grass, Soil, Forest Floor | -- | Leaf Litter at least 200; Tree Litter at least 170; Mushrooms at least 275; Understorey Plants at least 400; Deciduous Trees at least 400 | Low Browsers; Terrestrial Seed Dispersers; Aerial Foragers | European Bison, Long-Eared Owl |
| Fen Wetland | Grass, Wild Grass, Soil, Wetland Sediment, Waterlogged | Water area | Flowers at least 450; Water Floating Plants at least 20; Semi-Aquatic Plants at least 1,350; Deciduous Trees 20 to 150; Trees 20 to 200 | Soil Rooters; Wetland Engineers | Eurasian Beaver, Eurasian Bittern |
| Lake (Temperate) | Grass, Wild Grass, Soil, Wetland Sediment | Water area | Freshwater Bed Plants at least 150; Water Floating Plants at least 50; Medium Rocky Cover at least 30; Semi-Aquatic Plants at least 450; Semi-Aquatic Trees 50 to 250 | Underwater Grazers | Brown Trout, Common Rudd, Eurasian Beaver, Golden Eagle, White-Tailed Sea-Eagle |
| Lowland Marsh | Grass, Wetland Sediment, Waterlogged | -- | Small Rocky Cover at least 120; Medium Rocky Cover at least 45; Semi-Aquatic Plants at least 400; Shrubs at least 150 | Wetland Engineers; Terrestrial Foragers | Eurasian Bittern |
| Open Canopy Forest | Grass, Wild Grass, Soil | -- | Leaf Litter at least 100; Flowers at least 600; Mushrooms at least 200; Shrubs at least 300; Fruit Bearing Bushes at least 300; Deciduous Trees 100 to 275 | Low Browsers; Terrestrial Seed Dispersers; Terrestrial Spore Dispersers | European Bison, Grey Wolf, Wild Boar |
| Pastures | Grass, Long Grass | -- | Flowers at least 800; Trees 20 to 120 | Grazers; Terrestrial Pollinators | European Bison, Red Deer |

_source: doctor Branch C 2026-10-19 [https://wikily.gg/planet-zoo-2/ecosystems/closed-canopy-forest; .../fen-wetland; .../lake-temperate; .../lowland-marsh; .../open-canopy-forest; .../pastures (all under https://wikily.gg/planet-zoo-2/ecosystems/)] · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:community-wiki]`

### Taiga biome (9 ecosystems)

| Ecosystem | Terrain | Also needs | Nature objects (Established) | Flourishing roles | Species that list it |
|---|---|---|---|---|---|
| Flooded Grassland | Long Grass, Heavy Soil, Waterlogged | Water area | Ferns at least 250; Semi-Aquatic Plants at least 250; Trees 20 to 80 | Grazers; Wetland Engineers; Soil Rooters | none listed |
| Lake (Loch) | Grass, Soil, Scree | Water area | Small Rocky Cover at least 550 | Wetland Engineers; Underwater Grazers | none listed |
| Lake (Taiga) | Grass, Soil, Scree | Water area | Small Rocky Cover at least 250 | Wetland Engineers; Underwater Grazers | Brown Trout, Common Rudd, Eurasian Beaver, Eurasian Brown Bear, Golden Eagle, White-Tailed Sea-Eagle |
| Mixed Lowland Forest | Grass, Forest Floor, Moss | -- | Leaf Litter at least 150; Tree Litter at least 200; Mushrooms at least 250; Shrubs at least 800; Deciduous Trees at least 475; Conifers at least 500 | Low Browsers; Terrestrial Seed Dispersers; Terrestrial Spore Dispersers | Eurasian Lynx, Grey Wolf, Long-Eared Owl, Red Deer, Wild Boar |
| Montane Forest | Short Grass, Moss, Forest Floor, Rock | Area with elevation above 50m | Mossy Cover at least 300; Tree Litter at least 325; Understorey Plants at least 750; Medium Rocky Cover at least 50; Conifers at least 600; Cold Hardy Trees at least 225 | Terrestrial Seed Dispersers; Soil Rooters | Eurasian Lynx |
| Montane Forest (Boreal) | Moss, Forest Floor, Rock | -- | Mossy Cover at least 500; Understorey Plants at least 800; Tree Litter at least 450; Medium Rocky Cover at least 75; Conifers at least 800; Cold Hardy Trees at least 300 | Low Browsers; Terrestrial Seed Dispersers | none listed |
| Moorland | Grass, Wild Grass | -- | Heather at least 900; Shrubs at least 500; Trees 20 to 90 | Grazers; Terrestrial Seed Dispersers; Terrestrial Foragers | Eurasian Brown Bear, Mountain Hare |
| Rocky Peaks | Moss, Rock, Scree | -- | Small Rocky Cover at least 50; Shrubs 150 to 500; Medium Rocky Cover at least 35; Large Rocky Cover at least 75 | Low Browsers | none listed |
| Saltmarsh | Grass, Soil, Sand, Waterlogged | Water area | Tree Litter at least 100; Semi-Aquatic Plants at least 450; Trees 20 to 80 | Soil Rooters; Wetland Engineers; Terrestrial Foragers | none listed |

_source: doctor Branch C 2026-10-19 [https://wikily.gg/planet-zoo-2/ecosystems/flooded-grassland; .../lake-loch; .../lake-taiga; .../mixed-lowland-forest; .../montane-forest; .../montane-forest-boreal; .../moorland; .../rocky-peaks; .../saltmarsh (all under https://wikily.gg/planet-zoo-2/ecosystems/)] · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:community-wiki]`

The DTG Reviews page independently gives the same Mixed Lowland Forest terrain (Grass, Forest Floor, Moss), nature categories (Leaf Litter, Tree Litter, Mushrooms, Shrubs, Deciduous Trees, Conifers) and Flourishing roles (Low Browsers, Terrestrial Seed Dispersers, Terrestrial Spore Dispersers), and the lake's Small Rocky Cover requirement; no contradiction with Wikily.
_source: doctor Branch C 2026-10-19 [https://www.dtgre.com/2026/10/planet-zoo-2-ecosystem-not-established-fix.html; https://wikily.gg/planet-zoo-2/ecosystems/mixed-lowland-forest] · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Corroborated: 2 sources, 1 language -- below 5-source floor]`

### Tropical biome (7 ecosystems)

| Ecosystem | Terrain | Also needs | Nature objects (Established) | Flourishing roles | Species that list it |
|---|---|---|---|---|---|
| Forest Swamp | Short Grass, Moss, Soil, Waterlogged | Water area | Semi-Aquatic Plants at least 200; Palm Trees 25 to 50; Semi-Aquatic Trees at least 75 | Low Browsers; Wetland Engineers; Underwater Grazers | Asian Elephant, Clown Loach, Giant Gourami, Long-Tailed Parakeet, Saltwater Crocodile |
| Grassland (Tropical) | Grass, Wild Grass | -- | Ferns at least 300 | Grazers; Soil Rooters; Terrestrial Foragers | Asian Elephant |
| Limestone Hills | Grass, Rock | Elevation range (not specified) | Large Rocky Cover at least 45; Trees 15 to 40 | Low Browsers; Aerial Foragers | Sun Bear |
| Lowland Rainforest | Wild Grass, Moss, Forest Floor | Area with elevation below 70m | Ferns at least 700; Tree Litter at least 200; Climbers at least 150; Small Rocky Cover 75 to 200; Evergreen Trees at least 320; Dense Crown Trees at least 230 | Low Browsers; Terrestrial Seed Dispersers; Terrestrial Pollinators | Binturong, Great Hornbill, Long-Tailed Parakeet, Malayan Tapir, North Sulawesi Babirusa, Siamang, Sumatran Tiger, Sun Bear, Sunda Pangolin |
| Montane Rainforest | Wild Grass, Moss, Forest Floor, Rock | Area with elevation above 95m | Climbers at least 350; Small Rocky Cover at least 120; Medium Rocky Cover 25 to 75; Evergreen Trees at least 400; Canopy Emergent Trees at least 100 | Aerial Seed Dispersers; Soil Rooters; Aerial Foragers | Great Hornbill, Siamang, Sumatran Orangutan |
| Peatland | Wild Grass, Soil, Scree, Waterlogged | -- | Ferns 125 to 225; Palm Trees at least 70 | Low Browsers; Wetland Engineers; Terrestrial Foragers | Asian Small-Clawed Otter, Sumatran Orangutan |
| River | Soil, Scree | Water area | Freshwater Bed Plants at least 250 | Underwater Grazers | Asian Small-Clawed Otter, Clown Loach, Giant Gourami, Saltwater Crocodile |

_source: doctor Branch C 2026-10-19 [https://wikily.gg/planet-zoo-2/ecosystems/forest-swamp; .../grassland-tropical; .../limestone-hills; .../lowland-rainforest; .../montane-rainforest; .../peatland; .../river (all under https://wikily.gg/planet-zoo-2/ecosystems/)] · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:community-wiki]`

The species pages add three links the ecosystem pages leave out: Brown Trout and Common Rudd accept Lake (Loch) in place of the lake, and the Sunda Pangolin needs Limestone Hills. No species page names the other four ecosystems without a listed species (Flooded Grassland, Montane Forest (Boreal), Rocky Peaks, Saltmarsh), so no release depends on them; what they are for beyond the Ecosystem Rating is not stated.
_source: Wikily ecosystem pages, https://wikily.gg/planet-zoo-2/ecosystems/, compared with the Wikily species pages in `species_release.md`, read 2026-12-24 · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:community-wiki]`

## Role-fill lists (who can fill each Flourishing role)

Wikily publishes one list per role, identical on every ecosystem page that uses the role. The list is global (it is not filtered to a reserve): to know who can fill a role in a given reserve, intersect it with that reserve's releasable list in `reserve_releases.md`.

| Role | Species that fill it |
|---|---|
| Low Browsers | Black Rhinoceros, Cape Buffalo, North Sulawesi Babirusa, Red Deer, Sable Antelope |
| High Browsers | African Savannah Elephant, Asian Elephant, Eurasian Brown Bear, Masai Giraffe, Reticulated Giraffe |
| Grazers | Black Wildebeest, Blue Wildebeest, Common Hippopotamus, Common Ostrich, European Bison, Malayan Tapir, Mountain Hare, Nyala, Plains Zebra, Springbok, Thomson's Gazelle, Wild Boar |
| Terrestrial Seed Dispersers | African Savannah Elephant, Asian Elephant, Binturong, Black Rhinoceros, Black Wildebeest, Blue Wildebeest, Cape Buffalo, Common Ostrich, Eurasian Brown Bear, European Bison, Gemsbok, Malayan Tapir, Masai Giraffe, Mountain Hare, Nyala, Plains Zebra, Red Deer, Reticulated Giraffe, Sable Antelope, Siamang, Springbok, Sumatran Orangutan, Sun Bear |
| Terrestrial Spore Dispersers | Common Warthog, Wild Boar |
| Terrestrial Pollinators | Binturong, Eurasian Brown Bear, Red Deer, Sumatran Orangutan |
| Terrestrial Foragers | Aardvark, African Savannah Elephant, Asian Elephant, Binturong, Eurasian Beaver, Siamang, Sumatran Orangutan |
| Soil Rooters | Aardvark, Common Warthog, Meerkat, North Sulawesi Babirusa, Sun Bear, Sunda Pangolin, Wild Boar |
| Scavengers | Golden Eagle, Nile Monitor, Secretarybird, Spotted Hyena, White-Backed Vulture, White-Tailed Sea-Eagle |
| Aerial Foragers | Eurasian Bittern, Golden Eagle, Great Hornbill, Long-Eared Owl, White-Backed Vulture, White-Tailed Sea-Eagle |
| Aerial Seed Dispersers | Great Hornbill, Greater Flamingo, Long-Tailed Parakeet |
| Wetland Engineers | Asian Small-Clawed Otter, Common Hippopotamus, Eurasian Beaver |
| Underwater Grazers | Blunthead Cichlid, Common Rudd, Giant Gourami |

_source: doctor Branch C 2026-10-19 [Flourishing-requirement tables on https://wikily.gg/planet-zoo-2/ecosystems/ pages (dense-forest, fen-wetland, forest-swamp, grassland-tropical, lowland-rainforest, mixed-lowland-forest, montane-rainforest, open-canopy-forest, pastures, peatland, sandy-plain, savannah, lake-taiga)] · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:community-wiki]`

Roles that exist on species pages but whose fill lists were not read: Medium Prey (14 species per Wikily's release-group filter), Small Prey (9), Predators (17), Large Prey (2), Aerial Pollinators (1), Medium Underwater Prey (1), Small Underwater Prey (1), Underwater Predators (3). These are what predators' "Species Roles Required: Medium Prey / Small Prey" needs; which species fill them is `unknown` here. Seen so far: Aardvark fills Small Prey; Lion, African Leopard, African Wild Dog, Spotted Hyena, Grey Wolf, Eurasian Lynx, Sumatran Tiger and Eurasian Brown Bear fill Predators.
_source: doctor Branch C 2026-10-19 [https://wikily.gg/planet-zoo-2/release-groups (role filter counts); species pages named in the next section] · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:community-wiki]`

## Species release requirements (the dependency data)

A species page lists "Ecosystems Required" as one or more rows. Observed forms: a plain ecosystem ("Moorland"), "Either X or Y", and "Flourishing X" (the ecosystem must be Flourishing, not just Established). Separate rows are separate requirements. A row may also require a role to be filled by earlier releases ("Species Roles Required: Medium Prey"). Nine species are shown here, with the roles they fill; every releasable species' rows are in `species_release.md`:

| Species | Ecosystems Required (verbatim) | Species Roles Required | Release unlock | Roles it fills once released |
|---|---|---|---|---|
| Aardvark | Either Savannah or Shrubland; also Nature Requirements: Burrows | none | Available without research | Small Prey, Soil Rooters, Terrestrial Foragers |
| Lion | Either Rocky Hills or Riverine; Flourishing Savannah | Medium Prey | Research level 3 | Predators |
| Eurasian Brown Bear | Moorland; Flourishing Lake | none listed | Research level 3 | High Browsers, Predators, Terrestrial Pollinators, Terrestrial Seed Dispersers |
| African Leopard | Either Wetland or Riverine; Flourishing Dense Forest | Medium Prey | Research level 3 | Predators |
| African Wild Dog | Savannah; Either Sandy Plain or Riverine | Medium Prey | Research level 3 | Predators |
| Spotted Hyena | Either Sandy Plain or Riverine | Medium Prey | Research level 3 | Predators, Scavengers |
| Grey Wolf | Either Flourishing Open Canopy Forest or Flourishing Mixed Lowland Forest | Medium Prey, Small Prey | Research level 3 | Predators |
| Eurasian Lynx | Mixed Lowland Forest; Montane Forest | Medium Prey | Research level 3 | Predators |
| Sumatran Tiger | Flourishing Lowland Rainforest | Medium Prey | Research level 3 | Predators |

_source: doctor Branch C 2026-10-19 [https://wikily.gg/planet-zoo-2/release-groups/aardvark; .../lion; .../eurasian-brown-bear; .../african-leopard; .../african-wild-dog; .../spotted-hyena; .../grey-wolf; .../eurasian-lynx; .../sumatran-tiger (all under https://wikily.gg/planet-zoo-2/release-groups/)] · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:community-wiki]`

The ecosystem-side lists in the biome tables match the species-side rows for every releasable species, apart from the three links named under the biome tables. So "species that list it" can be read as "species whose release requirements name it"; whether a species needs one or all of its ecosystems, and which of them Flourishing, is in `species_release.md`.
_source: Wikily ecosystem pages compared with the Wikily species pages in `species_release.md`, read 2026-12-24 · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:community-wiki]`

> **Cross-system dependency** -- see `../dependencies.md` DEP-016: a reserve takes a Release Group only while that species' release requirements are met.

> **Cross-system dependency** -- see `../dependencies.md` DEP-023: a species' release groups unlock at a research level.

> **Cross-system dependency** -- see `../dependencies.md` DEP-027.

### Dependencies between ecosystems

These chains are stated by the data above (not derived orderings):
- **Flourishing Savannah** (roles Scavengers, Low Browsers, Terrestrial Seed Dispersers) is required by the Lion. The role fillers come from other ecosystems: Scavengers are Golden Eagle, Nile Monitor, Secretarybird, Spotted Hyena, White-Backed Vulture, White-Tailed Sea-Eagle (Nile Monitor lists Riverine, Swamp or Wetland; Secretarybird lists Grassland; White-Backed Vulture lists Savannah; Spotted Hyena lists Sandy Plain or Riverine); Low Browsers are Black Rhinoceros, Cape Buffalo, Sable Antelope and others (Dense Forest, Grassland, Savannah).
- **Flourishing Dense Forest** (High Browsers, Terrestrial Seed Dispersers) is required by the African Leopard; High Browsers are elephants, giraffes and the brown bear.
- **Flourishing Lowland Rainforest** (Low Browsers, Terrestrial Seed Dispersers, Terrestrial Pollinators) is required by the Sumatran Tiger. Terrestrial Pollinators are Binturong, Eurasian Brown Bear, Red Deer, Sumatran Orangutan; the Orangutan lists Peatland or Montane Rainforest, so a second ecosystem feeds the first.
- **Flourishing Open Canopy Forest or Mixed Lowland Forest** is required by the Grey Wolf (roles Low Browsers, Terrestrial Seed Dispersers, Terrestrial Spore Dispersers; the spore dispersers are only Common Warthog and Wild Boar).
- **Flourishing Lake** is required by the Eurasian Brown Bear (alongside Moorland). The lake variant roles are Wetland Engineers (Asian Small-Clawed Otter, Common Hippopotamus, Eurasian Beaver) and Underwater Grazers (Blunthead Cichlid, Common Rudd, Giant Gourami). The page names "Flourishing Lake" without a variant; the bear's ecosystem list shows Lake (Taiga).
- **Predator prerequisites:** every one of the eight predators read here needs a prey role filled first (Medium Prey; the Grey Wolf also Small Prey); the Cheetah, read later, is in `species_requirements.md`.
- Wikily's pages do not state a "needs a neighbouring ecosystem established" rule; the only cross-ecosystem links found are the species-mediated ones above.
_source: doctor Branch C 2026-10-19 [Wikily ecosystem and release-group pages listed above; https://primagames.com/gaming/planet-zoo-2-flourishing-ecosystem (Flourishing is required for certain Release Groups)] · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Single source -- verify · class:community-wiki]`

## Reserve to biome (chapter 1-3 reserves, tier 1)

The four chapter 1-3 reserves sit in these biomes: Great Rift Valley Reserve = Grassland; Scottish Highlands = Taiga; Sweden Reserve = Taiga; Sumatra Reserve = Tropical. The Sweden Career level page also states Biome Taiga. Which of a biome's ecosystems are paintable in a given reserve is not stated; the tables below assume all ecosystems of the reserve's biome are available.
_source: doctor Branch C 2026-10-19 [https://games.gg/planet-zoo-2/guides/planet-zoo-2-all-wildlife-reserves-and-releasable-animals/ (biome per reserve); https://wikily.gg/planet-zoo-2/career/sweden-reserve (Sweden: Taiga)] · capture: web_fetch (games.gg) / browser_fetch (Wikily) · confidence: medium · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: progression_ `[Single source -- verify · class:editorial-en]`

The reserve-to-ecosystem availability is an inference through the biome.
_source: model analysis, doctor Branch C 2026-10-19 [games.gg biome per reserve; Wikily biome per ecosystem] · capture: browser_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: progression_ `[Hypothesis -- unverified]`

Setup orders use one number per ecosystem: "rows" = nature-object rows plus one for each extra (water, elevation). Grassland biome: Watering Hole 1; Grassland 2; Riverine 3; Dense Forest 4; Savannah 5; Shrubland 5; Swamp 5. Taiga: Lake (Taiga) 2; Moorland 3; Mixed Lowland Forest 6; Montane Forest 7. Tropical: Grassland (Tropical) 1; River 2; Peatland 2; Limestone Hills 3; Forest Swamp 4; Montane Rainforest 6; Lowland Rainforest 7. Temperate: Pastures 2; Lowland Marsh 4; Closed Canopy Forest 5; Lake (Temperate) 6; Open Canopy Forest 6; Fen Wetland 6 (counted from the tables above).

### Rules used for every suggested order (the guide's reasoning, not a quoted guide)

1. Establish an ecosystem only if some species on the reserve's releasable list needs it, and choose the smallest set that satisfies every row of every species' release requirements ("Either X or Y" is satisfied by one of the two; separate rows are all needed).
2. Simplest first: among the ecosystems still to set up, establish the one with the fewest rows first; ties go to the ecosystem that is a Flourishing prerequisite, then to the one releasing more species.
3. Release each species as soon as all its rows are met.
4. Prerequisites first: before a species with a "Flourishing X" row, X is established and its roles are filled by earlier releases (roles read from the role-fill lists, restricted to the reserve's own list).
5. Predators late: a species with a prey-role requirement is released after the herbivore waves, and a species that needs the Predators role comes after the predators. Which species supply Medium Prey and Small Prey was not read, so that role is assumed to be satisfied by the herbivore waves (unverified).
_source: model analysis 2026-12-25 [rules applied to the tables in this file and in `species_release.md`; no source states an order] · capture: derived · confidence: low · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: progression_ `[Derived -- from requirements in this guide; no source states an order]`

### Great Rift Valley Reserve (Grassland biome)

Releasable list (27 per `reserve_releases.md`): Aardvark, African Leopard, African Savannah Elephant, African Tigerfish, African Wild Dog, Black Rhinoceros, Black Wildebeest, Blue Wildebeest, Blunthead Cichlid, Cape Buffalo, Common Hippopotamus, Common Warthog, Gemsbok, Greater Flamingo, Lion, Masai Giraffe, Meerkat, Nile Monitor, Nyala, Plains Zebra, Reticulated Giraffe, Sable Antelope, Secretarybird, Shoebill, Spotted Hyena, Springbok, White-Backed Vulture. Each of the 27 appears in at least one Grassland-biome ecosystem's "species that list it".
_source: doctor Branch C 2026-10-19 [reserve list from https://insider-gaming.com/planet-zoo-2-wildlife-reserves-releasable-animals/ via `reserve_releases.md`; https://games.gg/planet-zoo-2/guides/planet-zoo-2-all-wildlife-reserves-and-releasable-animals/ lists 26 without a 27th named; ecosystem listings from the Wikily pages above] · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Contradicted across sources -- see notes]`

Count conflict: games.gg's list for this reserve has 26 names (its own summary table says 27) and includes Meerkat; the insider-gaming list used in `reserve_releases.md` has 27. Treated as 27 here; the species-level mapping above is unaffected. The Cheetah, added in Update 1.0.13, is on neither list; Wikily's Cheetah page names this reserve as suitable.
_source: doctor Branch C 2026-10-19 [https://games.gg/planet-zoo-2/guides/planet-zoo-2-all-wildlife-reserves-and-releasable-animals/; https://insider-gaming.com/planet-zoo-2-wildlife-reserves-releasable-animals/]; Wikily species pages via `species_release.md`, read 2026-12-24 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Contradicted across sources -- see notes]`

Smallest ecosystem set for the whole list: **Watering Hole, Grassland, Riverine, Dense Forest, Savannah, Swamp** (6). The Plains Zebra needs Watering Hole as well as Grassland. Riverine is the one water ecosystem that serves the Lion, Spotted Hyena, African Wild Dog, African Leopard, Greater Flamingo, Nile Monitor and African Savannah Elephant together. Swamp alone serves African Tigerfish, Blunthead Cichlid, Common Hippopotamus and Shoebill; Dense Forest alone serves Cape Buffalo, both giraffes and Nyala; Savannah alone serves Gemsbok and Meerkat. Four of the six must also be Flourishing: Grassland (Sable Antelope), Dense Forest (African Leopard), Savannah (Lion, African Savannah Elephant) and Riverine (African Savannah Elephant).
_source: model analysis 2026-12-25 [ecosystem tables in this file; species rows in `species_release.md`] · capture: derived · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Derived -- from requirements in this guide; no source states an order]`

**Suggested setup order, Great Rift Valley Reserve** (confidence low):
1. Watering Hole (water area only). Nothing to release from it alone; the Plains Zebra and Greater Flamingo use it with a second ecosystem.
2. Grassland (2 rows). Release Black Rhinoceros, Black Wildebeest, Blue Wildebeest, Plains Zebra, Springbok, Common Warthog, Secretarybird.
3. Make Grassland Flourishing: Grazers (either wildebeest, Plains Zebra, Springbok) and Soil Rooters (Common Warthog).
4. Riverine (3 rows). Release Greater Flamingo.
5. Dense Forest (4 rows). Release Cape Buffalo, Masai Giraffe, Reticulated Giraffe, Nyala.
6. Make Dense Forest Flourishing: High Browsers (either giraffe) and Terrestrial Seed Dispersers (Cape Buffalo, Nyala and others).
7. Savannah (5 rows, Flourishing prerequisite for the Lion and the elephant, so it goes before Swamp on the tie). Release Aardvark, Gemsbok, Meerkat, Sable Antelope.
8. Make Savannah Flourishing: Scavengers (Secretarybird), Low Browsers (Black Rhinoceros, Cape Buffalo, Sable Antelope) and Terrestrial Seed Dispersers (many already released).
9. Swamp (5 rows). Release Common Hippopotamus, African Tigerfish, Blunthead Cichlid, Shoebill.
10. Make Riverine Flourishing: Wetland Engineers (Common Hippopotamus) and Underwater Grazers (Blunthead Cichlid).
11. African Savannah Elephant (Flourishing Savannah plus Flourishing Riverine).
12. Predators: Spotted Hyena (Riverine), African Wild Dog (Savannah plus Riverine), Lion (Flourishing Savannah plus Riverine), African Leopard (Flourishing Dense Forest plus Riverine). All need Medium Prey filled.
13. Release White-Backed Vulture, Nile Monitor (both need the Predators role filled, so they follow step 12).
_source: model analysis 2026-12-25 [rules 1-5 above applied to this reserve; species rows in `species_release.md`] · capture: derived · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ `[Derived -- from requirements in this guide; no source states an order]`

### Scottish Highlands (Taiga biome)

Releasable list (11): Brown Trout, Common Rudd, Eurasian Beaver, Eurasian Lynx, Golden Eagle, Grey Wolf, Long-Eared Owl, Mountain Hare, Red Deer, White-Tailed Sea-Eagle, Wild Boar. Golden Eagle may be Deluxe-only (see `roster.md`). Lake (Loch) is a Taiga ecosystem that can stand in for the lake for Brown Trout and Common Rudd only.
_source: doctor Branch C 2026-10-19 [reserve list via `reserve_releases.md` (insider-gaming); Wikily ecosystem pages]; Wikily species pages via `species_release.md`, read 2026-12-24 · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: progression_ `[Single source -- verify · class:community-wiki]`

Smallest ecosystem set: **Lake (Taiga), Moorland, Mixed Lowland Forest, Montane Forest** (4). Two of them must also be Flourishing: Lake (Taiga) for the Golden Eagle and the White-Tailed Sea-Eagle, Mixed Lowland Forest for the Grey Wolf. The Lynx needs Mixed Lowland Forest and Montane Forest.
_source: model analysis 2026-12-25 [ecosystem tables in this file; species rows in `species_release.md`] · capture: derived · confidence: low · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: progression_ `[Derived -- from requirements in this guide; no source states an order]`

**Suggested setup order, Scottish Highlands** (confidence low):
1. Lake (Taiga) (2 rows). Release Brown Trout, Common Rudd, Eurasian Beaver.
2. Make Lake (Taiga) Flourishing: Wetland Engineers (Eurasian Beaver) and Underwater Grazers (Common Rudd).
3. Release Golden Eagle, White-Tailed Sea-Eagle (both need Flourishing Lake).
4. Moorland (3 rows). Release Mountain Hare.
5. Mixed Lowland Forest (6 rows). Release Wild Boar, Red Deer, Long-Eared Owl.
6. Make Mixed Lowland Forest Flourishing: Low Browsers (Red Deer), Terrestrial Seed Dispersers (Red Deer, Mountain Hare), Terrestrial Spore Dispersers (Wild Boar), all already released.
7. Grey Wolf (Flourishing Mixed Lowland Forest; Medium Prey and Small Prey filled).
8. Montane Forest (7 rows, elevation above 50m). Release Eurasian Lynx (also needs Mixed Lowland Forest and Medium Prey).
_source: model analysis 2026-12-25 [rules 1-5 above applied to this reserve; species rows in `species_release.md`] · capture: derived · confidence: low · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: progression_ `[Derived -- from requirements in this guide; no source states an order]`

### Sweden Reserve (Taiga biome)

Releasable list (12): the Scottish Highlands list plus Eurasian Brown Bear. The Sweden Career level objectives (Bronze) are Red Deer x1, Wild Boar x1 and Grey Wolf x1 released, and a Biodiversity Rating of 2.5 stars.
_source: doctor Branch C 2026-10-19 [reserve list via `reserve_releases.md`; https://wikily.gg/planet-zoo-2/career/sweden-reserve (Bronze objectives)] · capture: browser_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: progression_ `[Single source -- verify · class:community-wiki]`

Smallest ecosystem set: the same four as the Scottish Highlands; the Brown Bear adds no new ecosystem (Moorland plus Flourishing Lake). The Career Bronze releases (Red Deer, Wild Boar, Grey Wolf) are done after step 8.
_source: model analysis 2026-12-25 [ecosystem tables in this file; species rows in `species_release.md`; Career objectives from Wikily's Sweden page] · capture: derived · confidence: low · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: progression_ `[Derived -- from requirements in this guide; no source states an order]`

**Suggested setup order, Sweden Reserve** (confidence low):
1. Lake (Taiga) (2 rows). Release Brown Trout, Common Rudd, Eurasian Beaver.
2. Make Lake (Taiga) Flourishing: Wetland Engineers (Eurasian Beaver) and Underwater Grazers (Common Rudd).
3. Release Golden Eagle, White-Tailed Sea-Eagle (both need Flourishing Lake).
4. Moorland (3 rows). Release Mountain Hare.
5. Eurasian Brown Bear (Moorland plus Flourishing Lake; no prey role listed).
6. Mixed Lowland Forest (6 rows). Release Wild Boar, Red Deer, Long-Eared Owl.
7. Make Mixed Lowland Forest Flourishing: Low Browsers (Red Deer), Terrestrial Seed Dispersers (Red Deer, Mountain Hare), Terrestrial Spore Dispersers (Wild Boar), all already released.
8. Grey Wolf (Flourishing Mixed Lowland Forest; Medium Prey and Small Prey filled).
9. Montane Forest (7 rows, elevation above 50m). Release Eurasian Lynx (also needs Mixed Lowland Forest and Medium Prey).
_source: model analysis 2026-12-25 [rules 1-5 above applied to this reserve; species rows in `species_release.md`] · capture: derived · confidence: low · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: progression_ `[Derived -- from requirements in this guide; no source states an order]`

### Sumatra Reserve (Tropical biome)

Releasable list (15): Asian Elephant, Asian Small-Clawed Otter, Binturong, Clown Loach, Giant Gourami, Great Hornbill, Long-Tailed Parakeet, Malayan Tapir, North Sulawesi Babirusa, Saltwater Crocodile, Siamang, Sumatran Orangutan, Sumatran Tiger, Sun Bear, Sunda Pangolin.
_source: doctor Branch C 2026-10-19 [reserve list via `reserve_releases.md` (insider-gaming); https://games.gg/planet-zoo-2/guides/planet-zoo-2-all-wildlife-reserves-and-releasable-animals/ gives the same 15] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: progression_ `[Corroborated: 2 sources, 1 language -- below 5-source floor]`

Smallest ecosystem set: **all seven Tropical ecosystems**. The Asian Elephant needs Flourishing Grassland and Flourishing Forest Swamp; the Asian Small-Clawed Otter needs River and Peatland; the Sumatran Orangutan needs Peatland and Flourishing Montane Rainforest; the Siamang needs both rainforests; the Sun Bear and Sunda Pangolin need Lowland Rainforest and Limestone Hills. Five must also be Flourishing: Grassland (Tropical) and Forest Swamp (elephant), Forest Swamp and River (Saltwater Crocodile), Montane Rainforest (orangutan) and Lowland Rainforest (Sumatran Tiger).
_source: model analysis 2026-12-25 [ecosystem tables in this file; species rows in `species_release.md`] · capture: derived · confidence: low · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: progression_ `[Derived -- from requirements in this guide; no source states an order]`

**Suggested setup order, Sumatra Reserve** (confidence low):
1. Grassland (Tropical) (1 row). Nothing to release from it yet; the Asian Elephant needs it Flourishing.
2. River (2 rows, Flourishing prerequisite for the Saltwater Crocodile, so it goes before Peatland on the tie). Release Clown Loach, Giant Gourami.
3. Make River Flourishing: Underwater Grazers (Giant Gourami).
4. Peatland (2 rows). Release Asian Small-Clawed Otter.
5. Limestone Hills (3 rows). Nothing to release from it yet; the Sun Bear and Sunda Pangolin also need Lowland Rainforest.
6. Forest Swamp (4 rows). Release Long-Tailed Parakeet.
7. Montane Rainforest (6 rows, elevation above 95m). Release Great Hornbill.
8. Lowland Rainforest (7 rows, elevation below 70m). Release Binturong, Malayan Tapir, North Sulawesi Babirusa, Siamang, Sun Bear, Sunda Pangolin.
9. Make Montane Rainforest Flourishing: Aerial Seed Dispersers (Great Hornbill, Long-Tailed Parakeet), Soil Rooters (North Sulawesi Babirusa, Sun Bear, Sunda Pangolin), Aerial Foragers (Great Hornbill).
10. Sumatran Orangutan (Flourishing Montane Rainforest plus Peatland).
11. Make Grassland (Tropical) Flourishing: Grazers (Malayan Tapir), Soil Rooters (North Sulawesi Babirusa, Sun Bear, Sunda Pangolin), Terrestrial Foragers (Binturong, Siamang, Sumatran Orangutan).
12. Make Forest Swamp Flourishing: Low Browsers (North Sulawesi Babirusa), Wetland Engineers (Asian Small-Clawed Otter), Underwater Grazers (Giant Gourami).
13. Asian Elephant (Flourishing Grassland plus Flourishing Forest Swamp).
14. Make Lowland Rainforest Flourishing: Low Browsers (North Sulawesi Babirusa), Terrestrial Seed Dispersers (Binturong, Malayan Tapir, Siamang and others), Terrestrial Pollinators (Binturong, Sumatran Orangutan).
15. Predators: Saltwater Crocodile (Flourishing River plus Flourishing Forest Swamp), Sumatran Tiger (Flourishing Lowland Rainforest). Both need Medium Prey filled.
_source: model analysis 2026-12-25 [rules 1-5 above applied to this reserve; species rows in `species_release.md`] · capture: derived · confidence: low · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: progression_ `[Derived -- from requirements in this guide; no source states an order]`

## Chapter 4 reserves (late-game, puzzle-tier 2)

Tanzania Reserve is in the Grassland biome and Poland Reserve in the Temperate biome (games.gg). Their sections are tier 2 throughout.
_source: doctor Branch C 2026-10-19 [https://games.gg/planet-zoo-2/guides/planet-zoo-2-all-wildlife-reserves-and-releasable-animals/ (biome per reserve)] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ `[Single source -- verify · class:editorial-en]`

### Tanzania Reserve (Grassland biome; late-game, puzzle-tier 2)

Releasable list (28 per `reserve_releases.md`): the Great Rift Valley list minus Meerkat, plus Common Ostrich and Thomson's Gazelle. games.gg lists 27 names for this reserve (its own table says 29) and omits Meerkat as well. The Cheetah, added in Update 1.0.13, is on neither list; Wikily's Cheetah page names this reserve as suitable.
_source: doctor Branch C 2026-10-19 [reserve list via `reserve_releases.md` (insider-gaming); https://games.gg/planet-zoo-2/guides/planet-zoo-2-all-wildlife-reserves-and-releasable-animals/]; Wikily species pages via `species_release.md`, read 2026-12-24 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ `[Contradicted across sources -- see notes]`

Smallest ecosystem set: the same six as the Great Rift Valley plus **Shrubland** (7), because the Common Ostrich needs Shrubland as well as Savannah or Grassland. Thomson's Gazelle needs only Grassland.
_source: model analysis 2026-12-25 [ecosystem tables in this file; species rows in `species_release.md`] · capture: derived · confidence: low · enemy-tier: 0 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ `[Derived -- from requirements in this guide; no source states an order]`

**Suggested setup order, Tanzania Reserve** (confidence low):
1. Watering Hole (water area only). Nothing to release from it alone; the Plains Zebra and Greater Flamingo use it with a second ecosystem.
2. Grassland (2 rows). Release Black Rhinoceros, Black Wildebeest, Blue Wildebeest, Plains Zebra, Springbok, Thomson's Gazelle, Common Warthog, Secretarybird.
3. Make Grassland Flourishing: Grazers (either wildebeest, Plains Zebra, Springbok, Thomson's Gazelle) and Soil Rooters (Common Warthog).
4. Riverine (3 rows). Release Greater Flamingo.
5. Dense Forest (4 rows). Release Cape Buffalo, Masai Giraffe, Reticulated Giraffe, Nyala.
6. Make Dense Forest Flourishing: High Browsers (either giraffe) and Terrestrial Seed Dispersers (Cape Buffalo, Nyala and others).
7. Savannah (5 rows, Flourishing prerequisite for the Lion and the elephant, so it goes first of the three with 5 rows). Release Aardvark, Gemsbok, Sable Antelope.
8. Make Savannah Flourishing: Scavengers (Secretarybird), Low Browsers (Black Rhinoceros, Cape Buffalo, Sable Antelope) and Terrestrial Seed Dispersers (many already released).
9. Swamp (5 rows). Release Common Hippopotamus, African Tigerfish, Blunthead Cichlid, Shoebill.
10. Make Riverine Flourishing: Wetland Engineers (Common Hippopotamus) and Underwater Grazers (Blunthead Cichlid).
11. African Savannah Elephant (Flourishing Savannah plus Flourishing Riverine).
12. Shrubland (5 rows). Release Common Ostrich.
13. Predators: Spotted Hyena (Riverine), African Wild Dog (Savannah plus Riverine), Lion (Flourishing Savannah plus Riverine), African Leopard (Flourishing Dense Forest plus Riverine). All need Medium Prey filled.
14. Release White-Backed Vulture, Nile Monitor (both need the Predators role filled, so they follow step 13).
_source: model analysis 2026-12-25 [rules 1-5 above applied to this reserve; species rows in `species_release.md`] · capture: derived · confidence: low · enemy-tier: 0 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ `[Derived -- from requirements in this guide; no source states an order]`

### Poland Reserve (Temperate biome; late-game, puzzle-tier 2)

Releasable list (11 per `reserve_releases.md`): Brown Trout, Common Rudd, Eurasian Beaver, Eurasian Bittern, European Bison, Golden Eagle, Grey Wolf, Long-Eared Owl, Red Deer, White-Tailed Sea-Eagle, Wild Boar. games.gg lists 10 (no Eurasian Bittern) while its own table says 11, and states that taiga-only species such as the Eurasian Lynx and Mountain Hare cannot be released here.
_source: doctor Branch C 2026-10-19 [reserve list via `reserve_releases.md` (insider-gaming); https://games.gg/planet-zoo-2/guides/planet-zoo-2-all-wildlife-reserves-and-releasable-animals/] · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ `[Contradicted across sources -- see notes]`

Smallest ecosystem set: **all six Temperate ecosystems**. The Eurasian Bittern needs Fen Wetland and a Flourishing Lowland Marsh; the European Bison needs Pastures plus both canopy forests Flourishing; the Golden Eagle and White-Tailed Sea-Eagle need the lake Flourishing; the Grey Wolf needs Open Canopy Forest Flourishing. In this biome the Red Deer can only use Pastures and the Long-Eared Owl only Closed Canopy Forest (their other option is a Taiga forest).
_source: model analysis 2026-12-25 [ecosystem tables in this file; species rows in `species_release.md`] · capture: derived · confidence: low · enemy-tier: 0 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ `[Derived -- from requirements in this guide; no source states an order]`

> **Cross-system dependency** -- see `../dependencies.md` DEP-028: a Gold objective for Flourishing ecosystems rests on releases that fill the ecosystems' roles.

**Suggested setup order, Poland Reserve** (confidence low):
1. Pastures (2 rows). Release Red Deer.
2. Lowland Marsh (4 rows). Nothing to release from it yet; the Eurasian Bittern needs it Flourishing.
3. Closed Canopy Forest (5 rows). Release Long-Eared Owl.
4. Make Closed Canopy Forest Flourishing: Low Browsers and Terrestrial Seed Dispersers (Red Deer), Aerial Foragers (Long-Eared Owl).
5. Lake (Temperate) (6 rows; first of the three with 6 rows because the most animals depend on it). Release Brown Trout, Common Rudd, Eurasian Beaver.
6. Make Lake (Temperate) Flourishing: Underwater Grazers (Common Rudd).
7. Release Golden Eagle, White-Tailed Sea-Eagle (both need Flourishing Lake).
8. Make Lowland Marsh Flourishing: Wetland Engineers and Terrestrial Foragers (Eurasian Beaver fills both).
9. Open Canopy Forest (6 rows). Release Wild Boar.
10. Make Open Canopy Forest Flourishing: Low Browsers and Terrestrial Seed Dispersers (Red Deer), Terrestrial Spore Dispersers (Wild Boar), all already released.
11. European Bison (Pastures plus Flourishing Open Canopy Forest and Flourishing Closed Canopy Forest).
12. Fen Wetland (6 rows). Release Eurasian Bittern (also needs Flourishing Lowland Marsh).
13. Grey Wolf last (Flourishing Open Canopy Forest; Medium Prey and Small Prey filled).
_source: model analysis 2026-12-25 [rules 1-5 above applied to this reserve; species rows in `species_release.md`] · capture: derived · confidence: low · enemy-tier: 0 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ `[Derived -- from requirements in this guide; no source states an order]`

That order makes four ecosystems Flourishing. The animals it releases also fill the roles of the other two: Pastures (Grazers: European Bison or Wild Boar; Terrestrial Pollinators: Red Deer) and Fen Wetland (Soil Rooters: Wild Boar; Wetland Engineers: Eurasian Beaver).
_source: model analysis 2026-12-25 [role-fill lists in this file] · capture: derived · confidence: low · enemy-tier: 0 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ `[Derived -- from requirements in this guide; no source states an order]`

## Gaps (not read)

- Which species fill the Medium Prey and Small Prey roles.
- Per-reserve ecosystem availability (only the biome is sourced).
- Starting condition of each reserve's ecosystems (the guide has no source saying whether any ecosystem comes pre-established).
- Size (area) requirements: the game shows an area requirement ("Too Small") but no source read gave numbers.

## Fill template -- player screenshots (reader or builder session: transcribe here)

Use this section when a player who owns the game gives you screenshots. It is the only place player screenshots are typed in; the Reserve ecosystem planner (`../artifacts/reserve_ecosystems.html`) reads these tables when `../artifacts/extract_ecosystems.py` and then `../artifacts/build_ecosystems.py` are run, and the matching "Not documented yet" notes on the page close. Nothing above this heading is edited to fill a gap.

**Which screens to ask the player for** (one capture per item; a capture of the whole game window is fine):
1. **A reserve's Ecosystems panel** (the Ecosystem Brush list): which ecosystems that reserve lets you paint, which are already Established when the reserve opens, and, with one ecosystem selected, its Area requirement. Fills Table A1 or A2.
2. **A species' Release Group requirements screen** (select the species in the reserve's Release Groups list): the Ecosystems Required rows (note "Either ... or ...", "Flourishing ..."), Species Roles Required, the research unlock, and the roles it fills once released. Fills Table B.
3. **A prey animal's Release Group screen with its Roles shown**, to learn who fills Medium Prey and Small Prey. Fills Table C.

**What to record.** Copy words as the game shows them. Ecosystem names must match the names in the biome tables above exactly. Put the capture date in the last column of every row. If a screenshot contradicts a row above, keep both: add the player row here and note the conflict in the changelog; do not edit the older row.

**Claim-format metadata.** Under each table that has rows, add one line in this shape (set the date; the puzzle-tier is 1 for Table A1, 2 for Table A2, 0 for Tables B and C):

```
_source: player screenshot 2026-11-02 · capture: manual_paste · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none
```

Example rows (do not copy; they are placeholders):

```
Table A1: | <Reserve name> | Grassland, Riverine, Savannah | Grassland | Savannah: 2,400 m2 | 2026-11-02 |
Table B:  | <Species> | Either Savannah or Shrubland | none | Available without research | Small Prey, Soil Rooters | 2026-11-02 |
Table C:  | Medium Prey | <Species>, <Species> | 2026-11-02 |
```

### Table A1 -- Reserve ecosystems panel, chapter 1-3 reserves (puzzle-tier 1)

| Reserve | Ecosystems offered | Already Established at start | Area requirements seen (Ecosystem: size; ...) | Shot date |
|---|---|---|---|---|

### Table A2 -- Reserve ecosystems panel, chapter 4 reserves (puzzle-tier 2)

| Reserve | Ecosystems offered | Already Established at start | Area requirements seen (Ecosystem: size; ...) | Shot date |
|---|---|---|---|---|

### Table B -- Species release-group requirements (puzzle-tier 0)

| Species | Ecosystems Required (verbatim) | Species Roles Required | Release unlock | Roles it fills once released | Shot date |
|---|---|---|---|---|---|

### Table C -- Role fill lists (puzzle-tier 0)

| Role | Species that fill it | Shot date |
|---|---|---|
