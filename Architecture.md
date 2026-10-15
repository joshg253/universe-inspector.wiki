# Architecture

## Layers

```
src/core/      pure simulation: no DOM, no theme words (`resources.ts`: planet water, soil, timber, stone, and what a site has near it)
  rng.ts       seeded RNG and stateless value noise
  generate.ts  seed + path -> universe / system / body / site / record
  town.ts      district layout: streets, plaza, river, buildings
  life.ts      births, deaths, aging, moving house: a pure function of (seed, path, week)
  sim.ts       the tick loop and per-tick view state
  deltas.ts    the only stored state
src/packs/     content packs: vocabulary, names, palettes, default feature sets
src/worker/    generation and ticks off the main thread
src/ui/        window shell and skins (win.css), canvas map, charts
```

## Rules that keep it sound

- **Paths address everything.** `s3/b2/t5/d17/p1` is system 3, body 2, site 5, dwelling 17, person 1; the empty path
  is the universe. Every object is a pure function of `(seed, path)`, generated only when you look at it.
- **Only changes are stored.** `DeltaStore` holds the "inspected" flag and nothing else; seed + deltas reproduces
  your universe. Everything else is regenerated.
- **Core never says "planet" or "elf".** It emits ids (`temperate`, `home`, `birth`) and name keys (numbers). A
  content pack turns them into words, so one seed renders as sci-fi or fantasy.
- **Skin, pack and feature sets are three separate things.** A skin is window chrome (CSS), a pack is content
  theme, features are optional layers.
- **No `Math.random()` in core, and no rng inside a `sort` comparator.** Engines call comparators in different
  orders, so the same seed would give different towns in Node and in the browser. The selftest catches this.
- **The sim only knows ticks.** Wall-clock time never reaches `core/`.

## Testing

`npm test` runs `scripts/selftest.ts` with no browser: determinism, every level generates, packs rename without
regenerating, the universe level, town layout independent of sort order, and the life model (jump equals step,
late equals watched, kin rules, moves, series, records).

## Where to change what

| To add | Do this |
|---|---|
| A content pack | copy `src/packs/fantasy.ts`, change words, names, palette; register in `src/packs/index.ts` |
| A skin | a `.skin-xyz` block in `src/ui/win.css`; list it in `SKINS` in `src/ui/app.ts` |
| A generated field | add it in `genRecord`; give it a `field.<label>` word in `src/packs/base.ts` |
| A zoom level | a path segment letter, a `gen*` function, a view type, and a draw function in `map.ts` |
| A chart | a `charts` entry on the record; `src/ui/chart.ts` draws it |
