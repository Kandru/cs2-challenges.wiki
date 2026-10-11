# EventPlayerHurt (player_hurt_attacker / player_hurt_victim)

CSS game event `player_hurt` (`EventPlayerHurt`).

Who gets credit: the **event player(s)** listed under challenge types.

## Challenge types

Put one of these in your task `type:` field:

- `player_hurt_attacker`
- `player_hurt_victim`

## Rule keys

Unknown keys never match - see [Rules](../rules).

| Key | Type |
|-----|------|
| [global event data](../rules/GlobalEventData) | see page |
| [player data](../rules/GlobalPlayerData) | prefixes `attacker`, `userid`, `victim` |
| `armor` | int |
| `dmg_armor` | int |
| `dmgarmor` | int |
| `dmg_health` | int |
| `dmghealth` | int |
| `health` | int |
| `hitgroup` | int |
| `weapon` | string |
| `isteamdamage` | bool |
| `isselfdamage` | bool |
