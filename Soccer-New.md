# Home 
```php
$goalServe = GoalServe::soccerNew()->home()->get(); // return array
```
- example of the returned array: 
```php
Array
(
    [?xml] => Array
        (
            [@version] => 1.0
            [@encoding] => ISO-8859-1
        )

    [scores] => Array
        (
            [@sport] => soccer
            [@updated] => 19.09.2023 13:42:46
            [category] => Array
                (
                    [0] => Array
                        (
                            [@name] => Albania: Superliga
                            [@gid] => 1064
                            [@id] => 1064
                            [@file_group] => albania
                            [@iscup] => False
                            [matches] => Array
                                (
                                    [@date] => Sep 19
                                    [@formatted_date] => 19.09.2023
                                    [match] => Array
                                        (
                                            [0] => Array
                                                (
                                                    [@status] => FT
                                                    [@timer] => 
                                                    [@date] => Sep 19
                                                    [@formatted_date] => 19.09.2023
                                                    [@time] => 13:00
                                                    [@commentary_available] => 
                                                    [@venue] => 
                                                    [@v] => 250
                                                    [@static_id] => 3413335
                                                    [@fix_id] => 3920615
                                                    [@id] => 4942944
                                                    [localteam] => Array
                                                        (
                                                            [@name] => Laci
                                                            [@goals] => 2
                                                            [@id] => 5721
                                                        )

                                                    [visitorteam] => Array
                                                        (
                                                            [@name] => Vllaznia
                                                            [@goals] => 1
                                                            [@id] => 5732
                                                        )

                                                    [events] => Array
                                                        (
                                                            [event] => Array
                                                                (
                                                                    [0] => Array
                                                                        (
                                                                            [@type] => goal
                                                                            [@minute] => 3
                                                                            [@extra_min] => 
                                                                            [@team] => visitorteam
                                                                            [@player] => L. Boshnjaku
                                                                            [@result] => [0 - 1]
                                                                            [@playerId] => 454620
                                                                            [@assist] => 
                                                                            [@assistid] => 
                                                                            [@eventid] => 49429441
                                                                        )
                                                                    ...
                                                        )

                                                    [ht] => Array
                                                        (
                                                            [@score] => [1-1]
                                                        )

                                                    [ft] => Array
                                                        (
                                                            [@score] => [2-1]
                                                        )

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

## Filters
- **Category:** `GoalServe::soccerNew()->home()->cat(1204)->get();` where cat is category id and is integer.
- **GID:** `GoalServe::soccerNew()->home()->gid(1204)->get();` where gid is integer. **GoalServe Api Documentation** explains the meaning of gid as *main stage id. used to map fixtures with live score and
standings feeds. Unique for each different stage in a given league. NOT change in every season.*

# Live 
```php
$goalServe = GoalServe::soccerNew()->live()->get(); // return array
```
- example of the returned array: 
```php
Array
(
    [?xml] => Array
        (
            [@version] => 1.0
            [@encoding] => ISO-8859-1
        )

    [scores] => Array
        (
            [@sport] => soccer
            [@updated] => 19.09.2023 13:58:15
            [category] => Array
                (
                    [0] => Array
                        (
                            [@name] => Argentina: Copa De La Liga Profesional
                            [@gid] => 20186
                            [@id] => 1081
                            [@iscup] => True
                            [@file_group] => argentina
                            [matches] => Array
                                (
                                    [@date] => Sep 19
                                    [@formatted_date] => 19.09.2023
                                    [match] => Array
                                        (
                                            [@status] => 13
                                            [@timer] => 13
                                            [@date] => Sep 19
                                            [@formatted_date] => 19.09.2023
                                            [@time] => 21:45
                                            [@commentary_available] => 1081
                                            [@venue] => 
                                            [@v] => 0
                                            [@static_id] => 3265937
                                            [@fix_id] => 3773212
                                            [@id] => 5006803
                                            [localteam] => Array
                                                (
                                                    [@name] => Central Cordoba
                                                    [@goals] => 0
                                                    [@id] => 5931
                                                )

                                            [visitorteam] => Array
                                                (
                                                    [@name] => Boca Juniors
                                                    [@goals] => 0
                                                    [@id] => 5926
                                                )

                                            [events] => 
                                            [ht] => Array
                                                (
                                                    [@score] => [0-0]
                                                )

                                            [live_stats] => Array
                                                (
                                                    [@value] => 
                                                )

                                        )

                                )

                        )
                    ...
                )

        )

)
```

# Next Games 
```php
$days = 1; // number of days to get next games

$goalServe = GoalServe::soccerNew()->nextGames($days)->get(); // this means you will get tomorrow games
```
- example of the returned array: 
```php
Array
(
    [?xml] => Array
        (
            [@version] => 1.0
            [@encoding] => ISO-8859-1
        )

    [scores] => Array
        (
            [@sport] => soccer
            [category] => Array
                (
                    [0] => Array
                        (
                            [@name] => Argentina: Copa De La Liga Profesional
                            [@gid] => 1081
                            [@id] => 1081
                            [@file_group] => argentina
                            [@iscup] => True
                            [matches] => Array
                                (
                                    [@date] => Sep 20
                                    [@formatted_date] => 20.09.2023
                                    [match] => Array
                                        (
                                            [0] => Array
                                                (
                                                    [@status] => 00:00
                                                    [@date] => Sep 20
                                                    [@formatted_date] => 20.09.2023
                                                    [@time] => 00:00
                                                    [@venue] => 
                                                    [@static_id] => 3265935
                                                    [@fix_id] => 3773210
                                                    [@id] => 5006804
                                                    [localteam] => Array
                                                        (
                                                            [@name] => Huracan
                                                            [@goals] => ?
                                                            [@id] => 5998
                                                        )

                                                    [visitorteam] => Array
                                                        (
                                                            [@name] => Gimnasia L.P.
                                                            [@goals] => ?
                                                            [@id] => 5988
                                                        )

                                                    [events] => 
                                                    [ht] => Array
                                                        (
                                                            [@score] => 
                                                        )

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

# Previous Games 
```php
$days = 1; // number of days to get previous games

$goalServe = GoalServe::soccerNew()->previousGames($days)->get(); // this means you will get yesterday games
```
- example of the returned array: 
```php
Array
(
    [?xml] => Array
        (
            [@version] => 1.0
            [@encoding] => ISO-8859-1
        )

    [scores] => Array
        (
            [@sport] => soccer
            [category] => Array
                (
                    [0] => Array
                        (
                            [@name] => Africa: Caf Champions League - Qualification
                            [@gid] => 3709
                            [@id] => 1513
                            [@file_group] => africa
                            [@iscup] => False
                            [matches] => Array
                                (
                                    [@date] => Sep 18
                                    [@formatted_date] => 18.09.2023
                                    [match] => Array
                                        (
                                            [@status] => FT
                                            [@date] => Sep 18
                                            [@formatted_date] => 18.09.2023
                                            [@time] => 14:30
                                            [@commentary_available] => 
                                            [@venue] => 
                                            [@static_id] => 3421017
                                            [@fix_id] => 3928297
                                            [@id] => 5001681
                                            [localteam] => Array
                                                (
                                                    [@name] => Al Ahly Benghazi
                                                    [@goals] => 0
                                                    [@id] => 12506
                                                )

                                            [visitorteam] => Array
                                                (
                                                    [@name] => ASEC Mimosas
                                                    [@goals] => 0
                                                    [@id] => 8227
                                                )

                                            [events] => 
                                            [ht] => Array
                                                (
                                                    [@score] => [0-0]
                                                )

                                            [ft] => Array
                                                (
                                                    [@score] => [0-0]
                                                )

                                        )

                                )

                        )

                    [1] => Array
                        (
                            [@name] => Albania: Superliga
                            [@gid] => 1064
                            [@id] => 1064
                            [@file_group] => albania
                            [@iscup] => False
                            [matches] => Array
                                (
                                    [@date] => Sep 18
                                    [@formatted_date] => 18.09.2023
                                    [match] => Array
                                        (
                                            [0] => Array
                                                (
                                                    [@status] => FT
                                                    [@date] => Sep 18
                                                    [@formatted_date] => 18.09.2023
                                                    [@time] => 14:00
                                                    [@commentary_available] => 
                                                    [@venue] => 
                                                    [@static_id] => 3413336
                                                    [@fix_id] => 3920616
                                                    [@id] => 4942943
                                                    [localteam] => Array
                                                        (
                                                            [@name] => Kukesi
                                                            [@goals] => 1
                                                            [@id] => 5713
                                                        )

                                                    [visitorteam] => Array
                                                        (
                                                            [@name] => KF Tirana
                                                            [@goals] => 2
                                                            [@id] => 5731
                                                        )

                                                    [events] => Array
                                                        (
                                                            [event] => Array
                                                                (
                                                                    [0] => Array
                                                                        (
                                                                            [@type] => subst
                                                                            [@minute] => 31
                                                                            [@extra_min] => 
                                                                            [@team] => localteam
                                                                            [@player] => M. Beshiraj
                                                                            [@result] => 
                                                                            [@playerId] => 
                                                                            [@assist] => E. Smajli
                                                                            [@assistid] => 
                                                                            [@eventid] => 49429431
                                                                        )
                                                                    ...
                                                                )

                                                        )

                                                    [ht] => Array
                                                        (
                                                            [@score] => [0-0]
                                                        )

                                                    [ft] => Array
                                                        (
                                                            [@score] => [1-2]
                                                        )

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

# Injuries
```php
$goalServe = GoalServe::soccerNew()->injuries()->get(); // return array
```
- example of the returned array: 
```php
Array
(
    [?xml] => Array
        (
            [@version] => 1.0
            [@encoding] => ISO-8859-1
        )

    [scores] => Array
        (
            [@sport] => soccer
            [@updated] => 19.09.2023 13:32:28
            [category] => Array
                (
                    [0] => Array
                        (
                            [@name] => England: Premier League
                            [@gid] => 1204
                            [@id] => 1204
                            [matches] => Array
                                (
                                    [@date] => Sep 23
                                    [@formatted_date] => 23.09.2023
                                    [match] => Array
                                        (
                                            [0] => Array
                                                (
                                                    [@status] => 14:00
                                                    [@date] => Sep 23
                                                    [@formatted_date] => 23.09.2023
                                                    [@time] => 14:00
                                                    [@static_id] => 3330510
                                                    [@fix_id] => 3837789
                                                    [@id] => 5003821
                                                    [localteam] => Array
                                                        (
                                                            [@name] => Crystal Palace
                                                            [@goals] => ?
                                                            [@id] => 9127
                                                            [sidelined] => Array
                                                                (
                                                                    [to_miss] => 
                                                                    [questionable] => 
                                                                )

                                                        )

                                                    [visitorteam] => Array
                                                        (
                                                            [@name] => Fulham
                                                            [@goals] => ?
                                                            [@id] => 9175
                                                            [sidelined] => Array
                                                                (
                                                                    [to_miss] => 
                                                                    [questionable] => 
                                                                )

                                                        )

                                                )
                                            ...
                                        )

                                )

                        )

                    [1] => Array
                        (
                            [@name] => Germany: Bundesliga
                            [@gid] => 1229
                            [@id] => 1229
                            [matches] => Array
                                (
                                    [@date] => Sep 22
                                    [@formatted_date] => 22.09.2023
                                    [match] => Array
                                        (
                                            [0] => Array
                                                (
                                                    [@status] => 18:30
                                                    [@date] => Sep 22
                                                    [@formatted_date] => 22.09.2023
                                                    [@time] => 18:30
                                                    [@static_id] => 3345559
                                                    [@fix_id] => 3852838
                                                    [@id] => 5000679
                                                    [localteam] => Array
                                                        (
                                                            [@name] => Stuttgart
                                                            [@goals] => ?
                                                            [@id] => 10646
                                                            [sidelined] => Array
                                                                (
                                                                    [to_miss] => Array
                                                                        (
                                                                            [player] => Array
                                                                                (
                                                                                    [0] => Array
                                                                                        (
                                                                                            [@name] => T. Kastanaras
                                                                                            [@status] => Muscle Injury
                                                                                            [@id] => 612380
                                                                                        )
                                                                                    ....
                                                                                )

                                                                        )

                                                                    [questionable] => 
                                                                )

                                                        )

                                                    [visitorteam] => Array
                                                        (
                                                            [@name] => Darmstadt
                                                            [@goals] => ?
                                                            [@id] => 10329
                                                            [sidelined] => Array
                                                                (
                                                                    [to_miss] => Array
                                                                        (
                                                                            [player] => Array
                                                                                (
                                                                                    [0] => Array
                                                                                        (
                                                                                            [@name] => A. Brunst
                                                                                            [@status] => Shoulder Injury
                                                                                            [@id] => 258646
                                                                                        )
                                                                                    ...
                                                                                )

                                                                        )

                                                                    [questionable] => Array
                                                                        (
                                                                            [player] => Array
                                                                                (
                                                                                    [0] => Array
                                                                                        (
                                                                                            [@name] => M. Bader
                                                                                            [@status] => Injury
                                                                                            [@id] => 339111
                                                                                        )
                                                                                    ...
                                                                                )

                                                                        )

                                                                )

                                                        )

                                                )
                                            ...
                                        )

                                )

                        )
                )

        )

)
```

# Inplay Mapping
```php
$goalServe = GoalServe::soccerNew()->inplayMapping()->get(); // return array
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

    [mappings] => Array
        (
            [@sport] => soccer
            [match] => Array
                (
                    [0] => Array
                        (
                            [@pregame_match_id] => 5006682
                            [@pregame_team1_id] => 8202
                            [@pregame_team2_id] => 8187
                            [@inplay_match_id] => 95036583
                            [@inplay_team1_id] => AD Guanacasteca
                            [@inplay_team2_id] => Alajuelense
                            [team1_kit_color] => Array
                                (
                                    [@value] => #C40010,#008000,#D446BA,#00C1BA,#C40010,#0046A8,#008000,#0A0A0A,#0A0A0A,#0A0A0A,#0A0A0A
                                )

                            [team2_kit_color] => Array
                                (
                                    [@value] => #0A0A0A,#C40010,#0A0A0A,#C40010,#C40010,#0046A8,#0A0A0A,#0A0A0A,#0A0A0A,#0A0A0A,#0A0A0A
                                )

                        )
                    ...
                )

        )

)
```