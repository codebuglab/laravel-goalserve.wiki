# League
```php
$leagueId = 1204;
$goalServe = GoalServe::soccerCommentaries()->league($leagueId)->get(); // return array
```

## Filter
- **Date:** `GoalServe::soccerCommentaries()->league(1204)->date('18.09.2023')->get();` where date with `dd.mm.yyyy` format.

# match
```php
$matchId = 2505310;

$leagueId = 1457;

$goalServe = GoalServe::soccerCommentaries()->match($matchId, $leagueId)->get(); // return array
```

# Predicted
```php
$leagueId = 1204;

$goalServe = GoalServe::soccerCommentaries()->predicted($leagueId)->get(); // return array
```
