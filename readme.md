# WNBA MVP Analysis


## Introduction

The WNBA MVP race for the past few years has been majorly an A’ja Wilson
trophy. With her winning the award 5 times in the last 7 seasons and the
last 3 being in a row. How can we compare her stats to other All-WNBA
players from this past season? What if we removed her from playing this
past year? Who would win?

## Importing & Loading Data

``` python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

wnba_stats = pd.read_csv("/Users/nnekaonwudiwe/Desktop/Machine_Learning/Project_Info/combined_wnba_data.csv")
```

## Data Overview

``` python
wnba_stats.shape
wnba_stats.dtypes
wnba_stats.info()

print(wnba_stats['full_name'].nunique())

print(wnba_stats[['avg_avg_points','avg_games_played','avg_field_goal_pct','avg_avg_assists','avg_avg_rebounds']].describe())
```

    <class 'pandas.DataFrame'>
    RangeIndex: 1168 entries, 0 to 1167
    Data columns (total 79 columns):
     #   Column                                                                      Non-Null Count  Dtype  
    ---  ------                                                                      --------------  -----  
     0   Unnamed: 0.1                                                                1168 non-null   int64  
     1   Unnamed: 0                                                                  1168 non-null   int64  
     2   season.x                                                                    1168 non-null   int64  
     3   athlete_id                                                                  1168 non-null   int64  
     4   team_id.x                                                                   1114 non-null   float64
     5   team_slug                                                                   1168 non-null   str    
     6   avg_games_played                                                            1168 non-null   int64  
     7   avg_games_started                                                           1168 non-null   int64  
     8   avg_avg_minutes                                                             1168 non-null   float64
     9   avg_avg_points                                                              1168 non-null   float64
     10  avg_avg_offensive_rebounds                                                  1168 non-null   float64
     11  avg_avg_defensive_rebounds                                                  1168 non-null   float64
     12  avg_avg_rebounds                                                            1168 non-null   float64
     13  avg_avg_assists                                                             1168 non-null   float64
     14  avg_avg_steals                                                              1168 non-null   float64
     15  avg_avg_blocks                                                              1168 non-null   float64
     16  avg_avg_turnovers                                                           1168 non-null   float64
     17  avg_avg_field_goals_made_avg_field_goals_attempted                          0 non-null      float64
     18  avg_field_goal_pct                                                          1168 non-null   float64
     19  avg_avg_three_point_field_goals_made_avg_three_point_field_goals_attempted  0 non-null      float64
     20  avg_three_point_field_goal_pct                                              1168 non-null   float64
     21  avg_avg_free_throws_made_avg_free_throws_attempted                          0 non-null      float64
     22  avg_free_throw_pct                                                          1168 non-null   float64
     23  avg_avg_fouls                                                               1168 non-null   float64
     24  tot_points                                                                  1165 non-null   float64
     25  tot_offensive_rebounds                                                      1165 non-null   float64
     26  tot_defensive_rebounds                                                      1165 non-null   float64
     27  tot_total_rebounds                                                          1165 non-null   float64
     28  tot_assists                                                                 1165 non-null   float64
     29  tot_steals                                                                  1165 non-null   float64
     30  tot_blocks                                                                  1165 non-null   float64
     31  tot_turnovers                                                               1165 non-null   float64
     32  tot_field_goals_made_field_goals_attempted                                  0 non-null      float64
     33  tot_field_goal_pct                                                          1165 non-null   float64
     34  tot_three_point_field_goals_made_three_point_field_goals_attempted          0 non-null      float64
     35  tot_three_point_field_goal_pct                                              1165 non-null   float64
     36  tot_free_throws_made_free_throws_attempted                                  0 non-null      float64
     37  tot_free_throw_pct                                                          1165 non-null   float64
     38  tot_fouls                                                                   1165 non-null   float64
     39  misc_double_double                                                          1157 non-null   float64
     40  misc_triple_double                                                          1157 non-null   float64
     41  misc_assist_turnover_ratio                                                  1157 non-null   float64
     42  misc_steal_turnover_ratio                                                   1157 non-null   float64
     43  misc_scoring_efficiency                                                     1157 non-null   float64
     44  misc_shooting_efficiency                                                    1157 non-null   float64
     45  misc_technical_fouls                                                        1157 non-null   float64
     46  misc_flagrant_fouls                                                         1157 non-null   float64
     47  misc_disqualifications                                                      1157 non-null   float64
     48  misc_ejections                                                              1157 non-null   float64
     49  full_name                                                                   1168 non-null   str    
     50  jersey                                                                      1168 non-null   int64  
     51  position_abbrev                                                             1168 non-null   str    
     52  position_name                                                               1168 non-null   str    
     53  height                                                                      1168 non-null   str    
     54  weight                                                                      1023 non-null   str    
     55  age                                                                         1168 non-null   int64  
     56  birth_date                                                                  1168 non-null   str    
     57  birth_place                                                                 1168 non-null   str    
     58  headshot                                                                    1145 non-null   str    
     59  link_web                                                                    1168 non-null   str    
     60  status                                                                      1168 non-null   str    
     61  team_id.y                                                                   1168 non-null   int64  
     62  season.y                                                                    1168 non-null   int64  
     63  league                                                                      300 non-null    str    
     64  award_id                                                                    300 non-null    float64
     65  name                                                                        300 non-null    str    
     66  description                                                                 300 non-null    str    
     67  team_id                                                                     300 non-null    float64
     68  athlete_ref                                                                 300 non-null    str    
     69  team_ref                                                                    300 non-null    str    
     70  Rank                                                                        132 non-null    str    
     71  Player                                                                      132 non-null    str    
     72  First                                                                       132 non-null    float64
     73  Pts Won                                                                     132 non-null    float64
     74  Pts Max                                                                     132 non-null    float64
     75  Share                                                                       132 non-null    float64
     76  WS                                                                          132 non-null    float64
     77  WS/48                                                                       132 non-null    float64
     78  year                                                                        132 non-null    float64
    dtypes: float64(51), int64(10), str(18)
    memory usage: 1.0 MB
    201
           avg_avg_points  avg_games_played  avg_field_goal_pct  avg_avg_assists  \
    count     1168.000000       1168.000000         1168.000000      1168.000000   
    mean         9.475171         28.690068           43.332363         2.126884   
    std          5.997120         11.553378           10.131808         1.698847   
    min          0.000000          1.000000            0.000000         0.000000   
    25%          4.500000         22.000000           38.900000         0.900000   
    50%          8.500000         32.000000           43.300000         1.800000   
    75%         14.000000         38.000000           48.925000         2.900000   
    max         26.900000         45.000000          100.000000        10.000000   

           avg_avg_rebounds  
    count       1168.000000  
    mean           3.909846  
    std            2.571236  
    min            0.000000  
    25%            1.900000  
    50%            3.300000  
    75%            5.200000  
    max           13.100000  

## EDA

I noticed that my dataset had columns completely empty. I dropped those
columns and recheck the shape of my data. Some columns have multiple
missing values due to them not earning shares of the MVP award votes.
Some rows look like duplicates since the award column is exploded. Eaxh
award has its own line for each player for each season. Someone like
A’ja Wilson might have ten lines in 2025 due to the plethora of awards
she’s won.

``` python
wnba_stats.isna().sum().sort_values(ascending=False)

empty_cols = wnba_stats.columns[wnba_stats.isna().all()]
print(empty_cols.tolist())
print("Number of empty columns:", len(empty_cols))

wnba_stats = wnba_stats.drop(columns=empty_cols)

print(wnba_stats.shape)
print(wnba_stats.isna().sum().sort_values(ascending=False).head(10))
```

    ['avg_avg_field_goals_made_avg_field_goals_attempted', 'avg_avg_three_point_field_goals_made_avg_three_point_field_goals_attempted', 'avg_avg_free_throws_made_avg_free_throws_attempted', 'tot_field_goals_made_field_goals_attempted', 'tot_three_point_field_goals_made_three_point_field_goals_attempted', 'tot_free_throws_made_free_throws_attempted']
    Number of empty columns: 6
    (1168, 73)
    year       1036
    WS/48      1036
    WS         1036
    Share      1036
    Pts Max    1036
    Pts Won    1036
    First      1036
    Player     1036
    Rank       1036
    team_id     868
    dtype: int64

## HeatMap of 2025 WNBA MVP Candidates

The Heatmap below is used to show the All-WNBA First team Selections for
the 2025 season. In addition, I added Breanna Stewart who spent a lot of
time injured but arguably would have been a top candidate. The heatmap
compares players’ statistics to each other in the year where A’ja Wilson
was heavily compared to Naphessa Collier. It was a nail biter race up
until Napheesa got injured. Her lack of availability while A’ja Wilson
was peaking did not help her MVP case. Across the numbers, A’ja leads in
Points,Rebounds, Steals and Blocks. Alyssa Thomas leads in assists and
FG%. These differences highlight the importance of considering multiple
performance indicators when evaluating MVP candidates.

``` python
wnba_stats_2025 = wnba_stats[wnba_stats["season.x"] == 2025].copy()

players = [
   "A'ja Wilson",
   "Napheesa Collier",
   "Breanna Stewart",
   "Alyssa Thomas",
   "Kelsey Mitchell",
   "Allisha Gray"
]

heatmap_df = wnba_stats_2025[wnba_stats_2025["full_name"].isin(players)].copy()


heatmap_df = heatmap_df[
   [
       "full_name",
       'avg_avg_minutes',
       'avg_games_played',
       "avg_avg_points",
       "avg_avg_rebounds",
       "avg_avg_assists",
       "avg_avg_steals",
       "avg_avg_blocks",
       "avg_field_goal_pct"
   ]
]

heatmap_df = heatmap_df.rename(columns={
   "full_name": "Player",
   'avg_avg_minutes': "Minutes",
   'avg_games_played': "Games Played",
   "avg_avg_points": "Points",
   "avg_avg_rebounds": "Rebounds",
   "avg_avg_assists": "Assists",
   "avg_avg_steals": "Steals",
   "avg_avg_blocks": "Blocks",
   "avg_field_goal_pct": "FG%"
})


heatmap_df = heatmap_df.drop_duplicates(subset=["Player"])


heatmap_df = heatmap_df.set_index("Player")


heatmap_scaled = (heatmap_df - heatmap_df.min()) / (heatmap_df.max() - heatmap_df.min())


plt.figure(figsize=(10, 6))


sns.heatmap(
   heatmap_scaled,
   annot=heatmap_df,
   fmt=".1f",
   cmap="Purples",
   vmin=0,
   vmax=1,
   linewidths=0.5
)


plt.title("2025 WNBA MVP Candidate Comparison Heatmap", fontsize=14)
plt.xlabel("Statistic")
plt.ylabel("Player")
plt.tight_layout()
plt.show()
```

![](readme_files/figure-commonmark/cell-5-output-1.png)

## MVP Voting Share vs. Player Performance

``` python
mvp_2025 = wnba_stats[
    (wnba_stats["season.x"] == 2025) &
    (wnba_stats["Share"].notna())
].copy()

mvp_2025 = mvp_2025.drop_duplicates(
    subset=["athlete_id", "season.x"]
)
print(mvp_2025.shape)

print(
    mvp_2025[
        ["full_name", "avg_avg_points", "Share", "Rank"]
    ].sort_values("Share", ascending=False)
)
```

    (13, 73)
                full_name  avg_avg_points  Share Rank
    795       A'ja Wilson            23.4  0.912    1
    809  Napheesa Collier            22.9  0.742    2
    754     Alyssa Thomas            15.4  0.543    3
    779      Allisha Gray            18.4  0.250    4
    788   Kelsey Mitchell            20.2  0.129    5
    742    Nneka Ogwumike            18.3  0.007   6T
    855     Aliyah Boston            15.0  0.007   6T
    820      Jackie Young            16.5  0.003    8
    761     Dearica Hamby            18.4  0.001   9T
    771   Breanna Stewart            18.3  0.001   9T
    838      Rhyne Howard            17.5  0.001   9T
    849   Veronica Burton            11.9  0.001   9T
    874    Rickea Jackson            14.7  0.001   9T

## MVP Voting Share vs. Player Scoring Performance (Visualization)

I created a scatterplot that shows the relationship between a Players
points averages and the share of MVP votes that they got. The question
to ask is “Does a player Points Per Game affect the MVP voting results?”
The scatterplot shows that when you average more points, you get more
votes. The two individuals with the highest voter shares also averaged
the most points per game. The is the 3rd in voting shares: Alyssa
Thomas. She was in the bottom four in PPG for the people who recieved
shares. This is because of her other high averages shown in the heatmap
and overall win-loss record for the season.

``` python
plt.figure(figsize=(10, 6))

sns.scatterplot(
    data=mvp_2025,
    x="avg_avg_points",
    y="Share",
    s=100
)
top_5 = mvp_2025.sort_values("Share", ascending=False).head(5)

for _, row in top_5.iterrows():
    plt.annotate(
        row["full_name"],
        (row["avg_avg_points"], row["Share"]),
        xytext=(5, 5),
        textcoords="offset points",
        fontsize=8
    )
plt.title("2025 WNBA: Scoring vs MVP Voting Share")
plt.xlabel("Points Per Game")
plt.ylabel("MVP Voting Share")
plt.xlim(11, 26)
plt.show()
```

![](readme_files/figure-commonmark/cell-7-output-1.png)
