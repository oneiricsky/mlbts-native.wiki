_This page is generated from `work/map/index/` (and `work/map/saves/schema.json` for Save schema) by `tools/map_functions_doc.py`, built from the game's own code and saves with `tools/map_roles.py` and `tools/save_schema.py`. Edit the tool, not this page._

Region C holds 13,145 functions from `0x7000c00000` to `0x7000ffffff`. 2,672 carry their own evidence: 0 are named by a symbol or an import, and the rest quote a string, a file name or a library. The other 10,473 are known only by their shape or their callers; they are counted at the foot of this page and per 256 KB window on [Function census](Function-census).

## Named and string-bearing functions

2,672 functions, in address order, folded in 256 KB bands. Open the band you need.

<details>
<summary>0x7000c00000 – 0x7000c3ffff · 402 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000c0006c | 0x1e8 | 0 | uses "PlayerCardPrevBigBoardPlayer" | string in the body |
| 0x7000c0038c | 0x48 | 0 | sets franchise option 8 through f_700076c360 | body read (batch 098) |
| 0x7000c0042c | 0x48 | 0 | sets franchise option 9 through f_700076c360 | body read (batch 098) |
| 0x7000c00670 | 0x4b4 | 1 | uses "CURR_SCOUT_INDEX" | string in the body |
| 0x7000c0137c | 0xd7c | 0 | uses "%s %s, %s" | string in the body |
| 0x7000c02790 | 0x16b4 | 1 | uses "[%d, %s, %s, %s, %s]" | string in the body |
| 0x7000c045f4 | 0xc | 0 | uses "AmateurBigBoard" | string in the body |
| 0x7000c04a30 | 0x330 | 0 | uses "AmateurDraftSimmed" | string in the body |
| 0x7000c05d50 | 0x260 | 0 | appends names with strlen/strcat into buffer at +0x5e8c | body read (batch 098) |
| 0x7000c05ff4 | 0x118 | 0 | uses "ResultsTableRight" | string in the body |
| 0x7000c06170 | 0x1c8 | 0 | uses "AmateurList" | string in the body |
| 0x7000c06338 | 0x13c | 0 | uses "ResultsTableRight" | string in the body |
| 0x7000c06474 | 0x1dc | 0 | uses "PlayerCardPrevAmateurPlayer" | string in the body |
| 0x7000c06c90 | 0x3d4 | 1 | uses "IS_USER_TEAM_INX" | string in the body |
| 0x7000c07d00 | 0xe0 | 3 | builds a name with strcpy from the +0x5e80 id | body read (batch 098) |
| 0x7000c07de0 | 0xe0 | 2 | copies one of two names with strcpy based on mode | body read (batch 098) |
| 0x7000c08e34 | 0xc | 0 | uses "AmateurDraftBoard" | string in the body |
| 0x7000c08fb0 | 0x114 | 1 | uses "WORLD_SERIES_WINNER" | string in the body |
| 0x7000c09804 | 0x300 | 0 | uses "%.2f%%" | string in the body |
| 0x7000c09b28 | 0xc | 0 | uses "AmateurLottery" | string in the body |
| 0x7000c09cb0 | 0x11c | 1 | uses "TABLE_INDEX" | string in the body |
| 0x7000c0a37c | 0xc4 | 0 | uses "PlayerCardPrevPlayer" | string in the body |
| 0x7000c0a440 | 0x168 | 0 | uses "No Players" | string in the body |
| 0x7000c0a894 | 0x1dc | 0 | uses "Sign Draft Picks View Data" | string in the body |
| 0x7000c0aadc | 0xc | 0 | uses "ViewDraftPicks" | string in the body |
| 0x7000c0acd0 | 0x264 | 1 | uses "CONTROLLER_IS_CAPTAIN" | string in the body |
| 0x7000c0af8c | 0x3a4 | 0 | uses "TeamSelect" | string in the body |
| 0x7000c0b340 | 0x38 | 1 | uses "TEXTURE" | string in the body |
| 0x7000c0b378 | 0xe8 | 1 | builds TeamSelect list via f_7000df0e34, branches on mode 1 | body read (batch 098) |
| 0x7000c0b460 | 0x70 | 0 | allocates 0x78 bytes and fills them from +0xc98 FE system | body read (batch 098) |
| 0x7000c0b4d4 | 0x54 | 0 | allocates 0x10 bytes and loads the roster file via f_70009a385c | body read (batch 098) |
| 0x7000c0b568 | 0x38 | 1 | registers a SoundMan object, storing it at +0xa58 | body read (batch 098) |
| 0x7000c0b860 | 0x70 | 0 | uses "FE_InitSettings" | string in the body |
| 0x7000c0b8d0 | 0xa50 | 2 | uses "Found runner at index %d " | string in the body |
| 0x7000c0c390 | 0x410 | 1 | uses "INNING_SCORES" | string in the body |
| 0x7000c0c7a0 | 0x63c | 1 | uses "TODAY'S STATS" | string in the body |
| 0x7000c0ce4c | 0x84 | 1 | uses "GameInProgress" | string in the body |
| 0x7000c0d090 | 0x168 | 1 | formats text with snprintf after f_7001823640 lookup | body read (batch 098) |
| 0x7000c0d330 | 0xc | 0 | uses "GameInProgress" | string in the body |
| 0x7000c0d4f0 | 0x1cc | 0 | uses "ModeEntryRoster" | string in the body |
| 0x7000c0d728 | 0x90 | 0 | parses a ROAD TO THE SHOW argument via f_7000d74ba4 then f_7000d75160 | body read (batch 098) |
| 0x7000c0d82c | 0x70 | 0 | uses "true" | string in the body |
| 0x7000c0d8d4 | 0x8c | 0 | uses "Announcements" | string in the body |
| 0x7000c0d970 | 0xdc | 1 | uses "SHOW_DYNAMIC_PANELS" | string in the body |
| 0x7000c0db00 | 0x154 | 1 | uses "DYNAMIC_PANELS" | string in the body |
| 0x7000c0dc6c | 0x2b8 | 0 | uses "display_time" | string in the body |
| 0x7000c0df84 | 0xc | 0 | uses "GameModesMain" | string in the body |
| 0x7000c0e6c8 | 0x94 | 1 | formats the value from f_7000c9d404 with snprintf | body read (batch 098) |
| 0x7000c0e75c | 0x74 | 1 | renders progress text with f_7000c9dde0 and snprintf | body read (batch 098) |
| 0x7000c0e7d0 | 0x704 | 5 | uses "rating_delta" | string in the body |
| 0x7000c0eed4 | 0xb4 | 2 | formats a string via snprintf after f_7000c9dde0 | body read (batch 098) |
| 0x7000c0f250 | 0xa0 | 1 | uses "IS_ALL_STAR_GAME" | string in the body |
| 0x7000c0f45c | 0xc | 0 | uses "LaunchPad" | string in the body |
| 0x7000c0f5c0 | 0x150 | 0 | uses "RIGHT" | string in the body |
| 0x7000c0f720 | 0x1a0 | 1 | uses "BATTERS_STRIKEOUTS" | string in the body |
| 0x7000c0fd00 | 0x16c | 0 | uses "Number of players with matchup stats is %d " | string in the body |
| 0x7000c0fe94 | 0xc | 0 | uses "MatchupStats" | string in the body |
| 0x7000c100c4 | 0xc | 0 | uses "LockerMain" | string in the body |
| 0x7000c10110 | 0xec | 1 | uses "TOTAL_COLLECTED" | string in the body |
| 0x7000c101fc | 0x80 | 0 | uses "collection_groups" | string in the body |
| 0x7000c1027c | 0x94 | 0 | uses "collection_group_id" | string in the body |
| 0x7000c10310 | 0x2a0 | 0 | uses "progress_current" | string in the body |
| 0x7000c105b0 | 0x47c | 0 | uses "collection_index" | string in the body |
| 0x7000c10a2c | 0x78 | 0 | uses "DATA_C_CURRENT" | string in the body |
| 0x7000c10aa4 | 0xc8 | 0 | uses "total_pages" | string in the body |
| 0x7000c10b90 | 0x140 | 0 | uses "collection_group" | string in the body |
| 0x7000c10cd0 | 0xdc | 0 | uses "DATA_C_CURRENT" | string in the body |
| 0x7000c10dac | 0xf4 | 0 | uses "DATA_C_REWARD_ITEM" | string in the body |
| 0x7000c10ea0 | 0x90 | 0 | uses "DATA_C_CURRENT" | string in the body |
| 0x7000c10f30 | 0x170 | 0 | uses "collection_index" | string in the body |
| 0x7000c110a0 | 0xe0 | 0 | uses "collection_index" | string in the body |
| 0x7000c11180 | 0x108 | 0 | uses "collection_index" | string in the body |
| 0x7000c112a0 | 0x138 | 0 | uses "Unlock Card (Make Collectable)" | string in the body |
| 0x7000c114fc | 0xe4 | 0 | uses "FIRST_CARD_%d" | string in the body |
| 0x7000c115e0 | 0x1f0 | 1 | uses "collection" | string in the body |
| 0x7000c117d0 | 0xf8 | 4 | uses "collection_index" | string in the body |
| 0x7000c118c8 | 0xc | 0 | uses "ol_Collections" | string in the body |
| 0x7000c11fd0 | 0x118 | 1 | uses "BUDDY_LIST_TOTAL_USERS" | string in the body |
| 0x7000c120e8 | 0x178 | 0 | uses "mlb_live_rosters" | string in the body |
| 0x7000c12260 | 0x360 | 0 | uses "League creation successful. ID: [%s] " | string in the body |
| 0x7000c125c0 | 0x570 | 0 | uses "PlatformUsername" | string in the body |
| 0x7000c12b30 | 0x1e8 | 1 | uses "LG_CREATE_LIST" | string in the body |
| 0x7000c12d74 | 0x11c | 0 | uses "Enter Username" | string in the body |
| 0x7000c12e90 | 0x22c | 0 | uses "BuddyList" | string in the body |
| 0x7000c130bc | 0x1c4 | 0 | uses "BuddyList" | string in the body |
| 0x7000c13280 | 0x1c4 | 1 | uses "InvitedTable" | string in the body |
| 0x7000c13484 | 0x8c | 0 | parses a number with strtoul into the +0xb8 field | body read (batch 098) |
| 0x7000c13510 | 0x60 | 0 | uses "Invite By Name" | string in the body |
| 0x7000c13570 | 0x14c | 0 | uses "No players found matching %s." | string in the body |
| 0x7000c13af0 | 0x15c | 1 | uses "playoff_teams" | string in the body |
| 0x7000c13c4c | 0xc | 0 | uses "lg_Create" | string in the body |
| 0x7000c14620 | 0x1cc | 4 | copies a string then memmoves into the f_7000c147ec vector | body read (batch 098) |
| 0x7000c147ec | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000c148c0 | 0x320 | 0 | builds a Leagues record with commissioner_platform_id via f_7000937d90 | body read (batch 098) |
| 0x7000c14be0 | 0x240 | 0 | uses "league_ids" | string in the body |
| 0x7000c14e20 | 0x40 | 0 | uses "MY_LEAGUES_DATA" | string in the body |
| 0x7000c14e60 | 0x88 | 0 | logs the stats.bin read failure with f_70009a34ac | body read (batch 098) |
| 0x7000c14ee8 | 0x44 | 0 | reports a stats.bin failure then calls f_7001824c18(0x13) | body read (batch 098) |
| 0x7000c14f2c | 0xf8 | 0 | uses "mlb_team_id" | string in the body |
| 0x7000c15230 | 0x230 | 0 | serialises an lg_Entry record with memmove and f_70000e3894 | body read (batch 098) |
| 0x7000c15460 | 0xc | 1 | uses "lg_Entry" | string in the body |
| 0x7000c15b90 | 0x3c0 | 0 | uses "sort_ascending" | string in the body |
| 0x7000c15f50 | 0xbc | 0 | uses "FIND_DATA_CURRENT" | string in the body |
| 0x7000c1600c | 0x1a4 | 0 | uses "pitching_difficulty" | string in the body |
| 0x7000c161b0 | 0xd0 | 0 | uses "LEAGUENAME" | string in the body |
| 0x7000c16280 | 0x120 | 0 | uses "total_pages" | string in the body |
| 0x7000c163a0 | 0x168 | 0 | uses "Search" | string in the body |
| 0x7000c16534 | 0x198 | 0 | uses "commissioner_platform_id" | string in the body |
| 0x7000c166cc | 0x200 | 1 | uses "League Options" | string in the body |
| 0x7000c168cc | 0x60 | 2 | uses "num_teams" | string in the body |
| 0x7000c16a5c | 0xb4 | 0 | uses "num_teams" | string in the body |
| 0x7000c16b18 | 0xc | 0 | uses "lg_Find" | string in the body |
| 0x7000c17210 | 0x21c | 0 | uses "dynamic_filters" | string in the body |
| 0x7000c1742c | 0xc4 | 0 | uses "league_game_id" | string in the body |
| 0x7000c174f0 | 0x480 | 0 | uses "opp_mlb_team_id" | string in the body |
| 0x7000c17970 | 0x1b0 | 0 | uses "opp_mlb_team_id" | string in the body |
| 0x7000c17b20 | 0x84c | 0 | uses "league.team_view" | string in the body |
| 0x7000c1836c | 0x88 | 0 | uses "OPPONENT" | string in the body |
| 0x7000c183f4 | 0x84 | 0 | uses "league_team" | string in the body |
| 0x7000c185bc | 0x60 | 0 | uses "CC_FILTER" | string in the body |
| 0x7000c18624 | 0x84 | 0 | uses "mlb_team_id" | string in the body |
| 0x7000c18708 | 0xc | 0 | uses "lg_GameManagement" | string in the body |
| 0x7000c18cf0 | 0x378 | 0 | uses "league_teams_right" | string in the body |
| 0x7000c19068 | 0x88 | 0 | uses "from_index" | string in the body |
| 0x7000c190f0 | 0x7c | 0 | uses "league_id" | string in the body |
| 0x7000c1916c | 0x64 | 0 | uses "new_commissioner_id" | string in the body |
| 0x7000c191d0 | 0x4c | 0 | uses "league_id" | string in the body |
| 0x7000c1921c | 0x12c | 0 | uses "block_platform_acct_ids" | string in the body |
| 0x7000c19348 | 0xa0 | 0 | uses "CHECKRESTRICTID" | string in the body |
| 0x7000c193e8 | 0x274 | 0 | uses "player_platform_id" | string in the body |
| 0x7000c1965c | 0x258 | 0 | uses "mlb_team_id" | string in the body |
| 0x7000c198b4 | 0x8c | 0 | uses "LG_NEWS_CHAT_DATA" | string in the body |
| 0x7000c19940 | 0x3e0 | 0 | uses "Enter chat text" | string in the body |
| 0x7000c19d20 | 0x180 | 0 | logs 'Replaced %s with %s' while swapping a roster entry | body read (batch 098) |
| 0x7000c19ec0 | 0x50 | 0 | uses "LG_NEWS_CHAT_DATA" | string in the body |
| 0x7000c19f10 | 0x9c | 0 | uses "commissioner_id" | string in the body |
| 0x7000c19fac | 0x11c | 0 | uses "league_teams_coms" | string in the body |
| 0x7000c1a11c | 0x18 | 0 | uses "FORMING OPTIONS" | string in the body |
| 0x7000c1a134 | 0x364 | 0 | uses "CHALLENGE OPTIONS" | string in the body |
| 0x7000c1a498 | 0x104 | 0 | uses "ABANDON OPTIONS" | string in the body |
| 0x7000c1a6a0 | 0xec | 1 | uses "Error setting LeagueNewsTable1 show last row! " | string in the body |
| 0x7000c1a7a4 | 0x7c | 1 | uses "LG_NEWS_CHAT_DATA" | string in the body |
| 0x7000c1a820 | 0x340 | 1 | writes block_platform_acct_ids to a stream via f_7000c1b710 | body read (batch 098) |
| 0x7000c1ab60 | 0x338 | 1 | reads block_platform_acct_ids back from a stream | body read (batch 098) |
| 0x7000c1ae98 | 0xbc | 2 | uses "LG_NEWS_CHAT_DATA" | string in the body |
| 0x7000c1afb0 | 0xc | 0 | uses "lg_Home" | string in the body |
| 0x7000c1b710 | 0x130 | 2 | looks up an entry via f_7000c1b840 then copies its string | body read (batch 098) |
| 0x7000c1b840 | 0x410 | 1 | compares keys with memcmp while searching the tree at +0x8 | body read (batch 098) |
| 0x7000c1bc50 | 0x150 | 1 | compares two strings by strlen then copies them | body read (batch 098) |
| 0x7000c1c0b8 | 0x40 | 1 | uses "LI_DATA" | string in the body |
| 0x7000c1c0f8 | 0xa8 | 0 | uses "LI_CURRENT_DATA" | string in the body |
| 0x7000c1c1a0 | 0x240 | 0 | uses "league_ids" | string in the body |
| 0x7000c1c3e0 | 0x144 | 0 | uses "league_invites" | string in the body |
| 0x7000c1c720 | 0x230 | 0 | serialises an lg_Invites record with memmove and f_70000e3894 | body read (batch 098) |
| 0x7000c1c950 | 0xc | 1 | uses "lg_Invites" | string in the body |
| 0x7000c1cffc | 0x1fc | 0 | uses "league_player" | string in the body |
| 0x7000c1d1f8 | 0x7c | 0 | uses "CURRENT_PLAYER" | string in the body |
| 0x7000c1d274 | 0x180 | 0 | uses "lineup_position_active" | string in the body |
| 0x7000c1d3f4 | 0x1d0 | 0 | uses "name_active" | string in the body |
| 0x7000c1d5c4 | 0x3dc | 0 | uses "league_lineups" | string in the body |
| 0x7000c1d9a0 | 0x150 | 0 | uses "lineup_position_num" | string in the body |
| 0x7000c1daf0 | 0x264 | 0 | uses "lineup_position_num" | string in the body |
| 0x7000c1dd88 | 0x24 | 0 | deleting destructor: runs f_7000c1dd84 then frees the object | body read (batch 099) |
| 0x7000c1ddb0 | 0x60 | 0 | uses "LG_LINEUP_FILTER" | string in the body |
| 0x7000c1de10 | 0x2b8 | 1 | uses "lineup_position_num" | string in the body |
| 0x7000c1e0c8 | 0xc | 0 | uses "lg_Lineups" | string in the body |
| 0x7000c1e6c0 | 0x208 | 1 | uses "CURRENT_FILTER" | string in the body |
| 0x7000c1e8c8 | 0x24c | 0 | uses "mlb_team_id" | string in the body |
| 0x7000c1eb14 | 0x78 | 0 | uses "league_player_id" | string in the body |
| 0x7000c1eb8c | 0x110 | 0 | uses "CURRENT_PLAYER" | string in the body |
| 0x7000c1ec9c | 0x64 | 0 | uses "league_id" | string in the body |
| 0x7000c1ed00 | 0x190 | 0 | uses "league_player" | string in the body |
| 0x7000c1ee90 | 0xf0 | 0 | uses "league_player" | string in the body |
| 0x7000c1ef80 | 0x2d4 | 0 | uses "league_player" | string in the body |
| 0x7000c1f254 | 0xb4 | 1 | uses "CURRENT_PLAYER" | string in the body |
| 0x7000c1f324 | 0x7c | 0 | uses "CURRENT_PLAYER" | string in the body |
| 0x7000c1f3a0 | 0x184 | 0 | uses "CURRENT_ROSTER" | string in the body |
| 0x7000c1f524 | 0xd8 | 0 | name dispatch: two strcmp tests against x1+0x608 and x1+0x21d | body read (batch 099) |
| 0x7000c1f5fc | 0x13c | 0 | uses "Add to Active Roster" | string in the body |
| 0x7000c1f738 | 0x144 | 0 | uses "Releasing %s will send him to the free agent pool." | string in the body |
| 0x7000c1f99c | 0x24 | 0 | deleting destructor: runs f_7000c1f8d0 then frees the object | body read (batch 099) |
| 0x7000c1f9c0 | 0x130 | 0 | builds a string: strlen, allocates, memmove into the buffer | body read (batch 099) |
| 0x7000c1fc00 | 0x280 | 1 | uses "league_player" | string in the body |
| 0x7000c1fe80 | 0x2f0 | 2 | uses "roster_breakdown" | string in the body |
| 0x7000c201d0 | 0xc | 0 | uses "lg_ManageRoster" | string in the body |
| 0x7000c22e20 | 0x2f8 | 1 | uses "HIGHLIGHT_ORIG" | string in the body |
| 0x7000c23118 | 0x68 | 0 | uses "league_id" | string in the body |
| 0x7000c23180 | 0x2d4 | 0 | uses "league_teams" | string in the body |
| 0x7000c23454 | 0x2fc | 1 | uses "mlb_team_id" | string in the body |
| 0x7000c23750 | 0x26c | 0 | uses "league_id" | string in the body |
| 0x7000c239bc | 0x284 | 0 | uses "mlb_team_id" | string in the body |
| 0x7000c23c40 | 0x64 | 0 | uses "league_id" | string in the body |
| 0x7000c23ca4 | 0x64 | 0 | uses "league_id" | string in the body |
| 0x7000c23d08 | 0x4c | 0 | name dispatch: strcmp(x1+0x54a) then clears byte +0xb4 | body read (batch 099) |
| 0x7000c23d54 | 0x7c | 0 | uses "CUR_PLAYER" | string in the body |
| 0x7000c23dd0 | 0x234 | 0 | uses "CUR_ROSTERRIGHT" | string in the body |
| 0x7000c24004 | 0xd8 | 0 | name dispatch: strcmp against x1+0x608 and x1+0x21d | body read (batch 099) |
| 0x7000c240dc | 0x128 | 0 | uses "league_player" | string in the body |
| 0x7000c24204 | 0x12c | 0 | uses "league_player" | string in the body |
| 0x7000c24330 | 0x2b0 | 0 | uses "CUR_PLAYERLEFT" | string in the body |
| 0x7000c245e0 | 0x2b0 | 0 | uses "CUR_PLAYERRIGHT" | string in the body |
| 0x7000c24960 | 0x75c | 0 | uses "items_offered" | string in the body |
| 0x7000c250bc | 0x3d4 | 1 | uses "items_offered" | string in the body |
| 0x7000c25490 | 0x1b0 | 0 | parses a name/value string: strlen, atoi and memmove copy | body read (batch 099) |
| 0x7000c25640 | 0x140 | 0 | uses "SEL_DEST1" | string in the body |
| 0x7000c25a04 | 0x24 | 0 | deleting destructor: runs f_7000c258f0 then frees the object | body read (batch 099) |
| 0x7000c25a28 | 0x128 | 0 | serialises the object to text: strlen and memmove into a buffer | body read (batch 099) |
| 0x7000c25bf4 | 0x4cc | 0 | uses "league_player" | string in the body |
| 0x7000c260c0 | 0x280 | 1 | uses "league_player" | string in the body |
| 0x7000c26340 | 0x10c | 1 | appends an offer to the vector then calls lg_OfferTrade | body read (batch 099) |
| 0x7000c2644c | 0xc | 1 | uses "lg_OfferTrade" | string in the body |
| 0x7000c26a2c | 0x184 | 0 | uses "LG_ROTATION_DATA" | string in the body |
| 0x7000c26bb0 | 0x70 | 0 | uses "CURRENT_PLAYER" | string in the body |
| 0x7000c26c20 | 0x19c | 0 | uses "display_name" | string in the body |
| 0x7000c26dbc | 0x160 | 0 | uses "league_pitching_rotation" | string in the body |
| 0x7000c26f1c | 0x200 | 0 | uses "is_starter" | string in the body |
| 0x7000c27150 | 0x24 | 0 | deleting destructor: runs f_7000c2714c then frees the object | body read (batch 099) |
| 0x7000c2717c | 0xc | 0 | uses "lg_PitchingRotation" | string in the body |
| 0x7000c2775c | 0x210 | 0 | uses "league_settings" | string in the body |
| 0x7000c2796c | 0xa4 | 0 | uses "LG_SETTINGS_GAME_LIST" | string in the body |
| 0x7000c27a10 | 0x250 | 0 | uses "LG_SETTINGS_GAME_LIST" | string in the body |
| 0x7000c27ce4 | 0x24 | 0 | deleting destructor: runs f_7000c27ca4 then frees the object | body read (batch 099) |
| 0x7000c27d18 | 0x15c | 1 | uses "playoff_teams" | string in the body |
| 0x7000c27e74 | 0xc | 0 | uses "lg_Settings" | string in the body |
| 0x7000c28520 | 0x358 | 0 | uses "roster_player_id" | string in the body |
| 0x7000c28878 | 0x118 | 0 | uses "category_filters" | string in the body |
| 0x7000c28990 | 0xb0 | 0 | uses "ARENACARD%d" | string in the body |
| 0x7000c28a40 | 0x7e0 | 0 | uses "he organization" | string in the body |
| 0x7000c29220 | 0xf0 | 0 | uses "slot_from" | string in the body |
| 0x7000c29310 | 0x11c | 0 | uses "item_mlb_player_id" | string in the body |
| 0x7000c2942c | 0xc4 | 0 | uses "slot_from" | string in the body |
| 0x7000c29500 | 0x1e8 | 1 | uses "TOK_LEAGUE_ID" | string in the body |
| 0x7000c29880 | 0x24 | 0 | deleting destructor: runs f_7000b17014 then frees the object | body read (batch 099) |
| 0x7000c298a4 | 0xc | 0 | uses "lg_Squad" | string in the body |
| 0x7000c29ea0 | 0xac | 1 | uses "STAT_DESC" | string in the body |
| 0x7000c29f4c | 0xa4 | 0 | uses "sort_column" | string in the body |
| 0x7000c29ff0 | 0x150 | 0 | uses "leaderboard.team[%d].team_id" | string in the body |
| 0x7000c2a140 | 0x18c | 0 | uses "o players found matching %s." | string in the body |
| 0x7000c2a3a0 | 0x24 | 0 | deleting destructor: runs f_7000c2a344 then frees the object | body read (batch 099) |
| 0x7000c2a4d4 | 0xc | 0 | uses "lg_Standings" | string in the body |
| 0x7000c2aad0 | 0x160 | 1 | uses "VIS_INDEX" | string in the body |
| 0x7000c2ac30 | 0x2bc | 0 | uses "leaderboard_columns.column.vcount" | string in the body |
| 0x7000c2afb0 | 0x1ac | 0 | uses "leaderboard_columns.column[%d].name" | string in the body |
| 0x7000c2b15c | 0x80 | 0 | uses "leaderboard" | string in the body |
| 0x7000c2b1dc | 0x68 | 0 | uses "LG_STATS_DATA_CURRENT_PLAYER" | string in the body |
| 0x7000c2b244 | 0x19c | 0 | uses "leaderboard.player[%d].mlb_team_id" | string in the body |
| 0x7000c2b3e0 | 0x124 | 0 | uses "leaderboard.total_pages" | string in the body |
| 0x7000c2b504 | 0xb8 | 0 | uses "leaderboard.player.vcount" | string in the body |
| 0x7000c2b65c | 0x24 | 0 | deleting destructor: runs f_7000c2b600 then frees the object | body read (batch 099) |
| 0x7000c2b6dc | 0x8c | 0 | uses "CC_FILTER" | string in the body |
| 0x7000c2b768 | 0x214 | 0 | uses "No qualifying players" | string in the body |
| 0x7000c2b97c | 0xc | 0 | uses "lg_PlayerStatistics" | string in the body |
| 0x7000c2c074 | 0x7c | 0 | uses "JP_TEAM_DATA" | string in the body |
| 0x7000c2c0f0 | 0x64 | 0 | uses "mlb_team_id" | string in the body |
| 0x7000c2c154 | 0x250 | 0 | uses "mlb_team_id" | string in the body |
| 0x7000c2c3a4 | 0xec | 0 | uses "league_player" | string in the body |
| 0x7000c2c490 | 0x184 | 0 | uses "CUR_ROSTER" | string in the body |
| 0x7000c2c620 | 0x4e4 | 0 | uses "xbox_platform_ids" | string in the body |
| 0x7000c2cb0c | 0x164 | 0 | uses "TEAM JOIN OPTIONS" | string in the body |
| 0x7000c2cd7c | 0x24 | 0 | deleting destructor: runs f_7000c2ccb0 then frees the object | body read (batch 099) |
| 0x7000c2cda0 | 0x130 | 0 | serialises the object to text: strlen and memmove copy | body read (batch 099) |
| 0x7000c2cf70 | 0x1e0 | 1 | uses "han9FeedbackInvertPhase" | string in the body |
| 0x7000c2d198 | 0xc | 0 | uses "lg_TeamSelect" | string in the body |
| 0x7000c2d970 | 0xac | 1 | uses "STAT_DESC" | string in the body |
| 0x7000c2da1c | 0xa4 | 0 | uses "sort_column" | string in the body |
| 0x7000c2dac0 | 0x150 | 0 | uses "leaderboard.team[%d].team_id" | string in the body |
| 0x7000c2dc10 | 0x18c | 0 | uses "leaderboard_columns.column[%d].name" | string in the body |
| 0x7000c2de70 | 0x24 | 0 | deleting destructor: runs f_7000c2de14 then frees the object | body read (batch 099) |
| 0x7000c2dfa4 | 0xc | 0 | uses "lg_TeamStats" | string in the body |
| 0x7000c2e5a0 | 0x1b0 | 1 | uses "CARD_SELECTED_UNTOUCHABLE" | string in the body |
| 0x7000c2e750 | 0x440 | 0 | uses "trade_block" | string in the body |
| 0x7000c2eb90 | 0x268 | 0 | uses "mlb_team_id" | string in the body |
| 0x7000c2ef60 | 0x5c | 0 | parses an integer position with atoi then calls f_7000c2fba0 | body read (batch 099) |
| 0x7000c2efbc | 0x104 | 0 | uses "tbFlags" | string in the body |
| 0x7000c2f0c0 | 0x104 | 0 | uses "tbFlags" | string in the body |
| 0x7000c2f1c4 | 0xec | 0 | uses "tbFlags" | string in the body |
| 0x7000c2f2b0 | 0xd4 | 0 | uses "tbFlags" | string in the body |
| 0x7000c2f87c | 0x24 | 0 | deleting destructor: runs f_7000c2f61c then frees the object | body read (batch 099) |
| 0x7000c2f8b0 | 0xa0 | 0 | uses "POSITIONS" | string in the body |
| 0x7000c2f950 | 0x250 | 0 | uses "tbFlags" | string in the body |
| 0x7000c2fba0 | 0x14c | 2 | uses "POSITIONS" | string in the body |
| 0x7000c2fcec | 0xc | 0 | uses "lg_TradeBlockUpdate" | string in the body |
| 0x7000c302e0 | 0x1a4 | 1 | uses "SELECTED_TEAM_UNTOUCHABLES_CARD_COUNT" | string in the body |
| 0x7000c30484 | 0xe4 | 0 | uses "league_id" | string in the body |
| 0x7000c30730 | 0x24 | 0 | deleting destructor: runs f_7000c306b4 then frees the object | body read (batch 099) |
| 0x7000c30758 | 0x3c | 0 | uses "TEAMS" | string in the body |
| 0x7000c30794 | 0x12c | 3 | uses "CARD%d" | string in the body |
| 0x7000c308c0 | 0x3d0 | 0 | uses "mlb_team_id" | string in the body |
| 0x7000c30c90 | 0x538 | 2 | uses "sManPlayAudioState" | string in the body |
| 0x7000c311c8 | 0xc | 1 | uses "lg_TradeBlockView" | string in the body |
| 0x7000c317a8 | 0x18 | 1 | uses "vector" | string in the body |
| 0x7000c317d0 | 0x118 | 1 | uses "BUDDY_LIST_TOTAL_USERS" | string in the body |
| 0x7000c318e8 | 0x7c | 0 | uses "league_id" | string in the body |
| 0x7000c31964 | 0x8c | 0 | uses "league_permission_is_active" | string in the body |
| 0x7000c319f0 | 0x70 | 0 | uses "league_id" | string in the body |
| 0x7000c31a60 | 0x254 | 0 | uses "invite_account_ids" | string in the body |
| 0x7000c31cb4 | 0x80 | 0 | uses "report_option_list" | string in the body |
| 0x7000c31d34 | 0x24c | 0 | uses "complaint_type" | string in the body |
| 0x7000c31f80 | 0x5b4 | 0 | uses "PlatformUsername" | string in the body |
| 0x7000c32568 | 0x1c4 | 0 | uses "childName" | string in the body |
| 0x7000c3272c | 0xfc | 0 | allocates a type-0x26 container and copies a string into it | body read (batch 099) |
| 0x7000c32828 | 0xbc | 1 | uses "platform_id" | string in the body |
| 0x7000c32934 | 0x11c | 0 | uses "Enter Username" | string in the body |
| 0x7000c32a50 | 0x200 | 0 | uses "BuddyList" | string in the body |
| 0x7000c32cd0 | 0x118 | 0 | parses a number with strtoul then toggles a permission | body read (batch 099) |
| 0x7000c32de8 | 0x448 | 1 | uses "Toggle Permission" | string in the body |
| 0x7000c33230 | 0x3a8 | 0 | uses "description" | string in the body |
| 0x7000c335d8 | 0x68 | 1 | uses "Invite By Name" | string in the body |
| 0x7000c33640 | 0x144 | 0 | uses "No players found matching %s." | string in the body |
| 0x7000c33a7c | 0x24 | 0 | deleting destructor: runs f_7000c33800 then frees the object | body read (batch 099) |
| 0x7000c34040 | 0xc | 1 | uses "lg_UserManagement" | string in the body |
| 0x7000c349e4 | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000c349f8 | 0x18 | 3 | uses "vector" | string in the body |
| 0x7000c34c20 | 0x214 | 0 | uses "program_group_id" | string in the body |
| 0x7000c34e34 | 0x150 | 0 | uses "active_program" | string in the body |
| 0x7000c34f84 | 0xd8 | 0 | uses "DATA_PG_CURRENT" | string in the body |
| 0x7000c3505c | 0x78 | 0 | uses "DATA_PG_CURRENT" | string in the body |
| 0x7000c35208 | 0x24 | 0 | deleting destructor: runs f_7000c35204 then frees the object | body read (batch 099) |
| 0x7000c3526c | 0xc | 0 | uses "ol_ProgramGroups" | string in the body |
| 0x7000c35860 | 0x2e0 | 1 | uses "PROGRAM_LIST_INDEX" | string in the body |
| 0x7000c35b40 | 0xa04 | 0 | uses "unlimited_tickets_earned" | string in the body |
| 0x7000c3654c | 0x100 | 0 | uses "refresh_time" | string in the body |
| 0x7000c3664c | 0x84 | 0 | uses "mission_id" | string in the body |
| 0x7000c366d0 | 0x8e0 | 0 | uses "UnlockCriteriaInitialState" | string in the body |
| 0x7000c36fb0 | 0x194 | 0 | uses "mission_id" | string in the body |
| 0x7000c37144 | 0xf4 | 0 | uses "DATA_P_CURRENT_REWARD" | string in the body |
| 0x7000c37238 | 0x1c4 | 0 | uses "DATA_PCURRENT_GOALS" | string in the body |
| 0x7000c373fc | 0x124 | 0 | uses "DATA_M_CURRENT_REWARD" | string in the body |
| 0x7000c37520 | 0x154 | 0 | uses "MOMENT_DATA" | string in the body |
| 0x7000c37738 | 0x140 | 0 | uses "DATA_PCURRENT_STAGE" | string in the body |
| 0x7000c378d0 | 0x194 | 0 | uses "DATA_PCURRENT_STAGE" | string in the body |
| 0x7000c37a64 | 0x78 | 0 | uses "max_program_tickets" | string in the body |
| 0x7000c37adc | 0x108 | 0 | uses "just_completed_program" | string in the body |
| 0x7000c37be4 | 0x128 | 0 | uses "unlimited_tickets_earned" | string in the body |
| 0x7000c37d0c | 0xe8 | 0 | uses "has_unlimited_reward" | string in the body |
| 0x7000c37df4 | 0xf4 | 0 | uses "ui_type" | string in the body |
| 0x7000c37f10 | 0x94 | 0 | uses "unlimited_tickets_earned" | string in the body |
| 0x7000c37fa4 | 0xe8 | 0 | uses "has_unlimited_reward" | string in the body |
| 0x7000c380a8 | 0x78 | 0 | uses "num_rewards_redeemed" | string in the body |
| 0x7000c38120 | 0xb4 | 0 | uses "rewards" | string in the body |
| 0x7000c381ec | 0x12c | 0 | uses "rewards" | string in the body |
| 0x7000c38318 | 0x78 | 0 | uses "unlimited_rewards" | string in the body |
| 0x7000c38390 | 0x11c | 0 | uses "Collect Mission" | string in the body |
| 0x7000c384ac | 0x104 | 0 | uses "Discard mission for a new one?" | string in the body |
| 0x7000c38604 | 0xa4 | 0 | uses "DATA_P" | string in the body |
| 0x7000c38820 | 0x24 | 0 | deleting destructor: runs f_7000c38720 then frees the object | body read (batch 099) |
| 0x7000c38960 | 0x3b0 | 0 | uses "^b76^ Earned" | string in the body |
| 0x7000c38e00 | 0x804 | 3 | uses "SINGLES_MOMENT_CRITERIA" | string in the body |
| 0x7000c39604 | 0xc | 0 | uses "ol_Program" | string in the body |
| 0x7000c39e40 | 0x2a4 | 1 | uses "TAB_ACTIVE_COLOR" | string in the body |
| 0x7000c3a0e4 | 0x218 | 0 | uses "roster_player_id" | string in the body |
| 0x7000c3a2fc | 0x7c | 0 | uses "SELL_CARD" | string in the body |
| 0x7000c3a378 | 0x168 | 0 | uses "arena_cards" | string in the body |
| 0x7000c3a4e0 | 0xb0 | 0 | parses a lineup index with atoi then loads DD_LINEUP_DATA | body read (batch 099) |
| 0x7000c3a5a0 | 0x124 | 0 | uses "DD_LINEUP_DATA" | string in the body |
| 0x7000c3a72c | 0x54 | 0 | builds three big-endian shorts with htons then calls f_7000a49db0 | body read (batch 099) |
| 0x7000c3a780 | 0x34 | 0 | parses an int with atoi and stores it as byte +0xb8 | body read (batch 099) |
| 0x7000c3a898 | 0xf8 | 0 | uses "BR_LINEUP" | string in the body |
| 0x7000c3a990 | 0x160 | 0 | uses "raid_team_id" | string in the body |
| 0x7000c3aaf0 | 0x78 | 0 | uses "item_mlb_player_id" | string in the body |
| 0x7000c3ab68 | 0x16c | 0 | uses "he organization" | string in the body |
| 0x7000c3ad3c | 0x24 | 0 | deleting destructor: runs f_7000c3ad38 then frees the object | body read (batch 099) |
| 0x7000c3aecc | 0x1dc | 0 | uses "ARENACARD%d" | string in the body |
| 0x7000c3b0a8 | 0x3c | 0 | uses "RefreshFromMessage" | string in the body |
| 0x7000c3b0e4 | 0x154 | 1 | uses "DD_LINEUP_DATA" | string in the body |
| 0x7000c3b238 | 0x108 | 1 | uses "filter_pos_name" | string in the body |
| 0x7000c3b340 | 0xc | 0 | uses "r_Draft" | string in the body |
| 0x7000c3ba20 | 0x1f0 | 1 | uses "SELECTED_AVAILABLE_RAID" | string in the body |
| 0x7000c3bc10 | 0x588 | 0 | uses "description" | string in the body |
| 0x7000c3c1e8 | 0xb4 | 0 | uses "AVAILABLE_RAIDS" | string in the body |
| 0x7000c3c29c | 0xb4 | 0 | uses "INPROGRESS_RAIDS" | string in the body |
| 0x7000c3c350 | 0x158 | 0 | uses "^^^^^ CRaidHomeMainView::JoinSession : coop mode: %s " | string in the body |
| 0x7000c3c4a8 | 0x1b4 | 1 | uses "throw_hand" | string in the body |
| 0x7000c3c65c | 0xb4 | 0 | uses "inprog" | string in the body |
| 0x7000c3c710 | 0xd4 | 0 | uses "AVAILABLE_RAIDS" | string in the body |
| 0x7000c3c828 | 0x2c | 0 | loads RAID_PLAYERS from the global at +0xf08 | body read (batch 099) |
| 0x7000c3c854 | 0x4c | 0 | uses "team_id" | string in the body |
| 0x7000c3c8dc | 0x24 | 0 | deleting destructor: runs f_7000c3c8d8 then frees the object | body read (batch 099) |
| 0x7000c3c9fc | 0xc | 0 | uses "r_HomeMain" | string in the body |
| 0x7000c3cff0 | 0xe0 | 1 | uses "EQUIPPED_INDEX" | string in the body |
| 0x7000c3d0d0 | 0x3c0 | 0 | uses "arena_cards" | string in the body |
| 0x7000c3d490 | 0x134 | 0 | uses "arena_cards" | string in the body |
| 0x7000c3d5c4 | 0xcc | 0 | uses "right" | string in the body |
| 0x7000c3d698 | 0x110 | 0 | uses "arena_cards" | string in the body |
| 0x7000c3d7a8 | 0x1d4 | 0 | uses "arena_cards" | string in the body |
| 0x7000c3d97c | 0x64 | 0 | parses an index with atoi, checks 0..2, indexes x19 | body read (batch 099) |
| 0x7000c3d9e0 | 0x17c | 0 | uses "remove_item_id" | string in the body |
| 0x7000c3dba8 | 0x24 | 0 | deleting destructor: runs f_7000c3dba4 then frees the object | body read (batch 099) |
| 0x7000c3dc14 | 0x1a4 | 0 | uses "ARENACARD%d" | string in the body |
| 0x7000c3ddb8 | 0xc | 0 | uses "r_Perks" | string in the body |
| 0x7000c3e3b0 | 0x140 | 1 | uses "PLAYER_REWARDHASH" | string in the body |
| 0x7000c3e4f0 | 0x270 | 0 | builds StartingSituationData for the current raid | body read (batch 099) |
| 0x7000c3e760 | 0x3a4 | 0 | builds the trade-proposal text and refreshes the raid entry | body read (batch 099) |
| 0x7000c3eb04 | 0x5c | 0 | sets the hidden-until-moment flag from a string argument | body read (batch 099) |
| 0x7000c3eb60 | 0x370 | 1 | uses "Hidden until you reach this Moment" | string in the body |
| 0x7000c3eed0 | 0x28 | 0 | exits the current raid through f_70009f9f8c | body read (batch 099) |
| 0x7000c3f1b8 | 0x7c | 0 | uses "NodeList" | string in the body |
| 0x7000c3f320 | 0xad4 | 0 | uses "UnlockCriteriaInitialState" | string in the body |
| 0x7000c3fdf4 | 0x78 | 0 | uses "team_id" | string in the body |
| 0x7000c3fe6c | 0xa4 | 0 | uses "team_id" | string in the body |
| 0x7000c3ff10 | 0xec | 0 | uses "raid_team_id" | string in the body |
| 0x7000c3fffc | 0xc8 | 0 | uses "raid_success" | string in the body |

</details>
<details>
<summary>0x7000c40000 – 0x7000c7ffff · 297 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000c4014c | 0x24 | 0 | deleting destructor: runs f_7000c40114 then frees the object | body read (batch 099) |
| 0x7000c401cc | 0x318 | 0 | uses "Resume Draft" | string in the body |
| 0x7000c404e4 | 0xc | 0 | uses "r_Progress" | string in the body |
| 0x7000c40ae0 | 0xf0 | 1 | uses "PLAYER_REWARDHASH" | string in the body |
| 0x7000c40bd0 | 0x38 | 0 | calls the boss-score hook f_70009fac10 with null arguments | body read (batch 099) |
| 0x7000c40c08 | 0x104 | 1 | uses "REWARD_DATA" | string in the body |
| 0x7000c40d44 | 0x28 | 0 | exits the current raid through f_70009f9f8c | body read (batch 099) |
| 0x7000c40d6c | 0x2c | 0 | loads RAID_PLAYERS through f_70009fb1e8 | body read (batch 099) |
| 0x7000c40e00 | 0x68 | 0 | parses a reward id with atoi and loads REWARD_DATA | body read (batch 099) |
| 0x7000c40ed0 | 0xec | 0 | uses "raid_id" | string in the body |
| 0x7000c40fbc | 0x120 | 0 | uses "player_ids" | string in the body |
| 0x7000c4111c | 0x24 | 0 | deleting destructor: runs f_7000c41118 then frees the object | body read (batch 099) |
| 0x7000c411bc | 0x140 | 0 | uses "PLAYER_REWARD%d" | string in the body |
| 0x7000c412fc | 0xc | 0 | uses "r_StartNew" | string in the body |
| 0x7000c418f0 | 0x9fc | 1 | uses "EXCLUSIVE_PLR_INX" | string in the body |
| 0x7000c422ec | 0xb74 | 1 | uses " last interleave group. Try changing -il option. %s " | string in the body |
| 0x7000c42f2c | 0x4c | 0 | parses an int with atoi and stores byte +0x13c | body read (batch 099) |
| 0x7000c430e0 | 0x58 | 0 | uses "PlayerCardPrevPlayer" | string in the body |
| 0x7000c43158 | 0x68 | 0 | name dispatch via strcmp(x1+0x54a) then stores two strings | body read (batch 099) |
| 0x7000c431d0 | 0x100 | 1 | uses "POS_IN_ORDER" | string in the body |
| 0x7000c43340 | 0x24 | 0 | deleting destructor: runs f_7000c4333c then frees the object | body read (batch 099) |
| 0x7000c43ae4 | 0xc | 0 | uses "PlayerLock" | string in the body |
| 0x7000c43c60 | 0x130 | 1 | uses "HAS_MLB_AFFILIATE" | string in the body |
| 0x7000c43d90 | 0x1074 | 0 | uses "contract_remaining_min" | string in the body |
| 0x7000c44f6c | 0x70 | 0 | uses "PlayerCardPrevPlayer" | string in the body |
| 0x7000c44fec | 0x250 | 0 | formats a string with strcpy and refreshes the +0xb0 entry | body read (batch 099) |
| 0x7000c45480 | 0x3784 | 1 | uses "contract_length_min" | string in the body |
| 0x7000c48cb0 | 0x24 | 0 | deleting destructor: runs f_7000c48c58 then frees the object | body read (batch 099) |
| 0x7000c48cd4 | 0x4a4 | 0 | parses the min_ and _max contract keys then copies strings | body read (batch 099) |
| 0x7000c49178 | 0x478 | 1 | uses "_max" | string in the body |
| 0x7000c495f0 | 0x6bc | 2 | uses "min_" | string in the body |
| 0x7000c49cac | 0x124 | 2 | compares option names with memcmp and reports unknown options | body read (batch 099) |
| 0x7000c49dd0 | 0x338 | 1 | uses "howingAccountFoundDlg" | string in the body |
| 0x7000c4a2d0 | 0x170 | 2 | uses "contract_remaining_min" | string in the body |
| 0x7000c4a440 | 0xeac | 1 | uses "league" | string in the body |
| 0x7000c4b2ec | 0xb60 | 2 | uses "STA,CLT,H_PER_BF_L,H_PER_BF_R,HR_PER_BF,K_PER_BF_L,K_PER_BF_R,CONTROL," | string in the body |
| 0x7000c4bee8 | 0x138 | 1 | uses "POSITION" | string in the body |
| 0x7000c4c020 | 0x3c0 | 1 | uses "spos" | string in the body |
| 0x7000c4c3e0 | 0x150 | 1 | formats a key with snprintf then searches it with strstr | body read (batch 099) |
| 0x7000c4c530 | 0xb4 | 1 | parses an option with atoi and checks its upper bound | body read (batch 099) |
| 0x7000c4c5e4 | 0xb4 | 1 | parses an option with atoi and checks its lower bound | body read (batch 099) |
| 0x7000c4c698 | 0x78 | 1 | resolves a named option to an integer value | body read (batch 099) |
| 0x7000c4c710 | 0xf0 | 1 | uses "level" | string in the body |
| 0x7000c4c800 | 0xb0 | 1 | uses "free_agent" | string in the body |
| 0x7000c4c8b0 | 0x5a0 | 1 | uses "ind_at1" | string in the body |
| 0x7000c4ce50 | 0xc4c | 1 | uses "pitch_movement_min" | string in the body |
| 0x7000c4da9c | 0xc | 1 | uses "PlayerSearch" | string in the body |
| 0x7000c4f0a4 | 0x6c | 0 | sets byte +0x9c when the name matches case-insensitively | body read (batch 099) |
| 0x7000c4f110 | 0x78 | 0 | sets the 16-bit field +0x98 on a case-insensitive name match | body read (batch 099) |
| 0x7000c4f188 | 0x8c | 0 | sets byte +0x9b on a case-insensitive name match | body read (batch 099) |
| 0x7000c4f214 | 0xa4 | 0 | sets byte +0x9b on a second case-insensitive name match | body read (batch 099) |
| 0x7000c4f2b8 | 0x238 | 0 | matches a name case-insensitively then loads its resource | body read (batch 099) |
| 0x7000c4f500 | 0x100 | 1 | uses "DATABASE_INDEX" | string in the body |
| 0x7000c4f75c | 0x1b4 | 1 | uses "EMPTY" | string in the body |
| 0x7000c4fb94 | 0x24 | 0 | destructor: calls f_70007e10f0 then frees the object | body read (batch 099) |
| 0x7000c4fbb8 | 0xc | 0 | uses "PlayerStatsEditor" | string in the body |
| 0x7000c4ff60 | 0xe8 | 1 | uses "CONFIRM_BAR_CURRENT" | string in the body |
| 0x7000c504a8 | 0x24 | 0 | destructor: calls f_70007e10f0 then frees the object | body read (batch 099) |
| 0x7000c504cc | 0xc | 0 | uses "Presentation" | string in the body |
| 0x7000c5062c | 0x64 | 0 | adds a parsed int to the 16-bit counter at +0x98 | body read (batch 099) |
| 0x7000c506a0 | 0x84 | 1 | uses "PLAYER" | string in the body |
| 0x7000c50858 | 0x24 | 0 | destructor: calls f_70007e10f0 then frees the object | body read (batch 099) |
| 0x7000c5087c | 0xc | 0 | uses "RecentGames" | string in the body |
| 0x7000c509f0 | 0xfc | 1 | uses "SCOUT_POS_STR" | string in the body |
| 0x7000c50e6c | 0xb8 | 0 | loads PlayerCard data for the selected card at +0x448 | body read (batch 099) |
| 0x7000c50f88 | 0xc8 | 0 | uses "ScheduleGoToTradeHub" | string in the body |
| 0x7000c51098 | 0xa8 | 0 | uses "ScheduleGoToCounterTrade" | string in the body |
| 0x7000c51140 | 0x13c | 0 | copies a name with strcpy into the slot at +0x1279 | body read (batch 099) |
| 0x7000c5127c | 0xd0 | 0 | parses an index with atoi and selects a card | body read (batch 099) |
| 0x7000c5134c | 0x84 | 0 | parses an int with atoi and rewrites the slot at +0x1279 | body read (batch 099) |
| 0x7000c513e0 | 0x3f4 | 1 | uses "IS_PAST_TRADE_DEADLINE" | string in the body |
| 0x7000c520f0 | 0x214 | 1 | formats a label with snprintf from the card fields | body read (batch 099) |
| 0x7000c53018 | 0x24 | 0 | deleting destructor: runs f_7000c53014 then frees the object | body read (batch 099) |
| 0x7000c530a0 | 0x8f4 | 0 | uses "Miscellaneous\BlockbusterTrade" | string in the body |
| 0x7000c539ec | 0x18c | 0 | uses "Miscellaneous\BlockbusterTrade" | string in the body |
| 0x7000c54cb8 | 0xc | 0 | uses "BlockbusterTrade" | string in the body |
| 0x7000c54e18 | 0x314 | 4 | uses "%d/%d" | string in the body |
| 0x7000c5512c | 0x34 | 0 | toggles counter +0x28c and refreshes the %d/%d label | body read (batch 100) |
| 0x7000c55160 | 0xc8 | 0 | checks the f_7001812610 result, updates the %d/%d counter | body read (batch 100) |
| 0x7000c55228 | 0xbc | 0 | compares the query result with 3, relabels the counter | body read (batch 100) |
| 0x7000c552e4 | 0x64 | 0 | builds the PlayerCard call from +0x288/+0x28c, sets +0x290 | body read (batch 100) |
| 0x7000c55490 | 0x394 | 1 | uses "CURR_LEAGUE_STR" | string in the body |
| 0x7000c5616c | 0xc | 0 | uses "PlayerOfTheMonth" | string in the body |
| 0x7000c562e0 | 0xc8 | 1 | uses "MILB_ROUND1" | string in the body |
| 0x7000c56d24 | 0x178 | 0 | uses "Schedule" | string in the body |
| 0x7000c57494 | 0x3a8 | 0 | uses "ol_MarketplaceBrowse" | string in the body |
| 0x7000c5783c | 0x60 | 0 | uses "Inbox" | string in the body |
| 0x7000c57bd0 | 0x168 | 0 | uses "Are you sure you want to delete this message?" | string in the body |
| 0x7000c57d38 | 0x128 | 0 | uses "Are you sure you want to delete all messages?" | string in the body |
| 0x7000c58020 | 0x110 | 1 | uses "MISSION_REFRESH_TIMER" | string in the body |
| 0x7000c58130 | 0x32c | 0 | uses "timed_remaining" | string in the body |
| 0x7000c5845c | 0x78 | 0 | uses "mission_id" | string in the body |
| 0x7000c584d4 | 0x120 | 0 | uses "DATA_M_CURRENT_REWARD" | string in the body |
| 0x7000c585f4 | 0x11c | 0 | uses "Collect Mission" | string in the body |
| 0x7000c58710 | 0x110 | 0 | uses "Discard mission for a new one?" | string in the body |
| 0x7000c58b70 | 0x134 | 0 | uses "^c2^NEXT DAILY READY!" | string in the body |
| 0x7000c58ca4 | 0xc | 0 | uses "ol_Missions" | string in the body |
| 0x7000c594e0 | 0xf8 | 1 | uses "MISSION_TIMERS" | string in the body |
| 0x7000c595d8 | 0x98 | 0 | uses "mission_group_category" | string in the body |
| 0x7000c59670 | 0x3f0 | 0 | uses "mission_group_id" | string in the body |
| 0x7000c59abc | 0xc8 | 0 | uses "mission_group" | string in the body |
| 0x7000c59b84 | 0x120 | 0 | uses "DATA_MS_CURRENT_REWARD" | string in the body |
| 0x7000c59ca4 | 0x12c | 0 | uses "Exchange Items" | string in the body |
| 0x7000c5a280 | 0xfc | 0 | uses "^c2^EXPIRED" | string in the body |
| 0x7000c5a37c | 0xc | 0 | uses "ol_MissionGroup" | string in the body |
| 0x7000c5abb0 | 0x190 | 1 | uses "FEED_TOTAL_ITEMS" | string in the body |
| 0x7000c5ad40 | 0x400 | 0 | uses "mission_id" | string in the body |
| 0x7000c5b140 | 0x408 | 0 | uses "advancement_results" | string in the body |
| 0x7000c5b630 | 0x2b8 | 0 | uses "quantity" | string in the body |
| 0x7000c5b8e8 | 0x428 | 0 | uses "feed_value" | string in the body |
| 0x7000c5bd10 | 0x37c | 0 | uses "feed_value" | string in the body |
| 0x7000c5c09c | 0x70 | 0 | uses "DATA_ME_ADV" | string in the body |
| 0x7000c5c10c | 0xc8 | 0 | uses "total_pages" | string in the body |
| 0x7000c5c1d4 | 0x108 | 0 | uses "type_id" | string in the body |
| 0x7000c5c5b0 | 0x330 | 0 | uses "%d/%d" | string in the body |
| 0x7000c5c9e0 | 0x17c | 4 | uses "current_progress" | string in the body |
| 0x7000c5cd44 | 0xc | 0 | uses "ol_MissionExchange" | string in the body |
| 0x7000c5d70c | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000c5d730 | 0x188 | 1 | uses "HEADER_TOTAL_USERS" | string in the body |
| 0x7000c5dfec | 0x27c | 0 | uses "player[%d].platform_acct_id" | string in the body |
| 0x7000c5e288 | 0xe4 | 0 | uses "ARENA_EVENT" | string in the body |
| 0x7000c5e36c | 0x24 | 0 | logs the online-mode switch when flag +0xfc is set | body read (batch 100) |
| 0x7000c5e398 | 0x34c | 0 | uses "friends_leaderboard" | string in the body |
| 0x7000c5e6e4 | 0x2e4 | 0 | uses "leaderboard_columns" | string in the body |
| 0x7000c5e9c8 | 0x250 | 0 | uses "leaderboard_columns" | string in the body |
| 0x7000c5ec18 | 0x250 | 0 | uses "leaderboard_columns" | string in the body |
| 0x7000c5ee68 | 0x2e4 | 0 | uses "leaderboard_columns" | string in the body |
| 0x7000c5f14c | 0xe0 | 0 | uses "Leaderboard_FetchArenaEvent" | string in the body |
| 0x7000c5f22c | 0x1c4 | 0 | uses "CURRENT_PLAYER" | string in the body |
| 0x7000c5f3f0 | 0x340 | 1 | initialises the marketplace browse screen, clears +0xa0, looks up EMPTY | body read (batch 100) |
| 0x7000c5f8c0 | 0x4e4 | 2 | uses "LIFETIME, WEEKLY, MONTHLY" | string in the body |
| 0x7000c5fdb4 | 0x1d0 | 0 | uses "CURRENT_ROW" | string in the body |
| 0x7000c5ff84 | 0x168 | 1 | uses "LB_VIEW_MYSTATS" | string in the body |
| 0x7000c600ec | 0x10c | 5 | uses "sort_column" | string in the body |
| 0x7000c601f8 | 0xc | 0 | uses "ol_Leaderboard" | string in the body |
| 0x7000c60af0 | 0xec | 1 | uses "LINKED_ACCOUNT" | string in the body |
| 0x7000c60bdc | 0x87c | 0 | uses "File Download Completed! File size[%u] " | string in the body |
| 0x7000c61458 | 0x7c | 0 | uses "cloud_saves.total" | string in the body |
| 0x7000c6158c | 0x128 | 0 | uses "response" | string in the body |
| 0x7000c616b4 | 0x6dc | 0 | uses "CloudActivity" | string in the body |
| 0x7000c61d90 | 0x78 | 0 | uses "cloud_saves.cloud_save[0].id" | string in the body |
| 0x7000c61ef4 | 0x2e0 | 0 | uses "%s %d:%s%s" | string in the body |
| 0x7000c622ec | 0x290 | 0 | uses "cloud_saves.cloud_save[0].description" | string in the body |
| 0x7000c6257c | 0x2b4 | 1 | uses "Failed to get player creation base URL " | string in the body |
| 0x7000c62840 | 0xc | 0 | uses "ol_CloudStorage" | string in the body |
| 0x7000c62e50 | 0x23c | 1 | uses "PICKS_REMAINING" | string in the body |
| 0x7000c6308c | 0x54 | 0 | uses "item_id" | string in the body |
| 0x7000c630e0 | 0x2b4 | 0 | uses "item_draft_pack_id" | string in the body |
| 0x7000c63394 | 0x6c | 0 | uses "item_draft_pack_id" | string in the body |
| 0x7000c63400 | 0x144 | 0 | uses "picks_current" | string in the body |
| 0x7000c63544 | 0x10c | 0 | uses "picks_current" | string in the body |
| 0x7000c63650 | 0x12c | 0 | uses "type_id" | string in the body |
| 0x7000c6377c | 0x1c | 0 | returns whether picks_current (f_7000c63c40) is non-zero | body read (batch 100) |
| 0x7000c637a8 | 0x110 | 0 | uses "picks_current" | string in the body |
| 0x7000c63a4c | 0x1f4 | 0 | uses "picks_current" | string in the body |
| 0x7000c63c40 | 0xf0 | 3 | uses "picks_current" | string in the body |
| 0x7000c63d30 | 0x230 | 3 | uses "picks_previous" | string in the body |
| 0x7000c63f60 | 0xc | 0 | uses "ol_DraftPacks" | string in the body |
| 0x7000c6468c | 0xe4 | 0 | uses "leaderboard" | string in the body |
| 0x7000c64770 | 0x848 | 0 | uses "league_settings" | string in the body |
| 0x7000c65034 | 0xd4 | 1 | uses "CHALLENGE_TYPE" | string in the body |
| 0x7000c6510c | 0xc | 0 | uses "ol_ChallengeLeagueReview" | string in the body |
| 0x7000c656ec | 0x134 | 0 | uses "ChallengeOptions" | string in the body |
| 0x7000c6584c | 0x84 | 0 | uses "ChallengeOptions" | string in the body |
| 0x7000c658e0 | 0x1a8 | 1 | uses "CHALLENGE_OPTION" | string in the body |
| 0x7000c65ae8 | 0x218 | 0 | uses "ChallengeOptions" | string in the body |
| 0x7000c65d00 | 0xc | 1 | uses "ol_ChallengeInviteRequest" | string in the body |
| 0x7000c65e70 | 0x280 | 1 | uses "IS_RETRIEVING_DATA" | string in the body |
| 0x7000c660f0 | 0x450 | 0 | uses "home_player_id" | string in the body |
| 0x7000c66540 | 0x480 | 0 | uses "GameLogTextBox" | string in the body |
| 0x7000c669c0 | 0x94 | 1 | uses "report_option_list" | string in the body |
| 0x7000c66a54 | 0x2fc | 0 | uses "home_player_id" | string in the body |
| 0x7000c66ddc | 0xfc | 0 | uses "total_pages" | string in the body |
| 0x7000c66ee8 | 0x3bc | 0 | uses "home_mlb_team_id" | string in the body |
| 0x7000c672a4 | 0xe0 | 0 | uses "CURRENT_GAME_DATA" | string in the body |
| 0x7000c67384 | 0x1c4 | 0 | uses "childName" | string in the body |
| 0x7000c67694 | 0x148 | 0 | uses "opponent_platform_id" | string in the body |
| 0x7000c677dc | 0x294 | 1 | uses "home_player_id" | string in the body |
| 0x7000c67a70 | 0x3ac | 0 | uses "description" | string in the body |
| 0x7000c67e1c | 0x298 | 1 | uses "^c%d^" | string in the body |
| 0x7000c688f0 | 0x820 | 1 | uses "^c%d^%s" | string in the body |
| 0x7000c69110 | 0x5e0 | 1 | uses "^c%d^%.1f" | string in the body |
| 0x7000c696f0 | 0x200 | 2 | uses "^c%d^%.*s" | string in the body |
| 0x7000c698f0 | 0x140 | 1 | uses "player_name" | string in the body |
| 0x7000c69a30 | 0x134 | 1 | uses "batting_totals" | string in the body |
| 0x7000c69b64 | 0x140 | 1 | uses "player_name" | string in the body |
| 0x7000c69ca4 | 0x124 | 1 | uses "pitching_totals" | string in the body |
| 0x7000c69dc8 | 0x58 | 1 | uses "highlight" | string in the body |
| 0x7000c69e20 | 0x8bc | 1 | uses "aft.check_status" | string in the body |
| 0x7000c6a6dc | 0xc | 1 | uses "ol_GameHistory" | string in the body |
| 0x7000c6b598 | 0x18 | 2 | uses "vector" | string in the body |
| 0x7000c6b718 | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000c6b72c | 0x14 | 3 | uses "vector" | string in the body |
| 0x7000c6b878 | 0x18 | 2 | uses "vector" | string in the body |
| 0x7000c6bdd0 | 0x17c | 1 | copies ChallengeOptions rows into the list | body read (batch 100) |
| 0x7000c6bf4c | 0x178 | 1 | uses "ChallengeOptions" | string in the body |
| 0x7000c6c168 | 0xf4 | 0 | uses "Challenge_Failed" | string in the body |
| 0x7000c6c25c | 0xa8 | 0 | uses "Challenge_Failed" | string in the body |
| 0x7000c6c328 | 0x19c | 0 | uses "Challenge_Failed" | string in the body |
| 0x7000c6c4c4 | 0x84 | 0 | uses "Challenge_Failed" | string in the body |
| 0x7000c6c548 | 0xac | 0 | uses "Challenge_Failed" | string in the body |
| 0x7000c6c9a8 | 0x68 | 0 | uses "Challenge_Failed" | string in the body |
| 0x7000c6ca10 | 0x558 | 0 | uses "Challenge_Failed" | string in the body |
| 0x7000c6cf80 | 0x8c | 0 | uses "StadiumSelect" | string in the body |
| 0x7000c6d00c | 0x1a4 | 0 | uses "TABLE::VoiceChat" | string in the body |
| 0x7000c6d1c0 | 0x47c | 1 | uses "CHALLENGE_OPTION_COUNT" | string in the body |
| 0x7000c6d63c | 0x1d8 | 0 | uses "leaderboard_columns" | string in the body |
| 0x7000c6d814 | 0x11c | 0 | uses "leaderboard" | string in the body |
| 0x7000c6d930 | 0x848 | 0 | uses "league_settings" | string in the body |
| 0x7000c6e178 | 0xa4 | 0 | uses "platform_username" | string in the body |
| 0x7000c6e21c | 0xcc | 0 | uses "Challenge_Failed" | string in the body |
| 0x7000c6e680 | 0x220 | 0 | uses "OPP_CH_STAT_COLS" | string in the body |
| 0x7000c6eb48 | 0x1b4 | 0 | uses "OPP_CH_STAT_COLS" | string in the body |
| 0x7000c6ecfc | 0x774 | 0 | uses "icon_theshow_logo" | string in the body |
| 0x7000c6f470 | 0xc0 | 1 | uses "ChallengeOptions" | string in the body |
| 0x7000c6f530 | 0x114 | 1 | uses "ChallengeOptions" | string in the body |
| 0x7000c6f644 | 0x18c | 1 | uses "ChallengeOptions" | string in the body |
| 0x7000c6f7d0 | 0x144 | 1 | uses "COLUMN[%d].DISPLAY_NAME" | string in the body |
| 0x7000c6f914 | 0x150 | 2 | uses "MY_CH_STAT_COLS" | string in the body |
| 0x7000c6fa64 | 0xc8 | 1 | uses "UniversalProfileState" | string in the body |
| 0x7000c6fb2c | 0xc8 | 1 | uses "UniversalProfileState" | string in the body |
| 0x7000c6fbf4 | 0x144 | 1 | uses "COLUMN[%d].DISPLAY_NAME" | string in the body |
| 0x7000c6fd38 | 0x150 | 2 | uses "OPP_CH_STAT_COLS" | string in the body |
| 0x7000c6fef0 | 0x1b0 | 1 | uses "Challenge Lobby: Tournament Advance " | string in the body |
| 0x7000c700a0 | 0x160 | 1 | uses "Challenge Lobby: Ready Advance " | string in the body |
| 0x7000c702bc | 0x314 | 1 | uses "Game Boot Invite" | string in the body |
| 0x7000c705d8 | 0x1dc | 2 | uses "friendInfo null, disabling voice chat " | string in the body |
| 0x7000c707b4 | 0x180 | 1 | uses "Challenge Lobby: %s Ready Toggle - %lu " | string in the body |
| 0x7000c70934 | 0x130 | 1 | uses "Challenge Lobby: %s Ready Toggle - %lu " | string in the body |
| 0x7000c70a64 | 0xec | 1 | uses "Challenge Lobby: Both parties ready! " | string in the body |
| 0x7000c71078 | 0xc | 0 | uses "ol_ChallengeLobby" | string in the body |
| 0x7000c723e0 | 0x240 | 1 | uses "NUM_PLAYERS_SEL_LIST" | string in the body |
| 0x7000c72ac4 | 0x2cc | 0 | uses "HRD_PLAYERS_SCROLLER_LEFT" | string in the body |
| 0x7000c72d90 | 0x64 | 0 | uses "PlayerCardPrevPlayer" | string in the body |
| 0x7000c72fa0 | 0x318 | 2 | uses "Schedule" | string in the body |
| 0x7000c735ec | 0x494 | 0 | uses "Bagwell" | string in the body |
| 0x7000c73c44 | 0x6c | 0 | uses "PlayerCardPrevPlayer" | string in the body |
| 0x7000c73cf4 | 0xf8 | 0 | uses "HitZone" | string in the body |
| 0x7000c73dec | 0x8c | 0 | uses "HRD_PLAYER_SCROLLER" | string in the body |
| 0x7000c74464 | 0x90 | 1 | resets the screen state and switches the input mode on | body read (batch 100) |
| 0x7000c744f4 | 0x34 | 1 | clears the supported pad style through nn::hid::SetSupportedNpadStyleSet | body read (batch 100) |
| 0x7000c74528 | 0x1c | 0 | resets the lineup table then refreshes the Schedule screen | body read (batch 100) |
| 0x7000c74624 | 0x94 | 0 | uses "StadiumSelect" | string in the body |
| 0x7000c746b8 | 0x354 | 0 | uses "%.1f" | string in the body |
| 0x7000c74ad4 | 0xc | 0 | uses "BatterSelect" | string in the body |
| 0x7000c74b04 | 0xc | 0 | uses "Lineup" | string in the body |
| 0x7000c74da0 | 0x460 | 0 | uses "LoadingScreenTips" | string in the body |
| 0x7000c754f4 | 0x120 | 0 | uses "loadscreens_background" | string in the body |
| 0x7000c75614 | 0xbc | 0 | uses "DynamicLoadingScreens" | string in the body |
| 0x7000c75a8c | 0xf4 | 0 | starts a movie from the CROSS Movies path with a formatted name | body read (batch 100) |
| 0x7000c75b90 | 0x2dc | 1 | uses "CAN_CYCLE_LOADING_SCREENS" | string in the body |
| 0x7000c764c4 | 0x534 | 1 | uses "GriffeyMode_PitchingMatchup" | string in the body |
| 0x7000c76a34 | 0x1cc | 0 | uses "OnlineFake" | string in the body |
| 0x7000c76c00 | 0xf8 | 2 | uses "DynamicLoadingScreens" | string in the body |
| 0x7000c76cf8 | 0xc | 0 | uses "LoadingScreens" | string in the body |
| 0x7000c76e70 | 0x188 | 1 | uses "TEAM_RECORD" | string in the body |
| 0x7000c77120 | 0xa0 | 1 | uses "GriffeyMode_PitchingMatchup" | string in the body |
| 0x7000c774c8 | 0x100 | 0 | uses "%d-%d" | string in the body |
| 0x7000c775ec | 0xc | 0 | uses "PitchingMatchup" | string in the body |
| 0x7000c77684 | 0x6c | 1 | uses "PlayoffBracket" | string in the body |
| 0x7000c778f4 | 0xc | 0 | uses "PlayoffBracket" | string in the body |
| 0x7000c77b10 | 0xc | 0 | uses "HomeRunDerbyLineup" | string in the body |
| 0x7000c77c80 | 0x38 | 1 | uses "DUMMY" | string in the body |
| 0x7000c77fb4 | 0xc | 0 | uses "COWLoading" | string in the body |
| 0x7000c78060 | 0x38 | 1 | uses "OPP_TEAM_INX" | string in the body |
| 0x7000c781e8 | 0xc | 0 | uses "ls_CareerScoutingReport" | string in the body |
| 0x7000c78230 | 0x508 | 1 | uses "DESCRIPTION" | string in the body |
| 0x7000c78738 | 0xec | 0 | uses "second" | string in the body |
| 0x7000c78980 | 0xad0 | 0 | uses "moment_arena_logo" | string in the body |
| 0x7000c79510 | 0x81c | 0 | uses "moment_arena_logo" | string in the body |
| 0x7000c79d40 | 0xc | 0 | uses "MomentsLoading" | string in the body |
| 0x7000c7a028 | 0xc | 0 | uses "RttsAmateurGame" | string in the body |
| 0x7000c7a0b4 | 0xc | 0 | uses "RttsCombineMode" | string in the body |
| 0x7000c7a144 | 0xc | 0 | uses "Jeter_Loading" | string in the body |
| 0x7000c7a190 | 0x188 | 1 | uses "HOME_TEAM_TEXTURE" | string in the body |
| 0x7000c7a384 | 0x1c4 | 0 | uses "arena_ls_stash" | string in the body |
| 0x7000c7a66c | 0x284 | 0 | uses "Caching home logo " | string in the body |
| 0x7000c7a8f0 | 0xc | 0 | uses "DiamondDynasty_IN" | string in the body |
| 0x7000c7a930 | 0x310 | 1 | uses "RTTS_PLAYER_IDX" | string in the body |
| 0x7000c7ae98 | 0x68 | 1 | uses "RttsRelationshipsBoosts" | string in the body |
| 0x7000c7b1a0 | 0xc | 0 | uses "RttsRelationshipsBoosts" | string in the body |
| 0x7000c7b240 | 0x218 | 1 | uses "CURR_SETTINGS_INX" | string in the body |
| 0x7000c7b484 | 0x514 | 1 | uses "TS_OptionsScrollerHome" | string in the body |
| 0x7000c7be28 | 0x128 | 5 | uses "OptionAnimatedSprite" | string in the body |
| 0x7000c7bf50 | 0x590 | 3 | uses "TeamAssociation" | string in the body |
| 0x7000c7c660 | 0xc20 | 2 | uses "UserSettings" | string in the body |
| 0x7000c7da50 | 0x36c | 3 | uses "OptionAnimatedSprite" | string in the body |
| 0x7000c7dea4 | 0x70 | 1 | uses "STADIUM_SELECT" | string in the body |
| 0x7000c7e004 | 0x140 | 5 | stores four arguments and dispatches CoOpLobby check f_7000b70898 | body read (batch 101) |
| 0x7000c7e970 | 0x2e4 | 0 | uses "Franchise_Entry_Options" | string in the body |
| 0x7000c7f13c | 0x1d0 | 0 | uses "The settings configurations have been modified. Apply modifications to" | string in the body |
| 0x7000c7f414 | 0x1dc | 0 | uses "GAMETUNING_DONT_SAVE_OPTIONS" | string in the body |
| 0x7000c7f728 | 0xc | 0 | uses "Options_Season" | string in the body |
| 0x7000c7f758 | 0xc | 0 | uses "MySliders" | string in the body |
| 0x7000c7fd30 | 0x88 | 0 | uses "PlayerCardPrevLeftPlayer" | string in the body |
| 0x7000c7fdb8 | 0x88 | 0 | uses "PlayerCardPrevRightPlayer" | string in the body |
| 0x7000c7ffb0 | 0x118 | 1 | uses "IS_TEAM_FREE_AGENT" | string in the body |

</details>
<details>
<summary>0x7000c80000 – 0x7000cbffff · 303 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000c807d0 | 0x264 | 1 | uses "PMLTable" | string in the body |
| 0x7000c816e0 | 0x38c | 2 | sorts a table with qsort and reports duplicates through f_7000720980 | body read (batch 101) |
| 0x7000c81a6c | 0x188 | 1 | reads option 0x13, compares to 3, fills EMPTY placeholder strings | body read (batch 101) |
| 0x7000c81bf4 | 0x188 | 1 | clone of 0x7000c81a6c: option 0x13 check then EMPTY strings | body read (batch 101) |
| 0x7000c81f30 | 0xc | 0 | uses "PlayerMovement" | string in the body |
| 0x7000c82740 | 0xb8 | 1 | uses "SELECTED_INDEX" | string in the body |
| 0x7000c827f8 | 0x1f4 | 0 | uses "PlayoffTeamSelectTable" | string in the body |
| 0x7000c82b9c | 0xc | 0 | uses "TeamSelect_Playoffs" | string in the body |
| 0x7000c82e70 | 0x150 | 1 | uses "SILVER_TRAINING_PTS" | string in the body |
| 0x7000c8320c | 0xc | 0 | uses "PracticeMode" | string in the body |
| 0x7000c83560 | 0x9c | 1 | uses "IS_MODIFIED" | string in the body |
| 0x7000c83758 | 0xc | 0 | uses "SaveData" | string in the body |
| 0x7000c83cb0 | 0x2a4 | 0 | uses "%.2fM" | string in the body |
| 0x7000c83f54 | 0x2f0 | 0 | formats 16 bytes at +0x13cbc with the ,00%d pattern | body read (batch 101) |
| 0x7000c848d0 | 0x7a4 | 1 | uses "NO_TRADING_BLOCK_PLAYERS_TAB" | string in the body |
| 0x7000c85074 | 0xcbc | 2 | uses "%d-%d" | string in the body |
| 0x7000c85e10 | 0xd0 | 1 | uses "(%d-%d, %s)" | string in the body |
| 0x7000c85ee0 | 0x1a0 | 1 | uses "%d-%d" | string in the body |
| 0x7000c86830 | 0xd0 | 0 | uses "ModeEntryListSave" | string in the body |
| 0x7000c86a44 | 0x70 | 0 | uses "SeasonGoToLaunchPad" | string in the body |
| 0x7000c875a8 | 0xc | 0 | uses "SeasonHome" | string in the body |
| 0x7000c878d0 | 0x1f4 | 1 | uses "PREV_RECORD" | string in the body |
| 0x7000c87ac4 | 0x2c4 | 0 | uses "%d-%d" | string in the body |
| 0x7000c87dd0 | 0x124 | 0 | uses "%s %s" | string in the body |
| 0x7000c87f1c | 0xc | 0 | uses "Achievements" | string in the body |
| 0x7000c8807c | 0x60 | 0 | parses id with atoi and passes it to the album-art loader | body read (batch 101) |
| 0x7000c88200 | 0x100 | 1 | uses "IS_CURR_PLAYING" | string in the body |
| 0x7000c887cc | 0x60 | 1 | uses "PlayListIcon" | string in the body |
| 0x7000c88ac0 | 0x374 | 1 | uses "ui\art\textures\albumart" | string in the body |
| 0x7000c88e34 | 0xc | 0 | uses "Jukebox" | string in the body |
| 0x7000c89090 | 0x330 | 1 | uses "Only MLB stadiums are selectable in Home Run Derby^r^ Online" | string in the body |
| 0x7000c893c0 | 0x340 | 1 | uses "Only MLB stadiums are selectable in Home Run Derby^r^ Online" | string in the body |
| 0x7000c8a170 | 0x974 | 0 | matches stadium names with strcasecmp and fills the +0x29e8 list | body read (batch 101) |
| 0x7000c8ae70 | 0x1fc | 2 | uses "m_LineupPlayers[%d] == %d " | string in the body |
| 0x7000c8b260 | 0x7d8 | 3 | uses "OPPONENT TEAM: NUM STARTERS[%d] NUM CLOSERS[%d] NUM RELIEVERS[%d] " | string in the body |
| 0x7000c8bae0 | 0xc4 | 0 | if option 0x13 is 6, checks the DiamondDynasty screen and calls f_70008c9ec8 | body read (batch 101) |
| 0x7000c8c290 | 0x270 | 0 | guarded static init: f_70008c9788 then __cxa_guard_release | body read (batch 101) |
| 0x7000c8c760 | 0xcc | 0 | parses an id with atoi and opens the CoOp lobby flow | body read (batch 101) |
| 0x7000c8ca0c | 0x98 | 0 | guarded static init: f_70005485d0 under __cxa_guard_acquire and release | body read (batch 101) |
| 0x7000c8cb50 | 0x120 | 0 | uses "player_id" | string in the body |
| 0x7000c8cc70 | 0x3c0 | 0 | uses "player_creation" | string in the body |
| 0x7000c8d040 | 0x1d0 | 1 | uses "DLC_ICON_INDEX" | string in the body |
| 0x7000c8d210 | 0x90 | 3 | uses "StadiumSelect" | string in the body |
| 0x7000c8d690 | 0x17c | 5 | when option 0x13 is 6, checks the DiamondDynasty screen via f_70009062fc | body read (batch 101) |
| 0x7000c8dc34 | 0x88 | 1 | uses "StadiumSelectList" | string in the body |
| 0x7000c8dcbc | 0x188 | 2 | uses "StadiumSelectList" | string in the body |
| 0x7000c8de4c | 0xc | 0 | uses "StadiumSelect" | string in the body |
| 0x7000c8de8c | 0xc | 0 | uses "SaveDataPoolClient" | string in the body |
| 0x7000c8e460 | 0x1b8 | 1 | uses "TEAM_RECORD" | string in the body |
| 0x7000c8e9f0 | 0x5c8 | 0 | uses "%d-%d" | string in the body |
| 0x7000c8efb8 | 0xc | 0 | uses "StartingLineup" | string in the body |
| 0x7000c8f098 | 0xc | 0 | uses "StateFrontend" | string in the body |
| 0x7000c8f678 | 0xa4 | 0 | uses "storyline_groups" | string in the body |
| 0x7000c8f71c | 0xe0 | 0 | uses "storyline_group" | string in the body |
| 0x7000c8f874 | 0x4c | 0 | uses "intro_watched" | string in the body |
| 0x7000c8f9ac | 0xc | 0 | uses "Storylines_Select" | string in the body |
| 0x7000c8ffa0 | 0x1f8 | 1 | uses "LOADING_TEXTURE" | string in the body |
| 0x7000c904b8 | 0xc | 0 | uses "Storylines_Loading" | string in the body |
| 0x7000c90760 | 0x330 | 1 | uses "NARRATIVE_DURATION_MINUTES" | string in the body |
| 0x7000c90a90 | 0x3f4 | 0 | uses "completed_storylines" | string in the body |
| 0x7000c90e84 | 0x78 | 0 | uses "SinglesMissionGroups" | string in the body |
| 0x7000c90efc | 0x68 | 0 | uses "group_ids" | string in the body |
| 0x7000c90f64 | 0xe8 | 0 | uses "group_ids" | string in the body |
| 0x7000c9104c | 0xa4 | 0 | uses "set_ids" | string in the body |
| 0x7000c910f0 | 0x820 | 0 | uses "UnlockCriteriaInitialState" | string in the body |
| 0x7000c91910 | 0x3a0 | 0 | uses "runnerOnSecond" | string in the body |
| 0x7000c91cb0 | 0x578 | 0 | uses "SinglesMissionProgress" | string in the body |
| 0x7000c92228 | 0x118 | 0 | uses "episode_id" | string in the body |
| 0x7000c92358 | 0x50 | 0 | uses "intro_watched" | string in the body |
| 0x7000c92414 | 0x9c | 0 | uses "completed_episodes" | string in the body |
| 0x7000c924b0 | 0x10c | 0 | uses "episode_status" | string in the body |
| 0x7000c925bc | 0xd8 | 0 | uses "episode" | string in the body |
| 0x7000c926b0 | 0x100 | 0 | uses "accolade_card" | string in the body |
| 0x7000c927b0 | 0x160 | 0 | uses "storyline" | string in the body |
| 0x7000c929b4 | 0x58 | 0 | uses "received_storyline_reward" | string in the body |
| 0x7000c92a0c | 0x58 | 0 | uses "outro_watched" | string in the body |
| 0x7000c92a64 | 0x58 | 0 | uses "storyline_complete" | string in the body |
| 0x7000c92b20 | 0x1f8 | 0 | uses "storyline_complete" | string in the body |
| 0x7000c92d18 | 0x258 | 0 | uses "episode_number" | string in the body |
| 0x7000c93020 | 0x3c | 0 | calls f_7000c951d0 with the +0x698 list then f_7000a6f910 | body read (batch 101) |
| 0x7000c9305c | 0x118 | 2 | uses "Games_List" | string in the body |
| 0x7000c93174 | 0x60 | 0 | uses "Games_List" | string in the body |
| 0x7000c93580 | 0xd44 | 0 | uses "completed_episodes" | string in the body |
| 0x7000c942c4 | 0x1bc | 2 | uses "lock_description" | string in the body |
| 0x7000c94480 | 0x100 | 3 | uses "display" | string in the body |
| 0x7000c94580 | 0x3d0 | 1 | uses "use_bar" | string in the body |
| 0x7000c94950 | 0x2f0 | 2 | uses "storyline" | string in the body |
| 0x7000c94c40 | 0x590 | 2 | uses "$(PLATFORM)\UI\Movies\Storyline\" | string in the body |
| 0x7000c951d0 | 0x2d0 | 1 | uses "successful_moments" | string in the body |
| 0x7000c954a0 | 0x2a0 | 1 | uses "large_texture" | string in the body |
| 0x7000c95740 | 0xd8 | 1 | uses "throw_hand" | string in the body |
| 0x7000c95818 | 0xc | 0 | uses "Storylines_Main" | string in the body |
| 0x7000c95fe0 | 0x2b4 | 1 | uses "CRITERIA_STATUS" | string in the body |
| 0x7000c96294 | 0x428 | 0 | uses "storyline_group" | string in the body |
| 0x7000c966bc | 0xa4 | 0 | uses "storyline_id" | string in the body |
| 0x7000c96760 | 0x8c0 | 0 | uses "UnlockCriteriaInitialState" | string in the body |
| 0x7000c97020 | 0x394 | 0 | uses "runnerOnSecond" | string in the body |
| 0x7000c973e0 | 0x1f0 | 0 | uses "mission_id" | string in the body |
| 0x7000c975f8 | 0x58 | 0 | uses "storyline_group_complete" | string in the body |
| 0x7000c97700 | 0xb8 | 1 | uses "Games_List" | string in the body |
| 0x7000c977b8 | 0x60 | 0 | uses "Games_List" | string in the body |
| 0x7000c97818 | 0xdc | 0 | uses "episode_number" | string in the body |
| 0x7000c97d54 | 0x324 | 0 | uses "stubs_texture" | string in the body |
| 0x7000c980ec | 0x174 | 0 | uses "Online\Storylines\Storylines_PostGame" | string in the body |
| 0x7000c98260 | 0x380 | 2 | uses "dex %d. Telemetry event MblPxpReRoll not sent! " | string in the body |
| 0x7000c985e0 | 0x1e0 | 2 | uses "item_type" | string in the body |
| 0x7000c987c0 | 0x22c | 1 | uses "PG_SINGLES_MOMENT_CRITERIA" | string in the body |
| 0x7000c989ec | 0xc | 1 | uses "Storylines_PostGame" | string in the body |
| 0x7000c99110 | 0xe0 | 1 | uses "VIDEO" | string in the body |
| 0x7000c991f0 | 0x52c | 0 | uses "storyline_group_id" | string in the body |
| 0x7000c9971c | 0x70 | 1 | uses "intro_mission_id" | string in the body |
| 0x7000c9978c | 0x2c4 | 0 | uses "loading_texture" | string in the body |
| 0x7000c99a98 | 0x20 | 0 | sets mode 2 at +0xa8 then calls the MovieSprite updater | body read (batch 101) |
| 0x7000c99ab8 | 0x20 | 0 | sets mode 1 at +0xa8 then calls the MovieSprite updater | body read (batch 101) |
| 0x7000c99ad8 | 0x3c | 0 | calls the MovieSprite updater when mode +0xa8 is zero | body read (batch 101) |
| 0x7000c99b88 | 0x4c | 0 | uses "storyline_complete" | string in the body |
| 0x7000c99bd4 | 0x34 | 0 | if flag +0x9a is set, calls the MovieSprite updater and returns it | body read (batch 101) |
| 0x7000c99e9c | 0x318 | 0 | uses "current_episode_video" | string in the body |
| 0x7000c9a1b4 | 0x154 | 4 | uses "MovieSprite" | string in the body |
| 0x7000c9a308 | 0xc | 0 | uses "Storylines_Video" | string in the body |
| 0x7000c9aa30 | 0x2bc | 1 | uses "1P_TEAM_INX" | string in the body |
| 0x7000c9acec | 0x6e4 | 5 | uses "%d-%d" | string in the body |
| 0x7000c9b740 | 0xb04 | 1 | uses "%d-%d" | string in the body |
| 0x7000c9c2d4 | 0x5c | 2 | uses "TeamSelect_ToAdvance" | string in the body |
| 0x7000c9c330 | 0xc0 | 1 | uses "TeamSelect_ToAdvance" | string in the body |
| 0x7000c9c540 | 0x118 | 1 | uses "IS_SELECTED_TEAM_AVAIL" | string in the body |
| 0x7000c9c7b4 | 0x44 | 0 | parses argument with atoi and applies it as dword +0x38 | body read (batch 102) |
| 0x7000c9cc00 | 0x150 | 0 | builds display text with snprintf, substituting EMPTY for blank fields | body read (batch 102) |
| 0x7000c9cd60 | 0x9c | 1 | uses "STAT_VALUE" | string in the body |
| 0x7000c9d07c | 0xc | 0 | uses "TeamStats" | string in the body |
| 0x7000c9d234 | 0xb4 | 0 | uses "UNIVERSAL_PROFILE_VIEW" | string in the body |
| 0x7000c9d2e8 | 0xc | 0 | uses "Tendencies" | string in the body |
| 0x7000c9d318 | 0x28 | 1 | uses "acquisitiontype" | string in the body |
| 0x7000c9d3c0 | 0x28 | 1 | uses "coachgrade" | string in the body |
| 0x7000c9d434 | 0x28 | 1 | uses "coachtype" | string in the body |
| 0x7000c9d4a8 | 0x28 | 1 | uses "coachview" | string in the body |
| 0x7000c9d58c | 0x28 | 1 | uses "contractaccepted" | string in the body |
| 0x7000c9d600 | 0x28 | 1 | uses "contractcluboption" | string in the body |
| 0x7000c9d674 | 0x28 | 1 | uses "contractcountered" | string in the body |
| 0x7000c9d6e8 | 0x28 | 1 | uses "contractdecisionresponse" | string in the body |
| 0x7000c9d75c | 0x28 | 1 | uses "contractlength" | string in the body |
| 0x7000c9d7d0 | 0x28 | 1 | uses "contractmanagement" | string in the body |
| 0x7000c9d8b4 | 0x28 | 1 | uses "contractnegotiationsover" | string in the body |
| 0x7000c9d928 | 0x28 | 1 | uses "contractnonegotiation" | string in the body |
| 0x7000c9d99c | 0x28 | 1 | uses "contractplayeroption" | string in the body |
| 0x7000c9da10 | 0x28 | 1 | uses "contractstatus" | string in the body |
| 0x7000c9daec | 0x28 | 1 | uses "customgameentryexamples" | string in the body |
| 0x7000c9db60 | 0x28 | 1 | uses "draftview" | string in the body |
| 0x7000c9dc44 | 0x28 | 1 | uses "gametimedec" | string in the body |
| 0x7000c9dd28 | 0x28 | 1 | uses "gmgoal" | string in the body |
| 0x7000c9dd9c | 0x28 | 1 | uses "gmsubgoal" | string in the body |
| 0x7000c9de10 | 0x28 | 1 | uses "inbox" | string in the body |
| 0x7000c9df28 | 0x28 | 1 | uses "minigames" | string in the body |
| 0x7000c9df9c | 0x28 | 1 | uses "misc" | string in the body |
| 0x7000c9e0b4 | 0x28 | 1 | uses "musictypes" | string in the body |
| 0x7000c9e0f8 | 0x28 | 1 | uses "onlinefe" | string in the body |
| 0x7000c9e214 | 0x28 | 1 | uses "pendingtransactionsview" | string in the body |
| 0x7000c9e288 | 0x28 | 1 | uses "playereditorcolors" | string in the body |
| 0x7000c9e2fc | 0x28 | 1 | uses "playersearch" | string in the body |
| 0x7000c9e414 | 0x28 | 1 | uses "rosteractions" | string in the body |
| 0x7000c9e4f8 | 0x28 | 1 | uses "rttstooldescriptions" | string in the body |
| 0x7000c9e550 | 0xe0 | 1 | uses "SOLO_Baserunning" | string in the body |
| 0x7000c9e630 | 0xfc | 1 | TeamSelect handler: f_7000df0e34 prologue, branches on arg 1 | body read (batch 102) |
| 0x7000c9e72c | 0x28 | 1 | uses "scheduleview" | string in the body |
| 0x7000c9e810 | 0x28 | 1 | uses "schedulewarningbox" | string in the body |
| 0x7000c9e8f4 | 0x28 | 1 | uses "scoutdiscoveryposition" | string in the body |
| 0x7000c9e96c | 0x28 | 1 | uses "scoutregion" | string in the body |
| 0x7000c9e9e0 | 0x28 | 1 | uses "teamneeds" | string in the body |
| 0x7000c9ea6c | 0x28 | 1 | uses "todaysgames" | string in the body |
| 0x7000c9eae0 | 0x28 | 1 | uses "tradedecision" | string in the body |
| 0x7000c9eb54 | 0x28 | 1 | uses "tradeinterestreason" | string in the body |
| 0x7000c9eb98 | 0x28 | 1 | uses "traderumors" | string in the body |
| 0x7000c9ec40 | 0x28 | 1 | uses "tradeview" | string in the body |
| 0x7000c9ef54 | 0x390 | 0 | uses "TeamAssociation" | string in the body |
| 0x7000c9f590 | 0xc | 0 | uses "TitleLoadingScreen" | string in the body |
| 0x7000c9f700 | 0x5c | 0 | uses "PlayerCardPrevPlayer" | string in the body |
| 0x7000c9f770 | 0xcc | 0 | parses argument with atoi and applies it via f_700077b3c0 | body read (batch 102) |
| 0x7000c9f8dc | 0x12c | 0 | parses argument with atoi and refills the 0x320-byte record | body read (batch 102) |
| 0x7000c9fa70 | 0x134 | 1 | uses "SHOW_SEC_FILTER" | string in the body |
| 0x7000ca002c | 0xc | 0 | uses "TopProspects" | string in the body |
| 0x7000ca018c | 0x6c | 0 | parses argument with atoi and dispatches through f_70007815f0 | body read (batch 102) |
| 0x7000ca01f8 | 0x78 | 0 | uses "PlayerCardPrevPlayer" | string in the body |
| 0x7000ca0280 | 0xd0 | 1 | uses "PLAYER_PROFILE" | string in the body |
| 0x7000ca07c8 | 0xc | 0 | uses "TradeMetrics" | string in the body |
| 0x7000ca0928 | 0xe8 | 0 | uses "league_slider" | string in the body |
| 0x7000ca0a10 | 0x98 | 0 | uses "league_id" | string in the body |
| 0x7000ca0c88 | 0x124 | 0 | queries a dword, formats it with snprintf, stores the result | body read (batch 102) |
| 0x7000ca0dac | 0x114 | 0 | uses "COMPETITIVE" | string in the body |
| 0x7000ca0ec0 | 0xcc | 0 | uses "EMPTY" | string in the body |
| 0x7000ca0fa4 | 0x170 | 0 | uses "The settings configurations have been modified." | string in the body |
| 0x7000ca1220 | 0x24 | 0 | sets team association kind 1 via f_7000c7bf50 | body read (batch 102) |
| 0x7000ca1244 | 0x24 | 0 | sets team association kind 2 via f_7000c7bf50 | body read (batch 102) |
| 0x7000ca1268 | 0x24 | 0 | sets team association kind 3 via f_7000c7bf50 | body read (batch 102) |
| 0x7000ca13e0 | 0x9c | 0 | parses argument, rebuilds roster list, calls f_7000ca4880 then f_7000ca1bb0 | body read (batch 102) |
| 0x7000ca147c | 0x734 | 0 | uses "L1_R1_IN" | string in the body |
| 0x7000ca1e00 | 0x110 | 0 | builds a league key via f_7000ca40a8 and memcmps it | body read (batch 102) |
| 0x7000ca2348 | 0x9c | 0 | parses an index with atoi and applies it through f_7000ca3e10 | body read (batch 102) |
| 0x7000ca23e4 | 0xcc | 0 | parses an argument and targets list state at +0x2a28 | body read (batch 102) |
| 0x7000ca25e0 | 0x114 | 0 | parses argument then runs the entry-update path with f_7000ca3f50 | body read (batch 102) |
| 0x7000ca2900 | 0x110 | 0 | uses "Options_Table" | string in the body |
| 0x7000ca2a10 | 0x1b0 | 0 | uses "Options_Table" | string in the body |
| 0x7000ca2bd0 | 0x45c | 1 | uses "GAMEPLAY_SECONDARY_TAB_STR" | string in the body |
| 0x7000ca394c | 0xe0 | 2 | copies 255 characters from +0x744 with strncpy and maps a value | body read (batch 102) |
| 0x7000ca3a2c | 0x174 | 1 | resets member qwords +0xb0..+0xf8 and copies a short name | body read (batch 102) |
| 0x7000ca40a8 | 0xf4 | 3 | clears 0xc00 bytes at +0x840 and builds a league id string | body read (batch 102) |
| 0x7000ca4280 | 0xc | 0 | uses "UserSettings" | string in the body |
| 0x7000ca4880 | 0x14 | 7 | uses "vector" | string in the body |
| 0x7000ca4e3c | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000ca4e50 | 0x398 | 2 | uses "^c%d^%d" | string in the body |
| 0x7000ca5518 | 0x28c | 1 | uses "HireCoachScroller" | string in the body |
| 0x7000ca5f60 | 0x4ec | 1 | uses "COACH_ATTR_STR" | string in the body |
| 0x7000ca6730 | 0x444 | 1 | uses "%s/%s" | string in the body |
| 0x7000ca6b9c | 0x848 | 0 | uses "%3.2fM" | string in the body |
| 0x7000ca7580 | 0x2ac | 0 | uses "Coach View" | string in the body |
| 0x7000ca7e94 | 0x24c | 1 | uses "HireCoachesToNegotiation" | string in the body |
| 0x7000ca80e0 | 0x3e0 | 1 | uses "^c%d^%d" | string in the body |
| 0x7000ca84c0 | 0x108 | 3 | uses "HireCoachScroller" | string in the body |
| 0x7000ca85f0 | 0xc | 0 | uses "ViewCoaches" | string in the body |
| 0x7000ca89f0 | 0xe8 | 1 | uses "PROGRESS_BAR_CS_LABEL" | string in the body |
| 0x7000ca8e04 | 0xc | 0 | uses "FranchiseHome" | string in the body |
| 0x7000ca8f64 | 0xac | 0 | uses "GM_DATA" | string in the body |
| 0x7000ca9010 | 0x2ac | 0 | uses "num_custom_teams" | string in the body |
| 0x7000ca92bc | 0x134 | 0 | uses "GM_DATA" | string in the body |
| 0x7000ca99d0 | 0x12c | 0 | when flag +0x5a20 set, sorts and calls f_7000c9c330 TeamSelect_ToAdvance | body read (batch 103) |
| 0x7000ca9afc | 0x80 | 0 | uses "GM_DATA" | string in the body |
| 0x7000ca9b7c | 0xa0 | 0 | uses "NO_RESET" | string in the body |
| 0x7000ca9c1c | 0x2cc | 0 | uses "GM_DATA" | string in the body |
| 0x7000caa0b0 | 0x250 | 1 | uses "USER_TEAM_RECENT_LIST_INDEX" | string in the body |
| 0x7000caa760 | 0xdc | 0 | marks the save dirty through SaveUtil f_70004dda60 then f_70004dde54 | body read (batch 103) |
| 0x7000cab180 | 0xc | 0 | uses "TeamSelect_Franchise" | string in the body |
| 0x7000cab450 | 0x20 | 1 | uses "vector" | string in the body |
| 0x7000cab480 | 0x144 | 1 | uses "TRAINING_PROGRESSION_MODIFY" | string in the body |
| 0x7000cab634 | 0x2ac | 0 | uses "left" | string in the body |
| 0x7000cab8e0 | 0x7a4 | 0 | uses "FranchiseTrainingExit" | string in the body |
| 0x7000cac084 | 0x7c | 0 | uses "PlayerCardPrevPlayer" | string in the body |
| 0x7000cacc00 | 0xc | 0 | uses "TrainingAssignments" | string in the body |
| 0x7000cacf8c | 0x1e4 | 0 | uses "Fire %1 and hire %2 in their place?" | string in the body |
| 0x7000cad180 | 0x278 | 1 | uses "CURRENT_ANNUAL_SALARY" | string in the body |
| 0x7000cad3f8 | 0x5f8 | 0 | uses "%3.2fM" | string in the body |
| 0x7000cadbd0 | 0xc | 0 | uses "HireScout" | string in the body |
| 0x7000cadd80 | 0x164 | 1 | uses "IS_PITCHER_STATS_TAB" | string in the body |
| 0x7000cae03c | 0xd4 | 0 | matches argument against +0x896 then calls RStick_Up/RStick_Down handlers | body read (batch 103) |
| 0x7000cae110 | 0x74 | 0 | uses "PlayerCardPrevPlayer" | string in the body |
| 0x7000cae398 | 0x268 | 0 | uses "AllStarVotingView Pool" | string in the body |
| 0x7000cae770 | 0x1f8 | 3 | uses "%d K" | string in the body |
| 0x7000cae98c | 0xc | 0 | uses "AllStarVoting" | string in the body |
| 0x7000caeb10 | 0x244 | 1 | uses "PLAYERS_FIRSTNAME" | string in the body |
| 0x7000caf214 | 0x130 | 0 | uses "down" | string in the body |
| 0x7000caf344 | 0xb4 | 0 | uses "PlayerCardPrevPlayer" | string in the body |
| 0x7000cb0838 | 0xc | 0 | uses "Awards" | string in the body |
| 0x7000cb09c0 | 0x194 | 1 | uses "CURR_MUG_INDEX" | string in the body |
| 0x7000cb190c | 0x84 | 0 | uses "PlayerCardPrevPlayer" | string in the body |
| 0x7000cb1c98 | 0x36c | 0 | uses "Contract Status View Data" | string in the body |
| 0x7000cb21a0 | 0xc | 0 | uses "ContractStatus" | string in the body |
| 0x7000cb2e10 | 0x16c | 1 | uses "LINEUP_INVALID" | string in the body |
| 0x7000cb33fc | 0x1c4 | 0 | uses "CPURosterCtrlSeasonToPlayerMovement" | string in the body |
| 0x7000cb3740 | 0xc | 0 | uses "CPURosterControl" | string in the body |
| 0x7000cb38d8 | 0xc8 | 1 | uses "%d %s" | string in the body |
| 0x7000cb39c0 | 0x204 | 1 | uses "CURRENT_INJURY_STR" | string in the body |
| 0x7000cb4494 | 0x3c | 0 | uses "PlayerCardPrevInjuredPlayer" | string in the body |
| 0x7000cb44d0 | 0x3c | 0 | uses "PlayerCardPrevManagePlayer" | string in the body |
| 0x7000cb4c18 | 0xd8 | 0 | uses "DISABLED_LIST_INJURY_TAB" | string in the body |
| 0x7000cb4cf0 | 0xe0 | 0 | uses "DISABLED_LIST_INJURY_TAB" | string in the body |
| 0x7000cb54c4 | 0x29c | 0 | uses "%d %s" | string in the body |
| 0x7000cb5760 | 0xd0 | 9 | uses "DISABLED_LIST_INJURY_TABLE" | string in the body |
| 0x7000cb6130 | 0xa8 | 0 | acquires the RosterView Pool, allocates +0xd10 buffer, tail f_7000cb3db0 | body read (batch 103) |
| 0x7000cb623c | 0xc | 0 | uses "DisabledList" | string in the body |
| 0x7000cb63e0 | 0x3c8 | 1 | uses "NUM_DRAFTED_PLRS" | string in the body |
| 0x7000cb67a8 | 0x7d8 | 1 | uses "^c%d^" | string in the body |
| 0x7000cb7194 | 0xec | 2 | uses "DraftView Pool" | string in the body |
| 0x7000cb7280 | 0x2c4 | 0 | uses "ExitDraftSelectionToFantasyDraft" | string in the body |
| 0x7000cb7780 | 0x74 | 0 | uses "FantasyDraftRoundsScroller" | string in the body |
| 0x7000cb77f4 | 0x114 | 0 | uses "FantasyDraftRoundsScroller" | string in the body |
| 0x7000cb7ef8 | 0x74 | 0 | uses "DraftRoundsScroller" | string in the body |
| 0x7000cb7fd4 | 0x90 | 0 | uses "PlayerCardPrevPlayer" | string in the body |
| 0x7000cb8778 | 0xb0 | 0 | uses "FantasyDraftPlayerPositionTab" | string in the body |
| 0x7000cb8828 | 0x130 | 0 | uses "PlayerCardPrevLeftPlayer" | string in the body |
| 0x7000cb8958 | 0x1a0 | 0 | uses "PlayerCardPrevRightPlayer" | string in the body |
| 0x7000cb8f70 | 0xf4 | 0 | uses "FantasyDraftToDraftSelection" | string in the body |
| 0x7000cb908c | 0xcc | 0 | uses "FantasyDraftToFranchiseMode" | string in the body |
| 0x7000cb9238 | 0xc | 0 | uses "Rule5Draft" | string in the body |
| 0x7000cb9268 | 0xc | 0 | uses "DraftPlayers" | string in the body |
| 0x7000cb9298 | 0xc | 0 | uses "FantasyDraft" | string in the body |
| 0x7000cb9790 | 0x64 | 0 | clears 0x341c bytes then reports an assignment error via f_7000720980 | body read (batch 103) |
| 0x7000cb9e70 | 0xf4 | 0 | uses "PlayerCardPrevFreeAgent" | string in the body |
| 0x7000cb9f64 | 0xac | 0 | uses "PlayerCardPrevTeamPlayer" | string in the body |
| 0x7000cba2dc | 0x84 | 0 | uses "RefreshRightCarousel" | string in the body |
| 0x7000cba370 | 0x214 | 1 | uses "TEAMPLAYER_INDEX" | string in the body |
| 0x7000cbace8 | 0x12c | 0 | slot 6 init: acquires RosterView Pool, initialises the +0x4b7c table | body read (batch 103) |
| 0x7000cbb004 | 0xc | 0 | uses "FreeAgents" | string in the body |
| 0x7000cbb1b0 | 0x2fc | 1 | uses "AWAY_SCORE_STR" | string in the body |
| 0x7000cbc280 | 0x368 | 6 | uses "GamesViewScroller" | string in the body |
| 0x7000cbc600 | 0x54 | 0 | parses int argument and forwards it to f_7000cbeed0, the simulator processor | body read (batch 103) |
| 0x7000cbccfc | 0xb4 | 0 | uses "GamesViewSimProcessor" | string in the body |
| 0x7000cbd044 | 0x6c | 0 | uses "GamesViewGoToLaunchPad" | string in the body |
| 0x7000cbd0b0 | 0x4c8 | 1 | uses "GamesViewScroller" | string in the body |
| 0x7000cbd578 | 0xce8 | 1 | uses "tc-codec/src/decoder/footprint.cc" | string in the body |
| 0x7000cbe260 | 0x9b0 | 1 | uses "%s (%d-%d, %s)" | string in the body |
| 0x7000cbed00 | 0x1d0 | 2 | uses "GamesViewSimProcessor" | string in the body |
| 0x7000cbeed0 | 0x2a8 | 1 | uses "GamesViewSimProcessor" | string in the body |
| 0x7000cbf178 | 0xc | 0 | uses "TodaysGames" | string in the body |
| 0x7000cbfb2c | 0xc | 0 | uses "RTTS_Anywhere_Base" | string in the body |
| 0x7000cbfb70 | 0x38 | 1 | uses "DUMMY" | string in the body |

</details>
<details>
<summary>0x7000cc0000 – 0x7000cfffff · 231 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000cc01bc | 0x38 | 0 | uses "HOME" | string in the body |
| 0x7000cc01f4 | 0x15c | 0 | uses "positionplayer" | string in the body |
| 0x7000cc0360 | 0x17c | 1 | uses "HAVE_INDUCTEES" | string in the body |
| 0x7000cc0b88 | 0xa8 | 1 | uses "HallOfFameView Pool" | string in the body |
| 0x7000cc0ed0 | 0xf0 | 0 | uses "HallOfFameView Pool" | string in the body |
| 0x7000cc0fc0 | 0xc | 0 | uses "HallOfFameInductees" | string in the body |
| 0x7000cc1700 | 0x270 | 0 | uses "false" | string in the body |
| 0x7000cc2210 | 0x88 | 1 | uses "ONSCREEN_NOTIFICATION_LEVEL" | string in the body |
| 0x7000cc23e8 | 0x18 | 2 | uses "vector" | string in the body |
| 0x7000cc2568 | 0x130 | 1 | parses an int with atoi and handles RStick_Up/RStick_Down | body read (batch 104) |
| 0x7000cc2858 | 0xbc | 0 | stores 0x100 at +0x3c0 and creates a CARD UI element | body read (batch 104) |
| 0x7000cc2914 | 0x7c | 0 | uses "PlayerCardPrevPlayer" | string in the body |
| 0x7000cc29c0 | 0x100 | 1 | uses "CURR_LEAGUE_STR" | string in the body |
| 0x7000cc332c | 0x248 | 1 | uses "%.1f" | string in the body |
| 0x7000cc3be0 | 0x4e0 | 6 | uses "CARD" | string in the body |
| 0x7000cc44f8 | 0xc | 0 | uses "LeagueLeaders" | string in the body |
| 0x7000cc47f4 | 0x90 | 0 | uses "PlayerCardPrevLineupPlayer" | string in the body |
| 0x7000cc4884 | 0x90 | 0 | uses "PlayerCardPrevBenchPlayer" | string in the body |
| 0x7000cc4e18 | 0xd4 | 1 | uses "true" | string in the body |
| 0x7000cc5180 | 0x150 | 1 | uses "LINEUP_SEL_CLR" | string in the body |
| 0x7000cc52d0 | 0x4d8 | 0 | uses "^c%d^" | string in the body |
| 0x7000cc6cac | 0xc | 0 | uses "Lineups" | string in the body |
| 0x7000cc6e20 | 0xc8 | 1 | uses "HLDR_FIRST_NAME" | string in the body |
| 0x7000cc729c | 0xc | 0 | uses "MLBRecords" | string in the body |
| 0x7000cc7ebc | 0x30 | 0 | opens the PlayerCard menu via f_70004d76d0 with the +0x710 context | body read (batch 104) |
| 0x7000cc7f50 | 0x53c | 1 | uses "TEAM_PAYROLL_AFTER" | string in the body |
| 0x7000cc848c | 0xbdc | 0 | uses "%d-%d" | string in the body |
| 0x7000cc9068 | 0x160 | 2 | uses "Everyday" | string in the body |
| 0x7000cc91c8 | 0x35c | 1 | uses "1-%d" | string in the body |
| 0x7000cc9524 | 0x364 | 1 | uses "%d-%d" | string in the body |
| 0x7000cc9b1c | 0x3c8 | 1 | formats a money label with the $%.1fM format via f_70004babc8 | body read (batch 104) |
| 0x7000cc9f78 | 0x58 | 0 | uses "EnterShowShop" | string in the body |
| 0x7000cca7b0 | 0x50 | 1 | sets mode 1 at +0x750 and stores the coach argument | body read (batch 104) |
| 0x7000cca800 | 0x1210 | 1 | uses "payout_structure" | string in the body |
| 0x7000ccba10 | 0x120 | 1 | uses "CloseContractNegotiationPage" | string in the body |
| 0x7000ccc0cc | 0xc | 0 | uses "ContractNegotiation" | string in the body |
| 0x7000ccc4d0 | 0x9c | 0 | uses "OffSeasonFreeAgentScroller" | string in the body |
| 0x7000ccc56c | 0x48 | 0 | uses "PlayerCardPrevPlayer" | string in the body |
| 0x7000cccf70 | 0x170 | 0 | builds an EMPTY placeholder row when f_70008a78ac succeeds | body read (batch 104) |
| 0x7000ccd0e0 | 0x188 | 0 | formats a negative salary with the -$%.2fM format for the selected entry | body read (batch 104) |
| 0x7000ccd400 | 0x2b4 | 1 | uses "CURR_POS_TITLE_TAB" | string in the body |
| 0x7000ccde1c | 0x670 | 0 | uses "OffseasonFA_ShowArbitrationPopup" | string in the body |
| 0x7000cce48c | 0x29c | 1 | uses "OffSeasonFreeAgentToNegotiation" | string in the body |
| 0x7000cce728 | 0xc68 | 1 | uses "qualifying_offer" | string in the body |
| 0x7000ccfa88 | 0xc | 0 | uses "ContractManagement" | string in the body |
| 0x7000ccfc20 | 0xb0 | 1 | uses "VIEWED_ORG_POS_INX" | string in the body |
| 0x7000cd041c | 0x78 | 1 | uses "AMATEUR_DRAFT" | string in the body |
| 0x7000cd0558 | 0x84 | 0 | uses "PlayerCardPrevOrgPlayer" | string in the body |
| 0x7000cd104c | 0x80 | 0 | uses "PlayerCardPrevTransaction" | string in the body |
| 0x7000cd1600 | 0x16c | 1 | uses "SHORT_STATUS" | string in the body |
| 0x7000cd176c | 0x278 | 0 | uses "*,2DIZ" | string in the body |
| 0x7000cd1a30 | 0x204 | 0 | uses "PendingTransactionsView Pool" | string in the body |
| 0x7000cd21e4 | 0xc | 0 | uses "PendingTransactions" | string in the body |
| 0x7000cd2370 | 0x334 | 1 | uses "Pitcher Select Show P5 Right Ex" | string in the body |
| 0x7000cd26a4 | 0x140 | 1 | uses "Pitcher Select Show P5 Right Ex" | string in the body |
| 0x7000cd27e4 | 0x9c | 0 | uses "right" | string in the body |
| 0x7000cd358c | 0xbc | 1 | uses "PS_Ready_Right_In_Ex" | string in the body |
| 0x7000cd3648 | 0x8c | 0 | uses "PitcherSelToPreGameLineup" | string in the body |
| 0x7000cd36d4 | 0x70 | 0 | uses "AWAY" | string in the body |
| 0x7000cd3744 | 0xb0 | 0 | uses "PlayerCardPrevLeftPlayer" | string in the body |
| 0x7000cd37f4 | 0xbc | 0 | uses "PlayerCardPrevRightPlayer" | string in the body |
| 0x7000cd38b0 | 0x260 | 0 | uses "LOCAL TEAM: NUM STARTERS[%d] NUM CLOSERS[%d] NUM RELIEVERS[%d] " | string in the body |
| 0x7000cd3b5c | 0x208 | 0 | uses "HOME" | string in the body |
| 0x7000cd3d64 | 0x278 | 0 | uses "HOME" | string in the body |
| 0x7000cd3fdc | 0x220 | 0 | uses "TO HOME" | string in the body |
| 0x7000cd41fc | 0x198 | 0 | uses "SELECT_PITCHER_AWAY_SCROLLER_EX" | string in the body |
| 0x7000cd4500 | 0x3f4 | 1 | uses "ANYWHERE_CHECKMARK" | string in the body |
| 0x7000cd49ac | 0x86c | 2 | uses "2500+" | string in the body |
| 0x7000cd59b0 | 0x2c0 | 0 | uses "PitcherSelGameTimeDecRight" | string in the body |
| 0x7000cd671c | 0xc | 0 | uses "SelectStarter" | string in the body |
| 0x7000cd6ae0 | 0x35c | 0 | uses "PreGameToLaunchGameMoments" | string in the body |
| 0x7000cd6e3c | 0x70 | 0 | uses "HOME" | string in the body |
| 0x7000cd6eac | 0x1d4 | 0 | uses "Pregame_HomeReady" | string in the body |
| 0x7000cd7080 | 0x1ac | 0 | uses "PGL_AWAY_READY" | string in the body |
| 0x7000cd733c | 0x390 | 0 | uses "Pregame_AwayReady" | string in the body |
| 0x7000cd778c | 0xac | 0 | uses "LEFT" | string in the body |
| 0x7000cd7a60 | 0x118 | 0 | uses "PlayerCardPrevLeftPlayer" | string in the body |
| 0x7000cd7b78 | 0x118 | 0 | uses "PlayerCardPrevRightPlayer" | string in the body |
| 0x7000cd7d70 | 0x94 | 0 | uses "StadiumSelect" | string in the body |
| 0x7000cd7e14 | 0xbc | 0 | starts the DiamondDynasty nav flow rooted at +0xfd0 | body read (batch 104) |
| 0x7000cd8330 | 0x3ac | 1 | uses "CAN_SHOW_PITMUG_ARENA" | string in the body |
| 0x7000cd86dc | 0x990 | 1 | uses "^c%d^" | string in the body |
| 0x7000cd93b0 | 0x300 | 1 | uses "StartingLineup" | string in the body |
| 0x7000cd96dc | 0x574 | 0 | uses "PreGameCheckGameTimeDec" | string in the body |
| 0x7000cd9ce0 | 0xbc | 0 | guards on CoOpLobby state and the Pregame_HomeNotReady view | body read (batch 104) |
| 0x7000cd9d9c | 0x114 | 0 | uses "StartingLineup" | string in the body |
| 0x7000cd9eb0 | 0x340 | 7 | uses "%s (%d-%d, %.2f)" | string in the body |
| 0x7000cda49c | 0x90 | 3 | uses "PreGameLineup" | string in the body |
| 0x7000cda52c | 0x35c | 3 | uses "Pregame_HomeNotReady" | string in the body |
| 0x7000cdbb08 | 0xc | 0 | uses "PreGameLineup" | string in the body |
| 0x7000cdbe90 | 0x140 | 1 | uses "NUM_PLAYERS" | string in the body |
| 0x7000cdc0f0 | 0x70 | 0 | uses "PlayerCardPrevPlayer" | string in the body |
| 0x7000cdc160 | 0x20 | 0 | logs the retired-player message then calls f_700077b2f0 and f_700077c534 | body read (batch 104) |
| 0x7000cdc2f0 | 0x140 | 1 | uses "Free Agent" | string in the body |
| 0x7000cdc430 | 0xac | 0 | uses "RetirementView Pool" | string in the body |
| 0x7000cdc554 | 0xc | 0 | uses "Retirement" | string in the body |
| 0x7000cdc710 | 0x4d0 | 3 | uses "EMPTY" | string in the body |
| 0x7000cdcbe0 | 0x70 | 0 | uses "PlayerCardPrevPlayer" | string in the body |
| 0x7000cdcc60 | 0x100 | 1 | uses "NO_PLAYERS_TAB" | string in the body |
| 0x7000cdd0fc | 0xc | 0 | uses "RosterFoundation" | string in the body |
| 0x7000cdd838 | 0x6c | 0 | uses "PlayerCardPrevPlayer" | string in the body |
| 0x7000cddd20 | 0xa10 | 1 | SCREAM audio code | strings name the library |
| 0x7000cde870 | 0x750 | 1 | uses "%s/%s" | string in the body |
| 0x7000cdefd0 | 0x314 | 1 | uses "TOT_ON_ROSTER" | string in the body |
| 0x7000cdf8e4 | 0xc | 0 | uses "RosterInfo" | string in the body |
| 0x7000ce0440 | 0x80 | 0 | uses "PlayerCardPrevPlayer" | string in the body |
| 0x7000ce0658 | 0x154 | 0 | guards on byte +0x738 then logs the pitcher-reset message | body read (batch 104) |
| 0x7000ce09d0 | 0x12c | 0 | parses numeric string arg with atoi, concatenates with strcat | body read (batch 105) |
| 0x7000ce0d80 | 0x188 | 13 | uses "No players" | string in the body |
| 0x7000ce1c10 | 0x20c | 1 | uses " (%s)" | string in the body |
| 0x7000ce1e1c | 0x1794 | 0 | uses "RosterViewEditPlayerForSound" | string in the body |
| 0x7000ce3960 | 0x584 | 1 | uses "SHOW_SEASON_STATS_TAB" | string in the body |
| 0x7000ce43c8 | 0x68 | 4 | inits object: memset 0x108 bytes at +0xbb8, stores vtable at +0 | body read (batch 105) |
| 0x7000ce47d0 | 0x468 | 0 | compares two name pointers with strcmp, 261 more ops | body read (batch 105) |
| 0x7000ce50cc | 0x258 | 2 | uses "RosterView Pool" | string in the body |
| 0x7000ce5324 | 0x98 | 2 | vtable slot 7 reset: clears +0xbb8/+0xcc8/+0xcd0 and memsets | body read (batch 105) |
| 0x7000ce53bc | 0x24 | 0 | destructor: calls f_7000cddcf0 then tail f_70005b19d0 free | body read (batch 105) |
| 0x7000ce53e0 | 0xc | 0 | uses "ManageRoster" | string in the body |
| 0x7000ce5920 | 0xb4 | 0 | uses "PlayerCardPrevRotationPlayer" | string in the body |
| 0x7000ce59d4 | 0x78 | 0 | uses "PlayerCardPrevBullpenPlayer" | string in the body |
| 0x7000ce6330 | 0x1dc | 1 | uses "CURR_TABLE_FOCUS" | string in the body |
| 0x7000ce68c4 | 0x68 | 2 | inits widget: +0x98=0xffff, memset, calls f_70008bb440 | body read (batch 105) |
| 0x7000ce7120 | 0x364 | 5 | entry init: memset, stores +0xa8 from mode 0x1c, tails f_70007df4d0 | body read (batch 105) |
| 0x7000ce75f4 | 0x388 | 2 | formats label into buffer with strlen and 225 ops | body read (batch 105) |
| 0x7000ce7c4c | 0x110 | 2 | memsets 0x200 bytes and formats two strings via f_70004811f0 | body read (batch 105) |
| 0x7000ce7f54 | 0x24 | 0 | destructor: calls f_70007e10f0 then tail f_70005b19d0 free | body read (batch 105) |
| 0x7000ce7f78 | 0xc | 0 | uses "PitchingRotation" | string in the body |
| 0x7000ce83c4 | 0xac | 0 | uses "ScheduleExitObject" | string in the body |
| 0x7000ce8570 | 0x17c | 0 | compares names with strcmp and formats a float with %.1f | body read (batch 105) |
| 0x7000ce8fb8 | 0x168 | 1 | uses "ScheduleGoToCareerGame" | string in the body |
| 0x7000ce9120 | 0x58 | 0 | uses "this" | string in the body |
| 0x7000ce9178 | 0x144 | 1 | uses "this" | string in the body |
| 0x7000ce92bc | 0x2e0 | 1 | uses "resume" | string in the body |
| 0x7000ce9858 | 0xca8 | 1 | uses "Spring Training^e^" | string in the body |
| 0x7000cea500 | 0x1ac | 0 | uses "Simulation Input Handler" | string in the body |
| 0x7000cea6ac | 0x38 | 0 | uses "GameInProgress" | string in the body |
| 0x7000cea6e4 | 0x44 | 0 | uses "GameInProgress" | string in the body |
| 0x7000cea728 | 0xa4 | 0 | uses "GameInProgress" | string in the body |
| 0x7000cea7cc | 0x34 | 0 | uses "PreGameLineup" | string in the body |
| 0x7000cea908 | 0x94 | 0 | uses "StadiumSelect" | string in the body |
| 0x7000cea99c | 0x94 | 0 | uses "StadiumSelect" | string in the body |
| 0x7000ceaa30 | 0x94 | 0 | uses "StadiumSelect" | string in the body |
| 0x7000ceac40 | 0xe0 | 0 | memsets 0x200 bytes then formats via f_7000490070 | body read (batch 105) |
| 0x7000ceae2c | 0x6c | 0 | uses "true" | string in the body |
| 0x7000ceb3c4 | 0x124 | 0 | uses "Navigation Handler" | string in the body |
| 0x7000cebcd0 | 0x71c | 1 | uses "BACKGROUND_TYPE" | string in the body |
| 0x7000cec588 | 0x5a0 | 3 | uses "ted_3" | string in the body |
| 0x7000cecb28 | 0xa84 | 0 | uses "GameInProgress" | string in the body |
| 0x7000cedcb0 | 0x240 | 2 | resets +0x379c view and memsets record via f_7000ced754 | body read (batch 105) |
| 0x7000cedf14 | 0x124 | 5 | uses "Highlight %d" | string in the body |
| 0x7000cee400 | 0x90 | 0 | uses "ScheduleGoToGame" | string in the body |
| 0x7000cee490 | 0x800 | 2 | uses "Simulation Input Handler" | string in the body |
| 0x7000ceec90 | 0x54 | 1 | uses "ScheduleExitObject" | string in the body |
| 0x7000ceef30 | 0x6d8 | 1 | large list builder: memset then 382 ops filling records | body read (batch 105) |
| 0x7000cef9bc | 0x12c | 4 | uses "(%d-%d)" | string in the body |
| 0x7000cefae8 | 0x338 | 1 | uses "L: %s" | string in the body |
| 0x7000cefe20 | 0x1ba0 | 1 | uses "token_earnings_performance" | string in the body |
| 0x7000cf1a14 | 0x200 | 0 | uses "CareerEnterGameInProgressPrompt" | string in the body |
| 0x7000cf1d8c | 0x7c | 0 | uses "CareerEnterGameAtStartPrompt" | string in the body |
| 0x7000cf2784 | 0x24 | 0 | destructor: calls f_7000c566cc then tail f_70005b19d0 free | body read (batch 105) |
| 0x7000cf27a8 | 0xc | 0 | uses "Schedule" | string in the body |
| 0x7000cf2f24 | 0x334 | 3 | uses "DLViewedTeam" | string in the body |
| 0x7000cf3258 | 0x2b4 | 0 | uses "DLViewedTeam" | string in the body |
| 0x7000cf350c | 0xe4 | 0 | uses "false" | string in the body |
| 0x7000cf3600 | 0x188 | 1 | uses "VIEWED_LEAGUE_STR" | string in the body |
| 0x7000cf3788 | 0x678 | 1 | uses "Postseason^e^" | string in the body |
| 0x7000cf3e0c | 0x48 | 1 | lazily allocates +0x4f8 sub-object with operator new | body read (batch 105) |
| 0x7000cf3e54 | 0x30 | 1 | frees +0x4f8 sub-object and clears the pointer | body read (batch 105) |
| 0x7000cf3eb4 | 0x128 | 1 | uses "DLViewedTeam" | string in the body |
| 0x7000cf4184 | 0x228 | 11 | uses "Hide NextGame" | string in the body |
| 0x7000cf5094 | 0x15c | 0 | uses "triple-a" | string in the body |
| 0x7000cf5530 | 0x160 | 1 | uses "SHOW_R_STICK_UNLESS_EXHIBITION" | string in the body |
| 0x7000cf5cf4 | 0x48 | 1 | lazily allocates +0x6c8 sub-object with operator new | body read (batch 105) |
| 0x7000cf5d3c | 0x30 | 1 | frees +0x6c8 sub-object and clears the pointer | body read (batch 105) |
| 0x7000cf5e10 | 0xa8 | 0 | compares arg with +0x896 using strcasecmp then calls f_7000cf64f4 | body read (batch 105) |
| 0x7000cf6050 | 0x1a0 | 1 | uses "WILDCARD_KEY_TAB" | string in the body |
| 0x7000cf61f0 | 0x40 | 1 | inits object: memset 0x51c bytes and stores vtable pointer | body read (batch 105) |
| 0x7000cf6230 | 0x228 | 0 | vtable slot 6 reset: memsets 0x299 bytes at +0x318 then rebuilds | body read (batch 105) |
| 0x7000cf64f4 | 0x360 | 4 | formats the label: memset then f_7000cf690c with state 0x13 | body read (batch 105) |
| 0x7000cf690c | 0x154 | 1 | uses "%s%s" | string in the body |
| 0x7000cf7058 | 0x24 | 0 | destructor: calls f_70007e10f0 then tail f_70005b19d0 free | body read (batch 105) |
| 0x7000cf707c | 0xc | 0 | uses "Standings" | string in the body |
| 0x7000cf71dc | 0x114 | 1 | copies name with strncpy then calls f_700089dea0/f_700085c454 | body read (batch 105) |
| 0x7000cf7580 | 0x558 | 0 | appends to a name buffer with strlen/strcat over 373 ops | body read (batch 105) |
| 0x7000cf7ad8 | 0x48 | 0 | uses "PlayerCardPrevPlayer" | string in the body |
| 0x7000cf7c30 | 0x1bc | 1 | uses "IS_LEAGUE_STATS" | string in the body |
| 0x7000cf7e58 | 0xc4 | 0 | uses "StatView Pool" | string in the body |
| 0x7000cf8bd0 | 0x1e4 | 1 | sorts rows with qsort and builds the list via f_7000cf83b0 | body read (batch 105) |
| 0x7000cf8db4 | 0x24 | 0 | destructor: calls f_70007e10f0 then tail f_70005b19d0 free | body read (batch 105) |
| 0x7000cf8dd8 | 0xc | 0 | uses "Statistics" | string in the body |
| 0x7000cf8f60 | 0x1d4 | 1 | uses "PLAYER_STAT" | string in the body |
| 0x7000cf9134 | 0x1f8 | 1 | copies source record with strncpy after f_7000df0e34 setup | body read (batch 105) |
| 0x7000cf9d68 | 0x380 | 1 | virtual init: builds object via f_7000df0e34 and copies text with strncpy | body read (batch 106) |
| 0x7000cfa0e8 | 0x50 | 2 | constructor: stores vtable at +0x0 and memsets 0x231 bytes | body read (batch 106) |
| 0x7000cfa13c | 0x24 | 0 | destructor: calls f_7000cfa138 then frees object | body read (batch 106) |
| 0x7000cfa160 | 0x2b0 | 0 | uses "Unable to allocate m_pppViewData[i][j]!" | string in the body |
| 0x7000cfa410 | 0x750 | 1 | uses "ne Angle (%d) " | string in the body |
| 0x7000cfacdc | 0x2c | 1 | uses "EMPTY" | string in the body |
| 0x7000cfad08 | 0x4b4 | 1 | uses "EMPTY" | string in the body |
| 0x7000cfb1bc | 0x4b4 | 1 | uses "EMPTY" | string in the body |
| 0x7000cfb670 | 0xc | 0 | uses "TeamRankings" | string in the body |
| 0x7000cfbb98 | 0x128 | 0 | strcmp against string at +0x31c then calls f_7000d02640 | body read (batch 106) |
| 0x7000cfbcc0 | 0x2e0 | 0 | uses "No players" | string in the body |
| 0x7000cfbfa0 | 0x39c | 0 | uses "No players" | string in the body |
| 0x7000cfc33c | 0xb4 | 0 | strcmp at +0x31c then formats label via f_7000d04140 | body read (batch 106) |
| 0x7000cfc3f0 | 0x318 | 0 | uses "No players" | string in the body |
| 0x7000cfc708 | 0x108 | 0 | guards byte +0xad, memsets buffer, builds EMPTY label | body read (batch 106) |
| 0x7000cfc810 | 0x354 | 0 | uses "No players" | string in the body |
| 0x7000cfcb80 | 0x174 | 0 | uses "No players" | string in the body |
| 0x7000cfccf4 | 0x16c | 0 | uses "No players" | string in the body |
| 0x7000cfce60 | 0x294 | 0 | parses string arg with atoi and memmoves a token | body read (batch 106) |
| 0x7000cfd0f4 | 0xa0 | 1 | checks f_70006ef4a0 then emits No players message | body read (batch 106) |
| 0x7000cfd194 | 0x248 | 0 | parses string argument with atoi and memmoves a token | body read (batch 106) |
| 0x7000cfd3dc | 0xf4 | 1 | guards +0xad and formats EMPTY label for empty list | body read (batch 106) |
| 0x7000cfd4d0 | 0x144 | 0 | uses "Are you sure you wish to decline this trade from the %1?" | string in the body |
| 0x7000cfd614 | 0x2c8 | 0 | uses "Trade[%d].OfferedPlayer[%d].database_index" | string in the body |
| 0x7000cfd8f0 | 0x310 | 0 | uses "Trade[%d].prop_org" | string in the body |
| 0x7000cfdc00 | 0x488 | 0 | uses "Trade[%d].prop_org" | string in the body |
| 0x7000cfe0b0 | 0x44 | 0 | atoi of string parameter, 0 when absent | body read (batch 106) |
| 0x7000cfe0f4 | 0xcc | 0 | uses "Trade.vcount" | string in the body |
| 0x7000cfe1c0 | 0x24c | 0 | uses "Trade[%d].prop_org" | string in the body |
| 0x7000cfe40c | 0xa4 | 0 | trade screen: formats %.2fM and reads total_trade_suggestions | body read (batch 106) |
| 0x7000cfe4b0 | 0x1f0 | 0 | uses "^c%d^" | string in the body |
| 0x7000cfe6a0 | 0x1c8 | 0 | uses "^c%d^" | string in the body |
| 0x7000cfe868 | 0x1c | 0 | invokes menu action TradeDetails_Exit with argument 2 | body read (batch 106) |
| 0x7000cfe8e0 | 0x250 | 0 | uses "^c%d^" | string in the body |
| 0x7000cfeb30 | 0x120 | 0 | uses "Trade[%d].OfferedPlayer[%d].database_index" | string in the body |
| 0x7000cfec50 | 0x3a0 | 1 | clears 0x200-byte buffer and rebuilds list from +0x4c | body read (batch 106) |
| 0x7000cfeff0 | 0x35c | 1 | clears 0x200-byte buffer, rebuilds list from +0x4c | body read (batch 106) |
| 0x7000cffca0 | 0x1f0 | 5 | uses "^c%d^" | string in the body |
| 0x7000cffe90 | 0x23c | 11 | sorts and rebuilds player list using qsort | body read (batch 106) |

</details>
<details>
<summary>0x7000d00000 – 0x7000d3ffff · 167 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000d000cc | 0x484 | 1 | uses "TradeDetails_Exit" | string in the body |
| 0x7000d00550 | 0x440 | 13 | uses "%.2fM" | string in the body |
| 0x7000d00990 | 0x370 | 2 | uses "^c%d^" | string in the body |
| 0x7000d00d10 | 0x6f4 | 1 | uses "POS_SEEKING_TAB" | string in the body |
| 0x7000d01404 | 0x123c | 0 | uses "Trade[%d].trade_budget_delta" | string in the body |
| 0x7000d02710 | 0x1c0 | 7 | appends label with strcat then calls UI helpers f_70007807a4 and f_7000780878 | body read (batch 106) |
| 0x7000d028d0 | 0x400 | 2 | uses "No players" | string in the body |
| 0x7000d02cd0 | 0x130 | 4 | uses "MakeTradeScroller_OtherGuy" | string in the body |
| 0x7000d02e00 | 0x460 | 4 | uses "Trade[%d].OfferedPlayer[%d].database_index" | string in the body |
| 0x7000d03260 | 0x640 | 4 | uses "offering_available_budget" | string in the body |
| 0x7000d038a0 | 0x12c | 1 | TransactionHandbook page constructor reading +0x30000 region and +0xdb8 | body read (batch 106) |
| 0x7000d039cc | 0x94 | 0 | virtual activate: allocates via operator new and shows No players | body read (batch 106) |
| 0x7000d03a60 | 0x2e4 | 4 | uses "No players" | string in the body |
| 0x7000d03d44 | 0xcc | 0 | uses "TRADES" | string in the body |
| 0x7000d03e10 | 0x330 | 3 | uses "^c%d^" | string in the body |
| 0x7000d04140 | 0x6b0 | 1 | uses "^c%d^" | string in the body |
| 0x7000d047f0 | 0x890 | 4 | uses "offering_total_salary" | string in the body |
| 0x7000d05080 | 0x77c | 3 | uses "total_trade_suggestions" | string in the body |
| 0x7000d057fc | 0x24 | 0 | destructor: calls f_70007e10f0 then frees object | body read (batch 106) |
| 0x7000d05820 | 0xc | 0 | uses "MakeTrade" | string in the body |
| 0x7000d059d0 | 0x2f0 | 1 | uses "HAS_INTERESTED_TEAM" | string in the body |
| 0x7000d05cc4 | 0xbc | 1 | uses " - %s" | string in the body |
| 0x7000d05d80 | 0x148 | 0 | case-insensitive compare of argument against string at +0x896 | body read (batch 106) |
| 0x7000d05ec8 | 0x114 | 0 | uses " - %s" | string in the body |
| 0x7000d063e0 | 0x48 | 1 | constructor: stores base vtable and memsets 0x141 bytes at +0x28ac | body read (batch 106) |
| 0x7000d06428 | 0x24 | 0 | destructor: calls f_7000d05cc0 then frees object | body read (batch 106) |
| 0x7000d064b0 | 0x950 | 1 | uses "players_on_trade_block" | string in the body |
| 0x7000d06e00 | 0x144 | 4 | uses "UTB_AllReset" | string in the body |
| 0x7000d06f44 | 0x188 | 1 | formats %d%s label after AMATEUR_DRAFT lookup | body read (batch 106) |
| 0x7000d0726c | 0xc8 | 0 | atoi parameter then updates selection via f_7000ab13a8 | body read (batch 106) |
| 0x7000d07334 | 0x94 | 0 | atoi parameter then rebuilds list via f_7000d07fd0 | body read (batch 106) |
| 0x7000d075bc | 0xa8 | 0 | uses "PlayerCardPrevPlayer" | string in the body |
| 0x7000d07688 | 0xd8 | 0 | builds %s %d label from +0x3098 record | body read (batch 106) |
| 0x7000d07760 | 0x68c | 0 | uses "%s %s" | string in the body |
| 0x7000d07e5c | 0x24 | 0 | destructor: calls f_7000d05cc0 then frees object | body read (batch 106) |
| 0x7000d084c0 | 0x270 | 2 | clears +0x3080 and reinitialises 0x28b0 buffer | body read (batch 106) |
| 0x7000d08730 | 0x50 | 0 | virtual teardown: frees +0x3098 buffer and zeroes +0x3080 | body read (batch 106) |
| 0x7000d08780 | 0x110 | 1 | formats and strcat-appends text into a buffer | body read (batch 106) |
| 0x7000d089e8 | 0xc | 0 | uses "UpdateTradingBlock" | string in the body |
| 0x7000d08a18 | 0xc | 0 | uses "ViewTradingBlock" | string in the body |
| 0x7000d08d24 | 0xa0 | 0 | parses index with atoi then sets selection via f_7000cf43ac | body read (batch 106) |
| 0x7000d08dc4 | 0x9c | 0 | parses index with atoi then refreshes via f_7000d09880 | body read (batch 106) |
| 0x7000d08e70 | 0x134 | 1 | uses "NUM_TRANSACTIONS" | string in the body |
| 0x7000d091b0 | 0x63c | 3 | uses "TransactionsDescriptionStr" | string in the body |
| 0x7000d09858 | 0x28 | 0 | destructor: calls f_7000d09854 then frees object | body read (batch 106) |
| 0x7000d09b5c | 0xc | 0 | uses "CompletedTransactions" | string in the body |
| 0x7000d09cbc | 0x34 | 0 | opens PlayerCard for object 0xd06 via f_70004d76d0 | body read (batch 106) |
| 0x7000d09fe8 | 0x8c | 0 | uses "COLLEGE" | string in the body |
| 0x7000d0a1dc | 0x4c | 0 | uses "PACKAGE_SHOW" | string in the body |
| 0x7000d0a570 | 0x4b4 | 1 | uses "NUM_AVAILABLE_BOOST_ATTRIBUTES" | string in the body |
| 0x7000d0aa24 | 0x5c | 0 | saves inventory: logs SaveUserInventory START and walks +0x16cf0 | body read (batch 106) |
| 0x7000d0aa80 | 0x2a0 | 0 | uses "missions_progress" | string in the body |
| 0x7000d0ad20 | 0x824 | 0 | uses "is_care_package" | string in the body |
| 0x7000d0b660 | 0xac | 1 | strncpy into vector at +0x16cf8 indexed by byte argument | body read (batch 106) |
| 0x7000d0b70c | 0x60 | 1 | copies x2 bytes into vector element at +0x16cf8 | body read (batch 106) |
| 0x7000d0b8b0 | 0x50 | 0 | virtual destructor freeing vector at +0x16cf8, sets vtable | body read (batch 106) |
| 0x7000d0b900 | 0xc | 0 | uses "RttSHomeMain" | string in the body |
| 0x7000d0bef0 | 0xfc | 1 | uses "SPAN_START" | string in the body |
| 0x7000d0c2a0 | 0x304 | 1 | fills object from 0xd06 lookup at +0x760 with strncpy | body read (batch 106) |
| 0x7000d0c5a4 | 0x24 | 0 | destructor: calls f_70007e10f0 then frees object | body read (batch 106) |
| 0x7000d0c5c8 | 0xc | 0 | uses "RetirementMain" | string in the body |
| 0x7000d0c8a0 | 0x88 | 1 | uses "FIELD_TEXTURE_TAB" | string in the body |
| 0x7000d0cae4 | 0x24 | 0 | destructor: calls f_7000d0cae0 then frees object | body read (batch 106) |
| 0x7000d0ccd8 | 0xc | 0 | uses "TeamSelect_Career" | string in the body |
| 0x7000d0ce70 | 0x39c | 1 | uses "NEGOT_OPTION_STR_TAB" | string in the body |
| 0x7000d0d20c | 0xf8 | 3 | formats a value with snprintf and std::to_string | body read (batch 106) |
| 0x7000d0d304 | 0x64 | 0 | clears 0x300 bytes at +0x98 then calls f_700043b308 | body read (batch 106) |
| 0x7000d0d44c | 0x50 | 0 | atoi parameter, returns 1 unless value equals 1 | body read (batch 106) |
| 0x7000d0d808 | 0x3c | 1 | constructor: sets vtable from +0xf98 and memsets 0x300 | body read (batch 106) |
| 0x7000d0de30 | 0x608 | 0 | uses "%d-%d" | string in the body |
| 0x7000d0e438 | 0x78 | 0 | converts +0x1c8 value into %d.%d string via f_7000d0edec | body read (batch 106) |
| 0x7000d0e4b0 | 0xac | 0 | checks mode 0x13 equals 4 then formats %d.%d string | body read (batch 106) |
| 0x7000d0ecd4 | 0x98 | 1 | constructor: clears +0x1b8, initialises and formats a string | body read (batch 106) |
| 0x7000d0ed6c | 0x80 | 0 | uses "ContractSigning_ShowSigExit" | string in the body |
| 0x7000d0edec | 0x138 | 7 | uses "%d.%d" | string in the body |
| 0x7000d0ef24 | 0x24 | 0 | destructor: calls f_70007e10f0 then frees object | body read (batch 106) |
| 0x7000d0ef48 | 0xc | 0 | uses "ContractOffers" | string in the body |
| 0x7000d0ef7c | 0x24 | 0 | destructor: calls f_70007e10f0 then frees object | body read (batch 106) |
| 0x7000d0efa0 | 0xc | 0 | uses "ContractSigning" | string in the body |
| 0x7000d0f250 | 0x2910 | 1 | large list builder allocating entries with operator new | body read (batch 106) |
| 0x7000d11b80 | 0x2d4 | 1 | uses "CS_STAT_HEADER" | string in the body |
| 0x7000d12140 | 0x6d8 | 1 | parses and validates a key with strcmp and f_70008bb200 | body read (batch 106) |
| 0x7000d128b8 | 0x98 | 1 | constructor: allocates 0xa6a-byte buffer and stores at +0xb4c | body read (batch 106) |
| 0x7000d12950 | 0x80 | 1 | destructor-like teardown freeing member and calling f_70007e10f0 | body read (batch 106) |
| 0x7000d129d0 | 0x24 | 0 | destroying destructor: calls f_7000d12950 then frees | body read (batch 106) |
| 0x7000d13b60 | 0x7f8 | 2 | rebuilds string list from +0x9a8 using strncpy and EMPTY | body read (batch 106) |
| 0x7000d1435c | 0xc | 0 | uses "LockerRoom" | string in the body |
| 0x7000d1438c | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000d143a0 | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000d144e4 | 0x78 | 1 | creates helper object for +0x610 slot via operator new | body read (batch 106) |
| 0x7000d14594 | 0x30 | 1 | constructor setting vtable via f_70004ef294 (Help) | body read (batch 106) |
| 0x7000d145c8 | 0x28 | 0 | destructor: calls f_7000d145c4 then frees object | body read (batch 106) |
| 0x7000d145f0 | 0xcac | 0 | uses "TEAMSELECT_CONTROLLER_NSW" | string in the body |
| 0x7000d15448 | 0x60 | 1 | uses "SimCrowdSound" | string in the body |
| 0x7000d155fc | 0x1cc | 0 | uses "Audio\STADIUMSFX.MRK" | string in the body |
| 0x7000d157c8 | 0x14 | 0 | uses "MLBAudio" | string in the body |
| 0x7000d157dc | 0x40 | 0 | uses "MLBAudio" | string in the body |
| 0x7000d159d8 | 0xe4 | 0 | handles codes 0xb1 and 0xb2 for manual fade | body read (batch 106) |
| 0x7000d15abc | 0x84 | 0 | handles request type 2 at +0x4, logs manual fade | body read (batch 106) |
| 0x7000d15b40 | 0x84 | 0 | handles type 6 at +0x0: issues manual stop | body read (batch 106) |
| 0x7000d15bc4 | 0x17c | 0 | handles event 0x10e and logs fade transition | body read (batch 106) |
| 0x7000d15d40 | 0x314 | 0 | uses "YellsFirstIDs" | string in the body |
| 0x7000d16058 | 0x108 | 1 | uses "Audio\CROWD_REACTIONS.mrk" | string in the body |
| 0x7000d164f8 | 0x34 | 1 | allocates 0x790-byte object and stores it at +0x618 | body read (batch 106) |
| 0x7000d1652c | 0x3c | 1 | frees the object at +0x618 after calling f_7000d168a8 | body read (batch 106) |
| 0x7000d16640 | 0x268 | 2 | constructor: zeroes 0x780 bytes and clears +0x780 and +0x784 | body read (batch 106) |
| 0x7000d1acfc | 0x1c0 | 1 | uses "CustomCams_%d.cam" | string in the body |
| 0x7000d1aebc | 0x27c | 1 | uses "CustomCams_%d.cam" | string in the body |
| 0x7000d1b138 | 0x104 | 1 | uses "Custom %d" | string in the body |
| 0x7000d1b23c | 0x2a4 | 3 | uses "Pitcher Center" | string in the body |
| 0x7000d1b51c | 0x354 | 3 | allocates sub-object with operator new, zeroes +0xc4 and +0xcc | body read (batch 106) |
| 0x7000d1b8d8 | 0x22c | 4 | destructor: frees members at +0x78 and +0x28 | body read (batch 106) |
| 0x7000d1bb04 | 0x24 | 0 | destroying destructor: calls f_7000d1b8d8 then frees | body read (batch 106) |
| 0x7000d1bb28 | 0x2b4 | 2 | virtual reset: resets f_7001671588 handle and zeroes counters | body read (batch 106) |
| 0x7000d1bf44 | 0x290 | 0 | compares event range then logs working ring | body read (batch 106) |
| 0x7000d1c3ac | 0xb4 | 1 | virtual update: resets pitch state and logs no pitches thrown | body read (batch 106) |
| 0x7000d1d610 | 0x2ac | 1 | memsets 0x11c bytes at +0xa90 to 0xff, clears +0x94/+0xb8 | body read (batch 107) |
| 0x7000d1f938 | 0x60 | 3 | guards the +0x1169 flag then calls f_7000a166f0 (reward_item_id) | body read (batch 107) |
| 0x7000d21114 | 0xc4 | 7 | uses "rarity_id" | string in the body |
| 0x7000d211d8 | 0x150 | 7 | uses "rarity_id" | string in the body |
| 0x7000d21430 | 0x768 | 1 | uses "attribute_category_secondary" | string in the body |
| 0x7000d22030 | 0x604 | 0 | uses "attribute_category_secondary" | string in the body |
| 0x7000d22690 | 0x340 | 1 | uses "texture_name" | string in the body |
| 0x7000d22ad0 | 0x214 | 0 | uses "bonus_%d_short_name" | string in the body |
| 0x7000d22da0 | 0x3c8 | 1 | uses "active_runner_situation" | string in the body |
| 0x7000d23330 | 0x29c | 0 | uses "attribute_%d_short_name" | string in the body |
| 0x7000d23774 | 0x444 | 1 | uses "servoy_equipment_id" | string in the body |
| 0x7000d23c90 | 0xd8 | 1 | builds a basic_string from a name-table entry via strlen/memmove | body read (batch 107) |
| 0x7000d23eb0 | 0x414 | 0 | uses "attribute_%d_short_name" | string in the body |
| 0x7000d2443c | 0x15c | 1 | uses "sub_texture_name" | string in the body |
| 0x7000d24688 | 0xdc | 0 | uses "sub_texture_name" | string in the body |
| 0x7000d24764 | 0x8c | 1 | uses "short_name" | string in the body |
| 0x7000d24afc | 0x228 | 1 | uses "SaveItemTemplates START" | string in the body |
| 0x7000d24d24 | 0x2ec | 5 | uses "SaveUserInventory START" | string in the body |
| 0x7000d25010 | 0x380 | 2 | uses "quantity" | string in the body |
| 0x7000d25780 | 0xf0 | 22 | uses "INV_ANON" | string in the body |
| 0x7000d259bc | 0x2e8 | 1 | parses inventory JSON via f_7000d25f90, logs the parse-failure string | body read (batch 107) |
| 0x7000d25ca4 | 0x2e8 | 1 | parses quantity/items JSON via f_7000d25010, logs parse failure | body read (batch 107) |
| 0x7000d25f90 | 0xf14 | 1 | uses "partnership_bonuses" | string in the body |
| 0x7000d26f40 | 0x150 | 2 | looks up an id in vector +0xe0 with wmemchr, throws on miss | body read (batch 107) |
| 0x7000d2a1c0 | 0x140 | 6 | copies a string element (inline or heap) and calls f_7000d2a300 | body read (batch 107) |
| 0x7000d2a4b0 | 0x168 | 1 | builds a sorted vector copy via f_7000d2a618 then f_7000d2a62c | body read (batch 107) |
| 0x7000d2a618 | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000d2a62c | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000d2a68c | 0x114 | 1 | uses "texture_name" | string in the body |
| 0x7000d2a850 | 0xb4 | 0 | uses "texture_name" | string in the body |
| 0x7000d2a904 | 0x5c | 1 | builds descriptor from +0x258 for supported_archetypes, calls f_70008e5760 | body read (batch 107) |
| 0x7000d2a960 | 0x3b8 | 1 | uses "supported_archetypes" | string in the body |
| 0x7000d2adec | 0x6c | 0 | uses "texture_name" | string in the body |
| 0x7000d2af9c | 0x7c | 0 | uses "$(PLATFORM)/PRESENTATION/DialogSceneGame.dsd" | string in the body |
| 0x7000d2b7a4 | 0x4c | 1 | checks menu byte +0x170 then calls f_70004cc400 (Exit) | body read (batch 107) |
| 0x7000d2bb90 | 0x904 | 0 | uses "RTTSQuestStart" | string in the body |
| 0x7000d2c494 | 0x30 | 1 | calls f_7000db6afc then f_7000db6e54 (Exit) when true | body read (batch 107) |
| 0x7000d2cc60 | 0x144 | 0 | uses "FOCUS" | string in the body |
| 0x7000d323ac | 0x34 | 0 | allocates a 0x2a8b0-byte object and constructs ARHomeColorSecondary | body read (batch 107) |
| 0x7000d32490 | 0x1d0 | 1 | builds an upper-case crowd-body path and allocates aligned memory | body read (batch 107) |
| 0x7000d32660 | 0x2e0 | 3 | frees and rebuilds objects at +0xd08 using the memory-pool init | body read (batch 107) |
| 0x7000d32940 | 0xa78 | 2 | uses "$(PLATFORM)/Stadiums/Common/Crowd/Bodies/femaleHandAnim" | string in the body |
| 0x7000d33d14 | 0x37c | 2 | uses "ARHomeColorSecondary" | string in the body |
| 0x7000d34410 | 0x210 | 0 | uses "$(PLATFORM)/stadiums/common/Scoreboard.scr" | string in the body |
| 0x7000d34620 | 0x730 | 0 | uses "SCwd%d" | string in the body |
| 0x7000d39600 | 0x1c4 | 0 | uses "StandardMale/BodyMeta_StandardMale_LowLod" | string in the body |
| 0x7000d397c4 | 0x774 | 0 | uses "StandardMale/BodyMeta_StandardMale_LowLod" | string in the body |
| 0x7000d3d0c0 | 0x2b4 | 0 | uses "Home_Secondary_Basecolor" | string in the body |
| 0x7000d3f000 | 0x65c | 1 | uses "GameSceneBase Pool" | string in the body |
| 0x7000d3f8e8 | 0x260 | 1 | uses "LHCM%d" | string in the body |
| 0x7000d3fe18 | 0x14 | 9 | uses "basic_string" | string in the body |

</details>
<details>
<summary>0x7000d40000 – 0x7000d7ffff · 96 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000d47cd0 | 0x44 | 2 | logs HInning then stores +0x20 and calls f_7001824c18 | body read (batch 108) |
| 0x7000d493a0 | 0x394 | 4 | logs Score: %d to %d then 193-op state update | body read (batch 108) |
| 0x7000d4bc18 | 0xb0 | 1 | advances inning counter +0x20 then logs HInning | body read (batch 108) |
| 0x7000d4ccac | 0xa0 | 3 | uses "GameSystem" | string in the body |
| 0x7000d4cd74 | 0x2fc | 1 | logs Full load time then calls the LoadingScreens_IG loader | body read (batch 108) |
| 0x7000d4d070 | 0x18 | 1 | hid setup: SetSupportedNpadStyleSet(0) after f_7000007b10 | body read (batch 108) |
| 0x7000d4d2ec | 0x80 | 0 | uses "GAME_%s_%s" | string in the body |
| 0x7000d4d540 | 0x5cc | 0 | uses "options" | string in the body |
| 0x7000d4db50 | 0x14c | 0 | initialises thread pools via TLS g_currentMemoryPool/g_currentGraphicsPool | body read (batch 108) |
| 0x7000d4e0ac | 0x1e8 | 0 | uses "Init Game UI Thread" | string in the body |
| 0x7000d4e560 | 0x3f0 | 1 | uses "Kinematics::LoadAnimBin (%p)" | string in the body |
| 0x7000d4e950 | 0xfc | 1 | loads home umpire index array via Kinematics::CreateLoadHomeUmpIndexArrayAnd | body read (batch 108) |
| 0x7000d4ee20 | 0x674 | 0 | uses "main" | string in the body |
| 0x7000d4fb9c | 0xb0 | 0 | uses "RightCamera (eyestereo)" | string in the body |
| 0x7000d50030 | 0x3bc | 1 | uses "PAD %d: " | string in the body |
| 0x7000d503ec | 0x53c | 1 | uses "(Swing/Bunt/Contact/Foul/Etc Widget On)" | string in the body |
| 0x7000d50dac | 0x44 | 21 | starts SPFX Dissolve effect, passing 0x3c/0x2d/0x1e | body read (batch 108) |
| 0x7000d50df0 | 0xa4 | 16 | spawns SPFX Fade with seven forwarded arguments | body read (batch 108) |
| 0x7000d51280 | 0x44 | 1 | duplicates a string (max 0x3f chars) into +0xe08 | body read (batch 108) |
| 0x7000d512c4 | 0x44 | 1 | duplicates a string into +0xe10 with the same 0x3f clamp | body read (batch 108) |
| 0x7000d51850 | 0x1c0 | 0 | uses "GameSystem" | string in the body |
| 0x7000d51a6c | 0x1fc | 1 | reads get_LiveGameStats and calls f_700184aca0 | body read (batch 108) |
| 0x7000d51c68 | 0x1b4 | 1 | handler calling get_LiveGameStats twice, then f_700184aca0 | body read (batch 108) |
| 0x7000d51ec0 | 0x240 | 0 | reads away_pitcher_num and live stats, calls f_7001830398 | body read (batch 108) |
| 0x7000d542ec | 0xc8 | 31 | calls SetView then writes the +0xb80 slot | body read (batch 108) |
| 0x7000d543e0 | 0x6ac | 9 | uses "5!!!!!!!!!!!!!!!!!!!!!!" | string in the body |
| 0x7000d54be0 | 0x88 | 3 | allocates 0x3ae0 bytes and constructs Camera via f_7000d55fe8 | body read (batch 108) |
| 0x7000d55364 | 0x324 | 2 | uses "phnet" | string in the body |
| 0x7000d55cd0 | 0x138 | 1 | uses "Warning! No camera was found that matched constraints for this situati" | string in the body |
| 0x7000d55e08 | 0x18 | 4 | forwards camera lookup to f_7000d55cd0, the no-camera warning | body read (batch 108) |
| 0x7000d55fe8 | 0xbc | 1 | uses "Camera" | string in the body |
| 0x7000d65434 | 0xc8 | 1 | uses "phnet" | string in the body |
| 0x7000d6c784 | 0x164 | 2 | turns replay off: clears +0x520 and calls ReplayOff helper | body read (batch 109) |
| 0x7000d6cbe0 | 0xe0 | 1 | if replay active, calls f_7000d73750 and the ReplayOn helper | body read (batch 109) |
| 0x7000d6ccc0 | 0x104 | 4 | replay-off path calling ReplayOff then f_7000d6c8e8 | body read (batch 109) |
| 0x7000d6cdc4 | 0xcc | 2 | single-shot replay on: calls ReplayOn and rebuilds rows | body read (batch 109) |
| 0x7000d6d660 | 0x1a8 | 1 | uses "Inning(%d) %d Outs %d Balls, %d Strikes" | string in the body |
| 0x7000d6daa4 | 0x140 | 1 | uses "prepitch rands not loaded" | string in the body |
| 0x7000d71800 | 0x19c | 2 | allocator init: warns if already initialised, news an arena | body read (batch 109) |
| 0x7000d7199c | 0x104 | 3 | thread-safe lazy init using __cxa_guard_acquire and guard release | body read (batch 109) |
| 0x7000d71ea0 | 0x830 | 3 | uses "%s/ReplayD%d.bin" | string in the body |
| 0x7000d73030 | 0x90 | 3 | uses "ERROR: Replay Vault could NOT find a valid entry %d Catalog size %d! " | string in the body |
| 0x7000d730c0 | 0x6c | 20 | uses "ERROR: Replay Vault could NOT find a valid entry %d Catalog size %d! " | string in the body |
| 0x7000d7312c | 0x3b8 | 2 | uses "%s/ReplayD%d.bin" | string in the body |
| 0x7000d73810 | 0x130 | 3 | uses "ERROR: Replay Vault could NOT find a valid entry %d Catalog size %d! " | string in the body |
| 0x7000d73940 | 0x84 | 3 | uses "ERROR: Replay Vault could NOT find a valid entry %d Catalog size %d! " | string in the body |
| 0x7000d73a90 | 0x160 | 1 | uses "ERROR: Replay Vault could NOT find a valid entry %d Catalog size %d! " | string in the body |
| 0x7000d73d24 | 0xc | 0 | uses "ReplayVault" | string in the body |
| 0x7000d73d90 | 0x1f8 | 2 | uses "none" | string in the body |
| 0x7000d74844 | 0x14 | 12 | stores state at +0x1c and +0x24 then logs the flow exit | body read (batch 110) |
| 0x7000d74858 | 0xc8 | 4 | uses "FLOW STATE EXIT: %s " | string in the body |
| 0x7000d74964 | 0x64 | 1 | lazily creates the object cached at +0xb80 with MemAlign | body read (batch 110) |
| 0x7000d74a38 | 0x48 | 1 | lazily allocates the singleton cached at +0xb78 | body read (batch 110) |
| 0x7000d74c6c | 0x1e0 | 1 | uses "ROAD TO THE SHOW" | string in the body |
| 0x7000d7543c | 0x4c4 | 4 | uses "New_Save_Name" | string in the body |
| 0x7000d75cbc | 0x42c | 3 | uses "New_Save_File" | string in the body |
| 0x7000d76790 | 0x2bc | 4 | uses "&elg" | string in the body |
| 0x7000d76b4c | 0x394 | 4 | builds LE%s file names and fills the save buffer via +0xd8 | body read (batch 110) |
| 0x7000d77904 | 0x44 | 2 | snprintfs the formatted name into +0x24, returns 1 | body read (batch 110) |
| 0x7000d779c4 | 0x184 | 1 | decodes image bytes through libwebp into the target buffer | body read (batch 110) |
| 0x7000d77b48 | 0x200 | 1 | libwebp code | strings name the library |
| 0x7000d77d58 | 0xc | 0 | uses "SaveDataPoolClient" | string in the body |
| 0x7000d77d64 | 0xa0 | 7 | inserts new nodes into the list at +0x7e8 via operator new | body read (batch 110) |
| 0x7000d77e04 | 0x3c | 0 | returns the free space of the mount at +0x800 | body read (batch 110) |
| 0x7000d7813c | 0x64 | 1 | unmounts the nn::fs volume when the flag at +0xc is set | body read (batch 110) |
| 0x7000d781a0 | 0x270 | 0 | uses "%s:/" | string in the body |
| 0x7000d78410 | 0x260 | 0 | uses "%s:/%s" | string in the body |
| 0x7000d78890 | 0x420 | 0 | uses "%s/%s%03d" | string in the body |
| 0x7000d78cb0 | 0x3a0 | 0 | uses "%s/%s%03d" | string in the body |
| 0x7000d79050 | 0x100 | 1 | opens or creates a file and moves its bytes through nn::fs | body read (batch 110) |
| 0x7000d79150 | 0x680 | 0 | uses "%s/%s" | string in the body |
| 0x7000d797d0 | 0xc8 | 0 | uses "%s:/%s" | string in the body |
| 0x7000d798a0 | 0x130 | 0 | formats a path with snprintf under a one-time initialiser guard | body read (batch 110) |
| 0x7000d79a08 | 0x44 | 0 | snprintfs the formatted string when the argument is non-null, returns 1 | body read (batch 110) |
| 0x7000d7a8b8 | 0x130 | 1 | sorts and copies save entries into the buffer at +0x1fe08 | body read (batch 110) |
| 0x7000d7aa24 | 0x9cc | 1 | uses "%s%016X" | string in the body |
| 0x7000d7b4b4 | 0x1ec | 0 | builds the directory listing string with snprintf under a static guard | body read (batch 110) |
| 0x7000d7b6a0 | 0x6f0 | 1 | uses "%s//%s" | string in the body |
| 0x7000d7bd90 | 0x630 | 0 | uses "%s/%s%03d" | string in the body |
| 0x7000d7c3c0 | 0x2c0 | 0 | uses "%s/%s%03d" | string in the body |
| 0x7000d7c680 | 0x180 | 0 | uses "%s/%s" | string in the body |
| 0x7000d7c800 | 0x280 | 2 | resolves a path against the mount table using strncmp | body read (batch 110) |
| 0x7000d7ca80 | 0x700 | 1 | uses "savedata/%s" | string in the body |
| 0x7000d7d180 | 0x1fc | 1 | builds a savedata/%s path and opens the save container | body read (batch 110) |
| 0x7000d7d37c | 0x1d8 | 0 | uses "%s/%s" | string in the body |
| 0x7000d7d74c | 0xc0 | 1 | uses "SaveServiceUIScreenLock" | string in the body |
| 0x7000d7d9e0 | 0x2c8 | 0 | zeroes the 0x7f8-byte save object and runs the New_Save_File sequence | body read (batch 110) |
| 0x7000d7e2d4 | 0x18 | 0 | formats the %s%016X key then yields the thread | body read (batch 110) |
| 0x7000d7e7a0 | 0xc8 | 4 | returns early without +0x48, else reads archive version 1.2.12 | body read (batch 110) |
| 0x7000d7ea44 | 0x220 | 2 | loads the D_CSTM_SETTINGS custom settings archive and LE%s names | body read (batch 110) |
| 0x7000d7ed40 | 0x44 | 0 | snprintfs the formatted string into the given buffer, returns 1 | body read (batch 110) |
| 0x7000d7ee30 | 0x3f0 | 0 | libwebp code | strings name the library |
| 0x7000d7f220 | 0x17c | 0 | handles command 1 by memmoving one element out of the array | body read (batch 110) |
| 0x7000d7f39c | 0x1b8 | 0 | libwebp code | strings name the library |
| 0x7000d7f554 | 0x1c4 | 1 | libwebp code | strings name the library |
| 0x7000d7f92c | 0x74 | 0 | copies a name into the +0x68 buffer after memset | body read (batch 110) |

</details>
<details>
<summary>0x7000d80000 – 0x7000dbffff · 207 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000d81d4c | 0x50 | 1 | allocates a 0x148-byte object and stores it at +0x228 | body read (batch 110) |
| 0x7000d81de8 | 0x34 | 1 | allocates a 0x168-byte array and stores count 10 at +0x4 | body read (batch 110) |
| 0x7000d83eb0 | 0x1f0 | 6 | uses "ATT_SCREEN: No more pitchers left. " | string in the body |
| 0x7000d874ec | 0x78 | 2 | lazily creates the help overlay cached at +0xb70 | body read (batch 110) |
| 0x7000d8759c | 0x30 | 1 | constructs the Help object whose vtable comes from +0xcb0 | body read (batch 110) |
| 0x7000d87600 | 0x1c0 | 0 | uses "SUBSTITUTION_ManagerMode" | string in the body |
| 0x7000d87944 | 0x144 | 1 | uses "ui\hrderby" | string in the body |
| 0x7000d87a88 | 0x208 | 1 | uses "Texture" | string in the body |
| 0x7000d87c90 | 0x5c8 | 3 | uses "SubMenu Selection Box 2" | string in the body |
| 0x7000d882a0 | 0x390 | 1 | uses "Texture" | string in the body |
| 0x7000d8aad0 | 0xc8 | 0 | uses "CAMERA_EDITOR" | string in the body |
| 0x7000d8b138 | 0x99c | 0 | uses "PM_Main_Alternate" | string in the body |
| 0x7000d8cd94 | 0x38 | 1 | formats '%d-%d' into buffer at +0x13b2, size 0x100 | body read (batch 111) |
| 0x7000d930c0 | 0x120 | 1 | vector-like insert using operator new, frees old storage | body read (batch 111) |
| 0x7000d93410 | 0x20 | 1 | uses "vector" | string in the body |
| 0x7000d93600 | 0x118 | 1 | uses "TARGET_PROMPT_TAB" | string in the body |
| 0x7000d93d80 | 0x228 | 0 | builds ACT_PITCH_FILL_%d action, resets +0x18 and +0x88 | body read (batch 111) |
| 0x7000d944b0 | 0x28 | 0 | uses "ACT_EXIT" | string in the body |
| 0x7000d94558 | 0x110 | 2 | uses "ACT_PITCH_FILL_%d" | string in the body |
| 0x7000d94668 | 0x1e0 | 2 | uses "ACT_UPDATE" | string in the body |
| 0x7000d94864 | 0x38 | 1 | uses "HookSlide" | string in the body |
| 0x7000d9489c | 0x218 | 2 | computes angle with cosf over pitch data at +0x720 | body read (batch 111) |
| 0x7000d94dc0 | 0x154 | 1 | uses "ShowButtonSequence%d" | string in the body |
| 0x7000d9524c | 0x334 | 1 | uses "ThrowMeterPulse" | string in the body |
| 0x7000d95618 | 0x190 | 0 | uses "ThrowMeterFinished" | string in the body |
| 0x7000d95830 | 0xc | 0 | uses "Bullet_Time" | string in the body |
| 0x7000d958b0 | 0xe0 | 1 | uses "FIELDER_ATTRIBUTE_TOTAL" | string in the body |
| 0x7000d95de4 | 0x2c | 0 | uses "ACT_EXIT" | string in the body |
| 0x7000d96008 | 0xc | 0 | uses "Field_Analysis" | string in the body |
| 0x7000d96090 | 0x16c | 1 | uses "FIELDER_ATTRIB_ACTIVE" | string in the body |
| 0x7000d961fc | 0x31c | 0 | uses "^b63^" | string in the body |
| 0x7000d9689c | 0x28 | 0 | uses "ACT_OFF" | string in the body |
| 0x7000d968f8 | 0x3a8 | 1 | uses "PickoffRunner" | string in the body |
| 0x7000d96ca0 | 0x544 | 1 | uses "ACT_THROW_START" | string in the body |
| 0x7000d971e4 | 0xdc | 1 | uses "ACT_SWITCH_START" | string in the body |
| 0x7000d972c0 | 0x91c | 1 | uses "User_%d" | string in the body |
| 0x7000d97bdc | 0x6c | 2 | uses "PickoffRunner" | string in the body |
| 0x7000d97c48 | 0x74 | 1 | uses "ACT_CUTOFF_START" | string in the body |
| 0x7000d97cbc | 0x68 | 1 | uses "ACT_CUTOFF_END" | string in the body |
| 0x7000d97e34 | 0x310 | 0 | uses "PickoffRunner" | string in the body |
| 0x7000d9822c | 0xc | 0 | uses "Fielding" | string in the body |
| 0x7000d984b4 | 0x28 | 0 | uses "ACT_EXIT" | string in the body |
| 0x7000d984dc | 0x120 | 0 | uses "MainGroup" | string in the body |
| 0x7000d986e0 | 0x1dc | 1 | uses "ONLINE_VANITY_TEX_HOMEAWAY" | string in the body |
| 0x7000d988bc | 0x814 | 0 | uses "--offline--" | string in the body |
| 0x7000d99fe0 | 0xa8 | 0 | uses "SwingFeedback" | string in the body |
| 0x7000d9a114 | 0x54 | 0 | parses atoi argument into field +0x33c | body read (batch 111) |
| 0x7000d9a1a0 | 0x15c | 0 | uses "OnlineWait" | string in the body |
| 0x7000d9a36c | 0x20 | 0 | tail-calls atoi on the first string argument | body read (batch 111) |
| 0x7000d9a38c | 0x8c | 0 | parses atoi then calls f_7000a57d6c, clears +0x6c | body read (batch 111) |
| 0x7000d9a550 | 0x12c | 0 | assign/copy operator using operator new, strcpy and memset | body read (batch 111) |
| 0x7000d9a6d8 | 0x58 | 0 | uses "ACT_EXIT" | string in the body |
| 0x7000d9a730 | 0x34c | 0 | uses "Unhide_TopLeft" | string in the body |
| 0x7000d9ac20 | 0x250 | 1 | copies string and walks list from +0x18 setting flags | body read (batch 111) |
| 0x7000d9b008 | 0x104 | 6 | copies name with strncpy/strcpy into object at +0x780 | body read (batch 111) |
| 0x7000d9b10c | 0x110 | 1 | copies name with strncpy/strcpy into object at +0x780 | body read (batch 111) |
| 0x7000d9b21c | 0xfc | 1 | assigns name fields at +0x8 via strncpy and strcpy | body read (batch 111) |
| 0x7000d9b318 | 0x10c | 1 | assigns string fields, clears stack buffer at sp+0x208 | body read (batch 111) |
| 0x7000d9b56c | 0x18c | 2 | uses "ACT_P1_CHAT_ON" | string in the body |
| 0x7000d9b714 | 0x13c | 2 | uses "ACT_COOP_DEF_ROLESWITCH" | string in the body |
| 0x7000d9b850 | 0x68 | 1 | uses "ACT_COOP_OFF_POS_OFF" | string in the body |
| 0x7000d9b8b8 | 0x6c | 5 | uses "ACT_SHOW_BASERUNNING_MSG" | string in the body |
| 0x7000d9b924 | 0x88 | 3 | uses "ACT_SHOW_BASEFORPLAY_MSG" | string in the body |
| 0x7000d9ba48 | 0xa4 | 1 | stores id +0x33c and copies 0xff bytes to +0x134 | body read (batch 111) |
| 0x7000d9baec | 0x1c | 2 | uses "ACT_PAUSE_TIMER_EXPIRED" | string in the body |
| 0x7000d9bc80 | 0x5b0 | 0 | uses "ACT_CHALLENGE_PITCH_FAIL" | string in the body |
| 0x7000d9c414 | 0xc | 0 | uses "Icon" | string in the body |
| 0x7000d9c480 | 0x20 | 1 | uses "vector" | string in the body |
| 0x7000d9c4a0 | 0x190 | 4 | vector-like grow/copy using operator new, strcpy and f_7000d9c630 | body read (batch 111) |
| 0x7000d9c660 | 0x61c | 1 | uses "NOTIFICATION_TITLE_TAB" | string in the body |
| 0x7000d9cf00 | 0x63c | 1 | uses "werSwing" | string in the body |
| 0x7000d9d53c | 0x2f4 | 1 | uses "BE*4" | string in the body |
| 0x7000d9dba0 | 0x90 | 0 | parses atoi with negative check, compares pair at +0x20 | body read (batch 111) |
| 0x7000d9dc30 | 0x84 | 0 | parses atoi argument into field +0x18 | body read (batch 111) |
| 0x7000d9dcd8 | 0x4c | 0 | validates atoi argument then returns 0 | body read (batch 111) |
| 0x7000d9dd24 | 0x48 | 0 | validates atoi argument then returns 0 | body read (batch 111) |
| 0x7000d9dd6c | 0x48 | 0 | validates atoi argument then returns 0 | body read (batch 111) |
| 0x7000d9ddb4 | 0x5c | 0 | atoi then f_7000426eac, returns its low byte | body read (batch 111) |
| 0x7000d9de10 | 0x44 | 0 | atoi then returns field +0x48 | body read (batch 111) |
| 0x7000d9df0c | 0x34 | 0 | uses "Exit" | string in the body |
| 0x7000d9df40 | 0x6a0 | 0 | uses "ShowTitle" | string in the body |
| 0x7000d9eb2c | 0x194 | 1 | copies string and reads object at +0x5d8 | body read (batch 111) |
| 0x7000d9ecc0 | 0x234 | 1 | memsets then formats text with sprintf and f_7000440bb0 | body read (batch 111) |
| 0x7000d9eef4 | 0x2ec | 1 | uses "%s%s%s +%d" | string in the body |
| 0x7000d9f1e0 | 0x188 | 1 | copies names and calls f_7000d1e244 with three arguments | body read (batch 111) |
| 0x7000d9f368 | 0x160 | 1 | uses "XP Gain" | string in the body |
| 0x7000d9f4c8 | 0x168 | 1 | uses "Pitching" | string in the body |
| 0x7000d9f630 | 0x4a4 | 1 | builds 'On Base' label via f_7000a17e10 and f_7000d1b870 | body read (batch 111) |
| 0x7000d9fad4 | 0x188 | 1 | uses "Goals Completed" | string in the body |
| 0x7000d9fc5c | 0x194 | 1 | computes index difference x20-x21 and formats with sprintf | body read (batch 111) |
| 0x7000d9fdf0 | 0x190 | 1 | gated by byte +0x71b, formats then tail-calls f_7000da4070 | body read (batch 111) |
| 0x7000d9ff80 | 0x920 | 1 | uses "home run" | string in the body |
| 0x7000da0b80 | 0x444 | 2 | uses "%s %s" | string in the body |
| 0x7000da118c | 0x154 | 1 | uses "New Goal Added!" | string in the body |
| 0x7000da12e0 | 0x158 | 1 | uses "Goal Complete" | string in the body |
| 0x7000da1440 | 0x668 | 2 | uses "Unknown Reward Type" | string in the body |
| 0x7000da1aa8 | 0x5c | 1 | uses "HideChallenge" | string in the body |
| 0x7000da254c | 0xc | 0 | uses "GameNotification" | string in the body |
| 0x7000da3040 | 0x180 | 10 | copies key string with strcpy into node at +0x18 | body read (batch 111) |
| 0x7000da3964 | 0x17c | 2 | copies key string with strcpy into node at +0x18 | body read (batch 111) |
| 0x7000da3ae0 | 0x330 | 1 | tree insert using strcpy and f_7000da31c0 | body read (batch 111) |
| 0x7000da3e10 | 0x260 | 1 | tree rotation/copy when count >= 2, uses strcpy | body read (batch 111) |
| 0x7000da5280 | 0x330 | 1 | tree insert with strcpy and f_7000da4ad0 | body read (batch 111) |
| 0x7000da55b0 | 0x258 | 1 | tree rotation/copy when count >= 2, uses strcpy | body read (batch 111) |
| 0x7000da5808 | 0x148 | 2 | vector assign/insert with operator new, memcpy and memmove | body read (batch 111) |
| 0x7000da5960 | 0x150 | 1 | uses "GESTURE_DIRECTION_COLOR" | string in the body |
| 0x7000da5ab0 | 0x188 | 0 | uses "%.2f" | string in the body |
| 0x7000da5fa4 | 0x298 | 1 | uses "PitchFeedback" | string in the body |
| 0x7000da6428 | 0x2b0 | 0 | event 0x21d handler building 'PitchFeedback' UI | body read (batch 111) |
| 0x7000da66f8 | 0xc | 0 | uses "Pitch_Feedback" | string in the body |
| 0x7000da67a0 | 0x1e4 | 1 | uses "CALLOUT_PITCH_INFO_ON" | string in the body |
| 0x7000da6984 | 0x3a4 | 0 | uses "0:CFV]" | string in the body |
| 0x7000da70ac | 0x94 | 0 | builds a 'Callout' when f_700166a3c0 passes and +0x304 != 4 | body read (batch 111) |
| 0x7000da7160 | 0x1620 | 0 | uses "???SOOO" | string in the body |
| 0x7000da8b80 | 0x12c | 0 | uses "ACT_CALLOUT_OFF" | string in the body |
| 0x7000da8cac | 0x144 | 1 | uses "ACT_CALLOUT_OFF" | string in the body |
| 0x7000da8df0 | 0x100 | 1 | uses "ACT_HISTORY_OFF" | string in the body |
| 0x7000da8ef0 | 0x268 | 0 | uses "ACT_CALLOUT_OFF" | string in the body |
| 0x7000da9158 | 0x1c8 | 2 | uses "Callout" | string in the body |
| 0x7000da9320 | 0x2e0 | 1 | uses "PH%d" | string in the body |
| 0x7000da9600 | 0x254 | 2 | uses "PH%d" | string in the body |
| 0x7000da9854 | 0x184 | 1 | uses "Callout" | string in the body |
| 0x7000da9bd0 | 0xc | 0 | uses "Pitch_History" | string in the body |
| 0x7000da9c3c | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000da9c50 | 0x164 | 2 | vector-like copy using operator new, strcpy, then f_7000da9db4 | body read (batch 111) |
| 0x7000da9db4 | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000da9f44 | 0x20 | 0 | stores field +0x18 then calls Tick_Flash | body read (batch 111) |
| 0x7000da9f80 | 0x3c | 0 | parses atoi into +0x10 when value <= 3 | body read (batch 111) |
| 0x7000daa040 | 0x28 | 0 | uses "HidePitchMeter" | string in the body |
| 0x7000daa06c | 0x2e8 | 1 | uses "PerfectGlowGroup" | string in the body |
| 0x7000daa354 | 0x11c | 1 | uses "Tick_Flash" | string in the body |
| 0x7000daa4e8 | 0xc | 0 | uses "PitchMeter" | string in the body |
| 0x7000daa570 | 0x39c | 1 | uses "PITCH_TYPE_SHORT_STR" | string in the body |
| 0x7000daa90c | 0x938 | 0 | uses "Guess Pitch" | string in the body |
| 0x7000dab244 | 0x1b0 | 2 | uses "Midnight Creeper" | string in the body |
| 0x7000dab3f4 | 0x34 | 4 | copies up to 0xff chars, terminates, then strcat | body read (batch 111) |
| 0x7000dac5c0 | 0x314 | 0 | uses "%d-%d MPH" | string in the body |
| 0x7000dac950 | 0x1c | 0 | shows two widgets via f_7000db2b80 and f_7000db6368 | body read (batch 111) |
| 0x7000dac96c | 0x1c | 0 | hides two widgets via f_7000db2bac and f_7000db6394 | body read (batch 111) |
| 0x7000dac9a0 | 0x7c | 0 | atoi-bounded setter calling f_7000238ef4 and f_70002317b8 | body read (batch 111) |
| 0x7000daca1c | 0x10c | 0 | atoi setter that also calls f_70005e6b40 | body read (batch 111) |
| 0x7000dacee0 | 0x40 | 0 | atoi argument then f_7000d20a10, returns bool | body read (batch 111) |
| 0x7000dad5f0 | 0x3c | 0 | parses atoi into +0x28 when value <= 3 | body read (batch 111) |
| 0x7000dad640 | 0x3c | 0 | parses atoi into +0x2c when value <= 3 | body read (batch 111) |
| 0x7000dad690 | 0x3c | 0 | atoi stored at +0x30 when value 3 or less | body read (batch 112) |
| 0x7000dad714 | 0x24 | 0 | uses "ACT_FLASH_RESET" | string in the body |
| 0x7000dad738 | 0x30 | 4 | uses "ACT_FLASH_RESET" | string in the body |
| 0x7000dad870 | 0x260 | 0 | uses "ACT_FLASH_RESET" | string in the body |
| 0x7000dadad0 | 0x74 | 0 | uses "ACT_FLASH_RESET" | string in the body |
| 0x7000dadb44 | 0x28 | 2 | uses "Show" | string in the body |
| 0x7000dadb6c | 0x28 | 2 | uses "Hide" | string in the body |
| 0x7000dadc98 | 0x6f8 | 1 | uses "Ambush_Reset" | string in the body |
| 0x7000dae4e8 | 0x55c | 2 | uses "MainLayout" | string in the body |
| 0x7000daea5c | 0x24 | 5 | uses "ACT_UPDATE" | string in the body |
| 0x7000daeb04 | 0x3e4 | 0 | uses "PS_START" | string in the body |
| 0x7000daef60 | 0xc | 0 | uses "Pitch_Select" | string in the body |
| 0x7000daefe0 | 0x1c0 | 1 | uses "RUNNER_RATING_TAB" | string in the body |
| 0x7000daf1a0 | 0x720 | 0 | uses "ADV RUNNERS" | string in the body |
| 0x7000db0464 | 0xa0 | 0 | uses "ACT_CUTOFF_OFF" | string in the body |
| 0x7000db0f58 | 0x3d4 | 0 | uses "FIELDER_BASE_SELECT" | string in the body |
| 0x7000db132c | 0x1c | 0 | calls the Show pair on both subobjects | body read (batch 112) |
| 0x7000db1348 | 0x1c | 0 | calls the Hide pair on both subobjects | body read (batch 112) |
| 0x7000db1980 | 0x28 | 0 | uses "ACT_EXIT" | string in the body |
| 0x7000db1a90 | 0xb3c | 1 | uses "Runner%d_Arrow" | string in the body |
| 0x7000db25cc | 0x5b4 | 1 | uses "SUGGEST_RESET" | string in the body |
| 0x7000db2b80 | 0x2c | 2 | uses "Show" | string in the body |
| 0x7000db2bac | 0x30 | 2 | uses "Hide" | string in the body |
| 0x7000db2d14 | 0x1c4 | 1 | uses "Feedback_%s" | string in the body |
| 0x7000db2ed8 | 0x60 | 1 | uses "ACT_SLIDE_OFF" | string in the body |
| 0x7000db3060 | 0x4b4 | 0 | uses "ACT_ADVANCE_LOOP_OFF" | string in the body |
| 0x7000db360c | 0xc | 0 | uses "Lead_Runner" | string in the body |
| 0x7000db367c | 0x34 | 0 | allocates 0x10-byte object holding +0x4b0 pointer and qword | body read (batch 112) |
| 0x7000db36dc | 0x34 | 0 | allocates 0x10-byte object holding +0x4f8 pointer and qword | body read (batch 112) |
| 0x7000db3740 | 0x1b0 | 1 | uses "Midnight Creeper" | string in the body |
| 0x7000db3900 | 0x2bc | 1 | uses "ANALYSIS_BATTER_TEAM_ID" | string in the body |
| 0x7000db45a0 | 0x1310 | 0 | uses "Checked Swing" | string in the body |
| 0x7000db591c | 0x3c | 0 | atoi stored at +0x24 when value 3 or less | body read (batch 112) |
| 0x7000db596c | 0xc0 | 0 | uses "ACT_SHOW_SWING_TIMING" | string in the body |
| 0x7000db5b74 | 0x1c | 0 | calls the Hide pair on both subobjects | body read (batch 112) |
| 0x7000db5b90 | 0x1c | 0 | calls the Show pair on both subobjects | body read (batch 112) |
| 0x7000db622c | 0x28 | 0 | uses "ACT_EXIT" | string in the body |
| 0x7000db6368 | 0x2c | 2 | uses "Show" | string in the body |
| 0x7000db6394 | 0x30 | 2 | uses "Hide" | string in the body |
| 0x7000db6448 | 0x2a8 | 0 | routes event ids 0xa4/0xa5/0x11a to Perfect handling | body read (batch 112) |
| 0x7000db6768 | 0xc | 0 | uses "Swing_Analysis" | string in the body |
| 0x7000db67f0 | 0xc8 | 1 | uses "NUM_SELECTIONS" | string in the body |
| 0x7000db68b8 | 0x244 | 1 | uses "^b0^ CONTINUE" | string in the body |
| 0x7000db6db4 | 0xa0 | 1 | copies a name string then finds the matching widget | body read (batch 112) |
| 0x7000db6e54 | 0x48 | 1 | uses "Exit" | string in the body |
| 0x7000db6eac | 0x16c | 1 | allocates and copies a 0x100-byte buffer, frees old | body read (batch 112) |
| 0x7000db7074 | 0x64 | 0 | deleting destructor calling f_7000dc8610 then freeing | body read (batch 112) |
| 0x7000db7194 | 0x24 | 0 | deleting destructor calling f_7000db7174 then freeing | body read (batch 112) |
| 0x7000db7288 | 0x24 | 0 | deleting destructor calling f_7000db7268 then freeing | body read (batch 112) |
| 0x7000dbac6c | 0x7f8 | 3 | sine-driven animation pass using sinf and f_700148ed58 | body read (batch 112) |
| 0x7000dbc340 | 0x54 | 1 | uses "HEADER" | string in the body |
| 0x7000dbc43c | 0x324 | 0 | uses "Header_Text" | string in the body |
| 0x7000dbc7cc | 0x470 | 0 | uses "ControlGroup" | string in the body |
| 0x7000dbcc3c | 0x824 | 0 | uses "Finger_Release" | string in the body |
| 0x7000dbd690 | 0x144 | 0 | uses "ExitScreen" | string in the body |
| 0x7000dbd7d4 | 0x88 | 1 | uses "ExitScreen" | string in the body |
| 0x7000dbd85c | 0xdc | 1 | uses "Footer_Text" | string in the body |
| 0x7000dbd938 | 0x178 | 1 | uses "Footer_Text" | string in the body |
| 0x7000dbdab0 | 0xb04 | 2 | uses "BottomShade" | string in the body |
| 0x7000dbe5b4 | 0x49c | 2 | uses "Header_Text" | string in the body |
| 0x7000dbea50 | 0x198 | 1 | uses "Footer_Text" | string in the body |
| 0x7000dbebe8 | 0x34c | 1 | uses "BottomShade" | string in the body |
| 0x7000dbef34 | 0x175c | 1 | uses "Pitch1 On/Off" | string in the body |

</details>
<details>
<summary>0x7000dc0000 – 0x7000dfffff · 155 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000dc075c | 0x5a4 | 1 | uses "Header_Text" | string in the body |
| 0x7000dc0d20 | 0x40 | 0 | deleting destructor clearing +0xcd0, calling f_7000dc8610, freeing | body read (batch 112) |
| 0x7000dc0eec | 0x24 | 0 | deleting destructor calling f_7000dc0e80 then freeing | body read (batch 112) |
| 0x7000dc0f10 | 0x28 | 0 | destructor adjusting this by -8 then freeing | body read (batch 112) |
| 0x7000dc0f38 | 0x28 | 0 | destructor adjusting this by -0xa0 then freeing | body read (batch 112) |
| 0x7000dc0f60 | 0x9d8 | 0 | uses "Controller Select" | string in the body |
| 0x7000dc19d0 | 0xc8 | 0 | uses "MainMenuTable" | string in the body |
| 0x7000dc1b10 | 0x50 | 0 | uses "PM_Main_GameOver" | string in the body |
| 0x7000dc1c64 | 0x54 | 0 | parses atoi up to 2 and triggers simulate-to-end action | body read (batch 112) |
| 0x7000dc1cb8 | 0x40 | 0 | parses atoi then calls the menu-focus helper | body read (batch 112) |
| 0x7000dc1eb4 | 0x34 | 0 | parses atoi and sets supported controller styles | body read (batch 112) |
| 0x7000dc27f8 | 0x240 | 0 | sets busy flag +0x3cc and configures practice type | body read (batch 112) |
| 0x7000dc2bbc | 0x7c | 0 | uses "HelpDescription" | string in the body |
| 0x7000dc2dd4 | 0x160 | 1 | uses "ACT_MENU_FOCUS" | string in the body |
| 0x7000dc2f34 | 0xc8 | 0 | teardown clearing help override, lists and field +0x378 | body read (batch 112) |
| 0x7000dc31d0 | 0x464 | 1 | uses "Hitting Discipline" | string in the body |
| 0x7000dc3634 | 0x11c | 2 | uses "ACT_MENU_EXIT" | string in the body |
| 0x7000dc40f0 | 0x51c | 1 | uses "This will be simulate to the end of the game" | string in the body |
| 0x7000dc4730 | 0xdc | 1 | uses "SELECT_ADVANCE" | string in the body |
| 0x7000dc4f20 | 0x898 | 1 | uses "CYCLING_HELP_TAB_QUERY" | string in the body |
| 0x7000dc57b8 | 0x1158 | 1 | uses "CURRENT SCORE" | string in the body |
| 0x7000dc693c | 0xc | 0 | uses "Pause_Root" | string in the body |
| 0x7000dc6948 | 0xc | 0 | uses "Pause_Root" | string in the body |
| 0x7000dc69d8 | 0xc8 | 1 | copies 0x20-byte name and stores int at +0x80 | body read (batch 112) |
| 0x7000dc6b60 | 0x80 | 1 | destroys array: frees entries and zeroes slots | body read (batch 112) |
| 0x7000dc6c70 | 0x2d0 | 1 | allocates 0x88-byte entry, copies name, appends to list | body read (batch 112) |
| 0x7000dc6f60 | 0x1d4 | 1 | allocates 0x50-byte node, copies string, links list | body read (batch 112) |
| 0x7000dc72a0 | 0x90 | 0 | deleting destructor clearing the entry list then freeing | body read (batch 112) |
| 0x7000dc7520 | 0x54 | 2 | creates the object at +0x620 when the slot is empty | body read (batch 112) |
| 0x7000dc7574 | 0x30 | 2 | frees and clears the object at +0x620 | body read (batch 112) |
| 0x7000dc8140 | 0x138 | 1 | loads custom camera file CustomCams_%d.cam | body read (batch 112) |
| 0x7000dc83c8 | 0x104 | 1 | uses "Custom %d" | string in the body |
| 0x7000dc84cc | 0x6c | 1 | copies up to 255-byte camera name then virtual call | body read (batch 112) |
| 0x7000dc8538 | 0x98 | 1 | uses "Pinpoint" | string in the body |
| 0x7000dc8638 | 0x24 | 0 | deleting destructor calling f_7000dc8610 then freeing | body read (batch 112) |
| 0x7000dc899c | 0x94 | 2 | uses "%dth" | string in the body |
| 0x7000dc8a30 | 0x1c8 | 3 | formats text with sprintf and copies it via memcpy | body read (batch 113) |
| 0x7000dc9880 | 0x218 | 0 | uses "BACKSPACELETTER" | string in the body |
| 0x7000dc9ac8 | 0xd4 | 0 | uses "MENU_SFX_VOLUME" | string in the body |
| 0x7000dc9ba0 | 0x370 | 0 | uses "RTTS_Combine_Drills_InitSettings" | string in the body |
| 0x7000dc9f10 | 0xbb4 | 0 | uses "BALL MPH" | string in the body |
| 0x7000dcaac4 | 0x5f4 | 0 | uses "cc-Ball_Whistle" | string in the body |
| 0x7000dcb0b8 | 0xf0c | 0 | uses "SND_CS_HIT_BALL_NORM" | string in the body |
| 0x7000dcbffc | 0x94 | 0 | uses "SHOWTIME_BEARDOWN" | string in the body |
| 0x7000dcc090 | 0xf4 | 0 | uses "PM_PERFECT" | string in the body |
| 0x7000dcc2a8 | 0xe8 | 0 | uses "SHOWTIMEQT_ACTIVE" | string in the body |
| 0x7000dcc390 | 0xc0 | 0 | uses "MLBAudio_STFU" | string in the body |
| 0x7000dcc450 | 0x6c | 0 | uses "RTTS_DIALOGSCENE_START" | string in the body |
| 0x7000dcc528 | 0x324 | 0 | uses "Pause Menu" | string in the body |
| 0x7000dcc924 | 0x2b4 | 0 | uses "Pause Menu" | string in the body |
| 0x7000dccbd8 | 0x70 | 0 | uses "P_RUNNER_STEALING" | string in the body |
| 0x7000dcd330 | 0x1e0 | 1 | builds settings object and copies a name with strncpy | body read (batch 113) |
| 0x7000dcd530 | 0x44c | 4 | uses "Ballpark_Ambiances_CC" | string in the body |
| 0x7000dcdce8 | 0x44 | 1 | uses "JetSoundTaskClass" | string in the body |
| 0x7000dcdd2c | 0x140 | 0 | uses "JET_Petco_CCSound" | string in the body |
| 0x7000dcde98 | 0x294 | 0 | computes an angle with acosf and updates sound members | body read (batch 113) |
| 0x7000dce170 | 0x24 | 0 | vtable slot 1 destructor: destroys members then frees | body read (batch 113) |
| 0x7000dce19c | 0x224 | 4 | initialises members at +0x2cd8/+0x32b0 with default string | body read (batch 113) |
| 0x7000dce600 | 0x174 | 0 | uses "THUNDERSTIX" | string in the body |
| 0x7000dcfc54 | 0x24 | 0 | vtable slot 1 destructor: destroys members then frees | body read (batch 113) |
| 0x7000dcfc78 | 0x24 | 0 | vtable slot 1 destructor: destroys members then frees | body read (batch 113) |
| 0x7000dd36f0 | 0x9b8 | 12 | computes atan2 heading from floats +0x30/+0x38, calls f_7000de8094 | body read (batch 113) |
| 0x7000dd6068 | 0x34 | 8 | uses "LI Tier" | string in the body |
| 0x7000dd609c | 0xe4 | 5 | copies a string into std::string at +0x380 via operator new | body read (batch 113) |
| 0x7000dd65e8 | 0x9c | 2 | copies a name string (tail strncpy) when float +0x330 > 0 | body read (batch 113) |
| 0x7000dd6684 | 0x118 | 1 | uses "FF_TO_NEXT_SITUATION_MENU" | string in the body |
| 0x7000dd8b60 | 0xb0 | 16 | string-keyed lookup: strcasecmp against table via f_70018bad50 | body read (batch 113) |
| 0x7000dd8c10 | 0xa0 | 17 | second string-keyed lookup by name (strcasecmp) at +0x9e | body read (batch 113) |
| 0x7000dd8cb0 | 0x7c | 4 | searches a name table with strcasecmp over x0 entries | body read (batch 113) |
| 0x7000ddacfc | 0x18 | 1 | uses "PlayerHistory" | string in the body |
| 0x7000ddeef4 | 0x3c | 0 | parses text with atoi and stores small result at +0x14 | body read (batch 114) |
| 0x7000ddefac | 0x3c8 | 2 | uses "MeasureMinMax" | string in the body |
| 0x7000ddf374 | 0xbc | 0 | uses "ChangePlayer" | string in the body |
| 0x7000ddf458 | 0x3c | 1 | uses "StartMeter" | string in the body |
| 0x7000ddf494 | 0x1c | 1 | uses "StopMeter" | string in the body |
| 0x7000ddf4b0 | 0x40 | 0 | uses "Pulse" | string in the body |
| 0x7000ddf500 | 0x50 | 1 | uses "RATING" | string in the body |
| 0x7000ddf550 | 0x1cc | 1 | uses "^b89^ " | string in the body |
| 0x7000ddf7d0 | 0xb0 | 1 | uses "PITCH_METER_NAME" | string in the body |
| 0x7000ddfc98 | 0xc | 0 | uses "CameraEditor" | string in the body |
| 0x7000ddfe10 | 0x80 | 1 | uses "IS_CUSTOM_CAMERA" | string in the body |
| 0x7000de040c | 0xc | 0 | uses "CameraSettings" | string in the body |
| 0x7000de0580 | 0x304 | 1 | uses "SUBCATEGORY_CURRENT_INDEX" | string in the body |
| 0x7000de0e94 | 0x128 | 2 | strncpy 0xff bytes from +0x744, then compares with 0x59 | body read (batch 114) |
| 0x7000de0fbc | 0x138 | 1 | strncpy 0xff bytes from +0x744, NUL at +0xff, calls f_7000de0e94 | body read (batch 114) |
| 0x7000de10f4 | 0x18c | 1 | clears +0xa0..+0xf0 block then strncpy from +0x744 | body read (batch 114) |
| 0x7000de14f0 | 0xb8c | 0 | large initialiser: operator new, memcpy, writes +0x2d58 block | body read (batch 114) |
| 0x7000de207c | 0x150 | 1 | resets +0x2d58 flags and allocates 4 bytes | body read (batch 114) |
| 0x7000de21cc | 0xa4 | 0 | clears +0x2d58 flags then reallocates via operator new | body read (batch 114) |
| 0x7000de2270 | 0x90 | 0 | allocates 4 bytes and clears the +0x2d58 header fields | body read (batch 114) |
| 0x7000de25a0 | 0x4d0 | 0 | uses "OptionAnimatedSprite" | string in the body |
| 0x7000de3148 | 0x9c | 0 | parses index with atoi then calls f_7000de3f68 | body read (batch 114) |
| 0x7000de31e4 | 0xcc | 0 | atoi index, then f_7000de3f68 over the +0x2d40 array | body read (batch 114) |
| 0x7000de33d4 | 0xa0 | 0 | atoi argument, converts it, then calls f_7000de40a0 | body read (batch 114) |
| 0x7000de3660 | 0x110 | 0 | uses "Options_Table" | string in the body |
| 0x7000de3770 | 0x1b0 | 0 | uses "Options_Table" | string in the body |
| 0x7000de3a60 | 0x1a0 | 1 | uses "OptionAnimatedSprite" | string in the body |
| 0x7000de435c | 0xc | 0 | uses "UserSettings" | string in the body |
| 0x7000de44e0 | 0x18c | 1 | uses "MY_RANKING_VISIBLE" | string in the body |
| 0x7000de4ccc | 0x338 | 0 | uses "ViewDraftCombineLeaderboard" | string in the body |
| 0x7000de5384 | 0xc | 0 | uses "RttsCombineLB" | string in the body |
| 0x7000de5620 | 0x2a4 | 1 | uses "SCOUTING_REPORT_TAB" | string in the body |
| 0x7000de58c4 | 0x648 | 0 | uses "Return to Clubhouse" | string in the body |
| 0x7000de6240 | 0x87c | 0 | uses "%s IP, %d ER" | string in the body |
| 0x7000de6b18 | 0xc | 0 | uses "RTTSCombine_PM" | string in the body |
| 0x7000de7d9c | 0x60 | 2 | uses "%s%d" | string in the body |
| 0x7000de8710 | 0xb0 | 1 | uses "%s %s" | string in the body |
| 0x7000de96a0 | 0x2d4 | 2 | one-time static initialisation building a table via f_70019c7290 | body read (batch 115) |
| 0x7000de9a9c | 0x34 | 2 | snprintf of the name into a 0x40-byte caller buffer | body read (batch 115) |
| 0x7000dea57c | 0x298 | 3 | uses "Texture" | string in the body |
| 0x7000ded4e0 | 0x150 | 9 | uses "%s_%s" | string in the body |
| 0x7000ded630 | 0x310 | 1 | uses "$(PLATFORM)/Characters/AssetNames.csv" | string in the body |
| 0x7000dedb20 | 0x530 | 1 | uses "$(PLATFORM)/Characters/JzNameOverrides.csv" | string in the body |
| 0x7000dee050 | 0x90 | 5 | uses "NAEIOUnaeiou" | string in the body |
| 0x7000dee0e0 | 0x4e8 | 3 | uses "1st Baseman" | string in the body |
| 0x7000dee9b0 | 0x3a0 | 3 | hash map insert: probes buckets, may grow through __next_prime | body read (batch 115) |
| 0x7000deeff0 | 0x3a0 | 2 | second hash map insert growing through __next_prime and f_7000def390 | body read (batch 115) |
| 0x7000def800 | 0x34 | 2 | uses "NONE" | string in the body |
| 0x7000def9b0 | 0x458 | 5 | uses "NAME=" | string in the body |
| 0x7000defe30 | 0x74 | 1 | uses "EMPTY" | string in the body |
| 0x7000defed8 | 0x68 | 8 | large initialiser building records via f_7000deff40 and f_7000df0c00 | body read (batch 115) |
| 0x7000deff40 | 0xa10 | 23 | uses "NULL" | string in the body |
| 0x7000df1850 | 0x2b0 | 17 | uses "LE%s" | string in the body |
| 0x7000df1be4 | 0x11c | 17 | releases cached buffers, guarded by __cxa_guard_acquire | body read (batch 115) |
| 0x7000df2050 | 0x3cc | 1 | uses "DISCARDING UNMAPPED TAG %s " | string in the body |
| 0x7000df2430 | 0x278 | 2 | compares tag names with strcmp then walks the +0x20 buffer | body read (batch 115) |
| 0x7000df270c | 0x68 | 6 | uses "[DESC]" | string in the body |
| 0x7000df27d4 | 0x3c | 6 | uses "[DATA]" | string in the body |
| 0x7000df2818 | 0x214 | 91 | tag writer: strncmp and strncpy feeding f_7000df2430 | body read (batch 115) |
| 0x7000df2a2c | 0x84 | 1 | strncmp over the buffer span from +0x20 to +0x30 | body read (batch 115) |
| 0x7000df2bbc | 0x20 | 1 | uses "	<TELEMETRY_SUBMIT type="AudioProfile" PLATFORM="WIN32" >nFrank's remo" | string in the body |
| 0x7000df2bdc | 0x340 | 1 | uses "PresentationInfo" | string in the body |
| 0x7000df2f1c | 0x294 | 2 | uses "	<TELEMETRY_SUBMIT type="PresOptInInfo" 			UID_LEAD="%d" 			UID_QUEUED" | string in the body |
| 0x7000df31b0 | 0x2bc | 2 | uses "<TELEMETRY_SUBMIT type="OSD" 			SCREEN_NAME="%s" 			GAME_UUID="%s" 			" | string in the body |
| 0x7000df346c | 0x240 | 3 | uses "	<TELEMETRY_SUBMIT type="CustomizedAudio" 			PLAYER_ID="%d" 			TEAM_ID" | string in the body |
| 0x7000df36ac | 0x310 | 5 | uses "nline Start Texture Loader has [%u] Files! " | string in the body |
| 0x7000df3a24 | 0x1cc | 2 | uses "narrative_mode" | string in the body |
| 0x7000df3bf0 | 0x2fc | 2 | uses "UnlimitedProgramReward" | string in the body |
| 0x7000df3eec | 0x2e4 | 2 | uses "StorylineMomentFailedSelection" | string in the body |
| 0x7000df41d0 | 0x640 | 2 | uses "CameraSettingChanged" | string in the body |
| 0x7000df4810 | 0x690 | 2 | uses "Parent_StadiumID" | string in the body |
| 0x7000df4ea0 | 0x2b4 | 2 | uses "user_id_reporter" | string in the body |
| 0x7000df5154 | 0x27c | 2 | uses "SwitchInterfaceProfile" | string in the body |
| 0x7000df53d0 | 0x4a0 | 1 | uses "PitchSuggest" | string in the body |
| 0x7000df5870 | 0x194 | 4 | uses "team_user_ids" | string in the body |
| 0x7000df5a04 | 0x15c | 3 | uses "coop_mode_type" | string in the body |
| 0x7000df5b60 | 0x840 | 1 | uses "quest_reward_type" | string in the body |
| 0x7000df66c4 | 0x1fc | 1 | uses "FrameRateSummary" | string in the body |
| 0x7000df6a00 | 0x1e0 | 3 | uses "<TELEMETRY_MAN_STARTED PLAY_MODE="%d" GAME_MODE="%d" GAME_UUID="%s" > " | string in the body |
| 0x7000df6d2c | 0xdfc | 1 | uses "starting_pitcher_dd_item_id" | string in the body |
| 0x7000df7b30 | 0x1fc | 13 | uses "%s%03d%03d%03d" | string in the body |
| 0x7000df7d2c | 0x294 | 4 | uses "	<TELEMETRY_SUBMIT type="PRES" GAME_UUID="%s" PRES_SUBMIT_COUNT="%d"  " | string in the body |
| 0x7000df7fc0 | 0x10a8 | 1 | uses "option_designatedhitter" | string in the body |
| 0x7000df9180 | 0x6a70 | 0 | uses "plate_appearance_id" | string in the body |
| 0x7000dffbf0 | 0x7b0 | 0 | uses "plate_appearance_id" | string in the body |

</details>
<details>
<summary>0x7000e00000 – 0x7000e3ffff · 62 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000e003a0 | 0x1190 | 0 | uses "recievers_position_id" | string in the body |
| 0x7000e017f0 | 0x1a0 | 3 | uses "opponent_user_ids" | string in the body |
| 0x7000e01990 | 0x1d0 | 1 | uses "user%d_selected_players" | string in the body |
| 0x7000e01b60 | 0x1a0 | 1 | uses "team_user_coop_ratings" | string in the body |
| 0x7000e01d00 | 0x1b0 | 2 | uses "opponent_user_coop_ratings" | string in the body |
| 0x7000e01eb0 | 0x1c0 | 1 | uses "defense_roles" | string in the body |
| 0x7000e02070 | 0x1f4 | 1 | uses "offense_roles" | string in the body |
| 0x7000e02264 | 0x2ec | 2 | uses "Strikeout Swinging" | string in the body |
| 0x7000e02550 | 0x648 | 1 | uses "Dashboard Enter" | string in the body |
| 0x7000e02b98 | 0xbe8 | 4 | uses "plate_appearance_id" | string in the body |
| 0x7000e03780 | 0x720 | 4 | uses "plate_appearance_id" | string in the body |
| 0x7000e03ea0 | 0x3940 | 1 | uses "MblEndOfGameSummary" | string in the body |
| 0x7000e07820 | 0x8000 | 1 | uses "Fixed Zone" | string in the body |
| 0x7000e0fb10 | 0x13790 | 1 | uses "Challenge of the Week" | string in the body |
| 0x7000e23460 | 0x840 | 1 | uses "Score a run with a pinch runner that has 26 speed or lower." | string in the body |
| 0x7000e23d50 | 0x9b0 | 1 | uses "STARTING_HAND_MOMENTUM" | string in the body |
| 0x7000e27290 | 0x910 | 1 | uses "Above delta caused by: %s " | string in the body |
| 0x7000e28384 | 0x4c | 0 | uses "ACT_EXIT" | string in the body |
| 0x7000e28bd8 | 0x44 | 3 | uses "ACT_MOMENT_PAYOFF" | string in the body |
| 0x7000e28c1c | 0x34 | 2 | uses "ACT_PAYOFF_OUT" | string in the body |
| 0x7000e28c60 | 0x50 | 1 | uses "PLAYER_ON_BASE" | string in the body |
| 0x7000e28e74 | 0xc8 | 0 | uses "$(PLATFORM)/PRESENTATION/SPresData_PlayGo.spf" | string in the body |
| 0x7000e2c3a0 | 0x66c | 0 | uses "Pitcher %s was removed from the bullpen due to FF event.  Make sure hi" | string in the body |
| 0x7000e2f2dc | 0x108 | 0 | uses "Enter Game Loop" | string in the body |
| 0x7000e2f418 | 0x288 | 0 | uses "The action you are attempting is not allowed while the game is install" | string in the body |
| 0x7000e2f6d0 | 0xac | 0 | uses "Exit Game Loop" | string in the body |
| 0x7000e2f77c | 0x308 | 0 | uses "StarterSubScore: %d" | string in the body |
| 0x7000e2fd9c | 0xc | 0 | uses "GAME" | string in the body |
| 0x7000e3127c | 0xe0c | 0 | uses "[MODE: EXHIBITION] " | string in the body |
| 0x7000e32088 | 0x1a8 | 0 | uses "[MODE: EXHIBITION] " | string in the body |
| 0x7000e32230 | 0x480 | 0 | uses "[Half Inning Start: Cleared Event Buffer] " | string in the body |
| 0x7000e326b0 | 0x60 | 0 | uses "[Game Pause Thread Value] " | string in the body |
| 0x7000e32710 | 0xd4 | 0 | uses "[Game Resume Thread Value] " | string in the body |
| 0x7000e327e4 | 0x80 | 0 | uses "[MOMENTS MODE START] " | string in the body |
| 0x7000e32864 | 0x128 | 0 | uses "[PitchSelected: Clear PM Post Pitch] " | string in the body |
| 0x7000e333b4 | 0x1d4 | 0 | uses "[BallBounceHandler: Cleared Event Buffer] " | string in the body |
| 0x7000e33cc4 | 0x3c | 0 | uses "[HALF INNING] " | string in the body |
| 0x7000e33d00 | 0x648 | 0 | uses "[JoinGameInProgress: Clear Script Phrases] " | string in the body |
| 0x7000e34348 | 0xf8 | 0 | uses "[FF: Cleared Event Buffer] " | string in the body |
| 0x7000e34440 | 0x650 | 0 | uses "[FF: Cleared Event Buffer] " | string in the body |
| 0x7000e34a90 | 0xd0 | 0 | uses "[FastForwardScreenHandler: Cleared Event Buffer] " | string in the body |
| 0x7000e34b60 | 0x44 | 0 | uses "[Pitcher Warmup: Cleared Event Buffer] " | string in the body |
| 0x7000e34c0c | 0x444 | 0 | uses "Hit By Pitch" | string in the body |
| 0x7000e35050 | 0x380 | 0 | uses "[Cleared Conversation Follow Ups] " | string in the body |
| 0x7000e353d0 | 0x594 | 0 | uses "[Batter Intro Event: Cleared Event Buffer] " | string in the body |
| 0x7000e359e0 | 0xc84 | 2 | uses "HitPredictFairBallRISP" | string in the body |
| 0x7000e36e20 | 0x108 | 0 | uses "[END GAME] " | string in the body |
| 0x7000e37224 | 0x40c | 0 | uses "RunnerTouchedBase" | string in the body |
| 0x7000e37630 | 0x14e0 | 1 | uses "[Cleared Conversation Follow Ups] " | string in the body |
| 0x7000e39d28 | 0x44 | 0 | uses "[END GAME] " | string in the body |
| 0x7000e39d6c | 0x88 | 0 | uses "[Commercial Fade Out: Cleared Event Buffer] " | string in the body |
| 0x7000e39e3c | 0xd34 | 0 | uses "ThrowReleasedHandler" | string in the body |
| 0x7000e3b208 | 0x458 | 0 | uses "[FlyOut: Cleared Event Buffer] " | string in the body |
| 0x7000e3b660 | 0x8a0 | 0 | uses "[BallFielded: Cleared Event Buffer] " | string in the body |
| 0x7000e3c0d4 | 0xc1c | 0 | uses "[FielderMissedCatchHandler: Cleared Event Buffer] " | string in the body |
| 0x7000e3cd9c | 0x668 | 0 | uses "[BallDeflected: Cleared Event Buffer] " | string in the body |
| 0x7000e3d830 | 0x410 | 0 | uses "HomerunHandler" | string in the body |
| 0x7000e3dc70 | 0x104 | 0 | uses "PitcherPrePitchHandler" | string in the body |
| 0x7000e3dd74 | 0x448 | 0 | uses "[PitchTriggered: Clear PBP Batter Intro] " | string in the body |
| 0x7000e3e530 | 0x74 | 0 | uses "[Cleared Conversation Follow Ups] " | string in the body |
| 0x7000e3e5a4 | 0xb5c | 0 | uses "[Cleared Conversation Follow Ups] " | string in the body |
| 0x7000e3f100 | 0x2f8 | 0 | uses "[Cleared Conversation Follow Ups] " | string in the body |

</details>
<details>
<summary>0x7000e40000 – 0x7000e7ffff · 82 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000e407e0 | 0xa0 | 0 | uses "QuickTimeEvent Start" | string in the body |
| 0x7000e42b9c | 0x58 | 11 | uses "[Cleared Conversation Follow Ups] " | string in the body |
| 0x7000e472cc | 0x1464 | 3 | uses "[FielderMissedCatchHandler: Cleared Event Buffer] " | string in the body |
| 0x7000e488fc | 0x78 | 3 | uses "No Doubt Home Run" | string in the body |
| 0x7000e4918c | 0xd4 | 0 | uses "StealTaskRun" | string in the body |
| 0x7000e4ade0 | 0xb0 | 2 | allocates 0x800 bytes for 0x100 records, calls f_700107bcd0 | body read (batch 117) |
| 0x7000e4ae90 | 0x174 | 0 | uses "[KillConversation: Cleared Event Buffer] " | string in the body |
| 0x7000e4c0d4 | 0x1f8 | 67 | uses "9AGQ_" | string in the body |
| 0x7000e4e088 | 0x24 | 0 | destructor: calls f_70003d4138 then frees object | body read (batch 117) |
| 0x7000e4e0ac | 0x24 | 0 | destructor: f_70003d4138 then free, f_70003e5418 cleanup | body read (batch 117) |
| 0x7000e4e170 | 0x370 | 1 | hash table resize via operator new and __next_prime | body read (batch 117) |
| 0x7000e4e4e0 | 0x260 | 1 | allocates aligned node block with bad_array_new_length guard | body read (batch 117) |
| 0x7000e4e740 | 0x1ac | 1 | copies table then rehashes via f_7000e4e170 | body read (batch 117) |
| 0x7000e4e8ec | 0x5c | 2 | uses "PitchCom" | string in the body |
| 0x7000e4ec08 | 0xf4 | 0 | seeds srand from time, compares state 0x10e, fades | body read (batch 117) |
| 0x7000e4eef0 | 0x154 | 0 | uses "Audio\PITCHCOM.MRK" | string in the body |
| 0x7000e4f068 | 0x40 | 0 | uses "PITCHCOM" | string in the body |
| 0x7000e4f248 | 0x24 | 0 | deleting destructor: calls f_7000e4f1b0 then frees | body read (batch 117) |
| 0x7000e4f350 | 0x7a0 | 1 | uses "$(PLATFORM)/PRESENTATION/CrowdEventData.ceb" | string in the body |
| 0x7000e4fb30 | 0x6a8 | 0 | virtual update: memmove then f_7000dd5b20 dispatch | body read (batch 117) |
| 0x7000e506ec | 0xa8 | 1 | destructor unbinding slots 0x11e/0x123 and freeing | body read (batch 117) |
| 0x7000e507dc | 0x44 | 1 | destroys and clears object at +0xab0 | body read (batch 117) |
| 0x7000e50820 | 0xc4c | 1 | uses "Division Wild Card Rivalry" | string in the body |
| 0x7000e530e0 | 0x150 | 1 | rebuilds array of count at +0x0 via operator new[] | body read (batch 117) |
| 0x7000e53230 | 0x1b0 | 1 | copies count-at-+0x0 array into fresh storage | body read (batch 117) |
| 0x7000e53518 | 0xb4 | 2 | uses "base" | string in the body |
| 0x7000e53654 | 0xa2c | 2 | large init: memset/memcpy at +0x25f34 then f_7000e54c00 | body read (batch 117) |
| 0x7000e55c80 | 0x3e8 | 2 | fills +0x2fc record and copies a name via strcpy | body read (batch 117) |
| 0x7000e59ae0 | 0x170 | 1 | memmoves 0x48 bytes then calls five helpers | body read (batch 117) |
| 0x7000e59c50 | 0x536c | 0 | uses "<PXP>" | string in the body |
| 0x7000e5f7f8 | 0x5c8 | 1 | unbinds slots 0x1b/0x30 and clears 0x2004 bytes | body read (batch 117) |
| 0x7000e5ffa8 | 0xbc | 3 | memsets 0xa00 bytes and fills -1 sentinels | body read (batch 117) |
| 0x7000e61918 | 0xb0 | 1 | destructor unbinding slots 0x12c/0x3f and freeing | body read (batch 117) |
| 0x7000e61a10 | 0x40 | 1 | destroys and clears object at +0xab8 | body read (batch 117) |
| 0x7000e61a50 | 0x2e0 | 1 | allocates and clears array with count at +0x0 | body read (batch 117) |
| 0x7000e62450 | 0xd0 | 1 | frees each element of array at +0x0 via f_70014bbd4c | body read (batch 117) |
| 0x7000e62520 | 0x210 | 2 | rebuilds array with count at +0x10 via operator new[] | body read (batch 117) |
| 0x7000e62730 | 0x210 | 2 | sibling array rebuild with count at +0x10 | body read (batch 117) |
| 0x7000e62a20 | 0x220 | 1 | third array rebuild with count at +0x10 | body read (batch 117) |
| 0x7000e62c40 | 0x48c | 1 | large array rebuild from count at +0x10 | body read (batch 117) |
| 0x7000e63820 | 0x148 | 1 | uses "PITCH_CLOCK_ACTIVE" | string in the body |
| 0x7000e63c00 | 0x30 | 1 | frees singleton at +0xc48 and clears the slot | body read (batch 118) |
| 0x7000e63c40 | 0x1b8 | 1 | uses "HEADLINE_LOGO_TAB" | string in the body |
| 0x7000e63f08 | 0x38 | 1 | frees member at +0x8 then clears a 16-byte field | body read (batch 118) |
| 0x7000e641c0 | 0xc10 | 1 | uses "%s rally from %d down, win in extra innings against %s" | string in the body |
| 0x7000e652c0 | 0x920 | 1 | uses "%s promote %s %s (#%d MLB Prospect, #%d %s) to Triple-A %s" | string in the body |
| 0x7000e65be0 | 0x11a0 | 1 | uses "%s can clinch %s consecutive %s title with win" | string in the body |
| 0x7000e66d80 | 0x640 | 1 | uses "%s acquire %s %s from the %s in exchange for %s %s" | string in the body |
| 0x7000e673c0 | 0xd10 | 1 | uses "%s designate %s %s %s for assignment" | string in the body |
| 0x7000e680d0 | 0x3f0 | 1 | uses "%s bullpen lights out: %s ERA, %d saves over last %d games" | string in the body |
| 0x7000e684c0 | 0x270 | 1 | uses "%s %s extends HR streak to %d consecutive games" | string in the body |
| 0x7000e68730 | 0xc00 | 1 | uses "%s %s series, scorch %s: %.1f runs/game, %d HR in series" | string in the body |
| 0x7000e69330 | 0x490 | 1 | uses "%s Top Offenses: %s (%.1f R/G), %s (%.1f R/G), %s (%.1f R/G)" | string in the body |
| 0x7000e6a0a0 | 0x15f0 | 1 | uses "Happy Easter from all of us at The Show Network!" | string in the body |
| 0x7000e6b950 | 0x780 | 1 | SCREAM audio code | strings name the library |
| 0x7000e6c0d0 | 0x1114 | 1 | uses "collects %d RBI in %s vs %s" | string in the body |
| 0x7000e6d1e4 | 0x157c | 1 | uses "ts shy of Hit Streak Record." | string in the body |
| 0x7000e6e760 | 0x1d60 | 1 | uses "#%d MLB Prospect, #%d %s, #%d %s" | string in the body |
| 0x7000e704c0 | 0x79c | 1 | uses "%s %s extends hit streak to %d games" | string in the body |
| 0x7000e70c5c | 0x37c | 1 | uses "%s %s increases %s leading HR total to %d (on pace for %d)" | string in the body |
| 0x7000e70fd8 | 0x52c | 1 | uses "%s %s inches closer to Triple Crown with %s HR (%s)" | string in the body |
| 0x7000e71504 | 0xa14 | 1 | uses "%s %s ties Charles Radbourn's Single-Season Win Record (%d)" | string in the body |
| 0x7000e71f18 | 0xd98 | 1 | uses "%s %s ties Eric Gagne's %d-year old Save Streak Record (%d)" | string in the body |
| 0x7000e72cb0 | 0x19e0 | 1 | uses "#%d MLB Prospect, #%d %s, #%d %s" | string in the body |
| 0x7000e74690 | 0xa78 | 1 | uses "aveUserInventory 2" | string in the body |
| 0x7000e75108 | 0x6fc | 1 | uses "%s %s collects %s strikeout, now tied for %s lead" | string in the body |
| 0x7000e75804 | 0x52c | 1 | uses "%s %s inches closer to Triple Crown with %s Win (%s)" | string in the body |
| 0x7000e75d30 | 0xac | 13 | copies argument text with strcpy then forwards to f_7000e80880 | body read (batch 118) |
| 0x7000e75ddc | 0x84 | 11 | uses "%dst" | string in the body |
| 0x7000e75e60 | 0x60 | 10 | length-checks and searches a substring with strlen and strstr | body read (batch 118) |
| 0x7000e75ec0 | 0x7c0 | 1 | uses "%s Pitchers of the Month: %s %s (%s), %s %s (%s)" | string in the body |
| 0x7000e76680 | 0x1d10 | 1 | uses "aster from all of us at The Show Network!" | string in the body |
| 0x7000e78390 | 0x710 | 1 | uses "%s lead MLB with %d Top 100 Prospects in updated rankings" | string in the body |
| 0x7000e78aa0 | 0x1bd0 | 1 | uses "MLB Top Prospect Highlight: %d. %s" | string in the body |
| 0x7000e7a670 | 0xd90 | 1 | uses "Opening Day" | string in the body |
| 0x7000e7b49c | 0xd64 | 1 | uses "Cy Young Favorites: %s, %s, %s" | string in the body |
| 0x7000e7c200 | 0x390 | 1 | uses "Projection: %s to improve on %d win total (%d) by %d games" | string in the body |
| 0x7000e7c590 | 0x1eb0 | 1 | uses "%s %s enters season closing in on %s career strikeouts (%s)" | string in the body |
| 0x7000e7e440 | 0xa50 | 1 | uses "amongst potential Trade Deadline Sellers" | string in the body |
| 0x7000e7ee90 | 0x1b0 | 1 | grows a heap array, reading count at +0x0 and freeing old | body read (batch 118) |
| 0x7000e7f040 | 0x6a0 | 1 | uses "Trade Rumor: %s interested in acquiring %s %s %s" | string in the body |
| 0x7000e7f6e0 | 0x11a0 | 1 | uses "Report: %s seeking nine-figure %s in upcoming free agency" | string in the body |

</details>
<details>
<summary>0x7000e80000 – 0x7000ebffff · 150 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000e80880 | 0x2b0 | 35 | allocates a 0x10c-byte text buffer, memsets, strcpy, frees | body read (batch 118) |
| 0x7000e80b30 | 0xd50 | 1 | builds a random challenge text using rand and strcpy | body read (batch 118) |
| 0x7000e81880 | 0x540 | 2 | copies a string list into a new heap buffer | body read (batch 118) |
| 0x7000e81dc0 | 0xc0 | 1 | walks count at +0x0 and copies each string with strcpy | body read (batch 118) |
| 0x7000e81e80 | 0x120 | 1 | zeroes a 0x109-byte buffer with memset then strcpy | body read (batch 118) |
| 0x7000e81fa0 | 0x594 | 1 | uses "%s win series vs %s, take sole possession of first in %s" | string in the body |
| 0x7000e82534 | 0x39c | 1 | uses "%s, losers of %d straight, face %s, trailing by %s in %s" | string in the body |
| 0x7000e82a40 | 0x58 | 0 | function-local static initialiser guarded at +0xdb0 | body read (batch 118) |
| 0x7000e82a98 | 0x104 | 0 | uses "%dst" | string in the body |
| 0x7000e82b9c | 0xd4 | 4 | uses "%dst" | string in the body |
| 0x7000e82d90 | 0x1d0 | 1 | uses "JUMBOTRON_STR" | string in the body |
| 0x7000e83c20 | 0x8d8 | 4 | uses "snd_SynthIsVoiceContextFinished(): Invalid voice context! " | string in the body |
| 0x7000e844f8 | 0x128 | 1 | validates voice index, copies name with strlen/strcpy, calls f_7000df0dd4 | body read (batch 118) |
| 0x7000e84d10 | 0x478 | 1 | uses "Last %d Games: %s AVG (%d for %d)" | string in the body |
| 0x7000e85188 | 0x8f8 | 1 | uses "Career: %s Hits %s" | string in the body |
| 0x7000e85a80 | 0xb74 | 1 | uses "the regular season" | string in the body |
| 0x7000e866b8 | 0x12a8 | 1 | uses "Ranks %s%s on the %s with a %s AVG" | string in the body |
| 0x7000e87960 | 0x990 | 1 | uses "%s%s in the %s with %s %s" | string in the body |
| 0x7000e882f0 | 0x2250 | 1 | uses "Won the Pitcher of the Month Award for %s" | string in the body |
| 0x7000e8a540 | 0x434 | 1 | uses "Represented the %s in the %d %s All-Star Game" | string in the body |
| 0x7000e8a974 | 0x18ac | 1 | uses "Broke the Single Season Home Run Record in %d with %d HR" | string in the body |
| 0x7000e8c220 | 0x16a0 | 1 | uses "Triple, %d Doubles" | string in the body |
| 0x7000e8d8c0 | 0xf6c | 1 | uses "Collected first MLB Double on this day %d year%s ago" | string in the body |
| 0x7000e8e82c | 0x1584 | 1 | uses "HR, %d RBI" | string in the body |
| 0x7000e9016c | 0x484 | 2 | uses "%s Silver Slugger Award Winner" | string in the body |
| 0x7000e905f0 | 0x160 | 2 | parses a value with atoi and reads a table at +0x350 | body read (batch 118) |
| 0x7000e90d50 | 0x12a0 | 1 | uses "vs cpu" | string in the body |
| 0x7000e91ff0 | 0x1070 | 1 | uses "Ranks %s%s on the Active Team with a %s AVG" | string in the body |
| 0x7000e93060 | 0x3c50 | 1 | uses "Leads MLB in All-Star Voting" | string in the body |
| 0x7000e96cb0 | 0x160 | 1 | rebuilds an array of 0x18-byte entries with operator new[] | body read (batch 118) |
| 0x7000e96e10 | 0x280 | 1 | uses "%s%s on %s" | string in the body |
| 0x7000e972bc | 0x2fc | 1 | uses "%s%s in the %s" | string in the body |
| 0x7000e975b8 | 0x348 | 1 | rolls rand and gates on positive arguments x1 to x4 | body read (batch 118) |
| 0x7000e97900 | 0x4bc | 1 | uses "%s%s on Active Team" | string in the body |
| 0x7000e97ee0 | 0x394 | 1 | uses "%s Regular Season" | string in the body |
| 0x7000e98274 | 0x50c | 1 | uses "HR, %d RBI" | string in the body |
| 0x7000e98780 | 0x3d0 | 1 | uses "This Season: %d for %d (%s)" | string in the body |
| 0x7000e98b50 | 0x2f0 | 1 | uses "%s%s AVG, %s OPS, %s HR, %s RBI" | string in the body |
| 0x7000e98e40 | 0x960 | 1 | uses "VS CPU:" | string in the body |
| 0x7000e997a0 | 0x200 | 1 | picks a random index and strcpy-copies text into +0x6b50 | body read (batch 118) |
| 0x7000e999a0 | 0x1bc | 1 | uses "Most Recent: %d" | string in the body |
| 0x7000e99b5c | 0x4f4 | 1 | uses "%s: %d-%d%s" | string in the body |
| 0x7000e9a050 | 0x3fc | 1 | uses "%s: %s" | string in the body |
| 0x7000e9a44c | 0x54 | 1 | recursively frees a binary tree, freeing data at +0x30 | body read (batch 118) |
| 0x7000e9a770 | 0x700 | 1 | uses "%2.1f" | string in the body |
| 0x7000e9ae80 | 0x250 | 1 | uses "PRESEASON_PLAYER_VALUE" | string in the body |
| 0x7000e9b510 | 0xad0 | 1 | uses "2020" | string in the body |
| 0x7000e9bfe0 | 0xe00 | 1 | uses "%s %s" | string in the body |
| 0x7000e9cde0 | 0xc70 | 1 | uses "%s %s" | string in the body |
| 0x7000e9da50 | 0xd40 | 1 | SCREAM audio code | strings name the library |
| 0x7000e9e790 | 0xa24 | 1 | uses "%s %s" | string in the body |
| 0x7000e9fee0 | 0x240 | 1 | allocates and copies a list node with operator new/strcpy/memset | body read (batch 118) |
| 0x7000ea0120 | 0x280 | 9 | builds a list of LD16[x0+0x98] entries with operator new and strcpy | body read (batch 118) |
| 0x7000ea03a0 | 0x1040 | 1 | uses "2020" | string in the body |
| 0x7000ea13e0 | 0xf10 | 1 | uses "2020" | string in the body |
| 0x7000ea22f0 | 0xa30 | 1 | computes geometry with pow and sqrtf, calls f_7000ea2d20 | body read (batch 118) |
| 0x7000ea3128 | 0x738 | 2 | evaluates an interpolation curve with powf and float fused multiply-add | body read (batch 118) |
| 0x7000ea3860 | 0xea8 | 1 | large float model update calling f_7000ea4708, sqrtf and pow | body read (batch 118) |
| 0x7000ea51b0 | 0x180 | 2 | indexes a 16-byte-element array, growing it with operator new[] | body read (batch 118) |
| 0x7000ea5a9c | 0x44 | 1 | recursively frees a tree of nodes via free | body read (batch 118) |
| 0x7000ea5af0 | 0x1b8 | 1 | uses "STORYLINE_LOGO_TAB" | string in the body |
| 0x7000ea5d90 | 0x38 | 1 | frees member at +0x8 then clears a 16-byte field | body read (batch 118) |
| 0x7000ea6078 | 0x22c | 1 | uses "Starting Pitching Duel: %s %s vs %s %s" | string in the body |
| 0x7000ea62a4 | 0x28c | 1 | uses "Brooms out, %s seeking %d-game sweep" | string in the body |
| 0x7000ea6530 | 0xfb0 | 1 | uses "%s %s looks to snap %d-game losing streak on the mound" | string in the body |
| 0x7000ea74e0 | 0x1230 | 1 | uses "%s %s enters tie for league leading HR total (%d)" | string in the body |
| 0x7000ea8710 | 0x690 | 1 | uses "extra-inning " | string in the body |
| 0x7000ea8da0 | 0x908 | 1 | uses "%s last %d games: %2.1f Runs/Game, %s AVG, %d HR" | string in the body |
| 0x7000ea96a8 | 0x420 | 1 | uses "Possible postseason preview in early season matchup" | string in the body |
| 0x7000ea9ac8 | 0xe5c | 1 | uses "%s %s wins %s Pitcher of the Month Award" | string in the body |
| 0x7000eaa924 | 0x740 | 1 | uses "%s are %d-%d over their last %d games" | string in the body |
| 0x7000eab064 | 0xa20 | 1 | uses "%s and %s battle for Wild Card positioning" | string in the body |
| 0x7000eaba84 | 0x29c | 1 | uses "The Future is Now, MLB Draft gets underway" | string in the body |
| 0x7000eac2d0 | 0x100 | 2 | copies six arguments into a record at +0x24, calls f_7000eac850 | body read (batch 118) |
| 0x7000eac850 | 0x3ac | 11 | builds a 0x128-byte text record with new[], memset, strcpy, free | body read (batch 118) |
| 0x7000eacc58 | 0x4c | 3 | destructor: restores vtable at +0x98, frees +0xb8, calls f_70007e10f0 | body read (batch 118) |
| 0x7000eaccac | 0x24 | 0 | deleting destructor: calls f_7000eacc58 then frees the object | body read (batch 118) |
| 0x7000eaccd0 | 0x28 | 0 | adjusting deleting destructor for the +0x98 subobject, then free | body read (batch 118) |
| 0x7000eacd00 | 0xa0 | 1 | uses "GameLog Text Box" | string in the body |
| 0x7000eace64 | 0x44 | 0 | parses an integer argument with atoi and calls f_7000ead89c | body read (batch 118) |
| 0x7000eaceb4 | 0x1b0 | 0 | clamps index at +0xfc to 1..11 and strcmp-compares a name | body read (batch 118) |
| 0x7000ead064 | 0x9c | 0 | clamps index at +0xfc to 0..10 then strcmp-compares a name | body read (batch 118) |
| 0x7000ead120 | 0x138 | 1 | uses "STRATEGY_LABEL" | string in the body |
| 0x7000ead368 | 0x180 | 2 | uses "%s-%s (%d/%d)" | string in the body |
| 0x7000ead4e8 | 0x1c4 | 1 | constructor: installs vtable at +0x0 and memsets member state | body read (batch 118) |
| 0x7000ead700 | 0x24 | 0 | deleting destructor: calls f_7000ead6ac then frees the object | body read (batch 118) |
| 0x7000ead724 | 0x28 | 0 | adjusting deleting destructor for the +0x98 subobject, then free | body read (batch 118) |
| 0x7000ead74c | 0x28 | 0 | resets object: memset 0x2710 bytes at +0x278, clears +0x200 | body read (batch 118) |
| 0x7000ead89c | 0xe8 | 3 | uses "Strategy Text Box" | string in the body |
| 0x7000eadd54 | 0x24 | 0 | deleting destructor: calls f_7000eadd00 then frees the object | body read (batch 118) |
| 0x7000eadd78 | 0x28 | 0 | adjusting deleting destructor clearing +0xe0 before freeing | body read (batch 118) |
| 0x7000eae4b8 | 0xc | 0 | uses "GameLog" | string in the body |
| 0x7000eae570 | 0xc | 0 | uses "Controls" | string in the body |
| 0x7000eae5a0 | 0xc | 0 | uses "BattingOrder" | string in the body |
| 0x7000eae8dc | 0x24 | 0 | deleting destructor: calls f_7000eae8bc then frees the object | body read (batch 118) |
| 0x7000eaf0e0 | 0x44 | 0 | uses "BaseGroup" | string in the body |
| 0x7000eaf23c | 0xac | 1 | uses "TURN_OFF" | string in the body |
| 0x7000eaf2e8 | 0x1f8 | 2 | uses "BaseGroup" | string in the body |
| 0x7000eaf4e0 | 0xb0 | 1 | uses "TURN_OFF" | string in the body |
| 0x7000eaf590 | 0x474 | 1 | uses "Locator_HOME" | string in the body |
| 0x7000eafa04 | 0xc0 | 1 | uses "TEXT_OFF" | string in the body |
| 0x7000eafac4 | 0x44 | 1 | uses "TEXT_OFF" | string in the body |
| 0x7000eafb08 | 0x88 | 1 | uses "TEXT_ON" | string in the body |
| 0x7000eafbe0 | 0x30 | 0 | uses "UPDATE" | string in the body |
| 0x7000eafc20 | 0xc8 | 1 | uses "FEEDBACK_SUBTEXT" | string in the body |
| 0x7000eb0528 | 0x4f8 | 1 | uses "Waiting for score post to finish!!!!!!!!" | string in the body |
| 0x7000eb0a20 | 0x1d4 | 1 | uses ":%02d" | string in the body |
| 0x7000eb108c | 0xe4 | 5 | uses "UIOnline::IsScorePostDone Scorepost running" | string in the body |
| 0x7000eb1544 | 0x84 | 1 | uses "Please re-connect to the account the game was started with." | string in the body |
| 0x7000eb2ae0 | 0x180 | 2 | uses "Teammate has quit." | string in the body |
| 0x7000eb2c70 | 0x1fc | 1 | uses "OPPONENT_LEVEL_PROG" | string in the body |
| 0x7000eb2e6c | 0x290 | 1 | uses "UI\DisplayText" | string in the body |
| 0x7000eb3198 | 0x24 | 0 | deleting destructor: calls f_7000eb30fc then frees the object | body read (batch 118) |
| 0x7000eb31bc | 0x434 | 1 | uses ":%02d" | string in the body |
| 0x7000eb3668 | 0x52c | 1 | uses " TurnOFFMessageBox %d  " | string in the body |
| 0x7000eb3b94 | 0xbc | 7 | uses " TurnOFFMessageBox %d  " | string in the body |
| 0x7000eb3c50 | 0x14c | 5 | uses " TurnOnMessageBox %d  %d  " | string in the body |
| 0x7000eb3d9c | 0x320 | 1 | uses " TurnOFFMessageBox %d  " | string in the body |
| 0x7000eb4318 | 0x29c | 0 | uses "SelectButton2" | string in the body |
| 0x7000eb4724 | 0x14c | 0 | parses an argument with atoi then updates via f_700065efb0/f_700065f2e0 | body read (batch 118) |
| 0x7000eb4870 | 0x170 | 0 | parses an argument with atoi, calls f_7001868870 and f_700065f2e0 | body read (batch 118) |
| 0x7000eb49e0 | 0x15c | 0 | parses an argument with atoi then updates via f_700065efb0/f_700065f8e0 | body read (batch 118) |
| 0x7000eb4b3c | 0x1b8 | 0 | parses an argument with atoi, calls f_7001868870 and f_700065f2e0 | body read (batch 118) |
| 0x7000eb4cf4 | 0x1b8 | 0 | parses an argument with atoi, calls f_7001868870 and f_700065f2e0 | body read (batch 118) |
| 0x7000eb5294 | 0x12c | 0 | sets supported controller style 3 and initialises once | body read (batch 118) |
| 0x7000eb53f0 | 0x48 | 0 | parses an argument with atoi and sends it to f_70005e6b40 | body read (batch 118) |
| 0x7000eb5438 | 0x48 | 0 | parses an argument with atoi and sends it to f_70005e6b40 | body read (batch 118) |
| 0x7000eb54c0 | 0x70 | 1 | uses "DUMMY" | string in the body |
| 0x7000eb5628 | 0x24 | 0 | deleting destructor: calls f_7000eb5624 then frees the object | body read (batch 118) |
| 0x7000eb5654 | 0xc | 0 | uses "OnRamp_Panels" | string in the body |
| 0x7000eb57d0 | 0x10c0 | 1 | uses "Both Foul Poles" | string in the body |
| 0x7000eb6890 | 0x224 | 1 | grows a vector of 8-byte elements with operator new and memmove | body read (batch 118) |
| 0x7000eb6b74 | 0x144 | 1 | inserts into a vector using memcpy/memmove, operator new and delete | body read (batch 118) |
| 0x7000eb6e10 | 0x260 | 1 | allocates aligned storage with operator new, throwing bad_array_new_length | body read (batch 118) |
| 0x7000eb72b4 | 0xc | 0 | uses "GAME_STATE_STADIUM_CREATOR" | string in the body |
| 0x7000eb7380 | 0xc8 | 1 | uses "GAME_LINEUP_POSITION" | string in the body |
| 0x7000eb77d8 | 0xb4 | 0 | virtual voice-parameter setter with strlen check, calls f_7000df0f50 | body read (batch 118) |
| 0x7000eb788c | 0xac | 0 | virtual voice-parameter setter variant, calls f_7000df0f50 | body read (batch 118) |
| 0x7000eb79e0 | 0xbc | 0 | builds a path with f_7000497130, puts, clears flag at +0xa90 | body read (batch 118) |
| 0x7000eb7a9c | 0xe0 | 0 | prints with puts then builds a %s/%s path via f_7000497130 | body read (batch 118) |
| 0x7000eb7c64 | 0x24 | 0 | deleting destructor: calls f_70007e10f0 then frees the object | body read (batch 118) |
| 0x7000eb7c88 | 0xc | 0 | uses "TodaysGames" | string in the body |
| 0x7000eb7de8 | 0x34 | 1 | allocates one byte, constructs via f_7000eb7e68, stores at +0x478 | body read (batch 118) |
| 0x7000eb7e1c | 0x3c | 1 | destroys the object at +0x478 via f_7000eb7eb4 and free | body read (batch 118) |
| 0x7000eb9760 | 0x1a70 | 1 | uses "Pitcher in DH game does not get at-bats assigned." | string in the body |
| 0x7000ebb854 | 0xb0 | 1 | creates the object for slot +0x480 via operator new and f_70005e6830 | body read (batch 118) |
| 0x7000ebb904 | 0x90 | 1 | destroys slot +0x480: frees, unregisters id 0x11b | body read (batch 118) |
| 0x7000ebbc04 | 0x814 | 2 | uses "%s %s recorded an at bat in the %s: %s " | string in the body |
| 0x7000ebc418 | 0x198 | 1 | uses "%s %s recorded a removed at bat in the %s: %s due to an overturned cal" | string in the body |
| 0x7000ebc5b0 | 0x1ac | 2 | uses "%s %s recorded an at bat result (PINCH RUNNER) in the %s: %s " | string in the body |

</details>
<details>
<summary>0x7000ec0000 – 0x7000efffff · 113 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000ec037c | 0x28 | 1 | uses "onlineig" | string in the body |
| 0x7000ec4f1c | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000ec4f30 | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000ec4f44 | 0x1c | 2 | uses "vector" | string in the body |
| 0x7000ec4f70 | 0xcb4 | 1 | uses "HALF_INNING_TAB_INDEX" | string in the body |
| 0x7000ec5c24 | 0x3a00 | 1 | uses "Found Home!" | string in the body |
| 0x7000ec9624 | 0x84 | 2 | uses "%dst" | string in the body |
| 0x7000ec9ec0 | 0x7a8 | 1 | uses "Funky Muncy" | string in the body |
| 0x7000ecb164 | 0x19c | 0 | uses "ui\help" | string in the body |
| 0x7000ecda2c | 0x168 | 1 | uses "Manager Signals" | string in the body |
| 0x7000ecdc20 | 0x16c | 1 | uses "CHALLENGE_TIMER" | string in the body |
| 0x7000ecdd8c | 0x420 | 1 | uses "Manager Suggestion" | string in the body |
| 0x7000ece250 | 0x2dc | 1 | uses "ACCEPT_CONFIRM_BAR_VALUE" | string in the body |
| 0x7000ece52c | 0x570 | 1 | uses "Game %d Complete" | string in the body |
| 0x7000ecf0c8 | 0xa8 | 0 | uses "Quit" | string in the body |
| 0x7000ecf170 | 0x64 | 0 | uses "Retry" | string in the body |
| 0x7000ecf1d4 | 0x80 | 0 | uses "RetryTutorial" | string in the body |
| 0x7000ecf350 | 0x268 | 0 | uses "response" | string in the body |
| 0x7000ecf5b8 | 0xa4 | 1 | uses "Skip to Next Episode & Quit" | string in the body |
| 0x7000ecf6f8 | 0x1c | 1 | uses "ExitScreen" | string in the body |
| 0x7000ecf714 | 0xc0 | 4 | handles a storyline-failure selection and copies its label | body read (batch 119) |
| 0x7000ecf8c8 | 0xc | 0 | uses "MomentResult" | string in the body |
| 0x7000ecfd8c | 0x8c | 3 | uses "Exit" | string in the body |
| 0x7000ecfe18 | 0x20 | 1 | uses "ShowAutoPitching" | string in the body |
| 0x7000ecfe38 | 0x24 | 2 | uses "HideAutoPitching" | string in the body |
| 0x7000ecfe5c | 0x24 | 1 | uses "ShowAutoHitting" | string in the body |
| 0x7000ecfe80 | 0x24 | 2 | uses "HideAutoHitting" | string in the body |
| 0x7000ecfea4 | 0xdc | 3 | uses "PlayGoalChangeAnim" | string in the body |
| 0x7000ecff90 | 0x134 | 1 | uses "CHALLENGE_SCORE_NEXT" | string in the body |
| 0x7000ed0350 | 0x268 | 0 | uses "ATT_SCREEN: OptionsOnRamp. " | string in the body |
| 0x7000ed12b8 | 0x130 | 1 | shows the AutoPitching and AutoHitting rows, stores +0x1c | body read (batch 119) |
| 0x7000ed1738 | 0xc8 | 1 | hides the AutoPitching and AutoHitting rows, stores +0x1c | body read (batch 119) |
| 0x7000ed20d0 | 0xc | 0 | uses "GAME_STATE_OPTIONS_ON_RAMP" | string in the body |
| 0x7000ed3720 | 0xa10 | 1 | uses "%2.1f" | string in the body |
| 0x7000ed54b0 | 0x54 | 1 | waits for the score post and logs the waiting message | body read (batch 119) |
| 0x7000ed562c | 0x20c | 1 | uses "Do you still want to bring %s %s into the game?" | string in the body |
| 0x7000ed5838 | 0x78 | 1 | uses "Posting Result" | string in the body |
| 0x7000ed8c30 | 0x1be0 | 5 | uses "Sacrifice Bunt" | string in the body |
| 0x7000eda810 | 0x228 | 0 | builds the slugging-percentage percentile block | body read (batch 119) |
| 0x7000edab90 | 0x1b0 | 0 | builds the innings-pitched percentile block | body read (batch 119) |
| 0x7000edad40 | 0x120 | 1 | uses "mlb26" | string in the body |
| 0x7000edae60 | 0x120 | 1 | uses "mlb26" | string in the body |
| 0x7000edaf80 | 0xa50 | 0 | uses "%d-%d" | string in the body |
| 0x7000edcc20 | 0x3c0 | 2 | uses "%d for %d, %s" | string in the body |
| 0x7000edd920 | 0xe0 | 1 | uses "%d-%d-%d" | string in the body |
| 0x7000edea30 | 0x35c | 5 | formats a text line with sprintf and f_7001824b74 | body read (batch 120) |
| 0x7000edf394 | 0x170 | 0 | parses an int argument and builds a CROSS\Movies path | body read (batch 120) |
| 0x7000edf504 | 0x170 | 0 | parses an int argument and builds a CROSS\Movies path | body read (batch 120) |
| 0x7000edfbd0 | 0x3c | 0 | atoi argument forwarded to f_7000d4bec0 | body read (batch 120) |
| 0x7000edfc74 | 0xd8 | 0 | uses "DEFENSE" | string in the body |
| 0x7000edfd4c | 0x78 | 0 | checks byte +0x125 on two objects and logs no pitchers left | body read (batch 120) |
| 0x7000edfdc4 | 0x124 | 0 | uses "DEFENSE" | string in the body |
| 0x7000edffcc | 0x138 | 0 | guarded static initialisation calling f_70005398c0 | body read (batch 120) |
| 0x7000ee0614 | 0x4c | 0 | maps an atoi argument to 0x2bc and calls f_70005e6b40 | body read (batch 120) |
| 0x7000ee08d4 | 0x114 | 0 | uses "player_num" | string in the body |
| 0x7000ee09e8 | 0x50 | 0 | uses "right" | string in the body |
| 0x7000ee0a38 | 0x1e0 | 0 | uses "REGIONAL" | string in the body |
| 0x7000ee0c84 | 0x9c | 0 | uses "SECOND" | string in the body |
| 0x7000ee0d20 | 0x84 | 0 | looks up time_capsule_id and calls f_7000a6d050 | body read (batch 120) |
| 0x7000ee0e30 | 0x1940 | 1 | uses "1 Top Prospect in Lineup" | string in the body |
| 0x7000ee2770 | 0x1a8 | 2 | formats a line with sprintf via f_7001860370 and f_700185c0f0 | body read (batch 120) |
| 0x7000ee2918 | 0xc8 | 4 | uses "%dth" | string in the body |
| 0x7000ee2bb0 | 0x23c0 | 1 | uses "Projected Averages" | string in the body |
| 0x7000ee4f70 | 0x2f4 | 1 | copies one of two strings with tail strcpy | body read (batch 120) |
| 0x7000ee52d0 | 0xbc | 0 | reads an atoi argument and copies it with strncpy | body read (batch 120) |
| 0x7000ee538c | 0x186c | 0 | uses "Transitions\Theme%d\TransPlayer_MLBTheShow" | string in the body |
| 0x7000ee71dc | 0x34 | 0 | atoi argument forwarded to f_7000ee7210 | body read (batch 120) |
| 0x7000ee7eb4 | 0xd8 | 1 | after f_7000d1fdec test fires ACT_SHOW_BASERUNNING_MSG | body read (batch 120) |
| 0x7000ee8970 | 0x352c | 1 | uses "OSD_MOVIE_FILE_NAME" | string in the body |
| 0x7000eebef8 | 0x24 | 0 | deleting destructor calling f_7000eebed8 then free | body read (batch 120) |
| 0x7000eebf38 | 0xc828 | 0 | uses "ncParams->syncUnit == SND_SYNC_UNIT_MARKER" | string in the body |
| 0x7000ef8760 | 0x4a0 | 1 | uses " %s %d, %s %d (F%d)" | string in the body |
| 0x7000ef8c00 | 0x46c | 1 | uses "NO DECISION" | string in the body |
| 0x7000ef906c | 0x254 | 1 | uses "Series Tied %d-%d" | string in the body |
| 0x7000ef92c0 | 0xd0 | 1 | measures the string at x0 with strlen before copying | body read (batch 120) |
| 0x7000ef9390 | 0xd8 | 4 | replaces a string using operator new[], strcpy and free | body read (batch 120) |
| 0x7000ef9500 | 0x358 | 0 | uses "RSZblank%d" | string in the body |
| 0x7000ef9878 | 0x130 | 0 | computes an atan2f direction and returns 6 or 7 | body read (batch 120) |
| 0x7000ef99a8 | 0x28 | 0 | logs an int pair via f_7000f43efc using format %d for %d | body read (batch 120) |
| 0x7000ef99d0 | 0x60 | 1 | uses "OnlinePause" | string in the body |
| 0x7000ef9a84 | 0x24 | 0 | deleting destructor calling f_7000ef9a30 then free | body read (batch 120) |
| 0x7000ef9aa8 | 0x28 | 0 | secondary deleting destructor on this-0x98 then free | body read (batch 120) |
| 0x7000ef9ad4 | 0x164 | 1 | uses "RPM_CenterField1" | string in the body |
| 0x7000ef9d68 | 0x14 | 1 | uses "ACT_UPDATE_ONLINE_TIMER" | string in the body |
| 0x7000ef9dbc | 0xc | 0 | uses "OnlinePause" | string in the body |
| 0x7000ef9f30 | 0xe0 | 1 | uses "BASE_TAB_IGNORE_INNING" | string in the body |
| 0x7000efa6c8 | 0x38 | 1 | copies at most 0x7f bytes then strcat | body read (batch 120) |
| 0x7000efa710 | 0x554 | 1 | uses "MOMENT_CRITERIA_PROGRESS" | string in the body |
| 0x7000efac64 | 0x122c | 1 | uses " Plate Appearances" | string in the body |
| 0x7000efbf20 | 0x130 | 1 | walks +0xfd0 records and adds an On Base entry | body read (batch 120) |
| 0x7000efc268 | 0xf4 | 1 | measures a string then memmoves to insert characters | body read (batch 120) |
| 0x7000efc35c | 0x104 | 1 | assigns a string with memmove then calls f_7000efc5ac | body read (batch 120) |
| 0x7000efc470 | 0x118 | 1 | uses "SLICE_SELECTED_TAB" | string in the body |
| 0x7000efc85c | 0x138 | 1 | clears 0x60 bytes of fields then copies a label with strncpy | body read (batch 120) |
| 0x7000efd130 | 0x24 | 0 | deleting destructor: sets state +0x98=4 and clears +0xa4 | body read (batch 120) |
| 0x7000efd1a8 | 0x7c | 0 | parses an int argument with atoi into a request record | body read (batch 120) |
| 0x7000efd224 | 0x90 | 0 | atoi argument then calls f_7000efd610 | body read (batch 120) |
| 0x7000efd354 | 0x54 | 0 | atoi argument combined with member +0xb8 then f_7000efd894 | body read (batch 120) |
| 0x7000efd3e4 | 0x48 | 0 | atoi argument forwarded to f_7000efc994 | body read (batch 120) |
| 0x7000efd518 | 0xf8 | 1 | uses "ACT_INCR_OPTION" | string in the body |
| 0x7000efd964 | 0xc | 0 | uses "IG_Wheel" | string in the body |
| 0x7000efd9f0 | 0x38 | 1 | uses "SHIFT" | string in the body |
| 0x7000efde00 | 0x6c | 1 | constructor: memsets a member and tail-calls f_7000efde6c | body read (batch 120) |
| 0x7000efe200 | 0x24 | 0 | deleting destructor calling f_7000efe1ac then free | body read (batch 120) |
| 0x7000efe224 | 0x28 | 0 | secondary deleting destructor on this-0x98 then free | body read (batch 120) |
| 0x7000efe394 | 0xb8 | 0 | uses "default" | string in the body |
| 0x7000efe44c | 0xdc | 0 | strcmps the argument against a table name then dispatches | body read (batch 120) |
| 0x7000efe528 | 0x40 | 0 | stores an atoi argument in byte +0xe2 | body read (batch 120) |
| 0x7000efe8ec | 0x44 | 0 | stores an atoi argument in byte +0xe0 | body read (batch 120) |
| 0x7000efe930 | 0x40 | 0 | stores an atoi argument in byte +0xe4 | body read (batch 120) |
| 0x7000efef04 | 0xc | 0 | uses "QUICKSHIFT" | string in the body |
| 0x7000efefc0 | 0x54c | 1 | uses "HEADLINE_LOGO_TAB" | string in the body |
| 0x7000eff530 | 0x100c | 1 | uses "%d-%d (%s in %s)" | string in the body |

</details>
<details>
<summary>0x7000f00000 – 0x7000f3ffff · 210 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000f00b90 | 0x3d4 | 3 | uses "PreGameShowInactive" | string in the body |
| 0x7000f00f6c | 0x24 | 0 | deleting destructor calling f_7000f00b90 then free | body read (batch 120) |
| 0x7000f00f90 | 0x28 | 0 | secondary deleting destructor on this-0x98 then free | body read (batch 120) |
| 0x7000f00fe8 | 0x100 | 0 | formats the Last percent-d Games line by state +0xf8 | body read (batch 120) |
| 0x7000f01154 | 0x4c | 0 | stores an atoi argument at +0xf8 | body read (batch 120) |
| 0x7000f011b4 | 0x4c | 0 | stores an atoi argument at +0x100 after clearing +0xfc | body read (batch 120) |
| 0x7000f013cc | 0x68 | 1 | initialises panel state and formats Series Tied percent-d-percent-d | body read (batch 120) |
| 0x7000f01434 | 0x12c | 1 | uses "Series Tied %d-%d" | string in the body |
| 0x7000f01560 | 0xf00 | 1 | uses "between AA/AAA" | string in the body |
| 0x7000f02460 | 0x8b0 | 1 | uses "Season hasn't started" | string in the body |
| 0x7000f02d10 | 0x290 | 1 | clears stat arrays and formats Last percent-d Appearances | body read (batch 120) |
| 0x7000f03164 | 0x29c | 1 | uses "%d RBI, " | string in the body |
| 0x7000f03400 | 0x9e8 | 1 | uses "Last %d Games: %s AVG, %s OPS, %d HR, %d RBI" | string in the body |
| 0x7000f03de8 | 0x1108 | 1 | uses "Last %d Appearances: %s IP, %s ERA, %s WHIP, %d K, %d BB" | string in the body |
| 0x7000f04ef0 | 0x1840 | 1 | uses " against LHP" | string in the body |
| 0x7000f06730 | 0x1a0 | 1 | uses "%d-%d" | string in the body |
| 0x7000f068d0 | 0x3b0 | 1 | uses "esult.GetResult() failed (returned %i) " | string in the body |
| 0x7000f06c80 | 0x230 | 3 | allocates a 0x2a30-byte array and fills it via f_7000f09120 | body read (batch 120) |
| 0x7000f07678 | 0xdc4 | 1 | uses "Struggling at the plate, but elite pinch run option" | string in the body |
| 0x7000f0843c | 0x39c | 1 | uses "High pitch count yesterday, but was rested prior, usable arm" | string in the body |
| 0x7000f087d8 | 0x754 | 1 | uses "Facing an opener, work counts and punish the whole bullpen" | string in the body |
| 0x7000f08f54 | 0xc | 0 | uses "PreGameShow" | string in the body |
| 0x7000f08f90 | 0x148 | 2 | reallocates a buffer with operator new[], memset and free | body read (batch 120) |
| 0x7000f09120 | 0x8b0 | 3 | deep-copies a record: strcpy strings and operator new[] | body read (batch 120) |
| 0x7000f099e0 | 0x61c | 1 | uses "CURRENT_TEAM_AWAY_SCORE_HL" | string in the body |
| 0x7000f09ffc | 0xe4c | 1 | uses "Scores and content provided to you by MLB The Show" | string in the body |
| 0x7000f0aeb0 | 0x1ac | 1 | destructor clearing members then freeing the object | body read (batch 120) |
| 0x7000f0b138 | 0x28 | 0 | deleting destructor calling f_7000f0aeb0 then free | body read (batch 120) |
| 0x7000f0b160 | 0x850 | 1 | uses "^c23^" | string in the body |
| 0x7000f0b9b0 | 0x140 | 0 | bounds-checks an atoi argument below 3 then f_7000898620 | body read (batch 120) |
| 0x7000f0bd7c | 0xb8 | 0 | uses "Modifiable_Scroll_Text" | string in the body |
| 0x7000f0be34 | 0xc8 | 0 | uses "Headline_Scroll_Text" | string in the body |
| 0x7000f0befc | 0x50 | 0 | atoi argument handled against state +0xe4 == 2 | body read (batch 120) |
| 0x7000f0c0bc | 0x4c | 1 | uses "ACT_HEADLINE_SCROLLING_TEXT" | string in the body |
| 0x7000f0c108 | 0x39c | 1 | uses "ACT_PLAY_MODIFIABLE_TO_SCORES" | string in the body |
| 0x7000f0c4a4 | 0x30 | 1 | uses "ACT_PLAY_SCORES_TO_STANDINGS" | string in the body |
| 0x7000f0c4d4 | 0x30 | 1 | uses "ACT_STANDINGS_TO_LEADERS" | string in the body |
| 0x7000f0c504 | 0x78 | 1 | uses "ACT_LEADERS_TO_MODIFIABLE" | string in the body |
| 0x7000f0c5f0 | 0x97c | 2 | large panel build copying records from +0xc40 | body read (batch 120) |
| 0x7000f0cf6c | 0x1f4 | 1 | uses "%s EST" | string in the body |
| 0x7000f0d160 | 0x560 | 1 | uses "W: %s (%d-%d)  L: %s (%d-%d)  S: %s (%d)" | string in the body |
| 0x7000f0d6c0 | 0x6f0 | 1 | rebuilds a 0x120-stride string array with new[], strcpy, free | body read (batch 120) |
| 0x7000f0ddb0 | 0x820 | 1 | uses "PROJ. FINISH" | string in the body |
| 0x7000f0e5d0 | 0x180 | 1 | allocates records and fills them via f_7000f106d0 | body read (batch 120) |
| 0x7000f0e750 | 0xb10 | 1 | uses "PROJ. LEADERS" | string in the body |
| 0x7000f0f260 | 0x160 | 1 | allocates records and fills them via f_7000f10814 | body read (batch 120) |
| 0x7000f0f3c0 | 0x6c0 | 1 | uses "%s%d. %s%s %s (%s) - %s  " | string in the body |
| 0x7000f1042c | 0x25c | 0 | uses "PresSideSlab" | string in the body |
| 0x7000f10968 | 0x730 | 0 | uses "ACT_BullpenExitToGame" | string in the body |
| 0x7000f11098 | 0x77c | 0 | uses "Bullpen_CoopNonCapt" | string in the body |
| 0x7000f11824 | 0x1c8 | 0 | tests three predicates then builds substitution prompts | body read (batch 121) |
| 0x7000f119ec | 0xe8 | 0 | uses "Bullpen_Table" | string in the body |
| 0x7000f11d5c | 0x174 | 1 | uses "ACT_SET_PITCH_TYPES_BP" | string in the body |
| 0x7000f1201c | 0x22c | 1 | uses "ACT_BullpenExitToGame" | string in the body |
| 0x7000f12790 | 0x7b4 | 1 | uses "BULLPEN_HOT_COLD" | string in the body |
| 0x7000f130f0 | 0x390 | 0 | uses "ACT_BullpenExitToGame" | string in the body |
| 0x7000f13480 | 0x344 | 1 | uses "Cancel scheduling of selected pitcher to come into the game." | string in the body |
| 0x7000f13944 | 0x10f4 | 1 | uses "Suggested (Warm)" | string in the body |
| 0x7000f14c00 | 0xb4 | 0 | uses "ACT_SET_PITCH_TYPES_BP" | string in the body |
| 0x7000f14cb4 | 0xc0 | 0 | uses "ACT_SET_PITCH_TYPES_BP" | string in the body |
| 0x7000f14eac | 0x6e4 | 3 | uses "Replacing %s %s will cancel Player Lock mode." | string in the body |
| 0x7000f15590 | 0x13f0 | 1 | uses "Do you schedule %s %s to come into the game or sit %s down?" | string in the body |
| 0x7000f16980 | 0x6e0 | 2 | uses "Relievers" | string in the body |
| 0x7000f17060 | 0x3c0 | 3 | uses "Bullpen_Table" | string in the body |
| 0x7000f17ae8 | 0xec | 1 | uses "ACT_Slot2Out" | string in the body |
| 0x7000f17c4c | 0x1c | 1 | uses "ACT_BullpenExitToGame" | string in the body |
| 0x7000f17c74 | 0xc | 0 | uses "Bullpen" | string in the body |
| 0x7000f17e20 | 0xe4 | 1 | uses "BEST_DUEUP_PLAYER" | string in the body |
| 0x7000f183a8 | 0x378 | 1 | uses "%d RBI" | string in the body |
| 0x7000f18720 | 0x60c | 2 | uses " - %s, %s" | string in the body |
| 0x7000f18d2c | 0x368 | 1 | uses "Three Plate Appearances:" | string in the body |
| 0x7000f19140 | 0x2ac | 7 | uses "%s, %s^n^%s" | string in the body |
| 0x7000f193ec | 0x14c | 1 | walks +0x348 list formatting %s(E%d) labels | body read (batch 121) |
| 0x7000f19778 | 0x88 | 0 | creates ClosedCaption element under manager | body read (batch 121) |
| 0x7000f19850 | 0x29c | 1 | uses "NUM_FIELD_RESULTS" | string in the body |
| 0x7000f19b10 | 0x4cc | 1 | uses "%d RBI" | string in the body |
| 0x7000f1a0a0 | 0x4b0 | 1 | uses "HLP_%d" | string in the body |
| 0x7000f1a550 | 0x408 | 1 | uses "HL_%d" | string in the body |
| 0x7000f1a958 | 0x3c | 0 | queries score then calls f_700047af10 ("%d-%d") | body read (batch 121) |
| 0x7000f1a994 | 0x40 | 0 | uses "ACT_SR_EXIT" | string in the body |
| 0x7000f1a9d4 | 0xc4 | 0 | dispatches RTTS table or PlayerCard view by argument count | body read (batch 121) |
| 0x7000f1ab18 | 0xa4 | 1 | uses "RTTS_SR_Table" | string in the body |
| 0x7000f1abe0 | 0xc | 0 | uses "RTTSSummary" | string in the body |
| 0x7000f1ac34 | 0xc | 0 | uses "RTTS Scouting Report" | string in the body |
| 0x7000f1aee0 | 0x90c | 1 | uses "CONTACT_TITLE_STR" | string in the body |
| 0x7000f1b938 | 0x135c | 1 | uses "MY PITCHING TRENDS" | string in the body |
| 0x7000f1cc94 | 0x9e4 | 0 | uses "OnlineChatView" | string in the body |
| 0x7000f1dab0 | 0x18 | 0 | calls Target handler f_7000f1e410 and returns 0 | body read (batch 121) |
| 0x7000f1dae4 | 0x1e8 | 0 | destructor: releases pitcher quirks then frees | body read (batch 121) |
| 0x7000f1dccc | 0x150 | 1 | uses "GetNumberOfActivePitcherQuirks" | string in the body |
| 0x7000f1e218 | 0x78 | 0 | handles key codes 0x13f/0x47, moves focus by 0.5 | body read (batch 121) |
| 0x7000f1e32c | 0xe4 | 1 | uses "ACT_EXIT" | string in the body |
| 0x7000f1e410 | 0x150 | 2 | uses "Target" | string in the body |
| 0x7000f1e644 | 0x68 | 2 | checks input 0x5b then triggers ACT_PITCHER_BATTER_BARS_OUT | body read (batch 121) |
| 0x7000f1e6ac | 0x64 | 5 | checks input 0x5b and returns bars-hidden flag | body read (batch 121) |
| 0x7000f1e9a4 | 0x10 | 1 | forwards subobject +0x88 to action handler f_7000f0c108 | body read (batch 121) |
| 0x7000f1e9b4 | 0x60 | 1 | if f_7001824b74(0x13)==6, locks mutex and calls f_7000a1e2a0 | body read (batch 121) |
| 0x7000f1ebb8 | 0x5c | 2 | uses "ClosedCaption" | string in the body |
| 0x7000f1edb0 | 0x38 | 1 | uses "IS_PLAYING" | string in the body |
| 0x7000f1f764 | 0x2c | 0 | triggers SELECT_RETREAT when manager +0xaa0 set | body read (batch 121) |
| 0x7000f1f918 | 0x368 | 1 | uses "You must have a minimum of^n^1 second for recording." | string in the body |
| 0x7000f1fcf0 | 0x5cc | 0 | uses "^c%d^" | string in the body |
| 0x7000f203b4 | 0x238 | 0 | uses "KSlc" | string in the body |
| 0x7000f207b8 | 0x150 | 1 | uses "AllStar_Exit" | string in the body |
| 0x7000f20920 | 0x2dc | 1 | uses "WINNER_TEAM_NAME" | string in the body |
| 0x7000f20c20 | 0x510 | 1 | uses "The %s League won today's All-Star Game." | string in the body |
| 0x7000f21138 | 0x164 | 2 | uses "DynamicLoadingScreens_IG" | string in the body |
| 0x7000f212cc | 0xc | 0 | uses "LoadingScreens_IG" | string in the body |
| 0x7000f21430 | 0x954 | 0 | uses "Field_Small_1BtoHome" | string in the body |
| 0x7000f22040 | 0x354 | 1 | uses "CR_PLYR_STAT_STR" | string in the body |
| 0x7000f22394 | 0x24 | 2 | delegates to PLAYOFF STATS builder | body read (batch 121) |
| 0x7000f223b8 | 0xc7c | 1 | uses "PLAYOFF STATS" | string in the body |
| 0x7000f23034 | 0xc | 0 | uses "Career Players Last Game" | string in the body |
| 0x7000f23194 | 0x4c | 0 | builds save and stat text rows after clearing +0x270 | body read (batch 121) |
| 0x7000f23240 | 0x1f4 | 1 | uses "WINNING_SPACE_TAB" | string in the body |
| 0x7000f23980 | 0x610 | 1 | uses "SAVE: %s %s (%d)" | string in the body |
| 0x7000f23f90 | 0x86c | 1 | uses "Save ^n^%s %s" | string in the body |
| 0x7000f247fc | 0x1f4 | 1 | uses "IP %s H %d SO %d BB %d ER %d" | string in the body |
| 0x7000f24ba8 | 0x1ac | 1 | uses "%d ER, " | string in the body |
| 0x7000f24d78 | 0xc | 0 | uses "LS_FinalLineScore" | string in the body |
| 0x7000f24fa0 | 0x38 | 1 | uses "COMBINE_DAY" | string in the body |
| 0x7000f25138 | 0xc | 0 | uses "LS_RttsCombineMode" | string in the body |
| 0x7000f25dc4 | 0xb8 | 1 | uses "Pitcher Pitch Count OSD: %d (%d-%d)" | string in the body |
| 0x7000f263b0 | 0x50 | 0 | looks up challenge then calls HideChallenge | body read (batch 121) |
| 0x7000f26824 | 0x690 | 0 | uses "%d mph" | string in the body |
| 0x7000f271a0 | 0x168 | 1 | uses "NUM_OFFENSE_ROWS" | string in the body |
| 0x7000f27400 | 0x404 | 1 | uses "Cancel Pitcher Action" | string in the body |
| 0x7000f27b50 | 0xb0 | 0 | uses "MM_OFF_OUT" | string in the body |
| 0x7000f27d4c | 0x1bc | 0 | reads walkup state then calls f_700108b500 | body read (batch 121) |
| 0x7000f28640 | 0x4c | 1 | uses "Exit" | string in the body |
| 0x7000f2868c | 0x44 | 1 | uses "Exit" | string in the body |
| 0x7000f29804 | 0x17c | 2 | when active calls f_700108b500 then f_7000f286d0 | body read (batch 121) |
| 0x7000f29fc0 | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000f2a0a0 | 0x4c | 0 | uses "Pausemenu screen inactive" | string in the body |
| 0x7000f2a57c | 0xcc | 0 | uses "concede" | string in the body |
| 0x7000f2a8ac | 0x40 | 0 | checks +0x69d then calls f_7000f32cb4 with 0x20 | body read (batch 121) |
| 0x7000f2a8ec | 0x18 | 0 | calls home run handler f_7000f33780 | body read (batch 121) |
| 0x7000f2a948 | 0x4c | 0 | uses "Menu" | string in the body |
| 0x7000f2a9b8 | 0x40 | 0 | sets +0x388=10, virtual slot 0x80(9), calls f_7001091fb4 | body read (batch 121) |
| 0x7000f2ac3c | 0x124 | 0 | uses "ACT_MM_Mound_Visit" | string in the body |
| 0x7000f2b270 | 0x34 | 0 | atoi(argument) then nn::hid::SetSupportedNpadStyleSet | body read (batch 122) |
| 0x7000f2b4d0 | 0x328 | 0 | uses "player_complaint.create" | string in the body |
| 0x7000f2bc50 | 0x1e4 | 0 | uses "PITCHER" | string in the body |
| 0x7000f2be78 | 0x74 | 0 | when +0x330 set, f_7000d8af28 then BoxScore handler f_70004eb59c | body read (batch 122) |
| 0x7000f2bf7c | 0x12c | 0 | uses "MoveDefensivePositioning" | string in the body |
| 0x7000f2c344 | 0x98 | 2 | uses "HelpDescription" | string in the body |
| 0x7000f2c424 | 0x200 | 0 | uses "WindArrows" | string in the body |
| 0x7000f2cea0 | 0xc1c | 1 | uses "LINEUP_FROM_TEAM_POS_STR" | string in the body |
| 0x7000f2ddf4 | 0x222c | 1 | uses "Quick Manage" | string in the body |
| 0x7000f30a58 | 0x1c8 | 2 | uses "Next Appearance" | string in the body |
| 0x7000f31edc | 0x584 | 0 | uses "ACT_DELETE_HDD_FILES" | string in the body |
| 0x7000f324a0 | 0x144 | 1 | uses "SET_SCR_DISPLAY_NAME_OVERRIDE" | string in the body |
| 0x7000f32688 | 0x88 | 2 | uses "ForcedExit" | string in the body |
| 0x7000f32710 | 0x44 | 0 | uses "Pause Menu activated" | string in the body |
| 0x7000f32754 | 0x44 | 0 | uses "Pause Menu deactivated" | string in the body |
| 0x7000f327f8 | 0x2d8 | 0 | uses "complaint_type" | string in the body |
| 0x7000f32cb4 | 0x8ec | 16 | uses "Do you want to simulate to the end of the game?" | string in the body |
| 0x7000f33780 | 0x550 | 1 | uses "home run" | string in the body |
| 0x7000f3414c | 0x288 | 4 | handles PauseMenu option via f_7000f25f3c and f_700066cdf0 | body read (batch 122) |
| 0x7000f34460 | 0x60 | 4 | uses "ACT_EXIT_ONLINE_SCREEN" | string in the body |
| 0x7000f344c0 | 0x44 | 1 | uses "ACT_SWITCH_PITCHER" | string in the body |
| 0x7000f34504 | 0x50 | 3 | uses "ACT_MM_BULLPEN" | string in the body |
| 0x7000f34554 | 0x44 | 2 | uses "ACT_MM_PINCH_HIT" | string in the body |
| 0x7000f34894 | 0x7c | 1 | uses "ACT_MM_MOUND_VISIT" | string in the body |
| 0x7000f34e40 | 0x1a0 | 2 | maps currency id up to 0xb through table +0x2d6, calls f_7000f3d960 | body read (batch 122) |
| 0x7000f35140 | 0x1c | 1 | uses "ACT_SAVE_GAME" | string in the body |
| 0x7000f35684 | 0xe0 | 2 | post-game screen: sets +0x3a3, formats pitching line via f_7000f35764 | body read (batch 122) |
| 0x7000f35764 | 0x504 | 2 | uses "IP %s H %d SO %d BB %d ER %d" | string in the body |
| 0x7000f35c68 | 0x118 | 1 | game-over: tests f_7000f35d80, sets +0x68c=2, formats text | body read (batch 122) |
| 0x7000f35d80 | 0x5a0 | 1 | uses ", %d HR" | string in the body |
| 0x7000f36320 | 0x60 | 1 | uses "ACT_INJURY_SUB" | string in the body |
| 0x7000f364c4 | 0x48 | 1 | uses "ACT_MM_BULLPEN" | string in the body |
| 0x7000f3650c | 0x14 | 1 | uses "ACT_INJURY_SUB" | string in the body |
| 0x7000f36520 | 0x18 | 1 | uses "ACT_Set_DoubleSwitch" | string in the body |
| 0x7000f3667c | 0x284 | 16 | runs ACT_DEF_POS_EXIT_MENU action when flag +0x1fc8 is set | body read (batch 122) |
| 0x7000f36900 | 0x12c | 1 | dispatches ACT_BullpenExitToGame through f_7000f1201c when +0x1fc8 set | body read (batch 122) |
| 0x7000f36a2c | 0x74 | 0 | uses "MovieSprite" | string in the body |
| 0x7000f36aa0 | 0x80 | 0 | uses "MovieSprite" | string in the body |
| 0x7000f36cfc | 0xc8 | 1 | uses "MY PITCHING TRENDS" | string in the body |
| 0x7000f37070 | 0xc | 0 | uses "Pause_Root" | string in the body |
| 0x7000f370a8 | 0xc | 0 | uses "eTutorialMoviePlayerClient" | string in the body |
| 0x7000f370bc | 0xc | 0 | uses "eTutorialMoviePlayerClient" | string in the body |
| 0x7000f37360 | 0x3dc | 1 | uses "TS_P%d_%s_BOT_INIT" | string in the body |
| 0x7000f37744 | 0x94 | 0 | uses "AWAY" | string in the body |
| 0x7000f377d8 | 0x274 | 0 | uses "TS_CONTROLLER_BR" | string in the body |
| 0x7000f37a4c | 0x2d4 | 0 | uses "TS_CONTROLLER_M%d" | string in the body |
| 0x7000f38860 | 0x4a8 | 3 | large controller handler driving TS_CONTROLLER slots via f_70002030d0 | body read (batch 122) |
| 0x7000f38d08 | 0xc | 0 | uses "TeamSelectGame" | string in the body |
| 0x7000f396c0 | 0x118 | 1 | uses "NUM_INF_SHIFTS" | string in the body |
| 0x7000f397fc | 0x714 | 1 | uses "Saved Shift (Custom)" | string in the body |
| 0x7000f39f10 | 0xd10 | 2 | saves custom shift via virtual f_70000c4290 and operator new[] | body read (batch 122) |
| 0x7000f3b758 | 0x68 | 0 | uses "ACT_EXIT_DP" | string in the body |
| 0x7000f3b7c0 | 0x68 | 0 | uses "ACT_EXIT_DP" | string in the body |
| 0x7000f3b838 | 0x730 | 1 | uses "ACT_DEF_POS_EXIT_MENU" | string in the body |
| 0x7000f3bf68 | 0x27c | 8 | defensive alignment coordinator: clamps record index +0x124 to 9 | body read (batch 122) |
| 0x7000f3c1e4 | 0x88 | 1 | uses "ACT_DEF_POS_EXIT_MENU" | string in the body |
| 0x7000f3c26c | 0x86c | 7 | uses "the left fielder " | string in the body |
| 0x7000f3cad8 | 0xd0 | 1 | uses "ACT_DEF_POS_EXIT_MENU" | string in the body |
| 0x7000f3cc48 | 0xa8 | 0 | uses "DEF_POS_Table1" | string in the body |
| 0x7000f3ccf0 | 0x4c0 | 0 | uses "DEF_POS_Table1" | string in the body |
| 0x7000f3d1b0 | 0xe0 | 0 | uses "ACT_DEF_POS_EXIT_MENU" | string in the body |
| 0x7000f3d298 | 0x18 | 0 | calls f_7000f3c26c (left fielder text) and returns 0 | body read (batch 122) |
| 0x7000f3d2b0 | 0x15c | 0 | uses "ACT_RESET_TO_CURRENT" | string in the body |
| 0x7000f3d40c | 0x14c | 0 | uses "ACT_RESET_TO_CURRENT" | string in the body |
| 0x7000f3d8f4 | 0x6c | 0 | uses "DefPositioning" | string in the body |
| 0x7000f3d960 | 0x360 | 3 | rebuilds defensive positioning: resets +0x234/+0x120, calls f_7000f3dd2c | body read (batch 122) |
| 0x7000f3dcc0 | 0x6c | 0 | uses "DefPositioning" | string in the body |
| 0x7000f3f6d4 | 0x84 | 1 | uses "ACT_DEF_POS_EXIT_MENU" | string in the body |
| 0x7000f3f87c | 0xc | 0 | uses "DefPositioning" | string in the body |
| 0x7000f3fea0 | 0x614 | 1 | uses "PITCH_COUNT_STRIKES" | string in the body |

</details>
<details>
<summary>0x7000f40000 – 0x7000f7ffff · 140 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000f404d8 | 0x17f4 | 1 | uses "PROFILE async file write COMPLETE " | string in the body |
| 0x7000f41e64 | 0x358 | 1 | uses ", %d 3B" | string in the body |
| 0x7000f421bc | 0x290 | 1 | uses "Pitch %d" | string in the body |
| 0x7000f43240 | 0xe0 | 0 | uses "ACT_PB_HANDEDNESS" | string in the body |
| 0x7000f43320 | 0x140 | 0 | uses "BATTERANALYSIS" | string in the body |
| 0x7000f43460 | 0x108 | 0 | uses "PITCHERANALYSIS" | string in the body |
| 0x7000f436a8 | 0x70 | 0 | stores atoi at +0x134 then updates BatText and Zone_%d widgets | body read (batch 122) |
| 0x7000f43718 | 0xa8 | 0 | stores atoi at +0x138, updates Zone_%d text, sets +0x144 | body read (batch 122) |
| 0x7000f437dc | 0x44 | 0 | atoi(argument) then ACT_PB_HANDEDNESS handler f_7000f448c0 | body read (batch 122) |
| 0x7000f43820 | 0x2ac | 1 | uses "ACT_BATTER_TO_AVG" | string in the body |
| 0x7000f43acc | 0x34 | 1 | uses "ACT_EXIT_PB_STATS" | string in the body |
| 0x7000f43b00 | 0x2b8 | 4 | uses "Zone_%d" | string in the body |
| 0x7000f43dc0 | 0x13c | 2 | edits defensive alignment and formats text via f_7000f43efc | body read (batch 122) |
| 0x7000f43efc | 0x9c4 | 4 | uses "%d for %d" | string in the body |
| 0x7000f448c0 | 0x3b4 | 1 | uses "ACT_PB_HANDEDNESS" | string in the body |
| 0x7000f44c74 | 0x5bc | 8 | uses "BatText" | string in the body |
| 0x7000f45a50 | 0x314 | 1 | uses "PitchHistory_%d" | string in the body |
| 0x7000f460f4 | 0xc | 0 | uses "PitcherBatterStatus" | string in the body |
| 0x7000f46170 | 0x274 | 0 | formats label with snprintf from fields of +0xde8 | body read (batch 123) |
| 0x7000f46470 | 0x204 | 1 | uses "PLAYER_TEAM_INX" | string in the body |
| 0x7000f46848 | 0xc | 0 | uses "PlayerOfTheGame" | string in the body |
| 0x7000f469c0 | 0x36c | 1 | uses "NUM_PITCHERS_IN_PEN" | string in the body |
| 0x7000f46d50 | 0xb0c | 1 | uses "OPPONENT'S BULLPEN" | string in the body |
| 0x7000f47e78 | 0xd8 | 0 | parses int argument with atoi, then three setters | body read (batch 123) |
| 0x7000f47f94 | 0x18c | 0 | uses "@@A@@AAAAAAAAAAAAAA" | string in the body |
| 0x7000f4877c | 0xc | 0 | uses "GoToMenu" | string in the body |
| 0x7000f489b0 | 0x108 | 0 | uses "FILTERED RESULTS" | string in the body |
| 0x7000f48de8 | 0x4c | 0 | uses "ReplayVault" | string in the body |
| 0x7000f48e34 | 0x108 | 0 | uses "SELECTED REPLAYS" | string in the body |
| 0x7000f48f60 | 0x188 | 1 | uses "RV_FILTER_REPLAY_TYPE" | string in the body |
| 0x7000f4910c | 0x364 | 1 | uses "All Players" | string in the body |
| 0x7000f49470 | 0x130 | 1 | uses "All Plays" | string in the body |
| 0x7000f495a0 | 0x14c | 3 | uses "no description available" | string in the body |
| 0x7000f496ec | 0x148 | 1 | uses "not set" | string in the body |
| 0x7000f49834 | 0xc8 | 1 | uses "not set" | string in the body |
| 0x7000f49a30 | 0x38c | 4 | rebuilds replay list, measuring strings with strlen | body read (batch 123) |
| 0x7000f49dbc | 0x130 | 1 | uses "RV_ExitSprite" | string in the body |
| 0x7000f49ef4 | 0xd8 | 0 | uses "By_FilterFocusSprite" | string in the body |
| 0x7000f49fcc | 0xd8 | 0 | uses "By_FilterFocusSprite" | string in the body |
| 0x7000f4a0a4 | 0x12c | 2 | uses "batter not found" | string in the body |
| 0x7000f4a5b8 | 0xc | 0 | uses "ReplayVault" | string in the body |
| 0x7000f4a750 | 0x1034 | 1 | uses "PITCHES_IN_INNING" | string in the body |
| 0x7000f4b784 | 0x4370 | 1 | uses "HIT BY PITCHES" | string in the body |
| 0x7000f5039c | 0xce0 | 0 | uses "ACT_PITCHER_BATTER_BARS_IN" | string in the body |
| 0x7000f510a4 | 0xbc | 1 | uses "ACT_PITCHER_BATTER_BARS_OUT" | string in the body |
| 0x7000f51160 | 0x70 | 1 | uses "ACT_PITCHER_BATTER_BARS_OUT" | string in the body |
| 0x7000f511d0 | 0x6d8 | 1 | uses "Swing and a drive..." | string in the body |
| 0x7000f518a8 | 0x190 | 2 | uses "First AB" | string in the body |
| 0x7000f51a38 | 0x238 | 1 | uses "Starting Lineup" | string in the body |
| 0x7000f51c70 | 0x82c | 1 | uses "Home Run" | string in the body |
| 0x7000f5249c | 0x10c | 1 | uses "ACT_PITCH_SPEED" | string in the body |
| 0x7000f525a8 | 0xb0 | 1 | checks moment payoff state and calls f_7000e28bd8 | body read (batch 123) |
| 0x7000f52658 | 0x2a0 | 1 | uses "ACT_INTERACTIVE_PROMPT_OUT" | string in the body |
| 0x7000f528f8 | 0x4c | 1 | uses "ACT_INTERACTIVE_PROMPT_OUT" | string in the body |
| 0x7000f52944 | 0x2bc | 1 | uses "ACT_INTERACTIVE_PROMPT_OUT" | string in the body |
| 0x7000f52e48 | 0x1720 | 1 | large panel builder using operator new[] and free | body read (batch 123) |
| 0x7000f54568 | 0x340 | 0 | uses "Scorebar state %d " | string in the body |
| 0x7000f548c4 | 0x124 | 0 | uses "SB_SECOND_BASE" | string in the body |
| 0x7000f549f0 | 0x25c | 0 | uses "ACT_PITCHER_BATTER_BARS_OUT" | string in the body |
| 0x7000f54da8 | 0x574 | 0 | uses "DP_LF" | string in the body |
| 0x7000f55414 | 0x7c | 0 | uses "ACT_PITCHER_BATTER_BARS_OUT" | string in the body |
| 0x7000f554fc | 0x54 | 0 | parses atoi argument and stores at +0x30 | body read (batch 123) |
| 0x7000f55550 | 0x150 | 0 | sets +0x828=2 and builds string via operator new[]/strcpy | body read (batch 123) |
| 0x7000f556a0 | 0x24 | 0 | returns ClosedCaption flag via f_7000f1ebb8 on +0xac8 | body read (batch 123) |
| 0x7000f55720 | 0x160 | 0 | uses "Scorebar_SlideUps" | string in the body |
| 0x7000f55880 | 0x428 | 0 | uses "BatterInfo%d" | string in the body |
| 0x7000f55cb0 | 0x124 | 0 | uses "STARTING" | string in the body |
| 0x7000f55dd4 | 0x124 | 0 | uses "STARTING" | string in the body |
| 0x7000f55ef8 | 0x60 | 0 | uses "ACT_HOME_SCORE_SCROLL" | string in the body |
| 0x7000f56004 | 0x4c | 0 | stores atoi argument at +0xa48 | body read (batch 123) |
| 0x7000f56050 | 0x118 | 0 | uses "Scorebar_SlideUps" | string in the body |
| 0x7000f561d0 | 0x34 | 0 | tests f_7000e28ba4 then calls f_7000e28c1c | body read (batch 123) |
| 0x7000f56204 | 0xa8 | 0 | parses atoi argument and calls f_7000a6d7a0 | body read (batch 123) |
| 0x7000f56410 | 0x9c | 1 | uses "ACT_HR_ANIM_QUICK_OFF" | string in the body |
| 0x7000f564b4 | 0x23c | 3 | uses "ACT_PITCHER_BATTER_BARS_OUT" | string in the body |
| 0x7000f566f0 | 0x2d4 | 1 | uses "ACT_BATTER_BAR_SWAP_SET" | string in the body |
| 0x7000f56a70 | 0x470 | 1 | uses "NUM_PLAYERS" | string in the body |
| 0x7000f56ee0 | 0xa0 | 0 | uses "PlayerStatsTableSD" | string in the body |
| 0x7000f56f80 | 0xa0 | 0 | uses "PlayerStatsTableSD" | string in the body |
| 0x7000f575ec | 0x918 | 1 | uses "POSITION PLAYERS" | string in the body |
| 0x7000f588b8 | 0xa8 | 1 | constructor: installs vtable, operator new[], tail f_7000f58b5c | body read (batch 123) |
| 0x7000f59514 | 0xc | 0 | uses "PlayerStats" | string in the body |
| 0x7000f595b4 | 0xc60 | 0 | uses "n\Theme%d\PresFlippy_NLCS" | string in the body |
| 0x7000f5a214 | 0x190 | 0 | uses "ACT_Cancel_Off_Substitution" | string in the body |
| 0x7000f5a420 | 0x658 | 0 | uses "LineUp_Table" | string in the body |
| 0x7000f5aa78 | 0x2d8 | 0 | uses "Player index = %d Bench Index = %d  " | string in the body |
| 0x7000f5ad50 | 0x2b4 | 0 | uses "LineUp_Table" | string in the body |
| 0x7000f5b33c | 0x60 | 0 | uses "LineUp_Table" | string in the body |
| 0x7000f5b39c | 0x40 | 0 | parses atoi argument then calls f_70000aa6c0 | body read (batch 123) |
| 0x7000f5b3dc | 0x5a4 | 0 | uses "SUBSTITUTION_CoopNonCapt" | string in the body |
| 0x7000f5b998 | 0x38c | 0 | uses "SUBSTITUTION_ManagerMode" | string in the body |
| 0x7000f5bd34 | 0x40 | 0 | parses atoi argument into byte +0x17e | body read (batch 123) |
| 0x7000f5bda8 | 0x70 | 0 | parses atoi argument and compares with 1 | body read (batch 123) |
| 0x7000f5be18 | 0x90 | 0 | atoi then keys f_7000f5fc80 on +0x16c | body read (batch 123) |
| 0x7000f5bea8 | 0x124 | 0 | atoi, bound-checks below 3, calls f_7000f60218 | body read (batch 123) |
| 0x7000f5bfcc | 0x7c | 0 | stores atoi at +0x198 and range-checks to 7 | body read (batch 123) |
| 0x7000f5c048 | 0x80 | 0 | stores atoi argument at +0x19c | body read (batch 123) |
| 0x7000f5c0e0 | 0x4ac | 1 | uses "SELECTED_PLAYER" | string in the body |
| 0x7000f5c58c | 0x12c | 1 | constructor: installs vtable, operator new(0x28), links helpers | body read (batch 123) |
| 0x7000f5c6b8 | 0x368 | 1 | uses "ACT_Exit_Sub_StandAlone" | string in the body |
| 0x7000f5cb30 | 0xea4 | 1 | uses "OFFENSIVE SUBSTITUTION" | string in the body |
| 0x7000f5de60 | 0x110 | 1 | uses "LineUp_Table" | string in the body |
| 0x7000f5e2e0 | 0x1434 | 8 | uses "Designated Hitter is pitching and cannot swap positions." | string in the body |
| 0x7000f5f900 | 0x310 | 2 | uses "LineUp_Table" | string in the body |
| 0x7000f60120 | 0xf8 | 1 | uses "ACT_Exit_Sub_StandAlone" | string in the body |
| 0x7000f611f8 | 0xc | 0 | uses "Substitution" | string in the body |
| 0x7000f613b0 | 0x1d0 | 1 | uses "PLAYER_ETEAM" | string in the body |
| 0x7000f617a0 | 0x23c | 1 | uses "IsCustomTeamTransition" | string in the body |
| 0x7000f6206c | 0x6c | 0 | atoi argument then tail f_7000899ae4 with float zero | body read (batch 123) |
| 0x7000f621dc | 0x100 | 0 | uses "ACT_EXIT" | string in the body |
| 0x7000f6256c | 0x18 | 1 | uses "GameAudio" | string in the body |
| 0x7000f62684 | 0x2fc | 0 | virtual update gated by +0x10 byte, calls GameUniScorer | body read (batch 123) |
| 0x7000f62980 | 0x30 | 0 | uses "Pause Menu" | string in the body |
| 0x7000f62a0c | 0x74 | 0 | uses "Sub Pitcher - Game Audio" | string in the body |
| 0x7000f62a80 | 0xfc | 0 | uses "BALL MPH" | string in the body |
| 0x7000f62b7c | 0x204 | 0 | uses "BALL MPH" | string in the body |
| 0x7000f62d80 | 0x380 | 0 | SCREAM audio update: calls f_7001aa1d70 then f_70003e9a18 | body read (batch 123) |
| 0x7000f6319c | 0x60 | 0 | uses "<HR_EMITTER>" | string in the body |
| 0x7000f63670 | 0x5d4 | 0 | copies state with memcpy and calls f_7000d6a02c | body read (batch 123) |
| 0x7000f63c44 | 0x17c | 0 | serialises a block with strcpy, memcpy and memset | body read (batch 123) |
| 0x7000f63dc0 | 0x154 | 0 | uses "HomeRunSoundTaskClass" | string in the body |
| 0x7000f6404c | 0x154 | 0 | uses "HomeRunMarkerSoundTaskClass" | string in the body |
| 0x7000f64320 | 0x5c | 1 | uses "PlayByPlay_Griffey" | string in the body |
| 0x7000f647f4 | 0x13c | 0 | uses "KG_Pos_Def_Generic" | string in the body |
| 0x7000f64930 | 0x90 | 0 | uses "KG_Pos_Off_NDHR" | string in the body |
| 0x7000f649c0 | 0xc0 | 0 | uses "KG_Pos_Def_Generic" | string in the body |
| 0x7000f64a80 | 0x1a4 | 0 | uses "GJJJJJGJGJJJGGJJJ" | string in the body |
| 0x7000f64e0c | 0x78 | 0 | uses "KG_Welcome" | string in the body |
| 0x7000f64e84 | 0x5c | 1 | uses "PlayByPlay_RF_RF" | string in the body |
| 0x7000f64f94 | 0x950 | 0 | uses "DoIntroLineupLeadInPXP" | string in the body |
| 0x7000f6daf0 | 0x2d0 | 0 | uses "StealRunnerGoes" | string in the body |
| 0x7000f6ddc0 | 0x28f0 | 0 | uses "HitPredictionRISPThirdTwoOuts" | string in the body |
| 0x7000f706b0 | 0x16a0 | 0 | uses "BaseResultOut" | string in the body |
| 0x7000f74440 | 0x1408 | 0 | uses "Strikeout" | string in the body |
| 0x7000f76770 | 0x7d0 | 0 | uses "[Walk: Clear Script Phrases] " | string in the body |
| 0x7000f77610 | 0x5b8 | 0 | uses "TagOutBetweenBases" | string in the body |
| 0x7000f7804c | 0x7f4 | 0 | uses "CatchLinerInfielder" | string in the body |
| 0x7000f7a650 | 0x400 | 0 | uses "CatcherBlockInfoHandler" | string in the body |
| 0x7000f7afd8 | 0x374 | 0 | uses "HitByPitch" | string in the body |
| 0x7000f7b34c | 0xd50 | 0 | uses "SubPitcher" | string in the body |

</details>
<details>
<summary>0x7000f80000 – 0x7000fbffff · 29 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000f844a8 | 0x200 | 0 | uses "PitcherHit" | string in the body |
| 0x7000f846a8 | 0x668 | 0 | uses "[PxPHitResultFoul: Cleared Event Buffer] " | string in the body |
| 0x7000f84f20 | 0x1088 | 0 | uses "BaseHitOutfield" | string in the body |
| 0x7000f88b28 | 0xcac | 0 | uses "Misplay" | string in the body |
| 0x7000f8a0c0 | 0x730 | 0 | uses "StealResultThrow" | string in the body |
| 0x7000f8a7f0 | 0x10f0 | 0 | uses "RunnerScoresWinning" | string in the body |
| 0x7000f8e55c | 0xdd4 | 0 | uses "CatchFly" | string in the body |
| 0x7000f90034 | 0x408 | 0 | uses "FieldedBall" | string in the body |
| 0x7000f906cc | 0x268 | 0 | uses "GreatStop" | string in the body |
| 0x7000f92c08 | 0x148 | 0 | uses "Audio\PXP_RF.mrk" | string in the body |
| 0x7000f92d50 | 0xa78 | 0 | PxP handler dispatching via f_7000e488fc No Doubt Home Run | body read (batch 123) |
| 0x7000f93834 | 0x20c | 0 | uses "PXP_RF" | string in the body |
| 0x7000f93a94 | 0x214 | 0 | uses "ReloadSaveData" | string in the body |
| 0x7000f93ca8 | 0x114 | 0 | uses "PXP_RF_SAVE.BIN" | string in the body |
| 0x7000f93e80 | 0x38 | 1 | resets 0x2e4-byte buffer to 0xff and sets +0x3844=19 | body read (batch 123) |
| 0x7000f94700 | 0x27e0 | 0 | uses "[Pitcher Intro: Cleared Event Buffer] " | string in the body |
| 0x7000f9d764 | 0x2b4 | 12 | computes a distance using sqrtf over f_7000e4a8e4 | body read (batch 124) |
| 0x7000fa28b0 | 0x42c | 1 | sorts a float array with qsort and reads fields | body read (batch 125) |
| 0x7000fa5910 | 0x430 | 2 | reads the +0xda0 record and qsorts a derived array | body read (batch 125) |
| 0x7000fa6ef0 | 0x3dc | 1 | allocates a vector with operator new, fills and frees it | body read (batch 125) |
| 0x7000fa95b0 | 0x1dc | 3 | parses text with atoi into two zeroed output ints | body read (batch 125) |
| 0x7000fab57c | 0x14 | 3 | uses "vector" | string in the body |
| 0x7000fad808 | 0x5c | 1 | uses "PlayByPlayMiLB" | string in the body |
| 0x7000fad928 | 0x9a8 | 0 | uses "DoIntroLineupLeadInPXP" | string in the body |
| 0x7000fb5d80 | 0x21c | 0 | uses "StealRunnerGoes" | string in the body |
| 0x7000fb6154 | 0x265c | 0 | uses "HitPredictionRISPThirdTwoOuts" | string in the body |
| 0x7000fb87b0 | 0x1650 | 0 | uses "BaseResultOut" | string in the body |
| 0x7000fbc764 | 0xdd8 | 0 | uses "Strikeout" | string in the body |
| 0x7000fbd684 | 0x760 | 0 | uses "[Walk: Clear Script Phrases] " | string in the body |

</details>
<details>
<summary>0x7000fc0000 – 0x7000ffffff · 28 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000fc061c | 0x594 | 0 | uses "TagOutBetweenBases" | string in the body |
| 0x7000fc0d40 | 0x528 | 0 | uses "PitchGetsAway" | string in the body |
| 0x7000fc17f8 | 0x3b4 | 0 | uses "HitByPitch" | string in the body |
| 0x7000fc1bac | 0xd3c | 0 | uses "SubPitcher" | string in the body |
| 0x7000fca108 | 0x1f8 | 0 | uses "PitcherHit" | string in the body |
| 0x7000fca300 | 0x628 | 0 | uses "[PxPHitResultFoul: Cleared Event Buffer] " | string in the body |
| 0x7000fcc354 | 0xfdc | 0 | uses "BaseHitOutfield" | string in the body |
| 0x7000fcf368 | 0xb80 | 0 | uses "Misplay" | string in the body |
| 0x7000fd076c | 0x70c | 0 | uses "StealResultThrow" | string in the body |
| 0x7000fd1910 | 0x840 | 0 | uses "CatchLinerInfielder" | string in the body |
| 0x7000fd2150 | 0x1080 | 0 | uses "RunnerScoresWinning" | string in the body |
| 0x7000fd480c | 0xae8 | 0 | uses "CatchFly" | string in the body |
| 0x7000fd6594 | 0x280 | 0 | uses "GreatStop" | string in the body |
| 0x7000fd85c0 | 0x140 | 0 | uses "Audio\pxp_milb.mrk" | string in the body |
| 0x7000fd9234 | 0x20c | 0 | uses "PXP_MILB" | string in the body |
| 0x7000fd9494 | 0x21c | 0 | uses "ReloadSaveData_MiLB" | string in the body |
| 0x7000fd96b0 | 0x114 | 0 | uses "pxp_MiLBSave" | string in the body |
| 0x7000fd9a80 | 0x1b4 | 1 | memsets 0x2e4 bytes at object+0x356c to 0xff | body read (batch 126) |
| 0x7000fd9d44 | 0x6f8c | 0 | uses "[Chatter Registered By Tsunami] " | string in the body |
| 0x7000fe0cd0 | 0x29a4 | 0 | uses "[DefensiveLineup: Clear Script Phrases] " | string in the body |
| 0x7000ff6560 | 0x1dc | 2 | parses text with atoi into two out params and calls f_700183aa1c | body read (batch 128) |
| 0x7000ff98e8 | 0x5c | 1 | uses "PlayByPlay_PG" | string in the body |
| 0x7000ff9944 | 0x40 | 1 | constructs object: class ptr at +0x0, 0 at +0x8, f_70003ef934 at +0x20 | body read (batch 128) |
| 0x7000ff9bb8 | 0x174 | 0 | uses "Options Explorer" | string in the body |
| 0x7000ff9d2c | 0xa4 | 0 | uses "[HALF INNING] " | string in the body |
| 0x7000ffa154 | 0x114 | 0 | uses "Audio\PGPXP.MRK" | string in the body |
| 0x7000ffa2b4 | 0x5c | 1 | uses "PlayByPlay" | string in the body |
| 0x7000ffa3d4 | 0xabc | 0 | uses "DoIntroLineupLeadInPXP" | string in the body |

</details>

## Functions by shape

These functions have no string and no symbol. The shape is read from the generated C: a getter loads a field and returns it, a forwarder tail-calls another function, an empty stub returns at once. They are counted here rather than listed one by one.

| Shape | Count | Meaning |
|---|---|---|
| unknown | 7452 | no simple shape; counted with its caller only |
| tailcall | 810 | tail-calls another function |
| getter | 506 | reads a field and returns it |
| thunk | 402 | jumps through a function pointer |
| empty | 397 | returns immediately; an empty virtual hook |
| const | 364 | returns a constant |
| setter | 267 | writes a field |
| dispatch | 263 | calls through a table |
| trap | 12 | unreachable trap (an assert stub) |
