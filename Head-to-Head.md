# Teams
```php
$team1Id = 9260;

$team2Id = 9249;

$goalServe = GoalServe::h2h()->teams($team1Id, $team2Id)->get(); // return array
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

    [h2h] => Array
        (
            [@team1] => 9260
            [@team2] => 9249
            [top50] => Array
                (
                    [match] => Array
                        (
                            [0] => Array
                                (
                                    [@category] => England
                                    [@league] => Premier League
                                    [@league_id] => 1204
                                    [@team1] => Liverpool
                                    [@id1] => 9249
                                    [@team2] => Manchester United
                                    [@id2] => 9260
                                    [@date] => 05.03.2023
                                    [@team1_score] => 7
                                    [@team2_score] => 0
                                    [@static_id] => 3162521
                                )
                            ...
                        )

                )

            [overall] => Array
                (
                    [total] => Array
                        (
                            [total] => Array
                                (
                                    [0] => Array
                                        (
                                            [@games] => 183
                                        )

                                    [1] => Array
                                        (
                                            [@team1_won] => 70
                                        )

                                    [2] => Array
                                        (
                                            [@team2_won] => 62
                                        )

                                    [3] => Array
                                        (
                                            [@draws] => 51
                                        )

                                )

                        )

                    [home] => Array
                        (
                            [team1] => Array
                                (
                                    [0] => Array
                                        (
                                            [@games] => 92
                                        )

                                    [1] => Array
                                        (
                                            [@won] => 45
                                        )

                                    [2] => Array
                                        (
                                            [@lost] => 18
                                        )

                                    [3] => Array
                                        (
                                            [@draws] => 29
                                        )

                                )

                            [team2] => Array
                                (
                                    [0] => Array
                                        (
                                            [@games] => 91
                                        )

                                    [1] => Array
                                        (
                                            [@won] => 44
                                        )

                                    [2] => Array
                                        (
                                            [@lost] => 25
                                        )

                                    [3] => Array
                                        (
                                            [@draws] => 22
                                        )

                                )

                        )

                    [away] => Array
                        (
                            [team1] => Array
                                (
                                    [0] => Array
                                        (
                                            [@games] => 91
                                        )

                                    [1] => Array
                                        (
                                            [@won] => 25
                                        )

                                    [2] => Array
                                        (
                                            [@lost] => 44
                                        )

                                    [3] => Array
                                        (
                                            [@draws] => 22
                                        )

                                )

                            [team2] => Array
                                (
                                    [0] => Array
                                        (
                                            [@games] => 92
                                        )

                                    [1] => Array
                                        (
                                            [@won] => 18
                                        )

                                    [2] => Array
                                        (
                                            [@lost] => 45
                                        )

                                    [3] => Array
                                        (
                                            [@draws] => 29
                                        )

                                )

                        )

                )

            [leagues] => Array
                (
                    [league] => Array
                        (
                            [0] => Array
                                (
                                    [@name] => UEFA Europa League
                                    [@id] => 1007
                                    [@games] => 2
                                    [@team1_won] => 0
                                    [@team2_won] => 1
                                    [@draw] => 1
                                )
                            ...
                        )

                )

            [goals] => Array
                (
                    [total] => Array
                        (
                            [total] => Array
                                (
                                    [0] => Array
                                        (
                                            [@team1_scored] => 240
                                        )

                                    [1] => Array
                                        (
                                            [@team1_conceded] => 239
                                        )

                                    [2] => Array
                                        (
                                            [@team2_scored] => 239
                                        )

                                    [3] => Array
                                        (
                                            [@team2_conceded] => 240
                                        )

                                )

                        )

                    [home] => Array
                        (
                            [home] => Array
                                (
                                    [0] => Array
                                        (
                                            [@team1_scored] => 146
                                        )

                                    [1] => Array
                                        (
                                            [@team1_conceded] => 91
                                        )

                                    [2] => Array
                                        (
                                            [@team2_scored] => 148
                                        )

                                    [3] => Array
                                        (
                                            [@team2_conceded] => 94
                                        )

                                )

                        )

                    [away] => Array
                        (
                            [away] => Array
                                (
                                    [0] => Array
                                        (
                                            [@team1_scored] => 94
                                        )

                                    [1] => Array
                                        (
                                            [@team1_conceded] => 148
                                        )

                                    [2] => Array
                                        (
                                            [@team2_scored] => 91
                                        )

                                    [3] => Array
                                        (
                                            [@team2_conceded] => 146
                                        )

                                )

                        )

                )

            [biggest_victory] => Array
                (
                    [team1] => Array
                        (
                            [match] => Array
                                (
                                    [@category] => England
                                    [@league] => Premier League
                                    [@league_id] => 1204
                                    [@team1] => Manchester United
                                    [@id1] => 9260
                                    [@team2] => Liverpool
                                    [@id2] => 9249
                                    [@date] => 10.09.1946
                                    [@team1_score] => 5
                                    [@team2_score] => 0
                                    [@static_id] => 600580
                                )

                        )

                    [team2] => Array
                        (
                            [match] => Array
                                (
                                    [@category] => England
                                    [@league] => Premier League
                                    [@league_id] => 1204
                                    [@team1] => Liverpool
                                    [@id1] => 9249
                                    [@team2] => Manchester United
                                    [@id2] => 9260
                                    [@date] => 05.03.2023
                                    [@team1_score] => 7
                                    [@team2_score] => 0
                                    [@static_id] => 3162521
                                )

                        )

                )

            [biggest_defeat] => Array
                (
                    [team1] => Array
                        (
                            [match] => Array
                                (
                                    [@category] => England
                                    [@league] => Premier League
                                    [@league_id] => 1204
                                    [@team1] => Liverpool
                                    [@id1] => 9249
                                    [@team2] => Manchester United
                                    [@id2] => 9260
                                    [@date] => 05.03.2023
                                    [@team1_score] => 7
                                    [@team2_score] => 0
                                    [@static_id] => 3162521
                                )

                        )

                    [team2] => Array
                        (
                            [match] => Array
                                (
                                    [@category] => England
                                    [@league] => Premier League
                                    [@league_id] => 1204
                                    [@team1] => Manchester United
                                    [@id1] => 9260
                                    [@team2] => Liverpool
                                    [@id2] => 9249
                                    [@date] => 10.09.1946
                                    [@team1_score] => 5
                                    [@team2_score] => 0
                                    [@static_id] => 600580
                                )

                        )

                )

            [last5_home] => Array
                (
                    [team1] => Array
                        (
                            [match] => Array
                                (
                                    [0] => Array
                                        (
                                            [@category] => England
                                            [@league] => Premier League
                                            [@league_id] => 1204
                                            [@team1] => Manchester United
                                            [@id1] => 9260
                                            [@team2] => Brighton & Hove Albion
                                            [@id2] => 9065
                                            [@date] => 16.09.2023
                                            [@team1_score] => 1
                                            [@team2_score] => 3
                                            [@static_id] => 3330499
                                        )
                                    ...
                                )

                        )

                    [team2] => Array
                        (
                            [match] => Array
                                (
                                    [0] => Array
                                        (
                                            [@category] => England
                                            [@league] => Premier League
                                            [@league_id] => 1204
                                            [@team1] => Liverpool
                                            [@id1] => 9249
                                            [@team2] => Aston Villa
                                            [@id2] => 9008
                                            [@date] => 03.09.2023
                                            [@team1_score] => 3
                                            [@team2_score] => 0
                                            [@static_id] => 3330491
                                        )
                                    ...
                                )

                        )

                )

            [last5_away] => Array
                (
                    [team1] => Array
                        (
                            [match] => Array
                                (
                                    [0] => Array
                                        (
                                            [@category] => England
                                            [@league] => Premier League
                                            [@league_id] => 1204
                                            [@team1] => Arsenal
                                            [@id1] => 9002
                                            [@team2] => Manchester United
                                            [@id2] => 9260
                                            [@date] => 03.09.2023
                                            [@team1_score] => 3
                                            [@team2_score] => 1
                                            [@static_id] => 3330485
                                        )
                                    ...
                                )

                        )

                    [team2] => Array
                        (
                            [match] => Array
                                (
                                    [0] => Array
                                        (
                                            [@category] => England
                                            [@league] => Premier League
                                            [@league_id] => 1204
                                            [@team1] => Wolverhampton Wanderers
                                            [@id1] => 9446
                                            [@team2] => Liverpool
                                            [@id2] => 9249
                                            [@date] => 16.09.2023
                                            [@team1_score] => 1
                                            [@team2_score] => 3
                                            [@static_id] => 3330504
                                        )
                                    ...
                                )

                        )

                )

        )

)
```