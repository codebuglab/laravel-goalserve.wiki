# League
```php
$leagueId = 1457;

$season = '2015-2016';

$goalServe = GoalServe::soccerHistory()->league($leagueId, $season)->get(); // return array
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
            [@country] => Russia
            [tournament] => Array
                (
                    [@league] => Premier League
                    [@season] => 2015/2016
                    [@stage_id] => 14571081
                    [@gid] => 1457
                    [@is_current] => True
                    [@id] => 1457
                    [week] => Array
                        (
                            [0] => Array
                                (
                                    [@number] => 1
                                    [match] => Array
                                        (
                                            [0] => Array
                                                (
                                                    [@date] => 17.07.2015
                                                    [@time] => 16:00
                                                    [@status] => FT
                                                    [@venue] => Otkrytiye Arena (Moskva)
                                                    [@venue_id] => 76836
                                                    [@venue_city] => Moskva
                                                    [@static_id] => 1926267
                                                    [@id] => 1808729
                                                    [localteam] => Array
                                                        (
                                                            [@name] => Spartak Moscow
                                                            [@score] => 2
                                                            [@ft_score] => 2
                                                            [@et_score] => 
                                                            [@pen_score] => 
                                                            [@id] => 14921
                                                        )

                                                    [visitorteam] => Array
                                                        (
                                                            [@name] => Ufa
                                                            [@score] => 2
                                                            [@ft_score] => 2
                                                            [@et_score] => 
                                                            [@pen_score] => 
                                                            [@id] => 14792
                                                        )

                                                    [halftime] => Array
                                                        (
                                                            [@score] => 1 - 1
                                                        )

                                                    [goals] => Array
                                                        (
                                                            [goal] => Array
                                                                (
                                                                    [0] => Array
                                                                        (
                                                                            [@team] => visitorteam
                                                                            [@minute] => 12
                                                                            [@player] => H. Handžić
                                                                            [@score] => 0 - 1
                                                                            [@playerid] => 59710
                                                                            [@assist] => N. Safronidi
                                                                            [@assistid] => 29890
                                                                        )

                                                                    [1] => Array
                                                                        (
                                                                            [@team] => localteam
                                                                            [@minute] => 24
                                                                            [@player] => S. Taşçı
                                                                            [@score] => 1 - 1
                                                                            [@playerid] => 1945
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
                                                                                    [@number] => 32
                                                                                    [@name] => A. Rebrov
                                                                                    [@booking] => 
                                                                                    [@id] => 72353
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
                                                                                    [@name] => D. Yurchenko
                                                                                    [@booking] => YC 64
                                                                                    [@id] => 26170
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
                                                                                    [@player_in_number] => 99
                                                                                    [@player_in_name] => Zé Luís
                                                                                    [@player_in_booking] => 
                                                                                    [@player_in_id] => 109730
                                                                                    [@player_out_name] => Y. Movsisyan
                                                                                    [@player_out_id] => 7321
                                                                                    [@minute] => 63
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
                                                                                    [@player_in_number] => 4
                                                                                    [@player_in_name] => A. Nikitin
                                                                                    [@player_in_booking] => 
                                                                                    [@player_in_id] => 191091
                                                                                    [@player_out_name] => Marcinho
                                                                                    [@player_out_id] => 33208
                                                                                    [@minute] => 46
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
                                                                            [@name] => D. Alenichev
                                                                            [@id] => 250785
                                                                        )

                                                                )

                                                            [visitorteam] => Array
                                                                (
                                                                    [coach] => Array
                                                                        (
                                                                            [@name] => I. Kolyvanov
                                                                            [@id] => 250242
                                                                        )

                                                                )

                                                        )

                                                    [referee] => Array
                                                        (
                                                            [@name] => V. Moskalev
                                                            [@id] => 129974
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