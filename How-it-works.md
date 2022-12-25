Our main goal is to get a data frame (table) where in one row there will be a match with all the metrics we need.
It is also important to be able to add any custom metrics to the final data frame.
To do this, we perform aggregation in several stages.

**Stage 1.** Download data (`make download`)

Data is downloaded for each season separately.
For each season that is available to us through the API, we download fixtures with coefficients and events.
They are stored in two separate data frames (CSV files):
`season-fixtures-{seasonId}.csv`
`season-events-{seasonId}.csv`

where seasonId is the season identifier

We perform this operation with the `make download` command. It checks for the `season-fixtures-{seasonId}.csv` file. If it is missing, the command makes a request to the API and saves a data frame with fixtures and events. If the `season-fixtures-{seasonId}.csv` file is present we check if there were changes in the matches (calculate the maximum update_time value), if there were changes - update the files, if not, move on to the next season.

**Stage 2.** [Aggragation](Aggragation) (`make aggregate-seasons`)

**Stage 3.** Update the main data frame (`make update-core`)

The main data frame contains aggregates of pre-match statistics for all games
At this stage, we simply combine the pre-match season aggregates into one file `final.csv`.

**Stage 4.** Updating the data frame for completed and unfinished matches (`make update-finished` and `make update-upcoming`)

For better performance, we split the main data frame into two parts (completed matches and upcoming matches).
In this way, you can test models on a data frame with completed matches, and monitor only future ones.

As you can see, after completing these steps, we get the final data frame with the help of which you can already create your own models and use them for future matches.

At this stage, we add some new columns to the finished data frame (`settings.udi_metrics`, `settings.composite_metrics`, `settings.composite_finished_metrics`) and to the unfinished data frame (`settings.udi_metrics`, `settings.composite_metrics`).

`settings.udi_metrics` - custom UDI metrics, it useful to analyze

`settings.composite_metrics` - custom metrics for testing and using in your models

`settings.composite_finished_metrics` - custom metrics for testing models on finished matches

After this stage, we got two data frames `upcoming.csv` and `finished.csv`.

**Additional commands are made for convenience:**

`make aggregate-database`

Performs stages 2, 3, 4

We advise you to run it after new aggregates have been added (in this case, you do not need to update the API data, so you can skip the first step).

`make update-database`

Performs stages 1, 2, 3, 4

The first launch of this command will take about an hour, subsequent times less.

We advise you to run it periodically to update the data.

Finaly we can filter upcoming matches with command `make find-games`.