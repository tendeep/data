# Ten Deep — site data

Nightly data emitted by the Ten Deep ratings pipeline (`publish_site_data.py`)
for the Ten Deep websites. Free to use with credit to Ten Deep.

- `meta.json` — season, coverage date, game/team/player counts, generation time
- `teams.json` / `teams.csv` — all 365 Division I teams: as-played and
  full-strength ratings, Torvik comparison columns
- `players.json` / `players.csv` — player values (margin contribution per
  100 possessions, with possession counts)
- `gaps.json` — the full-strength gap stories (teams most affected by
  missed player time)
- `lineups.json` — each team's best and worst five-man lineups

The `women/` folder holds the same seven files for the women's edition
(363 Division I teams), emitted by the parallel women's pipeline
(`in-season-2026-27-wbb/`) with the identical method and fields.

Each daily build is tagged `build-YYYY-MM-DD-HHMM` (America/Chicago),
named for the time of that build's initial data gathering — the
`generated_at` stamp in `meta.json`. The same tag marks the matching
build of the test site.
