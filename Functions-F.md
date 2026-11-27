`_Generated` by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._

Region F holds 14,539 functions from `0x7001800000` to `0x7001c227ff`. 3,357 carry their own evidence: 730 are named by a symbol or an import, and the rest quote a string, a file name or a library. The other 11,182 are known only by their shape or their callers; they are counted at the foot of this page and per 256 KB window on [Function census](Function-census).

## Named and string-bearing functions

3,357 functions, in address order, folded in 256 KB bands.

<details>
<summary><code>0x7001800000</code> to <code>0x700183ffff</code> · 200 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7001808310` | `0x70` | 1 | uses "`UNION_DATA`" | string in the body |
| `0x70018086d0` | `0x40` | 1 | uses "`DATA`" | string in the body |
| `0x700180899c` | `0x1938` | 1 | uses "`m_nBreakingBallHitter`" | string in the body |
| `0x700180bdf0` | `0xf0` | 1 | uses "`R_ELBOW_OFFSET_Y`" | string in the body |
| `0x700180bee0` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x700180c1a8` | `0x998` | 1 | uses `"m_nForwardFootOffsetX"` | string in the body |
| `0x700180d4d4` | `0x24` | 1 | opens `schedule_constants.bin` via `f_700180d4f8` after `f_700180d72c` | body read (batch 205) |
| `0x700180d4f8` | `0xcc` | 6 | uses "`Frontend\Schedule\schedule_constants.bin`" | string in the body |
| `0x700180d760` | `0x170` | 1 | uses "`MILB_START_MONTH`" | string in the body |
| `0x700180d8d0` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x700180dbf0` | `0x130` | 1 | uses "`FIRST_NAME_DATA`" | string in the body |
| `0x700180dd20` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x700180e120` | `0x30` | 1 | copies `0x10` bytes into `+0xf` with strncpy, then terminates | body read (batch 205) |
| `0x700180e150` | `0x30` | 1 | copies `0x10` bytes into `+0x1f` with strncpy, then terminates | body read (batch 205) |
| `0x700180e190` | `0x60` | 1 | uses "`SCOUTS`" | string in the body |
| `0x700180e5b8` | `0x18` | 4 | copies 0xf bytes into `+0x8`, clearing `+0x24` | body read (batch 205) |
| `0x700180e5d0` | `0x18` | 4 | copies 0xf bytes into `+0x8`, clearing `+0x34` | body read (batch 205) |
| `0x700180e660` | `0x100` | 1 | uses `"HISTORICAL_REC"` | string in the body |
| `0x700180e760` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x700180ea60` | `0x40` | 1 | uses "`AWARDS`" | string in the body |
| `0x700180ec50` | `0x2a0` | 1 | uses "`D_AWARD_STRUCT`" | string in the body |
| `0x700180f770` | `0x70` | 1 | uses "`AWARD_WINNER`" | string in the body |
| `0x700180f990` | `0x210` | 1 | uses "`D_AWARD_STRUCT`" | string in the body |
| `0x700180fc00` | `0x230` | 1 | uses `"TEMP_BOXSCRTEAM"` | string in the body |
| `0x7001810120` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x7001810c20` | `0xb8` | 1 | clears the `0xa750`-byte block at `+0x11000`, then memsets | body read (batch 205) |
| `0x7001810f1c` | `0x74` | 2 | zeroes buffers with memset `0x1a08` then `0x7fd4` | body read (batch 205) |
| `0x7001810f90` | `0x290` | 1 | uses "`D_TMP_STBS_INFO`" | string in the body |
| `0x7001811220` | `0x198` | 1 | uses "`D_SBS_PITCHERS`" | string in the body |
| `0x7001813ba0` | `0x3c0` | 1 | uses `"INNINGS_PITCHED"` | string in the body |
| `0x7001813f60` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x7001814330` | `0xd4` | 1 | uses "`D_CAREER_AWARDS`" | string in the body |
| `0x7001814404` | `0x2204` | 1 | uses `"m_nPitchingStrikeouts"` | string in the body |
| `0x7001818890` | `0x54` | 1 | uses "`COACH_NUMS`" | string in the body |
| `0x7001819cd0` | `0xb0` | 58 | one-time table init via `__cxa_guard_acquire`, entry stride `0x10b` at `+0xff0` | body read (batch 206) |
| `0x700181a170` | `0x180` | 1 | uses "`D_USER_SETTINGS`" | string in the body |
| `0x700181a2f0` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x700181a4c0` | `0xe8` | 1 | uses "`CUSTOM_SETTINGS`" | string in the body |
| `0x700181b070` | `0xd0` | 1 | uses "`GetDatabaseIndex looping over %d players` " | string in the body |
| `0x700181b140` | `0x230` | 1 | allocates `0x28`-byte nodes with `MemAlign` into `+0xd00` table, clears via `f_700185d214` | body read (batch 206) |
| `0x700181b4c0` | `0x6f0` | 2 | roster load: flags `+0x44`, allocates via `f_700055a820`, fills `f_700185d104`, then `f_700181b140` | body read (batch 206) |
| `0x700181bef0` | `0xf0` | 1 | uses "`Running RecalcAllRanks logic over %d players` " | string in the body |
| `0x700181bfe0` | `0xd0` | 3 | logs Failed to open `%s` when bit set, memcpy records, `f_700185d024` | body read (batch 206) |
| `0x700181d2f0` | `0x350` | 5 | uses "`Failed to open %s` " | string in the body |
| `0x700181d640` | `0x5f0` | 2 | uses "`Failed to open stats buffer`" | string in the body |
| `0x700181dc30` | `0x2d0` | 3 | uses "`Failed to open %s` " | string in the body |
| `0x700181df00` | `0xe0` | 2 | uses "`Failed to open rosters.bin buffer` " | string in the body |
| `0x700181dfe0` | `0x340` | 1 | uses "`Failed to open %s` " | string in the body |
| `0x700181e320` | `0x3e0` | 2 | uses "`Failed to open players.bin`" | string in the body |
| `0x700181e8e0` | `0x30` | 1 | opens file via `f_700181dfe0`, then activates roster via `f_700181e700` | body read (batch 206) |
| `0x700181e950` | `0x40` | 1 | uses "`MATCHUP_DATA`" | string in the body |
| `0x700181e990` | `0x254` | 1 | formats message with `f_7000df1b00`/`f_7000df1d30` then prints with puts | body read (batch 206) |
| `0x700181ebe8` | `0x678` | 1 | uses "`m_nDatabaseIndex`" | string in the body |
| `0x700181fc70` | `0x110` | 1 | uses "`AMATEUR_INX_16BT`" | string in the body |
| `0x700181fd80` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70018200f0` | `0x194` | 1 | uses "`D_PLAYER_ATTS`" | string in the body |
| `0x7001820420` | `0x50` | 1 | uses "`FARMSYSTEMS`" | string in the body |
| `0x7001820470` | `0x2d4` | 1 | text-dumps a record through puts and `f_7000df1d30`/`f_7000df1d00` | body read (batch 207) |
| `0x7001820790` | `0xf0` | 1 | uses "`40_MAN_ROSTER`" | string in the body |
| `0x7001820880` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x7001820d60` | `0x3e0` | 1 | uses "`OUR_SCORE`" | string in the body |
| `0x7001821140` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x7001821410` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x7001821690` | `0x328` | 1 | text-dumps a season record via puts and `f_7000df1d30` | body read (batch 207) |
| `0x7001821a40` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x7001822090` | `0x8e8` | 1 | uses "`D_SEASON_RECORD`" | string in the body |
| `0x7001822978` | `0x94` | 10 | memsets `0x5c0` bytes at `+0x44` and clears header fields | body read (batch 207) |
| `0x7001822a5c` | `0x30` | 5 | clears fields then memsets `0x578` bytes at `+0x44` | body read (batch 207) |
| `0x7001822ae8` | `0x26c` | 1 | copies an entry name with strncpy into the `x1`*0xe array, calls `f_700183eafc` | body read (batch 207) |
| `0x7001823960` | `0x160` | 1 | uses "STARTINGPITCHER" | string in the body |
| `0x7001823ac0` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x7001823df0` | `0x970` | 1 | uses "`MINIGM_CTRL_INFO`" | string in the body |
| `0x7001824760` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x700182504c` | `0x14` | 2 | copies `0x27` bytes with strncpy and clears `+0x8`/`+0x18`/`+0xc4` | body read (batch 207) |
| `0x70018252a0` | `0x3c0` | 14 | guarded lazy init via `f_7001824cbc`, dispatches on `+0x28` bits 0-2 | body read (batch 207) |
| `0x7001825660` | `0x5c0` | 28 | guarded lazy init via `f_7001824cbc`, reads bit flags at `+0x28` | body read (batch 207) |
| `0x7001825c20` | `0x1e0` | 44 | extracts bits 0-3 of field `+0x28` after guarded init | body read (batch 207) |
| `0x7001825fa0` | `0xf0` | 4 | guarded init then compares `+0x52` via `f_700180d5c4` and `f_700180d6d4` | body read (batch 207) |
| `0x70018263f8` | `0x68` | 888 | guarded one-time init, formats into buffer at `+0xfe8` via `f_7001c1fc20` | body read (batch 207) |
| `0x70018264f4` | `0x6c` | 1 | copies `0xb0` bytes, then fields at `+0xb0`/`+0xb8` and byte `+0x10a` | body read (batch 207) |
| `0x7001827d00` | `0x114` | 1 | memsets `0x708` bytes then inits sub-objects at `+0x708`/`+0x720`/`+0x9c0` | body read (batch 207) |
| `0x700182821c` | `0x74` | 1 | allocates via `MemAlign` `f_700055a820` and caches object at `+0xe0` | body read (batch 207) |
| `0x70018286f0` | `0x2a88` | 5 | uses "`D_CSTM_SETTINGS`" | string in the body |
| `0x700182b188` | 0xc | 0 | uses "`HardDriveDataBlockPoolClient`" | string in the body |
| `0x700182b340` | `0x110` | 1 | uses `"FUTURES_WINNER"` | string in the body |
| `0x700182b450` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x700182b720` | `0x100` | 1 | uses "`D_ALL_STAR_INFO`" | string in the body |
| `0x700182b8f0` | `0x120` | 1 | uses `"BGT_TRANSACTIONS"` | string in the body |
| `0x700182ba10` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x700182bda0` | `0xb0` | 1 | loops over the `0x6978`-size region calling `f_70018653b0`, then memsets | body read (batch 207) |
| `0x700182bef0` | `0x70` | 1 | uses "`NUM_PLAYER_TRANS`" | string in the body |
| `0x700182bf60` | `0x350` | 1 | text-dumps player transaction record at `+0xb6d0` via puts | body read (batch 207) |
| `0x700182c2b0` | `0x240` | 1 | uses "`D_PLAYER_TRANS`" | string in the body |
| `0x700182c500` | `0x80` | 1 | uses "`TEAM1_PLYRS`" | string in the body |
| `0x700182c580` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x700182c850` | `0x80` | 1 | uses "`INDEX`" | string in the body |
| `0x700182c8d0` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x700182cbb0` | `0x1ec` | 1 | uses `"WAS_SCR_VISITED"` | string in the body |
| `0x700182cd9c` | `0x34` | 2 | memsets `0x150` bytes then stores tagged value at `+0x150` | body read (batch 207) |
| `0x700182cdd0` | `0x100` | 1 | loops calling `f_700182cd9c` over an array after memsets | body read (batch 207) |
| `0x700182ced0` | `0xf0` | 1 | memclears a buffer then loops `0x64` times | body read (batch 207) |
| `0x700182cfc0` | `0x1b0` | 3 | copies and clears string buffers with memcpy, memset and strncpy | body read (batch 207) |
| `0x700182d170` | `0xc0` | 1 | copies a sub-range with memcpy, length from byte at `x0`+`x2` | body read (batch 207) |
| `0x700182d5a0` | `0x130` | 1 | clears via `f_700182cd9c`, memcpy, stores bounds at `+0x80` and `+0x90` | body read (batch 207) |
| `0x700182d6e0` | `0xc0` | 1 | uses "`CRITICAL_MESSAGE`" | string in the body |
| `0x700182d7a0` | `0xd0` | 1 | memsets `0x258` bytes, sets count at `+0x258`, calls `f_7001824b74` | body read (batch 207) |
| `0x700182d870` | `0xb0` | 1 | memsets `0x258` bytes, calls `f_7001824b74`, reads byte at `+0x96` | body read (batch 207) |
| `0x700182db90` | `0x70` | 1 | uses "`LEAGUE_LEADERS`" | string in the body |
| `0x700182dc00` | `0x1b0` | 1 | text-dumps league leader record via puts and `f_7000df1d30` | body read (batch 207) |
| `0x700182deb0` | `0x354` | 1 | uses "`D_LEAGUE_LEADER`" | string in the body |
| `0x700182eaf0` | `0x320` | 1 | builds record text with strncpy and `f_700183e8e0`, `x0` set to `0x13` | body read (batch 207) |
| `0x700182ee10` | `0x340` | 1 | strncpy into record, calls `f_700184e4bc`, then tails `f_700182f160` | body read (batch 207) |
| `0x7001830338` | `0x60` | 25 | one-time init via cxa guard, returns static at `+0x868` | body read (batch 208) |
| `0x7001830460` | `0x40` | 1 | uses "`NUM_GAMES`" | string in the body |
| `0x70018304a0` | `0x284` | 1 | writes record fields via df1d30 and prints with puts | body read (batch 208) |
| `0x70018307b0` | `0xf8` | 1 | uses "`D_LS_GAME_DATA`" | string in the body |
| `0x7001830f30` | `0xb4` | 1 | reads a D_AWARD_WINNERS record via df1590 and df15bc | body read (batch 208) |
| `0x7001830fe4` | `0x1c` | 5 | null-guards then tail-calls `f_7001831b70` on D_AWARD_WINNERS | body read (batch 208) |
| `0x7001831000` | `0x30` | 2 | guards `x1` and `x3`, tail-calls `f_7001831030` for D_PLYR_CONTRACT | body read (batch 208) |
| `0x7001831030` | `0x55c` | 1 | uses `"D_PLYR_CONTRACT"` | string in the body |
| `0x700183158c` | `0x24` | 2 | guards `x1`, `x3`, `x4`, tail-calls `f_70018315b0` for D_UNIFORM_HEADER | body read (batch 208) |
| `0x70018315b0` | `0x584` | 1 | uses `"D_UNIFORM_HEADER"` | string in the body |
| `0x7001831b70` | `0x18b8` | 2 | uses "`D_AWARD_WINNERS`" | string in the body |
| `0x70018339f0` | `0x60` | 1 | uses "`TRADING_BLOCKS`" | string in the body |
| `0x7001833a50` | `0x1b0` | 1 | writes D_TEAM_TRD_BLK record fields via df1d30 and puts | body read (batch 208) |
| `0x7001833c00` | `0xf4` | 1 | uses "`D_TEAM_TRD_BLK`" | string in the body |
| `0x7001833d30` | `0xa0` | 1 | uses "`NUM_PLAYERS`" | string in the body |
| `0x7001833dd0` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x7001834090` | `0x40` | 1 | uses "`NUM_UINT8_DATA`" | string in the body |
| `0x70018340d0` | `0x260` | 1 | writes D_SERIES_RECAP record fields, prints via puts | body read (batch 208) |
| `0x7001834330` | `0xf4` | 1 | uses "`D_SERIES_RECAP`" | string in the body |
| `0x7001834490` | `0x170` | 1 | uses `"LEFT_ON_BASE"` | string in the body |
| `0x7001834600` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x7001834c80` | `0x100` | 1 | uses "`RECORD_AMOUNT`" | string in the body |
| `0x7001834d80` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x7001835020` | `0x1b0` | 1 | writes D_`MLB_RECORD` record fields, prints via puts | body read (batch 208) |
| `0x70018351d0` | `0x338` | 1 | uses "`D_MLB_RECORD`" | string in the body |
| `0x70018357b0` | `0xb0` | 1 | uses "`LAST_TEAM`" | string in the body |
| `0x7001835bc0` | `0x270` | 1 | reads D_COACH_CT_OFFER fields via df0d00 and df1d30 | body read (batch 208) |
| `0x7001835e30` | `0xf4` | 1 | uses "`D_COACH_CT_OFFER`" | string in the body |
| `0x70018360b0` | `0x190` | 1 | uses `"RET_REASON"` | string in the body |
| `0x7001836240` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x7001836524` | `0x2cc` | 1 | uses "`m_fInterest`" | string in the body |
| `0x7001836840` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x7001836bc0` | `0x1d8` | 1 | uses "`D_CONTRACT_OFFER`" | string in the body |
| `0x7001836d98` | `0x8bc` | 1 | uses `"m_bProvidesDraftCompensation"` | string in the body |
| `0x7001837a3c` | `0x34` | 0 | vtable thunk: allocates `0x10` box returning float field | body read (batch 208) |
| `0x7001837aa0` | `0x34` | 0 | vtable thunk: allocates `0x10` box, zeroes 32-bit field | body read (batch 208) |
| `0x7001837b08` | `0x34` | 0 | vtable thunk: allocates `0x10` box, returns byte `+0x4` | body read (batch 208) |
| `0x7001837b6c` | `0x34` | 0 | vtable thunk: allocates `0x10` box, stores byte `+0x4` | body read (batch 208) |
| `0x7001837bd4` | `0x34` | 0 | vtable thunk: allocates `0x10` box, returns byte `+0x5` | body read (batch 208) |
| `0x7001837c38` | `0x34` | 0 | vtable thunk: allocates `0x10` box, stores byte `+0x5` | body read (batch 208) |
| `0x7001837ca0` | `0x34` | 0 | vtable thunk: allocates `0x10` box, returns 32-bit `+0x3c` | body read (batch 208) |
| `0x7001837d04` | `0x34` | 0 | vtable thunk: allocates `0x10` box, stores 32-bit `+0x3c` | body read (batch 208) |
| `0x7001837d6c` | `0x34` | 0 | vtable thunk: allocates `0x10` box, returns 32-bit `+0x40` | body read (batch 208) |
| `0x7001837dd0` | `0x34` | 0 | vtable thunk: allocates `0x10` box, stores 32-bit `+0x40` | body read (batch 208) |
| `0x7001837e38` | `0x34` | 0 | vtable thunk: allocates `0x10` box, returns 16-bit `+0x44` | body read (batch 208) |
| `0x7001837e9c` | `0x34` | 0 | vtable thunk: allocates `0x10` box, stores 16-bit `+0x44` | body read (batch 208) |
| `0x7001837f04` | `0x34` | 0 | vtable thunk: allocates `0x10` box, returns byte `+0x46` | body read (batch 208) |
| `0x7001837f68` | `0x34` | 0 | vtable thunk: allocates `0x10` box, stores byte `+0x46` | body read (batch 208) |
| `0x7001837fd0` | `0x34` | 0 | vtable thunk: allocates `0x10` box, returns bit 0 of `+0x47` | body read (batch 208) |
| `0x7001838038` | `0x34` | 0 | vtable thunk: allocates `0x10` box, sets bit 0 of `+0x47` | body read (batch 208) |
| `0x70018380a8` | `0x34` | 0 | vtable thunk: allocates `0x10` box, returns bit 1 of `+0x47` | body read (batch 208) |
| `0x7001838110` | `0x34` | 0 | vtable thunk: allocates `0x10` box, sets bit 1 of `+0x47` | body read (batch 208) |
| `0x7001838188` | `0x34` | 0 | vtable thunk: allocates `0x10` box, returns bit 2 of `+0x47` | body read (batch 208) |
| `0x70018381f0` | `0x34` | 0 | vtable thunk: allocates `0x10` box, sets bit 2 of `+0x47` | body read (batch 208) |
| `0x7001838268` | `0x34` | 0 | vtable thunk: allocates `0x10` box, returns bit 3 of `+0x47` | body read (batch 208) |
| `0x70018382d0` | `0x34` | 0 | vtable thunk: allocates `0x10` box, sets bit 3 of `+0x47` | body read (batch 208) |
| `0x7001838348` | `0x34` | 0 | vtable thunk: allocates `0x10` box, returns bit 4 of `+0x47` | body read (batch 208) |
| `0x70018383b0` | `0x34` | 0 | vtable thunk: allocates `0x10` box, sets bit 4 of `+0x47` | body read (batch 208) |
| `0x7001838428` | `0x34` | 0 | vtable thunk: allocates `0x10` box, returns byte `+0x48` | body read (batch 208) |
| `0x700183848c` | `0x34` | 0 | vtable thunk: allocates `0x10` box, stores byte `+0x48` | body read (batch 208) |
| `0x7001838b80` | `0x354` | 6 | memsets `0x310` bytes and fills pointer table from `x1` | body read (batch 208) |
| `0x7001839770` | `0xb0` | 1 | uses "`DEFENSE_INDEPENDENT_ERA`" | string in the body |
| `0x7001839820` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x7001839d60` | `0x190` | 1 | uses `"LEAGUE_PIT_STATS"` | string in the body |
| `0x7001839ef0` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x700183a360` | `0x394` | 3 | uses `"m_pCareerStatTotals"` | string in the body |
| `0x700183af10` | `0x390` | 4 | uses "`D_CAREER_TOTALS`" | string in the body |
| `0x700183b2a0` | `0x120` | 1 | uses "`D_PLR_PROFILE`" | string in the body |
| `0x700183b3e8` | `0x34` | 0 | vtable thunk: allocates `0x10` box, returns 16-bit `+0x130` | body read (batch 208) |
| `0x700183b44c` | `0x34` | 0 | vtable thunk: allocates `0x10` box then tails `f_70017f3494` | body read (batch 208) |
| `0x700183b4c4` | `0x68` | 8 | one-time init calls `f_700183c070`, returns static `+0x6b8` | body read (batch 208) |
| `0x700183b52c` | `0x90` | 1 | uses "`m_pPitcherAttr`" | string in the body |
| `0x700183c0c8` | `0x98` | 56 | uses "`ERROR`: No attribute to set here for index %d, its likely calculated fr" | string in the body |
| `0x700183c160` | `0x110` | 5 | uses "`D_PITCHER_ATTS`" | string in the body |
| `0x700183c620` | `0xf0` | 1 | uses "`PLYR_OF_MNTH`" | string in the body |
| `0x700183c710` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x700183cca0` | `0x1b0` | 1 | writes D_POM_STRUCT record fields, prints via puts | body read (batch 208) |
| `0x700183ce50` | `0x1a0` | 1 | uses "`D_POM_STRUCT`" | string in the body |
| `0x700183d000` | `0x2c0` | 1 | uses `"P_BLOWNSAVES"` | string in the body |
| `0x700183d2c0` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x700183da98` | `0x148` | 24 | formats attribute with %1.2f via `f_7001859b50` | body read (batch 208) |
| `0x700183dbe0` | `0xf0` | 24 | formats comparison attribute with %1.2f string | body read (batch 208) |
| `0x700183dcd0` | `0x90` | 1 | uses "`m_pPitchingStats`" | string in the body |
| `0x700183eb10` | `0xe8` | 5 | uses "`D_PITCHER_STATS`" | string in the body |
| `0x700183f6e4` | `0x6c` | 838 | one-time init calls `f_700183dd60`, returns static `+0xaf0` | body read (batch 208) |
| `0x700183f760` | `0x1a0` | 1 | uses `"DATABASE_INDEX"` | string in the body |
| `0x700183f900` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x700183fc98` | `0x3f2c` | 1 | uses "`m_playerFlags`" | string in the body |

</details>
<details>
<summary><code>0x7001840000</code> to <code>0x700187ffff</code> · 138 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7001844100` | `0x44` | 32 | uses "`%s %s`" | string in the body |
| `0x7001844144` | `0x2c` | 27 | uses "`%s %s`" | string in the body |
| `0x7001844880` | `0x3fc` | 6 | uses "`D_PLYR_CONTRACT`" | string in the body |
| `0x70018450e8` | `0x68` | 2849 | thread-safe singleton: one-time init at `+0xda8`, returns `+0xdb0` | body read (batch 209) |
| `0x7001848fd0` | `0xc0` | 1 | uses "`BATTING_ORDER`" | string in the body |
| `0x700184f1a0` | `0x80` | 1 | uses "`CHANGES_PLAYER`" | string in the body |
| `0x700184f690` | `0xb0` | 1 | uses "`BG_PLAYER_ID`" | string in the body |
| `0x700184f740` | `0x404` | 1 | uses "`D_LINEUP`" | string in the body |
| `0x700184fb70` | `0xf0` | 1 | uses `"ROSTER_MOVES"` | string in the body |
| `0x700184fc60` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x7001850140` | `0x100` | 1 | uses "`D_ROSTER_MV_INFO`" | string in the body |
| `0x70018504e0` | `0x1a0` | 1 | uses `"SCHED_MLB_SPRING"` | string in the body |
| `0x7001850680` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x7001850c20` | `0x270` | 1 | uses "`D_SCHEDULE_DATA`" | string in the body |
| `0x7001850e90` | `0x1a0` | 1 | loads `schedule_constants.bin` into `+0x2f000+0xc24` and initialises fields | body read (batch 210) |
| `0x7001851030` | `0x50` | 2 | loads schedule data into `+0x2f000+0xc24` when `+0xf0` pointer set | body read (batch 210) |
| `0x7001851590` | `0x70` | 1 | uses "`SCREEN_INDEX`" | string in the body |
| `0x7001851a00` | `0xe0` | 1 | uses "`FST_HALF_RECORD`" | string in the body |
| `0x7001851eb0` | `0x21c` | 1 | uses "`D_SEASON_RECORD`" | string in the body |
| `0x7001852320` | `0x60` | 1 | uses "`LOSS`" | string in the body |
| `0x7001852780` | `0x180` | 1 | uses "`GAMESGRASS`" | string in the body |
| `0x7001852900` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x7001852ca0` | `0x90` | 1 | uses "`OPPONENT_HITS`" | string in the body |
| `0x7001852d30` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70018531e0` | `0xc0` | 1 | uses "`PITCHER_NAMES`" | string in the body |
| `0x70018532a0` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70018535a0` | `0x40` | 1 | uses "`SHOES_DESC`" | string in the body |
| `0x7001853790` | `0x1cc` | 1 | uses "`D_HSV`" | string in the body |
| `0x70018539c0` | `0x80` | 1 | uses "`NUM_RESULTS`" | string in the body |
| `0x7001853cb0` | `0x130` | 1 | uses "`D_SIM_HIS_RESULT`" | string in the body |
| `0x7001854ad0` | `0x120` | 1 | uses `"RUNNER_1ST_INDEX"` | string in the body |
| `0x7001854bf0` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x7001854f40` | `0x40` | 1 | uses "`UNSIGNED_PACK`" | string in the body |
| `0x7001855220` | `0x1938` | 1 | uses "`m_nPitchingStrikeouts`" | string in the body |
| `0x70018586e0` | `0xd0` | 1 | uses "`RESULTS_DATA`" | string in the body |
| `0x7001858cc0` | `0xd4` | 1 | uses "`D_GAME_BAT_STATS`" | string in the body |
| `0x7001858f20` | `0x90` | 1 | uses "`PINSTRIPES_STYLE`" | string in the body |
| `0x7001858fb0` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x7001859240` | `0x1cc` | 1 | uses "`D_HSV`" | string in the body |
| `0x7001859490` | `0x60` | 1 | uses "`STIR_STRIPE_STYL`" | string in the body |
| `0x7001859830` | `0x1a8` | 1 | uses "`D_HSV`" | string in the body |
| `0x7001859b50` | `0x1c0` | 87 | uses "`%1.2f`" | string in the body |
| `0x700185a2a0` | `0x100` | 4 | measures string with strlen then copies its characters | body read (batch 211) |
| `0x700185a3b0` | `0xb0` | 1 | uses "`NUM_ACHIEVMENTS`" | string in the body |
| `0x700185a460` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x700185ace0` | `0xc0` | 1 | uses "`NUM_HITTER_SUBS`" | string in the body |
| `0x700185ada0` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x700185b0c0` | `0x100` | 1 | uses "`D_LINEUP_P_INFO`" | string in the body |
| `0x700185b630` | `0x250` | 5 | uses "`Error: pos %d team %d player out %d (%s), player in %d (%s)` " | string in the body |
| `0x700185b890` | `0x40` | 1 | uses "`COLORS`" | string in the body |
| `0x700185cb00` | `0x134` | 1 | uses "`TEAM_STAT_SEAS`" | string in the body |
| `0x700185ccd0` | `0x354` | 3 | uses "`D_ROSTER_HLPR`" | string in the body |
| `0x700185d058` | `0x8c` | 3 | copies `0x40`-byte record, memcpy sub-part, stores `+0x540` | body read (batch 211) |
| `0x700185d104` | `0x40` | 9 | clears record: memset at `+0x3b8`, resets three sub-objects | body read (batch 211) |
| `0x700185d144` | `0x34` | 3 | clears record: memset at `+0x3b8` and resets fields | body read (batch 211) |
| `0x700185d178` | `0x9c` | 3 | returns guarded global array element, stride `0x550` | body read (batch 211) |
| `0x700185d214` | `0x68` | 21 | returns guarded singleton at `+0xe48` | body read (batch 211) |
| `0x700185d380` | `0x1c0` | 1 | clears stat buffer at `+0x3b8` then recomputes 14 fields | body read (batch 211) |
| `0x700185d540` | `0x1f0` | 2 | clears stat buffer at `+0x3b8` then recomputes 14 fields | body read (batch 211) |
| `0x700185e7f4` | `0x70` | 3 | returns guarded singleton at `+0xe48` | body read (batch 211) |
| `0x700185e990` | `0x50` | 1 | uses "`POSITION_DATA`" | string in the body |
| `0x700185edc0` | `0x150` | 1 | uses `"STADIUM_LASTGEN"` | string in the body |
| `0x700185ef10` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x700185f294` | `0x30` | 7 | copies 20-byte string to `+0x1a` with strncpy | body read (batch 211) |
| `0x700185f2c4` | `0x30` | 8 | copies 20-byte string to `+0x2e` with strncpy | body read (batch 211) |
| `0x700185f2f4` | `0x3c` | 7 | copies 5-byte string to `+0x42` with strncpy | body read (batch 211) |
| `0x700185f330` | `0xf4` | 2 | uses "`D_TEAM_COLORS`" | string in the body |
| `0x700185f460` | `0x1b0` | 1 | uses `"TEAM_HISTORY"` | string in the body |
| `0x700185f610` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x700185fe80` | `0x3a8` | 2 | uses "`D_PREV_TEAM_STAT`" | string in the body |
| `0x7001860590` | `0xe60` | 1 | uses `"AT_BATS_TMON_RHP"` | string in the body |
| `0x70018613f0` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x70018636e8` | `0x24` | 1 | clears two structures with memset | body read (batch 211) |
| `0x70018643b0` | `0x90` | 1 | uses "`OFFERING_PLAYERS`" | string in the body |
| `0x7001864440` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x7001864740` | `0x40` | 1 | uses "`NUM_TRADES`" | string in the body |
| `0x7001864780` | `0x240` | 1 | dumps record fields with puts and `f_7000df1d30` helpers | body read (batch 212) |
| `0x70018649c0` | `0x220` | 1 | uses "`D_TRADE_BASIC`" | string in the body |
| `0x7001865400` | `0x40` | 1 | uses "`QUALIFYING_GAMES`" | string in the body |
| `0x7001865440` | `0x254` | 1 | dumps record fields with puts and `f_7000df1d30` helpers | body read (batch 212) |
| `0x7001865ba0` | `0x70` | 1 | uses "`JERSEYS`" | string in the body |
| `0x7001865c10` | `0x1c0` | 1 | uses "`s9Amp`" | string in the body |
| `0x7001865f30` | `0x300` | 1 | uses "`UNIFORM_HEADER`" | string in the body |
| `0x7001866230` | `0x1b0` | 1 | serializes uniform header record with puts and stream helpers | body read (batch 212) |
| `0x70018663e0` | `0x51c` | 1 | uses "`D_UNIFORM_HEADER`" | string in the body |
| `0x7001866990` | `0x70` | 1 | uses "`DATA_SIZE`" | string in the body |
| `0x7001866a00` | `0x334` | 1 | large record serializer using puts and stream helpers | body read (batch 212) |
| `0x7001866d50` | `0x1490` | 1 | uses "`SWING_ANALYSIS`" | string in the body |
| `0x70018681e0` | `0x3d0` | 1 | large record serializer using puts and stream helpers | body read (batch 212) |
| `0x7001868c80` | `0x40` | 1 | uses "`ORDER`" | string in the body |
| `0x7001868cc0` | `0x254` | 1 | record dumper with puts and stream helpers, tail-recursive | body read (batch 212) |
| `0x700186a744` | `0x28` | 1 | uses "`ERROR! INVALID INJURY`" | string in the body |
| `0x700186b200` | `0x324` | 1 | uses "`VIRTUAL ASSERT: The same inning was ended twice.`" | string in the body |
| `0x700186c3c0` | `0x110` | 1 | uses "`VIRTUAL ASSERT: The same inning was ended twice.`" | string in the body |
| `0x700186cb90` | `0x350` | 4 | uses "Batter in %d lineup slot has undefined handedness data - skipping hand" | string in the body |
| `0x700186df44` | `0xb0c` | 1 | uses "`Pinch hitting for an Allstar or Spring Training situation.`" | string in the body |
| `0x700186ebd0` | `0x190` | 2 | uses "`IsPitcherBullpenAvailable`" | string in the body |
| `0x700186ed60` | `0x104` | 1 | uses "`IsBenchPlayerAvailable`" | string in the body |
| `0x700186f460` | `0x2e0` | 1 | uses "`IsBetterHitterAvailable`" | string in the body |
| `0x700186fbc0` | `0x258` | 1 | uses "`IsBetterRunnerAvailable`" | string in the body |
| `0x700186fe18` | `0x550` | 2 | uses "`Front End Substitution Code is requesting a substitute.`" | string in the body |
| `0x7001870ca0` | `0x480` | 1 | uses "`G: %d, Inj: %d, Energy: %d, Bat: %d, Throw: %d.` " | string in the body |
| `0x7001872670` | `0x12c0` | 1 | uses "Pulling starter earlier due to RRR." | string in the body |
| `0x7001874bb0` | `0x5c0` | 1 | uses "IBPA: Lefty position player in invalid position - Pos %d, %s %s, Innin" | string in the body |
| `0x7001875aa0` | `0x14fc` | 5 | uses "	`Extreme concede game situation.`" | string in the body |
| `0x7001878db0` | `0x70` | 2 | formats name into new[] buffer via sprintf and strcpy | body read (batch 212) |
| `0x7001878e20` | `0x70` | 8 | formats string via sprintf into new[] buffer, frees old | body read (batch 212) |
| `0x7001878e90` | `0x58` | 24 | duplicates C string `x1` into a newly allocated buffer | body read (batch 212) |
| `0x7001878ef0` | `0x58` | 7 | duplicates C string from *`x1` into a new buffer | body read (batch 212) |
| `0x7001878f48` | `0xa8` | 17 | assigns string `x1`, keeping buffer when strcmp equal | body read (batch 212) |
| `0x7001878ff0` | `0x4c` | 11 | assigns string from *`x1` then frees old buffer | body read (batch 212) |
| `0x700187903c` | `0xac` | 9 | concatenates two strings into a new buffer | body read (batch 212) |
| `0x70018790e8` | `0x1c` | 12 | returns strlen of the string at *`x0` | body read (batch 212) |
| `0x700187910c` | `0x34` | 6 | compares string `x1` with *`x8` via strcmp, returns equality | body read (batch 212) |
| `0x7001879140` | `0x38` | 1 | compares *`x1` with *`x0` via strcmp, returns equality | body read (batch 212) |
| `0x7001879178` | `0x34` | 1 | returns 1 unless strcmp of `x1` and *`x8` is equal | body read (batch 212) |
| `0x70018791b8` | `0x84` | 3 | copies substring into a new buffer via strncpy | body read (batch 212) |
| `0x7001879244` | `0x1c` | 2 | finds substring in stored string via strstr | body read (batch 212) |
| `0x7001879260` | `0x64` | 1 | clears stored string and resets its `0x30`-byte header | body read (batch 212) |
| `0x7001879324` | `0x30c` | 8 | one-time guarded init allocating a buffer under `__cxa_guard` | body read (batch 212) |
| `0x700187966c` | `0x74` | 1 | appends `x2`*`x3` bytes with memcpy then tail `f_7001878d84` | body read (batch 212) |
| `0x70018796e0` | `0x110` | 1 | uses "`wwsPlatformSocketAddressSetIPV4Addr failed: %d` " | string in the body |
| `0x70018797f0` | `0x108` | 1 | uses "`wwsPlatformSocketAddressGetIPV4Addr failed: %d` " | string in the body |
| `0x70018798f8` | `0x144` | 1 | uses "`wwsPlatformSocketSocket failed: %d` " | string in the body |
| `0x7001879a3c` | `0x98` | 4 | uses "`wwsPlatformSocketShutdown failed: %d` " | string in the body |
| `0x7001879c04` | `0xf8` | 1 | uses "`UDP_IO:ShowError Error: %d` " | string in the body |
| `0x7001879dd4` | `0x268` | 1 | uses "`HEARTBEAT_2_2`" | string in the body |
| `0x700187a408` | `0xd4c` | 0 | uses "`Hit to Correct Field`" | string in the body |
| `0x700187b9e8` | `0x8dc` | 0 | uses "First Pitch Strike" | string in the body |
| `0x700187c688` | `0x2d0` | 0 | uses "`%s Block Reaction`" | string in the body |
| `0x700187c970` | `0x174` | 0 | uses "`REACTION`" | string in the body |
| `0x700187cae4` | `0x95c` | 0 | uses "Runners on %s and %s" | string in the body |
| `0x700187d508` | `0x3ec` | 2 | uses "`Safe on Pickoff attempt`" | string in the body |
| `0x700187da2c` | `0x254` | 0 | uses "`+<<<<<<`" | string in the body |
| `0x700187dc80` | `0x204` | 1 | uses "`%s (%.2f sec)`" | string in the body |
| `0x700187e964` | `0x11c` | 5 | increments `+0x10` counter, calls challenge.post_stats and `f_70008e4170` | body read (batch 213) |
| `0x700187ea80` | `0x650` | 0 | builds formatted text with sprintf in a loop, refreshes labels | body read (batch 213) |
| `0x700187f140` | `0x7f0` | 0 | uses "Deep `Fly Ball`" | string in the body |

</details>
<details>
<summary><code>0x7001880000</code> to <code>0x70018bffff</code> · 170 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x700188033c` | `0x330` | 0 | uses "`Average Grade %.2f`" | string in the body |
| `0x70018807a4` | `0x384` | 0 | uses "`Average Grade %.2f`" | string in the body |
| `0x7001881858` | `0x568` | 0 | uses "`Average Grade %.2f`" | string in the body |
| `0x7001884da8` | `0x3c` | 0 | uses "`Put ball in play`" | string in the body |
| `0x7001885028` | `0x3c` | 0 | uses "`Hit the bullseye`" | string in the body |
| `0x7001886070` | `0x20` | 1 | uses "`vector`" | string in the body |
| `0x7001888578` | `0x1cc8` | 2 | uses `"practice_type"` | string in the body |
| `0x700188a6f4` | `0x1e0` | 1 | uses "`Combine Workout Grade %.2f`" | string in the body |
| `0x700188a9bc` | 0xc | 0 | uses "`$(PLATFORM)/PRESENTATION/SPresDataTrain.spf`" | string in the body |
| `0x700188a9c8` | `0x154` | 0 | uses "`$(PLATFORM)/PRESENTATION/PresOsdEventData.oeb`" | string in the body |
| `0x700188ac1c` | `0x828` | 0 | uses "`AUTHOR: Ed Brady - DATE: %02d/%02d/%02d` " | string in the body |
| `0x700188b4fc` | 0xc | 0 | uses "`ui\game\Pres\`" | string in the body |
| `0x700188b9e0` | `0x90` | 0 | uses "`$(PLATFORM)/PRESENTATION/TrainSitchTree.sit`" | string in the body |
| `0x700188ca90` | `0x268` | 0 | creates '`SubMenu` Selection Box 2' widget tree | body read (batch 213) |
| `0x700188d170` | `0xbc` | 0 | memmoves container buffer at `+0x408` | body read (batch 213) |
| `0x700188d250` | 0xc | 0 | uses "`TRAIN`" | string in the body |
| `0x700188d438` | `0xb0` | 0 | computes heading with atan2f and updates widget positions | body read (batch 213) |
| `0x700188db30` | `0x4ec` | 1 | uses "BaseGainResults" | string in the body |
| `0x700188e01c` | `0x934` | 0 | uses "`ClosedCaption`" | string in the body |
| `0x700188edc4` | `0x274` | 0 | uses "`1B_OFF`" | string in the body |
| `0x700188f038` | `0x94` | 0 | uses "`AG_INSTRUCTION_ON`" | string in the body |
| `0x700188f204` | `0x284` | 0 | uses "`AG_ANALYSIS_OFF`" | string in the body |
| `0x700188f488` | `0x130` | 2 | uses "`AG_MEDAL_CHANGE`" | string in the body |
| `0x700188f5b8` | `0x234` | 1 | uses "`^b11^  Practice Options`" | string in the body |
| `0x700188f7ec` | `0xd4` | 4 | uses "`1B_OFF`" | string in the body |
| `0x700188f8c0` | `0xb0` | 6 | formats a name with strncpy, strcmp and strcpy | body read (batch 213) |
| `0x700188f970` | `0x13c` | 3 | uses "`AG_EXIT`" | string in the body |
| `0x700188fab4` | `0xd0` | 10 | uses "`TRAIN_GAIN_PTS`" | string in the body |
| `0x700188fbe4` | `0xd0` | 3 | uses "`Scouting ^f22^%s`" | string in the body |
| `0x700188fcb4` | `0x128` | 1 | uses "`^c1^%s:^c0^ %s`" | string in the body |
| `0x700188fddc` | `0x188` | 7 | uses "`DropBar_On`" | string in the body |
| `0x700188ff80` | `0x21c` | 1 | uses "`STRIKE_COUNT`" | string in the body |
| `0x700189019c` | `0x3a8` | 1 | uses "`Exit Velocity`" | string in the body |
| `0x700189102c` | `0x50` | 0 | uses "`ACT_HANDLE_PLAY`" | string in the body |
| `0x7001891230` | `0x28` | 0 | uses "`ACT_HANDLE_COUNT`" | string in the body |
| `0x7001891258` | `0x28` | 0 | uses "`ACT_HANDLE_DIFFICULTY`" | string in the body |
| `0x7001891280` | `0x84` | 0 | uses "`MULT_TALLY`" | string in the body |
| `0x700189130c` | `0x98` | 0 | uses "`SCORE_TALLY`" | string in the body |
| `0x7001891798` | `0xe4` | 2 | uses "`Target`" | string in the body |
| `0x700189187c` | `0x3c` | 1 | uses "`ACT_HANDLE_PLAY`" | string in the body |
| `0x70018918b8` | `0xc8` | 1 | uses "`ACT_EXIT`" | string in the body |
| `0x7001891980` | `0x9c` | 1 | uses "`ACT_HANDLE_RESULT`" | string in the body |
| `0x7001891a1c` | `0x54` | 1 | uses "`%d x%d`" | string in the body |
| `0x7001891a70` | `0xa8` | 1 | uses "`FF_Prompt_OFF`" | string in the body |
| `0x7001891c58` | `0x78` | 0 | uses "`ACT_SHOW_XP`" | string in the body |
| `0x7001891ce0` | `0x1a4` | 1 | uses `"DIFFICULTY_STREAK"` | string in the body |
| `0x7001892de0` | `0x94` | 2 | uses "`ACT_EXIT`" | string in the body |
| `0x7001892e74` | `0x9c` | 3 | uses "`ACT_EXIT`" | string in the body |
| `0x7001892f20` | `0x31c` | 1 | uses `"PITCHER_STATNAME1"` | string in the body |
| `0x700189323c` | `0x408` | 1 | resets text fields then strncpy-copies into the buffer | body read (batch 213) |
| `0x70018936e8` | `0x2b8` | 0 | uses "`Plyr%d`" | string in the body |
| `0x7001893e00` | `0x98` | 1 | uses "`LEVEL_NAME`" | string in the body |
| `0x7001893e98` | `0x2b4` | 1 | uses "`Friend Leaderboard`" | string in the body |
| `0x70018947f4` | `0x5f4` | 1 | builds string list from `+0x128`->`+0xb4` with strlen | body read (batch 213) |
| `0x700189552c` | `0x188` | 0 | uses "`PositionPlayer`" | string in the body |
| `0x70018956b4` | `0xbc` | 0 | builds '`CROSS`\Movies\`%s`.%s' path from args, atoi first | body read (batch 213) |
| `0x7001895818` | `0x58` | 0 | atoi of arg, returns `0x2bc` when it is zero | body read (batch 213) |
| `0x7001895870` | `0x190` | 2 | sprintf then allocates strlen`+0x10` and memcpy's the text | body read (batch 213) |
| `0x7001895d7c` | `0x4f4` | 0 | uses "`300000000000000<0000000000H0`" | string in the body |
| `0x70018965ac` | `0x100` | 0 | uses "`base running and stealing`" | string in the body |
| `0x70018968ec` | `0xa4` | 1 | uses "`Exit`" | string in the body |
| `0x70018969a0` | `0x98` | 1 | uses "`MESSAGE_LEVEL_TAB`" | string in the body |
| `0x700189713c` | `0x94` | 1 | uses "`ACT_EXIT`" | string in the body |
| `0x70018971e0` | `0x38` | 1 | uses "`BUTTONS`" | string in the body |
| `0x7001897218` | `0x134` | 1 | uses "`^b1^ Back`" | string in the body |
| `0x70018973b0` | `0x18` | 1 | uses "`COTWAudio`" | string in the body |
| `0x700189752c` | `0x18` | 0 | uses "`HEARTBEAT_STOPALL`" | string in the body |
| `0x7001897758` | `0x48` | 1 | uses "`COTWCrowdSound`" | string in the body |
| `0x700189780c` | `0x248` | 0 | uses "`Audio\CROWD_REACTIONS.mrk`" | string in the body |
| `0x700189853c` | `0xd0` | 1 | uses "`Crowd_Stream_CC`" | string in the body |
| `0x7001899614` | `0x504` | 0 | uses "`REACT`" | string in the body |
| `0x7001899b78` | `0x5c` | 1 | uses "`COTWMusic`" | string in the body |
| `0x7001899de8` | `0x94` | 0 | on channel mode 5 sets gain 1.0 and calls `SCREAM` audio | body read (batch 213) |
| `0x7001899f20` | `0x230` | 0 | switches on channel mode 5/7, plays or stops `SCREAM` audio | body read (batch 213) |
| `0x700189a150` | `0x9c` | 0 | indexes table at `+0x426` by (id-1) capped `0x2a`, 'LI Tier' | body read (batch 213) |
| `0x700189a3f4` | `0x5e0` | 1 | uses "`COTW_Music`" | string in the body |
| `0x700189aa7c` | `0x48` | 1 | uses "`COTWUmpireAudio`" | string in the body |
| `0x700189ae98` | `0x58` | 1 | uses "`COTWUniScorer`" | string in the body |
| `0x700189afb0` | `0x18` | 1 | uses "`TrainAudio`" | string in the body |
| `0x700189b2f8` | `0x5c` | 1 | uses "`TrainPXP`" | string in the body |
| `0x700189b3a0` | `0x144` | 0 | uses "`[MODE: TRAINING]` " | string in the body |
| `0x700189b918` | `0xc0` | 0 | uses "`Audio\PXP.MRK`" | string in the body |
| `0x700189bbf8` | `0x48` | 1 | uses "`TrainCrowdSound`" | string in the body |
| `0x700189bc88` | `0x18` | 0 | uses "`Crowd_Stream_CC`" | string in the body |
| `0x700189bdb0` | `0x5c` | 1 | uses "`TrainMusic`" | string in the body |
| `0x700189bed0` | `0x5c` | 0 | uses "`RTTS Stadium Tour`" | string in the body |
| `0x700189c1d4` | `0xe0` | 1 | uses "`RTTS Stadium Tour`" | string in the body |
| `0x700189c2b4` | `0x14` | 1 | guards on byte `+0xe`, tail `f_70003d2ca4` (PA Music Boost) | body read (batch 214) |
| `0x700189c2c8` | `0x58` | 1 | uses "`TrainUniScorer`" | string in the body |
| `0x700189d4bc` | `0x2ac` | 0 | uses "`TRAIN_STATE_BATTER_UP: state = PLAYERS_SETUP`" | string in the body |
| `0x700189d768` | `0x1c` | 0 | uses "`TRAIN_STATE_BATTER_UP: state = IN_PITCH`" | string in the body |
| `0x700189d7c0` | `0x230` | 0 | uses "`TRAIN_STATE_BATTER_UP: state = LAUNCH_PITCH`" | string in the body |
| `0x700189d9f0` | `0x14c` | 1 | uses "`TRAIN_STATE_BATTER_UP: state = SELECT_PITCH`" | string in the body |
| `0x700189db98` | 0xc | 0 | uses "`TRAIN_STATE_BATTER_UP`" | string in the body |
| `0x700189e5bc` | 0xc | 0 | uses "`TRAIN_STATE_EVALUATION`" | string in the body |
| `0x700189e758` | `0x2a0` | 0 | uses "`TRAIN_STATE_IN_PLAY: state = POST_PITCH`" | string in the body |
| `0x700189eb5c` | `0x308` | 0 | uses "`TRAIN_STATE_IN_PLAY: state = POST_PITCH`" | string in the body |
| `0x700189f13c` | `0x1b8` | 1 | uses "`TRAIN_STATE_IN_PLAY: state = PRESENTATION`" | string in the body |
| `0x700189fb34` | 0xc | 0 | uses "`TRAIN_STATE_IN_PLAY`" | string in the body |
| `0x70018a076c` | 0xc | 0 | uses "`TRAIN_STATE_INTRO`" | string in the body |
| `0x70018a0c1c` | `0x14` | 0 | uses "`TRAIN_STATE_PAUSED`" | string in the body |
| `0x70018a1afc` | `0x44` | 1 | uses "`UNinited`" | string in the body |
| `0x70018a2ae0` | `0x6d4` | 1 | uses "`AnimAnimation::Load() ERROR Could not locate node %s` " | string in the body |
| `0x70018a3700` | `0x1a0` | 15 | uses "`AssetBinder`" | string in the body |
| `0x70018a3920` | `0x2c0` | 15 | uses "`AssetBinder`" | string in the body |
| `0x70018a4630` | `0x60` | 0 | uses "`AssetBinders`" | string in the body |
| `0x70018a46a0` | `0xa8` | 1 | uses "`psleeve_UA-color`" | string in the body |
| `0x70018a4830` | `0x1f20` | 1 | uses "`nch runner, double switch, or a bad roster.` " | string in the body |
| `0x70018a9580` | `0x108` | 1 | uses "`User`" | string in the body |
| `0x70018aa09c` | `0x2b4` | 1 | uses "`devkitListenPort`" | string in the body |
| `0x70018aa7d0` | `0xb0` | 1 | uses "`~HalyardClient`" | string in the body |
| `0x70018aaaac` | `0x38` | 0 | uses "`~HalyardClient`" | string in the body |
| `0x70018aaae4` | `0x3c` | 1 | uses "`~HalyardClient`" | string in the body |
| `0x70018aab20` | `0xb0` | 1 | uses "`~HalyardClient`" | string in the body |
| `0x70018aadfc` | `0x38` | 0 | uses "`~HalyardClient`" | string in the body |
| `0x70018aae34` | `0x38` | 1 | uses "`~HalyardClient`" | string in the body |
| `0x70018abc18` | `0x24` | 0 | destroys the `HalyardClient` object, then frees it | body read (batch 214) |
| `0x70018ac440` | `0x1e0` | 1 | uses "`DbInterface_GetDatabaseName`" | string in the body |
| `0x70018ac660` | `0x220` | 1 | uses "`halyardRequestId`" | string in the body |
| `0x70018acbd0` | `0x240` | 3 | socket shutdown path: frees buffers, calls `f_7001879a3c` | body read (batch 214) |
| `0x70018acff0` | `0x530` | 3 | uses "`halyardVersionNumber`" | string in the body |
| `0x70018ad520` | `0x36c` | 3 | uses "`ProcessResponseAndDispatch`" | string in the body |
| `0x70018b26a4` | `0x140` | 2 | builds a halyard::`XmlRequestResult` and dispatches it | body read (batch 214) |
| `0x70018b27e4` | `0x1c4` | 1 | constructs halyard::`XmlRequestResult`, notifies `f_7000600fbc` | body read (batch 214) |
| `0x70018b2df0` | `0x90` | 6 | uses "`halyard::XmlRequestResult`" | string in the body |
| `0x70018b2f80` | `0x50` | 0 | uses "`PcShellCommandClientExecuteCommand`" | string in the body |
| `0x70018b34e0` | `0x90` | 0 | uses "`Flux::FileHistoryDialog`" | string in the body |
| `0x70018b3570` | `0xf4` | 0 | uses "`Flux::FileHistoryDialog`" | string in the body |
| `0x70018b3890` | `0x80` | 0 | uses "`~HalyardClient`" | string in the body |
| `0x70018b3cf0` | `0x38` | 0 | uses "`~HalyardClient`" | string in the body |
| `0x70018b3d28` | `0x38` | 1 | uses "`~HalyardClient`" | string in the body |
| `0x70018b3ef4` | `0x260` | 1 | uses "`Unset`" | string in the body |
| `0x70018b4258` | `0x28` | 0 | uses "`Enabled`" | string in the body |
| `0x70018b42e8` | `0x268` | 1 | uses "`Unset`" | string in the body |
| `0x70018b4550` | `0x250` | 1 | sends getDevkitFileServingDirectoryRequest through the client | body read (batch 214) |
| `0x70018b5800` | `0x30` | 0 | uses "`Enabled`" | string in the body |
| `0x70018b5eb4` | `0x48` | 0 | forwards to `ProcessResponseAndDispatch` with the `+0x8` record | body read (batch 214) |
| `0x70018b5efc` | `0x48` | 0 | forwards to `ProcessResponseAndDispatch` after `f_70018a96f0` | body read (batch 214) |
| `0x70018b6730` | `0x158` | 1 | uses "`databaseCommands`" | string in the body |
| `0x70018b70a0` | `0x1a0` | 1 | uses "`setupPerforceCommandInstance`" | string in the body |
| `0x70018b76b0` | `0x50` | 2 | uses "`Global Heap Size: %ld  Free: %ld` " | string in the body |
| `0x70018b7700` | `0x3d0` | 1 | uses "`Saving data section to hard disk (takes a few seconds)`" | string in the body |
| `0x70018b7ad0` | `0x134` | 1 | uses "`LRUCache`" | string in the body |
| `0x70018b7cf0` | `0x36c` | 1 | uses "`CACHE_%08X`" | string in the body |
| `0x70018b805c` | `0xc4` | 1 | builds a cache path `%s`/CACHE_%08X through `f_70018b8120` | body read (batch 215) |
| `0x70018b8120` | `0x1c0` | 1 | uses "`%s/CACHE_%08X`" | string in the body |
| `0x70018b82e0` | `0x1a0` | 1 | uses "`%s/CACHE_%08X`" | string in the body |
| `0x70018b8590` | `0x280` | 1 | uses "`%s/%s`" | string in the body |
| `0x70018b8810` | `0x1f4` | 2 | uses "`%s/CACHE_%08X`" | string in the body |
| `0x70018b9ea0` | `0x168` | 2 | uses "`rbFS`" | string in the body |
| `0x70018ba2e4` | `0x5c` | 4 | lazily loads first/last name lists at `+0x3d0`, logging open failures | body read (batch 215) |
| `0x70018ba340` | `0x4b0` | 1 | uses "`Problem opening first name list %s.` " | string in the body |
| `0x70018ba7f0` | `0x490` | 1 | uses "`Problem opening last name list %s.` " | string in the body |
| `0x70018bb24c` | `0xe4` | 0 | registers two Method_Broadcaster handlers from fields `+0x190` and `+0x198` | body read (batch 215) |
| `0x70018bb330` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70018bb540` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70018bbe38` | `0x90` | 0 | uses "`halyard::PerforceFile`" | string in the body |
| `0x70018bbec8` | `0xf4` | 0 | uses "`halyard::PerforceFile`" | string in the body |
| `0x70018bd4e4` | `0xf0` | 0 | dispatches Method_Broadcaster handlers from fields `+0x108` and `+0x1c0` | body read (batch 215) |
| `0x70018bd680` | `0x32c` | 0 | uses "`OnChangelistCreated`" | string in the body |
| `0x70018bd9ac` | `0x184` | 1 | looks up an unordered_map key through `f_70018bdb30` | body read (batch 215) |
| `0x70018bdb30` | `0x48c` | 2 | uses "`unordered_map::at: key not found`" | string in the body |
| `0x70018be000` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70018be580` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70018be814` | `0x90` | 0 | uses "`halyard::PerforceChangelist`" | string in the body |
| `0x70018be8a4` | `0xf4` | 0 | uses "`halyard::PerforceChangelist`" | string in the body |
| `0x70018bede4` | `0x1c` | 1 | uses "`vector`" | string in the body |
| `0x70018bf9f8` | `0x78` | 1 | builds a setRelativePathDirectoryRequest from the string at `+0x248` | body read (batch 215) |
| `0x70018bfa70` | `0x220` | 1 | uses "`setRelativePathDirectoryRequest`" | string in the body |
| `0x70018bfc90` | `0x450` | 1 | uses "`targetChangelist`" | string in the body |

</details>
<details>
<summary><code>0x70018c0000</code> to <code>0x70018fffff</code> · 53 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70018c00e0` | `0x2d0` | 1 | uses "`getDevkitFileServingDirectoryRequest`" | string in the body |
| `0x70018c03b0` | `0x3e0` | 0 | uses "`otificationForOutputEPNS_2os11SystemEventE`" | string in the body |
| `0x70018c1020` | `0x300` | 0 | uses "`PerforceInterface_GetChangelistsInCurrentWorkspace`" | string in the body |
| `0x70018c1360` | `0x1e0` | 454 | per-thread float value: `GetCurrentThread` plus `f_70012b3530`, FMA math | body read (batch 215) |
| `0x70018c4760` | `0xd0` | 0 | uses "`-*-*-*-Sitch Tree Param values-*-*-*-`" | string in the body |
| `0x70018c62e0` | `0x3f0` | 2 | opens a file in rbFS mode through `f_70018c66d0` and reads it | body read (batch 215) |
| `0x70018c66d0` | `0x1f0` | 4 | uses "`rbFS`" | string in the body |
| `0x70018c7860` | `0xa8` | 0 | strtok_r | exported symbol |
| `0x70018c7908` | `0xec` | 1 | creates the socket with `f_70018798f8` and builds its name string | body read (batch 215) |
| `0x70018c7c34` | `0x4b4` | 1 | uses "`attempted to make duplicate UDP connection:` " | string in the body |
| `0x70018c9100` | `0xe0` | 3 | expands the string buffer through `f_70013df4e0` and `f_70013df800` | body read (batch 215) |
| `0x70018c91e0` | `0x140` | 7 | lazy static init guarded by `__cxa_guard_acquire`, builds via `f_70018c9100` | body read (batch 215) |
| `0x70018c96c0` | `0x3a0` | 4 | uses "`wish to continue?`" | string in the body |
| `0x70018cb510` | `0x1a0` | 3 | uses "`((\+/-)?[[:digit:]]+)(\.(([[:digit:]]+)?))?`" | string in the body |
| `0x70018cc224` | `0x1c` | 2 | uses "`vector`" | string in the body |
| `0x70018cc314` | `0x2c` | 2 | under lock adds the player's `+0x408` object to `VoiceChat` | body read (batch 216) |
| `0x70018cc340` | `0x1e8` | 1 | uses "`VoiceChat::Manager::AddMember called for %u : %s` " | string in the body |
| `0x70018cc528` | `0x94` | 3 | uses "`VoiceChat::Manager::RemoveMember called for %u` " | string in the body |
| `0x70018ce154` | `0x2c8` | 1 | constructs headset object (vtable `+0x358`) and spawns Headset Thread | body read (batch 216) |
| `0x70018ce658` | `0x1a0` | 1 | Member::`OnHeadsetUpdated`: vcall then recompute encoder state, tail `f_7001539cc0` | body read (batch 216) |
| `0x70018ce7f8` | `0x114` | 2 | uses "`Member::OnHeadsetUpdated: Local: updated mixer` " | string in the body |
| `0x70018cf6e0` | `0x1d0` | 0 | uses "`Member::OnPrivacyBatchComplete : chat not restricted with user %llu` " | string in the body |
| `0x70018cfaa8` | `0xa0` | 1 | uses "`Headset Thread`" | string in the body |
| `0x70018cfbdc` | 0xc | 3 | tail `nn::audio::GetAudioOutChannelCount` on `+0x150` | body read (batch 216) |
| `0x70018cfbe8` | 0xc | 3 | tail `nn::audio::GetAudioOutSampleRate` on `+0x150` | body read (batch 216) |
| `0x70018cfc1c` | `0x68` | 0 | audio-out teardown: checks `+0x1e`, `StopAudioOut`, tail `f_7001538054` | body read (batch 216) |
| `0x70018cfc84` | `0x8c` | 0 | deleting audio-out destructor: `StopAudioOut`, sets `+0x18`=1, frees | body read (batch 216) |
| `0x70018cfd10` | `0x18c` | 0 | uses "`DeviceOut`" | string in the body |
| `0x70018cfe9c` | `0x70` | 3 | closes audout and releases buffer via `GetAudioOutBufferDataPointer` | body read (batch 216) |
| `0x70018cff0c` | `0x1d4` | 1 | opens audio out: `InitializeAudioOutParameter`, `OpenAudioOut`, sleep, query format | body read (batch 216) |
| `0x70018d00e0` | `0x1a8` | 1 | audio-out pump: sleeps 0x2710us, takes released buffers | body read (batch 216) |
| `0x70018d0288` | `0xb8` | 1 | uses "`Microphone Thread`" | string in the body |
| `0x70018d03e0` | `0x28` | 3 | returns max(1, `GetAudioInChannelCount`()) on the audin object | body read (batch 216) |
| `0x70018d0408` | `0x2c` | 5 | returns `GetAudioInSampleRate`() defaulting to `0x1f40` | body read (batch 216) |
| `0x70018d0434` | `0x44` | 1 | maps `GetAudioInSampleFormat`() to an internal format, default 2 | body read (batch 216) |
| `0x70018d0478` | `0x40` | 2 | computes the audin frame count from `GetAudioInSampleRate`, default `0x50` | body read (batch 216) |
| `0x70018d0550` | `0x74` | 0 | audio-in teardown: `StopAudioIn`, closes, tail `f_7001538054` | body read (batch 216) |
| `0x70018d05c4` | `0x8c` | 0 | deleting audio-in destructor: `StopAudioIn` then frees the object | body read (batch 216) |
| `0x70018d0650` | `0x18c` | 0 | audio-in state machine: `ListAudioIns`, open, `StartAudioIn`, store state | body read (batch 216) |
| `0x70018d07dc` | `0x80` | 3 | closes audin at `+0x1078` and releases buffer at `+0x11e8` | body read (batch 216) |
| `0x70018d085c` | `0x244` | 1 | opens default audin: `InitializeAudioInParameter`, `OpenDefaultAudioIn`, query rate/format | body read (batch 216) |
| `0x70018d0aa0` | `0x134` | 1 | audin pump: sleeps, gets released input buffer, appends for capture | body read (batch 216) |
| `0x70018d0e00` | `0x84` | 1 | Microphone Thread body: zeroes `0x100c` buffer, inits libfvad | body read (batch 216) |
| `0x70018d1404` | `0x9c` | 1 | starts Microphone Thread and sizes the capture buffer | body read (batch 216) |
| `0x70018d16b8` | `0x6c` | 1 | uses "`LocalTalker::Update: updated enc` " | string in the body |
| `0x70018d1ac0` | `0x54` | 1 | uses "`RemoteTalker::OnHeadsetUpdated: updated dec` " | string in the body |
| `0x70018d1f60` | `0x70` | 1 | libfvad code | strings name the library |
| `0x70018d1fd0` | `0x70` | 1 | libfvad code | strings name the library |
| `0x70018d2040` | `0xa0` | 1 | libfvad code | strings name the library |
| `0x70018d20e0` | `0xb0` | 1 | libfvad code | strings name the library |
| `0x70018d35e0` | `0x820` | 1 | libfvad code | strings name the library |
| `0x70018d3e00` | `0x150` | 1 | libfvad code | strings name the library |
| `0x70018d42a0` | `0x380` | 1 | libfvad code | strings name the library |

</details>
<details>
<summary><code>0x7001900000</code> to <code>0x700193ffff</code> · 76 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70019119ac` | `0x124` | 1 | replaces a string: allocates strlen+1, copies, frees | body read (batch 217) |
| `0x7001911bb0` | `0x30` | 1 | prints the string at `+0x852` then tails into a dump | body read (batch 217) |
| `0x7001911be0` | `0x10c` | 1 | uses "`Free Entries:`" | string in the body |
| `0x7001911d04` | `0xd8` | 3 | grows a string buffer when capacity is too small | body read (batch 217) |
| `0x7001911df4` | `0x40` | 2 | frees the string when it is not inline | body read (batch 217) |
| `0x7001911ee0` | `0x90` | 0 | uses "`OldDagNode`" | string in the body |
| `0x7001911f70` | `0xf4` | 0 | uses "`OldDagNode`" | string in the body |
| `0x7001913390` | `0x4c8` | 2 | uses "`Item_Highlight_Off`" | string in the body |
| `0x7001913858` | `0xfc` | 2 | builds a heap copy of a string then calls a helper | body read (batch 217) |
| `0x7001913954` | `0x37c` | 2 | rebuilds an asset, consulting the `ForceRebuild` helper | body read (batch 217) |
| `0x7001913cd0` | `0x720` | 15 | uses "`ForceRebuild`" | string in the body |
| `0x7001914f50` | `0x370` | 1 | uses "`environmentinfo.json`" | string in the body |
| `0x70019152c0` | `0x240` | 1 | uses "`OutfieldWall`" | string in the body |
| `0x7001915500` | `0x910` | 4 | uses "`OutfieldWall`" | string in the body |
| `0x7001915fb0` | `0x2f0` | 1 | uses "`Count`" | string in the body |
| `0x70019162a0` | `0x2f8` | 1 | uses "`Count`" | string in the body |
| `0x7001917280` | `0x8d4` | 0 | loads stadium environments by index using env_%lu paths | body read (batch 217) |
| `0x7001917b54` | `0x29c` | 1 | uses "`CROSS/CreateAStadium/Environments/env_%lu.dat`" | string in the body |
| `0x7001917df0` | `0x390` | 2 | uses "`Schutt_Sports_BaseOcclusion`" | string in the body |
| `0x7001918180` | `0x2e0` | 1 | uses "`CROSS/CreateAStadium/Environments/env_%lu.json`" | string in the body |
| `0x7001918460` | `0x368` | 1 | uses "`CROSS/CreateAStadium/FieldWalls/fwt_%lu.json`" | string in the body |
| `0x7001918c20` | `0x1cc0` | 2 | uses "WarningTrackgrassshadow" | string in the body |
| `0x700191f170` | `0xae0` | 1 | uses "`snapshot`" | string in the body |
| `0x700191fc50` | `0xb90` | 1 | uses "`SetInterface::RenderCubemap`" | string in the body |
| `0x7001920df0` | `0x1890` | 1 | libfvad code | strings name the library |
| `0x7001925670` | `0x6e4` | 1 | uses "`Item_Highlight_Off`" | string in the body |
| `0x70019266d0` | `0x350` | 5 | uses "`phshell`" | string in the body |
| `0x7001927250` | `0x1e4` | 1 | uses "`<empty>`" | string in the body |
| `0x7001927b6c` | `0x314` | 1 | parses env_%lu asset path with strrchr and strncpy | body read (batch 218) |
| `0x7001927e80` | `0xcf0` | 1 | libwebp code | strings name the library |
| `0x700192a500` | `0x340` | 1 | computes vertex angle with acosf, rebuilds prop shape | body read (batch 218) |
| `0x700192b0c8` | `0x18` | 4 | uses "`vector`" | string in the body |
| `0x700192b514` | `0x14` | 3 | uses "`vector`" | string in the body |
| `0x700192b528` | `0x18` | 4 | uses "`vector`" | string in the body |
| `0x700192b9c0` | `0x14` | 4 | uses "`vector`" | string in the body |
| `0x700192bbe0` | `0x1c0` | 2 | nlohmann JSON code | strings name the library |
| `0x700192bf10` | `0xe0` | 1 | nlohmann JSON code | strings name the library |
| `0x700192bff0` | `0x20` | 13 | uses "`vector`" | string in the body |
| `0x700192c010` | `0x1c0` | 1 | nlohmann JSON code | strings name the library |
| `0x700192c340` | `0xe0` | 1 | nlohmann JSON code | strings name the library |
| `0x700192c420` | `0x20` | 2 | uses "`vector`" | string in the body |
| `0x700192c440` | `0x1c0` | 1 | nlohmann JSON code | strings name the library |
| `0x700192c770` | `0xe0` | 1 | nlohmann JSON code | strings name the library |
| `0x700192c990` | `0x110` | 1 | compares strings with memcmp, honouring tag bit at `+0x0` | body read (batch 218) |
| `0x700192caa0` | `0x3a0` | 2 | allocates hash table buckets sized by `std::__next_prime` | body read (batch 218) |
| `0x700192d4a0` | `0x3b0` | 1 | allocates hash table with prime bucket count, calls `f_7000eb6e10` | body read (batch 218) |
| `0x700192daf0` | `0x3b0` | 1 | allocates prime-sized hash table then initialises nodes | body read (batch 218) |
| `0x700192e100` | `0x14` | 4 | uses "`vector`" | string in the body |
| `0x700192e114` | `0x1c` | 4 | uses "`vector`" | string in the body |
| `0x700192e334` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x700192e4bc` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x700192e4d0` | `0x1d0` | 2 | nlohmann JSON code | strings name the library |
| `0x700192ea10` | `0x1c0` | 1 | nlohmann JSON code | strings name the library |
| `0x700192ebd0` | `0x3a0` | 2 | hash table init using prime bucket count, nodes via `f_700192ef70` | body read (batch 218) |
| `0x700192f1d0` | `0x20` | 2 | uses "`vector`" | string in the body |
| `0x700192f450` | `0x180` | 2 | compares keys with memcmp over list at `+0xd08` | body read (batch 218) |
| `0x700192f5d0` | `0x20` | 5 | uses "`vector`" | string in the body |
| `0x70019315b0` | `0x4d0` | 2 | case-insensitive name match comparing property tag at `+0x150` | body read (batch 218) |
| `0x7001931a80` | `0x5d0` | 3 | scans prop list at `+0x900` matching names with strcasecmp | body read (batch 218) |
| `0x7001932050` | `0x4c0` | 1 | matches one of five name slots using strcasecmp | body read (batch 218) |
| `0x70019328b4` | `0x1c` | 1 | uses "`vector`" | string in the body |
| `0x7001932a30` | `0x150` | 1 | uses "`chalkline`" | string in the body |
| `0x7001932e00` | `0x19c` | 1 | uses "`AAChalkines`" | string in the body |
| `0x7001932fa4` | `0x3e8` | 1 | uses "`SDFChalkline`" | string in the body |
| `0x700193338c` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x7001934dd0` | `0x1a0` | 1 | uses "`WallType`" | string in the body |
| `0x7001934f70` | `0x1a0` | 1 | uses "`WallType`" | string in the body |
| `0x7001935110` | `0x190` | 1 | uses "`DetailPieces`" | string in the body |
| `0x70019352a0` | `0x130` | 1 | uses "`DetailPieces`" | string in the body |
| `0x7001935520` | `0x830` | 1 | uses "`phshell`" | string in the body |
| `0x7001935f00` | `0x300` | 2 | uses "`Count`" | string in the body |
| `0x7001936590` | `0x684` | 1 | clamps input to 1.0, computes acosf angle, forwards | body read (batch 218) |
| `0x7001936c14` | `0x13c` | 1 | computes angle from floats at `+0x9e0` using acosf | body read (batch 218) |
| `0x7001936d50` | `0x7e0` | 1 | uses "`Wall_Surface`" | string in the body |
| `0x7001937530` | `0x1680` | 1 | builds wall-surface geometry: memset buffers, acosf, `f_7001936c14` | body read (batch 218) |
| `0x700193aa70` | `0x1f0` | 2 | one-time init under `__cxa_guard_acquire` copying static table | body read (batch 218) |

</details>
<details>
<summary><code>0x7001940000</code> to <code>0x700197ffff</code> · 94 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7001940890` | `0x20` | 2 | uses "`vector`" | string in the body |
| `0x7001940ec4` | `0x1c` | 3 | uses "`vector`" | string in the body |
| `0x7001941298` | `0x18` | 8 | uses "`vector`" | string in the body |
| `0x70019414b8` | `0x18` | 3 | uses "`vector`" | string in the body |
| `0x70019414d0` | `0x1d0` | 1 | nlohmann JSON code | strings name the library |
| `0x7001941a30` | `0x1a0` | 1 | nlohmann JSON code | strings name the library |
| `0x7001941bd0` | `0x20` | 6 | uses "`vector`" | string in the body |
| `0x7001941e44` | `0xec` | 2 | nlohmann JSON code | strings name the library |
| `0x7001941f30` | `0x1c0` | 1 | nlohmann JSON code | strings name the library |
| `0x7001942260` | `0xe0` | 1 | nlohmann JSON code | strings name the library |
| `0x7001942340` | `0x1f0` | 2 | nlohmann JSON code | strings name the library |
| `0x7001944220` | `0x1f0` | 1 | nlohmann JSON code | strings name the library |
| `0x7001944590` | `0x1f0` | 4 | nlohmann JSON code | strings name the library |
| `0x70019448f4` | `0x1c` | 1 | uses "`vector`" | string in the body |
| `0x7001944940` | `0x940` | 1 | uses "`$(PLATFORM)/stadiums/common/Fireworks_Spark`" | string in the body |
| `0x7001946094` | `0x2ac` | 1 | uses "`FireworksMemPool`" | string in the body |
| `0x7001946340` | `0x57c` | 2 | uses "`phfx`" | string in the body |
| `0x7001946910` | `0x5e0` | 1 | uses "`ce not supported`" | string in the body |
| `0x7001946ef0` | `0x3fc` | 1 | `SCREAM` audio code | strings name the library |
| `0x70019472ec` | `0x384` | 1 | uses "`Core %s is available, shooting it off...` " | string in the body |
| `0x7001947670` | `0x7b8` | 1 | uses "	`CoreUpdate-> %s. state: %s  Age: %f out of %f,`" | string in the body |
| `0x7001947e28` | `0x198` | 1 | uses "	`Core %s shooting off. TimeOfDeatH:%f` " | string in the body |
| `0x7001947fc0` | `0x9f8` | 1 | uses "`<empty>`" | string in the body |
| `0x7001949820` | 0xc | 0 | uses "`FireworksPoolClient`" | string in the body |
| `0x700194a190` | `0x498` | 1 | uses "`$(SHADERS)/bank_standard/flagcompute`" | string in the body |
| `0x700194a628` | `0xc08` | 1 | uses "`<empty>`" | string in the body |
| `0x700194b7a0` | `0x1cc` | 1 | uses "`g4flag`" | string in the body |
| `0x700194c978` | `0x604` | 3 | uses "`FlagVertsBuf[0]`" | string in the body |
| `0x700194d210` | `0x418` | 1 | uses "`FlagConstrainedBuf`" | string in the body |
| `0x700194d870` | `0x124` | 1 | computes sinf/cosf rotation and writes 16-bit at `+0x308` | body read (batch 218) |
| `0x700194d994` | `0x304` | 1 | uses "`Null`" | string in the body |
| `0x700194dd54` | `0x90` | 0 | uses "`FlagMgr`" | string in the body |
| `0x700194dde4` | `0xf4` | 0 | uses "`FlagMgr`" | string in the body |
| `0x700194e100` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x700194e2c0` | `0x3a0` | 1 | allocates hash table with prime bucket count, nodes `f_700194e660` | body read (batch 218) |
| `0x700194f4c0` | `0x62c` | 1 | uses "`MarchingCubes_Downsample`" | string in the body |
| `0x700194fcb4` | 0xc | 0 | uses "`FluidRenderObject`" | string in the body |
| `0x7001950f3c` | `0x174` | 2 | uses "`CrowdTextureResources`" | string in the body |
| `0x70019510b0` | `0x9a0` | 3 | uses "`CrowdTextureResources`" | string in the body |
| `0x7001953170` | `0xcf0` | 1 | uses "`<Unknown>`" | string in the body |
| `0x7001954310` | `0x870` | 4 | uses "`Crowd: using deprecated bIsLoadingTextures code path`" | string in the body |
| `0x7001954d30` | `0x500` | 1 | uses "`<empty>`" | string in the body |
| `0x7001955a30` | `0x264` | 1 | one-time (`__cxa_guard`) setup of the AX_COLLEGE_CSUF table | body read (batch 219) |
| `0x7001955c94` | `0x328` | 2 | uses "`$(PLATFORM)/Stadiums`" | string in the body |
| `0x7001955fbc` | `0x170` | 1 | uses "`$(PLATFORM)/Stadiums`" | string in the body |
| `0x700195612c` | `0x424` | 2 | uses "`$(SHADERS)/Bank_Standard/CrowdShader`" | string in the body |
| `0x7001957ab0` | `0x110` | 2 | uses "`None/Vendor/Scout/Judge`" | string in the body |
| `0x7001957bc0` | `0x8b0` | 2 | uses "`Group`" | string in the body |
| `0x7001958590` | `0x6a0` | 2 | uses "`ColorMapOccurrenceWeightList`" | string in the body |
| `0x70019593e0` | `0x10b0` | 1 | uses "`Adult/Youth`" | string in the body |
| `0x700195a590` | `0x3b0` | 2 | uses "`%s-%s`" | string in the body |
| `0x700195ab90` | `0x110` | 1 | formats /`%s`/%sShape%c and `%s`-`%s` keys for the group at `+0x250` | body read (batch 219) |
| `0x700195aca0` | `0x2a0` | 1 | uses "`excludeFromGenericGameplay`" | string in the body |
| `0x700195b020` | `0xe0` | 1 | uses "`Head`" | string in the body |
| `0x700195b100` | `0x320` | 1 | uses "`HeadBucketEntry`" | string in the body |
| `0x700195b420` | `0xe0` | 2 | stores a head-bucket entry at `+0x8` unless excludeFromGenericGameplay blocks it | body read (batch 219) |
| `0x700195b6a0` | `0x590` | 1 | uses "`not parse segment header`" | string in the body |
| `0x700195beb0` | `0x250` | 1 | uses "`$(PLATFORM)/Stadiums`" | string in the body |
| `0x700195c100` | `0x30c` | 1 | uses "`BLENDINDICES`" | string in the body |
| `0x700195c45c` | `0x724` | 1 | uses "`Adult/Youth`" | string in the body |
| `0x700195cb80` | `0x22c` | 2 | uses "`CrowdMetaData`" | string in the body |
| `0x700195cdac` | `0x18c` | 3 | uses "`Cross/Stadiums`" | string in the body |
| `0x700195cf38` | `0x334` | 2 | uses "`$(PLATFORM)\STADIUMS\COMMON\CROWD\HEADS\%s`" | string in the body |
| `0x700195d55c` | `0x480` | 3 | uses "`Modern`" | string in the body |
| `0x700195d9dc` | `0x22c` | 1 | builds the crowd model set with `CrowdShader` in the graphics pool | body read (batch 219) |
| `0x700195dc08` | `0x1f8` | 1 | uses "`Crowd Common CPU Pool`" | string in the body |
| `0x700195de00` | `0x2470` | 1 | uses "ActionBuilderAttributeMaps" | string in the body |
| `0x7001960270` | `0x230` | 1 | uses "`s_pOriginalHeadSkinningStreams is null!`" | string in the body |
| `0x70019604a0` | `0xf4` | 1 | uses "`Crowd Models Graphics Pool`" | string in the body |
| `0x7001960594` | `0xec` | 1 | uses "`Crowd Common GPU Pool`" | string in the body |
| `0x7001960680` | `0xd10` | 1 | uses "`HeadBucketsList`" | string in the body |
| `0x7001961470` | `0xbb0` | 1 | uses "`AffectedMetaDataEntry`" | string in the body |
| `0x7001962870` | `0x70c` | 1 | libwebp decode helper: allocates row buffers and runs four webp routines | body read (batch 219) |
| `0x70019630b0` | `0x1210` | 1 | uses "`CrowdVertexBuffer`" | string in the body |
| `0x70019642c0` | `0x3d0` | 1 | uses "`%s/DefaultChair`" | string in the body |
| `0x7001964690` | `0x617c` | 1 | uses "`Param_Chan9FeedbackInvertPhase`" | string in the body |
| `0x700196b960` | `0x320` | 1 | builds a /`%s`/%sShape%c key and looks it up | body read (batch 219) |
| `0x700196bdc0` | `0x6e0` | 1 | uses "`unordered_map::at: key not found`" | string in the body |
| `0x700196da0c` | `0x764` | 1 | uses "`Null`" | string in the body |
| `0x700196ed14` | `0xe8` | 1 | wraps the crowd shadow pass: builds `CrowdShadowTex`, runs two passes | body read (batch 219) |
| `0x700196ee60` | `0xaf0` | 2 | uses "`CrowdShadowTex_%d`" | string in the body |
| `0x7001970780` | `0x68c` | 2 | uses "`Found curve with %d knots` " | string in the body |
| `0x7001970e0c` | `0x114` | 2 | uses "`<empty>`" | string in the body |
| `0x700197181c` | `0x9c` | 1 | uses "`PS3Crowd::m_spriteRenderTargetCamera`" | string in the body |
| `0x7001971f10` | `0x1630` | 1 | uses "`ShaderSpritesBuffer`" | string in the body |
| `0x7001973540` | `0x8c0` | 1 | uses "`<empty>`" | string in the body |
| `0x7001974150` | `0x1c0` | 1 | uses "`CrowdSprites_Colorbuffer`" | string in the body |
| `0x70019746a0` | `0x184` | 2 | appends a `CrowdShadowCam` record to the vector | body read (batch 219) |
| `0x7001974824` | `0x234` | 2 | uses "`CrowdShadowCam_%d`" | string in the body |
| `0x7001974a58` | `0x218` | 1 | uses `"Presentation_Skinned_CreateShadowMap"` | string in the body |
| `0x7001975c70` | `0x1e8` | 1 | uses "`CrowdNormalMap`" | string in the body |
| `0x7001975f90` | `0x780` | 1 | uses "`<empty>`" | string in the body |
| `0x700197d7ac` | `0x134` | 2 | locks/unlocks the mutex at `+0x1240` via `nn::os` thread calls | body read (batch 219) |
| `0x700197ee30` | `0x128` | 2 | uses "`Found curve with %d knots` " | string in the body |

</details>
<details>
<summary><code>0x7001980000</code> to <code>0x70019bffff</code> · 77 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70019812e0` | `0x1f0` | 1 | uses "`unordered_map::at: key not found`" | string in the body |
| `0x70019814d0` | `0x1f0` | 2 | uses "`StandUpToCancer`" | string in the body |
| `0x70019816c0` | `0x540` | 1 | uses "`AX_COLLEGE_CSUF`" | string in the body |
| `0x7001981f24` | `0x1ec` | 4 | formats the object into a string stream (ostream plus stringbuf) | body read (batch 219) |
| `0x70019824dc` | `0x2c8` | 1 | queries the stadium object and loads its data via `f_7001955c94` | body read (batch 219) |
| `0x7001982b40` | `0x1c0` | 1 | uses "`texturePath`" | string in the body |
| `0x7001982f30` | `0x4b0` | 1 | inserts a texture path into the hash map, sizing with `__next_prime` | body read (batch 219) |
| `0x70019865f0` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x7001986604` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x7001986618` | `0x14` | 5 | uses "`vector`" | string in the body |
| `0x700198790c` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x7001988c28` | `0x18` | 3 | uses "`vector`" | string in the body |
| `0x7001988fa4` | `0x1c` | 1 | uses "`vector`" | string in the body |
| `0x70019898e8` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x700198a3d0` | `0x20` | 2 | uses "`vector`" | string in the body |
| `0x700198a630` | `0x20` | 1 | uses "`vector`" | string in the body |
| `0x700198acd0` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x700198ace4` | `0x14` | 3 | uses "`vector`" | string in the body |
| `0x700198acf8` | `0x14` | 3 | uses "`vector`" | string in the body |
| `0x700198c100` | `0x20` | 4 | uses "`vector`" | string in the body |
| `0x700198d2f0` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x700198d304` | `0x14` | 4 | uses "`vector`" | string in the body |
| `0x700198d318` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x700198d32c` | `0x14` | 3 | uses "`vector`" | string in the body |
| `0x700198d5c8` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x700198d5dc` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x700198d754` | `0x1c` | 2 | uses "`vector`" | string in the body |
| `0x700198fc88` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x700198fc9c` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x700198fcb0` | `0x20` | 2 | uses "`vector`" | string in the body |
| `0x7001990514` | `0x1c` | 1 | uses "`vector`" | string in the body |
| `0x700199081c` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x7001990b1c` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x7001991370` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x7001991384` | `0x1c` | 2 | uses "`vector`" | string in the body |
| `0x7001994c18` | `0x18` | 3 | uses "`vector`" | string in the body |
| `0x7001997374` | `0x1c` | 1 | uses "`vector`" | string in the body |
| `0x7001999970` | `0x20` | 2 | uses "`vector`" | string in the body |
| `0x700199b3ec` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x700199b400` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x700199b9a8` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x700199ce38` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x700199fe50` | `0x20` | 1 | uses "`vector`" | string in the body |
| `0x700199ffbc` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x70019a0328` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x70019a0918` | `0x18` | 1 | uses "`vector`" | string in the body |
| `0x70019a0b48` | `0x18` | 1 | uses "`vector`" | string in the body |
| `0x70019a0d10` | `0x20` | 1 | uses "`vector`" | string in the body |
| `0x70019a2250` | `0x20` | 1 | uses "`vector`" | string in the body |
| `0x70019a8040` | `0xc80` | 1 | uses "`<Unknown>`" | string in the body |
| `0x70019a9250` | `0x280` | 6 | updates a transition length, calling `f_7001346e24` and `f_7001349790` | body read (batch 220) |
| `0x70019a9b90` | `0xd8` | 1 | resolves a KineCore_MT object from the `+0xd00` map, calls `f_70013ad46c` | body read (batch 220) |
| `0x70019a9d68` | `0xa8` | 1 | fetches the KineCore_MT helper from the `+0xd00` table | body read (batch 220) |
| `0x70019aba60` | `0x1050` | 1 | uses "	m_bStartsWithPropActive" | string in the body |
| `0x70019ad010` | `0x2d40` | 1 | uses "unordered_map::at: key not found" | string in the body |
| `0x70019b3f94` | `0x730` | 1 | uses "`rr28`" | string in the body |
| `0x70019b7250` | `0x2f0` | 2 | uses "`FOUND A QNAN!`" | string in the body |
| `0x70019ba278` | `0x14` | 3 | uses "`vector`" | string in the body |
| `0x70019ba28c` | `0x14` | 3 | uses "`vector`" | string in the body |
| `0x70019ba2a0` | `0x20` | 2 | uses "`vector`" | string in the body |
| `0x70019ba9a4` | `0x1c` | 1 | uses "`vector`" | string in the body |
| `0x70019babc8` | `0x18` | 1 | uses "`vector`" | string in the body |
| `0x70019baf3c` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x70019bb158` | `0x18` | 1 | uses "`vector`" | string in the body |
| `0x70019bc644` | `0x1c` | 1 | uses "`vector`" | string in the body |
| `0x70019bc7dc` | `0x14` | 1 | sets the byte at `+0xacc` then tail-calls the `GrassPattern` setup | body read (batch 221) |
| `0x70019bc7f0` | `0x258` | 1 | uses "`GrassPattern`" | string in the body |
| `0x70019bca48` | `0x1f8` | 1 | uses "`<empty>`" | string in the body |
| `0x70019bcee8` | `0x344` | 3 | uses "`$(PLATFORM)/stadiums/common/Grass/`" | string in the body |
| `0x70019bd22c` | `0x2e4` | 2 | uses "`$(PLATFORM)/stadiums/common/Grass/`" | string in the body |
| `0x70019bd510` | `0x140` | 2 | uses "`ITCHING_INT`" | string in the body |
| `0x70019bd7a4` | `0x2a0` | 1 | constructs the grass object, loads the Grass path via `f_70019bcee8` | body read (batch 221) |
| `0x70019bdc20` | `0x880` | 1 | uses "`ViewerData/grass/hex_sampling_bridson_%u_snorm16x2.bin`" | string in the body |
| `0x70019be4a0` | `0x258` | 2 | uses "`GrassPattern`" | string in the body |
| `0x70019be724` | `0x8c` | 1 | runs the msdfgen pass via `f_70019be7b0` after `f_7001824b74` | body read (batch 221) |
| `0x70019be7b0` | `0xbc0` | 1 | msdfgen code | strings name the library |
| `0x70019bfb00` | `0x504` | 1 | uses "`grass tiles generated in %.4fms` " | string in the body |

</details>
<details>
<summary><code>0x70019c0000</code> to <code>0x70019fffff</code> · 156 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70019c0b04` | `0x1c` | 1 | uses "`vector`" | string in the body |
| `0x70019c0f8c` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x70019c1384` | `0x1c` | 1 | uses "`vector`" | string in the body |
| `0x70019c1620` | `0xf0` | 1 | indexes the `StadiumExtras`.bin table at `+0x478` by id | body read (batch 221) |
| `0x70019c1710` | `0x170` | 22 | same `StadiumExtras` table read through `+0x478` with operator new[] | body read (batch 221) |
| `0x70019c1880` | `0x16c` | 1 | same table access returning the bytes at `+0xf7`/`+0xf8` | body read (batch 221) |
| `0x70019c1b88` | `0x258` | 3 | uses "`$(PLATFORM)/Stadiums/StadiumExtras.bin`" | string in the body |
| `0x70019c1de0` | `0x308` | 2 | uses "persistantIdCurrent" | string in the body |
| `0x70019c20e8` | `0x98` | 3 | reads a persistent JSON id via `f_70019c1de0` then destroys object | body read (batch 221) |
| `0x70019c2180` | `0x200` | 3 | nlohmann JSON code | strings name the library |
| `0x70019c2380` | `0x180` | 3 | serialises one field into JSON with nlohmann `f_700001331c` | body read (batch 221) |
| `0x70019c2500` | `0x1d0` | 1 | nlohmann JSON code | strings name the library |
| `0x70019c26d0` | `0x1f0` | 1 | reads a JSON value with nlohmann `f_700001331c` | body read (batch 221) |
| `0x70019c28c0` | `0x180` | 1 | switches on the JSON type byte at `+0x0`, then `f_70019c2a40` | body read (batch 221) |
| `0x70019c2a40` | `0x1d0` | 1 | nlohmann JSON code | strings name the library |
| `0x70019c2e40` | `0x1c0` | 1 | nlohmann JSON code | strings name the library |
| `0x70019c3000` | `0x210` | 1 | JSON read path: `f_70005695a8` then nlohmann `f_700001331c` | body read (batch 221) |
| `0x70019c3770` | `0x250` | 1 | qsorts the phroofclosedalpha parameter list built with operator new[] | body read (batch 221) |
| `0x70019c39c0` | `0xab0` | 1 | uses "phroofclosedalpha" | string in the body |
| `0x70019c48e8` | `0x5d8` | 2 | uses "`unknown`" | string in the body |
| `0x70019c4ec0` | `0x8f4` | 0 | uses "`phpreplayerdepthonly`" | string in the body |
| `0x70019c5818` | `0x318` | 1 | uses "`JT_SIZZLESTAGE`" | string in the body |
| `0x70019c5b30` | `0x91c` | 2 | uses "`$(PLATFORM)//STADIUMS//COMMON//MOVIES//JT_%s`" | string in the body |
| `0x70019c65cc` | `0x4c` | 1 | loads the JT_SIZZLESTAGE movie via `f_70019c5818` | body read (batch 221) |
| `0x70019c6618` | `0xb4` | 1 | loads the `STADIUMS`/`COMMON`/`MOVIES` path via `f_70019c5b30`, builds textures | body read (batch 221) |
| `0x70019c66cc` | `0x224` | 0 | uses "`$(PLATFORM)//STADIUMS//COMMON//MOVIES//`" | string in the body |
| `0x70019c7ad0` | `0x120` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70019c7e60` | `0x90` | 0 | dispatches the `+0xcd0` broadcaster through `f_70019c7ef0` | body read (batch 221) |
| `0x70019c7ef0` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70019c8218` | `0x90` | 0 | uses "`CLocator`" | string in the body |
| `0x70019c82a8` | `0xf4` | 0 | uses "`CLocator`" | string in the body |
| `0x70019c85bc` | `0x54` | 1 | dispatches the `+0xcf0` and `+0xcf8` broadcasters | body read (batch 221) |
| `0x70019c8610` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70019c8820` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70019c8c5c` | `0x90` | 0 | uses "`CWorldLocInfo`" | string in the body |
| `0x70019c8cec` | `0xf4` | 0 | uses "`CWorldLocInfo`" | string in the body |
| `0x70019c9010` | `0x1b8` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70019c91c8` | `0x18` | 2 | uses "`vector`" | string in the body |
| `0x70019c95c0` | `0x220` | 1 | uses "`drawableStart`" | string in the body |
| `0x70019ca160` | `0x4bc` | 5 | uses "`phshell`" | string in the body |
| `0x70019ca6f0` | `0xc00` | 1 | uses "`CROSS\CreateAStadium\Automation\DebugIcons\$(WORLD_PLATFORM)`" | string in the body |
| `0x70019cb408` | `0x328` | 25 | uses "`empty_prop`" | string in the body |
| `0x70019cb730` | `0x1428` | 1 | uses "`POSITION`" | string in the body |
| `0x70019cceb0` | `0x610` | 1 | uses "`profile_curve`" | string in the body |
| `0x70019cd4c0` | `0x870` | 2 | uses "`snap_point`" | string in the body |
| `0x70019cf800` | `0x370` | 1 | zeroes five out-params then fills them via `f_70019cfb70`(`POSITION`) | body read (batch 221) |
| `0x70019cfb70` | `0x610` | 1 | uses "`POSITION`" | string in the body |
| `0x70019d5b20` | `0x1f0` | 1 | nlohmann JSON code | strings name the library |
| `0x70019d5d10` | `0x180` | 2 | JSON serialise path: `f_70005695a8` then nlohmann `f_700001331c` | body read (batch 221) |
| `0x70019d5e90` | `0x1d0` | 1 | nlohmann JSON code | strings name the library |
| `0x70019d6060` | `0x220` | 1 | writes a value into a JSON object via nlohmann `f_700061c0d0` | body read (batch 221) |
| `0x70019d6280` | `0x190` | 1 | switches on the JSON type byte at `+0x0` then `f_70019d6410` | body read (batch 221) |
| `0x70019d6410` | `0x1b0` | 1 | nlohmann JSON code | strings name the library |
| `0x70019d7220` | `0x90` | 1 | uses "`Prop`" | string in the body |
| `0x70019d7348` | `0x9c` | 2 | constructs `FluxClassBroker` registration object, clearing `+0xc8` | body read (batch 222) |
| `0x70019d784c` | `0x90` | 0 | uses "`%s/Props/`" | string in the body |
| `0x70019d7900` | `0x640` | 6 | uses "`g4flag_dualpennant`" | string in the body |
| `0x70019d7f40` | `0x360` | 4 | uses "`m grain started new stream.` " | string in the body |
| `0x70019d87a0` | `0x264` | 1 | allocates storage for list at `+0xb0` and copies elements | body read (batch 222) |
| `0x70019d8c24` | `0x248` | 2 | uses "`Sub-Scene for Prop %s`" | string in the body |
| `0x70019d8e6c` | `0x48` | 1 | asks prop sub-scene count and initialises the sub-scenes | body read (batch 222) |
| `0x70019d8eb4` | `0x11c` | 2 | creates prop-instance JSON object through virtual method `+0xa8` | body read (batch 222) |
| `0x70019d93e0` | `0x210` | 1 | grows `FluxGroup` container, appending group entries | body read (batch 222) |
| `0x70019d95f0` | `0x110` | 1 | inserts entry into `FluxGroup` list and returns it | body read (batch 222) |
| `0x70019d9700` | `0x3c` | 1 | iterates prop instances at `+0xb0` calling `f_70019f0f30` | body read (batch 222) |
| `0x70019d97a4` | `0x4c` | 0 | subscribes two Method_Broadcaster listeners from `+0xd50` and `+0xd58` | body read (batch 222) |
| `0x70019d97f0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70019d9a00` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70019d9e3c` | `0x90` | 0 | uses "`Prop`" | string in the body |
| `0x70019d9ecc` | `0xf4` | 0 | uses "`Prop`" | string in the body |
| `0x70019da1f0` | `0x1b8` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70019da3a8` | `0x18` | 1 | uses "`vector`" | string in the body |
| `0x70019da4fc` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x70019dbf48` | `0x14` | 3 | uses "`vector`" | string in the body |
| `0x70019dd3a4` | `0x17c` | 1 | loads stadium prop assets under ps5/stadiums/props | body read (batch 222) |
| `0x70019dd520` | `0x470` | 1 | uses "`ps5/stadiums/props`" | string in the body |
| `0x70019dda2c` | `0xe8` | 4 | initialises prop set: broker, Null string, lists at `+0x108` | body read (batch 222) |
| `0x70019ddbb0` | `0x600` | 2 | uses "`g4flag_dualpennant`" | string in the body |
| `0x70019de7a0` | `0x344` | 1 | uses "`notvisible`" | string in the body |
| `0x70019debf0` | `0x5a0` | 0 | uses "`cap_lightstructure`" | string in the body |
| `0x70019df1d4` | `0x2bc` | 0 | per-frame prop instance update: visibility check then `f_70019df5c0` | body read (batch 222) |
| `0x70019dfb50` | `0x1148` | 1 | main prop render pass submitting draw lists with skinning matrices | body read (batch 222) |
| `0x70019e0cf0` | `0x580` | 1 | uses "`SingleInstanceSolidColor`" | string in the body |
| `0x70019e16f0` | `0x348` | 0 | uses "`$(WORLD_PLATFORM)/Stadiums/Props/`" | string in the body |
| `0x70019e1aa0` | `0x110` | 0 | name lookup using strlen and strncmp over prop paths | body read (batch 222) |
| `0x70019e1c08` | `0x58` | 0 | subscribes Method_Broadcaster listeners from `+0xdf8` and `+0xe00` | body read (batch 222) |
| `0x70019e1c60` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70019e1e70` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70019e22ac` | `0x90` | 0 | uses "`PropModel`" | string in the body |
| `0x70019e233c` | `0xf4` | 0 | uses "`PropModel`" | string in the body |
| `0x70019e2a50` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70019e2e84` | `0x1c` | 1 | uses "`vector`" | string in the body |
| `0x70019e2fe0` | `0x90` | 1 | uses "`PropPieceGroup`" | string in the body |
| `0x70019e3070` | `0x150` | 1 | parses JSON key snappedSides into prop configuration | body read (batch 222) |
| `0x70019e31c0` | `0x450` | 4 | uses "`snappedSides`" | string in the body |
| `0x70019e3610` | `0x150` | 1 | parses JSON into prop record then tail `f_70019e48e0` | body read (batch 222) |
| `0x70019e3760` | `0x1a0` | 1 | uses "`segment`" | string in the body |
| `0x70019e3900` | `0x1a0` | 1 | uses "`segment`" | string in the body |
| `0x70019e3aa0` | `0x188` | 1 | uses "`groupName`" | string in the body |
| `0x70019e3c28` | `0xd8` | 1 | uses "`groupName`" | string in the body |
| `0x70019e3d00` | `0x150` | 1 | reads JSON key groupName and builds a prop record | body read (batch 222) |
| `0x70019e3e50` | `0x190` | 1 | uses "`xform`" | string in the body |
| `0x70019e3fe0` | `0x184` | 1 | uses "`xform`" | string in the body |
| `0x70019e417c` | `0x34` | 3 | creates `PropPiece` via `f_7000587110` and forwards | body read (batch 222) |
| `0x70019e41b0` | `0x200` | 2 | uses "`PropPiece`" | string in the body |
| `0x70019e4e90` | `0x1f0` | 1 | builds empty_prop record and calls `f_70019ccce0` | body read (batch 222) |
| `0x70019e5190` | `0x320` | 1 | iterates `OutfieldWall` list at `+0x540` and formats strings | body read (batch 222) |
| `0x70019e54b0` | `0x1c0` | 1 | nlohmann JSON code | strings name the library |
| `0x70019e57e0` | `0xe0` | 1 | nlohmann JSON code | strings name the library |
| `0x70019e6600` | `0x288` | 4 | uses "`<empty>`" | string in the body |
| `0x70019e6950` | `0x6a0` | 1 | allocates prop instance storage, defaulting names to empty | body read (batch 222) |
| `0x70019e7ccc` | `0x284` | 1 | uses "`Camera`" | string in the body |
| `0x70019e8058` | `0x1c8` | 6 | creates Camera and PRC_Main selection objects for rendering | body read (batch 222) |
| `0x70019e8220` | `0x4d8` | 1 | uses "`PRC_Main`" | string in the body |
| `0x70019e8f30` | `0xa40` | 1 | prop update worker: locks mutex and broadcasts condition variable | body read (batch 222) |
| `0x70019ea650` | `0x250` | 1 | kicks GPU work, reporting hang in kick when context missing | body read (batch 222) |
| `0x70019ea8a0` | `0x110` | 1 | kick variant: reports hang in kick then submits the draw | body read (batch 222) |
| `0x70019eb718` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x70019eb77c` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x70019ed240` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x70019ed3ec` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x70019ed690` | `0xc0` | 0 | uses "`s_updateBoundsCondVar`" | string in the body |
| `0x70019ed750` | `0xd4` | 19 | uses "`phshell`" | string in the body |
| `0x70019edf38` | `0x3a4` | 1 | uses "`n Franchise, %s, %s, %d-%d, %s in %s.`" | string in the body |
| `0x70019ee2dc` | `0x1b8` | 1 | loads Scoreboard scene and logs a franchise status string | body read (batch 222) |
| `0x70019ee4f0` | `0x90` | 9 | uses "`PropInstance`" | string in the body |
| `0x70019ee974` | `0x114` | 1 | serialises prop transform at `+0xf0` to JSON | body read (batch 222) |
| `0x70019ef9f0` | `0x130` | 3 | assigns `FluxNodeArchive` from `x1`, releasing the previous | body read (batch 222) |
| `0x70019efb2c` | `0x64` | 2 | compares owner pointer then registers a `FluxClassBroker` observer | body read (batch 222) |
| `0x70019efb90` | `0x1b8` | 2 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70019f016c` | `0x74` | 2 | sorts array with qsort once using integer comparator | body read (batch 222) |
| `0x70019f0f30` | `0x5e0` | 4 | uses "`PropInstance Sub-Scene(%s)`" | string in the body |
| `0x70019f1510` | `0x620` | 3 | formats and parses floats with snprintf and atof | body read (batch 222) |
| `0x70019f1de0` | `0x424` | 1 | loads prop textures under $(`WORLD_PLATFORM`)/stadiums/props/textures | body read (batch 222) |
| `0x70019f2684` | `0xd4` | 1 | uses "`phnet`" | string in the body |
| `0x70019f2fa0` | `0x140` | 1 | assigns `FluxNodeArchive` handles, releasing the previous one | body read (batch 222) |
| `0x70019f30e0` | `0x190` | 1 | uses "`PropInstance`" | string in the body |
| `0x70019f4be0` | `0x3f0` | 1 | uses "`%f %f %f %f %f %f %f %f %f %f %f %f %f %f %f %f`" | string in the body |
| `0x70019f4fd0` | `0x12f0` | 1 | parses prop configuration text with atoi and atof | body read (batch 222) |
| `0x70019f62c0` | `0x25d0` | 1 | uses "Loaded Props in %f seconds (%f milliseconds) " | string in the body |
| `0x70019f8dc0` | `0x240` | 1 | serialises prop instance to XML with name, locator and layer | body read (batch 222) |
| `0x70019f9000` | `0x570` | 2 | uses "<instance name="`%s`" locator="`%d`" layer="`%s`%d" %s %s %s%s>" | string in the body |
| `0x70019f9ff8` | `0x44` | 1 | uses "`DynamicProp`" | string in the body |
| `0x70019fa390` | `0x70` | 4 | uses "`undefined`" | string in the body |
| `0x70019fc174` | `0x10c` | 0 | dispatches one event to five Method_Broadcaster handlers | body read (batch 223) |
| `0x70019fc280` | `0x310` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70019fc590` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70019fc7a0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70019fc9b0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70019fcbc0` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70019fd6bc` | `0x90` | 0 | uses "`PropInstance`" | string in the body |
| `0x70019fd74c` | `0xf4` | 0 | uses "`PropInstance`" | string in the body |
| `0x70019fda6c` | `0x14` | 5 | uses "`vector`" | string in the body |
| `0x70019feb38` | `0x18` | 2 | uses "`vector`" | string in the body |
| `0x70019ff190` | `0x138` | 1 | uses "$(`WORLD_PLATFORM`)/stadiums/props/textures/bedroomFlag_USA_basecolor.$(" | string in the body |
| `0x70019ff9c0` | `0x10d0` | 1 | uses "`officeTeamColor_Basecolor`" | string in the body |

</details>
<details>
<summary><code>0x7001a00000</code> to <code>0x7001a3ffff</code> · 178 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7001a00bcc` | `0x310` | 1 | uses "`TeamColorSecondary`" | string in the body |
| `0x7001a00f70` | `0x500` | 0 | uses `"grass_material"` | string in the body |
| `0x7001a01848` | `0x1e0` | 0 | uses "`%s.msh`" | string in the body |
| `0x7001a02a1c` | `0x184` | 1 | uses "`Allocate: %s, %d, %d, %d, %d` " | string in the body |
| `0x7001a02c40` | `0x90` | 2 | builds flare object via `FlareNSW` path helper `f_70011e9ec4` | body read (batch 223) |
| `0x7001a02ec8` | `0x48` | 1 | rebuilds light rig from data at `+0x4a8` via `f_70011a6688` | body read (batch 223) |
| `0x7001a032e0` | `0x240` | 3 | allocates atlas node and logs the Allocate format line | body read (batch 223) |
| `0x7001a03520` | `0x6a0` | 1 | uses "-colormap ./%s -def ldrlightmap " | string in the body |
| `0x7001a03c60` | `0x2d0` | 2 | uses "`DepNodeForPropBaker`" | string in the body |
| `0x7001a03f30` | `0x130` | 6 | clears environment changer at `+0x0` via `f_7001a50ff0` | body read (batch 223) |
| `0x7001a04620` | `0x10c8` | 1 | uses "`exhaustive`" | string in the body |
| `0x7001a06160` | `0xaf0` | 0 | uses "`Unmapped Instances after Atlasing`" | string in the body |
| `0x7001a06f34` | `0x1c4` | 5 | ray-trace rig setup: calls `f_700131c170` then walks list `+0x0` | body read (batch 223) |
| `0x7001a07140` | `0x560` | 1 | uses "`Baking %s. LightRig %s has %d lights.`" | string in the body |
| `0x7001a076a0` | `0x5fc` | 1 | uses "#call with C:\`MLBPS3`\`TOOLS`\AssetTools\Misc\FluxLightmapBaking\CutFluxL" | string in the body |
| `0x7001a07d90` | `0x50` | 0 | schedules bake: stores callback at `+0x20`, calls `f_7001a07de0` | body read (batch 223) |
| `0x7001a07de0` | `0x66c` | 1 | uses "`Bake %s : Final Gather Passes %.3f (Elapsed: %dmin %dsec)`    " | string in the body |
| `0x7001a08d48` | `0x3c0` | 1 | uses "`albedo_%s`" | string in the body |
| `0x7001a09108` | `0x578` | 4 | uses "`SAVING!!`" | string in the body |
| `0x7001a09680` | `0xa28` | 1 | uses "`Camera`" | string in the body |
| `0x7001a0a0a8` | `0xe8` | 2 | looks up `+0xb0` entry, bakes then calls save `f_7001a09108` | body read (batch 223) |
| `0x7001a0a7b0` | `0x2b8` | 1 | uses "`HostProcessExec:  %s %s (in cdroot)` " | string in the body |
| `0x7001a0ab10` | `0x550` | 3 | builds a `DepNodeForPropBaker`, allocating and calling `f_7001a02c40` | body read (batch 223) |
| `0x7001a0bb60` | `0x930` | 5 | uses "`Unmapped Instances after Atlasing`" | string in the body |
| `0x7001a0c5d0` | `0x130` | 3 | releases two pointers, calls `LightRig` helper `f_70011e28b0` | body read (batch 223) |
| `0x7001a0cdb0` | `0x9e0` | 1 | uses "`Allocate: %s, %d, %d, %d, %d` " | string in the body |
| `0x7001a0d790` | `0xc30` | 1 | uses "`ScratchZBuffer`" | string in the body |
| `0x7001a0e3c0` | `0xd54` | 1 | uses "`scratchBakeTexture`" | string in the body |
| `0x7001a0f3ac` | `0x104` | 0 | dispatches to three Method_Broadcaster handlers, table at `+0x188` | body read (batch 223) |
| `0x7001a0f4b0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a0f6c0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a0f8d0` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a0fed0` | `0x90` | 0 | uses "`PropBakerShell`" | string in the body |
| `0x7001a0ff60` | `0xf4` | 0 | uses "`PropBakerShell`" | string in the body |
| `0x7001a102d0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a104e0` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a1091c` | `0x90` | 0 | uses "`LightmapOverride`" | string in the body |
| `0x7001a109ac` | `0xf4` | 0 | uses "`LightmapOverride`" | string in the body |
| `0x7001a10d40` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a10f50` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a11160` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a116b0` | `0x90` | 0 | uses "`BakeInfo`" | string in the body |
| `0x7001a11740` | `0xf4` | 0 | uses "`BakeInfo`" | string in the body |
| `0x7001a11ae0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a11cf0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a11f00` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a12450` | `0x90` | 0 | uses "`PropLightmapGroup`" | string in the body |
| `0x7001a124e0` | `0xf4` | 0 | uses "`PropLightmapGroup`" | string in the body |
| `0x7001a12810` | `0x90` | 0 | uses "`PropBakerBase`" | string in the body |
| `0x7001a128a0` | `0xf4` | 0 | uses "`PropBakerBase`" | string in the body |
| `0x7001a12eb4` | `0x25c` | 0 | uses "`BakeLightmaps`" | string in the body |
| `0x7001a13110` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a13320` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a13530` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a13740` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a13950` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a13b60` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a13d70` | `0x310` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a14080` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a15044` | `0x90` | 0 | uses "`PropBaker`" | string in the body |
| `0x7001a150d4` | `0xf4` | 0 | uses "`PropBaker`" | string in the body |
| `0x7001a1543c` | `0x284` | 0 | dispatches to five Method_Broadcaster handlers, table at `+0x838` | body read (batch 223) |
| `0x7001a156c0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a158d0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a15ae0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a15cf0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a15f00` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a16110` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a16a48` | `0x90` | 0 | uses "`RetailPropBaker`" | string in the body |
| `0x7001a16ad8` | `0xf4` | 0 | uses "`RetailPropBaker`" | string in the body |
| `0x7001a16f00` | `0x1b8` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x7001a17100` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x7001a172c0` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x7001a17480` | `0x1b8` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x7001a17680` | `0x1b8` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x7001a17838` | `0x18` | 1 | uses "`vector`" | string in the body |
| `0x7001a17850` | `0x1b8` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x7001a17a08` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x7001a17d78` | `0x18` | 3 | uses "`vector`" | string in the body |
| `0x7001a17d90` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x7001a17f50` | `0xa80` | 0 | uses "`RefreshOutputBuffers`" | string in the body |
| `0x7001a19610` | `0x2040` | 1 | atlas packer: huge routine calling `f_7001a193b0` and `f_70011cdb50` | body read (batch 223) |
| `0x7001a1ba40` | `0xf0` | 2 | uses "`atlas_%d_a`" | string in the body |
| `0x7001a1bb30` | `0x510` | 1 | uses "`atlas_%d_b`" | string in the body |
| `0x7001a1c380` | `0x20` | 9 | uses "`vector`" | string in the body |
| `0x7001a1c8d8` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x7001a1ccfc` | `0x14` | 3 | uses "`vector`" | string in the body |
| `0x7001a1ce20` | `0x20` | 3 | uses "`vector`" | string in the body |
| `0x7001a1e880` | `0x590` | 1 | uses "`<empty>`" | string in the body |
| `0x7001a1eef8` | `0x18` | 2 | uses "`vector`" | string in the body |
| `0x7001a1f180` | `0x2b0` | 1 | uses "smdNode" | string in the body |
| `0x7001a1f430` | `0x30` | 0 | allocates a `0x98`-byte smdNode and constructs it | body read (batch 224) |
| `0x7001a1f474` | `0x2fc` | 0 | uses "`label`" | string in the body |
| `0x7001a1f770` | `0x1c0` | 1 | uses "`SceneMetadata`" | string in the body |
| `0x7001a1fd64` | `0x12c` | 2 | uses "`blue`" | string in the body |
| `0x7001a20094` | `0x6c` | 1 | uses "`%s: Min(%f, %f, %f)  Max(%f, %f, %f)` " | string in the body |
| `0x7001a206e0` | `0x160` | 5 | adds an smdNode child to the list at `+0xd8` | body read (batch 224) |
| `0x7001a20c6c` | `0x50c` | 1 | uses " nearPlanes="%3.3f %3.3f %3.3f %3.3f %3.3f %3.3f" farPlanes="%3.3f %3." | string in the body |
| `0x7001a21178` | `0x198` | 2 | debug dump of scene near planes, iterating `+0xc80`/`+0xc88` lists | body read (batch 224) |
| `0x7001a21310` | `0x8c8` | 1 | uses "`%f %f %f %f %f %f`" | string in the body |
| `0x7001a22028` | `0x104` | 6 | uses "`smdNode`" | string in the body |
| `0x7001a223b0` | `0x530` | 0 | uses "`SceneMetadata`" | string in the body |
| `0x7001a22b60` | `0x198` | 0 | uses "`allstar`" | string in the body |
| `0x7001a22f30` | `0x5d0` | 1 | uses "`%s00%d`" | string in the body |
| `0x7001a23500` | `0x2d0` | 1 | uses "`flagusa`" | string in the body |
| `0x7001a237d0` | `0x184` | 2 | builds a flag texture name and tests it with strstr | body read (batch 224) |
| `0x7001a23db4` | 0xc | 0 | uses "`obVectorProperty`" | string in the body |
| `0x7001a23ec0` | `0x90c` | 0 | uses "`targetmodel`" | string in the body |
| `0x7001a247e4` | `0x9f4` | 0 | uses "`ScriptUIElem::Render() temp`" | string in the body |
| `0x7001a251d8` | `0x34` | 0 | dispatch: on arg 1 runs clockanalog setup `f_7001a27140` then `f_7001a27f98` | body read (batch 224) |
| `0x7001a25d74` | `0x61c` | 1 | uses "`RenderUI() Nm: %s An:%s` " | string in the body |
| `0x7001a26970` | `0x11c` | 0 | uses "`RENDERING TO FLUSHING GPU!!!!`" | string in the body |
| `0x7001a26ca0` | `0x4a0` | 1 | uses "`Couldn't find: %s`" | string in the body |
| `0x7001a27140` | `0x380` | 1 | uses "`clockanalog`" | string in the body |
| `0x7001a274c0` | `0x200` | 1 | builds a `SCOREBOARD` path and allocates a `0x238`-byte object | body read (batch 224) |
| `0x7001a276c0` | `0x8d8` | 1 | uses "`OverlayMovie`" | string in the body |
| `0x7001a28170` | `0x98` | 1 | uses "`ST1//SCOREBOARD.SCR`" | string in the body |
| `0x7001a282f4` | `0x2bc` | 1 | uses "`sizzle`" | string in the body |
| `0x7001a285b0` | `0x14a8` | 0 | uses "`ForceJumboOFF`" | string in the body |
| `0x7001a29a58` | `0x24` | 0 | deleting destructor: calls sizzle cleanup `f_7001a282f4` then frees | body read (batch 224) |
| `0x7001a29a7c` | `0x5e4` | 0 | uses "`TeamColorGroup_%d`" | string in the body |
| `0x7001a2a334` | `0x17c` | 1 | uses "`LineUp_Offense`" | string in the body |
| `0x7001a2a6f4` | `0x1dc` | 2 | uses "ForceJumboOFF" | string in the body |
| `0x7001a2a8d0` | `0x130` | 1 | uses "`TeamJumbo`" | string in the body |
| `0x7001a2ad40` | `0x78c` | 1 | uses "`SCOREBOARD/`" | string in the body |
| `0x7001a2b4d8` | `0x164` | 1 | uses "`Texture`" | string in the body |
| `0x7001a2b6d0` | `0x7b0` | 0 | uses "uiscreenname" | string in the body |
| `0x7001a2cb30` | `0x590` | 0 | uses "texturefilter" | string in the body |
| `0x7001a2d0c0` | `0x190` | 0 | releases the `+0x150`..`+0x160` sub-objects of the `OfficeWindows1` scene | body read (batch 224) |
| `0x7001a2d250` | `0x4d0` | 1 | uses "`OfficeWindows1`" | string in the body |
| `0x7001a2d7c0` | `0x46c` | 2 | uses "`a_player_augments.view`" | string in the body |
| `0x7001a2e3b0` | `0x1c4` | 1 | uses "`createastadium`" | string in the body |
| `0x7001a2e574` | `0xf0` | 7 | uses "`DebugSet: Set %s being made NOT visible` " | string in the body |
| `0x7001a2e664` | `0x120` | 8 | uses "`DebugSet: Set %s being made visible` " | string in the body |
| `0x7001a2e7a0` | `0xb0` | 4 | uses "`$(WORLD_PLATFORM)`" | string in the body |
| `0x7001a2e850` | `0x3ac` | 1 | loads a practice-field scene: builds env path, calls `f_7001a39910` | body read (batch 224) |
| `0x7001a2eca8` | `0x23c` | 1 | uses "`Calling Set %s Redner when not visible`  " | string in the body |
| `0x7001a2eee4` | `0xc2c` | 1 | uses "WorldSpacePatternToBump" | string in the body |
| `0x7001a2fb10` | `0x660` | 1 | uses "`%s BanklightRig`" | string in the body |
| `0x7001a319e8` | `0x1e0` | 0 | uses "`DebugSet %s Deresident lighting` " | string in the body |
| `0x7001a31bc8` | `0x50` | 1 | uses "`DebugSet %s Deresident lighting` " | string in the body |
| `0x7001a31c18` | `0x58` | 2 | uses "`DebugSet %s Resident lighting` " | string in the body |
| `0x7001a31c70` | `0x100` | 1 | resolves the `LightRig` at `+0x7740` and caches it at `+0x7730` | body read (batch 224) |
| `0x7001a31d70` | `0x320` | 0 | uses "`One and two are %s and %s` " | string in the body |
| `0x7001a32640` | `0x2f0` | 3 | uses "`Atlassing`" | string in the body |
| `0x7001a33ac0` | `0x488` | 1 | uses "`EmissiveCategory`" | string in the body |
| `0x7001a33f48` | `0x284` | 1 | uses "`$(WORLD_PLATFORM)/Stadiums/%s/GrassPatternOrtho.$(EXT_WORLD_TEX)`" | string in the body |
| `0x7001a34350` | `0x890` | 0 | uses "`SetDebug: Set %s createLightingEnvironment`  " | string in the body |
| `0x7001a34be0` | `0x74c` | 1 | uses "`FieldFootCandles`" | string in the body |
| `0x7001a3532c` | `0x47c` | 0 | uses "`Set %s, Destroyed IDL Sample %s!` " | string in the body |
| `0x7001a36464` | `0x250` | 1 | uses "`environmentinfo.json`" | string in the body |
| `0x7001a366b4` | `0xac` | 1 | loads props and logs elapsed time with `f_70019f62c0` | body read (batch 224) |
| `0x7001a36760` | `0xf80` | 1 | uses "`%f %f %f`" | string in the body |
| `0x7001a376e0` | `0x5f0` | 2 | uses "`$(PLATFORM)`" | string in the body |
| `0x7001a37cd0` | `0xa3c` | 1 | uses "`DefaultScene in Set`" | string in the body |
| `0x7001a3889c` | `0x2a4` | 1 | uses "`$(PLATFORM)/stadiums/%s`" | string in the body |
| `0x7001a38b40` | `0xd10` | 2 | uses `"$(WORLD_PLATFORM)/stadiums/practice/pitchcager.cb"` | string in the body |
| `0x7001a39e40` | `0xd10` | 1 | very large scene build using `f_70011d9d70` and the Null texture | body read (batch 224) |
| `0x7001a3b04c` | `0x310` | 2 | uses "`env %s`" | string in the body |
| `0x7001a3b428` | `0x98` | 1 | uses "`$(SHADERS)/bank_standard/setshaders`" | string in the body |
| `0x7001a3bc00` | `0x90` | 1 | creates a named instance and tail-calls `f_7001a337a0` | body read (batch 224) |
| `0x7001a3be10` | `0x110` | 1 | creates a Light object and registers it | body read (batch 224) |
| `0x7001a3bf20` | `0x2cc` | 3 | uses "`FieldFootCandles`" | string in the body |
| `0x7001a3c2f0` | `0x80` | 0 | invokes `f_7001a3c370` with a Method_Broadcaster tag | body read (batch 224) |
| `0x7001a3c370` | `0x308` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a3caf8` | `0x1c` | 0 | uses "`Set %s`" | string in the body |
| `0x7001a3cfac` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x7001a3d2a8` | `0x18` | 1 | uses "`vector`" | string in the body |
| `0x7001a3d3c0` | `0x3b0` | 1 | hash table rehash using `std::__1::__next_prime` | body read (batch 224) |
| `0x7001a3d770` | `0x260` | 1 | allocates the hash bucket array, throwing bad_array_new_length | body read (batch 224) |
| `0x7001a3dc2c` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x7001a3e3c0` | `0xa40` | 1 | uses "`d voice context!` " | string in the body |
| `0x7001a3ee00` | `0xf0` | 1 | uses "`SetInterfaceObject`" | string in the body |
| `0x7001a3eef0` | `0x1b0` | 1 | loads the `MasterPropsJIT` JSON into the property map | body read (batch 224) |
| `0x7001a3f180` | `0x4f0` | 6 | resolves the named CRAS audio asset and binds it | body read (batch 224) |
| `0x7001a3f670` | `0x154` | 3 | builds a `std::string` via memmove and a length check | body read (batch 224) |
| `0x7001a3f7c4` | `0x1a8` | 11 | resolves a set by name and logs it being made visible | body read (batch 224) |
| `0x7001a3ff08` | `0x128` | 1 | uses "`CROSS/CreateAStadium/Environments/env_%lu.dat`" | string in the body |

</details>
<details>
<summary><code>0x7001a40000</code> to <code>0x7001a7ffff</code> · 245 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7001a40538` | `0x68` | 11 | uses "`cras`" | string in the body |
| `0x7001a405a0` | `0x208` | 2 | uses "`cras`" | string in the body |
| `0x7001a408fc` | `0x354` | 4 | handles state `0xd9` kicking a set, logging hang in kick | body read (batch 224) |
| `0x7001a40c50` | `0x130` | 4 | debug set toggle: makes the named set visible or not | body read (batch 224) |
| `0x7001a40d80` | `0xd0` | 2 | hides the named debug set when `+0xbc` is 4 | body read (batch 224) |
| `0x7001a40ea0` | `0xe4` | 2 | loads a set and yields the thread while waiting | body read (batch 224) |
| `0x7001a42940` | `0x490` | 1 | rebuilds the scene and marks the set visible | body read (batch 224) |
| `0x7001a42fd0` | `0x1e0` | 1 | uses "`CROSS/CreateAStadium/MasterPropsJIT%s.json`" | string in the body |
| `0x7001a432d0` | `0x90` | 0 | uses "`SetInterfaceObject`" | string in the body |
| `0x7001a43360` | `0xf4` | 0 | uses "`SetInterfaceObject`" | string in the body |
| `0x7001a43680` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x7001a439b0` | `0x1c0` | 1 | nlohmann JSON code | strings name the library |
| `0x7001a43b70` | `0x3e0` | 1 | nlohmann JSON code | strings name the library |
| `0x7001a43f50` | `0x3a0` | 1 | hash map rehash using `std::__1::__next_prime` | body read (batch 224) |
| `0x7001a444a4` | `0x16c` | 1 | uses "`SetGraphicsPool`" | string in the body |
| `0x7001a453a0` | `0x2c0` | 1 | copies a container with memcpy and builds sub-lists via `f_7001a45660` | body read (batch 225) |
| `0x7001a45900` | `0x1f0` | 3 | grows an array: allocates, memmoves elements, frees old storage | body read (batch 225) |
| `0x7001a45af0` | `0x1ac` | 5 | grows an array with memmove then re-adds via `f_7001a44ff0` | body read (batch 225) |
| `0x7001a46740` | `0x3d0` | 1 | uses "`unknown`" | string in the body |
| `0x7001a46b10` | `0x288` | 1 | reallocates: computes count from the pointers, memmoves, frees | body read (batch 225) |
| `0x7001a46dd8` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x7001a46dec` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x7001a46ed0` | `0x124` | 1 | initialises stadium bases state, zeroing field `+0xa1e0+0x68` | body read (batch 225) |
| `0x7001a47180` | `0x2b0` | 0 | updates the phbase set at `+0xa230`, reading flag byte `+0x159` | body read (batch 225) |
| `0x7001a47430` | `0xa0` | 0 | one-time init under `__cxa_guard`; checks `+0xb8` == `0x1d` | body read (batch 225) |
| `0x7001a47748` | `0x1e4` | 0 | updates SDFChalkline geometry when flag bit 3 at `+0x70` is set | body read (batch 225) |
| `0x7001a4792c` | `0x334` | 0 | draws a Texture when the `+0x70` flag bit 3 is set | body read (batch 225) |
| `0x7001a47c64` | `0x11c` | 2 | uses "`phroofclosedalpha`" | string in the body |
| `0x7001a47d80` | `0x580` | 1 | uses `"$(PLATFORM)/stadiums/common/common_grasspattern"` | string in the body |
| `0x7001a48300` | `0x1154` | 3 | uses "`home_plate`" | string in the body |
| `0x7001a49454` | `0x77c` | 2 | uses "StadiumSet::RenderFieldLogos() temp" | string in the body |
| `0x7001a49bd0` | `0x34c` | 1 | uses "`phlines`" | string in the body |
| `0x7001a49f20` | `0x1b4` | 1 | uses "`$(PLATFORM)/stadiums/%s`" | string in the body |
| `0x7001a4a0d4` | `0x3c` | 1 | tests base occlusion and looks up Schutt_Sports_BaseOcclusion at `+0xa250` | body read (batch 225) |
| `0x7001a4a120` | `0x3ac` | 3 | uses "`pitchScreenRight`" | string in the body |
| `0x7001a4a4cc` | `0x344` | 0 | uses "`crowdchair_pres`" | string in the body |
| `0x7001a4a810` | `0x230` | 0 | uses "`toplighting`" | string in the body |
| `0x7001a4b090` | `0xc0` | 1 | constructs four Null sub-objects at +8, `+0x210`, `+0x418`, `+0x620` | body read (batch 225) |
| `0x7001a4b410` | `0x300` | 1 | uses "`ptxwater`" | string in the body |
| `0x7001a4b710` | `0x44` | 1 | uses "`$(PLATFORM)/Stadiums/Common/Bases`" | string in the body |
| `0x7001a4b780` | `0x790` | 2 | uses "`Schutt_Sports_BaseOcclusion`" | string in the body |
| `0x7001a4bf10` | `0x28` | 0 | dispatches on type 7 or 2 to `BaseLayerMask` at `+0xe08` | body read (batch 225) |
| `0x7001a4bf38` | `0x188` | 1 | uses "`phbases`" | string in the body |
| `0x7001a4c0c0` | `0x430` | 1 | uses "`BaseLayerMask`" | string in the body |
| `0x7001a4cba0` | `0x670` | 1 | uses "`$(PLATFORM)/Stadiums/CHC/WrigleyIvyTextures`" | string in the body |
| `0x7001a4d210` | `0x3f0` | 1 | uses "`$(PLATFORM)/Stadiums/BAR/BARSnowTextures`" | string in the body |
| `0x7001a4d600` | `0x4ac` | 1 | uses "`p4GrassBorder`" | string in the body |
| `0x7001a4daac` | `0x1d0` | 1 | uses "`SecondBasePIP_BG`" | string in the body |
| `0x7001a4df20` | `0x23c` | 1 | computes per-record angles with atan2f, cosf and sinf | body read (batch 225) |
| `0x7001a4e8d0` | `0x268` | 0 | uses "`Doppelganger_%d`" | string in the body |
| `0x7001a4ec50` | `0x98` | 1 | queries render state at `+0x208` then tail-calls `f_70005bd170` | body read (batch 225) |
| `0x7001a4f9cc` | `0x6f0` | 3 | uses "`Camera`" | string in the body |
| `0x7001a500bc` | `0x74` | 3 | when flag `+0xe28`==1, reads `+0x668` and calls the phroofclosedalpha path | body read (batch 225) |
| `0x7001a504d0` | `0x200` | 1 | allocates vector storage via `MemAlign` and stores it at `+0x748` | body read (batch 225) |
| `0x7001a506d0` | `0x300` | 0 | uses "`ScriptParticleManager`" | string in the body |
| `0x7001a50dc0` | `0x40` | 0 | destroys two members of the `+0x750` Grass object | body read (batch 225) |
| `0x7001a50e00` | `0x1f0` | 1 | uses "`Grass`" | string in the body |
| `0x7001a50ff0` | `0x90` | 5 | uses "`SetEnvironmentChanger`" | string in the body |
| `0x7001a51080` | `0x4a0` | 1 | uses "`textures_lighting_Flux`" | string in the body |
| `0x7001a51520` | `0x280` | 2 | copies a strlen-measured string into a new buffer at `+0x28` | body read (batch 225) |
| `0x7001a51d3c` | `0x484` | 0 | looks up `FluxAttributeConversion` by type, logging unknown types | body read (batch 225) |
| `0x7001a525a8` | `0x278` | 2 | uses "`LightmapBindingsHeaderv1`" | string in the body |
| `0x7001a52820` | `0x140` | 1 | parses a `LightmapBindingsHeader` v1 and zeroes `+0x10` | body read (batch 225) |
| `0x7001a52960` | `0x1e0` | 0 | uses "`Locators`" | string in the body |
| `0x7001a52b40` | `0xfe0` | 1 | uses "`DisableAlphaTest`" | string in the body |
| `0x7001a53b20` | `0x470` | 1 | uses "`Flux/TextureColorizations_%s.json`" | string in the body |
| `0x7001a53f90` | `0x100` | 1 | uses "`SetEnvironmentChanger`" | string in the body |
| `0x7001a54090` | `0x2a0` | 1 | uses "`Count`" | string in the body |
| `0x7001a54330` | `0x5d4` | 2 | uses "ComponentDesc format="kSInt_Compressed" />	  </AttributeDesc>	</Buffer" | string in the body |
| `0x7001a54904` | `0x4c` | 3 | reads the component desc at `+0x58` and forwards `+0x150` to `f_7001a32930` | body read (batch 225) |
| `0x7001a54950` | `0x47c` | 1 | resolves and binds textures for the object at `+0x28` | body read (batch 225) |
| `0x7001a55bb0` | `0x330` | 0 | uses "`grass02`" | string in the body |
| `0x7001a55ee0` | `0x90` | 0 | uses "`Bank lights group i will call modify here`" | string in the body |
| `0x7001a55f70` | `0x15c` | 2 | walks a light group with Method_RecurseGroup and Method_Light | body read (batch 225) |
| `0x7001a560e8` | `0x318` | 0 | broadcasts methods to listeners via `f_7001a56400`, `f_7001a56610`, `f_7001a56820` | body read (batch 225) |
| `0x7001a56400` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a56610` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a56820` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a56a30` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a56c40` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a56e50` | `0x308` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001a57198` | `0x70` | 0 | creates a `0x430`-byte Flux texture object when type is 0 | body read (batch 225) |
| `0x7001a57c14` | `0x90` | 0 | uses "`SetEnvironmentChanger`" | string in the body |
| `0x7001a57ca4` | `0xf4` | 0 | uses "`SetEnvironmentChanger`" | string in the body |
| `0x7001a57fc0` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x7001a58208` | `0x18` | 2 | uses "`vector`" | string in the body |
| `0x7001a58220` | `0x170` | 1 | resizes a 32-byte-element vector, memsetting the new storage | body read (batch 225) |
| `0x7001a58390` | `0x1f0` | 1 | nlohmann JSON code | strings name the library |
| `0x7001a58580` | `0x180` | 2 | parses JSON configuration into the object's `+0xd98` fields | body read (batch 225) |
| `0x7001a58700` | `0x1d0` | 1 | nlohmann JSON code | strings name the library |
| `0x7001a588d0` | `0x220` | 1 | reads the JSON node at `+0xd08` and builds a value from it | body read (batch 225) |
| `0x7001a58af0` | `0x180` | 1 | dispatches on the JSON type byte 0/1/2, allocating a vector | body read (batch 225) |
| `0x7001a58c70` | `0x1a0` | 1 | nlohmann JSON code | strings name the library |
| `0x7001a59220` | `0x20` | 3 | uses "`vector`" | string in the body |
| `0x7001a59240` | `0x1c0` | 1 | nlohmann JSON code | strings name the library |
| `0x7001a59400` | `0x170` | 1 | walks a JSON array accumulating a count and forwarding nodes | body read (batch 225) |
| `0x7001a59570` | `0xe0` | 1 | nlohmann JSON code | strings name the library |
| `0x7001a59808` | `0x18` | 1 | uses "`vector`" | string in the body |
| `0x7001a59930` | `0x130` | 1 | uses "`1.2.12`" | string in the body |
| `0x7001a59ea0` | `0xd0` | 1 | allocates via `f_7001a5a350` and clears the result with memset | body read (batch 225) |
| `0x7001a5b2d0` | `0xa0` | 1 | copies the smaller of lengths `+0x28` and `+0x20` with memcpy | body read (batch 225) |
| `0x7001a5b370` | `0x700` | 1 | decodes a block, memcpy-ing into the window described at `+0x18` | body read (batch 225) |
| `0x7001a5ba70` | `0x360` | 1 | block loop over table entries at `+0x20` with memcpy copies | body read (batch 225) |
| `0x7001a5bdd0` | `0x560` | 1 | block loop bounded by `+0x800`/`+0x808`, copying with memcpy | body read (batch 225) |
| `0x7001a5c8d0` | `0x720` | 0 | block loop over `+0x800`/`+0x808` ranges with memcpy copies | body read (batch 225) |
| `0x7001a5d620` | `0x420` | 1 | computes CRC32 over a byte buffer with the CRC32 instruction | body read (batch 225) |
| `0x7001a5dd00` | `0x1eb0` | 6 | uses "invalid code -- missing end-of-block" | string in the body |
| `0x7001a5fc50` | `0x7b0` | 1 | uses "`invalid distance too far back`" | string in the body |
| `0x7001a62a70` | `0x190` | 1 | uses "`1.2.12`" | string in the body |
| `0x7001a62c00` | `0x30` | 5 | patches a size computation multiplying `x2` by `x1` before redispatch | body read (batch 225) |
| `0x7001a62c30` | `0x10` | 3 | uses "`1.2.12`" | string in the body |
| `0x7001a66510` | `0x340` | 3 | copies or memsets short buffers of length at most 3 | body read (batch 225) |
| `0x7001a67dd0` | `0x1070` | 1 | main table decode loop copying with memcpy and memmove | body read (batch 225) |
| `0x7001a68e40` | `0x8a0` | 1 | shifts the window buffer with memmove when space runs low | body read (batch 225) |
| `0x7001a69710` | `0x390` | 2 | memmoves the output window and updates its length | body read (batch 225) |
| `0x7001a69bdc` | `0x80` | 2 | initialises libcurl globals, incrementing the `+0x290` refcount | body read (batch 225) |
| `0x7001a69c5c` | `0x78` | 1 | checks five pointers then forwards to the libcurl init at `+0x290` | body read (batch 225) |
| `0x7001a69cd4` | `0x38` | 1 | decrements the `+0x290` refcount and tears down libcurl globals | body read (batch 225) |
| `0x7001a69d0c` | `0x54` | 2 | ensures the curl globals are initialised and returns the `+0x290` handle | body read (batch 225) |
| `0x7001a6a030` | `0x90` | 2 | sets a socket resolver option, retrying after nnosSleepThread | body read (batch 225) |
| `0x7001a6a0c0` | `0x88` | 5 | locks a mutex, tears down the resolver entry, then unlocks | body read (batch 225) |
| `0x7001a6a19c` | `0xe8` | 3 | uses "`Could not resolve %s: %s`" | string in the body |
| `0x7001a6a284` | `0x154` | 1 | uses "`Could not resolve %s: %s`" | string in the body |
| `0x7001a6a3d8` | `0x78` | 1 | removes the splay-tree node at `+0x1288`, logging failures | body read (batch 225) |
| `0x7001a6a450` | `0x22c` | 1 | parses a decimal string and allocates a resolver entry | body read (batch 225) |
| `0x7001a6a69c` | `0x50` | 3 | finalises the mutex and memsets `0x78` bytes of the entry | body read (batch 225) |
| `0x7001a6a6ec` | `0xa8` | 0 | copies a `0x48`-byte address and closes the socket under a mutex | body read (batch 225) |
| `0x7001a6a870` | `0x88` | 2 | copies `0x2e` bytes from `+0x1a2` into handle`+0x1648` | body read (batch 225) |
| `0x7001a6a8f8` | `0x224` | 2 | uses "`ssrem inet_ntop() failed with errno %d: %s`" | string in the body |
| `0x7001a6ab1c` | `0x84` | 2 | formats an IPv4 address as `%d`.%d.%d.%d and converts the port | body read (batch 225) |
| `0x7001a6aba0` | `0x3b4` | 1 | uses "`Failed to connect to %s port %ld: %s`" | string in the body |
| `0x7001a6af54` | `0xe0` | 1 | tracks the connection slot at `+0x260`+(`x2`<<2) and connects | body read (batch 225) |
| `0x7001a6b034` | `0x64` | 1 | reads socket option `0x1007` into a 4-byte local | body read (batch 225) |
| `0x7001a6b098` | `0x98` | 5 | closes the socket when the connection id at `+0x25c` matches | body read (batch 225) |
| `0x7001a6b130` | `0xfc` | 1 | uses "`Connection time-out`" | string in the body |
| `0x7001a6b22c` | `0x64c` | 2 | uses "Local Interface %s is ip %s using address family %i " | string in the body |
| `0x7001a6b878` | `0x5c` | 1 | receives one byte with nnsocketRecv unless the transfer is paused | body read (batch 225) |
| `0x7001a6b8d4` | `0x12c` | 1 | builds a `0x110`-byte socket address and creates a socket | body read (batch 225) |
| `0x7001a6bab0` | `0x7c` | 1 | uses "`Could not set SO_NOSIGPIPE: %s` " | string in the body |
| `0x7001a6bc88` | `0x80` | 3 | formats a `%ld`%s string into a `0x80`-byte buffer | body read (batch 225) |
| `0x7001a6bd08` | `0x48` | 2 | uses "`%ld%s`" | string in the body |
| `0x7001a6bd50` | `0x124` | 1 | builds a host string from field `+0x1100` and allocates a buffer | body read (batch 225) |
| `0x7001a6c0dc` | `0x94` | 2 | uses "`Connection cache is full, closing the oldest one.` " | string in the body |
| `0x7001a6c370` | `0x7c` | 1 | closes the connection and logs the closing connection message | body read (batch 225) |
| `0x7001a6c47c` | `0x118` | 2 | creates an address node, converting the port with nnsocketInetHtons | body read (batch 225) |
| `0x7001a6c658` | `0x60` | 1 | parses a port string and builds the address entry | body read (batch 225) |
| `0x7001a6c6b8` | `0xa0` | 3 | uses "`ignoring failed cookie_init for %s` " | string in the body |
| `0x7001a6c758` | `0x1e0` | 3 | uses "`Set-Cookie:`" | string in the body |
| `0x7001a6c938` | `0xbf4` | 3 | uses "skipped cookie with bad tailmatch domain: %s " | string in the body |
| `0x7001a6d58c` | `0xc0` | 1 | copies a quoted string using strlen and memmove | body read (batch 225) |
| `0x7001a6d64c` | `0x80` | 2 | compares two string lengths then calls `f_7001a85ee8` | body read (batch 225) |
| `0x7001a6d764` | `0xd0` | 2 | parses a number with `f_7001a70f00` then calls `f_7001a6e1b0` | body read (batch 225) |
| `0x7001a6dea0` | `0x21c` | 2 | uses "`WARNING: failed to save cookies in %s` " | string in the body |
| `0x7001a6e0bc` | `0xd4` | 1 | uses "`#HttpOnly_`" | string in the body |
| `0x7001a6e7bc` | `0xb0` | 2 | stores `x1` at `+0x528` and shuffles the DNS address list | body read (batch 226) |
| `0x7001a6e880` | `0x88` | 2 | parses a port number then resolves the host by name | body read (batch 226) |
| `0x7001a6eabc` | `0x84` | 1 | prunes stale entries from the DNS cache | body read (batch 226) |
| `0x7001a6eb40` | `0x100` | 2 | uses "`Hostname in DNS cache was stale, zapped` " | string in the body |
| `0x7001a6ec40` | `0x208` | 4 | uses "`Shuffling %i addresses`" | string in the body |
| `0x7001a6ee48` | `0x68` | 3 | lowercases up to 255 bytes of a host name with tolower | body read (batch 226) |
| `0x7001a6eeb0` | `0x1ec` | 4 | uses "`Hostname %s was found in DNS cache` " | string in the body |
| `0x7001a6f09c` | `0x14` | 2 | forwards to DOH resolve or classic resolve by flag `+0xf47` | body read (batch 226) |
| `0x7001a6f0b0` | `0x14` | 1 | zeroes the out pointer, then looks up the DNS cache | body read (batch 226) |
| `0x7001a6f1c4` | `0x450` | 1 | uses "`Ignoring resolve address '%s', missing IPv6 support.` " | string in the body |
| `0x7001a6f62c` | `0x50` | 1 | moves the `+0x520` handle to `+0x68` and closes the connection | body read (batch 226) |
| `0x7001a6f684` | `0x11c` | 1 | uses "`Content-Type: application/dns-message`" | string in the body |
| `0x7001a6f7a0` | `0x520` | 1 | uses "`Failed to encode DOH packet [%d]` " | string in the body |
| `0x7001a6fcc0` | `0x4fc` | 1 | uses "`Could not DOH-resolve: %s`" | string in the body |
| `0x7001a70588` | `0x84` | 0 | uses "`a DOH request is completed, %u to go` " | string in the body |
| `0x7001a708e4` | 0xc | 2 | uses "`ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/`" | string in the body |
| `0x7001a708f0` | `0x1c4` | 2 | uses "`%c%c%c%c`" | string in the body |
| `0x7001a70ab4` | 0xc | 2 | uses "`ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789-_`" | string in the body |
| `0x7001a70ac0` | `0x90` | 1 | uses "`Digest`" | string in the body |
| `0x7001a70b50` | `0x1a4` | 1 | uses "`Proxy-`" | string in the body |
| `0x7001a70e60` | `0xa0` | 2 | uses "`%d.%d.%d.%d`" | string in the body |
| `0x7001a70f00` | `0x12c` | 7 | uses "`0123456789`" | string in the body |
| `0x7001a71660` | `0x19c` | 2 | stats the path and stores the file name found by strrchr | body read (batch 226) |
| `0x7001a71bd0` | `0x7c` | 0 | opens the file at `+0x48` and seeks to a position | body read (batch 226) |
| `0x7001a71c4c` | `0x74` | 0 | opens and caches the file handle at `+0x48`, then freads | body read (batch 226) |
| `0x7001a71cc0` | `0x38` | 0 | closes the file at `+0x48` and frees the `+0x20` string | body read (batch 226) |
| `0x7001a71cf8` | `0x130` | 3 | uses "`Can't add itself as a subpart!`" | string in the body |
| `0x7001a71e28` | `0x204` | 0 | processes the `+0x58` header via the Content-Type helper `f_7001a72110` | body read (batch 226) |
| `0x7001a72110` | `0x3a4` | 2 | uses "`Content-Type`" | string in the body |
| `0x7001a7255c` | `0x13c` | 1 | uses "`Content-Type`" | string in the body |
| `0x7001a727d8` | `0x3c8` | 1 | uses "`Content-Disposition`: %s%s%s%s%s%s%s" | string in the body |
| `0x7001a72d58` | `0x114c` | 3 | uses "`treme_Left_1B`" | string in the body |
| `0x7001a74574` | `0x1c8` | 16 | uses "`Internal error removing splay node = %d` " | string in the body |
| `0x7001a747dc` | `0x210` | 5 | validates the `0xb1e` tag, then runs connection bookkeeping and splay cleanup | body read (batch 226) |
| `0x7001a749ec` | `0x8c` | 4 | uses "`Internal error clearing splay node = %d` " | string in the body |
| `0x7001a74a78` | `0x24c` | 3 | uses "`Connection #%ld to host %s left intact`" | string in the body |
| `0x7001a7508c` | `0x170` | 1 | validates the handle, translates the socket fd, calls `f_7001a91a00` | body read (batch 226) |
| `0x7001a75438` | `0x104` | 1 | runs the connection state machine, timing out and closing | body read (batch 226) |
| `0x7001a7553c` | `0x101c` | 1 | uses "`Connection timed out after %d milliseconds`" | string in the body |
| `0x7001a76960` | 0x8 | 0 | clears `+0x10` then clears the splay node | body read (batch 226) |
| `0x7001a769e0` | `0x12c` | 2 | builds and sends the `CONNECT` request for an HTTP proxy tunnel | body read (batch 226) |
| `0x7001a76b0c` | `0xb00` | 1 | uses "`Establish HTTP proxy tunnel to %s:%d` " | string in the body |
| `0x7001a776f8` | `0x1708` | 0 | uses `"Transfer-Encoding:"` | string in the body |
| `0x7001a78e00` | `0xe4` | 0 | uses "`Empty reply from server`" | string in the body |
| `0x7001a7922c` | `0x200` | 2 | uses "`The requested URL returned error: %d`" | string in the body |
| `0x7001a794a8` | `0xe4` | 2 | decides whether the body must be rewound and reports it | body read (batch 226) |
| `0x7001a795e0` | `0x160` | 2 | builds proxy authorization headers and allocates a `0x18`-byte node | body read (batch 226) |
| `0x7001a79740` | `0x2a8` | 1 | uses "`Proxy-authorization`" | string in the body |
| `0x7001a799e8` | `0x1d8` | 2 | uses "`Ignoring duplicate digest auth header.` " | string in the body |
| `0x7001a7a184` | `0xe4` | 1 | uses "`Malformatted trailing header ! Skipping trailer.`" | string in the body |
| `0x7001a7a268` | `0x31c` | 2 | uses "`Transfer-Encoding:`" | string in the body |
| `0x7001a7a584` | `0x128` | 1 | uses "`Invalid TIMEVALUE`" | string in the body |
| `0x7001a7a6ac` | `0xe4` | 1 | uses "`100-continue`" | string in the body |
| `0x7001a7a790` | `0xe3c` | 1 | uses "`no chunk, no close, no size. Assume close to signal end` " | string in the body |
| `0x7001a7b5cc` | `0xf0` | 1 | uses "`Rejected %zu bytes header (max is %d)!`" | string in the body |
| `0x7001a7b6bc` | `0xac` | 1 | uses "`HTTP/`" | string in the body |
| `0x7001a7b768` | `0xc4` | 1 | uses "`The requested URL returned error: %d`" | string in the body |
| `0x7001a7b88c` | `0x3c` | 1 | uses " `nghttp2/%s`" | string in the body |
| `0x7001a7b8c8` | `0x11c` | 1 | uses "`http/2: failed to clear user_data for stream %d!` " | string in the body |
| `0x7001a7b9e4` | `0x114` | 1 | uses "`nghttp2 unexpectedly failed on pack_settings_payload`" | string in the body |
| `0x7001a7baf8` | `0x8c` | 1 | drives pending HTTP/2 input through nghttp2 | body read (batch 226) |
| `0x7001a7bb84` | `0xf0` | 4 | uses "`h2_process_pending_input: nghttp2_session_mem_recv() returned %zd:%s` " | string in the body |
| `0x7001a7bc74` | `0x1e4` | 2 | uses "`Connection state changed (HTTP/2 confirmed)` " | string in the body |
| `0x7001a7be58` | `0x28c` | 2 | uses "`nghttp2_session_set_local_window_size() failed: %s(%d)`" | string in the body |
| `0x7001a7c0e4` | `0x31c` | 0 | uses "`nghttp2_session_mem_recv() returned %zd:%s` " | string in the body |
| `0x7001a7c400` | `0x5f4` | 0 | uses "`Failed sending HTTP request: Header overflow`" | string in the body |
| `0x7001a7cd50` | `0x194` | 0 | uses "`nghttp2_session_send() failed: %s(%d)`" | string in the body |
| `0x7001a7cee4` | `0x74` | 0 | uses "`Failed sending HTTP2 data`" | string in the body |
| `0x7001a7cf58` | `0x3cc` | 0 | uses "`Connection state changed (MAX_CONCURRENT_STREAMS == %u)!` " | string in the body |
| `0x7001a7d42c` | `0xc4` | 0 | uses "`http/2: failed to clear user_data for stream %d!` " | string in the body |
| `0x7001a7d554` | `0x364` | 0 | uses "`Internal NULL stream! 5` " | string in the body |
| `0x7001a7d8b8` | `0x2c` | 0 | uses "`http2 error: %.*s` " | string in the body |
| `0x7001a7d948` | `0x168` | 2 | uses "`HTTP/2 stream %d was not closed cleanly: %s (err %u)`" | string in the body |
| `0x7001a7dab0` | `0x1c4` | 1 | uses "`transfer-encoding`" | string in the body |
| `0x7001a7e0f0` | `0xf4` | 2 | uses "`identity`" | string in the body |
| `0x7001a7e258` | `0x198` | 1 | uses "`chunked`" | string in the body |
| `0x7001a7e490` | `0x84` | 0 | uses "`1.3.1.f-NINTENDO-SDK-v1`" | string in the body |
| `0x7001a7e560` | `0x24` | 5 | uses "`Error while processing content unencoding: %s`" | string in the body |
| `0x7001a7e5dc` | `0x218` | 2 | uses "`1.3.1.f-NINTENDO-SDK-v1`" | string in the body |
| `0x7001a7e7f4` | `0x78` | 5 | decodes a content-encoding chain, reporting decoding errors | body read (batch 226) |
| `0x7001a7e86c` | `0xc4` | 0 | uses "`1.3.1.f-NINTENDO-SDK-v1`" | string in the body |
| `0x7001a7ec94` | `0x50` | 0 | libcurl code | strings name the library |
| `0x7001a7ecf4` | `0x3b4` | 2 | writes a received body chunk through the write callback | body read (batch 226) |
| `0x7001a7f0ec` | `0x59c` | 2 | uses "`%31[ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz]`" | string in the body |
| `0x7001a7f688` | `0x48` | 1 | converts a time value with gmtime and copies `0x38` bytes | body read (batch 226) |
| `0x7001a7f6d0` | `0xb4` | 1 | uses "`Conn: %ld (%p) Receive pipe weight: (%ld/%ld), penalized: %s` " | string in the body |
| `0x7001a7f88c` | `0x8c` | 2 | uses "`Site %s:%d is pipeline blacklisted` " | string in the body |
| `0x7001a7f918` | `0xf0` | 1 | duplicates a string, splitting it at a character with strchr | body read (batch 226) |
| `0x7001a7fa10` | `0x90` | 1 | uses "`Server %s is blacklisted` " | string in the body |
| `0x7001a7fc24` | `0x58` | 1 | resumes an interrupted transfer from the stored byte offset | body read (batch 226) |
| `0x7001a7fc7c` | `0x564` | 6 | uses "`** Resuming transfer from byte position %ld` " | string in the body |

</details>
<details>
<summary><code>0x7001a80000</code> to <code>0x7001abffff</code> · 302 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7001a804ec` | `0xf4` | 1 | uses "`%3ldd %02ldh`" | string in the body |
| `0x7001a805e0` | `0x140` | 1 | uses "`%2ld.%0ldM`" | string in the body |
| `0x7001a80720` | `0x140` | 2 | uses "`WARNING: Using weak random seed` " | string in the body |
| `0x7001a80860` | `0xbc` | 2 | uses "`0123456789abcdef`" | string in the body |
| `0x7001a8091c` | `0xb8` | 1 | polls the socket set and translates the resulting errno | body read (batch 226) |
| `0x7001a809d4` | `0x24c` | 7 | polls sockets for the requested event mask until ready | body read (batch 226) |
| `0x7001a80df0` | `0x10c` | 52 | formats a varargs string with strcpy into the message buffer | body read (batch 226) |
| `0x7001a80f6c` | `0xcc` | 1 | uses "`Send failure: %s`" | string in the body |
| `0x7001a81074` | `0xcc` | 0 | uses "`Recv failure: %s`" | string in the body |
| `0x7001a81140` | `0x320` | 7 | uses "`Write callback asked for PAUSE when not supported!`" | string in the body |
| `0x7001a81460` | `0x54` | 1 | receives into the buffer and maps -1 to errno handling | body read (batch 226) |
| `0x7001a817e0` | `0x74` | 5 | option setter wrapper that forwards varargs to `f_7001a81854` | body read (batch 226) |
| `0x7001a81854` | `0x40c8` | 1 | uses "`CURLOPT_SSL_VERIFYHOST no longer supports 1 as value!`" | string in the body |
| `0x7001a85a84` | `0xb0` | 3 | uses "Operation too slow. Less than %ld bytes/sec transferred the last %ld s" | string in the body |
| `0x7001a86100` | `0x28` | 1 | uses "`Unknown error`" | string in the body |
| `0x7001a86128` | `0xd8` | 6 | uses "`Unknown error %d`" | string in the body |
| `0x7001a86200` | `0x8c` | 3 | walks a string, splitting it at a character with strchr | body read (batch 226) |
| `0x7001a8628c` | `0xd0` | 5 | parses a number with strtol after clearing errno | body read (batch 226) |
| `0x7001a8635c` | `0x30` | 26 | returns the current time from gettimeofday as two words | body read (batch 226) |
| `0x7001a864cc` | `0x3b4` | 2 | uses "`Moving trailers state machine from initialized to sending.` " | string in the body |
| `0x7001a868dc` | `0x188` | 3 | uses "`necessary data rewind wasn't possible`" | string in the body |
| `0x7001a86a64` | `0x84` | 1 | uses "`The requested document is not old enough` " | string in the body |
| `0x7001a86ae8` | `0xcc8` | 1 | uses "Rewinding stream by : %zd bytes on url %s (zero-length body) " | string in the body |
| `0x7001a87868` | `0x1cc` | 1 | uses "`No URL set!`" | string in the body |
| `0x7001a87a3c` | `0x29c` | 1 | uses "`Issue another request to this URL: '%s'` " | string in the body |
| `0x7001a87cd8` | `0x130` | 1 | uses "`Connection died, retrying a fresh connect` " | string in the body |
| `0x7001a88234` | `0x464` | 5 | uses "`file://%s%s%s`" | string in the body |
| `0x7001a88698` | `0x504` | 4 | uses "`%%%02x`" | string in the body |
| `0x7001a88b9c` | `0x6e0` | 1 | uses "`localhost/`" | string in the body |
| `0x7001a8927c` | `0x35c` | 1 | uses "`%%%02x`" | string in the body |
| `0x7001a898f8` | `0x22c` | 1 | uses "`s have a position player on the mound.`" | string in the body |
| `0x7001a8a0c8` | `0x124` | 8 | uses "`Closing connection %ld` " | string in the body |
| `0x7001a8a4d8` | `0xf8` | 1 | uses "`unknown proxytype option given`" | string in the body |
| `0x7001a8a5d0` | `0x5c` | 2 | uses "`Connected to %s (%s) port %ld (#%ld)` " | string in the body |
| `0x7001a8ab30` | `0x1650` | 1 | libcurl code | strings name the library |
| `0x7001a8c254` | `0x268` | 1 | uses "`Couldn't find host %s in the .netrc file; using defaults` " | string in the body |
| `0x7001a8c4bc` | `0xc4` | 1 | uses "`ftp@example.com`" | string in the body |
| `0x7001a8c580` | `0x2c8` | 1 | uses "`Use of IPv6 in *_CONNECT_TO without IPv6 support built-in!`" | string in the body |
| `0x7001a8c848` | `0xa0` | 1 | uses "`%ld-`" | string in the body |
| `0x7001a8c98c` | `0x65c` | 1 | uses "Connection #%ld is still name resolving, can't reuse " | string in the body |
| `0x7001a8d27c` | `0x17c` | 1 | uses "`Couldn't resolve proxy '%s'`" | string in the body |
| `0x7001a8d440` | `0x4d0` | 1 | libcurl code | strings name the library |
| `0x7001a8d94c` | `0xb4` | 2 | uses "`Connection %ld seems to be dead!` " | string in the body |
| `0x7001a8dce4` | `0x44c` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001a8e130` | `0x7b8` | 1 | uses "`SOCKS5` GSSAPI per-message authentication is not supported." | string in the body |
| `0x7001a8e8e8` | `0x2c` | 3 | reads an environment variable and duplicates its value | body read (batch 227) |
| `0x7001a8e914` | `0x428` | 1 | uses "`password`" | string in the body |
| `0x7001a8ed3c` | `0x78` | 1 | seeks the FILE to end and back with ftell and fseek | body read (batch 227) |
| `0x7001a8edf8` | `0x348` | 0 | uses "`failed to resume file:// transfer`" | string in the body |
| `0x7001a8f140` | `0x44` | 1 | frees the file struct at `+0x1e8` and closes the FILE | body read (batch 227) |
| `0x7001a8f184` | `0x160` | 0 | uses "`Couldn't open file %s`" | string in the body |
| `0x7001a8f2e4` | `0x44` | 0 | releases the file struct at `+0x1e8` and closes the FILE | body read (batch 227) |
| `0x7001a8f560` | `0x3f0` | 1 | uses "SHA-256-SESS" | string in the body |
| `0x7001a8f9c8` | `0x64` | 1 | builds a digest Authorization header from the challenge fields | body read (batch 227) |
| `0x7001a8fa2c` | `0x4d0` | 1 | uses "username="`%s`", realm="`%s`", nonce="`%s`", uri="`%s`", cnonce="`%s`", nc=%08x," | string in the body |
| `0x7001a8fefc` | `0x58` | 0 | uses "`%02x`" | string in the body |
| `0x7001a8ff54` | `0x58` | 0 | uses "`%02x`" | string in the body |
| `0x7001a91230` | `0xcc` | 1 | libcurl code | strings name the library |
| `0x7001a912fc` | `0x84` | 1 | fills the TLS version fields, formatting 1.2.12 at `+0x39e` | body read (batch 227) |
| `0x7001a91624` | `0xd0` | 6 | uses "`CURL_SSL_BACKEND`" | string in the body |
| `0x7001a9180c` | `0x58` | 1 | uses "`Unrecognized parameter value passed via CURLOPT_SSLVERSION`" | string in the body |
| `0x7001a91864` | `0xb0` | 2 | validates option index via `+0x3f8` else logs unrecognized value | body read (batch 227) |
| `0x7001a9218c` | `0x4c` | 0 | initialises `nn::ssl` and reports a failure code | body read (batch 227) |
| `0x7001a921dc` | `0x24` | 0 | uses "`nn::ssl`" | string in the body |
| `0x7001a92200` | `0x8c` | 0 | peeks pending SSL bytes through nnsslConnectionPeek | body read (batch 227) |
| `0x7001a9228c` | `0x50` | 0 | queries nnsslConnectionPending and tears down the connection | body read (batch 227) |
| `0x7001a9238c` | `0x6c` | 5 | formats an `nn::ssl` result into a message buffer | body read (batch 227) |
| `0x7001a923f8` | `0x730` | 1 | runs the TLS handshake after loading the certificate files | body read (batch 227) |
| `0x7001a92b28` | `0xa0` | 0 | reads decrypted bytes from an `nn::ssl` connection | body read (batch 227) |
| `0x7001a92bc8` | `0xa0` | 0 | writes plaintext through nnsslConnectionWrite | body read (batch 227) |
| `0x7001a92c68` | `0x48` | 1 | tests whether a result code came from module `0x7b` | body read (batch 227) |
| `0x7001a92cb0` | `0x58` | 2 | destroys the recorded `nn::ssl` connection | body read (batch 227) |
| `0x7001a92d08` | `0x5c` | 2 | destroys the `nn::ssl` context recorded at `+0x100` | body read (batch 227) |
| `0x7001a92d64` | `0xc0` | 1 | imports one certificate file into an `nn::ssl` context | body read (batch 227) |
| `0x7001a92e24` | `0xe0` | 3 | reads a whole file into a new[] buffer via `nn::fs` | body read (batch 227) |
| `0x7001a92f04` | `0x90` | 2 | imports a certificate file as an `nn::ssl` certificate | body read (batch 227) |
| `0x7001a92f94` | `0x1dc` | 1 | imports every file of a certificate directory | body read (batch 227) |
| `0x7001a93170` | `0x8c` | 1 | imports a CA bundle file into the ssl context | body read (batch 227) |
| `0x7001a931fc` | `0x288` | 2 | uses "`%s://%s%s`" | string in the body |
| `0x7001a93484` | `0xd4` | 1 | copies the console proxy setting into a `0xaa`-byte struct | body read (batch 227) |
| `0x7001a93558` | `0x34` | 6 | converts the system tick into milliseconds and stores it | body read (batch 227) |
| `0x7001a93598` | `0x30` | 1 | forwards a saved va_list to vfprintf | body read (batch 227) |
| `0x7001a93654` | `0x28` | 3 | converts a port to network byte order and stores 16 bits | body read (batch 227) |
| `0x7001a9367c` | `0x28` | 9 | converts a 32-bit address to network byte order | body read (batch 227) |
| `0x7001a936a4` | 0x8 | 4 | converts a 16-bit network value to host order | body read (batch 227) |
| `0x7001a936ac` | 0x8 | 9 | converts a 32-bit network value to host order | body read (batch 227) |
| `0x7001a93840` | `0x238` | 4 | uses "Invalid HTTP header field was received" | string in the body |
| `0x7001a93af8` | `0x34` | 7 | copies `x2` bytes with memcpy and advances the pointer | body read (batch 227) |
| `0x7001a93b2c` | `0x28` | 1 | uses "`unknown`" | string in the body |
| `0x7001a95ea8` | `0x1d8` | 1 | uses "`request HEADERS: max concurrent streams exceeded`" | string in the body |
| `0x7001a96080` | `0x84` | 1 | uses "`response HEADERS: stream_id == 0`" | string in the body |
| `0x7001a96104` | `0x140` | 1 | uses "`HEADERS: no HEADERS allowed from client in reserved state`" | string in the body |
| `0x7001a96244` | `0xac` | 1 | uses "`HEADERS: stream closed`" | string in the body |
| `0x7001a962f0` | `0x158` | 1 | uses "`depend on itself`" | string in the body |
| `0x7001a964bc` | `0xe4` | 1 | uses "`RST_STREAM: stream in idle`" | string in the body |
| `0x7001a96728` | `0x378` | 2 | uses "`SETTINGS: too large SETTINGS_INITIAL_WINDOW_SIZE`" | string in the body |
| `0x7001a96ce0` | `0x1ec` | 1 | uses "`PUSH_PROMISE: invalid promised_stream_id`" | string in the body |
| `0x7001a96ecc` | `0xa0` | 1 | uses "`PING: stream_id != 0`" | string in the body |
| `0x7001a97034` | `0xcc` | 1 | uses "`GOAWAY: invalid last_stream_id`" | string in the body |
| `0x7001a97184` | `0x1ac` | 1 | uses "`WINDOW_UPDATE: window_size_increment == 0`" | string in the body |
| `0x7001a974e8` | `0x18fc` | 3 | uses "unexpected non-CONTINUATION frame or stream_id is invalid" | string in the body |
| `0x7001a98e3c` | `0x17c` | 1 | formats an error via vsnprintf and records code at `+0x1d8` | body read (batch 227) |
| `0x7001a98fb8` | `0x148` | 1 | uses "`DATA: stream in half-closed(remote)`" | string in the body |
| `0x7001a99100` | `0x104` | 1 | uses "`HEADERS: could not unpack`" | string in the body |
| `0x7001a9926c` | `0x58` | 1 | uses "`PUSH_PROMISE: could not unpack`" | string in the body |
| `0x7001a9e974` | `0x718` | 1 | uses "`trailers`" | string in the body |
| `0x7001aa06a8` | `0x68` | 1 | locks the mutex at `+0x528` and reads the `+0x548` field | body read (batch 228) |
| `0x7001aa0710` | `0x120` | 2 | allocates a `0x1f0`-byte thread object and creates the thread | body read (batch 228) |
| `0x7001aa0878` | `0x40` | 4 | destroys the thread, frees `+0x1d0` and the `0x1f0`-byte object | body read (batch 228) |
| `0x7001aa08b8` | `0x12c` | 1 | libcurl code | strings name the library |
| `0x7001aa09e4` | `0xe4` | 0 | sets state 2, signals an event and waits for the thread | body read (batch 228) |
| `0x7001aa0ad4` | `0x64` | 1 | locks the mutex and aborts when the object is uninitialised | body read (batch 228) |
| `0x7001aa0b8c` | `0x7c` | 1 | locks, looks up via `f_7001aa0b38`, signals the event and unlocks | body read (batch 228) |
| `0x7001aa0c08` | `0xc4` | 2 | decrements the `+0x4f4` refcount, signals and waits for the thread | body read (batch 228) |
| `0x7001aa0ccc` | `0x78` | 2 | libcurl code | strings name the library |
| `0x7001aa0d70` | `0x110` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa0e80` | `0xe0` | 1 | uses "`%s(%d) : Proc ID %d callback array pointer is NULL.` " | string in the body |
| `0x7001aa0f60` | `0x6a0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa1620` | `0x540` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa1b60` | `0x1a0` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001aa1d70` | `0x70` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001aa1de0` | `0x90` | 6 | `SCREAM` audio code | strings name the library |
| `0x7001aa1e70` | `0xa0` | 48 | `SCREAM` audio code | strings name the library |
| `0x7001aa1f10` | `0x60` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001aa1f70` | `0x120` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa2090` | `0x120` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa21b0` | `0xa0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa22d0` | `0x80` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa2350` | `0xb0` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001aa2400` | `0xc0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa24c0` | `0x60` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001aa2520` | `0x80` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa25a0` | `0x100` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa26a0` | `0x80` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001aa2720` | `0x70` | 15 | `SCREAM` audio code | strings name the library |
| `0x7001aa2790` | `0x50` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa2800` | `0xd0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa28d0` | `0xc0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa2990` | `0x150` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001aa2ae0` | `0xa0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa2b80` | `0xb0` | 4 | `SCREAM` audio code | strings name the library |
| `0x7001aa2c30` | `0x60` | 3 | calls `f_7001adddf0`(1,1) when `f_7001ad9590` returns non-null | body read (batch 228) |
| `0x7001aa2c90` | `0x40` | 6 | returns 0 when `f_7001ad9590` yields null, else the result | body read (batch 228) |
| `0x7001aa2cd0` | `0x60` | 4 | calls `f_7001addc80`(1,1) when `f_7001ad9590` returns non-null | body read (batch 228) |
| `0x7001aa2d30` | `0x330` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001aa3060` | `0x170` | 9 | `SCREAM` audio code | strings name the library |
| `0x7001aa31d0` | `0xd0` | 19 | `SCREAM` audio code | strings name the library |
| `0x7001aa32a0` | `0x1d0` | 4 | `SCREAM` audio code | strings name the library |
| `0x7001aa3470` | `0x70` | 1 | compares the MIDI status byte (`x20`>>24)&`0x1f` with 6 | body read (batch 228) |
| `0x7001aa34e0` | `0x90` | 1 | reads `LD64[x0]`&`0x1f000000` then calls `f_7001aad110` | body read (batch 228) |
| `0x7001aa3570` | `0xe0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa3650` | `0xf0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa3740` | `0x270` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa39b0` | `0x1f0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa3ba0` | `0x2a0` | 12 | `SCREAM` audio code | strings name the library |
| `0x7001aa3e40` | `0x340` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001aa4180` | `0x1f0` | 1 | uses "`Substream`" | string in the body |
| `0x7001aa4420` | `0x50` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa4500` | `0x280` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa4780` | `0x80` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001aa4840` | `0x150` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001aa49d0` | `0xf0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001aa4ba0` | `0xe0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001aa4d10` | `0xf0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001aa4f40` | `0x230` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001aa51b0` | `0x1a0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001aa53d0` | `0x400` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa57d0` | `0x360` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa5b30` | `0x230` | 1 | uses "Invalid return code (%d) from external waveform callback (nameHash = %" | string in the body |
| `0x7001aa5d60` | `0x70` | 21 | `SCREAM` audio code | strings name the library |
| `0x7001aa5dd0` | `0x140` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001aa5f10` | `0x80` | 13 | `SCREAM` audio code | strings name the library |
| `0x7001aa5f90` | `0x60` | 56 | `SCREAM` audio code | strings name the library |
| `0x7001aa5ff0` | `0x220` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001aa6210` | `0x220` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa64d0` | `0x260` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa6730` | `0x60` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001aa6790` | `0x170` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001aa6900` | `0x100` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa6a00` | `0x150` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001aa6b50` | `0x60` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa6bb0` | `0x220` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa6dd0` | `0x680` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa7450` | `0x170` | 5 | `SCREAM` audio code | strings name the library |
| `0x7001aa75e0` | `0x2f0` | 11 | `SCREAM` audio code | strings name the library |
| `0x7001aa78d0` | `0x140` | 7 | `SCREAM` audio code | strings name the library |
| `0x7001aa7a10` | `0x310` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa7d20` | `0x200` | 27 | `SCREAM` audio code | strings name the library |
| `0x7001aa7f20` | `0x130` | 9 | `SCREAM` audio code | strings name the library |
| `0x7001aa8050` | `0xb0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa8100` | `0x1f0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa8480` | `0xc0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001aa8540` | `0xd0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001aa8790` | `0x4e0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001aa8cf0` | `0x680` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa9370` | `0x1f0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa9560` | `0x2e0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa9840` | `0xf0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aa9930` | `0x2e0` | 0 | uses "`%s(%d) : Invalid voice callback type %d.` " | string in the body |
| `0x7001aa9c10` | `0xe0` | 7 | `SCREAM` audio code | strings name the library |
| `0x7001aa9d80` | `0x210` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001aa9f90` | `0x4b0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aaa4e0` | `0xf0` | 2 | uses "`snd_bfgApplyEffectPreset(): Unknown buss type: %d in preset '%s'.` " | string in the body |
| `0x7001aaa5d0` | `0x3d0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aaa9a0` | `0x110` | 2 | uses "`snd_bfgApplyEffectPreset(): Unable to locate preset '%s'.` " | string in the body |
| `0x7001aaaab0` | `0x390` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aaae40` | `0x520` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aab360` | `0x340` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aab6a0` | `0x350` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aab9f0` | `0x2f0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aac330` | `0xe0` | 1 | uses "snd_ccsInitialize(): Requested number of CCSounds (%d) exceeds the max" | string in the body |
| `0x7001aac410` | `0x160` | 1 | stops a voice via `f_7001adb980` after the `f_7001ad96d0` guard | body read (batch 228) |
| `0x7001aac570` | `0xba0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aad280` | `0x140` | 4 | uses "snd_ccsSetLocalVariable(): CCSound '%s' does not recognize an input pa" | string in the body |
| `0x7001aad3c0` | `0x140` | 2 | uses "snd_ccsSetLocalVariable(): CCSound '%s' does not recognize an input pa" | string in the body |
| `0x7001aad500` | `0x180` | 5 | `SCREAM` audio code | strings name the library |
| `0x7001aad680` | `0x350` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aadd20` | `0x120` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aade40` | `0x120` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aadf60` | `0x2a40` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ab0ca0` | `0x120` | 4 | `SCREAM` audio code | strings name the library |
| `0x7001ab0dc0` | `0x120` | 1 | uses "snd_dictInitialize(): Failed to add list of built-in variables to our " | string in the body |
| `0x7001ab0ef0` | `0x2f0` | 6 | `SCREAM` audio code | strings name the library |
| `0x7001ab11e0` | `0x130` | 15 | `SCREAM` audio code | strings name the library |
| `0x7001ab1310` | `0xc0` | 1 | uses "`By Group`" | string in the body |
| `0x7001ab13d0` | `0x330` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ab1710` | `0xff0` | 7 | `SCREAM` audio code | strings name the library |
| `0x7001ab2760` | `0xa0` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001ab2800` | `0xe0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ab28e0` | `0x160` | 10 | uses "`<not in dictionary>`" | string in the body |
| `0x7001ab2a40` | `0x800` | 4 | `SCREAM` audio code | strings name the library |
| `0x7001ab34e0` | `0x1d0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ab36e0` | `0x180` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ab3940` | `0x120` | 7 | uses "snd_varSetGlobalVariableByIndex(): Attempt to set global at invalid in" | string in the body |
| `0x7001ab3bf0` | `0xd0` | 3 | uses "snd_varGetGlobalVariableByIndex(): Attempt to get global at invalid in" | string in the body |
| `0x7001ab3d00` | `0x900` | 4 | `SCREAM` audio code | strings name the library |
| `0x7001ab4600` | `0xf0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ab46f0` | `0x1e0` | 7 | `SCREAM` audio code | strings name the library |
| `0x7001ab48d0` | `0xf0` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001ab49c0` | `0xd0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ab4c60` | `0x150` | 4 | `SCREAM` audio code | strings name the library |
| `0x7001ab4f60` | `0x310` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001ab5f40` | `0xa0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ab5fe0` | `0x130` | 1 | uses "`/PostExit`" | string in the body |
| `0x7001ab6110` | `0x10e0` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001ab71f0` | `0x2e0` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001ab74d0` | `0x60` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001ab7530` | `0x60` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001ab7590` | `0x1d40` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ab92d0` | `0x16f0` | 0 | uses "`Invalid return code from external waveform callback! (%d)` " | string in the body |
| `0x7001aba9c0` | `0x80` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abaa40` | `0x1b0` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001ababf0` | `0x1a0` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abad90` | `0x150` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abaee0` | `0x150` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abb030` | `0x60` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abb090` | `0x2c0` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abb350` | `0x90` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abb3e0` | `0x200` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abb5e0` | `0xe0` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abb6c0` | `0xc0` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abb780` | `0xd0` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abb850` | `0x4a0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001abbcf0` | `0xe0` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abbdd0` | `0xf0` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abbec0` | `0xf0` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abbfb0` | `0x120` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abc0d0` | `0xc0` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abc190` | `0x130` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001abc2c0` | `0x60` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abc320` | `0x1e0` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abc500` | `0x330` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abc830` | `0xa0` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abc8d0` | `0xd0` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abc9a0` | `0xa0` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abca40` | `0x80` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abcac0` | `0xf0` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abcbb0` | `0x180` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001abcd30` | `0x2a0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001abcfd0` | `0x160` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001abd130` | `0x70` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abd1a0` | `0x70` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abd210` | `0x80` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abd290` | `0x110` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abd3a0` | `0x80` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abd420` | `0xa50` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abde70` | `0xc40` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001abeab0` | `0x530` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001abefe0` | `0x140` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001abf120` | `0x80` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abf1a0` | `0x70` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abf210` | `0x1c0` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abf3d0` | `0x90` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abf460` | `0x90` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abf4f0` | `0x80` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abf570` | `0x80` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abf5f0` | `0x90` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abf680` | `0x100` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abf780` | `0x370` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abfaf0` | `0xc0` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abfbb0` | `0x180` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001abfd30` | `0x360` | 0 | `SCREAM` audio code | strings name the library |

</details>
<details>
<summary><code>0x7001ac0000</code> to <code>0x7001afffff</code> · 308 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7001ac0090` | `0x40` | 0 | uses "(%d) Stream Layer Volumes Grain (grain #%d) in Sound '%s' is no longer" | string in the body |
| `0x7001ac00d0` | `0x340` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ac0410` | `0x190` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001ac05a0` | `0x300` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ac08a0` | `0xbd0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ac1470` | `0x360` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001ac17d0` | `0x310` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001ac1ae0` | `0x170` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001ac1c50` | `0x1a0` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001ac1df0` | `0x420` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ac2210` | `0x130` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ac2340` | `0x2d0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ac2610` | `0x240` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ac2850` | `0x250` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ac2aa0` | `0x400` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ac2ea0` | `0x500` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ac33a0` | `0x560` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ac3900` | `0x150` | 0 | uses " `(Buss configuration system is not initialized.)` " | string in the body |
| `0x7001ac3a50` | `0x2d0` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001ac3d20` | `0x2b0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ac3fd0` | `0x380` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001ac4350` | `0xd0` | 0 | uses "`(%d) ("`%s`") Handle 0x%x, Grain %i: %s` " | string in the body |
| `0x7001ac4420` | `0x310` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ac4730` | `0x490` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ac4bc0` | `0x310` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ac4ed0` | `0x1a0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ac5070` | `0x1b0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ac5220` | `0x190` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ac53b0` | `0x300` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ac56b0` | `0x320` | 1 | uses "snd_DoGrain(): Maximum grains-per-tick limit (%d) reached in sound "`%s`" | string in the body |
| `0x7001ac59d0` | `0x130` | 1 | uses "snd_InitGroupMixer(): Unable to allocate %d bytes for %d max active sn" | string in the body |
| `0x7001ac5b00` | `0x2c0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ac5e10` | `0x140` | 2 | uses "`snd_gmxFindNamedSnapshot(): Group mixer is not initialized!` " | string in the body |
| `0x7001ac5f50` | `0x670` | 1 | uses "snd_gmxActivateSnapshotByIndex(): Snapshot 0 cannot be explicitly acti" | string in the body |
| `0x7001ac65c0` | `0x1a0` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001ac6760` | `0x110` | 2 | uses "`snd_gmxFindNamedSnapshot(): Group mixer is not initialized!` " | string in the body |
| `0x7001ac6870` | `0x400` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ac6d70` | `0x40` | 1 | uses "`snd_gmxGetActiveSnapshotCount(): Group mixer is not initialized!` " | string in the body |
| `0x7001ac6db0` | `0xd0` | 1 | uses "`snd_gmxGetActiveSnapshotNames(): Bad parameter!` " | string in the body |
| `0x7001ac6e80` | `0xa0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ac6f20` | `0x90` | 1 | uses "`snd_gmxFindNamedSnapshot(): Group mixer is not initialized!` " | string in the body |
| `0x7001ac7340` | `0x5b0` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001ac78f0` | `0x2c0` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001ac7bb0` | `0x160` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001ac8144` | `0x6c` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001ac8d84` | `0x1ec` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001ac8ff8` | `0x204` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001ac95cc` | `0x3e4` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ac9ad0` | `0x1e0` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001ac9cb0` | `0xf0` | 5 | `SCREAM` audio code | strings name the library |
| `0x7001ac9da0` | `0x240` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ac9fe0` | `0x250` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001acb120` | `0x40` | 1 | uses "`Unknown`" | string in the body |
| `0x7001acb160` | `0x30` | 1 | uses "`Unknown`" | string in the body |
| `0x7001acb2f0` | `0x90` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001acb380` | `0x210` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001acb6b0` | `0x550` | 1 | uses "Xbox One" | string in the body |
| `0x7001acbc60` | `0x250` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001acbeb0` | `0x230` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001acc0e0` | `0x110` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001acc1f0` | `0x1c0` | 1 | uses "`%s(%d) : Unable to find start of bank in memory. Handle %x` " | string in the body |
| `0x7001acc640` | `0x310` | 5 | `SCREAM` audio code | strings name the library |
| `0x7001acc950` | `0x160` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001accc90` | `0xb8` | 6 | uses "`SndLocalVarLUT::AddVariable(): Lookup table size (%d) exceeded.` " | string in the body |
| `0x7001accd48` | `0x68` | 3 | uses "`SndLocalVarLUT::AddVariableNoSort(): Lookup table size (%d) exceeded.` " | string in the body |
| `0x7001acce60` | `0x1c0` | 1 | uses "snd_midiProcessHandler(): `WARNING`: Terminating a looping Note/Sound be" | string in the body |
| `0x7001acd2d0` | `0x4b0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001acd780` | `0x420` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001acdba0` | `0xa0` | 5 | `SCREAM` audio code | strings name the library |
| `0x7001acdc40` | `0x100` | 5 | uses "`MIDI_Tempo`" | string in the body |
| `0x7001acde30` | `0xd0` | 1 | uses "snd_midiInitialize(): Requested number of MIDISounds (%d) exceeds the " | string in the body |
| `0x7001acdf00` | `0x860` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001acf1d0` | `0x2c0` | 1 | uses "InitializeModulationMapper(): Failed to allocate memory block for modu" | string in the body |
| `0x7001acf490` | `0xd00` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ad0190` | `0x1854` | 1 | uses "SndModulationManager::UpdateMappings - Destination exists, mod source " | string in the body |
| `0x7001ad1eb0` | `0x5d0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ad2480` | `0x5d0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ad2a50` | `0x220` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ad2c70` | `0x1c0` | 2 | uses "SndModulationManager::NotifyMappedVariableSet - SndHandle is null and " | string in the body |
| `0x7001ad3250` | `0x820` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ad3a70` | `0x330` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ad3da0` | `0x1b0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ad3f7c` | `0x1b0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ad412c` | `0x244` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ad4370` | `0x140` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ad44b0` | `0x280` | 2 | uses "ParamTracker::WaitForSyncEvent(): Sync Unit is a custom named marker, " | string in the body |
| `0x7001ad4730` | `0x14c` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ad487c` | `0x1f4` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ad4abc` | `0x134` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ad4bf0` | `0x1b4` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ad4e14` | `0x128` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ad4f3c` | `0x1b0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ad515c` | `0x128` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ad5284` | `0x1b4` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ad54c0` | `0x48` | 1 | uses "`(none)`" | string in the body |
| `0x7001ad5508` | `0x80` | 1 | uses "`(untitled)`" | string in the body |
| `0x7001ad5610` | `0x2b0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ad5930` | `0xc0` | 8 | uses "`(none)`" | string in the body |
| `0x7001ad59f0` | `0x4a8` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ad5e98` | `0x78` | 1 | uses "PlaylistProcessor::Start(): Cannot find starting marker or section '%s" | string in the body |
| `0x7001ad5f10` | `0x140` | 2 | parses playlist spec string via strchr/strcmp and mode byte `+0x5` | body read (batch 229) |
| `0x7001ad6050` | `0x70` | 1 | resets stream state: memset, stores 1 at `+0xcf0`, tail `f_7001ad63fc` | body read (batch 229) |
| `0x7001ad60d0` | `0x200` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ad63d8` | `0x24` | 0 | destructor: calls `f_7001ad6300` then frees the object | body read (batch 229) |
| `0x7001ad63fc` | `0x2bc` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001ad66b8` | `0x30c` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ad69c4` | `0xf8` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ad6ae0` | `0xe0` | 1 | copies name with `f_7001ad9350` then splits at backslash | body read (batch 229) |
| `0x7001ad6bc0` | `0x150` | 1 | parses backslash-separated path parts with strchr and strcmp | body read (batch 229) |
| `0x7001ad6d10` | `0x2e0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ad7208` | `0x24` | 0 | destructor: calls `f_7001ad71d0` then frees the object | body read (batch 229) |
| `0x7001ad722c` | `0x3f8` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ad7788` | `0x24` | 0 | destructor: calls `f_7001ad7754` then frees the object | body read (batch 229) |
| `0x7001ad78f8` | `0x70` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001ad7970` | `0x2d0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ad7c40` | `0x250` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ad7f90` | `0x1c0` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001ad8150` | `0x13c` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ad8360` | `0x1f0` | 1 | computes an angle with atan2f over the `+0x984` table | body read (batch 229) |
| `0x7001ad8550` | `0x160` | 1 | converts a level with log10f using the `+0x984` table | body read (batch 229) |
| `0x7001ad86b0` | `0x290` | 6 | `SCREAM` audio code | strings name the library |
| `0x7001ad8a10` | `0x310` | 6 | `SCREAM` audio code | strings name the library |
| `0x7001ad8d20` | `0x270` | 1 | computes magnitude: log2f, fused multiply-add, square root | body read (batch 229) |
| `0x7001ad9090` | `0xf0` | 420 | formats a message with vsnprintf into a stack buffer | body read (batch 229) |
| `0x7001ad9180` | `0xf0` | 1 | formats a log message with vsnprintf via sink `+0x928` | body read (batch 229) |
| `0x7001ad9270` | `0xe0` | 17 | formats a log message with vsnprintf from varargs | body read (batch 229) |
| `0x7001ad9350` | `0x30` | 19 | bounded string copy: strncpy then NUL at length-1 | body read (batch 229) |
| `0x7001ad9380` | `0x70` | 2 | copies a string only when strlen fits the limit | body read (batch 229) |
| `0x7001ad93f0` | `0xa0` | 6 | formats a message from a built va_list with vsnprintf | body read (batch 229) |
| `0x7001ad9490` | `0x50` | 2 | returns text after the last backslash using strrchr | body read (batch 229) |
| `0x7001ad94e0` | `0x80` | 3 | uses "`%08lX-%04hX-%04hX-%02hhX%02hhX-%02hhX%02hhX%02hhX%02hhX%02hhX%02hhX`" | string in the body |
| `0x7001ad9590` | `0x140` | 48 | `SCREAM` audio code | strings name the library |
| `0x7001ad96d0` | `0x240` | 20 | uses "`%s(%d) : Attempt to stop an inactive handler.` " | string in the body |
| `0x7001ad9910` | `0x1e0` | 4 | `SCREAM` audio code | strings name the library |
| `0x7001ad9ba0` | `0x900` | 8 | `SCREAM` audio code | strings name the library |
| `0x7001ada660` | `0x9b0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001adb210` | `0x100` | 3 | uses "	`Inner Cone Angle (%d) is > Outer Outer Cone Angle (%d)` " | string in the body |
| `0x7001adb310` | `0x1e0` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001adb4f0` | `0x490` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001adb980` | `0x570` | 4 | `SCREAM` audio code | strings name the library |
| `0x7001adbef0` | `0x3d0` | 1 | uses "`%s(%d) : Inactive handler with effects.` " | string in the body |
| `0x7001adc300` | `0x320` | 5 | `SCREAM` audio code | strings name the library |
| `0x7001adc680` | `0x6f0` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001adcd70` | `0x70` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001adcde0` | `0x90` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001adce70` | `0xa0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001add0a0` | `0x430` | 4 | `SCREAM` audio code | strings name the library |
| `0x7001add4e0` | `0x470` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001add950` | `0x130` | 5 | `SCREAM` audio code | strings name the library |
| `0x7001addad0` | `0x90` | 7 | `SCREAM` audio code | strings name the library |
| `0x7001addb60` | `0x90` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001addc80` | `0xf0` | 5 | `SCREAM` audio code | strings name the library |
| `0x7001addd70` | `0x80` | 6 | `SCREAM` audio code | strings name the library |
| `0x7001adddf0` | `0x120` | 4 | `SCREAM` audio code | strings name the library |
| `0x7001ade0c0` | `0x90` | 9 | `SCREAM` audio code | strings name the library |
| `0x7001ade150` | `0x90` | 4 | `SCREAM` audio code | strings name the library |
| `0x7001ade230` | `0x160` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ade390` | `0x120` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ade4b0` | `0x150` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ade760` | `0x6c0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001adee20` | `0xd0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001adeef0` | `0x220` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001adf110` | `0xe0` | 8 | `SCREAM` audio code | strings name the library |
| `0x7001adf1f0` | `0x80` | 4 | `SCREAM` audio code | strings name the library |
| `0x7001adf440` | `0x80` | 4 | `SCREAM` audio code | strings name the library |
| `0x7001adf4c0` | `0x150` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001adf610` | `0x110` | 8 | `SCREAM` audio code | strings name the library |
| `0x7001adf750` | `0x130` | 1 | uses "`%s(%d) : A valid memory allocation method was not passed in.` " | string in the body |
| `0x7001adf880` | `0xe0` | 16 | `SCREAM` audio code | strings name the library |
| `0x7001adf960` | `0x80` | 10 | `SCREAM` audio code | strings name the library |
| `0x7001adf9e0` | `0xd0` | 6 | `SCREAM` audio code | strings name the library |
| `0x7001adfab0` | `0x1b0` | 4 | `SCREAM` audio code | strings name the library |
| `0x7001adfc60` | `0x150` | 1 | lowercases a NUL-terminated string in place with tolower | body read (batch 229) |
| `0x7001adfdb0` | `0x170` | 1 | copies at most `x2` chars, lowercasing each with tolower | body read (batch 229) |
| `0x7001ae00a0` | `0x2a0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ae0750` | `0x34` | 1 | resets stream: memset `0x218` bytes at `+0xdb8`, clears flags | body read (batch 229) |
| `0x7001ae0880` | `0xfc` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ae097c` | `0xcc` | 1 | uses "TransitionMgr::BeginPlaylistDefinition(): Cannot begin playlist defini" | string in the body |
| `0x7001ae0a48` | `0x84` | 5 | uses "TransitionMgr::AddPlaylistItem(): Cannot add %s (grain #%d) in Sound '" | string in the body |
| `0x7001ae0acc` | `0x88` | 1 | uses "TransitionMgr::EndPlaylistDefinition(): Playlist processor failed to s" | string in the body |
| `0x7001ae0b54` | `0x538` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001ae108c` | `0x108` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ae12f8` | `0xfc` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ae1424` | `0x68` | 1 | matches name at `+0x3f0` with strncmp when `+0x400` is 1 | body read (batch 229) |
| `0x7001ae1670` | `0x2a0` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001ae1910` | `0x330` | 5 | `SCREAM` audio code | strings name the library |
| `0x7001ae1c40` | `0x80` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001ae1cc0` | `0x310` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ae1ff0` | `0x9e0` | 1 | uses "snd_InitVoiceAllocator(): Unable to allocate %d bytes required for a p" | string in the body |
| `0x7001ae2a10` | `0x80` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ae2a90` | `0x80` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001ae2b10` | `0x80` | 5 | `SCREAM` audio code | strings name the library |
| `0x7001ae2b90` | `0x80` | 5 | `SCREAM` audio code | strings name the library |
| `0x7001ae2c10` | `0x100` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001ae2d10` | `0x100` | 4 | `SCREAM` audio code | strings name the library |
| `0x7001ae2e10` | `0xb60` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001ae3970` | `0x130` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001ae3aa0` | `0xc0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ae3b60` | `0x120` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001ae3c80` | `0x290` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001ae3f10` | `0x1a0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ae40b0` | `0x1a0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ae4250` | `0x250` | 6 | `SCREAM` audio code | strings name the library |
| `0x7001ae44a0` | `0x110` | 6 | `SCREAM` audio code | strings name the library |
| `0x7001ae45b0` | `0x40` | 2 | memsets a `0xff` bitmap at `+0xdf8` sized from `+0xd20` | body read (batch 229) |
| `0x7001ae45f0` | `0x110` | 6 | `SCREAM` audio code | strings name the library |
| `0x7001ae4700` | `0x110` | 8 | `SCREAM` audio code | strings name the library |
| `0x7001ae4810` | `0x110` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001ae4920` | `0xe0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ae4a00` | `0x100` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ae4ec0` | `0xe0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ae4fa0` | `0xd0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ae5070` | `0xc0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ae5130` | `0xc0` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001ae51f0` | `0x270` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ae54e0` | `0x4a0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ae5980` | `0x110` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ae5a90` | `0x690` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ae6120` | `0x380` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ae64a0` | `0x5f0` | 4 | `SCREAM` audio code | strings name the library |
| `0x7001ae6a90` | `0x390` | 4 | `SCREAM` audio code | strings name the library |
| `0x7001ae6e20` | `0x200` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ae7250` | `0xea0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ae80f0` | `0xd40` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ae8e30` | `0x380` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ae91b0` | `0x100` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ae9460` | `0x2a0` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001ae9770` | `0x1b8` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001ae9928` | `0x18` | 0 | runs `StandardAllocator` teardown when the flag byte +0 is set | body read (batch 229) |
| `0x7001ae9940` | `0x20` | 3 | gets the current thread id and scales it by `0x3e8` | body read (batch 229) |
| `0x7001ae9970` | `0x50` | 1 | allocates `0x20` bytes and initializes a recursive mutex | body read (batch 229) |
| `0x7001ae99c0` | `0x20` | 1 | try-locks the mutex, returns 0 when the lock was taken | body read (batch 229) |
| `0x7001ae99e0` | `0x30` | 1 | locks the mutex and returns whether this thread holds it | body read (batch 229) |
| `0x7001ae9a10` | `0x20` | 1 | unlocks the mutex and returns 1 | body read (batch 229) |
| `0x7001ae9d10` | `0x50` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ae9d60` | `0x30` | 2 | uses "`INVALID!`" | string in the body |
| `0x7001ae9d90` | `0x30` | 1 | uses "`INVALID!`" | string in the body |
| `0x7001ae9e20` | `0xc0` | 2 | uses "`LR2 Convolution Reverb`" | string in the body |
| `0x7001aea120` | `0x2b0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aea400` | `0x1a0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aea770` | `0x1d0` | 4 | uses "`snd_SynthIRPackGetIRByHash(): Unable to find IR '%s'` " | string in the body |
| `0x7001aea940` | `0xb0` | 2 | uses "`snd_SynthIRPackGetIR(): IR name is %s.` " | string in the body |
| `0x7001aea9f0` | `0x18c` | 1 | uses "`snd_SynthIRPackGetIR(): IR name is %s.` " | string in the body |
| `0x7001aeabf0` | `0x430` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aeb020` | `0x100` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001aeb120` | `0x360` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001aeb480` | `0x180` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aeb6d0` | `0x220` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aebfd0` | `0x1df0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aedea0` | `0x650` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001aee4f0` | `0x9a0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001aeee90` | `0x1140` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001aeffd0` | `0x1a00` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001af2170` | `0x1bd0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001af3f90` | `0x450` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001af4630` | `0x450` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001af50e0` | `0x900` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001af59e0` | `0xb0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001af5b90` | `0x100` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001af5c90` | `0x9c` | 0 | uses "`NCA::Plugin`" | string in the body |
| `0x7001af5d70` | `0x30` | 4 | uses "`Unknown`" | string in the body |
| `0x7001af5da0` | `0x1e0` | 7 | `SCREAM` audio code | strings name the library |
| `0x7001af5f80` | `0x3d0` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001af6350` | `0xd0` | 1 | uses "`snd_SynthGetEffectHandlerByBuss(): Invalid aux buss (%d)!` " | string in the body |
| `0x7001af6420` | `0x140` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001af6560` | `0xf0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001af6650` | `0x350` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001af6a60` | `0x870` | 1 | uses "`snd_SynthEffectCreate(): Too many effect instances!` " | string in the body |
| `0x7001af72d0` | `0x240` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001af7510` | `0x470` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001af7980` | `0x410` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001af7d90` | `0x190` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001af7f20` | `0x410` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001af8330` | `0x220` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001af8550` | `0x190` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001af86e0` | `0xb0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001af8790` | `0x230` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001af89c0` | `0x750` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001af9110` | `0x710` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001af9820` | `0x580` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001af9f00` | `0x2d0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001afa1d0` | `0x360` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001afa530` | `0x280` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001afa7b0` | `0x100` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001afa8c0` | `0xa0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001afa960` | `0x100` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001afaa60` | `0xd0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001afab30` | `0x180` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001afacb0` | `0x470` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001afb120` | `0x330` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001afb450` | `0x6e0` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001afbb30` | `0x120` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001afbc50` | `0x150` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001afbda0` | `0x260` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001afc000` | `0x290` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001afc290` | `0x170` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001afc400` | `0x1b0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001afc5b0` | `0x650` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001afcc00` | `0x13e0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001afdfe0` | `0x220` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001afe200` | `0x11a0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aff3a0` | `0x2e0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001aff680` | `0x370` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001aff9f0` | `0x280` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001affc70` | `0xb0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001affd20` | `0x110` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001affe30` | `0x140` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001afff70` | `0x220` | 1 | `SCREAM` audio code | strings name the library |

</details>
<details>
<summary><code>0x7001b00000</code> to <code>0x7001b3ffff</code> · 191 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7001b00190` | `0x290` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b00420` | `0x5c0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b009e0` | `0x13d0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b01db0` | `0x170` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b01f20` | `0x1a0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b020c0` | `0x2f0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b023b0` | `0x11a0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b03550` | `0x110` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b03660` | `0x190` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b037f0` | `0x1b0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b039a0` | `0x260` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b03c00` | `0x140` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b03d40` | `0x360` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001b040a0` | `0x280` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b04320` | `0x3d0` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001b046f0` | `0x670` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b04d60` | `0x200` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b04f60` | `0x240` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b051a0` | `0x160` | 1 | uses "GetNCASystem()->SetMixToMainLevel( kOutputPort1_PadSpeaker, mixToMainD" | string in the body |
| `0x7001b05300` | `0x240` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b05540` | `0x400` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b05940` | `0x6a0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b05fe0` | `0x14d0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b074b0` | `0x3d0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b07880` | `0x1290` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b08b10` | `0x280` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b08d90` | `0x2f0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b09080` | `0x670` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001b096f0` | `0xf0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b097e0` | `0x60` | 1 | uses "`synthClientBatch`" | string in the body |
| `0x7001b09840` | `0x60` | 19 | `SCREAM` audio code | strings name the library |
| `0x7001b098a0` | `0x60` | 20 | `SCREAM` audio code | strings name the library |
| `0x7001b09900` | `0x70` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001b09970` | `0x100` | 0 | uses "`WWS LOG %s: Log Message in: %s @ Line %d: Component: %s`" | string in the body |
| `0x7001b09ae4` | `0x31c` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b09e24` | `0x33c` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b0a3d0` | `0x470` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001b0a840` | `0x490` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b0acd0` | `0x3c0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b0b090` | `0x4b4` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001b0b544` | `0x8c` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b0b5d0` | `0x360` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001b0b930` | `0x170` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001b0baa0` | `0x2f0` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001b0bd90` | `0x360` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b0c0f0` | `0xb80` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b0cc70` | `0x26c0` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001b10100` | `0x84` | 1 | signals and waits on the event pair at `+0xfe8` | body read (batch 229) |
| `0x7001b10184` | `0x48` | 88 | acquires the synth lock for current thread id, checks `+0x998` | body read (batch 229) |
| `0x7001b101cc` | `0x90` | 88 | `SCREAM` audio code | strings name the library |
| `0x7001b10670` | `0x2100` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b12770` | `0xd60` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b13890` | `0x77a0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b1b030` | `0x2c0` | 1 | uses "`Premaster Submix:%02d`" | string in the body |
| `0x7001b1b2f0` | `0xb70` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b1be60` | `0x1a0` | 1 | uses "`Seismix Stereo Generator`" | string in the body |
| `0x7001b1cfe0` | `0x330` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b1d3f0` | `0x210` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b1d600` | `0x184` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b1d7f0` | `0x90` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b1d880` | `0x150` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001b1d9d0` | `0x210` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b1dc00` | `0xd0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b1dcd0` | `0x2c0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b1dfc0` | `0x3b0` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001b1e370` | `0x1cb4` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b200f0` | `0xc0` | 10 | `SCREAM` audio code | strings name the library |
| `0x7001b20670` | `0xa80` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001b210f0` | `0x480` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001b21570` | `0xb0` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001b21630` | `0xd0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b21700` | `0xd0` | 2 | uses "`snd_SynthSilenceVoice(): Invalid voice context.` " | string in the body |
| `0x7001b217d0` | `0xe0` | 1 | uses "`snd_SynthKeyOffVoice(): Invalid voice context.` " | string in the body |
| `0x7001b218b0` | `0x170` | 2 | uses "`snd_SynthKeyOnVoice(): Invalid voice context.` " | string in the body |
| `0x7001b21a20` | `0x1a0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b21bc0` | `0x1a0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b21d80` | `0x280` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b22000` | `0x180` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b22180` | `0xbe0` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001b22d60` | `0x6d0` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001b23480` | `0x1330` | 4 | `SCREAM` audio code | strings name the library |
| `0x7001b247b0` | `0x340` | 2 | uses "`ERROR: illegal filter index: %i` " | string in the body |
| `0x7001b25820` | `0xc0` | 7 | `SCREAM` audio code | strings name the library |
| `0x7001b258e0` | `0x670` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001b25f50` | `0x270` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b261c0` | `0x130` | 1 | uses "`ERROR: illegal aux send index: %i` " | string in the body |
| `0x7001b262f0` | `0x130` | 1 | uses "`ERROR: illegal flexible send index: %i` " | string in the body |
| `0x7001b26420` | `0x180` | 4 | `SCREAM` audio code | strings name the library |
| `0x7001b265a0` | `0x1b0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b26750` | `0x130` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b26880` | `0x90` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b26910` | `0x214` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b26b24` | `0x8c` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b26bb0` | `0x5f0` | 2 | uses "`Changing playback mode is disabled while capturing output.` " | string in the body |
| `0x7001b271c0` | `0x1f0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b27f80` | `0x420` | 1 | guarded static init writing 0xb into the object at `+0x360` | body read (batch 229) |
| `0x7001b283a0` | `0x7c0` | 1 | guarded static init of the object at `+0x368` with tag `0x14` | body read (batch 229) |
| `0x7001b28b60` | `0x7c0` | 1 | guarded static init of the object at `+0x370` with tag `0x14` | body read (batch 229) |
| `0x7001b29320` | `0x110` | 1 | guarded static init of the object at `+0x348`, clears `+0xd8` | body read (batch 229) |
| `0x7001b29430` | `0x1e0` | 1 | guarded static init writing 0xf, stores at `+0x5c0` | body read (batch 229) |
| `0x7001b2a360` | `0x180` | 1 | guarded static init of the object at `+0x400`, clears `+0x228` | body read (batch 229) |
| `0x7001b2a4e0` | `0x180` | 1 | guarded static init of the object at `+0x410`, clears `+0x2d0` | body read (batch 229) |
| `0x7001b2a660` | `0x180` | 1 | guarded static init of the object at `+0x418`, clears `+0x378` | body read (batch 229) |
| `0x7001b2a7e0` | `0x1f0` | 1 | guarded static init of the object at `+0x340`, clears `+0x560` | body read (batch 229) |
| `0x7001b2a9d0` | `0xb0` | 1 | guarded static init of the object at `+0x350`, clears `+0x28` | body read (batch 229) |
| `0x7001b2aa80` | `0xc0` | 1 | guarded static init of the object at `+0x358` with tag 2 | body read (batch 229) |
| `0x7001b2b340` | `0x40` | 1 | memsets `0x280` bytes and clears the mp3 waveform header | body read (batch 229) |
| `0x7001b2b3e0` | `0x2d0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b2b6b0` | `0x110` | 5 | `SCREAM` audio code | strings name the library |
| `0x7001b2b7c0` | `0xb0` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001b2b8c0` | `0x1b0` | 1 | parses an MP3 frame header: `x2` `0x28`, bytes `0xff` `0xfb` | body read (batch 229) |
| `0x7001b2ba70` | `0x520` | 1 | uses "`%s(%d) : ERROR MP3 EXT WAVEFORM -- Bad file interface.` " | string in the body |
| `0x7001b2c200` | `0x250` | 1 | uses "`%s(%d) : ERROR MP3 EXT WAVEFORM -- Bad file interface.` " | string in the body |
| `0x7001b2c7d0` | `0x280` | 1 | uses "`GameData_01`" | string in the body |
| `0x7001b2ca50` | `0x1c0` | 0 | uses "`%s(%d) : ERROR MP3 EXT WAVEFORM -- Bad file interface.` " | string in the body |
| `0x7001b2cc10` | `0x320` | 1 | uses "`%s(%d) : ERROR MP3 EXT WAVEFORM -- Bad file interface.` " | string in the body |
| `0x7001b2d290` | `0x120` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001b2d440` | `0xf0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b2d530` | `0x110` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001b2d640` | `0x1e0` | 1 | uses "`Measure %d Beat %d, Midi markup register index invalid.` " | string in the body |
| `0x7001b2da20` | `0x510` | 1 | uses "`ProcessMarkerEvent(): Maximum limit of %d MIDI marker events reached.` " | string in the body |
| `0x7001b2df60` | `0x2e0` | 1 | advances the MIDI byte cursor, handles `0xf0`/`0xff` via `f_7001b2da20` | body read (batch 229) |
| `0x7001b2e5e0` | `0x1a0` | 4 | uses "`%s(%d) : ERROR invalid MIDI file header.` " | string in the body |
| `0x7001b2e940` | `0x60` | 6 | uses "`ERROR: sndi_MySynthUnlock: Attempt to unlock when not locked!` " | string in the body |
| `0x7001b2e9a0` | `0xc0` | 5 | uses "%s(%d) : `ERROR` non SndStream handle 0x%08X passed to SndStream functio" | string in the body |
| `0x7001b2ea60` | `0x110` | 11 | uses "`%s(%d) : ERROR SndStream 0x%08X handle not top of tree.` " | string in the body |
| `0x7001b2eba0` | `0xa0` | 1 | uses "%s(%d) : sndsi_FreeStreamBuffer: but not owner or thief! streamHandler" | string in the body |
| `0x7001b2ec40` | `0x70` | 1 | frees the pointer at `+0xf30` then formats into buffer `+0xa3e` | body read (batch 229) |
| `0x7001b2ecb0` | `0x1b0` | 1 | uses "`extraStreamsForStealing`" | string in the body |
| `0x7001b2ee60` | `0x570` | 1 | uses "MP3 External Waveform Init failed." | string in the body |
| `0x7001b2fe80` | `0x320` | 2 | uses "`%s(%d) ERROR Could not allocate enough stream handlers.` " | string in the body |
| `0x7001b301a0` | `0x5a0` | 2 | copies stream data with memcpy over the `+0xaf0` buffer | body read (batch 229) |
| `0x7001b30740` | `0x320` | 2 | uses "%s(%d) : sndsi_FreeStreamBuffer: but not owner or thief! streamHandler" | string in the body |
| `0x7001b30a90` | `0x270` | 5 | uses "`ERROR` SndFileInterface missing m_pFileAsyncIsOpenComplete ! " | string in the body |
| `0x7001b30d00` | `0x790` | 3 | uses "`Warning: Invalid fileParams.` " | string in the body |
| `0x7001b31560` | `0x440` | 1 | uses "%s(%d) : `ERROR` invalid SndTransitionParams.fadeInOffset " | string in the body |
| `0x7001b319a0` | `0x1e0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b31c20` | `0xe0` | 1 | uses "`%s(%d) : queueIndex limit exceeded.` " | string in the body |
| `0x7001b31d00` | `0x620` | 2 | uses "`%s(%d) : ERROR Zero latency failed to parse file info %s`  " | string in the body |
| `0x7001b32320` | `0x240` | 2 | uses "`ERROR: sndi_MySynthUnlock: Attempt to unlock when not locked!` " | string in the body |
| `0x7001b32560` | `0xa0` | 2 | uses "`ERROR: sndi_MySynthUnlock: Attempt to unlock when not locked!` " | string in the body |
| `0x7001b32600` | `0x140` | 1 | uses "`ERROR: sndi_MySynthUnlock: Attempt to unlock when not locked!` " | string in the body |
| `0x7001b32740` | `0x1a0` | 1 | uses "`ERROR: sndi_MySynthUnlock: Attempt to unlock when not locked!` " | string in the body |
| `0x7001b328e0` | `0x180` | 2 | uses "`ERROR: sndi_MySynthUnlock: Attempt to unlock when not locked!` " | string in the body |
| `0x7001b32a60` | `0x280` | 8 | uses "`ERROR: sndi_MySynthUnlock: Attempt to unlock when not locked!` " | string in the body |
| `0x7001b32ce0` | `0x150` | 1 | uses "`ERROR: sndi_MySynthUnlock: Attempt to unlock when not locked!` " | string in the body |
| `0x7001b32e30` | `0x200` | 0 | uses "`ERROR: sndi_MySynthUnlock: Attempt to unlock when not locked!` " | string in the body |
| `0x7001b33030` | `0x170` | 1 | uses "`ERROR: sndi_MySynthUnlock: Attempt to unlock when not locked!` " | string in the body |
| `0x7001b331a0` | `0x1c0` | 0 | uses "`ERROR: sndi_MySynthUnlock: Attempt to unlock when not locked!` " | string in the body |
| `0x7001b334a0` | `0x210` | 1 | uses "`ERROR` SndFileInterface missing m_pFileAsyncIsOpenComplete ! " | string in the body |
| `0x7001b33700` | `0x140` | 1 | uses "snd_SetXVAGChunkHandler(): This function may only be called after SndS" | string in the body |
| `0x7001b33a10` | `0x70` | 2 | uses "`%s(%d) : Double node not in list!` " | string in the body |
| `0x7001b33ae0` | `0xa0` | 3 | uses "`%s(%d) : Double node not in list!` " | string in the body |
| `0x7001b33b80` | `0x70` | 4 | uses "`%s(%d) : Double node not initialized!` " | string in the body |
| `0x7001b33bf0` | `0x90` | 1 | uses "`%s(%d) : Double node not initialized!` " | string in the body |
| `0x7001b33d00` | `0xe0` | 1 | clears a `0x7a8`-byte buffer and sets field `+0x2b8` | body read (batch 229) |
| `0x7001b34010` | `0x40` | 1 | memsets `0x218` bytes, resets slots, stores `x19` at +0 | body read (batch 229) |
| `0x7001b34870` | `0x310` | 1 | uses "`%s(%d) : ERROR MIDI file size exceeds max size of %d bytes.` " | string in the body |
| `0x7001b34c00` | `0x950` | 1 | uses "`%s(%d) : ERROR File read failed.` " | string in the body |
| `0x7001b35550` | `0xf90` | 1 | uses "`Chunk size error in WAV.` " | string in the body |
| `0x7001b364e0` | `0x1170` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b37650` | `0x480` | 1 | uses "`%s(%d) : ERROR MP3 file seek error: %s` " | string in the body |
| `0x7001b37ad0` | `0x2b0` | 1 | uses "`%s(%d) : File format error.` " | string in the body |
| `0x7001b37d80` | `0xd0` | 1 | checks MP3 sync bytes `0xff`/`0xfb` then sets the cursor `+0x10` | body read (batch 229) |
| `0x7001b37e50` | `0x1e0` | 1 | uses "`%s(%d) : ERROR OFL is missing. Use -oofl option with xvag.` " | string in the body |
| `0x7001b38030` | `0x90` | 1 | uses "%s(%d) : Due to its VBR nature, XVAG AAC supports only a single bitstr" | string in the body |
| `0x7001b380c0` | `0x1c0` | 1 | uses "%s(%d) : `WARNING` - only 1 Opus frame with %d PCM frames in last interl" | string in the body |
| `0x7001b38280` | `0x1a0` | 1 | uses "`%s(%d) Expected RIFF header, but did not find it!` " | string in the body |
| `0x7001b38420` | `0x4d0` | 1 | uses "`%s(%d) : ERROR MP3 OFL file read failed. %s` " | string in the body |
| `0x7001b38950` | `0x70` | 0 | virtual read: memcpy min(`x2`, remaining) bytes from `+0x10` | body read (batch 229) |
| `0x7001b38a10` | `0x50` | 0 | virtual write: memcpy `x3` bytes bounded by capacity at +0 | body read (batch 229) |
| `0x7001b39150` | `0x3a0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b39590` | `0x2660` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b3bda0` | `0xc0` | 0 | uses "`userContext: %d` " | string in the body |
| `0x7001b3bf90` | `0x170` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001b3c100` | `0x270` | 3 | resolves the stream handle then applies an exp2f gain ramp | body read (batch 229) |
| `0x7001b3c370` | `0x930` | 3 | uses "`Stream`" | string in the body |
| `0x7001b3cca0` | `0x1a0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b3ce40` | `0x230` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b3d1c0` | `0x180` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b3d7c0` | `0x960` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001b3e120` | `0x890` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001b3eaf0` | `0x1e0` | 1 | uses "`WARNING` %s: locationDelta = %d is too big, voiceLocation = 0x%08X, pre" | string in the body |
| `0x7001b3ecd0` | `0xb0` | 1 | uses "`[%d]: SndStream: File I/O traffic causing underflow. Rebuffering...` " | string in the body |
| `0x7001b3ed80` | `0x150` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b3f030` | `0x610` | 2 | uses "sndsi_ParseFileInfo() `ERROR`: ENTRY midi marker event should always fal" | string in the body |
| `0x7001b3f640` | `0xc0` | 1 | uses "`%s(%d) : ERROR Unrecognized MIDI buffer at %p.` " | string in the body |
| `0x7001b3f7d0` | `0x1f0` | 1 | uses "`[%d]: sndsi_OpenAsyncFilePlayer found master at %p file handle is %p` " | string in the body |
| `0x7001b3f9c0` | `0x2e0` | 1 | uses "`%s(%d) : ERROR AsyncIsReadComplete failed on %s` " | string in the body |
| `0x7001b3fca0` | `0x100` | 1 | uses "`%s(%d) : ERROR Unrecognized MIDI buffer at %p.` " | string in the body |
| `0x7001b3fda0` | `0x5d0` | 2 | uses "`%s(%d) : sndi_FreeStreamHandler: voice still allocated! %d` " | string in the body |

</details>
<details>
<summary><code>0x7001b40000</code> to <code>0x7001b7ffff</code> · 81 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7001b403f0` | `0xf60` | 2 | uses "lobal azimuth variable %s! " | string in the body |
| `0x7001b41350` | `0x150` | 1 | uses "`ERROR`: CueToTime is not currently supported for AAC or VBR Opus stream" | string in the body |
| `0x7001b41610` | `0x190` | 1 | uses "`[%d]: WARNING: sndi_CloseAsyncFilePlayer has %d requests outstanding.` " | string in the body |
| `0x7001b417d0` | `0x90` | 1 | uses "`snd_stream_parsing_thread`" | string in the body |
| `0x7001b41860` | `0x550` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b41f30` | `0x180` | 1 | uses "`%s(%d) : ERROR Unrecognized MIDI buffer at %p.` " | string in the body |
| `0x7001b420b0` | `0xf0` | 1 | uses "`%s(%d) : inclusion of codec header only handled by XVAG_AT9 for %s` " | string in the body |
| `0x7001b42280` | `0x180` | 0 | uses "`snd_osfuncs: snd_OSFunc_FileSeek failed on file handle %p.` " | string in the body |
| `0x7001b42400` | `0x150` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b42550` | `0x40` | 0 | fopen wrapper: stores the FILE pointer or -1 | body read (batch 229) |
| `0x7001b42590` | `0x50` | 0 | uses "`snd_osfuncs: snd_OSFunc_FileSeek failed on file handle %p.` " | string in the body |
| `0x7001b425e0` | `0x60` | 0 | virtual read with fread, returns `0x81000604` on bad arguments | body read (batch 229) |
| `0x7001b42640` | `0x20` | 0 | virtual close with fclose, maps a -1 result to 0 | body read (batch 229) |
| `0x7001b42670` | `0x40` | 1 | virtual open with fopen, returns `0x81000602` on failure | body read (batch 229) |
| `0x7001b426d0` | `0x170` | 1 | uses "`AsyncOp::ExecutorTick`" | string in the body |
| `0x7001b42840` | `0x290` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b42cd0` | `0x40` | 5 | locks a mutex: `TryLockMutex`, else blocking `LockMutex` | body read (batch 230) |
| `0x7001b42d10` | `0x40` | 5 | unlocks a mutex only when the current thread owns it | body read (batch 230) |
| `0x7001b42dc0` | `0xf0` | 1 | uses "`%s(%d): WARNING Timed out stopping SndStream thread.` " | string in the body |
| `0x7001b42ec0` | `0x2b0` | 3 | uses "`SndStreamThread`" | string in the body |
| `0x7001b43170` | `0x40` | 3 | converts a system tick count to milliseconds by multiply-shift | body read (batch 230) |
| `0x7001b44ba8` | `0x1e8` | 1 | uses "`NCA::System`" | string in the body |
| `0x7001b44ec0` | `0x30c` | 1 | uses "`NCA::MaxRackUnitConnections`" | string in the body |
| `0x7001b45300` | `0x2d0` | 2 | uses "`NCA::MaxRackUnitConnections`" | string in the body |
| `0x7001b457e8` | `0x78` | 1 | uses "`NCA::System`" | string in the body |
| `0x7001b45da0` | `0x110` | 1 | ticks the `+0x4e0` stream list, timing it with `GetSystemTickOrdered` | body read (batch 230) |
| `0x7001b463b4` | `0x1c` | 0 | destroys the system event when flag `+0x28` is set | body read (batch 230) |
| `0x7001b463d0` | `0x110` | 1 | opens `nn::audio` audout, sets buffer info, appends output buffers | body read (batch 230) |
| `0x7001b464e0` | `0x134` | 1 | recycles released audout buffers and re-appends them | body read (batch 230) |
| `0x7001b46614` | `0x1a8` | 0 | queries active audio device name and channel count into strings | body read (batch 230) |
| `0x7001b467fc` | `0x114` | 0 | uses "`NCA::AudioOutBuffers`" | string in the body |
| `0x7001b46910` | `0x26c` | 0 | uses "`Active DeviceName: %s, Channel Count: %d` " | string in the body |
| `0x7001b46b88` | `0x88` | 0 | uses "`NCA::AudioOutBuffers`" | string in the body |
| `0x7001b46ca8` | `0x2c` | 0 | returns audout buffer count minus pending byte `+0x2c1` | body read (batch 230) |
| `0x7001b46dd8` | `0x13c` | 1 | uses "`NCA::Thread::Create() - nn::os::CreateThread() failed` " | string in the body |
| `0x7001b46f20` | `0x70` | 1 | uses "`C:/MLBPS3/SRC/TnT_Audio/NCA/trunk/project/src/core/private/thread.cpp`" | string in the body |
| `0x7001b47c80` | `0x680` | 1 | main output mixer pass: tick-timed mixing into `+0x20c0` | body read (batch 230) |
| `0x7001b484b0` | `0x40` | 0 | opens the stream file with fopen, keeps FILE* at `+0x0` | body read (batch 230) |
| `0x7001b484f0` | `0x30` | 0 | closes the FILE* at `+0x0` with fclose | body read (batch 230) |
| `0x7001b48530` | `0x20` | 0 | writes a one-element block with fwrite | body read (batch 230) |
| `0x7001b48550` | `0x20` | 0 | seeks the stream file with fseek for modes 0..2 | body read (batch 230) |
| `0x7001b48570` | `0x14` | 0 | returns ftell of the stream file, 0 when closed | body read (batch 230) |
| `0x7001b4858c` | `0xe8` | 1 | uses "[`WARNING`] NCA::System::Initialize/SetProperty() - kProperty_OutputMode" | string in the body |
| `0x7001b48674` | `0xcc` | 0 | uses "[`WARNING`] NCA::System::Initialize/SetProperty() - kProperty_OutputMode" | string in the body |
| `0x7001b48770` | `0x640` | 1 | uses `"kProperty_JobMaxVoiceJobsPerFrame"` | string in the body |
| `0x7001b49da0` | `0x990` | 2 | uses " `in Sound '%s': Failed to register mapping for global variable '%s'!` " | string in the body |
| `0x7001b4afe4` | `0x84` | 1 | uses "`NCA::DecoderManagerAt9`" | string in the body |
| `0x7001b4b074` | `0x44` | 0 | uses "`NCA::DecoderManagerAt9`" | string in the body |
| `0x7001b4b340` | `0x50` | 0 | finalises the hardware Opus decoder chosen by byte `+0xa4` | body read (batch 230) |
| `0x7001b4b390` | `0x41c` | 0 | Opus decode entry: resets decoder, reads sample rate, converts output | body read (batch 230) |
| `0x7001b4b7ac` | `0x160` | 1 | decodes a packet with the hardware Opus decoder, copies PCM out | body read (batch 230) |
| `0x7001b4b914` | `0x164` | 0 | creates the hardware Opus decoder and allocates its work buffer | body read (batch 230) |
| `0x7001b4ba78` | `0x100` | 2 | allocates the Opus work buffer from the size query | body read (batch 230) |
| `0x7001b51760` | `0x3e0` | 1 | uses "`Assertion failed: %s` " | string in the body |
| `0x7001b53370` | `0x120` | 1 | thread-safe static init guarded at `+0xbd0` | body read (batch 230) |
| `0x7001b53490` | `0x1a0` | 1 | thread-safe static init guarded at `+0xbd8` | body read (batch 230) |
| `0x7001b57580` | `0x870` | 1 | uses "`NCA::pffft`" | string in the body |
| `0x7001b57df0` | `0x80` | 1 | uses "`NCA::pffft`" | string in the body |
| `0x7001b60010` | `0x470` | 0 | uses "`kConstructorParam_MaxIRPartitionLength`" | string in the body |
| `0x7001b613d0` | `0x150` | 0 | uses "`kParam_DownSampleFactor`" | string in the body |
| `0x7001b629c0` | `0xad4` | 0 | uses "`kConstructorParam_DelayModXFadeThreshold`" | string in the body |
| `0x7001b64570` | `0x760` | 0 | uses "`kConstructorParam_SideChainChannelConfig`" | string in the body |
| `0x7001b667b0` | `0x260` | 0 | uses "`kEvent_Start_FileCaptureCodec`" | string in the body |
| `0x7001b66e90` | `0x114` | 0 | uses "`kParam_HighQuality`" | string in the body |
| `0x7001b674e0` | `0x684` | 0 | uses "`kParam_Chan1BiquadMode`" | string in the body |
| `0x7001b67f80` | `0xc0` | 0 | uses "`kParam_FirstOrderMode`" | string in the body |
| `0x7001b6a280` | `0x10c` | 0 | uses "`kEvent_GetLevels_PLevelsHi32`" | string in the body |
| `0x7001b6a7a0` | `0xf4` | 0 | uses "`kEvent_Connect_PSubmixHi32`" | string in the body |
| `0x7001b6be30` | `0x1d0` | 0 | uses "`kConstructorParam_DelayModXFadeThreshold`" | string in the body |
| `0x7001b6db40` | `0x9c0` | 0 | uses "`kConstructorParam_SideChainChannelConfig`" | string in the body |
| `0x7001b6f450` | `0x2d8` | 0 | uses "`kConstructorParam_DelayModXFadeThreshold`" | string in the body |
| `0x7001b6f7c0` | `0xa0` | 0 | uses "`kConstructorParam_LogicalUser`" | string in the body |
| `0x7001b709c0` | `0x1f4` | 0 | uses `"kEvent_Connect_PSubmix"` | string in the body |
| `0x7001b716c0` | `0x14c` | 0 | uses `"kEvent_Connect_PSubmixHi32"` | string in the body |
| `0x7001b73a50` | `0x130` | 0 | uses "`kConstructorParam_MaxResolution`" | string in the body |
| `0x7001b75710` | `0xe4` | 0 | uses "`kParam_FormantShift`" | string in the body |
| `0x7001b79a60` | `0x1be0` | 4 | one-time static table init guarded by `__cxa_guard_acquire`/release | body read (batch 231) |
| `0x7001b7d7a0` | `0x2e0` | 0 | virtual method computes exponential gain via expf, calls `f_7001b75ff0` | body read (batch 232) |
| `0x7001b7da80` | `0x68` | 0 | clears buffer at `+0x78` using count at `+0x94`, scales float | body read (batch 232) |
| `0x7001b7ecd0` | `0x1c0` | 0 | virtual method computes exponential gain via expf, calls `f_7001b75ff0` | body read (batch 232) |
| `0x7001b7f060` | `0xa48` | 0 | large filter design using powf, cosf, tanf, `f_7001b7e880` | body read (batch 232) |

</details>
<details>
<summary><code>0x7001b80000</code> to <code>0x7001bbffff</code> · 169 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7001b803e0` | `0x200` | 0 | uses `"kEvent_SetData_PDataHi32"` | string in the body |
| `0x7001b81180` | `0x150` | 1 | clears list at `+0x38` and stores tagged pointer at `+0x20` | body read (batch 232) |
| `0x7001b816a0` | `0x340` | 0 | uses "`kConstructorParam_PermittedCodecs`" | string in the body |
| `0x7001b82690` | `0xf8` | 0 | uses "`kEvent_Connect_PSubmixHi32`" | string in the body |
| `0x7001b82920` | `0x7a8` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b830c8` | `0x70` | 0 | uses "`NCA::Plugin::SeismixGenerator1`" | string in the body |
| `0x7001b83138` | `0x78` | 0 | uses "`NCA::Plugin::SeismixGenerator1`" | string in the body |
| `0x7001b831b0` | `0xf4` | 0 | uses "`NCA::Plugin::SeismixGenerator1`" | string in the body |
| `0x7001b832a4` | `0x29c` | 0 | uses "`NCA::Plugin::SeismixGenerator1`" | string in the body |
| `0x7001b837d0` | `0x6c4` | 1 | uses "`wwsDspIsMemValid(aDst[c], numSamples, 32.0f)`" | string in the body |
| `0x7001b83ea0` | `0x300` | 0 | uses "`kConstructorParam_MaxPatchInstanceSize`" | string in the body |
| `0x7001b841a0` | `0x3948` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001b87ae8` | `0x88` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b87dd0` | `0x4a0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b883a0` | `0x210` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001b885b0` | `0x6e0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b88c90` | `0x550` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b891e0` | `0x210` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b895f4` | `0x13c` | 16 | `SCREAM` audio code | strings name the library |
| `0x7001b89a50` | `0x170` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b89bc0` | `0x9a0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b8a560` | `0x400` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001b8a960` | `0x170` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b8aad0` | `0x110` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b8afa0` | `0x260` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001b8b200` | `0x3e0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b8b5e0` | `0x450` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b8ba30` | `0x2cc` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b8bd00` | `0x250` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b8bfb0` | `0xa0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b8c050` | `0x750` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b8c900` | `0x2b0` | 2 | uses "`Assertion failed: %s` " | string in the body |
| `0x7001b90910` | `0x730` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b91190` | `0xa0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b91230` | `0xf10` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b92140` | `0xe60` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b93010` | `0x1a4` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b931c0` | `0x460` | 14 | sinf/cosf/sqrtf pan-gain computation with 14 callers | body read (batch 232) |
| `0x7001b93620` | `0x3d0` | 1 | double-precision sin/cos/sqrt attenuation computation | body read (batch 232) |
| `0x7001b93fd0` | `0x510` | 7 | copies blocks with memcpy using counts at `+0x28`/`+0x14` | body read (batch 232) |
| `0x7001b944e0` | `0x100` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b94830` | `0x3b0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b95c40` | `0xac0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b96700` | `0x94` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b96840` | `0x560` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b96da0` | `0x120` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b96ec0` | `0xa0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b97740` | `0x15d0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b98d10` | `0x3e0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b990f0` | `0xb00` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b99bf0` | `0xfc` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b99d10` | `0x2c0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b99fd0` | `0x230` | 6 | `SCREAM` audio code | strings name the library |
| `0x7001b9a200` | `0x90` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b9a290` | `0x2b0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b9a540` | `0x460` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b9a9a0` | `0x90` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b9aa30` | `0x120` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001b9ab50` | `0x400` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b9af50` | `0x7e0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b9b770` | `0xa0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b9b810` | `0xe0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b9b8f0` | `0x630` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b9bf90` | `0xbb0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b9cb40` | `0xd0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b9cc10` | `0x1c0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b9cdd0` | `0xb90` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b9d960` | `0xc0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001b9da20` | `0x390` | 2 | computes filter coefficients with powf/exp2f/atanf for type `x1` | body read (batch 232) |
| `0x7001b9dde0` | `0x13f0` | 2 | very large atanf-based mixing core of 5104 bytes | body read (batch 232) |
| `0x7001b9f440` | `0x110` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b9f900` | `0x140` | 1 | exponential/power curve computation used by `f_7001ba2e80` | body read (batch 232) |
| `0x7001b9fad0` | `0x200` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001b9fcd0` | `0x930` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ba0600` | `0xe70` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ba1470` | `0xf4` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ba1590` | `0x9c0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ba1f50` | `0x40` | 0 | clears 16-byte entries after `+0x60`, count from `+0x58` | body read (batch 232) |
| `0x7001ba1f90` | `0xf0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ba2080` | `0xcd0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ba2d50` | `0x30` | 0 | clears 32-byte entries after `+0x128`, count from `+0x120` | body read (batch 232) |
| `0x7001ba2d80` | `0x100` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ba2e80` | `0x1000` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ba3e90` | `0xb0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ba3f40` | `0x2f0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ba4230` | `0x7b0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ba49e0` | `0x360` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ba4d40` | `0xf0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ba4e30` | `0xc4` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ba4f20` | `0x3d0` | 1 | copies sample blocks from `+0x48` with memcpy | body read (batch 232) |
| `0x7001ba52f0` | `0xc00` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ba5f40` | `0x250` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ba6190` | `0x400` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ba65a0` | `0x9c` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ba6650` | `0x200` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001ba6850` | `0x2b0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ba6b00` | `0x6a0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ba71a0` | `0x90` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ba7230` | `0x9f0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ba7c20` | `0x970` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ba8590` | `0x940` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ba8ed0` | `0x300` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ba91d0` | `0x220` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ba93f0` | `0x220` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001ba9610` | `0x550` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ba9b60` | `0x90` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001ba9bf0` | `0x580` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001baa170` | `0x90` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001baa200` | `0x260` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001baa810` | `0x610` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001baae20` | `0xe50` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001babcc0` | `0x4b4` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bac7c0` | `0x9f0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bad1b0` | `0xa0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bad250` | `0xa0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bad590` | `0x1670` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001baec00` | `0xe80` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bafae0` | `0x1a0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bafed0` | `0x1760` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bb1630` | `0xf80` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bb2690` | `0x1d0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bb2860` | `0x310` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bb2b70` | `0x140` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bb2cb0` | `0xd0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bb2d80` | `0x5f0` | 1 | large sqrtf block processor guarded on nonzero pointers | body read (batch 232) |
| `0x7001bb3540` | `0x140` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bb3680` | `0x180` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bb3800` | `0x1a0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bb39a0` | `0x900` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bb42a0` | `0x110` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bb43b0` | `0x190` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bb4540` | `0x7b0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bb4cf0` | `0xc60` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bb5950` | `0x760` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bb60b0` | `0xb0` | 6 | `SCREAM` audio code | strings name the library |
| `0x7001bb6160` | `0x400` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001bb6560` | `0x1cb0` | 3 | `SCREAM` audio code | strings name the library |
| `0x7001bb8980` | `0x190` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bb8f90` | `0x180` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bb9110` | `0x6c0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bb97d0` | `0xf0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bb98d0` | `0xcc` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bb99b0` | `0x1d0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bb9b80` | `0x510` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bba090` | `0x180` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bba210` | `0x6c0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bba8d0` | `0xf0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bba9d0` | `0xd8` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bbaac0` | `0x150` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bbae20` | `0x190` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bbafb0` | `0x6c0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bbb670` | `0xf0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bbb770` | `0xcc` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bbb850` | `0x84` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bbb8d4` | `0x17c` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bbba50` | `0xbf0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bbc640` | `0x120` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bbc760` | `0xf0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bbc850` | `0x800` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bbd060` | `0x160` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bbd1c0` | `0x5f0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bbd7b0` | `0x100` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bbd8b0` | `0x100` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bbe170` | `0x4f0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bbe660` | `0x8c0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bbef20` | `0xb0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bbefd0` | `0xb80` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bbfb50` | `0xc0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bbfc10` | `0x440` | 1 | `SCREAM` audio code | strings name the library |

</details>
<details>
<summary><code>0x7001bc0000</code> to <code>0x7001bfffff</code> · 163 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7001bc0050` | `0x430` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bc04b0` | `0x160` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bc0610` | `0x360` | 1 | uses "`Assertion failed: %s` " | string in the body |
| `0x7001bc0970` | `0x670` | 1 | uses "`Assertion failed: %s` " | string in the body |
| `0x7001bc0fe0` | `0x490` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bc1470` | `0x90` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bc1500` | `0x730` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bc1d90` | `0xa0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bc1e30` | `0x7a0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bc25d0` | `0x40` | 0 | clears 33-dword entries after `+0x80`, zeroes `+0x6c` | body read (batch 232) |
| `0x7001bc2610` | `0x880` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bc2e90` | `0x140` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bc2fd0` | `0xe0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bc30b0` | `0x120` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bc31d0` | `0xc10` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bc3de0` | `0x114` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bc3f40` | `0xb50` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bc4aa0` | `0x90` | 2 | clears `0x12c` bytes and copies three header fields | body read (batch 232) |
| `0x7001bc5700` | `0x6f0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bc5df0` | `0xd0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bc5ec0` | `0x1d0` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001bc6090` | `0x2b0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bc6340` | `0x6a0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bc69e0` | `0xc0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bc70e0` | `0x1f0` | 1 | atan2f/cosf phase offset when mode >= 2 | body read (batch 232) |
| `0x7001bc75e0` | `0x1100` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bc86e0` | `0x1b0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bc8890` | `0x1890` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bca120` | `0x8a0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bca9c0` | `0x10a0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bcba80` | `0x350` | 1 | sqrt normalisation with mode from `x1` (max 3) | body read (batch 232) |
| `0x7001bcbe50` | `0x860` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bcc780` | `0x490` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bccc10` | `0xe50` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bcda60` | `0x280` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bcdce0` | `0x1040` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bced20` | `0xa60` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bcf780` | `0x500` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bd06c0` | `0x520` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bd0be0` | `0xa00` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bd16c0` | `0x1c0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bd1880` | `0x670` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bd1ef0` | `0xd0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bd1fc0` | `0x1d0` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001bd2190` | `0x150` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bd22e0` | `0x440` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bd2720` | `0xc0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bd27e0` | `0x6a0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bd2e80` | `0x80` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bd2f00` | `0x740` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bd3650` | `0xd0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bd3720` | `0x830` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bd3f50` | `0xd0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bd4020` | `0x4a0` | 3 | log/sqrt attenuation with distance vector, zeroes `+0x18` | body read (batch 232) |
| `0x7001bd44c0` | `0x90` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bd4550` | `0x180` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bd46d0` | `0xd50` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bd5420` | `0xc0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bd54e0` | `0x2b0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bd5790` | `0x770` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bd5f00` | `0x120` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bd6040` | `0x2c0` | 2 | log/sqrt attenuation with a scaled two-float input | body read (batch 232) |
| `0x7001bd6300` | `0x160` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bd6460` | `0xee0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bd7370` | `0xd0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bd7440` | `0x240` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bd7680` | `0x14f0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bd8b70` | `0x2e0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bd8e50` | `0x90` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bd8ee0` | `0x3e0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bd92c0` | `0xc0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bd9670` | `0x7d0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bd9f60` | `0x15c` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bda2c0` | `0x280` | 1 | log10/pow fader curve scaled by field `+0xb8` | body read (batch 232) |
| `0x7001bdaff0` | `0x3f0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bdb3e0` | `0x200` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bdb5e0` | `0x460` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bdbc50` | `0x90` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bdbd00` | `0x3c0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bdc2f0` | `0x5d0` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001bdc8d0` | `0x13d0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bde550` | `0x1a0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bde6f0` | `0xb80` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bdf270` | `0xd0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bdf6a0` | `0x530` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bdfbd0` | `0xc0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bdfc90` | `0x580` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be0210` | `0xc0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be02d0` | `0x1b0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be0480` | `0x90` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be0510` | `0x400` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001be0910` | `0x350` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001be0d60` | `0x9c0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be1720` | `0x30` | 0 | clears 8-byte entries from `+0x4c`, count from `+0x8` | body read (batch 232) |
| `0x7001be1750` | `0x110` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be1860` | `0xf0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be1950` | `0xc10` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be2560` | `0x60` | 0 | clears two `0x400`-byte buffers at `+0xc0` and `+0x588` | body read (batch 232) |
| `0x7001be25c0` | `0xf0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be2960` | `0x14a0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001be3e00` | `0xbf0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be49f0` | `0xa0` | 0 | clears 32-byte records after `+0x14e8`, count from `+0x14e0` | body read (batch 232) |
| `0x7001be4a90` | `0x150` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be4be0` | `0x110` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be4cf0` | `0x3f0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be50e0` | `0x90` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be5170` | `0x9f0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be5b60` | `0x90` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be5bf0` | `0x370` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be5f60` | `0x90` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be5ff0` | `0xd70` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be6e30` | `0x150` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be6f80` | `0x280` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be7b20` | `0x180` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be7ca0` | `0x6c0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001be8360` | `0xf0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be8460` | `0xcc` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be8540` | `0x730` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be8dc0` | `0xa0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be8e60` | `0x5c0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be9420` | `0x1f0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be9630` | `0xd0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be9700` | `0x100` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be9800` | `0x190` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be9990` | `0x180` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001be9b10` | `0x6c0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bea1d0` | `0xf0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bea2c0` | `0xc4` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bea3a0` | `0xe0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bea480` | `0x1e70` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bec2f0` | `0x20` | 0 | clears a `0x6e0`-byte object | body read (batch 232) |
| `0x7001bec310` | `0xc0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bec3d0` | `0x4f08` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bf1300` | `0x160` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bf1460` | `0x5d0` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bf1a30` | `0x7a0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bf21d0` | `0xec` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bf22e0` | `0x2b0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bf2590` | `0xc8` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bf2680` | `0xb10` | 1 | `SCREAM` audio code | strings name the library |
| `0x7001bf3190` | `0xf10` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bf4100` | `0x1c0` | 0 | `SCREAM` audio code | strings name the library |
| `0x7001bf42c8` | `0xb0` | 2 | uses "`Assertion failed: %s` " | string in the body |
| `0x7001bf4388` | `0xd8` | 1 | copies a run via memcpy sized from `+0x18`/`+0x1c` | body read (batch 232) |
| `0x7001bf4460` | `0x130` | 1 | memcpy block using count at `+0x18` with type constants | body read (batch 232) |
| `0x7001bf4590` | `0x234` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001bf4830` | `0x508` | 2 | `SCREAM` audio code | strings name the library |
| `0x7001bf4e24` | `0x70` | 0 | uses "`NCA::Plugin::SeismixTransform1`" | string in the body |
| `0x7001bf4e94` | `0x6c` | 0 | uses "`NCA::Plugin::SeismixTransform1`" | string in the body |
| `0x7001bf4f00` | `0xa8` | 0 | uses "`NCA::Plugin::SeismixTransform1`" | string in the body |
| `0x7001bf4fa8` | `0x2c4` | 0 | uses "`NCA::Plugin::SeismixTransform1`" | string in the body |
| `0x7001bf5540` | `0x324` | 0 | uses "`kConstructorParam_MaxPatchInstanceSize`" | string in the body |
| `0x7001bf6310` | `0x164` | 0 | uses "`kEvent_GetLevels_PLevelsHi32`" | string in the body |
| `0x7001bf6610` | `0x160` | 1 | exponential decay with constant `0x37270000` | body read (batch 232) |
| `0x7001bf69b0` | `0x8c` | 0 | clears `0x240` bytes at `+0x90` and clamps against `0x100` | body read (batch 232) |
| `0x7001bf7230` | `0x194` | 0 | uses "`kConstructorParam_SideChainChannelConfig`" | string in the body |
| `0x7001bf7430` | `0x45c` | 0 | randomised sine modulation writing at `+0x60` | body read (batch 232) |
| `0x7001bf7890` | `0xe0` | 0 | uses "`kParam_ChannelFrequencyMultiplier`" | string in the body |
| `0x7001bf7970` | `0x10` | 1 | returns this`+0x650`, the channel frequency multiplier | body read (batch 232) |
| `0x7001bf82b0` | `0x360` | 1 | wraps a position with fmodf over the rate at `+0x8` | body read (batch 232) |
| `0x7001bf8610` | `0x384` | 1 | wraps the second (stereo) position with fmodf | body read (batch 232) |
| `0x7001bfac30` | `0x480` | 0 | uses "`normal jump ,`" | string in the body |
| `0x7001bfd4d0` | `0x1820` | 1 | Bink video code | strings name the library |

</details>
<details>
<summary><code>0x7001c00000</code> to <code>0x7001c3ffff</code> · 756 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7001c010f0` | `0x130` | 1 | uses "`Out of range thread number.`" | string in the body |
| `0x7001c01220` | `0x200` | 1 | Bink video code | strings name the library |
| `0x7001c01420` | `0x1a0` | 1 | Bink video code | strings name the library |
| `0x7001c02320` | `0xb0` | 1 | uses "`Broken async queue.`" | string in the body |
| `0x7001c03110` | `0x40` | 13 | returns elapsed milliseconds from `nn::os` ticks divided by the tick frequency | body read (batch 233) |
| `0x7001c03150` | `0x20` | 0 | destroys the system event at `+0x150` when flag `+0x178` is set | body read (batch 233) |
| `0x7001c03170` | `0x1f0` | 0 | audio teardown: stops and closes the renderer, destroys event, marks `+0x14c` | body read (batch 233) |
| `0x7001c03490` | `0x140` | 0 | requests renderer update, collects released wave buffers, updates `+0x40` | body read (batch 233) |
| `0x7001c03610` | `0x140` | 0 | starts the voice with `SetVoicePlayState` then updates the renderer | body read (batch 233) |
| `0x7001c039e0` | `0x1e0` | 2 | acquires a memory pool and voice slot, attaches the pool, sets destination | body read (batch 233) |
| `0x7001c03bc0` | `0xc0` | 1 | appends a wave buffer at index `x1` using a `0x40` stride | body read (batch 233) |
| `0x7001c03c80` | `0x160` | 4 | applies voice and mix volumes then requests a renderer update | body read (batch 233) |
| `0x7001c03de0` | `0xc0` | 3 | stops the voice, detaches its pool, releases the slot, waits | body read (batch 233) |
| `0x7001c1c680` | `0x110` | 2 | creates and starts a thread with a core mask via `nn::os` | body read (batch 233) |
| `0x7001c1c7c0` | `0x40` | 2 | waits for and destroys the thread at `+0x1f8`, returns `+0x1d8` | body read (batch 233) |
| `0x7001c1c800` | `0x20` | 1 | sets the core mask of the thread object at `+0x1f8` | body read (batch 233) |
| `0x7001c1c820` | `0x50` | 4 | initialises the internal mutex and condition variable at `+0x28` | body read (batch 233) |
| `0x7001c1c870` | `0x30` | 4 | finalises the mutex and condition variable behind `+0x78` | body read (batch 233) |
| `0x7001c1c8a0` | `0x60` | 25 | unlocks and decrements `+0x30`, broadcasting when the count hits zero | body read (batch 233) |
| `0x7001c1c9a0` | `0x180` | 2 | waits on the condvar with optional timeout while holding the mutex | body read (batch 233) |
| `0x7001c1cba0` | `0x50` | 2 | initialises mutex at `+0x28` seeded with `x1` plus a condvar | body read (batch 233) |
| `0x7001c1cbf0` | `0x40` | 6 | finalises mutex and condvar only when the `+0x2e` marker is 2 | body read (batch 233) |
| `0x7001c1cc30` | `0xe0` | 5 | waits on the condvar with an optional timeout after locking | body read (batch 233) |
| `0x7001c1cd10` | `0x60` | 8 | wakes waiters with signal or broadcast after locking | body read (batch 233) |
| `0x7001c1ced0` | `0x60` | 0 | vtable open: `nn::fs::OpenFile` read-only, returns the file size | body read (batch 233) |
| `0x7001c1cf30` | `0xa0` | 0 | vtable read: loops `nn::fs::ReadFile` until `x20` bytes are consumed | body read (batch 233) |
| `0x7001c1cfe0` | `0x30` | 0 | vtable close: `nn::fs::CloseFile` and clears the handle field | body read (batch 233) |
| `0x7001c1f8b0` | `0x60` | 1 | startup: initialises `nn::mem` `StandardAllocator` and the `+0x178` block | body read (batch 233) |
| `0x7001c1f920` | `0x50` | 0 | malloc | exported symbol |
| `0x7001c1f990` | `0x70` | 0 | calloc | exported symbol |
| `0x7001c1fa00` | `0x50` | 0 | realloc | exported symbol |
| `0x7001c1fa50` | `0x4c` | 1 | aligned_alloc | exported symbol |
| `0x7001c1fac0` | `0x10` | 2 | `__nnmusl_init_dso` | import symbol |
| `0x7001c1fad0` | `0x10` | 1 | `nn::ro::ProtectRelro` | import symbol |
| `0x7001c1fae0` | `0x10` | 1 | `nn::os::GetHostArgc` | import symbol |
| `0x7001c1faf0` | `0x10` | 1 | `nn::os::GetHostArgv` | import symbol |
| `0x7001c1fb00` | `0x10` | 23 | fwrite | import symbol |
| `0x7001c1fb10` | `0x10` | 1061 | `__cxa_guard_acquire` | import symbol |
| `0x7001c1fb20` | `0x10` | 1061 | `__cxa_guard_release` | import symbol |
| `0x7001c1fb30` | `0x10` | 1 | printf | import symbol |
| `0x7001c1fb40` | `0x10` | 455 | puts | import symbol |
| `0x7001c1fb50` | `0x10` | 32 | vsnprintf | import symbol |
| `0x7001c1fb60` | `0x10` | 526 | strcmp | import symbol |
| `0x7001c1fb70` | `0x10` | 2215 | memset | import symbol |
| `0x7001c1fb80` | `0x10` | 1271 | thread-local initialization routine for g_currentMemoryPool | import symbol |
| `0x7001c1fb90` | `0x10` | 889 | thread-local initialization routine for g_currentGraphicsPool | import symbol |
| `0x7001c1fba0` | `0x10` | 1417 | memcpy | import symbol |
| `0x7001c1fbb0` | `0x10` | 58 | thread-local initialization routine for g_pGraphicsState | import symbol |
| `0x7001c1fbc0` | `0x10` | 240 | thread-local initialization routine for Engine::g_pGpuState | import symbol |
| `0x7001c1fbd0` | `0x10` | 246 | thread-local initialization routine for `GraphicsContext`::s_pGraphicsContext | import symbol |
| `0x7001c1fbe0` | `0x10` | 926 | strncpy | import symbol |
| `0x7001c1fbf0` | `0x10` | 688 | snprintf | import symbol |
| `0x7001c1fc00` | `0x10` | 202 | thread-local initialization routine for g_ThreadId | import symbol |
| `0x7001c1fc10` | `0x10` | 27 | thread-local initialization routine for `TextureSet`::s_bEnableAddToGlobalList | import symbol |
| `0x7001c1fc20` | `0x10` | 362 | sprintf | import symbol |
| `0x7001c1fc30` | `0x10` | 2035 | strlen | import symbol |
| `0x7001c1fc40` | `0x10` | 1850 | memmove | import symbol |
| `0x7001c1fc50` | `0x10` | 272 | strcasecmp | import symbol |
| `0x7001c1fc60` | `0x10` | 215 | thread-local initialization routine for g_pRenderState | import symbol |
| `0x7001c1fc70` | `0x10` | 112 | strncmp | import symbol |
| `0x7001c1fc80` | `0x10` | 24 | strncasecmp | import symbol |
| `0x7001c1fc90` | `0x10` | 55 | putchar | import symbol |
| `0x7001c1fca0` | `0x10` | 754 | atoi | import symbol |
| `0x7001c1fcb0` | `0x10` | 4 | thread-local initialization routine for g_GraphicsStateStackIndex | import symbol |
| `0x7001c1fcc0` | `0x10` | 19 | `EngineGraphicsContext`::s_pEngineGraphicsContext | import symbol |
| `0x7001c1fcd0` | `0x10` | 4 | thread-local initialization routine for g_pGraphicsStateStack | import symbol |
| `0x7001c1fce0` | `0x10` | 22 | `std::__1::__libcpp_verbose_abort` | import symbol |
| `0x7001c1fcf0` | `0x10` | 1 | `nn::swkbd::InlineKeyboard` | import symbol |
| `0x7001c1fd00` | `0x10` | 1 | `nn::swkbd::InlineKeyboard` | import symbol |
| `0x7001c1fd10` | `0x10` | 2 | `nn::swkbd::MakePreset` | import symbol |
| `0x7001c1fd20` | `0x10` | 1 | `nn::swkbd::InlineKeyboard` | import symbol |
| `0x7001c1fd30` | `0x10` | 1 | `nn::swkbd::InlineKeyboard` | import symbol |
| `0x7001c1fd40` | `0x10` | 1 | `nn::swkbd::InlineKeyboard` | import symbol |
| `0x7001c1fd50` | `0x10` | 1 | `nn::swkbd::SetHeaderTextUtf8` | import symbol |
| `0x7001c1fd60` | `0x10` | 1 | `nn::swkbd::GetRequiredWorkBufferSize` | import symbol |
| `0x7001c1fd70` | `0x10` | 1 | `nn::swkbd::SetGuideTextUtf8` | import symbol |
| `0x7001c1fd80` | `0x10` | 1 | `nn::swkbd::SetInitialTextUtf8` | import symbol |
| `0x7001c1fd90` | `0x10` | 1 | `nn::swkbd::GetRequiredStringBufferSize` | import symbol |
| `0x7001c1fda0` | `0x10` | 1 | `nn::swkbd::ShowKeyboard` | import symbol |
| `0x7001c1fdb0` | `0x10` | 1 | wctomb | import symbol |
| `0x7001c1fdc0` | `0x10` | 1 | `nn::swkbd::InlineKeyboard` | import symbol |
| `0x7001c1fdd0` | `0x10` | 1 | `nn::swkbd::InlineKeyboard` | import symbol |
| `0x7001c1fde0` | `0x10` | 1 | `nn::swkbd::InlineKeyboard` | import symbol |
| `0x7001c1fdf0` | `0x10` | 1 | `nn::swkbd::InlineKeyboard` | import symbol |
| `0x7001c1fe00` | `0x10` | 1 | `nn::swkbd::InlineKeyboard` | import symbol |
| `0x7001c1fe10` | `0x10` | 1 | `nn::swkbd::InlineKeyboard` | import symbol |
| `0x7001c1fe20` | `0x10` | 1 | `nn::swkbd::InlineKeyboard` | import symbol |
| `0x7001c1fe30` | `0x10` | 1 | `nn::swkbd::InlineKeyboard` | import symbol |
| `0x7001c1fe40` | `0x10` | 1 | `nn::swkbd::InlineKeyboard` | import symbol |
| `0x7001c1fe50` | `0x10` | 1 | `nn::swkbd::InlineKeyboard` | import symbol |
| `0x7001c1fe60` | `0x10` | 1 | `nn::swkbd::InputText` | import symbol |
| `0x7001c1fe70` | `0x10` | 1 | `nn::swkbd::InlineKeyboard` | import symbol |
| `0x7001c1fe80` | `0x10` | 1 | `nn::swkbd::InlineKeyboard` | import symbol |
| `0x7001c1fe90` | `0x10` | 1 | `nn::swkbd::InlineKeyboard` | import symbol |
| `0x7001c1fea0` | `0x10` | 1 | `nn::swkbd::InlineKeyboard` | import symbol |
| `0x7001c1feb0` | `0x10` | 3 | wctob | import symbol |
| `0x7001c1fec0` | `0x10` | 119 | `std::__1::__next_prime` | import symbol |
| `0x7001c1fed0` | `0x10` | 51 | `std::__1::basic_string` | import symbol |
| `0x7001c1fee0` | `0x10` | 83 | abort | import symbol |
| `0x7001c1fef0` | `0x10` | 532 | `__assert_fail` | import symbol |
| `0x7001c1ff00` | `0x10` | 336 | memcmp | import symbol |
| `0x7001c1ff10` | `0x10` | 54 | `std::__1::basic_string` | import symbol |
| `0x7001c1ff20` | `0x10` | 36 | `std::__1::ios_base` | import symbol |
| `0x7001c1ff30` | `0x10` | 36 | `std::__1::basic_streambuf` | import symbol |
| `0x7001c1ff40` | `0x10` | 5 | `std::__1::basic_ostream` | import symbol |
| `0x7001c1ff50` | `0x10` | 64 | `std::__1::basic_streambuf` | import symbol |
| `0x7001c1ff60` | `0x10` | 35 | `std::__1::basic_iostream` | import symbol |
| `0x7001c1ff70` | `0x10` | 67 | `std::__1::basic_ios` | import symbol |
| `0x7001c1ff80` | `0x10` | 8 | `std::__1::ios_base` | import symbol |
| `0x7001c1ff90` | `0x10` | 14 | fopen | import symbol |
| `0x7001c1ffa0` | `0x10` | 5 | `std::__1::basic_string` | import symbol |
| `0x7001c1ffb0` | `0x10` | 15 | `std::__1::basic_ostream` | import symbol |
| `0x7001c1ffc0` | `0x10` | 18 | `std::__1::basic_istream` | import symbol |
| `0x7001c1ffd0` | `0x10` | 15 | `std::__1::basic_string` | import symbol |
| `0x7001c1ffe0` | `0x10` | 7 | `std::__1::basic_string` | import symbol |
| `0x7001c1fff0` | `0x10` | 13 | fclose | import symbol |
| `0x7001c20000` | `0x10` | 24 | `std::__1::locale` | import symbol |
| `0x7001c20010` | `0x10` | 3 | fseeko | import symbol |
| `0x7001c20020` | `0x10` | 1 | ftello | import symbol |
| `0x7001c20030` | `0x10` | 8 | fflush | import symbol |
| `0x7001c20040` | `0x10` | 9 | fread | import symbol |
| `0x7001c20050` | `0x10` | 2 | `std::__1::basic_ostream` | import symbol |
| `0x7001c20060` | `0x10` | 12 | `std::__1::ios_base` | import symbol |
| `0x7001c20070` | `0x10` | 40 | `std::__1::locale` | import symbol |
| `0x7001c20080` | `0x10` | 2 | `std::__1::basic_ostream` | import symbol |
| `0x7001c20090` | `0x10` | 11 | `std::__1::locale` | import symbol |
| `0x7001c200a0` | `0x10` | 1 | `std::__1::locale` | import symbol |
| `0x7001c200b0` | `0x10` | 65 | memchr | import symbol |
| `0x7001c200c0` | `0x10` | 49 | strtol | import symbol |
| `0x7001c200d0` | `0x10` | 1 | __1::`__sort` | import symbol |
| `0x7001c200e0` | `0x10` | 5 | `std::__1::basic_ostream` | import symbol |
| `0x7001c200f0` | `0x10` | 8 | `std::__1::basic_ostream` | import symbol |
| `0x7001c20100` | `0x10` | 7 | `std::__1::basic_ostream` | import symbol |
| `0x7001c20110` | `0x10` | 4 | wmemchr | import symbol |
| `0x7001c20120` | `0x10` | 45 | `std::__1::__shared_weak_count` | import symbol |
| `0x7001c20130` | `0x10` | 15 | `std::__1::__shared_weak_count` | import symbol |
| `0x7001c20140` | `0x10` | 15 | sqrt | import symbol |
| `0x7001c20150` | `0x10` | 6 | sin | import symbol |
| `0x7001c20160` | `0x10` | 297 | qsort | import symbol |
| `0x7001c20170` | `0x10` | 9 | log | import symbol |
| `0x7001c20180` | `0x10` | 5 | acos | import symbol |
| `0x7001c20190` | `0x10` | 10 | cos | import symbol |
| `0x7001c201a0` | `0x10` | 18 | pow | import symbol |
| `0x7001c201b0` | `0x10` | 1 | frexpf | import symbol |
| `0x7001c201c0` | `0x10` | 8 | fseek | import symbol |
| `0x7001c201d0` | `0x10` | 119 | powf | import symbol |
| `0x7001c201e0` | `0x10` | 7 | ftell | import symbol |
| `0x7001c201f0` | `0x10` | 1 | fgetc | import symbol |
| `0x7001c20200` | `0x10` | 2 | ungetc | import symbol |
| `0x7001c20210` | `0x10` | 2 | feof | import symbol |
| `0x7001c20220` | `0x10` | 3 | ferror | import symbol |
| `0x7001c20230` | `0x10` | 3 | ldexpf | import symbol |
| `0x7001c20240` | `0x10` | 5 | isalnum | import symbol |
| `0x7001c20250` | `0x10` | 3 | `std::__1::basic_string` | import symbol |
| `0x7001c20260` | `0x10` | 44 | `std::__1::basic_string` | import symbol |
| `0x7001c20270` | `0x10` | 117 | `std::__1::to_string` | import symbol |
| `0x7001c20280` | `0x10` | 11 | `std::__1::basic_string` | import symbol |
| `0x7001c20290` | `0x10` | 19 | `std::__1::basic_string` | import symbol |
| `0x7001c202a0` | `0x10` | 20 | `std::__1::basic_string` | import symbol |
| `0x7001c202b0` | `0x10` | 1 | stat | import symbol |
| `0x7001c202c0` | `0x10` | 3 | `std::__1::basic_istream` | import symbol |
| `0x7001c202d0` | `0x10` | 6 | localeconv | import symbol |
| `0x7001c202e0` | `0x10` | 4 | `std::__1::basic_string` | import symbol |
| `0x7001c202f0` | `0x10` | 7 | `std::runtime_error::`~runtime_error | import symbol |
| `0x7001c20300` | `0x10` | 7 | `std::exception::`~exception | import symbol |
| `0x7001c20310` | `0x10` | 30 | `__errno_location` | import symbol |
| `0x7001c20320` | `0x10` | 6 | strtoll | import symbol |
| `0x7001c20330` | `0x10` | 33 | strtoull | import symbol |
| `0x7001c20340` | `0x10` | 6 | strtod | import symbol |
| `0x7001c20350` | `0x10` | 2 | `std::runtime_error::runtime_error` | import symbol |
| `0x7001c20360` | `0x10` | 1 | `std::runtime_error::what` | import symbol |
| `0x7001c20370` | `0x10` | 7 | `std::__1::to_string` | import symbol |
| `0x7001c20380` | `0x10` | 66 | strchr | import symbol |
| `0x7001c20390` | `0x10` | 7 | strdup | import symbol |
| `0x7001c203a0` | `0x10` | 4 | `std::__1::basic_string` | import symbol |
| `0x7001c203b0` | `0x10` | 4 | `std::__1::basic_string` | import symbol |
| `0x7001c203c0` | `0x10` | 1 | strnlen | import symbol |
| `0x7001c203d0` | `0x10` | 1 | `std::__1::basic_ostream` | import symbol |
| `0x7001c203e0` | `0x10` | 11 | fprintf | import symbol |
| `0x7001c203f0` | `0x10` | 118 | sqrtf | import symbol |
| `0x7001c20400` | `0x10` | 18 | exp2f | import symbol |
| `0x7001c20410` | `0x10` | 81 | strstr | import symbol |
| `0x7001c20420` | `0x10` | 7 | log2f | import symbol |
| `0x7001c20430` | `0x10` | 68 | acosf | import symbol |
| `0x7001c20440` | `0x10` | 3 | __1::`__sort` | import symbol |
| `0x7001c20450` | `0x10` | 16 | `std::__1::chrono` | import symbol |
| `0x7001c20460` | `0x10` | 3 | `std::__1::thread` | import symbol |
| `0x7001c20470` | `0x10` | 43 | `std::__1::mutex` | import symbol |
| `0x7001c20480` | `0x10` | 4 | `std::__1::condition_variable` | import symbol |
| `0x7001c20490` | `0x10` | 61 | `std::__1::mutex` | import symbol |
| `0x7001c204a0` | `0x10` | 3 | `std::__1::__thread_struct` | import symbol |
| `0x7001c204b0` | `0x10` | 3 | pthread_create | import symbol |
| `0x7001c204c0` | `0x10` | 4 | `std::__1::__throw_system_error` | import symbol |
| `0x7001c204d0` | `0x10` | 5 | `std::__1::condition_variable` | import symbol |
| `0x7001c204e0` | `0x10` | 2 | `std::__1::thread` | import symbol |
| `0x7001c204f0` | `0x10` | 5 | `std::__1::thread` | import symbol |
| `0x7001c20500` | `0x10` | 2 | `std::__1::__thread_local_data` | import symbol |
| `0x7001c20510` | `0x10` | 3 | pthread_setspecific | import symbol |
| `0x7001c20520` | `0x10` | 2 | `std::__1::__thread_struct` | import symbol |
| `0x7001c20530` | `0x10` | 3 | `std::__1::condition_variable` | import symbol |
| `0x7001c20540` | `0x10` | 203 | cosf | import symbol |
| `0x7001c20550` | `0x10` | 213 | sinf | import symbol |
| `0x7001c20560` | `0x10` | 1 | fputc | import symbol |
| `0x7001c20570` | `0x10` | 480 | strcpy | import symbol |
| `0x7001c20580` | `0x10` | 27 | strrchr | import symbol |
| `0x7001c20590` | `0x10` | 19 | strtok | import symbol |
| `0x7001c205a0` | `0x10` | 12 | tanf | import symbol |
| `0x7001c205b0` | `0x10` | 4 | srand | import symbol |
| `0x7001c205c0` | `0x10` | 36 | rand | import symbol |
| `0x7001c205d0` | `0x10` | 198 | atan2f | import symbol |
| `0x7001c205e0` | `0x10` | 64 | atof | import symbol |
| `0x7001c205f0` | `0x10` | 42 | expf | import symbol |
| `0x7001c20600` | `0x10` | 24 | `std::__1::to_string` | import symbol |
| `0x7001c20610` | `0x10` | 20 | asinf | import symbol |
| `0x7001c20620` | `0x10` | 14 | atanf | import symbol |
| `0x7001c20630` | `0x10` | 2 | stpcpy | import symbol |
| `0x7001c20640` | `0x10` | 147 | strcat | import symbol |
| `0x7001c20650` | `0x10` | 31 | time | import symbol |
| `0x7001c20660` | `0x10` | 7 | isspace | import symbol |
| `0x7001c20670` | `0x10` | 46 | sscanf | import symbol |
| `0x7001c20680` | `0x10` | 16 | vsprintf | import symbol |
| `0x7001c20690` | `0x10` | 6 | `nn::os::FinalizeMutex` | import symbol |
| `0x7001c206a0` | `0x10` | 6 | `nn::os::InitializeMutex` | import symbol |
| `0x7001c206b0` | `0x10` | 10 | `nn::os::LockMutex` | import symbol |
| `0x7001c206c0` | `0x10` | 10 | `nn::os::UnlockMutex` | import symbol |
| `0x7001c206d0` | `0x10` | 7 | `std::__1::stoi` | import symbol |
| `0x7001c206e0` | `0x10` | 6 | strncat | import symbol |
| `0x7001c206f0` | `0x10` | 15 | log10f | import symbol |
| `0x7001c20700` | `0x10` | 1 | lroundf | import symbol |
| `0x7001c20710` | `0x10` | 2 | `nn::os::TryLockMutex` | import symbol |
| `0x7001c20720` | `0x10` | 2 | `nn::os::IsMutexLockedByCurrentThread` | import symbol |
| `0x7001c20730` | `0x10` | 7 | `nn::os::SleepThread` | import symbol |
| `0x7001c20740` | `0x10` | 5 | `nn::os::CreateThread` | import symbol |
| `0x7001c20750` | `0x10` | 5 | `nn::os::StartThread` | import symbol |
| `0x7001c20760` | `0x10` | 5 | `nn::os::DestroyThread` | import symbol |
| `0x7001c20770` | `0x10` | 22 | fmodf | import symbol |
| `0x7001c20780` | `0x10` | 24 | `std::__1::to_string` | import symbol |
| `0x7001c20790` | `0x10` | 74 | toupper | import symbol |
| `0x7001c207a0` | `0x10` | 52 | strtoul | import symbol |
| `0x7001c207b0` | `0x10` | 5 | `std::__1::stoull` | import symbol |
| `0x7001c207c0` | `0x10` | 7 | sched_yield | import symbol |
| `0x7001c207d0` | `0x10` | 1 | `std::__1::this_thread` | import symbol |
| `0x7001c207e0` | `0x10` | 9 | `std::__1::mutex` | import symbol |
| `0x7001c207f0` | `0x10` | 18 | logf | import symbol |
| `0x7001c20800` | `0x10` | 2 | `nn::socket::Socket` | import symbol |
| `0x7001c20810` | `0x10` | 4 | `nn::socket::InetAton` | import symbol |
| `0x7001c20820` | `0x10` | 1 | `nn::socket::InetHtons` | import symbol |
| `0x7001c20830` | `0x10` | 1 | `nn::socket::Connect` | import symbol |
| `0x7001c20840` | `0x10` | 1 | `nn::socket::Fcntl` | import symbol |
| `0x7001c20850` | `0x10` | 20 | `nn::socket::GetLastError` | import symbol |
| `0x7001c20860` | `0x10` | 6 | `nn::socket::SetSockOpt` | import symbol |
| `0x7001c20870` | `0x10` | 2 | `nn::socket::Bind` | import symbol |
| `0x7001c20880` | `0x10` | 3 | `nn::socket::Close` | import symbol |
| `0x7001c20890` | `0x10` | 1 | `nn::socket::Shutdown` | import symbol |
| `0x7001c208a0` | `0x10` | 1 | `nn::socket::Recv` | import symbol |
| `0x7001c208b0` | `0x10` | 1 | `nn::socket::Send` | import symbol |
| `0x7001c208c0` | `0x10` | 2 | `std::__1::basic_istream` | import symbol |
| `0x7001c208d0` | `0x10` | 4 | `std::__1::basic_istream` | import symbol |
| `0x7001c208e0` | `0x10` | 1 | `std::__1::basic_ostream` | import symbol |
| `0x7001c208f0` | `0x10` | 10 | `std::__1::locale` | import symbol |
| `0x7001c20900` | `0x10` | 8 | `std::__1::basic_string` | import symbol |
| `0x7001c20910` | `0x10` | 1 | `std::__1::locale` | import symbol |
| `0x7001c20920` | `0x10` | 3 | `std::__1::__get_collation_name` | import symbol |
| `0x7001c20930` | `0x10` | 2 | `std::__1::__get_classname` | import symbol |
| `0x7001c20940` | `0x10` | 12 | pthread_mutex_lock | import symbol |
| `0x7001c20950` | `0x10` | 12 | pthread_mutex_unlock | import symbol |
| `0x7001c20960` | `0x10` | 5 | pthread_mutex_destroy | import symbol |
| `0x7001c20970` | `0x10` | 3 | pthread_mutex_init | import symbol |
| `0x7001c20980` | `0x10` | 3 | memalign | import symbol |
| `0x7001c20990` | `0x10` | 36 | tolower | import symbol |
| `0x7001c209a0` | `0x10` | 6 | `nn::os::GetCurrentThread` | import symbol |
| `0x7001c209b0` | `0x10` | 1 | `nn::fs::QueryMountRomCacheSize` | import symbol |
| `0x7001c209c0` | `0x10` | 1 | `nn::fs::MountRom` | import symbol |
| `0x7001c209d0` | `0x10` | 1 | `nn::fs::MountCacheStorage` | import symbol |
| `0x7001c209e0` | `0x10` | 4 | `nn::fs::CreateDirectory` | import symbol |
| `0x7001c209f0` | `0x10` | 1 | `nn::fs::MountTemporaryStorage` | import symbol |
| `0x7001c20a00` | `0x10` | 6 | `nn::fs::Commit` | import symbol |
| `0x7001c20a10` | `0x10` | 23 | thread-local initialization routine for `FileInterface`::s_pWorkingDirectory | import symbol |
| `0x7001c20a20` | `0x10` | 10 | `nn::fs::OpenFile` | import symbol |
| `0x7001c20a30` | `0x10` | 4 | `nn::fs::CreateFile` | import symbol |
| `0x7001c20a40` | `0x10` | 8 | `nn::fs::GetFileSize` | import symbol |
| `0x7001c20a50` | `0x10` | 5 | `nn::fs::SetFileSize` | import symbol |
| `0x7001c20a60` | `0x10` | 11 | `nn::fs::CloseFile` | import symbol |
| `0x7001c20a70` | `0x10` | 2 | `nn::fs::GetEntryType` | import symbol |
| `0x7001c20a80` | `0x10` | 3 | `nn::fs::FlushFile` | import symbol |
| `0x7001c20a90` | `0x10` | 4 | `nn::fs::ReadFile` | import symbol |
| `0x7001c20aa0` | `0x10` | 4 | `nn::fs::WriteFile` | import symbol |
| `0x7001c20ab0` | `0x10` | 1 | `nn::fs::DeleteFile` | import symbol |
| `0x7001c20ac0` | `0x10` | 1 | `nn::fs::DeleteDirectory` | import symbol |
| `0x7001c20ad0` | `0x10` | 5 | `nn::fs::OpenDirectory` | import symbol |
| `0x7001c20ae0` | `0x10` | 5 | `nn::fs::CloseDirectory` | import symbol |
| `0x7001c20af0` | `0x10` | 5 | `nn::fs::ReadDirectory` | import symbol |
| `0x7001c20b00` | `0x10` | 1 | pthread_mutex_trylock | import symbol |
| `0x7001c20b10` | `0x10` | 1 | pthread_cond_init | import symbol |
| `0x7001c20b20` | `0x10` | 1 | pthread_cond_destroy | import symbol |
| `0x7001c20b30` | `0x10` | 1 | pthread_cond_timedwait | import symbol |
| `0x7001c20b40` | `0x10` | 1 | pthread_cond_wait | import symbol |
| `0x7001c20b50` | `0x10` | 2 | pthread_cond_signal | import symbol |
| `0x7001c20b60` | `0x10` | 1 | pthread_cond_broadcast | import symbol |
| `0x7001c20b70` | `0x10` | 3 | `nn::os::SetThreadName` | import symbol |
| `0x7001c20b80` | `0x10` | 6 | `nn::os::SetThreadCoreMask` | import symbol |
| `0x7001c20b90` | `0x10` | 3 | `nn::os::YieldThread` | import symbol |
| `0x7001c20ba0` | `0x10` | 1 | usleep | import symbol |
| `0x7001c20bb0` | `0x10` | 7 | `nn::os::GetSystemTick` | import symbol |
| `0x7001c20bc0` | `0x10` | 3 | `nn::os::ConvertToTimeSpan` | import symbol |
| `0x7001c20bd0` | `0x10` | 1 | `nn::os::SetDyingMessageRegion` | import symbol |
| `0x7001c20be0` | `0x10` | 1 | `nn::socket::GetHostEntByName` | import symbol |
| `0x7001c20bf0` | `0x10` | 1 | `nn::ssl::Context` | import symbol |
| `0x7001c20c00` | `0x10` | 1 | `nn::ssl::Context` | import symbol |
| `0x7001c20c10` | `0x10` | 1 | `nn::ssl::Context` | import symbol |
| `0x7001c20c20` | `0x10` | 1 | `nn::ssl::Context` | import symbol |
| `0x7001c20c30` | `0x10` | 1 | `nn::socket::Select` | import symbol |
| `0x7001c20c40` | `0x10` | 2 | `nn::socket::SendTo` | import symbol |
| `0x7001c20c50` | `0x10` | 2 | `nn::socket::RecvFrom` | import symbol |
| `0x7001c20c60` | `0x10` | 1 | `nn::socket::GetSockName` | import symbol |
| `0x7001c20c70` | `0x10` | 1 | `nn::socket::InetNtoa` | import symbol |
| `0x7001c20c80` | `0x10` | 1 | `nn::socket::InetNtohs` | import symbol |
| `0x7001c20c90` | `0x10` | 1 | `std::terminate` | import symbol |
| `0x7001c20ca0` | `0x10` | 1 | operator new | import symbol |
| `0x7001c20cb0` | `0x10` | 1 | `nn::oe::SetPerformanceConfiguration` | import symbol |
| `0x7001c20cc0` | `0x10` | 1 | `nn::fs::EnableGlobalFileDataCache` | import symbol |
| `0x7001c20cd0` | `0x10` | 2 | `nn::oe::GetPerformanceMode` | import symbol |
| `0x7001c20ce0` | `0x10` | 1 | `nn::oe::SetPerformanceModeChangedNotificationEnabled` | import symbol |
| `0x7001c20cf0` | `0x10` | 1 | `nn::oe::SetFocusHandlingMode` | import symbol |
| `0x7001c20d00` | `0x10` | 1 | nv::`SetGraphicsAllocator` | import symbol |
| `0x7001c20d10` | `0x10` | 1 | nv::`InitializeGraphics` | import symbol |
| `0x7001c20d20` | `0x10` | 1 | `nn::vi::Initialize` | import symbol |
| `0x7001c20d30` | `0x10` | 1 | `nn::vi::OpenDefaultDisplay` | import symbol |
| `0x7001c20d40` | `0x10` | 1 | `nn::vi::CreateLayer` | import symbol |
| `0x7001c20d50` | `0x10` | 1 | `nn::vi::GetNativeWindow` | import symbol |
| `0x7001c20d60` | `0x10` | 1 | `nvnBootstrapLoader` | import symbol |
| `0x7001c20d70` | `0x10` | 9 | thread-local initialization routine for g_currentOnionPool | import symbol |
| `0x7001c20d80` | `0x10` | 1 | `nn::oe::TryPopNotificationMessage` | import symbol |
| `0x7001c20d90` | `0x10` | 4 | `EngineBaseCommandContext`::s_pEngineBaseCommandContext | import symbol |
| `0x7001c20da0` | `0x10` | 3 | `__cxa_thread_atexit` | import symbol |
| `0x7001c20db0` | `0x10` | 2 | `std::__1::__shared_mutex_base` | import symbol |
| `0x7001c20dc0` | `0x10` | 2 | `std::__1::__shared_mutex_base` | import symbol |
| `0x7001c20dd0` | `0x10` | 4 | `std::__1::__shared_mutex_base` | import symbol |
| `0x7001c20de0` | `0x10` | 4 | `std::__1::__shared_mutex_base` | import symbol |
| `0x7001c20df0` | `0x10` | 3 | `std::__1::__shared_mutex_base` | import symbol |
| `0x7001c20e00` | `0x10` | 1 | `nn::os::QueryMemoryInfo` | import symbol |
| `0x7001c20e10` | `0x10` | 1 | `nn::os::SetMemoryHeapSize` | import symbol |
| `0x7001c20e20` | `0x10` | 1 | `nn::os::AllocateMemoryBlock` | import symbol |
| `0x7001c20e30` | `0x10` | 2 | `nn::mem::StandardAllocator` | import symbol |
| `0x7001c20e40` | `0x10` | 3 | `nn::mem::StandardAllocator` | import symbol |
| `0x7001c20e50` | `0x10` | 2 | `nn::mem::StandardAllocator` | import symbol |
| `0x7001c20e60` | `0x10` | 1 | `nn::os::SetMemoryAllocatorForThreadLocal` | import symbol |
| `0x7001c20e70` | `0x10` | 4 | `nn::diag::detail` | import symbol |
| `0x7001c20e80` | `0x10` | 1 | `nn::diag::detail` | import symbol |
| `0x7001c20e90` | `0x10` | 2 | `nn::mem::StandardAllocator` | import symbol |
| `0x7001c20ea0` | `0x10` | 5 | `nn::mem::StandardAllocator` | import symbol |
| `0x7001c20eb0` | `0x10` | 3 | `std::__1::future` | import symbol |
| `0x7001c20ec0` | `0x10` | 1 | `std::__1::promise` | import symbol |
| `0x7001c20ed0` | `0x10` | 1 | `std::__1::promise` | import symbol |
| `0x7001c20ee0` | `0x10` | 3 | `std::__1::promise` | import symbol |
| `0x7001c20ef0` | `0x10` | 1 | `std::__1::__assoc_sub_state` | import symbol |
| `0x7001c20f00` | `0x10` | 6 | thread-local initialization routine for g_isMLBThread | import symbol |
| `0x7001c20f10` | `0x10` | 1 | `std::__1::promise` | import symbol |
| `0x7001c20f20` | `0x10` | 21 | thread-local initialization routine for `TextureSet`::s_pActiveTextureSet | import symbol |
| `0x7001c20f30` | `0x10` | 5 | localtime | import symbol |
| `0x7001c20f40` | `0x10` | 2 | fputs | import symbol |
| `0x7001c20f50` | `0x10` | 3 | strftime | import symbol |
| `0x7001c20f60` | `0x10` | 3 | `nn::oe::DisableRecording` | import symbol |
| `0x7001c20f70` | `0x10` | 3 | `nn::oe::DisableScreenShot` | import symbol |
| `0x7001c20f80` | `0x10` | 1 | `nn::oe::EnableRecording` | import symbol |
| `0x7001c20f90` | `0x10` | 1 | `nn::oe::EnableScreenShot` | import symbol |
| `0x7001c20fa0` | `0x10` | 3 | `std::__1::random_device` | import symbol |
| `0x7001c20fb0` | `0x10` | 2 | `std::__1::random_device` | import symbol |
| `0x7001c20fc0` | `0x10` | 3 | `std::__1::random_device` | import symbol |
| `0x7001c20fd0` | `0x10` | 1 | `nn::err::ErrorCode` | import symbol |
| `0x7001c20fe0` | `0x10` | 1 | isprint | import symbol |
| `0x7001c20ff0` | `0x10` | 1 | `std::__1::basic_istream` | import symbol |
| `0x7001c21000` | `0x10` | 1 | `std::__1::basic_istream` | import symbol |
| `0x7001c21010` | `0x10` | 4 | `std::__1::chrono` | import symbol |
| `0x7001c21020` | `0x10` | 1 | `std::__1::chrono` | import symbol |
| `0x7001c21030` | `0x10` | 6 | isalpha | import symbol |
| `0x7001c21040` | `0x10` | 1 | vfprintf | import symbol |
| `0x7001c21050` | `0x10` | 3 | `std::__1::basic_string` | import symbol |
| `0x7001c21060` | `0x10` | 1 | ctime | import symbol |
| `0x7001c21070` | `0x10` | 1 | `nn::fs::GetFreeSpaceSize` | import symbol |
| `0x7001c21080` | `0x10` | 3 | `nn::fs::Unmount` | import symbol |
| `0x7001c21090` | `0x10` | 1 | `nn::fs::GetSaveDataSize` | import symbol |
| `0x7001c210a0` | `0x10` | 1 | `nn::fs::ExtendSaveData` | import symbol |
| `0x7001c210b0` | `0x10` | 2 | `nn::fs::MountSaveData` | import symbol |
| `0x7001c210c0` | `0x10` | 2 | `nn::fs::GetDirectoryEntryCount` | import symbol |
| `0x7001c210d0` | `0x10` | 1 | `nn::time::StandardUserSystemClock` | import symbol |
| `0x7001c210e0` | `0x10` | 3 | `nn::fs::ReadFile` | import symbol |
| `0x7001c210f0` | `0x10` | 2 | `nn::fs::DeleteDirectoryRecursively` | import symbol |
| `0x7001c21100` | `0x10` | 7 | `nn::hid::GetNpadStyleSet` | import symbol |
| `0x7001c21110` | `0x10` | 4 | modff | import symbol |
| `0x7001c21120` | `0x10` | 8 | log10 | import symbol |
| `0x7001c21130` | `0x10` | 9 | bsearch | import symbol |
| `0x7001c21140` | `0x10` | 12 | strspn | import symbol |
| `0x7001c21150` | `0x10` | 9 | strcspn | import symbol |
| `0x7001c21160` | `0x10` | 1 | thread-local initialization routine for Model::s_bAppendFilenameExt | import symbol |
| `0x7001c21170` | `0x10` | 6 | thread-local initialization routine for Model::s_ppDependencies | import symbol |
| `0x7001c21180` | `0x10` | 6 | thread-local initialization routine for Model::s_nDependencyCount | import symbol |
| `0x7001c21190` | `0x10` | 3 | `std::__1::stof` | import symbol |
| `0x7001c211a0` | `0x10` | 2 | ldexp | import symbol |
| `0x7001c211b0` | `0x10` | 1 | `std::__1::basic_string` | import symbol |
| `0x7001c211c0` | `0x10` | 7 | strerror | import symbol |
| `0x7001c211d0` | `0x10` | 1 | freopen | import symbol |
| `0x7001c211e0` | `0x10` | 4 | getc | import symbol |
| `0x7001c211f0` | `0x10` | 1 | longjmp | import symbol |
| `0x7001c21200` | `0x10` | 1 | setjmp | import symbol |
| `0x7001c21210` | `0x10` | 2 | frexp | import symbol |
| `0x7001c21220` | `0x10` | 2 | strcoll | import symbol |
| `0x7001c21230` | `0x10` | 4 | fmod | import symbol |
| `0x7001c21240` | `0x10` | 2 | strpbrk | import symbol |
| `0x7001c21250` | `0x10` | 1 | clock | import symbol |
| `0x7001c21260` | `0x10` | 1 | clearerr | import symbol |
| `0x7001c21270` | `0x10` | 2 | isxdigit | import symbol |
| `0x7001c21280` | `0x10` | 1 | setvbuf | import symbol |
| `0x7001c21290` | `0x10` | 2 | iscntrl | import symbol |
| `0x7001c212a0` | `0x10` | 1 | ispunct | import symbol |
| `0x7001c212b0` | `0x10` | 1 | asin | import symbol |
| `0x7001c212c0` | `0x10` | 1 | atan2 | import symbol |
| `0x7001c212d0` | `0x10` | 9 | exp | import symbol |
| `0x7001c212e0` | `0x10` | 1 | log2 | import symbol |
| `0x7001c212f0` | `0x10` | 1 | tan | import symbol |
| `0x7001c21300` | `0x10` | 1 | cosh | import symbol |
| `0x7001c21310` | `0x10` | 1 | sinh | import symbol |
| `0x7001c21320` | `0x10` | 1 | tanh | import symbol |
| `0x7001c21330` | `0x10` | 2 | fgets | import symbol |
| `0x7001c21340` | `0x10` | 1 | cbrt | import symbol |
| `0x7001c21350` | `0x10` | 1 | cbrtf | import symbol |
| `0x7001c21360` | `0x10` | 1 | thread-local initialization routine for `MultiTaskQueueProcessor`::s_threadIndex | import symbol |
| `0x7001c21370` | `0x10` | 4 | thread-local initialization routine for `CameraBase`::s_CreateShadowMapAtlasGroupIndex | import symbol |
| `0x7001c21380` | `0x10` | 1 | `nn::account::Initialize` | import symbol |
| `0x7001c21390` | `0x10` | 1 | `nn::account::TryOpenPreselectedUser` | import symbol |
| `0x7001c213a0` | `0x10` | 1 | `nn::account::GetUserId` | import symbol |
| `0x7001c213b0` | `0x10` | 1 | `nn::account::CloseUser` | import symbol |
| `0x7001c213c0` | `0x10` | 1 | `nn::oe::GetCurrentFocusState` | import symbol |
| `0x7001c213d0` | `0x10` | 1 | `nn::hid::GetVibrationDeviceHandles` | import symbol |
| `0x7001c213e0` | `0x10` | 1 | `nn::hid::InitializeVibrationDevice` | import symbol |
| `0x7001c213f0` | `0x10` | 1 | `nn::hid::GetVibrationDeviceInfo` | import symbol |
| `0x7001c21400` | `0x10` | 1 | `nn::hid::GetSupportedNpadStyleSet` | import symbol |
| `0x7001c21410` | `0x10` | 1 | `nn::hid::SendVibrationValue` | import symbol |
| `0x7001c21420` | `0x10` | 2 | `nn::hid::ControllerSupportArg` | import symbol |
| `0x7001c21430` | `0x10` | 2 | `nn::hid::SetExplainText` | import symbol |
| `0x7001c21440` | `0x10` | 2 | `nn::hid::ShowControllerSupport` | import symbol |
| `0x7001c21450` | `0x10` | 1 | `nn::hid::InitializeNpad` | import symbol |
| `0x7001c21460` | `0x10` | 1 | `nn::hid::SetSupportedNpadIdType` | import symbol |
| `0x7001c21470` | `0x10` | 1 | `nn::hid::SetNpadJoyHoldType` | import symbol |
| `0x7001c21480` | `0x10` | 2 | `nn::hid::SetSupportedNpadStyleSet` | import symbol |
| `0x7001c21490` | `0x10` | 1 | `nn::hid::GetNpadState` | import symbol |
| `0x7001c214a0` | `0x10` | 1 | `nn::hid::GetNpadState` | import symbol |
| `0x7001c214b0` | `0x10` | 1 | `nn::hid::GetNpadState` | import symbol |
| `0x7001c214c0` | `0x10` | 1 | `nn::hid::GetNpadState` | import symbol |
| `0x7001c214d0` | `0x10` | 1 | `nn::hid::GetNpadState` | import symbol |
| `0x7001c214e0` | `0x10` | 1 | `nn::hid::InitializeTouchScreen` | import symbol |
| `0x7001c214f0` | `0x10` | 1 | hid::`GetTouchScreenStates` | import symbol |
| `0x7001c21500` | `0x10` | 1 | modf | import symbol |
| `0x7001c21510` | `0x10` | 7 | atol | import symbol |
| `0x7001c21520` | `0x10` | 1 | htonl | import symbol |
| `0x7001c21530` | `0x10` | 1 | ntohl | import symbol |
| `0x7001c21540` | `0x10` | 1 | htons | import symbol |
| `0x7001c21550` | `0x10` | 1 | ntohs | import symbol |
| `0x7001c21560` | `0x10` | 1 | `nn::err::ShowError` | import symbol |
| `0x7001c21570` | `0x10` | 1 | `nn::err::ShowError` | import symbol |
| `0x7001c21580` | `0x10` | 1 | `nn::nifm::HandleNetworkRequestErrorResult` | import symbol |
| `0x7001c21590` | `0x10` | 1 | select | import symbol |
| `0x7001c215a0` | `0x10` | 1 | `nn::time::Initialize` | import symbol |
| `0x7001c215b0` | `0x10` | 1 | `nn::nifm::Initialize` | import symbol |
| `0x7001c215c0` | `0x10` | 1 | `nn::socket::Initialize` | import symbol |
| `0x7001c215d0` | `0x10` | 1 | `nn::nifm::CancelNetworkRequest` | import symbol |
| `0x7001c215e0` | `0x10` | 2 | `nn::nifm::IsNetworkRequestOnHold` | import symbol |
| `0x7001c215f0` | `0x10` | 1 | `nn::nifm::SubmitNetworkRequest` | import symbol |
| `0x7001c21600` | `0x10` | 2 | `nn::nifm::IsNetworkAvailable` | import symbol |
| `0x7001c21610` | `0x10` | 1 | `nn::pl::IsRunningOnOunce` | import symbol |
| `0x7001c21620` | `0x10` | 1 | `nn::nifm::GetCurrentPrimaryIpAddress` | import symbol |
| `0x7001c21630` | `0x10` | 1 | `nn::ngc::ProfanityFilter` | import symbol |
| `0x7001c21640` | `0x10` | 1 | `nn::ngc::ProfanityFilter` | import symbol |
| `0x7001c21650` | `0x10` | 1 | `nn::friends::Initialize` | import symbol |
| `0x7001c21660` | `0x10` | 1 | `nn::friends::SetAllocator` | import symbol |
| `0x7001c21670` | `0x10` | 1 | `nn::ec::InitializeForShopServiceAccessors` | import symbol |
| `0x7001c21680` | `0x10` | 1 | `nn::ec::InitializePurchasedEvent` | import symbol |
| `0x7001c21690` | `0x10` | 2 | `nn::ec::GetPurchasedEvent` | import symbol |
| `0x7001c216a0` | `0x10` | 3 | `nn::os::ClearSystemEvent` | import symbol |
| `0x7001c216b0` | `0x10` | 1 | `nn::ec::FinalizeForShopServiceAccessors` | import symbol |
| `0x7001c216c0` | `0x10` | 1 | `nn::ngc::ProfanityFilter` | import symbol |
| `0x7001c216d0` | `0x10` | 3 | `nn::os::TryWaitSystemEvent` | import symbol |
| `0x7001c216e0` | `0x10` | 1 | `nn::ec::PopPurchasedItemInfo` | import symbol |
| `0x7001c216f0` | `0x10` | 1 | `nn::friends::NotificationQueue` | import symbol |
| `0x7001c21700` | `0x10` | 1 | `nn::oe::GetServerEnvironmentType` | import symbol |
| `0x7001c21710` | `0x10` | 1 | `nn::friends::NotificationQueue` | import symbol |
| `0x7001c21720` | `0x10` | 1 | `nn::account::GetNickname` | import symbol |
| `0x7001c21730` | `0x10` | 3 | `nn::account::IsNetworkServiceAccountAvailable` | import symbol |
| `0x7001c21740` | `0x10` | 1 | `nn::account::GetNetworkServiceAccountId` | import symbol |
| `0x7001c21750` | `0x10` | 1 | `nn::friends::NotificationQueue` | import symbol |
| `0x7001c21760` | `0x10` | 1 | `nn::friends::NotificationQueue` | import symbol |
| `0x7001c21770` | `0x10` | 1 | `nn::friends::NotificationQueue` | import symbol |
| `0x7001c21780` | `0x10` | 1 | `nn::friends::NotificationQueue` | import symbol |
| `0x7001c21790` | `0x10` | 1 | `nn::friends::GetFriendList` | import symbol |
| `0x7001c217a0` | `0x10` | 1 | `nn::friends::GetBlockedUserList` | import symbol |
| `0x7001c217b0` | `0x10` | 1 | `nn::account::EnsureNetworkServiceAccountAvailable` | import symbol |
| `0x7001c217c0` | `0x10` | 1 | `nn::friends::AsyncContext` | import symbol |
| `0x7001c217d0` | `0x10` | 1 | `nn::friends::EnsureFriendListAvailable` | import symbol |
| `0x7001c217e0` | `0x10` | 1 | `nn::friends::AsyncContext` | import symbol |
| `0x7001c217f0` | `0x10` | 4 | `nn::os::WaitSystemEvent` | import symbol |
| `0x7001c21800` | `0x10` | 8 | `nn::os::DestroySystemEvent` | import symbol |
| `0x7001c21810` | `0x10` | 1 | `nn::friends::AsyncContext` | import symbol |
| `0x7001c21820` | `0x10` | 1 | `nn::friends::EnsureBlockedUserListAvailable` | import symbol |
| `0x7001c21830` | `0x10` | 2 | `nn::account::AsyncContext` | import symbol |
| `0x7001c21840` | `0x10` | 2 | `nn::account::EnsureNetworkServiceAccountIdTokenCacheAsync` | import symbol |
| `0x7001c21850` | `0x10` | 2 | `nn::account::AsyncContext` | import symbol |
| `0x7001c21860` | `0x10` | 2 | `nn::account::AsyncContext` | import symbol |
| `0x7001c21870` | `0x10` | 1 | `nn::account::LoadNetworkServiceAccountIdTokenCache` | import symbol |
| `0x7001c21880` | `0x10` | 1 | `nn::account::NintendoAccountAuthorizationRequestContext` | import symbol |
| `0x7001c21890` | `0x10` | 1 | `nn::account::CreateNintendoAccountAuthorizationRequest` | import symbol |
| `0x7001c218a0` | `0x10` | 1 | `nn::account::NintendoAccountAuthorizationRequestContext` | import symbol |
| `0x7001c218b0` | `0x10` | 1 | `nn::account::NintendoAccountAuthorizationRequestContext` | import symbol |
| `0x7001c218c0` | `0x10` | 1 | `nn::account::NintendoAccountAuthorizationRequestContext` | import symbol |
| `0x7001c218d0` | `0x10` | 1 | `nn::account::NintendoAccountAuthorizationRequestContext` | import symbol |
| `0x7001c218e0` | `0x10` | 1 | `nn::account::NintendoAccountAuthorizationRequestContext` | import symbol |
| `0x7001c218f0` | `0x10` | 1 | `nn::account::ShowLicenseRequirementsForNetworkService` | import symbol |
| `0x7001c21900` | `0x10` | 1 | `nn::web::ShowWebPageArg` | import symbol |
| `0x7001c21910` | `0x10` | 1 | `nn::web::ShowWebPageArg` | import symbol |
| `0x7001c21920` | `0x10` | 1 | `nn::web::WebPageReturnValue` | import symbol |
| `0x7001c21930` | `0x10` | 1 | `nn::web::ShowWebPage` | import symbol |
| `0x7001c21940` | `0x10` | 6 | `nn::oe::GetDesiredLanguage` | import symbol |
| `0x7001c21950` | `0x10` | 3 | `nn::friends::ShowUserDetailInfo` | import symbol |
| `0x7001c21960` | `0x10` | 1 | `nn::friends::ShowFriendList` | import symbol |
| `0x7001c21970` | `0x10` | 3 | `nn::ec::ShopServiceAccessor` | import symbol |
| `0x7001c21980` | `0x10` | 3 | `nn::ec::ShopServiceAccessor` | import symbol |
| `0x7001c21990` | `0x10` | 3 | `nn::ec::ShopServiceAccessor` | import symbol |
| `0x7001c219a0` | `0x10` | 3 | `nn::ec::ShopServiceAccessor` | import symbol |
| `0x7001c219b0` | `0x10` | 3 | `nn::ec::ShopServiceAccessor` | import symbol |
| `0x7001c219c0` | `0x10` | 3 | `nn::ec::ShopServiceAccessor` | import symbol |
| `0x7001c219d0` | `0x10` | 3 | `nn::ec::ShopServiceAccessor` | import symbol |
| `0x7001c219e0` | `0x10` | 3 | `nn::ec::ShopServiceAccessor` | import symbol |
| `0x7001c219f0` | `0x10` | 3 | `nn::ec::ShopServiceAccessor` | import symbol |
| `0x7001c21a00` | `0x10` | 3 | `nn::ec::ShopServiceAccessor` | import symbol |
| `0x7001c21a10` | `0x10` | 3 | `nn::ec::ShopServiceAccessor` | import symbol |
| `0x7001c21a20` | `0x10` | 1 | `nn::ec::ShowShopApplicationInformation` | import symbol |
| `0x7001c21a30` | `0x10` | 1 | `nn::ec::ShowShopConsumableItemDetail` | import symbol |
| `0x7001c21a40` | `0x10` | 1 | `nn::ec::ShowShopProductDetails` | import symbol |
| `0x7001c21a50` | `0x10` | 1 | `nn::pctl::IsFreeCommunicationAvailable` | import symbol |
| `0x7001c21a60` | `0x10` | 1 | `nn::pctl::EndFreeCommunication` | import symbol |
| `0x7001c21a70` | `0x10` | 1 | `nn::pctl::TryBeginFreeCommunication` | import symbol |
| `0x7001c21a80` | `0x10` | 4 | `nn::account::AsyncContext` | import symbol |
| `0x7001c21a90` | `0x10` | 1 | timegm | import symbol |
| `0x7001c21aa0` | `0x10` | 1 | `nn::ssl::Initialize` | import symbol |
| `0x7001c21ab0` | `0x10` | 1 | `nn::ssl::Finalize` | import symbol |
| `0x7001c21ac0` | `0x10` | 1 | `nn::socket::Poll` | import symbol |
| `0x7001c21ad0` | `0x10` | 1 | `nn::socket::Ioctl` | import symbol |
| `0x7001c21ae0` | `0x10` | 1 | `nn::os::SetThreadNamePointer` | import symbol |
| `0x7001c21af0` | `0x10` | 5 | `nn::os::WaitThread` | import symbol |
| `0x7001c21b00` | `0x10` | 8 | gettimeofday | import symbol |
| `0x7001c21b10` | `0x10` | 2 | gmtime | import symbol |
| `0x7001c21b20` | `0x10` | 3 | `nn::time::StandardNetworkSystemClock` | import symbol |
| `0x7001c21b30` | `0x10` | 3 | `nn::time::StandardNetworkSystemClock` | import symbol |
| `0x7001c21b40` | `0x10` | 2 | `nn::time::GetDeviceLocationName` | import symbol |
| `0x7001c21b50` | `0x10` | 2 | `nn::time::LoadTimeZoneRule` | import symbol |
| `0x7001c21b60` | `0x10` | 2 | `nn::time::StandardNetworkSystemClock` | import symbol |
| `0x7001c21b70` | `0x10` | 2 | `nn::time::ToCalendarTime` | import symbol |
| `0x7001c21b80` | `0x10` | 1 | inet_pton | import symbol |
| `0x7001c21b90` | `0x10` | 1 | inet_ntop | import symbol |
| `0x7001c21ba0` | `0x10` | 1 | `nn::socket::GetHError` | import symbol |
| `0x7001c21bb0` | `0x10` | 1 | `nn::socket::HStrError` | import symbol |
| `0x7001c21bc0` | `0x10` | 2 | getenv | import symbol |
| `0x7001c21bd0` | `0x10` | 1 | strerror_r | import symbol |
| `0x7001c21be0` | `0x10` | 1 | gmtime_r | import symbol |
| `0x7001c21bf0` | `0x10` | 1 | pthread_rwlock_init | import symbol |
| `0x7001c21c00` | `0x10` | 1 | pthread_rwlock_rdlock | import symbol |
| `0x7001c21c10` | `0x10` | 1 | pthread_rwlock_wrlock | import symbol |
| `0x7001c21c20` | `0x10` | 1 | pthread_rwlock_unlock | import symbol |
| `0x7001c21c30` | `0x10` | 1 | pthread_rwlock_destroy | import symbol |
| `0x7001c21c40` | `0x10` | 1 | pthread_once | import symbol |
| `0x7001c21c50` | `0x10` | 1 | pthread_key_create | import symbol |
| `0x7001c21c60` | `0x10` | 1 | pthread_getspecific | import symbol |
| `0x7001c21c70` | `0x10` | 1 | pthread_key_delete | import symbol |
| `0x7001c21c80` | `0x10` | 1 | pthread_self | import symbol |
| `0x7001c21c90` | `0x10` | 3 | `nn::crypto::GenerateCryptographicallyRandomBytes` | import symbol |
| `0x7001c21ca0` | `0x10` | 7 | thread-local initialization routine for Model::s_bEnableAddToGlobalList | import symbol |
| `0x7001c21cb0` | `0x10` | 3 | thread-local initialization routine for `HairCompute`::s_bForceMaskHairDynamics | import symbol |
| `0x7001c21cc0` | `0x10` | 5 | thread-local initialization routine for `PlayerShaderSpecFresnel` | import symbol |
| `0x7001c21cd0` | `0x10` | 3 | thread-local initialization routine for PS3Head::s_iAccCloneThreadIndex | import symbol |
| `0x7001c21ce0` | `0x10` | 1 | `EngineBaseCommandContext`::s_pThreadStack | import symbol |
| `0x7001c21cf0` | `0x10` | 1 | thread-local initialization routine for Model::s_pAllocator | import symbol |
| `0x7001c21d00` | `0x10` | 2 | `std::__1::basic_istream` | import symbol |
| `0x7001c21d10` | `0x10` | 1 | `std::__1::basic_istream` | import symbol |
| `0x7001c21d20` | `0x10` | 3 | `std::__1::basic_istream` | import symbol |
| `0x7001c21d30` | `0x10` | 2 | `std::__1::basic_ostream` | import symbol |
| `0x7001c21d40` | `0x10` | 3 | `nn::audio::GetAudioOutChannelCount` | import symbol |
| `0x7001c21d50` | `0x10` | 2 | `nn::audio::GetAudioOutSampleRate` | import symbol |
| `0x7001c21d60` | `0x10` | 1 | `nn::audio::GetAudioOutSampleFormat` | import symbol |
| `0x7001c21d70` | `0x10` | 4 | `nn::audio::StopAudioOut` | import symbol |
| `0x7001c21d80` | `0x10` | 1 | `nn::audio::ListAudioOuts` | import symbol |
| `0x7001c21d90` | `0x10` | 3 | `nn::audio::StartAudioOut` | import symbol |
| `0x7001c21da0` | `0x10` | 2 | `nn::audio::CloseAudioOut` | import symbol |
| `0x7001c21db0` | `0x10` | 3 | `nn::audio::GetAudioOutBufferDataPointer` | import symbol |
| `0x7001c21dc0` | `0x10` | 2 | `nn::audio::InitializeAudioOutParameter` | import symbol |
| `0x7001c21dd0` | `0x10` | 1 | `nn::audio::OpenAudioOut` | import symbol |
| `0x7001c21de0` | `0x10` | 2 | `nn::audio::SetAudioOutBufferInfo` | import symbol |
| `0x7001c21df0` | `0x10` | 2 | `nn::audio::GetReleasedAudioOutBuffer` | import symbol |
| `0x7001c21e00` | `0x10` | 1 | `nn::audio::ContainsAudioOutBuffer` | import symbol |
| `0x7001c21e10` | `0x10` | 1 | `nn::audio::GetAudioOutBufferDataSize` | import symbol |
| `0x7001c21e20` | `0x10` | 3 | `nn::audio::AppendAudioOutBuffer` | import symbol |
| `0x7001c21e30` | `0x10` | 2 | `nn::audio::GetAudioOutState` | import symbol |
| `0x7001c21e40` | `0x10` | 2 | `nn::audio::GetAudioInChannelCount` | import symbol |
| `0x7001c21e50` | `0x10` | 4 | `nn::audio::GetAudioInSampleRate` | import symbol |
| `0x7001c21e60` | `0x10` | 3 | `nn::audio::GetAudioInSampleFormat` | import symbol |
| `0x7001c21e70` | `0x10` | 3 | `nn::audio::StopAudioIn` | import symbol |
| `0x7001c21e80` | `0x10` | 1 | `nn::audio::ListAudioIns` | import symbol |
| `0x7001c21e90` | `0x10` | 1 | `nn::audio::StartAudioIn` | import symbol |
| `0x7001c21ea0` | `0x10` | 1 | `nn::audio::CloseAudioIn` | import symbol |
| `0x7001c21eb0` | `0x10` | 2 | `nn::audio::GetAudioInBufferDataPointer` | import symbol |
| `0x7001c21ec0` | `0x10` | 1 | `nn::audio::InitializeAudioInParameter` | import symbol |
| `0x7001c21ed0` | `0x10` | 1 | `nn::audio::OpenDefaultAudioIn` | import symbol |
| `0x7001c21ee0` | `0x10` | 1 | `nn::audio::SetAudioInBufferInfo` | import symbol |
| `0x7001c21ef0` | `0x10` | 2 | `nn::audio::AppendAudioInBuffer` | import symbol |
| `0x7001c21f00` | `0x10` | 1 | `nn::audio::GetReleasedAudioInBuffer` | import symbol |
| `0x7001c21f10` | `0x10` | 1 | `nn::audio::GetAudioInBufferDataSize` | import symbol |
| `0x7001c21f20` | `0x10` | 1 | `nn::audio::GetAudioInBufferCount` | import symbol |
| `0x7001c21f30` | `0x10` | 4 | exp2 | import symbol |
| `0x7001c21f40` | `0x10` | 1 | mktime | import symbol |
| `0x7001c21f50` | `0x10` | 1 | `std::__1::chrono` | import symbol |
| `0x7001c21f60` | `0x10` | 1 | operator delete[] | import symbol |
| `0x7001c21f70` | `0x10` | 1 | operator new[] | import symbol |
| `0x7001c21f80` | `0x10` | 1 | __1::`__sort` | import symbol |
| `0x7001c21f90` | `0x10` | 5 | thread-local initialization routine for `RenderStateBlock`::s_cur | import symbol |
| `0x7001c21fa0` | `0x10` | 1 | `std::__1::stoul` | import symbol |
| `0x7001c21fb0` | `0x10` | 1 | `std::__1::basic_ostream` | import symbol |
| `0x7001c21fc0` | `0x10` | 1 | `std::__1::basic_string` | import symbol |
| `0x7001c21fd0` | `0x10` | 1 | nnsocketResolverSetOption | import symbol |
| `0x7001c21fe0` | `0x10` | 11 | nnsocketGetLastErrno | import symbol |
| `0x7001c21ff0` | `0x10` | 1 | nnosSleepThread | import symbol |
| `0x7001c22000` | `0x10` | 8 | nnosLockMutex | import symbol |
| `0x7001c22010` | `0x10` | 8 | nnosUnlockMutex | import symbol |
| `0x7001c22020` | `0x10` | 2 | nnosInitializeMutex | import symbol |
| `0x7001c22030` | `0x10` | 1 | nnsocketResolverGetOption | import symbol |
| `0x7001c22040` | `0x10` | 2 | nnosFinalizeMutex | import symbol |
| `0x7001c22050` | `0x10` | 1 | nnsocketGetPeerName | import symbol |
| `0x7001c22060` | `0x10` | 2 | nnsocketGetSockName | import symbol |
| `0x7001c22070` | `0x10` | 3 | nnsocketInetNtohs | import symbol |
| `0x7001c22080` | `0x10` | 3 | nnsocketSetLastErrno | import symbol |
| `0x7001c22090` | `0x10` | 1 | nnsocketGetSockOpt | import symbol |
| `0x7001c220a0` | `0x10` | 1 | nnsocketClose | import symbol |
| `0x7001c220b0` | `0x10` | 2 | nnsocketSetSockOpt | import symbol |
| `0x7001c220c0` | `0x10` | 4 | nnsocketInetHtons | import symbol |
| `0x7001c220d0` | `0x10` | 1 | nnsocketBind | import symbol |
| `0x7001c220e0` | `0x10` | 1 | nnsocketConnect | import symbol |
| `0x7001c220f0` | `0x10` | 3 | nnsocketRecv | import symbol |
| `0x7001c22100` | `0x10` | 1 | nnsocketSocket | import symbol |
| `0x7001c22110` | `0x10` | 1 | nnsocketGetHostByNameWithOptions | import symbol |
| `0x7001c22120` | `0x10` | 1 | `_nnmusl_socket_TranslateNnmuslFileDescriptorOrPassThrough` | import symbol |
| `0x7001c22130` | `0x10` | 2 | nnsocketFcntl | import symbol |
| `0x7001c22140` | `0x10` | 2 | nnsocketPoll | import symbol |
| `0x7001c22150` | `0x10` | 1 | nnsocketSend | import symbol |
| `0x7001c22160` | `0x10` | 4 | nndetailDiagAbortNoMessageImpl | import symbol |
| `0x7001c22170` | `0x10` | 1 | `nn::util::ReferSymbol` | import symbol |
| `0x7001c22180` | `0x10` | 1 | nnsslInitialize | import symbol |
| `0x7001c22190` | `0x10` | 9 | nnResultIsFailure | import symbol |
| `0x7001c221a0` | `0x10` | 1 | nnsslFinalize | import symbol |
| `0x7001c221b0` | `0x10` | 1 | nnsslConnectionPeek | import symbol |
| `0x7001c221c0` | `0x10` | 1 | nnsslConnectionPending | import symbol |
| `0x7001c221d0` | `0x10` | 2 | nnResultIsSuccess | import symbol |
| `0x7001c221e0` | `0x10` | 2 | nnResultGetModule | import symbol |
| `0x7001c221f0` | `0x10` | 2 | nnResultGetDescription | import symbol |
| `0x7001c22200` | `0x10` | 1 | nnsslConnectionDoHandshakeWithCertBuffer | import symbol |
| `0x7001c22210` | `0x10` | 2 | nnsslContextGetContextId | import symbol |
| `0x7001c22220` | `0x10` | 1 | nnsslConnectionCreate | import symbol |
| `0x7001c22230` | `0x10` | 1 | nnsslConnectionSetOption | import symbol |
| `0x7001c22240` | `0x10` | 1 | nnsslConnectionSetSocketDescriptor | import symbol |
| `0x7001c22250` | `0x10` | 1 | nnsslConnectionSetHostName | import symbol |
| `0x7001c22260` | `0x10` | 1 | nnsslConnectionSetVerifyOption | import symbol |
| `0x7001c22270` | `0x10` | 1 | nnsslConnectionSetSessionCacheMode | import symbol |
| `0x7001c22280` | `0x10` | 1 | nnsslConnectionGetNextAlpnProto | import symbol |
| `0x7001c22290` | `0x10` | 2 | nnsslContextDestroy | import symbol |
| `0x7001c222a0` | `0x10` | 1 | nnsslConnectionGetVerifyCertError | import symbol |
| `0x7001c222b0` | `0x10` | 1 | nnsslConnectionSetNextAlpnProto | import symbol |
| `0x7001c222c0` | `0x10` | 1 | nnsslConnectionSetIoMode | import symbol |
| `0x7001c222d0` | `0x10` | 1 | nnsslConnectionRead | import symbol |
| `0x7001c222e0` | `0x10` | 1 | nnsslConnectionWrite | import symbol |
| `0x7001c222f0` | `0x10` | 1 | nnsslConnectionGetConnectionId | import symbol |
| `0x7001c22300` | `0x10` | 1 | nnsslConnectionDestroy | import symbol |
| `0x7001c22310` | `0x10` | 1 | `nn::ssl::Context` | import symbol |
| `0x7001c22320` | `0x10` | 1 | `nn::ssl::Context` | import symbol |
| `0x7001c22330` | `0x10` | 1 | `nn::ssl::Context` | import symbol |
| `0x7001c22340` | `0x10` | 1 | `nn::nsd::ResolveEx` | import symbol |
| `0x7001c22350` | `0x10` | 1 | `nn::nifm::GetCurrentProxySetting` | import symbol |
| `0x7001c22360` | `0x10` | 1 | nnosGetSystemTick | import symbol |
| `0x7001c22370` | `0x10` | 1 | nnosGetSystemTickFrequency | import symbol |
| `0x7001c22380` | `0x10` | 1 | nnsocketInetHtonl | import symbol |
| `0x7001c22390` | `0x10` | 1 | nnsocketInetNtohl | import symbol |
| `0x7001c223a0` | `0x10` | 1 | nnosGetCurrentThread | import symbol |
| `0x7001c223b0` | `0x10` | 1 | nnosGetThreadPriority | import symbol |
| `0x7001c223c0` | `0x10` | 1 | nnosCreateThread | import symbol |
| `0x7001c223d0` | `0x10` | 1 | nnosGetThreadCoreMask | import symbol |
| `0x7001c223e0` | `0x10` | 1 | nnosSetThreadCoreMask | import symbol |
| `0x7001c223f0` | `0x10` | 1 | nnosSetThreadNamePointer | import symbol |
| `0x7001c22400` | `0x10` | 1 | nnosDestroyThread | import symbol |
| `0x7001c22410` | `0x10` | 1 | nnosInitializeEvent | import symbol |
| `0x7001c22420` | `0x10` | 2 | nnosStartThread | import symbol |
| `0x7001c22430` | `0x10` | 2 | nnosWaitEvent | import symbol |
| `0x7001c22440` | `0x10` | 2 | nnosFinalizeEvent | import symbol |
| `0x7001c22450` | `0x10` | 3 | nnosSignalEvent | import symbol |
| `0x7001c22460` | `0x10` | 2 | nnosWaitThread | import symbol |
| `0x7001c22470` | `0x10` | 4 | `nn::os::GetSystemTickFrequency` | import symbol |
| `0x7001c22480` | `0x10` | 1 | `nn::mem::StandardAllocator` | import symbol |
| `0x7001c22490` | `0x10` | 5 | `nn::mem::StandardAllocator` | import symbol |
| `0x7001c224a0` | `0x10` | 2 | `nn::os::GetThreadId` | import symbol |
| `0x7001c224b0` | `0x10` | 2 | `nn::mem::StandardAllocator` | import symbol |
| `0x7001c224c0` | `0x10` | 3 | `nn::os::SignalConditionVariable` | import symbol |
| `0x7001c224d0` | `0x10` | 2 | `nn::os::TimedWaitConditionVariable` | import symbol |
| `0x7001c224e0` | `0x10` | 3 | `nn::os::FinalizeConditionVariable` | import symbol |
| `0x7001c224f0` | `0x10` | 3 | `nn::os::InitializeConditionVariable` | import symbol |
| `0x7001c22500` | `0x10` | 2 | `nn::os::GetSystemTickOrdered` | import symbol |
| `0x7001c22510` | `0x10` | 1 | `nn::audio::OpenDefaultAudioOut` | import symbol |
| `0x7001c22520` | `0x10` | 2 | `nn::audio::GetActiveAudioDeviceName` | import symbol |
| `0x7001c22530` | `0x10` | 2 | `nn::audio::GetActiveAudioDeviceChannelCountForOutput` | import symbol |
| `0x7001c22540` | `0x10` | 1 | `nn::audio::AcquireAudioDeviceNotificationForOutput` | import symbol |
| `0x7001c22550` | `0x10` | 1 | `nn::audio::GetAudioOutBufferCount` | import symbol |
| `0x7001c22560` | `0x10` | 2 | `nn::codec::FinalizeHardwareOpusDecoder` | import symbol |
| `0x7001c22570` | `0x10` | 2 | `nn::codec::FinalizeHardwareOpusMultiStreamDecoder` | import symbol |
| `0x7001c22580` | `0x10` | 1 | `nn::codec::GetHardwareOpusDecoderSampleRate` | import symbol |
| `0x7001c22590` | `0x10` | 1 | `nn::codec::GetHardwareOpusMultiStreamDecoderSampleRate` | import symbol |
| `0x7001c225a0` | `0x10` | 1 | `nn::codec::ResetHardwareOpusDecoder` | import symbol |
| `0x7001c225b0` | `0x10` | 1 | `nn::codec::ResetHardwareOpusMultiStreamDecoder` | import symbol |
| `0x7001c225c0` | `0x10` | 2 | `nn::codec::InitializeHardwareOpusDecoder` | import symbol |
| `0x7001c225d0` | `0x10` | 2 | `nn::codec::InitializeHardwareOpusMultiStreamDecoder` | import symbol |
| `0x7001c225e0` | `0x10` | 1 | `nn::codec::DecodeOpusInterleavedWithHardware` | import symbol |
| `0x7001c225f0` | `0x10` | 1 | `nn::codec::DecodeOpusMultiStreamInterleavedWithHardware` | import symbol |
| `0x7001c22600` | `0x10` | 1 | `nn::codec::GetHardwareOpusDecoderWorkBufferSize` | import symbol |
| `0x7001c22610` | `0x10` | 1 | `nn::codec::GetHardwareOpusMultiStreamDecoderWorkBufferSize` | import symbol |
| `0x7001c22620` | `0x10` | 1 | sinhf | import symbol |
| `0x7001c22630` | `0x10` | 1 | `nn::audio::AddDeviceSink` | import symbol |
| `0x7001c22640` | `0x10` | 1 | `nn::audio::SetVoiceVolume` | import symbol |
| `0x7001c22650` | `0x10` | 1 | `nn::audio::AcquireFinalMix` | import symbol |
| `0x7001c22660` | `0x10` | 1 | `nn::audio::AcquireVoiceSlot` | import symbol |
| `0x7001c22670` | `0x10` | 1 | `nn::audio::AppendWaveBuffer` | import symbol |
| `0x7001c22680` | `0x10` | 1 | `nn::audio::ReleaseVoiceSlot` | import symbol |
| `0x7001c22690` | `0x10` | 1 | `nn::audio::AcquireMemoryPool` | import symbol |
| `0x7001c226a0` | `0x10` | 1 | `nn::audio::OpenAudioRenderer` | import symbol |
| `0x7001c226b0` | `0x10` | 1 | `nn::audio::ReleaseMemoryPool` | import symbol |
| `0x7001c226c0` | `0x10` | 1 | `nn::audio::SetVoiceMixVolume` | import symbol |
| `0x7001c226d0` | `0x10` | 3 | `nn::audio::SetVoicePlayState` | import symbol |
| `0x7001c226e0` | `0x10` | 1 | `nn::audio::StopAudioRenderer` | import symbol |
| `0x7001c226f0` | `0x10` | 1 | `nn::audio::CloseAudioRenderer` | import symbol |
| `0x7001c22700` | `0x10` | 1 | `nn::audio::StartAudioRenderer` | import symbol |
| `0x7001c22710` | `0x10` | 1 | `nn::audio::SetVoiceDestination` | import symbol |
| `0x7001c22720` | `0x10` | 1 | `nn::audio::IsMemoryPoolAttached` | import symbol |
| `0x7001c22730` | `0x10` | 1 | `nn::audio::GetReleasedWaveBuffer` | import symbol |
| `0x7001c22740` | `0x10` | 1 | `nn::audio::RequestAttachMemoryPool` | import symbol |
| `0x7001c22750` | `0x10` | 1 | `nn::audio::RequestDetachMemoryPool` | import symbol |
| `0x7001c22760` | `0x10` | 8 | `nn::audio::RequestUpdateAudioRenderer` | import symbol |
| `0x7001c22770` | `0x10` | 1 | `nn::audio::InitializeAudioRendererConfig` | import symbol |
| `0x7001c22780` | `0x10` | 1 | `nn::audio::GetAudioRendererWorkBufferSize` | import symbol |
| `0x7001c22790` | `0x10` | 1 | `nn::audio::InitializeAudioRendererParameter` | import symbol |
| `0x7001c227a0` | `0x10` | 1 | `nn::audio::GetAudioRendererConfigWorkBufferSize` | import symbol |
| `0x7001c227b0` | `0x10` | 2 | `nn::os::WaitConditionVariable` | import symbol |
| `0x7001c227c0` | `0x10` | 2 | `nn::os::GetThreadCurrentPriority` | import symbol |
| `0x7001c227d0` | `0x10` | 2 | `nn::os::BroadcastConditionVariable` | import symbol |
| `0x7001c227e0` | `0x10` | 1 | `nn::mem::StandardAllocator` | import symbol |
| `0x7001c227f0` | `0x10` | 1 | `nn::mem::StandardAllocator` | import symbol |

</details>

## Functions by shape

These functions have no string and no symbol. The shape is read from the generated C: a getter loads a field and returns it, a forwarder tail-calls another function, an empty stub returns at once. They are counted here; listing them one by one would run to thousands of rows.

| Shape | Count | Meaning |
|---|---|---|
| unknown | 7321 | no simple shape; counted with its caller only |
| tailcall | 1782 | tail-calls another function |
| empty | 816 | returns immediately; an empty virtual hook |
| getter | 458 | reads a field and returns it |
| setter | 237 | writes a field |
| dispatch | 216 | calls through a table |
| thunk | 178 | jumps through a function pointer |
| const | 154 | returns a constant |
| trap | 20 | unreachable trap (an assert stub) |
