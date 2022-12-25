To create and test your own models (strategies) you can use example playbooks.

https://github.com/oRastor/offvariance/blob/master/notebooks/analyze_total_under.ipynb
https://github.com/oRastor/offvariance/blob/master/notebooks/analyze_total_under_smart.ipynb

First of all, we load the base data frame of finished matches.
```
df = get_finished_games()
```

Then we can add some base filtering criteria. For example:
```
segmented_df = df.loc[
    (df['home_team_finished_games'] >= 3) & (df['away_team_finished_games'] >= 3) &
    (df['odds_home_open'] > 0) & (df['odds_total_under_2_5_open'] > 0) &
    (df['odds_home_open'] >= 1.8) & (df['odds_home_open'] <= 2.8) &
    (df['odds_total_under_2_5_open'] >= 2.0) & (df['odds_total_under_2_5_open'] <= 2.5)
]
```

Then we can look at the result if we place a bet on every match.
```
print_total_under_result(segmented_df)
```

Then we can make some manipulations and tests to find the most useful metrics to improve our results. You can see two different ways inside these playbooks. During tests, you can always look at the result of your criteria.

Keep working, only hard work will help you achieve the result!

If you find that your model works, you can add it to your list of completed models (the strategies variable in settings.py).

After that, the result of the model will be returned when you run the command `make find-games`
