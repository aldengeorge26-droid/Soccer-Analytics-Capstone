# What Makes a Good Shot? Expected Goals in Europe's Big Four Leagues, 2015/16

**Brian Quevillon\*, Alden George\*, Brian D'Alelio\*, Anthony Dominici\***

\* *Each author contributed equally to the design, coding & development, analysis, and writing of this project.*

**Team Beta** | DSE6311 Capstone | December 18, 2026

<img src="figures/statsbomb_logo.png" width="220">

*Data provided by StatsBomb (StatsBomb Open Data, <https://github.com/hudl/open-data>).*

| Item | Detail |
|---|---|
| **GitHub repository** | <https://github.com/aldengeorge26-droid/Soccer-Analytics-Capstone> |
| **Data source** | StatsBomb Open Data (credited with name and logo above) |

## Abstract

Goals alone can give a misleading picture of a team's attacking performance. A team can create good chances and still struggle to score. We built an expected goals (xG) model to estimate the probability of each shot becoming a goal, using 37,443 non-penalty shots from the 2015/16 Premier League, La Liga, Serie A and Ligue 1 seasons in StatsBomb's open data. We started with shot location, then tested whether defensive positioning, build-up measurements and shot context improved predictions on later matches. Defensive positioning made the biggest difference. Measurements of what happened between receiving the ball and shooting added little, but shot details such as body part and play pattern improved predictions further. Our best model, a logistic regression, was well calibrated on validation matches, performed similarly to a random forest and came close to StatsBomb's own xG estimates. The results also showed that location-only predictions were too high for headers and too low for counterattacks. The full model also gave better scoring probabilities than Model A on the reserved matches. It slightly underestimated goals in each league. We would want to test it on other seasons before using it for club decisions.

## Introduction

### Background

Goals are rare in soccer, so a few deflections, saves or missed chances can change how a team's season looks. Clubs often judge teams and players based on results, which can lead to costly decisions, such as dismissing a coach whose team creates good chances but struggles to finish them (Brechot & Flepp, 2020). Expected goals (xG) estimates the probability that a shot becomes a goal, helping separate the quality of scoring chances from finishing and luck. Research has shown that xG predicts future team success better than goals or shot totals (Mead et al., 2023). Clubs have also used this type of analysis in major decisions. Liverpool, for example, used chance quality analysis when evaluating Jürgen Klopp before hiring him (Schoenfeld, 2019).

Previous research has found that shot distance and angle are among the strongest predictors of scoring (Rathke, 2017). Models that also consider the positions of defenders and the goalkeeper have performed better than models based on location alone (Lucey et al., 2015; Anzer & Bauer, 2021). This matters to coaching staff because shot location does not tell the whole story. How a chance develops and where defenders are positioned also affect its quality, and these are the parts of a chance that coaches can influence.

Our stakeholder is a top English club that wants to compare its attacking play with similar clubs across Europe. Our primary objective was prediction: to build an xG model that gives each shot a realistic probability of becoming a goal. We used 37,443 non-penalty shots from the 2015/16 Premier League, La Liga, Serie A and Ligue 1 seasons after cleaning. Understanding which shot characteristics are associated with scoring and comparing players' finishing against the quality of their chances were secondary uses of the model. Because our focus was prediction, the results show which types of chances were more likely to produce goals, not what directly causes a goal to be scored.

### Question

Which characteristics of a shot, including where it was taken, how the chance was created and what the defense looked like, best predicted its probability of becoming a goal?

We focused on prediction because the club needed realistic scoring probabilities to compare across teams, players and leagues. Our question looked at three things that coaching staff could use: where players shoot from, how chances are created and how defenders are positioned when a shot is taken.

### Hypothesis

Previous research found that shot distance, angle and the positions of defenders and the goalkeeper are related to scoring (Rathke, 2017; Lucey et al., 2015; Anzer & Bauer, 2021). We expected these factors to matter because they affect how much of the goal is open to the shooter. We also thought that how the chance was created might be related to scoring.

The reasoning was mostly geometric. Shots taken closer to goal and from central positions generally give the shooter a better angle. Defenders and the goalkeeper can block parts of the goal, meaning two shots from the same location may have different chances of scoring. We also wanted to look at what happened before the shot. A quick attacking move might catch defenders out of position and create a better chance, even if the shot is taken from the same spot. These factors matched the features available in our data: shot location, player positions in the freeze frame and events leading up to the shot.

### Prediction

We predicted that adding feature groups in stages would improve the model's probabilities on later matches from the same season. Model A used only shot distance and angle. Model B added defensive positioning from the freeze-frame data, Model C added build-up features, and Model D, the full model, added shot context such as body part, technique and play pattern.

We expected each model to lower validation log loss and Brier score compared with the previous model. Log loss and Brier score measure how close each predicted probability is to what actually happened, which matters more for xG than simply ranking shots from best to worst. If adding a group of features did not improve those scores, it would suggest that the new information added little beyond the earlier model.

We used chronological cross-validation to test the models on later matches while keeping shots from the same match together. Since many of the same teams and players appeared in both training and validation, this tested predictions on later matches involving familiar teams and players, not completely new teams or seasons.

Comparing the models in stages helped us see which feature groups improved predictions beyond shot location. We also planned to use feature importance to help explain the predictions to coaching staff, but not as evidence for our hypothesis, since a feature can rank highly without improving predictions on later matches. Every model was compared with a constant baseline that predicted the goal rate from its training fold for every shot.

## Data

### Data Acquisition

We used StatsBomb Open Data (StatsBomb, 2024), a free public collection of professional soccer match data. StatsBomb analysts record on-ball events such as passes, carries, dribbles and shots, along with their locations, timing and the players involved. This dataset was a good fit for our question for two reasons. First, shots include freeze frames showing the positions of visible players when the shot was taken. This gave us information about defenders and goalkeeper positioning that shot location alone could not provide. Second, the event data allowed us to examine what happened before a shot, including how much time passed between receiving the ball and shooting when a usable receipt could be identified.

We limited the data to the 2015/16 Premier League, La Liga, Serie A and Ligue 1 seasons. These leagues provided nearly complete seasons rather than tournaments or data covering only certain teams. La Liga, the Premier League and Serie A included all 380 matches, while Ligue 1 included 377. Using four leagues gave us a broader range of shots and matched the club's goal of comparing its attacking play with similar clubs across Europe.

The `load_statsbomb_data_01` notebook read the public JSON files and built a table with one row per shot. We linked these shots to match records using `match_id`. After cleaning (see Cleaning), the final dataset contained 37,443 shots from 1,517 matches, including 3,553 goals, for a goal rate of 9.5%. The cleaned dataset had 40 columns. StatsBomb uses a 120 by 80 coordinate system, with the center of the goal at (120, 40). All distances in this report are measured in coordinate units.

**Target variable.** Our target was `is_goal`, which equals 1 when a shot resulted in a goal and 0 if not. We created it using StatsBomb's recorded shot outcome. Own goals were not included because they are not recorded as shots.

**Choice of variables.** We selected variables based on our research question and the information available in StatsBomb:

- **Shot location:** Distance and angle to goal, which are well-established predictors of scoring (Rathke, 2017).
- **Defensive positioning:** Defenders, teammates and the goalkeeper in the shooting lane, how much of the goal was open, and the goalkeeper's distance from the goal and shooter. These were calculated using freeze-frame positions. Previous research found that player positioning can improve predictions beyond shot location (Lucey et al., 2015; Anzer & Bauer, 2021).
- **Build-up:** The time between receiving the ball and shooting, along with how far the shooter moved during that time, plus a flag marking shots where these could not be measured. These features helped describe how the chance developed.
- **Shot context:** Shot type, body part, technique, play pattern and other information recorded by StatsBomb, including whether the shooter was under pressure or took the shot first time.

We excluded information that would only be known after the shot, such as where the ball ended up, whether it was deflected and the final match score. StatsBomb's xG was used only as a reference point and never as a predictor. Its features and training data are not public and may include these same matches, so using it as an input could have brought outcome information into our model and left us unable to explain which shot characteristics drove our predictions. Appendix A lists each variable, its definition, data type and how it was used.

**Data collection caveats.** There were three limitations worth noting. First, freeze frames were built by analysts who marked the positions of visible players from broadcast footage. Players outside the camera view were not recorded, and the recorded positions were estimates rather than precise tracking data. In 32 shots, the goalkeeper was missing from the freeze frame, even though 19 of those shots were recorded as saves. Because our defensive positioning features were calculated from these freeze frames, small differences in player placement could affect measurements such as defenders in the lane or the share of the goal left open. Second, events were also tagged by human analysts, so judgment calls, such as whether a shooter was under pressure, may have been recorded differently across matches. Third, our data covered only one men's season from 2015/16, so the results may not apply equally to other seasons or competitions. We discuss these limitations further in the Discussion section.

### Cleaning

We completed the cleaning and feature creation in `load_statsbomb_data_01` and `initial_eda_02`, with additional checks for unusual shots in `initial_eda_03`. These notebooks can be run in order to reproduce our work. Table B1 summarizes the shots we removed.

**Selecting the leagues.** The original data contained 108,281 shots. We removed shots from 274 matches without a matching match record and excluded women's competitions, leaving 66,854 men's shots from 2,651 matches. We then checked how many matches and teams were available for each competition and season. The 2015/16 Premier League, La Liga and Serie A each had all 380 matches, while Ligue 1 had 377. The other competitions were tournaments, partial seasons or seasons covering only one team. Keeping these four leagues left 37,888 shots from 1,517 matches. We assumed the three missing Ligue 1 matches would not have much effect on our results.

**Shot location, distance and angle.** StatsBomb stored shot locations as coordinate pairs in text form, so we separated them into x and y values. We calculated shot distance as the straight-line distance to the center of the goal at (120, 40). Shot angle was calculated using the two goalposts at (120, 36) and (120, 44). We checked these calculations using all 400 penalties, which are taken from a known spot 12 coordinate units from goal. Their average distance was 11.95 units, and their average angle was 37.0 degrees, both close to the expected values.

**Removing penalties.** We removed all 400 penalties because they are taken from a fixed position with only the goalkeeper defending. About 75% were scored, compared with 9.5% of other shots. Including them would have mixed a very different type of chance into our model of open-play and set-piece shots.

**Freeze-frame features.** We used the freeze frames to create a shooting lane, defined as the triangle between the shooter and the two goalposts. We counted defenders, teammates and the goalkeeper within that area. Since StatsBomb records players as points, we assumed each outfield player blocked about 1 coordinate unit of goal width and the goalkeeper blocked about 2. We used these measurements to estimate how much of the goal was open. We also calculated the goalkeeper's distance from the goal and from the shooter.

Every shot had a freeze frame, but 32 had no goalkeeper visible. None were recorded as open goals, and 19 were recorded as saves, which requires a goalkeeper. Since these were likely missing goalkeeper positions rather than empty nets, we removed the 32 shots.

**True and False flags.** StatsBomb records flags such as `under_pressure` and `shot_first_time` when they are true and leaves them blank otherwise. We filled these blanks with False, assuming a missing flag meant the situation did not occur.

**Impossible values and rare shot types.** We checked for shots outside the pitch, negative distances or angles, and freeze frames with more players than possible. We found seven shots taken directly from corners, including one recorded beyond the goal line. We removed all seven because there were too few examples for the model to learn from. No other impossible values were found.

**Unusual but real shots.** In `initial_eda_03`, we reviewed shots with extreme values to see whether they were errors. None were, so we kept them all. For example, 272 shots had the goalkeeper farther from goal than the shooter, and 64% were scored. Another 44 shots were taken from the shooter's own half, and none were scored. These were unusual, but removing them would have left out situations the model should still account for.

**Duplicates.** We checked the unique StatsBomb event `id` for every shot and found no duplicate shots or rows.

**Build-up features.** For shots following an assisting pass, we linked the pass to the shot using `match_id` and `key_pass_id`. We then identified when the shooter received the ball and calculated the time and distance between receiving it and shooting. Six shots had an assisting pass but no valid linked receipt, so we removed them.

About 28% of the remaining shots had no receipt measurements. Most had no assisting pass, such as rebounds or shots after a dribble. Another 15 had an on-ball event between the receipt and the shot. We kept these shots because their other features were complete, and the missing measurements could also tell us something about how the chance developed.

During preprocessing, we filled missing receipt values with zero and used `receipt_measurements_missing` to identify which shots had missing data. We compared this with median filling and with dropping the receipt features. All three approaches produced nearly identical log loss and Brier scores across five validation folds (Table B3). We chose zero filling with a missingness flag because it retained the receipt information and allowed the model to distinguish missing measurements from actual zeros. However, zero filling could still create misleading relationships, so we would need to check this again before using the model in production.

**Target variable.** Finally, we created `is_goal` from the recorded shot outcome. After cleaning, the dataset contained 37,443 shots and 3,553 goals, giving us a goal rate of 9.5%.

### Data Exploration

We used the 29,895 training shots for our exploratory analysis, keeping the test matches separate from feature selection and model development. The test set appears here only when comparing goal rates between the training and test periods, both overall and by league. Because only 9.3% of training shots were goals, we compared goal rates across groups rather than looking at individual shot outcomes, and each table shows the number of shots and goals so small groups are easy to spot. We grouped distance, goal openness and receipt timing into fixed ranges chosen in advance, not ranges picked to make differences look larger. The analysis is in `EDA_unsupervised_05`, and summaries of every predictor are in Appendix B (Tables B9 and B10).

We focused on the variables most closely tied to our question. Shot distance and angle formed our location-only baseline, and we focused on distance here because it showed the strongest relationship with scoring. Share of goal open estimated how much of the goal mouth was left unblocked by opponents, and receipt-to-shot time described how the chance developed. We also looked at goal rates by month because our test matches came from the end of the season. The median training shot was taken 19.3 coordinate units from goal, with the middle half between 12.5 and 26.2 units (Table B9). Several categories were rare, including open-goal shots (1.0%) and shots with a body part other than the head or feet (0.2%), so the model had few examples of these to learn from (Table B10).

**Distance.** Goal rates fell sharply as shots were taken farther from goal (Table 1). Nearly a quarter of shots within 10 coordinate units were scored, compared with 11.0% between 10 and 20 units and under 4% beyond 20 units. The largest drop was between the two closest bands, which gave us a reason to check whether Model A needed a nonlinear distance term (Figure M3). This supported using distance as the foundation of Model A.

**Table 1. Goal rate by shot distance (training shots, n = 29,895).** Distances are in StatsBomb coordinate units. Goal rate is goals divided by shots in each band.

| Distance band | Shots | Goals | Goal rate |
|---|---:|---:|---:|
| 10 or less | 4,525 | 1,104 | 24.4% |
| Over 10 through 20 | 11,201 | 1,234 | 11.0% |
| Over 20 through 30 | 10,475 | 384 | 3.7% |
| Over 30 | 3,694 | 66 | 1.8% |

**Share of goal open.** Because distance is so strongly related to scoring, we compared goal openness within the same distance bands (Table 2). Close to goal, openness made a large difference: within 10 units, the goal rate rose from 11.9% when less than a third of the goal was open to 35.8% when more than two thirds was open. Beyond 20 units, openness made little difference, with goal rates between 1.6% and 4.0%. Between 10 and 20 units the pattern was less consistent, as shots with moderate openness scored more often than shots with high openness. These results were consistent with our hypothesis that defensive positioning could add information beyond location, mainly for shots near goal, which is why the freeze frame features formed their own stage in the staged models.

**Table 2. Goal rate by share of goal open within distance bands (training shots, n = 29,895).** Goal openness is the share of the goal not blocked by opponents, grouped as low (33.3% or less), moderate (over 33.3% through 66.7%) and high (over 66.7%).

| Distance band | Goal openness | Shots | Goals | Goal rate |
|---|---|---:|---:|---:|
| 10 or less | Low | 1,244 | 148 | 11.9% |
| 10 or less | Moderate | 1,785 | 421 | 23.6% |
| 10 or less | High | 1,496 | 535 | 35.8% |
| Over 10 through 20 | Low | 3,610 | 241 | 6.7% |
| Over 10 through 20 | Moderate | 4,843 | 687 | 14.2% |
| Over 10 through 20 | High | 2,748 | 306 | 11.1% |
| Over 20 through 30 | Low | 3,941 | 125 | 3.2% |
| Over 20 through 30 | Moderate | 4,089 | 162 | 4.0% |
| Over 20 through 30 | High | 2,445 | 97 | 4.0% |
| Over 30 | Low | 1,216 | 20 | 1.6% |
| Over 30 | Moderate | 1,569 | 27 | 1.7% |
| Over 30 | High | 909 | 19 | 2.1% |

**Receipt-to-shot time.** Among shots with a linked receipt, quicker shots tended to score less often than slower ones within 20 units (Table 3). Between 10 and 20 units, shots taken within half a second scored 9.2% of the time, compared with 13.5% for shots taken between 0.5 and 2 seconds. We treated this pattern with caution for two reasons. First, 54.2% of the quickest shots were first-time shots, compared with 3.8% of shots taken between 0.5 and 2 seconds, so the difference may reflect shooting without a touch rather than timing itself. Second, the slower close-range groups were small, with only 149 and 36 shots, so their goal rates are uncertain. For these reasons we kept the receipt features in the model alongside `shot_first_time`, rather than drawing conclusions about timing from this table alone.

**Table 3. Goal rate by receipt-to-shot time within distance bands (training shots with a linked receipt, n = 21,518).** Receipt-to-shot time is the seconds between receiving the assisting pass and shooting. Shots without a linked receipt are excluded rather than counted as zero seconds.

| Distance band | Receipt-to-shot time (seconds) | Shots | Goals | Goal rate |
|---|---|---:|---:|---:|
| 10 or less | 0.5 or less | 3,510 | 736 | 21.0% |
| 10 or less | Over 0.5 through 2 | 149 | 58 | 38.9% |
| 10 or less | Over 2 | 36 | 12 | 33.3% |
| Over 10 through 20 | 0.5 or less | 5,293 | 485 | 9.2% |
| Over 10 through 20 | Over 0.5 through 2 | 2,289 | 309 | 13.5% |
| Over 10 through 20 | Over 2 | 1,225 | 155 | 12.7% |
| Over 20 through 30 | 0.5 or less | 1,647 | 70 | 4.3% |
| Over 20 through 30 | Over 0.5 through 2 | 2,602 | 80 | 3.1% |
| Over 20 through 30 | Over 2 | 2,572 | 92 | 3.6% |
| Over 30 | 0.5 or less | 247 | 4 | 1.6% |
| Over 30 | Over 0.5 through 2 | 999 | 12 | 1.2% |
| Over 30 | Over 2 | 949 | 14 | 1.5% |

**Changes over the season.** Because our test matches came from the end of the season, we checked whether scoring changed over time (Figure 1). The goal rate rose from 9.0% between August and December (17,731 shots) to 9.8% between January and March (12,110 shots), though individual months varied, while median shot distance fell from 20.1 units in August to about 19.0 units from November onward. Shots per match stayed between 23.9 and 26.0. The test goal rate of 10.1% continued this trend and was higher than the training rate in all four leagues (Table B6), showing that the increase was not limited to one league. Shots being taken slightly closer to goal may explain part of the rise. We did not adjust the test data, since a model used by the club would face the same kind of shift. Model D slightly underestimated scoring in all four leagues in the final test (Table M7). The change in goal rates over the season may help explain why.

<img src="figures/goal_rate_by_month.png" width="700">

**Figure 1. Goal rate (left, blue) and median shot distance in coordinate units (right, orange) by month (training shots, August 2015 to March 2016, n = 29,841).** Each point is one month. April is excluded because only April 1 was part of the training period (2 matches, 54 shots).

**Play pattern and body part.** Most play patterns scored close to the 9.3% average, but counterattacks stood out at 15.8%, well above every other common pattern (Table 4). Possessions that started from corners scored slightly below average (8.3%). Headers scored more often than shots with either foot (10.7% against 9.1% and 8.7%), possibly because headers tend to come from close range. Their goal rate was lower than their location alone would suggest, as the location-only model overrated them (Figure M4). The "Other" categories had the highest rates, but with only 35 and 70 shots, they are too small to interpret. These differences helped explain why we added shot context in Model D, since location alone could not account for all the differences between shot types.

**Table 4. Goal rate by play pattern and body part (training shots, n = 29,895).** Play pattern describes how the possession leading to the shot began, so "From Free Kick" includes every shot in a possession that started with a free kick, not only shots taken directly from free kicks. Categories are sorted by number of shots. "Other" categories had fewer than 100 shots, so their goal rates are unreliable.

| Group | Category | Shots | Goals | Goal rate |
|---|---|---:|---:|---:|
| Play pattern | Regular Play | 10,086 | 979 | 9.7% |
| Play pattern | From Free Kick | 6,277 | 561 | 8.9% |
| Play pattern | From Throw In | 5,382 | 457 | 8.5% |
| Play pattern | From Corner | 4,755 | 396 | 8.3% |
| Play pattern | From Counter | 1,352 | 214 | 15.8% |
| Play pattern | From Goal Kick | 1,168 | 104 | 8.9% |
| Play pattern | From Keeper | 500 | 40 | 8.0% |
| Play pattern | From Kick Off | 340 | 29 | 8.5% |
| Play pattern | Other | 35 | 8 | 22.9% |
| Body part | Right Foot | 15,531 | 1,421 | 9.1% |
| Body part | Left Foot | 9,414 | 820 | 8.7% |
| Body part | Head | 4,880 | 520 | 10.7% |
| Body part | Other | 70 | 27 | 38.6% |

**What this means for the coaching staff.** These patterns describe which chances tended to produce goals, not what causes a goal, but several are worth reviewing with the coaching staff. The value of a clear view of goal was concentrated close to goal: a shot within 10 units with most of the goal open scored about three times as often as one from the same range with most of the goal blocked (Table 2). This suggests that patterns of play that pull defenders out of the shooting lane before a close-range shot, such as cutbacks to an unmarked runner, may be worth more than simply getting the ball into the box. Long-range shots rarely scored whatever the defensive setup, so shots from beyond 20 units may be worth questioning when a pass could lead to a closer chance (Table 1). Counterattacks scored more often than any other common play pattern (Table 4), so the staff may want to review how often the team creates and finishes these transitions compared with similar clubs. Finally, the timing results do not yet support advice about shooting quickly or taking an extra touch, because the pattern was mixed with first-time shooting and some groups were small (Table 3).

## Models

### Algorithm Selections

We used the same chronological split of the 37,443 cleaned non-penalty shots throughout. The training set included 29,895 shots from 1,213 matches before April 2, 2016. We saved the newest 20% of matches (7,548 shots from 304 matches) for the final test (Table B2). All distances are in StatsBomb coordinate units on the 120 × 80 pitch.

#### Unsupervised Model: K-Means Clustering

**Why we chose it.** Coaches already talk about kinds of chances, like a tap-in or a long shot through a crowd. We used k-means to see whether shots fall into groups like that on their own, without the model knowing which shots were goals. Clear groups could give the coaching staff a simple way to describe chance quality, and the labels might help the supervised models. K-means suits our numeric location and freeze-frame features, is easy to explain and scales well. We used PCA alongside it to picture the clusters and to check which features overlap. We did not assume clustering would help prediction, so we tested it.

**Features, preprocessing and settings.** We fit k-means on the training shots only, using `shot_distance`, `shot_angle`, `defenders_in_lane`, `teammates_in_lane`, `percent_of_goal_open`, `goalkeeper_distance_from_goal` and `goalkeeper_distance_to_shooter`. We left out `is_goal` and StatsBomb's xG so the outcome could not shape the groups. We also left out the receipt features, because 28% of shots have no linked receipt and their filled zeros would form a cluster of their own. Shot angle and goalkeeper distance from goal were log(1 + x) transformed because of their strong right skew (2.27 and 4.13, Table B9), and all seven features were standardized. We used scikit-learn `KMeans` for K = 2 to 10 with `n_init = 20` and `random_state = 123`, and scored each K with inertia and the average silhouette score on a random sample of 5,000 shots (`random_state = 123`). The code is in `EDA_unsupervised_05.ipynb`.

**Choosing K.** The elbow plot had no sharp bend (Figure M1). The silhouette score was 0.266 at K = 2 and 0.264 at K = 3, then fell to 0.226 at K = 4 and stayed below 0.24. We chose K = 3 because it scored almost as well as K = 2 and gave one more shot type to study.

<img src="figures/kmeans_choose_k.png" width="616">

**Figure M1. Elbow method and average silhouette score for K = 2 through 10 (training shots, n = 29,895).** The left panel (red) shows inertia, the total squared distance from each shot to its cluster center, where lower means tighter clusters. The right panel (blue) shows the average silhouette score for 5,000 sampled shots, where values near 1 mean shots sit clearly in their own cluster and values near 0 mean clusters overlap.

**Assumptions and how we tested them.** K-means assumes features are on comparable scales, that groups are roughly round and similar in spread, and that the answer does not depend on the random start. We handled scale with the log transforms and standardization. We tested the random start by refitting with five other seeds, and the adjusted Rand index (1.0 means identical labels) ranged from 0.987 to 1.000, so the solution is stable. The round-groups assumption was only partly met. Silhouette scores stayed below 0.27, and a plot of the first two principal components showed the clusters as touching regions of one continuous cloud. We therefore treat the clusters as a summary, not as natural categories.

**What the clusters show.** The clusters match recognizable shot types (Table M1). Close-range shots (43.3%) scored 17.2% of the time, long-range shots with an open lane (42.4%) scored 3.2%, and long-range shots through a crowded lane (14.3%) scored 3.8%. Goal rates were added only after fitting. Headers make up 35.8% of the close-range cluster (16.3% overall), and direct free kicks make up 25.6% of the crowded cluster (4.6% overall). Those free kicks explain the crowded cluster's slightly higher rate, since among open-play shots it scored less often than the open-lane cluster (2.7% against 3.1%).

**Table M1. K-means cluster profiles (K = 3, training shots, n = 29,895).** Values are medians in original units (coordinate units, or degrees for angle). Goal rate, header share and free-kick share were calculated after clustering.

| Cluster | Shots (share) | Distance | Angle | Defenders / teammates in lane | Goal open | Keeper to shooter | Headers | Free kicks | Goal rate |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 0, Close range | 12,929 (43.3%) | 11.8 | 32.0 | 0 / 0 | 52.7% | 8.5 | 35.8% | 0.0% | 17.2% |
| 1, Long, open lane | 12,678 (42.4%) | 25.1 | 15.1 | 0 / 0 | 51.1% | 21.8 | 0.4% | 2.3% | 3.2% |
| 2, Long, crowded lane | 4,288 (14.3%) | 25.7 | 16.7 | 2 / 1 | 22.5% | 23.7 | 4.6% | 25.6% | 3.8% |

**Did the clusters help prediction?** We compared three logistic regressions on the five chronological folds, refitting scaling and k-means inside each fold. Adding cluster labels to the seven features lowered mean validation log loss only from 0.2573 to 0.2563, which is small next to the fold-to-fold spread of about 0.02, and the labels alone did much worse (0.2843). Because K was chosen on the full training set, we treat this as exploratory.

**What we did with the results.** We did not use the labels as predictors. The small gain likely comes from the labels roughly bending the distance curve, which a spline on distance can do more directly. PCA proved more useful: its last component explained only 0.1% of the variance and was built from shot distance and goalkeeper-to-shooter distance with opposite signs (Table B13), showing the two carry nearly the same information. For coaches, the groups are still a plain summary: close-range chances score about one time in six, and long shots about one time in thirty whether the lane is open or not.

#### Baseline Models

**Why these models.** We fit three baselines on the same folds. The **constant rate** gives every shot its training fold's goal rate and is the "no information" floor. **Model A**, our main baseline, is a logistic regression on `shot_distance` and `shot_angle`, the best-known drivers of scoring (Rathke, 2017). Logistic regression gives probabilities directly and has coefficients a coaching staff can understand. The **full logistic regression** uses all 37 encoded predictors (Table A2) as a first look at the room above Model A, not as a tuned final model. StatsBomb's xG was scored on the same shots as a reference only and is never an input.

**Validation and settings.** We used five-fold time-series cross-validation (scikit-learn `TimeSeriesSplit` on sorted match dates, Table B4), so each fold trains on earlier matches and validates on later ones, and a match never sits on both sides. This gives out-of-fold predictions for 24,157 shots from 987 matches. We learned category levels, grouped techniques with fewer than 150 examples and fitted the scaler using each fold's training data. Missing receipt values were filled with zero and flagged (Table B8). Both regressions use `StandardScaler` plus `LogisticRegression` with an L2 penalty, C = 0.1 and `max_iter = 5000`. C was chosen from 0.01, 0.1, 1 and 10 on the same folds (Table B5). Only 9.5% of shots are goals, so accuracy would mislead. Our main metric is log loss, supported by Brier score, AUC and calibration, which matters most because coaches add up xG values. Confidence intervals come from resampling whole matches 1,000 times (`numpy` seed 6311). The code is in `Baseline Models Report/baseline_models_06.ipynb`.

**Results.** Model A beat the constant rate in all five folds, lowering mean log loss from 0.3144 to 0.2756, and the full model beat Model A in all five folds, reaching 0.2507 (Table M2). The paired bootstrap differences were 0.0388 (95% CI 0.0354 to 0.0421) for Model A over the constant rate and 0.0249 (0.0221 to 0.0278) for the full model over Model A. StatsBomb's xG stayed ahead of our full model by only 0.0044 (0.0023 to 0.0065). In an unpenalized refit on all training shots, each extra coordinate unit of distance multiplies the odds of a goal by 0.928 (about 7% lower), and each extra degree of angle by 1.022 (about 2% higher).

**Table M2. Baseline results on the validation folds (24,157 shots from 987 matches).** Log loss, Brier and AUC are means across five folds; lower log loss and Brier are better. The interval comes from resampling whole matches 1,000 times. A calibration slope of 1 is ideal. The observed goal rate was 9.5%.

| Model | Log loss (95% CI) | Brier | AUC | Mean predicted | Calibration slope |
|---|---:|---:|---:|---:|---:|
| Constant rate | 0.314 (0.305 to 0.323) | 0.086 | 0.500 | 9.0% | Not applicable |
| Model A | 0.276 (0.267 to 0.284) | 0.078 | 0.753 | 9.3% | 1.05 |
| Full logistic regression | 0.251 (0.243 to 0.259) | 0.071 | 0.812 | 9.4% | 1.01 |
| StatsBomb xG (reference) | 0.246 (0.238 to 0.254) | 0.070 | 0.820 | 9.2% | 1.05 |

**Calibration and overfitting.** All models sit close to the diagonal (Figure M2). Model A had trouble separating the highest-quality chances. Its highest group averaged 29.3% predicted and 29.6% observed, while the full model's highest group averaged 38.3% predicted and 39.2% observed. We checked overfitting by scoring only unseen later matches, by confirming the gains held in every fold, and by training Model A on three leagues and scoring the fourth. It beat the constant rate in every league (AUC 0.735 to 0.763), using the separate league splits in Table B7. The full model's validation calibration slope was 1.01, close to the ideal value of 1. A slope below 1 would indicate that its predictions tend to be too extreme.

<img src="figures/fig1_calibration.png" width="396">

**Figure M2. Calibration on the validation shots.** Shots were split into ten equal-size groups by predicted probability. Each dot plots a group's mean prediction against its share of goals: blue is Model A, orange the full logistic regression and green StatsBomb xG. The dashed diagonal is perfect calibration, and the solid gray line is the constant rate at 9.5%.

**Assumptions and how we tested them.** Table M3 lists each logistic regression assumption and our check. The weakest is linearity. Distance follows a straight line except for the closest shots, while angle bends clearly, with little gain past about 25 degrees (Figure M3). Log versions did not improve validation log loss (0.2761 to 0.2765 against 0.2756), so we kept Model A simple and plan splines. We kept the unusual shots found in `initial_eda_03` because they are real plays (Appendix B).

**Table M3. Logistic regression assumption checks (training shots, n = 29,895).** VIF above about 10 signals strong overlap. Box-Tidwell adds an x·log(x) term and tests whether it is needed.

| Assumption | Check | Result | Action |
|---|---|---|---|
| Straight-line link to log-odds | Binned plots (Figure M3), Box-Tidwell | Both bend (distance p = 0.0007, angle p = 0.012) | Log terms did not help; splines planned |
| Predictors not too related | VIF | Model A: 2.3. Full model: 92.3 for distance, 88.7 for keeper-to-shooter, others under 5.5 | L2 keeps predictions stable; fix planned |
| Independent observations | Design | Shots in a match are related | Matches kept together; match bootstrap |
| Enough goals per predictor | Smallest fold | 491 goals: 245 per predictor (Model A), 13 (full) | Above the rule of 10 |

<img src="figures/fig2_linearity.png" width="616">

**Figure M3. Linearity check for Model A.** Training shots were split into 20 equal-size groups by distance (left, coordinate units) and angle (right, degrees). Black dots are each group's observed log-odds of a goal, and the blue line is Model A's fit with the other predictor at its median. Dots that curve away from the line show where the straight-line assumption fails.

**Where Model A goes wrong.** Model A treats a header and a shot with the foot from the same spot as equal, so it predicted 18.9% for headers that scored 10.9%, and it overpredicted shots after corners (14.1% against 8.5%). Counterattacks scored 16.2% but were predicted at 8.3%, since location cannot show a defense out of position, and direct free kicks were underpredicted (3.1% against 6.7%). The full model lands within about one point in each group (Figure M4). Location is a useful starting point. The full model's improved predictions suggest that other shot details matter, which we examine in stages below.

<img src="figures/fig3_error_by_group.png" width="550">

**Figure M4. Observed goal rate and average prediction by shot group (validation folds).** Black dots are observed goal rates, blue dots Model A's average prediction and orange diamonds the full model's. Shot counts are in parentheses, and a long gray bar means at least one model is far from what happened.

#### Staged Logistic Regression and Random Forest

We used logistic regression and random forest to estimate each shot's chance of scoring. Model A used distance and angle. We added the freeze-frame features in Model B, the receipt measurements and missing-value flag in Model C, and shot context in Model D. We chose random forest to see if interactions and nonlinear relationships could improve the predictions. For example, the amount of goal left open may matter more close to goal than farther out.

We used the same five chronological folds for both algorithms. We grouped rare categories using each fold's training data and filled missing receipt measurements with zero and a flag. Logistic regression also used standardized predictors. We tested C values of 0.01, 0.1, 1 and 10 for each stage and six settings for the forest. Each forest averaged 150 trees fitted to bootstrap samples, with a random subset of predictors considered at each split (the square root of the number of predictors). We limited depth and set a minimum leaf size to control complexity. The random seed was 123. Model settings were chosen by mean validation log loss.

**Table M4. Supervised model comparison across five chronological validation folds (24,157 shots).** Lower log loss and Brier score are better. Higher ROC AUC is better. C is the logistic regression regularization setting.

| Model | Logistic C | Mean log loss | Mean Brier score | Mean ROC AUC |
|---|---:|---:|---:|---:|
| A — Distance and angle | 10 | 0.2756 | 0.0777 | 0.7530 |
| B — Add freeze-frame measurements | 0.1 | 0.2595 | 0.0733 | 0.7953 |
| C — Add receipt-to-shot measurements | 0.1 | 0.2592 | 0.0732 | 0.7955 |
| D — Add shot context | 0.1 | **0.2507** | **0.0712** | **0.8118** |
| Random forest | — | 0.2518 | 0.0713 | 0.8091 |

Adding freeze-frame measurements produced the biggest improvement in validation log loss (Table M4). The receipt measurements made little difference once location and defensive positioning were included. Adding shot context improved the predictions further. Model D had the strongest average validation results, with a log loss of 0.2507 compared with the forest's 0.2518. The forest scored better in two of the five folds, so the difference was small.

Figure M5 shows how closely predicted probabilities matched goal rates for both models. In the forest's highest-probability group, shots had an average predicted chance of 36.7% and an observed goal rate of 40.0%. We chose Model D based on its validation scores and the ability to interpret its coefficients. We fixed the model settings before scoring the test matches.

<img src="figures/fig5_supervised_calibration.png" width="500">

**Figure M5. Validation calibration for Model D and the tuned random forest.** Each point represents one of ten roughly equal-size groups ranked by predicted probability. Blue represents Model D and orange represents random forest. The dashed diagonal represents matching predicted and observed goal rates.

**Table M5. Random forest tuning results.** Scores are averages across five chronological validation folds. Each forest uses 150 trees.

| Maximum depth | Minimum shots per leaf | Mean log loss | Mean Brier score | Mean ROC AUC |
|---:|---:|---:|---:|---:|
| 8 | 10 | 0.2527 | 0.0716 | 0.8102 |
| 8 | 30 | 0.2537 | 0.0720 | 0.8095 |
| 16 | 10 | **0.2518** | **0.0713** | 0.8091 |
| 16 | 30 | 0.2526 | 0.0718 | **0.8103** |
| Unlimited | 10 | 0.2519 | **0.0713** | 0.8091 |
| Unlimited | 30 | 0.2527 | 0.0718 | 0.8102 |

The lowest forest log loss came from a depth of 16 and a minimum of 10 shots per leaf (Table M5). Allowing the trees to grow without a depth limit made little difference. Model D still had a slightly lower average log loss.

#### Final Holdout Evaluation

After choosing Model D, we refit it on all 29,895 training shots using the 37 encoded predictors, the same preprocessing and C = 0.1. We also refit Model A using distance, angle and C = 10. We then scored the 7,548 shots from 304 matches played on or after April 2, 2016. The goal rate in those matches was 10.1% (Table B2).

**Table M6. Final holdout performance on 7,548 shots.** Log loss and Brier score assess probability accuracy, and lower values are better. Higher ROC AUC indicates better ranking of goals above misses.

| Model | Log loss | Brier score | ROC AUC |
|---|---:|---:|---:|
| Model A (distance and angle) | 0.2901 | 0.0834 | 0.7533 |
| Model D (full logistic regression) | **0.2673** | **0.0768** | **0.8002** |

On the final test set, Model D lowered log loss from 0.2901 to 0.2673, about a 7.9% improvement over Model A (Table M6). Brier score and AUC also improved. The test log loss was higher than Model D's mean validation log loss of 0.2507. Even with that change, the added shot details helped us estimate chance quality on later matches.

**Table M7. Model D calibration by league on the final holdout.** Mean predicted probability is the average expected goals value per shot. Observed goal rate is the percentage of shots that resulted in goals.

| League | Shots | Mean predicted probability | Observed goal rate |
|---|---:|---:|---:|
| La Liga | 1,824 | 10.21% | 10.91% |
| Ligue 1 | 1,554 | 9.63% | 10.49% |
| Premier League | 2,056 | 9.56% | 10.26% |
| Serie A | 2,114 | 8.81% | 9.08% |

Model D predicted slightly fewer goals than were scored in each league (Table M7). In the highest of ten probability groups, the model predicted 38.14% and 38.81% of shots went in. It underestimated the next group more noticeably (17.72% predicted, 20.93% observed). For coaches comparing chance quality over different parts of a season, changes in scoring rates are worth keeping in mind. We kept the model fixed after the test and would check its calibration again using another season.

## Project-Specific Requests

Table P1 lists each project-specific item from the baseline work, what we did and where the evidence is. Unfinished items are carried into Next Steps as part of our update to the coaching staff, since the model is still in development and not ready for production.

**Table P1. Project-specific items and their status.** "Partly done" means some work is complete and the rest is planned.

| Item | What we did | Evidence | Status |
|---|---|---|---|
| Residual diagnostics and influential observations | Outlier review before modeling; grouped residual checks through calibration and subgroup plots | Appendix B, Figures M2 and M4 | Partly done |
| Overlap of the two goalkeeper distances (VIF near 90) | Measured it and confirmed it with PCA | Table M3, Table B13 | Partly done |
| Linearity of every continuous predictor in the full model | Tested distance and angle | Table M3, Figure M3 | Partly done |
| Tuning the regularization penalty | Compared four values of C for each logistic feature stage on time-ordered folds | Tables B5 and M4 | Done |
| Effect of zero-filling missing receipt values | Compared zero fill, median fill and dropping the features | Table B3 | Done |
| Calibration and subgroup results as models grow | Compared baseline and forest calibration and checked final holdout calibration by league | Tables M2 and M7, Figures M2, M4 and M5 | Done, detailed holdout shot-type analysis is a future step |
| Header, corner and counterattack errors | Compared group averages and within-group log loss | Figure M4 | Partly done |
| Log loss and Brier alongside AUC | Compared validation models and selected holdout model | Tables M2, M4, M5 and M6 | Done |
| Keep the test set untouched during model development | Reserved later matches until selecting Model D, then evaluated once with fixed settings | Tables B2, M6 and M7 | Done |

**Diagnostics, overlap and linearity.** We found no data errors in the outlier review, only rare real plays, so we kept them, and the calibration and group plots act as grouped residual checks. Next we will fit the chosen model in `statsmodels`, plot deviance residuals, and compute leverage and Cook's distance, refitting without the most influential shots to see if results change. The VIFs of 92 and 89 arise because keepers usually stand near their goal. We plan to drop `goalkeeper_distance_to_shooter`, keep `goalkeeper_distance_from_goal` (VIF 5.4), and keep the change if validation log loss holds. We will also run the binned plots and Box-Tidwell test for the seven other continuous predictors and add splines where they bend.

**Penalty, missing values and subgroups.** We tuned C, and the curve was nearly flat (0.2507 to 0.2511), so each new model will get its own search on the same folds. Zero fill, median fill and dropping the receipt features all gave the same log loss (0.2506 to 0.2507) and Brier score (0.0712), so zero filling is not hurting the model now. A zero can also be a true first-time shot, so we flag it as an issue to fix before production. We report calibration and group results for every model so a gain in log loss cannot hide a problem in a group coaches care about. For headers, corners and counterattacks, the full model's group averages are within a point, and its log loss inside each group is also lower (headers 0.340 to 0.302, corners 0.269 to 0.240, counterattacks 0.416 to 0.350), so the full model improves probability estimates within these groups as well as their average predictions. To confirm this, we will compare it with a model that has location plus group indicators only. Log loss, Brier and AUC are reported together, and the final test set was scored once after selecting Model D and fixing its settings (Tables M6 and M7).

## Discussion & Next Steps

### Conclusions and Key Takeaways

We asked which characteristics of a shot (where it is taken, how the chance was created and what the defense looks like) best predict whether it becomes a goal, and predicted that adding defensive and build-up features would lower log loss and Brier score compared with location alone on later matches. The results support this. Model A lowered log loss from 0.3144 to 0.2756 (AUC 0.753), and the full model lowered it again to 0.2507 (AUC 0.812) in every fold (Table M2). The full model found a higher-quality group of shots that scored 39.2% of the time, compared with 29.6% in Model A's highest group (Figure M2). The groups where location fails tell a clear story: headers and corner situations look better on location than they are, while counterattacks and direct free kicks are worth more (Figure M4). The clusters pointed the same way, separating close-range chances (17.2%) from long shots (about 3%), but added almost nothing as predictors. In the staged comparison, freeze-frame features gave the largest improvement in validation log loss. Receipt measurements added little at that stage, and shot context improved performance further (Table M4). Model D also beat the location-only baseline in the final test (Table M6). Coaches can use the model to compare chance quality across many shots. Its predictions were slightly low in all four leagues (Table M7), and individual players with few shots will still be difficult to assess.

### Results in the Broader Field

Our findings agree with earlier work. Rathke (2017) found distance and angle together beat distance alone, and Lucey et al. (2015) and Anzer and Bauer (2021) showed that defender and goalkeeper positions improve location-only models. We found the same using event data with freeze frames, which is cheaper and more widely available than tracking data. StatsBomb's commercial xG, built on far more data, reached a log loss of 0.2462 and AUC of 0.820 on the same shots, against 0.2507 and 0.812 for our model. Brechot and Flepp (2020) show that judging teams on noisy results leads to poor decisions, and Mead et al. (2023) show xG predicts future success better than goals, so a model like ours gives decision-makers a better measure of process.

### Recommendations and Future Directions

**For the coaching staff.** As an update on a model in development, we suggest judging the attack by chance quality as well as goals, treating headers from corners as weaker chances than their location suggests, valuing counterattacks more, and favoring chances where the goal is open and the keeper is out of the lane. These describe good chances rather than proving what causes goals, so they should guide film review, not replace it.

**Next analyses.** In order, we would (1) drop `goalkeeper_distance_to_shooter` and recheck the VIFs; (2) check linearity for every continuous predictor and add splines; (3) test interactions such as body part with distance; (4) run residual and influence diagnostics; (5) compare a gradient boosting model on the same folds and metrics; (6) track calibration and group results for each model; and (7) evaluate future model versions on new independent matches. Our final holdout results are for Model D. The earlier leave-one-league-out results are reported separately. To extend the work, we would test the model on another season, try StatsBomb's 360 data for richer defensive features, add a player finishing analysis with shrinkage for low-volume shooters, and give shots without an assisting pass a proper feature before production use.

### Caveats and Limitations

All data comes from one season of four men's leagues, so results show performance on later matches with mostly the same players and teams, not on a new season or in women's soccer. Players and teams appear across many matches, so our match-level intervals may be slightly too narrow, and the test period's higher goal rate (10.1% against 9.3%) may help explain why Model D slightly underestimated scoring in all four leagues (Table M7). Freeze frames only show players on camera, and our lane and goal-open features assume a straight ball path and fixed player widths (1 coordinate unit, 2 for the keeper), so curling shots and chips are treated like straight ones. StatsBomb's coding of events such as pressure or counterattacks involves human judgment. We could not account for confounders such as shooter skill, the score at the time, team strength or fatigue, and we only see shots players chose to take. Keeping matches together and resampling them accounts for shots being related within games. The same players and teams appear in other matches too, which our approach does not fully account for. We used zero filling with a missing-value flag because it performed about as well as the alternatives (Table B3). We would revisit that choice before putting the model into use.

## Code Availability

All code is in our public repository, which will stay available after the course: <https://github.com/aldengeorge26-droid/Soccer-Analytics-Capstone>. The README lists each notebook and its run order. StatsBomb does not allow redistribution, so data files are not in the repository. To rebuild them, download <https://github.com/hudl/open-data>, copy its `data` folder into the repository root and create `output/processed_data/` and `output/charts/`. The notebooks run in Python 3.13 with Jupyter and use pandas, numpy, shapely, scikit-learn, statsmodels and matplotlib. Run `load_statsbomb_data_01`, `initial_eda_02`, `initial_eda_03`, `pre_processing_04`, `EDA_unsupervised_05`, `Baseline Models Report/baseline_models_06`, and `supervised learning/supervised_models_07.ipynb` in that order. The final cell of the supervised notebook runs the holdout comparison with Model D (C = 0.1) and Model A (C = 10). A correct run gives 37,443 shots with 3,553 goals and 29,895 training shots from 1,213 matches, which the notebooks check with `assert` statements. Shots are sorted by event `id` before any split, the time-series folds have no randomness, and the seeds are 42 (Isolation Forest), 123 (k-means and silhouette sample, with 1 to 5 for the stability check) and 6311 (match bootstrap).

## References

Anzer, G., & Bauer, P. (2021). A goal scoring probability model for shots based on synchronized positional and event data in football (soccer). *Frontiers in Sports and Active Living, 3*, 624475. https://doi.org/10.3389/fspor.2021.624475

Brechot, M., & Flepp, R. (2020). Dealing with randomness in match outcomes: How to rethink performance evaluation in European club football using expected goals. *Journal of Sports Economics, 21*(4), 335–362. https://doi.org/10.1177/1527002519897962

Lucey, P., Bialkowski, A., Monfort, M., Carr, P., & Matthews, I. (2015). "Quality vs quantity": Improved shot prediction in soccer using strategic features from spatiotemporal data. *Proceedings of the 9th MIT Sloan Sports Analytics Conference*.

Mead, J., O'Hare, A., & McMenemy, P. (2023). Expected goals in football: Improving model performance and demonstrating value. *PLOS ONE, 18*(4), e0282295. https://doi.org/10.1371/journal.pone.0282295

Rathke, A. (2017). An examination of expected goals and shot efficiency in soccer. *Journal of Human Sport and Exercise, 12*(2 Proc), 514–529. https://doi.org/10.14198/jhse.2017.12.Proc2.05

Schoenfeld, B. (2019, May 22). How data (and some breathtaking soccer) brought Liverpool to the cusp of glory. *The New York Times Magazine*. https://www.nytimes.com/2019/05/22/magazine/soccer-data-liverpool.html

StatsBomb. (2024). *StatsBomb open data* [Data set]. GitHub. https://github.com/hudl/open-data

## Appendix A. Data Dictionary and Data Acquisition

The analysis table (`output/initial_eda_receipt_features.csv`) has 37,443 rows, one per shot, and 40 columns (Table A1). Distances are in StatsBomb coordinate units, with the attacker shooting toward x = 120, the goal center at (120, 40) and posts at (120, 36) and (120, 44). Table A2 shows how the inputs become 37 predictors.

**Table A1. Columns in the analysis table (37,443 shots).** "Role" shows how each column is used. Calculated columns were built by the team; the rest are StatsBomb fields.

| Column(s) | Description | Type | Role |
|---|---|---|---|
| **`is_goal`** | **True if the shot was scored (3,553, 9.5%)** | **Boolean** | **Target** |
| `id`, `match_id`, `match_date` | Shot event ID, match ID, match date (Aug. 7, 2015 to May 17, 2016) | ID, date | Sorting and chronological split |
| `competition_name`, `season_name` | League (four leagues) and season (2015/2016) | Categorical | Leave-one-league-out checks |
| `player_id`, `player_name`, `team_id`, `team_name`, `home_team`, `away_team`, `position_name` | Shooter, team and match teams | ID, text | Not used, to avoid memorizing players or teams |
| `period`, `minute`, `second` | Match clock at the shot | Integer | Not used |
| `x`, `y` | Shot location | Numeric | Plots only |
| `shot_distance` | Calculated distance to the goal center (0.6 to 88.8 units) | Numeric | Predictor |
| `shot_angle` | Calculated angle between the posts as seen from the shot (0 to 180 degrees) | Numeric | Predictor |
| `defenders_in_lane`, `teammates_in_lane` | Calculated count of opponents (not the keeper) or teammates in the triangle from shooter to posts (0 to 8, 0 to 5) | Integer | Predictors |
| `goalkeeper_in_lane` | Calculated: keeper inside that triangle | Boolean | Predictor |
| `percent_of_goal_open` | Calculated share of the goal mouth not blocked by opponents (0 to 100) | Numeric | Predictor |
| `goalkeeper_distance_from_goal`, `goalkeeper_distance_to_shooter` | Calculated keeper distances to goal center and to shooter | Numeric | Predictors |
| `receipt_to_shot_seconds`, `receipt_to_shot_displacement` | Calculated time and straight-line distance from receiving the assisting pass to the shot (10,450 missing) | Numeric | Predictors, zero filled with flag |
| `play_pattern_name`, `shot_type_name`, `shot_body_part_name`, `shot_technique_name` | How the possession started, shot type, body part and technique | Categorical | Predictors |
| `under_pressure`, `shot_first_time`, `shot_one_on_one`, `shot_open_goal`, `shot_aerial_won` | Situation flags (blank in StatsBomb means False) | Boolean | Predictors |
| `shot_outcome_name` | Result of the shot | Categorical | Builds the target only |
| `shot_deflected` | Shot was deflected; known only after the shot (35.5% scored) | Boolean | Excluded |
| `shot_statsbomb_xg` | StatsBomb's own xG | Numeric | Reference only |

**Table A2. How the inputs become 37 predictors.** Category levels are learned from each fold's training shots.

| Inputs | Treatment | Predictors |
|---|---|---:|
| Seven location and freeze-frame numbers, two receipt numbers | Receipt values zero filled, then all standardized | 9 |
| `receipt_measurements_missing` | New 0/1 flag | 1 |
| `goalkeeper_in_lane` and five situation flags | Converted to 0/1 | 6 |
| Shot type, body part, technique, play pattern | One-hot; techniques under 150 training shots grouped as "Rare or unseen" | 2 + 4 + 6 + 9 = 21 |
| | **Total** | **37** |

**Data acquisition.** We used StatsBomb Open Data (StatsBomb, 2024): `competitions.json` (80 competition seasons), `matches/` (3,961 matches) and one `events/{match_id}.json` file per match, where each shot holds a `shot_freeze_frame` of visible players. `load_statsbomb_data_01` flattens the JSON with `pandas.json_normalize`, joins shots to matches and keeps men's shots (66,854). `initial_eda_02` keeps the only complete men's league seasons, the 2015/16 Premier League, La Liga and Serie A (380 matches each) and Ligue 1 (377), giving 37,888 shots from 1,517 matches, then removes the shots in Table B1. Distance is √[(120 − x)² + (40 − y)²], and angle is atan2(8·dx, dx² + dy² − 16) with dx = 120 − x and dy = y − 40; both returned the expected 12 units and 36.87 degrees on penalties. Lane features use `shapely` triangles to the posts. Goal openness projects each opponent ahead of the shooter onto the goal line (1 unit wide, 2 for the keeper). Receipt features link each shot through `key_pass_id` to the successful ball receipt by the shooter in the same possession, rejecting links interrupted by another on-ball event. No shot ID is duplicated. StatsBomb requires credit by name and logo and forbids redistribution, so data stays out of the repository.

## Appendix B. Exploratory Data Analysis

**Table B1. Shots removed at each cleaning step.**

| Step | Removed | Remaining |
|---|---:|---:|
| Four-league sample | | 37,888 |
| Penalties | 400 | 37,488 |
| No goalkeeper in freeze frame | 32 | 37,456 |
| Direct corner shots | 7 | 37,449 |
| Assisting pass with no valid receipt | 6 | 37,443 |

**Table B2. Chronological training and test split.** No match appears in both sets.

| Measure | Training | Final test |
|---|---:|---:|
| Dates | Aug. 7, 2015 to Apr. 1, 2016 | Apr. 2 to May 17, 2016 |
| Matches / shots | 1,213 / 29,895 | 304 / 7,548 |
| Goal rate | 9.3% | 10.1% |
| Median distance | 19.3 | 18.9 |
| Missing receipt values | 28.0% | 27.5% |

**Table B3. Missing receipt strategies.** Means over five validation folds, full model, C = 0.1.

| Approach | Log loss | Brier |
|---|---:|---:|
| Drop receipt features | 0.2506 | 0.0712 |
| Median fill with flag | 0.2507 | 0.0712 |
| Zero fill with flag (selected) | 0.2507 | 0.0712 |

**Table B4. Chronological cross-validation folds.** All folds end before April 2, 2016.

| Fold | Validation dates | Training matches | Validation matches |
|---:|---|---:|---:|
| 1 | Sept. 24 to Nov. 1, 2015 | 226 | 210 |
| 2 | Nov. 2 to Dec. 13, 2015 | 436 | 210 |
| 3 | Dec. 14, 2015 to Jan. 17, 2016 | 646 | 179 |
| 4 | Jan. 18 to Feb. 19, 2016 | 825 | 186 |
| 5 | Feb. 20 to Apr. 1, 2016 | 1,011 | 202 |

**Table B5. Regularization strength.** Mean validation log loss for the full model; smaller C means a stronger penalty.

| C | 0.01 | **0.1 (selected)** | 1 | 10 |
|---|---:|---:|---:|---:|
| Log loss | 0.2511 | **0.2507** | 0.2508 | 0.2508 |

**Table B6. Goal rate by league.** The test rate was higher in every league.

| League | Training | Test | Share of test shots |
|---|---:|---:|---:|
| La Liga | 10.3% | 10.9% | 24.2% |
| Ligue 1 | 9.6% | 10.5% | 20.6% |
| Premier League | 9.0% | 10.3% | 27.2% |
| Serie A | 8.6% | 9.1% | 28.0% |

**Table B7. Leave-one-league-out splits (training shots only).**

| Held-out league | Training shots | Held-out shots | Held-out goal rate |
|---|---:|---:|---:|
| La Liga | 22,666 | 7,229 | 10.3% |
| Premier League | 22,148 | 7,747 | 9.0% |
| Serie A | 22,136 | 7,759 | 8.6% |
| Ligue 1 | 22,735 | 7,160 | 9.6% |

**Table B8. Shots flagged as missing receipt values.** Training: 8,377 of 29,895 (28.0%). Test: 2,073 of 7,548 (27.5%).

**Table B9. Numeric predictors (training shots).** Summaries use observed values before filling; positive skew means a long right tail.

| Predictor | Median | Middle 50% | Skew | Missing |
|---|---:|---:|---:|---:|
| Shot distance (units) | 19.31 | 12.52 to 26.16 | 0.55 | 0% |
| Shot angle (degrees) | 19.04 | 14.79 to 30.00 | 2.27 | 0% |
| Defenders in lane | 1 | 0 to 1 | 1.57 | 0% |
| Teammates in lane | 0 | 0 to 0 | 2.85 | 0% |
| Goal mouth open (%) | 46.75 | 25.46 to 66.88 | −0.25 | 0% |
| Keeper to goal (units) | 3.05 | 2.02 to 4.22 | 4.13 | 0% |
| Keeper to shooter (units) | 15.56 | 9.10 to 23.29 | 0.50 | 0% |
| Receipt-to-shot time (s) | 0.54 | 0.02 to 1.79 | 1.87 | 28.0% |
| Receipt-to-shot displacement (units) | 3.26 | 0.41 to 8.62 | 2.37 | 28.0% |

**Table B10. Category and flag shares (training shots, n = 29,895).**

| Predictor | Shares |
|---|---|
| Shot type | Open Play 95.4%, Free Kick 4.6% |
| Body part | Right Foot 52.0%, Left Foot 31.5%, Head 16.3%, Other 0.2% |
| Technique | Normal 75.9%, Half Volley 15.0%, Volley 6.8%, Lob 0.9%, Overhead Kick 0.6%, Diving Header 0.4%, Backheel 0.4% |
| Play pattern | Regular Play 33.7%, From Free Kick 21.0%, From Throw In 18.0%, From Corner 15.9%, From Counter 4.5%, From Goal Kick 3.9%, From Keeper 1.7%, From Kick Off 1.1%, Other 0.1% |
| Flags (share True) | Under pressure 26.2%, first time 31.6%, one-on-one 4.9%, open goal 1.0%, aerial won 8.9%, keeper in lane 96.2%, receipt missing 28.0% |

**Preliminary EDA from the proposal.** At proposal time the table had 37,449 shots and 3,555 goals, before the 6 unlinked-receipt shots were removed. We found no duplicate shot IDs or rows, and the only impossible value was a corner shot recorded behind the goal line, removed with the other corners. Deflected shots scored 35.5% of the time against 9.1% for the rest, so `shot_deflected` was kept out of the model. Each league had a similar number of shots and goal rate (Table B11). Goal rate fell quickly over the first 10 units of distance and leveled off below 5% past about 22 units (Figure B1), and shots straight in front of goal scored far more than shots from the side at the same distance (Figure B2). With no defender in the lane, 13.8% of shots scored, against 4.6% to 5.8% with one or more (Figure B3). When the keeper was out of the lane, 37.3% scored, and goal rate rose steadily with the share of goal open (Table B12). Pressure looked unimportant alone (9.2% against 9.6%), but pressured shots were closer to goal, and inside 12 units pressure about halved the goal rate (13.6% against 26.2%), our first sign that features must be modeled together.

**Table B11. Coverage by league (all shots, 2015/16, including penalties).**

| League | Matches | Shots | Non-penalty shots | Goal rate | StatsBomb xG total |
|---|---:|---:|---:|---:|---:|
| La Liga | 380 | 9,168 | 9,071 | 11.1% | 979.8 |
| Ligue 1 | 377 | 8,814 | 8,723 | 10.4% | 874.9 |
| Premier League | 380 | 9,908 | 9,817 | 10.0% | 971.4 |
| Serie A | 380 | 9,998 | 9,877 | 9.5% | 920.8 |
| **Total** | **1,517** | **37,888** | **37,488** | **10.2%** | **3,746.8** |

**Table B12. Goal rate by freeze-frame feature (analysis shots, n = 37,449).**

| Feature | Value: goal rate (shots) |
|---|---|
| Keeper in lane | True: 8.4% (36,002); False: 37.3% (1,447) |
| Teammates in lane | 0: 10.4% (31,593); 1: 4.7% (4,812); 2+: 4.7% (1,044) |
| Share of goal open | 0 to 25%: 5.3%; 25 to 50%: 7.5%; 50 to 75%: 11.1%; 75 to under 100%: 36.4%; 100%: 48.3% |
| Keeper distance from goal | 0 to 2: 8.0%; 2 to 4: 7.6%; 4 to 6: 9.7%; 6 to 10: 21.8%; over 10: 27.1% |

<img src="figures/proposal_fig1_distance.png" width="505">

**Figure B1. Shot volume and goal rate by distance (analysis shots within 40 units).** Left: shots in each 2-unit band. Right: share scored, with the overall 9.5% rate dashed.

<img src="figures/proposal_fig2_shotmap.png" width="352">

**Figure B2. Goal rate by shot location.** Each 4 × 4 unit cell is shaded darker blue for a higher share scored; cells with under 30 shots are gray. The penalty and goal areas are outlined, with the goal at the top.

<img src="figures/proposal_fig3_context.png" width="550">

**Figure B3. Goal rate by defensive context and by key pass type.** Left: goal rate by number of defenders (not the keeper) in the shooting lane, with shot counts. Right: goal rate by type of key pass, for types with at least 200 shots.

**Updates since the proposal.** We added the two receipt features, computed for 26,993 shots, and removed 6 shots with no valid receipt. The outlier review in `initial_eda_03` found no shots off the pitch and no mismatched distances. In 272 shots the keeper was farther from goal than the shooter (64% scored), 27 shots came from beyond 66.7 units (none scored), and an Isolation Forest flagged the most unusual 1% (375 shots), which scored 36.5% of the time against 9.2%. These are real plays, so all were kept. The goal rate also rose through the season, from 9.0% in August to December to 9.8% in January to March, as median distance fell from about 20.1 to 19.0 units (Figure 1). Shot distance and keeper-to-shooter distance had a Spearman correlation of 0.97 and receipt time and displacement 0.79, and PCA confirmed the first overlap (Table B13).

**Table B13. PCA explained variance and loadings (seven standardized location and freeze-frame features, training shots).** Angle and keeper distance from goal were log transformed first. PC7 shows distance and keeper-to-shooter distance carry almost the same information.

| Component | Variance | Distance | Angle | Defenders | Teammates | Goal open | Keeper to goal | Keeper to shooter |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| PC1 | 41.5% | 0.55 | −0.48 | 0.28 | 0.23 | −0.17 | −0.08 | 0.55 |
| PC2 | 26.6% | −0.23 | 0.32 | 0.54 | 0.38 | −0.48 | −0.40 | −0.14 |
| PC3 | 13.8% | 0.00 | −0.12 | 0.20 | −0.21 | −0.58 | 0.73 | −0.18 |
| PC7 | 0.1% | 0.70 | 0.03 | 0.02 | −0.01 | 0.03 | −0.15 | −0.69 |
