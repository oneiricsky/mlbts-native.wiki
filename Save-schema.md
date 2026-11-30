A save is zlib-compressed and begins with a self-describing archive: the game writes the class and field names it uses, with a record size and a type descriptor per field. This page is that schema, read from the saves on the dev machine by `tools/save_schema.py`.

## Summary

| Item | Value |
|---|---|
| Saves parsed | 3 |
| Classes | 35 (35 distinct names) |
| Field entries | 903 |
| Distinct field names | 729 |
| Container | zlib stream; `SAVEINFO` 168 B, SHA-256 over the compressed payload |
| Editing | by class and field name; one edit proven to load in game |

## Container

`SAVEINFO` is 168 bytes: display name at 0 (96, NUL padded), a Unix time at 128, and at 136 a SHA-256 over the *compressed* `SAVE_000` bytes. Changing the display name does not touch the hash; changing the archive does, and `tools/save_edit.py` recompresses and rehashes it (`recompress --write`), verified by decompressing the result back to the same bytes.

The archive is `[DESC]` (this schema) then `[DATA]`: for each class, its name, a u32, then that class's value bytes. Strings are NUL-terminated. The next section is the decoded schema of each save on this machine.

## Schema by save

### FRAN000000006DC0E6E7

31 classes; the schema ends at byte 22,006 of 52,359,168.

| Class | Bytes | Fields | Values |
|---|---|---|---|
| `D_AWARD_WINNERS` | 4 | 0 | 0 |
| `D_AWARD_INFO` | 4 | 0 | 0 |
| `D_AWARD_STRUCT` | 292 | 9 | 70 |
| `D_GIP_DATA` | 516 | 16 | 43 |
| `D_GAME_OPTIONS` | 3204 | 100 | 236 |
| `D_ONE_INN_STATS` | 612 | 19 | 19 |
| `D_LLEADER_INFO` | 4 | 0 | 0 |
| `D_LEAGUE_LEADER` | 260 | 8 | 42 |
| `D_MLB_RECORDS` | 4 | 0 | 0 |
| `D_MLB_RECORD` | 196 | 6 | 39 |
| `D_PLAYER_INFO` | 36 | 1 | 2 |
| `D_PLAYER_ACC` | 484 | 15 | 86 |
| `D_PLAYER_APP` | 1092 | 34 | 241 |
| `D_PLAYER_ATTS` | 2148 | 67 | 78 |
| `D_PITCHER_ATTS` | 68 | 2 | 30 |
| `D_GAME_NOTABLE` | 100 | 3 | 10 |
| `D_PLR_PROFILE` | 580 | 18 | 89 |
| `D_PLYR_ANIMS` | 228 | 7 | 12 |
| `D_PLYR_AUDIO` | 196 | 6 | 9 |
| `D_PLYR_FLAGS` | 36 | 1 | 4 |
| `D_QUIRKS` | 36 | 1 | 4 |
| `D_PLYR_CONTRACT` | 132 | 4 | 11 |
| `D_LINEUP` | 68 | 2 | 19 |
| `D_ROSTER_HLPR` | 164 | 5 | 388 |
| `D_PLAYER_STATS` | 2692 | 84 | 103 |
| `D_PITCHER_STATS` | 2564 | 80 | 102 |
| `D_TEAM_PROF` | 452 | 14 | 64 |
| `D_TRADING_BLOCK` | 4 | 0 | 0 |
| `D_TEAM_TRD_BLK` | 132 | 4 | 53 |
| `D_TEAM_STATS` | 5028 | 157 | 314 |
| `D_ROSTER_MOVES` | 36 | 1 | 2 |

Fields are listed per class below. Type is the element width, Dims the element count by capacity, and Offset the byte position inside that class's `[DATA]` value block.

<details>
<summary><code>D_AWARD_STRUCT</code> · 9 fields · 70 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| `PLAYER` | 2 | 1x2 | 0 |
| `POS_INDEX` | 1 | 1x1 | 2 |
| TEAM | 1 | 1x1 | 3 |
| `STAT_TOTAL` | 4 | 1x4 | 4 |
| `STAT_VAL` | 4 | 7x28 | 8 |
| `FIRST_NAME` | 1 | 16x16 | 36 |
| `LAST_NAME` | 1 | 16x16 | 52 |
| `HISTORICAL_REC` | 1 | 1x1 | 68 |
| `HITTING_BASED` | 1 | 1x1 | 69 |

</details>
<details>
<summary><code>D_GIP_DATA</code> · 16 fields · 43 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| `PACKED_32` | 4 | 1x4 | 0 |
| `SCORES` | 8 | 1x8 | 4 |
| `RUNNERS` | 3 | 1x3 | 12 |
| `RUNNERPITCHER` | 3 | 1x3 | 15 |
| `RUNNEREARNED` | 3 | 1x3 | 18 |
| `STARTINGPITCHER` | 2 | 1x2 | 21 |
| `CURRENTPITCHER` | 2 | 1x2 | 23 |
| `LASTPITCHER` | 2 | 1x2 | 25 |
| `WINNINGPITCHER` | 1 | 1x1 | 27 |
| `LOSINGPITCHER` | 1 | 1x1 | 28 |
| `SAVINGPITCHER` | 1 | 1x1 | 29 |
| `SAVEQUALIFY` | 1 | 1x1 | 30 |
| `PTR_BALL_CNT` | 2 | 1x2 | 31 |
| `PTR_STRK_CNT` | 2 | 1x2 | 33 |
| `BULLPEN_PTR_INX` | 4 | 1x4 | 35 |
| `BULLPEN_PTR_WRM` | 4 | 1x4 | 39 |

</details>
<details>
<summary><code>D_GAME_OPTIONS</code> · 100 fields · 236 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| `PLAYMODE` | 1 | 1x1 | 0 |
| `HOMETEAM` | 1 | 1x1 | 1 |
| `AWAYTEAM` | 1 | 1x1 | 2 |
| `INNINGSPLAYED` | 1 | 1x1 | 3 |
| `INNINGS` | 1 | 1x1 | 4 |
| `TEMPERATURE` | 1 | 1x1 | 5 |
| `CLOUD_COVER` | 1 | 1x1 | 6 |
| `DHOPTION` | 1 | 1x1 | 7 |
| `DHFLAG` | 1 | 1x1 | 8 |
| `STADIUM` | 1 | 1x1 | 9 |
| `CRIT_SITUATION` | 1 | 1x1 | 10 |
| `NUMPLAYERS` | 1 | 1x1 | 11 |
| `CC_SUBSTITUTIONS` | 1 | 1x1 | 12 |
| `FEMALE_ROSTERS` | 1 | 1x1 | 13 |
| `FRAN_MODE` | 1 | 1x1 | 14 |
| JOYPAD0 | 1 | 1x1 | 15 |
| JOYPAD1 | 1 | 1x1 | 16 |
| JOYPAD2 | 1 | 1x1 | 17 |
| JOYPAD3 | 1 | 1x1 | 18 |
| `GAMEMODE` | 1 | 1x1 | 19 |
| `MODESTATE` | 1 | 1x1 | 20 |
| `MANAGERMODE` | 1 | 1x1 | 21 |
| `TRAININGMODE` | 1 | 1x1 | 22 |
| `TRAININGPLAYER` | 1 | 1x1 | 23 |
| `TRAININGDATA` | 1 | 1x1 | 24 |
| `TRAININGPITCHES` | 1 | 1x1 | 25 |
| `CURRENTTEAM` | 1 | 1x1 | 26 |
| `VIEWEDORG` | 1 | 1x1 | 27 |
| `CURLEAGUETYPE` | 1 | 1x1 | 28 |
| `SEASONTYPE` | 1 | 1x1 | 29 |
| `CPUTRADING` | 1 | 1x1 | 30 |
| `INSTANT_TRADES` | 1 | 1x1 | 31 |
| `PLAYOFFROUND` | 1 | 1x1 | 32 |
| `PA_ANNOUNCER` | 1 | 1x1 | 33 |
| `FANTASY_DRAFT` | 1 | 1x1 | 34 |
| `FORCE_TRADES` | 1 | 1x1 | 35 |
| `IGNORE_BUDGETS` | 1 | 1x1 | 36 |
| `STADIUM_SELECT` | 1 | 1x1 | 37 |
| `CPU_ROSTER_CTRL` | 1 | 1x1 | 38 |
| `OFFSEAS_NEW_YEAR` | 1 | 1x1 | 39 |
| `COMM_CREW` | 1 | 1x1 | 40 |
| `REUSE_41` | 1 | 1x1 | 41 |
| `REUSE_42` | 1 | 1x1 | 42 |
| `REUSE_43` | 1 | 1x1 | 43 |
| `REUSE_44` | 1 | 1x1 | 44 |
| `CO_OP_BAT_HOME` | 1 | 1x1 | 45 |
| `CO_OP_PIT_HOME` | 1 | 1x1 | 46 |
| `CO_OP_CAT_HOME` | 1 | 1x1 | 47 |
| `CO_OP_INF_HOME` | 1 | 1x1 | 48 |
| `CO_OP_OUT_HOME` | 1 | 1x1 | 49 |
| `CO_OP_BAT_AWAY` | 1 | 1x1 | 50 |
| `CO_OP_PIT_AWAY` | 1 | 1x1 | 51 |
| `CO_OP_CAT_AWAY` | 1 | 1x1 | 52 |
| `CO_OP_INF_AWAY` | 1 | 1x1 | 53 |
| `CO_OP_OUT_AWAY` | 1 | 1x1 | 54 |
| `TM_CAPTAIN_AWAY` | 1 | 1x1 | 55 |
| `TM_CAPTAIN_HOME` | 1 | 1x1 | 56 |
| `PLAYOFFS_DS_LEN` | 1 | 1x1 | 57 |
| `PLAYOFFS_CS_LEN` | 1 | 1x1 | 58 |
| `PLAYOFFS_WS_LEN` | 1 | 1x1 | 59 |
| `GEN_PITCH_COUNT` | 1 | 1x1 | 60 |
| `HRD_TIME` | 1 | 1x1 | 61 |
| `HRD_TIMEOUT` | 1 | 1x1 | 62 |
| `PRES_THEME` | 1 | 1x1 | 63 |
| `GM_CONTRACTS` | 1 | 1x1 | 64 |
| `REUSE_65` | 1 | 1x1 | 65 |
| `ALLOW_NA_FA` | 1 | 1x1 | 66 |
| `TIME_OF_YEAR` | 1 | 1x1 | 67 |
| `TIME_OF_DAY` | 1 | 1x1 | 68 |
| `RETRACTABLE_ROOF` | 1 | 1x1 | 69 |
| `HUMIDITY` | 1 | 1x1 | 70 |
| `EIGHT_BIT` | 1 | 1x1 | 71 |
| `RETRO_MODE` | 1 | 1x1 | 72 |
| FOG | 1 | 1x1 | 73 |
| `SOCKS_HOME_TEAM` | 1 | 1x1 | 74 |
| `SOCKS_AWAY_TEAM` | 1 | 1x1 | 75 |
| `REUSE_76` | 1 | 1x1 | 76 |
| `PLAY_STYLE` | 1 | 1x1 | 77 |
| `EX_INNING_RUNNER` | 1 | 1x1 | 78 |
| `LEVERAGE_INDEX` | 1 | 1x1 | 79 |
| `PLAYER_MOMENTS` | 1 | 1x1 | 80 |
| `MIN_INNING` | 1 | 1x1 | 81 |
| `MIN_PHM_INNING` | 1 | 1x1 | 82 |
| `PRES_SUBTHEME` | 1 | 1x1 | 83 |
| `START_YEAR` | 2 | 1x2 | 84 |
| `SEASONYEAR` | 2 | 1x2 | 86 |
| `SEASONDATE` | 2 | 1x2 | 88 |
| `OFFSEASONDATE` | 2 | 1x2 | 90 |
| `CAREER_FLAGS` | 4 | 1x4 | 92 |
| `MINIGM_CTRL_INFO` | 1 | 10x10 | 96 |
| `MINIGM_LEAG_INFO` | 1 | 10x10 | 106 |
| `USER_TEAM_FLAGS` | 4 | 1x4 | 116 |
| `PROF_ASSOCIATION` | 1 | 30x30 | 120 |
| `SF_SPLASH_COUNT` | 2 | 1x2 | 150 |
| `BUCCO_BLAST_CNT` | 2 | 1x2 | 152 |
| `MIL_STRIKE_COUNT` | 2 | 1x2 | 154 |
| `HR_DERBY_WINNER` | 2 | 1x2 | 156 |
| `START_TIME` | 2 | 1x2 | 158 |
| `UUID_STR` | 1 | 40x40 | 160 |
| `RTTS_ANYWHERE_PL` | 4 | 9x36 | 200 |

</details>
<details>
<summary><code>D_ONE_INN_STATS</code> · 19 fields · 19 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| HITS | 1 | 1x1 | 0 |
| RUNS | 1 | 1x1 | 1 |
| `ERRORS` | 1 | 1x1 | 2 |
| `WALKS` | 1 | 1x1 | 3 |
| `STRIKEOUTS` | 1 | 1x1 | 4 |
| `HOMERUNS` | 1 | 1x1 | 5 |
| `LEFT_ON_BASE` | 1 | 1x1 | 6 |
| `MOUND_VISITS` | 1 | 1x1 | 7 |
| `BALKS` | 1 | 1x1 | 8 |
| `PICKOFFS` | 1 | 1x1 | 9 |
| `PICKOFFS_D` | 1 | 1x1 | 10 |
| `LEADOFFS_1ST` | 1 | 1x1 | 11 |
| `LEADOFFS_2ND` | 1 | 1x1 | 12 |
| `STEAL_1ST` | 1 | 1x1 | 13 |
| `STEAL_2ND` | 1 | 1x1 | 14 |
| `HITANDRUNS` | 1 | 1x1 | 15 |
| `PITCHOUTS` | 1 | 1x1 | 16 |
| `BUNTATTEMPTS` | 1 | 1x1 | 17 |
| `PITCHESTHROWN` | 1 | 1x1 | 18 |

</details>
<details>
<summary><code>D_LEAGUE_LEADER</code> · 8 fields · 42 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| `FIRST_NAME` | 1 | 16x16 | 0 |
| `LAST_NAME` | 1 | 16x16 | 16 |
| `STAT_VAL` | 4 | 1x4 | 32 |
| `PLAYER_NUM` | 2 | 1x2 | 36 |
| `POSITION` | 1 | 1x1 | 38 |
| TEAM | 1 | 1x1 | 39 |
| `PLACE` | 1 | 1x1 | 40 |
| TIED | 1 | 1x1 | 41 |

</details>
<details>
<summary><code>D_MLB_RECORD</code> · 6 fields · 39 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| `RECORD_YEAR` | 2 | 1x2 | 0 |
| `RECORD_AMOUNT` | 2 | 1x2 | 2 |
| `RECORD_ORG` | 1 | 1x1 | 4 |
| `PLAYER_NUM` | 2 | 1x2 | 5 |
| `FIRST_NAME` | 1 | 16x16 | 7 |
| `LAST_NAME` | 1 | 16x16 | 23 |

</details>
<details>
<summary><code>D_PLAYER_INFO</code> · 1 fields · 2 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| `PLAYER_NUM` | 2 | 1x2 | 0 |

</details>
<details>
<summary><code>D_PLAYER_ACC</code> · 15 fields · 86 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| `PACKED_U32` | 4 | 3x12 | 0 |
| BAT | 2 | 1x2 | 12 |
| `ACCESSORY_COLORS` | 1 | 60x60 | 14 |
| `BAT_GRIP` | 1 | 1x1 | 74 |
| `BATTING_GLOVES` | 1 | 1x1 | 75 |
| `CATCHER_MASK` | 1 | 1x1 | 76 |
| `CATCHER_SHN_GRD` | 1 | 1x1 | 77 |
| `CHEST_PROTECTOR` | 1 | 1x1 | 78 |
| `COMP_SLEEVES` | 1 | 1x1 | 79 |
| `ELBOW_GUARD` | 1 | 1x1 | 80 |
| `GLASSES` | 1 | 1x1 | 81 |
| `GLOVE` | 1 | 1x1 | 82 |
| `SHOES` | 1 | 1x1 | 83 |
| `SHIN_GUARD` | 1 | 1x1 | 84 |
| `WRIST_BRACES` | 1 | 1x1 | 85 |

</details>
<details>
<summary><code>D_PLAYER_APP</code> · 34 fields · 241 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| `PACKED_U32` | 4 | 3x12 | 0 |
| `FACE_HAIR_STYLE` | 1 | 4x4 | 12 |
| `SKIN_U` | 1 | 1x1 | 16 |
| `SKIN_V` | 1 | 1x1 | 17 |
| `WEIGHT_ADJUST` | 1 | 1x1 | 18 |
| `HEAD_SCALE` | 1 | 1x1 | 19 |
| `NECK_SCALE` | 1 | 1x1 | 20 |
| `SHOULDERS_SCALE` | 1 | 1x1 | 21 |
| `SLEEVES_SCALE` | 1 | 1x1 | 22 |
| `SPINE_SCALE` | 1 | 1x1 | 23 |
| `COLLARBONE_SCALE` | 1 | 1x1 | 24 |
| `HIPS_SCALE` | 1 | 1x1 | 25 |
| `THIGHS_SCALE` | 1 | 1x1 | 26 |
| `GLUTES_SCALE` | 1 | 1x1 | 27 |
| `ARMS_SCALE` | 1 | 1x1 | 28 |
| `BROW_COLOR_U` | 1 | 1x1 | 29 |
| `BROW_COLOR_V` | 1 | 1x1 | 30 |
| `FACIAL_H_COLOR_U` | 1 | 1x1 | 31 |
| `FACIAL_H_COLOR_V` | 1 | 1x1 | 32 |
| `HAIR_COLOR_U` | 1 | 1x1 | 33 |
| `HAIR_COLOR_V` | 1 | 1x1 | 34 |
| `COLOR_CONTRAST` | 1 | 1x1 | 35 |
| `HAIR_ROUGHNESS` | 1 | 1x1 | 36 |
| `HEAD_SHAPE` | 1 | 1x1 | 37 |
| `HAIR_STYLE` | 1 | 1x1 | 38 |
| `PIMPLES` | 1 | 1x1 | 39 |
| `MOLES` | 1 | 1x1 | 40 |
| `HC_STRAND_U` | 1 | 1x1 | 41 |
| `HC_STRAND_V` | 1 | 1x1 | 42 |
| `HC_STRAND_TYPE` | 1 | 1x1 | 43 |
| `HC_STRAND_SLIDER` | 1 | 1x1 | 44 |
| `HC_STRAND_ALPHA` | 1 | 1x1 | 45 |
| `APPEAR_VALUES` | 1 | 194x194 | 46 |
| `CURR_SKIN_EFF` | 1 | 1x1 | 240 |

</details>
<details>
<summary><code>D_PLAYER_ATTS</code> · 67 fields · 78 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| `BAT_PRC_FLY_GB` | 1 | 1x1 | 0 |
| `BAT_PRC_L_FIELD` | 1 | 1x1 | 1 |
| `BAT_PRC_R_FIELD` | 1 | 1x1 | 2 |
| RANK | 1 | 1x1 | 3 |
| `CONTACT_LEFT` | 1 | 1x1 | 4 |
| `CONTACT_RIGHT` | 1 | 1x1 | 5 |
| `POWER_LEFT` | 1 | 1x1 | 6 |
| `POWER_RIGHT` | 1 | 1x1 | 7 |
| `BATTING_CLUTCH` | 1 | 1x1 | 8 |
| `BUNTING_ABILITY` | 1 | 1x1 | 9 |
| `DRG_BUNTING_ABLT` | 1 | 1x1 | 10 |
| `PLATE_VISION` | 1 | 1x1 | 11 |
| `PLATE_DISCIPLINE` | 1 | 1x1 | 12 |
| `POTENTIAL` | 1 | 1x1 | 13 |
| `DURABILITY` | 1 | 1x1 | 14 |
| `SPEED` | 1 | 1x1 | 15 |
| `BASE_STEALING` | 1 | 1x1 | 16 |
| `BASERUNNING_AGG` | 1 | 1x1 | 17 |
| `ARM_STRENGTH` | 1 | 1x1 | 18 |
| `ARM_ACCURACY` | 1 | 1x1 | 19 |
| `FIELDING_ABILITY` | 1 | 1x1 | 20 |
| `REACTION_TIME` | 1 | 1x1 | 21 |
| `REACTION_RIGHT` | 1 | 1x1 | 22 |
| `REACTION_FORWARD` | 1 | 1x1 | 23 |
| `REACTION_BACK` | 1 | 1x1 | 24 |
| `BLOCKING` | 1 | 1x1 | 25 |
| `POP_TIME` | 1 | 1x1 | 26 |
| `WAR_MOD_RANK` | 1 | 1x1 | 27 |
| `HIT_ZONES` | 4 | 3x12 | 28 |
| `STAMINA` | 1 | 1x1 | 40 |
| `PITCHING_CLUTCH` | 1 | 1x1 | 41 |
| `HITS_PER_BF` | 1 | 1x1 | 42 |
| `HITS_PER_BF_RGHT` | 1 | 1x1 | 43 |
| `HR_PER_BF` | 1 | 1x1 | 44 |
| `K_PER_BF_LEFT` | 1 | 1x1 | 45 |
| `K_PER_BF_RIGHT` | 1 | 1x1 | 46 |
| `BB_PER_BF` | 1 | 1x1 | 47 |
| `CCONTROL_0` | 1 | 1x1 | 48 |
| `CCONTROL_1` | 1 | 1x1 | 49 |
| `CCONTROL_2` | 1 | 1x1 | 50 |
| `CCONTROL_3` | 1 | 1x1 | 51 |
| `CCONTROL_4` | 1 | 1x1 | 52 |
| `CCONTROL_5` | 1 | 1x1 | 53 |
| `VELOCITY_0` | 1 | 1x1 | 54 |
| `VELOCITY_1` | 1 | 1x1 | 55 |
| `VELOCITY_2` | 1 | 1x1 | 56 |
| `VELOCITY_3` | 1 | 1x1 | 57 |
| `VELOCITY_4` | 1 | 1x1 | 58 |
| `VELOCITY_5` | 1 | 1x1 | 59 |
| `PITCH_MOVEMENT_0` | 1 | 1x1 | 60 |
| `PITCH_MOVEMENT_1` | 1 | 1x1 | 61 |
| `PITCH_MOVEMENT_2` | 1 | 1x1 | 62 |
| `PITCH_MOVEMENT_3` | 1 | 1x1 | 63 |
| `PITCH_MOVEMENT_4` | 1 | 1x1 | 64 |
| `PITCH_MOVEMENT_5` | 1 | 1x1 | 65 |
| `PITCH_USAGE_0` | 1 | 1x1 | 66 |
| `PITCH_USAGE_1` | 1 | 1x1 | 67 |
| `PITCH_USAGE_2` | 1 | 1x1 | 68 |
| `PITCH_USAGE_3` | 1 | 1x1 | 69 |
| `PITCH_USAGE_4` | 1 | 1x1 | 70 |
| `PITCH_USAGE_5` | 1 | 1x1 | 71 |
| `PITCH_TYPE_0` | 1 | 1x1 | 72 |
| `PITCH_TYPE_1` | 1 | 1x1 | 73 |
| `PITCH_TYPE_2` | 1 | 1x1 | 74 |
| `PITCH_TYPE_3` | 1 | 1x1 | 75 |
| `PITCH_TYPE_4` | 1 | 1x1 | 76 |
| `PITCH_TYPE_5` | 1 | 1x1 | 77 |

</details>
<details>
<summary><code>D_PITCHER_ATTS</code> · 2 fields · 30 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| `PITCH_TYPES` | 1 | 6x6 | 0 |
| `PITCHER_ATTS` | 1 | 24x24 | 6 |

</details>
<details>
<summary><code>D_GAME_NOTABLE</code> · 3 fields · 10 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| `PACKED_DATA` | 2 | 1x2 | 0 |
| `STAT_TYPE` | 1 | 4x4 | 2 |
| `STAT_VAL` | 1 | 4x4 | 6 |

</details>
<details>
<summary><code>D_PLR_PROFILE</code> · 18 fields · 89 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| `UNSIGNED_PACK` | 4 | 7x28 | 0 |
| `SIGNED_PACK` | 4 | 1x4 | 28 |
| `PLAYER_ID` | 2 | 1x2 | 32 |
| `FIRST_NAME_ID` | 2 | 1x2 | 34 |
| `LAST_NAME_ID` | 2 | 1x2 | 36 |
| `FIRST_NAME` | 1 | 16x16 | 38 |
| `LAST_NAME` | 1 | 16x16 | 54 |
| `DATABASE_INDEX` | 2 | 1x2 | 70 |
| `ENERGY` | 1 | 1x1 | 72 |
| `CONFIDENCE` | 1 | 1x1 | 73 |
| `INJURY_DUR` | 1 | 1x1 | 74 |
| `DL_TIME` | 1 | 1x1 | 75 |
| `MLB_SD_SEASON` | 1 | 1x1 | 76 |
| `MLB_SERVICE_DAYS` | 1 | 1x1 | 77 |
| `WAIVER_CLAIMS` | 4 | 1x4 | 78 |
| `ONLINE_ID` | 4 | 1x4 | 82 |
| `INJ_DATE` | 2 | 1x2 | 86 |
| `POSITION` | 1 | 1x1 | 88 |

</details>
<details>
<summary><code>D_PLYR_ANIMS</code> · 7 fields · 12 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| `BATTING_STYLE` | 2 | 1x2 | 0 |
| `HOME_RUN_CELEB` | 2 | 1x2 | 2 |
| `PITCHING_STYLE` | 2 | 1x2 | 4 |
| `HOME_RUN_LEFT` | 1 | 1x1 | 6 |
| `HOME_RUN_RIGHT` | 1 | 1x1 | 7 |
| `BASE_HIT_CELEB` | 2 | 1x2 | 8 |
| `CLOSER_ENTRANCE` | 2 | 1x2 | 10 |

</details>
<details>
<summary><code>D_PLYR_AUDIO</code> · 6 fields · 9 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| `HOMERUN_HANDLE` | 2 | 1x2 | 0 |
| `MOUND_MUSIC_HNDL` | 2 | 1x2 | 2 |
| `WALKUP_MUS_HNDL` | 2 | 1x2 | 4 |
| `HOMERUN_START` | 1 | 1x1 | 6 |
| `MOUND_MUS_START` | 1 | 1x1 | 7 |
| `WALKUP_START` | 1 | 1x1 | 8 |

</details>
<details>
<summary><code>D_PLYR_FLAGS</code> · 1 fields · 4 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| `FLAGS` | 4 | 1x4 | 0 |

</details>
<details>
<summary><code>D_QUIRKS</code> · 1 fields · 4 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| DATA | 1 | 4x4 | 0 |

</details>
<details>
<summary><code>D_PLYR_CONTRACT</code> · 4 fields · 11 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| DATA | 2 | 1x2 | 0 |
| `TOTAL_SAL` | 4 | 1x4 | 2 |
| `CURR_SALARY` | 4 | 1x4 | 6 |
| `DATA_BYTE` | 1 | 1x1 | 10 |

</details>
<details>
<summary><code>D_LINEUP</code> · 2 fields · 19 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| `ROSTER` | 1 | 10x10 | 0 |
| `BATTING_ORDER` | 1 | 9x9 | 10 |

</details>
<details>
<summary><code>D_ROSTER_HLPR</code> · 5 fields · 388 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| `DB_TYPE` | 4 | 1x4 | 0 |
| `PLAYER_NUMS` | 380 | 1x380 | 4 |
| `ROT_INDEX` | 1 | 1x1 | 384 |
| `BG_PLAYER_ID` | 2 | 1x2 | 385 |
| `BG_ROT_INDEX` | 1 | 1x1 | 387 |

</details>
<details>
<summary><code>D_PLAYER_STATS</code> · 84 fields · 103 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| `GAMES` | 1 | 1x1 | 0 |
| `AT_BATS` | 2 | 1x2 | 1 |
| `AT_BATS_RHP` | 2 | 1x2 | 3 |
| `AT_BATS_LHP` | 2 | 1x2 | 5 |
| `AT_BATS_RSP` | 1 | 1x1 | 7 |
| `AT_BATS_H` | 2 | 1x2 | 8 |
| `AT_BATS_A` | 2 | 1x2 | 10 |
| `AT_BATS_TMON` | 1 | 1x1 | 12 |
| `AT_BATS_TMON_RHP` | 1 | 1x1 | 13 |
| `AT_BATS_TMON_LHP` | 1 | 1x1 | 14 |
| `AT_BATS_LMON` | 1 | 1x1 | 15 |
| `AT_BATS_SERIES` | 1 | 1x1 | 16 |
| HITS | 2 | 1x2 | 17 |
| `HITS_RHP` | 2 | 1x2 | 19 |
| `HITS_LHP` | 2 | 1x2 | 21 |
| `HITS_RSP` | 1 | 1x1 | 23 |
| `HITS_HOME` | 1 | 1x1 | 24 |
| `HITS_AWAY` | 1 | 1x1 | 25 |
| `HITS_TMON` | 1 | 1x1 | 26 |
| `HITS_TMON_RHP` | 1 | 1x1 | 27 |
| `HITS_TMON_LHP` | 1 | 1x1 | 28 |
| `HITS_LMON` | 1 | 1x1 | 29 |
| `HITS_SERIES` | 1 | 1x1 | 30 |
| `DOUBLES` | 1 | 1x1 | 31 |
| `DOUBLES_TMON` | 1 | 1x1 | 32 |
| `DOUBLES_LMON` | 1 | 1x1 | 33 |
| `DOUBLES_SERIES` | 1 | 1x1 | 34 |
| `TRIPLES` | 1 | 1x1 | 35 |
| `TRIPLES_TMON` | 1 | 1x1 | 36 |
| `TRIPLES_LMON` | 1 | 1x1 | 37 |
| `TRIPLES_SERIES` | 1 | 1x1 | 38 |
| HR | 1 | 1x1 | 39 |
| `HR_RHP` | 1 | 1x1 | 40 |
| `HR_LHP` | 1 | 1x1 | 41 |
| `HR_HOME` | 1 | 1x1 | 42 |
| `HR_AWAY` | 1 | 1x1 | 43 |
| `HR_TMON` | 1 | 1x1 | 44 |
| `HR_TMON_RHP` | 1 | 1x1 | 45 |
| `HR_TMON_LHP` | 1 | 1x1 | 46 |
| `HR_LMON` | 1 | 1x1 | 47 |
| `HR_SERIES` | 1 | 1x1 | 48 |
| RUNS | 2 | 1x2 | 49 |
| RBI | 2 | 1x2 | 51 |
| `RBI_RHP` | 1 | 1x1 | 53 |
| `RBI_LHP` | 1 | 1x1 | 54 |
| `RBI_RSP` | 1 | 1x1 | 55 |
| `RBI_HOME` | 1 | 1x1 | 56 |
| `RBI_AWAY` | 1 | 1x1 | 57 |
| `RBI_TMON` | 1 | 1x1 | 58 |
| `RBI_LMON` | 1 | 1x1 | 59 |
| `RBI_SERIES` | 1 | 1x1 | 60 |
| `STRIKEOUTS` | 2 | 1x2 | 61 |
| `STRIKEOUTS_RHP` | 1 | 1x1 | 63 |
| `STRIKEOUTS_LHP` | 1 | 1x1 | 64 |
| `STRIKEOUTS_TMON` | 1 | 1x1 | 65 |
| `STRIKEOUTS_SRS` | 1 | 1x1 | 66 |
| BASE_on_BALLS | 1 | 1x1 | 67 |
| `BB_TMON` | 1 | 1x1 | 68 |
| `BB_LMON` | 1 | 1x1 | 69 |
| IBB | 1 | 1x1 | 70 |
| `HIT_BY_PITCH` | 1 | 1x1 | 71 |
| `SAC_FLY` | 1 | 1x1 | 72 |
| `SAC_HITS` | 1 | 1x1 | 73 |
| `GROUNDED_DP` | 1 | 1x1 | 74 |
| `ASSISTS` | 2 | 1x2 | 75 |
| `ASSISTS_TMON` | 1 | 1x1 | 77 |
| `PUTOUTS` | 2 | 1x2 | 78 |
| `PUTOUTS_TMON` | 1 | 1x1 | 80 |
| `ERRORS` | 1 | 1x1 | 81 |
| `ERRORS_TMON` | 1 | 1x1 | 82 |
| `INNINGS` | 2 | 1x2 | 83 |
| `PASSED_BALLS` | 1 | 1x1 | 85 |
| `TOTAL_BASES` | 2 | 1x2 | 86 |
| `TOTAL_BASES_TMON` | 2 | 1x2 | 88 |
| `TOTAL_BASES_LMON` | 2 | 1x2 | 90 |
| `EXTRA_BASE_HITS` | 2 | 1x2 | 92 |
| TPA | 2 | 1x2 | 94 |
| `STOLEN_BASES` | 1 | 1x1 | 96 |
| `SB_TMON` | 1 | 1x1 | 97 |
| `SB_SERIES` | 1 | 1x1 | 98 |
| `CAUGHT_STEALING` | 1 | 1x1 | 99 |
| `CS_TMON` | 1 | 1x1 | 100 |
| `HIT_STRK_DATA` | 1 | 1x1 | 101 |
| `HIT_STRK_GAMES` | 1 | 1x1 | 102 |

</details>
<details>
<summary><code>D_PITCHER_STATS</code> · 80 fields · 102 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| `P_GAMES` | 1 | 1x1 | 0 |
| `P_G_HOME` | 1 | 1x1 | 1 |
| `P_G_AWAY` | 1 | 1x1 | 2 |
| `P_G_TMON` | 1 | 1x1 | 3 |
| `P_G_SERIES` | 1 | 1x1 | 4 |
| `P_G_STARTED` | 1 | 1x1 | 5 |
| `P_COMPLETEGAMES` | 1 | 1x1 | 6 |
| `P_SHUTOUTS` | 1 | 1x1 | 7 |
| `P_QUALITYSTARTS` | 1 | 1x1 | 8 |
| `P_WINS` | 1 | 1x1 | 9 |
| `P_W_STREAK` | 1 | 1x1 | 10 |
| `P_W_HOME` | 1 | 1x1 | 11 |
| `P_W_AWAY` | 1 | 1x1 | 12 |
| `P_W_TMON` | 1 | 1x1 | 13 |
| `P_W_LMON` | 1 | 1x1 | 14 |
| `P_LOSSES` | 1 | 1x1 | 15 |
| `P_L_STREAK` | 1 | 1x1 | 16 |
| `P_L_HOME` | 1 | 1x1 | 17 |
| `P_L_AWAY` | 1 | 1x1 | 18 |
| `P_L_TMON` | 1 | 1x1 | 19 |
| `P_L_LMON` | 1 | 1x1 | 20 |
| `P_SAVES` | 1 | 1x1 | 21 |
| `P_SV_STREAK` | 1 | 1x1 | 22 |
| `P_SV_HOME` | 1 | 1x1 | 23 |
| `P_SV_AWAY` | 1 | 1x1 | 24 |
| `P_SV_TMON` | 1 | 1x1 | 25 |
| `P_SV_LMON` | 1 | 1x1 | 26 |
| `P_SV_SER` | 1 | 1x1 | 27 |
| `P_BLOWNSAVES` | 1 | 1x1 | 28 |
| `P_B_SAVES_TMON` | 1 | 1x1 | 29 |
| `P_B_SAVES_LMON` | 1 | 1x1 | 30 |
| `P_HOLDS` | 1 | 1x1 | 31 |
| `P_ATBATS` | 2 | 1x2 | 32 |
| `P_AB_RHB` | 2 | 1x2 | 34 |
| `P_AB_LHB` | 2 | 1x2 | 36 |
| `P_AB_RSP` | 2 | 1x2 | 38 |
| `P_HITS` | 2 | 1x2 | 40 |
| `P_H_RHB` | 2 | 1x2 | 42 |
| `P_H_LHB` | 2 | 1x2 | 44 |
| `P_H_RSP` | 2 | 1x2 | 46 |
| `P_H_TMON` | 1 | 1x1 | 48 |
| `P_H_LMON` | 1 | 1x1 | 49 |
| `P_RUNS` | 2 | 1x2 | 50 |
| `P_EARNEDRUNS` | 2 | 1x2 | 52 |
| `P_ER_HOME` | 2 | 1x2 | 54 |
| `P_ER_AWAY` | 2 | 1x2 | 56 |
| `P_ER_TMON` | 1 | 1x1 | 58 |
| `P_ER_LMON` | 1 | 1x1 | 59 |
| `P_ER_SER` | 1 | 1x1 | 60 |
| `P_HOMERUNS` | 1 | 1x1 | 61 |
| `P_HOMERUNS_TMON` | 1 | 1x1 | 62 |
| `P_HOMERUNS_LMON` | 1 | 1x1 | 63 |
| `P_BASEONBALLS` | 1 | 1x1 | 64 |
| `P_BB_TMON` | 1 | 1x1 | 65 |
| `P_BB_LMON` | 1 | 1x1 | 66 |
| `P_STRIKEOUTS` | 2 | 1x2 | 67 |
| `P_SO_RHB` | 2 | 1x2 | 69 |
| `P_SO_LHB` | 2 | 1x2 | 71 |
| `P_SO_RSP` | 2 | 1x2 | 73 |
| `P_SO_HOME` | 2 | 1x2 | 75 |
| `P_SO_AWAY` | 2 | 1x2 | 77 |
| `P_SO_TMON` | 1 | 1x1 | 79 |
| `P_SO_LMON` | 1 | 1x1 | 80 |
| `P_SO_SRS` | 1 | 1x1 | 81 |
| `P_TOTAL_BF` | 2 | 1x2 | 82 |
| `P_IP` | 2 | 1x2 | 84 |
| `P_IP_HOME` | 2 | 1x2 | 86 |
| `P_IP_AWAY` | 2 | 1x2 | 88 |
| `P_IP_TMON` | 1 | 1x1 | 90 |
| `P_IP_LMON` | 1 | 1x1 | 91 |
| `P_IP_SERIES` | 1 | 1x1 | 92 |
| `P_WILDPITCHES` | 1 | 1x1 | 93 |
| `P_HIT_BATSMEN` | 1 | 1x1 | 94 |
| `PITCHES_TODAY` | 1 | 1x1 | 95 |
| `PITCHES_1D_AGO` | 1 | 1x1 | 96 |
| `PITCHES_2D_AGO` | 1 | 1x1 | 97 |
| `PITCHES_3D_AGO` | 1 | 1x1 | 98 |
| `PITCHES_4D_AGO` | 1 | 1x1 | 99 |
| `PITCHES_5D_AGO` | 1 | 1x1 | 100 |
| `PITCHES_6D_AGO` | 1 | 1x1 | 101 |

</details>
<details>
<summary><code>D_TEAM_PROF</code> · 14 fields · 64 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| `CITY_NAME` | 1 | 20x20 | 0 |
| `TEAM_NAME` | 1 | 20x20 | 20 |
| `SHORT_NAME` | 1 | 5x5 | 40 |
| `LEAGUE_INX` | 1 | 1x1 | 45 |
| `DIVISION_INX` | 1 | 1x1 | 46 |
| `TEAM_INX` | 4 | 1x4 | 47 |
| `LONGITUDE` | 1 | 1x1 | 51 |
| `DATA_8_BIT` | 1 | 1x1 | 52 |
| `CUSTOM_TYPE` | 1 | 1x1 | 53 |
| `AUDIO_LOCATION` | 2 | 1x2 | 54 |
| `AUDIO_NAME` | 2 | 1x2 | 56 |
| `STADIUM_LASTGEN` | 2 | 1x2 | 58 |
| `STADIUM_NEXTGEN` | 2 | 1x2 | 60 |
| `YEAR_EDITED` | 2 | 1x2 | 62 |

</details>
<details>
<summary><code>D_TEAM_TRD_BLK</code> · 4 fields · 53 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| `NUM_PLAYERS` | 1 | 1x1 | 0 |
| `PLAYERS` | 2 | 20x40 | 1 |
| `CATEGORIES` | 4 | 1x4 | 41 |
| `TARGETS` | 2 | 4x8 | 45 |

</details>
<details>
<summary><code>D_TEAM_STATS</code> · 157 fields · 314 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| `GAMES` | 2 | 1x2 | 0 |
| `AT_BATS` | 2 | 1x2 | 2 |
| `AT_BATS_RHP` | 2 | 1x2 | 4 |
| `AT_BATS_LHP` | 2 | 1x2 | 6 |
| `AT_BATS_RSP` | 2 | 1x2 | 8 |
| `AT_BATS_H` | 2 | 1x2 | 10 |
| `AT_BATS_A` | 2 | 1x2 | 12 |
| `AT_BATS_TMON` | 2 | 1x2 | 14 |
| `AT_BATS_TMON_RHP` | 2 | 1x2 | 16 |
| `AT_BATS_TMON_LHP` | 2 | 1x2 | 18 |
| `AT_BATS_LMON` | 2 | 1x2 | 20 |
| `AT_BATS_SERIES` | 2 | 1x2 | 22 |
| HITS | 2 | 1x2 | 24 |
| `HITS_RHP` | 2 | 1x2 | 26 |
| `HITS_LHP` | 2 | 1x2 | 28 |
| `HITS_RSP` | 2 | 1x2 | 30 |
| `HITS_HOME` | 2 | 1x2 | 32 |
| `HITS_AWAY` | 2 | 1x2 | 34 |
| `HITS_TMON` | 2 | 1x2 | 36 |
| `HITS_TMON_RHP` | 2 | 1x2 | 38 |
| `HITS_TMON_LHP` | 2 | 1x2 | 40 |
| `HITS_LMON` | 2 | 1x2 | 42 |
| `HITS_SERIES` | 2 | 1x2 | 44 |
| `DOUBLES` | 2 | 1x2 | 46 |
| `DOUBLES_TMON` | 2 | 1x2 | 48 |
| `DOUBLES_LMON` | 2 | 1x2 | 50 |
| `DOUBLES_SERIES` | 2 | 1x2 | 52 |
| `TRIPLES` | 2 | 1x2 | 54 |
| `TRIPLES_TMON` | 2 | 1x2 | 56 |
| `TRIPLES_LMON` | 2 | 1x2 | 58 |
| `TRIPLES_SERIES` | 2 | 1x2 | 60 |
| HR | 2 | 1x2 | 62 |
| `HR_RHP` | 2 | 1x2 | 64 |
| `HR_LHP` | 2 | 1x2 | 66 |
| `HR_HOME` | 2 | 1x2 | 68 |
| `HR_AWAY` | 2 | 1x2 | 70 |
| `HR_TMON` | 2 | 1x2 | 72 |
| `HR_TMON_RHP` | 2 | 1x2 | 74 |
| `HR_TMON_LHP` | 2 | 1x2 | 76 |
| `HR_LMON` | 2 | 1x2 | 78 |
| `HR_SERIES` | 2 | 1x2 | 80 |
| RUNS | 2 | 1x2 | 82 |
| RBI | 2 | 1x2 | 84 |
| `RBI_RHP` | 2 | 1x2 | 86 |
| `RBI_LHP` | 2 | 1x2 | 88 |
| `RBI_RSP` | 2 | 1x2 | 90 |
| `RBI_HOME` | 2 | 1x2 | 92 |
| `RBI_AWAY` | 2 | 1x2 | 94 |
| `RBI_TMON` | 2 | 1x2 | 96 |
| `RBI_LMON` | 2 | 1x2 | 98 |
| `RBI_SERIES` | 2 | 1x2 | 100 |
| `STRIKEOUTS` | 2 | 1x2 | 102 |
| `STRIKEOUTS_RHP` | 2 | 1x2 | 104 |
| `STRIKEOUTS_LHP` | 2 | 1x2 | 106 |
| `STRIKEOUTS_TMON` | 2 | 1x2 | 108 |
| `STRIKEOUTS_SRS` | 2 | 1x2 | 110 |
| BASE_on_BALLS | 2 | 1x2 | 112 |
| `BB_TMON` | 2 | 1x2 | 114 |
| `BB_LMON` | 2 | 1x2 | 116 |
| IBB | 2 | 1x2 | 118 |
| `HIT_BY_PITCH` | 2 | 1x2 | 120 |
| `SAC_FLY` | 2 | 1x2 | 122 |
| `SAC_HITS` | 2 | 1x2 | 124 |
| `GROUNDED_DP` | 2 | 1x2 | 126 |
| `ASSISTS` | 2 | 1x2 | 128 |
| `ASSISTS_TMON` | 2 | 1x2 | 130 |
| `PUTOUTS` | 2 | 1x2 | 132 |
| `PUTOUTS_TMON` | 2 | 1x2 | 134 |
| `ERRORS` | 2 | 1x2 | 136 |
| `ERRORS_TMON` | 2 | 1x2 | 138 |
| `INNINGS` | 2 | 1x2 | 140 |
| `PASSED_BALLS` | 2 | 1x2 | 142 |
| `STOLEN_BASES` | 2 | 1x2 | 144 |
| `SB_TMON` | 2 | 1x2 | 146 |
| `SB_SERIES` | 2 | 1x2 | 148 |
| `CAUGHT_STEALING` | 2 | 1x2 | 150 |
| `CS_TMON` | 2 | 1x2 | 152 |
| `HIT_STRK_DATA` | 2 | 1x2 | 154 |
| `HIT_STRK_GAMES` | 2 | 1x2 | 156 |
| `TOTAL_BASES` | 2 | 1x2 | 158 |
| `TOTAL_BASES_TMON` | 2 | 1x2 | 160 |
| `TOTAL_BASES_LMON` | 2 | 1x2 | 162 |
| `EXTRA_BASE_HITS` | 2 | 1x2 | 164 |
| `PLATE_APP` | 2 | 1x2 | 166 |
| `P_GAMES` | 2 | 1x2 | 168 |
| `P_G_HOME` | 2 | 1x2 | 170 |
| `P_G_AWAY` | 2 | 1x2 | 172 |
| `P_G_TMON` | 2 | 1x2 | 174 |
| `P_G_SERIES` | 2 | 1x2 | 176 |
| `P_G_STARTED` | 2 | 1x2 | 178 |
| `P_COMPLETEGAMES` | 2 | 1x2 | 180 |
| `P_SHUTOUTS` | 2 | 1x2 | 182 |
| `P_QUALITYSTARTS` | 2 | 1x2 | 184 |
| `P_WINS` | 2 | 1x2 | 186 |
| `P_W_STREAK` | 2 | 1x2 | 188 |
| `P_W_HOME` | 2 | 1x2 | 190 |
| `P_W_AWAY` | 2 | 1x2 | 192 |
| `P_W_TMON` | 2 | 1x2 | 194 |
| `P_W_LMON` | 2 | 1x2 | 196 |
| `P_LOSSES` | 2 | 1x2 | 198 |
| `P_L_STREAK` | 2 | 1x2 | 200 |
| `P_L_HOME` | 2 | 1x2 | 202 |
| `P_L_AWAY` | 2 | 1x2 | 204 |
| `P_L_TMON` | 2 | 1x2 | 206 |
| `P_L_LMON` | 2 | 1x2 | 208 |
| `P_SAVES` | 2 | 1x2 | 210 |
| `P_SV_STREAK` | 2 | 1x2 | 212 |
| `P_SV_HOME` | 2 | 1x2 | 214 |
| `P_SV_AWAY` | 2 | 1x2 | 216 |
| `P_SV_TMON` | 2 | 1x2 | 218 |
| `P_SV_LMON` | 2 | 1x2 | 220 |
| `P_SV_SERIES` | 2 | 1x2 | 222 |
| `P_BLOWNSAVES` | 2 | 1x2 | 224 |
| `P_B_SAVES_TMON` | 2 | 1x2 | 226 |
| `P_B_SAVES_LMON` | 2 | 1x2 | 228 |
| `P_HOLDS` | 2 | 1x2 | 230 |
| `P_ATBATS` | 2 | 1x2 | 232 |
| `P_AB_RHB` | 2 | 1x2 | 234 |
| `P_AB_LHB` | 2 | 1x2 | 236 |
| `P_AB_RSP` | 2 | 1x2 | 238 |
| `P_HITS` | 2 | 1x2 | 240 |
| `P_H_RHB` | 2 | 1x2 | 242 |
| `P_H_LHB` | 2 | 1x2 | 244 |
| `P_H_RSP` | 2 | 1x2 | 246 |
| `P_HITS_TMON` | 2 | 1x2 | 248 |
| `P_HITS_LMON` | 2 | 1x2 | 250 |
| `P_RUNS` | 2 | 1x2 | 252 |
| `P_EARNEDRUNS` | 2 | 1x2 | 254 |
| `P_ER_HOME` | 2 | 1x2 | 256 |
| `P_ER_AWAY` | 2 | 1x2 | 258 |
| `P_ER_TMON` | 2 | 1x2 | 260 |
| `P_ER_LMON` | 2 | 1x2 | 262 |
| `P_ER_SER` | 2 | 1x2 | 264 |
| `P_HOMERUNS` | 2 | 1x2 | 266 |
| `P_HOMERUNS_TMON` | 2 | 1x2 | 268 |
| `P_HOMERUNS_LMON` | 2 | 1x2 | 270 |
| `P_BASEONBALLS` | 2 | 1x2 | 272 |
| `P_BB_TMON` | 2 | 1x2 | 274 |
| `P_BB_LMON` | 2 | 1x2 | 276 |
| `P_STRIKEOUTS` | 2 | 1x2 | 278 |
| `P_SO_RHB` | 2 | 1x2 | 280 |
| `P_SO_LHB` | 2 | 1x2 | 282 |
| `P_SO_RSP` | 2 | 1x2 | 284 |
| `P_SO_HOME` | 2 | 1x2 | 286 |
| `P_SO_AWAY` | 2 | 1x2 | 288 |
| `P_SO_TMON` | 2 | 1x2 | 290 |
| `P_SO_LMON` | 2 | 1x2 | 292 |
| `P_SO_SRS` | 2 | 1x2 | 294 |
| `P_TOTAL_BF` | 2 | 1x2 | 296 |
| `P_IP` | 2 | 1x2 | 298 |
| `P_IP_HOME` | 2 | 1x2 | 300 |
| `P_IP_AWAY` | 2 | 1x2 | 302 |
| `P_IP_TMON` | 2 | 1x2 | 304 |
| `P_IP_LMON` | 2 | 1x2 | 306 |
| `P_IP_SERIES` | 2 | 1x2 | 308 |
| `P_WILDPITCHES` | 2 | 1x2 | 310 |
| `P_HIT_BATSMEN` | 2 | 1x2 | 312 |

</details>
<details>
<summary><code>D_ROSTER_MOVES</code> · 1 fields · 2 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| `NUM_MOVES` | 2 | 1x2 | 0 |

</details>

### PLYA0000000009A18EC3

No class schema in this save (empty or not yet written).

### SETT00000000122054E2

4 classes; the schema ends at byte 7,758 of 17,282.

| Class | Bytes | Fields | Values |
|---|---|---|---|
| `D_CSTM_SETTINGS` | 132 | 4 | 19 |
| `D_USER_SETTINGS` | 7108 | 222 | 237 |
| `D_FRANOPTIONS` | 388 | 12 | 12 |
| `D_ORTCOUNTERS` | 36 | 1 | 238 |

Fields are listed per class below. Type is the element width, Dims the element count by capacity, and Offset the byte position inside that class's `[DATA]` value block.

<details>
<summary><code>D_CSTM_SETTINGS</code> · 4 fields · 19 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| `PROFILE_NAME` | 1 | 16x16 | 0 |
| `ORG_ID` | 1 | 1x1 | 16 |
| `LOADED` | 1 | 1x1 | 17 |
| `DEFAULT` | 1 | 1x1 | 18 |

</details>
<details>
<summary><code>D_USER_SETTINGS</code> · 222 fields · 237 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| `HITTING_DIFF` | 1 | 1x1 | 0 |
| `PITCHING_DIFF` | 1 | 1x1 | 1 |
| `PITCHING_INT` | 1 | 1x1 | 2 |
| `BATTING_INT` | 1 | 1x1 | 3 |
| `GUESS_PITCH` | 1 | 1x1 | 4 |
| `SWING_ANALYSIS` | 1 | 1x1 | 5 |
| `PITCHER_CONF` | 1 | 1x1 | 6 |
| `BATTING_CURSOR` | 1 | 1x1 | 7 |
| `BATTER_WALKUP` | 1 | 1x1 | 8 |
| `UMP_TENDENCIES` | 1 | 1x1 | 9 |
| `ABS_CHALLENGE` | 1 | 1x1 | 10 |
| `UMP_CLOSEPLAYS` | 1 | 1x1 | 11 |
| `CHECKSWING_APP` | 1 | 1x1 | 12 |
| `BALKS` | 1 | 1x1 | 13 |
| API | 1 | 1x1 | 14 |
| `RTTS_FLD` | 1 | 1x1 | 15 |
| `BATTINGVIEW` | 1 | 1x1 | 16 |
| `PITCHING_VIEW` | 1 | 1x1 | 17 |
| `FIELDINGVW_OFF` | 1 | 1x1 | 18 |
| `FIELDINGVW_DEF` | 1 | 1x1 | 19 |
| `MM_BAT_VIEW` | 1 | 1x1 | 20 |
| `MM_FLD_VIEW` | 1 | 1x1 | 21 |
| `STRIKEZONES` | 1 | 1x1 | 22 |
| `HOTZONES` | 1 | 1x1 | 23 |
| `BALLMARKER_FLD` | 1 | 1x1 | 24 |
| `BALLMARKER_PIT` | 1 | 1x1 | 25 |
| `CALLTEXT` | 1 | 1x1 | 26 |
| `AUTO_BASE_RUN` | 1 | 1x1 | 27 |
| `AUTOSLIDING` | 1 | 1x1 | 28 |
| `AUTO_THROWING` | 1 | 1x1 | 29 |
| `FIELDER_ASSIST` | 1 | 1x1 | 30 |
| `FIELDER_DJ` | 1 | 1x1 | 31 |
| `CROWDSOUND` | 1 | 1x1 | 32 |
| `SOUNDEFFECTS` | 1 | 1x1 | 33 |
| ANNOUNCER1 | 1 | 1x1 | 34 |
| `PA_VOLUME` | 1 | 1x1 | 35 |
| `CDVOLUME` | 1 | 1x1 | 36 |
| `DUALSHOCKFLAG` | 1 | 1x1 | 37 |
| `BROADCAST_VIEWS` | 1 | 1x1 | 38 |
| `BASERUNNINGWIND` | 1 | 1x1 | 39 |
| `BASERUN_CTRL` | 1 | 1x1 | 40 |
| `HR_CEL_CAMERA` | 1 | 1x1 | 41 |
| `HEADSET` | 1 | 1x1 | 42 |
| `THROWING_METER` | 1 | 1x1 | 43 |
| `RTTS_FIELDOPPS` | 1 | 1x1 | 44 |
| `RTTS_BASERUNOPPS` | 1 | 1x1 | 45 |
| `RTTS_CPUTTEAMHIT` | 1 | 1x1 | 46 |
| `AUTO_WARM_UP` | 1 | 1x1 | 47 |
| `PITCH_DELAY` | 1 | 1x1 | 48 |
| `CATCHER_OPP` | 1 | 1x1 | 49 |
| `RTTS_BASERUNNING` | 1 | 1x1 | 50 |
| `HR_DERBY_CAMERA` | 1 | 1x1 | 51 |
| `THROW_INTERFACE` | 1 | 1x1 | 52 |
| `THROW_CANCELLING` | 1 | 1x1 | 53 |
| `EJECTIONS` | 1 | 1x1 | 54 |
| `INJURIES` | 1 | 1x1 | 55 |
| `TICK_PSN_UPDATES` | 1 | 1x1 | 56 |
| `AUTO_SAVING` | 1 | 1x1 | 57 |
| `FOUL_BALL_CAMERA` | 1 | 1x1 | 58 |
| `MOTION_BAT_STYLE` | 1 | 1x1 | 59 |
| `MOTION_BAT_STNCE` | 1 | 1x1 | 60 |
| `MOTION_PIT_TYPE` | 1 | 1x1 | 61 |
| `MOTION_FLDG_CTRL` | 1 | 1x1 | 62 |
| `MN_FLDG_CTRL_DIF` | 1 | 1x1 | 63 |
| `PN_HITTING_DIFF` | 1 | 1x1 | 64 |
| `PN_PITCHING_DIFF` | 1 | 1x1 | 65 |
| `PN_GUESS_PITCH` | 1 | 1x1 | 66 |
| `PN_STRIKEZONES` | 1 | 1x1 | 67 |
| `PN_HOTZONES` | 1 | 1x1 | 68 |
| `PN_UMPIRE_TEND` | 1 | 1x1 | 69 |
| `PN_EJECTIONS` | 1 | 1x1 | 70 |
| `PN_INJURIES` | 1 | 1x1 | 71 |
| `PN_BCAST_VIEWS` | 1 | 1x1 | 72 |
| `PN_BALKS` | 1 | 1x1 | 73 |
| `PITCH_INFO` | 1 | 1x1 | 74 |
| `BACK_TOUCH` | 1 | 1x1 | 75 |
| `DEFENSIVE_SHIFT` | 1 | 1x1 | 76 |
| `GR_HITTING_DIFF` | 1 | 1x1 | 77 |
| `GR_PITCHING_DIFF` | 1 | 1x1 | 78 |
| `GR_INNINGS` | 1 | 1x1 | 79 |
| `GR_GUESS_PITCH` | 1 | 1x1 | 80 |
| `GR_STRIKEZONES` | 1 | 1x1 | 81 |
| `GR_HOTZONES` | 1 | 1x1 | 82 |
| `GR_EJECTIONS` | 1 | 1x1 | 83 |
| `GR_INJURIES` | 1 | 1x1 | 84 |
| `GR_BCAST_VIEWS` | 1 | 1x1 | 85 |
| `GR_GAME_MODE` | 1 | 1x1 | 86 |
| `GR_BALKS` | 1 | 1x1 | 87 |
| `PULSE_METER_DISP` | 1 | 1x1 | 88 |
| `PCI_TRANSPARENCY` | 1 | 1x1 | 89 |
| `GAME_LOG_ORDER` | 1 | 1x1 | 90 |
| `SCOREBAR_DISPLAY` | 1 | 1x1 | 91 |
| `PITCH_SELECT_DIS` | 1 | 1x1 | 92 |
| `BEGINNER_SLIDER` | 1 | 1x1 | 93 |
| `DECISION_TIMER` | 1 | 1x1 | 94 |
| `BEGINNERSLIDER_P` | 1 | 1x1 | 95 |
| `SIM_SPEED` | 1 | 1x1 | 96 |
| `DYNAMIC_PROG_B` | 1 | 1x1 | 97 |
| `DYNAMIC_PROG_P` | 1 | 1x1 | 98 |
| `PLAYNOW_GPC` | 1 | 1x1 | 99 |
| `GAMEROOM_GPC` | 1 | 1x1 | 100 |
| `DIR_HIT_INDCATR` | 1 | 1x1 | 101 |
| `BAT_INT_INPUT` | 1 | 1x1 | 102 |
| `BAT_INT_CAMSHIFT` | 1 | 1x1 | 103 |
| `LEADERBOARD_DISP` | 1 | 1x1 | 104 |
| `LDRBRD_DSPLY_TYP` | 1 | 1x1 | 105 |
| `AUDIO_PRESETS` | 1 | 1x1 | 106 |
| `DYN_DIFF_UPDATES` | 1 | 1x1 | 107 |
| `GT_BATTING` | 1 | 1x1 | 108 |
| `GT_BASERUNNING` | 1 | 1x1 | 109 |
| `GT_PITCHING` | 1 | 1x1 | 110 |
| `GT_FIELDING` | 1 | 1x1 | 111 |
| `SHOWTIME_DISPLAY` | 1 | 1x1 | 112 |
| `RTTS_THROW_IFACE` | 1 | 1x1 | 113 |
| `PCI_ANCHOR_RESET` | 1 | 1x1 | 114 |
| `PITCH_FEEDBACK` | 1 | 1x1 | 115 |
| `GAME_RESOLUTION` | 1 | 1x1 | 116 |
| `HDR_MODE` | 1 | 1x1 | 117 |
| `RTTS_IF_FLD_RCTN` | 1 | 1x1 | 118 |
| `SOTS_VOLUME` | 1 | 1x1 | 119 |
| `PREPITCH_CAMERAS` | 1 | 1x1 | 120 |
| `PREPITCH_TYPES` | 1 | 1x1 | 121 |
| `PRE_PITCH_FREQ` | 1 | 1x1 | 122 |
| `WALL_RIBBON` | 1 | 1x1 | 123 |
| `AUTO_INF_JUMP` | 1 | 1x1 | 124 |
| `AUTO_INF_DIVE` | 1 | 1x1 | 125 |
| `PCI_CENTER` | 1 | 1x1 | 126 |
| `PCI_INNER` | 1 | 1x1 | 127 |
| `PCI_OUTER` | 1 | 1x1 | 128 |
| `PCI_COLOR` | 1 | 1x1 | 129 |
| `PCI_FADEOUT` | 1 | 1x1 | 130 |
| `CROSS_PLAT_PLAY` | 1 | 1x1 | 131 |
| WIND | 1 | 1x1 | 132 |
| `V_CAM_MOVEMENT` | 1 | 1x1 | 133 |
| `H_CAM_MOVEMENT` | 1 | 1x1 | 134 |
| `JUKEBOX_MUSIC` | 1 | 1x1 | 135 |
| `CRAS_TUTORIAL` | 1 | 1x1 | 136 |
| `FIELDING_DIFF` | 1 | 1x1 | 137 |
| `ROUTE_BALL_IND` | 1 | 1x1 | 138 |
| `BASE_PLAY_ICON` | 1 | 1x1 | 139 |
| `NO_MARKER_DRIFT` | 1 | 1x1 | 140 |
| `GAME_BALANCE` | 1 | 1x1 | 141 |
| `RTTS_GAME_FLOW` | 1 | 1x1 | 142 |
| `CAMERA_SPEED` | 1 | 1x1 | 143 |
| `PROP_SORTING` | 1 | 1x1 | 144 |
| `PROP_SEARCHING` | 1 | 1x1 | 145 |
| `PROP_ROTATION` | 1 | 1x1 | 146 |
| `PROP_MOVEMENT` | 1 | 1x1 | 147 |
| `WALL_SORTING` | 1 | 1x1 | 148 |
| `RAISE_WALL` | 1 | 1x1 | 149 |
| `ACCESSIBILITY` | 1 | 1x1 | 150 |
| `PCI_ANCHOR` | 1 | 1x1 | 151 |
| `PCI_ANCHOR_DOTS` | 1 | 1x1 | 152 |
| `PLAYER_NAME_DIS` | 1 | 1x1 | 153 |
| `GT_NEW_FEATURE` | 1 | 1x1 | 154 |
| `IG_NOTIFICATIONS` | 1 | 1x1 | 155 |
| `BAT_CNTRLS_DSPLY` | 1 | 1x1 | 156 |
| `MOB_HITTING_DIFF` | 1 | 1x1 | 157 |
| `MOB_PITCH_DIFF` | 1 | 1x1 | 158 |
| `MOB_HIT_CAM` | 1 | 1x1 | 159 |
| `MOB_PITCH_CAM` | 1 | 1x1 | 160 |
| `PITCH_CLOCK` | 1 | 1x1 | 161 |
| `RTTS_BFP_PROMPT` | 1 | 1x1 | 162 |
| `RTTS_BR_PROMPT` | 1 | 1x1 | 163 |
| `PCI_ANC_RHP_RHH` | 1 | 1x1 | 164 |
| `PCI_ANC_RHP_LHH` | 1 | 1x1 | 165 |
| `BUG_ANC_LHP_RHH` | 1 | 1x1 | 166 |
| `BUG_ANC_LHP_LHH` | 1 | 1x1 | 167 |
| `AUTO_BULLPEN` | 1 | 1x1 | 168 |
| `INTERACTIVESTORY` | 1 | 1x1 | 169 |
| `REACTION_DISPLAY` | 1 | 1x1 | 170 |
| `AMBUSH_HIT_CTRLS` | 1 | 1x1 | 171 |
| `PITCH_HIST_DIS` | 1 | 1x1 | 172 |
| `PM_RING_COLOR` | 1 | 1x1 | 173 |
| `PITCHER_DELIVERY` | 1 | 1x1 | 174 |
| `HR_CAM` | 1 | 1x1 | 175 |
| `PITCH_COM` | 1 | 1x1 | 176 |
| `PITCHCOM_AUDIO` | 1 | 1x1 | 177 |
| `PITCHCOM_VOLUME` | 1 | 1x1 | 178 |
| `MOTION_BLUR` | 1 | 1x1 | 179 |
| `FAN_YELLS` | 1 | 1x1 | 180 |
| `PA_MUSIC` | 1 | 1x1 | 181 |
| `PA_SFX` | 1 | 1x1 | 182 |
| `MENU_SFX` | 1 | 1x1 | 183 |
| `UMP_VOLUME` | 1 | 1x1 | 184 |
| `PL_YELLS` | 1 | 1x1 | 185 |
| `PL_YELLS_VOL` | 1 | 1x1 | 186 |
| `PCI_SENSITIVITY` | 1 | 1x1 | 187 |
| `PCI_ZF_SENS` | 1 | 1x1 | 188 |
| `PCI_ANCHOR_MIR` | 1 | 1x1 | 189 |
| `PLOT_COLORS` | 1 | 1x1 | 190 |
| `PLOT_FILL` | 1 | 1x1 | 191 |
| `PLOT_TEXT` | 1 | 1x1 | 192 |
| `PLOT_FILTER` | 1 | 1x1 | 193 |
| `PLOT_SITUATION` | 1 | 1x1 | 194 |
| `MONO_AUDIO` | 1 | 1x1 | 195 |
| CC | 1 | 1x1 | 196 |
| `LEAGUE_UPD` | 1 | 1x1 | 197 |
| `P_FIXED_LOC` | 1 | 1x1 | 198 |
| `P_PLOT_COLORS` | 1 | 1x1 | 199 |
| `P_PLOT_FILL` | 1 | 1x1 | 200 |
| `P_PLOT_TEXT` | 1 | 1x1 | 201 |
| `P_PLOT_FILTER` | 1 | 1x1 | 202 |
| `P_PLOT_SITUATION` | 1 | 1x1 | 203 |
| `COOP_BR_CAM` | 1 | 1x1 | 204 |
| `MAS_VOL` | 1 | 1x1 | 205 |
| `MONO_AUD_BAL` | 1 | 1x1 | 206 |
| `OFF_P_HIS` | 1 | 1x1 | 207 |
| `DEF_P_HIS` | 1 | 1x1 | 208 |
| `PLOC_SENS` | 1 | 1x1 | 209 |
| `STICK_DRIFT_P` | 1 | 1x1 | 210 |
| `STICK_DRIFT` | 1 | 1x1 | 211 |
| `BZ_HIT_INDCATR` | 1 | 1x1 | 212 |
| `C_FIXED_LOC` | 1 | 1x1 | 213 |
| `CLOC_SENS` | 1 | 1x1 | 214 |
| `STICK_DRIFT_C` | 1 | 1x1 | 215 |
| `H_DOF` | 1 | 1x1 | 216 |
| `BZ_COLOR` | 1 | 1x1 | 217 |
| `BZ_TRANSPARENCY` | 1 | 1x1 | 218 |
| `BZ_CDISPLAY` | 1 | 1x1 | 219 |
| `BZ_FADEOUT` | 1 | 1x1 | 220 |
| `GAME_TIPS` | 1 | 16x16 | 221 |

</details>
<details>
<summary><code>D_FRANOPTIONS</code> · 12 fields · 12 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| `LINEUPS` | 1 | 1x1 | 0 |
| `ROSTER_MOVES` | 1 | 1x1 | 1 |
| 40_MAN_ROSTER | 1 | 1x1 | 2 |
| `WAIVERS` | 1 | 1x1 | 3 |
| `INJURIES` | 1 | 1x1 | 4 |
| `MANAGEMENT` | 1 | 1x1 | 5 |
| `TRADES` | 1 | 1x1 | 6 |
| `FREEAGENCY` | 1 | 1x1 | 7 |
| `CONTRACTS` | 1 | 1x1 | 8 |
| `SCOUTING` | 1 | 1x1 | 9 |
| `ARBITRATION` | 1 | 1x1 | 10 |
| `RENEWABLES` | 1 | 1x1 | 11 |

</details>
<details>
<summary><code>D_ORTCOUNTERS</code> · 1 fields · 238 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| `ORT_COUNTERS` | 1 | 238x238 | 0 |

</details>

## Field descriptor

A field descriptor is `[property id, type, dim1, dim2, 0]`. Each registration builder writes a 32-byte record per field, `[name][0][attr0][attr1]`, with `type = attr0.u16[2]`, `dim1 = attr0.u16[3]` and `dim2 = attr1.u16[0]`.

Reconstructing the builders from their own code and comparing with the saves gives 18 exact matches in 19 field comparisons across three classes; the one non-match is a name that is not a save field.

| Field | Builder attrs | Predicted | Save |
|---|---|---|---|
| `PROFILE_NAME` | `0x0010000100000000` / `0x8000000000000010` | type 1, 16×16 | `[1,16,16]` |
| `ORG_ID` | `0x0001000100000000` / `0x8000000000000001` | type 1, 1×1 | `[1,1,1]` |
| `SCORES` | `0x0001000800000000` / `0x8000000000000008` | type 8, 1×8 | `[8,1,8]` |
| `STARTINGPITCHER` | `0x0001000200000000` / `0x8000000000000002` | type 2, 1×2 | `[2,1,2]` |

The type values seen (1, 2, 3, 4, 8) are element widths in bytes. The property id comes from elsewhere; the fifth u16 is always 0.

## Value sizes

Value bytes for a class are Σ (type × dim1) over its fields, with `dim2` a capacity or stride that does not affect the size. Four classes check exactly:

| Class | Prediction | Measured |
|---|---|---|
| `D_CSTM_SETTINGS` | 16 + 1 + 1 + 1 = 19 | 19 |
| `D_USER_SETTINGS` | 221×1 + 16 = 237 | 237 |
| `D_FRANOPTIONS` | 12×1 = 12 | 12 |
| `D_ORTCOUNTERS` | 238×1 = 238 | 238 |

The `Values` column in the class tables is that prediction.

## Writer

`0x7000df270c` writes `[DESC]`, `0x7000df27d4` writes `[DATA]`, and the per-class writer (for the settings classes, `0x70018286f0`) emits one entry per property through `0x7000df1e90`, which builds a type word as `4 | (type << 5)` and passes a 16-byte packet to the archive writer `0x7000df1d30`.

The metadata tables are not in the image: the same builders create them at start-up in `.bss`, around `0x70022a6000`, and reading their store sequence offline is what produced the matches above. One value block also decodes by hand: `D_CSTM_SETTINGS` is `CASUAL` and a NUL, followed by 12 bytes: a NUL-terminated string and three 4-byte scalars, matching its four fields.

## Editing

`tools/save_edit.py set-field` finds a class's record in `[DATA]`, computes the field's offset from the value model, patches it, recompresses and rewrites the hash:

```text
python -I tools/save_edit.py set-field --profile <profile> --slot SETT00000000122054E2 \
    --class D_CSTM_SETTINGS --field PROFILE_NAME --string TESTNAME --write
```

On a copy of the settings save it turned `CASUAL` into `TESTNAME` at archive offset `0x1e68`; the archive re-read identical and the hash verified.

The edit loads. Proof, 2026-11-24: the edit was applied to a copy of the whole profile (`work/scratch/load-test`, the real profile untouched), `mlb.exe --profile work/scratch/load-test` started, and the settings preset list showed `TESTNAME` in the row that read `CASUAL`; a memory dump of that run contains `TESTNAME`.

A minimal profile with only the save slot failed, because the game created a new user id and never read the edited save; the full copy preserved the user id.

## Value destinations

The save classes are not memory structs: the loader dispatches fields into engine structures. Measured by changing a field and diffing two memory dumps (`D_CSTM_SETTINGS`, 2026-11-24):

| Field | Destination | Evidence |
|---|---|---|
| `PROFILE_NAME` | `0x7003ae1ef2`, 16-byte slots | `TESTNAME` appears there; the screen shows it |
| `ORG_ID` | `0x7003ae1ed4`, 1-byte slots | changing 25 to 165 altered exactly that byte |
| `LOADED` | none, a loader flag | set to 0, the loader skips the preset and clears both tables |
| `DEFAULT` | none, a loader flag | same behaviour |

The two tables are UI data, referenced by a static engine descriptor at `0x7002292850`. Their owner's constructor `0x7000c7bd20` clears `0x1e0` (480) bytes of the name table, thirty 16-byte slots, and 24 bytes of the org table; a live trace shows five UI constructors calling it. The code that fills the tables from the archive was not isolated.

So there is no single class-offset table: a field either has its own destination in engine state or is consumed while loading.

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
