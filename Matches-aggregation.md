Its operation is a part of the aggregations process.
For game aggregations using fixtures data frame, events data frame, and custom metrics list. List of custom metrics defined in **settyings.py** (`game_aggregations_metrics`). 

Feel free to add your own metrics. To do this, you need to define the name of the metric and the strategy for its calculation using `CalculateContext`. `CalculateContext` defines the calculation strategy. 

Let's take a look at all its settings:

| name | type | default value | description |
| ---- | ---- | ------------- | ----------- |
| `calculate_type` | `Enum` | `CalculateType.EXPECTED_GOALS` | define calculation metric type for a specific period and configuration (you can define period and configuration by other params) |
| `calculate_location` | `Enum` | `CalculateLocation.TOTAL` | define the location of calculation (home team, away team, or both) |
| `first_half` | `bool` | `True` | use first half events |
| `second_half` | `bool` | `True` | use second half events |
| `own_shots` | `bool` | `True` | use only own shots, skip shots of opponent team |
| `skip_penalties` | `bool` | `False` | skip penalties shots for calculation |
| `finish_on_red_card` | `bool` | `False` | finish events calculation if one of team got red card |
| `home_team_goals` | `int` | `None` | home team goals, useful with params `difference_from` and `difference_to` if you want to aggregate only 0-0 score |
| `difference_from` | `int` | `None` | goal difference from |
| `difference_to` | `int` | `None` | goal difference to |
| `minute_from` | `int` | `None` | minute from, useful if you want to aggregate events from 80 minute |
| `minute_to` | `int` | `None` | minute to |
| `max_value` | `float` | `1` | limit max xG value of shot, useful for 0.3max metric limit max xG value of shot, useful for 0.3max metric |
| `precision` | `int` | `None` | precision of xG aggregation value |


CalculateType allowed values:
- `CalculateType.DURATION` - duration in minutes
- `CalculateType.EXPECTED_GOALS` - expected goals
- `CalculateType.SHOTS_COUNT` - shots count
- `CalculateType.GOALS` - goals count
- `CalculateType.GAMES_COUNT` - games count (can be 1 or 0, it useful for season aggregations)

CalculateLocation allowed values:
- `CalculateLocation.TOTAL` - both teams
- `CalculateLocation.HOME` - only for home team
- `CalculateLocation.AWAY` - only for away team