# Events

Use a **challenge type** as the task `type:` in your blueprint. Open an event page for the rule keys you can check.

Source: CounterStrikeSharp `main` (synced tip `653d651f1ac0`).

## Common types

| Challenge type | Typical use |
|----------------|-------------|
| `player_kill` | Player got a kill |
| `player_trade` | Mutual kill within a short window |
| `player_hurt_attacker` | Player dealt damage |
| `player_bomb_planted` | Player planted the bomb |
| `player_bomb_begindefuse` | Player started defusing |
| `player_bomb_defused` | Player finished a defuse |
| `weapon_fire` | Player fired a weapon |
| `round_start` | Round started |
| `on_player_chat` | Player sent a chat message (listener) |
| `player_chat` | Player sent a chat message |

## All types

<details><summary><b>Players</b> (46)</summary>

| Challenge type | Page |
|----------------|------|
| `entity_killed` | [EventEntityKilled](events/EventEntityKilled) |
| `gg_killed_enemy_attackerid` | [EventGgKilledEnemy](events/EventGgKilledEnemy) |
| `gg_killed_enemy_victimid` | [EventGgKilledEnemy](events/EventGgKilledEnemy) |
| `local_player_controller_team` | [EventLocalPlayerControllerTeam](events/EventLocalPlayerControllerTeam) |
| `local_player_pawn_changed` | [EventLocalPlayerPawnChanged](events/EventLocalPlayerPawnChanged) |
| `local_player_team` | [EventLocalPlayerTeam](events/EventLocalPlayerTeam) |
| `other_death` | [EventOtherDeath](events/EventOtherDeath) |
| `player_achievement_earned` | [EventAchievementEarned](events/EventAchievementEarned) |
| `player_activate` | [EventPlayerActivate](events/EventPlayerActivate) |
| `player_add_sonar_icon` | [EventAddPlayerSonarIcon](events/EventAddPlayerSonarIcon) |
| `player_bot_takeover` | [EventBotTakeover](events/EventBotTakeover) |
| `player_changed_name` | [EventPlayerChangename](events/EventPlayerChangename) |
| `player_connect` | [EventPlayerConnect](events/EventPlayerConnect) |
| `player_connect_full` | [EventPlayerConnectFull](events/EventPlayerConnectFull) |
| `player_death` | [EventPlayerDeath](events/EventPlayerDeath) |
| `player_decal` | [EventPlayerDecal](events/EventPlayerDecal) |
| `player_disconnect` | [EventPlayerDisconnect](events/EventPlayerDisconnect) |
| `player_falldamage` | [EventPlayerFalldamage](events/EventPlayerFalldamage) |
| `player_footstep` | [EventPlayerFootstep](events/EventPlayerFootstep) |
| `player_full_update` | [EventPlayerFullUpdate](events/EventPlayerFullUpdate) |
| `player_givenc4` | [EventPlayerGivenC4](events/EventPlayerGivenC4) |
| `player_got_avenged_teammate` | [EventPlayerAvengedTeammate](events/EventPlayerAvengedTeammate) |
| `player_got_blinded` | [EventPlayerBlind](events/EventPlayerBlind) |
| `player_has_avenged_teammate` | [EventPlayerAvengedTeammate](events/EventPlayerAvengedTeammate) |
| `player_has_blinded` | [EventPlayerBlind](events/EventPlayerBlind) |
| `player_hintmessage` | [EventPlayerHintmessage](events/EventPlayerHintmessage) |
| `player_hurt_attacker` | [EventPlayerHurt](events/EventPlayerHurt) |
| `player_hurt_victim` | [EventPlayerHurt](events/EventPlayerHurt) |
| `player_info` | [EventPlayerInfo](events/EventPlayerInfo) |
| `player_jump` | [EventPlayerJump](events/EventPlayerJump) |
| `player_kill` | [EventPlayerDeath](events/EventPlayerDeath) |
| `player_kill_assist` | [EventPlayerDeath](events/EventPlayerDeath) |
| `player_ping` | [EventPlayerPing](events/EventPlayerPing) |
| `player_ping_stop` | [EventPlayerPingStop](events/EventPlayerPingStop) |
| `player_radio` | [EventPlayerRadio](events/EventPlayerRadio) |
| `player_score` | [EventPlayerScore](events/EventPlayerScore) |
| `player_shoot` | [EventPlayerShoot](events/EventPlayerShoot) |
| `player_sound` | [EventPlayerSound](events/EventPlayerSound) |
| `player_spawn` | [EventPlayerSpawn](events/EventPlayerSpawn) |
| `player_spawned` | [EventPlayerSpawned](events/EventPlayerSpawned) |
| `player_stats_updated` | [EventPlayerStatsUpdated](events/EventPlayerStatsUpdated) |
| `player_team` | [EventPlayerTeam](events/EventPlayerTeam) |
| `player_trade` | [PlayerTrade](events/PlayerTrade) |
| `vip_escaped` | [EventVipEscaped](events/EventVipEscaped) |
| `vip_killed_attacker` | [EventVipKilled](events/EventVipKilled) |
| `vip_killed_userid` | [EventVipKilled](events/EventVipKilled) |

</details>

<details><summary><b>Round</b> (33)</summary>

| Challenge type | Page |
|----------------|------|
| `announce_phase_end` | [EventAnnouncePhaseEnd](events/EventAnnouncePhaseEnd) |
| `begin_new_match` | [EventBeginNewMatch](events/EventBeginNewMatch) |
| `cs_intermission` | [EventCsIntermission](events/EventCsIntermission) |
| `cs_match_end_restart` | [EventCsMatchEndRestart](events/EventCsMatchEndRestart) |
| `cs_pre_restart` | [EventCsPreRestart](events/EventCsPreRestart) |
| `cs_round_final_beep` | [EventCsRoundFinalBeep](events/EventCsRoundFinalBeep) |
| `cs_round_start_beep` | [EventCsRoundStartBeep](events/EventCsRoundStartBeep) |
| `cs_win_panel_match` | [EventCsWinPanelMatch](events/EventCsWinPanelMatch) |
| `cs_win_panel_round` | [EventCsWinPanelRound](events/EventCsWinPanelRound) |
| `game_end` | [EventGameEnd](events/EventGameEnd) |
| `game_phase_changed` | [EventGamePhaseChanged](events/EventGamePhaseChanged) |
| `game_start` | [EventGameStart](events/EventGameStart) |
| `match_end_conditions` | [EventMatchEndConditions](events/EventMatchEndConditions) |
| `round_announce_final` | [EventRoundAnnounceFinal](events/EventRoundAnnounceFinal) |
| `round_announce_last_round_half` | [EventRoundAnnounceLastRoundHalf](events/EventRoundAnnounceLastRoundHalf) |
| `round_announce_match_point` | [EventRoundAnnounceMatchPoint](events/EventRoundAnnounceMatchPoint) |
| `round_announce_match_start` | [EventRoundAnnounceMatchStart](events/EventRoundAnnounceMatchStart) |
| `round_announce_warmup` | [EventRoundAnnounceWarmup](events/EventRoundAnnounceWarmup) |
| `round_end` | [EventRoundEnd](events/EventRoundEnd) |
| `round_end_upload_stats` | [EventRoundEndUploadStats](events/EventRoundEndUploadStats) |
| `round_freeze_end` | [EventRoundFreezeEnd](events/EventRoundFreezeEnd) |
| `round_mvp` | [EventRoundMvp](events/EventRoundMvp) |
| `round_officially_ended` | [EventRoundOfficiallyEnded](events/EventRoundOfficiallyEnded) |
| `round_poststart` | [EventRoundPoststart](events/EventRoundPoststart) |
| `round_prestart` | [EventRoundPrestart](events/EventRoundPrestart) |
| `round_start` | [EventRoundStart](events/EventRoundStart) |
| `round_start_post_nav` | [EventRoundStartPostNav](events/EventRoundStartPostNav) |
| `round_start_pre_entity` | [EventRoundStartPreEntity](events/EventRoundStartPreEntity) |
| `round_time_warning` | [EventRoundTimeWarning](events/EventRoundTimeWarning) |
| `start_halftime` | [EventStartHalftime](events/EventStartHalftime) |
| `survival_announce_phase` | [EventSurvivalAnnouncePhase](events/EventSurvivalAnnouncePhase) |
| `teamplay_round_start` | [EventTeamplayRoundStart](events/EventTeamplayRoundStart) |
| `warmup_end` | [EventWarmupEnd](events/EventWarmupEnd) |

</details>

<details><summary><b>Bomb</b> (15)</summary>

| Challenge type | Page |
|----------------|------|
| `bomb_beep` | [EventBombBeep](events/EventBombBeep) |
| `bomb_defused` | [EventBombDefused](events/EventBombDefused) |
| `bomb_exploded` | [EventBombExploded](events/EventBombExploded) |
| `defuser_dropped` | [EventDefuserDropped](events/EventDefuserDropped) |
| `enter_bombzone` | [EventEnterBombzone](events/EventEnterBombzone) |
| `exit_bombzone` | [EventExitBombzone](events/EventExitBombzone) |
| `player_bomb_abortdefuse` | [EventBombAbortdefuse](events/EventBombAbortdefuse) |
| `player_bomb_abortplant` | [EventBombAbortplant](events/EventBombAbortplant) |
| `player_bomb_begindefuse` | [EventBombBegindefuse](events/EventBombBegindefuse) |
| `player_bomb_beginplant` | [EventBombBeginplant](events/EventBombBeginplant) |
| `player_bomb_defused` | [EventBombDefused](events/EventBombDefused) |
| `player_bomb_dropped` | [EventBombDropped](events/EventBombDropped) |
| `player_bomb_pickup` | [EventBombPickup](events/EventBombPickup) |
| `player_bomb_planted` | [EventBombPlanted](events/EventBombPlanted) |
| `player_defuser_pickup` | [EventDefuserPickup](events/EventDefuserPickup) |

</details>

<details><summary><b>Weapons</b> (25)</summary>

| Challenge type | Page |
|----------------|------|
| `ammo_refill` | [EventAmmoRefill](events/EventAmmoRefill) |
| `buymenu_close` | [EventBuymenuClose](events/EventBuymenuClose) |
| `buymenu_open` | [EventBuymenuOpen](events/EventBuymenuOpen) |
| `buytime_ended` | [EventBuytimeEnded](events/EventBuytimeEnded) |
| `cart_updated` | [EventCartUpdated](events/EventCartUpdated) |
| `dm_bonus_weapon_start` | [EventDmBonusWeaponStart](events/EventDmBonusWeaponStart) |
| `dz_item_interaction` | [EventDzItemInteraction](events/EventDzItemInteraction) |
| `inspect_weapon` | [EventInspectWeapon](events/EventInspectWeapon) |
| `inventory_updated` | [EventInventoryUpdated](events/EventInventoryUpdated) |
| `item_equip` | [EventItemEquip](events/EventItemEquip) |
| `item_pickup` | [EventItemPickup](events/EventItemPickup) |
| `item_pickup_failed` | [EventItemPickupFailed](events/EventItemPickupFailed) |
| `item_pickup_slerp` | [EventItemPickupSlerp](events/EventItemPickupSlerp) |
| `item_purchase` | [EventItemPurchase](events/EventItemPurchase) |
| `item_remove` | [EventItemRemove](events/EventItemRemove) |
| `item_schema_initialized` | [EventItemSchemaInitialized](events/EventItemSchemaInitialized) |
| `player_ammo_pickup` | [EventAmmoPickup](events/EventAmmoPickup) |
| `silencer_detach` | [EventSilencerDetach](events/EventSilencerDetach) |
| `silencer_off` | [EventSilencerOff](events/EventSilencerOff) |
| `silencer_on` | [EventSilencerOn](events/EventSilencerOn) |
| `weapon_fire` | [EventWeaponFire](events/EventWeaponFire) |
| `weapon_fire_on_empty` | [EventWeaponFireOnEmpty](events/EventWeaponFireOnEmpty) |
| `weapon_reload` | [EventWeaponReload](events/EventWeaponReload) |
| `weapon_zoom` | [EventWeaponZoom](events/EventWeaponZoom) |
| `weapon_zoom_rifle` | [EventWeaponZoomRifle](events/EventWeaponZoomRifle) |

</details>

<details><summary><b>Grenades</b> (16)</summary>

| Challenge type | Page |
|----------------|------|
| `decoy_detonate` | [EventDecoyDetonate](events/EventDecoyDetonate) |
| `decoy_firing` | [EventDecoyFiring](events/EventDecoyFiring) |
| `decoy_started` | [EventDecoyStarted](events/EventDecoyStarted) |
| `flashbang_detonate` | [EventFlashbangDetonate](events/EventFlashbangDetonate) |
| `grenade_bounce` | [EventGrenadeBounce](events/EventGrenadeBounce) |
| `grenade_thrown` | [EventGrenadeThrown](events/EventGrenadeThrown) |
| `hegrenade_detonate` | [EventHegrenadeDetonate](events/EventHegrenadeDetonate) |
| `helicopter_grenade_punt_miss` | [EventHelicopterGrenadePuntMiss](events/EventHelicopterGrenadePuntMiss) |
| `inferno_expire` | [EventInfernoExpire](events/EventInfernoExpire) |
| `inferno_extinguish` | [EventInfernoExtinguish](events/EventInfernoExtinguish) |
| `inferno_startburn` | [EventInfernoStartburn](events/EventInfernoStartburn) |
| `molotov_detonate` | [EventMolotovDetonate](events/EventMolotovDetonate) |
| `smoke_beacon_paradrop` | [EventSmokeBeaconParadrop](events/EventSmokeBeaconParadrop) |
| `smokegrenade_detonate` | [EventSmokegrenadeDetonate](events/EventSmokegrenadeDetonate) |
| `smokegrenade_expired` | [EventSmokegrenadeExpired](events/EventSmokegrenadeExpired) |
| `tagrenade_detonate` | [EventTagrenadeDetonate](events/EventTagrenadeDetonate) |

</details>

<details><summary><b>Hostage</b> (9)</summary>

| Challenge type | Page |
|----------------|------|
| `enter_rescuezone` | [EventEnterRescueZone](events/EventEnterRescueZone) |
| `exit_rescuezone` | [EventExitRescueZone](events/EventExitRescueZone) |
| `hostage_call_for_help` | [EventHostageCallForHelp](events/EventHostageCallForHelp) |
| `hostage_follows` | [EventHostageFollows](events/EventHostageFollows) |
| `hostage_hurt` | [EventHostageHurt](events/EventHostageHurt) |
| `hostage_killed` | [EventHostageKilled](events/EventHostageKilled) |
| `hostage_rescued` | [EventHostageRescued](events/EventHostageRescued) |
| `hostage_rescued_all` | [EventHostageRescuedAll](events/EventHostageRescuedAll) |
| `hostage_stops_following` | [EventHostageStopsFollowing](events/EventHostageStopsFollowing) |

</details>

<details><summary><b>Vote</b> (13)</summary>

| Challenge type | Page |
|----------------|------|
| `enable_restart_voting` | [EventEnableRestartVoting](events/EventEnableRestartVoting) |
| `endmatch_mapvote_selecting_map` | [EventEndmatchMapvoteSelectingMap](events/EventEndmatchMapvoteSelectingMap) |
| `player_reset_vote` | [EventPlayerResetVote](events/EventPlayerResetVote) |
| `start_vote` | [EventStartVote](events/EventStartVote) |
| `vote_cast` | [EventVoteCast](events/EventVoteCast) |
| `vote_cast_no` | [EventVoteCastNo](events/EventVoteCastNo) |
| `vote_cast_yes` | [EventVoteCastYes](events/EventVoteCastYes) |
| `vote_changed` | [EventVoteChanged](events/EventVoteChanged) |
| `vote_ended` | [EventVoteEnded](events/EventVoteEnded) |
| `vote_failed` | [EventVoteFailed](events/EventVoteFailed) |
| `vote_options` | [EventVoteOptions](events/EventVoteOptions) |
| `vote_passed` | [EventVotePassed](events/EventVotePassed) |
| `vote_started` | [EventVoteStarted](events/EventVoteStarted) |

</details>

<details><summary><b>Server</b> (56)</summary>

| Challenge type | Page |
|----------------|------|
| `achievement_earned_local` | [EventAchievementEarnedLocal](events/EventAchievementEarnedLocal) |
| `achievement_event` | [EventAchievementEvent](events/EventAchievementEvent) |
| `achievement_info_loaded` | [EventAchievementInfoLoaded](events/EventAchievementInfoLoaded) |
| `achievement_write_failed` | [EventAchievementWriteFailed](events/EventAchievementWriteFailed) |
| `client_disconnect` | [EventClientDisconnect](events/EventClientDisconnect) |
| `client_loadout_changed` | [EventClientLoadoutChanged](events/EventClientLoadoutChanged) |
| `clientside_lesson_closed` | [EventClientsideLessonClosed](events/EventClientsideLessonClosed) |
| `clientside_reload_custom_econ` | [EventClientsideReloadCustomEcon](events/EventClientsideReloadCustomEcon) |
| `demo_skip` | [EventDemoSkip](events/EventDemoSkip) |
| `demo_start` | [EventDemoStart](events/EventDemoStart) |
| `demo_stop` | [EventDemoStop](events/EventDemoStop) |
| `difficulty_changed` | [EventDifficultyChanged](events/EventDifficultyChanged) |
| `game_init` | [EventGameInit](events/EventGameInit) |
| `game_message` | [EventGameMessage](events/EventGameMessage) |
| `game_newmap` | [EventGameNewmap](events/EventGameNewmap) |
| `gameinstructor_draw` | [EventGameinstructorDraw](events/EventGameinstructorDraw) |
| `gameinstructor_nodraw` | [EventGameinstructorNodraw](events/EventGameinstructorNodraw) |
| `gameui_hidden` | [EventGameuiHidden](events/EventGameuiHidden) |
| `gc_connected` | [EventGcConnected](events/EventGcConnected) |
| `hostname_changed` | [EventHostnameChanged](events/EventHostnameChanged) |
| `instructor_close_lesson` | [EventInstructorCloseLesson](events/EventInstructorCloseLesson) |
| `instructor_server_hint_create_hint_activator_userid` | [EventInstructorServerHintCreate](events/EventInstructorServerHintCreate) |
| `instructor_server_hint_create_userid` | [EventInstructorServerHintCreate](events/EventInstructorServerHintCreate) |
| `instructor_server_hint_stop` | [EventInstructorServerHintStop](events/EventInstructorServerHintStop) |
| `instructor_start_lesson` | [EventInstructorStartLesson](events/EventInstructorStartLesson) |
| `jointeam_failed` | [EventJointeamFailed](events/EventJointeamFailed) |
| `map_shutdown` | [EventMapShutdown](events/EventMapShutdown) |
| `map_transition` | [EventMapTransition](events/EventMapTransition) |
| `nav_blocked` | [EventNavBlocked](events/EventNavBlocked) |
| `nav_generate` | [EventNavGenerate](events/EventNavGenerate) |
| `nextlevel_changed` | [EventNextlevelChanged](events/EventNextlevelChanged) |
| `seasoncoin_levelup` | [EventSeasoncoinLevelup](events/EventSeasoncoinLevelup) |
| `server_cvar` | [EventServerCvar](events/EventServerCvar) |
| `server_message` | [EventServerMessage](events/EventServerMessage) |
| `server_pre_shutdown` | [EventServerPreShutdown](events/EventServerPreShutdown) |
| `server_shutdown` | [EventServerShutdown](events/EventServerShutdown) |
| `server_spawn` | [EventServerSpawn](events/EventServerSpawn) |
| `set_instructor_group_enabled` | [EventSetInstructorGroupEnabled](events/EventSetInstructorGroupEnabled) |
| `sfuievent` | [EventSfuievent](events/EventSfuievent) |
| `spec_mode_updated` | [EventSpecModeUpdated](events/EventSpecModeUpdated) |
| `spec_target_updated` | [EventSpecTargetUpdated](events/EventSpecTargetUpdated) |
| `store_pricesheet_updated` | [EventStorePricesheetUpdated](events/EventStorePricesheetUpdated) |
| `switch_team` | [EventSwitchTeam](events/EventSwitchTeam) |
| `team_info` | [EventTeamInfo](events/EventTeamInfo) |
| `team_intro_end` | [EventTeamIntroEnd](events/EventTeamIntroEnd) |
| `team_intro_start` | [EventTeamIntroStart](events/EventTeamIntroStart) |
| `team_score` | [EventTeamScore](events/EventTeamScore) |
| `teamchange_pending` | [EventTeamchangePending](events/EventTeamchangePending) |
| `tournament_reward` | [EventTournamentReward](events/EventTournamentReward) |
| `trial_time_expired` | [EventTrialTimeExpired](events/EventTrialTimeExpired) |
| `ugc_file_download_finished` | [EventUgcFileDownloadFinished](events/EventUgcFileDownloadFinished) |
| `ugc_file_download_start` | [EventUgcFileDownloadStart](events/EventUgcFileDownloadStart) |
| `ugc_map_download_error` | [EventUgcMapDownloadError](events/EventUgcMapDownloadError) |
| `ugc_map_info_received` | [EventUgcMapInfoReceived](events/EventUgcMapInfoReceived) |
| `ugc_map_unsubscribed` | [EventUgcMapUnsubscribed](events/EventUgcMapUnsubscribed) |
| `user_data_downloaded` | [EventUserDataDownloaded](events/EventUserDataDownloaded) |

</details>

<details><summary><b>Listeners</b> (28)</summary>

| Challenge type | Page |
|----------------|------|
| `on_client_authorized` | [OnClientAuthorized](events/OnClientAuthorized) |
| `on_client_connect` | [OnClientConnect](events/OnClientConnect) |
| `on_client_connected` | [OnClientConnected](events/OnClientConnected) |
| `on_client_disconnect` | [OnClientDisconnect](events/OnClientDisconnect) |
| `on_client_disconnect_post` | [OnClientDisconnectPost](events/OnClientDisconnectPost) |
| `on_client_put_in_server` | [OnClientPutInServer](events/OnClientPutInServer) |
| `on_client_voice` | [OnClientVoice](events/OnClientVoice) |
| `on_custom_hud_clicked` | [OnCustomHudClicked](events/OnCustomHudClicked) |
| `on_entity_created` | [OnEntityCreated](events/OnEntityCreated) |
| `on_entity_deleted` | [OnEntityDeleted](events/OnEntityDeleted) |
| `on_entity_parent_changed` | [OnEntityParentChanged](events/OnEntityParentChanged) |
| `on_entity_spawned` | [OnEntitySpawned](events/OnEntitySpawned) |
| `on_entity_take_damage_post` | [OnEntityTakeDamagePost](events/OnEntityTakeDamagePost) |
| `on_entity_take_damage_pre` | [OnEntityTakeDamagePre](events/OnEntityTakeDamagePre) |
| `on_game_server_steam_api_activated` | [OnGameServerSteamAPIActivated](events/OnGameServerSteamAPIActivated) |
| `on_game_server_steam_api_deactivated` | [OnGameServerSteamAPIDeactivated](events/OnGameServerSteamAPIDeactivated) |
| `on_host_name_changed` | [OnHostNameChanged](events/OnHostNameChanged) |
| `on_map_end` | [OnMapEnd](events/OnMapEnd) |
| `on_map_start` | [OnMapStart](events/OnMapStart) |
| `on_metamod_all_plugins_loaded` | [OnMetamodAllPluginsLoaded](events/OnMetamodAllPluginsLoaded) |
| `on_player_buttons_changed` | [OnPlayerButtonsChanged](events/OnPlayerButtonsChanged) |
| `on_player_chat` | [OnPlayerChat](events/OnPlayerChat) |
| `on_player_take_damage_post` | [OnPlayerTakeDamagePost](events/OnPlayerTakeDamagePost) |
| `on_player_take_damage_pre` | [OnPlayerTakeDamagePre](events/OnPlayerTakeDamagePre) |
| `on_server_hibernation_update` | [OnServerHibernationUpdate](events/OnServerHibernationUpdate) |
| `on_server_pre_fatal_shutdown` | [OnServerPreFatalShutdown](events/OnServerPreFatalShutdown) |
| `on_server_precache_resources` | [OnServerPrecacheResources](events/OnServerPrecacheResources) |
| `player_chat` | [OnPlayerChat](events/OnPlayerChat) |

</details>

<details><summary><b>Other</b> (58)</summary>

| Challenge type | Page |
|----------------|------|
| `add_bullet_hit_marker` | [EventAddBulletHitMarker](events/EventAddBulletHitMarker) |
| `bonus_updated` | [EventBonusUpdated](events/EventBonusUpdated) |
| `break_breakable` | [EventBreakBreakable](events/EventBreakBreakable) |
| `break_prop` | [EventBreakProp](events/EventBreakProp) |
| `broken_breakable` | [EventBrokenBreakable](events/EventBrokenBreakable) |
| `bullet_damage_given` | [EventBulletDamage](events/EventBulletDamage) |
| `bullet_damage_taken` | [EventBulletDamage](events/EventBulletDamage) |
| `bullet_impact` | [EventBulletImpact](events/EventBulletImpact) |
| `choppers_incoming_warning` | [EventChoppersIncomingWarning](events/EventChoppersIncomingWarning) |
| `cs_game_disconnected` | [EventCsGameDisconnected](events/EventCsGameDisconnected) |
| `cs_prev_next_spectator` | [EventCsPrevNextSpectator](events/EventCsPrevNextSpectator) |
| `door_break` | [EventDoorBreak](events/EventDoorBreak) |
| `door_close` | [EventDoorClose](events/EventDoorClose) |
| `door_closed` | [EventDoorClosed](events/EventDoorClosed) |
| `door_moving` | [EventDoorMoving](events/EventDoorMoving) |
| `door_open` | [EventDoorOpen](events/EventDoorOpen) |
| `drone_above_roof` | [EventDroneAboveRoof](events/EventDroneAboveRoof) |
| `drone_cargo_detached` | [EventDroneCargoDetached](events/EventDroneCargoDetached) |
| `drone_dispatched` | [EventDroneDispatched](events/EventDroneDispatched) |
| `dronegun_attack` | [EventDronegunAttack](events/EventDronegunAttack) |
| `drop_rate_modified` | [EventDropRateModified](events/EventDropRateModified) |
| `dynamic_shadow_light_changed` | [EventDynamicShadowLightChanged](events/EventDynamicShadowLightChanged) |
| `endmatch_cmm_start_reveal_items` | [EventEndmatchCmmStartRevealItems](events/EventEndmatchCmmStartRevealItems) |
| `enter_buyzone` | [EventEnterBuyzone](events/EventEnterBuyzone) |
| `entity_visible` | [EventEntityVisible](events/EventEntityVisible) |
| `event_ticket_modified` | [EventEventTicketModified](events/EventEventTicketModified) |
| `exit_buyzone` | [EventExitBuyzone](events/EventExitBuyzone) |
| `finale_start` | [EventFinaleStart](events/EventFinaleStart) |
| `firstbombs_incoming_warning` | [EventFirstbombsIncomingWarning](events/EventFirstbombsIncomingWarning) |
| `flare_ignite_npc` | [EventFlareIgniteNpc](events/EventFlareIgniteNpc) |
| `guardian_wave_restart` | [EventGuardianWaveRestart](events/EventGuardianWaveRestart) |
| `hide_deathpanel` | [EventHideDeathpanel](events/EventHideDeathpanel) |
| `loot_crate_opened` | [EventLootCrateOpened](events/EventLootCrateOpened) |
| `loot_crate_visible` | [EventLootCrateVisible](events/EventLootCrateVisible) |
| `material_default_complete` | [EventMaterialDefaultComplete](events/EventMaterialDefaultComplete) |
| `mb_input_lock_cancel` | [EventMbInputLockCancel](events/EventMbInputLockCancel) |
| `mb_input_lock_success` | [EventMbInputLockSuccess](events/EventMbInputLockSuccess) |
| `open_crate_instr` | [EventOpenCrateInstr](events/EventOpenCrateInstr) |
| `parachute_deploy` | [EventParachuteDeploy](events/EventParachuteDeploy) |
| `parachute_pickup` | [EventParachutePickup](events/EventParachutePickup) |
| `physgun_pickup` | [EventPhysgunPickup](events/EventPhysgunPickup) |
| `ragdoll_dissolved` | [EventRagdollDissolved](events/EventRagdollDissolved) |
| `read_game_titledata` | [EventReadGameTitledata](events/EventReadGameTitledata) |
| `repost_xbox_achievements` | [EventRepostXboxAchievements](events/EventRepostXboxAchievements) |
| `reset_game_titledata` | [EventResetGameTitledata](events/EventResetGameTitledata) |
| `show_deathpanel_killer_controller` | [EventShowDeathpanel](events/EventShowDeathpanel) |
| `show_deathpanel_victim` | [EventShowDeathpanel](events/EventShowDeathpanel) |
| `show_survival_respawn_status` | [EventShowSurvivalRespawnStatus](events/EventShowSurvivalRespawnStatus) |
| `survival_no_respawns_final` | [EventSurvivalNoRespawnsFinal](events/EventSurvivalNoRespawnsFinal) |
| `survival_no_respawns_warning` | [EventSurvivalNoRespawnsWarning](events/EventSurvivalNoRespawnsWarning) |
| `survival_paradrop_break` | [EventSurvivalParadropBreak](events/EventSurvivalParadropBreak) |
| `survival_paradrop_spawn` | [EventSurvivalParadropSpawn](events/EventSurvivalParadropSpawn) |
| `survival_teammate_respawn` | [EventSurvivalTeammateRespawn](events/EventSurvivalTeammateRespawn) |
| `teamplay_broadcast_audio` | [EventTeamplayBroadcastAudio](events/EventTeamplayBroadcastAudio) |
| `update_matchmaking_stats` | [EventUpdateMatchmakingStats](events/EventUpdateMatchmakingStats) |
| `weaponhud_selection` | [EventWeaponhudSelection](events/EventWeaponhudSelection) |
| `write_game_titledata` | [EventWriteGameTitledata](events/EventWriteGameTitledata) |
| `write_profile_data` | [EventWriteProfileData](events/EventWriteProfileData) |

</details>
