# Mapping 
```php
$goalServe = GoalServe::soccerFixtures()->mapping()->get(); // return array
```
- example of the returned array: 
```php
Array
(
    [?xml] => Array
        (
            [@version] => 1.0
            [@encoding] => UTF-8
        )

    [fixtures] => Array
        (
            [@sport] => soccer
            [mapping] => Array
                (
                    [0] => Array
                        (
                            [@id] => 1001
                            [@country] => Eurocups
                            [@name] => UEFA European Championship
                            [@season] => 2020
                            [@date_start] => 11.06.2021
                            [@date_end] => 11.07.2021
                            [@iscup] => 
                            [@live_lineups] => False
                            [@live_stats] => False
                            [@path] => /leagueid/1001.xml
                            [@is_women] => False
                        )
                    ...
                )

        )

)
```

# Seasons 
```php
$goalServe = GoalServe::soccerFixtures()->seasons()->get(); // return array
```
- example of the returned array: 
```php
Array
(
    [?xml] => Array
        (
            [@version] => 1.0
            [@encoding] => UTF-8
        )

    [seasons] => Array
        (
            [@sport] => soccer
            [league] => Array
                (
                    [0] => Array
                        (
                            [@id] => 1001
                            [@country] => Eurocups
                            [@name] => UEFA European Championship
                            [@iscup] => 
                            [results] => Array
                                (
                                    [season] => Array
                                        (
                                            [0] => Array
                                                (
                                                    [@name] => 1960
                                                )
                                            ...
                                        )

                                )

                            [standings] => Array
                                (
                                    [season] => Array
                                        (
                                            [0] => Array
                                                (
                                                    [@name] => 2020-2021
                                                )
                                            ...
                                        )

                                )

                        )
                    ...
                )

        )

)
```

# League 
```php
$leagueId = 1204;

$goalServe = GoalServe::soccerFixtures()->league($leagueId)->get(); // return array
```
- example of the returned array: 
```php
Array
(
    [?xml] => Array
        (
            [@version] => 1.0
            [@encoding] => utf-8
        )

    [results] => Array
        (
            [@country] => England
            [tournament] => Array
                (
                    [@league] => Premier League
                    [@season] => 2023/2024
                    [@stage_id] => 12041081
                    [@gid] => 1204
                    [@is_current] => True
                    [@id] => 1204
                    [week] => Array
                        (
                            [0] => Array
                                (
                                    [@number] => 1
                                    [match] => Array
                                        (
                                            [0] => Array
                                                (
                                                    [@date] => 11.08.2023
                                                    [@time] => 19:00
                                                    [@status] => FT
                                                    [@venue] => Turf Moor (Burnley)
                                                    [@venue_id] => 87985
                                                    [@venue_city] => Burnley
                                                    [@attendance] => 21572
                                                    [@static_id] => 3330455
                                                    [@id] => 3837734
                                                    [localteam] => Array
                                                        (
                                                            [@name] => Burnley
                                                            [@score] => 0
                                                            [@ft_score] => 0
                                                            [@et_score] => 
                                                            [@pen_score] => 
                                                            [@id] => 9072
                                                        )

                                                    [visitorteam] => Array
                                                        (
                                                            [@name] => Manchester City
                                                            [@score] => 3
                                                            [@ft_score] => 3
                                                            [@et_score] => 
                                                            [@pen_score] => 
                                                            [@id] => 9259
                                                        )

                                                    [halftime] => Array
                                                        (
                                                            [@score] => 0 - 2
                                                        )

                                                    [goals] => Array
                                                        (
                                                            [goal] => Array
                                                                (
                                                                    [0] => Array
                                                                        (
                                                                            [@team] => visitorteam
                                                                            [@minute] => 4
                                                                            [@player] => E. Haaland
                                                                            [@score] => 0 - 1
                                                                            [@playerid] => 441484
                                                                            [@assist] => Rodri
                                                                            [@assistid] => 395959
                                                                        )
                                                                    ...
                                                                )

                                                        )

                                                    [lineups] => Array
                                                        (
                                                            [localteam] => Array
                                                                (
                                                                    [player] => Array
                                                                        (
                                                                            [0] => Array
                                                                                (
                                                                                    [@number] => 1
                                                                                    [@name] => J. Trafford
                                                                                    [@booking] => 
                                                                                    [@id] => 536619
                                                                                )
                                                                            ...
                                                                        )

                                                                )

                                                            [visitorteam] => Array
                                                                (
                                                                    [player] => Array
                                                                        (
                                                                            [0] => Array
                                                                                (
                                                                                    [@number] => 31
                                                                                    [@name] => Ederson
                                                                                    [@booking] => 
                                                                                    [@id] => 206804
                                                                                )
                                                                            ...
                                                                        )

                                                                )

                                                        )

                                                    [substitutions] => Array
                                                        (
                                                            [localteam] => Array
                                                                (
                                                                    [substitution] => Array
                                                                        (
                                                                            [0] => Array
                                                                                (
                                                                                    [@player_in_number] => 34
                                                                                    [@player_in_name] => J. Bruun Larsen
                                                                                    [@player_in_booking] => 
                                                                                    [@player_in_id] => 379837
                                                                                    [@player_out_name] => L. Koleosho
                                                                                    [@player_out_id] => 620496
                                                                                    [@minute] => 61
                                                                                )
                                                                            ...
                                                                        )

                                                                )

                                                            [visitorteam] => Array
                                                                (
                                                                    [substitution] => Array
                                                                        (
                                                                            [0] => Array
                                                                                (
                                                                                    [@player_in_number] => 8
                                                                                    [@player_in_name] => M. Kovačić
                                                                                    [@player_in_booking] => 
                                                                                    [@player_in_id] => 156567
                                                                                    [@player_out_name] => K. De Bruyne
                                                                                    [@player_out_id] => 78532
                                                                                    [@minute] => 23
                                                                                )
                                                                            ...
                                                                        )

                                                                )

                                                        )

                                                    [coaches] => Array
                                                        (
                                                            [localteam] => Array
                                                                (
                                                                    [coach] => Array
                                                                        (
                                                                            [@name] => V. Kompany
                                                                            [@id] => 1998
                                                                        )

                                                                )

                                                            [visitorteam] => Array
                                                                (
                                                                    [coach] => Array
                                                                        (
                                                                            [@name] => Pep Guardiola
                                                                            [@id] => 104652
                                                                        )

                                                                )

                                                        )

                                                    [referee] => Array
                                                        (
                                                            [@name] => C. Pawson
                                                            [@id] => 60832
                                                        )

                                                )

                                            ...
                                )
                            ...
                        )

                )

        )

)
```

## Filters
- **Date Start & Date End:** `GoalServe::soccerFixtures()->league(1204)->dateStart('10.03.2024')->dateEnd('16.05.2024')->get()` where date start and date end with `dd.mm.yyyy` format.

# Match 
```php
$leagueId = 1204;

$matchStaticId = 2618410;

$goalServe = GoalServe::soccerFixtures()->match($leagueId, $matchStaticId)->get(); // return array
```
- example of the returned array: 
```php
Array
(
    [?xml] => Array
        (
            [@version] => 1.0
            [@encoding] => utf-8
        )

    [results] => Array
        (
            [@country] => England
            [tournament] => Array
                (
                    [@league] => Premier League
                    [@season] => 2019/2020
                    [@id] => 1204
                    [match] => Array
                        (
                            [@date] => 09.08.2019
                            [@time] => 19:00
                            [@status] => FT
                            [@venue] => Anfield (Liverpool)
                            [@venue_id] => 87989
                            [@venue_city] => Liverpool
                            [@static_id] => 2618410
                            [@id] => 3114014
                            [localteam] => Array
                                (
                                    [@name] => Liverpool
                                    [@score] => 4
                                    [@ft_score] => 4
                                    [@et_score] => 
                                    [@pen_score] => 
                                    [@id] => 9249
                                )

                            [visitorteam] => Array
                                (
                                    [@name] => Norwich City
                                    [@score] => 1
                                    [@ft_score] => 1
                                    [@et_score] => 
                                    [@pen_score] => 
                                    [@id] => 9296
                                )

                            [halftime] => Array
                                (
                                    [@score] => 4 - 0
                                )

                            [goals] => Array
                                (
                                    [goal] => Array
                                        (
                                            [0] => Array
                                                (
                                                    [@team] => localteam
                                                    [@minute] => 7
                                                    [@player] => G. Hanley              (OG)
                                                    [@score] => 1 - 0
                                                    [@playerid] => 130306
                                                    [@assist] => 
                                                    [@assistid] => 
                                                )
                                            ...
                                        )

                                )

                            [lineups] => Array
                                (
                                    [localteam] => Array
                                        (
                                            [player] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [@number] => 1
                                                            [@name] => Alisson
                                                            [@booking] => 
                                                            [@id] => 102643
                                                        )
                                                    ...
                                                )

                                        )

                                    [visitorteam] => Array
                                        (
                                            [player] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [@number] => 1
                                                            [@name] => T. Krul
                                                            [@booking] => 
                                                            [@id] => 5256
                                                        )
                                                    ...
                                                )

                                        )

                                )

                            [substitutions] => Array
                                (
                                    [localteam] => Array
                                        (
                                            [substitution] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [@player_in_number] => 13
                                                            [@player_in_name] => Adrián
                                                            [@player_in_booking] => 
                                                            [@player_in_id] => 60036
                                                            [@player_out_name] => Alisson
                                                            [@player_out_id] => 102643
                                                            [@minute] => 39
                                                        )
                                                    ...
                                                )

                                        )

                                    [visitorteam] => Array
                                        (
                                            [substitution] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [@player_in_number] => 10
                                                            [@player_in_name] => M. Leitner
                                                            [@player_in_booking] => YC 60
                                                            [@player_in_id] => 143436
                                                            [@player_out_name] => M. Stiepermann
                                                            [@player_out_id] => 79419
                                                            [@minute] => 58
                                                        )
                                                    ...
                                                )

                                        )

                                )

                            [coaches] => Array
                                (
                                    [localteam] => Array
                                        (
                                            [coach] => Array
                                                (
                                                    [@name] => J. Klopp
                                                    [@id] => 105865
                                                )

                                        )

                                    [visitorteam] => Array
                                        (
                                            [coach] => Array
                                                (
                                                    [@name] => D. Farke
                                                    [@id] => 303156
                                                )

                                        )

                                )

                            [referee] => Array
                                (
                                    [@name] => M. Oliver
                                    [@id] => 60878
                                )

                        )

                )

        )

)

```