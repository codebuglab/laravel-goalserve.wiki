# Soccer
```php
$goalServe = GoalServe::odds()->soccer()->cat('soccer_10')->market('16,2')->get(); // return array
```
- example of the returned array: 
```php
Array
(
    [scores] => Array
        (
            [sport] => soccer
            [ts] => 1695165290
            [categories] => Array
                (
                    [0] => Array
                        (
                            [name] => Germany: Dfb Pokal
                            [gid] => 1226
                            [id] => 1226
                            [matches] => Array
                                (
                                    [0] => Array
                                        (
                                            [id] => 4967873
                                            [status] => 18:45
                                            [date] => Sep 27
                                            [formatted_date] => 27.09.2023
                                            [time] => 18:45
                                            [venue] => 
                                            [static_id] => 3331769
                                            [fix_id] => 3839048
                                            [localteam] => Array
                                                (
                                                    [id] => 10672
                                                    [name] => Wehen
                                                    [goals] => ?
                                                )

                                            [visitorteam] => Array
                                                (
                                                    [id] => 10552
                                                    [name] => RB Leipzig
                                                    [goals] => ?
                                                )

                                            [events] => 
                                            [ht] => Array
                                                (
                                                    [score] => 
                                                )

                                            [odds] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [id] => 2
                                                            [value] => Home/Away
                                                            [stop] => False
                                                            [bookmakers] => Array
                                                                (
                                                                    [0] => Array
                                                                        (
                                                                            [id] => 2
                                                                            [name] => bwin
                                                                            [stop] => False
                                                                            [ts] => 1695060953
                                                                            [odds] => Array
                                                                                (
                                                                                    [0] => Array
                                                                                        (
                                                                                            [name] => Home
                                                                                            [value] => 11.00
                                                                                            [stop] => False
                                                                                        )

                                                                                    [1] => Array
                                                                                        (
                                                                                            [name] => Away
                                                                                            [value] => 1.04
                                                                                            [stop] => False
                                                                                        )

                                                                                )

                                                                        )

                                                                    ...
                                                                )

                                                        )

                                                    ...
                                                )

                                        )

                                    ...
                                )

                        )
                    ...
                )

        )

)
```

## Filters
- ** Date Start & Date End:** `GoalServe::odds()->soccer()->cat('soccer_10')->dateStart('18.09.2023')->dateEnd('19.09.2023')->get();` where date start and date end with `dd.mm.yyyy` format.
