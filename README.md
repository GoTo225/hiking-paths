# Hiking paths of the Alps

Paths of the Alps with their difficulty, and huts, shelters, water and bus stops, in small files for maps that work without a network.

**Not a promise that a path is safe or open.** Volunteers enter these data. A grade can be one step off, and a path without a grade is not an easy one.

## Files

- `index.json`: `date` of the data, `step` (0.25 degrees) and `fields`, the size of each file in bytes.
- `<x>_<y>.json.gz`: one field. Its south-west corner is at longitude `x * 0.25` and latitude `y * 0.25`.

They are served at `https://goto225.github.io/hiking-paths/`, for example [index.json](https://goto225.github.io/hiking-paths/index.json).

A field contains:

- `points`: `[kind, longitude, latitude, name, height in m or 0]`. The kinds are `hut`, `bivouac`, `shelter`, `water`, `spring` and `bus`. Nobody has checked if a spring is good to drink.
- `lines`: `[grade, visibility, ropes, closed, season, line]`

| Value | Meaning |
| --- | --- |
| grade | `sac_scale`: 0 strolling, 1 to 6 for T1 to T6, -1 not known |
| visibility | `trail_visibility`: 0 excellent to 5 none, -1 not known |
| ropes | empty, `+` for a rope, rungs or a ladder, or the grade of a via ferrata, `?` when it is not known |
| closed | 1 when people on foot may not use it |
| season | the condition as it stands in OpenStreetMap, or empty |

Numbers for places are in 0.00001 degrees. A line is `x, y` of the first point and then the step to each next one. A path that crosses the edge of a field is in both.

## What was changed

The area is 43.5 to 48.5° N and 5.5 to 16.5° E. Chosen from OpenStreetMap: all `path` and `via_ferrata`, and `footway`, `track` and `steps` with a grade, poor visibility, ropes, a closure or a season. Lines are thinned to 2 m. Fields with less than 20 km of paths of T2 or more are left out.

## Licence

© [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). This database is made available under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/), see `LICENSE`. Who uses it has to name OpenStreetMap and to keep changed databases under the same licence.
