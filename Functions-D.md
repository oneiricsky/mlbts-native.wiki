Region D holds 12,893 functions from `0x7001000000` to `0x70013fffff`. 2,037 carry their own evidence: 0 are named by a symbol or an import, and the rest quote a string, a file name or a library. The other 10,856 are known only by their shape or their callers; they are counted at the foot of this page and per 256 KB window on [Function census](Function-census).

## Evidenced functions

2,037 functions, in address order, folded in 256 KB bands.

<details>
<summary><code>0x7001000000</code> to <code>0x700103ffff</code> · 28 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7001003a30` | `0x28c` | 0 | PXP slot 67: "`StealRunnerGoes`" handler; 178 lines built around a `0xfe` record | body read (batch main-107) |
| `0x7001003cbc` | `0x2654` | 0 | PXP slot 72: hit-call record builder for the `HitCallRecords`, `HitPrediction` and `FinalOut` lines | body read (batch main-107) |
| `0x7001006310` | `0x16e0` | 0 | PXP slot 71: "`BaseResultOut`" handler; 1530 lines with three trap sites | body read (batch main-107) |
| `0x700100a200` | `0xf50` | 0 | PXP slot 17: "`Strikeout`" handler; 1033 lines with 20 indirect calls | body read (batch main-107) |
| `0x700100c18c` | `0x838` | 0 | PXP slot 16: intentional-walk handler; clears the walk script phrases then logs `IntentionalWalk` | body read (batch main-107) |
| `0x700100e018` | `0x6dc` | 0 | PXP slot 95: "`TagOutBetweenBases`" handler; ends by comparing a returned count with 3 | body read (batch main-107) |
| `0x700100eb7c` | `0xaa4` | 0 | PXP slot 105: "`CatchLinerInfielder`" handler; two trap sites and 530 ops elided | body read (batch main-107) |
| `0x70010111b0` | `0x4b4` | 0 | PXP slot 91: `CatcherBlockInfoHandler` - handles a catcher block, reading the `+0x487` flag | body read (batch main-107) |
| `0x7001011bf8` | `0x3d0` | 0 | PXP slot 86: "`HitByPitch`" handler; stages a `0xe9` record at `sp-0x8c` | body read (batch main-107) |
| `0x7001011fc8` | `0xdb4` | 0 | PXP slot 84: "`SubPitcher`" handler; 919 lines with 749 ops elided and 10 indirect calls | body read (batch main-107) |
| `0x700101bd5c` | `0x200` | 0 | PXP slot 21: "`PitcherHit`" handler; gates on `+0x402` and reads the `+0x4fc` float | body read (batch main-107) |
| `0x700101bf5c` | `0x6a4` | 0 | PXP slot 61: foul-result handler gating on `+0x3d8` and comparing `+0x240` with 9 | body read (batch main-107) |
| `0x700101c814` | `0x119c` | 0 | PXP slot 19: "`BaseHitOutfield`" handler; writes the `+0x3f2` byte after the commentary dispatch | body read (batch main-107) |
| `0x7001020330` | `0xc80` | 0 | PXP slot 55: "`Misplay`" handler; reads the `+0x4bc` float and writes `+0x240` and `+0x1e0` | body read (batch main-107) |
| `0x70010218bc` | `0x7d4` | 0 | PXP slot 39: "`StealResultThrow`" handler; early-out at `+0x204` == 1, sets `+0x23c` | body read (batch main-107) |
| `0x7001022090` | `0x110c` | 0 | PXP slot 43: picks between "`RunnerScores`" and "`RunnerScoresWinning`" for a run-scoring play | body read (batch main-107) |
| `0x70010254cc` | `0xef4` | 0 | PXP slot 32: "`CatchFly`" handler; 995 lines with 814 ops elided | body read (batch main-107) |
| `0x7001027790` | `0x270` | 0 | PXP slot 101: "`GreatStop`" handler; forwards the mode-word flag as `x1` to `f_7001042228` | body read (batch main-107) |
| `0x700102a2b0` | 0x4 | 0 | tail-call thunk into `f_7000e472cc`, the `FielderMissedCatchHandler` event-buffer clear | body read (batch main-108) |
| `0x700102a2b4` | `0x14c` | 0 | loads the PXP audio bank (PXP.MRK/TBL/CTL/SKX) into the audio marker pool; PXP vtable slot 10 | body read (batch main-108) |
| `0x700102a400` | `0xae4` | 0 | big play-event handler calling `f_7000e488fc` No Doubt Home Run | body read (batch 128) |
| `0x700102b1d8` | `0x21c` | 0 | `ReloadSaveData` handler: checks the load gate `f_70005398c0` then reloads `PXP_SAVE.BIN` through f_7... | body read (batch main-108) |
| `0x700102b3f4` | `0x114` | 0 | pxpSave handler: opens `PXP_SAVE.BIN` with `f_70003d5a00` and writes it out with `f_70003d5aa0`; slot 13 | body read (batch main-108) |
| `0x700102b5c8` | `0x1a4` | 1 | memsets base`+0x356c` with `0xff` for `0x2e4` bytes then inits | body read (batch 128) |
| `0x700102b87c` | `0x7fd4` | 0 | chatter event handler: 130 virtual calls and the "`[Chatter Registered By Tsunami]`" log; largest... | body read (batch main-108) |
| `0x7001033850` | `0x2a50` | 0 | half-inning change: clears the defensive-lineup, pitcher-intro and sub-intro script phrases and t... | body read (batch main-108) |
| `0x70010362a0` | `0x580` | 0 | replay-vault lookup (slot 51): walks the catalog by index and reports a missing entry through f_7... | body read (batch main-108) |
| `0x700103de8c` | `0x2b4` | 11 | computes vector magnitude with sqrtf over three components | body read (batch 129) |

</details>
<details>
<summary><code>0x7001040000</code> to <code>0x700107ffff</code> · 142 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7001043250` | `0x42c` | 1 | counts then sorts record array with qsort | body read (batch 130) |
| `0x70010462e0` | `0x140` | 2 | allocates `0x800`-byte buffer, converts, frees | body read (batch 130) |
| `0x7001046610` | `0x430` | 3 | builds array then sorts it with qsort | body read (batch 130) |
| `0x7001047c00` | `0x3dc` | 2 | builds vector with operator new, tail `f_7001047fdc` | body read (batch 130) |
| `0x700104a510` | `0x1dc` | 2 | parses text with atoi, writes two out-params | body read (batch 130) |
| `0x700104d2ec` | `0x730` | 2 | resets `+0x50e0` and `+0x54e4` state, ends in memset | body read (batch 130) |
| `0x700104db7c` | `0x24` | 0 | `GameCrowdSound` destructor: calls `f_700104da1c` (its slot 0 constructor) then the base-class teardo... | body read (batch main-108) |
| `0x700104dba0` | `0x48` | 1 | allocates the `0x5830`-byte `GameCrowdSound` object with `f_70003d3d50` and runs its class init f_700... | body read (batch main-108) |
| `0x700104e140` | `0xd10` | 0 | loads the stadium SFX bank `STADIUMSFX` (MRK/TBL/CTL/SKX) on top of the `YELLS`, `CHANTS` and `CROWD_R`... | body read (batch main-108) |
| `0x700104f39c` | `0xf4` | 0 | MLBAudio `PostGame` initialiser: dispatches the `+0x50` virtual, then `SCREAM` (`f_7001aa2720`) and f_700... | body read (batch main-108) |
| `0x700104f490` | `0x154` | 1 | loads the `YELLS` audio bank (`YELLS`.MRK/TBL/CTL/SKX) into the audio marker pool | body read (batch main-108) |
| `0x700104f5e4` | `0x124` | 1 | loads the `CHANTS` bank (`CHANTS`.MRK/TBL/CTL/SKX) with its `CHANT` marker table into the audio m... | body read (batch main-108) |
| `0x700104f708` | `0x158` | 1 | loads the `CROWD_REACTIONS` bank (mrk/tbl/ctl/skx) with its `REACT` marker table into the marker... | body read (batch main-108) |
| `0x700104f860` | `0x7a0` | 0 | crowd fade machine: switches on the event id (2..`0x3e`) between `Fade_Handler_Fade_In`/Fade_Out_2_... | body read (batch main-108) |
| `0x7001050030` | `0x1d0` | 0 | updates the `Crowd_Stream_CC` stream voice using `+0x64` and `+0x5054`, then clears the word at `+0x54f4` | body read (batch main-108) |
| `0x7001050288` | `0xc4` | 0 | copies "`[MODE: MOMENTS]`" into the label at `x2+0x4f6` and stores a value at `+0x5194` | body read (batch main-108) |
| `0x700105034c` | `0x2bc` | 0 | announces the half inning: fades with 0.25f (`0x3e800000`) and keys the string at `x2+0x50ec` for the... | body read (batch main-108) |
| `0x7001050608` | `0x178` | 0 | builds the half-inning key with sprintf("`[I%dH%d]`"), memsets the buffer and starts... | body read (batch main-108) |
| `0x7001050814` | `0x228` | 0 | resets the `CROWD_POS_01` emitter slot at `x2+0x50ec`, clears its `+0x68` byte and copies the... | body read (batch main-108) |
| `0x70010515d8` | `0x578` | 0 | commercial-fade-out stop handler: ignores events whose `+0x8` code is not 6 and calls `f_70003d94e0`/... | body read (batch main-108) |
| `0x7001051b50` | `0x4f0` | 0 | selects the `CR_ANTIC_NEG_01` anticipation cue for the `CROWD_POS_01` emitter and copies the bank... | body read (batch main-108) |
| `0x7001052970` | `0x464` | 0 | handles a quick-manage sim result: switches on the event and logs the matching `QuickManageSimResu`... | body read (batch main-108) |
| `0x7001053540` | `0x564` | 1 | end-of-game handler: sets the `CROWD_POS_04`/`CROWD_DIS_04` emitters and plays the "`[END GAME]`"... | body read (batch main-108) |
| `0x7001053ab0` | `0x1c` | 0 | clears `+0x5154`, sets the byte at `+0x69` and tail-calls `f_70003e97f4` on the `MLBAudio PostGame` obj... | body read (batch main-108) |
| `0x7001053acc` | `0x338` | 0 | crossfades the `CROWD_DIS_03` cue into `CROWD_DIS_04` through `f_700105c398` and `f_70003d83f8` | body read (batch main-108) |
| `0x7001053e04` | `0x184` | 0 | picks `CROWD_DIS_02` or `CROWD_DIS_04` from the `+0x25c` counter and copies the bank name with strncpy | body read (batch main-108) |
| `0x7001053fe8` | `0x9e8` | 0 | builds the `CR_ANTIC_POS`/`NEG_02` and _04 anticipation cue set and calls the f_700167xxxx voice... | body read (batch main-108) |
| `0x70010549d0` | `0x1a8` | 0 | foul-ball handler: works on the `+0x5119` flag and plays the "`Foul Ball`" crowd cue through f_7001... | body read (batch main-108) |
| `0x70010550dc` | `0x8b4` | 0 | selects `CR_ANTIC_NEG_03` for the `CROWD_POS_03` emitter and drives the reaction voice with 14 vi... | body read (batch main-108) |
| `0x7001055990` | `0x384` | 0 | returns whether the `CR_ANTIC_NEG_03` cue for `CROWD_POS_03` started, copying the bank name with... | body read (batch main-108) |
| `0x7001056080` | `0x31c` | 0 | only for event code 4: sets the `+0x5118` flag and starts the `CR_ANTIC_NEG_04` cue | body read (batch main-108) |
| `0x7001056870` | `0x7cc` | 0 | starts the `ENCOURAGE` cue: clears the entry at `+0x5230` and calls `f_70003e83fc` with a `0x400`-byte... | body read (batch main-108) |
| `0x700105703c` | `0x1bc` | 0 | issues manual playback stop after logging | body read (batch 130) |
| `0x70010574b0` | `0x4c0` | 0 | plays "`Post Pitch - Organ-Drums`" on the `CROWD_POS`/`CROWD_DIS` emitter reached through the obj... | body read (batch main-108) |
| `0x7001057c70` | `0x400` | 0 | drives the `CROWD_POS_03` emitter with the `CROWD_DIS_02` cue, copying the name and updating its... | body read (batch main-108) |
| `0x70010583b4` | `0xb8` | 0 | when `f_70000a7fa0` allows it, copies the `CROWD_DIS_02` bank name into the emitter at `x2+0x515b` | body read (batch main-108) |
| `0x700105846c` | `0x37c` | 0 | starts the `CROWD_DIS_03` cue on the `CROWD_POS_03` emitter, gated on the byte at emitter offset... | body read (batch main-108) |
| `0x7001058e68` | `0xb8` | 0 | restarts the looping `CROWD_EMITTER_LOOP` sound on the emitter read from `+0x9c0` via `f_70003eb074`/... | body read (batch main-108) |
| `0x7001059018` | `0x3a4` | 0 | starts the `CROWD_DIS_05` cue on the `CROWD_POS_05` emitter with strncpy and `f_70003d83f8` | body read (batch main-108) |
| `0x700105a7f0` | `0x408` | 0 | `ReplayPlaybackUpdateHandler`: updates the replay crowd audio and calls `f_700107f9e0` and `f_7000f1f908` | body read (batch main-108) |
| `0x700105abf8` | `0x124` | 0 | `GameStartPlay` handler: for event id `0x13f`, clears the `+0x5174` flag and plays the start cue | body read (batch main-108) |
| `0x700105afbc` | `0x5c` | 0 | recognises the "`<SOUND>`" tag with a 7-byte strncmp at `x1+0x73c` and tail-calls `f_70003eb200` to s... | body read (batch main-108) |
| `0x700105b018` | `0x1c0` | 0 | when the event type at `+0x4` is 1, starts the "`Crowd Clap Mast`" sound on the emitter at `x2+0x5618` | body read (batch main-108) |
| `0x700105b1d8` | `0x10c` | 0 | event `0x10e` handler logging manual fade to `STATE_WAITIN` | body read (batch 131) |
| `0x700105b2e8` | `0xec` | 0 | half-inning handler calling `f_700105c45c` | body read (batch 131) |
| `0x700105b8d4` | `0xa40` | 0 | `SCREAM` audio voice update, vtable slot 4 | body read (batch 131) |
| `0x700105c45c` | `0x18c` | 4 | prints the half-inning banner: sprintf("`[I%dH%d]`") then fades it in through `f_700074bad0`/f_7000... | body read (batch main-108) |
| `0x700105c5e8` | `0x628` | 1 | plays the "`PrePitch Chants`" cue, picking one of the chant voices with 10 virtual calls | body read (batch main-108) |
| `0x700105dda0` | `0x2c8` | 6 | picks the announcer voice for a field position (args `x4`..`x7`) and logs "... | body read (batch main-108) |
| `0x700105f7a4` | `0x208` | 5 | selects voice for position and logs the choice | body read (batch 131) |
| `0x70010622d0` | `0xb0c` | 0 | slot 5 "`ENCOURAGE_BIG`": copies the bank name with strncpy and starts the big-encourage cue via... | body read (batch main-108) |
| `0x7001063a4c` | `0xedc` | 1 | builds the pre-pitch sequence: 34 virtual calls plus `f_7001aa2c90` and `f_70003e9f70`, closing with... | body read (batch main-108) |
| `0x7001064ac8` | `0x48` | 1 | `MoodDepressTaskClass` constructor: `f_70003d4110` then the 1.0f/1.0f float pair at `+0x38` and state 0... | body read (batch main-108) |
| `0x7001064cfc` | `0x5c` | 1 | `ClapAlongTaskClass` constructor: `f_70003d4110`, zeroes `+0x30`..`+0x3b` and stores the `0x3f19`/`0x3f00` fl... | body read (batch main-108) |
| `0x7001064d80` | `0x28` | 0 | starts the `APPLAUSE_LIGHT` sound (id 4, `0x400` bytes at `x1+0x920`) and clears `+0x30` | body read (batch main-108) |
| `0x7001064da8` | `0x138` | 0 | advances the clap state from the floats at `+0x34` and `+0x3c` and plays the "`Crowd Clap Mast`" sound | body read (batch main-108) |
| `0x7001064ee0` | `0x3c` | 1 | `TeamTakesTheFieldTaskClass` constructor: `f_70003d4110` then sets the two method pointers at `+0x0` an... | body read (batch main-108) |
| `0x7001065050` | `0x40` | 1 | `FlyBallYouGotItTaskClass` constructor: `f_70003d4110` then the method pointers at `+0x0` and `+0x28` | body read (batch main-108) |
| `0x7001065274` | `0x3c` | 1 | `FlyBallOutOfPlayAbortTaskClass` constructor: `f_70003d4110` then the method pointers at `+0x0` and `+0x28` | body read (batch main-108) |
| `0x7001065428` | `0x3c` | 1 | `FlyBallBoundaryAlertTaskClass` constructor: `f_70003d4110` then the method pointers at `+0x0` and `+0x28` | body read (batch main-108) |
| `0x7001065570` | `0x100` | 0 | online texture loader setup: copies names, logs file count | body read (batch 131) |
| `0x7001065670` | `0x5bc` | 0 | `STDSFX` event dispatcher: indexes the `0x3d`-entry table by the id at `+0x8` and routes each to its st... | body read (batch main-108) |
| `0x7001065e84` | `0xfc` | 0 | Reactions_Stop: stores its tag at `+0x3e90+0xb93` and stops the reaction voices with `f_70003ebfc0` | body read (batch main-108) |
| `0x7001065f80` | `0xfc` | 0 | Reactions_Pause: stores its tag and pauses the reaction voices with `f_70003ec0f0` | body read (batch main-108) |
| `0x700106607c` | `0xfc` | 0 | Reactions_Resume: stores its tag and resumes the reaction voices with `f_70003ec090` | body read (batch main-108) |
| `0x7001066328` | `0x340` | 0 | `CHANT` event dispatcher: indexes the chant table by the id at `+0x8` and warns through `f_70003e92d4`... | body read (batch main-108) |
| `0x7001066668` | `0x260` | 0 | `YELLS` event dispatcher: maps ids 5..`0x59` to a yell voice through `f_7000dd6068` and `f_70003d08b8` | body read (batch main-108) |
| `0x70010669a8` | `0x6ec` | 0 | `REACT` event dispatcher: maps ids 2..`0xb1` to the crowd reaction voices via `f_7000dd47bc` and f_7000... | body read (batch main-108) |
| `0x7001067334` | `0xa0` | 1 | `GameMusic` constructor: installs vtable at `+0x68`, sets names | body read (batch 131) |
| `0x70010673e4` | `0x5c` | 2 | lazily creates the `GameMusic` object through `f_70003d3d50`/`f_7001067334` and caches it at `+0xa98` | body read (batch main-108) |
| `0x7001067a74` | `0x204` | 1 | manual stop: issues fade and stop requests | body read (batch 131) |
| `0x7001067ccc` | `0xfbc` | 0 | presentation-music controller: switches between `BIG_MOMENT`, `Pres Music Stop`, `DUCKED_PA_OFF`... | body read (batch main-108) |
| `0x7001068c88` | `0x1c` | 0 | sets the jingle id at *`x2` to 10 and plays the "`[END GAME]`" tag on the object at *(`x2+0x8`) | body read (batch main-108) |
| `0x7001068ca4` | `0xe8` | 0 | game-over music fade: uses "`Game Over Screen Music Fade`" / "`Game Over Screen Aux Music Fade`"... | body read (batch main-108) |
| `0x700106a07c` | `0x50` | 0 | resets `+0x4` and on state 3 issues fade | body read (batch 131) |
| `0x700106af08` | `0x388` | 0 | `MUSIC` event dispatcher: indexes the `0x2f`-entry music table by the id at `+0x8` and returns `0x6a` by... | body read (batch main-108) |
| `0x700106c7b8` | `0x6b0` | 1 | starts the `MLBAudio_Anthem` sequence: checks the byte at *(`x0`+8)`+0xe` then drives `f_700106c1c8` an... | body read (batch main-108) |
| `0x700106ce68` | `0x1c` | 0 | Music-`TeamTakesTheFieldTaskClass` constructor: stores the two method pointers at `+0x28` and `+0x30` | body read (batch main-108) |
| `0x700106ce88` | `0x118` | 0 | counts down the `+0x30` timer and ducks the PA bus (`f_70003ed5e8`/`f_70003ee6c8`), then fades with f_7... | body read (batch main-108) |
| `0x700106d054` | `0x74` | 0 | queries the `+0x80` virtual with id 4 and reports the answer through `f_7000574c40`, the pre-play sta... | body read (batch main-108) |
| `0x700106d4c4` | `0x114c` | 0 | pre-play state-machine step: logs "`GAME_STATE_PRE_PLAY: state = %s`" and makes 36 virtual calls... | body read (batch main-108) |
| `0x700106ecac` | `0x398` | 1 | handles the pinch-runner substitution (state 1 or 3) and calls `f_7001071488` to print the removal... | body read (batch main-108) |
| `0x7001071488` | `0x1f4` | 1 | formats "`%s %s was removed for a pinch runner in the %s inning.`" with the ordinal from `f_700048`... | body read (batch main-108) |
| `0x7001071a60` | 0x4 | 0 | slot 1: tail-calls free (`f_70005b19d0`) on the object | body read (batch main-108) |
| `0x7001071a64` | 0xc | 0 | returns the embedded state buffer at `+0xec4`, the `GAME_STATE_PRE_PLAY` name field | body read (batch main-108) |
| `0x7001071aa0` | 0x8 | 0 | slot 1: adjusts the this pointer by `-0x10` then tail-calls free | body read (batch main-108) |
| `0x7001071aa8` | `0x50` | 1 | `GamePA` constructor: vtable plus task objects at `+0x5d0` | body read (batch 131) |
| `0x7001071cc0` | `0x24` | 0 | `GamePA` destructor: `f_7001071c78` destroys the `+0x668`/`+0x630` members, then the base teardown f_7000... | body read (batch main-108) |
| `0x7001071ce4` | `0x48` | 1 | allocates the `0x698`-byte `GamePA` object with `f_70003d3d50` and runs its class init `f_7001071aa8` | body read (batch main-108) |
| `0x7001071de8` | `0x43c` | 0 | loads `PA_SAVE`.BIN via `f_70003eec94` and picks the mode from `[MODE: SEASON]`/`[MODE: EXHIBITION]`/... | body read (batch main-108) |
| `0x7001072224` | `0xb4` | 0 | `GamePA` shutdown: `f_70003ed630`/`f_70003ee694`, saves `PA_SAVE`.BIN with `f_70003eec94` and issues the st... | body read (batch main-108) |
| `0x70010725e4` | `0xec` | 0 | announcer line: copies the "`[HALF INNING]`" tag and prints the half/out count through `f_700181c8`... | body read (batch main-108) |
| `0x7001072710` | `0xd8` | 0 | for the event id `0xdc`, runs the `+0xc0` virtual and records the value in `+0x5a0` through `f_70003d5970` | body read (batch main-108) |
| `0x70010727e8` | `0x50` | 0 | when the byte at `+0xc` is set, calls `f_70003d5970` and records the result in `+0x5a0` | body read (batch main-108) |
| `0x7001072838` | `0x558` | 0 | big switch on the event id at *`x1` (2, 3, up to `0x30`) driving the `f_7000d1f998`/`f_7000d1f9b0` announ... | body read (batch main-108) |
| `0x70010734e0` | `0x18` | 0 | sets the `+0x554` end-of-game flag and plays the "`[END GAME]`" tag on the string at `x2+0x8` | body read (batch main-108) |
| `0x70010745fc` | `0x2c` | 0 | for event ids `0x13`..`0x15`, sets the `+0x554` flag and plays the "`[END GAME]`" tag | body read (batch main-108) |
| `0x7001074628` | `0x350` | 0 | `GamePA` teardown: stops cue `0x1c`, saves `PA_SAVE`.BIN with `f_70003eec94` when `+0x538` is set, then f_7... | body read (batch main-108) |
| `0x7001074978` | `0x418` | 0 | `GamePA` per-frame update: counts down the `+0x574` timer and calls `f_7001074d90` (Player_IN) plus f_7... | body read (batch main-108) |
| `0x7001074d90` | `0x614` | 1 | plays the "`Player_IN`" announcement: 10 virtual calls plus `f_7000dd68d4` and `f_7001071230` | body read (batch main-108) |
| `0x7001075948` | `0x460` | 1 | clears the announcement event buffer ("`[Cleared Event Buffer]`") when the id at `+0x5ac` has bit 3... | body read (batch main-108) |
| `0x700107606c` | `0x58` | 1 | `FielderSubstitutionTaskClass` constructor: `f_70003d4110` then fills `+0x34`/`+0x3c`/`+0x44` and the metho... | body read (batch main-108) |
| `0x7001076490` | `0x3c` | 1 | `PlayerNameAnnouncementTaskClass` constructor: `f_70003d4110` then the method pointers at `+0x0` and `+0x28` | body read (batch main-108) |
| `0x7001076578` | `0x3c` | 1 | `ChallengeAnnouncementTaskClass` constructor: `f_70003d4110` then the method pointers at `+0x0` and `+0x28` | body read (batch main-108) |
| `0x70010765fc` | `0x38` | 0 | fires the "`Test event`" debug event through `f_70018a4748` on the object at `+0x548` | body read (batch main-108) |
| `0x70010766a0` | `0x30` | 1 | `GameUniScorer` constructor: vtable from `+0xa08`, queues `0x73` | body read (batch 131) |
| `0x70010766f8` | `0x5c` | 1 | lazily creates the `GameUniScorer` singleton and caches it at `+0x630` | body read (batch main-108) |
| `0x7001077aac` | `0x4c` | 1 | `UmpireAudio` constructor: vtable from `+0x208`, clears `+0x5a8` | body read (batch 131) |
| `0x7001077b20` | `0x48` | 1 | creates the "`UmpireAudio`" object: `0x5c0`-byte allocation of type `0x80`, and stores the instance | body read (batch main-109) |
| `0x7001077be4` | `0x314` | 0 | handles the "`[Start Game]`" event: stores a virtual's low bit at `+0x5a8` and raises sounds and wi... | body read (batch main-109) |
| `0x7001077fb4` | `0x4c` | 0 | announces the "`[HALF INNING]`" event through `f_70003e1ef4` and posts to `+0x58` when `+0xc` is set | body read (batch main-109) |
| `0x7001078000` | `0x34` | 0 | fires the "`[Batter Walk Out]`" event via `f_70003e1ef4` and then queues category 2 | body read (batch main-109) |
| `0x700107818c` | `0x94` | 0 | switches on umpire event ids `0x132`/`0x135`/`0x163`, sets `+0x5b1` and tail-calls `f_70003e83fc`(3,0,`0x400`) | body read (batch main-109) |
| `0x7001078220` | `0x4c` | 0 | queues a "`Time Out`" request: packs (2, `0x100000000`) on the stack and calls the `+0x48` virtual | body read (batch main-109) |
| `0x7001078348` | `0xd8` | 0 | prepares a "`Strikeout`" record (9, 0xa) on the stack and drives `f_70002803f0`/`f_7000281480` | body read (batch main-109) |
| `0x700107846c` | `0x128` | 0 | handles the "`Foul`" case: checks the `+0x5ae`/`+0x5af` bytes and drives `f_700181a6bc`/`f_7000dd9d48` | body read (batch main-109) |
| `0x7001078594` | `0x218` | 0 | dispatches the "`Triple Play`"/"`Double Play`"/"`Safe`" calls: tests `LD32[x1 + 0x2c]` and event id... | body read (batch main-109) |
| `0x70010787ac` | `0x48` | 0 | submits a "`Home Run`" call record of kind 4 to the `+0x48` virtual | body read (batch main-109) |
| `0x70010787f4` | `0x50` | 0 | submits a "`Ground Rule Double`" record (3, 2) plus 4 to the `+0x48` virtual | body read (batch main-109) |
| `0x70010788d4` | `0x5c` | 0 | when `LD32[x1 + 0x10]` is 7, submits the "`Infield Fly`" record (`0x11`, 2) | body read (batch main-109) |
| `0x70010789c0` | `0x8c` | 0 | builds the "`Hit By Pitch`" record (7, 2) and makes two virtual calls, one after `f_7000dcfcd4` | body read (batch main-109) |
| `0x7001078d9c` | `0x260` | 2 | resolves the "`Ball`"/"`Strike`"/"`Walk`" announcement: clears `+0x5b0` and calls the strike-zone h... | body read (batch main-109) |
| `0x7001079000` | `0x25c` | 0 | selects the "`SKAT_Umpire_Distance`" cue: reads the `+0x688` object and issues two `SCREAM` audio calls | body read (batch main-109) |
| `0x700107acc4` | `0x41c` | 0 | Replay Vault slot 13: collects a replay record over 239 ops and writes the source `+0x5d` byte into... | body read (batch main-109) |
| `0x700107b0e0` | `0x2e0` | 1 | probes four global getters, initialises local pointer, tail free path | body read (batch 132) |
| `0x700107b3f8` | `0x24` | 0 | vtable slot 1 destructor: calls `f_700107b3f4` then frees object | body read (batch 132) |
| `0x700107b41c` | `0x70` | 0 | allocates `0xaa0` bytes, builds `f_700107b598` helper, tails `f_7000d1d484` | body read (batch 132) |
| `0x700107b5f8` | `0x24` | 0 | vtable slot 1 destructor: calls `f_700107b5dc` then frees | body read (batch 132) |
| `0x700107b61c` | `0x28` | 0 | destructor for `+0x10` subobject: `f_700107b5dc` then free | body read (batch 132) |
| `0x700107b644` | `0x28` | 0 | destructor for `+0x18` subobject: `f_700107b5dc` then free | body read (batch 132) |
| `0x700107b66c` | `0x28` | 0 | destructor for `+0x20` subobject: `f_700107b5dc` then free | body read (batch 132) |
| `0x700107c140` | `0x550` | 1 | allocates array, fills it via `f_70001fd70c`, frees scratch buffer | body read (batch 132) |
| `0x700107c690` | `0x2f0` | 2 | allocates scratch array, iterates entries from `+0x6a0`, frees on exit | body read (batch 132) |
| `0x700107c980` | `0x6d0` | 2 | allocates `0x800`-byte buffer, fills via `f_700181a6bc`, frees it | body read (batch 132) |
| `0x700107d970` | `0x1d4` | 1 | zeroes `x1`, allocates scratch, long scan from `+0x6a0` | body read (batch 132) |
| `0x700107db60` | `0x6a8` | 0 | Replay Vault slot 12 (475 lines): serialises a replay through `f_70001db950`, `f_70001e3f98` and the... | body read (batch main-109) |
| `0x700107e208` | `0x5f4` | 2 | builds the replay-vault sentence from "`The batter`"/"`The pitcher`"/"`A runner`"/"`home`" with s... | body read (batch main-109) |
| `0x700107e804` | `0x238` | 1 | constructs sub-objects at `+0x168`..`+0x1c8`, then memset `0x9a8` bytes | body read (batch 132) |
| `0x700107f9e0` | `0x50` | 9 | lazily allocates the `+0xaa0` object via `f_700107ec98` when null | body read (batch 132) |
| `0x700107fa80` | `0x2ec` | 1 | builds name string: strncpy `0xff` bytes from `+0x42`, strcat, isalpha | body read (batch 132) |
| `0x700107fd6c` | `0x200` | 1 | updates the "`PreviewFocusSprite`" focus widget: spawns sprite widgets and rewrites the `+0x10` flags | body read (batch main-109) |
| `0x700107ff6c` | `0xbc` | 1 | handles the "`SELECT`" action: two focus queries then strncpy of the label | body read (batch main-109) |

</details>
<details>
<summary><code>0x7001080000</code> to <code>0x70010bffff</code> · 172 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7001080028` | `0xe8` | 2 | handles "`SELECT_RETREAT`": returns 1 only when both focus queries fail, then runs `f_7000f2ba64` | body read (batch main-109) |
| `0x7001080110` | `0x5f0` | 1 | drives the replay-vault watermark and record-pause focus sprites across 369 ops | body read (batch main-109) |
| `0x7001080854` | `0x24` | 0 | vtable slot 1 destructor: calls `f_700108082c` then frees | body read (batch 132) |
| `0x7001080878` | `0x434` | 0 | vtable slot 2 initialiser: `f_7000d73d4c`, builds widgets, stores int `+0xe4` | body read (batch 132) |
| `0x7001080ee8` | `0x7c` | 0 | CDirector slot 3: `f_7000d73d58`, clears `+0x75`, writes `+0x80`/`+0xfc` and `0xff` into `+0x88` | body read (batch main-109) |
| `0x7001080f64` | `0x6c` | 0 | CDirector slot 4 reset: `f_7001080fd0`/`f_700108119c`, zeroes `+0x75`/`+0x78`, tails `f_7000d745f0`(`+0x30`) | body read (batch main-109) |
| `0x700108119c` | `0x194` | 3 | guarded static init: `__cxa_guard_acquire` around `f_70005485d0`, reads `+0xc80`/`+0xc88` | body read (batch 132) |
| `0x7001081330` | `0x3e0` | 0 | CDirector slot 5: builds the post-game UI (widget `0x11d`, `f_700066cf68`, `f_700133fcc0`) | body read (batch main-109) |
| `0x7001081710` | `0x888` | 1 | post-game summary: reads "`moment_id`"/"`EMPLATE_TYPE`"/"`MomentStart`" and formats "... | body read (batch main-109) |
| `0x70010821d0` | `0x198` | 0 | CDirector slot 6: `f_7001082368` then, when `f_70000a7e80` holds, `+0x148` dispatch and `f_7001082680`/f_... | body read (batch main-109) |
| `0x7001083cb0` | `0x20c` | 0 | starts the "`LoadingScreens_IG`" sequence: `+0xc0` virtual gate, then `f_70007e1280`/`f_7000f21130`/f_7... | body read (batch main-109) |
| `0x7001084928` | `0x74` | 0 | prints and submits the game-exit telemetry: puts of the exit message, PRES submit, widget `0x11f` | body read (batch main-109) |
| `0x700108946c` | `0x25c` | 1 | copies sub-objects at `+0x18` and `+0x30` via `f_70000e3b50`, memcpy | body read (batch 132) |
| `0x7001089810` | `0x490` | 1 | vector reallocation: memmove elements, throws basic_string on overflow | body read (batch 132) |
| `0x7001089ca0` | `0x2f0` | 2 | `std::vector` growth: copies elements, calls vector helpers | body read (batch 132) |
| `0x700108a070` | `0x290` | 1 | vector growth for `0x18`-byte elements, calls `f_7000a082ac` | body read (batch 132) |
| `0x700108a3e0` | `0x300` | 1 | copies/grows `0x18`-byte element vector using memcpy | body read (batch 132) |
| `0x700108a7d4` | `0x1c8` | 0 | enters the "`PORTALROOM`" state: clears the `+0x9a8` flag, calls `f_7001824b74`(9) and `f_70008e40a4` | body read (batch main-109) |
| `0x700108adb0` | `0x14` | 0 | on id `0x7e` stores 4 at `+0xc` and frees `+0xc8` | body read (batch 132) |
| `0x700108ae04` | 0xc | 0 | slot 2 returns the state name pointer `x0 + 0xf0a`, "`GAME_STATE_PRE_GAME`" | body read (batch main-109) |
| `0x700108ae3c` | `0x24` | 0 | vtable slot 1 destructor: calls `f_700108ae38` then frees | body read (batch 132) |
| `0x700108ae60` | `0x40` | 0 | pause2game slot 5: `f_70010886b0` on the `+0x798` object, then state `+0xc` = 3 when `f_70000a7e80` fails | body read (batch main-109) |
| `0x700108af1c` | 0xc | 0 | slot 2 returns `x0 + 0x53f`, the "`PAUSE_ONLINE_GAME2PAUSE`" name | body read (batch main-109) |
| `0x700108af4c` | `0x24` | 0 | vtable slot 1 destructor: calls `f_700108af48` then frees | body read (batch 132) |
| `0x700108af70` | `0x138` | 0 | pause2game slot 5: ors the `+0x39e` byte of the `+0x778` object into the `+0x19` flag, then `f_70010865e`... | body read (batch main-109) |
| `0x700108b288` | 0xc | 0 | slot 2 returns `x0 + 0xa87`, the "`PAUSE_ONLINE_PAUSE2GAME`" name | body read (batch main-109) |
| `0x700108b2b8` | `0x24` | 0 | vtable slot 1 destructor: calls `f_700108b2b4` then frees | body read (batch 132) |
| `0x700108b2dc` | `0x94` | 0 | remote2pause slot 5: gated by `f_70000a7e80`, `f_7001086b48` on `+0x798`, then `f_7001088590`/`f_7001088a90` | body read (batch main-109) |
| `0x700108b404` | 0xc | 0 | slot 2 returns `x0 + 0x873`, the "`PAUSE_ONLINE_REMOTE2PAUSE`" name | body read (batch main-109) |
| `0x700108b418` | `0x94` | 0 | batter-up slot 3: logs the "`GAME_STATE_BATTER_UP: state = NONE`" banner plus a newline and clear... | body read (batch main-109) |
| `0x700108b4ac` | `0x54` | 1 | logs the "`GAME_STATE_BATTER_UP: state = NONE`" banner and clears the bytes at `+0x24`/`+0x27`/`+0x31` | body read (batch main-109) |
| `0x700108b500` | `0x128` | 5 | batter-up state setter: stores (`x1`, `x2`) at `+0x18` and switches over the 0..10 table at `+0x8de` | body read (batch main-109) |
| `0x700108b628` | `0x864` | 0 | batter-up slot 5, 505 ops: the `SELECT_PITCH` branch plus a "`We're trying to crash 1.`" debug pa... | body read (batch main-109) |
| `0x700108c030` | `0x170` | 1 | `WALK_UP_PRES` step: `f_7000ed2780`/`f_7000ed5504`, a `f_70000aa6c0` gate, then `f_70010e62c4`/`f_70010a5544` | body read (batch main-109) |
| `0x700108c904` | `0xb4` | 1 | `PLAYERS_SETUP` step: polls `f_7000f29804` on the `+0xce8` object, logs via `f_7000574c40` and reads `+0x3c` | body read (batch main-109) |
| `0x700108cc58` | `0xcc` | 1 | `WALK_UP_PRES` step two: `f_70010a5544` gate then `f_70010a662c`/`f_70010a778c`, and stores the result at... | body read (batch main-109) |
| `0x700108cd24` | `0x124` | 4 | enters `PLAYERS_SETUP`: stores state 3 at `+0x18`, logs the banner, then `f_70003f4754`/`f_70000a7360`... | body read (batch main-109) |
| `0x700108ce48` | `0xec` | 1 | clears bytes `+0x2a` and `+0xbb`, calls `f_7000f25ec0`, ends putchar | body read (batch 132) |
| `0x700108cf34` | `0x260` | 1 | batter-up `SELECT_PITCH` state update: works on the `+0x128` object via `f_7000d1eef4`, then the pitc... | body read (batch main-110) |
| `0x700108d4ec` | `0xe4` | 2 | batter-up handler for the `MANAGER_MODE` and `LAUNCH_PITCH` states; branches on `f_7000203238` and... | body read (batch main-110) |
| `0x700108d9d0` | `0xd0` | 1 | `PLAYERS_SETUP` step: calls `f_70010a5544`, then dispatches the virtual `+0x80` method on the object it... | body read (batch main-110) |
| `0x700108dba4` | `0x100` | 1 | dispatches virtual `+0xe8` on `+0xb40` object, ends putchar | body read (batch 132) |
| `0x700108dca4` | `0x70` | 0 | batter-up state-`NONE` enter: clears the `+0x29`/`+0x2b`/`+0x2f` flags and calls `f_7000d81dd8`, `f_7000d827`... | body read (batch main-110) |
| `0x700108debc` | `0x300` | 0 | state-`NONE` handler: clears `+0x18`, calls `f_7001080700`, then compares a value against `0x119` | body read (batch main-110) |
| `0x700108e4ec` | `0x124` | 1 | `MANAGER_MODE` handler: branches on the byte at `+0x28` and the Exit menu option before calling f_700... | body read (batch main-110) |
| `0x700108e610` | `0x12c` | 2 | `IN_PITCH` handler: gets an object from `f_70002e2348` and dispatches its virtual `+0x60` method with `x1`=1 | body read (batch main-110) |
| `0x700108ed0c` | 0xc | 0 | name getter: returns this`+0x65`, where the "`GAME_STATE_BATTER_UP`" literal sits | body read (batch main-110) |
| `0x700108f1e0` | `0xdc` | 1 | counts down float `+0x10`, checks UIOnline score post done | body read (batch 132) |
| `0x700108f44c` | `0x90` | 2 | online flow: checks `+0x18`, calls `f_7000eb1474` and `f_7000df2bb0` | body read (batch 132) |
| `0x700108f4ec` | 0xc | 0 | name getter: returns this`+0xa9f`, the "`PAUSE_STATE_CONSOLE_ERROR`" literal | body read (batch main-110) |
| `0x700108f7a4` | 0xc | 0 | name getter: returns this`+0xc83`, the "`GAME_STATE_GAME_INTRO`" literal | body read (batch main-110) |
| `0x700108f7c4` | `0xb8` | 0 | game-over enter: prints the state name at `+0x9b1`, clears `+0x18` and switches on the `+0x1c` sub-state | body read (batch main-110) |
| `0x700108f87c` | `0x78` | 4 | sets the game-over state at `+0x18` from `x1`, stores the sub-state at `+0x1c` and prints the table's s... | body read (batch main-110) |
| `0x700108f904` | `0x5d0` | 0 | game-over presentation machine: mercy rule, team tombstones and moments outro, branching on `+0x18`... | body read (batch main-110) |
| `0x700108fed4` | `0x7c` | 2 | stores the `+0x1c` sub-state from `x1` and logs the table name that matches the `+0x18` state | body read (batch main-110) |
| `0x700108ff50` | `0x76c` | 0 | post-game-menu state machine: branches on `+0x18`/`+0x1c` through the `PRES_GROUP_A` and wait-for-mes... | body read (batch main-110) |
| `0x70010906bc` | `0x13c` | 1 | builds the game-over message: picks the griefing or mercy-rule text and passes it to the message... | body read (batch main-110) |
| `0x70010907f8` | `0xdc` | 1 | wait-for-message step: calls `f_70005748ac`, scales a float by 5.0 and tests the `+0x1c` sub-state | body read (batch main-110) |
| `0x70010908d4` | `0x184` | 4 | state-`NONE` handler: dispatches `+0x80` on the `+0xb40` manager, logs, and clears the `+0x32` byte | body read (batch main-110) |
| `0x7001090a58` | `0x198` | 1 | post-game-menu advance: dispatches the virtual `+0xa0` method on the `+0xb40` manager and logs the st... | body read (batch main-110) |
| `0x7001090bf0` | `0xec` | 1 | game-over helper: dispatches `+0xa0` on the `+0xb40` manager and reads the `+0x18`/`+0x1c` state pair | body read (batch main-110) |
| `0x7001090d88` | `0x264` | 1 | `PRES_REEL` step: dispatches `+0x1b0` on the `+0xff0` object and drives the switch to the post-game menu | body read (batch main-110) |
| `0x7001090fec` | `0x1ec` | 1 | `PRES_GROUP_B` step: tests the `+0x3a3` byte of the `+0xaa8` object and advances the sub-state | body read (batch main-110) |
| `0x70010911d8` | `0x158` | 1 | `PRES_COPYRIGHT` step: checks the `+0x3a3` byte on the `+0xaa8` object before running the copyright screen | body read (batch main-110) |
| `0x7001091330` | `0x270` | 1 | highlight-reel step: gates on the `+0x2c`/`+0x2d` flags and calls the `_HLREEL_` helpers | body read (batch main-110) |
| `0x70010915a0` | `0x148` | 1 | tests the `+0x58` dword of the `+0xac0` object, then dispatches on the `+0xff0` object and the `+0x1c` state | body read (batch main-110) |
| `0x7001091844` | `0xa4` | 1 | calls `f_7000f32490` with `0x64` on the `+0x778` object, then `f_700107f9e0` and `f_700107eca8` | body read (batch main-110) |
| `0x70010918e8` | `0xa0` | 1 | looks up the id at `+0x698` through `f_700107ef54` and, when found, calls `f_7000ed2780` | body read (batch main-110) |
| `0x7001091988` | `0x1b8` | 1 | state-`NONE` handler: dispatches `+0x80` on the `+0xb40` manager and runs the dissolve effect through f... | body read (batch main-110) |
| `0x7001091e78` | `0xac` | 1 | `REPLAY_VAULT` state: plays the replay via `f_70002379a0` and then hands off to the `+0xaa8` object | body read (batch main-110) |
| `0x7001091f24` | `0x7c` | 0 | slot 6: clears `+0x18`, logs the `+0x9b1` name and writes `x20` into the table entry reached from `+0xd00` | body read (batch main-110) |
| `0x7001091fb4` | `0x68` | 1 | reel start: calls `f_70010a7af0` on the `+0xb40` manager and stores `x1` in the `+0x33` byte | body read (batch main-110) |
| `0x70010920f4` | `0x38c` | 1 | performance-eval and player-of-the-game presentation machine, 260 lines with 5 indirect calls | body read (batch main-110) |
| `0x70010924e0` | 0xc | 0 | name getter: returns this`+0xb5a`, the "`GAME_STATE_GAME_OVER`" literal | body read (batch main-110) |
| `0x7001092518` | `0x254` | 0 | inning-over `PRESENTATION` enter: calls method `0x11` on the `+0x5d8` manager, then the presentation... | body read (batch main-110) |
| `0x700109276c` | `0xb0c` | 0 | inning-over main update: runs the `START_INNING_PRES` / `CHECK_SUB` / `DONE` sub-states with 24 ind... | body read (batch main-110) |
| `0x70010936d4` | 0xc | 0 | name getter: returns this`+0x8c2`, the "`GAME_STATE_INNING_OVER`" literal | body read (batch main-110) |
| `0x70010936ec` | `0x44` | 0 | in-play `NULL` enter: prints the `+0xacb` name when `+0xc` was set, then clears `+0xc` through `+0x20` | body read (batch main-110) |
| `0x70010939dc` | `0x7c0` | 0 | in-play main update: switches between the `IN_PLAY`, `IN_PITCH` and `POST_PITCH` sub-states, 558... | body read (batch main-110) |
| `0x700109448c` | `0x250` | 0 | in-play state dispatching: routes to the `POST_PITCH`, `PLAY_OVER` and `ANIM_SEQUENCE` sub-handlers | body read (batch main-110) |
| `0x70010946dc` | `0xf0` | 1 | `POST_PITCH` timing step: adds the float at `+0x30` to a running total and logs the plate_appearance_id | body read (batch main-110) |
| `0x70010948ec` | `0xec` | 1 | `PLAY_OVER` timing step: adds the float at `+0x30` and calls `f_7001094c88` before logging | body read (batch main-110) |
| `0x7001094afc` | `0x18c` | 1 | `ANIM_SEQUENCE` step: picks between the `IN_PLAY` and `PLAY_OVER` transitions after the `+0x30` timer | body read (batch main-110) |
| `0x70010961b8` | 0xc | 0 | name getter: returns this`+0x28`, the "`GAME_STATE_IN_PLAY`" literal | body read (batch main-110) |
| `0x7001096220` | `0x50` | 0 | lineup-intro enter: clears `+0x2a`, queries `f_70005398c0` with a float constant and sets `+0x2a`/`+0x34` | body read (batch main-110) |
| `0x7001096270` | `0x294` | 0 | lineup-intro screen setup: reads the lineup tables at `+0x688`/`+0x6b8` and builds the intro UI | body read (batch main-110) |
| `0x700109773c` | 0xc | 0 | name getter: returns this`+0x6c7`, the "`GAME_STATE_LINEUP_INTRO`" literal | body read (batch main-110) |
| `0x7001097774` | `0x80` | 0 | allocates `0x28`-byte object, installs vtable from `+0xa80`, stores `+0x1c` | body read (batch 132) |
| `0x7001097838` | 0x4 | 0 | empty function, 5 lines: slot 4 stub of the `PAUSE_STATE_PAUSE` vtable `0x70021e3120` | body read (batch main-110) |
| `0x7001097b78` | `0x8ec` | 0 | pause-menu main update: 630 lines, 13 virtual dispatches, routes to the save, data-utility and ex... | body read (batch main-110) |
| `0x7001099014` | `0x20c` | 1 | opens the data-utility / in-game-save flow from the pause menu | body read (batch main-110) |
| `0x7001099220` | `0x1a4` | 1 | shows the "`Auto-save Failed`" message and stops the pause-menu sound ids | body read (batch main-110) |
| `0x7001099480` | `0x124` | 1 | clears `+0x39f`, exits online screen, calls `f_70010837d0` | body read (batch 132) |
| `0x7001099c28` | `0x4e8` | 4 | pause menu builder: logs "`PauseMenu option %d`" per entry, allocates from the UI engine pool and... | body read (batch main-110) |
| `0x700109a110` | `0xbc` | 1 | menu option handler: memcpy a copy, then `f_70005e8834` and `f_70005e6b40` | body read (batch 132) |
| `0x700109a64c` | 0xc | 0 | name getter: returns this`+0x50c`, the "`PAUSE_STATE_PAUSE`" literal | body read (batch main-110) |
| `0x700109a680` | `0x28` | 0 | play-over `POST_PLAY` enter: clears `+0x8`/`+0x18`/`+0x1d`/`+0x2c`, stores 2 at `+0x24` and prints the stat... | body read (batch main-110) |
| `0x700109a6a8` | `0x2d0` | 0 | play-over `WAIT` enter: clears `+0x8`/`+0x1c`, starts the play-over sequence and decodes a `0xf000` field | body read (batch main-110) |
| `0x700109af70` | `0x1148` | 0 | play-over main state machine for the `EXIT`, `PRES_GAMEOVER`, `POST_PLAY`, `PRES_ENDOFPLAY`,... | body read (batch main-110) |
| `0x700109c0b8` | `0xfc` | 1 | `WAIT` timer: accumulates the float at `+0x8`, resets it and runs the wait check through `f_7000a8325c` | body read (batch main-110) |
| `0x700109c1b4` | `0x260` | 1 | play-over `PRES_LOAD`: stores 3 at `+0x24`, prints the state name and loads the next sequence | body read (batch main-110) |
| `0x700109c608` | `0x1f8` | 1 | `PRES_LOAD` step: dispatches `+0xc0` on the `+0xb40` manager and calls `f_70010e672c` with `f_70010a662c` | body read (batch main-110) |
| `0x700109ce30` | `0x14c` | 1 | `CHALLENGE_PLAY` state: dispatches `+0xc0` on the `+0xb40` manager and sets the `+0x24` stage | body read (batch main-110) |
| `0x700109cf7c` | `0x45c` | 1 | play-over `EXIT`: gated on the `+0x1d` flag, runs the exit and teardown sequence on the `+0x6b8` object | body read (batch main-110) |
| `0x700109d498` | `0x78` | 0 | slot 33: after the `+0xb8` dispatch, rewrites the `+0x24` stage when it is 8 | body read (batch main-110) |
| `0x700109d510` | `0x78` | 0 | eight-entry slot 3: the same `+0xb8` dispatch, then the stage-8 test on `+0x14` | body read (batch main-110) |
| `0x700109d8c4` | 0xc | 0 | name getter: returns this`+0x8d6`, the "`GAME_STATE_PLAY_OVER`" literal | body read (batch main-110) |
| `0x70010a2e54` | 0x4 | 0 | scalar deleting destructor thunk: tail-calls the free routine `f_70005b19d0` | body read (batch main-111) |
| `0x70010a2e58` | 0xc | 0 | virtual getter returning the `+0xbe4` field of the object | body read (batch main-111) |
| `0x70010a2e70` | 0x8 | 0 | deleting destructor thunk: adjusts this by `-0x10`, then tail-calls free `f_70005b19d0` | body read (batch main-111) |
| `0x70010a2e78` | `0x2c` | 0 | warm-up state setup: clears `+0x8`, `+0x22` and `+0x18`, stores `0xa78` at `+0x28`, then tail-calls f_70005... | body read (batch main-111) |
| `0x70010a2ea4` | `0x178` | 0 | builds the pitcher warm-up attention screen: allocates `0x218` bytes via `f_70005e6b40`, resets `+0x8`/... | body read (batch main-111) |
| `0x70010a301c` | `0x174` | 2 | re-initialises the warm-up state: clears `+0x20`/`+0x24`, keeps bit 0 of `x1` and calls six helpers | body read (batch main-111) |
| `0x70010a3190` | `0xc0` | 0 | warm-up update: when the pointer at `+0xd08` is set it runs the "Exit" routine `f_7000ecfd8c`, then a... | body read (batch main-111) |
| `0x70010a3258` | `0x5bc` | 0 | warm-up state machine step: 412 lines, six virtual calls, runs the "ATT_SCREEN: Pitcher warmup."... | body read (batch main-111) |
| `0x70010a3b58` | 0x4 | 0 | scalar deleting destructor: tail-calls the free routine `f_70005b19d0` | body read (batch main-111) |
| `0x70010a3b5c` | 0xc | 0 | virtual getter returning the `+0xa3a` field of the warm-up object | body read (batch main-111) |
| `0x70010a3bf8` | 0x8 | 0 | deleting destructor thunk: adjusts this by `-0x10`, then tail-calls free `f_70005b19d0` | body read (batch main-111) |
| `0x70010a4bc0` | 0xc | 1 | returns the `+0x262` address of the texture-name field | body read (batch main-111) |
| `0x70010a4e54` | 0xc | 0 | returns the `+0xc44` presentation path field and has its platform token expanded by `f_700088e5c8` | body read (batch main-111) |
| `0x70010a4e60` | 0xc | 0 | returns the `+0x262` address of the texture-name field (slot 8) | body read (batch main-111) |
| `0x70010a4e6c` | 0xc | 0 | returns the `+0x262` address of the texture-name field (slot 9) | body read (batch main-111) |
| `0x70010a549c` | `0x10` | 0 | Replay Vault lookup: tail-calls `f_7000d73030` on the `+0xb60` catalog object | body read (batch main-111) |
| `0x70010a54ac` | `0x10` | 0 | Replay Vault accessor: tail-calls `f_7000d73750` on the `+0xb60` catalog object | body read (batch main-111) |
| `0x70010a54bc` | `0x10` | 0 | Replay Vault accessor: tail-calls `f_7000d73760` on the `+0xb60` catalog object | body read (batch main-111) |
| `0x70010a54cc` | `0x14` | 0 | Replay Vault reset: loads the `+0xf30` object and tail-calls `f_7000d73810` with `x2` = 1 | body read (batch main-111) |
| `0x70010a54e0` | `0x10` | 0 | Replay Vault accessor: tail-calls `f_7000d71e04` on the `+0xb60` catalog object | body read (batch main-111) |
| `0x70010a54f0` | `0x18` | 0 | thunk to virtual `+0x90` of the Replay Vault catalog object at `+0xb60` | body read (batch main-111) |
| `0x70010a5508` | `0x10` | 0 | Replay Vault accessor: tail-calls `f_7000d73940` on the `+0xb60` catalog object | body read (batch main-111) |
| `0x70010a5518` | 0x4 | 0 | deleting destructor thunk that tail-calls free `f_70005b19d0` | body read (batch main-111) |
| `0x70010a5528` | 0x4 | 0 | deleting destructor thunk that tail-calls free `f_70005b19d0` | body read (batch main-111) |
| `0x70010a5530` | 0x4 | 0 | deleting destructor thunk that tail-calls free `f_70005b19d0` | body read (batch main-111) |
| `0x70010a5538` | 0x4 | 0 | deleting destructor thunk that tail-calls free `f_70005b19d0` | body read (batch main-111) |
| `0x70010a5540` | 0x4 | 0 | deleting destructor thunk that tail-calls free `f_70005b19d0` | body read (batch main-111) |
| `0x70010a56a0` | 0x8 | 0 | adjusting destructor thunk: subtracts 8 from this and tail-calls `f_70010a561c` | body read (batch main-111) |
| `0x70010a56fc` | `0x388` | 0 | presentation-engine initialiser: stores the `+0x98` global at `+0xf40`, allocates via operator new an... | body read (batch main-111) |
| `0x70010a6208` | `0x26c` | 0 | starts a presentation effect: clears `+0xfa4` and `+0xfa8`, calls six helpers and ends in the SPFX -... | body read (batch main-111) |
| `0x70010a6654` | `0x54` | 0 | clears the `+0x53` flag and drives the home-run animation through `f_7000f56410` (`ACT_HR_ANIM_QUICK_OFF`) | body read (batch main-111) |
| `0x70010a66a8` | `0x820` | 0 | presentation loader: walks the pres list at `+0xa8` and logs the streaming/loaded pres ids, the for... | body read (batch main-111) |
| `0x70010a6f5c` | `0x8c` | 0 | reports a missing pres list through `f_700178e798` after checking the `+0xa8` pointer | body read (batch main-111) |
| `0x70010a812c` | `0xa0` | 0 | formats a three-part name with `f_7000f19140` from the `+0x420` object's `+0x78` field | body read (batch main-111) |
| `0x70010a8ab8` | `0x14` | 0 | calls `f_70010ad2c0`, then `f_70010af130`, which reports a `PresOSD` element that is missing | body read (batch main-111) |
| `0x70010a8acc` | `0xd4` | 0 | closes the active OSD: reads `+0x108`/`+0x114`, then plays `ACT_OSD_EXIT` through `f_70010ae174` | body read (batch main-111) |
| `0x70010a8cac` | `0x294` | 0 | OSD keyboard path: range-checks the value at `+0x114` (1 to 5) on the `+0x108` object and finishes in... | body read (batch main-111) |
| `0x70010ab26c` | `0x124` | 1 | validates four int fields, logs the Replay Vault error | body read (batch 133) |
| `0x70010ab414` | `0xbc` | 0 | validates then qsort's the `+0xf30` replay list | body read (batch 133) |
| `0x70010ab570` | `0x1c` | 1 | constructor: sets vtable `+0x540` and memsets `0x3c0` bytes | body read (batch 133) |
| `0x70010ab5b0` | `0x170` | 1 | reads the `+0xf30` replay list and logs the Vault error | body read (batch 133) |
| `0x70010ab8d8` | `0x188` | 1 | second replay-list reader: `f_7000d71c14` then Vault error path | body read (batch 133) |
| `0x70010ac9f0` | `0x1f0` | 1 | constructor: vtable from `+0x560`, loads UI art textures | body read (batch 133) |
| `0x70010acbe0` | `0x5a0` | 1 | uses "`ui\art\textures`" | string in the body |
| `0x70010ad49c` | `0x384` | 1 | resource setup: `f_70010ad820`, `f_70010ad91c`, TLS memory-pool init | body read (batch 133) |
| `0x70010ad91c` | `0xb0` | 2 | checks `+0x1f88`==3 then calls the `FanCam` handler | body read (batch 133) |
| `0x70010ada50` | `0x680` | 0 | OSD dispatcher on ids `0x153`/`0x97`: `ReplayWatermark` and OSD exit | body read (batch 133) |
| `0x70010ae174` | `0x1b4` | 9 | uses "`ACT_OSD_EXIT`" | string in the body |
| `0x70010ae39c` | `0x47c` | 1 | uses "`PresReplayWatermark`" | string in the body |
| `0x70010af130` | `0x75c` | 4 | uses "`WE ARE MISSING PRESOSD T%d %s, NO OSD WILL BE SHOWN`" | string in the body |
| `0x70010afd00` | `0x500` | 8 | uses "`CAREER_TOTALS[CAREER_TOTAL.`" | string in the body |
| `0x70010b0200` | `0x1c4` | 1 | uses "`%.2f`" | string in the body |
| `0x70010b054c` | `0x358` | 1 | uses "`GT_CLPitching`" | string in the body |
| `0x70010b0bbc` | 0xc | 0 | uses "`GamePresOSD`" | string in the body |
| `0x70010b0bc8` | `0x18` | 0 | uses "`GamePresOSD`" | string in the body |
| `0x70010b0bf0` | `0x1b6c` | 1 | uses `"DIVISION_TEAM_CITY_STR"` | string in the body |
| `0x70010b275c` | `0x24` | 7 | virtual thunk to the ALL-STAR `STARTERS` builder `f_70010b2780` | body read (batch 133) |
| `0x70010b2780` | `0x8938` | 1 | uses "`ALL-STAR STARTERS`" | string in the body |
| `0x70010bb0d4` | `0x278` | 1 | uses "%d RBI, " | string in the body |
| `0x70010bb34c` | `0x810` | 1 | uses "WORLD BASEBALL `CLASSIC`" | string in the body |
| `0x70010bbdac` | `0xe4` | 10 | memsets the `0x29c0`-byte OSD block at `+0x1f84` and allocates a child | body read (batch 133) |
| `0x70010bbf90` | `0x3028` | 0 | uses "PresDynamicChallenge" | string in the body |
| `0x70010befb8` | `0xcc` | 6 | uses "`PresFanCam`" | string in the body |
| `0x70010bf9c4` | `0x7c` | 2 | recursive string-table builder using strcpy and `f_7000000f10` | body read (batch 133) |
| `0x70010bfa40` | `0x3d4` | 1 | uses "`%s Fielding pct.`" | string in the body |

</details>
<details>
<summary><code>0x70010c0000</code> to <code>0x70010fffff</code> · 104 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70010c0318` | `0x834` | 1 | uses "`Defeated %s (%d-%d)`" | string in the body |
| `0x70010c0b4c` | `0x218` | 1 | uses "`Division`" | string in the body |
| `0x70010c0d64` | `0x100` | 1 | builds the Projected Averages text via `f_7000ee2bb0` | body read (batch 133) |
| `0x70010c0e64` | `0xbd4` | 1 | uses "`This Season`" | string in the body |
| `0x70010c1d40` | `0xf0` | 0 | uses "`:FAST_OUT=1` " | string in the body |
| `0x70010c1e30` | `0x600` | 6 | uses "`PlayerSpotlight`" | string in the body |
| `0x70010c25f0` | `0x50` | 1 | if `+0x1f88`==1 and `+0x1f5c`==6, calls the `FanCam` handler | body read (batch 133) |
| `0x70010c2640` | `0xf4` | 1 | calls the `FanCam` handler when `+0x1f5c` equals 6 | body read (batch 133) |
| `0x70010c273c` | `0x78` | 0 | uses "`ACT_OSD_EXIT`" | string in the body |
| `0x70010c4088` | `0xc0` | 0 | uses "`:TYPE=EXPANDED` " | string in the body |
| `0x70010c4148` | `0xcc` | 0 | uses "`:HITANDRUN` " | string in the body |
| `0x70010c4214` | `0x158` | 0 | uses "`:BAT` " | string in the body |
| `0x70010c4b20` | `0x65c` | 0 | uses "`AwayTable`" | string in the body |
| `0x70010c51e8` | `0x64` | 0 | uses "`LineupTable`" | string in the body |
| `0x70010c524c` | `0x184` | 0 | uses "`RotationTable`" | string in the body |
| `0x70010c53e0` | `0x244` | 0 | uses "`RightStandingsTable`" | string in the body |
| `0x70010c5bb0` | `0x4c` | 0 | atoi's the string at `x3` and stores it at `+0x2404` | body read (batch 133) |
| `0x70010c5d90` | `0x154` | 0 | uses "`Standings_Table1`" | string in the body |
| `0x70010c6110` | `0x114` | 0 | uses "`HeaderText1`" | string in the body |
| `0x70010c6224` | `0x428` | 14 | uses "IsDesignatedHitterGame" | string in the body |
| `0x70010c664c` | `0x2e4` | 0 | uses `":CAREER=PLAYER"` | string in the body |
| `0x70010c6930` | `0x1d8` | 1 | builds the Defeated `%s` (`%d`-`%d`) line from two records | body read (batch 133) |
| `0x70010c6b08` | `0x164` | 1 | copies a team string and builds the AL EAST division name | body read (batch 133) |
| `0x70010c6cc0` | `0x134` | 1 | uses "`BW_HAS_HIGHLIGHT`" | string in the body |
| `0x70010c6e18` | `0x634` | 1 | uses "`%s AVG, %d HR, %d RBI`" | string in the body |
| `0x70010c74b4` | `0xb8` | 1 | uses "IsPlayerOfTheGame" | string in the body |
| `0x70010c78b0` | `0x100` | 0 | copies the string at `+0x3480` into a new[] buffer | body read (batch 133) |
| `0x70010c79b0` | `0xf8` | 0 | second copy of the `+0x3480` string via new[] and strcpy | body read (batch 133) |
| `0x70010c7afc` | `0xa0` | 0 | uses "IsPlayerOfTheGame" | string in the body |
| `0x70010c7ba0` | `0x14d4` | 0 | uses "Player of the Game" | string in the body |
| `0x70010c9074` | `0x2c0` | 1 | uses " `%d SPRING TRAINING`" | string in the body |
| `0x70010c94e0` | `0x1e4` | 0 | uses "`PresLowerThird`" | string in the body |
| `0x70010c9790` | `0x3b4` | 1 | uses "`MODIFIABLE_HAS_NOTABLE`" | string in the body |
| `0x70010c9b70` | `0xbe4` | 1 | uses "WALKS ALLOWED" | string in the body |
| `0x70010ca7c4` | `0xb8` | 1 | uses "`GetModifiableTableSize`" | string in the body |
| `0x70010cb0d0` | `0x3d0` | 0 | uses "`Percentage`" | string in the body |
| `0x70010cb4a0` | `0x80` | 0 | uses "`GetModifiableTableSize`" | string in the body |
| `0x70010cb520` | `0xa0` | 0 | uses "`ACT_UPDATE_PERCENTILE_BARS`" | string in the body |
| `0x70010cb5c0` | `0x590` | 0 | uses "`^j1^`" | string in the body |
| `0x70010cbb50` | `0x5a8` | 1 | uses "`%d vs %s`" | string in the body |
| `0x70010cc0f8` | `0x5c0` | 1 | uses "`%d vs %s`" | string in the body |
| `0x70010cc6b8` | `0x5a8` | 1 | uses "`%d vs %s`" | string in the body |
| `0x70010ccc60` | `0x5b0` | 1 | uses "`%d vs %s`" | string in the body |
| `0x70010cd210` | `0x374` | 1 | uses "`Drafted by Org`" | string in the body |
| `0x70010cd584` | `0x5cc` | 1 | uses "`Career vs Pitcher`" | string in the body |
| `0x70010cdb50` | `0x3b0` | 1 | uses "`Top 100 Prospects`" | string in the body |
| `0x70010cdf00` | `0x644` | 1 | uses "`Pitch` Arsenal %s" | string in the body |
| `0x70010ce544` | `0x564` | 1 | uses "`Offense This Series`" | string in the body |
| `0x70010ceaa8` | `0x574` | 1 | uses "`Pitching This Series`" | string in the body |
| `0x70010cf01c` | `0x568` | 1 | uses "`Offense Last Series`" | string in the body |
| `0x70010cf584` | `0x57c` | 1 | uses "`Pitching Last Series`" | string in the body |
| `0x70010cfb00` | `0x680` | 1 | uses "`Innings Pitched`" | string in the body |
| `0x70010d0180` | `0x1998` | 1 | uses "`Scouting Report`" | string in the body |
| `0x70010d1b18` | `0x518` | 1 | uses "`By Valuation`" | string in the body |
| `0x70010d2030` | `0x16e8` | 1 | uses "=OFASSIST " | string in the body |
| `0x70010d37e0` | `0x1b8` | 1 | uses "`SPRAY_CHART_TITLE_TAB`" | string in the body |
| `0x70010d39bc` | `0x4cc` | 1 | uses "`ALL HOME RUNS`" | string in the body |
| `0x70010d40f0` | `0x8c` | 0 | copies `0x9c` bytes from `+0xc08` and checks `+0xca8` | body read (batch 133) |
| `0x70010d42a0` | `0x60` | 0 | uses "`TurnOffSprayChart`" | string in the body |
| `0x70010d4300` | `0x350` | 0 | uses "`SprayChart%d`" | string in the body |
| `0x70010d4650` | `0x110` | 0 | builds the career-totals label with strlen and strcpy | body read (batch 133) |
| `0x70010d4760` | `0x348` | 1 | uses "TeamHitsByPitchTypeSprayChart" | string in the body |
| `0x70010d4e48` | `0xd20` | 1 | uses "Projected Distance" | string in the body |
| `0x70010d5c40` | `0x1b8` | 1 | uses "`LAST_10_GAMES_WIN_TAB`" | string in the body |
| `0x70010d6210` | `0x120` | 0 | fills the Last 10 Games, Next 10 Games and Depth Chart OSD | body read (batch 133) |
| `0x70010d6330` | `0x270` | 1 | uses "`Last 10 Games (%d-%d)`" | string in the body |
| `0x70010d65a0` | `0x700` | 1 | uses "`Depth Chart (%s)`" | string in the body |
| `0x70010d6ca0` | `0x314` | 1 | uses "`Next 10 Games`" | string in the body |
| `0x70010d7040` | `0x9c` | 1 | uses "`PITCH_SEQ_SPEED`" | string in the body |
| `0x70010d7100` | `0x214` | 1 | uses "`STRIKEOUT`" | string in the body |
| `0x70010d7314` | `0xb4` | 1 | uses "`Empty_IN`" | string in the body |
| `0x70010d7470` | `0x24` | 0 | deleting destructor: calls `f_70010d73c8` then frees the object | body read (batch 134) |
| `0x70010d749c` | `0x1d0` | 0 | uses "`ACT_PLAY_STRIKEOUT`" | string in the body |
| `0x70010d7780` | `0x5d4` | 1 | uses `"TEAM_WINNING_PERCENTAGE"` | string in the body |
| `0x70010d7d78` | `0x217c` | 1 | uses "MOST VALUABLE PLAYER" | string in the body |
| `0x70010da24c` | `0xb8` | 1 | uses "SetLineupCompareHighlights" | string in the body |
| `0x70010da304` | `0x24` | 0 | deleting destructor: calls `f_70010da24c` then frees the object | body read (batch 134) |
| `0x70010da960` | `0x74` | 0 | uses "`Away`" | string in the body |
| `0x70010daa70` | `0x3d0` | 0 | uses "`Percentage`" | string in the body |
| `0x70010dae40` | `0x194` | 0 | uses "`Lineup_L`" | string in the body |
| `0x70010dafd4` | `0xa0` | 0 | uses "SetLineupCompareHighlights" | string in the body |
| `0x70010db074` | `0x9c` | 0 | uses "`ACT_UPDATE_PERCENTILE_BARS`" | string in the body |
| `0x70010db110` | `0x1380` | 0 | uses "`REGULAR` `SEASON` COMPARISON" | string in the body |
| `0x70010dc604` | `0x49c` | 1 | uses "`PERCENTILE RANKS`" | string in the body |
| `0x70010dcaa0` | `0x2bc0` | 1 | uses "Games Stared" | string in the body |
| `0x70010df660` | `0x2e0` | 1 | uses "`Team Percentiles`" | string in the body |
| `0x70010df940` | `0x28b0` | 1 | uses "`OFFENSE LAST %d GAMES`" | string in the body |
| `0x70010e22d0` | `0xbf0` | 1 | uses "`Online Stats Comparison`" | string in the body |
| `0x70010e2ec0` | `0x958` | 1 | uses "`RUNS/GAME`" | string in the body |
| `0x70010e3818` | `0x6d8` | 1 | uses "Drafted out of %s" | string in the body |
| `0x70010e3ef0` | `0xfdc` | 3 | builds percentile ranks: sorts with qsort, uses rand and memset | body read (batch 134) |
| `0x70010e4fc8` | `0x24` | 0 | deleting destructor: calls `f_70010e4f94` then frees the object | body read (batch 134) |
| `0x70010e4ff4` | `0x2f0` | 0 | uses "`:BANNER_ONLY` " | string in the body |
| `0x70010e56c0` | `0x1b8` | 1 | uses "`STREAK_HANDEDNESS`" | string in the body |
| `0x70010e589c` | `0x310` | 1 | uses "`Batting Average`" | string in the body |
| `0x70010e5c20` | `0x24` | 0 | deleting destructor: calls `f_70010e5bec` then frees the object | body read (batch 134) |
| `0x70010e60a8` | `0x24` | 0 | deleting destructor: calls `f_70010e6060` then frees the object | body read (batch 134) |
| `0x70010e60cc` | `0x28` | 0 | deleting destructor for `+0x320` subobject, calls `f_70010e6060` then frees base | body read (batch 134) |
| `0x70010e60f4` | `0x160` | 0 | uses "`$(PLATFORM)/PRESENTATION/GameSitchTree_PlayGo.sit`" | string in the body |
| `0x70010e6aec` | `0x24` | 0 | deleting destructor: calls `f_7000d3209c` then frees the object | body read (batch 134) |
| `0x70010f0160` | `0xbc` | 0 | formats the Perfect-rating string after `f_7001678648` lookup | body read (batch 135) |
| `0x70010f9c10` | `0xf0` | 0 | builds a string with operator new[], `f_700107bcd0`, then frees | body read (batch 137) |
| `0x70010f9d00` | `0xe0` | 0 | allocates `0x800` bytes with operator new[], fills, frees | body read (batch 137) |
| `0x70010fa000` | `0xd8` | 0 | allocates `0x800` bytes with operator new[], fills, frees | body read (batch 137) |

</details>
<details>
<summary><code>0x7001100000</code> to <code>0x700113ffff</code> · 22 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x700110c020` | `0x90` | 0 | reads a float pair from `f_7001822a34` and calls atan2f | body read (batch 139) |
| `0x7001116a58` | `0x100` | 0 | one-time init of statics `+0xc80`,`+0xc88` under `__cxa_guard` | body read (batch 141) |
| `0x700112674c` | `0x318` | 0 | uses "`Perfect Grounder`" | string in the body |
| `0x7001127b08` | `0x38` | 1 | uses "`base`" | string in the body |
| `0x7001128dd0` | `0x11c` | 0 | copies a vector element with operator new/memcpy, tails onward | body read (batch 143) |
| `0x7001128eec` | `0x11c` | 1 | copies next vector element with operator new/memcpy, tails onward | body read (batch 143) |
| `0x7001129008` | `0x11c` | 1 | copies next vector element with operator new/memcpy, tails onward | body read (batch 143) |
| `0x7001129124` | `0x11c` | 1 | copies next vector element with operator new/memcpy, tails onward | body read (batch 143) |
| `0x7001129240` | `0x11c` | 1 | copies next vector element with operator new/memcpy, tails onward | body read (batch 143) |
| `0x700112935c` | `0x138` | 1 | copies next vector element with operator new/memcpy, tails onward | body read (batch 143) |
| `0x7001129494` | `0x138` | 1 | copies next vector element with operator new/memcpy, tails onward | body read (batch 143) |
| `0x70011295cc` | `0x138` | 1 | copies next vector element with operator new/memcpy, tails onward | body read (batch 143) |
| `0x7001129704` | `0x138` | 1 | copies next vector element with operator new/memcpy, tails onward | body read (batch 143) |
| `0x700112983c` | `0x138` | 1 | last unrolled copy in chain, frees and tails to `f_7001129e4c` | body read (batch 143) |
| `0x700112b220` | `0xa0` | 0 | formats two strings, result via `f_7000f19140` and `f_7000f19538` | body read (batch 143) |
| `0x700112d924` | `0x48` | 0 | uses "`LI Tier`" | string in the body |
| `0x7001133240` | `0x130` | 0 | builds list with `f_7000edd6c0` and frees it | body read (batch 144) |
| `0x70011372c0` | `0x380` | 0 | builds record array then sorts it with qsort | body read (batch 144) |
| `0x7001137640` | `0x380` | 0 | builds record array then sorts it with qsort | body read (batch 144) |
| `0x70011379c0` | `0x2c0` | 0 | fills float array with -1.0 then sorts with qsort | body read (batch 144) |
| `0x7001137c80` | `0x2b8` | 0 | fills float array with -1.0 then sorts with qsort | body read (batch 144) |
| `0x700113bf70` | `0xa810` | 0 | 43 KB vtable slot 8 body allocating with operator new[] and free | body read (batch 145) |

</details>
<details>
<summary><code>0x7001140000</code> to <code>0x700117ffff</code> · 135 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70011468b0` | `0x3e0` | 2 | libwebp code | strings name the library |
| `0x7001146d50` | `0x250` | 1 | libwebp code | strings name the library |
| `0x7001147260` | `0x1f0` | 1 | libwebp code | strings name the library |
| `0x7001147450` | `0x1c0` | 1 | libwebp code | strings name the library |
| `0x7001147880` | `0x210` | 1 | libwebp code | strings name the library |
| `0x7001147a90` | `0xdd0` | 2 | libwebp code | strings name the library |
| `0x7001148860` | `0xa40` | 2 | libwebp code | strings name the library |
| `0x70011492a0` | `0xa80` | 3 | libwebp code | strings name the library |
| `0x7001149d20` | `0x260` | 0 | libwebp code | strings name the library |
| `0x7001149f80` | `0x140` | 1 | libwebp code | strings name the library |
| `0x700114a0c0` | `0x380` | 1 | libwebp code | strings name the library |
| `0x700114a440` | `0x6e0` | 0 | libwebp code | strings name the library |
| `0x700114ab20` | `0x2f0` | 1 | memset-clears struct at `x1+0x28` then runs decode steps | body read (batch 145) |
| `0x700114ae10` | `0x70` | 1 | libwebp code | strings name the library |
| `0x700114ae80` | `0x1a0` | 1 | libwebp code | strings name the library |
| `0x700114b020` | `0x1b0` | 1 | libwebp code | strings name the library |
| `0x700114b410` | `0x520` | 2 | uses "`null VP8Io passed to VP8GetHeaders()`" | string in the body |
| `0x700114c460` | `0x2b0` | 1 | libwebp code | strings name the library |
| `0x700114c710` | `0x4e0` | 0 | libwebp code | strings name the library |
| `0x700114cbf0` | `0x3e0` | 0 | libwebp code | strings name the library |
| `0x700114cfd0` | `0x800` | 2 | libwebp code | strings name the library |
| `0x700114d7d0` | `0x70` | 2 | libwebp code | strings name the library |
| `0x700114d840` | `0x560` | 2 | libwebp code | strings name the library |
| `0x700114ddd0` | `0xb0` | 0 | libwebp code | strings name the library |
| `0x700114e390` | `0x30` | 0 | frees `+0x50` pointer of object at `+0x38` and clears it | body read (batch 145) |
| `0x700114e430` | `0x240` | 0 | copies decoded rows with memcpy from struct at `x1` | body read (batch 145) |
| `0x700114e740` | `0x1b0` | 0 | libwebp code | strings name the library |
| `0x700114e8f0` | `0x140` | 0 | libwebp code | strings name the library |
| `0x700114ea30` | `0x1a0` | 0 | libwebp code | strings name the library |
| `0x700114ebd0` | `0x260` | 1 | libwebp code | strings name the library |
| `0x700114eed0` | `0x250` | 0 | libwebp code | strings name the library |
| `0x700114f120` | `0x1c0` | 0 | libwebp code | strings name the library |
| `0x700114f470` | `0x200` | 0 | libwebp code | strings name the library |
| `0x700114f680` | `0xf80` | 1 | libwebp code | strings name the library |
| `0x7001150600` | `0x460` | 1 | libwebp code | strings name the library |
| `0x7001150ef0` | `0x1d0` | 1 | libwebp code | strings name the library |
| `0x70011510c0` | `0x190` | 1 | libwebp code | strings name the library |
| `0x7001151b40` | `0x800` | 1 | libwebp code | strings name the library |
| `0x7001152340` | `0xa80` | 1 | uses "`Frame setup failed`" | string in the body |
| `0x7001152e30` | `0x50` | 1 | libwebp code | strings name the library |
| `0x7001152e80` | `0x370` | 1 | libwebp code | strings name the library |
| `0x70011539c0` | `0x300` | 9 | libwebp code | strings name the library |
| `0x7001154a80` | `0x820` | 2 | libwebp code | strings name the library |
| `0x70011587d0` | `0x160` | 2 | libwebp code | strings name the library |
| `0x7001158b70` | `0x200` | 0 | libwebp code | strings name the library |
| `0x7001158d70` | `0x430` | 0 | libwebp code | strings name the library |
| `0x70011591a0` | `0x380` | 0 | libwebp code | strings name the library |
| `0x7001159520` | `0x610` | 0 | libwebp code | strings name the library |
| `0x700115a060` | `0x7d0` | 2 | libwebp code | strings name the library |
| `0x700115a970` | `0x1d0` | 1 | libwebp code | strings name the library |
| `0x700115ab40` | `0x390` | 5 | libwebp code | strings name the library |
| `0x700115afd0` | `0x80` | 0 | libwebp code | strings name the library |
| `0x700115b050` | `0x90` | 1 | libwebp code | strings name the library |
| `0x700115b0e0` | `0x90` | 0 | libwebp code | strings name the library |
| `0x700115b170` | `0xc0` | 0 | libwebp code | strings name the library |
| `0x700115b230` | `0xb0` | 0 | libwebp code | strings name the library |
| `0x700115b2e0` | `0xa0` | 0 | libwebp code | strings name the library |
| `0x700115b380` | `0xa0` | 0 | libwebp code | strings name the library |
| `0x700115b420` | `0xa0` | 0 | libwebp code | strings name the library |
| `0x700115b4c0` | `0xd0` | 0 | libwebp code | strings name the library |
| `0x700115b590` | `0x140` | 0 | libwebp code | strings name the library |
| `0x700115b6d0` | `0x120` | 1 | libwebp code | strings name the library |
| `0x700115b7f0` | `0x140` | 0 | libwebp code | strings name the library |
| `0x700115c820` | `0x190` | 0 | libwebp code | strings name the library |
| `0x700115c9b0` | `0x1a0` | 0 | libwebp code | strings name the library |
| `0x700115cb50` | `0x60` | 1 | libwebp code | strings name the library |
| `0x700115cbb0` | `0x180` | 5 | libwebp code | strings name the library |
| `0x700115cd30` | `0x120` | 1 | libwebp code | strings name the library |
| `0x700115ce80` | `0x280` | 0 | libwebp code | strings name the library |
| `0x700115d100` | `0x230` | 0 | libwebp code | strings name the library |
| `0x700115d370` | `0x200` | 2 | libwebp code | strings name the library |
| `0x700115dd40` | `0x870` | 0 | libwebp code | strings name the library |
| `0x700115e5b0` | `0x870` | 0 | libwebp code | strings name the library |
| `0x700115ee20` | `0x840` | 0 | libwebp code | strings name the library |
| `0x700115f660` | `0x840` | 0 | libwebp code | strings name the library |
| `0x700115fea0` | `0x860` | 0 | libwebp code | strings name the library |
| `0x7001160700` | `0x8d0` | 0 | libwebp code | strings name the library |
| `0x7001160fd0` | `0x8b0` | 0 | libwebp code | strings name the library |
| `0x7001161ca0` | `0x220` | 2 | libwebp code | strings name the library |
| `0x7001163920` | `0xd0` | 1 | libwebp code | strings name the library |
| `0x7001164d20` | `0x20f0` | 4 | libwebp code | strings name the library |
| `0x7001166e10` | `0x310` | 1 | libwebp code | strings name the library |
| `0x7001167120` | `0x640` | 1 | libwebp code | strings name the library |
| `0x70011678c0` | `0x70` | 17 | libwebp code | strings name the library |
| `0x7001167c10` | `0x3e0` | 1 | libwebp code | strings name the library |
| `0x7001169fc0` | `0xf50` | 2 | libwebp code | strings name the library |
| `0x700116af10` | `0x2620` | 0 | libwebp code | strings name the library |
| `0x700116d530` | `0x290` | 2 | libwebp code | strings name the library |
| `0x700116d7c0` | `0x140` | 1 | libwebp code | strings name the library |
| `0x700116d900` | `0x50` | 0 | libwebp code | strings name the library |
| `0x700116da80` | `0x460` | 1 | libwebp code | strings name the library |
| `0x700116dee0` | `0x2d0` | 2 | libwebp code | strings name the library |
| `0x700116e1b0` | `0x570` | 2 | libwebp code | strings name the library |
| `0x700116e720` | `0x3b0` | 3 | libwebp code | strings name the library |
| `0x700116ef30` | `0x560` | 1 | libwebp code | strings name the library |
| `0x700116f490` | `0x9d0` | 1 | libwebp code | strings name the library |
| `0x700116fe60` | `0xd0` | 0 | libwebp code | strings name the library |
| `0x700116ff30` | `0xd0` | 0 | libwebp code | strings name the library |
| `0x7001170970` | `0xc0` | 0 | libwebp code | strings name the library |
| `0x7001170a30` | `0xc0` | 0 | libwebp code | strings name the library |
| `0x7001170af0` | `0xc0` | 0 | libwebp code | strings name the library |
| `0x7001170bb0` | `0xc0` | 0 | libwebp code | strings name the library |
| `0x7001170c70` | `0xc0` | 0 | libwebp code | strings name the library |
| `0x7001170d30` | `0xc0` | 0 | libwebp code | strings name the library |
| `0x7001170df0` | `0xc0` | 0 | libwebp code | strings name the library |
| `0x7001170eb0` | `0xc0` | 0 | libwebp code | strings name the library |
| `0x7001170f70` | `0xc0` | 0 | libwebp code | strings name the library |
| `0x7001171030` | `0xc0` | 0 | libwebp code | strings name the library |
| `0x70011710f0` | `0xc0` | 0 | libwebp code | strings name the library |
| `0x70011711b0` | `0xc0` | 0 | libwebp code | strings name the library |
| `0x7001171400` | `0xa0` | 1 | libwebp code | strings name the library |
| `0x70011714a0` | `0x250` | 4 | libwebp code | strings name the library |
| `0x70011716f0` | `0x120` | 2 | libwebp code | strings name the library |
| `0x7001171810` | `0xc0` | 3 | libwebp code | strings name the library |
| `0x70011718d0` | `0xa0` | 3 | libwebp code | strings name the library |
| `0x7001171970` | `0x190` | 3 | libwebp code | strings name the library |
| `0x7001171b00` | `0x140` | 1 | libwebp code | strings name the library |
| `0x7001171ff0` | `0x1d00` | 1 | libwebp code | strings name the library |
| `0x7001173e50` | `0x260` | 1 | libwebp code | strings name the library |
| `0x70011743b0` | `0x50` | 1 | libwebp code | strings name the library |
| `0x7001174400` | `0x80` | 2 | libwebp code | strings name the library |
| `0x7001174480` | `0x60` | 2 | libwebp code | strings name the library |
| `0x7001174600` | `0xc0` | 2 | libwebp code | strings name the library |
| `0x70011746c0` | `0x50` | 2 | libwebp code | strings name the library |
| `0x7001174710` | `0x760` | 3 | libwebp code | strings name the library |
| `0x7001174e70` | `0x2160` | 2 | libwebp code | strings name the library |
| `0x7001176fd0` | `0x2e0` | 1 | libwebp code | strings name the library |
| `0x70011772b0` | `0x1570` | 1 | libwebp code | strings name the library |
| `0x7001178820` | `0x2c0` | 1 | libwebp code | strings name the library |
| `0x7001178c10` | `0x1d0` | 1 | libwebp code | strings name the library |
| `0x7001178de0` | `0x90` | 1 | libwebp code | strings name the library |
| `0x7001178e70` | `0x1c0` | 1 | libwebp code | strings name the library |
| `0x70011794b0` | `0xda0` | 1 | libwebp code | strings name the library |
| `0x700117bd80` | `0xa50` | 1 | libwebp code | strings name the library |
| `0x700117e6d0` | `0x980` | 1 | libwebp code | strings name the library |

</details>
<details>
<summary><code>0x7001180000</code> to <code>0x70011bffff</code> · 148 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7001180b50` | `0x250` | 1 | uses "`n`lns&" | string in the body |
| `0x7001180da0` | `0x5d0` | 1 | libwebp code | strings name the library |
| `0x7001181910` | `0x620` | 1 | libwebp code | strings name the library |
| `0x7001181f30` | `0x60` | 1 | libwebp code | strings name the library |
| `0x7001182990` | `0x2f0` | 1 | libwebp code | strings name the library |
| `0x7001182ce0` | `0x1f0` | 0 | libwebp code | strings name the library |
| `0x7001182ed0` | `0x210` | 1 | libwebp code | strings name the library |
| `0x70011830e0` | `0xc0` | 0 | libwebp code | strings name the library |
| `0x70011834e0` | `0x4e0` | 1 | libwebp code | strings name the library |
| `0x70011874c0` | `0x1a0` | 0 | libwebp code | strings name the library |
| `0x7001187660` | `0x150` | 0 | libwebp code | strings name the library |
| `0x7001187820` | `0x1c0` | 0 | libwebp code | strings name the library |
| `0x7001187a50` | `0x5c0` | 1 | libwebp code | strings name the library |
| `0x7001188170` | `0x2f0` | 1 | libwebp code | strings name the library |
| `0x7001188460` | `0x1260` | 1 | uses "`ftPlayer`" | string in the body |
| `0x7001189a20` | `0xbf0` | 1 | libwebp code | strings name the library |
| `0x700118a8a0` | `0x3d0` | 2 | libwebp code | strings name the library |
| `0x700118afe0` | `0x8c0` | 1 | libwebp code | strings name the library |
| `0x700118bf80` | `0x1010` | 1 | libwebp code | strings name the library |
| `0x700118cf90` | `0x1b0` | 1 | libwebp code | strings name the library |
| `0x700118d140` | `0x100` | 2 | libwebp code | strings name the library |
| `0x700118d240` | `0x100` | 2 | libwebp code | strings name the library |
| `0x700118d340` | `0xa0` | 5 | libwebp code | strings name the library |
| `0x700118d3e0` | `0x1b0` | 6 | libwebp code | strings name the library |
| `0x700118d5d0` | `0x130` | 3 | libwebp code | strings name the library |
| `0x700118d700` | `0x120` | 4 | libwebp code | strings name the library |
| `0x700118d820` | `0x130` | 6 | libwebp code | strings name the library |
| `0x700118d9e0` | `0x1c0` | 5 | libwebp code | strings name the library |
| `0x700118dc20` | `0xe0` | 2 | libwebp code | strings name the library |
| `0x700118dd00` | `0x1c0` | 1 | libwebp code | strings name the library |
| `0x700118dec0` | `0xf0` | 5 | libwebp code | strings name the library |
| `0x700118dfb0` | `0xd0` | 2 | libwebp code | strings name the library |
| `0x700118e080` | `0x150` | 1 | libwebp code | strings name the library |
| `0x700118e290` | `0x140` | 2 | libwebp code | strings name the library |
| `0x700118e410` | `0x70` | 1 | libwebp code | strings name the library |
| `0x700118e4e0` | `0x1c0` | 5 | libwebp code | strings name the library |
| `0x700118e7a0` | `0xa0` | 4 | libwebp code | strings name the library |
| `0x700118e870` | `0xa0` | 1 | libwebp code | strings name the library |
| `0x700118ee30` | `0x2e0` | 1 | libwebp code | strings name the library |
| `0x700118f110` | `0x9c0` | 2 | libwebp code | strings name the library |
| `0x700118fad0` | `0x70` | 0 | libwebp code | strings name the library |
| `0x700118fbb0` | `0x60` | 1 | libwebp code | strings name the library |
| `0x700118fc20` | `0x110` | 1 | libwebp code | strings name the library |
| `0x700118fd30` | `0x6d0` | 1 | libwebp code | strings name the library |
| `0x7001190b10` | `0x6c0` | 1 | libwebp code | strings name the library |
| `0x7001191330` | `0xe0` | 2 | libwebp code | strings name the library |
| `0x70011915f0` | `0x60` | 0 | libwebp code | strings name the library |
| `0x7001191650` | `0x50` | 0 | libwebp code | strings name the library |
| `0x7001191740` | `0x40` | 0 | libwebp code | strings name the library |
| `0x7001191780` | `0x50` | 41 | libwebp code | strings name the library |
| `0x70011917d0` | `0x50` | 11 | libwebp code | strings name the library |
| `0x7001191840` | `0x130` | 2 | libwebp code | strings name the library |
| `0x7001191970` | `0x1b0` | 2 | libwebp code | strings name the library |
| `0x7001191d84` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x7001191d98` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x7001191e50` | `0x4f0` | 1 | uses "`UV_LIGHTMAP`" | string in the body |
| `0x7001192af0` | `0x20` | 1 | uses "`vector`" | string in the body |
| `0x70011932d4` | `0x1c` | 1 | uses "`vector`" | string in the body |
| `0x7001197460` | `0x118` | 7 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70011975b8` | `0x18` | 1 | uses "`vector`" | string in the body |
| `0x70011975fc` | `0xf4` | 2 | uses "`POSITION`" | string in the body |
| `0x700119919c` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x70011991b0` | `0x14` | 3 | uses "`vector`" | string in the body |
| `0x700119b314` | `0x2a4` | 1 | Bink video code | strings name the library |
| `0x700119b5b8` | `0x4ac` | 4 | uses "`CROSS/MOVIES/BACKGROUND/`" | string in the body |
| `0x700119bc10` | `0x8ac` | 1 | Bink video code | strings name the library |
| `0x700119c5d0` | `0x2a8` | 1 | uses "`PresLogoFly`" | string in the body |
| `0x700119c98c` | `0x54` | 1 | queries the Bink player state via `f_700119b314` and `f_7001c01220` | body read (batch 146) |
| `0x700119c9e0` | `0x74` | 5 | if the `+0x369` flag is set, walks the `+0x640` movie list | body read (batch 146) |
| `0x700119ca54` | `0x44` | 2 | releases the movie and decrements the `+0x369` reference count | body read (batch 146) |
| `0x700119cafc` | `0x18` | 3 | forwards playback flags to the Bink player `f_700119bc10` | body read (batch 146) |
| `0x700119cb24` | `0x10` | 9 | forwards to the movie patrol `f_700119b5b8` on the `+0x0` player | body read (batch 146) |
| `0x700119cca4` | `0x188` | 1 | builds the movie path from `FileInterface`::s_pWorkingDirectory and opens it | body read (batch 146) |
| `0x700119d3f0` | `0x180` | 1 | uses "`$(PLATFORM)/LoadingScreenBackgrounds/sce_presents`" | string in the body |
| `0x700119d8c0` | `0x90` | 2 | uses "`CameraBase`" | string in the body |
| `0x700119d9e8` | `0xfc` | 53 | registers a class in `FluxClassBroker` and copies its name | body read (batch 147) |
| `0x70011a01b8` | `0x148` | 1 | computes exp/log falloff from point at `+0x140` | body read (batch 147) |
| `0x70011a17b0` | `0x640` | 1 | sorts array with qsort using comparator `0x70011a16ac` | body read (batch 147) |
| `0x70011a2180` | `0x120` | 0 | registers Method_Broadcaster subscriber and links via `0x70011a24a4` | body read (batch 147) |
| `0x70011a22a0` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011a277c` | `0x90` | 0 | uses "`CameraBase`" | string in the body |
| `0x70011a280c` | `0xf4` | 0 | uses "`CameraBase`" | string in the body |
| `0x70011a2b30` | `0x120` | 2 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70011a2c50` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70011a2f70` | `0x294` | 1 | uses "`Null`" | string in the body |
| `0x70011a3204` | `0x108` | 1 | uses "`PathTraceDebug`" | string in the body |
| `0x70011a3abc` | `0x2b4` | 1 | uses "`LightingSystems`" | string in the body |
| `0x70011a3d70` | `0x18c` | 1 | uses "`DeferredRenderObject`" | string in the body |
| `0x70011a3fc0` | `0x11c` | 1 | loads `FluxNodeArchive` at `+0x4f0` and builds sub-scene | body read (batch 147) |
| `0x70011a40dc` | `0x1c4` | 1 | runs Method_Update and stores the result handle | body read (batch 147) |
| `0x70011a42b0` | `0x10c` | 2 | attaches a `FluxGroup` node to the scene | body read (batch 147) |
| `0x70011a43bc` | `0x108` | 2 | uses "`<empty>`" | string in the body |
| `0x70011a5160` | `0x1c4` | 1 | invokes Method_RenderDeferred and records the handle | body read (batch 147) |
| `0x70011a5324` | `0x60` | 0 | runs Method_RenderTool over the list at `+0x590` | body read (batch 147) |
| `0x70011a5384` | `0x3c0` | 8 | uses "`MRTGBuffers`" | string in the body |
| `0x70011a5744` | `0x6c` | 0 | broadcasts to subscribers at `+0x7d0` and `+0x800` | body read (batch 147) |
| `0x70011a57b0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011a59c0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011a5bd0` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011a6120` | `0x90` | 0 | uses "`DeferredRenderObject`" | string in the body |
| `0x70011a61b0` | `0xf4` | 0 | uses "`DeferredRenderObject`" | string in the body |
| `0x70011a64d0` | `0x1b8` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70011a6688` | `0x208` | 9 | resolves a `FluxHandle` and disposes node at `+0x7d8` | body read (batch 147) |
| `0x70011a69e0` | `0x230` | 1 | computes a powf curve stored at `+0xa00` | body read (batch 147) |
| `0x70011a6c10` | `0x1c0` | 1 | uses "`$(SHADERS)/bank_standard/DOF`" | string in the body |
| `0x70011a6dd0` | `0x60` | 1 | resets the depth-of-field block at `+0x910` | body read (batch 147) |
| `0x70011a6e30` | `0x2e0` | 2 | uses "`Linear Depth Buffer`" | string in the body |
| `0x70011a73d0` | `0x1500` | 3 | uses "`Composite`" | string in the body |
| `0x70011a98e0` | `0xcc` | 1 | indexes a `0x70`-byte record array and compares strings | body read (batch 147) |
| `0x70011a9c20` | `0x234` | 6 | grows a vector: allocates new storage and copies elements | body read (batch 147) |
| `0x70011a9e54` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x70011aa154` | `0x238` | 1 | uses "`roundPlane_FOD`" | string in the body |
| `0x70011aa4c0` | `0x228` | 1 | uses "`$(SHADERS)/bank_standard/skyrender`" | string in the body |
| `0x70011aa6e8` | `0x2f0` | 1 | uses "`$(PLATFORM)/lighting/SKY_TRANSMITTANCE`" | string in the body |
| `0x70011aa9d8` | `0xec` | 1 | uses "`$(PLATFORM)/GroundPlane/`" | string in the body |
| `0x70011aaac4` | `0xc0` | 1 | builds a string: strlen then allocate and memmove | body read (batch 147) |
| `0x70011ab634` | `0x3a8` | 1 | uses "`Camera`" | string in the body |
| `0x70011abd14` | `0x5c` | 0 | broadcasts Method_Broadcaster over list at `+0x848` | body read (batch 147) |
| `0x70011abd70` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011ac098` | `0x90` | 0 | uses "`DynaSky`" | string in the body |
| `0x70011ac128` | `0xf4` | 0 | uses "`DynaSky`" | string in the body |
| `0x70011ac440` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70011ad3d8` | `0x3a4` | 1 | uses "`ElementRendererRTTForCompression`" | string in the body |
| `0x70011ad77c` | `0x164` | 1 | texture compress: checks format byte at `+0xf4` and dispatches | body read (batch 147) |
| `0x70011ada68` | `0x40` | 3 | allocates `0x1af` bytes and memcpys block at `+0x2708` | body read (batch 147) |
| `0x70011add3c` | `0x660` | 3 | uses "`ElementRendererBG`" | string in the body |
| `0x70011b0224` | `0x230` | 4 | uses "`UISpriteGradient`" | string in the body |
| `0x70011b0454` | `0x1d0` | 4 | uses "`UISpriteGradient`" | string in the body |
| `0x70011b1c90` | `0x750` | 1 | Bink video code | strings name the library |
| `0x70011b23e0` | `0x1e8` | 1 | allocates graphics memory from the pool for `+0xd18` owner | body read (batch 147) |
| `0x70011b25c8` | `0x1e8` | 1 | allocates graphics memory from the pool for `+0xd18` owner | body read (batch 147) |
| `0x70011b27b0` | `0x110` | 2 | creates the `ElementRendererMain3D` renderer hanging off `+0xd98` | body read (batch 147) |
| `0x70011b2dec` | `0x364` | 1 | uses "`ElementRendererMain3D`" | string in the body |
| `0x70011b3154` | `0x324` | 3 | computes a powf curve and stores pair at `+0x20` | body read (batch 147) |
| `0x70011b384c` | `0x230` | 2 | uses "`UISpriteGradient`" | string in the body |
| `0x70011b3a7c` | `0x200` | 2 | uses "`UISpriteGradient`" | string in the body |
| `0x70011b4390` | `0xc00` | 1 | uses `"cube_bottom"` | string in the body |
| `0x70011b4f90` | `0x70` | 1 | parses a number: strspn then atoi, stores position | body read (batch 147) |
| `0x70011b5000` | `0x19d0` | 1 | uses "Both `d` and `Tr` parameters defined for "" | string in the body |
| `0x70011b6d90` | `0x1b8` | 2 | reads a token from an istream then clears +0 | body read (batch 147) |
| `0x70011b6f48` | `0x94` | 1 | assigns a string: allocates when long, else copies inline | body read (batch 147) |
| `0x70011b6fdc` | `0x130` | 2 | string copy constructor: allocates and memmoves contents | body read (batch 147) |
| `0x70011b7400` | `0x84` | 0 | destructor: rebinds istream vtable bases then frees | body read (batch 147) |
| `0x70011b7484` | `0x20c` | 0 | uses "`Material stream in error state.` " | string in the body |
| `0x70011b7690` | `0x4160` | 1 | uses "Failed parse `l' line(e.g. zero value for vertex index. line " | string in the body |
| `0x70011bb7f0` | `0x1a0` | 1 | parses a table row with atoi and strcspn into vectors | body read (batch 147) |
| `0x70011bb990` | `0x3410` | 1 | uses "`Face with invalid vertex index found.` " | string in the body |
| `0x70011beda0` | `0x250` | 1 | constructs a temporary string and appends entries | body read (batch 147) |

</details>
<details>
<summary><code>0x70011c0000</code> to <code>0x70011fffff</code> · 209 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70011c0250` | `0x150` | 3 | compares a string key with strlen and memcmp | body read (batch 147) |
| `0x70011c03a0` | `0x340` | 1 | copies a mesh block into a new vector allocation | body read (batch 147) |
| `0x70011c06e0` | `0x130` | 1 | resizes a vector: computes element count and reallocates | body read (batch 147) |
| `0x70011c0810` | `0x1cc0` | 1 | uses `"/allEyeLashes/allEyeLashesShape"` | string in the body |
| `0x70011c65d0` | `0x1f4` | 1 | uses "`FaceScan_%s`" | string in the body |
| `0x70011c69e0` | `0xf4` | 2 | disables recording and builds `POSITION`/`NORMAL` attribute lists | body read (batch 147) |
| `0x70011c71d0` | `0x2244` | 1 | uses `"/allEyeLashes/allEyeLashesShape"` | string in the body |
| `0x70011c9420` | `0x3d8` | 3 | parses a floating-point literal using pow and ldexp | body read (batch 147) |
| `0x70011c9870` | `0x8c` | 0 | destroys an istream: rebinds ios vtable then frees | body read (batch 147) |
| `0x70011c98fc` | `0x8c` | 0 | destroys the istream/streambuf pair then frees | body read (batch 147) |
| `0x70011c9988` | `0x94` | 0 | destroys an istream using the `-0x18` vtable offset | body read (batch 147) |
| `0x70011c9a1c` | `0x14` | 5 | uses "`vector`" | string in the body |
| `0x70011c9a30` | `0x21c` | 2 | grows a vector of `0x18`-byte elements, allocating and copying | body read (batch 147) |
| `0x70011c9c4c` | `0x184` | 4 | assigns a string/vector: allocates and copies the range | body read (batch 147) |
| `0x70011c9e84` | `0x14c` | 1 | grows a 4-byte element vector with memcpy/memmove | body read (batch 147) |
| `0x70011c9fd0` | `0x370` | 2 | rebuilds storage and moves strings into a vector | body read (batch 147) |
| `0x70011ca3ec` | `0x14` | 3 | uses "`vector`" | string in the body |
| `0x70011ca67c` | `0x14` | 3 | uses "`vector`" | string in the body |
| `0x70011ca690` | `0x180` | 2 | compares two key blobs with memcmp, allocates on mismatch | body read (batch 147) |
| `0x70011cbfa4` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x70011cc804` | `0x1c` | 2 | uses "`vector`" | string in the body |
| `0x70011cc9e8` | `0x18` | 1 | uses "`vector`" | string in the body |
| `0x70011ccbdc` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x70011ccdcc` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x70011ccfc4` | `0x1c` | 1 | uses "`vector`" | string in the body |
| `0x70011cd5e0` | `0x20` | 2 | uses "`vector`" | string in the body |
| `0x70011cdb30` | `0x20` | 3 | uses "`vector`" | string in the body |
| `0x70011cdc28` | `0x18` | 2 | uses "`vector`" | string in the body |
| `0x70011ce104` | `0x1c` | 1 | uses "`vector`" | string in the body |
| `0x70011ce3a8` | `0x14` | 30 | uses "`vector`" | string in the body |
| `0x70011ce3bc` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x70011ce3d0` | `0x20` | 15 | uses "`vector`" | string in the body |
| `0x70011ce678` | `0x18` | 1 | uses "`vector`" | string in the body |
| `0x70011cffb8` | `0x18` | 1 | uses "`vector`" | string in the body |
| `0x70011d09b4` | `0x1c` | 2 | uses "`vector`" | string in the body |
| `0x70011d3590` | `0x20` | 1 | uses "`vector`" | string in the body |
| `0x70011d4bb0` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x70011d4bc4` | `0x1c` | 3 | uses "`vector`" | string in the body |
| `0x70011d4be0` | `0x3b4` | 5 | parses float from text: regex match then `std::stof` | body read (batch 148) |
| `0x70011d4f94` | `0x1c` | 2 | uses "`vector`" | string in the body |
| `0x70011d51a8` | `0x14` | 3 | uses "`vector`" | string in the body |
| `0x70011d51bc` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x70011d5ad0` | `0x23c` | 1 | uses "`Position`" | string in the body |
| `0x70011d5d0c` | `0x4c` | 1 | constructs `std::istream` base with vtable at `+0x70` | body read (batch 148) |
| `0x70011d5d58` | `0x54` | 0 | destroys istream subobject then frees this | body read (batch 148) |
| `0x70011d5dac` | `0x58` | 0 | constructs istream subobject at adjusted base `+0x70` | body read (batch 148) |
| `0x70011d5e04` | `0x60` | 0 | destroys istream subobject at adjusted base then frees | body read (batch 148) |
| `0x70011d5e64` | `0x2c` | 0 | destroys streambuf subobject and frees object | body read (batch 148) |
| `0x70011d752c` | `0x258` | 1 | uses "`$(SHADERS)/Bank_Standard/CompositeEffects`" | string in the body |
| `0x70011d7784` | `0x13c` | 1 | uses "TextureCopyWithMipLODGaussianComputeCUBE" | string in the body |
| `0x70011d7ec0` | `0xb70` | 2 | uses "`Lanczos6Texture`" | string in the body |
| `0x70011d8b30` | `0xdc` | 3 | logs kick-hang diagnostic with thread-local state | body read (batch 148) |
| `0x70011d9048` | `0x14c` | 1 | allocates graphics memory via pool at `+0x918` | body read (batch 148) |
| `0x70011d91b4` | `0x50c` | 1 | uses "`%d%s`" | string in the body |
| `0x70011d9f74` | `0xfc` | 1 | formats `%d`%s key, increments counter at `+0x20` | body read (batch 148) |
| `0x70011db424` | `0x1cc` | 2 | constructs Flux broker, memsets `0x1e0` bytes at `+0x308` | body read (batch 148) |
| `0x70011dc334` | `0x18c` | 5 | allocates IDL node, logs index via `f_70012d9690` | body read (batch 148) |
| `0x70011dc4c0` | `0x198` | 8 | deletes IDL node, updates free list at `+0xe08` | body read (batch 148) |
| `0x70011dc658` | `0x32c` | 1 | uses "`Dynamic Environment`" | string in the body |
| `0x70011dcb90` | `0x210` | 1 | skips graphics allocation for entries, logs each skip | body read (batch 148) |
| `0x70011dcda0` | `0x3d0` | 3 | uses "`Skipping %s->AllocateGraphics()` " | string in the body |
| `0x70011dd1b8` | `0x90` | 0 | uses "`Lighting::BaseNode`" | string in the body |
| `0x70011dd248` | `0xf4` | 0 | uses "`Lighting::BaseNode`" | string in the body |
| `0x70011dd55c` | `0x44` | 1 | dispatches broadcaster method using table at `+0xdd0` | body read (batch 148) |
| `0x70011dd5a0` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011dd8c8` | `0x90` | 0 | uses "`Lighting::TextureNode`" | string in the body |
| `0x70011dd958` | `0xf4` | 0 | uses "`Lighting::TextureNode`" | string in the body |
| `0x70011ddc6c` | `0xd4` | 1 | invokes broadcaster method through table at `+0x2c8` | body read (batch 148) |
| `0x70011ddd40` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011de0ac` | `0x90` | 0 | uses "`Lighting::Environment`" | string in the body |
| `0x70011de13c` | `0xf4` | 0 | uses "`Lighting::Environment`" | string in the body |
| `0x70011de45c` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x70011de470` | `0x1c0` | 2 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70011deb20` | `0x1b0` | 1 | uses "`Retail_FragmentMain`" | string in the body |
| `0x70011decd0` | `0x184` | 1 | uses "`$(SHADERS)/bank_standard/DFLS_DefaultShader`" | string in the body |
| `0x70011df170` | `0x90` | 1 | uses "`DFLS_Default`" | string in the body |
| `0x70011df298` | `0x48` | 2 | creates `0x98`-byte shader object for DFLS_DefaultShader | body read (batch 148) |
| `0x70011df520` | `0xf0` | 0 | invokes broadcaster methods through table at `+0x390` | body read (batch 148) |
| `0x70011df610` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011df820` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011dfd0c` | `0x90` | 0 | uses "`DFLS_Default`" | string in the body |
| `0x70011dfd9c` | `0xf4` | 0 | uses "`DFLS_Default`" | string in the body |
| `0x70011e00c0` | `0x1b8` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70011e1b18` | `0x168` | 1 | uses "`Null`" | string in the body |
| `0x70011e1db8` | `0x298` | 1 | uses "`<empty>`" | string in the body |
| `0x70011e2050` | `0x90` | 2 | uses "`Method_Light`" | string in the body |
| `0x70011e21a0` | `0x710` | 1 | uses "`AutoAdjustIntensity`" | string in the body |
| `0x70011e28b0` | `0x90` | 9 | uses "`LightRig`" | string in the body |
| `0x70011e2940` | `0x90` | 1 | uses "`InstancedLightGroup`" | string in the body |
| `0x70011e2a68` | `0x48` | 1 | constructs Flux broker, initialises handle at `+0xb0` | body read (batch 148) |
| `0x70011e3040` | `0x244` | 0 | recursive group walk calling Method_RecurseGroup | body read (batch 148) |
| `0x70011e3284` | `0x84` | 0 | dispatches Method_Light for object at `+0xb0` | body read (batch 148) |
| `0x70011e35ec` | `0x148` | 2 | uses "`Method_Light`" | string in the body |
| `0x70011e3740` | `0x90` | 6 | uses "`Light`" | string in the body |
| `0x70011e37d0` | `0x1e0` | 1 | constructs Texture-brokered object, reads flag at `+0x24` | body read (batch 148) |
| `0x70011e4d10` | `0x18c0` | 0 | uses "RayTrace shadows" | string in the body |
| `0x70011e6c04` | `0xc6c` | 0 | uses "`DirectionalLight`" | string in the body |
| `0x70011e7870` | `0x21c` | 3 | nlohmann JSON code | strings name the library |
| `0x70011e7f00` | `0x3a8` | 0 | dispatches broadcaster methods through table at `+0xe28` | body read (batch 148) |
| `0x70011e8340` | `0x260` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011e85a0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011e87b0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011e89c0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011e8bd0` | `0xc8c` | 2 | uses "`/dev/urandom`" | string in the body |
| `0x70011e985c` | `0xb8` | 1 | uses "`Light`" | string in the body |
| `0x70011e9914` | `0x11c` | 3 | uses "`Light`" | string in the body |
| `0x70011e9a30` | `0x494` | 2 | uses "`No Lights pointed at target!!`" | string in the body |
| `0x70011e9ec4` | `0x37c` | 9 | uses "`$(PLATFORM)/stadiums/common/FlareNSW`" | string in the body |
| `0x70011eaa14` | `0x168` | 2 | loads stadium `FlareNSW` assets listed at `+0xf68` | body read (batch 148) |
| `0x70011eac20` | `0x514` | 0 | uses "`%.0f`" | string in the body |
| `0x70011eb184` | `0x25c` | 9 | uses "`Light Rig noticed change rebuilding`" | string in the body |
| `0x70011eb3e0` | `0x120c` | 1 | uses "`<empty>`" | string in the body |
| `0x70011ec5ec` | `0x234` | 3 | uses "`<empty>`" | string in the body |
| `0x70011ec948` | `0x1cc` | 7 | rebuilds light rig on change, logs via `f_70011eb184` | body read (batch 148) |
| `0x70011ecba0` | `0x8d0` | 0 | uses "`LightRigCombinedShapeAreaLightGlow`" | string in the body |
| `0x70011ed688` | `0xd8` | 1 | serialises object to JSON with nlohmann calls | body read (batch 148) |
| `0x70011ed760` | `0x280` | 2 | nlohmann JSON code | strings name the library |
| `0x70011eda50` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011edc60` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011ede70` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011ee3c0` | `0x90` | 0 | uses "`LightBucketer`" | string in the body |
| `0x70011ee450` | `0xf4` | 0 | uses "`LightBucketer`" | string in the body |
| `0x70011ee76c` | `0x144` | 1 | registers four Method_Broadcaster members into table at `+0x5b8` | body read (batch 149) |
| `0x70011ee8b0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011eeac0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011eecd0` | `0x260` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011eef30` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011ef46c` | `0x90` | 0 | uses "`Method_Light`" | string in the body |
| `0x70011ef6d0` | `0x90` | 0 | uses "`InstancedLightGroup`" | string in the body |
| `0x70011ef760` | `0xf4` | 0 | uses "`InstancedLightGroup`" | string in the body |
| `0x70011efc1c` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x70011efdb0` | `0x3e0` | 1 | rebuilds hash table: `__next_prime` sizing then rehash | body read (batch 149) |
| `0x70011f061c` | `0x90` | 0 | uses "`Light`" | string in the body |
| `0x70011f06ac` | `0xf4` | 0 | uses "`Light`" | string in the body |
| `0x70011f09cc` | `0x324` | 1 | uses "`Lights`" | string in the body |
| `0x70011f0cf0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011f0f00` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011f1110` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011f1320` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011f1530` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011f1740` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011f1950` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011f1b60` | `0x308` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011f1ea8` | `0x70` | 0 | slot-6 factory: new `0x3f0`-byte `FlareNSW` object | body read (batch 149) |
| `0x70011f2b4c` | `0x90` | 0 | uses "`LightRig`" | string in the body |
| `0x70011f2bdc` | `0xf4` | 0 | uses "`LightRig`" | string in the body |
| `0x70011f2f00` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70011f30c0` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70011f3280` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70011f3570` | `0x1c0` | 12 | nlohmann JSON code | strings name the library |
| `0x70011f3730` | `0x170` | 12 | serialises the object to JSON and stores at `+0xd08` | body read (batch 149) |
| `0x70011f38a0` | `0xe0` | 1 | nlohmann JSON code | strings name the library |
| `0x70011f3980` | `0x1b8` | 2 | nlohmann JSON code | strings name the library |
| `0x70011f3d70` | `0xac` | 0 | uses "`Light`" | string in the body |
| `0x70011f3e7c` | `0x90` | 0 | uses "`Method_Light`" | string in the body |
| `0x70011f42f8` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x70011f4510` | `0x1b8` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70011f46c8` | `0x198` | 1 | uses "`$(SHADERS)/bank_standard/DFLS_PrototypeShader`" | string in the body |
| `0x70011f48e4` | `0x5bc` | 1 | uses "`ps_RetailGame_WithSS_ScSh`" | string in the body |
| `0x70011f4ea0` | `0x90` | 1 | uses "`DFLS_Prototype`" | string in the body |
| `0x70011f4fc8` | `0x48` | 2 | creates a `0x88`-byte shader object via `FluxClassBroker` | body read (batch 149) |
| `0x70011f5120` | 0x8 | 0 | tail `f_70011f48e4` with pointer at `+0x8` (pixel shader) | body read (batch 149) |
| `0x70011f52d8` | `0x128` | 0 | registers four Method_Broadcaster members at `+0xf98` | body read (batch 149) |
| `0x70011f5400` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011f5610` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011f5820` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011f5a30` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011f6144` | `0x90` | 0 | uses "`DFLS_Prototype`" | string in the body |
| `0x70011f61d4` | `0xf4` | 0 | uses "`DFLS_Prototype`" | string in the body |
| `0x70011f64f0` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70011f69a0` | `0x170` | 1 | uses "`$(PLATFORM)/LOADINGSCREENBACKGROUNDS/LOADINGBALL`" | string in the body |
| `0x70011f6b10` | `0x1a0` | 1 | queues a deferredSimple loading-screen pass with ST32 fields | body read (batch 149) |
| `0x70011f6cb0` | `0x390` | 6 | render-state submit: checks `+0xcd8` then g_pRenderState path | body read (batch 149) |
| `0x70011f7380` | `0x100` | 1 | shader-bank loader walking `0x18`-byte entries, advances `+0x10` | body read (batch 149) |
| `0x70011f7480` | `0x3d0` | 1 | uses "`NSW/Shaders/%s/%s.fxbnvn`" | string in the body |
| `0x70011f7850` | `0x2b0` | 2 | uses "`Loading shader %s` " | string in the body |
| `0x70011f7fd8` | `0x38` | 1 | uses "`Model IndexBuffer`" | string in the body |
| `0x70011f8010` | `0x20` | 15 | uses "`<empty>`" | string in the body |
| `0x70011f8074` | `0x2c` | 1 | uses "`Null`" | string in the body |
| `0x70011f8600` | `0x940` | 3 | uses "`<empty>`" | string in the body |
| `0x70011fa890` | `0x184` | 1 | uses "`Compiler: Don't strip out class %s please!` " | string in the body |
| `0x70011faab0` | `0x90` | 1 | uses "`CardSweep`" | string in the body |
| `0x70011fb2f0` | `0x1f0` | 1 | uses "`CardSweepPtxWear`" | string in the body |
| `0x70011fb7f0` | `0x718` | 0 | uses "`<empty>`" | string in the body |
| `0x70011fbf08` | `0x114` | 1 | uses "`CardSweepHelper`" | string in the body |
| `0x70011fc030` | `0x90` | 0 | uses "`CardSweepHelper`" | string in the body |
| `0x70011fc0c0` | `0xf4` | 0 | uses "`CardSweepHelper`" | string in the body |
| `0x70011fc3dc` | `0x1b4` | 1 | registers two Method_Broadcaster members at `+0x230` | body read (batch 149) |
| `0x70011fc590` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011fc7a0` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70011fc9e4` | `0x70` | 0 | slot-6 factory: new `0x150`-byte `CardSweepPtxWear` object | body read (batch 149) |
| `0x70011fcc8c` | `0x90` | 0 | uses "`CardSweep`" | string in the body |
| `0x70011fcd1c` | `0xf4` | 0 | uses "`CardSweep`" | string in the body |
| `0x70011fd040` | `0x1b8` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70011fd1f8` | `0x18` | 1 | uses "`vector`" | string in the body |
| `0x70011fd210` | `0x280` | 0 | uses "`BuildingCardSweeps`" | string in the body |
| `0x70011fd490` | `0x90` | 1 | uses "`PrimShapesModel`" | string in the body |
| `0x70011fd5b8` | `0xf8` | 1 | uses "`Associated Objects`" | string in the body |
| `0x70011fd7ec` | `0x3a4` | 1 | uses "`AssociatedObjects`" | string in the body |
| `0x70011fdb90` | `0xe8` | 2 | loads a .tex asset, binds at `+0x78`, keeps handle `+0x98` | body read (batch 149) |
| `0x70011fdc80` | `0xa0c` | 0 | uses "`GroundPlane`" | string in the body |
| `0x70011fed28` | `0x48` | 1 | registers a `FluxClassBroker` instance and zeroes members | body read (batch 149) |
| `0x70011ff070` | `0x260` | 1 | reloads from JSON, loads .tex, calls `f_70011ff2d0` | body read (batch 149) |
| `0x70011ff2d0` | `0x1b0` | 1 | binds a Texture value into `+0x88`, then `f_70012084c0` | body read (batch 149) |
| `0x70011ff480` | `0xd0` | 0 | iterates a pointer range, destroying entries via `f_70012fdd20` | body read (batch 149) |
| `0x70011ff5ec` | `0x124` | 1 | registers a class plus three sub-objects; inits maps | body read (batch 149) |
| `0x70011ff710` | `0x250` | 1 | copies a struct containing three hash maps | body read (batch 149) |
| `0x70011ffcac` | `0x17c` | 1 | writes object fields as JSON at `+0x18`/`+0x8` | body read (batch 149) |
| `0x70011ffe28` | `0x1f8` | 2 | lazily builds a string from `+0xc80` table under a guard | body read (batch 149) |

</details>
<details>
<summary><code>0x7001200000</code> to <code>0x700123ffff</code> · 258 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7001200020` | `0x420` | 0 | uses "`.lua`" | string in the body |
| `0x7001200440` | `0x184` | 0 | per-frame update over `+0x28` children using s_fDeltaTime | body read (batch 149) |
| `0x70012005c4` | `0x464` | 1 | uses "`s_fDeltaTime`" | string in the body |
| `0x7001200d10` | `0x370` | 0 | uses "`GroundPlane`" | string in the body |
| `0x7001201080` | `0x310` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001201390` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70012015a0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70012017b0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70012019c0` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001201c04` | `0x70` | 0 | slot-6 factory: new `0x170`-byte `AssociatedObjects` instance | body read (batch 149) |
| `0x700120256c` | `0x90` | 0 | uses "`PrimShapesModel`" | string in the body |
| `0x70012025fc` | `0xf4` | 0 | uses "`PrimShapesModel`" | string in the body |
| `0x700120291c` | `0x154` | 1 | registers three Method_Broadcaster members at `+0x520` | body read (batch 149) |
| `0x7001202a70` | `0x310` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001202d80` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001202f90` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001203914` | `0x90` | 0 | uses "`DebugTextureBank`" | string in the body |
| `0x70012039a4` | `0xf4` | 0 | uses "`DebugTextureBank`" | string in the body |
| `0x7001203cbc` | `0x1f4` | 1 | registers four Method_Broadcaster members at `+0x6a0` | body read (batch 149) |
| `0x7001203eb0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70012040c0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70012042d0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70012044e0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70012046f0` | `0x308` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70012053a0` | `0x90` | 0 | uses "`FluxScript`" | string in the body |
| `0x7001205430` | `0xf4` | 0 | uses "`FluxScript`" | string in the body |
| `0x7001205750` | `0x150` | 1 | copy-constructs a hash map: `__next_prime` then `f_70012059f0` | body read (batch 149) |
| `0x70012058a0` | `0x150` | 1 | copy-constructs a second hash map | body read (batch 149) |
| `0x70012059f0` | `0x260` | 3 | allocates the bucket array, throws bad_array_new_length when misaligned | body read (batch 149) |
| `0x7001205c50` | `0x4d0` | 2 | rehashes: memcmp keys, memmove nodes, grows via `__next_prime` | body read (batch 149) |
| `0x7001206120` | `0x260` | 4 | allocates the second map's bucket array | body read (batch 149) |
| `0x7001206380` | `0x458` | 2 | rehashes the second map via memcmp and `f_70012067d8` | body read (batch 149) |
| `0x70012067d8` | `0x138` | 2 | copies a string-keyed node: new plus memmove | body read (batch 149) |
| `0x7001206910` | `0x12c` | 1 | allocates and copies a vector of nodes, checks length | body read (batch 149) |
| `0x7001206a3c` | `0x14` | 3 | uses "`vector`" | string in the body |
| `0x7001206a50` | `0x1c0` | 2 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x7001206c10` | `0x1f0` | 3 | nlohmann JSON code | strings name the library |
| `0x7001206e00` | `0x180` | 4 | serialises members to JSON, throws with file and line | body read (batch 149) |
| `0x7001206f80` | `0x1c0` | 4 | nlohmann JSON code | strings name the library |
| `0x7001207140` | `0x170` | 4 | reads JSON fields into the object at `+0xd98` | body read (batch 149) |
| `0x70012072b0` | `0xe0` | 1 | nlohmann JSON code | strings name the library |
| `0x7001207390` | `0x1b8` | 2 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70012075a0` | `0x240` | 1 | nlohmann JSON code | strings name the library |
| `0x70012077e0` | `0x1f0` | 1 | builds a JSON array of members for serialisation | body read (batch 149) |
| `0x7001207c20` | `0x234` | 1 | string-key lookup walking the map with strcmp | body read (batch 149) |
| `0x7001207e54` | `0x16c` | 1 | creates a `0x48`-byte string-keyed node with strlen/memmove | body read (batch 149) |
| `0x7001207fc0` | `0x404` | 1 | compares keys with memcmp and descends the map | body read (batch 149) |
| `0x70012083c4` | `0xfc` | 1 | nlohmann JSON code | strings name the library |
| `0x70012084c0` | `0x13c` | 1 | grows an 8-byte-element vector, reallocating and freeing old | body read (batch 149) |
| `0x70012085fc` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x7001208610` | `0x1c0` | 2 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70012087d0` | `0x390` | 0 | uses "`SimpleController`" | string in the body |
| `0x7001209360` | `0x1360` | 1 | uses "Optional Description for tool-tips" | string in the body |
| `0x700120d980` | `0x90` | 1 | uses "`RenderstateObject`" | string in the body |
| `0x700120da10` | `0x80` | 1 | uses "`Line width is %d` " | string in the body |
| `0x700120dbf4` | `0xd0` | 1 | uses "`PushBucket`" | string in the body |
| `0x700120e044` | `0x1bc` | 0 | uses "`PushRenderState`" | string in the body |
| `0x700120e200` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x700120e410` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x700120e620` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x700120e830` | `0x308` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x700120eb78` | `0x70` | 0 | type switch: constructs the `0x38`-byte line-width command or frees it | body read (batch 150) |
| `0x700120f3cc` | `0x90` | 0 | uses "`RenderstateObject`" | string in the body |
| `0x700120f45c` | `0xf4` | 0 | uses "`RenderstateObject`" | string in the body |
| `0x700120f780` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x700120fa70` | `0x90` | 1 | uses "`StochasticTextureObject`" | string in the body |
| `0x700120fb00` | `0x194` | 1 | uses "`UVTransform`" | string in the body |
| `0x700120fc94` | `0x14c` | 1 | uses "`<empty>`" | string in the body |
| `0x70012100d4` | `0x10c` | 2 | releases `+0x10`/`+0x18` then loads a .tex texture via `f_70012f73a0` | body read (batch 150) |
| `0x70012101e0` | `0xa5c` | 0 | uses `".jpeg"` | string in the body |
| `0x7001210c40` | `0x134` | 0 | graphics submit path gated by flag `+0x48`, waits with 'hang in kick' | body read (batch 150) |
| `0x7001210d78` | `0x2e8` | 0 | uses "`Work`" | string in the body |
| `0x7001211060` | `0x310` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001211370` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001211580` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001211790` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70012119d4` | `0x70` | 0 | type switch: creates the `0xe0`-byte '<empty>' text item or frees it | body read (batch 150) |
| `0x7001212228` | `0x90` | 0 | uses "`StochasticTextureObject`" | string in the body |
| `0x70012122b8` | `0xf4` | 0 | uses "`StochasticTextureObject`" | string in the body |
| `0x70012125d0` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70012128c0` | `0x90` | 1 | uses "`TextureBuilder`" | string in the body |
| `0x7001212950` | `0xd4` | 1 | constructs the ps5/`Gen5FieldTextures` object and zeroes its fields | body read (batch 150) |
| `0x7001212a24` | `0x19c` | 1 | uses "`ps5/Gen5FieldTextures`" | string in the body |
| `0x7001212dc4` | `0x258` | 0 | uses "`Param_LFODepth`" | string in the body |
| `0x700121301c` | `0xd0` | 0 | uses "`UVTransform`" | string in the body |
| `0x70012130ec` | `0x3a0` | 0 | uses "`Reload Input Textures`" | string in the body |
| `0x700121348c` | `0x2c4` | 0 | uses "`FourWayNormalMapBuilder`" | string in the body |
| `0x7001213754` | `0x64` | 1 | constructs the `G5ScreenBloom` post-effect object | body read (batch 150) |
| `0x70012137b8` | `0xa8` | 2 | uses "`G5ScreenBloom`" | string in the body |
| `0x70012139f0` | `0x340` | 0 | uses "`ScaleDivider`" | string in the body |
| `0x7001213d34` | `0xb4` | 0 | clears flag `+0x14`, binds `LightRig` and Camera from `+0x18` | body read (batch 150) |
| `0x7001213f5c` | `0x1b4` | 0 | uses "`Build`" | string in the body |
| `0x7001214110` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001214320` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001214530` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001214740` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001214984` | `0x70` | 0 | type switch: creates the `0x180`-byte Gen5 field-textures object or destroys it | body read (batch 150) |
| `0x7001214e54` | `0x90` | 0 | uses "`TextureBuilder`" | string in the body |
| `0x7001214ee4` | `0xf4` | 0 | uses "`TextureBuilder`" | string in the body |
| `0x70012151fc` | `0x1e4` | 1 | uses "`ScaleDivider`" | string in the body |
| `0x70012153e0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70012155f0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001215800` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001215a10` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001215c54` | `0x70` | 0 | type switch: creates the `0xc8`-byte `G5ScreenBloom` or frees it | body read (batch 150) |
| `0x7001216124` | `0x90` | 0 | uses "`G5ScreenBloom`" | string in the body |
| `0x70012161b4` | `0xf4` | 0 | uses "`G5ScreenBloom`" | string in the body |
| `0x70012164d0` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x7001216690` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x7001216aa0` | `0x90` | 1 | uses "`FluxLocator`" | string in the body |
| `0x7001216cbc` | `0x218` | 0 | compares type id from `+0x678`, logs 'no `FluxAttributeConversion`' on mismatch | body read (batch 150) |
| `0x7001217178` | `0x188` | 0 | enumerates Method_Broadcaster members from `+0xe0` via `f_70005f98f4` | body read (batch 150) |
| `0x7001217300` | `0x310` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001217610` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001217820` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001217f54` | `0x2c` | 0 | JSON writer: picks `f_700061bf60` or `f_700061bda0` for the value | body read (batch 150) |
| `0x70012181b8` | `0x90` | 0 | uses "`FluxLocator`" | string in the body |
| `0x7001218248` | `0xf4` | 0 | uses "`FluxLocator`" | string in the body |
| `0x7001218580` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70012188a8` | `0x90` | 0 | uses "`FluxLocatorRenderer`" | string in the body |
| `0x7001218938` | `0xf4` | 0 | uses "`FluxLocatorRenderer`" | string in the body |
| `0x7001218c50` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x7001218e10` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x7001219220` | `0x90` | 1 | uses "`TransformObject`" | string in the body |
| `0x700121948c` | `0x194` | 1 | writes the object's `+0x10` and `+0x50` fields into JSON | body read (batch 150) |
| `0x7001219f1c` | `0x14` | 0 | binds the texture id at `+0x5c` as 'ball-normal' | body read (batch 150) |
| `0x700121a150` | `0x310` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x700121a460` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x700121a670` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x700121a880` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x700121b318` | `0x90` | 0 | uses "`TransformObject`" | string in the body |
| `0x700121b3a8` | `0xf4` | 0 | uses "`TransformObject`" | string in the body |
| `0x700121b6c0` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x700121b880` | `0x160` | 0 | uses "`SimpleController`" | string in the body |
| `0x700121b9e0` | `0x90` | 1 | uses "`YOBBObject`" | string in the body |
| `0x700121bef0` | `0x310` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x700121c200` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x700121c410` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x700121c620` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x700121cd54` | `0x2c` | 0 | JSON writer: dispatches to `f_700121d640` or `f_700121d800` | body read (batch 150) |
| `0x700121d0cc` | `0x90` | 0 | uses "`YOBBObject`" | string in the body |
| `0x700121d15c` | `0xf4` | 0 | uses "`YOBBObject`" | string in the body |
| `0x700121d480` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x700121d640` | `0x1c0` | 1 | nlohmann JSON code | strings name the library |
| `0x700121d800` | `0x170` | 1 | JSON reader building the object through nlohmann json and `+0x2a` flag | body read (batch 150) |
| `0x700121d970` | `0xe0` | 1 | nlohmann JSON code | strings name the library |
| `0x700121dc20` | `0x1a0` | 2 | uses "`ialized.`" | string in the body |
| `0x700121e2b4` | `0x29c` | 1 | writes the `+0x8` JSON attributes via `f_7001222ee0` | body read (batch 150) |
| `0x700121e550` | `0x260` | 2 | nlohmann JSON code | strings name the library |
| `0x700121e7b0` | `0x88c` | 4 | uses "`rk home run.`" | string in the body |
| `0x700121f040` | `0x770` | 0 | reads the Engine::ePrecompiledBlending attribute and converts it | body read (batch 150) |
| `0x700121faa0` | `0x630` | 1 | uses "`%s_Scratch_MRT_ZB`" | string in the body |
| `0x7001220320` | `0x930` | 3 | sets up and submits a render pass, writing flag `+0x1ed` | body read (batch 150) |
| `0x7001220c50` | `0xf0` | 1 | reads the `CameraBase` at `+0x18` and updates camera state | body read (batch 150) |
| `0x7001220f40` | `0x2dc` | 0 | uses "`PtxWearRT`" | string in the body |
| `0x7001221480` | `0x310` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001221790` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70012219a0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001221bb0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001221dc0` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x700122296c` | `0x90` | 0 | uses "`OffscreenRenderObject`" | string in the body |
| `0x70012229fc` | `0xf4` | 0 | uses "`OffscreenRenderObject`" | string in the body |
| `0x7001222d20` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x7001222ee0` | `0x1c0` | 1 | nlohmann JSON code | strings name the library |
| `0x70012230a0` | `0x170` | 1 | JSON read path: copies `0x122` bytes then tails to `f_70012234e0` | body read (batch 150) |
| `0x7001223210` | `0xe0` | 2 | nlohmann JSON code | strings name the library |
| `0x70012232f0` | `0x1f0` | 2 | nlohmann JSON code | strings name the library |
| `0x70012234e0` | `0x180` | 2 | builds the JSON object for reflection via `f_7000013438` | body read (batch 150) |
| `0x7001223660` | `0x1c4` | 1 | grows a `std::vector:` operator new, capacity math, length check | body read (batch 150) |
| `0x7001223824` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x7001223838` | `0x18` | 8 | uses "`vector`" | string in the body |
| `0x7001223a10` | `0x164` | 1 | uses "`kitkatCommand`" | string in the body |
| `0x7001223cfc` | `0x398` | 1 | uses "`Options`" | string in the body |
| `0x7001224094` | `0x164` | 31 | lazily builds the Options object at `+0x360`, tails `f_70013e17f0` | body read (batch 150) |
| `0x7001224898` | `0x38c` | 2 | draws the `ImGui` widget for the item at `+0x690` | body read (batch 150) |
| `0x7001224dac` | `0x98` | 0 | uses "`<kitkat activeInterface="`%s`"/>`" | string in the body |
| `0x7001224e44` | `0x424` | 2 | uses "`kitkat/pointer.bmp`" | string in the body |
| `0x7001225268` | `0x5e8` | 1 | reads objectLoaded/defaultState/eventPacket/clipChildren from the UI node | body read (batch 150) |
| `0x7001225850` | `0x14` | 1 | hides the kitkat/pointer.bmp cursor when flag `+0x78` is set | body read (batch 150) |
| `0x7001226424` | `0x774` | 1 | uses "`Highlight`" | string in the body |
| `0x70012274a4` | `0x14` | 3 | uses "`vector`" | string in the body |
| `0x7001227600` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x70012276d4` | `0x34` | 0 | uses "`Enable`" | string in the body |
| `0x7001227810` | `0x220` | 0 | uses "`kitkatCommand`" | string in the body |
| `0x7001227a30` | `0x5c` | 0 | uses "`DebugGfxWithObjectID`" | string in the body |
| `0x7001227a8c` | `0x6c` | 1 | uses "`DebugGfxWithObjectID`" | string in the body |
| `0x7001227ce0` | `0xb4` | 1 | allocates a 4-element buffer and appends the <empty> label | body read (batch 151) |
| `0x7001227e1c` | `0x124` | 5 | closes the render-state guard and appends an <empty> entry | body read (batch 151) |
| `0x7001228900` | `0x120` | 2 | rotates probe points with cosf/sinf then submits `f_7001227e1c` | body read (batch 151) |
| `0x7001228a20` | `0x1e0` | 2 | allocates a vector and fills it with cosf/sinf rotated points | body read (batch 151) |
| `0x7001228c00` | `0x1a0` | 2 | rotates points with cosf/sinf then appends via `f_70012b36b0` | body read (batch 151) |
| `0x7001229580` | `0x400` | 1 | builds a buffer via `f_7001228a20` and appends an <empty> entry | body read (batch 151) |
| `0x7001229980` | `0x500` | 1 | one-time static init writing ints at `+0x78` and `+0x80` | body read (batch 151) |
| `0x7001229e80` | `0x5a0` | 1 | rotates with cosf/sinf, compares floats, submits `f_70012b3990` | body read (batch 151) |
| `0x700122a420` | `0x1b0` | 1 | builds a rotated quad with cosf/sinf and `f_70012b3d00` | body read (batch 151) |
| `0x700122a5d0` | `0x378` | 3 | builds rotated geometry with cosf/sinf across 199 ops | body read (batch 151) |
| `0x700122ae64` | `0x18c` | 1 | qsort comparator computing cross and dot products | body read (batch 151) |
| `0x700122b9e0` | `0x2b0` | 1 | solid-angle math using acos, cos, cbrt and sqrt | body read (batch 151) |
| `0x700122bc90` | `0x410` | 1 | computes lengths and angles with sqrt and `f_700122b9e0` | body read (batch 151) |
| `0x700122c0a0` | `0x1cc` | 1 | uses "`boxToolEvent`" | string in the body |
| `0x700122c26c` | `0x174` | 19 | lazily initialises a singleton under `__cxa_guard_acquire` | body read (batch 151) |
| `0x700122c470` | `0x340` | 2 | uses "`boxTool`" | string in the body |
| `0x700122c994` | `0x8c` | 1 | uses "<error message="Error saving file `%s`.  Make the file writable or rever" | string in the body |
| `0x700122ca20` | `0x974` | 2 | uses "`Save`" | string in the body |
| `0x700122d3d0` | `0x318` | 1 | uses "`%s (%d)`" | string in the body |
| `0x700122d728` | `0x328` | 0 | uses "`Color`" | string in the body |
| `0x700122f0b0` | `0x1a0` | 0 | uses "`Save *`" | string in the body |
| `0x700122f250` | `0x3c0` | 0 | uses "`Save *`" | string in the body |
| `0x700122f610` | `0x1d0` | 0 | uses "`Save *`" | string in the body |
| `0x700122f7e0` | `0x430` | 0 | uses "`Save *`" | string in the body |
| `0x700122fc10` | `0x3d0` | 0 | uses "`Save *`" | string in the body |
| `0x700122ffe0` | `0x660` | 0 | uses "`Save *`" | string in the body |
| `0x7001230640` | `0x560` | 0 | uses "`tealing Runs`" | string in the body |
| `0x7001230e50` | `0xe0` | 1 | matches a name with strlen and memcmp then calls `f_7001230f30` | body read (batch 151) |
| `0x7001230fe0` | `0x7c0` | 1 | sorts a vector with qsort then rebuilds and reallocates | body read (batch 151) |
| `0x7001231c50` | `0x9f0` | 0 | uses "`<boxtool activeDatabase="`%s`"/>`" | string in the body |
| `0x7001232820` | `0x6c` | 1 | copies a manipulator vector, constructs boxToolNearFarPlaneManipulator | body read (batch 151) |
| `0x700123288c` | `0x754` | 1 | uses "boxToolNearFarPlaneManipulator" | string in the body |
| `0x7001232fe0` | `0xb4` | 0 | parses a number with strtoul and sets the flag at `+0x144` | body read (batch 151) |
| `0x70012338cc` | `0x14` | 14 | uses "`vector`" | string in the body |
| `0x7001233b68` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x7001233b7c` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x7001233b90` | `0x700` | 1 | uses "`getActiveDatabase`" | string in the body |
| `0x7001234290` | `0x1d0` | 1 | uses "`propToolEvent`" | string in the body |
| `0x70012344f0` | `0x300` | 2 | uses "`propTool`" | string in the body |
| `0x7001234f20` | `0x370` | 0 | looks up `PropInstance` and creates it via `f_70012260f0` | body read (batch 151) |
| `0x70012353c0` | `0xd0` | 1 | uses "`Save *`" | string in the body |
| `0x7001235490` | `0x5c0` | 0 | uses "`Save *`" | string in the body |
| `0x7001235a50` | `0x7a0` | 0 | uses "`eplace your offensive captain in the first %d innings.`" | string in the body |
| `0x70012361f0` | `0x304` | 0 | uses "`Save *`" | string in the body |
| `0x7001236f0c` | `0x31c` | 0 | uses "`propToolTranslationManipulator`" | string in the body |
| `0x700123742c` | `0x14` | 21 | uses "`vector`" | string in the body |
| `0x7001237440` | `0x4b0` | 1 | uses "`toggleCoordinateSystem`" | string in the body |
| `0x70012382a8` | `0xb8` | 0 | copies `x1+0x30` into `+0x90` under guard-initialised state | body read (batch 151) |
| `0x7001238680` | `0x2b0` | 0 | uses "`kkConnectionTool`" | string in the body |
| `0x7001238930` | `0x320` | 2 | uses "`boxToolEvent`" | string in the body |
| `0x7001238d54` | `0x8c` | 1 | uses "<error message="Error saving file `%s`.  Make the file writable or rever" | string in the body |
| `0x7001238de0` | `0x980` | 2 | uses "`Save`" | string in the body |
| `0x7001239794` | `0x43c` | 2 | uses "`%s (%d)`" | string in the body |
| `0x7001239bd0` | `0xe0` | 1 | scans a list formatting names with `%s` (`%d`) | body read (batch 151) |
| `0x7001239cb0` | `0xd0` | 0 | scans the `+0x60` list via `f_7001239bd0` and `%s` (`%d`) | body read (batch 151) |
| `0x700123a524` | `0x82c` | 0 | uses "`Save *`" | string in the body |
| `0x700123ad50` | `0xe0` | 1 | matches a name with strlen and memcmp then calls `f_700123ae30` | body read (batch 151) |
| `0x700123b070` | `0x7b0` | 2 | sorts a vector with qsort then rebuilds and reallocates | body read (batch 151) |
| `0x700123bcc4` | `0xaf8` | 0 | uses "`<boxtool activeDatabase="`%s`"/>`" | string in the body |
| `0x700123c7bc` | `0x358` | 0 | uses "`bt.editBox`" | string in the body |
| `0x700123cb14` | `0xb0` | 0 | parses with strtoul and sets the flag at `+0x115` | body read (batch 151) |
| `0x700123cdd0` | `0x8a0` | 0 | uses "`pullBoxSide`" | string in the body |
| `0x700123d840` | `0x884` | 0 | `ImGui` panel: builds widgets with Dear `ImGui` and renders | body read (batch 151) |
| `0x700123e170` | `0x2a0` | 0 | uses "`kkIOServiceInput`" | string in the body |
| `0x700123e410` | `0x170` | 2 | uses "`processcollision`" | string in the body |
| `0x700123ec84` | `0xe4` | 0 | draws via `f_7001265c40` under a one-time guard init | body read (batch 151) |
| `0x700123ef40` | `0x1f0` | 0 | uses "`kk3DView`" | string in the body |
| `0x700123f130` | `0x130` | 2 | uses "`kkButton`" | string in the body |
| `0x700123f720` | `0x1e4` | 0 | uses "`kkButton`" | string in the body |
| `0x700123f994` | `0x10c` | 1 | computes the angle between two vectors with atan2f/acosf | body read (batch 151) |
| `0x700123fad0` | `0x320` | 1 | builds a rotated result with sinf/cosf then `f_70013ea228` | body read (batch 151) |
| `0x700123fe40` | `0x370` | 1 | computes the camera field of view with atanf and tanf | body read (batch 151) |

</details>
<details>
<summary><code>0x7001240000</code> to <code>0x700127ffff</code> · 139 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7001240394` | `0xec` | 0 | uses "`Near Far based on Target`" | string in the body |
| `0x7001240480` | `0x2fc` | 2 | computes a projection with tanf and returns vec3 at `+0x2c` | body read (batch 151) |
| `0x70012407a0` | `0x80` | 4 | uses "`kkObject`" | string in the body |
| `0x7001240864` | `0x4c` | 37 | lazily creates the kkManagedObject stored at `+0xf8` | body read (batch 151) |
| `0x70012408b0` | `0x2a0` | 22 | adds an entry to the vector and qsorts it | body read (batch 151) |
| `0x7001240b50` | `0x130` | 1 | uses "`kkListener`" | string in the body |
| `0x7001240ca0` | `0x140` | 14 | uses "`kkManagedObject`" | string in the body |
| `0x7001240e40` | `0x280` | 3 | uses "`kkManagedObject`" | string in the body |
| `0x7001241180` | `0x340` | 6 | formats names with `%s`%ld over the `+0x38` vector | body read (batch 151) |
| `0x70012414c0` | `0x440` | 2 | uses "`%s%ld`" | string in the body |
| `0x7001241900` | `0x220` | 5 | formats an object name with `f_70012414c0` `%s`%ld | body read (batch 151) |
| `0x70012429e4` | `0x1c` | 3 | uses "`vector`" | string in the body |
| `0x7001242c34` | `0x1c` | 1 | uses "`vector`" | string in the body |
| `0x7001242e84` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x7001242ec0` | `0x6a0` | 0 | uses "`kkManagedObject`" | string in the body |
| `0x70012439a8` | `0x18` | 1 | uses "`vector`" | string in the body |
| `0x70012458e0` | `0xb0` | 5 | uses "`%s.%s`" | string in the body |
| `0x7001245990` | `0x140` | 12 | uses "`%s.%s`" | string in the body |
| `0x70012460b4` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x7001246204` | `0x1c` | 2 | uses "`vector`" | string in the body |
| `0x70012462d0` | `0xf0` | 14 | uses "`eventPacket`" | string in the body |
| `0x7001246430` | `0x140` | 1 | uses "`keyCharEvent`" | string in the body |
| `0x70012465e0` | `0x100` | 1 | uses "`updateEvent`" | string in the body |
| `0x7001246750` | `0xa0` | 1 | uses "`drawEvent`" | string in the body |
| `0x7001246860` | `0x270` | 1 | uses "deltaScroll" | string in the body |
| `0x7001246c60` | `0x1b0` | 1 | uses "`regenerateMasterPropsEvent`" | string in the body |
| `0x7001246e80` | `0x140` | 1 | uses "`hotReloadStadiumEvent`" | string in the body |
| `0x7001247030` | `0x170` | 1 | uses "`lightmapBakeScreenshotEvent`" | string in the body |
| `0x7001247220` | `0x14f0` | 0 | uses "regenerateMasterPropsEvent" | string in the body |
| `0x7001248710` | `0x1a0` | 2 | uses "`defaultState`" | string in the body |
| `0x7001248900` | `0x200` | 1 | uses "eventListener" | string in the body |
| `0x7001248be0` | `0x160` | 1 | uses "`eventEmitter`" | string in the body |
| `0x7001248da0` | `0x1a0` | 2 | uses "`objectLoaded`" | string in the body |
| `0x7001248fb0` | `0x210` | 1 | uses "`eventListener`" | string in the body |
| `0x700124a0a4` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x700124a0e0` | `0x930` | 0 | uses "`eventListener`" | string in the body |
| `0x700124aa10` | `0x100` | 1 | uses "`kkKeyboardState`" | string in the body |
| `0x700124b070` | `0x1f0` | 0 | uses "`kkKeyboardState`" | string in the body |
| `0x700124b260` | `0x260` | 2 | uses "`kkManipulator`" | string in the body |
| `0x700124b8b0` | `0x110` | 0 | allocates `0x170`-byte translate-pivot manipulator via `f_700124ffb0` | body read (batch 152) |
| `0x700124c5a0` | `0x288` | 2 | builds `%s`.%s child name and resolves object at `+0xb0` | body read (batch 152) |
| `0x700124cef0` | `0x80` | 1 | uses "`map::at:  key not found`" | string in the body |
| `0x700124d444` | `0x250` | 0 | uses "`%s%.2f`" | string in the body |
| `0x700124ffb0` | `0xf4` | 1 | uses "`kkManipTranslatePivot`" | string in the body |
| `0x7001253bd0` | `0x1650` | 0 | uses "`kkTranslationManipulator`" | string in the body |
| `0x7001255220` | `0x140` | 2 | uses "`Vec2`" | string in the body |
| `0x7001255380` | `0x170` | 1 | uses "`Vec3`" | string in the body |
| `0x7001255510` | `0x1a0` | 1 | uses "`Vec4`" | string in the body |
| `0x70012556d0` | `0x1b0` | 1 | uses "`vec4`" | string in the body |
| `0x70012558a0` | `0x140` | 1 | uses "`vec3`" | string in the body |
| `0x7001255a00` | `0x170` | 1 | uses "`aabb`" | string in the body |
| `0x7001255b90` | `0xf0` | 1 | uses "`Color4i`" | string in the body |
| `0x7001255ca0` | `0xcd0` | 0 | uses "mat44" | string in the body |
| `0x7001256970` | `0x140` | 1 | uses "`kkMouseButtonState`" | string in the body |
| `0x7001256b20` | `0x390` | 1 | uses "mlbRemoteViewerWantsToHideCursor" | string in the body |
| `0x7001257014` | `0xcc` | 1 | releases old pointer then loads a .bmp texture | body read (batch 152) |
| `0x70012573d0` | `0x3c0` | 0 | uses "`kkMouseButtonState`" | string in the body |
| `0x7001257c70` | `0x450` | 1 | uses "`CompositeEffects`" | string in the body |
| `0x70012580c0` | `0x7a0` | 1 | uses "`class`" | string in the body |
| `0x7001259028` | `0x18` | 1 | uses "`vector`" | string in the body |
| `0x7001259040` | `0x2b8` | 0 | uses "`kkObjectSet`" | string in the body |
| `0x7001259a70` | `0xf0` | 1 | uses "`xmlElement`" | string in the body |
| `0x7001259f90` | `0x2d0` | 0 | uses "`</%s>`" | string in the body |
| `0x700125a300` | `0xf8` | 1 | uses "`xmlElement`" | string in the body |
| `0x700125a40c` | `0x144` | 0 | uses "`</%s>`" | string in the body |
| `0x700125a8d0` | `0x20` | 1 | uses "`vector`" | string in the body |
| `0x700125a8f0` | `0x3e0` | 0 | uses "`xmlElement`" | string in the body |
| `0x700125b860` | `0x144` | 1 | uses "`0x%x`" | string in the body |
| `0x700125ba88` | `0x144` | 1 | uses "`0x%x`" | string in the body |
| `0x700125bcb0` | `0x144` | 1 | uses "`0x%x`" | string in the body |
| `0x700125bf4c` | `0x144` | 1 | uses "`0x%x`" | string in the body |
| `0x700125c174` | `0x144` | 1 | uses "`0x%x`" | string in the body |
| `0x700125c410` | `0x144` | 1 | uses "`0x%x`" | string in the body |
| `0x700125cf24` | `0x631c` | 2 | uses "updatePivotTranslate" | string in the body |
| `0x7001263250` | `0x100` | 1 | uses "`textEditEvent`" | string in the body |
| `0x70012633c0` | `0x130` | 2 | uses "`kkTextEdit`" | string in the body |
| `0x700126376c` | `0x1dc` | 0 | builds `%s`.%s name then calls `f_700126468c` | body read (batch 152) |
| `0x7001263b40` | `0x3c0` | 0 | uses "`textEditEvent`" | string in the body |
| `0x7001263f00` | `0x5b0` | 5 | uses "`clipChildren`" | string in the body |
| `0x7001265990` | `0x150` | 1 | builds dotted-path name for element via `%s`.%s formatter | body read (batch 152) |
| `0x7001265ae0` | `0x160` | 1 | builds dotted-path name for sibling chain via `%s`.%s formatter | body read (batch 152) |
| `0x7001265c40` | `0x1e0` | 1 | emits dotted-path string, tail-calling `f_7001245990` | body read (batch 152) |
| `0x7001266370` | `0x1f0` | 0 | uses "`kkView`" | string in the body |
| `0x7001266560` | `0x170` | 1 | uses "`kkLayout`" | string in the body |
| `0x7001266850` | `0x1f0` | 0 | uses "`kkLayout`" | string in the body |
| `0x7001266a40` | `0x130` | 1 | uses "`Doppelgangers::s_pInstancingMatrices`" | string in the body |
| `0x7001266b70` | `0x2e0` | 1 | uses "`ScratchSurface0`" | string in the body |
| `0x7001266e50` | `0x360` | 1 | uses "`_Texture`" | string in the body |
| `0x70012671b0` | `0x820` | 1 | uses "`InGameSelectComposite`" | string in the body |
| `0x7001267f08` | `0x1d8` | 2 | allocates graphics pool memory for doppelganger instancing matrices | body read (batch 153) |
| `0x7001268420` | `0x2bc` | 1 | uses "`DF_LD`" | string in the body |
| `0x70012686dc` | `0x230` | 1 | uses "`$(SHADERS)/bank_standard/PBRCompute`" | string in the body |
| `0x7001268f50` | `0x2d0` | 1 | uses "`RainSlice_2048`" | string in the body |
| `0x700126a770` | `0x77c` | 1 | uses "`shader '%s':` " | string in the body |
| `0x700126b0f0` | `0x174` | 1 | frees BVH buffers: top-level leaves, geometry, soft node data | body read (batch 153) |
| `0x700126b26c` | `0xd4` | 1 | updates the dynamic scene BVH by rebuilding through `f_700126b340` | body read (batch 153) |
| `0x700126b340` | `0x30c0` | 1 | uses "`### UPDATING DynamicSceneBVH 0x%p frame index %u` " | string in the body |
| `0x700126e650` | `0x194` | 1 | resizes the top-level BVH leaves vector then calls `f_700126e99c` | body read (batch 153) |
| `0x700126e7e4` | `0xdc` | 2 | uses "`TopLevelBVHBuffers::m_topLevelLeavesBuffer`" | string in the body |
| `0x700126e8c0` | `0xdc` | 1 | uses "`BottomLevelBVHBuffers::m_geometriesBuffer`" | string in the body |
| `0x700126ee38` | `0xe8` | 1 | uses "`ModelDrawableBVH::m_softNodeData`" | string in the body |
| `0x700126f1c0` | `0x3b0` | 1 | builds `PropInstance` BVH entries and fills their vectors | body read (batch 153) |
| `0x700126f570` | `0xa4c` | 1 | uses "`flux handle for prop (%s 0x%p) is invalid! 0x%08x%08x`" | string in the body |
| `0x7001270938` | `0x14` | 4 | uses "`vector`" | string in the body |
| `0x700127094c` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x7001270ca0` | `0x490` | 1 | uses "`ModelDrawableBVH::m_softNodeData`" | string in the body |
| `0x7001271228` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x700127123c` | `0x14` | 3 | uses "`vector`" | string in the body |
| `0x7001271250` | `0x1d0` | 2 | reserves a vector of Models via `f_70012b7f30` | body read (batch 153) |
| `0x7001271420` | `0x1b0` | 1 | resizes a vector of `POSITION` entries via `f_70011975fc` | body read (batch 153) |
| `0x700127170c` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x7001271cc4` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x7001271f60` | `0x130` | 4 | releases a `PropInstance` handle stored at `+0x0` | body read (batch 153) |
| `0x700127223c` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x7001272250` | `0x20` | 2 | uses "`vector`" | string in the body |
| `0x7001272654` | `0x1c` | 1 | uses "`vector`" | string in the body |
| `0x7001272670` | `0x190` | 1 | uses "`<empty>`" | string in the body |
| `0x7001272800` | `0x164` | 1 | uses "`<empty>`" | string in the body |
| `0x70012729e4` | `0x1c` | 3 | uses "`vector`" | string in the body |
| `0x7001272d70` | `0x170` | 1 | uses "`<empty>`" | string in the body |
| `0x7001272ee0` | `0x1b4` | 1 | uses "`<empty>`" | string in the body |
| `0x7001273390` | `0x2b0` | 1 | uses "`<empty>`" | string in the body |
| `0x7001273960` | `0x340` | 1 | uses "`<empty>`" | string in the body |
| `0x7001273e60` | `0xd0` | 2 | matches a material with strstr and looks up `RoughnessTexture` | body read (batch 153) |
| `0x7001274000` | `0x2c0` | 1 | uploads skinning matrices and draws skinned geometry | body read (batch 153) |
| `0x7001278320` | `0x7bc` | 3 | uses `"UV_LIGHTMAP"` | string in the body |
| `0x7001279b80` | `0x160` | 1 | builds a `UV_LIGHTMAP` material mesh via `f_70012756f0` | body read (batch 153) |
| `0x7001279ce0` | `0x154` | 1 | builds a `UV_LIGHTMAP` mesh via `f_70012777f0` | body read (batch 153) |
| `0x700127b43c` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x700127b6a4` | `0x1c` | 3 | uses "`vector`" | string in the body |
| `0x700127b8a4` | `0x1c` | 1 | uses "`vector`" | string in the body |
| `0x700127c080` | `0x460` | 2 | inserts items into the spatial index using indexCurve | body read (batch 153) |
| `0x700127c688` | `0x18` | 3 | uses "`vector`" | string in the body |
| `0x700127de10` | `0x110` | 2 | uses "`indexCurve`" | string in the body |
| `0x700127ea50` | `0x160` | 1 | uses "`sortLinked`" | string in the body |
| `0x700127f214` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x700127f228` | `0x18` | 2 | uses "`vector`" | string in the body |
| `0x700127f240` | `0x370` | 1 | builds a hash map sized by `__next_prime` then `f_700127f5b0` | body read (batch 153) |
| `0x700127f810` | `0x20` | 10 | uses "`vector`" | string in the body |

</details>
<details>
<summary><code>0x7001280000</code> to <code>0x70012bffff</code> · 254 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7001280e34` | `0x1c` | 1 | uses "`vector`" | string in the body |
| `0x7001280e50` | `0x90` | 2 | uses "`G4MaterialRef`" | string in the body |
| `0x7001280f78` | `0x58` | 2 | constructs a Flux class broker object and zeroes its fields | body read (batch 153) |
| `0x70012819a0` | `0xd80` | 2 | uses "`RoughnessTexture`" | string in the body |
| `0x7001282720` | `0xe0` | 1 | compares a Texture `+0x48` pointer and releases it | body read (batch 153) |
| `0x7001282aa0` | `0x90` | 2 | uses "`%sR:%s T:%p %s` " | string in the body |
| `0x7001282b44` | `0x90` | 0 | uses "`G4MaterialRef`" | string in the body |
| `0x7001282bd4` | `0xf4` | 0 | uses "`G4MaterialRef`" | string in the body |
| `0x7001282ef0` | `0x1b8` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70012830a8` | `0x18` | 2 | uses "`vector`" | string in the body |
| `0x700128331c` | `0x94` | 1 | uses "`Warning: Cannot initialize allocator twice!`" | string in the body |
| `0x7001283590` | `0x70` | 0 | GI probe debug draw calling `f_700054b114` on box pairs | body read (batch 153) |
| `0x7001283600` | `0x220` | 1 | uses "`DrawGIProbeTreeLocations_Fragment`" | string in the body |
| `0x7001283820` | `0xc30` | 1 | uses "`$(SHADERS)/bank_standard/GIProbeTreeShading`" | string in the body |
| `0x70012848dc` | `0xd08` | 1 | uses "`RenderProbeControl`" | string in the body |
| `0x70012855e4` | `0xdc` | 1 | rebuilds the light rig at `+0x1330` after a change | body read (batch 153) |
| `0x70012858a0` | `0xb30` | 3 | GI probe integration job gated by flags `+0x60` and `+0x62` | body read (batch 153) |
| `0x70012863d0` | `0x1320` | 1 | uses "`ProbeJob_IntegrateDirectDiffuse`" | string in the body |
| `0x70012876f0` | `0xe0` | 1 | kicks the GI probe integration job and waits | body read (batch 153) |
| `0x70012877d0` | `0x90` | 1 | uses "`GIProbeTreeObject`" | string in the body |
| `0x7001287860` | `0x50` | 2 | constructs a `0x1ad0`-byte GI probe tree object | body read (batch 153) |
| `0x70012880cc` | `0x244` | 0 | uses "`PerFrameSetup`" | string in the body |
| `0x7001288310` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001288520` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001288730` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001288940` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001288b50` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001288d60` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001288f70` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001289180` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001289390` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70012895a0` | `0x308` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x700128a78c` | `0x34` | 0 | JSON thunk over the table at `+0x678` via nlohmann readers | body read (batch 154) |
| `0x700128a7d0` | `0x90` | 0 | uses "`GIProbeTreeObject`" | string in the body |
| `0x700128a860` | `0xf4` | 0 | uses "`GIProbeTreeObject`" | string in the body |
| `0x700128ab80` | `0x1b8` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x700128ad38` | `0x128` | 1 | uses "`$(SHADERS)/bank_standard/GpuFreeListPrograms`" | string in the body |
| `0x700128aed0` | `0xc8` | 1 | uses "`<empty>`" | string in the body |
| `0x700128b044` | `0x25c` | 1 | uses "`ResetFreeList`" | string in the body |
| `0x700128b2e0` | `0x264` | 1 | uses "`$(SHADERS)/bank_standard/GpuJobManagerPrograms`" | string in the body |
| `0x700128b620` | `0x290` | 1 | uses "`<empty>`" | string in the body |
| `0x700128b9ec` | `0x1bc` | 1 | uses "`ResetJobs`" | string in the body |
| `0x700128bba8` | `0x3f0` | 1 | uses "`DetermineDispatchDimensions`" | string in the body |
| `0x700128bf98` | `0x180` | 1 | uses "`UpdateDebugStats`" | string in the body |
| `0x700128c118` | `0x18` | 1 | uses "`vector`" | string in the body |
| `0x700128c16c` | `0x9ec` | 1 | uses "`AtlasIntermediate`" | string in the body |
| `0x700128cb58` | `0x278` | 3 | uses "`<empty>`" | string in the body |
| `0x700128d2a0` | `0x3b0` | 1 | gated on byte `+0x767`, runs the `FluxGroup` update path | body read (batch 154) |
| `0x700128d650` | `0x648` | 3 | builds the MRT GBuffer set and memcpys the `+0x610` block | body read (batch 154) |
| `0x700128dc98` | `0x2a8` | 1 | dispatches `RayTraceVarianceProbes` compute after `f_70005b15f0` with 3,1,`0x35c`,`0x40` | body read (batch 154) |
| `0x700128df40` | `0x310` | 1 | uses "`IRTSample: %d (%d) Texel:%d, subsample %d. st[%d,%d]` " | string in the body |
| `0x700128e7b8` | `0x5c8` | 1 | uses "`DrawInstancedProbes`" | string in the body |
| `0x700128ed80` | `0x90` | 1 | uses "`SpatialVolumeObject`" | string in the body |
| `0x700128ee10` | `0x148` | 1 | JSON read path: `+0x680` entry at `+0xf0`, tail `f_700061bf60` | body read (batch 154) |
| `0x700128ef58` | `0x48` | 1 | creates the `0x790`-byte `AtlasIntermediate` and registers with `FluxClassBroker` | body read (batch 154) |
| `0x700128f954` | `0x2ac` | 0 | uses "`RenderWork`" | string in the body |
| `0x700128fc00` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x700128fe10` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001290020` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001290230` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001290440` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001290650` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001290860` | `0x308` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001291738` | `0x90` | 0 | uses "`SpatialVolumeObject`" | string in the body |
| `0x70012917c8` | `0xf4` | 0 | uses "`SpatialVolumeObject`" | string in the body |
| `0x7001291ae0` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x7001291ca0` | `0x1c0` | 1 | nlohmann JSON code | strings name the library |
| `0x7001291e60` | `0x170` | 1 | JSON walk: `f_70005695a8` then nlohmann readers over the `+0xd08` state | body read (batch 154) |
| `0x7001291fd0` | `0xe0` | 1 | nlohmann JSON code | strings name the library |
| `0x7001292274` | `0xdc` | 1 | uses "`Associated Objects`" | string in the body |
| `0x700129247c` | `0x1c8` | 1 | uses "`AssociatedObjects`" | string in the body |
| `0x7001292650` | `0x770` | 0 | converts Flux attributes per type and logs the missing-conversion warning | body read (batch 154) |
| `0x7001292e60` | `0x3c` | 1 | constructor: registers the class with `FluxClassBroker`, zeroes members `+0x8`..`+0x30` | body read (batch 154) |
| `0x7001292e9c` | `0x290` | 1 | uses "`%s_LocalReflections`" | string in the body |
| `0x700129312c` | `0xd8` | 2 | uses "`Face %d`" | string in the body |
| `0x7001293204` | `0x234` | 1 | uses "`%s.$(EXT_WORLD_TEX)`" | string in the body |
| `0x7001293438` | `0x1a0` | 1 | uses "`%s_Global`" | string in the body |
| `0x70012935d8` | `0x38c` | 2 | uses "`%s_Globalclass.bin`" | string in the body |
| `0x7001293964` | `0x2d0` | 1 | uses "`%s_LocalClass%d.bin`" | string in the body |
| `0x7001293d24` | `0xea8` | 3 | uses "`bullpengrass`" | string in the body |
| `0x7001294bcc` | `0x99c` | 1 | uses "`bullpengrass`" | string in the body |
| `0x70012955c4` | `0x328` | 1 | uses "`Camera`" | string in the body |
| `0x70012958ec` | `0x380` | 1 | uses "`Camera`" | string in the body |
| `0x7001295c6c` | `0x19c` | 2 | computes a vector difference and length with sqrtf, writes a float | body read (batch 154) |
| `0x7001295e08` | `0xf4` | 1 | gathers a lighting vector via `f_7001295c6c` and memcpys it to GPU | body read (batch 154) |
| `0x7001295efc` | `0x88` | 7 | copies `0xa00` bytes into the GPU scratch block | body read (batch 154) |
| `0x7001296154` | `0xe4` | 1 | uses "`m_ProxyEnvironmentBuffer`" | string in the body |
| `0x7001296250` | `0x12c` | 1 | sets up a light proxy: strcpy name, logf, stores index at `+0x1f8` | body read (batch 154) |
| `0x70012963d4` | `0x8c` | 1 | copies the `0xa00`-byte block for the `f_70005d4604` light | body read (batch 154) |
| `0x7001297648` | `0x1c4` | 1 | render entry: calls Method_Render `f_70006072d0` then `f_7000600fbc` | body read (batch 154) |
| `0x7001297a70` | `0x310` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001297d80` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001297f90` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70012981a0` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70012983b0` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001298f5c` | `0x90` | 0 | uses "`RenderProxyObject`" | string in the body |
| `0x7001298fec` | `0xf4` | 0 | uses "`RenderProxyObject`" | string in the body |
| `0x7001299380` | `0x308` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001299b1c` | `0x90` | 0 | uses "`ProxyEnvironment`" | string in the body |
| `0x7001299bac` | `0xf4` | 0 | uses "`ProxyEnvironment`" | string in the body |
| `0x7001299f40` | `0x308` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x700129a6dc` | `0x90` | 0 | uses "`ProxyGlobalReflection`" | string in the body |
| `0x700129a76c` | `0xf4` | 0 | uses "`ProxyGlobalReflection`" | string in the body |
| `0x700129aaa0` | `0x90` | 0 | uses "`HACKFORAMOMENT`" | string in the body |
| `0x700129ab30` | `0xf4` | 0 | uses "`HACKFORAMOMENT`" | string in the body |
| `0x700129aec0` | `0x308` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x700129b65c` | `0x90` | 0 | uses "`ProxyLocalReflection`" | string in the body |
| `0x700129b6ec` | `0xf4` | 0 | uses "`ProxyLocalReflection`" | string in the body |
| `0x700129ba10` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x700129bbd0` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x700129bd90` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x700129bf50` | `0x1b8` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x700129c8c4` | `0xbc` | 4 | uses "`<empty>`" | string in the body |
| `0x700129ca00` | `0x1ec` | 2 | computes a powf curve from the `+0x1ba` field, stores float at `+0xc` | body read (batch 154) |
| `0x700129cc50` | `0x300` | 2 | clamps the float at `+0x10` against 0.05 with powf, stores `+0x58` entry | body read (batch 154) |
| `0x700129cf50` | `0x1d0` | 2 | roughness mip setup: powf on the `+0x58` entry, writes `+0x10`/`+0x20` | body read (batch 154) |
| `0x700129d120` | `0x170` | 1 | grass colourisation: powf over the `+0x20` block with constant `0x3b4d0000` | body read (batch 154) |
| `0x700129d290` | `0x170` | 1 | uses "`Label`" | string in the body |
| `0x700129d400` | `0x300` | 1 | uses "`Label`" | string in the body |
| `0x700129d700` | `0x33c` | 1 | uses "`TextureCompress_lookupTable`" | string in the body |
| `0x700129da3c` | `0x4e4` | 15 | uses "Texture::Compress incorrect dimensions: src is %ux%u (%u mips), dst is" | string in the body |
| `0x700129df20` | `0x108` | 1 | uses "`Assert: %s(%d) : %s -> %s` " | string in the body |
| `0x700129e0e0` | `0x90` | 2 | submits a GPU kick and reports a hang via `f_70005a1700` | body read (batch 154) |
| `0x700129e170` | `0x890` | 1 | uses "`DestTextureCompressAlias`" | string in the body |
| `0x700129f068` | `0x34` | 3 | uses "`UNKNOWN`" | string in the body |
| `0x700129f0bc` | `0xd8` | 33 | GPU kick submitter with hang diagnostic, 33 callers | body read (batch 154) |
| `0x700129f4d0` | `0x70` | 1 | linear strcasecmp search of the `+0x4b8` name table (`0xdf` entries) | body read (batch 154) |
| `0x700129fd80` | `0x300` | 1 | uses "FresnelReflectMipBiasAlpha" | string in the body |
| `0x70012a0080` | `0x240` | 1 | uses "`Loading Shaders....`" | string in the body |
| `0x70012a030c` | `0x10c` | 1 | GPU kick via `EngineBaseCommandContext` with the hang diagnostic | body read (batch 154) |
| `0x70012a0418` | `0x58` | 34 | command-context accessor with 34 callers, then TLS block at `0x11c8` | body read (batch 154) |
| `0x70012a0470` | `0x3b8` | 2 | Bink video code | strings name the library |
| `0x70012a08a0` | `0x3c0` | 8 | uses "`<empty>`" | string in the body |
| `0x70012a0c60` | `0x2f8` | 5 | uses "`<empty>`" | string in the body |
| `0x70012a0f58` | `0x118` | 4 | large GPU kick (1112 ops) around `f_70011f9030` with the hang diagnostic | body read (batch 154) |
| `0x70012a1070` | `0x10ac` | 3 | uses "`Tell Patrick Null Technique on %s` " | string in the body |
| `0x70012a21d0` | `0xb4` | 36 | per-thread table lookup with strcasecmp over the `+0xf0` slot | body read (batch 154) |
| `0x70012a2950` | `0x60` | 10 | walks a linked list comparing the name at `+0x8` with strcasecmp | body read (batch 154) |
| `0x70012a29b0` | `0xa0` | 25 | linear strcasecmp search of the `+0xb8` array (count `+0xc0`) | body read (batch 154) |
| `0x70012a2c40` | `0x244` | 1 | uses "`UNKNOWN`" | string in the body |
| `0x70012a2e90` | `0x740` | 1 | uses "`$(SHADERS)/Bank_%s/%s.%s`" | string in the body |
| `0x70012a35d0` | `0x240` | 1 | registers model dependencies unless bit 5 of `+0x194` is set | body read (batch 154) |
| `0x70012a3810` | `0x280` | 1 | copies the model dependency table via memcpy, stores an entry at `[x25]` | body read (batch 154) |
| `0x70012a3a90` | `0x2b0` | 1 | allocates and clears one dependency array (new[], memset, memcpy) | body read (batch 154) |
| `0x70012a3d40` | `0x5a0` | 1 | builds the larger dependency array and frees the previous one | body read (batch 154) |
| `0x70012a46f0` | `0x224` | 5 | aligned copy of `x1` bytes via memcpy into the `+0x8` buffer | body read (batch 154) |
| `0x70012a496c` | `0x114` | 5 | appends an item through `f_70005d8f88` into the buffer with memcpy | body read (batch 154) |
| `0x70012a4a80` | `0xb0` | 2 | copies the record behind `+0xeb0` through memcpy after `f_70012b3460` | body read (batch 154) |
| `0x70012a4b30` | `0xc0` | 3 | binds the current thread block at `+0xe20` via `GetCurrentThread` | body read (batch 154) |
| `0x70012a4bf0` | `0xe0` | 15 | verifies the current thread `+0xe20` entry, 15 callers | body read (batch 154) |
| `0x70012a4cd0` | `0x3a0` | 1 | builds a hash table: `__next_prime` bucket count, nodes via `f_70012a5070` | body read (batch 154) |
| `0x70012a5070` | `0x260` | 1 | aligned array allocation with bad_array_new_length guard, then `f_70012a52d0` | body read (batch 154) |
| `0x70012a5340` | `0x320` | 1 | uses "`deferredSimple`" | string in the body |
| `0x70012a5740` | `0x710` | 16 | uses "`k_g_skinningMatrices`" | string in the body |
| `0x70012a5e60` | `0x850` | 2 | uses "`<empty>`" | string in the body |
| `0x70012a66b0` | `0x770` | 2 | uses "`<empty>`" | string in the body |
| `0x70012a71f0` | `0x750` | 1 | uses "`<empty>`" | string in the body |
| `0x70012a7940` | `0x6e0` | 1 | uses "`<empty>`" | string in the body |
| `0x70012a8030` | `0x8d0` | 1 | uses "`<empty>`" | string in the body |
| `0x70012a8910` | `0x8e0` | 1 | uses "`<empty>`" | string in the body |
| `0x70012a91f0` | `0x5b0` | 1 | uses "`<empty>`" | string in the body |
| `0x70012a97a0` | `0x550` | 1 | uses "`<empty>`" | string in the body |
| `0x70012a9f50` | `0x250` | 4 | technique setup that warns on a null technique | body read (batch 155) |
| `0x70012aa4f0` | `0x180` | 1 | null-checks `+0x1c0`, reads `+0x258`, Null fallback | body read (batch 155) |
| `0x70012aa670` | `0x6a0` | 1 | uses "`POSITION_DELTA`" | string in the body |
| `0x70012aad90` | `0x64` | 0 | uses "`TextureCUBECopyWithSwizzle`" | string in the body |
| `0x70012aaee0` | `0x8c` | 2 | kick wait: logs hang in kick, tail `f_70000001d0` | body read (batch 155) |
| `0x70012aaf90` | `0x4c` | 1 | resolves shader bank entries `+0x422` and `+0xa4a` into `+0xaf0` | body read (batch 155) |
| `0x70012aafdc` | `0x270` | 1 | uses "`$(SHADERS)/Bank_Standard/IndirectDrawNodesCompute`" | string in the body |
| `0x70012ab380` | `0x574` | 3 | uses "`<empty>`" | string in the body |
| `0x70012ab910` | `0x524` | 2 | grows a vector to `x1` elements using `MemAlign` allocator | body read (batch 155) |
| `0x70012abe60` | `0x2e0` | 1 | uses "`DepthOnlyPass`" | string in the body |
| `0x70012ac140` | `0x12e4` | 1 | uses "`vertexBuffer_computedVertices`" | string in the body |
| `0x70012ad440` | `0xd8` | 1 | grows the vector at `+0x0` to `x1` elements with `MemAlign` | body read (batch 155) |
| `0x70012ad9b4` | `0x148` | 1 | uses "`Null`" | string in the body |
| `0x70012adb80` | `0x470` | 1 | uses "`ComputeHairGeometryWithTrilinearWeightedGuideCurveDynamics`" | string in the body |
| `0x70012adff0` | `0x790` | 1 | uses "`HairProfileCamera`" | string in the body |
| `0x70012ae7f8` | `0x32c` | 1 | uses "`CreatePlayerAlpha`" | string in the body |
| `0x70012aeb24` | `0x38` | 1 | registers hair geometry, camera and player-alpha shader entries | body read (batch 155) |
| `0x70012aeb5c` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x70012aee10` | `0x470` | 1 | hash-map insert that grows buckets using `__next_prime` | body read (batch 155) |
| `0x70012af280` | `0x260` | 1 | aligned array allocation, throws bad_array_new_length on bad size | body read (batch 155) |
| `0x70012af640` | `0x130` | 3 | uses "`Preset 1`" | string in the body |
| `0x70012af770` | `0x14c` | 1 | ramp setup reading a field then calling `f_70012af8bc` | body read (batch 155) |
| `0x70012af8bc` | `0x2f4` | 2 | uses "`kRampType_Normalized`" | string in the body |
| `0x70012afbb0` | `0x150` | 1 | second ramp setup variant calling `f_70012af8bc` | body read (batch 155) |
| `0x70012afd00` | `0x1e0` | 1 | uses "`kRampType_Normalized`" | string in the body |
| `0x70012afee0` | `0x2d0` | 1 | uses "`scalpTexture`" | string in the body |
| `0x70012b01b0` | `0x150` | 1 | reads the scalpTexture entry through `f_70012afee0` | body read (batch 155) |
| `0x70012b0300` | `0x1a4` | 1 | uses "`Count`" | string in the body |
| `0x70012b04a4` | `0x18c` | 1 | uses "`HairColorizationDefinition`" | string in the body |
| `0x70012b0630` | `0x320` | 1 | uses "`$(PLATFORM)`" | string in the body |
| `0x70012b0950` | `0x110` | 1 | builds a basic_string copy of a C string | body read (batch 155) |
| `0x70012b0a60` | `0x80` | 2 | resolves `HairColorizationDefinition` under the $(`PLATFORM`) path | body read (batch 155) |
| `0x70012b0ae0` | `0x420` | 1 | uses "`$(PLATFORM)/CreatePlayer/HairColorizationMasks`" | string in the body |
| `0x70012b1110` | `0x1b0` | 2 | lazily builds the hair colorization material when `+0x618` flag is clear | body read (batch 155) |
| `0x70012b14a4` | `0x1c` | 2 | uses "`vector`" | string in the body |
| `0x70012b14c0` | `0x1b0` | 1 | resizes a vector using count at `+0x8`, `MemAlign` and memset | body read (batch 155) |
| `0x70012b1670` | `0x1c0` | 1 | nlohmann JSON code | strings name the library |
| `0x70012b1830` | `0x170` | 2 | passes ramp data through nlohmann JSON serialisation | body read (batch 155) |
| `0x70012b19a0` | `0xe0` | 1 | nlohmann JSON code | strings name the library |
| `0x70012b1a80` | `0x1b8` | 2 | nlohmann JSON code | strings name the library |
| `0x70012b1c38` | `0x178` | 5 | assigns a string range into a basic_string via memmove | body read (batch 155) |
| `0x70012b1db0` | `0x190` | 1 | copies a `std::string` handling short and long forms | body read (batch 155) |
| `0x70012b2350` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x70012b3530` | `0x180` | 11 | returns current thread index via `nn::os::GetCurrentThread` | body read (batch 155) |
| `0x70012b3a30` | `0x2d0` | 64 | uses "`<empty>`" | string in the body |
| `0x70012b3f30` | `0x190` | 2 | uses "`POSITION`" | string in the body |
| `0x70012b5f10` | `0x1dc` | 1 | uses "`WARNING : NonMatchingParam/InvalidTextrueData - Skipped`" | string in the body |
| `0x70012b61b0` | `0x120` | 2 | case-insensitive search of a name table using strcasecmp | body read (batch 155) |
| `0x70012b63f0` | `0x1b0` | 2 | finds a table entry by prefix-insensitive name match | body read (batch 155) |
| `0x70012b65a0` | `0x200` | 1 | uses "`nt_Blur_NeighborAveragesPerVertex_BackBuffer`" | string in the body |
| `0x70012b67a0` | `0xf0` | 26 | strcpy of a texture slot name then register via `f_70012b8b90` | body read (batch 155) |
| `0x70012b6c00` | `0x2a0` | 1 | uses "`ball-normal`" | string in the body |
| `0x70012b6ea0` | `0x140` | 22 | submits pass when `+0x60` count nonzero, uploads skinning matrices | body read (batch 155) |
| `0x70012b7030` | `0x190` | 1 | vector construction and copy with the `MemAlign` allocator | body read (batch 155) |
| `0x70012b72a0` | `0x1c0` | 6 | frees resources, calling Null and LG + Batting Average helpers | body read (batch 155) |
| `0x70012b7460` | `0x1e0` | 2 | uses "`Null`" | string in the body |
| `0x70012b7640` | `0x6dc` | 6 | uses "`LG + Batting Average`" | string in the body |
| `0x70012b7d1c` | `0x108` | 3 | allocates graphics memory for the `+0x1a8` buffer | body read (batch 155) |
| `0x70012b7f30` | `0x90` | 4 | uses "`Model`" | string in the body |
| `0x70012b805c` | `0x2a4` | 50 | uses "`Null`" | string in the body |
| `0x70012b8528` | `0x178` | 1 | creates a model from the tls`+0x17e0` cache, Null fallback | body read (batch 155) |
| `0x70012b86bc` | `0x4d4` | 2 | uses "`.$(EXT_MOD)`" | string in the body |
| `0x70012b9920` | `0x770` | 16 | uses "`stLogoColorTexture`" | string in the body |
| `0x70012ba540` | `0x288` | 1 | one-time guarded lookup of a modelled asset by name | body read (batch 155) |
| `0x70012bab00` | `0x25c` | 7 | uses "`Untextured`" | string in the body |
| `0x70012badd0` | `0x210` | 1 | uses "	`DG %d  (%s). has %d Drawables` " | string in the body |
| `0x70012bb238` | `0x38` | 5 | uploads skinning matrices then frees when `+0x30` nonzero | body read (batch 155) |
| `0x70012bbe20` | `0xb0` | 2 | case-insensitive search of the `+0xd0` name array | body read (batch 155) |
| `0x70012bbed0` | `0x9c` | 6 | second strcasecmp search over the `+0xd0`/`+0xd8` name array | body read (batch 155) |
| `0x70012bbf6c` | `0xb4` | 2 | uses "`CollisionType`" | string in the body |
| `0x70012bc130` | `0xd0` | 1 | strcasecmp search then calls `f_70012bc020` with the index | body read (batch 155) |
| `0x70012bc2c0` | `0x200` | 1 | attaches the `POSITION_DELTA` attribute to the object | body read (batch 155) |
| `0x70012bc7b0` | `0x310` | 25 | uses "`/%s/%sShape%c`" | string in the body |
| `0x70012bcac0` | `0xf8` | 5 | case-insensitive search over the `+0xa8`/`+0xc0` name tables | body read (batch 155) |
| `0x70012bcbb8` | `0xe8` | 4 | uses "`/%s/%sShape`" | string in the body |
| `0x70012bccd0` | `0xac` | 3 | case-insensitive search over the `+0xc8` name table | body read (batch 155) |
| `0x70012bcd7c` | `0x44` | 5 | builds a bar-name key and returns the matching `+0x78` entry | body read (batch 155) |
| `0x70012bcf0c` | `0x28` | 1 | strncpy of a name into `+0x4b0` with NUL at `+0x3f` | body read (batch 155) |
| `0x70012bcf34` | `0x1b8` | 1 | uses "`POSITION`" | string in the body |
| `0x70012bd0ec` | `0xe8` | 2 | resolves the `POSITION` attribute then calls `f_70011f8030` | body read (batch 155) |
| `0x70012bd988` | `0x18` | 2 | uses "`POSITION`" | string in the body |
| `0x70012bd9a0` | `0x30` | 2 | uses "`POSITION`" | string in the body |
| `0x70012bd9d0` | `0x18` | 1 | uses "`NORMAL`" | string in the body |
| `0x70012bd9e8` | `0x38` | 1 | uses "`NORMAL`" | string in the body |
| `0x70012bdcc0` | `0x1d0` | 1 | uses "`Model`" | string in the body |
| `0x70012bde90` | `0x120` | 1 | uses "`Model`" | string in the body |
| `0x70012be180` | `0x118` | 1 | uses "`Drawable Groups in the Model "`%s`":` " | string in the body |
| `0x70012be298` | `0x158` | 3 | extracts the filename with strrchr('/') and copies it | body read (batch 155) |
| `0x70012be3f0` | `0x110` | 2 | destroys `0x70`-stride material elements stored from `+0x178` | body read (batch 155) |
| `0x70012be500` | `0x500` | 1 | uses "`<empty>`" | string in the body |
| `0x70012bf030` | `0x4e0` | 2 | uses "etch and Toss" | string in the body |
| `0x70012bff70` | `0x190` | 0 | destroys three Method_Broadcaster members and frees this | body read (batch 155) |

</details>
<details>
<summary><code>0x70012c0000</code> to <code>0x70012fffff</code> · 111 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70012c0100` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70012c0310` | `0x310` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70012c0620` | `0x308` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70012c0f6c` | `0x38` | 0 | uses "`NULL`" | string in the body |
| `0x70012c1424` | `0x1e4` | 0 | uses "`Filename`" | string in the body |
| `0x70012c1618` | `0x90` | 0 | uses "`Model`" | string in the body |
| `0x70012c16a8` | `0xf4` | 0 | uses "`Model`" | string in the body |
| `0x70012c19c0` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70012c2110` | `0x110` | 3 | sort comparator for two 16-bit-keyed entries using strcasecmp | body read (batch 155) |
| `0x70012c2220` | `0x150` | 1 | comparator on entry names and 16-bit keys | body read (batch 155) |
| `0x70012c2370` | `0x170` | 1 | third sort comparator using strcasecmp and a 16-bit key | body read (batch 155) |
| `0x70012c2da4` | `0x1c` | 1 | uses "`vector`" | string in the body |
| `0x70012c3080` | `0x20` | 3 | uses "`vector`" | string in the body |
| `0x70012c30a0` | `0x160` | 2 | vector assignment: length check, free old, allocate new | body read (batch 155) |
| `0x70012c3200` | `0x20` | 3 | uses "`vector`" | string in the body |
| `0x70012c3428` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x70012c343c` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x70012c4e50` | `0x69c` | 1 | uses "`kLightingMode_Indirect/kLightingMode_FirstLightmapBake`" | string in the body |
| `0x70012c55b0` | `0x90` | 2 | uses "`Method_RenderJob`" | string in the body |
| `0x70012c56e0` | `0x7bc` | 15 | uses "`Null`" | string in the body |
| `0x70012c62e0` | `0x410` | 2 | uses "`SNU NEVER RISES HERE!`" | string in the body |
| `0x70012c66f0` | `0x324` | 0 | uses "UseShadowMapReadSubsurfaceSpfx" | string in the body |
| `0x70012c7700` | `0x7d4` | 2 | uses "`LightingProxy Global`" | string in the body |
| `0x70012c7f04` | `0x56c` | 1 | uses "`$(PLATFORM)/lighting/ExposureWeightingSkyClip`" | string in the body |
| `0x70012c8470` | `0x834` | 1 | one-time initialisation guarded by `__cxa_guard_acquire` | body read (batch 156) |
| `0x70012c9440` | `0x11b8` | 2 | uses "`LightingProxy milb_locker_room`" | string in the body |
| `0x70012cb3c0` | `0x7d0` | 1 | uses "`WorldSkyBounceProxyA`" | string in the body |
| `0x70012cbc70` | `0x800` | 1 | uses "`PBRReflectionDirTexture`" | string in the body |
| `0x70012cc470` | `0x2fe4` | 1 | uses `"D_PLATFORM)/Lighting/HDRIProbes/%s_diffuse.$(EXT_WORLD_TEX)"` | string in the body |
| `0x70012cf458` | `0x208` | 2 | uses "`$(WORLD_PLATFORM)/Stadiums/common/Clouds/LLHorizonShadowMask`" | string in the body |
| `0x70012cf660` | `0x12c0` | 2 | uses "`SeasonBasedMode :` " | string in the body |
| `0x70012d10ec` | `0x46c` | 1 | uses "`SeasonBasedMode :` " | string in the body |
| `0x70012d24a0` | `0x250` | 2 | uses "`<empty>`" | string in the body |
| `0x70012d26f0` | `0x590` | 6 | uses "`<empty>`" | string in the body |
| `0x70012d2c80` | `0x520` | 1 | uses "`<empty>`" | string in the body |
| `0x70012d31a0` | `0x6e0` | 2 | uses "`RWAtomicBuffer`" | string in the body |
| `0x70012d3880` | `0x1130` | 1 | uses "`SuperEasyExposure25`" | string in the body |
| `0x70012d4f10` | `0x6c0` | 3 | uses "`SubsurfaceTemp`" | string in the body |
| `0x70012d5bd0` | `0x2940` | 27 | uses "`HELP! DEMO MODE BROKEN HERE PS4Lighting if m_bTODemoEnabled`" | string in the body |
| `0x70012d8510` | `0xe4` | 6 | loads the handle id from `+0x5c`/`+0x5e` and calls `SetEnvironmentChanger` | body read (batch 156) |
| `0x70012d8640` | `0xe4` | 1 | loads the `+0x18` handle and calls the `LightRig` helper `f_70011e28b0` | body read (batch 156) |
| `0x70012d9590` | `0x100` | 1 | uses "`SkyOnly`" | string in the body |
| `0x70012d9690` | `0x218` | 1 | uses "`IDL: NodeAllopcated to 0x%p, index: %d` " | string in the body |
| `0x70012d9900` | `0xe4` | 1 | uses "`IDL: deleting node 0x%p, index: %d` " | string in the body |
| `0x70012daee8` | `0xd48` | 1 | uses "`CROSS/Stadiums/Lighting/%s_NightProbeDiffuse.dds`" | string in the body |
| `0x70012dbc30` | `0xbc0` | 1 | uses "`phmoundColor.culling=true`" | string in the body |
| `0x70012dc7f0` | `0x268` | 1 | uses "`ScratchZBuffer`" | string in the body |
| `0x70012dca58` | `0x1c4` | 5 | uses "`RenderPipsBgTextures/Other/`" | string in the body |
| `0x70012dcc1c` | `0x358` | 1 | uses "`ScratchZBuffer`" | string in the body |
| `0x70012dcf74` | `0x3dc` | 3 | uses "`<empty>`" | string in the body |
| `0x70012dd8c8` | `0x378` | 1 | uses "`CloudCastShadows2018`" | string in the body |
| `0x70012ddc40` | `0x920` | 1 | uses "`StadiumShadowmapEnergy`" | string in the body |
| `0x70012de560` | `0xe98` | 1 | uses "`CRadialInwardBlurX`" | string in the body |
| `0x70012df3f8` | `0x6d8` | 1 | uses "`ScratchZBuffer`" | string in the body |
| `0x70012dfad0` | `0x680` | 1 | uses "`phgrassshadow`" | string in the body |
| `0x70012e0150` | `0x1730` | 1 | uses "`Generating Baked Night Rig`" | string in the body |
| `0x70012e1880` | `0x150` | 1 | uses "`Method_RenderJob`" | string in the body |
| `0x70012e19d0` | `0x940` | 1 | uses "`phmoundcolor`" | string in the body |
| `0x70012e2310` | `0x938` | 2 | uses "`Reloading player compute shader`" | string in the body |
| `0x70012e2dd8` | `0xb8` | 0 | constructs the Method_Broadcaster subobjects at `+0x880`/`+0x888` | body read (batch 156) |
| `0x70012e2e90` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70012e30a0` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x70012e34dc` | `0x90` | 0 | uses "`LightingEnvironment`" | string in the body |
| `0x70012e356c` | `0xf4` | 0 | uses "`LightingEnvironment`" | string in the body |
| `0x70012e39d0` | `0x140` | 2 | rebinds the `FluxGroup` handle and clears the `+0xd0` field | body read (batch 156) |
| `0x70012e3b10` | `0x1b8` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70012e3cc8` | `0xcc` | 1 | uses "`m_PreFilter`" | string in the body |
| `0x70012e3dcc` | `0x27c` | 1 | uses "`%s_AliasArray`" | string in the body |
| `0x70012e4090` | `0x190` | 1 | uses "`%s_AliasArray`" | string in the body |
| `0x70012e4570` | `0xd5c` | 1 | uses "`[%d] roughness %f  or %f` " | string in the body |
| `0x70012e64c0` | `0x2d4` | 1 | uses "`S_decode ==> Please fix the year: %d [1950-2050]` " | string in the body |
| `0x70012e79f0` | `0x4e0` | 2 | uses "`SelTexLdr:%s`" | string in the body |
| `0x70012e8544` | `0x1fc` | 2 | uses "`.$(EXT_TEX)`" | string in the body |
| `0x70012e891c` | `0xc4` | 3 | uses "`ShadowCamera`" | string in the body |
| `0x70012ea510` | `0x2e4` | 3 | uses "`ShadowCamera_DepthBuffer`" | string in the body |
| `0x70012f1820` | `0x100` | 3 | uses "`%*c%s` " | string in the body |
| `0x70012f3134` | `0x1c` | 2 | uses "`vector`" | string in the body |
| `0x70012f3af4` | `0x1b4` | 47 | uses "`SPFX - Dissolve`" | string in the body |
| `0x70012f3ca8` | `0xc0` | 1 | uses "`SSCam spfx`" | string in the body |
| `0x70012f3d68` | `0x140` | 2 | uses "`SCREENDISSOLVE`" | string in the body |
| `0x70012f3f38` | `0x54` | 9 | packs three bytes and a float for the SPFX fade routine | body read (batch 156) |
| `0x70012f3f8c` | `0x1f8` | 5 | uses "`SPFX - Fade`" | string in the body |
| `0x70012f44d0` | `0xb10` | 1 | uses "`$(SHADERS)/bank_standard/TextureCopy`" | string in the body |
| `0x70012f4fe0` | `0x110` | 2 | uses "`.dds`" | string in the body |
| `0x70012f50f0` | `0x730` | 1 | uses "`%s_TEXTURE_COPY_TARGET`" | string in the body |
| `0x70012f73a0` | `0x120` | 5 | uses "`.tex`" | string in the body |
| `0x70012f74c0` | `0x300` | 1 | converts a texture to `BC1_UNORM_NO_ALPHA` using `f_7000074c60` | body read (batch 156) |
| `0x70012f77c0` | `0xa30` | 6 | libwebp code | strings name the library |
| `0x70012f9030` | `0x6c0` | 2 | ASTC codec code | strings name the library |
| `0x70012f96f0` | `0x4e0` | 3 | uses "`.dds`" | string in the body |
| `0x70012f9d60` | `0x140` | 2 | uses "`.bmp`" | string in the body |
| `0x70012f9ea0` | `0x130` | 2 | uses "`.png`" | string in the body |
| `0x70012fa8d8` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x70012fa8ec` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x70012fa920` | `0x250` | 1 | rebuilds a `TEXTURE_COPY_TARGET` name string with new and memcpy | body read (batch 157) |
| `0x70012fbc40` | `0x744` | 1 | resolves `BC1_UNORM_NO_ALPHA` format and allocates object | body read (batch 157) |
| `0x70012fc3a0` | `0x744` | 1 | same `BC1_UNORM` format resolution, tail `f_70012fcaf0` | body read (batch 157) |
| `0x70012fd560` | `0x20` | 1 | computes 1 plus int(log2f(x)) | body read (batch 157) |
| `0x70012fd580` | `0x288` | 1 | computes powf and builds texture via `f_70012fbc20` | body read (batch 157) |
| `0x70012fd820` | `0x2d0` | 1 | uses "`$(SHADERS)/bank_standard/TextureUtil`" | string in the body |
| `0x70012fdfa0` | `0x2d0` | 3 | uses "`ClearToLinearValue`" | string in the body |
| `0x70012fe380` | `0x290` | 1 | uses "`ResetSpatialVolumeAtomics`" | string in the body |
| `0x70012fe610` | `0x420` | 1 | uses "`BuildSpatialProbesRT`" | string in the body |
| `0x70012fea30` | `0x290` | 1 | uses "`BuildSpatialCells`" | string in the body |
| `0x70012fecc0` | `0x2c0` | 1 | uses "`RayTraceVarianceProbes`" | string in the body |
| `0x70012fef80` | `0x2d0` | 1 | uses "`ClearFlagInvalidateAllProbes`" | string in the body |
| `0x70012ff250` | `0x2c0` | 1 | uses "`RayTraceIrradianceProbes_ScSh`" | string in the body |
| `0x70012ff510` | `0x2e0` | 1 | uses "`Exceeded 65535 dispatch in dimension!`" | string in the body |
| `0x70012ff7f0` | `0x2e0` | 1 | uses "`Exceeded 65535 dispatch in dimension!`" | string in the body |
| `0x70012ffad0` | `0x2e0` | 1 | uses "`Exceeded 65535 dispatch in dimension!`" | string in the body |
| `0x70012ffdb0` | `0x554` | 4 | uses "`AliasTemp`" | string in the body |

</details>
<details>
<summary><code>0x7001300000</code> to <code>0x700133ffff</code> · 164 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70013003b0` | `0x380` | 1 | hash-table insert with `__next_prime` rehash, sets state 3 | body read (batch 157) |
| `0x7001300730` | `0xb0` | 0 | uses "`TextureCopyFromCubeToRWCube`" | string in the body |
| `0x70013007e0` | `0x90` | 1 | uses "`UniformDistributionNode`" | string in the body |
| `0x7001300908` | `0x198` | 1 | uses "`Associated Objects`" | string in the body |
| `0x7001300b7c` | `0x18c` | 1 | JSON value compare then tail `f_7001207140` | body read (batch 157) |
| `0x7001300f80` | `0x4b8` | 0 | uses "`[%d]: %.1f, %.1f, %.1f` " | string in the body |
| `0x700130143c` | `0x1e4` | 0 | registers Method_Broadcaster handlers `f_7001301620` through `f_7001301f60` | body read (batch 157) |
| `0x7001301620` | `0x310` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001301930` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001301b40` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001301d50` | `0x210` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001301f60` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x7001302b0c` | `0x90` | 0 | uses "`UniformDistributionNode`" | string in the body |
| `0x7001302b9c` | `0xf4` | 0 | uses "`UniformDistributionNode`" | string in the body |
| `0x7001302ec0` | `0x1c0` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70013035b0` | `0x1d4` | 1 | uses "`<empty>`" | string in the body |
| `0x7001303810` | `0x440` | 2 | uses "`<empty>`" | string in the body |
| `0x7001303e80` | `0x79c` | 2 | runs UI lighting-params callback once byte `+0xb0` is set | body read (batch 157) |
| `0x70013047b8` | `0x1a8` | 4 | one-time guarded init of a static, calls `f_70013055d4` | body read (batch 157) |
| `0x7001304e50` | `0x21c` | 2 | uses "`<empty>`" | string in the body |
| `0x70013055d4` | `0x8c` | 1 | constructs `FluxClassBroker` object and registers it | body read (batch 157) |
| `0x7001305790` | `0x1b8` | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([]\(FluxCl" | string in the body |
| `0x70013059fc` | `0x90` | 0 | uses "`RenderHelperManager`" | string in the body |
| `0x7001305a8c` | `0xf4` | 0 | uses "`RenderHelperManager`" | string in the body |
| `0x7001306300` | `0x380` | 2 | rehashes hash map with `__next_prime`, rebuilds buckets | body read (batch 157) |
| `0x7001306680` | `0x380` | 1 | same rehash, rebuilds through `f_70013060a0` | body read (batch 157) |
| `0x7001307000` | `0x20` | 2 | uses "`vector`" | string in the body |
| `0x7001307e90` | `0x90` | 2 | uses "`ViewProjection`" | string in the body |
| `0x700130cc60` | `0x204` | 1 | uses "`Method_Broadcaster`" | string in the body |
| `0x700130cf88` | `0x90` | 0 | uses "`ViewProjection`" | string in the body |
| `0x700130d018` | `0xf4` | 0 | uses "`ViewProjection`" | string in the body |
| `0x700130db78` | `0x11c` | 1 | uses "`POSITION`" | string in the body |
| `0x700130df20` | `0x1560` | 2 | uses "`CSD_UseExternalClustering`" | string in the body |
| `0x700130f760` | `0x600` | 1 | uses "`<empty>`" | string in the body |
| `0x700130ffc0` | `0x11ac` | 1 | uses "`<empty>`" | string in the body |
| `0x7001312080` | `0xf70` | 2 | uses "`-CollisionTriangles`" | string in the body |
| `0x7001312ff0` | `0x4f4` | 1 | uses "`deAllopcated to 0x%p, index: %d` " | string in the body |
| `0x70013134e4` | `0x17c` | 2 | deallocates the resource recorded at `+0xd08` | body read (batch 157) |
| `0x7001313660` | `0xd8` | 1 | case-insensitive collision-shape name compare, frees entry | body read (batch 157) |
| `0x7001313b0c` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x7001313c14` | `0x1c` | 3 | uses "`vector`" | string in the body |
| `0x7001313d40` | `0x14` | 3 | uses "`vector`" | string in the body |
| `0x7001313d54` | `0x14` | 3 | uses "`vector`" | string in the body |
| `0x7001313d68` | `0x18` | 2 | uses "`vector`" | string in the body |
| `0x7001313f98` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x70013143f8` | `0x18` | 3 | uses "`vector`" | string in the body |
| `0x7001315520` | `0x210` | 1 | case-insensitive string comparison using toupper | body read (batch 157) |
| `0x7001315730` | `0x200` | 1 | case-insensitive compare of strings at `+0x18` | body read (batch 157) |
| `0x7001315930` | `0x390` | 3 | case-insensitive compare over `std::string` layout | body read (batch 157) |
| `0x7001315cc0` | `0x510` | 1 | compares strings with toupper, clears destination | body read (batch 157) |
| `0x70013161d0` | `0x440` | 1 | case-insensitive compare variant, sets bit 0 of `x11` | body read (batch 157) |
| `0x7001316610` | `0x390` | 1 | compares string arrays via `f_70013169a0` and `f_7001316bf0` | body read (batch 157) |
| `0x70013169a0` | `0x250` | 3 | case-insensitive compare helper calling `f_7001315930` | body read (batch 157) |
| `0x7001316bf0` | `0x310` | 2 | wrapper calling `f_70013169a0` for case-insensitive compare | body read (batch 157) |
| `0x7001316f00` | `0x3b0` | 1 | compares strings of length two or more, writes terminator | body read (batch 157) |
| `0x7001317430` | `0x180` | 1 | compares strings with toupper for length `x2` | body read (batch 157) |
| `0x70013175b0` | `0x1f0` | 1 | string compare writing a 16-bit terminator at `x23` | body read (batch 157) |
| `0x7001318450` | `0x150` | 2 | strcasecmp of record names at offset `+0x19` | body read (batch 157) |
| `0x70013185a0` | `0x140` | 3 | strcasecmp comparing two record names at `+0x19` | body read (batch 157) |
| `0x70013186e0` | `0x210` | 1 | compares arrays of five names with strcasecmp | body read (batch 157) |
| `0x70013188f0` | `0x100` | 3 | clears a record then compares names via `f_70013185a0` | body read (batch 157) |
| `0x7001318a48` | `0xc0` | 1 | formats text with vsnprintf, stores length at `+0xc` | body read (batch 157) |
| `0x7001319670` | `0x81c` | 1 | qsort then merges the sorted intervals | body read (batch 157) |
| `0x700131a2ec` | `0x214` | 1 | uses "`Null`" | string in the body |
| `0x700131a7c0` | `0x244` | 1 | uses "`$(PLATFORM)/stadiums/common/`" | string in the body |
| `0x700131ab20` | `0x730` | 2 | builds geometry using cosf and sinf | body read (batch 157) |
| `0x700131b250` | `0xcac` | 2 | downsamples the marching-cubes volume and submits render state | body read (batch 157) |
| `0x700131befc` | `0x88` | 1 | uses "`Null`" | string in the body |
| `0x700131bfe0` | `0x138` | 1 | uses "`<empty>`" | string in the body |
| `0x700131c118` | `0x58` | 1 | uses "`<empty>`" | string in the body |
| `0x700131c170` | `0x90` | 1 | uses "`Method_RayTraceRig`" | string in the body |
| `0x700131c200` | `0x90` | 2 | uses "`Method_LightmapBaking`" | string in the body |
| `0x700131c410` | `0x304` | 0 | uses "`ATT_SCREEN: HRD game start.` " | string in the body |
| `0x700131cd50` | 0xc | 0 | uses "`HRDERBY`" | string in the body |
| `0x700131d360` | 0xc | 0 | uses "`$(PLATFORM)/PRESENTATION/SPresDataHRD.spf`" | string in the body |
| `0x700131d36c` | `0x84` | 0 | uses "`$(PLATFORM)/PRESENTATION/SPresDataHRD.dbg`" | string in the body |
| `0x700131d724` | `0x828` | 0 | uses "`AUTHOR: Ed Brady - DATE: %02d/%02d/%02d` " | string in the body |
| `0x700131e064` | `0x30` | 1 | clears `0x258` bytes at `+0x3a8+0x70` and zeroes `+0x2cc` | body read (batch 158) |
| `0x700131e460` | `0x1d0` | 1 | uses "`REEL_DESCRIPTION`" | string in the body |
| `0x700131e630` | `0x208` | 1 | uses "`SECOND ROUND`" | string in the body |
| `0x700131e9c4` | `0x6c` | 0 | uses "`$(PLATFORM)/PRESENTATION/HRDSitchTree.sit`" | string in the body |
| `0x700131f4e0` | `0x50` | 1 | uses "`IS_PLAYER_AVAILABLE`" | string in the body |
| `0x7001320318` | 0xc | 0 | uses "`ui\game\Pres\`" | string in the body |
| `0x70013203f8` | `0xdc` | 0 | uses "`Round %d: %s hit a %d ft home run`" | string in the body |
| `0x70013208e8` | `0xc8` | 1 | concatenates the name at `+0x568` into a path buffer | body read (batch 158) |
| `0x7001321830` | `0x7f0` | 2 | uses "`HRD: Current Batter Index [%d]`" | string in the body |
| `0x7001324ed0` | `0x394` | 1 | uses `"CUR_BRACKET_INDEX"` | string in the body |
| `0x70013293c0` | `0x280` | 1 | uses `"CUR_HR_COUNT"` | string in the body |
| `0x7001329640` | `0x4c0` | 5 | uses "`Param_Chan9FeedbackInvertPhase`" | string in the body |
| `0x7001329b10` | `0x68` | 1 | uses "`IS_PLAYER_AVAILABLE`" | string in the body |
| `0x7001329d0c` | `0x28` | 1 | uses "`standings`" | string in the body |
| `0x7001329d90` | `0x610` | 1 | uses "`CONTROLLER_SELECT`" | string in the body |
| `0x700132a3a0` | `0x8f8` | 0 | vtable slot 2: emits colour-marked text and UI geometry | body read (batch 158) |
| `0x700132b270` | `0xe0` | 1 | uses "`RECAP_HR_COUNT`" | string in the body |
| `0x700132b350` | `0x4b0` | 1 | uses "`Needs %d Home Runs to Win`" | string in the body |
| `0x700132c83c` | `0x100` | 0 | builds the `CROSS`\Movies\`%s`.%s path from a name | body read (batch 158) |
| `0x700132c9e4` | `0xf8` | 0 | uses "`TeamColorFinal%d`" | string in the body |
| `0x700132cbbc` | 0xc | 0 | uses "`UITransitionMovie`" | string in the body |
| `0x700132cc04` | 0xc | 0 | uses "`UITransitionMovie`" | string in the body |
| `0x700132cd90` | `0x2f4` | 0 | uses "`Posting Result`" | string in the body |
| `0x700132e13c` | `0xa4` | 1 | uses "`Forfeit game and return to main menu?`" | string in the body |
| `0x700132e1e0` | `0x70` | 1 | uses "`Posting Result`" | string in the body |
| `0x700132edb0` | `0x5f4` | 0 | uses "`LeftGroupTop`" | string in the body |
| `0x700132f3a4` | `0x60` | 0 | uses "`ACT_SHOW_NOTIFY`" | string in the body |
| `0x700132f430` | `0x5d0` | 0 | uses "`ACT_HIDE_NOTIFY`" | string in the body |
| `0x700132fa00` | `0x268` | 1 | sorts entries with qsort after fetching them via `f_7001324938` | body read (batch 158) |
| `0x700132fc68` | `0xfc` | 1 | uses "`ACT_HIDE_NOTIFY`" | string in the body |
| `0x700132fdc0` | `0x114` | 1 | uses "MUGSHOT" | string in the body |
| `0x700132fed4` | `0x47c` | 1 | uses "`Round %d`" | string in the body |
| `0x70013305e0` | `0x68` | 1 | uses "`LONGEST`" | string in the body |
| `0x7001330648` | `0x170` | 1 | uses "`1ST ROUND`" | string in the body |
| `0x7001330f60` | `0x3c` | 0 | uses "`AG_SHOW_BONUS`" | string in the body |
| `0x7001330f9c` | `0x68` | 0 | uses "`FF_Prompt_OFF`" | string in the body |
| `0x70013312f8` | `0x1f0` | 0 | uses "`AG_HOME_RUN_OFF`" | string in the body |
| `0x70013314e8` | `0xe4` | 2 | uses "`Target`" | string in the body |
| `0x70013315cc` | `0x9c` | 1 | uses "`AG_EXIT`" | string in the body |
| `0x7001331668` | `0xa8` | 1 | uses "`FF_Prompt_OFF`" | string in the body |
| `0x7001331850` | `0x1f0` | 3 | uses "`1st Round`" | string in the body |
| `0x7001331a40` | `0x34` | 1 | uses "`%d ft`" | string in the body |
| `0x7001331a80` | `0x98` | 1 | uses "`AG_HOME_RUN_ON`" | string in the body |
| `0x7001331b18` | `0x28` | 1 | uses "`AG_SET_TIMEOUT`" | string in the body |
| `0x7001331b50` | `0x1dc` | 1 | uses "`OUTS_REMAINING`" | string in the body |
| `0x7001331d2c` | `0x3ac` | 1 | uses "`^c%d^%2d:%02d^c0^`" | string in the body |
| `0x70013326a0` | `0xd8` | 0 | uses "`TeamColorFinal`" | string in the body |
| `0x7001332834` | `0xcc` | 2 | starts the 1ST `ROUND` label when flag `+0x30` is 0 | body read (batch 158) |
| `0x7001332900` | `0x3f8` | 2 | uses "`1ST ROUND`" | string in the body |
| `0x7001332cf8` | `0x18c` | 1 | uses "`Are you sure you want to quit?`" | string in the body |
| `0x7001333108` | `0xb8` | 1 | uses "`ACT_EXIT`" | string in the body |
| `0x70013331c0` | `0x19c` | 1 | uses "`1st Round`" | string in the body |
| `0x700133335c` | `0x94` | 1 | uses "`ACT_EXIT`" | string in the body |
| `0x7001333400` | `0x188` | 1 | uses "`ROUND_PLAYERS`" | string in the body |
| `0x7001334178` | `0xcc` | 0 | parses an int with atoi and loads the `CROSS`\Movies path | body read (batch 158) |
| `0x70013342ec` | `0x88` | 0 | uses "`Transitions\T%d_Logo_HomeRunDerby_01`" | string in the body |
| `0x7001334468` | 0xc | 0 | uses "`UITransitionMovie`" | string in the body |
| `0x70013344b0` | 0xc | 0 | uses "`UITransitionMovie`" | string in the body |
| `0x70013346f0` | `0x80` | 1 | uses "`PLAYER`" | string in the body |
| `0x7001334770` | `0x244` | 1 | uses "`Final Round`" | string in the body |
| `0x7001334a18` | `0x18` | 1 | uses "`HRDerbyAudio`" | string in the body |
| `0x7001334bb0` | `0x5c` | 0 | uses "`HRD_FFWD`" | string in the body |
| `0x7001334c0c` | `0x30` | 0 | uses "`Pause Menu`" | string in the body |
| `0x7001334de0` | `0x318` | 0 | vtable slot 9: copies entries with memcpy and calls two helpers | body read (batch 158) |
| `0x70013350f8` | `0x16c` | 0 | vtable slot 7: copies strings and buffers with strcpy/memcpy/memset | body read (batch 158) |
| `0x70013353f0` | `0x48` | 1 | uses "`HRDCrowdSound`" | string in the body |
| `0x70013354b8` | `0x3f8` | 0 | uses "`Audio\CROWD_REACTIONS.mrk`" | string in the body |
| `0x70013358b0` | `0x38` | 0 | uses "`Crowd_Stream_CC`" | string in the body |
| `0x7001336f80` | `0x50` | 0 | uses "`<SOUND>`" | string in the body |
| `0x70013386f8` | `0x270` | 0 | uses "`YELLS`" | string in the body |
| `0x7001338968` | `0x50c` | 0 | uses "`REACT`" | string in the body |
| `0x7001338e74` | `0x60` | 1 | constructor: initialises `+0x548`/`+0x558` with the (none) default | body read (batch 158) |
| `0x7001338f30` | `0x48` | 1 | uses "`HRD_PA`" | string in the body |
| `0x7001338fc8` | `0x188` | 0 | reloads save data via `ReloadSaveData` and `PA_SAVE`.BIN | body read (batch 158) |
| `0x70013391a0` | `0x124` | 0 | SKAT parameter setup switching on type `+0x8`, warns if unset | body read (batch 158) |
| `0x700133ac0c` | `0x38` | 0 | uses "`Test event`" | string in the body |
| `0x700133aca0` | `0x5c` | 1 | uses "`HRDerbyMusic`" | string in the body |
| `0x700133b22c` | `0x48` | 1 | uses "`HRDUniScorer`" | string in the body |
| `0x700133cd78` | `0x150` | 1 | uses "`WAITING_OUT`" | string in the body |
| `0x700133d964` | `0x90` | 0 | uses "`HRDERBY_STATE_IN_PLAY: state = PLAY_OVER`" | string in the body |
| `0x700133da9c` | `0x124` | 0 | uses "`HRDERBY_STATE_IN_PLAY: state = POST_PITCH`" | string in the body |
| `0x700133dc1c` | `0x2f8` | 0 | uses "`HRDERBY_STATE_IN_PLAY: state = PLAY_OVER`" | string in the body |
| `0x700133df14` | `0xd4` | 1 | uses "`HRDERBY_STATE_IN_PLAY: state = POST_PITCH`" | string in the body |
| `0x700133dfe8` | `0x104` | 1 | uses "`HRDERBY_STATE_IN_PLAY: state = PLAY_OVER`" | string in the body |
| `0x700133e1e4` | `0x160` | 1 | uses "`HRDERBY_STATE_IN_PLAY: state = PRESENTATION`" | string in the body |
| `0x700133e344` | `0xc8` | 1 | uses "`HRDERBY_STATE_IN_PLAY: state = NULL`" | string in the body |
| `0x700133f260` | `0x9dc` | 0 | uses "`MY HRDERBY ROUND IS COMPLETE!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!` " | string in the body |

</details>
<details>
<summary><code>0x7001340000</code> to <code>0x700137ffff</code> · 53 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7001342b70` | `0x70` | 1 | constructs object then calls `nn::account::Initialize`, `TryOpenPreselectedUser`, `GetUserId` | body read (batch 159) |
| `0x700134331c` | `0x70` | 0 | polls `nn::oe::GetCurrentFocusState` and dispatches dashboard-enter work | body read (batch 159) |
| `0x700134338c` | `0x14` | 2 | uses "`vector`" | string in the body |
| `0x70013435e0` | `0x610` | 1 | enumerates `nn::hid` vibration devices and builds handle list | body read (batch 159) |
| `0x7001343c60` | `0x370` | 1 | polls `nn::hid::GetSupportedNpadStyleSet` and maps pad state to input | body read (batch 159) |
| `0x7001343fd0` | `0x20c` | 1 | checks [`+0x840`] then sends `nn::hid::SendVibrationValue` | body read (batch 159) |
| `0x7001344274` | `0x11c` | 2 | builds `nn::hid::ControllerSupportArg` and calls `nn::hid::ShowControllerSupport` | body read (batch 159) |
| `0x7001344390` | `0x1fc` | 1 | initialises npad and sets supported style set `0x1f` or 7 | body read (batch 159) |
| `0x700134483c` | `0x1f0` | 0 | queries `nn::hid::GetNpadState` and returns id 1 | body read (batch 159) |
| `0x7001344a34` | `0x1c` | 0 | returns bit 0 of `nn::hid::GetNpadStyleSet` | body read (batch 159) |
| `0x7001344a50` | `0x1f0` | 0 | queries `nn::hid::GetNpadState` and returns 4 | body read (batch 159) |
| `0x7001344c48` | `0x1c` | 0 | returns bit 2 of `nn::hid::GetNpadStyleSet` | body read (batch 159) |
| `0x7001344c64` | `0x17c` | 0 | queries `nn::hid::GetNpadState` and maps to button 8 or `0x19` | body read (batch 159) |
| `0x7001344df0` | `0x1c` | 0 | returns bit 3 of `nn::hid::GetNpadStyleSet` | body read (batch 159) |
| `0x7001344e0c` | `0x17c` | 0 | queries `nn::hid::GetNpadState` and maps to button `0x10` or `0x19` | body read (batch 159) |
| `0x7001344f98` | `0x1c` | 0 | returns bit 4 of `nn::hid::GetNpadStyleSet` | body read (batch 159) |
| `0x7001344fb4` | `0x1f0` | 0 | queries `nn::hid::GetNpadState` and returns 2 | body read (batch 159) |
| `0x70013451ac` | `0x1c` | 0 | returns bit 1 of `nn::hid::GetNpadStyleSet` | body read (batch 159) |
| `0x70013451d0` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x7001345248` | `0x4c` | 1 | allocates `0x60`-byte touch object and calls `nn::hid::InitializeTouchScreen` | body read (batch 159) |
| `0x7001345310` | `0x138` | 0 | reads hid::`GetTouchScreenStates` and stores touch points | body read (batch 159) |
| `0x7001345e08` | `0xf4` | 1 | uses "`TOUCH: [%d] current=%.2f,%.2f start=%.2f,%.2f CURR=%d PREV=%d` " | string in the body |
| `0x70013460dc` | `0xb4` | 0 | uses "`Save Data Thread`" | string in the body |
| `0x7001346190` | `0xd0` | 0 | creates thread objects via `nn::os::GetCurrentThread` and installs handler | body read (batch 159) |
| `0x7001346280` | `0x110` | 0 | thread shutdown: signals, usleep, destroys mutex, frees object | body read (batch 159) |
| `0x7001346cd4` | `0x14c` | 1 | uses "`unknown`" | string in the body |
| `0x700134af00` | `0xd0` | 1 | uses "`AnimBlock report:`" | string in the body |
| `0x700134aff0` | `0x1a0` | 1 | sorts an array with qsort using count and comparator | body read (batch 159) |
| `0x700134b190` | `0x1d0` | 1 | guarded static init comparing `LD32[x2]` float against 1 | body read (batch 160) |
| `0x700134b8c0` | `0x3a8` | 3 | uses "`ture_V1`" | string in the body |
| `0x700134bc80` | `0x400` | 1 | uses "`ture_V1`" | string in the body |
| `0x700134c570` | `0x4d0` | 2 | uses "`%d.)` " | string in the body |
| `0x700134cfb8` | `0x1d0` | 1 | uses "`rbFS`" | string in the body |
| `0x700134dd04` | `0x194` | 0 | uses "`rbFS`" | string in the body |
| `0x700134ff44` | `0x1a4` | 1 | computes sinf-based value then calls `f_70013500e8` | body read (batch 160) |
| `0x7001351540` | `0x108` | 3 | computes sin/cos rotation and calls `f_70013ee514` | body read (batch 160) |
| `0x70013520f4` | `0x2c` | 1 | uses "`$(PLATFORM)\Animation\AuxiliaryNodes.txt`" | string in the body |
| `0x7001352120` | `0x400` | 1 | parses `AuxiliaryNodes` text with strtok and atof into an array | body read (batch 160) |
| `0x7001353bc4` | `0x16c` | 1 | guarded one-time initialiser calling `f_700134b360` | body read (batch 160) |
| `0x700135a1b4` | `0x2c` | 1 | copies `0x6c0` bytes into `+0x1b8+0x2d0` | body read (batch 160) |
| `0x7001361e30` | `0x170` | 1 | copies an element with memcpy and binary-searches via bsearch | body read (batch 161) |
| `0x7001361fa0` | `0x20` | 4 | uses "`vector`" | string in the body |
| `0x7001363c90` | `0x150` | 1 | guard-protected static init calling `f_7001363de0` | body read (batch 161) |
| `0x7001364bd0` | `0x200` | 2 | uses "`rbFS`" | string in the body |
| `0x700136a1f8` | `0x2f8` | 0 | allocator init that warns when initialised twice, tails `f_70018b8ad8` | body read (batch 161) |
| `0x700136ab60` | `0x420` | 1 | uses "`batter_anim_set.txt`" | string in the body |
| `0x700136bbc0` | `0x110` | 0 | uses " `current buffer is %d bytes, current max size is %d` " | string in the body |
| `0x700136c4c0` | `0x300` | 1 | name copy via strncpy, sets `+0x20` to 2, tails `f_700136c7d0` | body read (batch 161) |
| `0x700136d4a0` | 0xc | 0 | uses "`BatterStreamer`" | string in the body |
| `0x700136db4c` | 0xc | 0 | uses "`StackTempPoolClient`" | string in the body |
| `0x700136f3a0` | `0x104` | 1 | clamps the input and computes its acosf | body read (batch 161) |
| `0x7001375324` | `0x1c` | 1 | uses "`vector`" | string in the body |
| `0x700137a960` | `0x3f0` | 1 | uses "`NS60WXIGQ0ON179Z9X0YPOU29RHZTNHJHMIEK1T9`" | string in the body |

</details>
<details>
<summary><code>0x7001380000</code> to <code>0x70013bffff</code> · 53 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70013839d0` | `0x344` | 3 | uses "`NULL%d`" | string in the body |
| `0x7001383e80` | `0x2a4` | 2 | uses "Kinematics::Update() - `UPDATING` `UNINITIALIZED` `KINEMATICS` - stopped wit" | string in the body |
| `0x7001385220` | `0xb0` | 4 | uses "Kinematics::UpdateSkeletonOnly() - `UPDATING` `UNINITIALIZED` `KINEMATICS` -" | string in the body |
| `0x70013852d0` | `0x150` | 2 | loads PS4 Animation `AuxiliaryNodes`.txt, builds node table | body read (batch 162) |
| `0x7001385420` | `0xbc` | 1 | uses "`PS4/Animation/MlbPitchingCore_PATCH.xbn`" | string in the body |
| `0x7001385510` | `0x130` | 1 | sets mode 2 at global`+0xde8` and initialises allocator | body read (batch 162) |
| `0x7001385640` | `0xd0` | 1 | uses "Kinematics::CreateLoadHomeUmpIndexArrayAndAllocators() - already alloc" | string in the body |
| `0x7001385710` | `0x54` | 1 | uses "`Kinematics::SetLoadHomeUmpIndex() - bad home ump index %i >= %i` " | string in the body |
| `0x7001386480` | `0x1b0` | 1 | uses "`PS4/Animation/MlbPitchingCore_PATCH.xbn`" | string in the body |
| `0x700138690c` | `0xe4` | 3 | loads a pitching animation .xbn file by name | body read (batch 163) |
| `0x70013869f0` | `0x178` | 1 | uses "`PS4/Animation/MlbCrowdCore_PATCH.xbn`" | string in the body |
| `0x7001387350` | `0x10` | 0 | uses "`MainCoreAnimsPoolsClient`" | string in the body |
| `0x7001387360` | `0x1bc` | 0 | uses "`PS4/Animation/MlbMainCore_PROXY.xbn`" | string in the body |
| `0x7001387d58` | `0x158` | 2 | uses "`PS4/Animation/%s.ab`" | string in the body |
| `0x7001388140` | `0x350` | 1 | uses "`PROCESS %s`" | string in the body |
| `0x700138861c` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x7001389264` | `0xac` | 1 | uses "`Kinematics Jobs Thread`" | string in the body |
| `0x7001389310` | `0x200` | 0 | waits on the job flags at `+0xe60`, yielding the thread | body read (batch 163) |
| `0x70013897f0` | `0x38` | 2 | spins yielding the thread while byte `+0xa80` is set | body read (batch 163) |
| `0x7001389828` | `0x58` | 1 | stores a value at `+0xe88` and signals the condition | body read (batch 163) |
| `0x7001389880` | `0x48` | 1 | sets the byte flag at `+0xe78` and signals the condition | body read (batch 163) |
| `0x70013898c8` | `0x48` | 1 | sets the byte flag at `+0xe80` and signals the condition | body read (batch 163) |
| `0x7001389990` | `0x2d0` | 0 | uses "`KinThreadTrigger`" | string in the body |
| `0x700138b468` | `0x190` | 1 | uses "	`ReplayObjHiResRootKey [%.4f] pos:(%f, %f, %f) total: %d`  " | string in the body |
| `0x700138d690` | `0x140` | 1 | uses "`### Total size: %d bytes` " | string in the body |
| `0x700139b45c` | `0xe4` | 1 | uses "`NULL`" | string in the body |
| `0x700139f6f4` | `0x268` | 1 | scales the uint16 at `+0x2a` by 0.002 then takes sqrtf | body read (batch 164) |
| `0x700139f95c` | `0x268` | 1 | same 0.002 scaling and sqrtf using the uint16 field at `+0x48` | body read (batch 164) |
| `0x700139fe50` | `0x9a0` | 2 | uses "`BALLWU1`" | string in the body |
| `0x70013a1260` | `0x230` | 3 | array insert or resize using operator new[] and free | body read (batch 164) |
| `0x70013a21c0` | `0x700` | 1 | memset plus pool calls rebuild the container at `+0x78` | body read (batch 164) |
| `0x70013a2f60` | `0x144` | 2 | reallocates the buffer at `+0x78` unless `+0x58` equals `0x28a` | body read (batch 164) |
| `0x70013a5e88` | `0xe8` | 1 | lazily creates a thread and stores it at `+0xe20` | body read (batch 164) |
| `0x70013a5f88` | `0xbc` | 1 | allocates `0x178` bytes, memsets it and stores globals | body read (batch 164) |
| `0x70013a6684` | `0x88` | 4 | uses "`ReplayOn` " | string in the body |
| `0x70013a6720` | `0x13c` | 2 | uses "`ReplayOff` " | string in the body |
| `0x70013a6d50` | `0xf0` | 1 | uses "`none`" | string in the body |
| `0x70013a6e40` | `0xe8` | 1 | opens a file: strncpy path then `f_70018c66d0` in rbFS mode | body read (batch 164) |
| `0x70013a7580` | `0x220` | 1 | allocates a `0x48`-byte object, registers it, tails `f_700134e1bc` | body read (batch 164) |
| `0x70013a81c0` | `0x74` | 2 | allocates the array of `x1` elements with operator new[] | body read (batch 164) |
| `0x70013a8250` | `0x1c0` | 1 | uses "       `Our current anim is:%d with %d bones...` " | string in the body |
| `0x70013a8d1c` | `0xec` | 1 | lazily creates the thread kept at `+0xe20` | body read (batch 164) |
| `0x70013ac3e0` | `0x1c4` | 7 | copies the pose block with memcpy, size `x8` times four | body read (batch 164) |
| `0x70013ad320` | `0xb4` | 2 | uses "`KineCore_MT`" | string in the body |
| `0x70013ad67c` | `0x24` | 0 | copies a record with stride `+0x2c` and advances the cursor | body read (batch 164) |
| `0x70013ad704` | `0x1c` | 0 | copies `+0x2c` bytes from `x1+0x8`, advancing the cursor | body read (batch 164) |
| `0x70013ad720` | `0x20` | 0 | copies a record at negative stride from the `+0x20` cursor | body read (batch 164) |
| `0x70013add8c` | `0x18` | 0 | copies count times `0x40` bytes from `+0x60` to `x1+0x8` | body read (batch 164) |
| `0x70013ae33c` | `0x24` | 0 | copies the count(`+0x50`) times 16 bytes from `+0x68` | body read (batch 164) |
| `0x70013aed70` | `0x1cc` | 0 | converts the record table to angles with acosf then sinf | body read (batch 164) |
| `0x70013af7fc` | `0x318` | 2 | uses "`m_iTransitionLengthKCT_RS4 = %d` " | string in the body |
| `0x70013b9660` | `0x32a0` | 1 | large 3338-op pose solver using sinf and cosf | body read (batch 165) |
| `0x70013bfef8` | `0x418` | 1 | builds rotation from angle with sinf/cosf, mode 0xc branch | body read (batch 165) |

</details>
<details>
<summary><code>0x70013c0000</code> to <code>0x70013fffff</code> · 45 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70013c0310` | `0x690` | 1 | extracts Euler angles from a matrix using atan2f and asinf | body read (batch 165) |
| `0x70013c0c50` | `0x460` | 1 | builds a rotation from an angle using sinf and cosf | body read (batch 165) |
| `0x70013c25b0` | `0x4e0` | 2 | computes lengths between `0x60`-stride entries using sqrtf | body read (batch 165) |
| `0x70013c2a90` | `0x83c` | 3 | computes joint angle with acosf then rotates via sinf/cosf | body read (batch 165) |
| `0x70013c6b2c` | `0x414` | 1 | computes length with sqrtf then updates the `0x60`-stride entry | body read (batch 165) |
| `0x70013c6ff8` | `0x5a4` | 1 | checks flag byte `+0x114` then solves with sqrtf | body read (batch 165) |
| `0x70013c8d5c` | `0x284` | 2 | computes vec3 length with sqrtf against `x1+0x220` | body read (batch 165) |
| `0x70013c8fe0` | `0x294` | 3 | maps index through `+0x514` and computes length with sqrtf | body read (batch 165) |
| `0x70013c9274` | `0x4f0` | 3 | evaluates a joint angle with acosf, sinf and cosf | body read (batch 165) |
| `0x70013c9764` | `0x1f8` | 2 | computes an angle via asinf and powf | body read (batch 165) |
| `0x70013c995c` | `0x78c` | 1 | computes pose angles with acosf/sinf/cosf from `+0x240` | body read (batch 165) |
| `0x70013ca0e8` | `0xac0` | 1 | large angle solver, 678 ops, using acosf and sinf | body read (batch 165) |
| `0x70013caba8` | `0x3f0` | 2 | normalises direction from `+0x1e0` with sqrtf and -0.9375 | body read (batch 165) |
| `0x70013caf98` | `0x3f0` | 1 | normalises direction from `+0x120` with sqrtf and -0.9375 | body read (batch 165) |
| `0x70013cb800` | `0x4b0` | 2 | computes an angle with acosf then tails `f_70013bd564` | body read (batch 165) |
| `0x70013cbcb0` | `0x358` | 1 | applies a 1e-6 epsilon with acosf, tails `f_70013bd564` | body read (batch 165) |
| `0x70013cebb0` | `0xa14` | 1 | large record builder using sqrtf and six helpers | body read (batch 165) |
| `0x70013d09a0` | `0x1d0` | 1 | computes length with sqrtf from `+0x930`/`+0x938` | body read (batch 165) |
| `0x70013d496c` | `0x48c` | 1 | checks joint code >= 2 then solves with sqrtf | body read (batch 165) |
| `0x70013d53cc` | `0x15e8` | 1 | big joint solver, 1340 ops, using sqrtf | body read (batch 165) |
| `0x70013d69b4` | `0x404` | 1 | computes an angle via acosf and sqrtf for the joint entry | body read (batch 165) |
| `0x70013d6db8` | `0x670` | 1 | solves joint rotation with acosf, sinf and cosf | body read (batch 165) |
| `0x70013d7428` | `0x558` | 1 | computes an angle with acosf/sinf/cosf, stores at `+0x8` | body read (batch 165) |
| `0x70013d9eec` | `0xed4` | 1 | IK solver with sqrtf calling `f_70013dadc0` | body read (batch 165) |
| `0x70013daf70` | `0x1b8` | 1 | resolves joint entry from `+0x15f8` and normalises with sqrtf | body read (batch 165) |
| `0x70013dbd20` | `0x9d4` | 1 | solves with asinf, sinf and cosf plus sqrtf | body read (batch 165) |
| `0x70013dc7f8` | `0xa10` | 1 | pose solver using six helpers and sqrtf | body read (batch 165) |
| `0x70013dd770` | `0xa20` | 1 | final-stage solver, 620 ops, with sqrtf | body read (batch 165) |
| `0x70013de420` | `0x3f0` | 1 | computes a joint transform with sqrtf then tails `f_70013bcefc` | body read (batch 165) |
| `0x70013de9c0` | `0x1a0` | 1 | uses "`Unable to allocate memory for attribute '%s' in element %s!`" | string in the body |
| `0x70013deb60` | `0x980` | 1 | uses "`Expected > but got '%c' instead for element <%s/>!`" | string in the body |
| `0x70013df510` | `0x2f0` | 2 | uses "`Bad control character 0x%02x not allowed by XML standard!`" | string in the body |
| `0x70013df800` | `0xa40` | 1 | uses "Unable to expand string buffer to %d bytes!" | string in the body |
| `0x70013e0260` | `0x230` | 3 | uses "`Character entity "`%s`" not terminated under parent <%s>!`" | string in the body |
| `0x70013e0490` | `0x190` | 3 | uses "`Unable to expand string buffer to %d bytes!`" | string in the body |
| `0x70013e0620` | `0x460` | 2 | uses "`Expected '>' after '%c' for element %s, but got '%c'!`" | string in the body |
| `0x70013e12b0` | `0xd0` | 7 | mini-XML code | strings name the library |
| `0x70013e16b0` | `0x40` | 4 | duplicates a string with strlen, alloc and strcpy | body read (batch 166) |
| `0x70013e16f0` | `0xd0` | 1 | formats text with vsnprintf into `0x100` buffer then duplicates it | body read (batch 166) |
| `0x70013ec618` | `0x13c` | 1 | uses "    `MAGS: (%5.3f, %5.3f, %5.3f, %5.3f)` " | string in the body |
| `0x70013f3190` | `0x29c` | 1 | grows a vector: allocates, copies elements, frees old | body read (batch 166) |
| `0x70013f342c` | `0x14` | 1 | uses "`vector`" | string in the body |
| `0x70013f526c` | `0x780` | 1 | uses "Right elbow twisting too much" | string in the body |
| `0x70013f6030` | `0xe38` | 3 | uses "`batting_ik.pose`" | string in the body |
| `0x70013f7664` | `0x1c` | 1 | uses "`vector`" | string in the body |

</details>

## Shapes

These functions have no string and no symbol. The shape is read from the generated C: a getter loads a field and returns it, a forwarder tail-calls another function, an empty stub returns at once. They are counted here; listing them one by one would run to thousands of rows.

| Shape | Count | Meaning |
|---|---|---|
| unknown | 8568 | no simple shape; counted with its caller only |
| tailcall | 549 | tail-calls another function |
| setter | 488 | writes a field |
| dispatch | 373 | calls through a table |
| empty | 348 | returns immediately; an empty virtual hook |
| thunk | 246 | jumps through a function pointer |
| getter | 194 | reads a field and returns it |
| const | 78 | returns a constant |
| trap | 12 | unreachable trap (an assert stub) |

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
