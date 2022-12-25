The goal of this process is to get a data frame with match info and its metrics before the match started.

So, for every season we do these things:
- aggregate team metrics for matches, results will be stored in `season-game-aggregations-{seasonId}.csv`
- aggregate season team metrics before matches, results will be stored in `season-aggregations-{seasonId}.csv`
- merge season team metrics into one row (where home team metrics will be prefixed with `home_team_`, and away team metrics with `away_team_`). Results will be stored in `season-aggregations-{seasonId}.csv`

This operation is performed by `make aggregate-seasons` command