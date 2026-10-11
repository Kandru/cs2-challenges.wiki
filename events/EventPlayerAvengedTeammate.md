# EventPlayerAvengedTeammate (player_has_avenged_teammate / player_got_avenged_teammate)

CSS game event `player_avenged_teammate` (`EventPlayerAvengedTeammate`).

Who gets credit: the **event player(s)** listed under challenge types.

## Challenge types

Put one of these in your task `type:` field:

- `player_has_avenged_teammate`
- `player_got_avenged_teammate`

## Rule keys

Unknown keys never match - see [Rules](../rules).

| Key | Type |
|-----|------|
| [global event data](../rules/GlobalEventData) | see page |
| [player data](../rules/GlobalPlayerData) | prefixes `avenged_player_id`, `victim`, `avenger_id`, `avenger` |
| `isselfavenged` | bool |
