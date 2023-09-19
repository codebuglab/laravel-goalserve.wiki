# League 
```php
$leagueId = 1204;

$goalServe = GoalServe::soccerLeague()->league($leagueId)->get(); // return array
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

    [league] => Array
        (
            [@name] => Premier League
            [@country] => England
            [@iscup] => False
            [@id] => 1204
            [team] => Array
                (
                    [0] => Array
                        (
                            [@name] => Manchester City
                            [@id] => 9259
                            [venue] => Array
                                (
                                    [@name] => Etihad Stadium
                                    [@id] => 51253
                                )

                            [squad] => Array
                                (
                                    [player] => Array
                                        (
                                            [0] => Array
                                                (
                                                    [@id] => 281843
                                                    [@name] => Z. Steffen
                                                    [@number] => 13
                                                    [@age] => 28
                                                    [@position] => G
                                                    [@injured] => False
                                                    [@minutes] => 0
                                                    [@appearences] => 0
                                                    [@lineups] => 0
                                                    [@substitute_in] => 0
                                                    [@substitute_out] => 0
                                                    [@substitutes_on_bench] => 0
                                                    [@goals] => 0
                                                    [@assists] => 0
                                                    [@yellowcards] => 0
                                                    [@yellowred] => 0
                                                    [@redcards] => 0
                                                    [@isCaptain] => 
                                                    [@shotsTotal] => 
                                                    [@shotsOn] => 
                                                    [@goalsConceded] => 
                                                    [@fouldDrawn] => 
                                                    [@foulsCommitted] => 
                                                    [@tackles] => 
                                                    [@blocks] => 
                                                    [@crossesTotal] => 
                                                    [@crossesAccurate] => 
                                                    [@interceptions] => 
                                                    [@clearances] => 
                                                    [@dispossesed] => 
                                                    [@saves] => 
                                                    [@insideBoxSaves] => 
                                                    [@duelsTotal] => 
                                                    [@duelsWon] => 
                                                    [@dribbleAttempts] => 
                                                    [@dribbleSucc] => 
                                                    [@penComm] => 
                                                    [@penWon] => 
                                                    [@penScored] => 
                                                    [@penMissed] => 
                                                    [@penSaved] => 
                                                    [@passes] => 
                                                    [@pAccuracy] => 
                                                    [@keyPasses] => 
                                                    [@woordworks] => 
                                                    [@rating] => 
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