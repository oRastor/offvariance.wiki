The goal of this process is to get a data frame with match info and its metrics before the match started.

So, for every season we do these things:
- [Aggregate matches statistics](Matches-aggregation), results will be stored in `season-game-aggregations-{seasonId}.csv`
- [Aggregate season matches metrics](Season-matches-aggregation), results will be stored in `season-aggregations-{seasonId}.csv`
- merge season team metrics into one row (where home team metrics will be prefixed with `home_team_`, and away team metrics with `away_team_`). Results will be stored in `season-aggregations-{seasonId}.csv`

This operation is performed by `make aggregate-seasons` command