Motivation:
For this project, I wanted to explore what actually goes along with winning an NFL game. Announcers and fans talk about turnovers, yardage and penalties, but I wanted to see which of these statistics really separates winning teams from losing teams. This led me to my big question: Which game statistics best predicts wins and losses in the NFL, and can they be used to determine the result of a game?

Data Process: 
The data comes from nflverse, an open-source project that publishes NFL data. I used two of its datasets:
Team weekly stats (one file per season, stats_team_week_2020.csv through stats_team_week_2025.csv): https://github.com/nflverse/nflverse-data/releases/tag/stats_team
The schedule with final scores (games.csv): https://github.com/nflverse/nflverse-data/releases/tag/schedules

Cleaning and transformation:
First, my code reads the six weekly files, keeping only the columns needed, stacks them together and keeps regular-season games only (season_type == "REG"). Then the code creates turnovers (interceptions thrown + fumbles lost), first_downs and total_yards (passing + rushing) for each team in each game. Then the code combines each team-game to its opponent's row from the same game to get the opponent's turnovers and yards. Then the code joins the schedule file to get the final score, and creates home (1 if the team was the home team).
Removes the 5 tied games, then creates win (1 if the team scored more than its opponent, 0 if less), turnover_margin (opponent turnovers minus own turnovers), yard_diff (own total yards minus the opponent's) and yards_per_play. In the end, it saves the result as nfl_game_outcomes_2020_2025.csv: 3,220 rows (one per team per game) and 24 columns, with exactly 50% wins.

Visualizations:
Each boxplot compares losses (0) and wins (1) on one statistic (Turnover Margin, Yard Differential, Penalty Yards) The box shows the middle 50% of games and the line inside it is the median; the less the two boxes overlap, the better that statistic separates wins from losses.

Analysis: 
Comparing the three graphs, turnover margin predicts wins the best. The boxes barely overlap with losing teams having a median turnover margin of -1, while winning teams have a median of +1, so winners almost always finish even or ahead in the turnover battle. Yard differential also shows a clear difference with median of -46 yards in losses and +46 in wins, but its boxes overlap more compared to turnover margin, which means a team can outgain its opponent and still lose. Penalty yards show almost no difference. The medians are 46 yards in losses and 45 in wins, and the boxes are nearly identical, so penalty yards do not do well in predicting the outcome of a game. In conclusion, turnover margin is the best statistic for predicting wins, yard differential is a close second, and penalty yards show little to no correlation. 
