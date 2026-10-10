# MyScoreboard Game Alerts

[MMM-MyScoreboard](https://github.com/dathbe/MMM-MyScoreboard) can provide the
scores and game state, while MessageCenter acts only as the presentation layer
for a few useful milestones. MessageCenter does not fetch sports data or try to
interpret a league feed itself.

The integration deliberately favors calm, glanceable messages:

- Game started
- Halftime, when the provider supplies a halftime state
- Final score

Score-by-score updates are not retained by MessageCenter. That keeps basketball
and other high-scoring games from flooding the inbox.

## Current availability

The outgoing `MYSCOREBOARD_GAME_EVENT` feature is proposed to MyScoreboard in
[pull request 242](https://github.com/dathbe/MMM-MyScoreboard/pull/242). Until
that work is available in an official MyScoreboard release, this integration is
for testing with that feature branch rather than routine production installs.

## MyScoreboard configuration

Add the milestone settings to the MyScoreboard module that already lists the
teams you follow:

```js
{
  module: "MMM-MyScoreboard",
  position: "top_left",
  config: {
    gameEventNotifications: {
      enabled: true,
      events: ["game.started", "game.halftime", "game.final"]
    },
    sports: [
      { league: "USA_MLS", teams: ["ORL"] },
      { league: "NBA", teams: ["ORL"] }
    ]
  }
}
```

Use the league and team codes documented by MyScoreboard. The example teams are
only illustrative.

MyScoreboard can also run without a `position` when it is used only as a data
provider for MessageCenter. Give it a position if you also want the normal
scoreboard visible on the mirror.

The first provider update after startup establishes a baseline and does not
create a message. A message appears when a followed game later crosses one of
the enabled milestones.

## MessageCenter configuration

The adapter is enabled by default in MessageCenter 0.7.0 and later. This
explicit form is equivalent:

```js
internalNotifications: {
  myScoreboard: {
    enabled: true
  }
}
```

Set `enabled: false` to ignore MyScoreboard milestones without disabling other
MagicMirror notification sources.

## Message behavior

MessageCenter uses a stable ID for each game and milestone, so repeated provider
updates replace the existing entry rather than creating duplicates.

| Milestone | Urgency | Retention | Expiration |
|---|---|---|---|
| Game started | Passive | Archive | 6 hours |
| Halftime | Attention | Until viewed | 4 hours |
| Final | Attention | Until viewed | 12 hours |

Line mode presents the matchup and time in a small region. Compact and full-page
modes can show the generated score detail. Team and league data remain owned by
MyScoreboard; MessageCenter only normalizes and displays the event.
