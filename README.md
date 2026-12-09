# Sint Maarten (Dutch part) — OpenStreetMap places and cities

The named places and the cities of **Sint Maarten (Dutch part)** (SX), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 2,838 places in 1 part(s) of this repository
- 29 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **0 cities**, **2 towns** and 27 smaller settlements, 29 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Cul-de-Sac | town | 18.0333 | -63.0641 |
| Philipsburg | town | 18.0251 | -63.0483 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
