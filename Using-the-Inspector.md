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
- Space pause/resume (at 1x), `.` step, Backspace zoom out, `i` inspect the selection.
- The zoom, inspect, step and speed buttons stay visible under every tab.
- Drag the splitter between the left panel and the map to resize; double-click it to reset.

## Panels

- **Status:** what is in view, with counts and the clock.
- **Results:** the record of the selection (or of the current view). Settlements and dwellings have charts of
  population over time; people link to their mother, father, children and home.
- **Record:** the event log (births, deaths, arrivals and other happenings in the system you watch).
- **Settings:** skin, content pack, and optional feature sets.

![A settlement record with population chart](images/06-settlement-record.png)

## Speeds

Speeds are sim hours per real second: **1x** (an hour/s), **24x** (a day/s), **168x** (a week/s), **720x**
(30 days/s), **8760x** (a year/s). Step always advances one tick (one hour).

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
