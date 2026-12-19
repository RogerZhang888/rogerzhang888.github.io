# Predicting the NBA MVP

I'm a huge basketball fan, and one of the things I've always wanted to try is predicting the NBA MVP. 
If you follow the NBA closely like I do, you know that the MVP criteria is rather arbitrary — the criteria and goalposts shift every year. Essentially, we are using statistics to predict a somewhat unstatistical award. Let's give it a try nonetheless. 

## Some context
The NBA Most Valuable Player (MVP) is determined through a modified Borda count voting system. Under this system, higher-ranked votes are assigned greater weights: a first-place vote is worth 10 points, followed by 7, 5, 3, and 1 point for second through fifth place, respectively. The player who accumulates the most points at the end of the voting process is crowned the MVP. For instance, here are the 2025-26 voting results:

| Rank | Player | 1st-place votes | Points | Share |
|---|---|---:|---:|---:|
| 1 | Shai Gilgeous-Alexander | 83 | 939 | 93.9% |
| 2 | Nikola Jokić | 10 | 634 | 63.4% |
| 3 | Victor Wembanyama | 5 | 569 | 56.9% |
| 4 | Luka Dončić | 0 | 250 | 25.0% |
| 5 | Cade Cunningham | 2 | 117 | 11.7% |
| 6 | Jaylen Brown | 0 | 89 | 8.9% |
| 7T | Kawhi Leonard | 0 | 1 | 0.1% |
| 7T | Donovan Mitchell | 0 | 1 | 0.1% |

Rather than predicting the MVP directly, we can predict each player's award share, defined as the proportion of the maximum possible voting points that the player receives. Since award share is a continuous numerical variable, we can formulate this task as a supervised regression problem, with the player receiving the highest predicted award share being our predicted MVP.

With this problem formulation established, let's begin by exploring the data.

## Importing data
Almost all historical NBA statistics can be found on [Basketball Reference](https://www.basketball-reference.com/). For our purposes, we simply scrape the 1980-2026 season stats and the MVP voting results.

First, we can use historical MVP voting results to conclude that the MVP for each season is very highly supported. On average, the eventual winner receives ~74% of first-place votes. In fact, from 2008 - 2026 (19 seasons), the MVP winner received 82.2% of first-place votes, while the runner-up received 
12.9%. Safe to say, there wasn't too much debate among the voters in recent years. In this project we are only going to be concerned with predicting the first place finisher, so we aim to optimise for this metric.[^1]

## Feature Engineering and Data preprocessing. 

Let's clean up the player data to produce the features we want to train on. 

I added a few columns:
- is_mvp: whether the player was the MVP that season.
- rec_mvp_votes: whether the player received MVP votes.
- mvp_share: the player's share of MVP votes, or 0 if he did not receive any.

Before modeling, we must address the imbalance in our dataset: significantly fewer players receive MVP votes than those who do not.

Imbalanced data can cause a model to favour the majority group while failing to meaningfully predict the minority group. For instance, a fraud detection model could achieve 95% accuracy simply by predicting every transaction as non-fraudulent if only 5% of transactions are fraudulent.

Similarly, our MVP model could achieve a low prediction error by consistently predicting an award share of 0, without effectively identifying MVP contenders. Addressing this imbalance may help the model better capture the relationship between player statistics and MVP voting outcomes.

A natural way to clean imbalanced data is to filter out the players who have no chance of winning MVP. The majority of players fall into this category.

### 1. Players who played fewer than 25 minutes per game

To even have a chance at being MVP, you first have to be a main player on your team. Out of 739 player-season rows who received MVP votes from 1980 - 2026, only 3 have played fewer than 25 MPG, and they all played in the 1980s with close to 0 vote share. 

| Season | Player | Team | MP | MVP share |
|---|---|---|---:|---:|
| 1981 | George Johnson | IND | 21.6 | .004 |
| 1981 | George Johnson[^2] | SAS | 23.6 | .004 |
| 1983 | Alton Lister | MIL | 23.6 | .007 |


### 2. Filter out players where `PPG + RPG + APG < 20`

Similar to playing time, all potential MVPs have some minimal level of production on the court. The threshold of 20 and the decision to perform a simple summation over the 3 main stat categories is rather arbitrary, but it does produce pretty good results. There are only 9 outliers,
none of which are in the modern era. 

| Season | Player | Team | PPG | RPG | APG | Sum | MVP share |
|---|---|---|---:|---:|---:|---:|---:|
| 1981 | George Johnson | IND | 10.6 | 6.5 | 2.0 | 19.1 | .004 |
| 1981 | Michael Cooper | LAL | 9.4 | 4.1 | 4.1 | 17.6 | .004 |
| 1981 | Caldwell Jones | PHI | 7.2 | 10.0 | 1.5 | 18.7 | .001 |
| 1981 | George Johnson | SAS | 5.0 | 7.3 | 1.1 | 13.4 | .004 |
| 1982 | Michael Cooper | LAL | 11.9 | 3.5 | 3.0 | 18.4 | .004 |
| 1983 | Alton Lister | MIL | 8.4 | 7.1 | 1.4 | 16.9 | .007 |
| 1989 | Mark Eaton | UTA | 6.2 | 10.3 | 1.0 | 17.5 | .004 |
| 1999 | Rasheed Wallace | POR | 12.8 | 4.9 | 1.2 | 18.9 | .001 |
| 1999 | Mark Jackson | IND | 7.6 | 3.8 | 7.9 | 19.3 | .001 |

After applying these two filters, we have significantly increased the MVP-vote-recipient proportion from 3.6% at first to 15.6% now. 

# Models
For all models, we split the data into 3 sections:
1. Training: 1980 - 1989 (10 seasons)
2. Validation: 1990 - 2016 (17 seasons)
3. Testing: 2017 - 2026 (10 seasons)

You will see later that the validation set is mainly for configuring hyperparameters. In simpler models with no hyperparameters, the validation predictions can also be treated as test predictions. For ease of comparison, we will just use the most recent 10 seasons as the test set for accuracy comparison across all models. 

We also have four accuracy metrics:

| Metric | Definition |
|---|---|
| Top-1 accuracy | Whether the actual MVP matches our predicted MVP. |
| Top-2 accuracy | Whether the actual MVP finished in the top two of our ranking. |
| Top-3 accuracy | Whether the actual MVP finished in the top three of our ranking. |
| Mean Reciprocal Rank (MRR) | The reciprocal of the actual MVP's predicted rank; higher ranks receive more weight. |

Conveniently, Basketball Reference has its own MVP tracker. Across the 10 seasons from 2017 through 2026, Basketball-Reference's MVP Tracker achieved: 

| Metric | Result |
|---|---:|
| Top-1 | 6/10 (60.0%) |
| Top-2 | 9/10 (90.0%) |
| Top-3 | 9/10 (90.0%) |
| MRR | 0.767 |

With these predictions:

| Season | Predicted MVP | Actual MVP | Actual MVP rank |
|---:|---|---|---:|
| 2017 (2016–17) | James Harden | Russell Westbrook | 6 |
| 2018 (2017–18) | James Harden | James Harden | 1 |
| 2019 (2018–19) | Giannis Antetokounmpo | Giannis Antetokounmpo | 1 |
| 2020 (2019–20) | Giannis Antetokounmpo | Giannis Antetokounmpo | 1 |
| 2021 (2020–21) | Nikola Jokić | Nikola Jokić | 1 |
| 2022 (2021–22) | Nikola Jokić | Nikola Jokić | 1 |
| 2023 (2022–23) | Nikola Jokić | Joel Embiid | 2 |
| 2024 (2023–24) | Nikola Jokić | Nikola Jokić | 1 |
| 2025 (2024–25) | Nikola Jokić | Shai Gilgeous-Alexander | 2 |
| 2026 (2025–26) | Nikola Jokić | Shai Gilgeous-Alexander | 2 |

As you can see, their predictor is pretty decent. With this in mind, here are the models I explored, in rough chronological order and increasing complexity. Let's see if I can surpass Basketball Reference. To avoid this piece being too long, I have omitted the detailed year-by-year results and placed them in a separate document here.

## V1a: Linear regression

Pretty self-explanatory. This is a standard run of linear regression using scikit-learn's native `LinearRegression()` with default arguments. No gradient descent is required since linear regression has a closed-form solution. 

- **Model:** ordinary least-squares `LinearRegression` with scikit-learn defaults
- **Input:** filtered regular-season player-season rows with 27 features: the 26 player-stat columns plus `PTS_TRB_AST = PTS + TRB + AST`; team rank and outcome columns are excluded
- **Output:** predicted `mvp_share`, clipped to `[0, 1]`; players are ranked by this score within each season
- **Training objective:** minimize squared error (ordinary least squares / MSE)
- **Validation:** expanding-window walk-forward validation, training initially on 1980–1989 and evaluating each later season using only earlier seasons

### Validation procedure

We use expanding-window walk-forward validation with an initial training window of 10 seasons. The first 10 chronological seasons (1980–1989) are used only for initial training; evaluation starts in 1990.
No future season is used to predict an earlier season.

For each subsequent season:

1. Train on every season before the validation season.
2. Fit a new `LinearRegression` model using that expanding training window.
3. Predict vote shares for the next season only.
4. Clips predictions to the valid vote-share range `[0, 1]`.
5. Calculate validation MSE for that season.
6. Rank the validation players by predicted vote share.
7. Compare the predicted and actual top five players.
8. Add the validated season to the training window before predicting the next season.

### Results
For the most recent 10 seasons (2017–2026):

| Metric | Result |
|---|---:|
| Top-1 | 30.00% (3/10) |
| Top-2 | 60.00% (6/10) |
| Top-3 | 100.00% (10/10) |
| MRR | 0.5833 |

Not great, but a solid start.

## V1b: (better) linear regression

A big part of the voting is team-record. Winning is rewarded substantially, because how can you be a valuable player but your team loses all the time? This metric isn't really captured in individual statistics. Hence, I added a new feature, team_rank_reciprocal, which is just 1 / the player's team rank in the conference. I hypothesise that this is better as it values being the 1 seed much more than the subsequent seeds. The rest of the model remains unchanged.

- **Model:** ordinary least-squares `LinearRegression`
- **Input:** V1a's 27 features plus `team_rank_reciprocal = 1 / team_rank` (28 features total)
- **Output:** predicted `mvp_share`, clipped to `[0, 1]`; players are ranked by this score within each season
- **Training objective:** minimize squared error (ordinary least squares / MSE)
- **Validation:** expanding-window walk-forward validation, with an initial 1980–1989 training window and no future seasons used for earlier predictions


### Results

| Metric | Result |
|---|---:|
| Top-1 | 50.00% (5/10) |
| Top-2 | 60.00% (6/10) |
| Top-3 | 80.00% (8/10) |
| MRR | 0.6583 |

### Interlude I: The rolling-window experiment

The same V1b feature set was tested with a fixed rolling window in [models/v1b_rolling_linear_regression.py](../models/v1b_rolling_linear_regression.py). Each validation season used only the previous 10 seasons.

| Metric | Result |
|---|---:|
| Top-1 | 30.00% (3/10) |
| Top-2 | 50.00% (5/10) |
| Top-3 | 70.00% (7/10) |
| MRR | 0.5283 |

| Training strategy | Average MSE | MVP accuracy |
|---|---:|---:|
| Expanding window — final V1b | 0.009805 | 67.57% |
| Rolling window — experiment | 0.009809 | 59.46% |

The rolling window performed slightly worse on MSE and substantially worse on MVP accuracy. This is surprising because the rolling window was intended to adapt to NBA era changes. In this dataset, discarding older observations appears to remove useful signal without improving generalisation enough to compensate.

So we go back to the expanding window for now.  


## V2: random forest regression
After evaluating linear regression, we used random forest regression to capture relationships that may not be purely linear or additive. The player statistics are highly correlated and may interact in ways that ordinary least-squares regression cannot represent effectively. Random forests can model nonlinear effects and feature interactions without requiring a predefined functional form, making them a reasonable next model for predicting MVP vote share.

We use scikit-learn's native `RandomForestRegressor`. Each
tree uses squared-error criterion (`criterion="squared_error"`).
Hyperparameters are selected separately by the highest season-level mean
reciprocal rank (MRR).

Here I found another optimisation. The percentage columns (`FG%`, `3P%`, `2P%`,
`eFG%`, `FT%`) can be removed because they are derived from made shots and
attempts. `2P` and `2PA` are also removed because they are derivable from
`FG`/`FGA` and `3P`/`3PA`. 

### Validation
For every configuration and every validation season,
the forest is fit on all earlier seasons only. The configuration with the
highest average MRR is selected; MSE is reported but does not choose the
configuration.

The 45 configurations are the Cartesian product of these parameter values:

| Parameter | Values |
|---|---|
| `max_depth` | 3, 5, 7, 10, `None` |
| `max_features` | 0.5, 0.75, 1.0 |
| `min_samples_leaf` | 1, 5, 10 |

max_depth: the maximum depth of each decision tree.
max_features: controls how many input features the random forest considers when looking for each tree split.
min_samples_leaf: the minimum number of samples each leaf node must have.

- **Model:** `RandomForestRegressor` with 200 trees and squared-error splits
- **Input:** V2's cleaned regular-season player-season rows: volume, counting, team-rank, and `PTS_TRB_AST` features; derived shooting percentages and outcome columns are excluded
- **Output:** predicted `mvp_share` score for each player, used to rank players within a season
- **Training objective:** minimize squared error in each forest; choose the hyperparameter configuration by average season-level MRR on the validation window
- **Validation:** expanding-window walk-forward validation; configurations are tested on 1990–2016 using only prior seasons, then the selected configuration is evaluated on 2017–2026

Here are the results:

| Metric | Result |
|---|---:|
| Top-1 | 50.00% (5/10) |
| Top-2 | 80.00% (8/10) |
| Top-3 | 90.00% (9/10) |
| MRR | 0.7000 |

We didn't improve in Top-1 accuracy, but we did get more predictions into the Top-2 and Top-3.

## V3: Gradient-boosted regression
After testing random forest regression, I considered gradient-boosted regression to build a more sequential and adaptive ensemble. Random forests train independent trees and average their predictions, whereas gradient boosting adds trees iteratively, with each new tree focusing on correcting the previous model’s errors. This can produce a more precise model for complex nonlinear relationships and interactions in player statistics, while still avoiding the strict linearity assumptions of ordinary least squares.

V3 predicts each player's MVP vote share with scikit-learn's
`GradientBoostingRegressor`. There are 108 configurations to search:

| Parameter | Values |
|---|---|
| `n_estimators` | 100, 300, 500 |
| `learning_rate` | 0.01, 0.05, 0.1 |
| `max_depth` | 1, 2, 3, 5 |
| `min_samples_leaf` | 1, 5, 10 |

- **Model:** `GradientBoostingRegressor` with squared-error loss
- **Input:** the same cleaned V2 player-season population and 21-feature input set, including `team_rank` and `PTS_TRB_AST`, with MVP outcomes excluded from the features
- **Output:** predicted `mvp_share` score for each player, used to rank players within a season; predictions are not clipped and therefore are not guaranteed to remain in `[0, 1]`
- **Training objective:** minimize squared error through sequential boosted-tree fitting; choose hyperparameters by average season-level MRR on validation data
- **Validation:** expanding-window walk-forward validation, with the 108 configurations compared on 1990–2016 and the selected configuration evaluated on 2017–2026

The configuration selected by validation MRR is:

```text
n_estimators=300, learning_rate=0.1, max_depth=5, min_samples_leaf=10
```

Here are the results:

| Split | MRR | MSE | MVP accuracy | Top-3 accuracy |
|---|---:|---:|---:|---:|
| Validation (1990–2016) | 0.8452 | 0.005434 | 77.78% | 88.89% |
| Test (2017–2026) | 0.7950 | 0.006714 | 70.00% | 80.00% |

| Metric | Result |
|---|---:|
| Top-1 | 70.00% (7/10) |
| Top-2 | 80.00% (8/10) |
| Top-3 | 80.00% (8/10) |
| MRR | 0.7950 |

This is significantly better than anything we've seen so far. 

### Interlude II: The "Steve Nash" Experiment

You might have noticed a significant outlier that keeps occurring in our validation set — Steve Nash, who won MVP in 2005 and 2006.

| Model | 2005 Nash rank | 2006 Nash rank | 2007 Nash rank |
|---|---:|---:|---:|
| V1a | 30th | 18th | 13th |
| V1b | 11th | 26th | 14th |
| V2 Random Forest | 14th | 6th | 1st |
| V3 Gradient Boosting | 14th | 6th | 1st |

A few observations:
- In both Nash's MVP seasons (2005 and 2006), he was predicted very low.
- Interestingly, in the year Nash didn't win it (2007), both the Random Forest and Gradient Boost model predicted him as the winner. 

There is a possibility that Nash's unique MVP seasons may be skewing the model in some way, affecting subsequent predictions. As an experiment, the same selected configuration was retrained
after removing the 2005 and 2006 seasons, when Steve Nash won the MVP. The
expanding-window procedure was unchanged: each season was predicted using
only the remaining earlier seasons. The 2017–2026 test seasons were unchanged.

| Dataset | MRR | MSE | MVP accuracy | Top-3 accuracy |
|---|---:|---:|---:|---:|
| Full data | 0.7950 | 0.006714 | 70.00% | 80.00% |
| Excluding 2005–2006 | **0.8083** | **0.006464** | 70.00% | **90.00%** |

| Metric | Result |
|---|---:|
| Top-1 | 70.00% (7/10) |
| Top-2 | 80.00% (8/10) |
| Top-3 | 90.00% (9/10) — a slight increase |
| MRR | 0.8083 — a slight increase |

So yes, our initial hypothesis was correct!

## V4: Learning-to-Rank using LambdaMART
Our previous regression models predict MVP vote shares by minimising prediction error. However, accurately estimating vote shares does not necessarily translate into correctly identifying the MVP. Learning to Rank (LTR) addresses this mismatch by directly optimising the relative ordering of players rather than their individual vote shares.

For V4, we use LambdaMART, which combines LambdaRank with Multiple Additive Regression Trees (MART). Unlike conventional gradient boosting, LambdaMART uses pairwise gradients weighted by their impact on ranking quality, prioritising corrections near the top of the leaderboard. Each NBA season is treated as a separate ranking group, ensuring that players are compared only against their contemporaries. The model outputs ranking scores rather than vote shares, aligning its training objective more closely with our primary evaluation metrics: MRR and MVP prediction accuracy.

[This article](https://tullie.ai/blog/lambdamart-explained-the-workhorse-of-learning-to-rank) provides a good explanation of LambdaMART.

V4 treats all eligible players from one season as a single ranking group.
LightGBM's `LGBMRanker` uses the `lambdarank` objective to learn a shared
scoring function from within-season comparisons. Scores are used only to rank
players; they are not vote-share estimates or probabilities.

- **Model:** LightGBM `LGBMRanker` using the LambdaMART `lambdarank` objective, with one ranking group per season
- **Input:** V2's cleaned player statistics and feature set; each season's rows are passed as one ranking group, while `mvp_share` is used only to construct relevance labels
- **Output:** ranking scores for players within each season, not predicted vote shares or probabilities
- **Training objective:** optimize LambdaRank ranking loss using one of three relevance schemes: binary, graded, or winner-weighted graded labels
- **Validation:** expanding-window chronological validation; each season is trained using only earlier seasons, with MRR, top-1/top-3 accuracy, and NDCG@3 reported. The regularization search selects configurations by validation MRR before final evaluation on 2017–2026

For this model, we devised 3 relevance label schemes.

| Experiment | Relevance labels | LambdaRank gain |
|---|---|---|
| `binary` | MVP = 1, everyone else = 0 | `[0, 1]` |
| `graded` | MVP / other top-three vote recipients / other vote recipients / no votes = 3 / 2 / 1 / 0 | `[0, 1, 3, 7]` |
| `winner_weighted` | Same graded labels | `[0, 1, 3, 12]` |

The winner-weighted experiment gives the actual MVP a larger gain while
keeping the relevance labels comparable to the graded experiment.

## Evaluation

The final ten seasons are the test window. For every validation or test
season, only earlier seasons are used for training. Training rows are sorted
chronologically and the per-season row counts are passed as LightGBM group
sizes; this prevents comparisons between players from different seasons.

MRR, MVP accuracy, top-three accuracy, and NDCG@3 are reported. NDCG@3 uses
the same graded ground-truth labels for all three experiments so the metric is
comparable across label schemes.

We searcged  72 configurations for each of
the graded and winner-weighted label schemes. The grid is:

```text
n_estimators:       25, 50, 100
num_leaves:         3, 5
max_depth:          2, 3
min_child_samples:  30, 50
reg_lambda:         1, 5, 10
```

| Split | Experiment | Selected configuration | MRR | MVP accuracy | Top-3 accuracy | NDCG@3 |
|---|---|---|---:|---:|---:|---:|
| Validation | `graded` | 100 trees, 5 leaves, depth 3, min child 50, lambda 10 | 0.8516 | 77.78% | 92.59% | 0.8440 |
| Test | `graded` | same | 0.5450 | 30.00% | 70.00% | 0.6561 |
| Validation | `winner_weighted` | 100 trees, 5 leaves, depth 2, min child 50, lambda 1 | 0.8577 | 77.78% | 92.59% | 0.8521 |
| Test | `winner_weighted` | same | 0.6417 | 40.00% | 80.00% | 0.7432 |

The search improved validation results but not the final test results. The
original fixed configuration remains stronger on 2017–2026, so these results
are evidence of validation-window overfitting rather than a confirmed
regularization improvement. 

### Why LTR did not outperform regression on the final test window

Learning to Rank is a better match for the project's ranking-based evaluation
metrics, but that alignment did not guarantee better generalisation. V4's
graded and winner-weighted experiments performed well during validation, yet
both achieved only 0.7167 MRR on the 2017–2026 test window. The regularization
search improved validation MRR further, but produced lower test MRR. Several
factors likely contributed:

- **Few independent ranking groups:** The data contains one MVP competition per
  season, so there are only a few dozen independent ranking groups. Regression
  models can still learn from thousands of player-season rows, but LTR's
  effective sample of competitions remains small.
- **Coarsened labels:** The binary experiment treats every non-MVP as equally
  irrelevant. The graded experiments retain more information, but still replace
  continuous vote shares with a small number of relevance levels. A close
  runner-up and a player with no votes can therefore receive the same label in
  the binary setting.
- **Surrogate objective:** `lambdarank` optimizes a ranking-loss surrogate, not
  MRR or top-1 accuracy directly. Improving the surrogate on the validation
  seasons does not necessarily improve the position of the actual MVP on new
  seasons.
- **Label-gain sensitivity:** The winner-weighted experiment changes the gain
  assigned to the actual MVP without adding new information. With so few
  seasons, that choice can fit historical voting patterns that do not persist
  in the final test period.
- **Validation-selection variance:** Selecting configurations and label schemes
  using only 1990–2016 creates a substantial risk of fitting the validation
  window. The gap between validation and test results is consistent with that
  form of model-selection overfitting.
- **Strong regression baseline:** The regression models predict continuous
  vote-share targets, preserving information about how decisive each MVP race
  was. With the existing features, that continuous signal may already produce
  better rankings than the coarser LTR labels.

This result does not show that LTR is intrinsically worse. It shows that, with
this dataset and these label schemes, the ranking objective did not produce a
reliable improvement over the established regression baselines.

## V5++: Advanced Stats
I didn't originally put in advanced stats into my training data just to see how well I could do with basic in-game averages. After trying out several models, the last big move I could make was seeing how adding advanced stats data could further improve the predictive power.  

I tested a few different configurations of advanced stats. Define a set of core advanced stats:
```text
PER, WS, WS/48, BPM, VORP, TS%, USG%
```

And then all the advanced stats:
```text
PER, WS, WS/48, BPM, VORP, OWS, DWS, OBPM, DBPM,
TS%, USG%, TOV%, 3PAr, FTr, AST%, TRB%, ORB%, DRB%, STL%, BLK%
```
I also tried a data set with the advanced stats only.

V5++ is a feature-expansion benchmark rather than a new model family. I
re-ran V1a, V1b, V2, and V3 with the new feature sets. V4's
LightGBM LambdaMART experiment is separate and is not part of this benchmark.

V1a and V1b used `sklearn.linear_model.LinearRegression`, predicted
`mvp_share`, and clipped predictions to `[0, 1]`. V1b retained reciprocal team
rank. These models have no tunable hyperparameters.

V2 used `RandomForestRegressor`, 200 trees, squared-error criterion, random
state 42. Controlled parameters were `max_depth=None`, `max_features=0.5`,
and `min_samples_leaf=1`.

V3 used `GradientBoostingRegressor`, squared-error loss, random state 42, with
controlled parameters `n_estimators=300`, `learning_rate=0.1`, `max_depth=5`,
and `min_samples_leaf=10`.

Each model used its established settings on A, B, C, and D. Dataset B improved
test MRR for all four models:

| Model | A test MRR | B test MRR |
|---|---:|---:|
| V1a | 0.5833 | 0.7500 |
| V1b | 0.6583 | 0.8333 |
| V2 | 0.7000 | 0.8700 |
| V3 | 0.7950 | 0.8667 |

Here are the metrics of our best model (V2):

| Metric | Result |
|---|---:|
| Top-1 | 80.00% (8/10) |
| Top-2 | 90.00% (9/10) |
| Top-3 | 90.00% (9/10) |
| MRR | 0.8700 |

## Summary
Each number represents the actual MVP's predicted finish.

| Season | V1a | V1b | V2 | V3 | V4 | V5++ |
|---:|---:|---:|---:|---:|---:|---:|
| 2017 | 3 | 6 | 6 | 5 | 3 | 5 |
| 2018 | 2 | 1 | 1 | 1 | 1 | 1 |
| 2019 | 2 | 1 | 1 | 1 | 2 | 1 |
| 2020 | 1 | 1 | 1 | 1 | 1 | 1 |
| 2021 | 3 | 3 | 2 | 2 | 2 | 1 |
| 2022 | 1 | 2 | 2 | 1 | 1 | 1 |
| 2023 | 1 | 3 | 3 | 4 | 3 | 2 |
| 2024 | 3 | 4 | 2 | 1 | 2 | 1 |
| 2025 | 3 | 1 | 1 | 1 | 1 | 1 |
| 2026 | 2 | 1 | 1 | 1 | 1 | 1 |
| Top-1 | 30% | 50% | 50% | 70% | 50% | 80% |
| Top-2 | 60% | 60% | 80% | 80% | 80% | 90% |
| Top-3 | 100% | 80% | 90% | 80% | 100% | 90% |
| MRR | 0.5833 | 0.6583 | 0.7000 | 0.7950 | 0.7167 | 0.8700 |

Russell Westbrook (2017) was tough to predict.

## Bonus: predicting the 2026-27 MVP?
Just for fun, let's try to predict this season's MVP (so far). This is quite similar to Basketball Reference's own MVP tracker which updates as the season progresses. I took the per-game stats as-is (which is a reasonable extrapolation), and calculated the cumulative stats like win shares using this formula:

`floor(number of games played by player / number of games played by team * 82)`

Then I filtered out players who did not hit 65 games (a criterion to be eligible for MVP), and ran the stats on our best model so far, Core Advanced V2 random forest. Here are the results:

| Rank | Player | Predicted share |
|---:|---|---:|
| 1 | Victor Wembanyama | 0.8363 |
| 2 | Luka Dončić | 0.4093 |
| 3 | Giannis Antetokounmpo | 0.4010 |
| 4 | Jayson Tatum | 0.3208 |
| 5 | Shai Gilgeous-Alexander | 0.1917 |
| 6 | Nikola Jokić | 0.1894 |
| 7 | Alperen Şengün | 0.1447 |
| 8 | Cooper Flagg | 0.1177 |
| 9 | Karl-Anthony Towns | 0.0566 |
| 10 | Deni Avdija | 0.0302 |

Looks like Victor Wembanyama is running away with it. Sorry Luka :(

## Acknowledgements
Almost all of my research and training data is derived from [Basketball Reference](https://www.basketball-reference.com/).
I'd also like to shout out this [Kaggle post](https://www.kaggle.com/code/robertsunderhaft/predicting-the-nba-mvp) for
setting a good foundation and giving me inspiration for various models. 

This project is also inspired by Basketball Reference's own [MVP tracker](https://www.basketball-reference.com/blog/index59b6.html?p=3898). We managed to surpass it slightly, which I'm quite proud of. 

I had fun working on this project; it was a perfect opportunity to brush up on machine learning fundamentals. I am open to discussing anything about the project, to talk about the NBA MVP, modelling, or just anything in general. Also, I invite you to give this endeavour a shot yourself. Perhaps you can do even better than me. Oh, and if you somehow design a model that correctly predicts Steve Nash's MVPs, you are a legend. 

Thanks for reading! Hopefully Lebron wins his 5th ring.


[^1]: There is also the case of the 1989–90 season: Magic Johnson won MVP despite receiving fewer first-place votes than Charles Barkley, who came in second. That must have been really sad (for Charles Barkley).
[^2]: Yes, these are two different George Johnsons.
