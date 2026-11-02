# Simulation

## Time

The sim only knows **ticks**; one tick is one hour. The speed buttons just run more ticks per real second, so a
seeded run is identical at any speed. Planets orbit and rotate from the tick; settlements have day and night and
lit windows from the tick.

## Towns

A settlement district starts as a 64x64 grid (it widens, see below), generated from the seed and the settlement's size. The size picks the layout; the
population shown is the people the district holds, the same number on the planet list, the record and the map:

| Style | Typical size | Shape |
|---|---|---|
| Crossroads village | small | a crossroads and a few lanes |
| Organic | small to large | a meandering main road with lanes growing off it |
| Street grid | medium to large | avenues and streets at irregular spacing |
| Ring and spoke | medium to large | rings around the hall, spokes out from it |

Every district has a plaza and hall at the centre. A district with fresh water nearby (a lake or river on the planet map) often has a river, and roads cross it as
bridges. Nearly all of the district is divided into plots, drawn as faint dashed edges: tiny downtown, larger toward the edge, huge in
the country. A building stands in each of most town plots, and a few huge plots hold a farmstead (none where there is no soil). Beside the homes and shops, workplaces follow what lies around the town: a mill with timber, a quarry with stone, a dock with fish. Each settlement also has an age (named by the pack: Stone, Bronze, Iron... in the Medieval pack) that rises once the town has the people, shops and workplaces for it, and has built several new buildings in its current age (some stall); mills and quarries are built from the second age, docks from the third, works from the fourth. Poor land (little soil, fish and fresh water) slows births, arrivals and new building. Some plots are cleared
and built on only years later, so a town fills in over centuries. Some plots stay in reserve and are built when the town's homes are full and cannot grow, so a thriving town can fill all its ground. A town that has used all its ground builds homes of its own on open ground (with a door and a footpath to the nearest street) and, with none left, widens its grid by 6 cells on every side, up to 160: the new ground gets irregular streets joined to the old ones (a bridge only where a river cuts them off), green patches, and the river carries on. Towns stop adding homes while more than 60% stand empty.
A place can also decline (its land gives out): no new households, fewer births, empty homes fall into ruin, and a plague year can take a third of the people. Some districts die out entirely. Every building has an entrance (a light mark on the
edge that faces the plaza or a street); a building with no street beside it gets a footpath, a lighter track, to the
nearest street, across the river on a bridge if it must (a building nothing can reach is not built). The style comes from the seed; skins and packs only change how it looks.

![A ring-and-spoke town with a river](images/05-town-radial.png)

## People

People are generated from the seed, then live from the tick:

- **Aging:** age follows the tick (one year is 8,760 ticks).
- **Births:** a woman aged 18 to 49 and an eligible man (18 to 70, not a recorded relative) in the same building.
  Fertility varies per person, births are spaced 9 to 25 months apart, and about 2% are twins.
- **Deaths:** a chance that rises with age, scaled by each person's frailty. Infants are at extra risk, and about 6%
  of years are epidemic or famine years.
- **Moving out:** 18 to 30 year olds leave the family home, preferring a household with someone they could pair
  with. Nobody leaves behind their own children under 18. Partners sometimes move in from outside the district.
- **New households:** young couples found a household in a vacant home, and now and then a household (a single adult,
  a couple, or a couple with children) arrives from outside and takes one. The more homes stand empty, the likelier
  it is, and a district that has outgrown its starting population (or what its farms feed, if more) births and receives fewer, so a district settles
  near that size instead of emptying out or running away.
- **Room:** a building holds at most 2 people plus one per two cells of footprint (3 for a small shed up to 10),
  and that limits births, moves and arriving households. A full home pushes its grown children out faster, and a
  home that stays full for a year (about one in seven ever does) takes one more cell of free ground beside it (never road, water, the plaza,
  or touching another building), up to 16 cells, so the map shows a few homes growing, never into L or S shapes (a home that has grown finishes the notches in its
  outline and keeps at least 3/4 of its bounding box). The record shows "Room for".
- **Starting households:** at tick 0 a home holds a household, not random strangers: a couple with children, a single
  parent, an older parent with grown children, a step-parent family, three generations, or housemates. Parents are only recorded when they
  live in the same home (nobody has ancestors from before tick 0), and each was an adult when their children were
  born. The residents list shows each couple with their children indented beneath them (the other parent is marked +, and the
  family name is left off when it is the household's).
- **Identity:** a person's path is the dwelling they started in, so moving house never breaks a link to them.

Districts are **folded forward** when you look at them: the first time you open one at tick 100,000 it is
simulated week by week from tick 0 (a few milliseconds), then advanced live while you watch. Looking late gives
exactly the same world as watching all along, and the same seed gives the same world in any browser.

![A person with parents, children and a home](images/07-person-record.png)

## Not simulated yet

People moving between settlements, buildings and settlements appearing over time, an economy, and anything outside
the district you are watching beyond its random events. See `ROADMAP.md`.
