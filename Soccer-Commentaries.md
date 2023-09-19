# League
```php
$leagueId = 1204;
$goalServe = GoalServe::soccerCommentaries()->league($leagueId)->get(); // return array
```

## Filter
- **Date:** `GoalServe::soccerCommentaries()->league(1204)->date('18.09.2023')->get();` where date with `dd.mm.yyyy` format.
