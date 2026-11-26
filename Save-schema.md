`_Generated` by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._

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

## The container

**`SAVEINFO` is 168 bytes**: display name at 0 (96, NUL padded), a Unix time at 128, and at 136 a SHA-256 over the *compressed* `SAVE_000` bytes. Changing the display name does not touch the hash; changing the archive does, and `tools/save_edit.py` recompresses and rehashes it (`recompress --write`), verified by decompressing the result back to the same bytes.

**The archive** is `[DESC]` (this schema) then `[DATA]`: for each class, its name, a u32, then that class's value bytes. Strings are NUL-terminated. The next section is the decoded schema of each save on this machine.

## Schema by save

### FRAN000000006DC0E6E7

31 classes; the schema ends at byte 22,006 of 52,359,168.

| Class | Bytes | Fields | Values |
|---|---|---|---|
| D`_AWARD_WINNERS` | 4 | 0 | 0 |
| D`_AWARD_INFO` | 4 | 0 | 0 |
| D`_AWARD_STRUCT` | 292 | 9 | 70 |
| D`_GIP_DATA` | 516 | 16 | 43 |
| D`_GAME_OPTIONS` | 3204 | 100 | 236 |
| D`_ONE_INN_STATS` | 612 | 19 | 19 |
| D`_LLEADER_INFO` | 4 | 0 | 0 |
| D`_LEAGUE_LEADER` | 260 | 8 | 42 |
| D`_MLB_RECORDS` | 4 | 0 | 0 |
| D`_MLB_RECORD` | 196 | 6 | 39 |
| D`_PLAYER_INFO` | 36 | 1 | 2 |
| D`_PLAYER_ACC` | 484 | 15 | 86 |
| D`_PLAYER_APP` | 1092 | 34 | 241 |
| D`_PLAYER_ATTS` | 2148 | 67 | 78 |
| D`_PITCHER_ATTS` | 68 | 2 | 30 |
| D`_GAME_NOTABLE` | 100 | 3 | 10 |
| D`_PLR_PROFILE` | 580 | 18 | 89 |
| D`_PLYR_ANIMS` | 228 | 7 | 12 |
| D`_PLYR_AUDIO` | 196 | 6 | 9 |
| D`_PLYR_FLAGS` | 36 | 1 | 4 |
| D`_QUIRKS` | 36 | 1 | 4 |
| D`_PLYR_CONTRACT` | 132 | 4 | 11 |
| D`_LINEUP` | 68 | 2 | 19 |
| D`_ROSTER_HLPR` | 164 | 5 | 388 |
| D`_PLAYER_STATS` | 2692 | 84 | 103 |
| D`_PITCHER_STATS` | 2564 | 80 | 102 |
| D`_TEAM_PROF` | 452 | 14 | 64 |
| D`_TRADING_BLOCK` | 4 | 0 | 0 |
| D`_TEAM_TRD_BLK` | 132 | 4 | 53 |
| D`_TEAM_STATS` | 5028 | 157 | 314 |
| D`_ROSTER_MOVES` | 36 | 1 | 2 |

Fields are listed per class below. Type is the element width, Dims the element count by capacity, and Offset the byte position inside that class's `[DATA]` value block.

<details>
<summary>D<code>_AWARD_STRUCT</code> · 9 fields · 70 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| PLAYER | 2 | 1x2 | 0 |
| POS`_INDEX` | 1 | 1x1 | 2 |
| TEAM | 1 | 1x1 | 3 |
| STAT`_TOTAL` | 4 | 1x4 | 4 |
| STAT`_VAL` | 4 | 7x28 | 8 |
| FIRST`_NAME` | 1 | 16x16 | 36 |
| LAST`_NAME` | 1 | 16x16 | 52 |
| HISTORICAL`_REC` | 1 | 1x1 | 68 |
| HITTING`_BASED` | 1 | 1x1 | 69 |

</details>
<details>
<summary>D<code>_GIP_DATA</code> · 16 fields · 43 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| PACKED_32 | 4 | 1x4 | 0 |
| SCORES | 8 | 1x8 | 4 |
| RUNNERS | 3 | 1x3 | 12 |
| RUNNERPITCHER | 3 | 1x3 | 15 |
| RUNNEREARNED | 3 | 1x3 | 18 |
| STARTINGPITCHER | 2 | 1x2 | 21 |
| CURRENTPITCHER | 2 | 1x2 | 23 |
| LASTPITCHER | 2 | 1x2 | 25 |
| WINNINGPITCHER | 1 | 1x1 | 27 |
| LOSINGPITCHER | 1 | 1x1 | 28 |
| SAVINGPITCHER | 1 | 1x1 | 29 |
| SAVEQUALIFY | 1 | 1x1 | 30 |
| PTR`_BALL_CNT` | 2 | 1x2 | 31 |
| PTR`_STRK_CNT` | 2 | 1x2 | 33 |
| BULLPEN`_PTR_INX` | 4 | 1x4 | 35 |
| BULLPEN`_PTR_WRM` | 4 | 1x4 | 39 |

</details>
<details>
<summary>D<code>_GAME_OPTIONS</code> · 100 fields · 236 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| PLAYMODE | 1 | 1x1 | 0 |
| HOMETEAM | 1 | 1x1 | 1 |
| AWAYTEAM | 1 | 1x1 | 2 |
| INNINGSPLAYED | 1 | 1x1 | 3 |
| INNINGS | 1 | 1x1 | 4 |
| TEMPERATURE | 1 | 1x1 | 5 |
| CLOUD`_COVER` | 1 | 1x1 | 6 |
| DHOPTION | 1 | 1x1 | 7 |
| DHFLAG | 1 | 1x1 | 8 |
| STADIUM | 1 | 1x1 | 9 |
| CRIT`_SITUATION` | 1 | 1x1 | 10 |
| NUMPLAYERS | 1 | 1x1 | 11 |
| CC`_SUBSTITUTIONS` | 1 | 1x1 | 12 |
| FEMALE`_ROSTERS` | 1 | 1x1 | 13 |
| FRAN`_MODE` | 1 | 1x1 | 14 |
| JOYPAD0 | 1 | 1x1 | 15 |
| JOYPAD1 | 1 | 1x1 | 16 |
| JOYPAD2 | 1 | 1x1 | 17 |
| JOYPAD3 | 1 | 1x1 | 18 |
| GAMEMODE | 1 | 1x1 | 19 |
| MODESTATE | 1 | 1x1 | 20 |
| MANAGERMODE | 1 | 1x1 | 21 |
| TRAININGMODE | 1 | 1x1 | 22 |
| TRAININGPLAYER | 1 | 1x1 | 23 |
| TRAININGDATA | 1 | 1x1 | 24 |
| TRAININGPITCHES | 1 | 1x1 | 25 |
| CURRENTTEAM | 1 | 1x1 | 26 |
| VIEWEDORG | 1 | 1x1 | 27 |
| CURLEAGUETYPE | 1 | 1x1 | 28 |
| SEASONTYPE | 1 | 1x1 | 29 |
| CPUTRADING | 1 | 1x1 | 30 |
| INSTANT`_TRADES` | 1 | 1x1 | 31 |
| PLAYOFFROUND | 1 | 1x1 | 32 |
| PA`_ANNOUNCER` | 1 | 1x1 | 33 |
| FANTASY`_DRAFT` | 1 | 1x1 | 34 |
| FORCE`_TRADES` | 1 | 1x1 | 35 |
| IGNORE`_BUDGETS` | 1 | 1x1 | 36 |
| STADIUM`_SELECT` | 1 | 1x1 | 37 |
| CPU`_ROSTER_CTRL` | 1 | 1x1 | 38 |
| OFFSEAS`_NEW_YEAR` | 1 | 1x1 | 39 |
| COMM`_CREW` | 1 | 1x1 | 40 |
| REUSE_41 | 1 | 1x1 | 41 |
| REUSE_42 | 1 | 1x1 | 42 |
| REUSE_43 | 1 | 1x1 | 43 |
| REUSE_44 | 1 | 1x1 | 44 |
| CO`_OP_BAT_HOME` | 1 | 1x1 | 45 |
| CO`_OP_PIT_HOME` | 1 | 1x1 | 46 |
| CO`_OP_CAT_HOME` | 1 | 1x1 | 47 |
| CO`_OP_INF_HOME` | 1 | 1x1 | 48 |
| CO`_OP_OUT_HOME` | 1 | 1x1 | 49 |
| CO`_OP_BAT_AWAY` | 1 | 1x1 | 50 |
| CO`_OP_PIT_AWAY` | 1 | 1x1 | 51 |
| CO`_OP_CAT_AWAY` | 1 | 1x1 | 52 |
| CO`_OP_INF_AWAY` | 1 | 1x1 | 53 |
| CO`_OP_OUT_AWAY` | 1 | 1x1 | 54 |
| TM`_CAPTAIN_AWAY` | 1 | 1x1 | 55 |
| TM`_CAPTAIN_HOME` | 1 | 1x1 | 56 |
| PLAYOFFS`_DS_LEN` | 1 | 1x1 | 57 |
| PLAYOFFS`_CS_LEN` | 1 | 1x1 | 58 |
| PLAYOFFS`_WS_LEN` | 1 | 1x1 | 59 |
| GEN`_PITCH_COUNT` | 1 | 1x1 | 60 |
| HRD`_TIME` | 1 | 1x1 | 61 |
| HRD`_TIMEOUT` | 1 | 1x1 | 62 |
| PRES`_THEME` | 1 | 1x1 | 63 |
| GM`_CONTRACTS` | 1 | 1x1 | 64 |
| REUSE_65 | 1 | 1x1 | 65 |
| ALLOW`_NA_FA` | 1 | 1x1 | 66 |
| TIME`_OF_YEAR` | 1 | 1x1 | 67 |
| TIME`_OF_DAY` | 1 | 1x1 | 68 |
| RETRACTABLE`_ROOF` | 1 | 1x1 | 69 |
| HUMIDITY | 1 | 1x1 | 70 |
| EIGHT`_BIT` | 1 | 1x1 | 71 |
| RETRO`_MODE` | 1 | 1x1 | 72 |
| FOG | 1 | 1x1 | 73 |
| SOCKS`_HOME_TEAM` | 1 | 1x1 | 74 |
| SOCKS`_AWAY_TEAM` | 1 | 1x1 | 75 |
| REUSE_76 | 1 | 1x1 | 76 |
| PLAY`_STYLE` | 1 | 1x1 | 77 |
| EX`_INNING_RUNNER` | 1 | 1x1 | 78 |
| LEVERAGE`_INDEX` | 1 | 1x1 | 79 |
| PLAYER`_MOMENTS` | 1 | 1x1 | 80 |
| MIN`_INNING` | 1 | 1x1 | 81 |
| MIN`_PHM_INNING` | 1 | 1x1 | 82 |
| PRES`_SUBTHEME` | 1 | 1x1 | 83 |
| START`_YEAR` | 2 | 1x2 | 84 |
| SEASONYEAR | 2 | 1x2 | 86 |
| SEASONDATE | 2 | 1x2 | 88 |
| OFFSEASONDATE | 2 | 1x2 | 90 |
| CAREER`_FLAGS` | 4 | 1x4 | 92 |
| MINIGM`_CTRL_INFO` | 1 | 10x10 | 96 |
| MINIGM`_LEAG_INFO` | 1 | 10x10 | 106 |
| USER`_TEAM_FLAGS` | 4 | 1x4 | 116 |
| PROF`_ASSOCIATION` | 1 | 30x30 | 120 |
| SF`_SPLASH_COUNT` | 2 | 1x2 | 150 |
| BUCCO`_BLAST_CNT` | 2 | 1x2 | 152 |
| MIL`_STRIKE_COUNT` | 2 | 1x2 | 154 |
| HR`_DERBY_WINNER` | 2 | 1x2 | 156 |
| START`_TIME` | 2 | 1x2 | 158 |
| UUID`_STR` | 1 | 40x40 | 160 |
| RTTS`_ANYWHERE_PL` | 4 | 9x36 | 200 |

</details>
<details>
<summary>D<code>_ONE_INN_STATS</code> · 19 fields · 19 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| HITS | 1 | 1x1 | 0 |
| RUNS | 1 | 1x1 | 1 |
| ERRORS | 1 | 1x1 | 2 |
| WALKS | 1 | 1x1 | 3 |
| STRIKEOUTS | 1 | 1x1 | 4 |
| HOMERUNS | 1 | 1x1 | 5 |
| LEFT`_ON_BASE` | 1 | 1x1 | 6 |
| MOUND`_VISITS` | 1 | 1x1 | 7 |
| BALKS | 1 | 1x1 | 8 |
| PICKOFFS | 1 | 1x1 | 9 |
| PICKOFFS_D | 1 | 1x1 | 10 |
| LEADOFFS_1ST | 1 | 1x1 | 11 |
| LEADOFFS_2ND | 1 | 1x1 | 12 |
| STEAL_1ST | 1 | 1x1 | 13 |
| STEAL_2ND | 1 | 1x1 | 14 |
| HITANDRUNS | 1 | 1x1 | 15 |
| PITCHOUTS | 1 | 1x1 | 16 |
| BUNTATTEMPTS | 1 | 1x1 | 17 |
| PITCHESTHROWN | 1 | 1x1 | 18 |

</details>
<details>
<summary>D<code>_LEAGUE_LEADER</code> · 8 fields · 42 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| FIRST`_NAME` | 1 | 16x16 | 0 |
| LAST`_NAME` | 1 | 16x16 | 16 |
| STAT`_VAL` | 4 | 1x4 | 32 |
| PLAYER`_NUM` | 2 | 1x2 | 36 |
| POSITION | 1 | 1x1 | 38 |
| TEAM | 1 | 1x1 | 39 |
| PLACE | 1 | 1x1 | 40 |
| TIED | 1 | 1x1 | 41 |

</details>
<details>
<summary>D<code>_MLB_RECORD</code> · 6 fields · 39 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| RECORD`_YEAR` | 2 | 1x2 | 0 |
| RECORD`_AMOUNT` | 2 | 1x2 | 2 |
| RECORD`_ORG` | 1 | 1x1 | 4 |
| PLAYER`_NUM` | 2 | 1x2 | 5 |
| FIRST`_NAME` | 1 | 16x16 | 7 |
| LAST`_NAME` | 1 | 16x16 | 23 |

</details>
<details>
<summary>D<code>_PLAYER_INFO</code> · 1 fields · 2 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| PLAYER`_NUM` | 2 | 1x2 | 0 |

</details>
<details>
<summary>D<code>_PLAYER_ACC</code> · 15 fields · 86 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| PACKED`_U32` | 4 | 3x12 | 0 |
| BAT | 2 | 1x2 | 12 |
| ACCESSORY`_COLORS` | 1 | 60x60 | 14 |
| BAT`_GRIP` | 1 | 1x1 | 74 |
| BATTING`_GLOVES` | 1 | 1x1 | 75 |
| CATCHER`_MASK` | 1 | 1x1 | 76 |
| CATCHER`_SHN_GRD` | 1 | 1x1 | 77 |
| CHEST`_PROTECTOR` | 1 | 1x1 | 78 |
| COMP`_SLEEVES` | 1 | 1x1 | 79 |
| ELBOW`_GUARD` | 1 | 1x1 | 80 |
| GLASSES | 1 | 1x1 | 81 |
| GLOVE | 1 | 1x1 | 82 |
| SHOES | 1 | 1x1 | 83 |
| SHIN`_GUARD` | 1 | 1x1 | 84 |
| WRIST`_BRACES` | 1 | 1x1 | 85 |

</details>
<details>
<summary>D<code>_PLAYER_APP</code> · 34 fields · 241 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| PACKED`_U32` | 4 | 3x12 | 0 |
| FACE`_HAIR_STYLE` | 1 | 4x4 | 12 |
| SKIN_U | 1 | 1x1 | 16 |
| SKIN_V | 1 | 1x1 | 17 |
| WEIGHT`_ADJUST` | 1 | 1x1 | 18 |
| HEAD`_SCALE` | 1 | 1x1 | 19 |
| NECK`_SCALE` | 1 | 1x1 | 20 |
| SHOULDERS`_SCALE` | 1 | 1x1 | 21 |
| SLEEVES`_SCALE` | 1 | 1x1 | 22 |
| SPINE`_SCALE` | 1 | 1x1 | 23 |
| COLLARBONE`_SCALE` | 1 | 1x1 | 24 |
| HIPS`_SCALE` | 1 | 1x1 | 25 |
| THIGHS`_SCALE` | 1 | 1x1 | 26 |
| GLUTES`_SCALE` | 1 | 1x1 | 27 |
| ARMS`_SCALE` | 1 | 1x1 | 28 |
| BROW`_COLOR_U` | 1 | 1x1 | 29 |
| BROW`_COLOR_V` | 1 | 1x1 | 30 |
| FACIAL`_H_COLOR_U` | 1 | 1x1 | 31 |
| FACIAL`_H_COLOR_V` | 1 | 1x1 | 32 |
| HAIR`_COLOR_U` | 1 | 1x1 | 33 |
| HAIR`_COLOR_V` | 1 | 1x1 | 34 |
| COLOR`_CONTRAST` | 1 | 1x1 | 35 |
| HAIR`_ROUGHNESS` | 1 | 1x1 | 36 |
| HEAD`_SHAPE` | 1 | 1x1 | 37 |
| HAIR`_STYLE` | 1 | 1x1 | 38 |
| PIMPLES | 1 | 1x1 | 39 |
| MOLES | 1 | 1x1 | 40 |
| HC`_STRAND_U` | 1 | 1x1 | 41 |
| HC`_STRAND_V` | 1 | 1x1 | 42 |
| HC`_STRAND_TYPE` | 1 | 1x1 | 43 |
| HC`_STRAND_SLIDER` | 1 | 1x1 | 44 |
| HC`_STRAND_ALPHA` | 1 | 1x1 | 45 |
| APPEAR`_VALUES` | 1 | 194x194 | 46 |
| CURR`_SKIN_EFF` | 1 | 1x1 | 240 |

</details>
<details>
<summary>D<code>_PLAYER_ATTS</code> · 67 fields · 78 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| BAT`_PRC_FLY_GB` | 1 | 1x1 | 0 |
| BAT`_PRC_L_FIELD` | 1 | 1x1 | 1 |
| BAT`_PRC_R_FIELD` | 1 | 1x1 | 2 |
| RANK | 1 | 1x1 | 3 |
| CONTACT`_LEFT` | 1 | 1x1 | 4 |
| CONTACT`_RIGHT` | 1 | 1x1 | 5 |
| POWER`_LEFT` | 1 | 1x1 | 6 |
| POWER`_RIGHT` | 1 | 1x1 | 7 |
| BATTING`_CLUTCH` | 1 | 1x1 | 8 |
| BUNTING`_ABILITY` | 1 | 1x1 | 9 |
| DRG`_BUNTING_ABLT` | 1 | 1x1 | 10 |
| PLATE`_VISION` | 1 | 1x1 | 11 |
| PLATE`_DISCIPLINE` | 1 | 1x1 | 12 |
| POTENTIAL | 1 | 1x1 | 13 |
| DURABILITY | 1 | 1x1 | 14 |
| SPEED | 1 | 1x1 | 15 |
| BASE`_STEALING` | 1 | 1x1 | 16 |
| BASERUNNING`_AGG` | 1 | 1x1 | 17 |
| ARM`_STRENGTH` | 1 | 1x1 | 18 |
| ARM`_ACCURACY` | 1 | 1x1 | 19 |
| FIELDING`_ABILITY` | 1 | 1x1 | 20 |
| REACTION`_TIME` | 1 | 1x1 | 21 |
| REACTION`_RIGHT` | 1 | 1x1 | 22 |
| REACTION`_FORWARD` | 1 | 1x1 | 23 |
| REACTION`_BACK` | 1 | 1x1 | 24 |
| BLOCKING | 1 | 1x1 | 25 |
| POP`_TIME` | 1 | 1x1 | 26 |
| WAR`_MOD_RANK` | 1 | 1x1 | 27 |
| HIT`_ZONES` | 4 | 3x12 | 28 |
| STAMINA | 1 | 1x1 | 40 |
| PITCHING`_CLUTCH` | 1 | 1x1 | 41 |
| HITS`_PER_BF` | 1 | 1x1 | 42 |
| HITS`_PER_BF_RGHT` | 1 | 1x1 | 43 |
| HR`_PER_BF` | 1 | 1x1 | 44 |
| K`_PER_BF_LEFT` | 1 | 1x1 | 45 |
| K`_PER_BF_RIGHT` | 1 | 1x1 | 46 |
| BB`_PER_BF` | 1 | 1x1 | 47 |
| CCONTROL_0 | 1 | 1x1 | 48 |
| CCONTROL_1 | 1 | 1x1 | 49 |
| CCONTROL_2 | 1 | 1x1 | 50 |
| CCONTROL_3 | 1 | 1x1 | 51 |
| CCONTROL_4 | 1 | 1x1 | 52 |
| CCONTROL_5 | 1 | 1x1 | 53 |
| VELOCITY_0 | 1 | 1x1 | 54 |
| VELOCITY_1 | 1 | 1x1 | 55 |
| VELOCITY_2 | 1 | 1x1 | 56 |
| VELOCITY_3 | 1 | 1x1 | 57 |
| VELOCITY_4 | 1 | 1x1 | 58 |
| VELOCITY_5 | 1 | 1x1 | 59 |
| PITCH`_MOVEMENT_0` | 1 | 1x1 | 60 |
| PITCH`_MOVEMENT_1` | 1 | 1x1 | 61 |
| PITCH`_MOVEMENT_2` | 1 | 1x1 | 62 |
| PITCH`_MOVEMENT_3` | 1 | 1x1 | 63 |
| PITCH`_MOVEMENT_4` | 1 | 1x1 | 64 |
| PITCH`_MOVEMENT_5` | 1 | 1x1 | 65 |
| PITCH`_USAGE_0` | 1 | 1x1 | 66 |
| PITCH`_USAGE_1` | 1 | 1x1 | 67 |
| PITCH`_USAGE_2` | 1 | 1x1 | 68 |
| PITCH`_USAGE_3` | 1 | 1x1 | 69 |
| PITCH`_USAGE_4` | 1 | 1x1 | 70 |
| PITCH`_USAGE_5` | 1 | 1x1 | 71 |
| PITCH`_TYPE_0` | 1 | 1x1 | 72 |
| PITCH`_TYPE_1` | 1 | 1x1 | 73 |
| PITCH`_TYPE_2` | 1 | 1x1 | 74 |
| PITCH`_TYPE_3` | 1 | 1x1 | 75 |
| PITCH`_TYPE_4` | 1 | 1x1 | 76 |
| PITCH`_TYPE_5` | 1 | 1x1 | 77 |

</details>
<details>
<summary>D<code>_PITCHER_ATTS</code> · 2 fields · 30 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| PITCH`_TYPES` | 1 | 6x6 | 0 |
| PITCHER`_ATTS` | 1 | 24x24 | 6 |

</details>
<details>
<summary>D<code>_GAME_NOTABLE</code> · 3 fields · 10 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| PACKED`_DATA` | 2 | 1x2 | 0 |
| STAT`_TYPE` | 1 | 4x4 | 2 |
| STAT`_VAL` | 1 | 4x4 | 6 |

</details>
<details>
<summary>D<code>_PLR_PROFILE</code> · 18 fields · 89 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| UNSIGNED`_PACK` | 4 | 7x28 | 0 |
| SIGNED`_PACK` | 4 | 1x4 | 28 |
| PLAYER`_ID` | 2 | 1x2 | 32 |
| FIRST`_NAME_ID` | 2 | 1x2 | 34 |
| LAST`_NAME_ID` | 2 | 1x2 | 36 |
| FIRST`_NAME` | 1 | 16x16 | 38 |
| LAST`_NAME` | 1 | 16x16 | 54 |
| DATABASE`_INDEX` | 2 | 1x2 | 70 |
| ENERGY | 1 | 1x1 | 72 |
| CONFIDENCE | 1 | 1x1 | 73 |
| INJURY`_DUR` | 1 | 1x1 | 74 |
| DL`_TIME` | 1 | 1x1 | 75 |
| `MLB_SD_SEASON` | 1 | 1x1 | 76 |
| `MLB_SERVICE_DAYS` | 1 | 1x1 | 77 |
| WAIVER`_CLAIMS` | 4 | 1x4 | 78 |
| ONLINE`_ID` | 4 | 1x4 | 82 |
| INJ`_DATE` | 2 | 1x2 | 86 |
| POSITION | 1 | 1x1 | 88 |

</details>
<details>
<summary>D<code>_PLYR_ANIMS</code> · 7 fields · 12 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| BATTING`_STYLE` | 2 | 1x2 | 0 |
| HOME`_RUN_CELEB` | 2 | 1x2 | 2 |
| PITCHING`_STYLE` | 2 | 1x2 | 4 |
| HOME`_RUN_LEFT` | 1 | 1x1 | 6 |
| HOME`_RUN_RIGHT` | 1 | 1x1 | 7 |
| BASE`_HIT_CELEB` | 2 | 1x2 | 8 |
| CLOSER`_ENTRANCE` | 2 | 1x2 | 10 |

</details>
<details>
<summary>D<code>_PLYR_AUDIO</code> · 6 fields · 9 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| HOMERUN`_HANDLE` | 2 | 1x2 | 0 |
| MOUND`_MUSIC_HNDL` | 2 | 1x2 | 2 |
| WALKUP`_MUS_HNDL` | 2 | 1x2 | 4 |
| HOMERUN`_START` | 1 | 1x1 | 6 |
| MOUND`_MUS_START` | 1 | 1x1 | 7 |
| WALKUP`_START` | 1 | 1x1 | 8 |

</details>
<details>
<summary>D<code>_PLYR_FLAGS</code> · 1 fields · 4 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| FLAGS | 4 | 1x4 | 0 |

</details>
<details>
<summary>D<code>_QUIRKS</code> · 1 fields · 4 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| DATA | 1 | 4x4 | 0 |

</details>
<details>
<summary>D<code>_PLYR_CONTRACT</code> · 4 fields · 11 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| DATA | 2 | 1x2 | 0 |
| TOTAL`_SAL` | 4 | 1x4 | 2 |
| CURR`_SALARY` | 4 | 1x4 | 6 |
| DATA`_BYTE` | 1 | 1x1 | 10 |

</details>
<details>
<summary>D<code>_LINEUP</code> · 2 fields · 19 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| ROSTER | 1 | 10x10 | 0 |
| BATTING`_ORDER` | 1 | 9x9 | 10 |

</details>
<details>
<summary>D<code>_ROSTER_HLPR</code> · 5 fields · 388 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| DB`_TYPE` | 4 | 1x4 | 0 |
| PLAYER`_NUMS` | 380 | 1x380 | 4 |
| ROT`_INDEX` | 1 | 1x1 | 384 |
| BG`_PLAYER_ID` | 2 | 1x2 | 385 |
| BG`_ROT_INDEX` | 1 | 1x1 | 387 |

</details>
<details>
<summary>D<code>_PLAYER_STATS</code> · 84 fields · 103 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| GAMES | 1 | 1x1 | 0 |
| AT`_BATS` | 2 | 1x2 | 1 |
| AT`_BATS_RHP` | 2 | 1x2 | 3 |
| AT`_BATS_LHP` | 2 | 1x2 | 5 |
| AT`_BATS_RSP` | 1 | 1x1 | 7 |
| AT`_BATS_H` | 2 | 1x2 | 8 |
| AT`_BATS_A` | 2 | 1x2 | 10 |
| AT`_BATS_TMON` | 1 | 1x1 | 12 |
| AT`_BATS_TMON_RHP` | 1 | 1x1 | 13 |
| AT`_BATS_TMON_LHP` | 1 | 1x1 | 14 |
| AT`_BATS_LMON` | 1 | 1x1 | 15 |
| AT`_BATS_SERIES` | 1 | 1x1 | 16 |
| HITS | 2 | 1x2 | 17 |
| HITS`_RHP` | 2 | 1x2 | 19 |
| HITS`_LHP` | 2 | 1x2 | 21 |
| HITS`_RSP` | 1 | 1x1 | 23 |
| HITS`_HOME` | 1 | 1x1 | 24 |
| HITS`_AWAY` | 1 | 1x1 | 25 |
| HITS`_TMON` | 1 | 1x1 | 26 |
| HITS`_TMON_RHP` | 1 | 1x1 | 27 |
| HITS`_TMON_LHP` | 1 | 1x1 | 28 |
| HITS`_LMON` | 1 | 1x1 | 29 |
| HITS`_SERIES` | 1 | 1x1 | 30 |
| DOUBLES | 1 | 1x1 | 31 |
| DOUBLES`_TMON` | 1 | 1x1 | 32 |
| DOUBLES`_LMON` | 1 | 1x1 | 33 |
| DOUBLES`_SERIES` | 1 | 1x1 | 34 |
| TRIPLES | 1 | 1x1 | 35 |
| TRIPLES`_TMON` | 1 | 1x1 | 36 |
| TRIPLES`_LMON` | 1 | 1x1 | 37 |
| TRIPLES`_SERIES` | 1 | 1x1 | 38 |
| HR | 1 | 1x1 | 39 |
| HR`_RHP` | 1 | 1x1 | 40 |
| HR`_LHP` | 1 | 1x1 | 41 |
| HR`_HOME` | 1 | 1x1 | 42 |
| HR`_AWAY` | 1 | 1x1 | 43 |
| HR`_TMON` | 1 | 1x1 | 44 |
| HR`_TMON_RHP` | 1 | 1x1 | 45 |
| HR`_TMON_LHP` | 1 | 1x1 | 46 |
| HR`_LMON` | 1 | 1x1 | 47 |
| HR`_SERIES` | 1 | 1x1 | 48 |
| RUNS | 2 | 1x2 | 49 |
| RBI | 2 | 1x2 | 51 |
| RBI`_RHP` | 1 | 1x1 | 53 |
| RBI`_LHP` | 1 | 1x1 | 54 |
| RBI`_RSP` | 1 | 1x1 | 55 |
| RBI`_HOME` | 1 | 1x1 | 56 |
| RBI`_AWAY` | 1 | 1x1 | 57 |
| RBI`_TMON` | 1 | 1x1 | 58 |
| RBI`_LMON` | 1 | 1x1 | 59 |
| RBI`_SERIES` | 1 | 1x1 | 60 |
| STRIKEOUTS | 2 | 1x2 | 61 |
| STRIKEOUTS`_RHP` | 1 | 1x1 | 63 |
| STRIKEOUTS`_LHP` | 1 | 1x1 | 64 |
| STRIKEOUTS`_TMON` | 1 | 1x1 | 65 |
| STRIKEOUTS`_SRS` | 1 | 1x1 | 66 |
| BASE`_on_BALLS` | 1 | 1x1 | 67 |
| BB`_TMON` | 1 | 1x1 | 68 |
| BB`_LMON` | 1 | 1x1 | 69 |
| IBB | 1 | 1x1 | 70 |
| HIT`_BY_PITCH` | 1 | 1x1 | 71 |
| SAC`_FLY` | 1 | 1x1 | 72 |
| SAC`_HITS` | 1 | 1x1 | 73 |
| GROUNDED`_DP` | 1 | 1x1 | 74 |
| ASSISTS | 2 | 1x2 | 75 |
| ASSISTS`_TMON` | 1 | 1x1 | 77 |
| PUTOUTS | 2 | 1x2 | 78 |
| PUTOUTS`_TMON` | 1 | 1x1 | 80 |
| ERRORS | 1 | 1x1 | 81 |
| ERRORS`_TMON` | 1 | 1x1 | 82 |
| INNINGS | 2 | 1x2 | 83 |
| PASSED`_BALLS` | 1 | 1x1 | 85 |
| TOTAL`_BASES` | 2 | 1x2 | 86 |
| TOTAL`_BASES_TMON` | 2 | 1x2 | 88 |
| TOTAL`_BASES_LMON` | 2 | 1x2 | 90 |
| EXTRA`_BASE_HITS` | 2 | 1x2 | 92 |
| TPA | 2 | 1x2 | 94 |
| STOLEN`_BASES` | 1 | 1x1 | 96 |
| SB`_TMON` | 1 | 1x1 | 97 |
| SB`_SERIES` | 1 | 1x1 | 98 |
| CAUGHT`_STEALING` | 1 | 1x1 | 99 |
| CS`_TMON` | 1 | 1x1 | 100 |
| HIT`_STRK_DATA` | 1 | 1x1 | 101 |
| HIT`_STRK_GAMES` | 1 | 1x1 | 102 |

</details>
<details>
<summary>D<code>_PITCHER_STATS</code> · 80 fields · 102 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| P`_GAMES` | 1 | 1x1 | 0 |
| P`_G_HOME` | 1 | 1x1 | 1 |
| P`_G_AWAY` | 1 | 1x1 | 2 |
| P`_G_TMON` | 1 | 1x1 | 3 |
| P`_G_SERIES` | 1 | 1x1 | 4 |
| P`_G_STARTED` | 1 | 1x1 | 5 |
| P`_COMPLETEGAMES` | 1 | 1x1 | 6 |
| P`_SHUTOUTS` | 1 | 1x1 | 7 |
| P`_QUALITYSTARTS` | 1 | 1x1 | 8 |
| P`_WINS` | 1 | 1x1 | 9 |
| P`_W_STREAK` | 1 | 1x1 | 10 |
| P`_W_HOME` | 1 | 1x1 | 11 |
| P`_W_AWAY` | 1 | 1x1 | 12 |
| P`_W_TMON` | 1 | 1x1 | 13 |
| P`_W_LMON` | 1 | 1x1 | 14 |
| P`_LOSSES` | 1 | 1x1 | 15 |
| P`_L_STREAK` | 1 | 1x1 | 16 |
| P`_L_HOME` | 1 | 1x1 | 17 |
| P`_L_AWAY` | 1 | 1x1 | 18 |
| P`_L_TMON` | 1 | 1x1 | 19 |
| P`_L_LMON` | 1 | 1x1 | 20 |
| P`_SAVES` | 1 | 1x1 | 21 |
| P`_SV_STREAK` | 1 | 1x1 | 22 |
| P`_SV_HOME` | 1 | 1x1 | 23 |
| P`_SV_AWAY` | 1 | 1x1 | 24 |
| P`_SV_TMON` | 1 | 1x1 | 25 |
| P`_SV_LMON` | 1 | 1x1 | 26 |
| P`_SV_SER` | 1 | 1x1 | 27 |
| P`_BLOWNSAVES` | 1 | 1x1 | 28 |
| P`_B_SAVES_TMON` | 1 | 1x1 | 29 |
| P`_B_SAVES_LMON` | 1 | 1x1 | 30 |
| P`_HOLDS` | 1 | 1x1 | 31 |
| P`_ATBATS` | 2 | 1x2 | 32 |
| P`_AB_RHB` | 2 | 1x2 | 34 |
| P`_AB_LHB` | 2 | 1x2 | 36 |
| P`_AB_RSP` | 2 | 1x2 | 38 |
| P`_HITS` | 2 | 1x2 | 40 |
| P`_H_RHB` | 2 | 1x2 | 42 |
| P`_H_LHB` | 2 | 1x2 | 44 |
| P`_H_RSP` | 2 | 1x2 | 46 |
| P`_H_TMON` | 1 | 1x1 | 48 |
| P`_H_LMON` | 1 | 1x1 | 49 |
| P`_RUNS` | 2 | 1x2 | 50 |
| P`_EARNEDRUNS` | 2 | 1x2 | 52 |
| P`_ER_HOME` | 2 | 1x2 | 54 |
| P`_ER_AWAY` | 2 | 1x2 | 56 |
| P`_ER_TMON` | 1 | 1x1 | 58 |
| P`_ER_LMON` | 1 | 1x1 | 59 |
| P`_ER_SER` | 1 | 1x1 | 60 |
| P`_HOMERUNS` | 1 | 1x1 | 61 |
| P`_HOMERUNS_TMON` | 1 | 1x1 | 62 |
| P`_HOMERUNS_LMON` | 1 | 1x1 | 63 |
| P`_BASEONBALLS` | 1 | 1x1 | 64 |
| P`_BB_TMON` | 1 | 1x1 | 65 |
| P`_BB_LMON` | 1 | 1x1 | 66 |
| P`_STRIKEOUTS` | 2 | 1x2 | 67 |
| P`_SO_RHB` | 2 | 1x2 | 69 |
| P`_SO_LHB` | 2 | 1x2 | 71 |
| P`_SO_RSP` | 2 | 1x2 | 73 |
| P`_SO_HOME` | 2 | 1x2 | 75 |
| P`_SO_AWAY` | 2 | 1x2 | 77 |
| P`_SO_TMON` | 1 | 1x1 | 79 |
| P`_SO_LMON` | 1 | 1x1 | 80 |
| P`_SO_SRS` | 1 | 1x1 | 81 |
| P`_TOTAL_BF` | 2 | 1x2 | 82 |
| P`_IP` | 2 | 1x2 | 84 |
| P`_IP_HOME` | 2 | 1x2 | 86 |
| P`_IP_AWAY` | 2 | 1x2 | 88 |
| P`_IP_TMON` | 1 | 1x1 | 90 |
| P`_IP_LMON` | 1 | 1x1 | 91 |
| P`_IP_SERIES` | 1 | 1x1 | 92 |
| P`_WILDPITCHES` | 1 | 1x1 | 93 |
| P`_HIT_BATSMEN` | 1 | 1x1 | 94 |
| PITCHES`_TODAY` | 1 | 1x1 | 95 |
| PITCHES_1D`_AGO` | 1 | 1x1 | 96 |
| PITCHES_2D`_AGO` | 1 | 1x1 | 97 |
| PITCHES_3D`_AGO` | 1 | 1x1 | 98 |
| PITCHES_4D`_AGO` | 1 | 1x1 | 99 |
| PITCHES_5D`_AGO` | 1 | 1x1 | 100 |
| PITCHES_6D`_AGO` | 1 | 1x1 | 101 |

</details>
<details>
<summary>D<code>_TEAM_PROF</code> · 14 fields · 64 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| CITY`_NAME` | 1 | 20x20 | 0 |
| TEAM`_NAME` | 1 | 20x20 | 20 |
| SHORT`_NAME` | 1 | 5x5 | 40 |
| LEAGUE`_INX` | 1 | 1x1 | 45 |
| DIVISION`_INX` | 1 | 1x1 | 46 |
| TEAM`_INX` | 4 | 1x4 | 47 |
| LONGITUDE | 1 | 1x1 | 51 |
| DATA_8`_BIT` | 1 | 1x1 | 52 |
| CUSTOM`_TYPE` | 1 | 1x1 | 53 |
| AUDIO`_LOCATION` | 2 | 1x2 | 54 |
| AUDIO`_NAME` | 2 | 1x2 | 56 |
| STADIUM`_LASTGEN` | 2 | 1x2 | 58 |
| STADIUM`_NEXTGEN` | 2 | 1x2 | 60 |
| YEAR`_EDITED` | 2 | 1x2 | 62 |

</details>
<details>
<summary>D<code>_TEAM_TRD_BLK</code> · 4 fields · 53 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| NUM`_PLAYERS` | 1 | 1x1 | 0 |
| PLAYERS | 2 | 20x40 | 1 |
| CATEGORIES | 4 | 1x4 | 41 |
| TARGETS | 2 | 4x8 | 45 |

</details>
<details>
<summary>D<code>_TEAM_STATS</code> · 157 fields · 314 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| GAMES | 2 | 1x2 | 0 |
| AT`_BATS` | 2 | 1x2 | 2 |
| AT`_BATS_RHP` | 2 | 1x2 | 4 |
| AT`_BATS_LHP` | 2 | 1x2 | 6 |
| AT`_BATS_RSP` | 2 | 1x2 | 8 |
| AT`_BATS_H` | 2 | 1x2 | 10 |
| AT`_BATS_A` | 2 | 1x2 | 12 |
| AT`_BATS_TMON` | 2 | 1x2 | 14 |
| AT`_BATS_TMON_RHP` | 2 | 1x2 | 16 |
| AT`_BATS_TMON_LHP` | 2 | 1x2 | 18 |
| AT`_BATS_LMON` | 2 | 1x2 | 20 |
| AT`_BATS_SERIES` | 2 | 1x2 | 22 |
| HITS | 2 | 1x2 | 24 |
| HITS`_RHP` | 2 | 1x2 | 26 |
| HITS`_LHP` | 2 | 1x2 | 28 |
| HITS`_RSP` | 2 | 1x2 | 30 |
| HITS`_HOME` | 2 | 1x2 | 32 |
| HITS`_AWAY` | 2 | 1x2 | 34 |
| HITS`_TMON` | 2 | 1x2 | 36 |
| HITS`_TMON_RHP` | 2 | 1x2 | 38 |
| HITS`_TMON_LHP` | 2 | 1x2 | 40 |
| HITS`_LMON` | 2 | 1x2 | 42 |
| HITS`_SERIES` | 2 | 1x2 | 44 |
| DOUBLES | 2 | 1x2 | 46 |
| DOUBLES`_TMON` | 2 | 1x2 | 48 |
| DOUBLES`_LMON` | 2 | 1x2 | 50 |
| DOUBLES`_SERIES` | 2 | 1x2 | 52 |
| TRIPLES | 2 | 1x2 | 54 |
| TRIPLES`_TMON` | 2 | 1x2 | 56 |
| TRIPLES`_LMON` | 2 | 1x2 | 58 |
| TRIPLES`_SERIES` | 2 | 1x2 | 60 |
| HR | 2 | 1x2 | 62 |
| HR`_RHP` | 2 | 1x2 | 64 |
| HR`_LHP` | 2 | 1x2 | 66 |
| HR`_HOME` | 2 | 1x2 | 68 |
| HR`_AWAY` | 2 | 1x2 | 70 |
| HR`_TMON` | 2 | 1x2 | 72 |
| HR`_TMON_RHP` | 2 | 1x2 | 74 |
| HR`_TMON_LHP` | 2 | 1x2 | 76 |
| HR`_LMON` | 2 | 1x2 | 78 |
| HR`_SERIES` | 2 | 1x2 | 80 |
| RUNS | 2 | 1x2 | 82 |
| RBI | 2 | 1x2 | 84 |
| RBI`_RHP` | 2 | 1x2 | 86 |
| RBI`_LHP` | 2 | 1x2 | 88 |
| RBI`_RSP` | 2 | 1x2 | 90 |
| RBI`_HOME` | 2 | 1x2 | 92 |
| RBI`_AWAY` | 2 | 1x2 | 94 |
| RBI`_TMON` | 2 | 1x2 | 96 |
| RBI`_LMON` | 2 | 1x2 | 98 |
| RBI`_SERIES` | 2 | 1x2 | 100 |
| STRIKEOUTS | 2 | 1x2 | 102 |
| STRIKEOUTS`_RHP` | 2 | 1x2 | 104 |
| STRIKEOUTS`_LHP` | 2 | 1x2 | 106 |
| STRIKEOUTS`_TMON` | 2 | 1x2 | 108 |
| STRIKEOUTS`_SRS` | 2 | 1x2 | 110 |
| BASE`_on_BALLS` | 2 | 1x2 | 112 |
| BB`_TMON` | 2 | 1x2 | 114 |
| BB`_LMON` | 2 | 1x2 | 116 |
| IBB | 2 | 1x2 | 118 |
| HIT`_BY_PITCH` | 2 | 1x2 | 120 |
| SAC`_FLY` | 2 | 1x2 | 122 |
| SAC`_HITS` | 2 | 1x2 | 124 |
| GROUNDED`_DP` | 2 | 1x2 | 126 |
| ASSISTS | 2 | 1x2 | 128 |
| ASSISTS`_TMON` | 2 | 1x2 | 130 |
| PUTOUTS | 2 | 1x2 | 132 |
| PUTOUTS`_TMON` | 2 | 1x2 | 134 |
| ERRORS | 2 | 1x2 | 136 |
| ERRORS`_TMON` | 2 | 1x2 | 138 |
| INNINGS | 2 | 1x2 | 140 |
| PASSED`_BALLS` | 2 | 1x2 | 142 |
| STOLEN`_BASES` | 2 | 1x2 | 144 |
| SB`_TMON` | 2 | 1x2 | 146 |
| SB`_SERIES` | 2 | 1x2 | 148 |
| CAUGHT`_STEALING` | 2 | 1x2 | 150 |
| CS`_TMON` | 2 | 1x2 | 152 |
| HIT`_STRK_DATA` | 2 | 1x2 | 154 |
| HIT`_STRK_GAMES` | 2 | 1x2 | 156 |
| TOTAL`_BASES` | 2 | 1x2 | 158 |
| TOTAL`_BASES_TMON` | 2 | 1x2 | 160 |
| TOTAL`_BASES_LMON` | 2 | 1x2 | 162 |
| EXTRA`_BASE_HITS` | 2 | 1x2 | 164 |
| PLATE`_APP` | 2 | 1x2 | 166 |
| P`_GAMES` | 2 | 1x2 | 168 |
| P`_G_HOME` | 2 | 1x2 | 170 |
| P`_G_AWAY` | 2 | 1x2 | 172 |
| P`_G_TMON` | 2 | 1x2 | 174 |
| P`_G_SERIES` | 2 | 1x2 | 176 |
| P`_G_STARTED` | 2 | 1x2 | 178 |
| P`_COMPLETEGAMES` | 2 | 1x2 | 180 |
| P`_SHUTOUTS` | 2 | 1x2 | 182 |
| P`_QUALITYSTARTS` | 2 | 1x2 | 184 |
| P`_WINS` | 2 | 1x2 | 186 |
| P`_W_STREAK` | 2 | 1x2 | 188 |
| P`_W_HOME` | 2 | 1x2 | 190 |
| P`_W_AWAY` | 2 | 1x2 | 192 |
| P`_W_TMON` | 2 | 1x2 | 194 |
| P`_W_LMON` | 2 | 1x2 | 196 |
| P`_LOSSES` | 2 | 1x2 | 198 |
| P`_L_STREAK` | 2 | 1x2 | 200 |
| P`_L_HOME` | 2 | 1x2 | 202 |
| P`_L_AWAY` | 2 | 1x2 | 204 |
| P`_L_TMON` | 2 | 1x2 | 206 |
| P`_L_LMON` | 2 | 1x2 | 208 |
| P`_SAVES` | 2 | 1x2 | 210 |
| P`_SV_STREAK` | 2 | 1x2 | 212 |
| P`_SV_HOME` | 2 | 1x2 | 214 |
| P`_SV_AWAY` | 2 | 1x2 | 216 |
| P`_SV_TMON` | 2 | 1x2 | 218 |
| P`_SV_LMON` | 2 | 1x2 | 220 |
| P`_SV_SERIES` | 2 | 1x2 | 222 |
| P`_BLOWNSAVES` | 2 | 1x2 | 224 |
| P`_B_SAVES_TMON` | 2 | 1x2 | 226 |
| P`_B_SAVES_LMON` | 2 | 1x2 | 228 |
| P`_HOLDS` | 2 | 1x2 | 230 |
| P`_ATBATS` | 2 | 1x2 | 232 |
| P`_AB_RHB` | 2 | 1x2 | 234 |
| P`_AB_LHB` | 2 | 1x2 | 236 |
| P`_AB_RSP` | 2 | 1x2 | 238 |
| P`_HITS` | 2 | 1x2 | 240 |
| P`_H_RHB` | 2 | 1x2 | 242 |
| P`_H_LHB` | 2 | 1x2 | 244 |
| P`_H_RSP` | 2 | 1x2 | 246 |
| P`_HITS_TMON` | 2 | 1x2 | 248 |
| P`_HITS_LMON` | 2 | 1x2 | 250 |
| P`_RUNS` | 2 | 1x2 | 252 |
| P`_EARNEDRUNS` | 2 | 1x2 | 254 |
| P`_ER_HOME` | 2 | 1x2 | 256 |
| P`_ER_AWAY` | 2 | 1x2 | 258 |
| P`_ER_TMON` | 2 | 1x2 | 260 |
| P`_ER_LMON` | 2 | 1x2 | 262 |
| P`_ER_SER` | 2 | 1x2 | 264 |
| P`_HOMERUNS` | 2 | 1x2 | 266 |
| P`_HOMERUNS_TMON` | 2 | 1x2 | 268 |
| P`_HOMERUNS_LMON` | 2 | 1x2 | 270 |
| P`_BASEONBALLS` | 2 | 1x2 | 272 |
| P`_BB_TMON` | 2 | 1x2 | 274 |
| P`_BB_LMON` | 2 | 1x2 | 276 |
| P`_STRIKEOUTS` | 2 | 1x2 | 278 |
| P`_SO_RHB` | 2 | 1x2 | 280 |
| P`_SO_LHB` | 2 | 1x2 | 282 |
| P`_SO_RSP` | 2 | 1x2 | 284 |
| P`_SO_HOME` | 2 | 1x2 | 286 |
| P`_SO_AWAY` | 2 | 1x2 | 288 |
| P`_SO_TMON` | 2 | 1x2 | 290 |
| P`_SO_LMON` | 2 | 1x2 | 292 |
| P`_SO_SRS` | 2 | 1x2 | 294 |
| P`_TOTAL_BF` | 2 | 1x2 | 296 |
| P`_IP` | 2 | 1x2 | 298 |
| P`_IP_HOME` | 2 | 1x2 | 300 |
| P`_IP_AWAY` | 2 | 1x2 | 302 |
| P`_IP_TMON` | 2 | 1x2 | 304 |
| P`_IP_LMON` | 2 | 1x2 | 306 |
| P`_IP_SERIES` | 2 | 1x2 | 308 |
| P`_WILDPITCHES` | 2 | 1x2 | 310 |
| P`_HIT_BATSMEN` | 2 | 1x2 | 312 |

</details>
<details>
<summary>D<code>_ROSTER_MOVES</code> · 1 fields · 2 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| NUM`_MOVES` | 2 | 1x2 | 0 |

</details>

### PLYA0000000009A18EC3

No class schema in this save (empty or not yet written).

### SETT00000000122054E2

4 classes; the schema ends at byte 7,758 of 17,282.

| Class | Bytes | Fields | Values |
|---|---|---|---|
| D`_CSTM_SETTINGS` | 132 | 4 | 19 |
| D`_USER_SETTINGS` | 7108 | 222 | 237 |
| D`_FRANOPTIONS` | 388 | 12 | 12 |
| D`_ORTCOUNTERS` | 36 | 1 | 238 |

Fields are listed per class below. Type is the element width, Dims the element count by capacity, and Offset the byte position inside that class's `[DATA]` value block.

<details>
<summary>D<code>_CSTM_SETTINGS</code> · 4 fields · 19 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| PROFILE`_NAME` | 1 | 16x16 | 0 |
| ORG`_ID` | 1 | 1x1 | 16 |
| LOADED | 1 | 1x1 | 17 |
| DEFAULT | 1 | 1x1 | 18 |

</details>
<details>
<summary>D<code>_USER_SETTINGS</code> · 222 fields · 237 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| HITTING`_DIFF` | 1 | 1x1 | 0 |
| PITCHING`_DIFF` | 1 | 1x1 | 1 |
| PITCHING`_INT` | 1 | 1x1 | 2 |
| BATTING`_INT` | 1 | 1x1 | 3 |
| GUESS`_PITCH` | 1 | 1x1 | 4 |
| SWING`_ANALYSIS` | 1 | 1x1 | 5 |
| PITCHER`_CONF` | 1 | 1x1 | 6 |
| BATTING`_CURSOR` | 1 | 1x1 | 7 |
| BATTER`_WALKUP` | 1 | 1x1 | 8 |
| UMP`_TENDENCIES` | 1 | 1x1 | 9 |
| ABS`_CHALLENGE` | 1 | 1x1 | 10 |
| UMP`_CLOSEPLAYS` | 1 | 1x1 | 11 |
| CHECKSWING`_APP` | 1 | 1x1 | 12 |
| BALKS | 1 | 1x1 | 13 |
| API | 1 | 1x1 | 14 |
| RTTS`_FLD` | 1 | 1x1 | 15 |
| BATTINGVIEW | 1 | 1x1 | 16 |
| PITCHING`_VIEW` | 1 | 1x1 | 17 |
| FIELDINGVW`_OFF` | 1 | 1x1 | 18 |
| FIELDINGVW`_DEF` | 1 | 1x1 | 19 |
| MM`_BAT_VIEW` | 1 | 1x1 | 20 |
| MM`_FLD_VIEW` | 1 | 1x1 | 21 |
| STRIKEZONES | 1 | 1x1 | 22 |
| HOTZONES | 1 | 1x1 | 23 |
| BALLMARKER`_FLD` | 1 | 1x1 | 24 |
| BALLMARKER`_PIT` | 1 | 1x1 | 25 |
| CALLTEXT | 1 | 1x1 | 26 |
| AUTO`_BASE_RUN` | 1 | 1x1 | 27 |
| AUTOSLIDING | 1 | 1x1 | 28 |
| AUTO`_THROWING` | 1 | 1x1 | 29 |
| FIELDER`_ASSIST` | 1 | 1x1 | 30 |
| FIELDER`_DJ` | 1 | 1x1 | 31 |
| CROWDSOUND | 1 | 1x1 | 32 |
| SOUNDEFFECTS | 1 | 1x1 | 33 |
| ANNOUNCER1 | 1 | 1x1 | 34 |
| PA`_VOLUME` | 1 | 1x1 | 35 |
| CDVOLUME | 1 | 1x1 | 36 |
| DUALSHOCKFLAG | 1 | 1x1 | 37 |
| BROADCAST`_VIEWS` | 1 | 1x1 | 38 |
| BASERUNNINGWIND | 1 | 1x1 | 39 |
| BASERUN`_CTRL` | 1 | 1x1 | 40 |
| HR`_CEL_CAMERA` | 1 | 1x1 | 41 |
| HEADSET | 1 | 1x1 | 42 |
| THROWING`_METER` | 1 | 1x1 | 43 |
| RTTS`_FIELDOPPS` | 1 | 1x1 | 44 |
| RTTS`_BASERUNOPPS` | 1 | 1x1 | 45 |
| RTTS`_CPUTTEAMHIT` | 1 | 1x1 | 46 |
| AUTO`_WARM_UP` | 1 | 1x1 | 47 |
| PITCH`_DELAY` | 1 | 1x1 | 48 |
| CATCHER`_OPP` | 1 | 1x1 | 49 |
| RTTS`_BASERUNNING` | 1 | 1x1 | 50 |
| HR`_DERBY_CAMERA` | 1 | 1x1 | 51 |
| THROW`_INTERFACE` | 1 | 1x1 | 52 |
| THROW`_CANCELLING` | 1 | 1x1 | 53 |
| EJECTIONS | 1 | 1x1 | 54 |
| INJURIES | 1 | 1x1 | 55 |
| TICK`_PSN_UPDATES` | 1 | 1x1 | 56 |
| AUTO`_SAVING` | 1 | 1x1 | 57 |
| FOUL`_BALL_CAMERA` | 1 | 1x1 | 58 |
| MOTION`_BAT_STYLE` | 1 | 1x1 | 59 |
| MOTION`_BAT_STNCE` | 1 | 1x1 | 60 |
| MOTION`_PIT_TYPE` | 1 | 1x1 | 61 |
| MOTION`_FLDG_CTRL` | 1 | 1x1 | 62 |
| MN`_FLDG_CTRL_DIF` | 1 | 1x1 | 63 |
| PN`_HITTING_DIFF` | 1 | 1x1 | 64 |
| PN`_PITCHING_DIFF` | 1 | 1x1 | 65 |
| PN`_GUESS_PITCH` | 1 | 1x1 | 66 |
| PN`_STRIKEZONES` | 1 | 1x1 | 67 |
| PN`_HOTZONES` | 1 | 1x1 | 68 |
| PN`_UMPIRE_TEND` | 1 | 1x1 | 69 |
| PN`_EJECTIONS` | 1 | 1x1 | 70 |
| PN`_INJURIES` | 1 | 1x1 | 71 |
| PN`_BCAST_VIEWS` | 1 | 1x1 | 72 |
| PN`_BALKS` | 1 | 1x1 | 73 |
| PITCH`_INFO` | 1 | 1x1 | 74 |
| BACK`_TOUCH` | 1 | 1x1 | 75 |
| DEFENSIVE`_SHIFT` | 1 | 1x1 | 76 |
| GR`_HITTING_DIFF` | 1 | 1x1 | 77 |
| GR`_PITCHING_DIFF` | 1 | 1x1 | 78 |
| GR`_INNINGS` | 1 | 1x1 | 79 |
| GR`_GUESS_PITCH` | 1 | 1x1 | 80 |
| GR`_STRIKEZONES` | 1 | 1x1 | 81 |
| GR`_HOTZONES` | 1 | 1x1 | 82 |
| GR`_EJECTIONS` | 1 | 1x1 | 83 |
| GR`_INJURIES` | 1 | 1x1 | 84 |
| GR`_BCAST_VIEWS` | 1 | 1x1 | 85 |
| GR`_GAME_MODE` | 1 | 1x1 | 86 |
| GR`_BALKS` | 1 | 1x1 | 87 |
| PULSE`_METER_DISP` | 1 | 1x1 | 88 |
| PCI`_TRANSPARENCY` | 1 | 1x1 | 89 |
| GAME`_LOG_ORDER` | 1 | 1x1 | 90 |
| SCOREBAR`_DISPLAY` | 1 | 1x1 | 91 |
| PITCH`_SELECT_DIS` | 1 | 1x1 | 92 |
| BEGINNER`_SLIDER` | 1 | 1x1 | 93 |
| DECISION`_TIMER` | 1 | 1x1 | 94 |
| BEGINNERSLIDER_P | 1 | 1x1 | 95 |
| SIM`_SPEED` | 1 | 1x1 | 96 |
| DYNAMIC`_PROG_B` | 1 | 1x1 | 97 |
| DYNAMIC`_PROG_P` | 1 | 1x1 | 98 |
| PLAYNOW`_GPC` | 1 | 1x1 | 99 |
| GAMEROOM`_GPC` | 1 | 1x1 | 100 |
| DIR`_HIT_INDCATR` | 1 | 1x1 | 101 |
| BAT`_INT_INPUT` | 1 | 1x1 | 102 |
| BAT`_INT_CAMSHIFT` | 1 | 1x1 | 103 |
| LEADERBOARD`_DISP` | 1 | 1x1 | 104 |
| LDRBRD`_DSPLY_TYP` | 1 | 1x1 | 105 |
| AUDIO`_PRESETS` | 1 | 1x1 | 106 |
| DYN`_DIFF_UPDATES` | 1 | 1x1 | 107 |
| GT`_BATTING` | 1 | 1x1 | 108 |
| GT`_BASERUNNING` | 1 | 1x1 | 109 |
| GT`_PITCHING` | 1 | 1x1 | 110 |
| GT`_FIELDING` | 1 | 1x1 | 111 |
| SHOWTIME`_DISPLAY` | 1 | 1x1 | 112 |
| RTTS`_THROW_IFACE` | 1 | 1x1 | 113 |
| PCI`_ANCHOR_RESET` | 1 | 1x1 | 114 |
| PITCH`_FEEDBACK` | 1 | 1x1 | 115 |
| GAME`_RESOLUTION` | 1 | 1x1 | 116 |
| HDR`_MODE` | 1 | 1x1 | 117 |
| RTTS`_IF_FLD_RCTN` | 1 | 1x1 | 118 |
| SOTS`_VOLUME` | 1 | 1x1 | 119 |
| PREPITCH`_CAMERAS` | 1 | 1x1 | 120 |
| PREPITCH`_TYPES` | 1 | 1x1 | 121 |
| PRE`_PITCH_FREQ` | 1 | 1x1 | 122 |
| WALL`_RIBBON` | 1 | 1x1 | 123 |
| AUTO`_INF_JUMP` | 1 | 1x1 | 124 |
| AUTO`_INF_DIVE` | 1 | 1x1 | 125 |
| PCI`_CENTER` | 1 | 1x1 | 126 |
| PCI`_INNER` | 1 | 1x1 | 127 |
| PCI`_OUTER` | 1 | 1x1 | 128 |
| PCI`_COLOR` | 1 | 1x1 | 129 |
| PCI`_FADEOUT` | 1 | 1x1 | 130 |
| CROSS`_PLAT_PLAY` | 1 | 1x1 | 131 |
| WIND | 1 | 1x1 | 132 |
| V`_CAM_MOVEMENT` | 1 | 1x1 | 133 |
| H`_CAM_MOVEMENT` | 1 | 1x1 | 134 |
| JUKEBOX`_MUSIC` | 1 | 1x1 | 135 |
| CRAS`_TUTORIAL` | 1 | 1x1 | 136 |
| FIELDING`_DIFF` | 1 | 1x1 | 137 |
| ROUTE`_BALL_IND` | 1 | 1x1 | 138 |
| BASE`_PLAY_ICON` | 1 | 1x1 | 139 |
| NO`_MARKER_DRIFT` | 1 | 1x1 | 140 |
| GAME`_BALANCE` | 1 | 1x1 | 141 |
| RTTS`_GAME_FLOW` | 1 | 1x1 | 142 |
| CAMERA`_SPEED` | 1 | 1x1 | 143 |
| PROP`_SORTING` | 1 | 1x1 | 144 |
| PROP`_SEARCHING` | 1 | 1x1 | 145 |
| PROP`_ROTATION` | 1 | 1x1 | 146 |
| PROP`_MOVEMENT` | 1 | 1x1 | 147 |
| WALL`_SORTING` | 1 | 1x1 | 148 |
| RAISE`_WALL` | 1 | 1x1 | 149 |
| ACCESSIBILITY | 1 | 1x1 | 150 |
| PCI`_ANCHOR` | 1 | 1x1 | 151 |
| PCI`_ANCHOR_DOTS` | 1 | 1x1 | 152 |
| PLAYER`_NAME_DIS` | 1 | 1x1 | 153 |
| GT`_NEW_FEATURE` | 1 | 1x1 | 154 |
| IG`_NOTIFICATIONS` | 1 | 1x1 | 155 |
| BAT`_CNTRLS_DSPLY` | 1 | 1x1 | 156 |
| MOB`_HITTING_DIFF` | 1 | 1x1 | 157 |
| MOB`_PITCH_DIFF` | 1 | 1x1 | 158 |
| MOB`_HIT_CAM` | 1 | 1x1 | 159 |
| MOB`_PITCH_CAM` | 1 | 1x1 | 160 |
| PITCH`_CLOCK` | 1 | 1x1 | 161 |
| RTTS`_BFP_PROMPT` | 1 | 1x1 | 162 |
| RTTS`_BR_PROMPT` | 1 | 1x1 | 163 |
| PCI`_ANC_RHP_RHH` | 1 | 1x1 | 164 |
| PCI`_ANC_RHP_LHH` | 1 | 1x1 | 165 |
| BUG`_ANC_LHP_RHH` | 1 | 1x1 | 166 |
| BUG`_ANC_LHP_LHH` | 1 | 1x1 | 167 |
| AUTO`_BULLPEN` | 1 | 1x1 | 168 |
| INTERACTIVESTORY | 1 | 1x1 | 169 |
| REACTION`_DISPLAY` | 1 | 1x1 | 170 |
| AMBUSH`_HIT_CTRLS` | 1 | 1x1 | 171 |
| PITCH`_HIST_DIS` | 1 | 1x1 | 172 |
| PM`_RING_COLOR` | 1 | 1x1 | 173 |
| PITCHER`_DELIVERY` | 1 | 1x1 | 174 |
| HR`_CAM` | 1 | 1x1 | 175 |
| PITCH`_COM` | 1 | 1x1 | 176 |
| PITCHCOM`_AUDIO` | 1 | 1x1 | 177 |
| PITCHCOM`_VOLUME` | 1 | 1x1 | 178 |
| MOTION`_BLUR` | 1 | 1x1 | 179 |
| FAN`_YELLS` | 1 | 1x1 | 180 |
| PA`_MUSIC` | 1 | 1x1 | 181 |
| PA`_SFX` | 1 | 1x1 | 182 |
| MENU`_SFX` | 1 | 1x1 | 183 |
| UMP`_VOLUME` | 1 | 1x1 | 184 |
| PL`_YELLS` | 1 | 1x1 | 185 |
| PL`_YELLS_VOL` | 1 | 1x1 | 186 |
| PCI`_SENSITIVITY` | 1 | 1x1 | 187 |
| PCI`_ZF_SENS` | 1 | 1x1 | 188 |
| PCI`_ANCHOR_MIR` | 1 | 1x1 | 189 |
| PLOT`_COLORS` | 1 | 1x1 | 190 |
| PLOT`_FILL` | 1 | 1x1 | 191 |
| PLOT`_TEXT` | 1 | 1x1 | 192 |
| PLOT`_FILTER` | 1 | 1x1 | 193 |
| PLOT`_SITUATION` | 1 | 1x1 | 194 |
| MONO`_AUDIO` | 1 | 1x1 | 195 |
| CC | 1 | 1x1 | 196 |
| LEAGUE`_UPD` | 1 | 1x1 | 197 |
| P`_FIXED_LOC` | 1 | 1x1 | 198 |
| P`_PLOT_COLORS` | 1 | 1x1 | 199 |
| P`_PLOT_FILL` | 1 | 1x1 | 200 |
| P`_PLOT_TEXT` | 1 | 1x1 | 201 |
| P`_PLOT_FILTER` | 1 | 1x1 | 202 |
| P`_PLOT_SITUATION` | 1 | 1x1 | 203 |
| COOP`_BR_CAM` | 1 | 1x1 | 204 |
| MAS`_VOL` | 1 | 1x1 | 205 |
| MONO`_AUD_BAL` | 1 | 1x1 | 206 |
| OFF`_P_HIS` | 1 | 1x1 | 207 |
| DEF`_P_HIS` | 1 | 1x1 | 208 |
| PLOC`_SENS` | 1 | 1x1 | 209 |
| STICK`_DRIFT_P` | 1 | 1x1 | 210 |
| STICK`_DRIFT` | 1 | 1x1 | 211 |
| BZ`_HIT_INDCATR` | 1 | 1x1 | 212 |
| C`_FIXED_LOC` | 1 | 1x1 | 213 |
| CLOC`_SENS` | 1 | 1x1 | 214 |
| STICK`_DRIFT_C` | 1 | 1x1 | 215 |
| H`_DOF` | 1 | 1x1 | 216 |
| BZ`_COLOR` | 1 | 1x1 | 217 |
| BZ`_TRANSPARENCY` | 1 | 1x1 | 218 |
| BZ`_CDISPLAY` | 1 | 1x1 | 219 |
| BZ`_FADEOUT` | 1 | 1x1 | 220 |
| GAME`_TIPS` | 1 | 16x16 | 221 |

</details>
<details>
<summary>D<code>_FRANOPTIONS</code> · 12 fields · 12 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| LINEUPS | 1 | 1x1 | 0 |
| ROSTER`_MOVES` | 1 | 1x1 | 1 |
| 40`_MAN_ROSTER` | 1 | 1x1 | 2 |
| WAIVERS | 1 | 1x1 | 3 |
| INJURIES | 1 | 1x1 | 4 |
| MANAGEMENT | 1 | 1x1 | 5 |
| TRADES | 1 | 1x1 | 6 |
| FREEAGENCY | 1 | 1x1 | 7 |
| CONTRACTS | 1 | 1x1 | 8 |
| SCOUTING | 1 | 1x1 | 9 |
| ARBITRATION | 1 | 1x1 | 10 |
| RENEWABLES | 1 | 1x1 | 11 |

</details>
<details>
<summary>D<code>_ORTCOUNTERS</code> · 1 fields · 238 bytes</summary>

| Field | Type | Dims | Offset |
|---|---|---|---|
| ORT`_COUNTERS` | 1 | 238x238 | 0 |

</details>

## The five u16

A field descriptor is `[property id, type, dim1, dim2, 0]`. Each registration builder writes a 32-byte record per field, `[name][0][attr0][attr1]`, with `type = attr0.u16[2]`, `dim1 = attr0.u16[3]` and `dim2 = attr1.u16[0]`. Reconstructing the builders from their own code and comparing with the saves gives 18 exact matches in 19 field comparisons across three classes; the one non-match is a name that is not a save field.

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

## Writer side

`0x7000df270c` writes `[DESC]`, `0x7000df27d4` writes `[DATA]`, and the per-class writer (for the settings classes, `0x70018286f0`) emits one entry per property through `0x7000df1e90`, which builds a type word as `4 | (type << 5)` and passes a 16-byte packet to the archive writer `0x7000df1d30`.

The metadata tables are not in the image: the same builders create them at start-up in `.bss`, around `0x70022a6000`, and reading their store sequence offline is what produced the matches above. One value block also decodes by hand: `D_CSTM_SETTINGS` is `CASUAL` and a NUL, followed by 12 bytes: a NUL-terminated string and three 4-byte scalars, matching its four fields.

## Editing

`tools/save_edit.py set-field` finds a class's record in `[DATA]`, computes the field's offset from the value model, patches it, recompresses and rewrites the hash:

```text
python -I tools/save_edit.py set-field --profile <profile> --slot SETT00000000122054E2 \
    --class D_CSTM_SETTINGS --field PROFILE_NAME --string TESTNAME --write
```

On a copy of the settings save it turned `CASUAL` into `TESTNAME` at archive offset `0x1e68`; the archive re-read identical and the hash verified.

**The edit loads.** Proof, 2026-11-24: the edit was applied to a copy of the whole profile (`work/scratch/load-test`, the real profile untouched), `mlb.exe --profile work/scratch/load-test` started, and the settings preset list showed **TESTNAME** in the row that read `CASUAL`; a memory dump of that run contains `TESTNAME`. A minimal profile with only the save slot failed, because the game created a new user id and never read the edited save; the full copy preserved the user id.

## Where the values land

The save classes are not memory structs: the loader dispatches fields into engine structures. Measured by changing a field and diffing two memory dumps (`D_CSTM_SETTINGS`, 2026-11-24):

| Field | Destination | Evidence |
|---|---|---|
| `PROFILE_NAME` | `0x7003ae1ef2`, 16-byte slots | `TESTNAME` appears there; the screen shows it |
| `ORG_ID` | `0x7003ae1ed4`, 1-byte slots | changing 25 to 165 altered exactly that byte |
| `LOADED` | none, a loader flag | set to 0, the loader skips the preset and clears both tables |
| `DEFAULT` | none, a loader flag | same behaviour |

The two tables are UI data, referenced by a static engine descriptor at `0x7002292850`. Their owner's constructor `0x7000c7bd20` clears `0x1e0` (480) bytes of the name table, thirty 16-byte slots, and 24 bytes of the org table; a live trace shows five UI constructors calling it. The code that fills the tables from the archive was not isolated.

So there is no single class-offset table: a field either has its own destination in engine state or is consumed while loading.
