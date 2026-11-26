`_Generated` by `tools/wiki_build.py` from `docs/map/regions/D-0x7001000000-0x70013fffff.md` in the repo. The page is rewritten on every build._

This page covers 16 windows of 256 KB, about 4 MB, of module `main`, where most of the game's "match flow" logic lives. Index-based notes only: generated C was read for vtable structure and string-bearing handlers, and most of the lifted code was not read. Tags: [C] confirmed by a string, SDK symbol or documented fact; [I] inferred from a strong pattern; [H] guess. The tables below cover the areas in the range, the state machine's slots, handlers and hooks, the 16 windows, the key functions, and what was not examined.

## Range overview

| Area | Windows | Evidence | Tag |
|---|---|---|---|
| Match-flow state machine | `0x7001040000`-`0x70010c0000` | One class per screen or phase of a game (pre-play, batter up, in play, play over, inning over, game over, and so on); each state's log strings name its sub-states | [C] |
| Headline finding | `0x7001080000`-`0x70010c0000` | BATTER`_UP` slot-5 handler `0x700108b628` contains a state log line for every sub-state of batting, so its strings alone reproduce the pitch sequence | [C] for strings |
| Play-by-play and crowd audio cues | `0x7001000000`-`0x7001080000` | Strings "GameCrowdSound", "Audio\\STADIUMSFX.MRK", "YELLS", "CHANTS", "CROWD`_REACTIONS`", "Music", "QuickManageSimResult" | [C] |
| Stats and presentation screens | `0x70010c0000`-`0x7001140000` | Strings "STATS", "Career", "Season", "Games", "Innings", "Strikeouts", "PITCHING", "COMPARISON", "RANKS", "Squared Up", "Flyball", "Grounder", "Liner", "Chopped", "Early", "Under", "Inside", "Perfect", "RUNS/GAME", "STREAK`_LABEL`" | [C] |
| Stadium lighting manager | `0x70012c0000`-`0x7001300000` | Strings "LightingProxy", "Stadiums", "HDRIProbes", "LightingEnvironment", "WORLD`_PLATFORM`", "Generating Baked Night Rig", "UNSET LATITUDE LONGITUDE FOR STADIUM %d" | [C] |
| Home Run Derby state machine | `0x7001300000`-`0x7001340000` | Strings "HRDERBY`_STATE_IN_PLAY`", "ROUND", "YELLS", "CROWD`_REACTIONS`", "UITransitionMovie", "MY HRDERBY ROUND IS COMPLETE" | [C] |
| Save and batter-streaming code | `0x7001340000`-`0x7001380000` | Strings "BatterStreamerAlt", "SaveDataLock", "SaveDataSema", "PXP`_SAVE`", "PXP`_SAVE`.BIN", "ReloadSaveData" | [C] |
| Animation core | `0x7001380000`-`0x70013c0000` | Strings "KineCore`_MT`", "KineCore::CoreAnimationState::SetupNewAnimation", "ERROR: In AnimWrap::InitByMem()", "MlbBattingCore`_PATCH`", "MlbPitchingCore`_PATCH`", "MlbMainCore`_PATCH`" | [C] |
| Third-party libraries | `0x7001140000`-`0x7001200000`, `0x70013c0000`-`0x7001400000` | libwebp image codec and the mini-XML parser, compiled in; see the windows table | [C] / [I] |
| Stadium-bake stalls | `0x70012c0000`-`0x7001300000` | The lighting and stadium pieces are the likeliest place for the stadium-bake stalls already documented elsewhere, but only the function names were checked here | [H] |

## State machine slots

| Slot | Role | Detail | Tag |
|---|---|---|---|
| Vtable | Table of function pointers (slots) | one per state | — |
| 0, 1 | Destructors | tiny thunks | [I] |
| 0, 1, 4, 6, 8 | Base-class default stubs | the task said so; also most of the `0x7000eb72`xx run | [C] |
| 2 | Returns the state name | each function's only string is the state name, for example `GAME_STATE_GAME_INTRO` | [C] |
| 3 | Logs a sub-state | sub-states are taken from `GAME_STATE_<NAME>: state = <SUB>` log strings unless marked | [C] |
| 5, 7 | The two main handlers | line counts and indirect calls are in the next table | [I] |
| 8 (most states) | Shared hook | `0x7001071a70` appears in most states | [I] |
| 9, 10, 24, 32, 33 | Shared hooks | `0x700108945c`, `0x7001089460`, `0x7001089464` appear in GAME`_INTRO`, GAME`_OVER` and INNING`_OVER` alike; they look like a shared base implementation; not read | [I] |

## State handlers

| State | Vtable | Slot 2 | Slot 3 | Slot 5 | Slot 7 |
|---|---|---|---|---|---|
| PRE`_PLAY` | `0x70021e1798` | `0x7001071a64` | `0x700106cfc4` | `0x700106d0c8` (41) | `0x700106d4c4` (1270, 36 indirect calls) |
| PRE`_GAME` | `0x70021e22c8` | `0x700108ae04` | `0x700108944c` | `0x700108a7d4` (123) | `0x700108a99c` (122) |
| BATTER`_UP` | `0x70021e2708` | `0x700108ed0c` | `0x700108b418` | `0x700108b628` (587) | `0x700108c1a0` (546, 21 indirect calls) |
| GAME`_INTRO` | `0x70021e2998` | `0x700108f7a4` | `0x700108f4f8` | `0x700108f504` (31) | `0x700108f564` (124) |
| GAME`_OVER` | `0x70021e2b00` | `0x70010924e0` | `0x700108f7c4` | `0x700108f904` (414) | `0x700108ff50` (549) |
| INNING`_OVER` | `0x70021e2d38` | `0x70010936d4` | `0x700108944c` | `0x7001092518` (163) | `0x700109276c` (789, 24 indirect calls) |
| IN`_PLAY` | `0x70021e2ea0` | `0x70010961b8` | `0x70010936ec` | `0x7001093730` (36) | `0x700109448c` (176) |
| LINEUP`_INTRO` | `0x70021e2fb0` | `0x700109773c` | `0x7001096220` | `0x7001096270` (187) | `0x7001096744` (711, 37 indirect calls) |
| PLAY`_OVER` | `0x70021e3258` | `0x700109d8c4` | `0x700109a680` | `0x700109a6a8` (197) | `0x700109af70` (1255, 36 indirect calls) |
| WARM`_UP` | `0x70021e3538` | `0x70010a3b5c` (string "GAME`_STATE_WARMUP`") | `0x70010a2e78` | `0x70010a2ea4` (108) | `0x70010a3258` (412) |
| STADIUM`_CREATOR` | `0x70021d7400` | `0x7000eb72b4` | `0x7000eb7088` | `0x7000eb7094` | `0x7000eb717c` |
| OPTIONS`_ON_RAMP` | `0x70021dbed0` | `0x7000ed20d0` | `0x7000ed0318` | `0x7000ed0350` | `0x7000ed0c04` |

## State hooks and sub-states

| State | Sub-states | Hooks | Note |
|---|---|---|---|
| PRE`_PLAY` | Only `%s` printed (names not enumerated) [C] | 9: `0x700106d1cc`, 10: `0x700106d438`, 24: `0x7001071a44`, 32: `0x7001071048`, 33: `0x70010710a8` | — |
| PRE`_GAME` | None found [C] | 9: `0x700108ad68`, 10: `0x700108adc4`, 24: `0x700108ae18` | — |
| BATTER`_UP` | NONE, WALK`_UP`, WALK`_UP_PRES`, PLAYERS`_SETUP`, SELECT`_PITCH`, MANAGER`_MODE`, LAUNCH`_PITCH`, IN`_PITCH` [C] | 9: `0x700108dd48`, 10: `0x700108e1bc`, 24: `0x700108e73c`, 32: `0x700108e9d8`, 33: `0x700108ead0` | slot-5 handler's strings name every sub-state |
| GAME`_INTRO` | None found [C] | 9: `0x700108945c`, 10: `0x7001089460`, 24: `0x7001089464`, 32: `0x700108f70c` | shared hook addresses |
| GAME`_OVER` | NONE, MERCY`_RULE`, POST`_GAME_MENU`, PRES`_MOMENTS_OUTRO`, PRES`_GROUP_A`, PRES`_GROUP_B`, WAIT`_FOR_MESSAGE`, PRES`_REEL`, PRES`_COPYRIGHT`, REPLAY`_VAULT`, PERFORMANCE`_EVAL`, PLAYER`_OF_GAME` [C] | 9: `0x700108945c`, 10: `0x7001089460`, 24: `0x7001089464`, 32: `0x700109201c`, 33: `0x70010920f4` | — |
| INNING`_OVER` | PRESENTATION, NORMAL, START`_INNING_PRES`, CHECK`_SUB`, DONE [C] | 9: `0x700108945c`, 10: `0x7001089460`, 24: `0x7001089464`, 32: `0x7001093558` | — |
| IN`_PLAY` | NULL, IN`_PLAY`, IN`_PITCH`, POST`_PITCH`, PLAY`_OVER`, ANIM`_SEQUENCE` [C] | 9: `0x7001093804`, 10: `0x700109419c`, 24: `0x700109614c` | — |
| LINEUP`_INTRO` | None found [C] | 9: `0x700109659c`, 10: `0x7001096708`, 24: `0x7001097758`, 32: `0x70010974dc`, 33: `0x70010975ec` | — |
| PLAY`_OVER` | POST`_PLAY`, WAIT, EXIT, PRES`_LOAD`, PRES`_GAMEOVER`, PRES`_ENDOFPLAY`, CHALLENGE`_PLAY_PROMPT`, CHALLENGE`_PLAY` [C] | 9: `0x700109d65c`, 10: `0x700109d850`, 24: `0x700109d900`, 32: `0x700109d3d8`, 33: `0x700109d498` | — |
| WARM`_UP` | Only `%s` printed [C] | 9: `0x70010a3250`, 10: `0x70010a3254`, 24: `0x70010a3bb8`, 32: `0x70010a3b24` | — |
| STADIUM`_CREATOR` | not examined | outside this region | handlers at `0x7000eb`... |
| OPTIONS`_ON_RAMP` | not examined | outside this region | handlers at `0x7000ed`... |

## State machine notes

| Note | Detail | Tag |
|---|---|---|
| Where the 12 come from | handler addresses and vtable addresses taken from `vtables.jsonl`; the slot numbers are list positions | [C] |
| Other state machines | Home Run Derby (`HRDERBY_STATE_IN_PLAY`, around `0x700133d964`-`0x700133e344`) and batting practice (`TRAIN_STATE_*`, around `0x700189d4bc`, outside this region) are separate state machines, not in the 12 above | [C] |
| Crash test line | the BATTER`_UP` slot-5 handler also contains the string "We're trying to crash 1." [C]; what it does is not known [H]: it may be a leftover test message | [C] / [H] |

## Windows

| Window | Functions | Subsystem | Evidence |
|---|---|---|---|
| `0x7001000000`-`0x7001040000` | 375 | Play-by-play script and hit results | Strings: "[PxPHitResultFoul: ...]", "StealRunnerGoes", "FinalOut", "Strikeout", "IntentionalWalk", "HitByPitch", "PXP`_SAVE`" [C]. Subsystem [I]. |
| `0x7001040000`-`0x7001080000` | 779 | Crowd, stadium and music audio; PRE`_PLAY` state | Strings: "GameCrowdSound", "Audio\\STADIUMSFX.MRK", "YELLS", "CHANTS", "CROWD`_REACTIONS`", "Music", "QuickManageSimResult" [C]. PRE`_PLAY` vtable at `0x70021e1798` is here [C]. |
| `0x7001080000`-`0x70010c0000` | 923 | Core state handlers (PRE`_GAME`, BATTER`_UP`, GAME`_INTRO`, GAME`_OVER`, INNING`_OVER`, IN`_PLAY`, PLAY`_OVER`, WARM`_UP`) | State name strings [C] (see the state tables above). |
| `0x70010c0000`-`0x7001100000` | 1248 | Stats and career screens | Strings: "STATS", "Career", "Season", "Games", "Innings", "Strikeouts", "PITCHING", "COMPARISON", "RANKS" [C]. Role [I]. |
| `0x7001100000`-`0x7001140000` | 1543 | Batted-ball quality text and stats labels | Strings: "Squared Up", "Flyball", "Grounder", "Liner", "Chopped", "Early", "Under", "Inside", "Perfect" [C]. "RUNS/GAME", "STREAK`_LABEL`" [C]. Role [I]. |
| `0x7001140000`-`0x7001180000` | 403 | libwebp image codec (third-party) | Strings: "libwebp", "lossless`_enc`", "vp8l`_dec`", "WebPUpsamplers" [C]. Build paths in asserts point at the game's build farm "MLB26PATCH" [C]. |
| `0x7001180000`-`0x70011c0000` | 523 | libwebp bit utils (first half), then Flux reflection | libwebp strings [C]. "FluxClassBroker_T", "ClassBroker", "DEFINE`_CLASSLABEL`" [C]. |
| `0x70011c0000`-`0x7001200000` | 736 | Flux reflection, lighting classes | "Method`_Broadcaster`", "Method`_Light`", "Lighting", "m`_object`" [C]. "Flux" as the reflection system: [I] (names only). |
| `0x7001200000`-`0x7001240000` | 1007 | Flux reflection (class registration boilerplate) | Many repeated template strings ("YourClassName", "DEFINE`_CLASSLABEL`", "s`_YourClassName_ClassBroker`") [C]. Template text, not game names. |
| `0x7001240000`-`0x7001280000` | 751 | Engine object and event system | "kkObject", "kkListener", "eventEmitter", "updateEvent", "drawEvent", "mouseEvent", "keyCharEvent", "ModelDrawableBVH", "xmlElement", "assetName" [C]. Role [I]. |
| `0x7001280000`-`0x70012c0000` | 790 | Shaders and Flux object plumbing | "SHADERS", "object", "setState" [C]. Role [I]. |
| `0x70012c0000`-`0x7001300000` | 439 | Stadium lighting and environment | "LightingProxy", "Stadiums", "HDRIProbes", "LightingEnvironment", "WORLD`_PLATFORM`", "Generating Baked Night Rig", "UNSET LATITUDE LONGITUDE FOR STADIUM %d" [C]. |
| `0x7001300000`-`0x7001340000` | 1055 | Home Run Derby | "HRDERBY`_STATE_IN_PLAY`", "ROUND", "YELLS", "CROWD`_REACTIONS`", "UITransitionMovie", "MY HRDERBY ROUND IS COMPLETE" [C]. |
| `0x7001340000`-`0x7001380000` | 1106 | Batter streaming, save-data locks, touch log | "BatterStreamerAlt", "SaveDataLock", "SaveDataSema", "TOUCH: [%d] current=...", "AnimBlock report" [C]. Role [I]. |
| `0x7001380000`-`0x70013c0000` | 730 | Animation and kinematics core | "KineCore`_MT`", "KineCore::CoreAnimationState::SetupNewAnimation", "ERROR: In AnimWrap::InitByMem()", "MlbBattingCore`_PATCH`", "MlbPitchingCore`_PATCH`", "MlbMainCore`_PATCH`" [C]. |
| `0x70013c0000`-`0x7001400000` | 485 | XML parser (mini-XML library) | "mxml: %s", "Bad control character 0x%02x not allowed by XML", "Unable to expand string buffer" [C]. Third-party [I]. |

## Key functions

| Address | Role | Tag | Evidence |
|---|---|---|---|
| `0x700108b628` | BATTER`_UP` slot-5 handler; logs the batting sub-states and a "crash" test line | [C] for strings; [I] for role | Strings "GAME`_STATE_BATTER_UP`: state = SELECT`_PITCH`" and "We're trying to crash 1." in the function itself; vtable slot 5 of BATTER`_UP`. The task notes say it once forced a lighting rebake (not re-checked). |
| `0x700108c1a0` | BATTER`_UP` slot-7 handler, the second large handler (546 lines) | [I] | vtable slot 7 of BATTER`_UP`; 21 indirect calls. Neighbours carry PLAYERS`_SETUP` and WALK`_UP` strings. |
| `0x700106d4c4` | PRE`_PLAY` slot-7 handler (1270 lines, largest in the state set) | [I] | Vtable slot 7; 36 indirect calls; log string "GAME`_STATE_PRE_PLAY`: state = %s". Sub-state names not enumerated. |
| `0x700108f904` | GAME`_OVER` slot-5 handler (414 lines) | [C] strings; [I] role | Strings MERCY`_RULE`, POST`_GAME_MENU`, PRES`_MOMENTS_OUTRO`, PRES`_GROUP_A` in the function. |
| `0x700108ff50` | GAME`_OVER` slot-7 handler (549 lines) | [C] strings; [I] role | Strings POST`_GAME_MENU`, PRES`_GROUP_A`; 34 callees. |
| `0x70010920f4` | GAME`_OVER` helper (slot 33) | [C] strings | Strings PERFORMANCE`_EVAL`, PLAYER`_OF_GAME`. |
| `0x700109276c` | INNING`_OVER` slot-7 handler (789 lines) | [C] strings; [I] role | Strings START`_INNING_PRES`, CHECK`_SUB`, DONE; 24 indirect calls. |
| `0x7001092518` | INNING`_OVER` slot-5 handler (163 lines) | [I] | Strings PRESENTATION and NORMAL. |
| `0x700109448c` | IN`_PLAY` slot-7 handler (176 lines) | [I] | Strings PLAY`_OVER` and IN`_PLAY` (sub-state). |
| `0x7001093730` | IN`_PLAY` slot-5 handler (36 lines) | [I] | Vtable slot 5; the "state = NULL" log is near. |
| `0x700109af70` | PLAY`_OVER` slot-7 handler (1255 lines) | [C] strings; [I] role | Strings CHALLENGE`_PLAY`, PRES`_LOAD`, PRES`_ENDOFPLAY`, EXIT, POST`_PLAY`, WAIT. |
| `0x700109a6a8` | PLAY`_OVER` slot-5 handler (197 lines) | [C] strings | Log "GAME`_STATE_PLAY_OVER`: state = WAIT". |
| `0x7001096744` | LINEUP`_INTRO` slot-7 handler (711 lines) | [I] | Vtable slot 7; 37 indirect calls; name string "GAME`_STATE_LINEUP_INTRO`" at `0x700109773c`. |
| `0x70010a3258` | WARM`_UP` slot-7 handler (412 lines) | [I] | Vtable slot 7; log "GAME`_STATE_WARM_UP`: state = %s". |
| `0x700106d0c8` | PRE`_PLAY` slot-5 handler (41 lines) | [I] | Vtable slot 5; log string "GAME`_STATE_PRE_PLAY`: state = %s". |
| `0x700108a99c` | PRE`_GAME` slot-7 handler (122 lines) | [I] | Vtable slot 7 of PRE`_GAME`. |
| `0x7001052970` | Play-by-play sim result handler (317 lines) | [C] strings; [I] role | "[QuickManageSimResult: Hit]", "Weak Hit", "Unknown". |
| `0x700104dba0` | Game crowd sound (23 lines) | [C] string | "GameCrowdSound". Single caller. |
| `0x7001022090` | Run-scoring play text (1155 lines) | [C] strings | "RunnerScores", "RunnerScoresWinning". |
| `0x70010254cc` | Fly-ball catch text (995 lines) | [C] string | "CatchFly". |
| `0x700102a2b4` | PxP audio table loader | [C] strings | "Audio\\PXP.MRK", "Audio\\PXP.TBL". |
| `0x700102b1d8` | Save-data reload for PxP | [C] strings | "PXP`_SAVE`.BIN", "ReloadSaveData". |
| `0x70012c54ec` | Stadium lighting manager accessor; 173 callers | [I] | Callers count (173) makes this a central getter. Neighbour string "kLightingMode`_Normal`". Lighting role [I] from the names in the region. |
| `0x70012d0fcc` | Lighting bake request (91 lines), calls `0x70012d1e04` | [I] | 9 callers; neighbouring string "UNSET LATITUDE LONGITUDE FOR STADIUM". |
| `0x70012d1e04` | Lighting bake or mode switch (187 lines), calls `0x70019fb800` (stadium props) | [I] | 10 callers; callee `0x70019fb800` is a 43-line function outside this region. |
| `0x70012d20a0` | Background bake start (61 lines) | [H] | 1 caller; no string inside the function. The task said so; not confirmed. |
| `0x70012e0150` | Baked night rig generation (1653 lines) | [C] string; [I] role | String "Generating Baked Night Rig"; also "PS4Lighting", "PerFrameSetup" nearby. |
| `0x700128d2a0` | Indirect-light probes (270 lines) | [H] | Calls "FluxGroup"-tagged helpers; the probe role is from the task notes, not from the code. |
| `0x7001341c20` | Pad update: held d-pad and stick input (238 lines) | [H] | Four sub-calls (`0x7001341f74`, `0x7001342070`, `0x7001342140`, `0x700134223c`); neighbours are HRDERBY strings. The "repeat" behaviour was not read. |
| `0x700133da9c` | Home Run Derby in-play state (86 lines) | [C] strings | "HRDERBY`_STATE_IN_PLAY`: state = NULL", "IN`_PITCH`", "POST`_PITCH`", "IN`_PLAY`". |
| `0x7001345e08` | Touch input log | [C] string | "TOUCH: [%d] current=%.2f,%.2f start=..." |
| `0x70013460dc` | Save-data lock and semaphore | [C] strings | "SaveDataLock", "SaveDataSema". Role [I]. |
| `0x70013af7fc` | Animation state setup | [C] string | "KineCore::CoreAnimationState::SetupNewAnimation". |
| `0x70013a8250` | Animation init from memory (error path) | [C] string | "ERROR: In AnimWrap::InitByMem()". |
| `0x70013e12b0` | XML error report helper (7 callers) | [C] string | "mxml: %s\n". Third-party. |

## Unknown / not examined

| Topic | Status |
|---|---|
| Sub-state names for PRE`_PLAY`, PRE`_GAME`, GAME`_INTRO`, LINEUP`_INTRO` and WARM`_UP` | not found in strings (PRE`_PLAY` and WARM`_UP` print `%s`; the others have only the state name); the handlers for those states were not read |
| Shared hook slots | slots 9, 10, 24, 32 and 33 of every state were not examined; the shared addresses `0x700108945c`, `0x7001089460`, `0x7001089464`, `0x7001071a70` and `0x700108944c` are used across several states and were not read; they may be a common base |
| STADIUM`_CREATOR` and OPTIONS`_ON_RAMP` | handlers are at `0x7000eb`... and `0x7000ed`... (outside this region); not examined |
| Probe, bake and pad-repeat roles | the indirect-light probe, background-bake and pad-repeat roles are the task's labels; the code was not read to confirm |
| Lighting bake call chain | `0x70012d0fcc` -> `0x70012d1e04` -> `0x70019fb800` was traced only by callee lists |
| 1.0.15 addresses | not checked (`tools/addrmap.py` not run) |
| Generated C read | read for none of the 12 handlers in full; the BATTER`_UP` handler's control flow was not read |
| "We're trying to crash 1." | whether it is a leftover test line was not established |
| "ture`_V1`" and "Chatter Registered By Tsunami" (`0x700102b87c`, `0x700134b8c0`) | meaning not checked |
| Window `0x70011a0000`-`0x70011c0000` | seen only through neighbours (Camera and Method`_Broadcaster` strings) |

Every function in this range that carries a symbol, an import or a string is listed on [Functions D](Functions-D); the ones with no string or symbol are counted there by shape and on [Function census](Function-census).
