# Untitled


## WNBA MVP

## Introduction

The WNBA MVP race for the past few years has been majorly an A’ja Wilson
trophy. With her winning

## Importing Data

``` python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
```

## Loading Data

``` python
wnba_stats = pd.read_csv("/Users/nnekaonwudiwe/Desktop/Machine_Learning/Project_Info/combined_wnba_data.csv")

wnba_stats.dtypes
wnba_stats.info()
wnba_stats.columns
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

    Index(['Unnamed: 0.1', 'Unnamed: 0', 'season.x', 'athlete_id', 'team_id.x',
           'team_slug', 'avg_games_played', 'avg_games_started', 'avg_avg_minutes',
           'avg_avg_points', 'avg_avg_offensive_rebounds',
           'avg_avg_defensive_rebounds', 'avg_avg_rebounds', 'avg_avg_assists',
           'avg_avg_steals', 'avg_avg_blocks', 'avg_avg_turnovers',
           'avg_avg_field_goals_made_avg_field_goals_attempted',
           'avg_field_goal_pct',
           'avg_avg_three_point_field_goals_made_avg_three_point_field_goals_attempted',
           'avg_three_point_field_goal_pct',
           'avg_avg_free_throws_made_avg_free_throws_attempted',
           'avg_free_throw_pct', 'avg_avg_fouls', 'tot_points',
           'tot_offensive_rebounds', 'tot_defensive_rebounds',
           'tot_total_rebounds', 'tot_assists', 'tot_steals', 'tot_blocks',
           'tot_turnovers', 'tot_field_goals_made_field_goals_attempted',
           'tot_field_goal_pct',
           'tot_three_point_field_goals_made_three_point_field_goals_attempted',
           'tot_three_point_field_goal_pct',
           'tot_free_throws_made_free_throws_attempted', 'tot_free_throw_pct',
           'tot_fouls', 'misc_double_double', 'misc_triple_double',
           'misc_assist_turnover_ratio', 'misc_steal_turnover_ratio',
           'misc_scoring_efficiency', 'misc_shooting_efficiency',
           'misc_technical_fouls', 'misc_flagrant_fouls', 'misc_disqualifications',
           'misc_ejections', 'full_name', 'jersey', 'position_abbrev',
           'position_name', 'height', 'weight', 'age', 'birth_date', 'birth_place',
           'headshot', 'link_web', 'status', 'team_id.y', 'season.y', 'league',
           'award_id', 'name', 'description', 'team_id', 'athlete_ref', 'team_ref',
           'Rank', 'Player', 'First', 'Pts Won', 'Pts Max', 'Share', 'WS', 'WS/48',
           'year'],
          dtype='str')

## EDA
