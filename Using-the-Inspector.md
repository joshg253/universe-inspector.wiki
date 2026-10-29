# Using the inspector

## The levels

The universe is a field of star systems. Double-click a system to open it, a planet to see its surface, a
settlement to see its district, and a dwelling or person to open their record. Backspace (or Zoom out) goes up.

| | |
|---|---|
| ![Universe](images/01-universe.png) | ![System](images/02-system.png) |
| ![Planet](images/03-planet.png) | ![Town](images/04-town-grid.png) |

## Controls

- Click selects, double-click zooms in (or opens a record). Drag pans, wheel zooms. Click empty map to deselect;
  Results then describes the thing you are looking at.
- Space pause/resume (at the first speed), `.` step, Backspace zoom out, `i` inspect the selection, Left and Right
  select the previous or next item at this level (the picker at the top of Status does the same), Enter zooms in.
- **Year** and the slider under the speed buttons jump to any year (a long jump is chained and shown as "Jumping to year N" while the settlements catch up; Stop ends it where it has got to, and Go, Step and the run speeds wait), or scrub back and forward through what has run;
  going back refolds the district from the start, so it shows exactly what watching would have.
- Hovering a building, settlement, planet or system shows a card (a building: kind, size, residents, when it was built; a settlement: people and what lies around it; a planet: surface water; a system: star class and bodies). The structure list sorts
  by Name or State when you click a column header; the Record tab's event log can show one kind of event only. The seed,
  view and selection are kept in the address bar, so a reload or a shared link opens the same place (not the same time: use the Year field).
- A settlement's Results also show its age-and-sex pyramid. A person's Results show a **family tree** by generation (grandparents to grandchildren, siblings and the other parents of their children); click a box to go there.
- Under a graph, **Running average** draws the trailing average as a dashed line. The population graph also carries the average age (dotted, scale on the right).
- A district map has a color legend in its corner and a **By kind / By age / By occupancy** menu by the zoom buttons that recolors the buildings (also `&lens=age` or `&lens=fill` in the address). A planet map has the same menu with **Terrain / Water / Soil / Timber / Stone** (`&lens=water` and so on) and a tooltip for any cell. Towns only start within reach of water. Dashed lines on a planet map are roads joining settlements; they appear once both have reached the third rung of their ages (the Roads mark toggles them). Rivers are drawn in blue and are real fresh water (towns settle along them; the Rivers mark toggles the line). Dotted lines are boat lanes between coastal settlements and out to fishing grounds, shown once a settlement reaches the third rung (the Sea lanes mark).
- On a narrow screen (a phone) the map comes first, the controls below.
- The zoom, inspect, step and speed buttons stay visible under every tab.
- Drag the splitter between the left panel and the map to resize; double-click it to reset.

## Panels

- **Status:** what is in view, with counts and the clock.
- **Results:** the record of the selection (or of the current view). A settlement has graphs of population, dwellings,
  and births and deaths per year; a dwelling has its residents (a stat with a graph, shown underlined,
  switches the graph when you click it; the time axis has dashed marks at round days or years). Stats that rise and
  fall show their lowest and highest in parentheses, and births and deaths show the yearly rate (/yr); people link to their mother, father, children and home.
- **Record:** the event log (births, deaths, arrivals and other happenings in the system you watch).
- **Settings:** skin, content pack, and optional feature sets.

![A settlement record with population chart](images/06-settlement-record.png)

## Speeds

The speed buttons run the clock continuously. Each zoom level has its own five speeds, so an hour per second is not
shown across a universe where nothing would move; they all sit on one ladder (hour, day, week, month, year, then by
tens up to 10,000 years). `❚❚` pauses, the last button is **MAX**; hover a button for its exact rate.

| Level | `▶` | `▶▶` | `▶▶▶` | `▶▶▶▶` | MAX |
|---|---|---|---|---|---|
| Universe | 1 year | 10 years | 100 years | 1,000 years | 10,000 years |
| System | 1 week | 1 month | 1 year | 10 years | 100 years |
| Planet | 1 day | 1 week | 1 month | 1 year | 10 years |
| Settlement | 1 hour | 1 day | 1 week | 1 month | 1 year |

(all per real second). Step advances by the **Step size** chosen next to it: 1 hour, 1 day, 1 week, 1 month, 1 year, 10, 100 or 1,000 years. The size is
remembered per zoom level, starting at a year for the universe, a week for a system, a day for a planet and an hour for a
settlement. A long step jumps the
clock and folds the watched district's weeks (a century takes under a tenth of a second), so the people are exactly where
stepping tick by tick would leave them; only the per-hour background events of the skipped span are not generated.

## Start menu and New universe

The Start menu is on the taskbar, the top bar, or the system-menu box, depending on the skin. It has New
universe..., Settings and About. New universe hides the window and opens a dialog for the seed, content pack and
feature sets; Start restarts the simulation at tick 0. The seed is shown in the title bar and only changes here.

![The New Universe dialog](images/08-new-universe.png)

## State in the URL

Query parameters override saved settings, to share a state or take a screenshot of one:

```
?skin=amiga&pack=fantasy&seed=abc&view=s0/b2/t1&ticks=20000&sel=s0/b2/t1&tab=results
```

| Parameter | Meaning |
|---|---|
| `skin` | `amiga`, `mac`, `win31`, `win95`, `beos`, `win98`, `win2k`, `winxp`, `flat` |
| `pack` | content pack (`scifi`, `fantasy`) |
| `seed` | universe seed |
| `view` | path to show; empty is the universe |
| `ticks` | run the simulation this many ticks first |
| `sel`, `tab` | select a path and open a tab |
| `menu=1`, `dialog=new` | open the Start menu, or the New universe dialog |
