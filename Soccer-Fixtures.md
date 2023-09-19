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