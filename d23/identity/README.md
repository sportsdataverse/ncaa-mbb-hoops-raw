# School identity sources, all divisions

Captured 2027-01-02, as the sources answered. Joined to NCAA school ids in a later step.

| file | source | rows |
|---|---|---|
| `espn_teams_mbb_2026.json.gz` | ESPN core API, men's 2025-26 team records: names, abbreviation, colors, logo links | 1,105 |
| `espn_teams_wbb_2026.json.gz` | the same for women | 1,394 |
| `ncaa_com_schools.json.gz` | `www.ncaa.com/json/schools`: slug, short and long name | 1,175 |

## Joined table

`d23_schools_mbb_2026.json.gz`: one row for each of the 706 D-II and D-III men's teams of 2025-26, keyed by the NCAA team id of that season.

- `color`: ESPN's where it has one, else NCAA.com's (`color_source`). ESPN's `000000` is a filler and is ignored. 16 schools have none.
- `espn_team_ids`: ESPN often lists one school under two ids; all are kept, the most complete first. 27 schools have none.
- `espn_logo`, `ncaa_com_logo`: links that answered with a picture on 2027-01-02. One school (JWU Charlotte) has neither.
- `espn_match`: how the ESPN record was found (`name`, `expanded`, `long name`, `alias`, `none`, `two schools`). Names only, so far: not yet
  checked against the nicknames on the schools' own NCAA team pages.
