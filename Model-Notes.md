# Model notes

Where each rule in the simulation comes from, and what was simplified. A rule is either **sourced** (a published
model it follows, named in the "Source" column), an **observation** (something we saw in real life or in games and
chose to keep), or a **stand-in** (a placeholder with a tuned constant that should be replaced). When a rule changes,
this page changes with it. Sources are named from memory; check them before quoting.

## People (`core/life.ts`)

| Rule | Value | Kind | Source or note |
|---|---|---|---|
| Mortality by age | `(0.001 + infant 0.03 + 1.2e-7 * age^3) / 52` per week, times frailty 0.4 to 1.6 | stand-in | Gompertz-Makeham shape (a constant plus an age-growing term); a cubic here instead of an exponential, no life table fitted |
| Epidemic and famine years | about 6% of years, deaths x3, births x0.7 | observation | Pre-modern mortality came in crisis years, not a smooth rate |
| Birth rate | 0.12 per fertile woman per year, 0.4 to 1.8x her own fertility, about 1 in 12 infertile | stand-in | Natural-fertility schedules (Hutterite-type upper bounds are much higher; tuned so districts stay level) |
| Fertile window | women 18 to 49, men 18 to 70 | observation | Hard cutoffs instead of a fertility curve |
| Birth spacing | rest 9 to 25 months, twins about 2% | observation | Roughly natural birth intervals; twin rate close to real |
| Leaving home | 18 to 30, 0.5 per year; prefer a home with someone they could pair with (80%) | observation | Young adults leave the parental home; Lee-style "choose where there is a match" |
| New households | 60% of leavers found one with a peer under 35 in a vacant home | stand-in | |
| Arriving households | 0.012 per vacant home per year, single, couple, or couple with 1 to 3 children | stand-in | Crowding feedback keeps a district near its starting size |
| Capacity of a building | `min(10, 2 + floor(area / 2))` people: 3 for a 2x1 up to 8 for a 4x3; births, moves and arrivals stop at it | stand-in | Floor-area-per-person standards (crowding is judged as people per room or per floor area); the constants are made up |
| Crowding pushes out | a grown child in a full home leaves 4x as fast | stand-in | Housing stress as a push factor in Lee's push-pull |
| Home extension | a home full for 13 weeks in a row gains one cell of free ground that touches it (not road, water, plaza, or beside any other building), up to 16 cells (where capacity tops out); the shape stays compact: a cell that would close an open cell in on three sides (by the home or another building) is never taken, a cell inside the home's bounding box (a notch) is taken first, otherwise the one that leaves the box most square; a home that has grown fills the notches of its outline at one cell per 4 weeks, full or not. Room is one place per two cells, so every second cell adds one | stand-in | Incremental self-build housing; no cost, no tenure yet |
| Settlement population | the people its district holds at tick 0 (every home's and shop's residents), then the living count; the generated size (10^1.6 to 10^3.9) only picks the layout and the size label | stand-in | A district is a bounded sample (64x64 cells, at most 10 per building), so a settlement is as large as the people modeled in it |
| No kin pairing | no parent, child, or sibling as a pair | observation | Incest avoidance; only recorded kin are known |

## Households at tick 0 (`SiteLife.populate`)

| Shape | Share of homes with 2+ | Source or note |
|---|---|---|
| Couple, with or without children (20% of those with children are step-families) | about 70% | Laslett's "simple family household" |
| Single parent with children, or an older parent with grown children | about 20%; 5% of homes with 4+ people are three generations (a grandparent, their daughter and her children) | Laslett's "simple family" (one parent) and "extended" |
| Housemates, unrelated adults | about 10% | Laslett's "no family" |
| One person | by headcount | Laslett's "solitary" |

Parents are recorded only when they live in the same home (no ancestors before tick 0). Every parent was an adult
at each birth, and the mother under 50. Workplaces (works, mills, quarries, docks) and the hall have no residents; shops hold the keeper's household.

## Towns (`core/town.ts`)

| Rule | Note |
|---|---|
| Ages | six rungs (0 to 5), no skipping; a settlement starts at rung 0 or 1 (seed) and moves up once its needs stand: people, shops, workplaces and later works (12 people and a shop; 30, a shop and a workplace; 70, 2 shops, 2 workplaces; 130, 3 shops, 3 workplaces, a works; 220, 4 shops, 4 workplaces, 2 works), plus 6 to 8 buildings finished during the current rung itself (what stood at tick 0 counts for the start rung), not just older ones. Towns that never get them stall; few reach rung 5, since shops and works come only from the layout's reserve plots. Mills, quarries and farms are built from rung 1, docks and mines from 2, works and warehouses from 3 (a farm needs soil, a mine stone, a warehouse nothing): until then the plot is a reserve, then started at 4% a week; a town with more people than 40 plus 40 per standing farm starts a farm before any other waiting workplace. Stand-in: the thresholds; later a catalog of key buildings |
| Mills, quarries, docks, farms, mines, warehouses | weight timber, stone or fish level (0 to 3) x (2 + 5d), docks x (2 + 4d), farms soil x (2 + 3d), mines stone x (1 + 3d), warehouses 1 + 5d (no level needed), d = distance from the center as a share of the town radius; none where the level is 0. Stand-in: industry from the catchment's resources and trade |
| Farmsteads follow soil | number of farmsteads 3 + 0.9R scaled by 0.4 + 0.3 x soil level, none without soil. Stand-in: crop yield and land use by soil |
| Food | food = (0.5 soil + 0.3 fish + 0.2 x the larger of fresh water and 0.6 x salt water) / 3 (0..1); births, arriving households and new-build starts scale by 0.55 + 0.45 x food. Stand-in: carrying capacity from real crop and catch stocks |
| Shops near the centre, works toward the edge | Burgess-style zones, cheap version |
| Dense near the centre, gardens inside, fields outside | von Thunen-like land use by distance |
| Water | cells at or below sea level; a connected body of 90 or more cells is salt (sea), smaller ones are fresh (lakes); frozen worlds get liquid water too | stand-in | Closed basins, dead seas, rivers that change over time |
| Where towns start | a first town needs fresh water within 1 cell, or the sea within 1 and a fresh source within 8 (stand-in for a road to one), then is accepted with chance 0.12 + 0.22 x water level (fresh, or 0.8 x salt) + 0.1 x soil + 0.05 x timber + 0.03 x stone (levels 0 to 3), so dry and barren bodies have no towns; the 5-cell surroundings still feed its resource levels | stand-in | Wells and aquifers; towns farther from water arriving later as expansions |
| District river | chance by fresh water within 5 cells: none 0 (0.15 if only coast), scarce 0.35, fair 0.6, plentiful 0.85 | stand-in | Tie it to the planet's rivers |
| Four street styles from the seed | Observation; no model behind the choice |
| Plots | nearly all the ground is divided at tick 0 in aligned blocks that grow with distance from the center (3x3 near it, then 4x3, 5x4, 8x6, and 14x10 in the country; about 9% is left over where bands meet or in slivers under 2 cells); a plot inside the town (to R + 2) gets a building with chance `density x (1.05 - 0.5 x d/R)` (at least 0.12), half of the rest are cleared and built on later, 70% of what is left is held in reserve (built when homes are full and cannot grow, see below); an in-town plot of 20 cells or more is split in two first, and the half farther from the center is a reserve; outside the town, plots within 2.2R are cut in halves down to under 20 cells and are reserves too, up to 170 buildings in a district, and a third of the built ones too (a week from an exponential, mean about 140 years, from the second year; a household arrives in the week the home is finished, a shop's keeper likewise); the nearest big plots (30 cells or more) outside the town hold a farmstead at chance 0.3 each, up to 3 + 0.9R, 2 to 5 residents; the building stands in the plot's corner nearest the center; plots never overlap, and a home grows only inside its plot. Stand-in: Burgess-style density gradient, land divided before it is built; no ownership or cost yet |
| Buildings on need | a reserve plot is started when full homes that cannot grow any more outnumber buildings under construction: chance 0.3 per year per such home, nearest plot first (a home before any other kind), finished 20 to 51 weeks later, a household arrives with it (after the homes, an ungated kind such as a shop; gated workplaces follow the line above); the footpath of a reserve is carved at layout but not drawn until it stands | stand-in | Housing pressure as the trigger for new supply; no cost, labor or materials yet |
| Rivers | a few sources on the highest, wettest land (7 on temperate worlds, 2 arid, 3 frozen, none on barren or gas; at least 14 cells apart and 8 cells from water) follow a priority-flood drainage downhill to a lake, the sea or the map edge; a river that meets another ends at the confluence; every cell is fresh water in the water layer (and counts in a body's water share), so towns settle beside them but never on one | stand-in | Rainfall-based count, meanders, erosion and drying over time |
| Boat lanes | a settlement with water (salt or fresh: sea, lake, river) within 5 cells is a port (the nearest salt water if there is any in reach, else the nearest fresh); ports on one connected body of water are joined by a minimum spanning tree over the shortest water path (at most 90 cells, ties by index), and each port also gets a lane to the richest deep salt-water spot (8 or more deep cells in its 5x5) within 18 cells (none in fresh water); drawn once the settlement is at rung 2 (dock age) | stand-in | A dock actually standing, catch feeding food, trade, ships |
| Roads between settlements | a minimum spanning forest over a planet's settlements by straight distance (nearest first, ties by index), built only from links of at most 90 cells with a land route (8-neighbor, breadth-first) at most twice the straight distance, around water or over fresh water at most 3 cells wide in a row (a bridge; salt water never), so a road goes around a lake or over a stream but not across a sea; drawn as a straight link (a settlement with no such link has no road); drawn once both ends are at rung 2 or later | stand-in | Roads by trade, terrain cost and age (trail, road, highway) are not modeled yet; bridges are free and not age-gated (3 cells is arbitrary); the route is not drawn |
| Decline and ruin | about a quarter of districts go into decline from a year between 100 and 700: fortune (1 normal) halves every 25 to 85 years, scaling births and arriving households and raising deaths by (2 - fortune); a home empty for 8 years while fortune < 0.5, or a workplace or shop with nobody once fortune < 0.15, falls into ruin (about 4 years' wait on average); a ruin is cleared 20 to 50 years later, freeing its ground (see Decay) | stand-in | Resource depletion as a decline driver; not yet tied to a resource, soil or ore |
| Decay of buildings and streets | a home empty 10 years is derelict; a ruin is cleared after 20 + (0 to 30) years; once a year each road, plaza or track cell (a track to a lived-in outlying building wears in its middle) with no occupied building within 4 cells (a workplace or the hall counts while anyone lives in the district) adds idle time, and steps road -> track -> green (plaza -> road -> track -> green, track -> green) after a per-cell 10 to 40 years, each further step half as long again; an occupied building nearby resets it at once | stand-in | Condition per building, care of the household, blight between neighbors; roads between settlements do not decay yet; the footpath of a building not standing is not drawn and does not wear |
| Run-time growth | (off in the app until the view reads it) when no reserve plot is left a growing town appends a home on the open ground nearest the middle (2 or 3 by 2 or 3), finished 20 to 51 weeks on; with no open ground the grid grows 6 cells on every side, up to 160 cells a side | stand-in | 160 is arbitrary: memory is not the limit (160 x 160 is 25 KB), the dwelling count is; land and resources should bound it |
| Plague years | about 0.8% of years: deaths x80, births x0.2 (a third or more of the district) | stand-in | Pre-modern crisis mortality; the 6% epidemic years stay x3 |
| Every building has a street at its door | Stand-in for access: the door faces the plaza, else a road, else a track; a building with no street beside it gets the shortest run of free cells (at most 40, over land first, else a bridge) to the nearest street or track, drawn as a track (not a road; it may cross other plots' yards, and is carved at tick 0 even for a building finished later); one nothing can reach (rare) is not built, so later indexes in that district shift |

## Planets (`core/generate.ts`)

| Rule | Value | Kind | Source or note |
|---|---|---|---|
| Orbital period | `standard year x (orbit/50)^1.5 / sqrt(star mass)`; star mass dim 0.6, mid 1, bright 1.7 | sourced | Kepler's third law; orbit in map units, 50 around a mass-1 star is a year |
| Spin | 85% 10 to 40 h; 15% 120 to 3000 h; 8% retrograde; spin kept off the orbit period so the solar day is at most 8,444 h and there are at least 0.25 days per year | stand-in | Bounds are twice the solar system's extremes (Mercury: 4,222 h solar day, 0.5 days per year; Venus: 243-day retrograde spin). Rotation periods vary widely; no model behind the shares, and spins of other systems' planets are almost entirely unmeasured |
| Solar day | `1 / abs(1/spin - 1/period)` | sourced | Sunrise to sunrise from spin and orbit; can exceed the year |
| Orbits | circular and coplanar | stand-in | Eccentricity and inclination are planned |

## Not modeled yet (see `ROADMAP.md`)

Units per building, homelessness, ages and what gets built (Childe,
Service, Forrester-style stocks and flows), migration (Lee's push-pull, gravity), settlement sizes (Zipf rank-size,
Christaller), ownership, rent and eviction.
