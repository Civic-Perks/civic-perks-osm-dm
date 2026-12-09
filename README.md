# Dominica — OpenStreetMap places and cities

The named places and the cities of **Dominica** (DM), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 1,763 places in 1 part(s) of this repository
- 805 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **0 cities**, **9 towns** and 796 smaller settlements, 805 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Berekua | town | 15.2400 | -61.3153 |
| Canefield | town | 15.3380 | -61.3886 |
| Colihaut | town | 15.4855 | -61.4625 |
| Mahaut | town | 15.3633 | -61.3974 |
| Pointe Michel | town | 15.2605 | -61.3767 |
| Portsmouth | town | 15.5759 | -61.4556 |
| Portsmouth | town | 15.5798 | -61.4558 |
| Roseau | town | 15.2992 | -61.3873 |
| Saint Joseph | town | 15.4063 | -61.4239 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
