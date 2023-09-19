# league
```php
$leagueId = 1205;

$goalServe = GoalServe::standings()->league($leagueId)->get(); // return array
```

## Filters
- **Season:** `GoalServe::standings()->league(1205)->season('2018-2019')->get();` Season should be string containing start year and end year of the season with dash between them.