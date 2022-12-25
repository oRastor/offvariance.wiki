The goal of this process is to calculate aggregations before every match of the season for every team.
For season matches aggregations using fixtures data frame, matches aggregations, and custom metrics list. List of custom metrics for season matches aggregation defined in settyings.py (`season_aggregations_metrics`).

Feel free to add your own metrics. To do this, you need to define the name of the metric and the strategy for its calculation using `AbstractMetric`. `AbstractMetric` defines the calculation strategy.

List of allowed `AbstractMetric`

**BasicSumMetric** - calculate sum of matches aggregations

**ExpectedGaolsPer90MinutesMetric** - calculate xG90 or xGA90

**ExpectedGaolsPerShotMetric** - calculate xGSh90

**ExpectedGaolsPer90IndexMinutesMetric** - calculate xG90Index or xGA90Index

**ExpectedGaolsPer90MinutesAverageMetric** - calculate xG90Avg or xGA90Avg

