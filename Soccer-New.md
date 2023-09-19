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