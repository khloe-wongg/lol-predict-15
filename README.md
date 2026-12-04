# League of Legends 15-Minute Mark Analysis

This is an analysis on Oracle's 2026 League of Legends dataset. This is a data science project conducted at UCSD that entails analysis on the dataset and training a predictive model that helps answer our central question. This project was done as the Final Project for the course DSC 80: The Practice and Application of Data Science in Fall Quarter 2026\.

Authors: Khloe Wong, Noah Tung

# Introduction

League of Legends (LoL) is a multiplayer online battle arena (MOBA) game developed by Riot Games that has 2 teams of 5 playing against each other with one main objective: destroy the enemy nexus (the giant crystal in their base) to win the game. We will be working with Oracle’s Elixir dataset of professional LoL matches from throughout the 2026 season.

This dataset contains key statistics from throughout the game and outcomes from a large collection of professional LoL matches including features such as individual player performances, overall team performances, in-game statistics. It contains a total of 118,980 rows and 165 columns, which is a substantial amount of games to work with. We will not be using all of the rows or columns, but rather focusing more on specific columns to help us answer our central question.

For the majority of League of Legends games, the fifteen-minute mark is important since coaches evaluate this benchmark to gain a better understanding of how well their players are performing in the early phases of the game. This is around the time where it transitions into the mid-game phase where teamfights, taking objectives, and applying pressure to the opposing team start to take place. 

The main question we are interested in answering is: **How accurately can we predict win/loss using only 15-minute statistics?** To determine how significant this mark actually is, we will be evaluating the overall statistics by teams for each match. Using these statistics, we will create a predictive model to classify or predict the teams that will win the match based on data from the teams that were given at fifteen minutes after in-game start. In order to do these analyses, we will use a specific set of columns to help us answer this question, which are introduced below.

### Introduction of the Columns

* `’gameid’` \- This column holds the unique identifier for each match that is played, helping us identify the different matches inside the dataset.  
* `’datacompleteness’` \- This column has two values: `’partial’` if there is any missing data, and `’complete’` if all data is present.  
* `’league’` \- This column contains the region that the player or team is from.  
* `’ban1/2/3/4/5’` \- These five columns (`’ban1’`,`’ban2’`, …, `’ban5’`) contain champion names that were banned from being picked.  
* `’position’` \- This column has six possible values: `’top’`for the top laner’s game statistics of each team, `’jng’` for the jungler’s game statistics of each team, `’mid’` for the mid-laner’s (middle lane) game statistics of each team, `’bot’` for the bottom laner’s  (also known as the ADC) game statistics of each team, `’sup’` for the support’s game statistics of each team, `’team’` for each team’s overall game statistics.  
* `’side’` \- This column contains two values: `‘Red’` or `‘Blue’`, to help us distinguish which side a corresponding player or team played on.  
* `’result’` \- This column contains the result for a player or team of the match indicated with two binary values: `0` indicates a loss, `1` indicates a win.  
* `’firstdragon’` \- This column indicates the team that got the first dragon, with only two values: 0 if the team didn’t get the first dragon, and 1 if the team did get the first dragon.  
* `’killsat15’` \- This column indicates the number of enemy champions that have been slain by a player or team at the fifteen-minute mark.  
* `’deathsat15’` \- This column indicates the number of times that a player or team has been slain at the fifteen-minute mark.  
* `’assistsat15’` \- This column indicates the number of instances where a player has assisted a teammate in killing an enemy champion, but not securing the kill themselves at the fifteen-minute mark.  
* `’goldat15’` \- This column contains the amount of gold that a player or team has overall by the fifteen-minute mark.  
* `’xpat15’` \- This column contains the number of experience points (XP or EXP) that a player or team has obtained by the fifteen-minute mark. Reaching certain thresholds in quantity of XP allows champions to level up.  
* `’csat15’` \- This column contains the Creep Score (CS), a number determined by the number of minions, jungle monster camps, and wards that have been killed by a player or team, at the fifteen-minute mark.  
* `’golddiffat15’` \- This column contains the gold difference between the two teams or between each player by role at the fifteen-minute mark. A positive number indicates that they have more gold than their opposing team or player in the same role, and a negative number indicates the converse. Between two teams or players, they will always have the negated number of the opponent.  
* `’csdiffat15’` \- This column contains the CS difference between the two teams or between each player by role at the fifteen-minute mark. A positive number indicates that they have more CS than their opposing team or player in the same role, and a negative number indicates the converse. Between two teams or players, they will always have the negated number of the opponent.  
* `’xpdiffat15’` \- This column contains the XP difference between the two teams or between each player by role at the fifteen-minute mark. A positive number indicates that they have more XP than their opposing team or player in the same role, and a negative number indicates the converse. Between two teams or players, they will always have the negated number of the opponent.

# Data Cleaning and Exploratory Data Analysis

### Data Cleaning

Since not every column is useful for our analysis, we only grabbed the columns that were relevant which, for our purposes, consisted mainly of columns pertaining to statistics at fifteen minutes in game time. Each game has 12 rows (5 rows for each player across 2 teams, and 2 rows for the overall team statistics). We also are looking strictly at team results so we only grabbed rows in which the `‘position’` was `‘team’`, omitting individual players’ game statistics, and avoided counting each game several times. Additionally, some columns are missing some data which is indicated by the `’datacompleteness’` column being `’partial’`, meaning some statistics were never tracked, so we decided to omit the rows that have missing data as well.

We also noticed that the `’datacompleteness’` column indicated whether or not the data for that specific row was complete or not, completely simplifying the process, so we only extracted data that was indicated to be `’complete’`. There was a possibility that there is a solid chunk of incomplete rows, so we decided to check the amount of missing rows from the overall dataset. After calculating this proportion of missing data from the complete dataset, we concluded that there is 1.75% of rows missing from the overall dataset, which wouldn’t bias our findings drastically. However, most of the missing data relates to the LPL league, leaving them slightly under-represented in the cleaned data.

This table below shows the first five rows of the cleaned DataFrame.

\|    \| gameid           \| side   \|   result \|   goldat15 \|   csat15 \|   xpat15 \|   golddiffat15 \|   csdiffat15 \|   xpdiffat15 \|   killsat15 \|   deathsat15 \|   assistsat15 \|   firstdragon \|  
\|---:\|:-----------------\|:-------\|---------:\|-----------:\|---------:\|---------:\|---------------:\|-------------:\|-------------:\|------------:\|-------------:\|--------------:\|--------------:\|  
\| 46 \| LOLTMNT05\_171038 \| Blue   \|        0 \|      29607 \|      482 \|    32613 \|           1107 \|          \-14 \|          654 \|          12 \|           13 \|            11 \|             1 \|  
\| 47 \| LOLTMNT05\_171038 \| Red    \|        1 \|      28500 \|      496 \|    31959 \|          \-1107 \|           14 \|         \-654 \|          13 \|           12 \|            11 \|             0 \|  
\| 58 \| LOLTMNT05\_172024 \| Blue   \|        1 \|      24401 \|      555 \|    32478 \|          \-1260 \|           33 \|        \-1997 \|           2 \|            6 \|             2 \|             0 \|  
\| 59 \| LOLTMNT05\_172024 \| Red    \|        0 \|      25661 \|      522 \|    34475 \|           1260 \|          \-33 \|         1997 \|           6 \|            2 \|             6 \|             1 \|  
\| 70 \| LOLTMNT05\_171043 \| Blue   \|        0 \|      26963 \|      518 \|    33030 \|           \-223 \|          \-16 \|         \-377 \|           6 \|            9 \|             8 \|             0 \|

### Univariate Analysis

The plot below shows the distribution of gold amongst teams fifteen minutes into the game. It follows an approximately bell-shaped curve with a right skew with the mean around 25.9k to 26.7k gold. The distribution also shows a couple of extremely high-gold outliers.

```html
<iframe
  src="assets/hist_goldat15.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>
```

### Bivariate Analysis

We saw previously the distribution of gold amongst all teams get around 25.9k to 26.2k gold at the fifteen minute mark, regardless of the result. We can infer that winning teams should on average obtain more gold than losing teams, as gaining a gold advantage allows teams to have more items than the opposing team, making them stronger and therefore have an easier time winning the game. Combining the result of the overall match as well as the gold obtained at fifteen minutes, we can split them into two overlapping distributions to visualize the difference in distributions. This plot below now shows the distribution of gold between winning teams and losing teams. We see that our prediction that teams that win get more gold on average compared to teams that lost is correct as the difference in the means is about 1.7k gold. Both distributions still follow a bell-shaped distribution, slightly skewed to the right.

```html
<iframe
  src="assets/hist_goldat15_winloss.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>
```

### Interesting Aggregates

Below is a pivot table showing the average for each column for teams that won compared to teams that lost for some stats at fifteen minutes after game time. We expect for teams that win to have higher averages and the resulting pivot table confirms this. Kills and assists are roughly 50% higher for winning teams, and gold is only about 6% higher than losing teams. These results enable us to better predict the result of each team based on stats since teams that lose will most likely have lower stats compared to the teams that have higher stats.

\|   result \|   assistsat15 \|   csat15 \|   goldat15 \|   killsat15 \|   xpat15 \|
\|---------:\|--------------:\|---------:\|-----------:\|------------:\|---------:\|  
\|        0 (Lose)\|       6.2121  \|  536.705 \|    25814.1 \|     4.03344 \|  32016.5 \|  
\|        1 (Win)\|       9.33754 \|  559.213 \|    27544.6 \|     6.07897 \|  33386.3 \|

# Assessment of Missingness

### NMAR Analysis

In this dataset, we believe that the columns `’ban1’`, `’ban2’`,`’ban3’`, `’ban4’`, `’ban5’`, are all Not Missing at Random (NMAR). Among the columns we analyze, the missingness shows no clear dependence (1.6% vs. 1.7% for `’side’`). In the drafting phase of League of Legends matches (where players get to choose their champion and ban other champions), they have the ability to not ban any champions. Given this possible situation, we believe that they are NMAR since the missingness of the values depends on the values themselves. The additional data that we would need is the draft logs to show if a skipped ban was a deliberate move, or they weren’t able to lock in a ban within the time limit. In order to make these columns become Missing at Random (MAR), we could create a new column to record if a team had skipped a ban (0 for no skips, 1 for skip), allowing the missingness to depend on that observed value.

### Missingness Dependency

To test if there were any more missingness dependencies present, we decided to do permutation tests on our distribution of `‘goldat15’` to see if the missingness of the column does or doesn’t depend on other columns. What we found was that the distribution of the `‘goldat15’` column did not show any statistically significant differences when permutating the `‘side’` column, but it did show a statistically significant difference when we permuted the `‘league’` column when using a p-value cutoff of 0.05.

To show that the distribution of `’goldat15’`  does not depend on the missingness of `’side’`, our first permutation test will have the following hypotheses:

**Null hypothesis**: The distribution of ‘`side’` when ‘`goldat15’` is missing is the same as when it is not missing.

**Alternative hypothesis**: The distribution of `’side’` is not the same when `’goldat15’` is not missing.

Our test statistic will be the total variation distance for the `’side’` column. 

The graph below shows the empirical distribution of the TVDs for `’side’`.

```html
<iframe
  src="assets/perm_test_side.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>
```

As we can see, the observed TVD has a value of `0` and a p-value of `1` which is not below the cutoff value. Thus, we fail to reject the null and this suggests that the missingness of `’goldat15’`may not depend on `’side’`. The reason why we see the integer values of `0` and `1` is because `’side’` is missing as a pair, so the blue counts and the red counts are always equal.

Now we use the same tests and test statistics but with the `’league’` column instead. We will have the same significance level of p \= `0.05`.

**Null hypothesis**: The distribution of  `’league’` when `’goldat15’` is missing is the same as when `’goldat15’` is not missing.

**Alternative hypothesis**: The distribution of  `’league’` when `’goldat15’` is missing is different to when `’goldat15’` is not missing.

Our test statistic will be the total variation distance, or TVD for the `‘league’` column.

```html
<iframe
  src="assets/perm_test_league.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>
```

With an observed TVD of `0.9347` and the p-value is `0`**,** we reject the null hypothesis at the p \= `0.05` significance level, which may suggest that the missingness of `’goldat15’` is missing at random (MAR) with respect to the `’league’` column.

Below is a table showing various stats and aggregates showing which leagues had the most missing values for `’goldat15’`:  
\| league   \|       mean \|   sum \|   count \|  
\|:---------\|-----------:\|------:\|--------:\|  
\| DCup     \| 1          \|     6 \|       6 \|  
\| WLRQ     \| 1          \|    12 \|      12 \|  
\| DCGI     \| 0.450704   \|    64 \|     142 \|  
\| LPL      \| 0.195846   \|   264 \|    1348 \|  
\| LEC      \| 0.00261097 \|     2 \|     766 \|  
\| CBLOL    \| 0          \|     0 \|     598 \|  
\| CD       \| 0          \|     0 \|     516 \|  
\| CCWS     \| 0          \|     0 \|      80 \|

# Hypothesis Testing

In this hypothesis test, we want to assess if there is a significant difference in the distribution of kills at the fifteen-minute mark for winning games between the teams that secured the first dragon (commonly referred to as drake) and the teams that did not.

**Null Hypothesis:** The average kills at fifteen minutes for winning teams that get the first drake is the same as the winning teams that didn’t get the first drake.

**Alternative hypothesis:** The average kills for winning teams for teams that get the first drake is not the same as the team that didn’t get the first drake. 

Our test statistic for this will be the absolute mean difference for both groups of winning teams in their kills after fifteen minutes. 

Our significance level will be 5% or *p* \= `0.05`.

Below are the results of our permutation test in a histogram:

```html
<iframe
  src="assets/perm_test_first_drake_killsat15.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>
```

With 10,000 permutations, the p-value is below 0.0001, so we **reject** the null hypothesis. which may suggest that there is a difference in the average of kills for winning teams that get the first drake at fifteen minutes compared to the teams that win that don’t. This may suggest that those who took the first drake will have more kills at fifteen minutes but importantly, this doesn’t show that taking it will result in more kills, but the teams that are ahead in kills may be more likely to perform the objective. 

# Framing a Prediction Problem

From hypothesis tests and permutations alone, we see that we can gather a lot of information about a game such as whether the winning team had better stats than average based on the match stats after fifteen minutes as seen from the winning teams that got the first drake compared to the winning teams that didn’t. From our previous aggregates we can also see amongst the teams who lost, they usually have lower stats compared to the winning teams at fifteen minutes, which may suggest some strong importance of the first fifteen minutes in determining the result of the game. 

We want to determine how important the first fifteen minutes of the game are, so we want to **classify** whether or not, the team will win or the team will lose, based on their features at fifteen minutes only since it does not make sense for us to try to determine how important the first fifteen minutes are by using data from twenty minutes after start. For our purposes, this means predicting our `’result’` column because it only holds two values: `0` and `1` for losing and winning respectively. Because there can only be two possible results, **binary classification** would be the best for our purposes. 

We will use accuracy as the main metric of choice to evaluate the model because every game has exactly 1 winning team and 1 losing team, so there is no majority to distort the data. F1 will be used as a second choice over precision and recall because false positives and false negatives are equally costly. At the fifteen minute mark, we know kills, gold, xp and cs, but not results such as the total kills, towers, barons, or the game length.

# Baseline Model

### Features

The features that we will use for our baseline model is the `’killsat15’` column and the `’goldat15’` column, both of which are quantitative columns. We don’t have any ordinal or nominal columns, so no encodings were necessary for our baseline model.

### Preprocessing and Pipeline

Since we know that these distributions are bell-shaped and right skewed, we preprocessed the data using a `QuantileTransformer` to make the distributions normal. We then put it in a `Pipeline` and used `LinearRegression` as our main model. Following, we run the predictions through a `Binarizer` with a `threshold=0.5`, so that we only have binary values to finalize if the prediction is considered a win (1) or a loss (0).

### Accuracy and Conclusions For the Baseline Model

Using this model, it achieved a `0.6990` score on accuracy of the training data and a score of `0.7029` on the testing data. Although a 70% accuracy is indeed better than the 50% chance of getting it right from a random pick, we don't consider this baseline a "good" model yet. The training and testing accuracies are nearly identical (`0.6990` vs. `0.7029`), so the model is not overfitting and generalizes to unseen games. We get an F1 score of `0.7020`, meaning that the classes are balanced.

However, a much simpler rule, predicting a win whenever a team's gold difference at 15 minutes (`’golddiffat15’`) is positive, is correct about 74.5% of the time, which beats our model without any training. We believe this is because `’goldat15’` and `’killsat15’` are absolute totals. Our baseline therefore leaves room for improvement, which we address in our final model by adding features that measure each team's advantage over its opponent.

Additionally, we used 5-fold cross-validation on the training set to check that our baseline's performance wasn't dependent on one particular split. The fold accuracies were consistent (about 68-71%), suggesting the model generalizes similarly across subsets of the data.

# Final Model

### Features

Our final model uses 7 features. Four are quantitative (`’golddiffat15’`, `’xpdiffat15’`, `’csdiffat15’` and the engineered `’net_kills’`), one is an engineered binary feature (`’ahead_both’`), and two are nominal columns (`’side’` and `’firstdragon’`) that we one-hot encoded into 0/1 columns.

The baseline used `’goldat15’` and `’killsat15’`, which are absolute totals. A LoL game is a head-to-head contest, so what matters for winning is whether a team is ahead of its opponent, not how much gold it has in absolute terms. Totals also depend on factors unrelated to who is winning, such as the pace of the game, the patch, and many other outside factors. Our new features measure each team's advantage over its opponent:

* `’golddiffat15’`, `’xpdiffat15’` and `’csdiffat15’`: These are each team's gold, experience and creep score differences versus the opposing team. They cancel out conditions both teams share, and gold, experience and farming are the main ways a team converts early play into power (items, levels and map pressure).  
* `’net_kills’` (kills minus deaths at 15 minutes): Each kill gives a team gold and map control, and each death gives the opponent the same. The difference summarizes which team is winning the early fights in a single number.  
* `’ahead_both’` (1 if the team leads in both gold and XP): A lead in both resources suggests the advantage is spread across the map, and not concentrated in a single lane. That kind of lead may be harder for the opponent to recover from.  
* `’side’`: In the 2026 data, blue side teams won about 53.6% of games, so we include it to let the model adjust for this.  
* `’firstdragon’`: Securing the first dragon reflects early map control, so it adds information about the early game beyond gold and XP. We assume the first dragon is secured before the fifteen-minute mark, so it is known at the time of prediction.

We standardized the numeric features because logistic regression is regularized, which makes the model sensitive to feature scale.

### Algorithm and Hyperparameters

Our final model is a logistic regression inside a single Pipeline. It models the probability that a team wins as a function of a weighted sum of the features. It's designed for binary outcomes and outputs probabilities, unlike the baseline's LinearRegression plus Binarizer, which produced scores that could fall outside 0 to 1\.

We tuned two hyperparameters:

* `C`, the inverse regularization strength, to control how much the model penalizes large coefficients. We tried `0.01`, `0.1`, `1` and `10`.  
* **The polynomial degree** of the numeric features (1 or 2), to test whether the effect of a lead is nonlinear or whether leads in different resources compound each other.

We used `GridSearchCV` with 5-fold cross-validation on the training set only, scoring by accuracy. The folds were grouped by `’gameid’` so both teams from the same game stay in the same fold. We refit the best combination on the whole training set and left the test set untouched until the final evaluation.

The best hyperparameters were `C` \= **0.01 and degree 1** (cross-validation accuracy 75.5%). This suggests the relationship between the features and winning is close to linear and benefits from some regularization. All eight combinations scored within about 0.2 percentage points, so the model isn't sensitive to these choices.

### Improvement Over the Baseline Model

On the same train/test split, accuracy rose from **70.3%** for the baseline to **74.8%** for the final model, an improvement of about 4.5 percentage points. Training accuracy was 75.5%, so the model generalizes to unseen games. We believe most of the gain comes from switching to relative features, which tell the model who is ahead. The test F1 score is 0.743.

The confusion matrix below shows how accurate our final model was.

```html
<iframe
  src="assets/confusion_matrix2.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>
```

# Fairness Analysis

To see if our model is fair amongst groups, one of the first choices that we can choose is to see if the model is fair by using the blue side and the red side as the two different groups. Our metric of choice will be **accuracy**.

**Null hypothesis**: The model is fair and its accuracy for the blue side and the red side are the same, with any differences due to random chance.

**Alternative hypothesis**: The model's accuracy for the blue side and the red side is different, making it unfair.

We will use a significance level of `p=0.05`.

Our test statistic will be the **absolute difference in accuracy** between the blue side and the red side.

The p-value is **0.3502**, so we **fail to reject** the null hypothesis. The observed 1.5-point difference in accuracy between sides is consistent with random chance, so we have no evidence that the model is less accurate for one side.

### This is the end of the project. Thank you for reading.