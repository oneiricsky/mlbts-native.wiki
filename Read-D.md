`_Generated` by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._

`_Tags`: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region D: 8,732 functions read from their own code (806 confirmed by a string or a named callee, 7,888 inferred from the operations, 38 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x7001000000</code> – <code>0x700103ffff</code> · 375 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70010017bc` | PXP slot 49: gated on the `+0x42c` byte; 2084 lines with 19 indirect calls | I |
| `0x70010036e8` | PXP slot 22: compares `+0x68` twice, then calls `f_7001042228` through the `+0x998` sub-object | I |
| `0x7001003a30` | PXP slot 67: "`StealRunnerGoes`" handler; 178 lines built around a `0xfe` record | C |
| `0x7001003cbc` | PXP slot 72: hit-call record builder for the `HitCallRecords`, `HitPrediction` and `FinalOut` lines | C |
| `0x7001006310` | PXP slot 71: "`BaseResultOut`" handler; 1530 lines with three trap sites | C |
| `0x70010079f0` | PXP slot 70: 1613-line handler in the e4 and fe helper cluster; 1335 ops elided | I |
| `0x7001009210` | `x0` == 4 dispatch into a long 4912-op handler | I |
| `0x700100927c` | PXP slot 69: keeps the high 32 bits of `x1` and re-passes them to `f_7000d1cd98` after the first call | I |
| `0x7001009764` | PXP slot 68: 708-line handler keyed on the `+0xa4` field and ending in `f_70018450e8` | I |
| `0x700100a200` | PXP slot 17: "`Strikeout`" handler; 1033 lines with 20 indirect calls | C |
| `0x700100b150` | PXP slot 18: builds a `0xc1`-keyed record from `+0x118` and calls `f_700104013c` and `f_70010389d8` | I |
| `0x700100b29c` | PXP slot 63: two-way mode compare, then the `f_70000c4650` and `f_700032a000` helper pair | I |
| `0x700100b558` | PXP slot 64: dispatches slot 0 with a `0xcf` record and calls `f_7001041d7c` and `f_7001041e14` | I |
| `0x700100b628` | PXP slot 65: passes `+0x2f4` to `f_7001041ac0`, then dispatches through `+0x68` | I |
| `0x700100b690` | PXP slot 66: 735-line handler starting from `+0x68` and calling the dd4, d16 and 104 helpers | I |
| `0x700100c18c` | PXP slot 16: intentional-walk handler; clears the walk script phrases then logs `IntentionalWalk` | C |
| `0x700100c9c4` | PXP slot 26: 556-line handler starting from the `+0x68` mode word; 444 ops elided | I |
| `0x700100d228` | PXP slot 73: 21-line forwarder dispatching slot `+0x10` with a `0x69` selector and `x1` = 0 | I |
| `0x700100d268` | PXP slot 76: mode-word handler reaching `f_70010390a4` and `f_7001041ac0` through the `+0x998` sub-object | I |
| `0x700100d510` | PXP slot 77: dispatches with a `0x36` selector and stores the returned id at `+0x264` | I |
| `0x700100d56c` | PXP slot 81: mode-word handler over the `+0x998` sub-object calling `f_70010390a4` and `f_7001041d7c` | I |
| `0x700100d788` | PXP slot 85: 509-line handler that forwards `x1` and calls `f_70018450e8` and `f_700185be70` | I |
| `0x700100de38` | PXP slot 96: builds a `0x74`-keyed record from `+0x3a8` and calls four f_7001039xxx helpers | I |
| `0x700100e018` | PXP slot 95: "`TagOutBetweenBases`" handler; ends by comparing a returned count with 3 | C |
| `0x700100e6f4` | PXP slot 94: passes the `+0x2e70` field to `f_70010387e4` and `f_7000e4a320` | I |
| `0x700100e7a4` | PXP slot 93: calls `f_700032a130` with a `0xcb`-keyed record, then `f_700103de8c` | I |
| `0x700100e8b0` | PXP slot 106: forwards the `+0x998` sub-object to `f_700181c83c` then dispatches its slot `+0x50` | I |
| `0x700100e958` | PXP slot 107: dispatches `+0x1c0` then compares the result with the `+0x6b8` counter | I |
| `0x700100eb7c` | PXP slot 105: "`CatchLinerInfielder`" handler; two trap sites and 530 ops elided | C |
| `0x700100f620` | PXP slot 98: dispatches `+0x1c0` and calls the f_700103f5xx and `f_7001038c7c` helpers | I |
| `0x700100fdc8` | PXP slot 97: sets two 1-valued flags and calls `f_700103d3c0` and `f_70010377e0` via `+0xda0` | I |
| `0x700100ff5c` | empty function, 5 lines: prologue and return only; slot 99 of the PXP vtable | I |
| `0x700100ff60` | PXP slot 128: builds a `0x8c`-keyed record and calls `f_700103d424` and `f_700103fe8c` | I |
| `0x700100fff8` | PXP slot 118: saves four arguments then calls `f_70002803f0`, `f_7000281480` and `f_700104b2a4` | I |
| `0x7001010100` | PXP slot 117 thunk: tail-calls slot `+0x10` with the `+0x3850` buffer and the `+0x264` count | I |
| `0x7001010128` | PXP slot 116: dispatches slot `+0x10` with a `0x98` selector carrying the `+0x29c` field | I |
| `0x7001010174` | PXP slot 115: same forwarder shape as slot 116 with a `0x21` selector and the `+0x288` field | I |
| `0x70010101c0` | PXP slot 114: reads the `+0x660` member into `f_70000c38a0`, then runs the commentary dispatch | I |
| `0x70010102d8` | PXP slot 112: dispatches `+0x1c0` and calls the d16 and d18 helpers plus `f_7000dd9d48` | I |
| `0x7001010504` | PXP slot 113: 24-line forwarder dispatching slot `+0x10` with a `0x10a` selector | I |
| `0x7001010550` | PXP slot 89: builds a `0x41` record and calls the `f_700103f37c` and `f_700103fe8c` group | I |
| `0x7001010828` | PXP slot 111: forwards a `0x117`-keyed record to `f_7001039778` and `f_7000e43c00` | I |
| `0x700101091c` | PXP slot 110: hands the caller's `+0x8` field to `f_70010389d8` through the `+0x998` sub-object | I |
| `0x7001010a40` | PXP slot 109: four-argument forwarder into `f_70002803f0` and `f_7000281480` | I |
| `0x7001010b38` | PXP slot 124: dispatches a `0x55`-keyed record with a null `x2` into `f_7000e4b978` and `f_7000e4b258` | I |
| `0x7001010bbc` | PXP slot 125: reads `+0x4c0` and the `+0x4c4` float and forwards them in a `0x84` record | I |
| `0x7001010c80` | PXP slot 108: mode-word handler using the `+0x998` sub-object and the c1230 and 0329ec4 helpers | I |
| `0x7001010fa8` | PXP slot 92: two-way mode compare then `f_700103f218` and `f_7001042228`, with three trap sites | I |
| `0x70010111b0` | PXP slot 91: `CatcherBlockInfoHandler` - handles a catcher block, reading the `+0x487` flag | C |
| `0x7001011664` | PXP slot 90: passes the `+0x258` field to `f_7000d42e6c` after `f_70005e8594` | I |
| `0x70010116e8` | PXP slot 88: mode-word handler over the `+0x998` sub-object calling `f_7000d1ea3c` and `f_7000349ad8` | I |
| `0x7001011974` | PXP slot 87: walks `+0x6a8` twice to the `+0x1730` table and forwards `x1`, same shape as `MiLB` slot 87 | I |
| `0x7001011bf8` | PXP slot 86: "`HitByPitch`" handler; stages a `0xe9` record at `sp-0x8c` | C |
| `0x7001011fc8` | PXP slot 84: "`SubPitcher`" handler; 919 lines with 749 ops elided and 10 indirect calls | C |
| `0x7001012d7c` | PXP slot 83: dispatches `+0xe8`, then runs `f_70002e2348` and the e44008 helper | I |
| `0x700101311c` | PXP slot 82: packs the `+0x84` and `+0x174` fields into a stack record and dispatches, `0x62` form | I |
| `0x7001013190` | PXP slot 80: mode-word handler over the `+0x998` sub-object calling `f_7001037730` | I |
| `0x7001013698` | PXP slot 78: touches the `+0x2b0` and `+0x2b4` words and calls `f_7001039778` and `f_700103973c` | I |
| `0x700101388c` | PXP slot 79: 513-line handler over the `+0x998` sub-object ending in a pointer test at `x19`+offset | I |
| `0x7001014044` | PXP slot 75: mode-word handler that dispatches slot 0 and calls the f_70010397xx pair | I |
| `0x700101432c` | PXP slot 74: 493-line commentary handler in the f_7001039xxx cluster; 363 ops elided | I |
| `0x7001014a7c` | PXP slot 25: clears the `+0x45f` byte and runs the `+0x998` sub-object path | I |
| `0x7001014de4` | PXP slot 23: 2545-line handler starting from `f_70003d08b8` with 30 indirect calls | I |
| `0x7001017448` | PXP slot 24: 3746-line handler calling `f_7000e43d54` and branching on its result being 1 | I |
| `0x700101acf0` | PXP slot 28: 1100-line handler reading a 16-bit `+0x30` field of a stack record; 918 ops elided | I |
| `0x700101bd5c` | PXP slot 21: "`PitcherHit`" handler; gates on `+0x402` and reads the `+0x4fc` float | C |
| `0x700101bf5c` | PXP slot 61: foul-result handler gating on `+0x3d8` and comparing `+0x240` with 9 | C |
| `0x700101c600` | PXP slot 33: returns early when `+0x433` or `+0x3e6` is set, else runs the `0x130` case | I |
| `0x700101c814` | PXP slot 19: "`BaseHitOutfield`" handler; writes the `+0x3f2` byte after the commentary dispatch | C |
| `0x700101d9b0` | PXP slot 38: mode-word handler; ends testing bit 1 of the `+0x118` byte | I |
| `0x700101dc7c` | PXP slot 27: runs only when the `+0x3ed` byte is set; indexes the object with `0x2f0c` | I |
| `0x700101e270` | PXP slot 37: reads the `+0x660` object and calls the c1230 and 0329xxx helper set | I |
| `0x700101ea48` | PXP slot 36: clears the `+0x44e` halfword then calls `f_7001042aac` and `f_700104be24` | I |
| `0x700101ec5c` | PXP slot 34: 688-line twin of `MiLB` slot 34, gated on `+0x3530` and `+0x3cd`, ending in `f_70018450e8` | I |
| `0x700101f6b0` | PXP slot 35: the other 665-line twin of slot 34, same `+0x3530` gating and `f_70018450e8` tail | I |
| `0x70010200b0` | PXP slot 14: twin of `MiLB` slot 14, gated on `+0x416` and `+0x402` and calling `f_70005e6b40` | I |
| `0x7001020330` | PXP slot 55: "`Misplay`" handler; reads the `+0x4bc` float and writes `+0x240` and `+0x1e0` | C |
| `0x7001020fb0` | PXP slot 20: runs when `+0x477` is set and compares the `+0x1dc` and `+0x118` counters | I |
| `0x700102159c` | PXP slot 44: mode-word handler taking the `x4` and `x5` pair as an argument on the stack | I |
| `0x70010218bc` | PXP slot 39: "`StealResultThrow`" handler; early-out at `+0x204` == 1, sets `+0x23c` | C |
| `0x7001022090` | PXP slot 43: picks between "`RunnerScores`" and "`RunnerScoresWinning`" for a run-scoring play | C |
| `0x700102319c` | PXP slot 45: 758-line handler carrying `x4` and the `+0x68` mode word through the update | I |
| `0x7001023d00` | PXP slot 42: switches on (`x3` - 4) and ends testing the `+0x130` halfword via `f_7000ddded8` | I |
| `0x70010254cc` | PXP slot 32: "`CatchFly`" handler; 995 lines with 814 ops elided | C |
| `0x70010263c0` | PXP slot 46: dispatches `+0x1c0` then calls `f_7001042228` and `f_700103973c` | I |
| `0x7001026cd0` | PXP slot 104: mode-word handler over the `+0x998` sub-object; calls `f_7000e4b978` and `f_7001039778` | I |
| `0x70010271cc` | PXP slot 103: calls `f_7000d1cd78` first, then works through the `+0x998` sub-object | I |
| `0x7001027504` | PXP slot 102: two-way mode handler that also calls `f_70016703f0` and `f_70010390a4` | I |
| `0x7001027790` | PXP slot 101: "`GreatStop`" handler; forwards the mode-word flag as `x1` to `f_7001042228` | C |
| `0x7001027a00` | PXP slot 100: uses the `+0xda0` object and a cleared stack record; calls `f_7000dd9d48` | I |
| `0x7001027d0c` | PXP slot 48: builds a `0x8b`-keyed record and calls `f_700103e350` in the e43 and feb group | I |
| `0x7001028124` | PXP slot 57: dispatches `+0x30` then logs through `f_70003df4b8`, the fade-state printer | I |
| `0x7001028588` | PXP slot 58 thunk: loads `+0x3a8` and tail-calls slot `+0x300` of the object it reaches | I |
| `0x70010285ac` | PXP slot 59: 333-line handler reading the `+0x43e` flag, calling `f_7000dd5544` and `f_7001039778` | I |
| `0x7001028aac` | PXP slot 56: switches on (`x1` - 1) with an upper bound of 7 into the `f_70010396fc` path | I |
| `0x7001028e0c` | PXP slot 60: indexes a pointer by (`x1` & 1) and returns the boolean from `f_7000d199c0` | I |
| `0x70010294a0` | PXP slot 41: runs only when `+0x394` equals 1, then calls `f_70005e6b40` with `0x2e2` | I |
| `0x70010298b4` | PXP slot 40: gated on the `+0x3d5` byte; calls `f_7000ed2780` and `f_7000ed5528` | I |
| `0x7001029d88` | PXP slot 127: mode-word handler forwarding `x1` and calling `f_7000e4d760` and `f_7000dd8b60` | I |
| `0x700102a194` | copies the 32-byte block at `x1` (`+0x0`, `+0x10`, `+0x18`) into `+0x2fe8`/`+0x2ff0`/`+0x2ff8` of the object at... | I |
| `0x700102a238` | turns the `+0x68` float into the 0/1 argument of `f_700181c83c` for the sub-object at `+0x998`, then se... | I |
| `0x700102a2b0` | tail-call thunk into `f_7000e472cc`, the `FielderMissedCatchHandler` event-buffer clear | C |
| `0x700102a2b4` | loads the PXP audio bank (PXP.MRK/TBL/CTL/SKX) into the audio marker pool; PXP vtable slot 10 | C |
| `0x700102a400` | big play-event handler calling `f_7000e488fc` No Doubt Home Run | C |
| `0x700102aee4` | switches on the 16-bit id at `+0x8` (`0x5d`/`0xf8`/`0x312`) | I |
| `0x700102af50` | large id switch over `0x1c6`..`0x2a6` ending in tail `f_70003df4b8` | I |
| `0x700102b184` | forwards `x1`'s `+0xf20`, `+0xf28` and `+0xf30` fields to `f_70003d556c`, `f_70003d557c` and `f_70003d558c` on... | I |
| `0x700102b1d8` | `ReloadSaveData` handler: checks the load gate `f_70005398c0` then reloads `PXP_SAVE.BIN` through f_7... | C |
| `0x700102b3f4` | pxpSave handler: opens `PXP_SAVE.BIN` with `f_70003d5a00` and writes it out with `f_70003d5aa0`; slot 13 | C |
| `0x700102b508` | tests the word at `x2` and jumps into the tail call of the fade handler `f_70003df4b8` with `x1` = 1 (s... | I |
| `0x700102b5c8` | memsets base`+0x356c` with `0xff` for `0x2e4` bytes then inits | C |
| `0x700102b76c` | when bit 0 of `x2` is set, calls `f_70003e5560` with `x2`>>32 and reads the byte at `+0x472` (slot 122) | I |
| `0x700102b80c` | computes a magic-number reciprocal of `x2` (`0xa771` multiply, `0xb9` divisor) and calls `f_70003d8e38` w... | I |
| `0x700102b87c` | chatter event handler: 130 virtual calls and the "`[Chatter Registered By Tsunami]`" log; largest... | C |
| `0x7001033850` | half-inning change: clears the defensive-lineup, pitcher-intro and sub-intro script phrases and t... | C |
| `0x70010362a0` | replay-vault lookup (slot 51): walks the catalog by index and reports a missing entry through f_7... | C |
| `0x7001036820` | replay-vault handler (slot 50): dispatches the `+0x1c8` virtual then `f_70010ad2c0`, with 11 indirect... | I |
| `0x7001036d1c` | PXP vtable slot 30: dispatches the `+0x1c0` virtual then runs `f_700103e350`, `f_70010377e0` and f_7001... | I |
| `0x7001037150` | extracts bits 5..31 of `+0x254` and compares with `0xc35` | I |
| `0x7001037168` | dereferences the `+0x180` chain and compares with `0xc35` | I |
| `0x70010371e4` | calls `f_70019c7c24`(1 or 2) after `f_70019c7290`, tests `+0x4` | I |
| `0x7001037220` | returns low 16 bits of `f_70006d69e0`, clamped to `0x13` | I |
| `0x7001037244` | returns 1 when `+0x328` is non-negative and equals `x1` | I |
| `0x7001037258` | calls `f_7001822a34`/`f_7001822a8c`, comparing a stack object | I |
| `0x70010372f4` | queries `f_7000dd4280`(1) then `f_7000dd41dc`(0) via `f_7000dcfcd4` | I |
| `0x70010373ac` | same query variant ending in `f_7001822db0` | I |
| `0x700103746c` | checks `f_7000dd4280`(1)/`f_7000dd41dc`(0) and returns `x19` | I |
| `0x7001037520` | for `x2` <= 1 and `+0x428` set calls `f_7000674c50` with `x3`+1 | I |
| `0x70010375d0` | same shape calling `f_7000674f9c` with `x3`+1 | I |
| `0x7001037680` | queries `f_7000dd4280`(1)/`f_7000dd41dc`(0) and returns 3 | I |
| `0x7001037730` | forwards `x1`/`x2` to `f_7000dd4280` and returns bit 0 | I |
| `0x7001037764` | calls `f_70010377e0`, and on 3 `f_700074bad0` plus `f_70007464c8` | I |
| `0x70010377e0` | 44-caller dispatcher on `f_7001824b74`() using byte table `0xcb2` | I |
| `0x7001037970` | clamps `x1` to at most 3 | I |
| `0x7001037980` | clamps `x1` to at most 4 | I |
| `0x7001037990` | reads `+0x818` and indexes by `f_7000d1e7b8` result, caps 4 | I |
| `0x70010379e0` | clamps `x1` into the range 1..14 | I |
| `0x7001037a00` | returns `x1` when it is 2 or 3, else fallback | I |
| `0x7001037a18` | checks `+0x428` then drives `f_70006e2b10`/`f_70006e2f54` from `+0x68` | I |
| `0x7001037ca4` | when `+0x428` set, tails `f_7001812590`(`0xffff`,`0xffff`) | I |
| `0x7001037cc0` | maps `x1` through 7/15/23 thresholds to 1..4 | I |
| `0x7001037cf4` | flags `+0x314`: 0 when 1..10, 1 when above 10 | I |
| `0x7001037d10` | loops calling `f_7001843da0` and `f_700183bb44` per index | I |
| `0x7001037d88` | dereferences `+0x6b8` then reads the `+0x68` dword | I |
| `0x7001037da8` | selects element `0x6ae`/`0xd6f` in table `+0x900`, reads `+0x8` | I |
| `0x7001037ddc` | reads dword from table `+0xee4` indexed by `x1` (<=18) | I |
| `0x7001037dfc` | calls `f_700183eafc`(`x1`+8, `0x54`) then tails `f_7001037e44` | I |
| `0x7001037e44` | float scoring via `f_700185a230` compared with 9.0 and 6.0 | I |
| `0x700103815c` | same float helper compared with 9.0/5.0, returns 2 | I |
| `0x7001038288` | reads the `f_700066cdf0` `+0x18` slot then calls `f_7000455dc0` | I |
| `0x700103835c` | returns the 7-bit field at `+0x2` of `x1` | I |
| `0x7001038374` | tests bits 16..22 of `+0x0` against `0xe0000` | I |
| `0x7001038394` | compares (>>23)&`0x3f` with (>>12)&0xf of `+0x0` | I |
| `0x70010383b8` | returns bits 23..28 of the dword at `+0x0` | I |
| `0x70010383d0` | returns bits 12..15 of the dword at `+0x0` | I |
| `0x70010383e8` | decodes bitfields from `+0x0`/`+0x4` and scales via `f_700185a230` | I |
| `0x7001038498` | decodes the same bitfields, multiplies a float, converts to int | I |
| `0x7001038530` | reads the `f_700066cdf0` `+0x18` slot then calls `f_7000455dc0` | I |
| `0x7001038604` | same `+0x18` slot read with more branches, ends `f_7000455dc0` | I |
| `0x70010387e4` | returns 1 when `+0x8` is 11 or 13 | I |
| `0x700103883c` | classifies the float at `+0x560`, returning `0x38` or 0 | I |
| `0x7001038880` | returns 2 or 3 from a float comparison against 20.0 | I |
| `0x7001038990` | returns 0/1 from two float comparisons against 20.0 | I |
| `0x70010389b0` | reads flags `+0x3f7`/`+0x3f8` and the count at `+0x394` | I |
| `0x70010389d8` | clamps `x1` to at most 2 | I |
| `0x70010389f4` | reads dword from table `+0xf30` indexed by `x1` (<=22) | I |
| `0x7001038a14` | queries script var 5 and thresholds 99/79 | I |
| `0x7001038a7c` | queries var 6 twice and reports 2 or 3 | I |
| `0x7001038abc` | for `x1` <= 8 tests `f_7000e45720` then reads `+0x14d4` | I |
| `0x7001038c68` | clamps the 16-bit `x1` to at most 13 | I |
| `0x7001038c7c` | returns `x1`&`0xffff` unless its low 2 bits are set, then 4 | I |
| `0x7001038c90` | clamps the 16-bit `x1` to at most 6 | I |
| `0x7001038ca4` | clamps the 16-bit `x1` to at most 5 | I |
| `0x7001038cb8` | clamps the 16-bit `x1` to at most 11 | I |
| `0x7001038ccc` | clamps the 16-bit `x1` to at most `0x1f` | I |
| `0x7001038ce0` | clamps the 16-bit `x1` to at most `0x1f` | I |
| `0x7001038cf4` | maps 16-bit `x1` through 3/6/9 thresholds to 1..4 | I |
| `0x7001038d28` | returns `x1`&`0xffff` unless its low 2 bits are set, then 4 | I |
| `0x7001038d3c` | clamps the 16-bit `x1` to at most 7 | I |
| `0x7001038d50` | clamps the 16-bit `x1` to at most 11 | I |
| `0x7001038d64` | sums bytes `+0x6b3` and `+0xd74` from the `+0x820` object | I |
| `0x7001038d88` | returns 0 when `+0x483` set, else inverts the next field | I |
| `0x7001038dc4` | clamps the dword at `+0x468` to at most 4 | I |
| `0x7001038df4` | indexes the `+0xf8c` dword table by `f_70000aa3f0`()&`0xff` (<=2) | I |
| `0x7001038e30` | queries script var `0x3f`, returning 1 or 2 | I |
| `0x7001038e54` | var `0x13` == 4 branch driving `f_7000dd8440` and `f_7000446900` | I |
| `0x70010390a4` | calls `f_70018659a8`/`f_7001865984` and clears the sign bit | I |
| `0x70010390d8` | queries three f_7001865x helpers then `f_7000dd8cb0` | I |
| `0x700103913c` | maps the `+0x37c` values 1/2 to 1 and -1 | I |
| `0x7001039158` | compares `f_7000203b5c` with `x1` then calls `f_7000206020` | I |
| `0x70010391ec` | clamps the byte `x1` to at most 9 | I |
| `0x7001039200` | switch on `f_7000e48eb0`()-1 (<=6) writing a stack byte | I |
| `0x7001039380` | walks `+0x660`, calls `f_70000c1230`(3) and `f_7000329d48` | I |
| `0x70010395c8` | walks `+0x660` via `f_70000c4720` and returns count+1 | I |
| `0x70010396fc` | returns the non-negative 16-bit field at `+0x9c` | I |
| `0x700103973c` | calls `f_7000dd8c10`(0) and returns the non-negative result | I |
| `0x7001039778` | var `0x13` == 6 branch looping the list at `x19` | I |
| `0x7001039844` | reads `+0x998` via `f_700181a6bc` then the 16-bit `+0x9a` field | I |
| `0x7001039890` | returns the 7-bit field at `+0x84` | I |
| `0x70010398d0` | maps (>>9)&`0x7f` of `+0x74` into `0x41`..`0x54` | I |
| `0x7001039900` | reads the 4-bit field at `+0x74` bits 38..41 minus 1 | I |
| `0x7001039960` | reads the pointer at `+0xda8` then a 16-bit via `f_7001824f80` | I |
| `0x7001039a00` | returns the 4-bit field at `+0x20` bits 4..7 minus 1 | I |
| `0x7001039a40` | tests bits 4..7 of `+0x20` against their shift | I |
| `0x7001039a64` | tests `f_70000a8dd0` then compares a 64-bit value | I |
| `0x7001039b08` | returns the 12-bit field at `+0x8c` bits 2..13 | I |
| `0x7001039b48` | var `0x13` == 6 branch calling `f_700065c1f0` | I |
| `0x7001039bc0` | returns the 6-bit field at `+0x74` bits 42..47 | I |
| `0x7001039bfc` | returns bit 0 of `f_700079bfa0` | I |
| `0x7001039c20` | reads `+0x70` then formats via `f_700183aa1c`/`f_70003e92f4` | I |
| `0x7001039cc4` | queries var `0x13` and calls `f_70003e92f4` with `x19`+2 | I |
| `0x7001039d2c` | reads the 7-bit field at `+0x8c` bits 14..20 and range-checks | I |
| `0x7001039d88` | double-indexed byte lookup at `+0xcc2` by `x1`(<=4)/`x2`(<=9) | I |
| `0x7001039ec0` | walks `+0x660` then calls `f_700032a000`/`f_700032af00` | I |
| `0x7001039fa0` | switches on `x1` 6/7/8 and tests `+0xa4` against `0x32` | I |
| `0x7001039ff4` | for `x1` <= 8 dispatches vtable `+0x208`, defaulting to `0x12` | I |
| `0x700103a270` | same `+0x208` vtable dispatch path, comparing floats | I |
| `0x700103a2f4` | maps the 7-bit field at `+0x76` into `0x12`..`0x2f` | I |
| `0x700103a35c` | clamps `x1` into the range `0x12`..`0x2f` | I |
| `0x700103a378` | computes a modulo of `+0x2f4` and reads a byte at `+0x1` | I |
| `0x700103a3fc` | same modulo indexing, clamping the resulting byte to 11 | I |
| `0x700103a474` | same modulo indexing, returning whether the byte is non-zero | I |
| `0x700103a4e8` | adds floats, returns a 0/1 comparison result or 4 | I |
| `0x700103a56c` | when `+0x84` is 3, compares the float at `+0x55c` with 10.0 | I |
| `0x700103a634` | checks `+0x84`==3, `+0xa0`>2 and float `+0x55c` vs 25.0 | I |
| `0x700103a6a0` | maps a float by 30/20/15 thresholds to 1..3 | I |
| `0x700103a710` | tests the float at `+0x57c` against 0.1 and 3.0 | I |
| `0x700103a738` | converts a float to int, divides it and filters to `0x4b0`..`0x513` | I |
| `0x700103a7a8` | returns `x1-0x4b0` when `x1` exceeds `0x513` | I |
| `0x700103a7b8` | tests `x1-0x5dc` against `0xd3` | I |
| `0x700103a7c8` | when `+0x42a` clear, indexes a table by `f_700185bcf0`()-6 | I |
| `0x700103a808` | when `+0x42a` clear, branches on `f_700185bcf0` | I |
| `0x700103a944` | virtual dispatch at vtable `+0x30` then `f_700181a6bc` | I |
| `0x700103a9cc` | builds the `+0x18` slot via `f_70017cd44c`/`f_70017cd4c8` | I |
| `0x700103aa38` | reads rotated flags at `+0x7c`, classifies byte by `0x10`/`0x40` range | I |
| `0x700103aadc` | clamps `x1` into 0..4 and returns it | I |
| `0x700103aaf8` | clamps `x1` into 0..7 | I |
| `0x700103ab14` | clamps `x1` to `0x84`, returns 0 when flag `+0x428` clear | I |
| `0x700103ab3c` | maps `x1` through 0xf and 0xa thresholds to 0..4 | I |
| `0x700103ab88` | clamps `x1` into 0..0xa | I |
| `0x700103aba4` | selects `LD32[+0x668]` or `+0x66c` by `+0x68`, else clamps `0x1a` | I |
| `0x700103abec` | maps `f_7000e43d54` result keeping `0x1d`..`0x22`, else minus `0x18` | I |
| `0x700103ac14` | picks `LD32[+0x670]` by field `+0x68`, clamps to `0x13` | I |
| `0x700103ac6c` | maps `x1` via `0x64`, `0x50`, 0xf thresholds to small enum | I |
| `0x700103ad18` | builds a 32-bit mask from `x1` and dispatches by switch | I |
| `0x700103ad80` | queries state `0x13`, branches on byte 6, calls `f_7000e4a178` | I |
| `0x700103ae48` | gates on byte `+0x428`, then reads `LD16[ptr+0x54]` after `f_700183aab0` | I |
| `0x700103aea8` | reads attribute `0x16` of object, maps `x2`>4 to 3 | I |
| `0x700103af14` | reads attribute `0x16` as float, returns int plus one | I |
| `0x700103af7c` | when `f_70010377e0` returns 1, reads attribute via `f_700183eafc` | I |
| `0x700103afdc` | dispatches on state `0x13` byte 6 to `f_7000e41780` and `f_700181c83c` | I |
| `0x700103b35c` | returns flag `+0x428`, else tests `x1` equals 1 | I |
| `0x700103b378` | classifies sign-extended 16-bit `x1` by `0xf9f`/`0xbb8` into 0..11 | I |
| `0x700103b444` | sign-extends low 16 bits of `x1` and floors at zero | I |
| `0x700103b45c` | on flag `+0x42a`, queries state `0x13` and reads an attribute bool | I |
| `0x700103b528` | on flag `+0x42a`, state `0x13` query then returns 0 or 1 | I |
| `0x700103b680` | on flag `+0x42a`, state `0x13` query, compares attribute bytes | I |
| `0x700103b7f4` | compares `f_7000e4a7c4` float result against 0.4 and 0.35 | I |
| `0x700103b8a0` | on flag `+0x42a` queries state `0x13`, returns attribute enum | I |
| `0x700103ba58` | with non-null `x1`, checks flag `+0x428` and bounds attribute | I |
| `0x700103bb44` | reads attribute 0, returns 0xf or 0 by comparison | I |
| `0x700103bbe4` | checks flag `+0x428` then attribute comparison, returns value | I |
| `0x700103bc58` | on flag `+0x42a` queries state `0x13` and a derived attribute | I |
| `0x700103bda8` | compares `f_700185a230` output with 0.5 after loading 0.001 | I |
| `0x700103bed0` | evaluates `f_700185a230` over 0.001 thresholds, returns `0x11` fallback | I |
| `0x700103c108` | clears flag `+0x428` path, queries state 0 and compares floats | I |
| `0x700103c2c8` | maps `x1` via `0x63`, `0x59`, `0x13` thresholds to small enum | I |
| `0x700103c364` | maps `x1` via `0xc8` and `0xaf` thresholds, returns 1 or 2 | I |
| `0x700103c3d4` | maps `x1` via `0x45` and `0x3b` thresholds to 1..7 | I |
| `0x700103c460` | returns `LD64[+0x2ec8]` when byte `+0x2ec0` set and `x1` valid | I |
| `0x700103c4ac` | forwards four arguments through `f_7000dcfcd4` to `f_7000dd061c` | I |
| `0x700103c53c` | reads attribute `0x1c` of object`+0x30`, returns bool | I |
| `0x700103c58c` | reads attribute `0x32` as float, converts to int | I |
| `0x700103c5fc` | reads attribute `0x2b` of object`+0x30`, returns 0..2 | I |
| `0x700103c68c` | clamps `x1` into 0..0xb | I |
| `0x700103c6a8` | returns 1 when `x1` above 2, else 0 | I |
| `0x700103c6b4` | clamps `x1` into 0..0xb | I |
| `0x700103c6d0` | maps `x1` via 9 and 6 thresholds to 0..4 | I |
| `0x700103c71c` | reads attribute 0xc as float, returns its int value | I |
| `0x700103c75c` | returns min(`x1`, `0x1e`) | I |
| `0x700103c76c` | clamps `x1` to `0x190`, zero when flag `+0x428` clear | I |
| `0x700103c794` | reads attribute 0xa, then returns parity bit of result | I |
| `0x700103c940` | maps `x1` via `0x135` and `0x12b` thresholds to 0..13 | I |
| `0x700103ca2c` | clamps `x1` to `0x29`, zero when flag `+0x428` clear | I |
| `0x700103ca54` | maps `x1` via 0xf, 9, 1 thresholds to 0..5 | I |
| `0x700103cac0` | returns min(`x1`/`x2`, 4) gated by flag `+0x428` | I |
| `0x700103cb08` | indexes 9-wide groups over `x2` divide, returns 0xf fallback | I |
| `0x700103cb64` | clamps `x1` to `0x24`, zero when flag `+0x428` clear | I |
| `0x700103cb8c` | maps `x1` via `0x27` and `0x22` thresholds to 0..8 | I |
| `0x700103cc28` | clamps `x1` to `0x1a`, zero when flag `+0x428` clear | I |
| `0x700103cc50` | compares `f_700185a230` output against 0.3, returns 4 fallback | I |
| `0x700103ccf4` | compares `f_700185a230` output with 1.5, returns 2 | I |
| `0x700103cdc8` | evaluates `f_700185a230` over 0.01 and 2.0, returns 0 | I |
| `0x700103cfc0` | compares `f_700185a230` output with 0.225 | I |
| `0x700103d01c` | reads attribute `0x13` as float, returns int value | I |
| `0x700103d05c` | returns min(`x1`, `0x1c`) | I |
| `0x700103d06c` | maps `x1` via `0x383`, `0x2ed`, `0x2c` thresholds to 0..6 | I |
| `0x700103d0fc` | reads attribute `0x13`, returns 0 unless value differs from 5 | I |
| `0x700103d1b8` | on flag `+0x42a` returns bool after state `0x13` attribute read | I |
| `0x700103d258` | on flag `+0x42a` returns sign-extended 16-bit attribute | I |
| `0x700103d33c` | clamps `x1` into 1..8 | I |
| `0x700103d358` | clamps `x1` into 0..5 | I |
| `0x700103d36c` | clamps `x1` into 0..5 | I |
| `0x700103d388` | indexes table at `+0xff0` by `LD32[+0x118]`, returns bit test | I |
| `0x700103d3b0` | returns the inverse of bit 0 of the word at `+0x118` (1 when that bit is clear) | I |
| `0x700103d3c0` | calls `f_7000d1cd78` then `f_70002059d0`, returns byte plus one | I |
| `0x700103d3e4` | looks up slot in table `+0xda0`, calls `f_700184aecc` with `x2`=4 | I |
| `0x700103d424` | state-7 dispatcher calling `f_70007679f4`, `f_700076760c`, `f_70007679b4` | I |
| `0x700103d868` | gates on flag `+0x429`, maps `f_700074bad0` result to 3 or 4 | I |
| `0x700103d8e8` | clears out param, on state 1 calls `f_700074bad0` and `f_70007464c8` | I |
| `0x700103d970` | gates flag `+0x428`, dispatches `f_7000744e84` or `f_7000745edc` by state | I |
| `0x700103dab0` | tests `f_70000a8f20` bit, then calls `f_70003fe200` and `f_7000405808` | I |
| `0x700103db90` | state-1 dispatcher calling `f_7000745e70`, `f_70007467b0`, `f_7000745f48` | I |
| `0x700103dd6c` | clears flag `+0x428` path, calls `f_7001824b74` and `f_7001853010` | I |
| `0x700103ddf8` | with flag `+0x428` set calls `f_7001853010` with stack out param | I |
| `0x700103de70` | clamps `x1` into 0..0xd | I |
| `0x700103de8c` | computes vector magnitude with sqrtf over three components | C |
| `0x700103e140` | validates float pair then returns `0x10e` sentinel | I |
| `0x700103e1a4` | queries state `0x13` then walks pointer at `x19`+0 | I |
| `0x700103e270` | queries state `0x13` then walks pointers, compares result | I |
| `0x700103e350` | forwards to `f_7000dcfcd4` then tail-calls `f_7000dd061c` | I |
| `0x700103e374` | gets object, calls `f_7000e41810` with 1, forwards to `f_7000dd061c` | I |
| `0x700103e3e8` | when `f_70010377e0` returns 1, compares `f_700185bb90` with `0x11` | I |
| `0x700103e43c` | combines bytes `+0x400` and `+0x418` with `+0x23` and `+0x24` flag | I |
| `0x700103e47c` | gates on flag `+0x428` then calls `f_70007679b4` with 1 or 2 | I |
| `0x700103e4cc` | clamps `x1` into 0..7 | I |
| `0x700103e4f4` | reads attribute `0x1b` through `f_700183eafc` after `f_700183ac90` | I |
| `0x700103e56c` | on state 1 reads attribute `0x1b` and bounds result | I |
| `0x700103e600` | on flag `+0x42a` queries state `0x13`, returns larger value | I |
| `0x700103e698` | on flag `+0x42a` walks state `0x13` table, returns stored value | I |
| `0x700103e828` | returns min(`x1`,`0x65`) unless flag `+0x428` exceeds it | I |
| `0x700103e850` | on flag `+0x42a` reads attribute after state `0x13` query | I |
| `0x700103e8f8` | on flag `+0x42a` returns 0 or a state-derived value | I |
| `0x700103e9a4` | on flag `+0x42a` walks state `0x13` tables, returns bool | I |
| `0x700103ebdc` | on flag `+0x42a` returns 0 or computed 16-bit value | I |
| `0x700103ed98` | on flag `+0x42a` returns equality test of state value | I |
| `0x700103ef58` | on flag `+0x42a` dispatches attribute reads, returns 0xf default | I |
| `0x700103f218` | jump table on `x1`+1, returns min(`LD32[+0x11a0]`, 5) | I |
| `0x700103f2a0` | calls `f_7001678648` then compares `LD32[+0x8]` with `0x13` | I |
| `0x700103f2c4` | virtual call slot `+0xc0`, maps result with `0x60b7` fallback | I |
| `0x700103f34c` | reads bytes `+0x490` and `+0x491`, returns 1 or `+0x491` | I |
| `0x700103f37c` | state-1 path calls `f_700074bad0` and `f_70008e0510`, `f_70008e1848` | I |
| `0x700103f420` | state query then `f_7000745e70` and `f_70007464c8` chain | I |
| `0x700103f488` | queries state `0x13`, returns 0 unless byte 6, uses `f_70010377e0` | I |
| `0x700103f568` | returns min(`LD32[+0x32c]`, `0x11`) | I |
| `0x700103f57c` | returns min(`x1`, `0x11`) | I |
| `0x700103f590` | virtual call slot `+0xc0` then maps result to a category | I |
| `0x700103f6d8` | virtual call slot `+0x30`, then `f_700181a6bc` on object`+0x998` | I |
| `0x700103f70c` | reads field at `+0x998`, then attribute `0x3b` via `f_700183bb94` | I |
| `0x700103f754` | virtual `+0x30` then attribute compare at `+0x998`, returns 0 or 1 | I |
| `0x700103f808` | reads attribute `0x3b`, tests `0x59` and `0x31` ranges | I |
| `0x700103f8a8` | reads byte `+0xa` of attribute object, maps via `0x59`/`0x31` to 3/4 | I |
| `0x700103f928` | reads attribute object, returns bool from `0x31` threshold | I |
| `0x700103fa00` | calls `f_7001868fd4` then compares float result with 0.5 | I |
| `0x700103faac` | reads attribute, maps result via `0x5a` to 4 or 5 | I |
| `0x700103fb38` | reads attribute 8, maps via `0x59`/`0x13` to 1 or 2 | I |
| `0x700103fc00` | reads attribute 0, returns bool beyond `0x31` | I |
| `0x700103fc88` | returns 1 when `x1` equals 2 | I |
| `0x700103fc94` | clamps `x1` into 0..2 | I |
| `0x700103fcb0` | clamps `x1` into 0..0xb | I |
| `0x700103fccc` | clamps `x1` into 0..2 | I |
| `0x700103fce8` | clamps `x1` into 0..6 | I |
| `0x700103fd04` | clamps `x1` into 0..6 | I |
| `0x700103fd20` | clamps `x1` into 0..6 | I |
| `0x700103fd3c` | clamps `x1` into 0..`0x45` | I |
| `0x700103fd58` | clamps `x1` into 0..6 | I |
| `0x700103fd74` | clamps `x1` into 0..`0x19` | I |
| `0x700103fd90` | clamps `x1` into 0..0xb | I |
| `0x700103fdac` | gates flags `+0x428` and `+0x42a` then queries table `+0xda8` | I |
| `0x700103fe54` | adds `x2` to `+0x1670` or `+0x1674` by field `+0x68`, clamps 0xb | I |
| `0x700103fe8c` | clamps `LD32[+0x3f0]` to 1..0xd | I |
| `0x700103feb8` | looks up slot at `+0xda0` and reads attribute after `f_700181c83c` | I |
| `0x700103ff94` | reads attribute `0x1b`, returns whether value positive | I |
| `0x700103ffe4` | returns min(`x1`, 6) | I |
| `0x700103fff4` | returns min(`x1`, 6) | I |

</details>
<details>
<summary><code>0x7001040000</code> – <code>0x700107ffff</code> · 779 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001040004` | maps `x1` through 1, 2, 3 cases to 0..3 | I |
| `0x7001040028` | virtual call slot `+0x138` with 3, then `0x2d` compare | I |
| `0x700104013c` | validates `x1` in 1..3 then virtual call and `0x2d` compare | I |
| `0x7001040230` | looks up slot `+0xda0`, virtual call, compares with `0x2d` | I |
| `0x70010402fc` | reads attribute 0xc, returns bool vs `0x5e` and `0x2c` | I |
| `0x70010403f0` | reads attribute 5 and returns 5 as fallback | I |
| `0x70010404cc` | reads attribute 0, returns bool vs `0x5e` and `0x31` | I |
| `0x7001040570` | walks `+0xda0` slot table, derives an attribute-based result | I |
| `0x700104094c` | returns 2 when `x1` above `0x17`, else calls `f_7001868fd4` | I |
| `0x70010409e8` | clamps `x1` into 0..0xa | I |
| `0x7001040a04` | compares `f_700185a230` output with 0.2 | I |
| `0x7001040a60` | multiplies `f_700185a230` result by constant, returns int | I |
| `0x7001040ad8` | compares `f_700185a230` output with 0.5 and 0.225, returns 2 | I |
| `0x7001040e1c` | compares `f_700185a230` output with 0.5, returns 2 | I |
| `0x7001041178` | compares `f_700185a230` output with 0.4, returns 4 | I |
| `0x7001041214` | compares `f_700185a230` output with 0.7 and 0.5 | I |
| `0x7001041270` | compares `f_700185a230` output with 0.4, returns 2 | I |
| `0x700104139c` | compares `f_700185a230` output with 0.4, returns 0 | I |
| `0x700104146c` | compares `f_700185a230` output with 0.4, returns 0 | I |
| `0x700104153c` | maps `x1` via `0x63`, `0x31`, `0x1d` thresholds to 0..4 | I |
| `0x7001041588` | maps `x1` via `0x82`, `0x78`, `0x59` thresholds to 0..6 | I |
| `0x70010415f0` | returns min(`x1`,`0x65`) unless flag `+0x428` set | I |
| `0x7001041610` | maps `x1` via `0x59` and `0x4f` thresholds to 1..9 | I |
| `0x70010416bc` | clamps `x1` to `0xc8`, zero when flag `+0x428` clear | I |
| `0x70010416e4` | classifies `x1` with `0x38`/`0x3a` and `x1`-4 range, flag gated | I |
| `0x7001041710` | maps `x1` via 0, 4, 9 thresholds to 0..3 | I |
| `0x7001041748` | on flag `+0x428` queries state `0x13`, calls `f_7000767580` and `f_7000dd68d4` | I |
| `0x700104186c` | wraps `f_7001041748` behind state `0x13` check, returns 0 or 1 | I |
| `0x7001041908` | on flag `+0x428` queries state `0x13` then `f_7000767580` path | I |
| `0x7001041a10` | wraps `f_7001041908` behind a state query, returns value | I |
| `0x7001041ac0` | returns min(`x1`, `0x12`) | I |
| `0x7001041ad0` | returns min(`x1`, 0xa) | I |
| `0x7001041ae0` | virtual `+0x30` then tests high bits at `+0x998` | I |
| `0x7001041b6c` | calls `f_70002845bc` then `f_700027c760`, returns bit 0 | I |
| `0x7001041b90` | tests field `+0x8c` equals -2 and `+0x194` equals 1 | I |
| `0x7001041be4` | checks field `+0x68`, calls `f_7000d1cd98` then slot-table lookups | I |
| `0x7001041cf0` | when `+0x68` is zero, calls `f_70017651d0` and reads byte `+0x16` | I |
| `0x7001041d2c` | reads 2-bit field at ptr`+0x70`, returns whether it is 1 | I |
| `0x7001041d7c` | returns min(`x1`, `0x65`) | I |
| `0x7001041d8c` | clamps `x1` into 0..9 | I |
| `0x7001041da8` | clamps `x1` into 0..5 through `f_7000dcfcd4` result | I |
| `0x7001041e14` | maps `x1` via `0x14` and 0xa thresholds to 0..2 | I |
| `0x7001041e90` | returns min(`x1`, 0xb) | I |
| `0x7001041ea0` | clamps `x1` into 0..2 | I |
| `0x7001041ebc` | walks records at `+0x718` and calls `f_70013f0574` | I |
| `0x70010420a8` | checks bytes `+0x2` and `+0x3` then compares float at `x1+0x38` | I |
| `0x70010420f0` | calls `f_70013f0574` over an `x1`-indexed vector table | I |
| `0x7001042228` | slot-table lookup at `+0xda0` then `f_70006aba2c` and `f_70006abb94` | I |
| `0x7001042328` | same slot-table walk keyed by index 9 | I |
| `0x7001042428` | clamps `x1` into 0..3 | I |
| `0x7001042444` | dispatches on `x1` values 1..3 calling `f_7001042328` | I |
| `0x7001042510` | queries state 4 and compares with `LD32[+0x2f4]` | I |
| `0x7001042540` | queries state 4, returns (byte-1) bounded by 9 | I |
| `0x700104256c` | clamps `x1` into 0..7 | I |
| `0x7001042588` | increments `+0x1670`/`+0x1674` by `x2` unless `x1` equals 1 | I |
| `0x70010425d8` | gates flag `+0x428`, queries state, calls `f_7000767844` | I |
| `0x70010426a4` | small `x1` and flag `+0x428` then `f_700185d9b0` after slot lookup | I |
| `0x7001042750` | slot lookup `+0xda0` then `f_700185d9b0` with out params | I |
| `0x70010427d4` | gates flag `+0x428` then calls `f_7000767094`, sign-adjusts result | I |
| `0x700104282c` | virtual call slot `+0xf8` with argument 1 | I |
| `0x70010428dc` | guards on flag `+0x428`, looks up entry from table `+0xda0` | I |
| `0x7001042970` | negates 16-bit result of `+0x998` lookup | I |
| `0x7001042a10` | resolves id via `f_7001824b74` then five init helpers | I |
| `0x7001042aac` | rounds float then tests 500 and 414 bounds | I |
| `0x7001042b78` | bounded index at most 8 accessor calling five helpers | I |
| `0x7001042c48` | same at most 8 accessor with longer per-entry work | I |
| `0x7001042e64` | tests entry in 8-slot pointer array, returns bool | I |
| `0x7001042eb0` | passes 0,1,2 list to `f_7001a50134`, returns flag | I |
| `0x7001042ee0` | switch on (`x0`-1) at most 5 then tail-calls `f_70003e92f4` | I |
| `0x70010430d0` | forwards `x1` to `f_70003e92f4` as `x0` when `x1` is `0x99` or less; otherwise returns without calling | I |
| `0x70010430e8` | sign-extends 16-bit result, compares with 2000 | I |
| `0x7001043114` | returns `x1` when at most 3, else `x8` | I |
| `0x7001043124` | reads int at `+0x698` indexed by query result | I |
| `0x7001043168` | stores value at `+0x250` when at most 99 | I |
| `0x7001043184` | returns `x1` when at most 4, else zero | I |
| `0x7001043190` | null-checked field read, result capped at 6 | I |
| `0x7001043218` | maps `f_7000e4ab68` result to 6 or value+1 | I |
| `0x7001043250` | counts then sorts record array with qsort | C |
| `0x700104367c` | bounded (`x3` at most 1) accessor using flag `+0x428` | I |
| `0x7001043734` | bounded accessor, `+0xda0` lookup then `f_7000674870` | I |
| `0x70010437ec` | selects `x1`-1, `x1` or `x1`+8 by range | I |
| `0x7001043814` | maps difference `x2`-`x1` to codes 20 to 23 | I |
| `0x7001043850` | bit test then slot-10 query `f_70006e8350` | I |
| `0x70010438a4` | slot-10 query `f_70006e84b0` scaled by 0.1 | I |
| `0x7001043a54` | slot-10 query builds packed constant | I |
| `0x7001043cb8` | reads byte from slot-10 query, compares 11 | I |
| `0x7001043d10` | slot-10 query `f_70006e60b0`, byte vs 11 | I |
| `0x7001043d88` | slot-10 `f_70006e85f8` query, float result | I |
| `0x7001043e54` | slot-10 `f_70006e6270` query, byte vs 11 | I |
| `0x7001043eac` | slot-10 `f_70006e4a40` query, byte vs 11 | I |
| `0x7001043f24` | slot-10 `f_70006e8408` query, float result | I |
| `0x7001044010` | flag `+0x428` guarded walk of record array | I |
| `0x7001044140` | same guarded array walk, larger stack frame | I |
| `0x70010442a0` | `+0xda0` lookup then byte `+0x47`, default `0xffff` | I |
| `0x7001044368` | same `+0xda0` and `+0x47` lookup defaulting `0xffff` | I |
| `0x7001044430` | same `+0xda0` and `+0x47` lookup defaulting `0xffff` | I |
| `0x70010444f8` | `+0xda0` lookup then two helper calls | I |
| `0x7001044594` | `+0xda0` lookup, single helper `f_7000ddab9c` | I |
| `0x7001044624` | same `+0xda0` lookup with `f_7000dcfcd4` | I |
| `0x70010446b4` | large per-player routine, out-param via `x29`-4 | I |
| `0x7001044bd4` | range ladder on id returning small code | I |
| `0x7001044e6c` | `+0x998` and `+0x50` container walk, five helpers | I |
| `0x7001045080` | queries id 19 and branches on value 6 | I |
| `0x7001045170` | guarded (flag `+0x428`) builder `f_700182e2f4` | I |
| `0x70010454ec` | walks vtable slot `+0x30` of resolved object | I |
| `0x70010455cc` | queries id 4 then virtual dispatch slot `+0xc0` | I |
| `0x7001045668` | guarded predicate over `f_7001853010` | I |
| `0x700104570c` | forwards two args to `f_700076edf0`, masks bit0 | I |
| `0x700104572c` | null-guarded `f_7000ddd68c` call returning bit | I |
| `0x7001045758` | default-1 query, result+2 capped at 5 | I |
| `0x7001045794` | guarded byte getter chaining two helpers | I |
| `0x70010457cc` | reads id at `+0x6a0` then `+0x50` container | I |
| `0x700104586c` | `+0xda0` container walk through four helpers | I |
| `0x7001045e00` | walks `x3` list calling six container helpers | I |
| `0x70010462b4` | compares field `+0x4bc` with argument | I |
| `0x70010462e0` | allocates `0x800`-byte buffer, converts, frees | C |
| `0x7001046420` | null-guarded two-call query of `f_700074244c` | I |
| `0x7001046480` | returns min(`x1`, 21) | I |
| `0x7001046490` | returns min(`x1`, 16) | I |
| `0x70010464a0` | returns min(`x1`, 30) | I |
| `0x70010464b0` | validates object then queries `f_7001844d48` twice | I |
| `0x7001046610` | builds array then sorts it with qsort | C |
| `0x7001046a40` | `+0xda0` container walk querying slot via `f_70006e6270` | I |
| `0x7001046ecc` | reads byte `+0x486` then `+0x143e` offset table | I |
| `0x7001047234` | maps `f_7000e43d54` result 0..1 to boolean | I |
| `0x700104725c` | compares counters `+0x730` and `+0x710` when state not 2 | I |
| `0x70010472c8` | bounded (`x2` at most 9) query reading byte `+0xa2` | I |
| `0x7001047344` | checks list length at `+0x8` against 9 | I |
| `0x7001047468` | returns min(`x1`, 7) | I |
| `0x7001047478` | converts id through three `f_7000d1` help | I |
| `0x7001047784` | sets the `+0xf8` virtual (`x1` = 1) on the `f_7000dcfcd4` object then calls `f_7001041908`; shared by Cat... | I |
| `0x7001047800` | reads int at `+0x9e0`, forwards to `f_70001e23d8` | I |
| `0x70010478d4` | indexes pointer array then reads float at `+0x30` | I |
| `0x7001047a2c` | indexes pointer array then reads int at `+0x18` | I |
| `0x7001047a9c` | `+0x998` lookup then tail `f_700184b840` with 11 | I |
| `0x7001047ad0` | iterates `+0xda8` list calling six helpers | I |
| `0x7001047c00` | builds vector with operator new, tail `f_7001047fdc` | C |
| `0x7001047fdc` | queries `+0x3b8` with key 50, defaults 5 | I |
| `0x7001048038` | compares counters `+0x234` and `+0x118` | I |
| `0x7001048050` | compares `+0x2f4` with query `f_700076ed30` | I |
| `0x7001048088` | mode-5 query, converts float with 11.0 | I |
| `0x70010480d0` | mode-9 query, converts float with 13.0 | I |
| `0x7001048118` | mode-0 query, converts float with 16.0 | I |
| `0x7001048160` | zeroes field then three-call id conversion | I |
| `0x7001048228` | subtracts the float at `+0x38` from the one at `+0x30` of the object at *(`x8+0x718`) and stores the re... | I |
| `0x7001048310` | tests counters `+0x574` and `+0x578`, returns 3 | I |
| `0x700104835c` | flag `+0x428` guard, tail `f_7001812590` with `0xffff` | I |
| `0x7001048390` | flags guard, call chain through `f_700180ef20` | I |
| `0x7001048514` | queries id 19, dispatches unless value 8 | I |
| `0x70010485b4` | reads flag bit 7 of `+0x25` in object | I |
| `0x700104863c` | validates pointer at `+0xf10` then two queries | I |
| `0x70010486a8` | computes float from `+0x35a0` field, returns 86 | I |
| `0x70010487e4` | tests flags `+0x428` and `+0x42a`, calls `f_7001835570` | I |
| `0x70010488c8` | same two-flag test with negated result | I |
| `0x70010489cc` | returns `x1` when at most 9, else `x8` | I |
| `0x70010489dc` | maps value through 99 and 89 thresholds | I |
| `0x7001048a88` | returns 0.332 or 0.664 by compare at `+0x18` | I |
| `0x7001048ad8` | returns `x1` when at most 7, else `x8` | I |
| `0x7001048ae8` | adds list count, caps result at 10 | I |
| `0x7001048b2c` | resolves object via `f_70000aa160` then `+0x998` | I |
| `0x7001048cb8` | queries id 19, compares 6, two helpers | I |
| `0x7001048e40` | reads nested `+0x168` and `+0x10c`, clamps index | I |
| `0x7001048e88` | resolves game object then reads byte `+0xa0` | I |
| `0x7001048fdc` | predicate chain over four helpers, returns 1 | I |
| `0x700104909c` | tests `+0x68` then walks container with helpers | I |
| `0x7001049310` | maps value through 165 and 150 thresholds | I |
| `0x70010493dc` | bounded (at most 8) virtual dispatch slot `+0x208` | I |
| `0x7001049494` | combines queries 1 and 2, compares 2 | I |
| `0x70010495c0` | indexes `0x2d8`-stride array, compares `+0xdd0` | I |
| `0x7001049684` | resolves object then calls `f_700143bf44` with `0xc371` | I |
| `0x70010497e8` | compares float result with 0, returns 10 | I |
| `0x7001049900` | reads object at `+0x660`, four subsystem calls | I |
| `0x70010499bc` | reads count at `+0x50` with key 7, caps 5 | I |
| `0x70010499fc` | guarded query, mode 17 or 28 by bit | I |
| `0x7001049b20` | maps small integer ladder to 10 or 11 | I |
| `0x7001049bbc` | maps value 1 to 4 to code 1, 3 or 4 | I |
| `0x7001049c00` | returns `x1` or `x1`-1 for values up to 8 | I |
| `0x7001049c14` | large switch (`x3` at most 6) driven by `f_70006b56c0` | I |
| `0x700104a510` | parses text with atoi, writes two out-params | C |
| `0x700104a6ec` | extracts 9-bit field `+0x74`, tests 150 | I |
| `0x700104a730` | reads pointer at `+0x1118`, uses constant `0x10b0` | I |
| `0x700104a970` | guarded id-19 query with four helpers | I |
| `0x700104aab0` | guarded id-19 walk through `f_70018263f8` | I |
| `0x700104abdc` | tests pointer at `+0xfd0` for null | I |
| `0x700104abf4` | returns bit0 of `f_700066c4f0` | I |
| `0x700104ac0c` | bounded guarded query returning 3 or 4 | I |
| `0x700104aca8` | queries mode then walks `+0x350` list | I |
| `0x700104b154` | reads int pair `+0x544` and `+0x54c` after validations | I |
| `0x700104b228` | maps value through 105, 99 and 69 thresholds | I |
| `0x700104b2a4` | queries `+0x18` array, returns 8 when empty | I |
| `0x700104b3a0` | same `+0x18` query, returns 4 when count at most 1 | I |
| `0x700104b430` | reads record at `+0x30`, three list helpers | I |
| `0x700104b550` | same `+0x30` record walk with five helpers | I |
| `0x700104b6c0` | returns `x1` capped at 11 when flag set | I |
| `0x700104b6d8` | guarded slot-5 query returning byte or 11 | I |
| `0x700104b754` | guarded slot-5 query via `f_70006e4f80` | I |
| `0x700104b79c` | same slot-5 query defaulting to 11 | I |
| `0x700104b818` | two slot-5 queries returning 12 on match | I |
| `0x700104b8b8` | slot-10 queries returning 12 when greater | I |
| `0x700104b954` | slot-5 query via `f_70006e5140` | I |
| `0x700104b9a0` | slot-10 query via `f_70006e5140` | I |
| `0x700104b9e8` | slot-10 query via `f_70006e4810` | I |
| `0x700104ba34` | tests mode bit 16 via `f_70006e1ae0` | I |
| `0x700104ba60` | tests mode bit 4 via `f_70006e1ae0` | I |
| `0x700104ba8c` | tests mode bit 17 via `f_70006e1ae0` | I |
| `0x700104babc` | tests mode bit 11 via `f_70006e1ae0` | I |
| `0x700104baec` | tests mode bit 3 via `f_70006e1ae0` | I |
| `0x700104bb18` | tests mode bit 6 via `f_70006e1ae0` | I |
| `0x700104bb44` | tests mode bit 2 via `f_70006e1ae0` | I |
| `0x700104bb70` | tests mode bit 0 via `f_70006e1ae0` | I |
| `0x700104bb9c` | tests mode bit 12 via `f_70006e1ae0` | I |
| `0x700104bbc8` | tests mode bit 15 via `f_70006e1ae0` | I |
| `0x700104bbf4` | tests mode bit 10 via `f_70006e1ae0` | I |
| `0x700104bc24` | tests mode bit 7 via `f_70006e1ae0` | I |
| `0x700104bc50` | tests mode bit 1 via `f_70006e1ae0` | I |
| `0x700104bc7c` | tests mode bit 9 via `f_70006e1ae0` | I |
| `0x700104bcac` | tests mode bit 18 via `f_70006e1ae0` | I |
| `0x700104bcdc` | tests mode bit 5 via `f_70006e1ae0` | I |
| `0x700104bd0c` | computes `x1`+2x2+3x3+4x4 clamped to 10 | I |
| `0x700104bd38` | returns min(`x1`, 10) with floor 0 | I |
| `0x700104bd54` | returns min(`x1`, 11) with floor 0 | I |
| `0x700104bd70` | walks `+0x900` list while `+0x2f4` set | I |
| `0x700104be24` | computes float from `+0x28` and `+0x30`, caps 70 | I |
| `0x700104bef4` | maps values 8 to 13 to codes 0, 8-10 | I |
| `0x700104bf20` | two predicate guards then four subsystem calls | I |
| `0x700104bfe4` | large guarded builder using `0xffff` sentinel | I |
| `0x700104c080` | returns 0 unless `f_70003de770` on the object at `x0+0x18` yields more than `0x12c` (slot 11) | I |
| `0x700104c0e0` | walks the array ending at `x20` in 4-byte steps, calling `f_700104ccf0` and `f_700104d0a0` for each ele... | I |
| `0x700104ccf0` | computes element index from pointer difference | I |
| `0x700104d0a0` | compares two float fields, stores winner at `+0x4` | I |
| `0x700104d218` | initialises `+0x5238` sub-object then tail `f_700104d2ec` | I |
| `0x700104d2ec` | resets `+0x50e0` and `+0x54e4` state, ends in memset | C |
| `0x700104da1c` | vtable slot 0: stores vtable pointer, resets `+0x5700` | I |
| `0x700104db7c` | `GameCrowdSound` destructor: calls `f_700104da1c` (its slot 0 constructor) then the base-class teardo... | C |
| `0x700104dba0` | allocates the `0x5830`-byte `GameCrowdSound` object with `f_70003d3d50` and runs its class init f_700... | C |
| `0x700104dbe8` | updates `+0x2cd8` state with two helpers | I |
| `0x700104e0ac` | sets up the sub-object at `+0x51fc` then registers a voice through `f_70005e6830` with `x3` = 1 (slot 2) | I |
| `0x700104e140` | loads the stadium SFX bank `STADIUMSFX` (MRK/TBL/CTL/SKX) on top of the `YELLS`, `CHANTS` and `CROWD_R`... | C |
| `0x700104ee50` | slot 22: when the flag byte at `+0x511a` is set, runs the audio state machine at `+0x998` and the voi... | I |
| `0x700104f15c` | guarded (`+0x511a`) cleanup tail-calling `f_70003e83fc` | I |
| `0x700104f1d4` | slot 23: when the `+0x511a` flag is set, stops the crowd voices via `f_7000dd4448` and `f_7000dd4474` | I |
| `0x700104f39c` | MLBAudio `PostGame` initialiser: dispatches the `+0x50` virtual, then `SCREAM` (`f_7001aa2720`) and f_700... | C |
| `0x700104f490` | loads the `YELLS` audio bank (`YELLS`.MRK/TBL/CTL/SKX) into the audio marker pool | C |
| `0x700104f5e4` | loads the `CHANTS` bank (`CHANTS`.MRK/TBL/CTL/SKX) with its `CHANT` marker table into the audio m... | C |
| `0x700104f708` | loads the `CROWD_REACTIONS` bank (mrk/tbl/ctl/skx) with its `REACT` marker table into the marker... | C |
| `0x700104f860` | crowd fade machine: switches on the event id (2..`0x3e`) between `Fade_Handler_Fade_In`/Fade_Out_2_... | C |
| `0x7001050000` | clears `+0x60` field after call `f_70003eb818` | I |
| `0x7001050030` | updates the `Crowd_Stream_CC` stream voice using `+0x64` and `+0x5054`, then clears the word at `+0x54f4` | C |
| `0x7001050200` | virtual dispatch via `+0xc8` on `+0x5135` object | I |
| `0x7001050288` | copies "`[MODE: MOMENTS]`" into the label at `x2+0x4f6` and stores a value at `+0x5194` | C |
| `0x700105034c` | announces the half inning: fades with 0.25f (`0x3e800000`) and keys the string at `x2+0x50ec` for the... | C |
| `0x7001050608` | builds the half-inning key with sprintf("`[I%dH%d]`"), memsets the buffer and starts... | C |
| `0x7001050780` | initialises `+0x50ec` sub-object, calls state predicate | I |
| `0x7001050814` | resets the `CROWD_POS_01` emitter slot at `x2+0x50ec`, clears its `+0x68` byte and copies the... | C |
| `0x7001050a3c` | large update of `+0x50d0` block, sets byte `+0x5f` | I |
| `0x70010515d8` | commercial-fade-out stop handler: ignores events whose `+0x8` code is not 6 and calls `f_70003d94e0`/... | C |
| `0x7001051b50` | selects the `CR_ANTIC_NEG_01` anticipation cue for the `CROWD_POS_01` emitter and copies the bank... | C |
| `0x7001052040` | reads flag `+0x64` of `+0x50b4` sub-object | I |
| `0x7001052094` | reads `+0x511a` flag, sets byte `+0x513c` | I |
| `0x700105215c` | sets the flag byte at `+0x513c` to 1 | I |
| `0x700105216c` | copies model type from `+0x310` to byte `+0x51` | I |
| `0x70010521c8` | updates state block `+0x5118` with six helpers | I |
| `0x700105271c` | guarded `+0x511a` block calling four dda helpers | I |
| `0x7001052970` | handles a quick-manage sim result: switches on the event and logs the matching `QuickManageSimResu`... | C |
| `0x7001052dd4` | guarded `+0x511a` sequence plus `f_70003d6ca0` | I |
| `0x7001053064` | guarded switch on byte value 1 to 5 | I |
| `0x7001053150` | compares argument `0x23b` and range `0xcb000` | I |
| `0x70010531d4` | copies two ints into `+0x90` and `+0x94` of `+0x5118` | I |
| `0x7001053330` | compares codes `0x166` and `0x164` against `+0x5118` | I |
| `0x70010534d4` | clears byte `+0x5153` when code is 11 | I |
| `0x70010534ec` | switches on the event id at *`x1` (0xb..`0x3e`) and tail-calls `f_7001053540`, `f_70003e98c0` or `f_700105`... | I |
| `0x7001053540` | end-of-game handler: sets the `CROWD_POS_04`/`CROWD_DIS_04` emitters and plays the "`[END GAME]`"... | C |
| `0x7001053aa4` | writes 0 into the flag byte at `+0x5154` | I |
| `0x7001053ab0` | clears `+0x5154`, sets the byte at `+0x69` and tail-calls `f_70003e97f4` on the `MLBAudio PostGame` obj... | C |
| `0x7001053acc` | crossfades the `CROWD_DIS_03` cue into `CROWD_DIS_04` through `f_700105c398` and `f_70003d83f8` | C |
| `0x7001053e04` | picks `CROWD_DIS_02` or `CROWD_DIS_04` from the `+0x25c` counter and copies the bank name with strncpy | C |
| `0x7001053f88` | stores pointer at `+0x50ec`, clears byte `+0x3b` | I |
| `0x7001053fe8` | builds the `CR_ANTIC_POS`/`NEG_02` and _04 anticipation cue set and calls the f_700167xxxx voice... | C |
| `0x70010549d0` | foul-ball handler: works on the `+0x5119` flag and plays the "`Foul Ball`" crowd cue through f_7001... | C |
| `0x7001054b78` | guarded `+0x511a` update calling five helpers | I |
| `0x7001054d7c` | guarded update of `+0x50d0` block, flag `+0x48` | I |
| `0x70010550dc` | selects `CR_ANTIC_NEG_03` for the `CROWD_POS_03` emitter and drives the reaction voice with 14 vi... | C |
| `0x7001055990` | returns whether the `CR_ANTIC_NEG_03` cue for `CROWD_POS_03` started, copying the bank name with... | C |
| `0x7001055d14` | virtual dispatch via `+0xf0` then five helpers | I |
| `0x7001056080` | only for event code 4: sets the `+0x5118` flag and starts the `CR_ANTIC_NEG_04` cue | C |
| `0x700105639c` | uses index at `+0x700` and flag `+0x42` | I |
| `0x7001056528` | guarded (`+0x34`) update clearing `+0x708` | I |
| `0x70010567ec` | stores 0 into the `+0x5154` flag byte (event-clear stub) | I |
| `0x70010567f8` | increments counter `+0x51bc` when code is 8 | I |
| `0x7001056818` | resets `+0x51d0`, dispatches code 5 to 40 | I |
| `0x7001056870` | starts the `ENCOURAGE` cue: clears the entry at `+0x5230` and calls `f_70003e83fc` with a `0x400`-byte... | C |
| `0x700105703c` | issues manual playback stop after logging | C |
| `0x70010571f8` | guarded `+0x511a` branch calling `f_70003d83f8` with 13 | I |
| `0x70010572a4` | sets flags `+0x68` and `+0x1c` on `+0x50d0` block | I |
| `0x70010574b0` | plays "`Post Pitch - Organ-Drums`" on the `CROWD_POS`/`CROWD_DIS` emitter reached through the obj... | C |
| `0x7001057970` | two byte guards then call chain carrying `0x14` | I |
| `0x7001057a24` | reads pointer at `+0x5742` and scales by 0.5 | I |
| `0x7001057b10` | handles event index 6, flag `+0x1a` of `+0x5118` | I |
| `0x7001057c70` | drives the `CROWD_POS_03` emitter with the `CROWD_DIS_02` cue, copying the name and updating its... | C |
| `0x7001058070` | copies int argument into field `+0x5750` | I |
| `0x7001058080` | gates on byte `+0x512d` then runs 423-op update | I |
| `0x70010583b4` | when `f_70000a7fa0` allows it, copies the `CROWD_DIS_02` bank name into the emitter at `x2+0x515b` | C |
| `0x700105846c` | starts the `CROWD_DIS_03` cue on the `CROWD_POS_03` emitter, gated on the byte at emitter offset... | C |
| `0x70010587e8` | sets byte `+0x5137`, tests `+0x5119`, calls `f_70003d83f8` | I |
| `0x700105885c` | dispatch: routes the cue byte at `+0x5145` through `f_70001b21d8` and `f_700105ee70` using the voice at... | I |
| `0x70010589d4` | copies dword `+0xc` to `+0x5214`, tails `f_700105f7a4` | I |
| `0x70010589f0` | virtual call through slot `+0xf8`, tests low bit | I |
| `0x7001058a54` | tests flags `+0x511a` and `+0x512e` then calls three helpers | I |
| `0x7001058b14` | if flag `+0x511a` set, runs 156-op audio update | I |
| `0x7001058dd8` | stores dword at `+0x5218` and clears `+0x5794` | I |
| `0x7001058e30` | forwards dword at `+0x4`, tails `f_700105e4f0` | I |
| `0x7001058e3c` | sets byte `+0x5175` when field `+0x4` is not 4 | I |
| `0x7001058e58` | sets the flag byte at `+0x515d` to 1 | I |
| `0x7001058e68` | restarts the looping `CROWD_EMITTER_LOOP` sound on the emitter read from `+0x9c0` via `f_70003eb074`/... | C |
| `0x7001058f20` | copies input dword to `+0x51d4` then 267-op update | I |
| `0x7001059018` | starts the `CROWD_DIS_05` cue on the `CROWD_POS_05` emitter with strncpy and `f_70003d83f8` | C |
| `0x70010593bc` | state-machine step on `+0x5118` context, 427 ops | I |
| `0x7001059980` | dispatch: calls the `+0xe8` virtual, then `f_700105d450` to start a crowd voice and `f_70003d83f8` to f... | I |
| `0x7001059b4c` | range-checks input (`0x88` to `0x145`) then dispatches | I |
| `0x7001059e40` | calls `f_7000dcd510` then zeroes dword at `+0x577c` | I |
| `0x7001059e7c` | compares request code `0x8b` then handles audio event | I |
| `0x700105a1f4` | request code `0xdd` branch, stores pointer at `+0x58` | I |
| `0x700105a36c` | if `+0x5118` flag set, runs 132-op camera update | I |
| `0x700105a5b0` | tails `f_700105e78c` or `f_700105e9c8` on flag `+0x513d` | I |
| `0x700105a600` | tail-call thunk into `f_700105e9c8` | I |
| `0x700105a608` | switch on `x0` minus `0x263`, 11 cases | I |
| `0x700105a7f0` | `ReplayPlaybackUpdateHandler`: updates the replay crowd audio and calls `f_700107f9e0` and `f_7000f1f908` | C |
| `0x700105abf8` | `GameStartPlay` handler: for event id `0x13f`, clears the `+0x5174` flag and plays the start cue | C |
| `0x700105ad1c` | checks flags at `+0x511a` then 102-op handler | I |
| `0x700105af0c` | if `+0x511a` set, builds stack args, calls helpers | I |
| `0x700105afbc` | recognises the "`<SOUND>`" tag with a 7-byte strncmp at `x1+0x73c` and tail-calls `f_70003eb200` to s... | C |
| `0x700105b018` | when the event type at `+0x4` is 1, starts the "`Crowd Clap Mast`" sound on the emitter at `x2+0x5618` | C |
| `0x700105b1d8` | event `0x10e` handler logging manual fade to `STATE_WAITIN` | C |
| `0x700105b2e4` | empty function, 5 lines: prologue and return only | I |
| `0x700105b2e8` | half-inning handler calling `f_700105c45c` | C |
| `0x700105b3d4` | when event `0x10e` and field `0xb6`, calls `f_70003d83f8` | I |
| `0x700105b438` | builds stack request struct, calls `f_70003d83f8` | I |
| `0x700105b520` | reads float at `+0x90` and compares with 0.75 | I |
| `0x700105b65c` | gated on `+0x5118`, then 152-line audio node update | I |
| `0x700105b88c` | gated by bytes `+0x10`/`+0x11`, stores dwords at `+0x5200`/`+0x51fc` | I |
| `0x700105b8c4` | sets the flag byte at `+0x5156` to 1 | I |
| `0x700105b8d4` | `SCREAM` audio voice update, vtable slot 4 | C |
| `0x700105c314` | slot 26: when the `+0x5170` flag is set, reads the 16-bit count at *(`x0+0x5590`)`+0x2` and calls f_700... | I |
| `0x700105c398` | 38 callers; with `+0x5118` set walks list at `+0x48f0` | I |
| `0x700105c458` | empty vtable method (slot 25 of `0x70021e1488`), 5 lines: prologue and return only | I |
| `0x700105c45c` | prints the half-inning banner: sprintf("`[I%dH%d]`") then fades it in through `f_700074bad0`/f_7000... | C |
| `0x700105c5e8` | plays the "`PrePitch Chants`" cue, picking one of the chant voices with 10 virtual calls | C |
| `0x700105cc10` | post-pitch cue handler reading `+0x5135`, 181 ops | I |
| `0x700105cf80` | predicate: queries id `0x13` and returns boolean | I |
| `0x700105d0bc` | builds request struct with count `0x3a`, issues query | I |
| `0x700105d290` | if `+0x511a` set, issues `0x21`-count audio request | I |
| `0x700105d450` | rewrites `+0x50ec` block header then 349-op update | I |
| `0x700105da2c` | calls virtual slot `+0x30` then 379-op crowd update | I |
| `0x700105dda0` | picks the announcer voice for a field position (args `x4`..`x7`) and logs "... | C |
| `0x700105e068` | queries object at `+0xda0` with fields `+0x44`/`+0x40` | I |
| `0x700105e0d0` | reads `+0x728` object, tests sign of `+0xa8` | I |
| `0x700105e200` | audio event at `+0x513b`, 167-op handler | I |
| `0x700105e4f0` | tests byte `+0x514a` then 147-op handler | I |
| `0x700105e78c` | builds `0x1800000008` stack arg and calls sound helpers | I |
| `0x700105e9c8` | starts 4-voice sequence on `+0x5118`, 259 ops | I |
| `0x700105ee70` | if `+0x5145` set builds state machine, tails `f_70003d4044` | I |
| `0x700105f13c` | slot 27: maps the event's `+0x1c`/`+0x30` fields to a sound, starts it with `f_70003eb200` and fades wi... | I |
| `0x700105f320` | slot 28: same event fields as slot 27, ending in the tail call of the fade helper `f_70003d4044` | I |
| `0x700105f714` | slot 30: when the `+0x516f` byte is set, updates the emitter at `+0x55d8` and tail-calls `f_70003d4044` | I |
| `0x700105f7a4` | selects voice for position and logs the choice | C |
| `0x700105f9ac` | index check `x1`<=8 then voice lookup and dispatch | I |
| `0x700105fbc8` | checks `+0x5130` flag then 138-op crowd audio path | I |
| `0x700105fe50` | two-gate handler on `+0x511a` and `+0x5128` | I |
| `0x7001060008` | if `+0x5118` set, reads byte `+0x5135`, plays cue `0x2a` | I |
| `0x7001060170` | builds `0x1200000004` request and calls sound helpers | I |
| `0x7001060314` | reads field `+0x51cc` and dispatches to `f_700105e200` | I |
| `0x70010604e8` | reads dword `+0x5204`, if above 1 queries `+0xda0` | I |
| `0x70010605b4` | builds `0x100000002e` request and plays sound event | I |
| `0x70010607ac` | issues `0xc0000000e` request to audio subsystem | I |
| `0x70010608c8` | builds `0x120000001e` request using base `+0x5258` | I |
| `0x70010609dc` | issues `0xe00000013` request and updates crowd voice | I |
| `0x7001060b3c` | prepitch state machine testing floats `+0x57c4` and `+0x57d4` | I |
| `0x7001061a50` | builds `0x30`-count arg block, stores dword at `+0x5135` | I |
| `0x7001061bf0` | builds `0x1200000032` request and calls `f_700105c398` | I |
| `0x7001061d48` | flag `+0x513f` gate then small handler | I |
| `0x7001061e3c` | checks `+0x5119`, calls `f_7000dd5858`, tails stop helper | I |
| `0x7001061f50` | when the `+0x5119` flag is set, stops the held voice with `f_70003de744` and `f_70003d4c90`, then f_700... | I |
| `0x7001062014` | reads flag `+0x5143` then compares field `+0x8` | I |
| `0x7001062084` | switch on sound id 0 to 3, plays std sfx from table | I |
| `0x70010621b8` | resolves `+0x100d88` sound object then 723-op handler | I |
| `0x70010622d0` | slot 5 "`ENCOURAGE_BIG`": copies the bank name with strncpy and starts the big-encourage cue via... | C |
| `0x7001062ddc` | encouragement cue handler writing dword `+0x14`, 540 ops | I |
| `0x7001063638` | 1815-op encouragement handler gated on byte `+0x5119` | I |
| `0x7001063a4c` | builds the pre-pitch sequence: 34 virtual calls plus `f_7001aa2c90` and `f_70003e9f70`, closing with... | C |
| `0x7001064928` | slot 21: returns 1 unless the `+0x43c0` voice reports a non-zero result through `f_70003ddddc` | I |
| `0x7001064960` | slot 7: with the `+0x511b` voice set, runs `f_70003e9f70`, `f_70018c1a40` and the `f_70003ef19c` next-sta... | I |
| `0x7001064ac4` | empty vtable method (slot 6 of `0x70021e1488`), 5 lines: prologue and return only | I |
| `0x7001064ac8` | `MoodDepressTaskClass` constructor: `f_70003d4110` then the 1.0f/1.0f float pair at `+0x38` and state 0... | C |
| `0x7001064b10` | sets the task state at `+0x40` to 1 and returns 1 | I |
| `0x7001064b20` | clears the task state word at `+0x40` (slot 4) | I |
| `0x7001064b28` | task step: switches on state-1 (1..4) at `+0x40`, advancing the task to state 2 and returning 1 | I |
| `0x7001064cfc` | `ClapAlongTaskClass` constructor: `f_70003d4110`, zeroes `+0x30`..`+0x3b` and stores the `0x3f19`/`0x3f00` fl... | C |
| `0x7001064d58` | initialises the clap task: writes the 0.6f/0.5f pair to `+0x30` and `+0x3c` and zeroes `+0x44` and `+0x5c` | I |
| `0x7001064d80` | starts the `APPLAUSE_LIGHT` sound (id 4, `0x400` bytes at `x1+0x920`) and clears `+0x30` | C |
| `0x7001064da8` | advances the clap state from the floats at `+0x34` and `+0x3c` and plays the "`Crowd Clap Mast`" sound | C |
| `0x7001064ee0` | `TeamTakesTheFieldTaskClass` constructor: `f_70003d4110` then sets the two method pointers at `+0x0` an... | C |
| `0x7001064f1c` | zeroes the word at `+0x30` and returns 1 (slot 2) | I |
| `0x7001064f28` | task step: adds 3.0f to the timer at `+0x30` and, past it, calls `f_70003ddddc`, `f_70003d6244` and f_7... | I |
| `0x7001065050` | `FlyBallYouGotItTaskClass` constructor: `f_70003d4110` then the method pointers at `+0x0` and `+0x28` | C |
| `0x7001065090` | fly-ball step: fetches the ball state with `f_70016703f0` and calls the f_7000203xxx vector helpers | I |
| `0x7001065274` | `FlyBallOutOfPlayAbortTaskClass` constructor: `f_70003d4110` then the method pointers at `+0x0` and `+0x28` | C |
| `0x70010652b0` | fly-ball abort step: calls the `+0x210` virtual, then `f_700167557c` and `f_700105f7a4` when the result... | I |
| `0x7001065428` | `FlyBallBoundaryAlertTaskClass` constructor: `f_70003d4110` then the method pointers at `+0x0` and `+0x28` | C |
| `0x7001065464` | boundary-alert step: `f_70016703f0` and `f_7001675870`, then `f_700105f7a4` when the `+0x210` virtual ret... | I |
| `0x7001065570` | online texture loader setup: copies names, logs file count | C |
| `0x7001065670` | `STDSFX` event dispatcher: indexes the `0x3d`-entry table by the id at `+0x8` and routes each to its st... | C |
| `0x7001065c2c` | slot 8: copies the id at `+0x3e40` into *`x1` and returns 1 unless the `+0x5119` flag is clear | I |
| `0x7001065c70` | slot 9: returns whether the voice at `+0x3908` is idle via `f_70003ddddc`, defaulting to 1 | I |
| `0x7001065cac` | slot 10: stops the `+0x3908` voice with `f_70003d94e0`/`f_70003eb818` then tail-calls the manual-stop r... | I |
| `0x7001065d04` | slot 20: for ids 0..2, issues a stop for the `+0x43c0` voice through `f_70003ddcb4` | I |
| `0x7001065d50` | slot 11: dispatch on the `+0x5119` voice, calling `f_70003d4c90`/`f_70003de744` and then `f_70003ddcb4` | I |
| `0x7001065e64` | tail-calls `f_70003de84c` on the voice object at `+0x3908` | I |
| `0x7001065e74` | tail-calls `f_70003de8c8` on the voice object at `+0x3908` | I |
| `0x7001065e84` | Reactions_Stop: stores its tag at `+0x3e90+0xb93` and stops the reaction voices with `f_70003ebfc0` | C |
| `0x7001065f80` | Reactions_Pause: stores its tag and pauses the reaction voices with `f_70003ec0f0` | C |
| `0x700106607c` | Reactions_Resume: stores its tag and resumes the reaction voices with `f_70003ec090` | C |
| `0x7001066178` | slot 14: returns 1 when the `+0x48f0` object returns zero from `f_70003ddddc` | I |
| `0x7001066214` | slot 32: same `+0x48f0` idle test as slot 14, but returns 0 when the `+0x5118` flag is clear | I |
| `0x700106629c` | slot 16: stops the `+0x48f0` voice and issues the manual-stop request with reason 3 | I |
| `0x7001066328` | `CHANT` event dispatcher: indexes the chant table by the id at `+0x8` and warns through `f_70003e92d4`... | C |
| `0x7001066668` | `YELLS` event dispatcher: maps ids 5..`0x59` to a yell voice through `f_7000dd6068` and `f_70003d08b8` | C |
| `0x70010668c8` | loader type 3 branch reads `+0x838` handle, 462 ops | I |
| `0x70010669a8` | `REACT` event dispatcher: maps ids 2..`0xb1` to the crowd reaction voices via `f_7000dd47bc` and f_7000... | C |
| `0x7001067094` | when byte `+0x9` is 1 sets `+0x516c`, writes -1.0f at `+0x3144` | I |
| `0x7001067134` | returns byte `+0x516c` when type is `0x30`, else 1 | I |
| `0x7001067160` | reads loader field `+0x34`, writes `+0x5120` table, returns 1 | I |
| `0x700106725c` | destructor: calls `f_70003d4138` then frees object | I |
| `0x7001067280` | destructor: calls `f_70003d4138` then frees object | I |
| `0x70010672a4` | destructor: calls `f_70003d4138` then frees object | I |
| `0x70010672c8` | destructor: calls `f_70003d4138` then frees object | I |
| `0x70010672ec` | destructor: calls `f_70003d4138` then frees object | I |
| `0x7001067310` | destructor: calls `f_70003d4138` then frees object | I |
| `0x7001067334` | `GameMusic` constructor: installs vtable at `+0x68`, sets names | C |
| `0x70010673d4` | returns the pointer cached at `+0xa98` (the `GameMusic` singleton) | I |
| `0x70010673e4` | lazily creates the `GameMusic` object through `f_70003d3d50`/`f_7001067334` and caches it at `+0xa98` | C |
| `0x7001067440` | releases child at `+0x8`, clears `+0x20`, tails `f_70005e6830` | I |
| `0x70010674f8` | if `+0xe` flag set, runs 227-op teardown transition | I |
| `0x7001067a74` | manual stop: issues fade and stop requests | C |
| `0x7001067c78` | compares child state `0x23` then writes state 6 | I |
| `0x7001067ccc` | presentation-music controller: switches between `BIG_MOMENT`, `Pres Music Stop`, `DUCKED_PA_OFF`... | C |
| `0x7001068c88` | sets the jingle id at *`x2` to 10 and plays the "`[END GAME]`" tag on the object at *(`x2+0x8`) | C |
| `0x7001068ca4` | game-over music fade: uses "`Game Over Screen Music Fade`" / "`Game Over Screen Aux Music Fade`"... | C |
| `0x7001068d8c` | when state 6 and `+0xc` non-zero, calls `f_70003de770` | I |
| `0x7001068de0` | state `0x39` branch then virtual dispatch | I |
| `0x7001068e4c` | event dispatch for ids `0x131`..`0x265`: routes to `f_70000aa6c0`, `f_70003d22b0` or `f_70003e9f70` | I |
| `0x7001069014` | three-way switch on *`x1` (0/1/2): stop, pause or resume, using the virtual at `+0x68` | I |
| `0x7001069138` | maps codes `0x258`/`0x25a`/`0x25c` to 7, tails `f_70003d22b0` | I |
| `0x70010691c4` | resets flags `+0x54`/`+0x56` and calls `f_700106ba18` | I |
| `0x70010692f8` | clears child state, compares `+0xc80` and `+0xc88` pointers | I |
| `0x700106954c` | sets state 9 and calls `f_70003d22b0` with 0.5f | I |
| `0x70010695e0` | reads the id at *(`x2+0x20`), calls the `+0xc0` virtual then `f_70003d33e0`/`f_70003d94e0` to fade it out | I |
| `0x70010696e8` | when child state zero, calls `f_70003d22b0` with 3.0f | I |
| `0x7001069744` | guarded by `f_70000aa500`, tails `f_700106c1c8` | I |
| `0x70010697b0` | when the state word at *(`x2`+8)`+0x8` is zero, advances through `f_70003d95f0` and `f_700106c1c8` | I |
| `0x70010698d0` | sets flags `+0x50`/`+0x54`, reads `+0xa8`, virtual dispatch | I |
| `0x7001069e78` | queries virtual slot `+0xf8` then tails `f_70003d22b0` | I |
| `0x7001069ef0` | when the state word is zero, resolves the voice at `+0x688` and fades it out with `f_70003d22b0` | I |
| `0x7001069fcc` | if code is 0xc or 0xb calls `f_700106ba18`, sets `+0x4` | I |
| `0x700106a070` | sets the word at `+0x4` to 1 | I |
| `0x700106a07c` | resets `+0x4` and on state 3 issues fade | C |
| `0x700106a0cc` | clears flags `+0x50`/`+0x54`/`+0x56` then dispatches on state 6 | I |
| `0x700106a334` | sets byte `+0x58` and tails `f_70003d22b0` | I |
| `0x700106a3b0` | sets `+0x5b` and runs 167-op music transition | I |
| `0x700106a678` | copies byte at `+0x45` to `+0x5c` | I |
| `0x700106a684` | clears dword `+0x4c` and calls `f_7000dd68d4` | I |
| `0x700106a6f4` | state-gated handler calling `f_7000dd68d4` and camera lookups | I |
| `0x700106a80c` | switch on code minus 5, 36 cases via byte table | I |
| `0x700106a858` | when the state at *(`x2`+8)`+0x74` is 1, starts a 1.0f fade through `f_70003df4b8` and `f_70003d22b0` | I |
| `0x700106a910` | sets dword `+0x64` to -1 then runs 58-op handler | I |
| `0x700106aa28` | sets `+0x57` and tails `f_70003d22b0` with 2.0f | I |
| `0x700106aa4c` | event filter `0x167`/`0x2a6`/`0x1b9` then virtual dispatch | I |
| `0x700106ab1c` | when the byte at `+0x1` is set, snaps the fade to 1.0f via `f_70003d22b0`, else dispatches the `+0x8` v... | I |
| `0x700106ac0c` | state 7 early-out else 116-op handler | I |
| `0x700106ae50` | when state 4 and query clear, tails `f_70003d2734` | I |
| `0x700106aedc` | empty function, 5 lines: prologue and return only | I |
| `0x700106aee0` | compares `+0xb0` with request field, sets `+0x60` | I |
| `0x700106af08` | `MUSIC` event dispatcher: indexes the `0x2f`-entry music table by the id at `+0x8` and returns `0x6a` by... | C |
| `0x700106b290` | announcer sequencer step calling `f_70003e1fcc`, 397 ops | I |
| `0x700106ba18` | presentation music step reading `+0x698` node, 361 ops | I |
| `0x700106bfc4` | returns whether field `+0x1c4` equals `0x2743` | I |
| `0x700106bff0` | returns field `+0x8` of object reached at `+0xfd0` | I |
| `0x700106c040` | calls virtual `+0xc8` then queries `+0x998` subsystem | I |
| `0x700106c1c8` | anthem driver: virtual `+0xc8` gate then `f_7001071230` | I |
| `0x700106c63c` | calls virtual `+0xf8` with 1 and stores result | I |
| `0x700106c6c0` | anthem stop: builds `0xc00000022` request, 543 ops | I |
| `0x700106c7b8` | starts the `MLBAudio_Anthem` sequence: checks the byte at *(`x0`+8)`+0xe` then drives `f_700106c1c8` an... | C |
| `0x700106ce68` | Music-`TeamTakesTheFieldTaskClass` constructor: stores the two method pointers at `+0x28` and `+0x30` | C |
| `0x700106ce84` | empty vtable method (slot 4 of `0x70021e1758`), 5 lines: prologue and return only | I |
| `0x700106ce88` | counts down the `+0x30` timer and ducks the PA bus (`f_70003ed5e8`/`f_70003ee6c8`), then fades with f_7... | C |
| `0x700106cfa0` | destructor: calls `f_70003d4138` then frees object | I |
| `0x700106cfc4` | state-object constructor: stores `x20` at `+0x18`, the `0x100` limit at `+0x28` and links the `f_7000d81dd`... | I |
| `0x700106d054` | queries the `+0x80` virtual with id 4 and reports the answer through `f_7000574c40`, the pre-play sta... | C |
| `0x700106d0c8` | slot 5: resolves the pre-play controller through `f_7000f25f3c` (`+0x514`) and sets `+0x18` to 1 | I |
| `0x700106d154` | slot 6: gated on `f_70000a7360`, tears down the `f_7000eb466c` object and clears the byte at `+0x28` | I |
| `0x700106d1cc` | slot 9: starts the pre-play audio cues `0x65`, `0xdc` and a third through `f_70005e6830` with `x3` = 3 | I |
| `0x700106d278` | event codes `0x121`/`0x13e` dispatch into 1365-op handler | I |
| `0x700106d438` | slot 10: stops the same pre-play cues (`0x65`, `0xdc`, `0x2ac`) via `f_70005e69d0` | I |
| `0x700106d4c4` | pre-play state-machine step: logs "`GAME_STATE_PRE_PLAY: state = %s`" and makes 36 virtual calls... | C |
| `0x700106e610` | pre-play sub-step: gated on `f_70000a7360`/`f_70000a74f0`, updates the `f_7000ed2780` and `f_7000eb27a0`... | I |
| `0x700106e7e4` | reads `+0x798` node flags `+0x59` and `+0x4a0` | I |
| `0x700106e968` | pre-play sub-step: reads the controller at `+0x128`, tests `f_7000d1cc04` and sets the state word to 0xe | I |
| `0x700106ea54` | calls virtual `+0x80` on `+0xb40` object, 340 ops | I |
| `0x700106eb90` | emits the pre-play state print: gated on `f_70000a8220`/`f_70000a7fa0` and routed into `f_7000574c40` | I |
| `0x700106ecac` | handles the pinch-runner substitution (state 1 or 3) and calls `f_7001071488` to print the removal... | C |
| `0x700106f044` | on `+0x1c` zero, dispatches task id `+0x18` via `f_7000e23cec` | I |
| `0x700106f0d0` | pre-play cleanup: closes the `f_70003e53e0` object with `f_70003e56bc`, then notifies `f_70017b9a8c` an... | I |
| `0x700106f250` | sets state `+0x1c` to 6 and checks `+0x100d88` | I |
| `0x700106f340` | sets state 6, reads byte `+0x34`, runs task handler | I |
| `0x700106f480` | tests float `+0x8` above zero then calls `f_70008898c4` | I |
| `0x700106f598` | when `+0x398` equals 1, updates `+0x778` node | I |
| `0x700106f670` | task dispatch with predicates via `f_7000a8325c` | I |
| `0x700106f7b0` | reads `+0x6b8` list, 168-op selection | I |
| `0x700106faac` | clears `+0x29` and queries `+0x818` object with index `+0x120` | I |
| `0x700106fd4c` | reads byte `+0x134` via `+0x818` and stores state | I |
| `0x700106fe40` | if child flags `+0x21` or `+0x23`, advances state | I |
| `0x700106ff28` | queries `+0x678` node and stores new state at `+0x1c` | I |
| `0x70010700a8` | reads `+0x708` node and tests two predicates | I |
| `0x70010701f0` | if count below 2 and `+0xad0` set, clears `+0x36` | I |
| `0x70010702a0` | compares `+0x698` and `+0x128` objects, 121-op handler | I |
| `0x7001070510` | guarded by `+0x14c`, 260 ops then `f_70000e3894` | I |
| `0x7001070970` | queries `+0x818` node then 248-op update | I |
| `0x7001070de0` | reads `+0xb40` and `+0x798` nodes, calls `f_7000d84fd8` | I |
| `0x7001071048` | slot 32: clears the byte at `+0x28` and tail-calls `f_7000d84fd8` while the cursor at `+0x10` stays ins... | I |
| `0x7001071078` | same range check as slot 32 but on the object at `+0x10`: clears `+0x28` and tail-calls `f_7000d84fd8` | I |
| `0x70010710a8` | slot 33: calls the `+0xb8` virtual on the object at `+0xb40`, then `f_7000d85350` and the `f_70005e8834`... | I |
| `0x700107116c` | duplicate of slot 33 for the `0x70021e18b8` vtable: `+0xb8` virtual then `f_7000d85350` and `f_70005e8834` | I |
| `0x7001071230` | increments counter `+0x3c` and tests value 2 | I |
| `0x7001071390` | reads index `+0x120` and calls `f_7000d84f40` on `+0x20` | I |
| `0x7001071480` | reads index `+0x4c` from object, skips when negative | I |
| `0x7001071488` | formats "`%s %s was removed for a pinch runner in the %s inning.`" with the ordinal from `f_700048`... | C |
| `0x700107167c` | calls virtual `+0x160` on `+0xab0` object, 132 ops | I |
| `0x70010718dc` | predicate chain then frees `0x13`-byte temporary | I |
| `0x7001071a44` | returns 1 unless the state word at `+0x18` is 2 (slot 24) | I |
| `0x7001071a54` | returns the constant 0 (slot 25 stub) | I |
| `0x7001071a5c` | empty vtable slot 0 (`0x70021e1798`), 5 lines: prologue and return only | I |
| `0x7001071a60` | slot 1: tail-calls free (`f_70005b19d0`) on the object | C |
| `0x7001071a64` | returns the embedded state buffer at `+0xec4`, the `GAME_STATE_PRE_PLAY` name field | C |
| `0x7001071a70` | empty vtable method (slot 8 of `0x70021e1798`), 5 lines: prologue and return only | I |
| `0x7001071a74` | returns the constant 1 (slot 13) | I |
| `0x7001071a7c` | returns 1 when `+0x18` is `0x12`, or when `+0x18` is 1 and `+0x1c` is 0 (slot 20) | I |
| `0x7001071a94` | returns the constant 1 (slot 26) | I |
| `0x7001071a9c` | empty vtable slot 0 (`0x70021e18b8`), 5 lines: prologue and return only | I |
| `0x7001071aa0` | slot 1: adjusts the this pointer by `-0x10` then tail-calls free | C |
| `0x7001071aa8` | `GamePA` constructor: vtable plus task objects at `+0x5d0` | C |
| `0x7001071af8` | clears `+0x558` and sets halfword `+0x57c` to `0x100` | I |
| `0x7001071c78` | `GamePA` destructor destroying `+0x668` and `+0x630` members | I |
| `0x7001071cc0` | `GamePA` destructor: `f_7001071c78` destroys the `+0x668`/`+0x630` members, then the base teardown f_7000... | C |
| `0x7001071ce4` | allocates the `0x698`-byte `GamePA` object with `f_70003d3d50` and runs its class init `f_7001071aa8` | C |
| `0x7001071d2c` | `GamePA` startup: `f_70003ed644`, starts cue `0x1c`, stores the ids at `+0x588`/`+0x590` and tail-calls f_7... | I |
| `0x7001071de8` | loads PA_SAVE.BIN via `f_70003eec94` and picks the mode from `[MODE: SEASON]`/`[MODE: EXHIBITION]`/... | C |
| `0x7001072224` | `GamePA` shutdown: `f_70003ed630`/`f_70003ee694`, saves PA_SAVE.BIN with `f_70003eec94` and issues the st... | C |
| `0x70010722d8` | copies argument block from +8 then compares `+0x34` with 1 | I |
| `0x70010723dc` | type `0x26` branch queries `+0xda0` and returns result | I |
| `0x7001072460` | switch on type `0x1a`/`0x1b`/`0x3d` then 130-op handler | I |
| `0x70010725e4` | announcer line: copies the "`[HALF INNING]`" tag and prints the half/out count through `f_700181c8`... | C |
| `0x70010726d0` | tests two flags then copies `+0xc` to `+0x58c` | I |
| `0x7001072710` | for the event id `0xdc`, runs the `+0xc0` virtual and records the value in `+0x5a0` through `f_70003d5970` | C |
| `0x70010727e8` | when the byte at `+0xc` is set, calls `f_70003d5970` and records the result in `+0x5a0` | C |
| `0x7001072838` | big switch on the event id at *`x1` (2, 3, up to `0x30`) driving the `f_7000d1f998`/`f_7000d1f9b0` announ... | C |
| `0x7001072d90` | 413-op step ending in virtual `+0x30` tail call | I |
| `0x7001073410` | thunk: forwards to the `+0x30` vtable slot of the object at *`x2` when `+0x548` is set | I |
| `0x700107342c` | clears `+0x57c`/`+0x565` then issues stop request | I |
| `0x70010734e0` | sets the `+0x554` end-of-game flag and plays the "`[END GAME]`" tag on the string at `x2+0x8` | C |
| `0x70010734f8` | event dispatch over ids `0x131`..`0x265` in the `GamePA` object, routing to `f_70003d4044` and `f_70003e9f70` | I |
| `0x70010736bc` | sets byte `+0x563` for codes `0x25a` and `0x25c` | I |
| `0x70010736e4` | if byte `+0x6` clear and global `+0x628` set, zeroes `+0x574` | I |
| `0x700107372c` | clears the pointer at `+0x570` | I |
| `0x7001073734` | if global `+0x628` set, calls `f_7000dcd510` and `f_70018c1360`, zeroes `+0x570` | I |
| `0x7001073784` | clears `+0x570`, sets `+0x584`, calls `f_70002803f0` | I |
| `0x7001073800` | calls virtual `+0xf8` with true then 102-op update | I |
| `0x70010739f8` | queries child state at `+0x8` and compares with `0x15` | I |
| `0x7001073a38` | gated on `+0x728` state query, 48-op handler | I |
| `0x7001073b40` | checks `+0x728` state then calls `f_7000dd9d48` | I |
| `0x7001073c80` | checks `+0x728` state then updates and returns | I |
| `0x7001073d24` | state-gated handler calling `f_7000dd5f90` and `f_7000d1fa34` | I |
| `0x7001073f28` | sets `+0x5c1` and runs 137-op handler on `+0x728` | I |
| `0x700107418c` | clears `+0x57c` then calls `f_7001075894` when `+0x728` valid | I |
| `0x7001074360` | event `0x167` with `+0x24` zero branch, 104 ops | I |
| `0x7001074520` | 852-op handler for events `0x163` and `0x164` | I |
| `0x7001074550` | switches on the event id (1..`0x34`) and tail-calls `f_7001075948`, `f_70010753a4` or `f_7001075da8` | I |
| `0x70010745fc` | for event ids `0x13`..`0x15`, sets the `+0x554` flag and plays the "`[END GAME]`" tag | C |
| `0x7001074628` | `GamePA` teardown: stops cue `0x1c`, saves PA_SAVE.BIN with `f_70003eec94` when `+0x538` is set, then f_7... | C |
| `0x7001074978` | `GamePA` per-frame update: counts down the `+0x574` timer and calls `f_7001074d90` (Player_IN) plus f_7... | C |
| `0x7001074d90` | plays the "`Player_IN`" announcement: 10 virtual calls plus `f_7000dd68d4` and `f_7001071230` | C |
| `0x70010753a4` | gated by sign of `+0x5a4` and flag `+0x5c0` | I |
| `0x70010756ac` | returns random value minus 4 masked for sound id 1 | I |
| `0x70010756f0` | when sound id low byte zero, calls `f_7001812590` with `0xffff` | I |
| `0x7001075724` | checks id `0x13` equals 6 then walks list at `+0x0` | I |
| `0x70010757f0` | state check on `+0x728` then `f_7000d1fa34` call | I |
| `0x7001075894` | 311-op handler gated on `+0x728` state | I |
| `0x7001075948` | clears the announcement event buffer ("`[Cleared Event Buffer]`") when the id at `+0x5ac` has bit 3... | C |
| `0x7001075da8` | guarded by sign of `+0x5a8`, calls `f_7000dd8b60` | I |
| `0x7001076008` | virtual `+0x1c0` then formats `+0xa79` and tails `f_70018a4748` | I |
| `0x7001076058` | slot 7: tail-calls `f_7000dd4404` on the object returned by `f_7000dcfcd4` | I |
| `0x700107606c` | `FielderSubstitutionTaskClass` constructor: `f_70003d4110` then fills `+0x34`/`+0x3c`/`+0x44` and the metho... | C |
| `0x70010760c4` | thunk: tail-dispatches to the `+0x18` virtual with 0.0f in v0 | I |
| `0x70010760d4` | stores `x8` into the five pointers at `+0x34`, `+0x3c`, `+0x44`, `+0x4c` and `+0x54` | I |
| `0x70010760f0` | task step: when the counter at `+0x58` is 1 or more, runs `f_70003ee6c8` and the `f_7000dd8b60`/f_7000d... | I |
| `0x7001076490` | `PlayerNameAnnouncementTaskClass` constructor: `f_70003d4110` then the method pointers at `+0x0` and `+0x28` | C |
| `0x70010764cc` | slot 3: calls the `+0x30` virtual on the object at `+0xff0`, then `f_70003dfee4` and `f_70005e6b40` | I |
| `0x7001076578` | `ChallengeAnnouncementTaskClass` constructor: `f_70003d4110` then the method pointers at `+0x0` and `+0x28` | C |
| `0x70010765b4` | slot 3: when `f_70003ee6c8` reports busy, stops cue `0x26` via `f_70005e6b40` and returns 0 | I |
| `0x70010765f8` | empty function, 5 lines: prologue and return only | I |
| `0x70010765fc` | fires the "`Test event`" debug event through `f_70018a4748` on the object at `+0x548` | C |
| `0x7001076634` | destructor: calls `f_70003d4138` then frees object | I |
| `0x7001076658` | destructor: calls `f_70003d4138` then frees object | I |
| `0x700107667c` | destructor: calls `f_70003d4138` then frees object | I |
| `0x70010766a0` | `GameUniScorer` constructor: vtable from `+0xa08`, queues `0x73` | C |
| `0x70010766d0` | vtable slot 0: tail-calls `f_7000dcff28` | I |
| `0x70010766d4` | destructor for the `0x70021e1a18` class: calls its slot 0 (`f_70010766d0`) then the base teardown f_7... | I |
| `0x70010766f8` | lazily creates the `GameUniScorer` singleton and caches it at `+0x630` | C |
| `0x7001076754` | `GameUniScorer` setup: `f_7000dd0098` then registers the cues `0x123`, `0xdc` and `0x73` through `f_70005e6830` | I |
| `0x7001076864` | virtual `+0xc8` predicate, inverts result, calls `f_70002059d0` | I |
| `0x7001076968` | virtual `+0xc8` predicate then `f_70002059d0` with inverted flag | I |
| `0x7001076a6c` | caches virtual method result at `+0x3f0` | I |
| `0x7001076aac` | virtual `+0xc8` predicate with inverted flag then `f_7000d1cd98` | I |
| `0x7001076b6c` | refreshes cached `+0x3f0` from virtual `+0x28`, else clears | I |
| `0x7001076bc4` | clears the two timer words at `+0x3f0` and `+0x574` | I |
| `0x7001076bd0` | virtual `+0xc8` gate then updates dword `+0x3f0` | I |
| `0x7001076c44` | on event `0x20`, copies dword `+0x8` to `+0x570` | I |
| `0x7001076c5c` | sets the byte flag at `+0x474` of the object at `x2` to 1 | I |
| `0x7001076c68` | sets the byte flag at `+0x475` of the object at `x2` to 1 | I |
| `0x7001076c74` | queries sounds `0x123` and `0xdc` with handles from `+0x1b8`/`+0x1c0`, then tails `f_7000dd2000` | I |
| `0x7001076d5c` | calls `f_7000dd2348`, then zeroes `+0x3f0`, `+0x574` and the qword at `+0x56c` | I |
| `0x7001076d90` | vtable slot 21: calls the `+0xc8` virtual, then `f_700181c83c` with `x0+0x998` and three more helpers | I |
| `0x7001076e6c` | returns 0 when bits 1-2 of the byte at `+0x574` are clear, otherwise 1 | I |
| `0x7001076e7c` | returns the `+0x8` int of the object stored at `+0xfd0` through two `f_7000a6d050` calls, or 0 | I |
| `0x7001076ecc` | compares the result of the `+0x218` virtual against `0x2baf` and branches on equality | I |
| `0x7001076f88` | returns 1 when bit 0 of the byte at `+0x20` of the object at `+0x818` is clear | I |
| `0x7001076fa4` | passes the object pointer at `+0x818` to `f_7000d49170` as a tail call; 3 trap sites | I |
| `0x7001076fc0` | starts a 3-argument lookup on the object at `+0x660` via `f_70000c1230`, then `f_700032a7ec`/`f_700032aef8` | I |
| `0x700107705c` | returns the int at `+0xc0` of the object whose pointer sits at `+0x818` | I |
| `0x7001077070` | calls `f_7000d1cd78` and returns the int at `+0x120` of its result | I |
| `0x7001077088` | calls `f_7000d1cd98` and returns the int at `+0x120` of its result | I |
| `0x70010770a0` | tail-calls `f_70000c44b0` on the pointer stored at `+0xf10` | I |
| `0x70010770b0` | slot 59, a second alias of slot 58: tail-calls `f_70000c44b0` on the pointer at `+0xf10` | I |
| `0x70010770c0` | tail-calls `f_70000c3780` on the pointer stored at `+0xf10` | I |
| `0x70010770d0` | calls the `+0x1e0` virtual and hands a non-null result to `f_7000329c30` | I |
| `0x70010770fc` | for `x1` in 0..9 calls `f_7000206020` with the index and tails `f_7000329c30`; else returns 0 | I |
| `0x7001077138` | for indices 0..9: the `+0x220` virtual, then `f_70001b0c44` and the int at `+0x8` | I |
| `0x700107717c` | for indices 0..8 returns the qword at `+0x18` of the 8-byte-stride table from `f_7000d1cd78` | I |
| `0x70010771cc` | for indices 0..8: the `+0x200` virtual, then `f_70001b0c44` and the int at `+0x8` | I |
| `0x7001077210` | returns the `+0x40` int of the `f_7000205444` result, or ~0 when it is 9 or more | I |
| `0x7001077244` | calls `f_7000d1cd98` then tails `f_7000205960` with the result | I |
| `0x7001077258` | tail-calls `f_7000d45944` on the object at `+0x6b8` with index 0 | I |
| `0x700107726c` | if the byte at `+0x47f` is set, forwards `x1` to `f_7000779d6c`; otherwise returns 0 | I |
| `0x7001077284` | guards on `+0x47f`, then calls `f_7000778db0`/`f_7000778c5c` and `f_7000779d6c` on the `+0xda0` object | I |
| `0x7001077334` | indexes a 4-byte table at `+0x5c0` with (`+0x570` field - `0x14`), taking only values 0..9 | I |
| `0x700107735c` | slot 5: the `+0xc8` virtual then a long setup around `f_7000d1f998`/`f_7000d1f9b0`/`f_7000d1f9f4` | I |
| `0x70010774b4` | returns the int field at `+0x56c` | I |
| `0x70010774bc` | computes (byte from `f_70002059d0` + 1) * `0x1c72` and walks records of that stride | I |
| `0x7001077564` | dispatches on `x1` (1, 2, 3) and issues up to three virtual calls; also calls `f_70001b0bec` | I |
| `0x70010775e0` | queries the `+0x1e0` virtual with (1,2,0) and returns `x20` when the 64-bit compare matches | I |
| `0x700107766c` | issues the `+0x1e0` virtual with (4,5,0), calls `f_700032a000` and returns 4 | I |
| `0x7001077740` | slot 11: `f_70000c1230`(3) on the `+0x660` object, then four f_7000329xxx request helpers | I |
| `0x700107781c` | calls virtual `+0x48` then maps (result - 1) through a 4-byte table at `+0x5e8` for 0..6 | I |
| `0x700107785c` | slot 40: the `+0xf8` virtual with the two arguments captured, then 36 ops of dispatch | I |
| `0x7001077920` | tests bit 0 of the `+0xc8` virtual result then calls `f_7000d1e798` and `f_7000d1e7b8` | I |
| `0x70010779e0` | maps (`+0x574` - 1) through a 4-byte table at `+0x604`, then returns 1 | I |
| `0x7001077a08` | for `x2` <= 10 returns the `+0x190`/`+0x194` floats of the `f_70017681bc` object plus 12.0f | I |
| `0x7001077a9c` | returns the int field at `+0x574` | I |
| `0x7001077aa4` | writes `x1` into the int field at `+0x56c` | I |
| `0x7001077aac` | `UmpireAudio` constructor: vtable from `+0x208`, clears `+0x5a8` | C |
| `0x7001077af8` | umpire-audio vtable slot 0: tail-calls `f_70003ece34` | I |
| `0x7001077afc` | umpire-audio slot 1: runs the slot-0 init `f_7001077af8`, then tails `f_70003d3d70` | I |
| `0x7001077b20` | creates the "`UmpireAudio`" object: `0x5c0`-byte allocation of type `0x80`, and stores the instance | C |
| `0x7001077b68` | destroys object at `+0x260` and sets byte `+0x5a9` | I |
| `0x7001077ba0` | umpire-audio slot 2: starts sound `0x1c` through `f_70005e6830` and forwards to the `+0x18` virtual | I |
| `0x7001077be4` | handles the "`[Start Game]`" event: stores a virtual's low bit at `+0x5a8` and raises sounds and wi... | C |
| `0x7001077ef8` | umpire-audio slot 4: stops both objects at `+0x58` (`f_70003ddcb4`, `f_70003d94e0`), forwards to `+0x18` | I |
| `0x7001077f3c` | clears the qwords at `+0x8` and `+0x5aa` and sets the byte at `+0x5a9` to 1 | I |
| `0x7001077f54` | queries `f_70005398c0` with packed flags, tails `f_70003d5970` | I |
| `0x7001077fb4` | announces the "`[HALF INNING]`" event through `f_70003e1ef4` and posts to `+0x58` when `+0xc` is set | C |
| `0x7001078000` | fires the "`[Batter Walk Out]`" event via `f_70003e1ef4` and then queues category 2 | C |
| `0x7001078034` | clears fields at `+0x5aa` through `+0x5b1` | I |
| `0x700107804c` | stores boolean from `f_70005e8998` at `+0x5ac` | I |
| `0x7001078078` | copies `0x70`-byte pitch struct to stack, calls `f_7001078d9c` | I |
| `0x70010780dc` | virtual `+0x1c0` then `+0x48` dispatch on `+0x998` | I |
| `0x700107818c` | switches on umpire event ids `0x132`/`0x135`/`0x163`, sets `+0x5b1` and tail-calls `f_70003e83fc`(3,0,`0x400`) | C |
| `0x7001078220` | queues a "`Time Out`" request: packs (2, `0x100000000`) on the stack and calls the `+0x48` virtual | C |
| `0x700107826c` | copies byte `+0x45` to `+0x5af` and vector `+0x20` | I |
| `0x7001078324` | maps codes `0x69` and `0x6b` to boolean then virtual dispatch | I |
| `0x7001078348` | prepares a "`Strikeout`" record (9, 0xa) on the stack and drives `f_70002803f0`/`f_7000281480` | C |
| `0x7001078420` | checks `+0x310` equals 0xb and byte `+0x331`, then virtual `+0x48` | I |
| `0x700107846c` | handles the "`Foul`" case: checks the `+0x5ae`/`+0x5af` bytes and drives `f_700181a6bc`/`f_7000dd9d48` | C |
| `0x7001078594` | dispatches the "`Triple Play`"/"`Double Play`"/"`Safe`" calls: tests `LD32[x1 + 0x2c]` and event id... | C |
| `0x70010787ac` | submits a "`Home Run`" call record of kind 4 to the `+0x48` virtual | C |
| `0x70010787f4` | submits a "`Ground Rule Double`" record (3, 2) plus 4 to the `+0x48` virtual | C |
| `0x7001078844` | sets `+0x5b0` and issues `0x20000000c` request | I |
| `0x70010788d4` | when `LD32[x1 + 0x10]` is 7, submits the "`Infield Fly`" record (`0x11`, 2) | C |
| `0x7001078930` | type `0x65` branch calling `f_70013576dc` on `+0x18` child | I |
| `0x70010789c0` | builds the "`Hit By Pitch`" record (7, 2) and makes two virtual calls, one after `f_7000dcfcd4` | C |
| `0x7001078a4c` | zeroes `0x70`-byte pitch struct and calls `f_7001078d9c` | I |
| `0x7001078a90` | builds `0x500000004` request, virtual `+0x30`, 414 ops | I |
| `0x7001078b2c` | umpire-audio slot 5: stops sound `0x1c`, then the `+0x5a8`-gated 110-op presentation run, tails f_700... | I |
| `0x7001078d9c` | resolves the "`Ball`"/"`Strike`"/"`Walk`" announcement: clears `+0x5b0` and calls the strike-zone h... | C |
| `0x7001078ffc` | umpire-audio slot 6: tail-calls `f_70003ed244` | I |
| `0x7001079000` | selects the "`SKAT_Umpire_Distance`" cue: reads the `+0x688` object and issues two `SCREAM` audio calls | C |
| `0x700107925c` | installs vtable from `+0x2d0` and links self at `+0x970` | I |
| `0x70010792a4` | constructor sets vtable and clears global at `+0xa08` | I |
| `0x70010792c4` | destructor: calls `f_70010792a4` then frees object | I |
| `0x70010792e8` | calls `f_7000d551a0` then clears the 16-bit field at `+0x37` and the byte at `+0x39` | I |
| `0x7001079310` | virtual factory allocating with operator new, tails `f_7000d55a14` | I |
| `0x70010795f0` | calls the `+0x148` virtual, then tails `f_7000d552a8` with an 8-float stack buffer | I |
| `0x70010796b4` | slot 11: early-outs on the byte at `+0x36`, runs 199 ops over the widget list, tails `f_7000d55a14`(3) | I |
| `0x7001079a08` | indexes table by pseudo-random product and tails `f_7000d558f8` | I |
| `0x7001079a68` | reads int `+0xc` after `f_700181c83c`, tails `f_7000d558f8` with `0x713c` | I |
| `0x7001079af0` | returns early if byte `+0x36` set, else tails `f_7000d55a14` with 6 | I |
| `0x7001079b6c` | runs setup helpers on `LD64[+0xff0]` object, ends `f_7000d558b0` | I |
| `0x7001079c9c` | clears two bytes at `+0x37` and runs `f_7000d1fbac` teardown chain | I |
| `0x7001079d4c` | compares `f_700027c760` result, tails `f_7000d558f8` with `0x713c` or `0x713d` | I |
| `0x7001079d84` | guards on byte `+0x36`, runs helpers on `f_70016703f0` result, tails `f_7000d558b0` | I |
| `0x7001079e60` | returns when int `+0x120` is zero, else sets `x1`=`0x18` | I |
| `0x7001079ea0` | calls `f_7000d55838`, `f_7000204804`, `f_7000d1cd98` in turn, tails `f_7000d558f8` | I |
| `0x7001079ecc` | picks a mode via `f_70018c1a40`, indexes the table at `+0xa0` and forms a request for `f_7000d558f8` | I |
| `0x7001079f90` | calls `f_700000bbf8` on `+0xff0` owner, tails `f_7000d55838` | I |
| `0x7001079fc8` | guards on byte `+0x37`, walks vtable `+0xb8`, tails `f_70005e6830` | I |
| `0x700107a084` | returns 1 only when the mode at `+0x10` is 1 and the byte at `+0x39` of the `+0x4b0` object is nonzero | I |
| `0x700107a0bc` | forces sub-state 4 by tail-calling `f_7000d55a14` | I |
| `0x700107a0c4` | slot 14: steps the float at `+0x30`, then calls `f_7000d558b0`/`f_7000f2598c` and `f_7001079ecc` | I |
| `0x700107a23c` | starts sounds `0x84` (kind 1) and `0x8b` (kind 3) through `f_70005e6830`, and more | I |
| `0x700107a428` | state handler: probes `f_70010a5544`, runs helpers, tails `f_70005e69d0` with `0x266` | I |
| `0x700107a9e4` | stops sounds `0x84`, `0x8b` and `0x266` through `f_70005e69d0` | I |
| `0x700107ab70` | indexes array `+0x1808` stride `0xc00`, copies byte `+0x5d` to `+0x27` | I |
| `0x700107acc4` | Replay Vault slot 13: collects a replay record over 239 ops and writes the source `+0x5d` byte into... | C |
| `0x700107b0e0` | probes four global getters, initialises local pointer, tail free path | C |
| `0x700107b3c0` | destructor slot: tail-calls free on `x0` | I |
| `0x700107b3c4` | stores `f_7000d6b574` result plus `0xe58` at `+0x0`, tails `f_7000d6b658` | I |
| `0x700107b3f4` | vtable slot 0: tail-calls the base teardown `f_7000d6b658` | I |
| `0x700107b3f8` | vtable slot 1 destructor: calls `f_700107b3f4` then frees object | C |
| `0x700107b41c` | allocates `0xaa0` bytes, builds `f_700107b598` helper, tails `f_7000d1d484` | C |
| `0x700107b48c` | if the pointer at `+0x11b0` exists, calls `f_7000d71be0` and then its `+0x8` virtual | I |
| `0x700107b4cc` | dispatches the `+0x1f0` virtual of the object at `+0xad0`, then calls `f_7000d704c0` | I |
| `0x700107b538` | when the object at `+0xb70` reports `+0x20` == 3, calls its `+0x78` virtual then tails `f_7000d1d484` | I |
| `0x700107b598` | installs vtable pointers at `+0xe98`, `+0xf40`, `+0xf98`, tails `f_700107b5dc` | I |
| `0x700107b5dc` | Replay Vault base slot 0: tail-calls `f_7000d71aa0` | I |
| `0x700107b5e0` | adjustor thunk: subtracts `0x10` from `x0` and tails `f_700107b5dc` | I |
| `0x700107b5e8` | adjustor thunk: subtracts `0x18` from `x0` and tails `f_700107b5dc` | I |
| `0x700107b5f0` | adjustor thunk: subtracts `0x20` from `x0` and tails `f_700107b5dc` | I |
| `0x700107b5f8` | vtable slot 1 destructor: calls `f_700107b5dc` then frees | C |
| `0x700107b61c` | destructor for `+0x10` subobject: `f_700107b5dc` then free | C |
| `0x700107b644` | destructor for `+0x18` subobject: `f_700107b5dc` then free | C |
| `0x700107b66c` | destructor for `+0x20` subobject: `f_700107b5dc` then free | C |
| `0x700107b694` | slot 18 of the replay-record class (150 ops): reads `x1`'s `+0x40`/`+0x41` bytes and calls `f_7000d2cda4`... | I |
| `0x700107b920` | branches on `x2`==`0x1a` and int `+0x6a0` over 236-op body | I |
| `0x700107bcd0` | walks container from `+0x6a0` with `f_70001fd`* helpers, zeroes `x2` count | I |
| `0x700107c140` | allocates array, fills it via `f_70001fd70c`, frees scratch buffer | C |
| `0x700107c690` | allocates scratch array, iterates entries from `+0x6a0`, frees on exit | C |
| `0x700107c980` | allocates `0x800`-byte buffer, fills via `f_700181a6bc`, frees it | C |
| `0x700107d050` | continuation-style dispatcher over `f_70001fc`* helpers with scratch allocation | I |
| `0x700107d8b8` | wrapper: calls `f_700107c690`, stores `x3` at `sp+0x1c`, tails `f_700107d050` | I |
| `0x700107d910` | zeroes out-param, calls `f_700107c690`, tails `f_700107d050` with 1 | I |
| `0x700107d970` | zeroes `x1`, allocates scratch, long scan from `+0x6a0` | C |
| `0x700107db44` | thunk: loads the object at `+0xad0` and tail-dispatches its `+0x118` virtual | I |
| `0x700107db60` | Replay Vault slot 12 (475 lines): serialises a replay through `f_70001db950`, `f_70001e3f98` and the... | C |
| `0x700107e208` | builds the replay-vault sentence from "`The batter`"/"`The pitcher`"/"`A runner`"/"`home`" with s... | C |
| `0x700107e7fc` | empty function, 5 lines: prologue and return only | I |
| `0x700107e800` | empty function, 5 lines: prologue and return only, called from `0x700107ea3c` | I |
| `0x700107e804` | constructs sub-objects at `+0x168`..`+0x1c8`, then memset `0x9a8` bytes | C |
| `0x700107ea3c` | destroys sub-objects at `+0x168`, `+0x8e8`, `+0x968`, `+0x988` and zeroes slots | I |
| `0x700107ec98` | zeroes the `0x1c`-byte header at `x0`: qwords at `+0x0`/`+0x8`/`+0x10` and the int at `+0x18` | I |
| `0x700107eca8` | clears `+0x8`, drives `f_7000d6dc40` and `f_7000d6cf`* event flow | I |
| `0x700107edf8` | on id `0x26e` clears bit `0x20` and sets bit `0x10` at `+0x10` | I |
| `0x700107ee14` | sets bit `0x100` at `+0x10` for id `0x298`, clears for `0x297` | I |
| `0x700107ee40` | menu action: starts 0.25f fade via `f_7000f1f7dc`, stores at `+0xc` | I |
| `0x700107ef54` | post-game flow: checks online manager `+0x18`, spawns dialogs | I |
| `0x700107f578` | clones object from `+0xcf0`, sets bit `0x200` at `+0x18` | I |
| `0x700107f648` | reads `f_70013407`* getters, calls `f_7000d6ce90` with `+0x350` value | I |
| `0x700107f840` | gates on `f_70000a7fa0`, then calls `f_7000d6d524` and `f_7000d6d528` | I |
| `0x700107f9e0` | lazily allocates the `+0xaa0` object via `f_700107ec98` when null | C |
| `0x700107fa30` | reads flag bit 0x8 of `+0x10`, calls `f_7000f1f7dc`, caches at `+0xc` | I |
| `0x700107fa80` | builds name string: strncpy `0xff` bytes from `+0x42`, strcat, isalpha | C |
| `0x700107fd6c` | updates the "`PreviewFocusSprite`" focus widget: spawns sprite widgets and rewrites the `+0x10` flags | C |
| `0x700107ff6c` | handles the "`SELECT`" action: two focus queries then strncpy of the label | C |

</details>
<details>
<summary><code>0x7001080000</code> – <code>0x70010bffff</code> · 802 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001080028` | handles "`SELECT_RETREAT`": returns 1 only when both focus queries fail, then runs `f_7000f2ba64` | C |
| `0x7001080110` | drives the replay-vault watermark and record-pause focus sprites across 369 ops | C |
| `0x7001080700` | reads global at `+0xab0` into `x0`, returns nonzero flag | I |
| `0x7001080730` | constructs two `f_7000d74558` sub-objects at `+0x0` and `+0x30`, clears `+0x88` | I |
| `0x700108082c` | constructor: zeroes `+0x60`/`+0xc0`, installs vtable from `+0xff0`, tails `f_7000d74150` | I |
| `0x7001080854` | vtable slot 1 destructor: calls `f_700108082c` then frees | C |
| `0x7001080878` | vtable slot 2 initialiser: `f_7000d73d4c`, builds widgets, stores int `+0xe4` | C |
| `0x7001080cac` | enables ids `0x3a` and `0x5b` via `f_70005e6830` on `+0x3c0` | I |
| `0x7001080ee8` | CDirector slot 3: `f_7000d73d58`, clears `+0x75`, writes `+0x80`/`+0xfc` and `0xff` into `+0x88` | C |
| `0x7001080f64` | CDirector slot 4 reset: `f_7001080fd0`/`f_700108119c`, zeroes `+0x75`/`+0x78`, tails `f_7000d745f0`(`+0x30`) | C |
| `0x7001080fd0` | disables ids `0x3a`, `0x5b`, `0x2d2` via `f_70005e69d0` on `+0x3c0` | I |
| `0x700108119c` | guarded static init: `__cxa_guard_acquire` around `f_70005485d0`, reads `+0xc80`/`+0xc88` | C |
| `0x7001081330` | CDirector slot 5: builds the post-game UI (widget `0x11d`, `f_700066cf68`, `f_700133fcc0`) | C |
| `0x7001081710` | post-game summary: reads "`moment_id`"/"`EMPLATE_TYPE`"/"`MomentStart`" and formats "... | C |
| `0x7001081f98` | requires int `+0x18c`==1, passes `+0x130` to `f_7000d19ea0`, fires `f_70005e6b40` | I |
| `0x7001082104` | steps animation: `f_700066cdf0`, `f_7000d81dd8` with `+0x620`, tails `f_7000d73d90` | I |
| `0x70010821d0` | CDirector slot 6: `f_7001082368` then, when `f_70000a7e80` holds, `+0x148` dispatch and `f_7001082680`/f_... | C |
| `0x7001082368` | gates on `f_70000a7360` and mode `+0x48`==7, clears float `+0xb8` | I |
| `0x7001082620` | sums counters `+0x9c8` and `+0x9cc`, compares against 1 | I |
| `0x7001082680` | UI update guarded by `f_70000a7e80`, reads byte `+0x85`, dispatches | I |
| `0x7001082858` | runs the pause-menu action chosen at `+0x48` and logs it through `f_7001099c28` | I |
| `0x70010829c0` | maps the pause-menu index at `+0xa8` (0..18) through a table at `+0x848` and stores it at `+0x80` | I |
| `0x7001082abc` | slot 51: checks the sign bit of `+0x202` on the `f_70008dc780` object, then `f_70000aa990`/`f_70000aa920` | I |
| `0x7001082cec` | slot 52: follows the `+0xc00` object's `+0x9dc` == 7 path through 295 ops and 15 indirect calls | I |
| `0x7001083200` | checks `f_70000a74f0`, calls virtual `+0xa0`, then `f_70009b6920` | I |
| `0x700108330c` | gates on `f_70000a7360`, calls `f_70009b6920`, tests byte `+0x90` | I |
| `0x70010833ec` | gates on `f_70000a7360`, requires int `+0x4`==4, calls `f_70009b7ca8` | I |
| `0x70010834d8` | returns whether online manager `+0x18` passes `f_7000eb11b0` | I |
| `0x7001083520` | event id 5: reads counter array entry `x21`, compares with -1 | I |
| `0x700108375c` | when `+0x20`==5 dispatches virtual `+0x78`, then `f_700108dd14` | I |
| `0x70010837d0` | sets bit 2 at `+0x60`, checks score-post, calls `f_7000f37360` template | I |
| `0x7001083c74` | wraps `f_70010837d0`, also tests byte `+0xd8` of `+0x1e8` object | I |
| `0x7001083cb0` | starts the "`LoadingScreens_IG`" sequence: `+0xc0` virtual gate, then `f_70007e1280`/`f_7000f21130`/f_7... | C |
| `0x7001083ebc` | slot 8: when the `+0xc00` object's `+0x4` int is 4, refreshes `f_7000f25ed0`/`f_7000f25f3c`/`f_7000f26054` | I |
| `0x7001083fac` | slot 11: gates on the `+0x59`/`+0x5a` bytes, then `f_70009b81d0`/`f_70009b69f8` for a party state change | I |
| `0x70010841c4` | slot 9: sets the `+0x70` flag to 1, then the `f_70005398c0`-gated update with `f_7000d4cc18` | I |
| `0x7001084394` | gates on `f_70000a7360` and `+0x80` counter, calls `f_7000eb150c` | I |
| `0x70010846e0` | stores counter `+0x80` and `0xff` at `+0x84`, checks online `+0x18` | I |
| `0x7001084928` | prints and submits the game-exit telemetry: puts of the exit message, PRES submit, widget `0x11f` | C |
| `0x700108499c` | slot 39: checks `+0x48`, calls the `+0x78` virtual and `f_70000a7360`, returns a one-bit result | I |
| `0x7001084a74` | accepts `+0x4c` of 0 or 2, then reads byte `+0x20` | I |
| `0x7001084adc` | slot 40: returns 1 at once when the `+0x70` flag is set, else 101 ops of 14 indirect calls | I |
| `0x7001084c98` | UI handler: dispatches virtual `+0x68` on `+0xb40` object, builds widgets | I |
| `0x7001085080` | slot 54: gates on `f_7001084c98`(1), then `f_70000a82f0` and `f_7001085484`/`f_700133ff80` | I |
| `0x7001085484` | calls `f_70005398c0` with packed `0xd089`/`0xbbbd` constant, then compares int | I |
| `0x700108560c` | false unless `f_70000a7360` and `+0x48`==7; reads slot `+0x88` | I |
| `0x7001085664` | reads counter `+0xe58` from `f_70008e0510` and returns it | I |
| `0x7001085764` | tails `f_7000a57d6c` on the object at `+0xc00` when nonnull | I |
| `0x700108577c` | when `+0x20`==5 dispatches virtual `+0x78`, then `f_700108dd14` | I |
| `0x700108581c` | returns 0 unless `f_70000aab50`, else compares `f_7001085860` result | I |
| `0x7001085860` | looks up string at `+0x998` with index `+0x120`, reads list `+0x20` | I |
| `0x7001085ac4` | range-checks `x1`<=1 and `x2`<9, then tests byte `+0xd0` | I |
| `0x7001085b00` | writes flag `x3`&1 at `+0xd0` for player index `x1`/`x2` | I |
| `0x7001085b30` | when `+0x20`==2 dispatches virtual `+0x78`; later compares 6 | I |
| `0x7001085bdc` | slot 33: when the `+0x100` virtual holds, calls the `+0x80` virtual with `x1` = 0xb | I |
| `0x7001085c38` | slot 34: the same `+0x100` gate as slot 33, then the `+0x80` virtual with `x1` = 0xb | I |
| `0x7001085c94` | slot 35: the `+0x100` gate then the `+0x80` virtual with `x1` = 0xb, a third copy of the pattern | I |
| `0x7001085cf0` | slot 36: the `+0x100` gate then the `+0x80` virtual with `x1` = 0xb, one op longer than slot 35 | I |
| `0x7001085d50` | slot 37: the `+0x100` gate then the `+0x80` virtual with `x1` = 0xb | I |
| `0x7001085db0` | slot 38: the `+0x100` gate then the `+0x80` virtual with `x1` = 0xb | I |
| `0x7001085e0c` | slot 31: runs the `+0x78` virtual only when the mode int at `+0x20` equals 0xa | I |
| `0x7001085ec0` | slot 28: for `+0x48` == 2 queries the `+0x88` virtual on the `f_7000d81dd8` object and compares | I |
| `0x7001085f74` | slot 30: runs the `+0x78` virtual only when the mode int at `+0x20` equals 4 | I |
| `0x7001085ff0` | slot 27: the same `+0x48` == 2 test as slot 28, querying `+0x88` and comparing via `f_7000d81dd8` | I |
| `0x70010860a4` | slot 29: queries the `+0x80` virtual with 5 and returns 1 when the reply's `+0x18` int equals 6 | I |
| `0x70010860d0` | when `+0x48`==2 dispatches virtual `+0x88` and checks result | I |
| `0x7001086178` | slot 41: branches on `+0x48` == 2 and on `+0x4c` being zero, using `f_70000a7360`, and returns 1 | I |
| `0x7001086220` | slot 42: when the `+0xb8` virtual holds, calls the `+0x80` virtual with `x1` = 5 | I |
| `0x7001086280` | reads fields `+0x128` and `+0x130` of `f_7000d1cd78` singleton | I |
| `0x70010863fc` | queries `f_700133fec0`(`0xffff`,1) and tests `0xff` mask | I |
| `0x7001086424` | slot 47: returns 1 when the `+0xe8` virtual holds, otherwise 40 ops and then 0 | I |
| `0x7001086508` | slot 48: calls the `+0xf8` virtual with `x1` = 1 and returns `x19`, initialised to 1 | I |
| `0x700108656c` | indexes list at `+0xc00` when `x1`<8, returns int `+0x88` | I |
| `0x70010865e0` | indexes list at `+0x678` when `x2`<8, calls `f_7000a57d6c` | I |
| `0x70010866a0` | gates on `f_70000a75a0`, then reads object at `+0xc00` | I |
| `0x7001086770` | sums counters `+0x9c8`/`+0x9cc`, classifies int `+0x8` against 2 | I |
| `0x7001086840` | sums counters `+0x9c8`/`+0x9cc`, compares int `+0x8` with 2 | I |
| `0x7001086904` | compares counter sum `+0x9c8`/`+0x9cc` with `x1`, writes `+0x80`, `+0xa8`=4 | I |
| `0x700108694c` | for pause input `x1` == -1 maps (`+0xa8` + 1) through the `+0x848` table and tail-dispatches `+0x68` | I |
| `0x7001086a48` | writes 2 into `+0x80`, then, when the `+0xc00` object exists, `f_7000a57d6c` and a virtual tail | I |
| `0x7001086b14` | writes `x8` into the `+0x80` field and 4 into the `+0xa8` field | I |
| `0x7001086b28` | stores args at `+0xa4`, `+0xa8`, `+0xb0` and sets byte `+0xbb` | I |
| `0x7001086b48` | reads `+0xb0`, combines `f_7000eb1780` and `f_7000eb1790` results | I |
| `0x7001086bb0` | returns flag from `+0xa4` (2 or 3) with `+0xb0`, else `+0xb8` | I |
| `0x7001086bd8` | returns the float at `+0xb8` when the type at `+0x8` (masked) is 2, otherwise the float at `+0xbc` | I |
| `0x7001086c10` | slot 50, mirror of slot 49: returns the float at `+0xbc` for type 2 and `+0xb8` otherwise | I |
| `0x7001086c48` | derives 2 or 3 from `+0xcc` of `f_70008dc780` after `f_70000a75a0` | I |
| `0x7001086d7c` | derives 2 or 3 from `+0xcc` of `f_70008dc780` after `f_70000a75a0` | I |
| `0x7001086eb0` | calls virtual `+0x188` and tests returned float > 0 | I |
| `0x7001086ed4` | clears float `+0xb8` indexed by (int `+0x8` & ~1)==2 | I |
| `0x7001086efc` | tiny accessor returning 2 and pointer `+0xb8` | I |
| `0x7001086f04` | constant stub returning 2, with one trap site; four callers | I |
| `0x7001086f10` | gates on `f_70000a7e80` then sums counters `+0x9c8`/`+0x9cc` | I |
| `0x7001086f94` | sets flags `+0xe8`, `+0xf0`, `+0xf4` from `x1` with edge case | I |
| `0x7001086fd4` | subtracts counter pair `+0x9c8`/`+0x9cc` from `+0x678` list, clears `+0xb8` | I |
| `0x700108710c` | stores 3 or -1 at `+0x80` depending on flag `x1` | I |
| `0x7001087120` | stores 6 or -1 at `+0x80` from flags `x1` and `x2` | I |
| `0x7001087134` | writes `x1` into `+0x80` when bit 0 of `x2` is set, otherwise ~0 | I |
| `0x7001087144` | dispatches virtual `+0x80` with 5, stores `x19` at `+0x2d` | I |
| `0x7001087174` | true when ints `+0x20`, `+0x18`, `+0x14` of `+0x818` object are zero | I |
| `0x70010871b0` | dispatches virtual `+0x80` with 6, tests byte `+0x15` of result | I |
| `0x70010871f0` | pause-menu update over `+0x798` list using `f_7000a57`* helpers | I |
| `0x7001088300` | UI helper gated on `f_70000a7e80`, calls `f_70005e8834` and `f_70005e6b40` | I |
| `0x700108856c` | stores byte `+0xe8` and float 5.0 or -1.0 at `+0xec` | I |
| `0x7001088590` | gates on `f_70000a7e80`, reads byte `+0x85`, calls `f_70005e8834` | I |
| `0x70010886b0` | indexes table `+0x898` by byte `+0x85`, calls `f_7001088300` | I |
| `0x7001088900` | gates on `f_70000a7e80`, reads `+0x85`, calls `f_7001082680` | I |
| `0x7001088a90` | stores `x21` at `+0xac`, indexes list by byte `+0x85` minus 1 | I |
| `0x7001088bc4` | returns the byte field at `+0xe8` | I |
| `0x7001088bcc` | returns the float field at `+0xec` as a vector | I |
| `0x7001088bd4` | returns the byte field at `+0xf0` | I |
| `0x7001088bdc` | returns the float field at `+0xf4` as a vector | I |
| `0x7001088be4` | big switch over event ids `0x155`..`0x216` that routes each id to `f_7000f2598c`, `f_7001084394` or f_700... | I |
| `0x70010891d0` | slot 19: for mode `+0x20` == 2 runs the `+0x78` virtual and 21 further ops | I |
| `0x700108925c` | slot 20: for mode `+0x20` == 3 calls `+0x78` then tail-dispatches the `+0xf0` virtual | I |
| `0x7001089294` | slot 21: for mode `+0x20` == 1 calls `+0x78` then tail-dispatches the `+0xf0` virtual | I |
| `0x70010892cc` | slot 22: for mode `+0x20` == 4 calls `+0x78` then the `+0xf0` virtual | I |
| `0x7001089304` | slot 23: for mode `+0x20` == 5 calls `+0x78` then the `+0xf0` virtual | I |
| `0x700108933c` | slot 24: for mode `+0x20` == 6 calls `+0x78` then the `+0xf0` virtual | I |
| `0x7001089374` | slot 25: for mode `+0x20` == 7 calls `+0x78` then the `+0xf0` virtual | I |
| `0x70010893ac` | slot 26: for mode `+0x20` == 9 calls `+0x78` then the `+0xf0` virtual | I |
| `0x70010893e4` | slot 32: for mode `+0x20` == 0xb calls `+0x78` then the `+0xf0` virtual | I |
| `0x700108941c` | returns the byte flag at `+0x75` | I |
| `0x7001089424` | returns the byte flag at `+0x77` | I |
| `0x700108942c` | returns the byte flag at `+0x78` | I |
| `0x7001089434` | returns the byte flag at `+0x76` | I |
| `0x700108943c` | destructor slot 1: tail-calls free on `x0` | I |
| `0x7001089440` | returns `x0 + 0xc29`, a fixed offset into the object (likely an embedded name) | I |
| `0x700108944c` | empty virtual, 5 lines: prologue and return only | I |
| `0x7001089450` | empty virtual, 5 lines: prologue and return only | I |
| `0x7001089454` | empty virtual, 5 lines: prologue and return only | I |
| `0x7001089458` | empty virtual, 5 lines: prologue and return only | I |
| `0x700108945c` | empty virtual, 5 lines: prologue and return only | I |
| `0x7001089460` | empty virtual, 5 lines: prologue and return only | I |
| `0x7001089464` | slot 24 returns the constant 1 | I |
| `0x700108946c` | copies sub-objects at `+0x18` and `+0x30` via `f_70000e3b50`, memcpy | C |
| `0x70010896c8` | copies vector of `0x18`-byte elements via `f_7001089810`, magic `0xaaab` | I |
| `0x7001089810` | vector reallocation: memmove elements, throws basic_string on overflow | C |
| `0x7001089ca0` | `std::vector` growth: copies elements, calls vector helpers | C |
| `0x7001089f90` | destroys element range `+0x0`..`+0x8` using `+0x4f0` helper | I |
| `0x700108a070` | vector growth for `0x18`-byte elements, calls `f_7000a082ac` | C |
| `0x700108a300` | destroys element range `+0x0`..`+0x8` via `+0x4f0` helper | I |
| `0x700108a3e0` | copies/grows `0x18`-byte element vector using memcpy | C |
| `0x700108a6e0` | destroys element range `+0x0`..`+0x8` via `+0x4f0` helper | I |
| `0x700108a7bc` | installs vtable from `+0x2b8+0x10`, clears int `+0x10` | I |
| `0x700108a7d4` | enters the "`PORTALROOM`" state: clears the `+0x9a8` flag, calls `f_7001824b74`(9) and `f_70008e40a4` | C |
| `0x700108a99c` | slot 7: branches on the `+0xc` state, runs 90 further ops, then tail-dispatches the `+0x60` virtual | I |
| `0x700108ab40` | calls `f_7000d1db34` on `+0x128` owner, tails `f_70005e6830` with 3 | I |
| `0x700108ac90` | empty virtual, 5 lines: prologue and return only | I |
| `0x700108ac94` | slot 6: clears `+0xc` and reads the `+0x1808` int of the `+0x18` object before `f_70003f098c`/`f_7001a40538` | I |
| `0x700108ad68` | slot 9: starts sounds `0x7d` and `0x7e` (kind 3) through `f_70005e6830` | I |
| `0x700108adb0` | on id `0x7e` stores 4 at `+0xc` and frees `+0xc8` | C |
| `0x700108adc4` | slot 10: stops sounds `0x7d` and `0x7e` through `f_70005e69d0` | I |
| `0x700108ae00` | destructor slot 1: tail-calls free on `x0` | I |
| `0x700108ae04` | slot 2 returns the state name pointer `x0 + 0xf0a`, "`GAME_STATE_PRE_GAME`" | C |
| `0x700108ae10` | slot 23 returns the constant 0 | I |
| `0x700108ae18` | slot 24 returns the constant 0, like slot 23 | I |
| `0x700108ae20` | installs pointer from `+0x98` plus `0x10` into `x0` pair | I |
| `0x700108ae38` | empty virtual slot 0, 5 lines; the destructor `f_700108ae3c` calls it then frees | I |
| `0x700108ae3c` | vtable slot 1 destructor: calls `f_700108ae38` then frees | C |
| `0x700108ae60` | pause2game slot 5: `f_70010886b0` on the `+0x798` object, then state `+0xc` = 3 when `f_70000a7e80` fails | C |
| `0x700108aea0` | empty virtual, 5 lines: prologue and return only | I |
| `0x700108aea4` | slot 7: switches on the state at `+0xc` (0/1/2) and tail-dispatches `+0x68` for state 0 | I |
| `0x700108aefc` | writes state 4 into the int at `+0xc` | I |
| `0x700108af08` | updates int `+0xc` to `x1` when different; returns 0 | I |
| `0x700108af1c` | slot 2 returns `x0 + 0x53f`, the "`PAUSE_ONLINE_GAME2PAUSE`" name | C |
| `0x700108af28` | slot 24 returns the constant 0 | I |
| `0x700108af30` | installs pointer from `+0xa0` plus `0x10` into `x0` pair | I |
| `0x700108af48` | empty virtual slot 0, 5 lines; the destructor `f_700108af4c` calls it then frees | I |
| `0x700108af4c` | vtable slot 1 destructor: calls `f_700108af48` then frees | C |
| `0x700108af70` | pause2game slot 5: ors the `+0x39e` byte of the `+0x778` object into the `+0x19` flag, then `f_70010865e`... | C |
| `0x700108b0a8` | empty virtual, 5 lines: prologue and return only | I |
| `0x700108b0ac` | slot 7: three-case jump table at `+0x8d4` on the `+0xc` state, calling `f_700108b18c` and storing a result | I |
| `0x700108b18c` | pause-menu dispatch: `f_7000a41a0c` on the `+0xe0` object, then the `+0x90` virtual keyed by `+0xab0`'s +... | I |
| `0x700108b268` | writes state 4 into the int at `+0xc`, the pause2game variant | I |
| `0x700108b274` | updates int `+0xc` to `x1` when different; returns 0 | I |
| `0x700108b288` | slot 2 returns `x0 + 0xa87`, the "`PAUSE_ONLINE_PAUSE2GAME`" name | C |
| `0x700108b294` | slot 24 returns the constant 0 | I |
| `0x700108b29c` | installs pointer from `+0xa8` plus `0x10` into `x0` pair | I |
| `0x700108b2b4` | empty virtual slot 0, 5 lines; the destructor `f_700108b2b8` calls it then frees | I |
| `0x700108b2b8` | vtable slot 1 destructor: calls `f_700108b2b4` then frees | C |
| `0x700108b2dc` | remote2pause slot 5: gated by `f_70000a7e80`, `f_7001086b48` on `+0x798`, then `f_7001088590`/`f_7001088a90` | C |
| `0x700108b370` | empty virtual, 5 lines: prologue and return only | I |
| `0x700108b374` | slot 7: for `+0xc` == 0 calls `f_7000f34460` on the `+0xaa8` object and then a virtual | I |
| `0x700108b3e4` | writes state 3 into the int at `+0xc` | I |
| `0x700108b3f0` | updates int `+0xc` to `x1` when different; returns 0 | I |
| `0x700108b404` | slot 2 returns `x0 + 0x873`, the "`PAUSE_ONLINE_REMOTE2PAUSE`" name | C |
| `0x700108b410` | slot 24 returns the constant 0 | I |
| `0x700108b418` | batter-up slot 3: logs the "`GAME_STATE_BATTER_UP: state = NONE`" banner plus a newline and clear... | C |
| `0x700108b4ac` | logs the "`GAME_STATE_BATTER_UP: state = NONE`" banner and clears the bytes at `+0x24`/`+0x27`/`+0x31` | C |
| `0x700108b500` | batter-up state setter: stores (`x1`, `x2`) at `+0x18` and switches over the 0..10 table at `+0x8de` | C |
| `0x700108b628` | batter-up slot 5, 505 ops: the `SELECT_PITCH` branch plus a "`We're trying to crash 1.`" debug pa... | C |
| `0x700108be8c` | reads `f_70016703f0` field `+0x8`, calls `f_7000d1ee78`, then `f_70010871b0` | I |
| `0x700108c030` | `WALK_UP_PRES` step: `f_7000ed2780`/`f_7000ed5504`, a `f_70000aa6c0` gate, then `f_70010e62c4`/`f_70010a5544` | C |
| `0x700108c1a0` | per-frame update: advances float timer `+0x8` then resets it | I |
| `0x700108c904` | `PLAYERS_SETUP` step: polls `f_7000f29804` on the `+0xce8` object, logs via `f_7000574c40` and reads `+0x3c` | C |
| `0x700108c9b8` | dispatches virtual `+0x160` on `+0x798` object, calls `f_700028c3e8` | I |
| `0x700108cae0` | probes `f_70010a5544`, dispatches virtual `+0xc0`, calls `f_70010aa6f0` | I |
| `0x700108cc58` | `WALK_UP_PRES` step two: `f_70010a5544` gate then `f_70010a662c`/`f_70010a778c`, and stores the result at... | C |
| `0x700108cd24` | enters `PLAYERS_SETUP`: stores state 3 at `+0x18`, logs the banner, then `f_70003f4754`/`f_70000a7360`... | C |
| `0x700108ce48` | clears bytes `+0x2a` and `+0xbb`, calls `f_7000f25ec0`, ends putchar | C |
| `0x700108cf34` | batter-up `SELECT_PITCH` state update: works on the `+0x128` object via `f_7000d1eef4`, then the pitc... | C |
| `0x700108d194` | passes `+0x18` to `f_7000e23cec`, checks `+0x30` via `f_70008dc780` | I |
| `0x700108d340` | returns early unless byte at `+0x418` set; two state guards | I |
| `0x700108d4ec` | batter-up handler for the `MANAGER_MODE` and `LAUNCH_PITCH` states; branches on `f_7000203238` and... | C |
| `0x700108d5d0` | dispatches virtual `+0x58` with 6 on `+0xa08` object | I |
| `0x700108d720` | branches on int `+0x34`, passes `0x150` to `f_70005e8834` | I |
| `0x700108d808` | dispatch routine: calls `f_70000aaea0` and `f_7000d9af58`, then the IN_PITCH handler `f_700108e610`; 5... | I |
| `0x700108d9d0` | `PLAYERS_SETUP` step: calls `f_70010a5544`, then dispatches the virtual `+0x80` method on the object it... | C |
| `0x700108daa0` | probes `f_70010a5544`, dispatches virtual `+0xc0`, calls `f_70010837d0` | I |
| `0x700108dba4` | dispatches virtual `+0xe8` on `+0xb40` object, ends putchar | C |
| `0x700108dca4` | batter-up state-NONE enter: clears the `+0x29`/`+0x2b`/`+0x2f` flags and calls `f_7000d81dd8`, `f_7000d827`... | C |
| `0x700108dd14` | when `+0x18`==0xa and `+0x30`==2, tails `f_70005e6830` with 3 | I |
| `0x700108dd48` | vtable slot 9 start method: three `f_70005e6830` calls with `x3`=3, ids `0x290` and `0x5b` shown | I |
| `0x700108debc` | state-NONE handler: clears `+0x18`, calls `f_7001080700`, then compares a value against `0x119` | C |
| `0x700108e1bc` | vtable slot 10 stop method: releases ids `0x290` and `0x5b` through `f_70005e69d0`, plus a `0x152` tail call | I |
| `0x700108e2e8` | returns 1 when `f_70000aa6c0` true, else reads `+0x680` object | I |
| `0x700108e328` | guard-flag helper: tests the acquire-load byte at `+0xc80` and fills the table reached from `+0xc88`... | I |
| `0x700108e4ec` | `MANAGER_MODE` handler: branches on the byte at `+0x28` and the Exit menu option before calling f_700... | C |
| `0x700108e610` | IN_PITCH handler: gets an object from `f_70002e2348` and dispatches its virtual `+0x60` method with `x1`=1 | C |
| `0x700108e73c` | predicate on the state word at `+0x18`: true for the values 4, 6 or 9 | I |
| `0x700108e784` | predicate on the state word at `+0x18` (values 3 and 5) that also calls `f_70000a7770`/`f_70000a77f0` a... | I |
| `0x700108e820` | predicate that dispatches the virtual `+0x80` method and tests the byte at `+0x28`; returns 1 otherwise | I |
| `0x700108e900` | ORs the bytes at `+0x498` and `+0x4a0`, then tail-dispatches the virtual `+0x88` method on the holder | I |
| `0x700108e9d8` | when the state at `+0x18` is 2, zeroes `+0x1c` and calls `f_70010aa6f0` on the `+0xb40` object | I |
| `0x700108ea54` | eight-entry sibling of slot 32: the same state==2 test on `+0x8`, zeroing `+0xc` via `f_70010aa6f0` | I |
| `0x700108ead0` | slot 33: dispatches virtual `+0xb8` on the `+0xb40` object and stores the `+0xb70` value in the `+0x1c` d... | I |
| `0x700108eb54` | eight-entry sibling of slot 33: the same `+0xb8` dispatch, result stored in the `+0xc` dword | I |
| `0x700108ebd8` | slot 34: sets two render-state values, `f_700133fcc0`(1,`0xff`,1) and `f_7001340040`(`0x14`,2,`0xffff`) | I |
| `0x700108ec04` | eight-entry vtable slot 5: the same two render-state calls, (1,`0xff`,1) then (`0x14`,2,`0xffff`) | I |
| `0x700108ec30` | slot 35: calls `f_7000d1eef4` on the `+0x128` object, then `f_700133fcc0`(0,`0xff`,1) and tails `f_70013400e0` | I |
| `0x700108ec68` | eight-entry sibling of slot 35: the same `f_7000d1eef4` call, then (0,`0xff`,1) and `f_70013400e0` | I |
| `0x700108eca0` | slot 31: indexes `0x5e` into the table at `+0x680` and clears the dword just before the returned pointer | I |
| `0x700108ed04` | empty function, 5 lines: vtable slot 0 stub with prologue and return only | I |
| `0x700108ed08` | destructor stub: tail-calls free on `x0` (slot 1) | I |
| `0x700108ed0c` | name getter: returns this`+0x65`, where the "`GAME_STATE_BATTER_UP`" literal sits | C |
| `0x700108ed18` | bitmask test on the state word at `+0x18`: returns bit (state-5) of the `0x16` mask | I |
| `0x700108ed34` | returns 1 when the state word at `+0x18` equals 3 | I |
| `0x700108ed44` | returns 1 when the state word at `+0x18` equals 5 | I |
| `0x700108ed54` | returns 1 when the state word at `+0x18` equals 7 | I |
| `0x700108ed64` | returns 1 when the state word at `+0x18` equals 9 | I |
| `0x700108ed74` | constant stub: vtable slot 23 returns 0 | I |
| `0x700108ed7c` | thunk: tail-dispatches the virtual `+0xc0` method of the object at `x0` | I |
| `0x700108ed88` | empty function, 5 lines: slot 0 stub of the 8-entry vtable `0x70021e2838` | I |
| `0x700108ed8c` | destructor stub: subtracts `0x10` from this and tail-calls free | I |
| `0x700108ed94` | pause-menu update: calls `f_700108eeb0`, zeroes `+0x10` and switches on the `+0xc` state (2..5), reachi... | I |
| `0x700108eeb0` | probes `f_70000a74f0` and `f_7001083200`, then `f_700108330c`, stores `+0xc` | I |
| `0x700108ef90` | checks simulate-to-end prompt `f_7000eb45b4`/`f_7000eb466c`, calls `f_700108f44c` | I |
| `0x700108f034` | reads menu entry via `f_7000a57d6c`, dispatches virtual `+0x70` | I |
| `0x700108f164` | pause-menu slot 7: tests the `+0xc` state in 2..5, reads the `+0xd50` field and tail-dispatches the v... | I |
| `0x700108f1e0` | counts down float `+0x10`, checks UIOnline score post done | C |
| `0x700108f2bc` | checks `f_7001083c74` then `f_70000a7360`, tails `f_7000d6d4c4` | I |
| `0x700108f3dc` | for pause states 3 and 4 calls `f_7000ed2780`, `f_7000eb1170` and `f_7001386058`, then tails `f_7000d6d4c4` | I |
| `0x700108f44c` | online flow: checks `+0x18`, calls `f_7000eb1474` and `f_7000df2bb0` | C |
| `0x700108f4dc` | sets the byte at `+0x14` of the object at `x0` to 1 | I |
| `0x700108f4e8` | destructor stub: passes `x0` straight to free | I |
| `0x700108f4ec` | name getter: returns this`+0xa9f`, the "`PAUSE_STATE_CONSOLE_ERROR`" literal | C |
| `0x700108f4f8` | clears the 64-bit `+0x18` and 32-bit `+0x20` fields of the object | I |
| `0x700108f504` | game-intro enter: clears `+0x18`, calls `f_70005748ac`, writes a float constant to `+0x20` and tail-dis... | I |
| `0x700108f564` | game-intro state machine: switches on `+0x18` == 1 and the sub-state at `+0x1c`, with 9 indirect calls | I |
| `0x700108f708` | empty function, 5 lines: slot 6 stub with no operations | I |
| `0x700108f70c` | slot 32: dispatches virtual `+0xb8` on the `+0xb40` object, increments the `+0x20` counter and writes i... | I |
| `0x700108f754` | eight-entry sibling of slot 32: the same `+0xb8` dispatch with the counter at `+0x10` and the result... | I |
| `0x700108f79c` | empty function, 5 lines: slot 0 stub of vtable `0x70021e2998` | I |
| `0x700108f7a0` | destructor stub: tail-calls free with `x0` unchanged | I |
| `0x700108f7a4` | name getter: returns this`+0xc83`, the "`GAME_STATE_GAME_INTRO`" literal | C |
| `0x700108f7b0` | constant stub of vtable `0x70021e2998` slot 11: returns 1 | I |
| `0x700108f7b8` | empty function, 5 lines: slot 0 stub of vtable `0x70021e2ab0` | I |
| `0x700108f7bc` | deleting-destructor stub of vtable `0x70021e2ab0` slot 1: subtracts `0x10`, then tail-calls free | I |
| `0x700108f7c4` | game-over enter: prints the state name at `+0x9b1`, clears `+0x18` and switches on the `+0x1c` sub-state | C |
| `0x700108f87c` | sets the game-over state at `+0x18` from `x1`, stores the sub-state at `+0x1c` and prints the table's s... | C |
| `0x700108f8f4` | getter: returns 1 when the byte at `+0x31` is zero | I |
| `0x700108f904` | game-over presentation machine: mercy rule, team tombstones and moments outro, branching on `+0x18`... | C |
| `0x700108fed4` | stores the `+0x1c` sub-state from `x1` and logs the table name that matches the `+0x18` state | C |
| `0x700108ff50` | post-game-menu state machine: branches on `+0x18`/`+0x1c` through the `PRES_GROUP_A` and wait-for-mes... | C |
| `0x70010906bc` | builds the game-over message: picks the griefing or mercy-rule text and passes it to the message... | C |
| `0x70010907f8` | wait-for-message step: calls `f_70005748ac`, scales a float by 5.0 and tests the `+0x1c` sub-state | C |
| `0x70010908d4` | state-NONE handler: dispatches `+0x80` on the `+0xb40` manager, logs, and clears the `+0x32` byte | C |
| `0x7001090a58` | post-game-menu advance: dispatches the virtual `+0xa0` method on the `+0xb40` manager and logs the st... | C |
| `0x7001090bf0` | game-over helper: dispatches `+0xa0` on the `+0xb40` manager and reads the `+0x18`/`+0x1c` state pair | C |
| `0x7001090cdc` | switches on byte from `f_7001824b74`(`0x13`)==4, calls `f_7000edda58` | I |
| `0x7001090d88` | `PRES_REEL` step: dispatches `+0x1b0` on the `+0xff0` object and drives the switch to the post-game menu | C |
| `0x7001090fec` | `PRES_GROUP_B` step: tests the `+0x3a3` byte of the `+0xaa8` object and advances the sub-state | C |
| `0x70010911d8` | `PRES_COPYRIGHT` step: checks the `+0x3a3` byte on the `+0xaa8` object before running the copyright screen | C |
| `0x7001091330` | highlight-reel step: gates on the `+0x2c`/`+0x2d` flags and calls the `_HLREEL_` helpers | C |
| `0x70010915a0` | tests the `+0x58` dword of the `+0xac0` object, then dispatches on the `+0xff0` object and the `+0x1c` state | C |
| `0x70010916e8` | checks bytes `+0x2c`/`+0x2d` and `f_7000def94c`, calls `f_70010a7b18` | I |
| `0x7001091844` | calls `f_7000f32490` with `0x64` on the `+0x778` object, then `f_700107f9e0` and `f_700107eca8` | C |
| `0x70010918e8` | looks up the id at `+0x698` through `f_700107ef54` and, when found, calls `f_7000ed2780` | C |
| `0x7001091988` | state-NONE handler: dispatches `+0x80` on the `+0xb40` manager and runs the dissolve effect through f... | C |
| `0x7001091b40` | fills the pitcher line from the `+0x778` object by calling `f_7000f35764` with the IP/H/SO/BB/ER form... | I |
| `0x7001091e78` | `REPLAY_VAULT` state: plays the replay via `f_70002379a0` and then hands off to the `+0xaa8` object | C |
| `0x7001091f24` | slot 6: clears `+0x18`, logs the `+0x9b1` name and writes `x20` into the table entry reached from `+0xd00` | C |
| `0x7001091fa0` | returns true when int `+0x18` is 10 or 14 | I |
| `0x7001091fb4` | reel start: calls `f_70010a7af0` on the `+0xb40` manager and stores `x1` in the `+0x33` byte | C |
| `0x700109201c` | slot 32: for state 4 dispatches the `+0x1c0` method of the `+0xb40` manager, otherwise the `+0x1b8` one | I |
| `0x7001092088` | eight-entry sibling: the same state-4 test on `+0x8` with the `+0x1c0` / `+0x1b8` dispatch | I |
| `0x70010920f4` | performance-eval and player-of-the-game presentation machine, 260 lines with 5 indirect calls | C |
| `0x7001092480` | adjusting thunk in an eight-entry vtable: subtracts `0x10` from this and tail-calls the `PERFORMANCE`... | I |
| `0x7001092488` | slot 34: only when the `+0x18` state equals 0xc does it tail-call `f_70010908d4`, otherwise it returns | I |
| `0x700109249c` | eight-entry slot 7: for state 0xc at `+0x8`, subtracts `0x10` and tail-calls `f_70010908d4` | I |
| `0x70010924b4` | returns 1 when the state word at `+0x18` is greater than 4 | I |
| `0x70010924c4` | slot 25: tests (state & ~4) against 8, returning 0 only when they are equal | I |
| `0x70010924d8` | empty function, 5 lines: slot 0 stub of vtable `0x70021e2b00` | I |
| `0x70010924dc` | deleting-destructor stub of vtable `0x70021e2b00` slot 1: tail-calls free on this | I |
| `0x70010924e0` | name getter: returns this`+0xb5a`, the "`GAME_STATE_GAME_OVER`" literal | C |
| `0x70010924ec` | empty function, 5 lines: slot 0 stub of vtable `0x70021e2c28` | I |
| `0x70010924f0` | deleting-destructor stub of vtable `0x70021e2c28` slot 1: subtracts `0x10`, then tail-calls free | I |
| `0x70010924f8` | destructor stub: tail-calls free, 7 lines, in a three-slot vtable | I |
| `0x70010924fc` | virtual-call thunk: rebuilds the object from the `+0x10`/`+0x20` pair and tail-dispatches through `x4` | I |
| `0x7001092518` | inning-over `PRESENTATION` enter: calls method `0x11` on the `+0x5d8` manager, then the presentation... | C |
| `0x700109276c` | inning-over main update: runs the `START_INNING_PRES` / `CHECK_SUB` / DONE sub-states with 24 ind... | C |
| `0x7001093278` | inning change: calls `f_7000d1eef4`(1,1) on `+0x128` owner | I |
| `0x7001093390` | checks mode `+0x20`==9 on `+0x6b8` object, calls `f_70010a755c` | I |
| `0x70010934d8` | slot 6: when the `+0x20` flag is set, calls `f_7000eb466c` on the `+0x848` object plus `f_7001674708`/f_7... | I |
| `0x7001093558` | dispatches virtual `+0xb8` on `+0xb40` object, ends `f_70005e69d0` `0x28b` | I |
| `0x70010936c4` | thunk: subtracts `0x10` from this and tail-calls `f_7001093558` | I |
| `0x70010936cc` | empty function, 5 lines: slot 0 stub of vtable `0x70021e2d38` | I |
| `0x70010936d0` | deleting-destructor stub of vtable `0x70021e2d38` slot 1: tail-calls free on this | I |
| `0x70010936d4` | name getter: returns this`+0x8c2`, the "`GAME_STATE_INNING_OVER`" literal | C |
| `0x70010936e0` | empty function, 5 lines: slot 0 stub of vtable `0x70021e2e50` | I |
| `0x70010936e4` | deleting-destructor stub of vtable `0x70021e2e50` slot 1: subtracts `0x10`, then tail-calls free | I |
| `0x70010936ec` | in-play NULL enter: prints the `+0xacb` name when `+0xc` was set, then clears `+0xc` through `+0x20` | C |
| `0x7001093730` | in-play enter: zeroes `+0x14`/`+0x16`/`+0x30`/`+0x18`, sets the `+0x450` byte and calls `f_7000d6d22c` | I |
| `0x70010937a0` | in-play leave: clears `+0x14`/`+0x18`/`+0x24` and the `+0x450` byte, then calls `f_7000d9a51c` and `f_7000d9`... | I |
| `0x7001093804` | slot 9: starts ids `0x38` and `0x41` (`x3`=3) through `f_70005e6830` plus a third tail call | I |
| `0x70010939dc` | in-play main update: switches between the `IN_PLAY`, `IN_PITCH` and `POST_PITCH` sub-states, 558... | C |
| `0x700109419c` | slot 10: releases ids `0x38`, `0x41` and `0x28b` through `f_70005e69d0`; body has 2 unreachable trap sites | I |
| `0x7001094320` | reads `+0x148` sub-object int `+0x8` and pointer `+0x10`, tests `+0x10` | I |
| `0x7001094390` | when `+0x148` int `+0x8`==6, passes pointer `+0x10` to `f_7001469d50` | I |
| `0x70010943c0` | builds a string from `x2` entries, calls `f_7001443010` and tails `f_7001c1fb40` | I |
| `0x700109448c` | in-play state dispatching: routes to the `POST_PITCH`, `PLAY_OVER` and `ANIM_SEQUENCE` sub-handlers | C |
| `0x70010946dc` | `POST_PITCH` timing step: adds the float at `+0x30` to a running total and logs the plate_appearance_id | C |
| `0x70010947cc` | play-over transition: sets `+0x10` to 1 and drives the `+0x700` object through `f_7000d55b60` and f_700... | I |
| `0x70010948ec` | `PLAY_OVER` timing step: adds the float at `+0x30` and calls `f_7001094c88` before logging | C |
| `0x70010949d8` | passes `+0xc` to `f_7000e23cec`, then `f_70010e6414` and `f_70010a7d00` | I |
| `0x7001094afc` | `ANIM_SEQUENCE` step: picks between the `IN_PLAY` and `PLAY_OVER` transitions after the `+0x30` timer | C |
| `0x7001094c88` | play-over update: clamps float to >=1.0, calls six helpers | I |
| `0x70010958e0` | tests `+0x358` pointer and byte `+0x540`, then `f_7000d1eaf4` | I |
| `0x700109599c` | compares `f_700165b6d8` result with epsilon `0x3727c5ac`, writes `+0x3ac` | I |
| `0x7001095a10` | iterates list at `+0x20` with `f_700032b744` and `f_700032b3c0` | I |
| `0x7001095a98` | stores args and calls `f_70005e8834` and `f_70005e6b40` with `0x22a` | I |
| `0x7001095b00` | animation-sequence state: probes `f_70000a77f0`, calls `f_70000c4720` | I |
| `0x700109614c` | slot 24: for state 1 returns the negation of `f_70000a7360`(), otherwise 1 | I |
| `0x7001096180` | slot 26: returns 1 only when the `+0xc` state is above 3 and `f_70000a7360`() returned 0 | I |
| `0x70010961b4` | deleting-destructor stub of vtable `0x70021e2ea0` slot 1: tail-calls free on this | I |
| `0x70010961b8` | name getter: returns this`+0x28`, the "`GAME_STATE_IN_PLAY`" literal | C |
| `0x70010961c4` | returns 1 when the state word at `+0xc` equals 1 | I |
| `0x70010961d4` | returns 1 when the state word at `+0xc` equals 2 | I |
| `0x70010961e4` | returns 1 when the state word at `+0xc` equals 3 | I |
| `0x70010961f4` | slot 22: returns 1 when (state & ~1) at `+0xc` equals 4 | I |
| `0x7001096208` | constant stub: slot 25 returns 0 | I |
| `0x7001096210` | constant stub: slot 27 returns 1 | I |
| `0x7001096218` | constant stub: slot 28 returns 1 | I |
| `0x7001096220` | lineup-intro enter: clears `+0x2a`, queries `f_70005398c0` with a float constant and sets `+0x2a`/`+0x34` | C |
| `0x7001096270` | lineup-intro screen setup: reads the lineup tables at `+0x688`/`+0x6b8` and builds the intro UI | C |
| `0x7001096504` | lineup-intro leave: clears `+0x20`/`+0x29` and the `+0x7b` byte, then triggers the effect through f_700... | I |
| `0x700109659c` | slot 9: starts ids `0x11e` and `0x1a6` through `f_70005e6830` with `x3`=3 | I |
| `0x70010965e4` | handles ids `0x1a6`/`0x11e`: zeroes `+0x18`/`+0x2c`, calls `f_7000f1eba4` | I |
| `0x7001096708` | slot 10: releases ids `0x11e` and `0x1a6` through `f_70005e69d0` | I |
| `0x7001096744` | lineup-intro main update: 711 lines with 37 virtual dispatches driving the intro camera and UI | I |
| `0x7001097118` | passes `+0x18` to `f_7000e23cec`, then `f_7001824c18` and `f_7000d40138` | I |
| `0x7001097210` | dispatches virtual `+0x80` with 0xb on `+0x798` object, stores `+0x18` | I |
| `0x70010973c0` | when `f_70000a7fa0` true stores 5 at `+0x18`, else `f_70010e6318` | I |
| `0x70010974dc` | dispatches virtual `+0xb8` on `+0xb40`, then `f_7000e23cec` on `+0x128` | I |
| `0x70010975e4` | thunk: subtracts `0x10` from this and tail-calls `f_70010974dc` | I |
| `0x70010975ec` | slot 33: calls `f_7000d1d484` with (0,1,0) on the `+0x128` object and switches on the `+0x2c` field | I |
| `0x7001097714` | thunk: subtracts `0x10` and tail-calls the slot-33 method `f_70010975ec` | I |
| `0x700109771c` | raises int `+0x20` to `x1` and clears byte `+0x29` | I |
| `0x7001097734` | empty function, 5 lines: slot 0 stub of vtable `0x70021e2fb0` | I |
| `0x7001097738` | deleting-destructor stub of vtable `0x70021e2fb0` slot 1: tail-calls free on this | I |
| `0x700109773c` | name getter: returns this`+0x6c7`, the "`GAME_STATE_LINEUP_INTRO`" literal | C |
| `0x7001097748` | constant stub of vtable `0x70021e2fb0` slot 11: returns 1 | I |
| `0x7001097750` | constant stub: slot 12 returns 1 | I |
| `0x7001097758` | returns 0 when the state word at `+0x18` equals 6, otherwise 1 | I |
| `0x7001097768` | empty function, 5 lines: slot 0 stub of vtable `0x70021e30d0` | I |
| `0x700109776c` | deleting-destructor stub of vtable `0x70021e30d0` slot 1: subtracts `0x10`, then tail-calls free | I |
| `0x7001097774` | allocates `0x28`-byte object, installs vtable from `+0xa80`, stores `+0x1c` | C |
| `0x70010977f4` | if `f_7000d74ba4` true returns low bit of `f_7000d7759c` result | I |
| `0x7001097838` | empty function, 5 lines: slot 4 stub of the `PAUSE_STATE_PAUSE` vtable `0x70021e3120` | C |
| `0x700109783c` | on ids `0x2e6`/`0x2e4` toggles byte `+0xabc` and writes `+0xac0` | I |
| `0x7001097880` | menu handler: checks `f_700108577c`, reads `+0xce8`, tails `f_700109a504` | I |
| `0x7001097b78` | pause-menu main update: 630 lines, 13 virtual dispatches, routes to the save, data-utility and ex... | C |
| `0x7001098464` | fires event `0x132` via `f_70005e6b40`, probes `f_70000a7fa0`, calls `f_7000f3376c` | I |
| `0x7001098538` | dispatches virtuals `+0x60` and `+0x68` on `+0x420` sub-object | I |
| `0x7001098850` | pause-menu option step: polls the `+0xac8` object via `f_7000f1eaa0` and settles the render state | I |
| `0x7001098928` | countdown helper: decrements the `+0x28` counter and calls `f_700109a2d0` after `f_7000f1ed10`/`f_7000f1`... | I |
| `0x7001098a70` | fires `0x132` event, dispatches virtual `+0x68` on `+0x420` | I |
| `0x7001098b00` | sibling countdown: decrements the `+0x28` counter, then polls `f_7000f1e800` | I |
| `0x7001098be8` | clears byte `+0x39f`, checks score post via `f_7000eb108c` | I |
| `0x7001098dcc` | creates lazy `+0xaa0` object, passes `+0x698` to `f_700107ef54` | I |
| `0x7001098ef8` | checks `f_70000a7360` and `f_7001086bb0` on `+0x798`, calls `f_70013400e0` | I |
| `0x7001099014` | opens the data-utility / in-game-save flow from the pause menu | C |
| `0x7001099220` | shows the "`Auto-save Failed`" message and stops the pause-menu sound ids | C |
| `0x70010993c4` | switches on int `+0x388`==7, calls `f_7001086b48` and `f_7001386044` | I |
| `0x7001099480` | clears `+0x39f`, exits online screen, calls `f_70010837d0` | C |
| `0x70010995a4` | fires `0x132` event, calls `f_7000f3414c` and `f_7000d1e7d0` on `+0xaa8` | I |
| `0x7001099748` | pause-menu confirm: tests `f_7001086bb0` on the `+0xab0` object and settles the render state | I |
| `0x70010998ac` | gates on `f_70000a7360` and `f_7001086bb0`, dispatches virtual `+0x58` | I |
| `0x7001099ab8` | pause enter: reads the dialog type at `+0x4c` of the `+0x688` object and branches to the dialog or ex... | I |
| `0x7001099c28` | pause menu builder: logs "`PauseMenu option %d`" per entry, allocates from the UI engine pool and... | C |
| `0x700109a110` | menu option handler: memcpy a copy, then `f_70005e8834` and `f_70005e6b40` | C |
| `0x700109a1cc` | calls `f_70013400e0`(0,`0xff`,1), `f_7001386058`, tails `f_7000ecc9c4` | I |
| `0x700109a224` | calls `f_70013400e0`(0,`0xff`,1) and `f_700108710c`, tails `f_7000ecc9c4` | I |
| `0x700109a278` | calls `f_70013400e0`(0,`0xff`,1), `f_7001386058`, tails `f_7000ecc9c4` | I |
| `0x700109a2d0` | calls `f_70013400e0`(0,`0xff`,1), `f_7000f1ed28`, `f_7001386058` | I |
| `0x700109a3a4` | sets byte `+0x98`, calls `f_70013400e0`(1,`0xff`), tails `f_70005e69d0` `0x163` | I |
| `0x700109a470` | slot 9: starts ids `0x217` and `0x163` through `f_70005e6830` with `x3`=5 | I |
| `0x700109a4c4` | empty function, 5 lines: prologue and return only, no vtable slot | I |
| `0x700109a4c8` | slot 10: releases ids `0x217` and `0x163` through `f_70005e69d0` | I |
| `0x700109a504` | fires `0xd8` event, sets byte `+0x33`, calls `f_7001082680` | I |
| `0x700109a590` | pause-menu close: restores the render state, then calls `f_700108710c` and `f_7000ecc9c4` | I |
| `0x700109a648` | deleting-destructor stub of vtable `0x70021e3120` slot 1: tail-calls free on this | I |
| `0x700109a64c` | name getter: returns this`+0x50c`, the "`PAUSE_STATE_PAUSE`" literal | C |
| `0x700109a658` | constant stub: slot 23 returns 0 | I |
| `0x700109a660` | destructor stub: tail-calls free, slot 1 of a three-slot vtable | I |
| `0x700109a664` | virtual-call thunk: rebuilds the object from `+0x10`/`+0x20` and tail-dispatches through `x4` | I |
| `0x700109a680` | play-over `POST_PLAY` enter: clears `+0x8`/`+0x18`/`+0x1d`/`+0x2c`, stores 2 at `+0x24` and prints the stat... | C |
| `0x700109a6a8` | play-over WAIT enter: clears `+0x8`/`+0x1c`, starts the play-over sequence and decodes a `0xf000` field | C |
| `0x700109a978` | calls `f_7000d4be9c`(0) on `+0x6b8` object, reads int `+0x200` | I |
| `0x700109aa1c` | sets state `+0x20`=6, branches on byte `+0x19`, calls `f_70010e636c` | I |
| `0x700109ab58` | checks `f_7000d6d81c`/`f_7000d6d82c` on `+0xb30`, clears `+0x2c` | I |
| `0x700109ac2c` | play-over leave: calls `f_70005e6b40` with `0x229`/`0x14e` and clears the `+0x2c` field | I |
| `0x700109ac9c` | gates on `f_7000d7412c` for `+0x798` object, then `f_7000d55b00` | I |
| `0x700109ade4` | challenge handler: checks `f_7000d1b870` on `+0x128`, calls `f_7000d1f938` | I |
| `0x700109af70` | play-over main state machine for the EXIT, `PRES_GAMEOVER`, `POST_PLAY`, `PRES_ENDOFPLAY`,... | C |
| `0x700109c0b8` | WAIT timer: accumulates the float at `+0x8`, resets it and runs the wait check through `f_7000a8325c` | C |
| `0x700109c1b4` | play-over `PRES_LOAD`: stores 3 at `+0x24`, prints the state name and loads the next sequence | C |
| `0x700109c414` | dispatches virtual `+0x38` on `+0x128` object, calls `f_700109ac9c` | I |
| `0x700109c534` | passes `+0x24` to `f_7000e23cec`, dispatches virtual `+0xc0` on `+0xad0` | I |
| `0x700109c608` | `PRES_LOAD` step: dispatches `+0xc0` on the `+0xb40` manager and calls `f_70010e672c` with `f_70010a662c` | C |
| `0x700109c800` | reads `+0x24` state, calls three helpers, stores result at `+0x28` | I |
| `0x700109c8bc` | large game-over handler: six calls then tail `f_7000d9af58` | I |
| `0x700109cbe8` | play-over effect step: reads the `+0x3d` byte of the `+0x6b8` object and runs the `+0xad0` object with... | I |
| `0x700109cd28` | game-over setup reading `+0x24` and `+0x5d8`, tail `f_7001c1fb40` | I |
| `0x700109ce30` | `CHALLENGE_PLAY` state: dispatches `+0xc0` on the `+0xb40` manager and sets the `+0x24` stage | C |
| `0x700109cf7c` | play-over EXIT: gated on the `+0x1d` flag, runs the exit and teardown sequence on the `+0x6b8` object | C |
| `0x700109d3d8` | slot 32: for stage 8 or 5 dispatches `f_7000ecd770` on the object reached from `+0xd00` | I |
| `0x700109d438` | eight-entry sibling of slot 32: the same stage-8/5 test on `+0x14` and `f_7000ecd770` | I |
| `0x700109d498` | slot 33: after the `+0xb8` dispatch, rewrites the `+0x24` stage when it is 8 | C |
| `0x700109d510` | eight-entry slot 3: the same `+0xb8` dispatch, then the stage-8 test on `+0x14` | C |
| `0x700109d588` | queries `+0xb40` object via virtual `+0x80`, stores result at `+0x30` | I |
| `0x700109d65c` | slot 9: starts ids 0x0 and `0x60` through `f_70005e6830` (`x3`=3 then `x3`=1) plus a tail call | I |
| `0x700109d6e0` | id dispatcher: switches `x0` over the ids `0x1a5`/`0x1a6`/`0x215`/`0x237` and runs the matching play-over step | I |
| `0x700109d850` | slot 10: releases the ids 0x0, `0x60` and `0x237` through `f_70005e69d0` | I |
| `0x700109d8bc` | empty function, 5 lines: slot 0 stub of vtable `0x70021e3258` | I |
| `0x700109d8c0` | deleting-destructor stub of vtable `0x70021e3258` slot 1: tail-calls free on this | I |
| `0x700109d8c4` | name getter: returns this`+0x8d6`, the "`GAME_STATE_PLAY_OVER`" literal | C |
| `0x700109d8d0` | slot 20: true when the `+0x24` stage is 1 and the following word is non-zero | I |
| `0x700109d8e4` | slot 22: bitmask `0x1d` over the `+0x24` stage values 5 and up | I |
| `0x700109d900` | returns 0 when the `+0x24` stage equals 8, otherwise 1 | I |
| `0x700109d910` | empty function, 5 lines: slot 0 stub of vtable `0x70021e3378` | I |
| `0x700109d914` | deleting-destructor stub of vtable `0x70021e3378` slot 1: subtracts `0x10`, then tail-calls free | I |
| `0x700109d91c` | substitution enter: starts the dissolve effect when the guard passes and stores the result at `+0x30` | I |
| `0x700109d968` | compares a float with 15.0 and decrements counter at `+0x20` | I |
| `0x700109d9c0` | substitution enter: calls `f_7000f25f3c` on the `+0xbf0` object and `f_7001071480` on the `+0xad8` object | I |
| `0x700109dcd0` | substitution main update: 865 lines with 8 virtual dispatches switching on the `+0x18` stage | I |
| `0x700109e850` | virtual `+0xc0` gate on `+0xb40` object, then `f_7000ecd928` | I |
| `0x700109e964` | picks `f_7000d1e798` or `f_7000d1e7b8` after virtual `+0xc0` test | I |
| `0x700109eaf0` | virtual `+0xc0` gate then `f_7000f34ab0` and dissolve FX | I |
| `0x700109ec00` | OSD builder over `+0xaa8`, tails virtual `+0x68` | I |
| `0x700109ee54` | substitution sub-step: dispatches `+0x38` on the `+0x128` object and drives the bullpen action f_7000... | I |
| `0x700109efb0` | virtual `+0x38` on `+0x128`; clears `+0x20`, sets `+0x18`=0xf | I |
| `0x700109f284` | OSD update setting duration 0xf and calling bullpen action | I |
| `0x700109f5e0` | second `+0xaa8` OSD wrapper, tails virtual `+0x68` | I |
| `0x700109f888` | substitution sub-step: reads the `+0x420` object and runs `f_7000f1e710`/`f_7000f1e6ac` before the `+0x3`... | I |
| `0x700109fa0c` | OSD path: `+0x128` virtual `+0x38`, then `f_700108656c` | I |
| `0x700109fc4c` | substitution sub-step: the `+0x38` dispatch, then `f_7000f34ab0`/`f_7000f3467c` and the dissolve effect | I |
| `0x700109fd70` | reads `+0xaa8` object then tails `f_7001386058` | I |
| `0x700109ffb0` | substitution sub-step: reads the `+0x420` object, runs `f_7000f34ab0` and tails `f_7000d9b4b0` | I |
| `0x70010a017c` | substitution step over the `+0xaa8` object: `f_7001088900`/`f_7001086bb0` with the dissolve effect | I |
| `0x70010a02b8` | substitution confirm step: `f_700108656c` with the `f_70000a7ad0`/`f_70000a7990` checks, clears `+0x30`,... | I |
| `0x70010a04e0` | reads `+0x778` object, clears `+0x30`, tails `f_7001386058` | I |
| `0x70010a0750` | pinch-hit substitution step: runs the `f_7000f34554` (pinch-hit action) branch on the `+0x420` object | I |
| `0x70010a0910` | substitution step: `f_7001088900`/`f_7001088bdc` over the `+0xaa8` object plus `f_7001386058` | I |
| `0x70010a0a38` | substitution confirm step using `f_70000a7e80` and `f_7000f34554`; clears `+0x30` and tails `f_7001386058` | I |
| `0x70010a0be0` | reads `+0x5d8`, handles state `0x11`, compares two floats | I |
| `0x70010a0fb8` | builds OSD record from `+0x30` fields and `+0x3c` halfword | I |
| `0x70010a12f0` | checks `+0x398`==2 on `+0xaa8` object, calls OSD show helpers | I |
| `0x70010a1404` | gates on flag bit 1 of byte `+0x37` at `+0xe0` | I |
| `0x70010a150c` | OSD update gated on helper result, calls bullpen action | I |
| `0x70010a1750` | returns early unless two helper predicates agree, then `f_7000d1cd98` | I |
| `0x70010a17ec` | reads `+0x5d8` state `0x11` and stores result at `+0x1c` | I |
| `0x70010a1904` | virtual `+0xc0` gate then switch-pitcher action `f_7000f344c0` | I |
| `0x70010a1b30` | virtual `+0xc0` gate then `f_7000d1d484` and `f_7000d81dd8` | I |
| `0x70010a1c98` | virtual `+0xc0` gate then dissolve FX `f_70012f3af4` | I |
| `0x70010a1fa0` | decrements `+0x20` counter then calls `f_70000a75a0` and `f_7000f3667c` | I |
| `0x70010a20c8` | decrements `+0x20` counter, then `f_7000d1cd98`, stores `+0x18` | I |
| `0x70010a2244` | handles `+0x128` OSD: virtual `+0x38` then `f_70012c54ec` | I |
| `0x70010a2500` | decrements `+0x20` counter then dispatches a virtual call | I |
| `0x70010a26b0` | counter decrement at `+0x20`, sets `+0x18` from helper | I |
| `0x70010a2834` | counter decrement at `+0x20`, same helper set, longest variant | I |
| `0x70010a29b8` | stores `x1` at `+0x1c` and `x2` at `+0x20` | I |
| `0x70010a29c0` | substitution leave: stops the dissolve effect and tails `f_700133fcc0` with the id at `+0x698` | I |
| `0x70010a2a30` | slot 32: calls `f_7000d84fd8` when the `+0x10` field of the `+0x30` object lies inside [0, `+0x0`) | I |
| `0x70010a2a88` | eight-entry sibling of slot 32: the same range test on the `+0x20` object's `+0x10` against `+0x0` | I |
| `0x70010a2ae0` | destructor: virtual `+0xb8` on `+0xb40`, chains this`-0x10` | I |
| `0x70010a2c70` | destructor thunk: subtracts `0x10` from this and tail-calls the shared base destructor `f_70010a2ae0` | I |
| `0x70010a2c78` | loops while byte `+0x25` set, writes `+0x39f` | I |
| `0x70010a2d64` | large OSD builder reading `+0x678`, ends in free | I |
| `0x70010a2e50` | empty function, 5 lines: prologue and return only (vtable `0x70021e33c8` slot 0) | I |
| `0x70010a2e54` | scalar deleting destructor thunk: tail-calls the free routine `f_70005b19d0` | C |
| `0x70010a2e58` | virtual getter returning the `+0xbe4` field of the object | C |
| `0x70010a2e64` | constant virtual method returning 1 | I |
| `0x70010a2e6c` | empty function, 5 lines: prologue and return only (vtable `0x70021e34e8` slot 0) | I |
| `0x70010a2e70` | deleting destructor thunk: adjusts this by `-0x10`, then tail-calls free `f_70005b19d0` | C |
| `0x70010a2e78` | warm-up state setup: clears `+0x8`, `+0x22` and `+0x18`, stores `0xa78` at `+0x28`, then tail-calls f_70005... | C |
| `0x70010a2ea4` | builds the pitcher warm-up attention screen: allocates `0x218` bytes via `f_70005e6b40`, resets `+0x8`/... | C |
| `0x70010a301c` | re-initialises the warm-up state: clears `+0x20`/`+0x24`, keeps bit 0 of `x1` and calls six helpers | C |
| `0x70010a3190` | warm-up update: when the pointer at `+0xd08` is set it runs the "Exit" routine `f_7000ecfd8c`, then a... | C |
| `0x70010a3250` | empty function, 5 lines: prologue and return only (slot 9 of the warm-up vtable) | I |
| `0x70010a3254` | empty function, 5 lines: prologue and return only (slot 10 of the warm-up vtable) | I |
| `0x70010a3258` | warm-up state machine step: 412 lines, six virtual calls, runs the "ATT_SCREEN: Pitcher warmup."... | C |
| `0x70010a3814` | warm-up sub-step: takes the pitcher object from `f_70016703f0`, gates on a flag bit and compares a... | I |
| `0x70010a3908` | warm-up sub-step: checks the flag at `+0x21` and the word at `+0x28` before the animation calls | I |
| `0x70010a3b24` | thin virtual thunk: adds `0xad0` to the base, loads the singleton there and dispatches its `+0xb8` slot | I |
| `0x70010a3b3c` | thin virtual thunk (vtable `0x70021e3650` slot 3): loads the `+0xad0` singleton and dispatches virtua... | I |
| `0x70010a3b54` | empty function, 5 lines: prologue and return only (vtable `0x70021e3538` slot 0) | I |
| `0x70010a3b58` | scalar deleting destructor: tail-calls the free routine `f_70005b19d0` | C |
| `0x70010a3b5c` | virtual getter returning the `+0xa3a` field of the warm-up object | C |
| `0x70010a3b68` | state query: returns 1 when the state word at `+0x18` equals 4 | I |
| `0x70010a3b78` | state query: returns 1 when the state word at `+0x18` equals 5 | I |
| `0x70010a3b88` | state query: returns 1 when the state word at `+0x18` equals 6 | I |
| `0x70010a3b98` | state query: returns 1 when the state word at `+0x18` equals 7 | I |
| `0x70010a3ba8` | state query: returns 1 when the state word at `+0x18` equals 8 | I |
| `0x70010a3bb8` | virtual constant returning 0 (boolean false) | I |
| `0x70010a3bc0` | range test: returns 1 when the state word at `+0x18` is 5, 6 or 7 (unsigned state-5 below 3) | I |
| `0x70010a3bd4` | state query for slot 27: returns 1 when the state word at `+0x18` equals 5 | I |
| `0x70010a3be4` | state query for slot 28: returns 1 when the state word at `+0x18` equals 6 | I |
| `0x70010a3bf4` | empty function, 5 lines: prologue and return only (vtable `0x70021e3650` slot 0) | I |
| `0x70010a3bf8` | deleting destructor thunk: adjusts this by `-0x10`, then tail-calls free `f_70005b19d0` | C |
| `0x70010a3c00` | setter: clears the pointer at `+0x0` of the object | I |
| `0x70010a3c08` | queries id `0x13` and branches when the result is 4 | I |
| `0x70010a3fcc` | very large 677-op record builder with many branches | I |
| `0x70010a4a4c` | zeroes eight bytes of the `+0xac8` buffer | I |
| `0x70010a4a9c` | lazily allocates the `+0xac8` object with operator new | I |
| `0x70010a4b38` | frees the `+0xac8` buffer and clears the pointer | I |
| `0x70010a4bc0` | returns the `+0x262` address of the texture-name field | C |
| `0x70010a4bcc` | stores arg at `+0x8` and vtable at `+0x0`, tails virtual `+0x20` | I |
| `0x70010a4be4` | trampoline: unwraps the object at `+0x8` and forwards to its virtual `+0x20` slot with `x3` | I |
| `0x70010a4bf4` | unwraps `+0x8`, calls virtual `+0xe0` and passes a non-null result to `f_700179d538` | I |
| `0x70010a4c20` | trampoline to virtual `+0x28` with `x3` and a zero `x2` | I |
| `0x70010a4c34` | trampoline to virtual `+0x30` of the unwrapped `+0x8` object, passing `x2` | I |
| `0x70010a4c44` | wrapper dispatch: unwraps `+0x8`, reads the `+0x798` table and `+0x48` field, makes five virtual calls... | I |
| `0x70010a4d08` | unwraps the object at `+0x8` and tail-calls `f_7000d339dc` | I |
| `0x70010a4d10` | unwraps the object at `+0x8` and tail-calls `f_7000d33a6c` | I |
| `0x70010a4d18` | unwraps the object at `+0x8` and tail-calls `f_7000d33b24` | I |
| `0x70010a4d20` | unwraps `+0x8` and tail-calls `f_7000d33b58` with a zero second argument | I |
| `0x70010a4d2c` | trampoline to virtual `+0xf8` of the unwrapped `+0x8` object, passing `x1` | I |
| `0x70010a4d3c` | trampoline to virtual `+0xd0` of the unwrapped `+0x8` object, passing `x1` | I |
| `0x70010a4d4c` | trampoline to virtual `+0xd8` of the unwrapped `+0x8` object, passing `x1` | I |
| `0x70010a4d5c` | trampoline to virtual `+0x68` of the unwrapped `+0x8` object, passing `x1` | I |
| `0x70010a4d6c` | trampoline to virtual `+0x38` with `x3` and a zero `x2` | I |
| `0x70010a4d80` | calls virtual `+0x50` on this and then on the saved `x19` object, returning the second result | I |
| `0x70010a4dc0` | trampoline to virtual `+0x48` of the unwrapped `+0x8` object, passing `x1` | I |
| `0x70010a4dd0` | loads the global object at `+0xac0` and tail-calls `f_7000f622dc` on it | I |
| `0x70010a4de0` | returns 1 when the mode word at `+0x58` of the `+0xac0` object equals 2 | I |
| `0x70010a4dfc` | returns 1 when the mode word at `+0x58` of the `+0xac0` object equals 0 | I |
| `0x70010a4e18` | two-stage flag test of the mode word at `+0x58` against 3, returning 1 on a match | I |
| `0x70010a4e38` | returns 1 when the mode word at `+0x58` of the `+0xac0` object is non-zero | I |
| `0x70010a4e54` | returns the `+0xc44` presentation path field and has its platform token expanded by `f_700088e5c8` | C |
| `0x70010a4e60` | returns the `+0x262` address of the texture-name field (slot 8) | C |
| `0x70010a4e6c` | returns the `+0x262` address of the texture-name field (slot 9) | C |
| `0x70010a4e78` | loads the global at `+0xff0` and tail-calls `f_7000d50e94` with zero `x1`, `x2` and `x3` | I |
| `0x70010a4e94` | pass-through to `f_7000d6c2a8` on the sub-object pointer at `+0xb30` | I |
| `0x70010a4ea4` | pass-through to `f_7000d6d80c` on the sub-object pointer at `+0xb30` | I |
| `0x70010a4eb4` | pass-through to `f_7000d6dbe4` on the sub-object pointer at `+0xb30` | I |
| `0x70010a4ec4` | virtual constant returning 0 (slot 5 of the 69-slot vtable) | I |
| `0x70010a4ecc` | pass-through to `f_7000d6d808` on the sub-object pointer at `+0xb30` | I |
| `0x70010a4edc` | pass-through to `f_7000d6cf78` on the sub-object pointer at `+0xb30` | I |
| `0x70010a4eec` | pass-through to `f_7000d6cfd8` on the sub-object pointer at `+0xb30` | I |
| `0x70010a4efc` | pass-through to `f_7000d6d0a8` on the sub-object pointer at `+0xb30` | I |
| `0x70010a4f0c` | when `f_7000e59824` on the `+0x460` sub-object succeeds, re-reads the `+0x120` field and calls `f_700181`... | I |
| `0x70010a4f6c` | float getter returning the 32-bit field at `+0x86c` | I |
| `0x70010a4f7c` | float getter returning the 32-bit field at `+0x860` | I |
| `0x70010a4f8c` | float getter returning the 32-bit field at `+0x864` | I |
| `0x70010a4f9c` | float getter returning the 32-bit field at `+0x868` | I |
| `0x70010a4fac` | float getter returning the 32-bit field at `+0x870` | I |
| `0x70010a4fbc` | pass-through to `f_7000d6c784` on the sub-object pointer at `+0xb30` | I |
| `0x70010a4fcc` | thunk: dispatches virtual `+0x10` of the `+0xb30` sub-object | I |
| `0x70010a4fe4` | pass-through to `f_7000d6d528` on the sub-object pointer at `+0xb30` | I |
| `0x70010a4ff4` | setter: stores the low byte of `x1` into `+0x528` of the `+0xb30` sub-object (two trap sites) | I |
| `0x70010a5010` | frame update: takes the `+0x790` table, calls `f_7000d6931c` on the `+0x8` record, then `f_7000d69acc` | I |
| `0x70010a50f0` | float getter returning the field at `+0x22c` of the `+0xb30` sub-object | I |
| `0x70010a5104` | pass-through to `f_7000d6b0b8` on the `+0x8` member of the `+0xb30` sub-object | I |
| `0x70010a5118` | float getter returning the field at `+0x224` of the `+0xb30` sub-object | I |
| `0x70010a512c` | pass-through to `f_7000d6a02c` on the `+0x8` member of the `+0xb30` sub-object | I |
| `0x70010a5140` | pass-through to `f_7000d6a070` on the `+0x8` member of the `+0xb30` sub-object | I |
| `0x70010a5154` | pass-through to `f_7000d6a2ac` on the `+0x8` member of the `+0xb30` sub-object | I |
| `0x70010a5168` | float getter returning the field at `+0x21c` of the `+0xb30` sub-object | I |
| `0x70010a517c` | float getter returning the field at `+0x220` of the `+0xb30` sub-object | I |
| `0x70010a5190` | float getter returning the field at `+0x238` of the `+0xb30` sub-object | I |
| `0x70010a51a4` | pass-through to `f_7000d6b2fc` on the `+0x8` member of the `+0xb30` sub-object | I |
| `0x70010a51b8` | pass-through to `f_7000d6b328` on the `+0x8` member of the `+0xb30` sub-object | I |
| `0x70010a51cc` | pass-through to `f_7000d6b234` on the `+0x8` member of the `+0xb30` sub-object | I |
| `0x70010a51e0` | pass-through to `f_7000d6b208` on the `+0x8` member of the `+0xb30` sub-object | I |
| `0x70010a51f4` | pass-through to `f_7000d6b354` on the `+0x8` member of the `+0xb30` sub-object | I |
| `0x70010a5208` | pass-through to `f_7000d6b148` on the `+0x8` member of the `+0xb30` sub-object | I |
| `0x70010a521c` | pass-through to `f_7000d6b260` on the `+0x8` member of the `+0xb30` sub-object | I |
| `0x70010a5230` | pass-through to `f_7000d6a04c` on the `+0x8` member of the `+0xb30` sub-object | I |
| `0x70010a5244` | pass-through to `f_7000d6d85c` on the sub-object pointer at `+0xb30` | I |
| `0x70010a5254` | float getter returning the field at `+0x228` of the `+0xb30` sub-object | I |
| `0x70010a5268` | float getter returning the field at `+0x2cc` of the `+0xb30` sub-object | I |
| `0x70010a527c` | float getter returning the field at `+0x2d0` of the `+0xb30` sub-object | I |
| `0x70010a5290` | float getter returning the field at `+0x2d4` of the `+0xb30` sub-object | I |
| `0x70010a52a4` | float getter returning the field at `+0x2d8` of the `+0xb30` sub-object | I |
| `0x70010a52b8` | float getter returning the field at `+0x2dc` of the `+0xb30` sub-object | I |
| `0x70010a52cc` | float getter returning the field at `+0x2e0` of the `+0xb30` sub-object | I |
| `0x70010a52e0` | float getter returning the field at `+0x2e4` of the `+0xb30` sub-object | I |
| `0x70010a52f4` | float getter returning the field at `+0x2e8` of the `+0xb30` sub-object | I |
| `0x70010a5308` | pass-through to `f_7000d6d034` on the sub-object pointer at `+0xb30` | I |
| `0x70010a5318` | float getter returning the field at `+0x2ec` of the `+0xb30` sub-object | I |
| `0x70010a532c` | calls `f_7000d6a0b8` with selector 1 on the `+0x790` table's `+0x8` record | I |
| `0x70010a5344` | calls `f_7000d6a0b8` with selector 2 on the `+0x790` table's `+0x8` record | I |
| `0x70010a535c` | calls `f_7000d6a1a0` with selector 1 on the `+0x790` table's `+0x8` record | I |
| `0x70010a5374` | calls `f_7000d6a1a0` with selector 2 on the `+0x790` table's `+0x8` record | I |
| `0x70010a538c` | float getter returning the field at `+0x2f0` of the `+0xb30` sub-object | I |
| `0x70010a53a0` | float getter returning the field at `+0x2f4` of the `+0xb30` sub-object | I |
| `0x70010a53b4` | float getter returning the field at `+0x2f8` of the `+0xb30` sub-object | I |
| `0x70010a53c8` | float getter returning the field at `+0x2fc` of the `+0xb30` sub-object | I |
| `0x70010a53dc` | float getter returning the field at `+0x300` of the `+0xb30` sub-object | I |
| `0x70010a53f0` | float getter returning the field at `+0x304` of the `+0xb30` sub-object | I |
| `0x70010a5404` | float getter returning the field at `+0x308` of the `+0xb30` sub-object | I |
| `0x70010a5418` | float getter returning the field at `+0x30c` of the `+0xb30` sub-object | I |
| `0x70010a542c` | pass-through to `f_7000d6b380` on the `+0x8` member of the `+0xb30` sub-object | I |
| `0x70010a5440` | pass-through to `f_7000d6b388` on the `+0x8` member of the `+0xb30` sub-object | I |
| `0x70010a5454` | pass-through to `f_7000d6b390` on the `+0x8` member of the `+0xb30` sub-object | I |
| `0x70010a5468` | pass-through to `f_7000d6b398` on the `+0x8` member of the `+0xb30` sub-object | I |
| `0x70010a547c` | argument-less tail call into `f_70013a685c` (slot 66) | I |
| `0x70010a5480` | moves `x1` into `x0` and tail-calls `f_70013a6860` | I |
| `0x70010a5488` | pass-through to `f_7000d6a334` on the `+0x8` member of the `+0xb30` sub-object | I |
| `0x70010a549c` | Replay Vault lookup: tail-calls `f_7000d73030` on the `+0xb60` catalog object | C |
| `0x70010a54ac` | Replay Vault accessor: tail-calls `f_7000d73750` on the `+0xb60` catalog object | C |
| `0x70010a54bc` | Replay Vault accessor: tail-calls `f_7000d73760` on the `+0xb60` catalog object | C |
| `0x70010a54cc` | Replay Vault reset: loads the `+0xf30` object and tail-calls `f_7000d73810` with `x2` = 1 | C |
| `0x70010a54e0` | Replay Vault accessor: tail-calls `f_7000d71e04` on the `+0xb60` catalog object | C |
| `0x70010a54f0` | thunk to virtual `+0x90` of the Replay Vault catalog object at `+0xb60` | C |
| `0x70010a5508` | Replay Vault accessor: tail-calls `f_7000d73940` on the `+0xb60` catalog object | C |
| `0x70010a5518` | deleting destructor thunk that tail-calls free `f_70005b19d0` | C |
| `0x70010a551c` | setter: stores `x1` into the pointer at `+0x8` | I |
| `0x70010a5524` | empty function, 5 lines: prologue and return only (vtable `0x70021e3748` slot 0) | I |
| `0x70010a5528` | deleting destructor thunk that tail-calls free `f_70005b19d0` | C |
| `0x70010a552c` | empty function, 5 lines: prologue and return only (vtable `0x70021e37a8` slot 0) | I |
| `0x70010a5530` | deleting destructor thunk that tail-calls free `f_70005b19d0` | C |
| `0x70010a5534` | empty function, 5 lines: prologue and return only (vtable `0x70021e37d0` slot 0) | I |
| `0x70010a5538` | deleting destructor thunk that tail-calls free `f_70005b19d0` | C |
| `0x70010a553c` | empty function, 5 lines: prologue and return only (vtable `0x70021e3a08` slot 0) | I |
| `0x70010a5540` | deleting destructor thunk that tail-calls free `f_70005b19d0` | C |
| `0x70010a5544` | getter: copies `+0xad0` pointer out and returns non-null flag | I |
| `0x70010a5570` | constructor: sets two vtables from `+0x4e8` table, inits `+0x3a8` | I |
| `0x70010a561c` | destructor: `f_70010a6038`, release via `f_7000e28e60`, chains this-8 | I |
| `0x70010a56a0` | adjusting destructor thunk: subtracts 8 from this and tail-calls `f_70010a561c` | C |
| `0x70010a56a8` | deleting destructor: `f_70010a561c` then free | I |
| `0x70010a56cc` | adjustor deleting destructor: this-8, `f_70010a561c`, free | I |
| `0x70010a56f4` | getter returning the pointer at `+0xa0` of the presentation engine | I |
| `0x70010a56fc` | presentation-engine initialiser: stores the `+0x98` global at `+0xf40`, allocates via operator new an... | C |
| `0x70010a5a84` | switches on id `0x6c` or `0x144` and tails `f_70018c3290` | I |
| `0x70010a5cfc` | presentation event dispatch: range-checks the event id (above `0x214`, then `0x215`..`0x23f`) and jumps... | I |
| `0x70010a5f00` | calls `f_7000e2910c`, then rebinds the two handles at `+0xb0` and `+0xb8` through `f_70018c3290` | I |
| `0x70010a5f34` | empty function, 5 lines: prologue and return only (slot 210 of the presentation-engine vtable) | I |
| `0x70010a5f38` | factory: operator new(`0x458`) then `f_70010e5fb8` | I |
| `0x70010a5f64` | factory: operator new(`0x10`) then `f_70010a4bcc` | I |
| `0x70010a5f98` | allocates 8-byte object storing vtable pointer `+0x7d0` | I |
| `0x70010a5fc0` | allocates 8-byte object storing vtable pointer `+0xa08` | I |
| `0x70010a5fe8` | allocates 8-byte object storing vtable pointer `+0x748` | I |
| `0x70010a6010` | allocates 8-byte object storing vtable pointer `+0x7a8` | I |
| `0x70010a6038` | builds sub-objects for ids `0x6c` and `0x144` via `f_70005e69d0` | I |
| `0x70010a6208` | starts a presentation effect: clears `+0xfa4` and `+0xfa8`, calls six helpers and ends in the SPFX -... | C |
| `0x70010a6474` | presentation tick: gates on the bytes at `+0xfa2` and `+0x6d` and the pointer at `+0xf70` before runnin... | I |
| `0x70010a662c` | reads `+0xf70` record fields and tails `f_700178ea10` | I |
| `0x70010a6654` | clears the `+0x53` flag and drives the home-run animation through `f_7000f56410` (ACT_HR_ANIM_QUICK_OFF) | C |
| `0x70010a66a8` | presentation loader: walks the pres list at `+0xa8` and logs the streaming/loaded pres ids, the for... | C |
| `0x70010a6ec8` | getter returning the pointer at `+0xf40` | I |
| `0x70010a6ed0` | calls `f_70010ad2c0` and forwards to the returned object's virtual `+0x28` method | I |
| `0x70010a6efc` | same dispatch as slot 199 but bound in the `PresEngineBase` vtable `0x70021e4170`: calls `f_70010ad2c0`... | I |
| `0x70010a6f28` | calls `f_7000d689cc` on the `+0x8` record of the `+0x790` table, then `f_700178e8a4` | I |
| `0x70010a6f5c` | reports a missing pres list through `f_700178e798` after checking the `+0xa8` pointer | C |
| `0x70010a6fe8` | queries the `+0xf40` object's virtual `+0x90` and passes the result into `f_700178e92c` | I |
| `0x70010a707c` | copies the word at `+0x4f0` into `+0xf7c`, then runs `f_70010ad2c0`, `f_70010ae0d0` and `f_700178ea10` | I |
| `0x70010a70b4` | getter returning the address of the `+0x3a8` member | I |
| `0x70010a70bc` | empty function, 5 lines: prologue and return only, called from five game-over and performance-eva... | I |
| `0x70010a70c0` | virtual `+0x608` dispatch, then `f_70010a7310` and `f_7001793eb0` | I |
| `0x70010a7310` | increments `+0x8` counter capped at 4, reads `+0x1e8` | I |
| `0x70010a755c` | returns a two-field predicate of the `+0xf50` child record | I |
| `0x70010a75f4` | counts nonzero `+0x8` and `+0x14` fields of the `+0xf50` child | I |
| `0x70010a7648` | gates on byte `+0xfa0`, tails virtual `+0x180` on `+0xf60` | I |
| `0x70010a7764` | stores the flag from `x1` at `+0x8` of the `+0xf70` object and, when set, calls virtual `+0x180` | I |
| `0x70010a778c` | forwards `+0xc` of the `+0xf70` record to virtual `+0x18` | I |
| `0x70010a77fc` | indexes the `+0xf68` array with 0xc stride, reads `+0x10` | I |
| `0x70010a789c` | returns whether the `+0xf50` child's `+0x8` field is zero | I |
| `0x70010a7900` | compares the `+0xf50` entry's word at `+0x8` with its `+0x14` and `+0x20` fields and returns 1 on a match | I |
| `0x70010a7980` | second field test on the `+0xf50` entry: compares `+0x8` with `+0x14`/`+0x20` and returns 1 on equality | I |
| `0x70010a79fc` | returns 1 when the `+0xf50` entry's word at `+0x8` equals 4 | I |
| `0x70010a7a24` | getter returning the byte at `+0x77` | I |
| `0x70010a7a2c` | compares two ints at `+0x8` of the `+0x818` object | I |
| `0x70010a7a7c` | resets the `+0xf50` child and reallocates it with new[] | I |
| `0x70010a7af0` | setter: stores `x9` at the `+0xf50` object's `+0x8` | I |
| `0x70010a7b04` | setter: stores a bool at the `+0xf50` object's `+0xc` | I |
| `0x70010a7b18` | getter: returns whether the `+0xf50` flag `+0xc` is set | I |
| `0x70010a7b40` | lookup on the entry at `+0xf58` whose id at `+0xc` matches `x1`, then walks its `+0x18` list | I |
| `0x70010a7cf4` | returns 0; one unreachable trap site in a 12-byte body | I |
| `0x70010a7d00` | early-out on byte `+0xf88`, then queries `+0xff0` | I |
| `0x70010a7e80` | virtual `+0xc8` gate, forwards `+0x460` object to sync functions | I |
| `0x70010a7f90` | routes the `+0x120` id from `f_7000d1cd98`'s result into `f_7000e57da0` through the `+0x620` table | I |
| `0x70010a7fc8` | routes the `+0x120` id from `f_7000d1cd98`'s result into `f_7000e58190` through the `+0x620` table | I |
| `0x70010a8000` | routes the `+0x120` id from `f_7000d1cd98`'s result into `f_7000e58590` through the `+0x620` table | I |
| `0x70010a8038` | routes the `+0x120` id from `f_7000d1cd98`'s result into `f_7000e58990` through the `+0x620` table | I |
| `0x70010a8070` | routes the `+0x120` id from `f_7000d1cd98`'s result into `f_7000e58d90` through the `+0x620` table | I |
| `0x70010a80a8` | routes the `+0x120` id from `f_7000d1cd98`'s result into `f_7000e592e0` through the `+0x620` table | I |
| `0x70010a80e0` | routes the `+0x120` id from `f_7000d1cd98`'s result into `f_7000e59390` through the `+0x620` table | I |
| `0x70010a8118` | getter returning the word at `+0x154` of the `+0xb30` sub-object | I |
| `0x70010a812c` | formats a three-part name with `f_7000f19140` from the `+0x420` object's `+0x78` field | C |
| `0x70010a81cc` | routes the `+0x120` id from `f_7000d1cd98`'s result into `f_7000e59440` through the `+0x620` table | I |
| `0x70010a8204` | pass-through to `f_7000e594f0` on the sub-object pointer at `+0x460` (three trap sites) | I |
| `0x70010a8220` | polls `f_7000ed5528` on the `f_7000ed2780` object, tests the returned index plus 1, then runs f_70018... | I |
| `0x70010a8330` | when `x1` is set, re-reads `f_7000ed2780` and takes the word at `+0xd0`, then continues in `f_7000ed5490`... | I |
| `0x70010a84a4` | table lookup built on the `+0x620` base: scales `x1` with the `0x25fc4` constant and tests the resultin... | I |
| `0x70010a8568` | returns 1 when the counter at `+0xe0` of `f_7000ed2780`'s result is greater than zero | I |
| `0x70010a8590` | returns 1 when `f_7000ed5490`'s result is greater than zero | I |
| `0x70010a85b0` | returns 1 when `f_7000ed5490`'s result is not 1 | I |
| `0x70010a85d0` | pass-through to `f_7000e59890` on the sub-object pointer at `+0x460` | I |
| `0x70010a85e0` | pass-through to `f_7000e598b8` on the sub-object pointer at `+0x460` | I |
| `0x70010a85f0` | forwards the `+0x460` object to `f_7000e598e0` | I |
| `0x70010a8600` | calls `f_70010ad2c0` on this, then forwards the saved `x1` argument to `f_70010afb88` | I |
| `0x70010a862c` | presentation state walk: masks the state byte at `+0xf0` against 0xb and dispatches up to seven vir... | I |
| `0x70010a8a00` | virtual `+0xc8` gate then large 1709-op processing body | I |
| `0x70010a8aa4` | calls `f_70010ad2c0`, then tail-calls `f_70010af88c` | I |
| `0x70010a8ab8` | calls `f_70010ad2c0`, then `f_70010af130`, which reports a `PresOSD` element that is missing | C |
| `0x70010a8acc` | closes the active OSD: reads `+0x108`/`+0x114`, then plays ACT_OSD_EXIT through `f_70010ae174` | C |
| `0x70010a8ba0` | calls `f_70010ad2c0` and returns the byte at `+0x652` of its result | I |
| `0x70010a8bb8` | mode predicate over the `+0xac8`/`+0x70` entry: tests `+0x20` and `+0x30` against 1, but every path retur... | I |
| `0x70010a8bf0` | tail call into `f_700179357c` with no argument setup | I |
| `0x70010a8bf4` | when the `+0xac0` object's mode word at `+0x58` is 2, stores 2 at `+0x28` and returns 1, then runs f_70... | I |
| `0x70010a8c20` | pops the last entry of the list at `+0x18` (count byte `+0x8`, array `+0x10`) and writes 2 into its +0x... | I |
| `0x70010a8cac` | OSD keyboard path: range-checks the value at `+0x114` (1 to 5) on the `+0x108` object and finishes in... | C |
| `0x70010a8f40` | walks the list at `+0x18` (count byte `+0x8`) and processes each entry, ending in the `f_70010ae174` OS... | I |
| `0x70010aa654` | gets object `f_700176629c` and tails its virtual `+0x58` | I |
| `0x70010aa6d8` | forwards a bool to `f_7001794268` on the `+0xa8` object | I |
| `0x70010aa6f0` | forwards five arguments to the `+0xa8` object's virtual `+0x590` | I |
| `0x70010aacb0` | builds an array from `x1` with new[] and free | I |
| `0x70010ab200` | destructor: vtable `+0x530`, frees `+0x18`, clears `+0x10` | I |
| `0x70010ab248` | deleting destructor: `f_70010ab200` then free | I |
| `0x70010ab26c` | validates four int fields, logs the Replay Vault error | C |
| `0x70010ab414` | validates then qsort's the `+0xf30` replay list | C |
| `0x70010ab570` | constructor: sets vtable `+0x540` and memsets `0x3c0` bytes | C |
| `0x70010ab58c` | deleting destructor: `f_70010ab570` then free | I |
| `0x70010ab5b0` | reads the `+0xf30` replay list and logs the Vault error | C |
| `0x70010ab8b4` | deleting destructor: `f_70010ab8b0` then free | I |
| `0x70010ab8d8` | second replay-list reader: `f_7000d71c14` then Vault error path | C |
| `0x70010abe40` | constructor: vtable `+0x270` and zeroes `+0x10`, `+0x20`, `+0x28` | I |
| `0x70010abe60` | deleting destructor: `f_70010abe40` then free | I |
| `0x70010abf98` | constructor: vtable `+0x558`, virtual `+0x30` on `+0xff0` | I |
| `0x70010ac02c` | constructor: vtable `+0x2a8`, clears `+0x8` and `+0xc` | I |
| `0x70010ac048` | deleting destructor: `f_70010ac02c` then free | I |
| `0x70010ac1b4` | comparator: three-way compare of the int at `+0x4` | I |
| `0x70010ac7bc` | deleting destructor: `f_7000d2aee4` then free | I |
| `0x70010ac7e8` | adjustor deleting destructor: this-8, `f_7000d2aee4`, free | I |
| `0x70010ac820` | writes float/double constants 0.1494, 2.0, 3.0 into `+0xae8` | I |
| `0x70010ac970` | runs `f_7000df0e34` then tests field `+0x80` against 4 | I |
| `0x70010ac9f0` | constructor: vtable from `+0x560`, loads UI art textures | C |
| `0x70010ad180` | destructor: vtable `+0x560`, releases `+0x508`, chains this-8 | I |
| `0x70010ad274` | deleting destructor: `f_70010ad180` then free | I |
| `0x70010ad298` | adjustor deleting destructor: this-8, `f_70010ad180`, free | I |
| `0x70010ad2d0` | factory: operator new(`0x2578`), `f_70010ac9f0`, stores at `+0xae0` | I |
| `0x70010ad304` | releases the `+0xae0` object through virtual `+0x8` | I |
| `0x70010ad33c` | loads UI resource ids `0x154` and `0x11e` via `f_70005e6830` | I |
| `0x70010ad49c` | resource setup: `f_70010ad820`, `f_70010ad91c`, TLS memory-pool init | C |
| `0x70010ad820` | loads resource ids `0x154`, `0x11e`, `0x167` | I |
| `0x70010ad91c` | checks `+0x1f88`==3 then calls the `FanCam` handler | C |
| `0x70010ad9cc` | runs `f_7000df0e34` then compares field `+0x80` with 4 | I |
| `0x70010ada50` | OSD dispatcher on ids `0x153`/`0x97`: `ReplayWatermark` and OSD exit | C |
| `0x70010ae0d0` | resets `+0x654`/`+0x668`/`+0xd00` when `+0x648` is set | I |
| `0x70010ae328` | refreshes sub-objects `+0x58` and `+0x60` then tails `f_70010af130` | I |
| `0x70010ae924` | large OSD action dispatcher with 1331 more ops | I |
| `0x70010af88c` | returns constant 0 | I |
| `0x70010af894` | returns constant 0 | I |
| `0x70010af8a0` | builds an OSD record after TLS memory-pool init | I |
| `0x70010afae4` | checks `+0x398`-1 <= 2 on `+0x778` object then `f_70010c2430` | I |
| `0x70010afb88` | dispatches on the mode byte `+0xc` to `f_70018688e4` or `f_7001868b28` | I |
| `0x70010afc7c` | reads `+0xff0`, calls virtual `+0x30`, then `f_7001792998` | I |
| `0x70010b03c4` | setter for `+0x510`/`+0x514` then refreshes `+0x58` | I |
| `0x70010b0440` | setter for `+0x640`/`+0x63c` then refreshes `+0x58` | I |
| `0x70010b04cc` | reads `+0x120` of the stat object and gathers values | I |
| `0x70010b0a48` | reads a global and checks the `+0x350` pointer | I |
| `0x70010b0b18` | consumes flag bit 5 of `+0x658` and latches `+0x65c` | I |
| `0x70010b0b50` | indexes the `+0x58` player pointer and reads byte `+0x29c1` | I |
| `0x70010b0b84` | forwards an int to the `+0xa0` object's virtual `+0x20` | I |
| `0x70010b275c` | virtual thunk to the ALL-STAR `STARTERS` builder `f_70010b2780` | C |
| `0x70010bb0b8` | indexes `0x100`-byte rows at `+0x4` with bounds check `+0x2c` | I |
| `0x70010bbb5c` | looks up player `+0x1f60` and stores byte `+0x48` at `+0x1f9c` | I |
| `0x70010bbc0c` | gates on bit 0 of `+0x18` and passes `+0x28` to `f_70015410b4` | I |
| `0x70010bbc80` | copies the container range from `x1` then calls `f_70010bbd40` | I |
| `0x70010bbd40` | gates on bit 0 of `+0x20` and passes `+0x30` to `f_70015410b4` | I |
| `0x70010bbdac` | memsets the `0x29c0`-byte OSD block at `+0x1f84` and allocates a child | C |
| `0x70010bbe90` | destructor: vtable `+0x250`, frees `+0x1e30`, clears `+0x2c` | I |
| `0x70010bbf60` | deleting destructor: `f_70010bbe90` then free | I |
| `0x70010bf084` | setter for `+0x1f60`/`+0x1f64` that refreshes via `f_70010c1a38` | I |
| `0x70010bf0c0` | records `+0x1f64` then builds the OSD text from `+0xb30` | I |
| `0x70010bf418` | branches on `+0x1f64`==`0xf2` then gathers player stats | I |
| `0x70010bf92c` | copies global `+0x38e0` into `+0x29b8` when at least 1 | I |
| `0x70010bf9c4` | recursive string-table builder using strcpy and `f_7000000f10` | C |
| `0x70010bfe14` | large stat formatter writing the absolute value to `+0x1fa0` | I |

</details>
<details>
<summary><code>0x70010c0000</code> – <code>0x70010fffff</code> · 956 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70010c0d64` | builds the Projected Averages text via `f_7000ee2bb0` | C |
| `0x70010c1a38` | refreshes the OSD text from `+0xda0` and `+0xe20` | I |
| `0x70010c1c90` | reads player byte `+0x47` into `+0x1fa0` and builds the block | I |
| `0x70010c2430` | releases the `+0x1e30` object via `f_7000899b60` | I |
| `0x70010c2448` | validates three pointers then updates `+0x1e30` via `f_7000897d38` | I |
| `0x70010c25f0` | if `+0x1f88`==1 and `+0x1f5c`==6, calls the `FanCam` handler | C |
| `0x70010c2640` | calls the `FanCam` handler when `+0x1f5c` equals 6 | C |
| `0x70010c2734` | returns constant 0 | I |
| `0x70010c27b4` | sets `+0x1f5c`=8 and posts OSD text id `0x235` | I |
| `0x70010c2814` | returns whether query id 8 is nonzero | I |
| `0x70010c2834` | huge OSD panel update: allocates `0x28`, renders via `f_70008b84b0` | I |
| `0x70010c436c` | classifies the `+0x20` value of the `+0x818` object as 0/1/2 | I |
| `0x70010c4398` | maps `+0x1fa0` through `f_700182fb90`, creating `+0xc40` if null | I |
| `0x70010c43dc` | returns a predicate bit when query `0x13` equals 8 | I |
| `0x70010c4418` | formats a stack record and calls `f_700079f470` and `f_700185c420` | I |
| `0x70010c44f0` | clears `+0x2230` to `+0x2250` then rebuilds the stat strings | I |
| `0x70010c4924` | clears `+0x2218` to `+0x2250` and initialises via `f_7001822a34` | I |
| `0x70010c4a10` | looks up `+0x1f60` and returns whether the result is 2 | I |
| `0x70010c4a50` | reads a global and checks the `+0x350` pointer | I |
| `0x70010c517c` | queries ids 2 and 1 via `f_7001824b74` and `f_700185bc90` | I |
| `0x70010c5624` | classifies the `+0x20` value of the `+0x818` object, second copy | I |
| `0x70010c5650` | returns 1 or 5 by testing `f_7000edda58` and `f_7000eddac4` | I |
| `0x70010c574c` | resolves two players, checks `+0xb70`, returns 2 | I |
| `0x70010c587c` | gates on (`x1+0x26` & `0x3f`)==`0x1d` or `0x13` then reads stats | I |
| `0x70010c5980` | same `0x1d`/`0x13` kind gate, gathers stats via `f_70008bb200` | I |
| `0x70010c5a70` | same kind gate with four stat getters and `f_70018450e8` | I |
| `0x70010c5bb0` | atoi's the string at `x3` and stores it at `+0x2404` | C |
| `0x70010c5c08` | returns whether `f_700074bad0`'s byte result is at least 4 | I |
| `0x70010c5c44` | getter: returns whether `+0x1f64` is nonzero | I |
| `0x70010c5c60` | same kind gate then builds the stat block with `f_70006650e4` | I |
| `0x70010c5ee4` | resolves a player from `+0xda0` and tails `f_7000efbe90` | I |
| `0x70010c5f64` | posts OSD text id `0x29d` with type 0xb | I |
| `0x70010c5fbc` | dispatches on `f_70007682ec`(`+0x2570`), returns 1 on 2 | I |
| `0x70010c6930` | builds the Defeated `%s` (`%d`-`%d`) line from two records | C |
| `0x70010c6b08` | copies a team string and builds the AL EAST division name | C |
| `0x70010c744c` | constructs the `+0x29d0` OSD sub-object with vtable `+0x120` | I |
| `0x70010c756c` | deleting destructor: `f_70010c74b4` then free | I |
| `0x70010c7590` | OSD draw path: `f_700088fe80` and `f_700089b3c0` then `f_70010c2834` | I |
| `0x70010c78b0` | copies the string at `+0x3480` into a new[] buffer | C |
| `0x70010c79b0` | second copy of the `+0x3480` string via new[] and strcpy | C |
| `0x70010c7aa8` | table lookup on `+0x29c8`-2 with default 3 | I |
| `0x70010c9334` | looks up `+0x1f64` at `+0x998` then builds the lower third | I |
| `0x70010ca754` | constructs the second `+0x29d0` OSD object with vtable `+0x1f8` | I |
| `0x70010ca87c` | deleting destructor: `f_70010ca7c4` then free | I |
| `0x70010ca8a0` | OSD draw path variant reusing `f_70010c2834` | I |
| `0x70010caaac` | clears the stat block and rebuilds it when `+0x20c0` is 2 | I |
| `0x70010caf88` | returns whether `+0x20c0` is 0 or 2 | I |
| `0x70010cafa0` | same kind gate then five stat getters | I |
| `0x70010cb0a8` | clamps `+0x29c4` to 7 and reads table `+0x2de4` | I |
| `0x70010d3e88` | constructs the third OSD object at `+0x29cc` with vtable `+0x400` | I |
| `0x70010d3ee0` | destructor: vtable `+0x400`, frees when the `+0x29cc` byte is set | I |
| `0x70010d3f4c` | deleting destructor: `f_70010d3ee0` then free | I |
| `0x70010d3f70` | third OSD draw path reusing `f_70010c2834` | I |
| `0x70010d40f0` | copies `0x9c` bytes from `+0xc08` and checks `+0xca8` | C |
| `0x70010d417c` | when the `+0x29cc` byte is set, calls `f_700149c950` and `f_70014bbd70` | I |
| `0x70010d41d8` | switch on `+0x29c4-0xc` with six cases calling `f_7000e62730` | I |
| `0x70010d4650` | builds the career-totals label with strlen and strcpy | C |
| `0x70010d4aa8` | computes the projected-distance block from `+0x790` then `f_70010d5e1c` | I |
| `0x70010d5e1c` | draws the stat table via `f_7000df0e34` and `f_70010b275c` | I |
| `0x70010d607c` | sets up three OSD sub-objects at `+0x40f0`, `+0x2cc8`, `+0x29c8` | I |
| `0x70010d61ac` | destructor: vtable `+0x1e8`, then `f_70010c6224` and `f_70010bbe90` | I |
| `0x70010d61e0` | deleting destructor: `f_70010d61ac` then free | I |
| `0x70010d6210` | fills the Last 10 Games, Next 10 Games and Depth Chart OSD | C |
| `0x70010d73c8` | constructor: stores vtable from [global`+0x3c8`]`+0x10`, calls `f_70014bc0fc`, `f_70010bbe90` | I |
| `0x70010d7470` | deleting destructor: calls `f_70010d73c8` then frees the object | C |
| `0x70010d9ef4` | initialises large OSD object: offsets `+0xa0bc` and `0x9abc`, tail `f_70010bbe90` | I |
| `0x70010da304` | deleting destructor: calls `f_70010da24c` then frees the object | C |
| `0x70010da5e4` | tests field `+0x26` low 6 bits against `0x13`, calls `f_70008bc0f0`(1) | I |
| `0x70010da61c` | same `+0x26` field test, then calls `f_700181c83c` and `f_700088e520` to update widget | I |
| `0x70010da928` | tests field `+0x26` against `0x13`, then calls `f_70008bc0f0`(1) | I |
| `0x70010da9d4` | checks `+0x26`, stores zero at `[x29+0x18]`, calls `f_7000f1817c` | I |
| `0x70010dc490` | when byte at `+0x83e8` is set, rebuilds the season comparison panel | I |
| `0x70010e21f0` | clears flag at `+0x83e2` and starts comparison layout using `+0x1f60` | I |
| `0x70010e3ef0` | builds percentile ranks: sorts with qsort, uses rand and memset | C |
| `0x70010e4ecc` | returns integer part of float at `x1`+4 minus float at `x0`+4 | I |
| `0x70010e4ee0` | returns integer part of float at `x1`+4 minus float at `x0`+4 | I |
| `0x70010e4f54` | initialises OSD object: vtable from `+0x3d0`, zeroes `+0x1f60` and `+0x1f5c` | I |
| `0x70010e4f94` | vtable constructor: sets `[x0]` from `+0x3d0`, tail `f_70010bbe90` | I |
| `0x70010e4fc8` | deleting destructor: calls `f_70010e4f94` then frees the object | C |
| `0x70010e52e4` | dispatches on (`x1`-1) below `0x90` through byte table at `+0x678` | I |
| `0x70010e5bac` | initialises OSD object: vtable from `+0x3e0`, zeroes `+0x1f60` and `+0x1f5c` | I |
| `0x70010e5bec` | vtable constructor: sets `[x0]` from `+0x3e0`, tail `f_70010bbe90` | I |
| `0x70010e5c20` | deleting destructor: calls `f_70010e5bec` then frees the object | C |
| `0x70010e5fb8` | constructs subobject at `+0x320`: two vtables from `[x8+0x6b0]` | I |
| `0x70010e6060` | constructor for object at `x0` and `+0x320`, tail `f_70018c34b4` | I |
| `0x70010e60a8` | deleting destructor: calls `f_70010e6060` then frees the object | C |
| `0x70010e60cc` | deleting destructor for `+0x320` subobject, calls `f_70010e6060` then frees base | C |
| `0x70010e6258` | stores state `+0x450` = `x1` then forwards to `f_70010e6cdc` | I |
| `0x70010e6414` | sets flag `+0x448`=1, tests `[x8+0x570]`, tails `f_70018c4830`(`0x67b3`) | I |
| `0x70010e6580` | tests state `+0x450` plus a flag, returns bool after `f_70010e6cdc` | I |
| `0x70010e65e8` | sets flag `+0x448`=1 then calls `f_70010e6cdc` and `f_70018c4830` | I |
| `0x70010e6654` | sets flag `+0x448`=1 then dispatches through `f_70018c4830` | I |
| `0x70010e66c0` | sets flag `+0x448`, tests `[x8+0x570]`, then 190 further ops | I |
| `0x70010e6aec` | deleting destructor: calls `f_7000d3209c` then frees the object | C |
| `0x70010e6b10` | frees buffer at `+0x8` and zeroes the 16-byte struct | I |
| `0x70010e6b50` | lazily allocates a `0x265b8`-byte situation-tree object into `+0x460` | I |
| `0x70010e6c4c` | releases handles `0x71` and `0xdc` at `+0x580` and frees buffer | I |
| `0x70010e6d04` | indexes dword array at `+0x25f44` by `f_7000d1e798` result | I |
| `0x70010e6d44` | compares dword at `+0x26174` with 4 then calls `f_7001678648` | I |
| `0x70010e6e34` | tests bit 28 of qword at `+0x26584` then converts via `f_700181a6bc` | I |
| `0x70010e6ea8` | converts field `+0x2615c` through `f_700181a6bc` into *`x0` | I |
| `0x70010e6f04` | reads qword `+0x26584`, branches on flag, converts via `f_700181a6bc` | I |
| `0x70010e6fc0` | computes temps via `f_70002e2348` and `f_70002ea384` then formats value `+0x2615c` | I |
| `0x70010e7094` | two temp calls then formats field `+0x2615c` with `f_7001843d80` | I |
| `0x70010e7124` | temp calls plus `f_700183b764` produce a label from `+0x2615c` | I |
| `0x70010e71f8` | formats the `+0x2615c` stat value using `f_70018450e8` and `f_7001843d80` | I |
| `0x70010e72cc` | two temp calls then formats `+0x2615c` value, stores dword | I |
| `0x70010e735c` | format pipeline for value `+0x2615c`: temps plus three helpers | I |
| `0x70010e7430` | builds label for stat `+0x2615c` after two temp calls | I |
| `0x70010e7500` | formats `+0x2615c` value with `f_7001843d80` then stores result | I |
| `0x70010e7590` | same `+0x2615c` label builder with `f_700183b764` at end | I |
| `0x70010e7660` | returns dword at `+0x1ae38` of the `+0x620` state object | I |
| `0x70010e7680` | builds label from text at `+0x998` and value `+0x120` | I |
| `0x70010e77ec` | clamps field `+0xc`: returns it when below 11, else 5 | I |
| `0x70010e7820` | formats field `+0x26198` via `f_700181a6bc` and `f_700183eafc` | I |
| `0x70010e787c` | returns dword at `+0x26228` of the state object | I |
| `0x70010e789c` | tests bit 28 of qword `+0x26584` then converts via `f_700181a6bc` | I |
| `0x70010e7910` | multi-step conversion of field `+0x2615c` using three helpers | I |
| `0x70010e7a38` | converts field `+0x26198` and stores the result through `f_700183eafc` | I |
| `0x70010e7a94` | identical converter for field `+0x26198` with `f_700183eafc` | I |
| `0x70010e7af0` | returns formatted `+0x26198` field, same body as neighbours | I |
| `0x70010e7b4c` | copy of the `+0x26198` field converter with `f_700183eafc` | I |
| `0x70010e7ba8` | returns bit 0 of dword at `+0x26582` | I |
| `0x70010e7bcc` | temp calls then formats `+0x2615c` value via `f_70018450e8` | I |
| `0x70010e7c68` | converts `+0x2615c` then compares through `f_7001824b74` and `f_700181cac4` | I |
| `0x70010e7d00` | converts field `+0x2615c` and stores result via `f_70018450e8` | I |
| `0x70010e7d70` | temp calls and format helpers produce label for `+0x2615c` | I |
| `0x70010e7e44` | formats field `+0x26198` with `f_7001843d80` and `f_700183b5bc` | I |
| `0x70010e7f00` | computes temps then formats `+0x2615c` value with `f_7001843d80` | I |
| `0x70010e7fd4` | formatting of `+0x2615c` using `f_70018450e8` and `f_700183b764` | I |
| `0x70010e80a8` | formats `+0x2615c` value after two temp calls | I |
| `0x70010e8138` | temp calls plus three format helpers produce the `+0x2615c` label | I |
| `0x70010e820c` | label builder for `+0x2615c`, 39 ops of formatting | I |
| `0x70010e82dc` | formats the `+0x2615c` dword through `f_70018450e8` | I |
| `0x70010e836c` | same `+0x2615c` formatting path with `f_700183b764` last | I |
| `0x70010e843c` | returns pointer `+0x25ed4` when its `+0x1c` dword is non-zero | I |
| `0x70010e848c` | same guard: returns `+0x25ed4` handle when `+0x1c` set | I |
| `0x70010e84dc` | duplicate `+0x25ed4` non-zero guard, returns handle | I |
| `0x70010e852c` | formats field `+0x26198` via `f_700181a6bc` and `f_700183eafc` | I |
| `0x70010e8588` | formats field `+0x26198` and stores result after `f_70018450e8` | I |
| `0x70010e85fc` | combines packed bitfields 4-6 and 7-8 of dword `+0x2657c` | I |
| `0x70010e862c` | maps field `+0x25ea0` (when <=`0x12`) through table `+0x26a30` | I |
| `0x70010e8668` | returns table entry `+0x26ab0` indexed by `+0x25ed4` state | I |
| `0x70010e86c0` | queries `f_700181cbdc` then tests a 2-bit field equals 1 | I |
| `0x70010e873c` | converts `+0x2615c` field and runs `f_70018450e8` over 17 more ops | I |
| `0x70010e87b8` | formats field `+0x26198` via `f_700181a6bc` and `f_700183eafc` | I |
| `0x70010e8814` | returns 3-bit field at bits 4-6 of dword `+0x2657c` | I |
| `0x70010e8838` | returns 14-bit field at bits 11-24 of dword `+0x2657c` | I |
| `0x70010e885c` | returns 2-bit field at bits 7-8 of dword `+0x2657c` | I |
| `0x70010e8880` | calls `f_7000ede6f0`(0,1) on the `f_7000ed2780` handle | I |
| `0x70010e88b0` | shifts field `+0x20` of the `+0x6b8` object and calls `f_7000ede910` | I |
| `0x70010e8920` | returns dword at `+0x26218` of the state object | I |
| `0x70010e8940` | returns table entry `+0x26afc` indexed by `+0x25ed4` state | I |
| `0x70010e899c` | returns dword at `+0x25ef0` of the state object | I |
| `0x70010e89bc` | when global `+0xf4` non-zero, formats field `+0x26198` using `+0x100` | I |
| `0x70010e8a88` | switches on byte at `+0x1aea8` (1..4) and returns a table value | I |
| `0x70010e8b58` | converts float at `+0x25db0` to a signed integer | I |
| `0x70010e8b7c` | copies float bits from `+0x25dd4` out as a dword | I |
| `0x70010e8b9c` | returns bit 10 of dword at `+0x26584` | I |
| `0x70010e8bc0` | maps field `+0x1ae68` (<=8) through table `+0x1b3a4` | I |
| `0x70010e8c00` | returns bit 7 of dword at `+0x26584` | I |
| `0x70010e8c24` | returns field `+0x1ae54` minus 1, or -1 when above 4 | I |
| `0x70010e8c50` | returns whether pointer at `+0x1b088` is non-null | I |
| `0x70010e8c78` | returns whether pointer at `+0x1b080` is non-null | I |
| `0x70010e8ca0` | returns whether pointer at `+0x1b078` is non-null | I |
| `0x70010e8cc8` | scores pointers at `+0x1b078`/`+0x1b080`/`+0x1b010`, returns 4 or 5 | I |
| `0x70010e8d6c` | scores pointers at `+0x1b060`/`+0x1b068`/`+0x1b010`, returns 4 or 5 | I |
| `0x70010e8e10` | if object at `+0x1b078` exists, formats its `+0x8` field | I |
| `0x70010e8e98` | returns max(0, first minus second) of dwords at `+0x26210` | I |
| `0x70010e8ec0` | returns max(0, second minus first) of dwords at `+0x26210` | I |
| `0x70010e8ee8` | clamped difference of two flag-selected dwords of the `+0x6b8` object | I |
| `0x70010e8f38` | same clamped difference with the operands reversed | I |
| `0x70010e8f88` | returns whether the two dwords at `+0x26210` are equal | I |
| `0x70010e8fb0` | returns whether two flag-selected dwords are equal | I |
| `0x70010e9000` | returns 2-bit field at bits 2-3 of dword `+0x2657c` | I |
| `0x70010e9024` | counts non-zero pointers at `+0x1b078`, `+0x1b080`, `+0x1b010` | I |
| `0x70010e905c` | returns dword at `+0x261e0` of the state object | I |
| `0x70010e907c` | returns dword at `+0x26224` of the state object | I |
| `0x70010e909c` | selects an indexed dword of the `+0x6b8` object by field `+0x120` | I |
| `0x70010e90e0` | same indexed pick with `+0x120` of the `f_7000d1cd78` result | I |
| `0x70010e9124` | returns top 2 bits (30-31) of dword `+0x2657c` | I |
| `0x70010e9148` | returns bit 0 of dword at `+0x26588` | I |
| `0x70010e916c` | returns whether field at `+0x478` equals 11 | I |
| `0x70010e9188` | calls `f_70005398c0`(`0xa743410d`) then tests field `+0x478` == 7 | I |
| `0x70010e91cc` | returns whether field at `+0x478` equals 8 | I |
| `0x70010e91e8` | tests `+0x26018` == 1 then a further `+0x26000` field | I |
| `0x70010e9264` | indexes dword table at `+0xcd0` by `f_700076c6b0` result (<=14) | I |
| `0x70010e92b0` | indexes table `+0xd0c` by `f_700076c6b0` minus 10 | I |
| `0x70010e9300` | returns whether `f_700076ce78` is non-zero after `f_700076c6b0` | I |
| `0x70010e9330` | returns dword at `+0x26238` of the state object | I |
| `0x70010e9350` | returns whether `f_7001824b74`(`0x61`) result is <= `0x6a3` | I |
| `0x70010e9380` | returns dword at `+0x26234` of the state object | I |
| `0x70010e93a0` | returns byte `+0x6ae` or `+0xd6f` of the `+0x900` table by flag | I |
| `0x70010e93d4` | negates `f_70000aa920` into a flag then formats label at `+0x1b0b0` | I |
| `0x70010e9458` | negates `f_70000aa990` into a flag then formats label at `+0x1b0b0` | I |
| `0x70010e951c` | returns bit 11 of dword at `+0x26584` | I |
| `0x70010e9540` | when field `+0x26164` is non-negative, converts and formats it | I |
| `0x70010e9640` | queries `f_7000edea18` with the `+0x120` id from `f_7000d1cd78` | I |
| `0x70010e96c8` | guards on `f_700181cbdc` bit 0 then formats via `f_700181c83c` | I |
| `0x70010e9740` | formats field `+0x26198` via `f_700181a6bc` and `f_700183eafc` | I |
| `0x70010e979c` | same `+0x26198` conversion with `f_700183eafc` | I |
| `0x70010e97f8` | returns converted `+0x26198` value, identical body to previous | I |
| `0x70010e9854` | maps field `+0x261c4` minus 12 through dword table (<=`0x3b`) | I |
| `0x70010e9898` | maps field `+0x261c4` minus 15 through table, else 5 | I |
| `0x70010e9938` | calls `f_7000e60090`(20) with field `+0x1ae68` | I |
| `0x70010e9a08` | calls `f_7000e60090`(23) with field `+0x1ae68` | I |
| `0x70010e9a7c` | calls `f_7000e60090`(21) with field `+0x1ae68` | I |
| `0x70010e9af0` | calls `f_7000e600f0`(22, 6) with field `+0x1ae68` | I |
| `0x70010e9b7c` | returns whether pointer at `+0x1b060` is non-null | I |
| `0x70010e9ba4` | returns whether pointer at `+0x1b068` is non-null | I |
| `0x70010e9bcc` | returns whether pointer at `+0x1b070` is non-null | I |
| `0x70010e9bf4` | counts non-zero pointers at `+0x1b060`, `+0x1b068`, `+0x1b010` | I |
| `0x70010e9c2c` | returns bit 44 of qword at `+0x2657c` | I |
| `0x70010e9c50` | if object at `+0x1b088` exists, formats its `+0x8` field | I |
| `0x70010e9cd8` | returns bit 63 of qword at `+0x2657c` | I |
| `0x70010e9cfc` | returns field `+0x1ae3c` minus 1 when <=5, else -1 | I |
| `0x70010e9d28` | compares field `+0x26234` with a second dword and stores the smaller | I |
| `0x70010e9d6c` | looks up text for field `+0x2615c` via `f_700181a81c` and `f_7000e57048` | I |
| `0x70010e9e10` | maps field `+0x261c0` minus 10 through dword table (<=`0x3d`) | I |
| `0x70010e9e54` | maps field `+0x261c4` minus 10 through dword table (<=`0x3d`) | I |
| `0x70010e9e98` | repeat table mapping of field `+0x261c0` minus 10 | I |
| `0x70010e9edc` | guarded stat read: `f_70008e0510` valid, then `f_700074bad0` pipeline | I |
| `0x70010e9fb0` | duplicate guarded stat read through `f_700074bad0` and `f_70000a7f00` | I |
| `0x70010ea084` | reads byte id from `f_700074bad0` then calls `f_70007464c8` | I |
| `0x70010ea0fc` | when stats object valid, calls `f_7000745e70` with `f_700074bad0` id | I |
| `0x70010ea160` | two-record stat comparison via `f_7000745edc`/`f_7000745f48` plus four helpers | I |
| `0x70010ea478` | duplicate two-record stat comparison, same six callees | I |
| `0x70010ea790` | reads stat record id then compares via `f_7000745f48` | I |
| `0x70010ea848` | returns bit 9 of dword at `+0x25ffc` | I |
| `0x70010ea86c` | returns bit 7 of dword at `[x8+0xb30]+0x46c` | I |
| `0x70010ea890` | checks dword `+0x330` of the `+0x790` object then calls `f_7000d6b0f8` | I |
| `0x70010ea9ac` | returns bit 63 of qword at `+0x2658c` | I |
| `0x70010ea9d0` | returns whether dword at `+0x1adec` differs from -1 | I |
| `0x70010ea9f8` | returns bit 6 of dword at `+0x26018` | I |
| `0x70010eaa20` | counts filled slots at `+0x1b060`/`+0x1b078`, returns 2 or 3 | I |
| `0x70010eab4c` | compares slots at `+0x1b068`/`+0x1b080`, returns 1 or 2 | I |
| `0x70010eac44` | tests top bits of the object at `+0x1b070`, returns bool | I |
| `0x70010ead0c` | large predicate over `+0x620` state combining `f_7000d1cd98` and `f_700020584c` | I |
| `0x70010eaf90` | returns bit 5 of dword at `+0x26018` | I |
| `0x70010eafb8` | returns whether dword at `+0x261b0` differs from -1 | I |
| `0x70010eafe0` | returns bit 2 of dword at `+0x26018` | I |
| `0x70010eb004` | branches on bits 9 and 13 of dword `+0x25ffc`, else 5 | I |
| `0x70010eb10c` | returns 3-bit field at bits 25-27 of dword `+0x2657c` | I |
| `0x70010eb130` | returns 2-bit field at bits 28-29 of dword `+0x2657c` | I |
| `0x70010eb154` | returns whether bits 1 or 4 of dword `+0x26018` are set | I |
| `0x70010eb180` | returns byte at `+0x1e` of the `f_7000d81dd8` object | I |
| `0x70010eb1a8` | reads byte `+0x1d`, then a bit of `+0x26584` if set | I |
| `0x70010eb1f4` | returns byte at `+0x1f` of the `f_7000d81dd8` object | I |
| `0x70010eb21c` | returns byte at `+0x20` of the `f_7000d81dd8` object | I |
| `0x70010eb244` | returns byte at `+0x22` of the `f_7000d81dd8` object | I |
| `0x70010eb26c` | takes record 0 via `f_700181c83c` and passes its `+0xc` field | I |
| `0x70010eb2d0` | takes record 1 and passes its `+0xc` field to `f_7000e57d70` | I |
| `0x70010eb334` | compares bytes `+0x6af` and `+0xd70`, then formats a record | I |
| `0x70010eb3b0` | compares `+0x6af`/`+0xd70` with carry condition then formats record | I |
| `0x70010eb42c` | reads two config values via `f_7001824b74` then picks a stat record | I |
| `0x70010eb568` | returns bit 38 of qword at `[x8+0xb30]+0x46c` | I |
| `0x70010eb588` | returns whether field at `+0x478` equals 11 | I |
| `0x70010eb5a4` | duplicate test: field at `+0x478` equals 11 | I |
| `0x70010eb5c0` | guarded stat lookup: `f_70008e0510` valid then `f_7000746638` | I |
| `0x70010eb6b8` | returns whether `f_70007679b4` is zero after `f_7001824b74`(1) | I |
| `0x70010eb6ec` | multi-step stat comparison guarded by `f_70007454f4` | I |
| `0x70010eb85c` | compares two dwords at `[x8+0x818]`+8 and `+0xc` | I |
| `0x70010eb87c` | returns whether dword at `+0x1adec` differs from -1 | I |
| `0x70010eb8a4` | returns 1 when field `+0x1ae3c` is non-zero | I |
| `0x70010eb8cc` | compares int pair at `+0x6b8+0x8` and stores flag | I |
| `0x70010eb964` | branches on `f_7001824b74`(`0x13`) result, then calls `f_7001812610` | I |
| `0x70010eba28` | branches on `f_7001824b74`(`0x13`) result, then calls `f_7001812550` | I |
| `0x70010ebad8` | reads bit 8 of 16-bit entry indexed by `+0x261ac` | I |
| `0x70010ebb18` | tests bit 63 at `+0x2658c` and converts object float to int | I |
| `0x70010ebb58` | reads bit 11 of value indexed by `+0x261ac` count | I |
| `0x70010ebb9c` | looks up key in map at `+0xda0` via `f_700181cbdc` | I |
| `0x70010ebbf4` | calls `f_7000d1cd78` then indexes `+0x900` table by `+0x120` | I |
| `0x70010ebc40` | compares `+0x6b8` int pair and selects 1 or 2 | I |
| `0x70010ebd10` | compares `+0x6b8` pair then calls `f_70007786b8` | I |
| `0x70010ebe2c` | compares `+0x6b8` pair and resolves via `f_7000778c5c` | I |
| `0x70010ebf70` | calls `f_7001825e00` and zeroes out param when null | I |
| `0x70010ebfa4` | returns bit 50 of 64-bit field `+0x2657c` | I |
| `0x70010ebfc8` | returns bit 23 of 32-bit field `+0x26584` | I |
| `0x70010ebfec` | resolves `+0x6a0` id then fetches item `0x20` | I |
| `0x70010ec03c` | looks up `+0x120` id in map at `+0x998` | I |
| `0x70010ec090` | tests `+0x120` non-zero and returns 1 or 2 | I |
| `0x70010ec0fc` | tests `+0x120` non-zero via `f_7000d1cd78`, returns 1 or 2 | I |
| `0x70010ec168` | tests bit 28 at `+0x26584`, calls `f_700183f6e4` when set | I |
| `0x70010ec1dc` | passes id at `+0x2615c` to `f_700181a81c` query | I |
| `0x70010ec2a8` | gates on `+0x26584` word then builds result with helpers | I |
| `0x70010ec3c0` | gates on `+0x26584` word and returns via `f_70018263f8` | I |
| `0x70010ec4d4` | resolves id `+0x2615c` then tests bit via `f_700183e8e0` | I |
| `0x70010ec5a0` | gates on `+0x26584` word then builds result with helpers | I |
| `0x70010ec6b8` | gates on `+0x26584` word and returns via `f_70018263f8` | I |
| `0x70010ec7cc` | resolves id `+0x2615c` then tests bit via `f_700183e8e0` | I |
| `0x70010ec898` | gates on `+0x26584` word then builds result with helpers | I |
| `0x70010ec9b0` | gates on `+0x26584` word and returns via `f_70018263f8` | I |
| `0x70010ecac4` | tests `+0x26584` flags and calls `f_70006e948c` with mask | I |
| `0x70010ecb98` | tests inverted `+0x26584` bits against mask, calls `f_70006e948c` | I |
| `0x70010ecc34` | turns `+0x120` non-zero test into id, queries `+0xda0` | I |
| `0x70010eccf0` | queries map at `+0x6a0` then calls `f_7000e57048` | I |
| `0x70010ecd94` | resolves `+0x6a0` id then fetches item `0x24` | I |
| `0x70010ecde4` | tests inverted `+0x26584` bits against mask, calls `f_70006e948c` | I |
| `0x70010ece80` | reads 64-bit `+0x26584` word then calls `f_700183aab0` | I |
| `0x70010ecf3c` | tests bit 28 at `+0x26584`, calls `f_700183f6e4` when set | I |
| `0x70010ecfb0` | calls `f_70006e948c`(1, `0x28`) and stores result | I |
| `0x70010ecfdc` | gates on `+0x26584` word and returns via `f_70018263f8` | I |
| `0x70010ed0f0` | tests `+0x26584` flags and calls `f_70006e948c` with mask | I |
| `0x70010ed1c4` | passes id at `+0x2615c` to `f_700181a81c` query | I |
| `0x70010ed290` | returns bit 46 of 64-bit field `+0x2657c` | I |
| `0x70010ed2b4` | returns bit 9 of 32-bit field `+0x26584` | I |
| `0x70010ed2d8` | returns int from table `+0x25f4c` indexed by `f_7000d1e798` | I |
| `0x70010ed318` | gates on `+0x26584` word then builds result with helpers | I |
| `0x70010ed42c` | tests inverted `+0x26584` bits against mask, calls `f_70006e948c` | I |
| `0x70010ed4c8` | resolves id `+0x2615c` then tests bit via `f_700183e8e0` | I |
| `0x70010ed594` | calls `f_70006e948c`(0, `0x28`) and stores result | I |
| `0x70010ed5c0` | returns bit 3 of 32-bit field `+0x26584` | I |
| `0x70010ed5e4` | resolves `+0x2615c` id via `f_700181a6bc`, calls `f_7001868ff8` | I |
| `0x70010ed63c` | resolves `+0x6a0` id then fetches item `0x28` | I |
| `0x70010ed6f0` | tests bit 15 at `+0x26584` then calls `f_7000d1cd78` | I |
| `0x70010ed764` | returns byte `+0x175` of `f_70002803f0` result | I |
| `0x70010ed7a4` | returns whether `f_700028f184` low 16 bits is zero | I |
| `0x70010ed824` | counts non-zero 64-bit fields at `+0x1b078` | I |
| `0x70010ed878` | tests flag `0x15` on object at block`+0x10` | I |
| `0x70010ed8b4` | reads index `+0x1ae6c` then calls `f_7000e600f0` with `0xd7` | I |
| `0x70010ed990` | loads pointer `+0x728` and forwards through three calls | I |
| `0x70010ed9e4` | combines two predicate results into one flag | I |
| `0x70010edb20` | calls `f_7000d4be3c` on `+0x6b8` object, tests result 2 | I |
| `0x70010edba4` | returns bit 20 of 32-bit field `+0x26584` | I |
| `0x70010edbc8` | returns 1 when field `+0x1ae50` equals 4 | I |
| `0x70010edbf0` | tests sign bit at `+0x26164` then resolves via `f_700184ae7c` | I |
| `0x70010edd6c` | returns bit 60 of 64-bit field `+0x2657c` | I |
| `0x70010edd90` | returns bit 61 of 64-bit field `+0x2657c` | I |
| `0x70010eddb4` | returns bit 62 of 64-bit field `+0x2657c` | I |
| `0x70010eddd8` | returns 1 when field `+0x1ae50` equals 3 | I |
| `0x70010ede00` | returns bit 19 of 32-bit field `+0x26584` | I |
| `0x70010ede24` | tests bit 63 of `+0x2658c`, stores object int above 8 | I |
| `0x70010ede68` | walks `+0x40` entries of `f_7000d81dd8` object and resolves each | I |
| `0x70010ee05c` | maps (field `+0x30` minus 1) to 0..3 else -1 | I |
| `0x70010ee19c` | passes `+0x120` non-zero flag to `f_70019c7c24` | I |
| `0x70010ee1e4` | looks up id at `+0x2628c` via `f_700181a6bc` | I |
| `0x70010ee26c` | indexes list at `+0x10` returned by `f_7000d81dd8` | I |
| `0x70010ee340` | returns (field `+0x1ae80` minus 1) when 8 or less | I |
| `0x70010ee36c` | counts three non-zero 64-bit fields at `+0x1b078` | I |
| `0x70010ee3a4` | returns field `+0x261b0` when 4 or less else -1 | I |
| `0x70010ee3cc` | reads index `+0x1ae68` then tests flag `0x15` | I |
| `0x70010ee440` | reads index `+0x1ae68` and merges flag `0x15` result | I |
| `0x70010ee4b8` | calls `f_7000e600f0` with `0x17` and 2, then more lookups | I |
| `0x70010ee590` | tests flag `0x76` with index from `+0x1ae68` | I |
| `0x70010ee5e4` | tests flag 1 then reads `+0x1a000` block | I |
| `0x70010ee654` | tests flag 1 then reads fields at `+0x1a000` | I |
| `0x70010ee6c4` | returns bit 1 of 32-bit field `+0x2657c` | I |
| `0x70010ee6e8` | tests counter at `+0x1ae68` for minus one | I |
| `0x70010ee768` | tests counter at `+0x1ae68` for minus one | I |
| `0x70010ee7e8` | tests field `+0x1ae68` against 8 then resolves via map | I |
| `0x70010ee86c` | tests flag `0x0c` on object at block`+0x10` | I |
| `0x70010ee8a8` | tests flag `0xb7` on object at block`+0x10` | I |
| `0x70010ee8e4` | tests bit 0 of `+0x26584` then calls `f_7000e60090` | I |
| `0x70010ee938` | resolves `+0x120` id in `+0x998` map, reads `+0x50` | I |
| `0x70010ee9b0` | returns bit 18 of 32-bit field `+0x26584` | I |
| `0x70010ee9d4` | tests flag `0x3f` on object at block`+0x10` | I |
| `0x70010eea10` | tests flag `0x4a` on object at block`+0x10` | I |
| `0x70010eea4c` | tests flag `0x0b` on object at block`+0x10` | I |
| `0x70010eea88` | returns bit 12 of 32-bit field `+0x26584` | I |
| `0x70010eeaac` | returns bit 13 of 32-bit field `+0x26584` | I |
| `0x70010eead0` | returns bit 14 of 32-bit field `+0x26584` | I |
| `0x70010eeaf4` | tests flag `0x18` on object at block`+0x10` | I |
| `0x70010eeb30` | tests flag `0x1e` on object at block`+0x10` | I |
| `0x70010eeb6c` | tests flag `0x1f` on object at block`+0x10` | I |
| `0x70010eeba8` | tests flag `0x20` on object at block`+0x10` | I |
| `0x70010eebe4` | returns table entry at `+0x1b68c` indexed by `+0x1adfc` field | I |
| `0x70010eec24` | resolves id `+0x2615c` via `f_700181a6bc`, calls `f_7001868ff8` | I |
| `0x70010eec74` | converts float at `+0x1adf8` to int when set | I |
| `0x70010eecb4` | returns bit 1 of 32-bit field `+0x26584` | I |
| `0x70010eecd8` | converts float at `+0x1ae08` to int when set | I |
| `0x70010eed18` | tests field `+0x1ae48` around range 5 then long dispatch | I |
| `0x70010eef18` | returns int from table `+0x25f6c` indexed by `f_7000d1e7b8` | I |
| `0x70010eef60` | returns bit 59 of 64-bit field `+0x2657c` | I |
| `0x70010eef84` | returns bit 2 of `+0x26584` unless bit 8 set | I |
| `0x70010eefb0` | returns 1 when bits 6 and 8 of `+0x26584` clear | I |
| `0x70010eefe4` | returns field `+0x1adec` when 9 or less else -1 | I |
| `0x70010ef00c` | reads index `+0x1adec` then resolves via `f_7001844d48` | I |
| `0x70010ef0e0` | reads `+0x1adec` index, calls `f_7001843da0` and `f_700183bb94` | I |
| `0x70010ef168` | returns 1 or value gated by bit 2 of `+0x26584` | I |
| `0x70010ef1b8` | tests whether `+0x26584` word masked `0x124` equals `0x120` | I |
| `0x70010ef214` | returns bit 15 of 32-bit field `+0x26584` | I |
| `0x70010ef238` | returns field `+0x1adec` when 9 or less else -1 | I |
| `0x70010ef260` | long dispatch on `+0x1adec` index with flag tests | I |
| `0x70010ef408` | reads byte `+0x1adc4` when counter at `+0x1ae68` set | I |
| `0x70010ef448` | indexes table at `+0x1af0c` by field `+0x1adec` | I |
| `0x70010ef488` | returns word `+0x1adf0` gated by byte `+0x1adf4` | I |
| `0x70010ef4c4` | returns 2-bit field at bits 9-10 of `+0x2657c` | I |
| `0x70010ef4e8` | scans `+0x1adbc` list for non-minus-one entries, sets flag | I |
| `0x70010ef5d0` | tests helper `0x13` then resolves label 0xc via `f_700183eafc` | I |
| `0x70010ef788` | gates on `+0x26584` word then builds result with helpers | I |
| `0x70010ef8a0` | gates on `+0x26584` word then builds result, saves vector | I |
| `0x70010ef9f0` | gates on `+0x26584` word and builds value via `f_700183eafc` | I |
| `0x70010efb4c` | gates on `+0x26584` word and returns via `f_70018263f8` | I |
| `0x70010efc60` | looks up key in `+0x998` map via `f_700181cbdc`, dereferences | I |
| `0x70010efcc0` | resolves `+0x120` id in `+0x998` map, reads `+0x50` | I |
| `0x70010efd38` | tests `+0x1ae68` then resolves id in `+0x998` map | I |
| `0x70010efe0c` | resolves `+0x120` id in `+0x998` map, reads `+0x50` | I |
| `0x70010efe84` | resolves id `+0x2615c` then reads two more fields | I |
| `0x70010efee0` | returns 1 when float at `+0x25d38` exceeds -1.0 | I |
| `0x70010eff38` | compares float at `+0x25d38` with -1.0 | I |
| `0x70010eff9c` | tests float at `+0x25d38` below 1.0 | I |
| `0x70010efff4` | compares floats at `+0x25d38` and `+0x25d54`, then flags | I |
| `0x70010f0160` | formats the Perfect-rating string after `f_7001678648` lookup | C |
| `0x70010f021c` | returns 32-bit field `+0x26594` | I |
| `0x70010f023c` | tests bit 28 at `+0x26584`, calls `f_700183eafc` when set | I |
| `0x70010f02b0` | returns 1 when word `+0x478` equals 2 | I |
| `0x70010f02cc` | returns 1 when word `+0x478` equals 9 | I |
| `0x70010f02e8` | returns 3 when pointer `+0x1b060` is non-null | I |
| `0x70010f0330` | returns 3 when pointer `+0x1b068` is non-null | I |
| `0x70010f0378` | returns 3 when pointer `+0x1b070` is non-null | I |
| `0x70010f03c0` | returns bit 4 of 32-bit field `+0x26584` | I |
| `0x70010f03e4` | tests whether bits 3-4 of `+0x26018` are clear | I |
| `0x70010f040c` | returns bit 9 of `+0x26018`, else 1 when bit 8 | I |
| `0x70010f043c` | returns (`+0x1ae44` minus 1) when 3 or less else -1 | I |
| `0x70010f0468` | resolves object at `+0x1b080` and returns its field | I |
| `0x70010f04e4` | resolves object at `+0x1b080` and returns field | I |
| `0x70010f0558` | returns (`+0x1ae40` minus 1) when 3 or less else -1 | I |
| `0x70010f0584` | tests bit 25 of `+0x26584` then reads `+0x1b000` block | I |
| `0x70010f0648` | tests bit 25 of `+0x26584` then reads `+0x1b000` block | I |
| `0x70010f070c` | resolves object at `+0x1b080` and returns field | I |
| `0x70010f0788` | resolves object at `+0x1b088` and returns field | I |
| `0x70010f0804` | tests bit 28 of `+0x26584` then reads `+0x1b000` block | I |
| `0x70010f0890` | tests bit 28 of `+0x26584` then reads `+0x1b000` block | I |
| `0x70010f091c` | tests bit 11 at `+0x26584` then reads bit `+0x265b0` | I |
| `0x70010f0950` | returns int from table `+0x25f54` indexed by `f_7000d1e798` | I |
| `0x70010f0990` | resolves `+0x6a0` id then `+0x2615c` entry via `f_700184b140` | I |
| `0x70010f0a0c` | resolves id `+0x2615c` then reads fields via `f_7001843da0` | I |
| `0x70010f0a70` | returns byte `+0x1aeab` when 3 or less else -1 | I |
| `0x70010f0a98` | maps `+0x261c4` index 6..`0x49` to value, else 4 | I |
| `0x70010f0b2c` | returns bit 8 of 32-bit field `+0x25ffc` | I |
| `0x70010f0b50` | returns 32-bit field `+0x26230` | I |
| `0x70010f0b70` | resolves id `+0x2615c` then reads two more fields | I |
| `0x70010f0bcc` | tests `f_7000d1e798` result 1 and selects 1 or 2 | I |
| `0x70010f0c34` | gates on `+0x26584` word then builds result with helpers | I |
| `0x70010f0d48` | map lookup at `+0xda0` via `f_700181cac4` then builds value | I |
| `0x70010f0e5c` | tests bits 51 and 52 of `+0x2657c`, stores 1 | I |
| `0x70010f0ea4` | returns 1 when field `+0x26170` equals 1 | I |
| `0x70010f0ecc` | converts float at `+0x25db8` to int | I |
| `0x70010f0ef0` | returns 32-bit field `+0x261e4` | I |
| `0x70010f0f10` | returns 32-bit field `+0x261e8` | I |
| `0x70010f0f30` | returns int from table `+0x25f3c` indexed by `f_7000d1e7b8` | I |
| `0x70010f0f70` | resolves id `+0x2615c` then reads two more fields | I |
| `0x70010f0fcc` | returns 1 when word `+0x478` equals 12 | I |
| `0x70010f1000` | resolves constant 1 through `+0x998` map and returns field | I |
| `0x70010f10c0` | returns bit 59 of 64-bit field `+0x2658c` | I |
| `0x70010f10e4` | resolves object at `+0x1b060` and returns field | I |
| `0x70010f1160` | returns bit 1 of 16-bit field `+0x1ae14` | I |
| `0x70010f1184` | returns bit 1 of 16-bit field `+0x1ae24` | I |
| `0x70010f11a8` | returns bit 2 of 16-bit field `+0x1ae14` | I |
| `0x70010f11cc` | returns bit 2 of 16-bit field `+0x1ae24` | I |
| `0x70010f11f0` | tests index `+0x1ae08` then resolves through `+0x998` map | I |
| `0x70010f127c` | tests index `+0x1ae18` then resolves through `+0x998` map | I |
| `0x70010f1308` | returns 1 when word `+0x478` equals 13 | I |
| `0x70010f1324` | tests helper `f_7001824b74`(`0x13`) result, then calls `f_7001812c90` | I |
| `0x70010f13d8` | tests helper `f_7001824b74`(`0x13`) result, then calls `f_7001812c90` | I |
| `0x70010f148c` | tests helper `0x13` byte and reads `+0xda8` list | I |
| `0x70010f1510` | checks pointer at `+0x1b0a8` then resolves through calls | I |
| `0x70010f1610` | combines two predicate results before calling helper `0x15` | I |
| `0x70010f168c` | big dispatch on helper `0x13` result with byte state checks | I |
| `0x70010f1838` | returns bit 47 of `+0x2657c` when `+0x2658c` bit 37 set | I |
| `0x70010f1868` | returns 1 when field `+0x1ae6c` is not -1 | I |
| `0x70010f1890` | returns 1 when field `+0x1ae6c` is not 6 | I |
| `0x70010f18b8` | returns 1 when field `+0x1ae6c` is not 7 | I |
| `0x70010f18e0` | returns true when global dword `+0x1ae6c` equals 8 | I |
| `0x70010f1908` | large state routine over global block `+0x1a000`, four helper calls | H |
| `0x70010f1d7c` | extracts bit 3 of global dword `+0x25ffc` | I |
| `0x70010f1da0` | dispatches virtual slot vtable`+0x100`, stores inverted result | I |
| `0x70010f1de0` | returns true when this`+0x478` equals 10 | I |
| `0x70010f1dfc` | returns true when this`+0x478` equals 0 | I |
| `0x70010f1e18` | returns true when this`+0x478` equals 1 | I |
| `0x70010f1e34` | defaults result to 3, tail-dispatches virtual slot `+0xf0` | I |
| `0x70010f1e80` | zeroes result, reads object `+0x688` state 3, dispatches | I |
| `0x70010f1ef8` | absolute difference of two floats in block `+0x818` | I |
| `0x70010f1f18` | queries menu index 3 in array `+0x998`, stores result | I |
| `0x70010f1f78` | queries menu index 5 in array `+0x998`, stores result | I |
| `0x70010f1fd8` | queries menu index 4 in array `+0x998`, stores result | I |
| `0x70010f2038` | queries menu index 6 in array `+0x998`, stores result | I |
| `0x70010f2098` | queries menu index 7 in array `+0x998`, stores result | I |
| `0x70010f20f8` | queries menu index 8 in array `+0x998`, stores result | I |
| `0x70010f2158` | queries `+0x998` entry by field `+0x120`, id `0x28` | I |
| `0x70010f21a4` | large lookup from global `+0x2615c` via object `+0xda0` | H |
| `0x70010f24f8` | looks up global `+0x2615c`, stores zero result | I |
| `0x70010f2584` | looks up global `+0x26198`, stores zero result | I |
| `0x70010f2610` | looks up global `+0x2615c` then `f_7001869c30` conversion | I |
| `0x70010f26a8` | large read of global `+0x2615c` through `+0xda0` | H |
| `0x70010f28e0` | large read of global `+0x26198` through `+0xda0` | H |
| `0x70010f2a84` | checks `+0x1ae68` equals 8 then queries menu entry | I |
| `0x70010f2b84` | returns 0 unless pointer at `+0x1b060` is set | I |
| `0x70010f2ca8` | tests bit 23 of `+0x26584`, then formats result | I |
| `0x70010f2d34` | `+0x2615c` lookup then `f_7001869c30` conversion | I |
| `0x70010f2dcc` | `+0x26198` lookup, stores looked-up value | I |
| `0x70010f2e28` | `+0x2615c` lookup then `f_700186a724` conversion | I |
| `0x70010f2e8c` | reads `+0x1adf8`, zeroes result, then looks up | I |
| `0x70010f2f30` | `+0x2615c` lookup through object `+0xda0` | I |
| `0x70010f2fc4` | `+0x2615c` lookup through object `+0xda0` | I |
| `0x70010f3058` | reads `+0x1ae08` field, then does menu lookup | I |
| `0x70010f311c` | reads `+0x1ae18` field, then does menu lookup | I |
| `0x70010f31e4` | checks list `+0x1ae08+0x258`, returns 2 or entry | I |
| `0x70010f3240` | tests bit 1 of halfword `+0x1ae14` when list set | I |
| `0x70010f327c` | checks list `+0x1ae18+0x248`, returns 2 or entry | I |
| `0x70010f32d8` | tests bit 1 of halfword `+0x1ae24` when list set | I |
| `0x70010f3314` | checks list `+0x1ae18+0x250`, returns 2 or entry | I |
| `0x70010f3370` | tests bit 1 of halfword `+0x1ae24` when list set | I |
| `0x70010f33ac` | reads pointer `+0x338` then builds formatted lookup | H |
| `0x70010f3624` | reads pointer `+0x338` then builds formatted lookup | H |
| `0x70010f387c` | reads `+0x778` pointer, queries fields `+0x120` and `+0x338` | I |
| `0x70010f3918` | reads `+0x778` pointer, queries `+0x120` and `+0x338` via d1cd98 | I |
| `0x70010f39b4` | selects `0x261e0`, 1 or -1 from `+0x26584` bits | I |
| `0x70010f3a0c` | gathers state through five helpers, stores combined value | I |
| `0x70010f3aa8` | returns low byte from `f_7001824b74`(8) | I |
| `0x70010f3ad4` | reads global dword `+0x261a8` into result | I |
| `0x70010f3af4` | returns 2 or 1 from count at `+0x1adf8` | I |
| `0x70010f3b5c` | tests flag `0x4a` on state block `+0x10` | I |
| `0x70010f3b98` | returns 2 or 1 from count at `+0x1ae08` | I |
| `0x70010f3c00` | reads `+0x1ae68`, tests flag `0x12`, stores result | I |
| `0x70010f3c54` | tests flag `0x12` after incrementing `+0x1ae68` count | I |
| `0x70010f3d54` | queries menu index 2 in array `+0x998` | I |
| `0x70010f3dac` | resolves `+0x2615c` then calls `f_7001868ff8` | I |
| `0x70010f3dfc` | compares float `+0x25d38` with base float, stores flag | I |
| `0x70010f3e48` | compares float `+0x25d3c` with base float, stores flag | I |
| `0x70010f3e94` | compares float `+0x25d40` with base float, stores flag | I |
| `0x70010f3ed8` | compares float `+0x25d54` with float at `+0xc` | I |
| `0x70010f3f28` | compares float `+0x25d58` with float at `+0xc` | I |
| `0x70010f3f78` | compares float `+0x25d5c` with float at `+0xc` | I |
| `0x70010f3fc8` | combines three helpers then looks up `+0x26198` | I |
| `0x70010f4048` | returns byte `+0x1aea8` when equal to 11, else -1 | I |
| `0x70010f4070` | returns byte `+0x1aea9` when equal to 6, else -1 | I |
| `0x70010f4098` | returns byte `+0x1aeaa` when equal to 3, else -1 | I |
| `0x70010f40c0` | returns byte `+0x1aeab` when equal to 3, else -1 | I |
| `0x70010f40e8` | calls `f_7000d81dd8`, returns byte at `+0x1a` | I |
| `0x70010f4110` | `+0x2615c` lookup then `f_7001843ca8` and `f_70017c146c` | I |
| `0x70010f4194` | `+0x2615c` lookup then `f_7001843ca8` and `f_70017c146c` | I |
| `0x70010f4218` | `+0x2615c` lookup then `f_7001843ca8` and `f_70017c146c` | I |
| `0x70010f429c` | tests flag `0x21` on state block `+0x10` | I |
| `0x70010f42d8` | returns sign bit of global dword `+0x26584` | I |
| `0x70010f42fc` | indexes table `+0x6b8` by field `+0x120`, stores field | I |
| `0x70010f4384` | indexes table `+0x6b8` by field `+0x120`, stores field | I |
| `0x70010f440c` | reads global dword `+0x26220` into result | I |
| `0x70010f442c` | combines field `+0x120` with helpers into a lookup | I |
| `0x70010f4508` | returns bit 0 of dword `+0x26587` | I |
| `0x70010f452c` | returns `+0x1ae58` minus 1 when at most 4 | I |
| `0x70010f4560` | calls `f_70018688e4` on byte `+0x680`, masks `0xfd` | I |
| `0x70010f45a4` | tests `+0x798` object via `f_7000d7412c`, else sets bit 2 | I |
| `0x70010f45f4` | queries `+0xda0` through `f_700181cbdc` into out param | I |
| `0x70010f464c` | maps enum `+0x25ea4` through word table `+0x26148` | I |
| `0x70010f4688` | maps enum `+0x25ea8` through word table `+0x2614c` | I |
| `0x70010f46c4` | reads count `+0x6a0` and `+0x26168`, formats result | I |
| `0x70010f4798` | returns byte at `+0x900` offset `0x6ae` or `0xd6f` | I |
| `0x70010f47cc` | queries field `+0x120` via `f_700076e640` then formats | I |
| `0x70010f4864` | reads byte 2 of `+0x6b8` row, stride `0x13` | I |
| `0x70010f48d8` | stores `+0x1ae70` only when it is at most 8 | I |
| `0x70010f4900` | when `+0x1b060` pointer set, builds menu lookup | I |
| `0x70010f4980` | when `+0x1b068` pointer set, builds menu lookup | I |
| `0x70010f4a00` | when `+0x1b070` pointer set, builds menu lookup | I |
| `0x70010f4a80` | returns byte at `+0x900+0x6c1` chosen by `+0x6a0` | I |
| `0x70010f4ab4` | returns byte at `+0x900+0x6d4` chosen by `+0x6a0` | I |
| `0x70010f4aec` | returns byte at `+0x900+0x6e7` chosen by `+0x6a0` | I |
| `0x70010f4b24` | returns byte at `+0x900+0x6fa` chosen by `+0x6a0` | I |
| `0x70010f4b5c` | returns byte at `+0x900+0x70d` chosen by `+0x6a0` | I |
| `0x70010f4b94` | returns byte at `+0x900+0x720` chosen by `+0x6a0` | I |
| `0x70010f4bcc` | returns byte at `+0x900+0x733` chosen by `+0x6a0` | I |
| `0x70010f4c04` | returns byte at `+0x900+0x746` chosen by `+0x6a0` | I |
| `0x70010f4c3c` | returns byte at `+0x900+0x759` chosen by `+0x6a0` | I |
| `0x70010f4c74` | `+0x26198` lookup then `f_7001843da0` and `f_700183bb94` | I |
| `0x70010f4cd8` | returns true when `+0x1ae68` is 8 or 6 | I |
| `0x70010f4d08` | tests flag 2 on state block `+0x10` | I |
| `0x70010f4d44` | `+0x26198` lookup then `f_700183f6e4` and `f_700183eafc` | I |
| `0x70010f4da8` | returns true when bit 30 of `+0x26584` is clear | I |
| `0x70010f4dd0` | formats `+0x26198` through `f_700181a81c` and `f_700183aab0` | I |
| `0x70010f4e80` | reads `+0x26168` and count `+0x6a0`, formats result | I |
| `0x70010f4f60` | queries menu index 6 then `f_700183bb94` conversion | I |
| `0x70010f4fb4` | queries menu index 7 then `f_700183bb94` conversion | I |
| `0x70010f5008` | queries menu index 8 then `f_700183bb94` conversion | I |
| `0x70010f505c` | indexes array `+0x460` by `+0x6a0`, bounded by 1 | I |
| `0x70010f509c` | indexes array `+0x460` by `+0x6a0`, bounded by 1 | I |
| `0x70010f50dc` | tests flag `0xd8` on state block `+0x10` | I |
| `0x70010f5118` | compares two pointers in `+0x1b048` list | I |
| `0x70010f5150` | `+0x2615c` lookup then `f_7001868ff8` on six registers | I |
| `0x70010f51e4` | returns bit 0 of `f_70000aa920` result | I |
| `0x70010f520c` | returns bit 0 of `f_70000aa990` result | I |
| `0x70010f5234` | calls `f_7000ed2780` then `f_7000ede6f0` with 2,1 | I |
| `0x70010f5264` | maps enum `+0x1ae60` through table `+0x1afcc` | I |
| `0x70010f52a4` | tests flag `0x2c`, then derives stored value | I |
| `0x70010f5300` | tests flag `0x1d` on state block `+0x10` | I |
| `0x70010f533c` | when bit 11 of `+0x26584` set, calls `f_7001675a0c` | I |
| `0x70010f53a0` | tests flag `0x1c` on state block `+0x10` | I |
| `0x70010f53dc` | tests flag `0x1c` on state block `+0x10` | I |
| `0x70010f5418` | clamps `f_7000e60150`(`0x1c`) minus 6 to 3 | I |
| `0x70010f5460` | `+0x261f4` lookup through object `+0xda0` | I |
| `0x70010f54c8` | multiplies floats at `+0x28` and `+0x30` with fma | I |
| `0x70010f5518` | converts float `+0x25dcc` to integer | I |
| `0x70010f553c` | `+0x2628c` lookup through object `+0xda0` | I |
| `0x70010f55a4` | returns true when this`+0x478` equals 6 | I |
| `0x70010f55c0` | tests enum `+0xe00` against 6, 8 and 1 | I |
| `0x70010f55f4` | checks object `+0x688` state `+0x20` equals 3 | I |
| `0x70010f5690` | checks `+0xb70` object fields `+0x20`=3 and `+0x24`=4 | I |
| `0x70010f57f4` | queries field `+0x120`, calls `f_700070ce04` for result | I |
| `0x70010f5850` | queries field `+0x120`, calls `f_700070ce04` for result | I |
| `0x70010f58ac` | when pointer `+0x1b088` set, formats via `f_700183f6e4` | I |
| `0x70010f5918` | queries entry 2, then `+0x998` lookup and format | I |
| `0x70010f5978` | returns true when this`+0x478` equals 2 | I |
| `0x70010f5994` | reads `+0x1ae38` and `+0x26000` block, formats | I |
| `0x70010f5a34` | combines `f_700076c6b0` and `f_700076cef0` results | I |
| `0x70010f5a60` | combines field `+0x120` with helpers, stores byte | I |
| `0x70010f5b38` | combines field `+0x120` with helpers, stores byte | I |
| `0x70010f5c14` | combines field `+0x120` with helpers, stores byte | I |
| `0x70010f5cf0` | returns `f_70002059d0` result plus one | I |
| `0x70010f5d24` | queries id `0x3e` of `+0x788` field on `+0xda0` | I |
| `0x70010f5d74` | queries id `0x42` of `+0x788` field on `+0xda0` | I |
| `0x70010f5ddc` | tests flag `0x22`, then stores derived value | I |
| `0x70010f5e38` | tests flag `0x22`, then stores derived value | I |
| `0x70010f5e94` | `+0x2615c` lookup then `f_700183f6e4` and `f_700183e8e0` | I |
| `0x70010f5ef0` | `+0x2615c` lookup then `f_700183e8e0`, stores zero | I |
| `0x70010f5f60` | returns true when `f_7001824b74`(0) equals 4 | I |
| `0x70010f5f94` | loops `f_7001824b74`(`0x13`) until 1, calls `f_7001812590` | I |
| `0x70010f6054` | when bit 28 of `+0x26584` set, runs lookup | I |
| `0x70010f60bc` | when bit 28 of `+0x26584` set, runs lookup | I |
| `0x70010f6124` | returns halfword `+0x32` of object `+0xda8` plus one | I |
| `0x70010f6178` | queries id `0x28` on `+0xda0`, formats result | I |
| `0x70010f6200` | queries id 0x5 on `+0xda0`, formats result | I |
| `0x70010f6288` | queries id 0x8 on `+0xda0`, formats result | I |
| `0x70010f6304` | queries id `0x4c` on `+0xda0`, formats result | I |
| `0x70010f638c` | reads list `+0x1b078+0x30` and queries entry | I |
| `0x70010f6470` | when pointer `+0x1b0b0` set, formats via `f_700181c83c` | I |
| `0x70010f651c` | reads `+0x1adf8`, adds one, then menu lookup | I |
| `0x70010f65a4` | dispatches virtual `+0x170` on `+0x798` object | I |
| `0x70010f65e8` | queries field `+0x120` with mode 2 via `f_700070ce04` | I |
| `0x70010f6638` | queries field `+0x120` with mode 2 via `f_700070ce04` | I |
| `0x70010f6688` | queries field `+0x120` with mode 1 via `f_700070ce04` | I |
| `0x70010f66d8` | queries field `+0x120` with mode 1 via `f_700070ce04` | I |
| `0x70010f6740` | queries field `+0x120` with mode 3 via `f_700070ce04` | I |
| `0x70010f6790` | queries field `+0x120` with mode 4 via `f_700070ce04` | I |
| `0x70010f67e0` | lazily creates `+0xc40` object, sets state 0 | I |
| `0x70010f6838` | lazily creates `+0xc40` object, sets state 1 | I |
| `0x70010f6890` | lazily creates `+0xc40` object, sets state from arg | I |
| `0x70010f68f0` | reads `+0x26584` then calls five helpers | I |
| `0x70010f6a30` | reads `+0x26584` then calls five helpers | I |
| `0x70010f6b64` | indexes dword table `+0x25f18` by field `+0x120` | I |
| `0x70010f6ba8` | `+0x26198` lookup then `f_700183f6e4` and `f_700183eafc` | I |
| `0x70010f6c04` | `+0x26198` lookup then `f_700183f6e4` and `f_700183eafc` | I |
| `0x70010f6c60` | `+0x26198` lookup then `f_700183f6e4` and `f_700183eafc` | I |
| `0x70010f6cbc` | formats `+0x26198` via `f_700181a81c` and `f_700183aab0` | I |
| `0x70010f6d6c` | returns byte at `+0x900+0x6c1` chosen by `+0x120` | I |
| `0x70010f6db4` | returns byte at `+0x900+0x6d4` chosen by `+0x120` | I |
| `0x70010f6e00` | returns byte at `+0x900+0x6e7` chosen by `+0x120` | I |
| `0x70010f6e4c` | returns byte at `+0x900+0x6fa` chosen by `+0x120` | I |
| `0x70010f6e98` | returns byte at `+0x900+0x70d` chosen by `+0x120` | I |
| `0x70010f6ee4` | returns byte at `+0x900+0x720` chosen by `+0x120` | I |
| `0x70010f6f30` | returns byte at `+0x900+0x733` chosen by `+0x120` | I |
| `0x70010f6f7c` | returns byte at `+0x900+0x746` chosen by `+0x120` | I |
| `0x70010f6fc8` | returns byte at `+0x900+0x759` chosen by `+0x120` | I |
| `0x70010f7014` | `+0x26198` lookup through object `+0xda0` | I |
| `0x70010f7084` | `+0x2615c` lookup through object `+0xda0` | I |
| `0x70010f70f4` | `+0x26198` lookup then `f_700183f6e4` and `f_700183eafc` | I |
| `0x70010f7150` | `+0x26198` lookup then `f_700183f6e4` and `f_700183eafc` | I |
| `0x70010f71ac` | tests flag `0x2a` on state block `+0x10` | I |
| `0x70010f71e8` | tests flag `0x7d` on state block `+0x10` | I |
| `0x70010f7224` | tests flag `0x9f`, then derives stored value | I |
| `0x70010f7290` | tests flag `0x2e` on state block `+0x10` | I |
| `0x70010f72cc` | tests flag `0x26` on state block `+0x10` | I |
| `0x70010f7308` | tests flag `0x27` on state block `+0x10` | I |
| `0x70010f7344` | tests flag `0x44`, then stores derived value | I |
| `0x70010f739c` | tests flag `0x41` on state block `+0x10` | I |
| `0x70010f73d8` | queries option 0xe via `f_7000e60090`, stores its low bit | I |
| `0x70010f7414` | queries option `0x2d` via `f_7000e60090`, stores its low bit | I |
| `0x70010f7450` | queries option `0x13` via `f_7000e60090`, stores its low bit | I |
| `0x70010f748c` | queries option `0x33` via `f_7000e60090`, stores its low bit | I |
| `0x70010f74c8` | queries option `0x34` via `f_7000e60090`, stores its low bit | I |
| `0x70010f7504` | tests option `0x23` then follows `f_7000e60150` path | I |
| `0x70010f7560` | queries option 0xf via `f_7000e60090`, stores its low bit | I |
| `0x70010f759c` | tests option `0x22` then reads value via `f_7000e60150` | I |
| `0x70010f7624` | tests option `0x22` then reads value via `f_7000e60150` | I |
| `0x70010f76ac` | tests option `0x1b`, returns 0 when unset | I |
| `0x70010f7704` | queries option `0x2f` via `f_7000e60090`, stores its low bit | I |
| `0x70010f7740` | extracts bit 49 of 64-bit field at data`+0x2657c` | I |
| `0x70010f7764` | queries option `0x30` via `f_7000e60090`, stores its low bit | I |
| `0x70010f77a0` | queries option `0x31` via `f_7000e60090`, stores its low bit | I |
| `0x70010f77dc` | queries option `0x32` via `f_7000e60090`, stores its low bit | I |
| `0x70010f7818` | queries option `0x10` via `f_7000e60090`, stores its low bit | I |
| `0x70010f7854` | queries option `0x11` via `f_7000e60090`, stores its low bit | I |
| `0x70010f7890` | null-tests pointer at data`+0x1b060`, then queries `f_7000e60090` | I |
| `0x70010f790c` | null-tests pointer at data`+0x1b068`, then queries `f_7000e60090` | I |
| `0x70010f7988` | queries option 9 via `f_7000e60090`, stores its low bit | I |
| `0x70010f79c4` | queries option 0xa via `f_7000e60090`, stores its low bit | I |
| `0x70010f7a00` | queries option 6 via `f_7000e60090`, stores its low bit | I |
| `0x70010f7a3c` | queries option 7 via `f_7000e60090`, stores its low bit | I |
| `0x70010f7a78` | queries option 8 via `f_7000e60090`, stores its low bit | I |
| `0x70010f7ab4` | queries option `0x35` via `f_7000e60090`, stores its low bit | I |
| `0x70010f7af0` | looks up id at data`+0x2615c` in the `+0xda0` table | I |
| `0x70010f7b78` | tests option `0x35`, returns 0 when clear | I |
| `0x70010f7bd4` | extracts bit 33 of 64-bit field at data`+0x26584` | I |
| `0x70010f7bf8` | calls `f_70002e2348` then `f_70002ed86c`, stores result | I |
| `0x70010f7c20` | builds 17-bit mask from bit count read at `+0x8` | I |
| `0x70010f7cb8` | queries option `0x7e` via `f_7000e60090` and branches | I |
| `0x70010f7cfc` | tests bit 26 of `+0x460` object, then `f_700183e8e0` | I |
| `0x70010f7d70` | tests bit 26 of `+0x460` object, then `f_700183e8e0` | I |
| `0x70010f7de4` | queries option 5 via `f_7000e60090`, stores its low bit | I |
| `0x70010f7e20` | guards pointer at `+0x1b060`, gathers via `f_700184aca0` | I |
| `0x70010f7ec4` | reads id at `+0x120`, gathers entries via `f_700184abb4` | I |
| `0x70010f7f50` | extracts bit 11 of 32-bit field at data`+0x25ffc` | I |
| `0x70010f7f74` | looks up id at data`+0x2615c` via `f_700183e8e0` | I |
| `0x70010f7fd0` | looks up id at data`+0x2615c` and scans its entries | I |
| `0x70010f806c` | resolves `+0x998` collection, searches `+0x50` via `f_700184aca0` | I |
| `0x70010f80e4` | queries option `0x36` via `f_7000e60090`, stores its low bit | I |
| `0x70010f8120` | queries option `0x37` via `f_7000e60090`, stores its low bit | I |
| `0x70010f815c` | checks `f_7001824b74`(0) equals 4, then tests `+0x2615c` | I |
| `0x70010f81d4` | checks `f_7001824b74`(0) equals 4, then tests `+0x2615c` | I |
| `0x70010f824c` | checks `f_7001824b74`(0) equals 4, then tests `+0x2615c` | I |
| `0x70010f82c4` | checks `f_7001824b74`(0) equals 4, then tests `+0x2615c` | I |
| `0x70010f8338` | resolves entry via `f_700181c83c`, presence check `f_700185d9b0` | I |
| `0x70010f83c0` | resolves entry then reads value via `f_700185d9b0` | I |
| `0x70010f8428` | maps side id at `+0x120` to 1/2, calls `f_70007679b4` | I |
| `0x70010f84c4` | counts entries matching key `0x4f` via `f_700185dcb0` | I |
| `0x70010f8514` | counts entries matching key `0x4f` via `f_700185dcb0` | I |
| `0x70010f85a0` | calls `f_7000ede6f0`(1,1) after `f_7000ed2780` | I |
| `0x70010f85d0` | gathers two singletons and looks up via `f_700184aecc` | I |
| `0x70010f86d4` | maps value at data`+0x25ea0` in 2..16 to enum | I |
| `0x70010f873c` | returns byte at `+0x29` of `f_7000d81dd8` result | I |
| `0x70010f8764` | returns byte at `+0x28` of `f_7000d81dd8` result | I |
| `0x70010f878c` | counts key 7 entries via `f_700184b840` | I |
| `0x70010f87cc` | counts key 7 entries via `f_700184b840` | I |
| `0x70010f880c` | counts key 0xb entries via `f_700184b840` | I |
| `0x70010f884c` | counts key 0xb entries via `f_700184b840` | I |
| `0x70010f888c` | returns 32-bit field at data`+0x25e84` | I |
| `0x70010f88ac` | indexes packed table at `+0x6b8` by half count, returns byte | I |
| `0x70010f8938` | decodes bitfields 28-29 and 25-27 of `+0x460` object word | I |
| `0x70010f89a4` | returns 32-bit field at data`+0x26598` | I |
| `0x70010f89c4` | branches on state at `+0x26218`, returns enum 5 | I |
| `0x70010f8aa8` | divides field `+0x13c` by `+0x338`, returns 0 or 1 | I |
| `0x70010f8ae4` | sums counts from `+0x788` and `+0x6b8` via `f_7000ede910` | I |
| `0x70010f8ba8` | selects 32-bit field at data`+0x25f34` by low flag | I |
| `0x70010f8bf0` | tests bit 26 of `+0x26584`, then `f_700183e8e0` | I |
| `0x70010f8c64` | tests bit 26 of `+0x26584`, then `f_700183e8e0` | I |
| `0x70010f8cd8` | reads manager via `f_70002ea384`, looks up with `f_700181a6bc` | I |
| `0x70010f8dcc` | guards pointer at `+0x1b060`, looks up via `f_700184aca0` | I |
| `0x70010f8e7c` | queries list at `+0x880` via `f_7001877f1c` then looks up | I |
| `0x70010f8ed8` | queries list at `+0x880` via `f_70018782c8` then looks up | I |
| `0x70010f8f40` | iterates `+0xda0` entries via `f_7001849974` and `f_700184bf70` | I |
| `0x70010f90d8` | returns state 2 and fills local via `f_700076e640` | I |
| `0x70010f9194` | selects 32-bit field at data`+0x25f64` via `f_7000d1e798` | I |
| `0x70010f91d8` | tests flag word at `+0x26584`, looks up via `f_700183aab0` | I |
| `0x70010f9294` | looks up id at data`+0x26198` via `f_700183eafc` | I |
| `0x70010f92f0` | returns low bit of byte at data`+0x26583` | I |
| `0x70010f9318` | looks up id at data`+0x26198` and scans its entries | I |
| `0x70010f93c4` | tests nonzero field `+0xd8` of `f_7000ed2780` result | I |
| `0x70010f9404` | looks up id at data`+0x26198` via `f_700183eafc` | I |
| `0x70010f9460` | looks up id at data`+0x26198` via `f_700183eafc` | I |
| `0x70010f94bc` | extracts bit 57 of 64-bit field at data`+0x2657c` | I |
| `0x70010f94e0` | extracts bit 58 of 64-bit field at data`+0x2657c` | I |
| `0x70010f9504` | returns 32-bit field at data`+0x25e88` | I |
| `0x70010f9524` | extracts bit 55 of 64-bit field at data`+0x2657c` | I |
| `0x70010f9548` | decodes bitfields of `+0x2657c`, defaults to 3 | I |
| `0x70010f95ac` | checks `f_7001824b74`(`0x13`) equals 3, builds value | I |
| `0x70010f96a0` | checks `f_7001824b74`(`0x13`) equals 3, builds value | I |
| `0x70010f9764` | checks `f_7001824b74`(`0x13`) equals 3, then `f_7001853010` | I |
| `0x70010f9828` | checks `f_7001824b74`(`0x13`) equals 3, then `f_700076b958` | I |
| `0x70010f98dc` | checks `f_7001824b74`(`0x13`) equals 3, builds value | I |
| `0x70010f99a0` | looks up id at data`+0x26198` via `f_700183eafc` | I |
| `0x70010f99fc` | tests bit 26 of `+0x26584`, looks up via `f_700183eafc` | I |
| `0x70010f9a70` | looks up id at data`+0x26198` and scans entries | I |
| `0x70010f9b0c` | looks up id at data`+0x26198` and scans entries | I |
| `0x70010f9ba8` | resolves handle at `+0xda0`, tests byte `+0xa2` of result | I |
| `0x70010f9c10` | builds a string with operator new[], `f_700107bcd0`, then frees | C |
| `0x70010f9d00` | allocates `0x800` bytes with operator new[], fills, frees | C |
| `0x70010f9de0` | indexes packed table at `+0x818` by count at `+0x20` | I |
| `0x70010f9e58` | extracts bit 21 of 32-bit field at data`+0x26584` | I |
| `0x70010f9e80` | returns 1 when 32-bit field at `+0x1414` is nonzero | I |
| `0x70010f9ea0` | maps (field-2) through mask `0xf7f` to a table entry | I |
| `0x70010f9ee0` | tests bit 26 of `+0x460` object, then `f_700183e8e0` | I |
| `0x70010f9f54` | resolves entry via `f_700181c83c`, then `f_700184bf70` on `+0x50` | I |
| `0x70010f9fc0` | queries option `0x38` via `f_7000e60090`, stores its low bit | I |
| `0x70010fa000` | allocates `0x800` bytes with operator new[], fills, frees | C |
| `0x70010fa0d8` | returns 0 or 1 from signed field at `+0x25dc8` | I |
| `0x70010fa134` | forwards a 32-bit id to data`+0xbec` container via `f_7000e5fdd0` | I |
| `0x70010fa178` | forwards value and id at `+0x120` to `f_7000e5fe80` | I |
| `0x70010fa1c4` | forwards value and id at `+0x120` to `f_7000e5fe80` | I |
| `0x70010fa210` | forwards value and `+0x6b8` count to `f_7000e5fe30` | I |
| `0x70010fa264` | queries container via `f_7000e5fed0` using `+0x6b8` count | I |
| `0x70010fa2c8` | builds list from `+0x6b8` counts using `f_70001f`... calls | I |
| `0x70010fa57c` | selects 32-bit field at data`+0x25f5c` by low flag | I |
| `0x70010fa5c4` | selects 32-bit field at data`+0x25f5c` by low flag | I |
| `0x70010fa60c` | reads `+0x168` object, returns field 0 when `+0x10c`<=4 | I |
| `0x70010fa654` | reads `+0x168` object, returns field `+0x4` when `+0x10c`<=4 | I |
| `0x70010fa69c` | inverts field at `+0x26584`, filters via `f_7000768334` | I |
| `0x70010fa72c` | inverts field at `+0x26584`, filters via `f_7000768334` | I |
| `0x70010fa7bc` | filters inverted `+0x26584` flags for team id `+0x120` | I |
| `0x70010fa878` | decodes inverted flags at `+0x26584` with `f_7000768334` | I |
| `0x70010fa91c` | builds flag vector via `f_70007682ec` and `f_70007697c4` | I |
| `0x70010faa3c` | builds flag vector via `f_70007682ec` and `f_70007697c4` | I |
| `0x70010fab5c` | returns 32-bit field at data`+0x25dd8` | I |
| `0x70010fab7c` | reads state at `+0x26178` and returns a mapped value | I |
| `0x70010fac30` | counts entries matching key `0x3a` via `f_700185dcb0` | I |
| `0x70010facbc` | maps state at `+0x26218` to enum, default 5 | I |
| `0x70010fada4` | asks `f_7001085b30` whether object at `+0x798` is active | I |
| `0x70010fade0` | switches on type field `+0x20` of object at `+0x798` | I |
| `0x70010faea8` | looks up id at `+0x26198`, returns 0.0 when absent | I |
| `0x70010faf18` | looks up id at `+0x26198`, returns 0.0 when absent | I |
| `0x70010faf88` | looks up id at `+0x26198`, returns 0.0 when absent | I |
| `0x70010faff8` | tests bit 28 of `+0x26584`, then `f_7000767adc` lookup | I |
| `0x70010fb074` | tests bit 28 of `+0x26584`, then `f_7000767adc` lookup | I |
| `0x70010fb0f0` | tests sign bit of `+0x26164`, then `f_700184abb4` | I |
| `0x70010fb1bc` | tests sign bit of `+0x26164`, then `f_700184abb4` | I |
| `0x70010fb288` | looks up id at data`+0x2615c` via `f_700183e8e0` | I |
| `0x70010fb2e4` | looks up id at data`+0x2615c` via `f_700183e8e0` | I |
| `0x70010fb340` | looks up id at `+0x2615c`, returns 0.0 when absent | I |
| `0x70010fb3b0` | looks up id at `+0x2615c`, returns 0.0 when absent | I |
| `0x70010fb420` | looks up id at data`+0x26198` and scans entries | I |
| `0x70010fb4bc` | looks up id at data`+0x26198` via `f_700183eafc` | I |
| `0x70010fb518` | looks up id at data`+0x26198` via `f_700183eafc` | I |
| `0x70010fb574` | looks up id at data`+0x26198` via `f_700183eafc` | I |
| `0x70010fb5d0` | looks up id at data`+0x26198` via `f_700183eafc` | I |
| `0x70010fb62c` | looks up id at `+0x26198`, returns 0.0 when absent | I |
| `0x70010fb69c` | indexes `+0x6b8` table by state at `+0x120` | I |
| `0x70010fb724` | builds list from `+0x6b8` counts using `f_70001f`... calls | I |
| `0x70010fb9d8` | extracts bit 34 of 64-bit field at data`+0x26584` | I |
| `0x70010fb9fc` | returns 1 when field at data`+0x1ae84` equals 4 | I |
| `0x70010fba28` | returns 1 when field at data`+0x1ae84` equals 3 | I |
| `0x70010fba54` | combines counts from `+0x788` and `+0x6b8` via `f_7000ede910` | I |
| `0x70010fbb18` | resolves object via `f_70008e0510`, then `f_70008c9790` | I |
| `0x70010fbbd8` | resolves object via `f_70008e0510`, then `f_70008c9790` | I |
| `0x70010fbc98` | maps id `+0x120` to 1/2, then `f_70008e0510`/`f_70008c9790` | I |
| `0x70010fbd64` | maps id `+0x120` to 1/2, then `f_70008e0510`/`f_70008c9790` | I |
| `0x70010fbe30` | returns byte at `+0x176` of `f_70002803f0` result or 0 | I |
| `0x70010fbe60` | returns 1 when field at data`+0x25f20` equals 2 | I |
| `0x70010fbe8c` | resolves handle via `f_700181cbdc` then decodes with `f_700183aab0` | I |
| `0x70010fbf1c` | returns 32-bit field at data`+0x2622c` | I |
| `0x70010fbf3c` | looks up id at `+0x26198` and walks entries via `f_7001843da0` | I |
| `0x70010fc16c` | maps field at data`+0x25ea0`, value 8 becomes 0 | I |
| `0x70010fc1c0` | queries lists at `+0x880` via `f_70018781a0` and `f_7001877e9c` | I |
| `0x70010fc228` | calls virtual slot `+0xf8` of object at `+0xb40`, stores bit | I |
| `0x70010fc264` | calls `f_7000ede814`(1) after `f_7000ed2780` | I |
| `0x70010fc290` | calls `f_7000ede814`(2) after `f_7000ed2780` | I |
| `0x70010fc2bc` | calls `f_7000ede814`(3) after `f_7000ed2780` | I |
| `0x70010fc2e8` | calls `f_7000ede814`(4) after `f_7000ed2780` | I |
| `0x70010fc314` | calls `f_7000ede814`(5) after `f_7000ed2780` | I |
| `0x70010fc340` | calls `f_7000ede814`(6) after `f_7000ed2780` | I |
| `0x70010fc36c` | compares two floats at `+0x25d3c`/`+0x25d58` against 2.0 | I |
| `0x70010fc44c` | queries option `0x3e` via `f_7000e60090`, stores its low bit | I |
| `0x70010fc488` | queries option `0x3f` via `f_7000e60090`, stores its low bit | I |
| `0x70010fc4c4` | queries option `0x40` via `f_7000e60090`, stores its low bit | I |
| `0x70010fc500` | queries option `0x42` via `f_7000e60090`, stores its low bit | I |
| `0x70010fc53c` | queries option `0x4b` via `f_7000e60090`, stores its low bit | I |
| `0x70010fc578` | tests option `0x4d`, builds value when unset | I |
| `0x70010fc5e4` | queries option `0x58` via `f_7000e60090`, stores its low bit | I |
| `0x70010fc620` | tests option `0x4f`, builds value when unset | I |
| `0x70010fc68c` | tests option `0x6b`, then `f_7000e60150` compared with 4 | I |
| `0x70010fc758` | queries option `0x6d` via `f_7000e60090`, stores its low bit | I |
| `0x70010fc794` | queries option `0x6e` via `f_7000e60090`, stores its low bit | I |
| `0x70010fc7d0` | queries option `0x3a` via `f_7000e60090`, stores its low bit | I |
| `0x70010fc80c` | tests low bit of byte at data`+0x26019`, then queries option | I |
| `0x70010fc8bc` | queries option `0x68` via `f_7000e60090`, stores its low bit | I |
| `0x70010fc8f8` | queries option `0x69` via `f_7000e60090`, stores its low bit | I |
| `0x70010fc934` | queries option `0x57` via `f_7000e60090`, stores its low bit | I |
| `0x70010fc970` | queries option `0x6c` via `f_7000e60090`, stores its low bit | I |
| `0x70010fc9ac` | queries option `0x6f` via `f_7000e60090`, stores its low bit | I |
| `0x70010fc9e8` | queries option `0x70` via `f_7000e60090`, stores its low bit | I |
| `0x70010fca24` | queries option `0x71` with value 3 via `f_7000e600f0` | I |
| `0x70010fca84` | queries option `0x72` with value 5 via `f_7000e600f0` | I |
| `0x70010fcae4` | loads table entry `0x25` via `f_70018659a8` then `f_7001865984` | I |
| `0x70010fcb10` | loads table entry `0x26` via `f_70018659a8` then `f_7001865984` | I |
| `0x70010fcb3c` | loads table entry `0x27` via `f_70018659a8` then `f_7001865984` | I |
| `0x70010fcb68` | loads table entry `0x28` via `f_70018659a8` then `f_7001865984` | I |
| `0x70010fcb94` | sets flag from bytes `+0x75`/`+0x79` of object at `+0xab0` | I |
| `0x70010fcbc0` | property getter id `0x73`; stores low bit of result | I |
| `0x70010fcbfc` | property getter id `0x74`; stores low bit of result | I |
| `0x70010fcc38` | property getter id `0x75`; stores low bit of result | I |
| `0x70010fcc74` | property getter id `0x78`; stores low bit of result | I |
| `0x70010fccb0` | property getter id `0x79`; stores low bit of result | I |
| `0x70010fccec` | property getter id `0x7a`; stores low bit of result | I |
| `0x70010fcd28` | property getter id `0x7b`; stores low bit of result | I |
| `0x70010fcd64` | property getter id `0x7c`; stores low bit of result | I |
| `0x70010fcda0` | tests qword slot `0x1b0a8`; exits null else calls `f_700181a6bc` | I |
| `0x70010fce0c` | tests qword slot `0x1b0a8`; exits null else calls `f_700181a6bc` | I |
| `0x70010fce78` | tests qword slot `0x1b0a8`; exits null else calls `f_700181a6bc` | I |
| `0x70010fcee4` | stores 0, tests slot `0x1b0a8`, calls `f_700183eafc` | I |
| `0x70010fcf4c` | stores 0, tests slot `0x1b0a8`, calls `f_700183eafc` | I |
| `0x70010fcfb8` | stores 0, tests slot `0x1b0a8`, calls `f_700183eafc` | I |
| `0x70010fd020` | stores value 5, then 86-op path through slot `0x1b0a8` | I |
| `0x70010fd198` | tests byte `+0x7a` then slot `0x1b0b0`, sets 1 | I |
| `0x70010fd1d8` | calls `f_7001824b74`(`0x13`); branches when byte equals 6 | I |
| `0x70010fd2a0` | calls `f_7001824b74`(`0x13`); branches when byte equals 6 | I |
| `0x70010fd368` | calls `f_7001824b74`(`0x13`); branch on byte 6, else 34 ops | I |
| `0x70010fd44c` | calls `f_70000a8190` and stores its low bit | I |
| `0x70010fd480` | calls `f_7001087174` on `+0x798` object then `f_70000a8dd0` | I |
| `0x70010fd52c` | tests slot `0x1b0a8` then calls `f_70018450e8` | I |
| `0x70010fd598` | loads slot `0x1b0a8` and forwards to `f_700066c9d0` | I |
| `0x70010fd5e8` | tests bit 28 of qword slot `0x26584` | I |
| `0x70010fd65c` | reads byte `+0x58` of `+0x798` object, calls `f_700185d9b0` | I |
| `0x70010fd6e8` | reads byte `+0x58` of `+0x798` object, calls `f_700185d9b0` | I |
| `0x70010fd774` | checks two `+0x125` flags then calls `f_700066c9d0` | I |
| `0x70010fd858` | tests slot `0x1b078` then calls `f_700181a6bc` | I |
| `0x70010fd8c4` | reads word `+0x20` at `+0x818`, tests below 0xc and bits | I |
| `0x70010fd918` | returns dword slot `0x1b068` or leaves output zero | I |
| `0x70010fd948` | returns dword slot `0x1b070` or leaves output zero | I |
| `0x70010fd978` | compares dword slot `0x1ae84` with 2, stores match | I |
| `0x70010fd9a4` | calls `f_70000a7fb0` then `f_700181c83c`(obj`+0xda0`, 0) | I |
| `0x70010fda18` | calls `f_70000a7fb0` then `f_700181c83c`(obj`+0xda0`, 1) | I |
| `0x70010fda90` | returns `f_7001824b74`(6) result, minus 1 below 3 | I |
| `0x70010fdac0` | reads dword slot `0x2623c` into output | I |
| `0x70010fdae0` | calls `f_7001824b74`(5), stores low byte | I |
| `0x70010fdb0c` | tests bit 28 of qword slot `0x26584` | I |
| `0x70010fdb80` | reads word at `+0x26000`, extracts bit 8 | I |
| `0x70010fdba0` | property getter id `0x7f`; stores low bit of result | I |
| `0x70010fdbdc` | calls `f_7001824b74`(`0x13`), tests byte 4 and slot `0x1b0a8` | I |
| `0x70010fdc58` | reads dword slot `0x261cc` into output | I |
| `0x70010fdc78` | getter id `0x7b` from [`+0x620`]; stores low bit | I |
| `0x70010fdcd0` | property getter id `0x3b`; stores low bit of result | I |
| `0x70010fdd0c` | checks two `+0x125` flags then calls `f_700066c9d0` | I |
| `0x70010fddb4` | checks two `+0x125` flags then calls `f_700066c9d0` | I |
| `0x70010fde5c` | checks two `+0x125` flags then calls `f_700066c9d0` | I |
| `0x70010fdf04` | checks two `+0x125` flags then calls `f_700066c9d0` | I |
| `0x70010fdfac` | checks two `+0x125` flags then calls `f_700066c9d0` | I |
| `0x70010fe054` | extracts bit 36 of qword slot `0x26584` | I |
| `0x70010fe078` | tests bit 37 of slot `0x26584`, stores 0 or 1 | I |
| `0x70010fe0a8` | reads `+0x6a0`, calls `f_700181a81c` and `f_7000e57048` | I |
| `0x70010fe14c` | reads `+0x6a0`, calls `f_700181a81c` and `f_7000e57048` | I |
| `0x70010fe1f0` | reads `+0x6a0`, calls `f_700181a81c` and `f_7000e57048` | I |
| `0x70010fe294` | reads `+0x6a0`, calls `f_700181a81c` and `f_7000e57048` | I |
| `0x70010fe338` | reads `+0x6a0`, calls `f_700181a81c` and `f_7000e57048` | I |
| `0x70010fe3dc` | reads `+0x6a0`, calls `f_700181a81c` and `f_7000e57048` | I |
| `0x70010fe480` | reads `+0x788`, calls `f_700181a81c` and `f_7000e57048` | I |
| `0x70010fe524` | reads `+0x788`, calls `f_700181a81c` and `f_7000e57048` | I |
| `0x70010fe5c8` | reads `+0x788`, calls `f_700181a81c` and `f_7000e57048` | I |
| `0x70010fe66c` | reads `+0x788`, calls `f_700181a81c` and `f_7000e57048` | I |
| `0x70010fe710` | reads dword slot `0x262c0` into output | I |
| `0x70010fe730` | compares dword at `+0x478` with 5 | I |
| `0x70010fe74c` | calls `f_700074bad0`, compares its byte with 4 | I |
| `0x70010fe7b4` | calls `f_700074bad0`, compares its byte with 6 | I |
| `0x70010fe81c` | calls `f_700074bad0`, compares its byte with 8 | I |
| `0x70010fe884` | calls `f_7000d1e798` then `f_700181c83c`, `f_700184abb4` on `+0xda0` | I |
| `0x70010fe9fc` | calls `f_7000d1e798` then `f_700181c83c`, `f_700184abb4` on `+0xda0` | I |
| `0x70010feb74` | calls `f_7000d1e798` then `f_700181c83c`, `f_700184abb4` on `+0xda0` | I |
| `0x70010fecec` | calls `f_7000d1e798` then `f_700181c83c`, `f_700184abb4` on `+0xda0` | I |
| `0x70010fee64` | calls `f_7000d1e798` then `f_700181c83c`, `f_700184abb4` on `+0xda0` | I |
| `0x70010fefdc` | calls `f_7000d1e798` then `f_700181c83c`, `f_700184abb4` on `+0xda0` | I |
| `0x70010ff154` | calls `f_7000d1e798` then `f_700181c83c`, `f_700184abb4` on `+0xda0` | I |
| `0x70010ff2cc` | calls `f_7000d1e798` then `f_700181c83c`, `f_700184abb4` on `+0xda0` | I |
| `0x70010ff444` | calls `f_7000d1e798` then `f_700181c83c`, `f_700184abb4` on `+0xda0` | I |
| `0x70010ff5bc` | calls `f_7000d1e798` then `f_700181c7f8` and `f_7001849974` | I |
| `0x70010ff61c` | calls `f_7000d1e7b8` then `f_700181c7f8` and `f_7001849974` | I |
| `0x70010ff67c` | reads dword slot `0x262e4` into output | I |
| `0x70010ff69c` | calls `f_700076d01c`(2), compares result with 1, reads slot `0x262e4` | I |
| `0x70010ff700` | reads dword slot `0x262bc` into output | I |
| `0x70010ff720` | builds stack query, calls `f_700079f470` and `f_7001843da0` | I |
| `0x70010ff920` | builds stack query, calls `f_700079f470` and `f_700183bb94` | I |
| `0x70010ffb80` | builds stack query, calls `f_700079f470` and `f_70018450e8` | I |
| `0x70010ffd90` | indexes dword table `0x26278` by word at `+0x120` | I |
| `0x70010ffdd4` | reads dword slot `0x26274` into output | I |
| `0x70010ffdf4` | reads dword slot `0x26270` into output | I |
| `0x70010ffe14` | indexes dword table `0x25f6c` by `f_7000d1e7b8` result | I |
| `0x70010ffe54` | calls `f_700181c83c` on `+0x998` with word at `+0x120` | I |
| `0x70010ffed0` | reads dword slot `0x26280` into output | I |
| `0x70010ffef0` | reads slot `0x26589` and keeps bit 0 | I |
| `0x70010fff14` | extracts bit 39 of qword slot `0x26584` | I |
| `0x70010fff38` | tests bit 9 of slot `0x25ffc`, then reads `0x2658c` | I |
| `0x70010fff78` | tests bit 29 of slot `0x2658c`, then 81-op path at `+0x25000` | I |

</details>
<details>
<summary><code>0x7001100000</code> – <code>0x700113ffff</code> · 1,370 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70011000fc` | tests bit 29 of slot `0x2658c`, reads `+0x1a000` | I |
| `0x7001100154` | reads slot `0x26198`, calls `f_700181a6bc` on object `+0xda0` | I |
| `0x7001100384` | calls `f_7000d73bf0` on `+0xf30` object with 5, reads byte `+0x8` | I |
| `0x70011003c8` | calls `f_700076e640`(0,0,&out) then `f_700181a6bc` | I |
| `0x7001100434` | calls `f_700076e640`(1,0,&out) then `f_700181a6bc` | I |
| `0x70011004a0` | calls `f_700076e640`(0,0,&out) then `f_700181a6bc` | I |
| `0x700110050c` | calls `f_700076e640`(1,0,&out) then `f_700181a6bc` | I |
| `0x7001100578` | calls `f_7000d73c40`, clears bit 0 of word `+0x4` | I |
| `0x70011005c8` | calls `f_7000d73bf0` on `+0xf30` object with 5, reads word `+0x20` | I |
| `0x700110060c` | calls `f_7000d73c40`, takes word `+0x4` minus one | I |
| `0x70011006d0` | calls `f_70000aa500` and `f_70000aa3f0`, compares byte 2 | I |
| `0x7001100738` | tests bits 4-5 of slot `0x25ffc` | I |
| `0x7001100760` | tests qword slot `0x1b0a8` then calls `f_700181a6bc` | I |
| `0x70011007cc` | virtual call at vtable`+0x78` on object at `+0x798` | I |
| `0x700110084c` | subtracts two floats at `+0x25de4` when ordered | I |
| `0x7001100888` | property getter id `0x81`; stores result when set | I |
| `0x70011008cc` | getter id `0x82` then `f_7000e60150`, 12 more ops | I |
| `0x7001100938` | property getter id `0x83`; stores result when set | I |
| `0x700110097c` | property getter id `0x84`; stores result when set | I |
| `0x70011009c0` | getter id `0x85` then `f_7000e60150`, 21 more ops | I |
| `0x7001100a4c` | property getter id `0x86`; stores result when set | I |
| `0x7001100a90` | getter id `0x87` then `f_7000e60150`, 21 more ops | I |
| `0x7001100b1c` | getter id `0x88` then `f_7000e60150`, 21 more ops | I |
| `0x7001100ba8` | property getter id `0x89`; stores result when set | I |
| `0x7001100bec` | property getter id `0x8a`; stores result when set | I |
| `0x7001100c30` | property getter id `0x8b`; stores result when set | I |
| `0x7001100c74` | property getter id `0x8c`; stores result when set | I |
| `0x7001100cb8` | property getter id `0x8d`; stores result when set | I |
| `0x7001100cfc` | property getter id `0x8e`; stores result when set | I |
| `0x7001100d40` | property getter id `0x8f`; stores result when set | I |
| `0x7001100d84` | property getter id `0x90`; stores result when set | I |
| `0x7001100dc8` | property getter id `0x91`; stores result when set | I |
| `0x7001100e0c` | property getter id `0x94`; stores result when set | I |
| `0x7001100e50` | property getter id `0x95`; stores result when set | I |
| `0x7001100e94` | property getter id `0x92`; stores result when set | I |
| `0x7001100ed8` | property getter id `0x93`; stores result when set | I |
| `0x7001100f1c` | property getter id `0x96`; stores result when set | I |
| `0x7001100f60` | property getter id `0x97`; stores result when set | I |
| `0x7001100fa4` | reads word `+0x20` of `+0x688` object, compares 3 | I |
| `0x7001101000` | tests slot `0x1b068`, then calls `f_7000205b74` and `f_700181a6bc` | I |
| `0x700110107c` | zeroes stack query struct and calls `f_700079f470` | I |
| `0x70011010f0` | calls `f_700181a6bc` with slot `0x26198`, stores zero | I |
| `0x7001101160` | calls `f_700181c83c` then `f_700185dcb0`(`0x3e`,2,0) | I |
| `0x70011011b0` | calls `f_700181c83c` on `+0x788` then `f_700185dcb0`(`0x3e`,2,0) | I |
| `0x7001101200` | property getter id `0x98`; stores result when set | I |
| `0x7001101244` | property getter id `0x99`; stores result when set | I |
| `0x7001101288` | extracts bit 41 of qword slot `0x26584` | I |
| `0x70011012ac` | property getter id `0x9a`; stores result when set | I |
| `0x70011012f0` | property getter id `0x9b`; stores result when set | I |
| `0x7001101334` | property getter id `0x9c`; stores result when set | I |
| `0x7001101378` | property getter id `0x9d`; stores result when set | I |
| `0x70011013bc` | reads dword slot `0x2659c` into output | I |
| `0x70011013dc` | reads dword slot `0x262e0` into output | I |
| `0x70011013fc` | extracts bit 42 of slot `0x26584` then stores zero | I |
| `0x7001101428` | extracts bit 43 of qword slot `0x26584` | I |
| `0x700110144c` | reads slot `0x26198`, calls `f_700181a6bc` and `f_7001843da0` | I |
| `0x70011016c4` | reads slot `0x26198`, calls `f_700183bb44` and `f_70018450e8` | I |
| `0x700110193c` | reads dword slot `0x262c4` into output | I |
| `0x700110195c` | calls `f_700181c83c` on `+0x998` then `f_70006e2ce0` | I |
| `0x7001101a10` | calls `f_700181c83c` on `+0x998` then `f_70006e3508` | I |
| `0x7001101a88` | calls `f_700181c83c` on `+0x998` then `f_70006e7b4c` | I |
| `0x7001101b00` | calls `f_700181c83c` on `+0x998` then `f_70006e3ae0` | I |
| `0x7001101b78` | property getter id `0x9e`; stores low bit of result | I |
| `0x7001101bb4` | virtual call at vtable`+0xe0` on object at `+0xb40` | I |
| `0x7001101bf8` | reads word `+0xc` at `+0x998`, clears bit 0, calls `f_700185bf60` | I |
| `0x7001101c94` | compares dword slot `0x1ae84` with 6 | I |
| `0x7001101cc0` | compares dword slot `0x1ae84` with 7 | I |
| `0x7001101cec` | compares dword slot `0x1ae84` with 8 | I |
| `0x7001101d18` | returns byte `+0x58` of object at `+0xab0` | I |
| `0x7001101d34` | compares fields at `+0x2657c` and `+0x25ffc`, sets flag | I |
| `0x7001101df8` | calls `f_70000a7360` then `f_7001824b74`(`0x13`) and `f_70008e0510` | I |
| `0x7001101e90` | calls `f_700181a6bc` with slot `0x2615c`, stores zero | I |
| `0x7001101f00` | calls `f_700181a6bc` with slot `0x2615c`, stores result | I |
| `0x7001101f5c` | calls `f_700181a6bc` with slot `0x2615c`, stores zero | I |
| `0x7001101fcc` | calls `f_700181a6bc` with slot `0x2615c`, stores result | I |
| `0x7001102028` | calls `f_700181a6bc` with slot `0x2615c`, stores zero | I |
| `0x7001102098` | calls `f_700181a6bc` with slot `0x2615c`, stores result | I |
| `0x70011020f4` | calls `f_700181a6bc` with slot `0x2615c`, stores zero | I |
| `0x7001102164` | calls `f_700181a6bc` with slot `0x2615c`, stores zero | I |
| `0x70011021d4` | calls `f_700181a6bc` with slot `0x2615c`, stores result | I |
| `0x7001102230` | calls `f_700181a6bc` with slot `0x2615c`, stores result | I |
| `0x700110228c` | calls `f_700181a6bc` with slot `0x2615c`, stores result | I |
| `0x70011022e8` | calls `f_700181a6bc` with slot `0x2615c`, stores result | I |
| `0x7001102344` | calls `f_700181a6bc` with slot `0x2615c`, stores zero | I |
| `0x70011023b4` | calls `f_700181a6bc` with slot `0x2615c`, stores zero | I |
| `0x7001102424` | calls `f_700181a6bc` with slot `0x2615c`, stores zero | I |
| `0x7001102494` | calls `f_700181a6bc` with slot `0x2615c`, stores result | I |
| `0x70011024f0` | calls `f_700181a6bc` with slot `0x2615c`, stores result | I |
| `0x700110254c` | calls `f_7000e57528`(1,...) then 23 more ops | I |
| `0x70011025e0` | calls `f_7000e57528`(3,...) then 24 more ops | I |
| `0x7001102680` | calls `f_7000e57528`(5,...) then 23 more ops | I |
| `0x7001102714` | calls `f_7000e57528`(4,...) then 25 more ops | I |
| `0x70011027ac` | calls `f_7000e57528`(2,...) then 24 more ops | I |
| `0x700110284c` | reads `+0x6a0` word, calls `f_700181a81c` and `f_7000e57048` | I |
| `0x70011029dc` | reads `+0x6a0`, calls `f_700181a81c` and `f_7000e57048`, 97 more | I |
| `0x7001102b8c` | reads `+0x6a0`, calls `f_700181a81c` and `f_7000e57048`, 67 more | I |
| `0x7001102cd8` | reads `+0x6a0`, calls `f_700181a81c` and `f_7000e57048`, 97 more | I |
| `0x7001102e88` | calls `f_700181a6bc` with slot `0x2615c`, stores result | I |
| `0x7001102ee4` | calls `f_700181a6bc`/`f_70018450e8` with slot `0x2615c` | I |
| `0x7001102f68` | calls `f_700181a6bc`/`f_70018450e8` with slot `0x2615c`, 22 more | I |
| `0x7001103004` | calls `f_700181a6bc` with slot `0x2615c`, 12 more ops | I |
| `0x7001103074` | calls `f_700181a6bc`/`f_70018450e8` with slot `0x2615c`, 22 more | I |
| `0x7001103110` | reads `+0x6a0`, calls `f_700181a81c` and `f_7000e57048`, 97 more | I |
| `0x70011032c0` | reads `+0x6a0`, calls `f_700181a81c` and `f_7000e57048`, 98 more | I |
| `0x7001103474` | calls `f_70000a82f0`, stores 1 else `0xfe` | I |
| `0x70011034b8` | extracts bit 47 of qword slot `0x26584` | I |
| `0x70011034dc` | calls `f_7000d7412c` on `+0x798` object, stores low bit | I |
| `0x7001103510` | reads `LD32[blob+0x2615c]`, calls `f_700181a6bc`, then stores 0 | I |
| `0x7001103580` | reads `LD32[blob+0x2615c]`, calls `f_700181a6bc`, then stores 0 | I |
| `0x70011035f0` | reads `LD32[blob+0x2615c]` and stores `f_700181a6bc` result | I |
| `0x700110364c` | reads `LD32[blob+0x2615c]` and stores `f_700181a6bc` result | I |
| `0x70011036a8` | queries singleton `+0x10d88` via `f_7001269c04`, returns float 0.45 | I |
| `0x70011036f4` | returns 1 when `LD32[blob+0x1aff8]` equals 2 | I |
| `0x7001103720` | tests flag `0xa3` through `f_7000e60090`, stores low bit | I |
| `0x7001103764` | calls `f_7000ed2780` and `f_7000ed5528`, guards result plus one | I |
| `0x70011037e0` | returns bit 0 of flag `0x6c` via `f_7000e60090` | I |
| `0x700110381c` | returns bit 49 of `LD64[blob+0x26584]` | I |
| `0x7001103844` | reads `LD32[blob+0x2616c]`, calls `f_700181c83c`, returns 0 | I |
| `0x70011038ec` | reads `LD32[blob+0x2615c]` and stores `f_700181a6bc` result | I |
| `0x700110395c` | reads `LD32[blob+0x26198]` and stores `f_700181a6bc` result | I |
| `0x70011039cc` | reads `LD32[blob+0x2615c]` and stores `f_700181a6bc` result | I |
| `0x7001103a3c` | reads `LD32[blob+0x26198]` and stores `f_700181a6bc` result | I |
| `0x7001103aac` | reads `LD32[blob+0x2615c]` and stores `f_700181a6bc` result | I |
| `0x7001103b1c` | reads `LD32[blob+0x26198]` and stores `f_700181a6bc` result | I |
| `0x7001103b8c` | when `+0x20` of object at ctx`+0x688` is 10, reads `LD64[x0]` | I |
| `0x7001103be8` | maps `LD32[blob+0x26218]` below 3 to state code 5 | I |
| `0x7001103cd0` | maps `LD32[blob+0x26218]` below 4 to state code 5 | I |
| `0x7001103db8` | compares `LD32[blob+0x25d60]` with `LD32[blob+0xc]`, returns code | I |
| `0x7001103e08` | compares `LD32[blob+0x25d64]` with `LD32[blob+0xc]`, returns code | I |
| `0x7001103e58` | compares `LD32[blob+0x25d44]` with `LD32[blob]`, returns 0 or 1 | I |
| `0x7001103ea4` | bounds-checks `LD32[blob+0x25eac]` below 19, returns table entry | I |
| `0x7001103ee0` | bounds-checks `LD32[blob+0x25eb0]` below 19, returns table entry | I |
| `0x7001103f1c` | returns `LD32[blob+0x25e8c]` | I |
| `0x7001103f3c` | returns `LD32[blob+0x25e90]` | I |
| `0x7001103f5c` | halves `LD32[obj+0x20]` by arithmetic shift, calls `f_7000ede910` | I |
| `0x7001104020` | halves `LD32[obj+0x20]` by arithmetic shift, calls `f_7000ede910` | I |
| `0x70011040e4` | tests mask `0x18` of `LD32[blob+0x26008]` | I |
| `0x700110410c` | when `+0x20` of object from ctx`+0x688` is 3, runs 17 ops | I |
| `0x7001104190` | reads `LD32[blob+0x2615c]`, calls `f_700181a6bc` and `f_700183e8e0` | I |
| `0x7001104228` | reads `LD32[blob+0x2615c]`, calls `f_700181a6bc`, stores result | I |
| `0x70011042c8` | queries object`+0x998` via `f_700181cac4`, then calls `f_700183f6e4` | I |
| `0x700110436c` | tests bit 1 of byte blob`+0x25ffd`, indexes adjacent table | I |
| `0x70011043cc` | returns 1 when `LD32[ctx+0xa0]` equals 1 | I |
| `0x70011043ec` | maps `LD32[blob+0x26218]` below 5 to state code 5 | I |
| `0x70011044d4` | queries singleton `+0x10d88`, else returns `LD32[ctx+0xc44]` | I |
| `0x7001104548` | checks pointer `+0x1b078`, then calls `f_700181a6bc` and `f_700183f6e4` | I |
| `0x70011045c0` | checks pointer `+0x1b080`, then calls `f_700181a6bc` and `f_700183f6e4` | I |
| `0x7001104638` | returns bit 8 of `LD32[blob+0x2601c]` | I |
| `0x7001104660` | returns `LD32[blob+0x26284]` | I |
| `0x7001104680` | checks pointer `+0x1b060`, calls `f_7000d1cd98` and `f_700181a6bc` | I |
| `0x70011046fc` | checks pointer `+0x1b060`, calls `f_7000d1cd98` and `f_700181a6bc` | I |
| `0x7001104778` | checks pointer `+0x1b060`, calls `f_7000d1cd98` and `f_700181a6bc` | I |
| `0x70011047f0` | checks pointer `+0x1b060`, calls `f_7000d1cd98` and `f_700181a6bc` | I |
| `0x700110486c` | returns `LD32[blob+0x26240]` | I |
| `0x700110488c` | compares `LD32[blob+0x25d48]` with `LD32[blob]`, returns 0 or 1 | I |
| `0x70011048d8` | halves `LD32[obj+0x20]` by arithmetic shift, calls `f_7000ede910` | I |
| `0x700110499c` | calls `f_7000d4be58` twice with argument 3 on object`+0x6b8` | I |
| `0x7001104ab0` | reads index `+0x26198`, builds list via `f_7001843da0` and `f_700183bb44` | I |
| `0x7001104d14` | if sign bit of `LD32[blob+0x26164]` clear, calls `f_7000d1cd98` | I |
| `0x7001104dc8` | tests pointer `+0x1b080`, returns 1 or 2 | I |
| `0x7001104e18` | returns `LD32[base+0x26290]` plus 1 | I |
| `0x7001104e44` | converts float from `f_70007a9d74` to int | I |
| `0x7001104e78` | looks up id from ctx`+0x6a0`, calls `f_700185dcb0` with `0x45` | I |
| `0x7001104ec8` | reads `LD32[blob+0x2615c]`, calls `f_700181a6bc`, stores result | I |
| `0x7001104f24` | bounds-checks `LD32[base+0x1ae64]` below 9, returns table entry | I |
| `0x7001104f60` | reads index `+0x2615c` then formats through `f_700183e8e0` | I |
| `0x7001105024` | reads index `+0x2615c` then formats through `f_700183e8e0` | I |
| `0x70011050e8` | reads `LD32[blob+0x2615c]`, calls `f_700181a6bc`, stores result | I |
| `0x7001105144` | returns 2 when `LD32[base+0x1ae0c]` is not minus one | I |
| `0x7001105198` | checks object`+0xa98` non-null and two condition fields | I |
| `0x70011051ec` | tests low byte of `f_7001824b74`(0) against 6 | I |
| `0x7001105228` | reads index `+0x26198`, builds entries via `f_7001843da0` and `f_700183bb44` | I |
| `0x70011054a0` | looks up id `+0x120`, then calls `f_70006e2ce0` and `f_70006e3880` | I |
| `0x7001105518` | looks up id `+0x120`, then calls `f_70006e2ce0` and `f_70006e43a0` | I |
| `0x7001105590` | returns `LD32[base+0x1ae88]` when below 9 else minus one | I |
| `0x70011055c0` | returns bit 0 of `LD32[blob+0x2658a]` | I |
| `0x70011055e8` | sets out to 1, looks up `+0x998` id, formats via `f_700183e8e0` | I |
| `0x700110567c` | returns bit 52 of `LD64[blob+0x26584]` | I |
| `0x70011056a0` | tests bit 28 of `LD64[base+0x26584]`, calls `f_7000205b74` | I |
| `0x700110572c` | tests bit 28 of `LD64[base+0x26584]`, calls `f_7000205b74` | I |
| `0x70011057b8` | calls `f_700076e640` on id `+0x120`, then `f_70006e32b8` | I |
| `0x7001105828` | reads pointer `+0x1b0a0`, queries `f_7000e60090`, calls `f_700028f77c` | I |
| `0x70011058b4` | after checking pointer `+0x1b060`, returns `f_7000e60150` result | I |
| `0x7001105934` | after checking pointer `+0x1b068`, returns `f_7000e60150` result | I |
| `0x70011059b4` | after checking pointer `+0x1b070`, returns `f_7000e60150` result | I |
| `0x7001105a34` | calls `f_7000d4be3c`(obj,2) and clamps result minus one to 4 | I |
| `0x7001105a94` | tests bit 53 of `LD64[base+0x26584]`, indexes table | I |
| `0x7001105ae0` | derives code 4 from bits 53 and 16 of `LD64[base+0x26584]` | I |
| `0x7001105b30` | returns bit 53 of `LD64[blob+0x26584]` | I |
| `0x7001105b54` | returns bit 50 of `LD64[blob+0x26584]` | I |
| `0x7001105b78` | reads `LD32[ctx+0x9e0]`, calls `f_700181c7f8` and `f_70006e2f54` | I |
| `0x7001105e38` | returns bit 51 of `LD64[blob+0x26584]` | I |
| `0x7001105e5c` | returns bit 0 of flag `0xbb` via `f_7000e60090` | I |
| `0x7001105e98` | returns bit 0 of flag `0xbc` via `f_7000e60090` | I |
| `0x7001105ed4` | when bit 11 of `LD64[blob+0x26584]` set, calls `f_7001675a0c` | I |
| `0x7001105f38` | calls `f_7000d4be3c`(obj,1) and clamps result minus one to 4 | I |
| `0x7001105f98` | reads id `+0x6a0`, calls `f_700181c83c` then `f_700185dcb0` | I |
| `0x7001106064` | drives `f_70006e2f54` with id `+0x6a0` and field `+0x26164` | I |
| `0x70011061ac` | drives `f_70006e2f54` with id `+0x6a0` and field `+0x26164` | I |
| `0x70011062dc` | drives `f_70006e39a8` with id `+0x6a0` and field `+0x26164` | I |
| `0x7001106424` | when `f_7001824b74`(`0x13`) low byte is 1, runs `f_7001822db0` | I |
| `0x7001106560` | when `f_7001824b74`(`0x13`) low byte is 1, runs `f_7001822db0` | I |
| `0x700110669c` | when `f_7001824b74`(`0x13`) is 1, calls `f_7000d1cd98` then `f_7001822db0` | I |
| `0x70011067b0` | when `f_7001824b74`(`0x13`) is 1, calls `f_7000d1cd98` then `f_7001822db0` | I |
| `0x70011068c4` | when `f_7001824b74`(`0x13`) is 1, calls both card lookups | I |
| `0x7001106a74` | when `f_7001824b74`(`0x13`) is 1, calls both card lookups | I |
| `0x7001106c24` | when `f_7001824b74`(`0x13`) is 1, calls `f_7000d1cd78` then `f_7001822db0` | I |
| `0x7001106d38` | tests bit 46 of `LD64[base+0x2657c]`, calls `f_700028f790` | I |
| `0x7001106e30` | returns bit 0 of `LD32[blob+0x26038]` | I |
| `0x7001106e58` | returns bit 0 of `LD32[blob+0x26054]` | I |
| `0x7001106e80` | returns 1 when `LD64[base+0x1b090]` nonzero | I |
| `0x7001106eac` | returns 1 when `LD64[base+0x1b098]` nonzero | I |
| `0x7001106ef0` | looks up id `+0x120`, then calls `f_70018263f8` and `f_70006e2b10` | I |
| `0x7001106fa8` | defaults to 1; when `f_7001824b74`(`0x13`) is 4 calls `f_70018450e8` | I |
| `0x7001107028` | defaults to 1; when `f_7001824b74`(`0x13`) is 4 calls `f_70018450e8` | I |
| `0x7001107094` | returns `LD8[object+0x145]` from object at ctx`+0x818` | I |
| `0x70011070b8` | returns bit 59 of `LD64[blob+0x2657c]` | I |
| `0x70011070dc` | returns bit 6 of `LD32[blob+0x26018]` | I |
| `0x7001107104` | checks field +8 of object at `+0x1b060` against 2 | I |
| `0x70011071b0` | reads id `+0x6a0`, drives `f_70006e3748` and `f_70006e2f54` | I |
| `0x70011074f8` | reads id `+0x6a0`, drives `f_70006e3748` and `f_70006e2f54` | I |
| `0x7001107844` | returns `LD32[blob+0x261d4]` plus 1 | I |
| `0x7001107868` | looks up `+0x998` id then calls `f_70007703f0` for file names | I |
| `0x7001107bb8` | returns bit 0 of flag `0xb3` via `f_7000e60090` | I |
| `0x7001107bf4` | returns bit 0 of flag `0xb2` via `f_7000e60090` | I |
| `0x7001107c30` | returns `f_7000d4be70` result for object at ctx`+0x6b8` | I |
| `0x7001107c60` | reads id `+0x6a0` then calls `f_700185dcb0` with 5 | I |
| `0x7001107d50` | compares `LD32[blob+0x262cc]` minus 2 with 3, then stores 0 | I |
| `0x7001107d90` | bounds-checks `LD32[blob+0x262cc]` below 6, returns table entry | I |
| `0x7001107dd8` | when flag `0xa5` set, calls `f_7000e60150` | I |
| `0x7001107e34` | switches on `LD32[blob+0x26278]` vs 4, calls `f_70001fcff4` | I |
| `0x7001107fd8` | when pointer `+0x1b080` set, calls `f_7000e57528` | I |
| `0x70011080c8` | looks up `+0x998` id then calls `f_70007703f0` for file names | I |
| `0x7001108414` | after reading pointer `+0x1b080`, calls `f_7000e57048` | I |
| `0x70011085ac` | looks up `+0x998` id then calls `f_70007703f0` for file names | I |
| `0x70011088f8` | looks up `+0x998` id then calls `f_70007703f0` for file names | I |
| `0x7001108c44` | looks up `+0x998` id then calls `f_70007703f0` for file names | I |
| `0x7001108f90` | looks up `+0x998` id then calls `f_70007703f0` for file names | I |
| `0x70011092dc` | looks up `+0x998` id then calls `f_70007703f0` for file names | I |
| `0x7001109628` | looks up `+0x998` id then calls `f_70007703f0` for file names | I |
| `0x7001109974` | looks up `+0x998` id then calls `f_70007703f0` for file names | I |
| `0x7001109cc0` | looks up `+0x998` id then calls `f_70007703f0` for file names | I |
| `0x700110a00c` | looks up `+0x998` id then calls `f_70007703f0` for file names | I |
| `0x700110a358` | returns bit 10 of `LD32[blob+0x25ffc]` | I |
| `0x700110a37c` | reads id `+0x6a0`, calls `f_700181a81c` then `f_7000e57048` | I |
| `0x700110a428` | reads id `+0x788`, calls `f_700181a81c` then `f_7000e57048` | I |
| `0x700110a4d4` | reads id `+0x788`, calls `f_700181a81c` then `f_7000e57048` | I |
| `0x700110a580` | reads id `+0x788`, calls `f_700181a81c` then `f_7000e57048` | I |
| `0x700110a62c` | reads id `+0x788`, calls `f_700181a81c` then `f_7000e57048` | I |
| `0x700110a6d8` | reads id `+0x788`, calls `f_700181a81c` then `f_7000e57048` | I |
| `0x700110a784` | reads id `+0x788`, calls `f_700181a81c` then `f_7000e57048` | I |
| `0x700110a830` | returns bit 0 of flag `0xa4` via `f_7000e60090` | I |
| `0x700110a86c` | when bit 46 of `LD64[blob+0x2657c]` set, stores computed value | I |
| `0x700110a8f4` | reads `LD32[blob+0x25eb8]` and `LD16[base+0x1acb8]`, stores 0 | I |
| `0x700110a96c` | bounds-checks `LD32[blob+0x25eb8]` below 19, reads LD16 table entry | I |
| `0x700110a9ac` | reads `LD32[blob+0x2627c]` when bit 5 of `+0x26018` set | I |
| `0x700110a9f0` | reads id `+0x6a0`, calls `f_700181c7f8` then `f_70006e4810` | I |
| `0x700110aa88` | reads id `+0x6a0`, calls `f_70006e4a40` and `f_70006e4810` | I |
| `0x700110ab74` | reads id `+0x6a0`, calls `f_700181c7f8` then `f_70006e4810` | I |
| `0x700110ac0c` | reads `LD32[ctx+0x9e0]`, calls `f_700181c7f8` then `f_70006e4a40` | I |
| `0x700110acec` | reads id `+0x6a0`, calls `f_700181c7f8` then `f_70006e4810` | I |
| `0x700110ad84` | reads id `+0x6a0`, calls `f_70006e4a40` and `f_70006e4810` | I |
| `0x700110ae70` | reads id `+0x6a0`, calls `f_700181c7f8` then `f_70006e4810` | I |
| `0x700110af08` | reads id `+0x6a0`, calls `f_70006e4a40` and `f_70006e4810` | I |
| `0x700110aff4` | reads id `+0x6a0`, calls `f_700181c7f8` then `f_70006e4810` | I |
| `0x700110b08c` | reads id `+0x6a0`, calls `f_70006e4a40` and `f_70006e4810` | I |
| `0x700110b178` | reads id `+0x6a0`, calls `f_700181c7f8` then `f_70006e4810` | I |
| `0x700110b210` | reads `LD32[ctx+0x9e0]`, calls `f_700181c7f8` then `f_70006e4a40` | I |
| `0x700110b2f0` | reads id `+0x6a0`, calls `f_700181c7f8` then `f_70006e4810` | I |
| `0x700110b388` | reads `LD32[ctx+0x9e0]`, calls `f_700181c7f8` then `f_70006e4a40` | I |
| `0x700110b468` | reads id `+0x6a0`, calls `f_700181c7f8` and `f_70006e4a40` | I |
| `0x700110b500` | reads id `+0x6a0`, calls `f_700181c7f8` and `f_70006e4a40` | I |
| `0x700110b598` | reads id `+0x6a0`, calls `f_700181c7f8` and `f_70006e4a40` | I |
| `0x700110b630` | reads id `+0x6a0`, calls `f_700181c7f8` and `f_70006e4a40` | I |
| `0x700110b6c8` | reads id `+0x6a0`, calls `f_700181c7f8` and `f_70006e4a40` | I |
| `0x700110b760` | reads id `+0x6a0`, calls `f_700181c7f8` and `f_70006e4a40` | I |
| `0x700110b7f8` | reads id `+0x6a0`, calls `f_700181c7f8` and `f_70006e4a40` | I |
| `0x700110b890` | reads `LD32[ctx+0x9e0]`, drives `f_70006e3748` and `f_70006e2f54` | I |
| `0x700110bb98` | when flag `0xad` set, calls `f_7000e60150` | I |
| `0x700110bc24` | returns bit 0 of flag `0xac` via `f_7000e60090` | I |
| `0x700110bc60` | when flag `0xa6` set, computes value and stores it | I |
| `0x700110bcc4` | when flag `0xa7` set, runs 35 ops and stores result | I |
| `0x700110bd88` | returns bit 0 of flag `0xb1` via `f_7000e60090` | I |
| `0x700110bdc4` | returns bit 0 of flag `0xb0` via `f_7000e60090` | I |
| `0x700110be00` | returns bit 0 of flag `0xaf` via `f_7000e60090` | I |
| `0x700110be3c` | returns bit 0 of flag `0xae` via `f_7000e60090` | I |
| `0x700110be78` | tests mask `0x124` of `LD64[blob+0x26584]` equal to `0x100` | I |
| `0x700110bea8` | when pointer `+0x1b060` set, calls `f_7000d1e798` and `f_700184aecc` | I |
| `0x700110bf20` | when bit 11 of `LD64[blob+0x26584]` set, calls `f_7001675a0c` | I |
| `0x700110bf84` | calls `f_7000207d40`; when false, `f_7000d1ed64` on `+0x728` object | I |
| `0x700110bfd8` | when `f_70000a7f00` true and mode below 4, calls `f_70007464c8` | I |
| `0x700110c020` | reads a float pair from `f_7001822a34` and calls atan2f | C |
| `0x700110c0b0` | looks up id `+0x120`, then calls `f_70006e2ce0` and `f_70006e3d40` | I |
| `0x700110c128` | calls `f_7000e57528` with flag 0xa and unpacks result | I |
| `0x700110c1bc` | when bit 5 of `LD8[blob+0x25ffc]` set, calls `f_7000d20e18` | I |
| `0x700110c224` | tests mask `0x30` of `LD8[blob+0x25ffc]` and converts to int | I |
| `0x700110c28c` | compares pointers at `+0x1b068` and `+0x1b048` for equality | I |
| `0x700110c2d0` | when bit 28 of `LD64[base+0x26584]` set, calls `f_7000205b74` | I |
| `0x700110c35c` | reads `LD32[base+0x1ae88]`, tests plus one, calls `f_700183f6e4` | I |
| `0x700110c3d8` | looks up id `+0x120`, reads `+0x26160`, formats via `f_700183e8e0` | I |
| `0x700110c49c` | looks up id `+0x120`, reads `+0x26160`, formats via `f_700183e8e0` | I |
| `0x700110c560` | looks up id `+0x120`, reads `+0x26160`, calls `f_700184ae7c` | I |
| `0x700110c5d8` | returns 1 when `LD32[blob+0x26288]` is above 0 | I |
| `0x700110c624` | looks up `+0x998` id, then calls `f_70006e2ce0` and `f_70006e7900` | I |
| `0x700110c69c` | when bit 5 of byte `+0x26018` clear, compares `+0x2657c` with 2 | I |
| `0x700110c6e8` | when bit 6 of byte `+0x26018` clear, compares `+0x2657c` with 2 | I |
| `0x700110c730` | converts id `+0x120` to bool, calls `f_700180ef20` and `f_700180f528` | I |
| `0x700110c8a4` | reads dword at `+0x120`, converts to 0/1, calls `f_700181c83c` | I |
| `0x700110ca18` | tests `+0x120` flag, forwards 0/1 to `f_700181c83c` with object `+0xda0` | I |
| `0x700110cba8` | duplicate of `+0x120` flag test forwarding 0/1 to `f_700181c83c` | I |
| `0x700110cd38` | calls `f_7001824b74`(`0x13`), forwards `+0x120` flag to `f_700181c83c` | I |
| `0x700110ce28` | calls `f_7001824b74`(`0x13`) then `f_700066c9d0`, tests `+0x120` flag | I |
| `0x700110cf44` | calls `f_7001824b74`(`0x13`), forwards `+0x120` flag to `f_700181c83c` | I |
| `0x700110d034` | writes result field at +0, builds `0x2615c` key, calls `f_7000e57048` | I |
| `0x700110d1e4` | looks up key 0xa in container `+0x620` with stack result | I |
| `0x700110d28c` | reads dword at `+0x20` of `+0x688` object, branches when not 2 | I |
| `0x700110d344` | tests bit 28 of global qword at `+0x26584`, calls `f_700183eafc` | I |
| `0x700110d3b8` | tests bit 28 of global qword at `+0x26584`, calls `f_700183eafc` | I |
| `0x700110d430` | calls `f_700181c83c` on object `+0xda0` with index 0 | I |
| `0x700110d528` | calls `f_700181c83c` on object `+0xda0` with index 1 | I |
| `0x700110d5d8` | reads qword at global`+0x26584`, then calls `f_700076e640` | I |
| `0x700110d698` | reads qword at global`+0x26584`, then calls `f_700076e640` | I |
| `0x700110d758` | reads qword at global`+0x26584`, then calls `f_700076e640` | I |
| `0x700110d7dc` | reads qword at global`+0x26584`, then calls `f_700076e640` | I |
| `0x700110d864` | reads qword at global`+0x26584`, then calls `f_700076e640` | I |
| `0x700110d8ec` | keyed lookup at `+0x998` by `+0x120`, tests `f_700185d9b0` result | I |
| `0x700110d974` | keyed lookup at `+0x998` by `+0x120`, stores 0 | I |
| `0x700110d9dc` | reads dword at global`+0x26198` via `+0x620`, calls `f_700183aab0` | I |
| `0x700110da88` | tests bit 26 of global qword at `+0x26584`, calls `f_700183e8e0` | I |
| `0x700110dafc` | tests bit 26 of global qword at `+0x26584`, calls `f_700183e8e0` | I |
| `0x700110db70` | reads 3-bit field at global`+0x2657c`, returns it as 0/1 | I |
| `0x700110dbb0` | virtual call slot `+0x80` with argument 3 via `+0x798` | I |
| `0x700110dc10` | virtual call slot `+0x80` with argument 3 via `+0x798` | I |
| `0x700110dc70` | virtual call slot `+0x80` with argument 3 via `+0x798` | I |
| `0x700110dcd0` | when dword `+0x588` equals 2, virtual call slot `+0x80` with 5 | I |
| `0x700110dd4c` | branches on dword `+0x20` equal 4, virtual slot `+0x78` | I |
| `0x700110ddfc` | reads byte at `+0x28` of object at `+0xaa8` | I |
| `0x700110de2c` | null-checks pointer at `+0x1b0a8` via `+0x620`, calls `f_700183e8e0` | I |
| `0x700110df70` | large routine on pointer at `+0x1b0a8`, calls `f_700079f470` | I |
| `0x700110e318` | if pointer at `+0x1b0a8` non-null, calls `f_70006b56c0` | I |
| `0x700110e3ac` | if pointer at `+0x1b0a8` non-null, calls `f_70006b56c0` | I |
| `0x700110e440` | if pointer at `+0x1b0a8` non-null, calls `f_70006b56c0` | I |
| `0x700110e4d4` | if pointer at `+0x1b0a8` non-null, calls `f_70006b56c0` | I |
| `0x700110e568` | if pointer at `+0x1b0a8` non-null, calls `f_70006b56c0` | I |
| `0x700110e5fc` | checks pointer at `+0x1b0a8`, calls `f_70006b56c0` then zeroes result | I |
| `0x700110e700` | fetches pointer at `+0x1b0b0`, calls `f_7000205b74` | I |
| `0x700110e884` | reads pointer at `+0x1b0b0`, calls `f_700028f77c` and `f_7000205b74` | I |
| `0x700110e9d4` | gates on `f_7001824b74`(`0x13`) byte equal 4, calls `f_7000e57d70` | I |
| `0x700110ea48` | if `+0x1b0a8` pointer set, calls `f_7000d1cd98` | I |
| `0x700110eac8` | checks `+0x1b0a8` pointer, calls `f_700184b3a0` with id from `f_7000d1cd78` | I |
| `0x700110ebe8` | returns 0 unless pointer at `+0x1b0a8` is set | I |
| `0x700110ec5c` | if `+0x1b0a8` pointer set, calls `f_7001877f1c` | I |
| `0x700110ece0` | if `+0x1b0a8` pointer set, calls `f_7000ed2780` | I |
| `0x700110ed90` | gated on `f_7001824b74`(`0x13`)==4, calls `f_700043b308` and `f_7000453408` | I |
| `0x700110ee6c` | reads dword at global`+0x26584`, calls `f_700076d884` | I |
| `0x700110ef00` | reads dword at global`+0x26584`, converts via `f_700183aa1c` | I |
| `0x700110ef84` | zero-fills stack record then calls `f_700079f470` | I |
| `0x700110f010` | reads dword at global`+0x26584`, converts via `f_700183aa1c` | I |
| `0x700110f0a0` | gated on `f_7001824b74`(`0x13`)==4, computes via `f_7001824f80` | I |
| `0x700110f1d4` | null-checks `+0x1b0a8`, then calls `f_7000446d68` | I |
| `0x700110f234` | null-checks `+0x1b0a8`, then calls `f_7000446d68` | I |
| `0x700110f294` | null-checks `+0x1b0a8`, then calls `f_7000446d68` | I |
| `0x700110f2f4` | queries `+0x1b0a8` then calls `f_700184cc20` with id | I |
| `0x700110f38c` | calls `f_7001824b74`(1) then `f_7000767774`, stores result | I |
| `0x700110f3b8` | calls `f_7001824b74`(1) then `f_70007676e4`, stores result | I |
| `0x700110f3e4` | reads id `+0x120` and `+0x1b0a8` entry, calls `f_7000205b74` | I |
| `0x700110f614` | queries flag `0xb8` of container `+0x10`, stores low bit | I |
| `0x700110f650` | queries flag `0xb9` of container `+0x10`, stores low bit | I |
| `0x700110f68c` | queries flag `0xba` of container `+0x10`, stores low bit | I |
| `0x700110f6c8` | reads dword at global`+0x26584`, converts via `f_700183aa1c` | I |
| `0x700110f74c` | reads dword at global`+0x26584`, converts via `f_700183aa1c` | I |
| `0x700110f7d0` | reads dword at global`+0x26584`, converts via `f_700183aa1c` | I |
| `0x700110f854` | reads dword at global`+0x26584`, converts via `f_700183aa1c` | I |
| `0x700110f8d8` | reads dword at global`+0x26584`, calls `f_700076d8cc` | I |
| `0x700110f96c` | inverts dword at `+0x26584`, tests mask bits, calls `f_7000205b74` | I |
| `0x700110fa18` | queries `+0x1b0a8` then `f_70006b56c0`, else stores `0xfe` | I |
| `0x700110fab8` | returns bit 0 of dword at global`+0x2658b` | I |
| `0x700110fadc` | keys on dword at `+0x26198`, calls `f_7001843da0` and `f_700183bb44` | I |
| `0x700110fd54` | checks byte `+0x58` then calls `f_70010924b4` with 9 | I |
| `0x700110fdb4` | calls `f_7001877f1c` at `+0x880` then `f_700181cbdc` at `+0x998` | I |
| `0x700110fe1c` | clears element 6 of container `+0x620`, returns 0 | I |
| `0x700110fe50` | clears element 8 of container `+0x620`, returns 0 | I |
| `0x700110fe84` | clears element 4 of container `+0x620`, returns 0 | I |
| `0x700110feb8` | clears element 2 of container `+0x620`, returns 0 | I |
| `0x700110feec` | finds object by id 1 and `+0x120`, reads floats `+0x190`/`+0x198` | I |
| `0x700110ff60` | calls `f_7000d47544` on object at `+0x6b8`, returns low bit | I |
| `0x700110ff94` | returns bit 60 of global qword at `+0x26584` | I |
| `0x700110ffb8` | returns 1 when `f_7001824b74`(`0x13`) byte equals 7 | I |
| `0x700110ffec` | picks id `0x37`/`0x38` from `+0x120` flag, calls `f_7001824b74` | I |
| `0x7001110050` | large switch on `f_7001824b74`(`0x13`)==3, calls `f_7001853010` | I |
| `0x70011103dc` | keyed lookup at `+0x998` by `+0x120`, sets result 0 | I |
| `0x7001110444` | keyed lookup at `+0x998` by `+0x120`, sets result 0 | I |
| `0x70011104ac` | on `f_7001824b74`(`0x13`)==1 branch, calls `f_7001822db0` | I |
| `0x70011105a0` | on `f_7001824b74`(`0x13`)==1 branch, calls `f_7001822db0` | I |
| `0x7001110694` | returns dword at global`+0x26248` | I |
| `0x70011106b4` | passes id `+0x120` and dword at `+0x26168` to `f_700184abb4` | I |
| `0x7001110778` | passes id `+0x120` and dword at `+0x26168` to `f_700184abb4` | I |
| `0x700111083c` | passes id `+0x120` and dword at `+0x26168` to `f_700184abb4` | I |
| `0x7001110900` | passes id `+0x120` and dword at `+0x26168` to `f_700184abb4` | I |
| `0x70011109c4` | passes id `+0x120` and dword at `+0x26168` to `f_700184abb4` | I |
| `0x7001110a88` | passes id `+0x120` and dword at `+0x26168` to `f_700184abb4` | I |
| `0x7001110b4c` | same `+0x26168` id path with extra float locals, calls `f_700184abb4` | I |
| `0x7001110cb4` | passes id `+0x120` and dword at `+0x26168` to `f_700184abb4` | I |
| `0x7001110d78` | reads dword at `+0x6a0`, calls `f_7001822a34` then `f_7001822f50` | I |
| `0x7001110ef0` | reads dword at `+0x6a0`, calls `f_7001822a34` then `f_7001822f50` | I |
| `0x7001111068` | reads dword at `+0x6a0`, calls `f_7001822a34` then `f_7001822f50` | I |
| `0x70011111e0` | reads dword at `+0x6a0`, calls `f_7001822a34` then `f_7001822f50` | I |
| `0x7001111358` | reads dword at global`+0x2615c`, calls `f_700183aab0` | I |
| `0x7001111404` | reads qword at global`+0x26584`, calls `f_700065c824` | I |
| `0x7001111478` | resolves object at `+0xda0` by id at `+0x2615c` | I |
| `0x70011114e0` | reads dword at global`+0x26584`, calls `f_700076d884` | I |
| `0x7001111574` | reads dword at global`+0x26584`, converts via `f_700183aa1c` | I |
| `0x70011115f8` | reads dword at global`+0x26584`, converts via `f_700183aa1c` | I |
| `0x700111167c` | reads dword at global`+0x26584`, converts via `f_700183aa1c` | I |
| `0x7001111700` | null-checks `+0x620` then reads dword at `+0x26584`, calls `f_700184aca0` | I |
| `0x70011117cc` | resolves object `+0xda0` by id at `+0x2615c`, returns result | I |
| `0x7001111830` | resolves object `+0xda0` by id at `+0x2615c`, returns result | I |
| `0x7001111894` | resolves by id at `+0x2615c` and stores float 0 | I |
| `0x700111190c` | resolves object `+0xda0` by id at `+0x2615c`, returns result | I |
| `0x7001111970` | resolves object `+0xda0` by id at `+0x2615c`, returns result | I |
| `0x70011119d4` | tests masked inverted dword at `+0x26584`, calls `f_700183e8e0` | I |
| `0x7001111a50` | tests masked inverted dword at `+0x26584`, calls `f_700183e8e0` | I |
| `0x7001111ad0` | tests masked inverted dword at `+0x26584`, calls `f_700183e8e0` | I |
| `0x7001111b50` | calls `f_7000e602c0` with selector 2 and key from `+0x120` | I |
| `0x7001111bac` | calls `f_7000e602c0` with selector 3 and key from `+0x120` | I |
| `0x7001111c08` | calls `f_7000e602c0` with selector 5 and key from `+0x120` | I |
| `0x7001111c64` | calls `f_7000e602c0` with selector 4 and key from `+0x120` | I |
| `0x7001111cc0` | calls `f_7000e602c0` with selector 6 and key from `+0x120` | I |
| `0x7001111d1c` | calls `f_7000e602c0` with selector 7 and key from `+0x120` | I |
| `0x7001111d78` | calls `f_7000e602c0` with selector 8 and key from `+0x120` | I |
| `0x7001111dd4` | calls `f_7000e602c0` with selector 0 and key from `+0x120` | I |
| `0x7001111e30` | calls `f_7000e602c0` with selector 1 and key from `+0x120` | I |
| `0x7001111e8c` | reads dword at global`+0x26584`, converts via `f_700183aa1c` | I |
| `0x7001111f10` | passes id `+0x120` and dword at `+0x26168` to `f_700184abb4` | I |
| `0x7001111fd4` | virtual call slot `+0x1a0` on object at `+0xb40`, stores result | I |
| `0x700111200c` | resolves via `+0xda0` with id at `+0x6a0`, calls `f_700184ae7c` | I |
| `0x70011120b0` | clamps dword at `+0x25f14` to `0x12` then indexes table | I |
| `0x70011120ec` | reads dword pair at `+0x25f0c`, returns 4 when first is zero | I |
| `0x700111212c` | compares floats at `+0x25f0c` and `+0x0`, returns index plus 1 | I |
| `0x700111217c` | compares floats at `+0x25f10` and `+0xc`, returns 0 or 2 | I |
| `0x70011121d0` | reads pointer at `+0x1b078` via `+0x620`, calls `f_7000e602c0` | I |
| `0x700111228c` | reads pointer at `+0x1b080` via `+0x620`, calls `f_7000e602c0` | I |
| `0x7001112348` | reads pointer at `+0x1b088` via `+0x620`, calls `f_7000e602c0` | I |
| `0x7001112404` | tests `+0x120` flag with `f_7001824b74`(`0x13`), calls `f_700184aca0` | I |
| `0x70011124fc` | null-checks `+0x620` then reads pointer at `+0x1b060`, calls `f_700184aca0` | I |
| `0x70011125ac` | null-checks `+0x620` then reads pointer at `+0x1b060`, converts result | I |
| `0x7001112684` | returns dword at `+0x262dc` when no more than 3, else -1 | I |
| `0x70011126b4` | returns bit 61 of global qword at `+0x26584` | I |
| `0x70011126d8` | returns dword at global`+0x261d0` | I |
| `0x70011126f8` | calls `f_7000e602c0` with selector `0x1f` and key from `+0x120` | I |
| `0x7001112754` | calls `f_7000e602c0` with selector `0x20` and key from `+0x120` | I |
| `0x70011127b8` | passes id `+0x120` and qword at `+0x1ae68` to `f_700184aca0` | I |
| `0x700111285c` | resolves object `+0xda0` by id at `+0x2615c` | I |
| `0x70011128cc` | resolves object `+0xda0` by id at `+0x26198` | I |
| `0x700111293c` | returns dword at global`+0x2621c` | I |
| `0x700111295c` | gets singleton then looks up entry `0x24` via `f_7000dd87c4` | I |
| `0x70011129a4` | gets singleton then looks up entry `0x20` via `f_7000dd87c4` | I |
| `0x70011129ec` | increments dword at `+0x1adec`, calls `f_7000205b74` | I |
| `0x7001112a4c` | when `+0x6b8` fields `+0x10`/`+0x14` are zero, builds via `f_70001f` helpers | I |
| `0x7001112d00` | calls `f_70000a8e40` and stores its low bit | I |
| `0x7001112d28` | maps dword at `+0x1aeb0` minus 1 through table at `+0x5d8` | I |
| `0x7001112d68` | returns dword at `+0x1aeac` when no more than `0x1e`, else -1 | I |
| `0x7001112d98` | tests inverted dword at `+0x26584` against mask `0x120` | I |
| `0x7001112dec` | branches on dword at `+0x20` equal 6 through `+0x688` | I |
| `0x7001112e98` | reads qword at `+0x26584` with float locals, calls `f_700076d884` | I |
| `0x7001112f6c` | reads qword at `+0x26584` with float locals, calls `f_700076d884` | I |
| `0x7001113040` | converts byte at `+0x1b001` from `0xff`, returns count plus 1 | I |
| `0x70011130d0` | converts byte at `+0x1afff` from `0xff`, returns count plus 1 | I |
| `0x7001113160` | converts byte at `+0x1b000` from `0xff`, returns count plus 1 | I |
| `0x70011131ec` | converts byte at `+0x1affd` from `0xff`, returns count plus 1 | I |
| `0x700111327c` | converts byte at `+0x1affe` from `0xff`, returns count plus 1 | I |
| `0x700111330c` | converts byte at `+0x1b002` from `0xff`, returns count plus 1 | I |
| `0x700111339c` | converts byte at `+0x1b003` from `0xff`, returns count plus 1 | I |
| `0x700111342c` | converts byte at `+0x1affc` from `0xff`, returns count plus 1 | I |
| `0x70011134bc` | when bit 3 of `+0x26584` set, converts float at `+0x1a000` to int | I |
| `0x70011134f8` | maps dword at `+0x1ae8c` minus `0x1f` through a table | I |
| `0x7001113544` | converts dword at global`+0x25dec` to float | I |
| `0x7001113564` | gated on `f_7001824b74`(`0x13`)==4, then queries `+0x1b0a8` | I |
| `0x70011135d0` | on `f_7001824b74`(`0x13`)==4 calls `f_700040fa04` | I |
| `0x7001113628` | reads pointer at `+0x1b0a8`, filters via `f_70006e2f54` and `f_70006e3ee4` | I |
| `0x7001113980` | reads pointer at `+0x1b0a8`, filters via `f_70006e39a8` variant | I |
| `0x7001113cd8` | iterates pointer at `+0x1b0a8`, tests byte from `f_70006e3ee4` | I |
| `0x7001113ff4` | on `f_7001824b74`(`0x13`)==4 converts entry via `f_700183f6e4` | I |
| `0x70011140b8` | queries `+0x1b0a8` then calls `f_70006e7b4c` and `f_70006e3d40` | I |
| `0x70011142e0` | queries `+0x1b0a8` then calls `f_70006e7b4c` | I |
| `0x7001114508` | queries `+0x1b0a8` then calls `f_70006e43a0` | I |
| `0x7001114730` | queries `+0x1b0a8` then calls `f_70006e3880` | I |
| `0x7001114958` | queries pointer at `+0x1b0b0`, calls `f_7000764580` | I |
| `0x7001114a1c` | on `f_7001824b74`(`0x13`)==4 calls `f_700043b308` | I |
| `0x7001114a68` | maps dword at `+0x261f8` through table when no more than `0x49` | I |
| `0x7001114aa4` | returns 1 when `f_70000aaea0` reports true | I |
| `0x7001114ad4` | returns bit 63 of global qword at `+0x26584` | I |
| `0x7001114af8` | queries `+0x1b0a8` pointer, calls `f_7000205b74` | I |
| `0x7001114ba0` | queries `+0x1b0a8`, converts via `f_700183e8e0` | I |
| `0x7001114c30` | queries `+0x1b0a8`, converts via `f_700183e8e0` | I |
| `0x7001114cc0` | queries `+0x1b0a8`, calls `f_70006e1d48` | I |
| `0x7001114d9c` | iterates entries behind `+0x1b0a8`, calls `f_70006e413c` | I |
| `0x7001115118` | on `f_7001824b74`(`0x13`)==4 calls `f_7000458cbc` | I |
| `0x700111517c` | lookup at `+0x998` index 0, reads dword `+0xc`, calls `f_700185bc80` | I |
| `0x7001115228` | queries `+0x1b0a8`, calls `f_700040fa04` | I |
| `0x70011152b8` | tests float at object`+0x1ae84` then takes its square root | I |
| `0x7001115320` | returns bit 0 of dword at global`+0x2658c` | I |
| `0x7001115344` | calls `f_7000d81dd8`, returns byte at `+0x22` | I |
| `0x700111536c` | reads byte at `+0x1f8` of object at `+0x818` | I |
| `0x7001115384` | queries `+0x1b0a8` then calls `f_700183eafc` | I |
| `0x7001115414` | queries `+0x1b0a8` then calls `f_700183eafc` | I |
| `0x70011154a4` | calls `f_70002059d0`(`0xff`), gates on byte 8, calls `f_700184abb4` | I |
| `0x70011155a0` | early-exits on bit 31 of `+0x216160`, else calls UI helpers | I |
| `0x7001115688` | returns bit 2 of global dword at `+0x21658c` | I |
| `0x70011156b0` | returns 1 when pointers `+0x1b0a8` or `+0x1b008` set | I |
| `0x70011156e0` | returns 1 when dword at `+0x215ed4` is 11..19 | I |
| `0x7001115710` | returns 1 when dword at `+0x215ed8` is 11..19 | I |
| `0x7001115740` | returns 1 when dword at `+0x215edc` is 11..19 | I |
| `0x7001115788` | returns 1 when field at `+0x478` equals 17 | I |
| `0x70011157a4` | returns 1 when field at `+0x478` equals 18 | I |
| `0x70011157c0` | reads byte at `+0x204` of object at `+0x818` | I |
| `0x70011157d8` | virtual call slot `+0x80` with 5 on `+0x798` object | I |
| `0x700111589c` | returns bit 4 of global dword at `+0x21658c` | I |
| `0x70011158c0` | queries `f_7001824b74`(0), then `0x18` when equal 8 | I |
| `0x7001115914` | calls `f_70010871b0` on `+0x798`, reads `+0x2161f0` | I |
| `0x7001115970` | returns field `+0x200` minus 1, or -1 when 10+ | I |
| `0x7001115994` | indexes `+0xda0` object by dword from `+0x21615c` | I |
| `0x7001115a68` | returns 1 when field at `+0x478` equals 19 | I |
| `0x7001115a84` | dispatches on `+0x20` of `+0x688` object, bit tests | I |
| `0x7001115be0` | queries `f_7001824b74`(`0x13`), then `f_70007679b4`,`f_7000766b50` | I |
| `0x7001115c7c` | queries `f_7001824b74`(`0x13`), then `f_70007679b4`,`f_7000766b50` | I |
| `0x7001115d18` | queries `f_7001824b74`(`0x13`), then `f_70007679b4`,`f_7000766b50` | I |
| `0x7001115db4` | queries `f_7001824b74`(`0x13`), then `f_70007679b4`,`f_7000766b50` | I |
| `0x7001115e50` | queries `f_7001824b74`(`0x13`), then `f_70007679b4`,`f_7000766b50` | I |
| `0x7001115eec` | queries `f_7001824b74`(`0x13`), then `f_70007679b4`,`f_7000766b50` | I |
| `0x7001115f88` | queries `f_7001824b74`(`0x13`), then `f_70007679b4`,`f_7000766b50` | I |
| `0x7001116024` | indexes `+0x998` by `+0x120`, applies `f_70006eda20` to `+0xc` | I |
| `0x7001116060` | indexes `+0x998` by `+0x120`, applies `f_7000edf20` to `+0xc` | I |
| `0x700111609c` | indexes `+0x998` by `+0x120`, applies `f_70006edb40` to `+0xc` | I |
| `0x70011160d8` | indexes `+0x998` by `+0x120`, applies `f_70006ee080` to `+0xc` | I |
| `0x7001116114` | queries `f_7001824b74`(1) then calls `f_70006eddc0` | I |
| `0x7001116140` | queries `f_7001824b74`(2) then calls `f_70006eddc0` | I |
| `0x700111616c` | maps bits 5,6 at `+0x2658c` to a state, default `0x14` | I |
| `0x700111623c` | returns dword at `+0x215dd0` | I |
| `0x700111625c` | picks `f_7001824b74`(1 or 2) by `+0x120` test | I |
| `0x7001116300` | picks `f_7001824b74`(1 or 2) after `f_7000d1cd78` | I |
| `0x70011163a4` | indexes `+0xda0` by `+0x21615c`, calls `f_700181a7e8` | I |
| `0x70011164a4` | clamps dword at `+0x1ae94` to 9 | I |
| `0x70011164d8` | indexes `+0x998` by `+0x120`, element`+0x50` to `f_700184bf70` | I |
| `0x7001116540` | indexes `+0x998` by `+0x120`, element`+0x50` to `f_700184bf70` | I |
| `0x70011165a8` | queries `f_7000205b74`(3), reads `+0x30` of result | I |
| `0x70011165fc` | queries `f_7000205b74`(5), reads `+0x30` of result | I |
| `0x7001116650` | queries `f_7000205b74`(4), reads `+0x30` of result | I |
| `0x70011166a4` | gated by bit 28 of `+0x216584`, then selector query | I |
| `0x700111671c` | gated by bit 28 of `+0x216584`, then selector query | I |
| `0x7001116794` | gated by bit 28 of `+0x216584`, then selector query | I |
| `0x700111680c` | reads `+0x50` of `+0xda0` object, tests float above 0 | I |
| `0x70011168a8` | reads `+0x50` of `+0xda0` object, tests float above 0 | I |
| `0x7001116944` | calls `f_7000ede4f8`(0) after `f_7000ed2780`, returns bit | I |
| `0x7001116974` | gated by bit 11 at `+0x26584`, returns bit 27 | I |
| `0x70011169bc` | queries `f_7001824b74`(`0x13`), then `f_70007679b4`,`f_7000766b50` | I |
| `0x7001116a58` | one-time init of statics `+0xc80`,`+0xc88` under `__cxa_guard` | C |
| `0x7001116b58` | indexes `+0x998` by `+0x120`, applies `f_70006eda20` to `+0xc` | I |
| `0x7001116b94` | indexes `+0x998` by `+0x120`, applies `f_70006edf20` to `+0xc` | I |
| `0x7001116bd0` | indexes `+0x998` by `+0x120`, applies `f_70006edb40` to `+0xc` | I |
| `0x7001116c0c` | indexes `+0x998` by `+0x120`, applies `f_70006ee080` to `+0xc` | I |
| `0x7001116c48` | queries `f_7001824b74`(2) then calls `f_70006eddc0` | I |
| `0x7001116c74` | queries `f_7001824b74`(1) then calls `f_70006edc60` | I |
| `0x7001116ca0` | returns bit 13 of global dword at `+0x21658c` | I |
| `0x7001116cc4` | returns bit 11 of global dword at `+0x21658c` | I |
| `0x7001116ce8` | calls `f_70016703f0` then `f_700166a51c` on its `+0x8` | I |
| `0x7001116d18` | tests flag `0xbd` on `+0x10` of `+0x620` object | I |
| `0x7001116d54` | tests flag `0xbe` on `+0x10` of `+0x620` object | I |
| `0x7001116d90` | indexes table at `+0x216a8c` by dword `+0x2161c4` | I |
| `0x7001116de0` | indexes `+0x998` with 0, reads `+0xc`, selector `0x13` | I |
| `0x7001116ea4` | tests field `+0x40` of `f_7000205444` object in 6..8 | I |
| `0x7001116ef0` | returns bit 14 of global dword at `+0x21658c` | I |
| `0x7001116f14` | indexes `+0x998` by `+0x120`, applies `f_70006ee1e0` to `+0xc` | I |
| `0x7001116f50` | indexes `+0x998` by `+0x120`, applies `f_70006ee1e0` to `+0xc` | I |
| `0x7001116f8c` | passes `+0x120` index and `+0x620` manager to `f_7000e578c0` | I |
| `0x7001116fc4` | passes `+0x120` index and `+0x620` manager to `f_7000e578c0` | I |
| `0x7001116ffc` | null-checks `f_7000205444`, else queries f_700165xxx counters | I |
| `0x70011171c0` | calls `f_7000ede6f0` twice with `x2`=1 after `f_7000ed2780` | I |
| `0x700111722c` | indexes `+0xda0` by `+0x21615c`, then `f_700028e4c8` | I |
| `0x700111728c` | indexes `+0x998` by `+0x120`, element`+0x50` to `f_700184aca0` | I |
| `0x700111730c` | indexes `+0x998` by `+0x120`, element`+0x50` to `f_700184aca0` | I |
| `0x700111738c` | indexes `+0x998` by `+0x120`, element`+0x50` to `f_700184aca0` | I |
| `0x700111740c` | indexes `+0x998` by `+0x120`, element`+0x50` to `f_700184aca0` | I |
| `0x700111748c` | indexes `+0x998` by `+0x120`, element`+0x50` to `f_700184aca0` | I |
| `0x700111750c` | indexes `+0x998` by `+0x120`, passes 5 to `f_700184aca0` | I |
| `0x700111758c` | indexes `+0x998` by `+0x120`, element`+0x50` to `f_700184aca0` | I |
| `0x700111760c` | indexes `+0x998` by `+0x120`, element`+0x50` to `f_700184aca0` | I |
| `0x700111768c` | indexes `+0x998` by `+0x120`, element`+0x50` to `f_700184aca0` | I |
| `0x700111770c` | reads `+0x1ae68` index then branches into state lookup | I |
| `0x70011177bc` | sets flag when `f_70000aa500` false and `f_70000aa3f0` is 2 | I |
| `0x70011177fc` | returns dword at `+0x215fbc` | I |
| `0x700111781c` | returns dword at `+0x215fc4` | I |
| `0x700111783c` | returns max of dwords at `+0x25fbc` and `+0x25fc4` | I |
| `0x7001117868` | queries `f_700076e640`(0,0), then three field readers | I |
| `0x70011178c4` | returns dword at `+0x215fc0` | I |
| `0x70011178e4` | returns dword at `+0x215fc8` | I |
| `0x7001117904` | returns max of dwords at `+0x25fc0` and `+0x25fc8` | I |
| `0x7001117930` | queries `f_700076e640`(1,0), then three field readers | I |
| `0x700111798c` | indexes `+0xda0` by `+0x21615c`, reads three fields | I |
| `0x70011179f0` | returns 1 when field at `+0x478` equals 21 | I |
| `0x7001117a0c` | returns 1 when field at `+0x478` equals 22 | I |
| `0x7001117a28` | returns bit 12 of global dword at `+0x21658c` | I |
| `0x7001117a4c` | returns 1 when mask `0x1800` at `+0x21658c` clear | I |
| `0x7001117a74` | compares dword at `+0x215d8c` with dword at `+0x215d98` | I |
| `0x7001117ac0` | compares dword at `+0x215d70` with manager field `+0x0` | I |
| `0x7001117b0c` | range-checks float at `+0x25d70` against 1.0f/-1.0f | I |
| `0x7001117b64` | calls `f_7000d1fbac`(1,0,1,1) on `+0x128`, then `f_700045f1b4` | I |
| `0x7001117bd0` | calls `f_7000d1fbac`(1,0,1,1) on `+0x128`, then `f_700045f1b4` | I |
| `0x7001117c3c` | calls `f_7000d1fbac`(1,0,1,1) on `+0x128`, then `f_700045f1b4` | I |
| `0x7001117ca8` | calls `f_7000d1fbac`(1,0,1,1) on `+0x128`, then `f_700045f1b4` | I |
| `0x7001117d14` | calls `f_7000d1fbac`(1,0,1,1) on `+0x128`, then `f_700045f1b4` | I |
| `0x7001117d80` | calls `f_7000d1fbac`(1,0,1,1) on `+0x128`, then `f_700045f1b4` | I |
| `0x7001117dec` | calls `f_7000d1fbac`(1,0,1,1) on `+0x128`, then `f_700045f1b4` | I |
| `0x7001117e58` | calls `f_7000d1fbac`(1,0,1,1) on `+0x128`, then `f_700045f1b4` | I |
| `0x7001117ec4` | calls `f_7000d1fbac`(1,0,1,1) on `+0x128`, then `f_700045f1b4` | I |
| `0x7001117f54` | if `f_7000d1fd84` true, calls `f_700045f1b4`(`0x54`,1,0) | I |
| `0x7001117fb0` | if `f_7000d1fd84` true, calls `f_700045f1b4`(`0x54`,1,1) | I |
| `0x700111800c` | if `f_7000d1fd84` true, calls `f_700045f1b4`(`0x54`,1,2) | I |
| `0x7001118068` | if `f_7000d1fd84` true, calls `f_700045f1b4`(`0x54`,2,0) | I |
| `0x70011180c4` | if `f_7000d1fd84` true, calls `f_700045f1b4`(`0x54`,2,1) | I |
| `0x7001118120` | if `f_7000d1fd84` true, calls `f_700045f1b4`(`0x54`,2,2) | I |
| `0x700111817c` | if `f_7000d1fd84` true, calls `f_700045f1b4`(`0x54`,3,0) | I |
| `0x70011181d8` | if `f_7000d1fd84` true, calls `f_700045f1b4`(`0x54`,3,1) | I |
| `0x7001118234` | if `f_7000d1fd84` true, calls `f_700045f1b4`(`0x54`,3,2) | I |
| `0x70011182c0` | large query `f_7001824b74`, then `f_70006650e4`/`f_7000767820` chain | I |
| `0x7001118490` | large query `f_7001824b74`, then `f_70006650e4`/`f_7000767820` chain | I |
| `0x7001118654` | gated by byte `+0x7a4`, queries `f_700076e640`(1) and `f_700073f854` | I |
| `0x70011186dc` | gated by byte `+0x7a4`, queries `f_700076e640`(0) and `f_700073f854` | I |
| `0x7001118764` | gated by `+0x7a4` byte, reads `+0x25fc0`, calls `f_700073f854` | I |
| `0x700111883c` | gated by `+0x7a4` byte, reads `+0x25fbc`, calls `f_700073f854` | I |
| `0x7001118914` | returns 0 when `+0x25fc0` dword `+0x10` above `+0x8` | I |
| `0x7001118954` | returns 0 when `+0x25fbc` dword `+0x10` above `+0x8` | I |
| `0x7001118994` | calls `f_70001f7720`(index 5), returns `0xfe` | I |
| `0x7001118af0` | tests `f_70002e4650`(0) equals `0x12` after null check | I |
| `0x7001118b44` | tests `f_70002e4650`(1) equals `0x12` after null check | I |
| `0x7001118b98` | returns dword at `+0x26298` | I |
| `0x7001118bb8` | returns dword at `+0x2629c` | I |
| `0x7001118bd8` | tests flag `0xbf` on `+0x10` of `+0x620` object | I |
| `0x7001118c14` | tests flag `0xc0` on `+0x10` of `+0x620` object | I |
| `0x7001118c50` | tests flag `0xc1` on `+0x10` of `+0x620` object | I |
| `0x7001118c8c` | tests flag `0xc2` on `+0x10` of `+0x620` object | I |
| `0x7001118cc8` | tests flag `0xc3` on `+0x10` of `+0x620` object | I |
| `0x7001118d04` | tests flag `0xc4` on `+0x10` of `+0x620` object | I |
| `0x7001118d40` | returns bit 22 of global dword at `+0x21658c` | I |
| `0x7001118d64` | returns bit 23 of global dword at `+0x21658c` | I |
| `0x7001118d88` | queries `f_7001824b74`(`0x13`), then `f_700076760c` | I |
| `0x7001118df8` | indexes `+0xb50` table by field `+0x30` minus 1 | I |
| `0x7001118e34` | returns bit 21 of global dword at `+0x21658c` | I |
| `0x7001118e58` | returns dword at `+0x262a0` | I |
| `0x7001118e78` | gated by bit 24 of `+0x21658c`, calls `f_700165c5a8` | I |
| `0x7001118ed8` | gated by bit 24, tests byte `+0x0` against 4 | I |
| `0x7001118f18` | switches `f_700076c6b0` result against `0x19`, indexes `x10`=`0x2416410` | I |
| `0x7001118f7c` | long handler: indexes by `+0x216198`, calls `f_700181a6bc` | I |
| `0x7001119174` | tests `+0x40` then `+0x998` lookup, checks 2-bit enum | I |
| `0x70011191ec` | returns dword at `+0x215df0` | I |
| `0x700111920c` | compares dword at `+0x215d90` with `+0x215d9c` | I |
| `0x7001119258` | compares dword at `+0x215d74` with manager field `+0x0` | I |
| `0x70011192a4` | range-checks float at `+0x25d74` against 1.0f/-1.0f | I |
| `0x70011192fc` | tests float at `+0x215d54` not above 1.0f | I |
| `0x7001119328` | tests float at `+0x215d54` not below -1.0f | I |
| `0x7001119354` | looks up `+0xda0` by `+0x120`, calls `f_70006b56c0` | I |
| `0x70011193c0` | lookup by `+0x120` then `f_700027c760` and `f_7001868ff8` | I |
| `0x7001119434` | lookup by `+0x120`, calls `f_7001868ff8` | I |
| `0x7001119484` | reads `+0x6a0` index and `+0x216164`, calls `f_70006b56c0` | I |
| `0x700111951c` | reads `+0x6a0` index and `+0x216164`, calls `f_70006b56c0` | I |
| `0x70011195b4` | gated by bit 28 of `+0x216584`, then `f_70007679b4` | I |
| `0x7001119608` | gated by bit 28 of `+0x216584`, then `f_70007679b4` | I |
| `0x700111965c` | reads `+0x120` index, calls `f_7001822a34`/`f_7001822db0` | I |
| `0x70011196dc` | reads `+0x120` index, calls `f_7001822a34`/`f_7001822db0` | I |
| `0x700111975c` | reads `+0x120` index, calls `f_7001822a34`/`f_7001822db0` | I |
| `0x70011197dc` | reads `+0x120` index, calls `f_7001822a34`/`f_7001822db0` | I |
| `0x700111985c` | indexes `+0x998`, calls `f_70006ed220` then `f_7000651f98` | I |
| `0x70011198d4` | forwards `f_7000d1e7b8`/`f_7000d1ebb0` chain to `f_70014addc4` | I |
| `0x7001119990` | reads `+0x120` and `+0x216168`, calls `f_700184abb4` | I |
| `0x7001119a20` | reads `+0x120` and `+0x216168`, calls `f_700184abb4` | I |
| `0x7001119ab4` | reads `+0x120` and `+0x216168`, calls `f_700184abb4` | I |
| `0x7001119b48` | returns bit 25 of global dword at `+0x21658c` | I |
| `0x7001119b70` | converts float at `+0x215dbc` to signed int | I |
| `0x7001119b9c` | virtual slot `+0x100` dispatch, then `f_700181a678` with 0xb | I |
| `0x7001119c30` | virtual slot `+0x100` dispatch, then `f_700181a678` with 0xb | I |
| `0x7001119cc8` | virtual slot `+0x100` dispatch, then `f_700065f1f4` with 0xb | I |
| `0x7001119d50` | virtual slot `+0x100` dispatch, then `f_700181a678` with 0xb | I |
| `0x7001119de4` | virtual slot `+0x100` dispatch, then `f_700181a678` with 0xb | I |
| `0x7001119e7c` | virtual slot `+0x100` dispatch, then `f_700181a678` with 0xb | I |
| `0x7001119f14` | virtual slot `+0x100` dispatch, then `f_700181a678` with 0xb | I |
| `0x7001119fa8` | virtual slot `+0x100` dispatch, then `f_700181a678` with 0xb | I |
| `0x700111a03c` | virtual slot `+0x100` dispatch, then `f_700181a678` with 0xb | I |
| `0x700111a0d0` | virtual slot `+0x100` dispatch, then `f_700181a678` with 0xb | I |
| `0x700111a160` | virtual slot `+0x100` dispatch, then `f_700181a678` with 0xb | I |
| `0x700111a1f8` | virtual slot `+0x100` dispatch, then `f_700181a678` with 0xb | I |
| `0x700111a290` | virtual slot `+0x100` dispatch, then `f_700181a678` with 0xb | I |
| `0x700111a324` | virtual slot `+0x100` dispatch, then `f_700181a678` with 0xb | I |
| `0x700111a3bc` | indexes `+0xda0` by `+0x21615c`, calls `f_7001868ff8` | I |
| `0x700111a414` | indexes `+0xda0` by `+0x21615c`, calls `f_7001868ff8` | I |
| `0x700111a46c` | indexes `+0xda0` by `+0x21615c`, calls `f_7001868ff8` | I |
| `0x700111a4c4` | range-checks float at `+0x25d38` against 1.0f/-1.0f | I |
| `0x700111a52c` | range-checks float at `+0x25d38` against 1.0f/-1.0f | I |
| `0x700111a594` | returns dword at `+0x5b0` | I |
| `0x700111a5a8` | returns dword at `+0x215df4` | I |
| `0x700111a5d0` | queries `f_7001824b74`(4) and reads `+0x216584` | I |
| `0x700111a630` | forwards through `f_7000d1e7b8`/`f_7000d1ebb0` to `f_70014ade5c` | I |
| `0x700111a6e8` | forwards through `f_7000d1e7b8`/`f_7000d1ebb0` to `f_70014ade5c` | I |
| `0x700111a7a0` | forwards through `f_7000d1e7b8`/`f_7000d1ebb0` to `f_70014ade5c` | I |
| `0x700111a858` | forwards through `f_7000d1e7b8`/`f_7000d1ebb0` to `f_70014ade5c` | I |
| `0x700111a910` | forwards through `f_7000d1e7b8`/`f_7000d1ebb0` to `f_70014ade5c` | I |
| `0x700111a9c8` | when `+0x1ae68` equals 4, returns dword at `+0x2e8` | I |
| `0x700111aa04` | when `+0x1ae68` equals 5, returns dword at `+0x2e8` | I |
| `0x700111aa40` | getter: calls `f_7000d1e7b8`, reads field `0x1ae68` under `+0x620` | I |
| `0x700111ab00` | getter: calls `f_7000d1e7b8`, reads field `0x1ae68` under `+0x620` | I |
| `0x700111abc0` | getter: calls `f_7000d1e7b8`, reads field `0x1ae68` under `+0x620` | I |
| `0x700111ac80` | getter: `f_7000d1e7b8` then `f_7000d6b234` at field `0x1b060` | I |
| `0x700111ad34` | getter: `f_7000d1e7b8` then `f_7000d6b208` at field `0x1b068` | I |
| `0x700111ade8` | getter: `f_7000d1e7b8` then `f_70014adea0` at field `0x1ae68` | I |
| `0x700111aeb0` | getter: `f_7000d1e7b8` then `f_70014adea0` at field `0x1ae68` | I |
| `0x700111af78` | getter: `f_7000d1e7b8` then `f_70014adea0` at field `0x1ae68` | I |
| `0x700111b040` | virtual getter: calls slot `+0x58` of object `+0x6b8` with arg 1 | I |
| `0x700111b08c` | returns low byte of `f_700043e63c` result | I |
| `0x700111b0c4` | returns bit 0 of `f_70000aa6c0` result | I |
| `0x700111b0ec` | reads 32-bit global field at `+0x261ec` | I |
| `0x700111b10c` | gets view via `f_7000d1cd78`, reads `+0x120`, null-guards `+0xc00` | I |
| `0x700111b188` | gets view via `f_7000d1cd98`, reads `+0x120`, null-guards `+0xc00` | I |
| `0x700111b204` | checks field `+0xe58` equals 7 on `f_70008e0510` object | I |
| `0x700111b2a4` | checks field `+0xe58` equals 7 on `f_70008e0510` object | I |
| `0x700111b330` | checks field `+0xe58` equals 7 on `f_70008e0510` object | I |
| `0x700111b3bc` | checks `+0xe58` equals 7 then stores derived value | I |
| `0x700111b488` | zeroes output then checks `+0xe58` equals 7 | I |
| `0x700111b524` | zeroes output, checks `+0xe58` equals 9 | I |
| `0x700111b5c4` | zeroes output, checks `+0xe58` equals 9 | I |
| `0x700111b668` | zeroes output, checks `+0xe58` equals 9 | I |
| `0x700111b708` | zeroes output, checks `+0xe58` equals 9 | I |
| `0x700111b7ac` | checks `+0xe58` equals 9 then 24 further ops | I |
| `0x700111b844` | zeroes output, checks `+0xe58` equals 9 | I |
| `0x700111b8e4` | checks `+0xe58` equals 9 then stores `0xfe` sentinel twice | I |
| `0x700111b9bc` | reads global `+0x1ae18`, returns 3 when increment hits zero | I |
| `0x700111ba24` | reads global `+0x1ae28`, returns 2 when increment hits zero | I |
| `0x700111ba8c` | reads 32-bit global field at `+0x25df8` | I |
| `0x700111baac` | reads `+0x120` id, compares to 0, uses manager `+0xda0` | I |
| `0x700111bb68` | reads `+0x120` id, compares to 0, uses manager `+0xda0` | I |
| `0x700111bc24` | tests bit 0 of `f_700181c784` on manager `+0xda0` | I |
| `0x700111bcec` | tests bit 0 of `f_700181c784` on manager `+0xda0` | I |
| `0x700111bdb4` | looks up `+0x998` table entry and reads `+0x50` | I |
| `0x700111be3c` | two lookups on manager `+0xda0`, reads entry `+0xc` | I |
| `0x700111becc` | checks field `+0x58` of object at `+0x1e8` equals 1 | I |
| `0x700111bef0` | loads pointer `+0x1b0a8`, returns 0xa when null | I |
| `0x700111bfb4` | looks up object 1 via `f_7000205b74` then `+0x998` table | I |
| `0x700111c008` | queries manager `+0xda0` via `f_700181cac4` then tests bit | I |
| `0x700111c088` | compares global `+0x25dfc` against 0.25f | I |
| `0x700111c100` | compares global `+0x25dfc` against 0.25f | I |
| `0x700111c178` | tests bit from `f_70002ed788`, else `f_70002ed76c` | I |
| `0x700111c1c8` | queries counter at `+0x100d88`, keeps value when 1 to 5 | I |
| `0x700111c204` | resets counter at `+0x100d88` via `f_7001269c04` | I |
| `0x700111c234` | checks field `+0x478` equals 23 | I |
| `0x700111c250` | reads `+0x1ae68`, range-tests it, tails `f_700021e1ac` | I |
| `0x700111c294` | reads global `+0x2632c` through `+0x460`, calls `f_7000e59908` | I |
| `0x700111c2dc` | reads `+0x2632c`, calls helper when non-zero | I |
| `0x700111c33c` | returns 32-bit field at `+0x2632c` | I |
| `0x700111c35c` | checks global `+0x2632c` for 5 and value above 3 | I |
| `0x700111c398` | checks global `+0x2632c` for `0x39` and `0x13` | I |
| `0x700111c3d4` | reads global `+0x262fc`, maps via `f_700184aca0` | I |
| `0x700111c4a8` | reads global `+0x26300`, maps via `f_700184aca0` | I |
| `0x700111c57c` | reads global `+0x2630c`, builds text via `f_700066c9d0` | I |
| `0x700111c6f4` | reads `+0x2630c`, formats via `f_700028f77c` | I |
| `0x700111c844` | increments global `+0x262fc` then compares | I |
| `0x700111c8c0` | reads `+0x262fc` through `+0x460`, calls `f_700184aca0` | I |
| `0x700111c988` | reads byte `+0xc0` of object at `+0x728` | I |
| `0x700111c9a0` | large builder: `f_700183f6e4` and `f_700183e8e0`, 125 ops | I |
| `0x700111cbd8` | reads field `+0x20` of object `+0x818` then adds 1 | I |
| `0x700111cc20` | returns 32-bit field at `+0x262c8` | I |
| `0x700111cc40` | reads pointer `+0x26584` and processes via `f_700181a6bc` | I |
| `0x700111ccfc` | checks `+0x90` of object `+0x728`, calls `f_700021f098` | I |
| `0x700111cd50` | checks `+0x90` of `+0x728` then tails `f_700021f0d8` | I |
| `0x700111cda0` | reads `+0x120`, manager `+0xda0` entry `+0xc`, calls `f_70001ea600` | I |
| `0x700111ce70` | tests sign bit of global `+0x26168` | I |
| `0x700111cf2c` | returns whether global `+0x262b8` is above zero | I |
| `0x700111cf58` | returns whether global `+0x262b4` is above zero | I |
| `0x700111cf84` | reads `+0x9e0` index then `f_700181c7f8` lookup | I |
| `0x700111d020` | reads `+0x9e0` index, calls `f_70006b7f54` | I |
| `0x700111d0c0` | builds UI element via `f_700183e8e0` with format `0x54` | I |
| `0x700111d25c` | builds UI element via `f_700183e8e0` with format `0x28` | I |
| `0x700111d400` | returns low 16 bits of `f_70006d69e0` result | I |
| `0x700111d428` | reads `+0x320` of object at `+0xad0` then `+0xc0` | I |
| `0x700111d444` | returns 32-bit field at `+0x26338` | I |
| `0x700111d464` | reads 16-bit field at `+0x4a` | I |
| `0x700111d484` | tests bit 0 of 64-bit global `+0x2658c` | I |
| `0x700111d4a8` | checks field `+0x20` equals 3 of object `+0x688` | I |
| `0x700111d56c` | checks field `+0x20` equals 3 of object `+0x688` | I |
| `0x700111d630` | large query: `f_7001824b74`(`0x13`), stores `0xfe` sentinel | I |
| `0x700111d85c` | checks pointer `+0x1b0a8` through `+0x460` after `f_70004276e0` | I |
| `0x700111d8bc` | checks pointer `+0x1b0a8` through `+0x460` after `f_7000427530` | I |
| `0x700111d91c` | tests `f_7000426d40` then `f_7000428250` bit | I |
| `0x700111d968` | combines `f_7000426d40` with `f_7000428430` and `+0x1b0a8` | I |
| `0x700111da50` | tests `f_7000426d40` then `f_70004285a0` bit | I |
| `0x700111dab4` | large builder using `+0x1b0b0` field and `f_700183e8e0` | I |
| `0x700111ddb4` | reads pointer `+0x1b0b0`, calls `f_700183f6e4` | I |
| `0x700111dec0` | query `f_7001824b74`(`0x13`) then `f_70001db950` lookup | I |
| `0x700111dff0` | query `f_7001824b74`(`0x13`) then `f_70001db950` lookup | I |
| `0x700111e114` | checks mode 4 from `f_7001824b74`(`0x13`) then builds | I |
| `0x700111e200` | mode-4 query then `f_70001db950` object lookup | I |
| `0x700111e310` | mode-4 query then `f_70001db950` object lookup | I |
| `0x700111e430` | mode-4 query then `f_70001db950` object lookup | I |
| `0x700111e550` | mode-4 query then `f_70001db950` object lookup | I |
| `0x700111e670` | mode-4 query then `f_70001db950` object lookup | I |
| `0x700111e790` | mode query `f_7001824b74`(`0x13`) then `f_70001db950` lookup | I |
| `0x700111e8a0` | mode 4 check then `+0x1b0a8` pointer via `f_700183ab7c` | I |
| `0x700111e940` | when mode is 4 calls `f_7000428000` | I |
| `0x700111e980` | switches on global `+0x262f4` through a jump table | I |
| `0x700111e9c0` | conditional large builder gated by `f_70000a7fb0` | I |
| `0x700111ec64` | large query: `f_7001824b74` plus `+0xda0` manager lookups | I |
| `0x700111ee7c` | mode 4 check then reads global `+0x26410` | I |
| `0x700111eed0` | builds UI from `+0x1b0a8` content via `f_700183f6e4` | I |
| `0x700111f050` | mode query then `f_70018263f8` and `f_70006ec4d8` lookups | I |
| `0x700111f188` | builds UI list via `f_700183f6e4` with `+0x1b0a8` data | I |
| `0x700111f2c0` | mode 4 then `+0x1b0a8` pointer, calls `f_700045ee18` | I |
| `0x700111f388` | mode 4 then `+0x1b0a8` pointer, calls `f_700045ee18` | I |
| `0x700111f4b4` | mode 4 then `+0x1b0a8` pointer, calls `f_700045ee18` | I |
| `0x700111f57c` | mode 4 then `+0x1b0a8` pointer, calls `f_700045ee18` | I |
| `0x700111f644` | reads `+0x32c` of object at `+0xad0` then `+0xc0` | I |
| `0x700111f660` | mode query then `f_70001db950` with `+0x120` id | I |
| `0x700111f770` | reads `+0x120` view id then `f_70001db950` lookup | I |
| `0x700111f830` | reads `+0x120` view id then `f_70001db950` lookup | I |
| `0x700111f8f0` | reads `+0x120` view id then `f_70001db950` lookup, 37 ops | I |
| `0x700111f9c0` | reads `+0x120` view id then `f_70001db950` lookup, 35 ops | I |
| `0x700111fa90` | reads `+0x120` view id then `f_70001db950` lookup, 34 ops | I |
| `0x700111fb60` | reads `+0x120` view id then `f_70001db950` lookup, 35 ops | I |
| `0x700111fc20` | reads `+0x120` view id then `f_70001db950` lookup, 33 ops | I |
| `0x700111fce0` | reads `+0x120` view id then `f_70001db950` lookup, 33 ops | I |
| `0x700111fda0` | reads `+0x120` view id then `f_70001db950` lookup, 31 ops | I |
| `0x700111fe60` | reads `+0x120` view id then `f_70001db950` lookup, 29 ops | I |
| `0x700111ff10` | reads `+0x120` view id then `f_70001db950` lookup, 36 ops | I |
| `0x700111ffe0` | reads `+0x120` view id then `f_70001db950` lookup, 32 ops | I |
| `0x70011200a0` | reads `+0x120` view id then `f_70001db950` lookup, 40 ops | I |
| `0x7001120180` | reads `+0x120` view id then `f_70001db950` lookup, 40 ops | I |
| `0x7001120260` | reads `+0x120` view id, 47 further ops without `f_70001e23d8` | I |
| `0x7001120360` | reads `+0x120` view id, 39 further ops without `f_70001e23d8` | I |
| `0x7001120440` | reads `+0x120` view id, 34 further ops without `f_70001e23d8` | I |
| `0x7001120500` | reads `+0x120` view id then `f_70001db950` lookup, 36 ops | I |
| `0x70011205d0` | reads `+0x120` view id then `f_70001db950` lookup, 33 ops | I |
| `0x7001120690` | reads `+0x120` view id, 47 further ops without `f_70001e23d8` | I |
| `0x7001120790` | reads `+0x120` view id then `f_70001db950` lookup, 37 ops | I |
| `0x7001120860` | reads `+0x120` view id then `f_70001db950` lookup, 34 ops | I |
| `0x7001120920` | reads `+0x120` view id then `f_70001db950` lookup, 34 ops | I |
| `0x70011209f0` | reads `+0x120` view id then `f_70001db950` lookup, 28 ops | I |
| `0x7001120aa0` | reads `+0x120` view id then `f_70001db950` lookup, 38 ops | I |
| `0x7001120b70` | reads `+0x120` view id then `f_70001db950` lookup, 33 ops | I |
| `0x7001120c30` | reads `+0x120` view id, 30 further ops without `f_70001e23d8` | I |
| `0x7001120cf0` | reads `+0x120` view id, 30 further ops without `f_70001e23d8` | I |
| `0x7001120db0` | reads `+0x120` view id then `f_70001db950` lookup, 33 ops | I |
| `0x7001120e70` | reads `+0x120` view id then `f_70001db950` lookup, 34 ops | I |
| `0x7001120f40` | reads `+0x120` view id then `f_70001db950` lookup, 35 ops | I |
| `0x7001121010` | reads `+0x120` view id then `f_70001db950` lookup, 40 ops | I |
| `0x70011210f0` | reads `+0x120` view id then `f_70001db950` lookup, 40 ops | I |
| `0x70011211d0` | reads `+0x120` view id then `f_70001db950` lookup, 38 ops | I |
| `0x70011212a4` | queries `f_7000edea18`(1) then `+0x998` UI object | I |
| `0x700112130c` | queries `f_7000edea18`(0) then `+0x998` UI object | I |
| `0x7001121374` | reads byte `+0xa2` of object at `+0x1b0b0` | I |
| `0x700112147c` | checks object `+0xfd0` then reads byte `+0x1d` | I |
| `0x70011214d4` | queries key `0x78` via `f_70018688e4`, compares 3 | I |
| `0x7001121524` | queries key `0x79` via `f_70018688e4` and tests result | I |
| `0x7001121570` | queries key `0x7a` via `f_70018688e4`, compares 3 | I |
| `0x70011215c4` | calls `f_70003bf5dc` when `+0x78` of `+0x128` is set | I |
| `0x7001121604` | checks flag `+0x125` on both `+0x120` views | I |
| `0x70011216d0` | twice `f_7000d1cd98` then `f_70001db950` lookup | I |
| `0x70011217e4` | reads `+0x125` flag, falls back to `f_7000d1cd78` view | I |
| `0x7001121850` | checks `+0x125` flags then formats via `f_700066c9d0` | I |
| `0x7001121904` | checks `+0x125` flag then `f_700181c83c` lookup | I |
| `0x70011219d0` | loads pointer `+0x1b0b0` and calls `f_700066c9d0` | I |
| `0x7001121a44` | tests flag `0xc9` via `f_7000e60090` | I |
| `0x7001121a80` | tests flag `0xca` via `f_7000e60090` | I |
| `0x7001121abc` | tests flag `0xcb` via `f_7000e60090` | I |
| `0x7001121af8` | tests flag `0xcc` via `f_7000e60090` | I |
| `0x7001121b34` | tests flag `0xcd` via `f_7000e60090` | I |
| `0x7001121b70` | formats names via `f_70007703f0` after `+0x120` then `+0x998` | I |
| `0x7001121ebc` | formats names via `f_70007703f0` after `+0x120` then `+0x998` | I |
| `0x7001122208` | formats names via `f_70007703f0` after `+0x120` then `+0x998` | I |
| `0x7001122554` | formats names via `f_70007703f0` after `+0x120` then `+0x998` | I |
| `0x70011228a0` | formats names via `f_70007703f0` after `+0x120` then `+0x998` | I |
| `0x7001122bec` | formats names via `f_70007703f0` after `+0x120` then `+0x998` | I |
| `0x7001122f38` | formats names via `f_70007703f0` after `+0x120` then `+0x998` | I |
| `0x7001123284` | formats names via `f_70007703f0` after `+0x120` then `+0x998` | I |
| `0x70011235d0` | formats names via `f_70007703f0` after `+0x120` then `+0x998` | I |
| `0x700112391c` | formats names via `f_70007703f0` after `+0x120` then `+0x998` | I |
| `0x7001123c68` | formats names via `f_70007703f0` after `+0x120` then `+0x998` | I |
| `0x7001123fb4` | formats names via `f_70007703f0` after `+0x120` then `+0x998` | I |
| `0x7001124300` | formats names via `f_70007703f0`, 248 lines, `+0x120` then `+0x998` | I |
| `0x7001124650` | writes `0x1e` then `f_7001862594` UI query with `+0xda0` | I |
| `0x7001124730` | writes 0xf then `f_7001862594` lookup with `f_700185be70` | I |
| `0x7001124830` | formats names via `f_70007703f0` after `+0x120` then `+0x998` | I |
| `0x7001124b7c` | formats names via `f_70007703f0` after `+0x120` then `+0x998` | I |
| `0x7001124ec8` | formats names via `f_70007703f0` using `f_7000d1cd78` view | I |
| `0x7001125214` | formats names via `f_70007703f0` using `f_7000d1cd78` view | I |
| `0x7001125560` | formats names via `f_70007703f0` using `f_7000d1cd78`, 248 lines | I |
| `0x70011258b0` | writes 0xf then `f_7001862710` lookup with `f_700185be70` | I |
| `0x70011259b0` | formats names via `f_70007703f0` using `f_7000d1cd78` view | I |
| `0x7001125cfc` | returns 32-bit field at `+0x26204` | I |
| `0x7001125d1c` | reads `+0x26204` count, returns `+0x8` field when at least 1 | I |
| `0x7001125d50` | returns 32-bit field at `+0x26200` | I |
| `0x7001125d70` | reads `+0x26200` count, returns `+0x8` field when at least 1 | I |
| `0x7001125da4` | tests bit 28 of 64-bit global `+0x2658c` | I |
| `0x7001125dc8` | tests bit 29 of 64-bit global `+0x26584` | I |
| `0x7001125dec` | tests flag `0xce` via `f_7000e60090` | I |
| `0x7001125e28` | mode 4 check then `f_700181cac4` query | I |
| `0x7001125ec4` | returns `+0x26340` value, or ~0 when it is at least 4 | I |
| `0x7001125ef4` | checks `+0x1ae9c` in 6 to 9 and bit of `+0x26584` | I |
| `0x7001125f30` | mode 4 check then `+0x1b0a8` pointer read | I |
| `0x7001125f9c` | reads `+0x1ae68` then maps via `f_700184aca0` | I |
| `0x700112604c` | checks object at `+0x698`, `f_7000a6d050` then `f_7000a6cda0` | I |
| `0x7001126094` | checks `+0x420` object field `+0xa0`, calls `f_7000f08f2c` | I |
| `0x70011260e4` | selects table pointer `0x980` or `0xa0c` by state at `+0x58` | I |
| `0x7001126168` | returns `f_7000e8fdb0` result for object at `+0xdb8`, else 0 | I |
| `0x70011261a4` | reads dword through pointer at `+0xab0` into out | I |
| `0x70011261bc` | walks list at `+0x6b8` from index 1 via `f_70000c4290` | I |
| `0x70011262a8` | duplicate list walk from `+0x6b8` using `x21` register variant | I |
| `0x7001126394` | reads bit 0 of flag `0xd1` via `f_7000e60090` | I |
| `0x70011263d0` | reads bit 0 of flag `0xd0` via `f_7000e60090` | I |
| `0x700112640c` | reads bit 0 of flag `0xcf` via `f_7000e60090` | I |
| `0x7001126448` | reads bit 0 of flag `0xd4` via `f_7000e60090` | I |
| `0x7001126484` | reads bit 0 of flag `0xd3` via `f_7000e60090` | I |
| `0x70011264c0` | reads bit 0 of flag `0xd2` via `f_7000e60090` | I |
| `0x7001126508` | gated lookup: `LD8[+0x125]` flags then `f_700181c8f8` path | I |
| `0x7001126600` | returns bit 38 of flags word at global`+0x2658c` | I |
| `0x7001126624` | resolves `+0xda0` record via `f_700181cac4` then `f_700181cbdc` | I |
| `0x70011266bc` | long resolve through `+0xda0` ending in `f_7001878d84` | I |
| `0x7001126a64` | if `f_7001824b74`(`0x13`)==4 picks entry via `f_70018450e8` | I |
| `0x7001126ad0` | same mode gate, resolves entry via `f_700181cbdc` | I |
| `0x7001126b5c` | tests `f_7000660b10` on id at `+0x6a0`, out 1 | I |
| `0x7001126b98` | tests `f_7000660b10` on id at `+0x788`, out 1 | I |
| `0x7001126bd4` | when id at `+0x6a0` fails predicate, reads fallback `+0x9e4` | I |
| `0x7001126c24` | returns field `+0x30` of object from `f_7000206094` | I |
| `0x7001126c70` | resolves `+0xda0` entry via `f_700181cbdc` else `f_700183f6e4` | I |
| `0x7001126d4c` | guards on `f_70000a7360` then reads `+0xe58` of `f_70008e0510` | I |
| `0x7001126db8` | same guard, reads dword `+0xe58` of `f_70008e0510` result | I |
| `0x7001126e24` | guarded read of `+0xe58` after `f_70000a7360` and `f_70008e0510` | I |
| `0x7001126e74` | guarded read of `+0xe58` after `f_70000a7360` and `f_70008e0510` | I |
| `0x7001126ec4` | resolves `+0xda0` record then converts via `f_7001843da0`/`f_700183bb94` | I |
| `0x7001126f20` | gated lookup on `LD8[+0x125]`, `f_700181c8f8` path variant | I |
| `0x700112701c` | tests predicate `f_7000660b10`(0), stores 1 or 0 | I |
| `0x7001127050` | tests predicate `f_7000660b10`(1), stores 1 or 0 | I |
| `0x7001127084` | queries object at `+0x128` via `f_7000d1f998` and `f_7000d1f9b0` | I |
| `0x70011270ec` | queries object at `+0x128` via `f_7000d1b870` then `f_7000d1f840` | I |
| `0x7001127148` | returns bit 9 of dword at global`+0x26018` | I |
| `0x7001127170` | reads counter at `+0x9e0` and scans with `f_70001e23d8` | I |
| `0x7001127238` | calls `f_7000e63120` with `+0xab8` pointer, count from `+0x20` | I |
| `0x70011272a0` | maps `f_700076ce78`()==6 to offset `x20-0x28` | I |
| `0x70011272f4` | switches on (arg-1) 1..4 via byte table `+0x8ee` | I |
| `0x7001127430` | clamps arg to 1..4 then calls `f_7000e533e0` on `+0xab0` | I |
| `0x7001127478` | switch (arg-1) 0..3 through byte table `+0x8f2` | I |
| `0x7001127548` | large switch on (arg-1) 0..3 dispatching per-case getters | I |
| `0x7001127a88` | compares count `+0x20` with `0x10` and index `+0x8` | I |
| `0x7001127ac8` | tests float at global`+0x25e00` against zero, selects value | I |
| `0x7001127b40` | returns `f_7001824b74`(4) as an integer | I |
| `0x7001127b68` | looks up `+0xda0` entry, calls `f_7001862594` at `+0x3b8` arg `0x1f` | I |
| `0x7001127bb0` | looks up `+0xda0` entry, calls `f_7001862594` at `+0x3b8` arg `0x31` | I |
| `0x7001127bf8` | gets `+0xda0` record with flag 1, then `f_7000771b10` | I |
| `0x7001127c4c` | gets `+0xda0` record with flag 0, then `f_7000771b10` | I |
| `0x7001127ca0` | gets `+0xda0` record with flag 1, then `f_7000771b10` | I |
| `0x7001127cf4` | gets `+0xda0` record with flag 0, then `f_7000771b10` | I |
| `0x7001127d48` | gets `+0xda0` record with flag 1, then `f_7000771b10` | I |
| `0x7001127d9c` | gets `+0xda0` record with flag 0, then `f_7000771b10` | I |
| `0x7001127df0` | gets `+0xda0` record with flag 1, then `f_7000771b10` | I |
| `0x7001127e44` | gets `+0xda0` record with flag 0, then `f_7000771b10` | I |
| `0x7001127e98` | gets `+0xda0` record with flag 1, then `f_7000771b10` | I |
| `0x7001127eec` | gets `+0xda0` record with flag 0, then `f_7000771b10` | I |
| `0x7001127f40` | gets `+0xda0` record with flag 1, then `f_7000771b10` | I |
| `0x7001127f94` | gets `+0xda0` record with flag 0, then `f_7000771b10` | I |
| `0x7001127fe8` | reads dword at `+0x1ae80` minus 1, then `f_700017dc0c` | I |
| `0x7001128078` | returns bit 39 of flags word at global`+0x2658c` | I |
| `0x700112809c` | returns bit 40 of flags word at global`+0x2658c` | I |
| `0x70011280c0` | returns bit 41 of flags word at global`+0x2658c` | I |
| `0x70011280e4` | returns dword field at global`+0x1b00c` | I |
| `0x7001128104` | returns dword field at global`+0x1b01c` | I |
| `0x7001128124` | returns dword field at global`+0x1b020` | I |
| `0x7001128144` | gets sub-object via `f_70016703f0`, indexes with `f_700165c708` | I |
| `0x70011281e4` | returns dword field at global`+0x25e08` | I |
| `0x7001128204` | returns dword field at global`+0x1b038` | I |
| `0x7001128224` | returns dword field at global`+0x1b024` | I |
| `0x7001128244` | returns dword field at global`+0x1b02c` | I |
| `0x7001128264` | resolves `+0xda0` entry, reads pointer `+0x420`, calls `f_7000e631c0` | I |
| `0x70011282cc` | combines `f_70000aa3f0` with `f_70000aa540` bit, picks 1 or base | I |
| `0x7001128320` | returns dword field at global`+0x25e18` | I |
| `0x7001128340` | looks up `+0xda0` by id at `+0x788`, then `f_700185dcb0` | I |
| `0x70011283ac` | looks up `+0xda0` by id at `+0x6a0`, then `f_700185dcb0` | I |
| `0x7001128418` | resolves `+0xda0` record then converts via `f_7001843da0`/`f_700183bb94` | I |
| `0x7001128470` | resolves `+0xda0` record then converts via `f_7001843da0`/`f_700183bb94` | I |
| `0x70011284c8` | resolves `+0xda0` record then converts via `f_7001843da0`/`f_700183bb94` | I |
| `0x7001128520` | resolves `+0xda0` record then converts via `f_7001843da0`/`f_700183bb94` | I |
| `0x7001128578` | resolves `+0xda0` record then converts via `f_7001843da0`/`f_700183bb94` | I |
| `0x70011285d0` | resolves `+0xda0` record then converts via `f_7001843da0`/`f_700183bb94` | I |
| `0x7001128628` | uses dword at `+0x1ae80` then `f_7000d1e7b8`/`f_7001085ac4` | I |
| `0x70011286f0` | returns dword field at global`+0x262e8` | I |
| `0x7001128710` | virtual call via vtable`+0xc8` on `+0x798` object, then `f_700109a978` | I |
| `0x7001128770` | if `f_7001824b74`(`0x13`)==4, calls `f_7000428834` | I |
| `0x70011287b4` | returns low bit of byte at global`+0x26593` | I |
| `0x70011287d8` | returns bit 57 of flags word at global`+0x2658c` | I |
| `0x70011287fc` | returns bit 58 of flags word at global`+0x2658c` | I |
| `0x7001128820` | returns dword field at global`+0x1b034` | I |
| `0x7001128840` | if dword at `0x2632c` nonzero, returns dword at `0x26328` | I |
| `0x7001128870` | reads id at global`+0x26310`, scans matches via `f_7000205b74` | I |
| `0x70011289e8` | same id scan adding `f_7000d1cd98` and `f_700028f77c` | I |
| `0x7001128b38` | reads counter at `+0x26300` plus one, guards `f_7000d1cd78` | I |
| `0x7001128bb4` | reads dword at `0x26300` of `+0x460` object, `f_700184aca0` | I |
| `0x7001128c84` | returns low bit of `f_70000b49e0` result | I |
| `0x7001128cac` | tests `f_70006d69a0` on argument dword, stores bit | I |
| `0x7001128cd8` | reads byte `+0x47` of `+0xda0` entry, then flag test | I |
| `0x7001128d34` | reads byte `+0x48` of `+0xda0` entry, then flag test | I |
| `0x7001128d90` | returns 1 when `f_7001824b74`(4) is at most half of `+0x20` | I |
| `0x7001128dd0` | copies a vector element with operator new/memcpy, tails onward | C |
| `0x7001128eec` | copies next vector element with operator new/memcpy, tails onward | C |
| `0x7001129008` | copies next vector element with operator new/memcpy, tails onward | C |
| `0x7001129124` | copies next vector element with operator new/memcpy, tails onward | C |
| `0x7001129240` | copies next vector element with operator new/memcpy, tails onward | C |
| `0x700112935c` | copies next vector element with operator new/memcpy, tails onward | C |
| `0x7001129494` | copies next vector element with operator new/memcpy, tails onward | C |
| `0x70011295cc` | copies next vector element with operator new/memcpy, tails onward | C |
| `0x7001129704` | copies next vector element with operator new/memcpy, tails onward | C |
| `0x700112983c` | last unrolled copy in chain, frees and tails to `f_7001129e4c` | C |
| `0x7001129e4c` | mode-gated (==4) flag field read, then `f_70006b8860` | I |
| `0x7001129eb0` | mode-gated (==4) flag field read, then `f_70006b8860` | I |
| `0x7001129f14` | looks up `+0xda0` by id at `+0x2615c`, then `f_70018450e8` | I |
| `0x7001129f84` | resolves `+0xda0` record via `f_700181cbdc` then `f_70018450e8` | I |
| `0x7001129fd8` | mode-gated (==1) lookup via `f_700181cac4` and `f_700183aab0` | I |
| `0x700112a110` | looks up `+0x6a0` id, low byte of `f_70007681e8`(`+0xc`) | I |
| `0x700112a154` | looks up `+0x788` id, low byte of `f_70007681e8`(`+0xc`) | I |
| `0x700112a198` | looks up `+0x6a0` id, returns `f_7000770c2c`(`+0xc`) | I |
| `0x700112a1d8` | looks up `+0x788` id, returns `f_7000770c2c`(`+0xc`) | I |
| `0x700112a220` | resolves `+0xda0` record, builds result via `f_700184b6e0`/`f_700184bf70` | I |
| `0x700112a400` | gets handle via `f_7001678648`, checks index `+0x8`, reads `+0x460` | I |
| `0x700112a46c` | indexes dword table at `0x267e0` by value at `0x263bc` | I |
| `0x700112a4a8` | returns `f_70000a9f50`(id at `+0x788`, 0) | I |
| `0x700112a4dc` | returns `f_70000a9f50`(id at `+0x6a0`, 0) | I |
| `0x700112a510` | resolves `+0xda0` and counter at `0x25ea0`, iterates `f_70001e23d8` | I |
| `0x700112a664` | if sign bit of dword at `0x25ebc` clear, calls `f_7000edda00` | I |
| `0x700112a6c0` | resolves `+0xda0` record and iterates with `f_70001e23d8` | I |
| `0x700112a7f4` | maps value at `0x25ed4` in 1..38 through table `0x268f4` | I |
| `0x700112a848` | maps value at `0x25ed8` in 1..38 through table `0x268f8` | I |
| `0x700112a89c` | maps value at `0x25edc` in 1..38 through table `0x268fc` | I |
| `0x700112a8f0` | maps value at `0x25ee0` in 1..38 through table `0x26900` | I |
| `0x700112a944` | maps value at `0x25ee4` in 1..38 through table `0x26904` | I |
| `0x700112a998` | maps value at `0x25ee8` in 1..38 through table `0x26908` | I |
| `0x700112a9ec` | maps value at `0x25ed4` in 1..10 to code, default 3 | I |
| `0x700112aa4c` | maps value at `0x25ed8` in 1..10 to code, default 3 | I |
| `0x700112aaac` | maps value at `0x25edc` in 1..10 to code, default 3 | I |
| `0x700112ab0c` | maps value at `0x25ee0` in 1..10 to code, default 3 | I |
| `0x700112ab6c` | maps value at `0x25ee4` in 1..10 to code, default 3 | I |
| `0x700112abcc` | maps value at `0x25ee8` in 1..10 to code, default 3 | I |
| `0x700112ac2c` | returns bit 60 of flags word at global`+0x2658c` | I |
| `0x700112ac50` | returns dword field at global`+0x263c0` | I |
| `0x700112ac70` | returns dword field at global`+0x263c4` | I |
| `0x700112ac90` | returns dword field at global`+0x263c8` | I |
| `0x700112acb0` | resolves `+0xda0` entry, compares predicates `f_700185bc80`/`f_700185bf60` | I |
| `0x700112adb0` | returns bit 42 of flags word at global`+0x2658c` | I |
| `0x700112add4` | returns bit 45 of flags word at global`+0x2658c` | I |
| `0x700112adf8` | returns low bit of word at global`+0x26592` | I |
| `0x700112ae1c` | returns bit 43 of flags word at global`+0x2658c` | I |
| `0x700112ae40` | returns bit 46 of flags word at global`+0x2658c` | I |
| `0x700112ae64` | returns bit 49 of flags word at global`+0x2658c` | I |
| `0x700112ae88` | returns bit 44 of flags word at global`+0x2658c` | I |
| `0x700112aeac` | returns bit 47 of flags word at global`+0x2658c` | I |
| `0x700112aed0` | returns bit 50 of flags word at global`+0x2658c` | I |
| `0x700112aef4` | returns dword field at global`+0x1b03c` | I |
| `0x700112af14` | returns dword field at global`+0x1b040` | I |
| `0x700112af34` | returns dword field at global`+0x1b044` | I |
| `0x700112af60` | returns dword field at global`+0x25e0c` | I |
| `0x700112af80` | returns dword field at global`+0x25e10` | I |
| `0x700112afa0` | returns dword field at global`+0x25e14` | I |
| `0x700112afc0` | returns dword field at global`+0x1b010` | I |
| `0x700112afe0` | returns dword field at global`+0x1b014` | I |
| `0x700112b000` | returns dword field at global`+0x1b018` | I |
| `0x700112b020` | mode dword `0x2632c`==11 then returns value if at most 2 | I |
| `0x700112b05c` | mode dword `0x2632c`==12 then returns value if at most 2 | I |
| `0x700112b098` | mode dword `0x2632c`==13 then returns 0 | I |
| `0x700112b0d4` | mode dword `0x2632c`==14 then returns 0 | I |
| `0x700112b110` | mode dword `0x2632c`==15 then returns 0 | I |
| `0x700112b14c` | mode dword `0x2632c`==16 then returns 0 | I |
| `0x700112b188` | resolves `+0xda0` entry then reads `+0xab8` via `f_7000e63280` | I |
| `0x700112b1e0` | returns dword field at global`+0x1b028` | I |
| `0x700112b200` | returns dword field at global`+0x1b030` | I |
| `0x700112b220` | formats two strings, result via `f_7000f19140` and `f_7000f19538` | C |
| `0x700112b2c0` | returns bit 61 of flags word at global`+0x2658c` | I |
| `0x700112b2e4` | mode dword `0x2632c`==20 then returns value 0..10 | I |
| `0x700112b320` | mode-gated (==1) lookup then `f_70006b3c50` and `f_7000edd1b0` | I |
| `0x700112b424` | returns whether byte `+0x45d` of `f_7000ffa310` object set | I |
| `0x700112b48c` | checks byte `+0x58` of `+0x798` object, then `f_700181a81c`/`f_700065c088` | I |
| `0x700112b51c` | clamps arg at `0x13`, resolves `+0xda0` via `f_700183bb44` | I |
| `0x700112b670` | resolves `+0xda0` record and iterates with `f_70001e23d8` | I |
| `0x700112b760` | mode-gated (==4) builder using `f_700185bf90` and `f_700183e8e0` | I |
| `0x700112b960` | mode-gated (==4) builder using `f_700185bf80` and `f_700183e8e0` | I |
| `0x700112bb60` | compares float through `+0xab0` pointer with constant 0.796875 | I |
| `0x700112bbec` | returns dword field at global`+0x262a8` | I |
| `0x700112bc0c` | looks up `+0x6a0` id, scans table in global`+0x620` for value 1 | I |
| `0x700112bdb8` | looks up `+0x6a0` id, scans table in global`+0x620` for value 1 | I |
| `0x700112bf64` | resolves `+0x6a0` id and searches the id table for a match | I |
| `0x700112c070` | resolves `+0x6a0` id and searches the id table for a match | I |
| `0x700112c17c` | resolves `+0x6a0` id and searches the id table for a match | I |
| `0x700112c288` | resolves `+0x6a0` id and searches the id table for a match | I |
| `0x700112c394` | switch (arg-1) 0..4 via byte table `+0x940`, counter `+0x9e0` | I |
| `0x700112c544` | switch (arg-1) 0..4 via byte table `+0x945`, counter `+0x9e0` | I |
| `0x700112c6e4` | returns dword field at global`+0x262ac` | I |
| `0x700112c704` | resolves `+0xda0` entry then calls `f_7000ed6870` on `f_7000ed2780` | I |
| `0x700112c7a8` | resolves `+0xda0` entry then calls `f_7000ed6870` on `f_7000ed2780` | I |
| `0x700112c858` | compares counts `+0x300`/`+0x310` of `f_70016703f0` object, then `f_7001657330` | I |
| `0x700112c98c` | iterates `+0x6b8` entries (count `+0x18`) via `f_70000c4290` | I |
| `0x700112ca9c` | calls `f_7000e50248` on `+0x88` object, returns out`+0x1c` | I |
| `0x700112caf0` | calls `f_7000e50248` on `+0x88` object, returns out`+0x18` | I |
| `0x700112cb40` | calls `f_7000e50248` on `+0x88` object, returns out`-0x4` | I |
| `0x700112cb90` | compares dword at `+0x478` with 3, returns 1 or 0 | I |
| `0x700112cbac` | compares count `+0x20` with dword at `0x2640c`, returns 1 or 0 | I |
| `0x700112cbe4` | indexes dword table at `0x26970` by value at `0x25eb4` | I |
| `0x700112cc20` | reads floats at `0x25d68` and `0x25d6c`, stores greater-than flag | I |
| `0x700112cc70` | reads floats at `0x25d4c` and stores less-or-equal flag | I |
| `0x700112ccbc` | calls `f_7001a42fa8` and stores its low bit | I |
| `0x700112cce4` | compares field `+0x1c4` against `0x2750` via `f_70008dc780` | I |
| `0x700112cd30` | queries `f_70008dc780` and tests field `+0x1c0` against `0x27e0` | I |
| `0x700112ced8` | returns comparison of field `+0x1c4` with `0x2750` | I |
| `0x700112cf24` | computes 4 minus field `+0x48` when not above four | I |
| `0x700112cf54` | calls `f_7001a42fb0` and stores its low bit | I |
| `0x700112cf7c` | reads global 32-bit field at `+0x261d8` | I |
| `0x700112cf9c` | bails when `+0x460` sub-object at `+0x1b0b0` is null | I |
| `0x700112d05c` | reads byte `+0x45e` of `f_7000ffa310` result, else zero | I |
| `0x700112d0a0` | branches on `f_7001824b74`(`0x13`) result, gathers fields | I |
| `0x700112d288` | compares global counter at `0x2630c` plus one | I |
| `0x700112d2f0` | walks `[x9+0x6b8]` list, reads count `+0x18`, calls `f_70000c4290` | I |
| `0x700112d428` | reads fields at global`+0x2557c`, calls `f_7000d20e28` | I |
| `0x700112d540` | large helper over `+0x788` object, calls `f_7001849974` | I |
| `0x700112d73c` | tests field `+0x1c4` against `0x2743` | I |
| `0x700112d788` | returns comparison of field `+0x1c4` with `0x2743` | I |
| `0x700112d7d4` | tests field `+0x1c0` against `0x27f2` | I |
| `0x700112d84c` | subtracts floats at global`+0x25e00` and `+0x25de8` | I |
| `0x700112d874` | reads `+0x1b0b0` sub-object, calls `f_700184b3a0` | I |
| `0x700112d96c` | compares pair at [x`+0x6b8`]`+0x8`, calls `f_7000ed2780` | I |
| `0x700112d9d0` | reads `+0xd0` field and `+0xab0` pointer, calls `f_700183eafc` | I |
| `0x700112da54` | reads `+0xd0` field and `+0xab0` pointer, forwards `f_70004ab140` | I |
| `0x700112dae8` | tests field `+0xc` of `f_7000ab7244` result against 3 | I |
| `0x700112db48` | returns field `+0x68` of object at `+0x818` | I |
| `0x700112db60` | returns whether truncated field `+0x50` is zero | I |
| `0x700112db84` | calls `f_7000d80adc` on sub-object `+0x60`, stores bool | I |
| `0x700112dbbc` | returns int at `+0x88` selected by sign of `+0x788` field | I |
| `0x700112dbec` | returns int at `+0x80` selected by sign of `+0x788` field | I |
| `0x700112dc1c` | returns field `+0x90` of object at `+0x818` | I |
| `0x700112dc34` | returns byte `+0x171` of object at `+0x818` | I |
| `0x700112dc50` | compares argument int with `0x13` then scans via `f_70001db950` | I |
| `0x700112dd40` | compares argument int with `0x13` then scans via `f_70001db950` | I |
| `0x700112de30` | compares argument int with `0x13` then scans via `f_70001e23d8` | I |
| `0x700112df10` | tests global record `+0x10` for id `0xdb` | I |
| `0x700112df4c` | looks up `+0xda0` table by id from `+0x6a0` | I |
| `0x700112dffc` | looks up `+0xda0` entry by `+0x6a0` id, calls `f_700184abb4` | I |
| `0x700112e0bc` | returns bit 0 of global 16-bit field `+0x265b0` | I |
| `0x700112e0e0` | branches on `+0x2641c` below 2, returns 16-bit `+0x265b0` | I |
| `0x700112e154` | queries list `+0x128` via `f_7000d1b870`, then `f_7000d1f840` | I |
| `0x700112e1a8` | checks pointer `+0xfd0` and calls `f_7000a6d050` | I |
| `0x700112e200` | reads `+0x460` sub-object at `+0x1b0b0`, calls `f_70006aba54` | I |
| `0x700112e24c` | looks up `+0xda0` map via `f_700181cac4`, then `f_70006aba54` | I |
| `0x700112e298` | looks up `+0xda0` map via `f_700181cbdc`, then `f_70006aba54` | I |
| `0x700112e2e4` | tests masked bits of global 64-bit field `+0x2658c` | I |
| `0x700112e330` | large helper over many fields calling `f_700183f6e4` | I |
| `0x700112e608` | large helper over many fields calling `f_700183e8e0` | I |
| `0x700112e8e4` | compares field `+0x30` minus one with 14, selects value | I |
| `0x700112e910` | large helper reading `+0x1b0b0`, calls `f_700183f6e4` | I |
| `0x700112eb04` | iterates `+0x1b0b0` with argument array, calls `f_700183eafc` | I |
| `0x700112ec24` | checks pointer `+0x698` and calls `f_7000a6d050` | I |
| `0x700112ec74` | multi-step query with `f_7000edd844` and `f_700185be70` | I |
| `0x700112ee1c` | calls `f_7000ed2780` then `f_7000edd844`, stores result | I |
| `0x700112ee44` | calls `f_700185be70`, stores result if at most one | I |
| `0x700112ee80` | branches on `f_7001824b74`(`0x13`) equals 4, calls `f_700185bf90` | I |
| `0x700112f080` | branches on `f_7001824b74`(`0x13`) equals 4, calls `f_700185bf80` | I |
| `0x700112f280` | gets sub-object `+0x1b0b0` then calls `f_70018450e8` | I |
| `0x700112f2d4` | checks `+0x1b0b0` sub-object state against 3, calls `f_70018450e8` | I |
| `0x700112f354` | converts `+0x1b0b0` sub-object via `f_70018263f8`, calls `f_700183f6e4` | I |
| `0x700112f4a0` | converts `+0x1b0b0` sub-object, calls `f_700183eafc` | I |
| `0x700112f5e4` | converts `+0x1b0b0` sub-object, calls `f_700183f6e4` and `f_7001824f80` | I |
| `0x700112f728` | calls `f_7001a42fc0` and stores its low bit | I |
| `0x700112f750` | calls `f_70000a8ef0`, then reads global `+0x262f8` | I |
| `0x700112f7a0` | branches on `f_7001824b74`(`0x13`) equals 4, calls `f_70000a8e40` | I |
| `0x700112f7ec` | branches on `f_7001824b74`(`0x13`) equals 4, calls `f_7000dcfcd4` | I |
| `0x700112f840` | checks byte `+0x58` of `+0xab0` object, calls `f_700185bf90` | I |
| `0x700112fa40` | checks byte `+0x58` of `+0xab0` object, calls `f_700185bf80` | I |
| `0x700112fc40` | checks byte `+0x58` of `+0x798` object, calls `f_700185bf90` | I |
| `0x700112fe30` | checks byte `+0x58` of `+0x798` object, calls `f_700185bf80` | I |
| `0x7001130020` | gets `+0x1b0b0`, calls `f_70000a9f50` after `f_700181c83c` | I |
| `0x70011300a0` | huge routine looping over entries calling `f_700185c230` | I |
| `0x7001130c44` | reads global 32-bit field at `+0x26190` | I |
| `0x7001130c64` | null-checks `+0x460` and `+0x1b0b0` then calls `f_70018450e8` | I |
| `0x7001130cbc` | reads 16-bit `+0x32` of `+0xda8` object, calls `f_7001812c90`(2) | I |
| `0x7001130d04` | reads 16-bit `+0x32` of `+0xda8` object, calls `f_7001812c90`(4) | I |
| `0x7001130d4c` | looks up table at `+0x998` by id `+0x120` | I |
| `0x7001130e44` | looks up id `+0x120`, calls `f_700184aca0` then `f_70006aba54` | I |
| `0x7001130eec` | compares global counter at `0x2630c` plus one | I |
| `0x7001130f50` | converts `+0x1b0b0` sub-object value, calls `f_700183f6e4` | I |
| `0x7001131028` | tests bit 2 of global `+0x26584` then range-checks `+0x1a000` | I |
| `0x700113106c` | checks byte `+0x58` of `+0x798` object, calls `f_700183eafc` | I |
| `0x70011310ec` | compares `f_700183eafc` result with zero | I |
| `0x7001131160` | compares global `+0x262a4` with static `+0x26abc` field `+0x20` | I |
| `0x7001131198` | large helper over `+0x1b0b0`, calls `f_70004ab140` | I |
| `0x70011316a0` | large helper reading `+0x1b0b0`, calls `f_700183f6e4` | I |
| `0x7001131a64` | compares global field `+0x25eb8` with 18, returns index | I |
| `0x7001131ac4` | gets `+0x1b0b0` and calls `f_70018450e8` | I |
| `0x7001131b1c` | tests global record `+0x10` for id `0xdc` | I |
| `0x7001131b58` | large helper calling `f_70006e4a40` and five sibling routines | I |
| `0x7001131da8` | iterates `+0x1b0b0` sub-object calling `f_70006e8350` family | I |
| `0x7001131e58` | large helper over `+0x460`/`+0x1b0b0`, calls `f_700183e8e0` | I |
| `0x700113220c` | iterates `+0x1b0b0` with argument array, calls `f_700183eafc` | I |
| `0x7001132320` | very large routine branching on `f_7001824b74`(`0x13`), calls `f_700185c230` | I |
| `0x7001132b38` | checks `+0x1b0b0` then calls `f_70006ed0a0` | I |
| `0x7001132bf4` | returns bit 54 of global 64-bit field `+0x2658c` | I |
| `0x7001132c18` | returns bit 55 of global 64-bit field `+0x2658c` | I |
| `0x7001132c3c` | reads `+0x1b0b0` pointer, calls `f_7000e97dbc`, checks `+0xdb8` | I |
| `0x7001132d88` | checks `+0x1b0b0` pointer then calls `f_7000e8fdd0` | I |
| `0x7001132e50` | calls `f_700065c1f0` on `+0x1b0b0`, then `f_700183aa1c` | I |
| `0x7001132efc` | reads `+0x1b0b0`, calls `f_700185be70` and `f_7001812610` | I |
| `0x7001132ff0` | branches on `f_7001824b74`(`0x13`), converts via `f_70018263f8` | I |
| `0x7001133140` | reads `+0x1b0b0` and field `+0x120`, calls `f_700183aa1c` | I |
| `0x7001133240` | builds list with `f_7000edd6c0` and frees it | C |
| `0x7001133370` | reads `+0x1b0b0` entry index, calls `f_7000759cd4` | I |
| `0x70011334d0` | checks `+0x1b0b0` then calls `f_7000edd6c0` | I |
| `0x7001133550` | very large helper building array via `f_7000ed83f0` and `f_7000205b74` | I |
| `0x7001133b38` | virtual call through vtable slot `+0xb0` on `+0x798` object | I |
| `0x7001133ba8` | looks up `+0x1b0b0` then calls `f_7000767580` | I |
| `0x7001133c0c` | looks up `+0x1b0b0` then calls `f_7000767580` | I |
| `0x7001133c74` | reads `+0x1b0b0`, calls `f_70006ed0a0` and `f_700075a4a0` | I |
| `0x7001133dac` | looks up `+0x1b0b0` then calls `f_7000768334` | I |
| `0x7001133e20` | computes via `f_700185be70` then calls `f_7000767844` | I |
| `0x7001133f38` | looks up `+0x1b0b0` then calls `f_70007679b4` | I |
| `0x7001133f98` | reads `+0x1b0b0`, calls `f_70007697c4` and `f_70007697a0` | I |
| `0x7001134050` | looks up `+0xda0` table, calls `f_7001860258` and `f_7001860324` | I |
| `0x700113411c` | converts `+0x1b0b0` value via `f_700183f6e4` and `f_700183eafc` | I |
| `0x7001134178` | converts `+0x1b0b0` value via `f_700183f6e4` and `f_700183e8e0` | I |
| `0x70011341d4` | tests `f_700185c230` result below 2 on `+0x1b0b0` | I |
| `0x7001134258` | reads `+0x1b0b0`, calls `f_7000e57048` | I |
| `0x7001134320` | large helper branching over `f_70006e2f54` and `f_70006e1d48` entries | I |
| `0x7001134910` | large helper iterating entries with `f_70006e1d48` and `f_70006e8900` | I |
| `0x7001134cd0` | reads `+0x1b0b0`, calls `f_7000767844` | I |
| `0x7001134d40` | computes index via `f_700185be70` then calls `f_7000767844` | I |
| `0x7001134e50` | looks up id `+0x120` and calls `f_700183aa1c` | I |
| `0x7001134f44` | virtual call through vtable slot `+0xb0` on `+0x798` object | I |
| `0x7001134fb4` | returns field `+0x94` of object at `+0x818` | I |
| `0x7001134fcc` | calls `f_70003fe200` and stores its low byte | I |
| `0x7001134ff4` | branches on `f_7001824b74`(`0x13`) equals 4, reads `+0xb0a8` | I |
| `0x700113506c` | reads `+0x1b0b0`, calls `f_70006e2e00` and `f_7000764a20` | I |
| `0x700113513c` | returns int element at `+0x26358` indexed by `+0x788` value | I |
| `0x700113516c` | returns int element at `+0x26350` indexed by `+0x788` value | I |
| `0x700113519c` | looks up `+0xda0` map, converts via `f_700183f6e4` | I |
| `0x70011351f4` | reads int from `+0x26358` array using `+0x788` index | I |
| `0x7001135224` | iterates `+0xda0` lookups comparing 16-bit `+0x98` ids | I |
| `0x7001135454` | looks up `0xffff` in `+0xda8` table, returns 16-bit `+0x32` | I |
| `0x70011354c0` | looks up id from `+0x6a0` in `+0xda0` map, calls `f_700185bc90` | I |
| `0x7001135624` | looks up `+0xda0` map via `f_700181cbdc`, converts value | I |
| `0x7001135680` | reads 16-bit `+0x32` of `+0xda8` object, calls `f_7000651f40` | I |
| `0x70011356e0` | looks up id `+0x6a0` in `+0xda0` map, calls `f_700185bc90` | I |
| `0x70011357f8` | looks up id, reads `+0xc` id, calls `f_7001862594` | I |
| `0x7001135870` | looks up id `+0x788` in `+0xda0` map, calls `f_700185bc90` | I |
| `0x7001135988` | looks up id, reads `+0xc` id, calls `f_7001862710` | I |
| `0x7001135a00` | builds list from `+0x6a0` id, calls `f_70007637a0` | I |
| `0x7001135c00` | builds list from `+0x788` id, calls `f_70007639d0` | I |
| `0x7001135df8` | branches on `f_7001824b74`(`0x13`) equals 4, calls `f_7000413e14` | I |
| `0x7001135e40` | large helper converting many fields calling `f_700183f6e4` | I |
| `0x7001136134` | branches on `f_7001824b74`(`0x13`) equals 4, reads `+0xb0a8` | I |
| `0x70011361b4` | looks up `+0xda0` map, then calls `f_70018450e8` | I |
| `0x7001136208` | reads global 32-bit field at `+0x26330` | I |
| `0x7001136228` | tests float at global`+0x25dcc` above zero, stores 1 | I |
| `0x7001136270` | branches on `f_7001824b74`(`0x13`) equals 4, calls `f_70003fe980` | I |
| `0x70011362c8` | branches on `f_7001824b74`(`0x13`) equals 4, calls `f_7000400020` | I |
| `0x700113633c` | branches on `f_7001824b74`(`0x13`) equals 4, calls `f_7000400020` | I |
| `0x70011363d0` | branches on `f_7001824b74`(`0x13`) equals 4, calls `f_70003ff400`(5) | I |
| `0x7001136414` | reads id `+0xc` from `+0x788` lookup, calls `f_7000766a10` | I |
| `0x700113646c` | branches on `f_7001824b74`(`0x13`) equals 4, walks `+0xb0a8` sub-object | I |
| `0x7001136540` | returns bit 2 of global 16-bit field `+0x265b0` | I |
| `0x7001136564` | looks up `+0x6a0` id in `+0xda0` map via `f_700181c784` | I |
| `0x70011365c4` | compares `f_7000e81880` result to 2 on `+0x468` object | I |
| `0x7001136614` | reads [x`+0xb30`] after `f_7000d2cda4`, calls `f_7000d6d83c` | I |
| `0x70011366e0` | reads `+0x1b0b0` and accumulates, calls `f_700065c1f0` | I |
| `0x700113687c` | tests global record `+0x10` for id `0xdd` | I |
| `0x70011368b8` | tests global record `+0x10` for id `0xde` | I |
| `0x7001136900` | large helper walking `+0x6c0` list, calls `f_7001864f28` | I |
| `0x7001136cd0` | branches on `f_7001824b74`(`0x13`), calls `f_7001864fe4` and `f_700079f8e4` | I |
| `0x7001136e68` | looks up `+0xda0` entry, converts calling `f_700183f6e4` | I |
| `0x7001136f90` | looks up `+0xda0` entry, converts calling `f_700183f6e4` | I |
| `0x70011370bc` | reads `+0xda0` entry via `f_700181cbdc`, calls `f_7001824f80` | I |
| `0x70011371e0` | branches on `f_7001824b74`(`0x13`) equals 4, calls `f_700040cda4` | I |
| `0x7001137220` | looks up `+0xda0` entry, forwards to `f_7000edd6c0` | I |
| `0x7001137270` | looks up `+0xda0` entry via `f_700181cac4`, forwards `f_7000edd6c0` | I |
| `0x70011372c0` | builds record array then sorts it with qsort | C |
| `0x7001137640` | builds record array then sorts it with qsort | C |
| `0x70011379c0` | fills float array with -1.0 then sorts with qsort | C |
| `0x7001137c80` | fills float array with -1.0 then sorts with qsort | C |
| `0x7001137f38` | combines bits 4 and 5 of global 16-bit field `+0x265b0` | I |
| `0x7001137f78` | returns bit 3 of global 16-bit field `+0x265b0` | I |
| `0x7001137f9c` | branches on `f_7001824b74`(`0x13`), calls `f_70006e3ee4` and `f_70006e7b4c` | I |
| `0x70011380a0` | scans `+0x6a0` id list via `f_70001db950` and `f_700181cbdc` | I |
| `0x70011381e8` | reads `+0x1b0b0`, calls `f_700076e640` and `f_700184aca0` | I |
| `0x70011383d0` | reads `+0x1b0b0`, calls `f_700076e640` | I |
| `0x7001138500` | compares global `+0x26438` with static `+0x26c50` field `+0x20` | I |
| `0x7001138538` | reads global 32-bit field at `+0x263cc` | I |
| `0x7001138558` | branches on `f_7001824b74`(`0x13`) equals 4, calls `f_700043dfa0` | I |
| `0x70011385cc` | looks up `+0xda0` map via `f_700181cac4`, converts entry | I |
| `0x7001138700` | looks up `+0xda0` map via `f_700181cac4`, converts entry | I |
| `0x7001138834` | looks up `+0xda0` entry, compares 16-bit `+0x98` id | I |
| `0x70011388c0` | looks up `+0xda0` entry via `f_700181cbdc`, calls `f_70004ab140` | I |
| `0x7001138954` | looks up `+0xda0` entry, calls `f_7001824f80` | I |
| `0x7001138a5c` | looks up `+0xda0` entry, compares 16-bit `+0x98` id | I |
| `0x7001138ae8` | reads global `+0x25eb8` and calls `f_7001843da0`, `f_700183bb94` | I |
| `0x7001138b78` | reads list `+0x790`, calls `f_7000d6b0b8` and `f_70017651d0` | I |
| `0x7001138c14` | compares `f_70007682ec` result for `+0x6a0` id with 2 | I |
| `0x7001138c5c` | compares `f_70007682ec` result for `+0x788` id with 2 | I |
| `0x7001138ca4` | queries `+0x6a0` id via `f_70007677fc` and `f_70007682ec` | I |
| `0x7001138d1c` | queries `+0x788` id via `f_70007677fc` and `f_70007682ec` | I |
| `0x7001138d94` | queries `+0x6a0` id via `f_7000767820` and `f_70007682ec` | I |
| `0x7001138e0c` | queries `+0x788` id via `f_7000767820` and `f_70007682ec` | I |
| `0x7001138e84` | reads `+0x6a0` list and global `+0x2615c`, calls `f_7000e57048` | I |
| `0x7001138f34` | reads table pointer at `+0x6a0` and writes result id to *`x0` | I |
| `0x7001138fe0` | tests field `+0x478` against `0x1b`, stores bool to *`x0` | I |
| `0x7001138ffc` | compares field `+0x38` with `f_7000d1e798` return, stores bool | I |
| `0x7001139038` | tests field `+0x40` of object `+0x818` equal to 2 | I |
| `0x7001139058` | range-checks `f_70003ff01c` result minus `0x87` against `0x12` | I |
| `0x7001139090` | maps `f_70003ff01c` code `0x87`..`0x99` through `f_70018450e8` table | I |
| `0x700113913c` | switch over `f_70003ff01c` code range `0x87`..`0x99`, builds value | I |
| `0x7001139264` | calls `f_70003fddc4`(*`x1`) and stores low 16 bits | I |
| `0x7001139290` | null-checks singleton `+0xda8`, returns 16-bit field `+0x32` | I |
| `0x70011392e4` | calls `f_7001824b74`(0xd) and stores result to *`x19` | I |
| `0x7001139310` | reads `+0x620` object, calls five helpers to build result | I |
| `0x7001139408` | tests low byte of `f_7000424ee8` result equal to `0xff` | I |
| `0x7001139440` | reads slot `+0x1b0a8` of `+0x620` object, returns pointer or zero | I |
| `0x70011394fc` | returns byte `+0x3c` of object at `+0x818` as dword | I |
| `0x7001139514` | iterates list from `+0x788` calling `f_700181cbdc` per element | I |
| `0x70011395a8` | iterates list from `+0x6a0` calling `f_700181cac4` per element | I |
| `0x700113963c` | dispatches slot `+0x1b0b0` of `+0x620` object via `f_7000edd6c0` | I |
| `0x700113969c` | returns low bit of `f_7000ed678c` result | I |
| `0x70011396c4` | returns low bit of `f_7000ed67bc` result | I |
| `0x70011396ec` | calls `f_700041b36c`(*`x1`,*`x2`) and stores low bit | I |
| `0x7001139720` | reads table entry at `+0x9e4`, dispatches through six helpers | I |
| `0x7001139870` | second `+0x9e4` table reader dispatching through six helpers | I |
| `0x70011399b8` | tests slot `+0x1b0b0` of `+0x460` object, calls `f_70018450e8` | I |
| `0x7001139a10` | fetches `+0x1b0b0` slot then forwards to `f_7000edd2bc` | I |
| `0x7001139a84` | fetches `+0x1b0b0` slot then forwards to `f_7000edd1b0` | I |
| `0x7001139afc` | passes `+0x1b0b0` slot as third argument to `f_7000e56fd0` | I |
| `0x7001139b54` | reads `+0x620` object, six-helper dispatch, 127-op body | I |
| `0x7001139d9c` | tests `+0x1b0b0` slot of `+0x460` object, invokes `f_70018450e8` | I |
| `0x7001139df4` | second `+0x1b0b0` slot test on `+0x460` object | I |
| `0x7001139e4c` | indexes `+0x1b0b0` slot by 16-bit `+0x130` subindex | I |
| `0x7001139ea0` | large `+0x620` dispatch calling `f_700065c1f0` and `f_700183aa1c` | I |
| `0x700113a03c` | returns `+0x1b0b0` slot or falls back to `f_70006b39f8` | I |
| `0x700113a088` | tests `f_7001824b74`(`0x13`) low byte equal to 4 | I |
| `0x700113a100` | switch on `f_7001824b74`(`0x13`) code calling four f_70004xxxx helpers | I |
| `0x700113a26c` | if `f_700041b36c` bit0 set, calls `f_700041fa3c` and `f_700041f084` | I |
| `0x700113a2f0` | sign-extends bit 7 of `f_700042a700` result into *`x19` | I |
| `0x700113a31c` | switch on `f_7001824b74`(`0x13`) code using `f_700042a7b4`/`f_700042a700` | I |
| `0x700113a560` | reads 16-bit `+0x32` and forwards to `f_7000651f40` | I |
| `0x700113a5b0` | queries `f_700181cac4`(`+0xda0`) then walks list at `+0xab8` | I |
| `0x700113a6b0` | scans `+0xab8` array of 3-word entries comparing float `+0x6a0` | I |
| `0x700113a7b0` | scans `+0x420` array and converts best float to int | I |
| `0x700113a8d4` | checks byte `+0x128` of `+0x6b8` object, calls `f_7000408058` | I |
| `0x700113aa20` | scans `+0xab8` array comparing a float, twin of `0x700113a6b0` | I |
| `0x700113ab20` | guarded by `f_70000a7fb0`, runs 181-op `f_70008e0510` path | I |
| `0x700113adec` | returns bit 0 of `f_70008e1b3c` when `f_70008e0510` non-null | I |
| `0x700113ae28` | null-guarded `f_70008e0510`/`f_70008e1b3c` query, stores bool | I |
| `0x700113ae8c` | null-guarded query storing result via `f_70008d5e8c` | I |
| `0x700113af00` | `f_7001824b74`(`0x13`)=4 path calling `f_700044b304` and `f_700044b1e0` | I |
| `0x700113b030` | guarded `f_70000a7fb0` path calling `f_700184ad00` after `f_70008e0510` | I |
| `0x700113b228` | gets `+0x1b0a8` slot, calls `f_70006b8d0c` with argument 3 | I |
| `0x700113b338` | gets `+0x1b0a8` slot, calls `f_70006b8860` with argument 0 | I |
| `0x700113b448` | `f_7001824b74`(`0x13`)=3 path into `f_700076b9a4`/`f_700076b958` | I |
| `0x700113b508` | checks `+0x125` flag on two singletons then dispatches `f_700066c9d0` | I |
| `0x700113b63c` | builds value via `f_70006e948c`, `f_700065e9e4` after `f_7001824b74`(`0x13`) | I |
| `0x700113b8ac` | builds value via `f_70006e959c`, `f_700065eadc` after `f_7001824b74`(`0x13`) | I |
| `0x700113ba5c` | `f_7001824b74`(`0x13`)=4 then `f_70006e948c` with `f_700183e8e0` | I |
| `0x700113bb58` | `f_7001824b74`(`0x13`)=4 then `f_70006e959c` with `f_700183eafc` | I |
| `0x700113bc54` | `f_7001824b74`(`0x13`)=4 then `f_7000420c0c` with two helpers | I |
| `0x700113bcdc` | calls `f_700183eafc` on `+0x1b0a8` slot of `+0x460` object | I |
| `0x700113bd58` | reads `+0x620` object, calls `f_70006b8860` and `f_70006b9048` | I |
| `0x700113be38` | `f_7001824b74`(`0x13`)=4 then reads `+0x460` slot value | I |
| `0x700113bea0` | `f_7001824b74`(`0x13`)=4 then `f_7000425160` on `+0x1b0a8` slot | I |
| `0x700113bf70` | 43 KB vtable slot 8 body allocating with operator new[] and free | C |

</details>
<details>
<summary><code>0x7001140000</code> – <code>0x700117ffff</code> · 196 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001146c90` | decoder-buffer init (ABI `0x209`) then decode through `f_7001146d50` | I |
| `0x7001146fa0` | calls `f_70011468b0` then packs four sub-struct pointers from `x8` | I |
| `0x7001147020` | validates crop rectangle in `x0`..`x5` and returns bool | I |
| `0x7001147060` | parses first header dwords, rejecting sizes >= `0x20` | I |
| `0x7001147640` | returns 0 below `x1`=5 else reads byte at `x8` | I |
| `0x7001147740` | allocates `0x170` bytes then initialises via `f_700115ab40` | I |
| `0x700114ab20` | memset-clears struct at `x1+0x28` then runs decode steps | C |
| `0x700114b220` | allocates `0xbd0` bytes then parses fields at `+0xc25` | I |
| `0x700114b930` | reads 1-bit and 6-bit fields into `+0x50` and `+0x54` | I |
| `0x700114bad0` | parses 2-bit header fields into struct at `+0x10` | I |
| `0x700114bbc0` | probability table init from `+0xb10`/`+0xb58` counts with memset | I |
| `0x700114de80` | row decode driver over worker at `+0x38` calling `f_7001147060` | I |
| `0x700114e390` | frees `+0x50` pointer of object at `+0x38` and clears it | C |
| `0x700114e3c0` | computes row base plus stride*row then calls `f_7001161880` | I |
| `0x700114e430` | copies decoded rows with memcpy from struct at `x1` | C |
| `0x700114e670` | row emit setup via `f_7001191840` then 442-op copy loop | I |
| `0x700114ee30` | loops rows counted at `+0x98` calling `f_7001191430` | I |
| `0x700114f2e0` | row loop with stride `0x103a` calling `f_7001191430`/`f_7001191560` | I |
| `0x7001150a60` | parses 7-bit field and stores negated value at `+0x18` | I |
| `0x7001153290` | parses crop/scale header, validates rectangle via `f_7001147020` | I |
| `0x7001153530` | versioned decoder-buffer init accepting `0x200`..`0x2ff`, zeroes fields | I |
| `0x70011535b0` | validates field `+0x0` in 0xb..0xc, returns error code 2 | I |
| `0x7001153700` | loops `x1` entries, one udiv32 by `x12` each, byte writes | I |
| `0x7001153800` | loops `x2` entries, one udiv32 by `x11` each, byte loads | I |
| `0x7001153cc0` | fills `x2` rows with `0x1111` pattern stepping `x8` bytes | I |
| `0x7001153d60` | expands `x3` bytes into opaque 32-bit pixels with `0xff` alpha | I |
| `0x7001153db0` | returns 1 when all `x1` bytes equal `0xff` | I |
| `0x7001153de0` | scans `x1` bytes for one not `0xff`, returns 1 | I |
| `0x7001153e20` | walks `x1` bit flags storing paired pointers at `+0xc0` | H |
| `0x7001153f10` | branches on mode `x1` and processes `x3` items with SIMD | H |
| `0x7001154380` | 8-byte unrolled compare over `x2` bytes returning flag | H |
| `0x70011545d0` | byte loop over `x2` handling 8-byte blocks and short tail | H |
| `0x7001154790` | byte loop over `x2` with 8-byte unroll and mask combine | H |
| `0x70011549d0` | fills `x2` bytes with a computed byte in 16-byte blocks | I |
| `0x7001154a70` | returns whether first argument equals 6, then long tail | I |
| `0x70011552a0` | virtual call through `+0x148` then tail-dispatch to second entry | I |
| `0x70011552f0` | calls virtual `+0x150` only when 16-bit field at `x0` non-zero | I |
| `0x7001155390` | byte deblocking filter reading +`-0x20` and +-1 neighbours, writes dwords | I |
| `0x7001155410` | filter row producing one byte at `x0+0x23` from 5 neighbours | I |
| `0x7001155500` | filter row producing byte at `x0+0x63` from 5 neighbours | I |
| `0x70011555f0` | filter row producing byte at `x0+0x61` with doubled weights | I |
| `0x70011556e0` | filter row writing bytes at `x0`, `+0x41` and `+0x23` | I |
| `0x7001155780` | packs three 16-byte vectors into struct at `x8` | I |
| `0x7001155c30` | SIMD filter loading two 16-byte rows at `x0`, storing to `x1` | I |
| `0x7001155e30` | SIMD filter with `0x8a8c` multiply writing back at `x1` | I |
| `0x7001155ef0` | SIMD filter reading rows at `x1`, `+0x20`, `+0x40` and shifting | I |
| `0x7001155f40` | SIMD add/sub of two 16-byte rows into `x1+0x80` and `+0x1e0` | I |
| `0x7001156040` | SIMD 16-byte filter storing three rows around `x0` | I |
| `0x70011561d0` | SIMD filter over rows spaced `x10`/`x9` with XOR combine | I |
| `0x7001156550` | SIMD filter with `0x80`/`0x90` bias constants, strided stores | I |
| `0x70011569a0` | large SIMD filter saving v8-v11 over rows at `x0`/`x1` | I |
| `0x7001156db0` | SIMD row shuffle using `x2` stride, stores two 8-byte halves | I |
| `0x7001156fe0` | SIMD 8-byte row combine with `x2`-derived offsets | I |
| `0x70011571b0` | SIMD filter on rows at `x9`/`x10` storing to `x1`-3 and `x1` | I |
| `0x70011574b0` | SIMD filter over `x0` rows storing to `x0` and `x16`+`x12` | I |
| `0x7001157720` | SIMD 3-row XOR filter with `0x80` bias, stores block | I |
| `0x70011577c0` | SIMD filter zeroing rows and storing strided 16-byte results | I |
| `0x7001157990` | SIMD filter XORing rows with `0x80` constant into `x11` and `x9` | I |
| `0x7001157b40` | SIMD filter broadcasting byte `x2` across rows | I |
| `0x7001157e10` | horizontal byte-sum filter, clears dwords at `+0x20`/`+0x40`/`+0x60` | I |
| `0x7001157e60` | horizontal filter writing packed bytes, sets `+0x40` to 3 | I |
| `0x7001157ed0` | horizontal add of three byte rows, clears result slots | I |
| `0x7001157f00` | builds packed byte rows, sets counts at `+0x0` and `+0x40` | I |
| `0x7001157f70` | horizontal add storing counts 1 and 2 at `+0x20`/`+0x40` | I |
| `0x7001157fb0` | 16-byte row filter storing vectors at `+0x1a0`..`+0x1e0` | I |
| `0x7001158090` | filter loading four rows via sl_ldr, storing at `+0x1c0`/`+0x1e0` | I |
| `0x7001158270` | splat-copies one 16-byte value over a `0x200`-byte block | I |
| `0x70011582c0` | loads each row at `x0`+`-0x20` and stores 16-byte vectors | I |
| `0x7001158390` | vertical byte filter summing rows +`-0x20` into `+0x1a0`..`0x1e0` | I |
| `0x7001158460` | averages 16 bytes and splats result over the block | I |
| `0x70011584c0` | fills a `0x200`-byte block with `0x80` bytes | I |
| `0x7001158510` | horizontal filter producing 8-byte results per row slot | I |
| `0x7001158590` | loads four rows via sl_ldr, stores 8-byte results at `+0xa0`..`0xe0` | I |
| `0x7001158650` | copies one 8-byte value into eight row slots | I |
| `0x7001158680` | loads four rows and stores 8-byte results with count 1 | I |
| `0x70011586f0` | adds four byte rows horizontally into `+0xa0`/`+0xc0`/`+0xe0` | I |
| `0x7001158760` | average-and-splat of 16 bytes with 3-bit shift | I |
| `0x70011587a0` | fills `0xe0` bytes with `0x80` then aborts via `f_7001c1fef0` | I |
| `0x7001158930` | loops `x3` entries reading byte `x10` and filling a struct | H |
| `0x7001158a40` | adds two byte rows per pixel into `x2`, long tail | I |
| `0x7001159b30` | empty 16-byte stub with no operations | H |
| `0x7001159b40` | byte-shuffles four dwords around `x1` into one packed word | I |
| `0x7001159e90` | byte-swaps `x1` dwords (ROR 8) into `x2` | I |
| `0x7001159ed0` | packs dword from `x1` and byte from `x0` into 3 bytes | H |
| `0x700115a870` | unpacks `x1` dwords into 4-byte pixels at `x2` | I |
| `0x700115a8b0` | unpacks dwords into 2-byte pixels with nibble merge | I |
| `0x700115a8f0` | unpacks dwords into 2-byte pixels using ROR 5 | I |
| `0x700115a930` | unpacks dwords to bytes writing at `x2` | I |
| `0x700115aed0` | merges dwords with `0xff00ff` masks into `x3` | H |
| `0x700115af70` | blends two dword rows using `0xff00ff` masks | H |
| `0x700115ba00` | stores `x5`-derived block count at `x9` and `x10`, tail remainder | I |
| `0x700115bc00` | horizontal add of four dwords at `x1` plus scalar `x0` | I |
| `0x700115bc20` | horizontal add of four dwords at `x1`-4 plus scalar | I |
| `0x700115bc40` | horizontal add of four dwords at `x1` with scalar `x0` | I |
| `0x700115bc60` | 4-pixel hadamard difference with saturation to bytes | I |
| `0x700115bca0` | 4-block loop then jump through `LD64[x9+0x0]` | I |
| `0x700115bd10` | 4-block loop then jump through `LD64[x9+0x8]` | I |
| `0x700115bda0` | 4-block loop then jump through `LD64[x9+0x10]` | I |
| `0x700115be10` | 4-block loop then jump through `LD64[x9+0x18]` | I |
| `0x700115be80` | 4-block loop then jump through `LD64[x9+0x20]` | I |
| `0x700115bef0` | 4-block loop then jump through `LD64[x9+0x28]` | I |
| `0x700115bfc0` | 4-block loop then jump through `LD64[x9+0x30]` | I |
| `0x700115c070` | 4-block loop then jump through `LD64[x9+0x38]` | I |
| `0x700115c120` | 4-block loop then jump through `LD64[x9+0x40]` | I |
| `0x700115c1a0` | 4-block loop then jump through `LD64[x9+0x48]` | I |
| `0x700115c220` | 4-block loop then jump through `LD64[x9+0x50]` | I |
| `0x700115c2f0` | 4-block loop then jump through `LD64[x9+0x58]` | I |
| `0x700115c400` | 4-block loop then jump through `LD64[x9+0x60]` | I |
| `0x700115c4e0` | bulk loop then tail-call `f_700115a830` by `x1` low nibble | I |
| `0x700115c6c0` | 16-byte block copy loop then tail `f_7001159e90` | I |
| `0x700115c720` | 4-block loop then tail-call `f_7001159ed0` | I |
| `0x700115d330` | calls `f_700115d370`, returns `0x20` or `0x18` by null test | I |
| `0x700115d670` | row convert loop at `x3`+3 with coefficient `0x4a85` | I |
| `0x700115d770` | row convert loop at `x3`+2 with coefficient `0x4a85` | I |
| `0x700115d860` | second row convert variant at `x3`+2 with `0x4a85` | I |
| `0x700115d950` | row loop at `x3`+3 with `0xff` alpha mask | I |
| `0x700115da50` | row convert loop at `x3`+1 packing RGB with `0x4a85` | I |
| `0x700115db50` | second row convert variant at `x3`+1 with `0x4a85` | I |
| `0x700115dc60` | compares `+0xb28` pointer with `+0xe8` cache, then long inlined setup | I |
| `0x7001161880` | loops `x27` = `LD32[sp+0x60]` entries doing row work | I |
| `0x7001161950` | caches `+0xb38` pointer and fills struct at `+0x108` | I |
| `0x70011619d0` | reads 4-byte pixels, writes bytes at `x2` using halved count | H |
| `0x7001161bf0` | averages 16-bit sample pairs at `x0` using scale `x10` into bytes | H |
| `0x7001161ec0` | YUV-to-RGB row convert with `0x4a85`/`0x6625`/`0x379a` coefficients | I |
| `0x70011620e0` | YUV-to-RGB row variant processing 4 pixels per iteration | I |
| `0x7001162310` | YUV-to-RGB row using `0x811a`/`0x4515` coefficients (BGR order) | I |
| `0x7001162530` | YUV-to-BGR row variant processing 4 pixels per iteration | I |
| `0x7001162760` | YUV-to-RGB row variant with `0x6625`/`0x379a`, 4-pixel blocks | I |
| `0x7001162990` | YUV-to-RGB row processing 2-pixel blocks with `0x4a85` | I |
| `0x7001162bf0` | YUV-to-RGB row, 2-pixel blocks with `0x6625` weights | I |
| `0x7001162e60` | 16-bit RGB pack from dwords, coefficient `0x41c7`, writes `x1` | I |
| `0x7001162ec0` | same 16-bit pack but reading byte at `x0`+1 | I |
| `0x7001162f20` | same 16-bit pack variant reading from `x0`+2 | I |
| `0x7001162ff0` | 8-pixel block YUV-to-RGB16 conversion with `0x41c7` | I |
| `0x70011630d0` | second 8-pixel block YUV-to-RGB16 conversion | I |
| `0x70011631b0` | third 8-pixel block YUV-to-RGB16 conversion variant | I |
| `0x7001163290` | 16-pixel block dispatcher tail-calling `f_70011619d0` | I |
| `0x7001163390` | writes a three-word record through the pointer at `+0x550` | I |
| `0x7001163540` | fills 4 u16 lanes with the `0x3ff0` constant, stores u16 at `x10` | I |
| `0x7001163630` | truncates count `x3` to a multiple of 8 and writes a u16 | I |
| `0x7001163720` | writes 4 u16 lanes at `x4`+`x15` for `x2` elements | I |
| `0x7001163880` | validates tag `0x200` and zeroes 16-byte fields at `+0xd0`/`+0xe0`/`+0xf0` | I |
| `0x7001163910` | frees the pointer at `+0xe8` then tail-calls `f_70011639f0` | I |
| `0x70011639f0` | reads count `+0x4` and buffer `+0xe0`, frees, tail `f_70011678c0` | I |
| `0x7001163b50` | frees buffers at `+0xe0` and `+0xe8` and forwards to `f_70011639f0` | I |
| `0x7001163ca0` | appends `x1` bytes to the `+0x68` buffer, reallocating on overflow | I |
| `0x7001163d60` | entry wrapper: `x2`=`0x20f`, runs `f_7001164440` then `f_7001164b30` and `f_70011679a0` | I |
| `0x7001163f10` | same wrapper but picks `f_7001164c30` as the row copy routine | I |
| `0x70011640c0` | wrapper variant taking a float lane in v0 before `f_7001164b30` | I |
| `0x7001164280` | clears `+0x20`, stores `+0x18` and tail-calls `f_7001164540` | I |
| `0x7001164540` | validates: float at `+0x4` positive, `+0x10` non-negative, returns 1 | I |
| `0x70011646c0` | reads `+0x0`, `+0x8` and buffer `+0x48`, calls `f_70011539c0` | I |
| `0x70011647b0` | maps the 2-bit selector `x1`&3 to mode 4 or `f_7001164d20` | I |
| `0x7001164810` | second selector path: `+0x48` buffer to `f_7001164d20`, stores `+0x88` | I |
| `0x70011679a0` | decode setup: `f_7001164540` check, clears `+0x88`, drives `f_700116d530` | I |
| `0x7001167ff0` | computes a log10-based level from the `+0x80` field | I |
| `0x7001168280` | frees the container at `+0x1f0`, returns the `f_70011880f0` result | I |
| `0x70011682c0` | guards on the `+0x0` flag and forwards `+0xc` to `f_70011539c0` | I |
| `0x7001168350` | large 5603-op decode routine ending in an assert at line `0x25` | I |
| `0x700116d950` | allocates an `x1`*`x2` table, tests `+0x58`, then zeroes the object | I |
| `0x700116eae0` | clears 24 bytes at `x2`, reads `+0x3d8`, returns a float | I |
| `0x700116ec20` | swaps red and blue bytes of `x1` packed RGBA words in place | I |
| `0x700116ec60` | alpha-multiplies `x2` pixels using the byte at `x0` | I |
| `0x700116ecd0` | accumulates a running sum into 32-bit words at `x5` over `x2` rows | I |
| `0x700116edc0` | row and column loop with 4-byte stride accumulating into `x3` | I |
| `0x700116ee50` | variable shift and mask helper over `x2` bits, assert `0x14a` | I |
| `0x7001170000` | returns a double accumulator selected by the parity of `x1`-2 | I |
| `0x7001170090` | sums doubles from `x0` and `x1` over `x2`-4 entries | I |
| `0x70011700f0` | reads the `+0x3d8` table and narrows a double to float | I |
| `0x7001170270` | reads the count at `+0x0` and branches when `x1` equals 2 | I |
| `0x70011704b0` | compares two length fields at `+0x0` with element size `x2` | I |
| `0x7001170720` | computes a running prefix sum of `x3` words into `x2` | I |
| `0x70011707b0` | computes an in-place prefix sum over `x2` words at `x1` | I |
| `0x7001170830` | scans `x2` words comparing arrays `x8` and `x1`, returns the match | I |
| `0x7001170880` | averages two packed byte arrays into `x3` word by word | I |
| `0x7001170920` | scans 32-bit words backwards and stores through the `+0x470` table | I |
| `0x70011712a0` | pattern-fills `x1` bytes with 128-bit stores then tails `f_700116ec20` | I |
| `0x7001171300` | copies `x2` bytes four at a time, tail to `f_700116ec60` | I |
| `0x7001171e30` | virtual dispatch through `+0x440` then builds the result object | I |
| `0x7001174550` | matches the `+0x20` cached object's `+0x10` field before `f_7001191780` | I |
| `0x7001178ae0` | frees the `+0x8018` block, clears it, tail-calls `f_7001179030` | I |
| `0x7001179030` | bulk decode copy with memcpy, 1060 ops, assert at `0x156` | I |
| `0x700117a250` | stores `x1` at `+0x14c` and returns 1 when below one | I |
| `0x700117cd10` | lays out four sub-buffers at `+0x8` from `x1`, tails `f_7001167930` | I |
| `0x700117ced0` | frame loop: context at `+0x28`, rows copied with memcpy | I |
| `0x700117dd60` | copies a row with memcpy and decrements the `+0x14c` counter | I |
| `0x700117e310` | splats byte `x1` across a 32-bit pixel and sets `+0x38` flags | I |
| `0x700117e370` | copies two 32-bit fields from `x1` and clears `+0x30` flags | I |
| `0x700117e3d0` | sets bits 2-3 of the byte at `+0x30` from `x1` | I |
| `0x700117e3f0` | sets bit 4 of the byte at `+0x30` from `x1` | I |
| `0x700117e410` | sets bits 5-6 of the byte at `+0x30` from `x1` | I |
| `0x700117e430` | initialises the frame context at `+0x78`/`+0x80` and fields `+0xbc` | I |
| `0x700117e610` | expands bytes through the `+0x5a8` length table into the `+0x78` buffer | I |
| `0x700117f050` | forwards to the virtual method at `+0xf78` with the `+0x168` argument | I |
| `0x700117f0a0` | forwards to the virtual method at `+0xf80` with the `+0x188` argument | I |
| `0x700117f0f0` | frame driver: context `+0x28`, calls `f_700117e430`/`f_700117e610`/`f_7001186da0` | I |

</details>
<details>
<summary><code>0x7001180000</code> – <code>0x70011bffff</code> · 305 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001181370` | clears the `0x108`-stride table at `+0xe20` and tails `f_7001182c80` | I |
| `0x70011822b0` | copies the `0x13`-entry table from `+0x28` and calls `f_7001182530` | I |
| `0x7001182530` | builds a 3-entry table from `+0x4c8`, assert at `0x79` | I |
| `0x70011831a0` | clamps the value at `+0x4` to at least /`+0x0`/ | I |
| `0x70011839c0` | forwards to the virtual method at `+0x290` with `+0x4` pointers | I |
| `0x7001183a10` | averages a 3x3 byte neighbourhood into `+0x6c5` and `+0x6a7` | I |
| `0x7001184130` | sums five bytes at `x2` and stores 16-byte results at three pointers | I |
| `0x7001184890` | sums four bytes and stores lanes at `+0x498`/`+0x4b8`/`+0x4d8`/`+0x4f8` | I |
| `0x7001185510` | sums scattered bytes of `x0` and stores the total at `x1+0xc` | I |
| `0x7001185720` | clears `0x800` u16 entries in both `x0` and `x1` arrays | I |
| `0x70011857e0` | copies four 32-bit fields with `0x20` stride to `x1` | I |
| `0x7001185810` | copies four 16-byte blocks and links them through `+0x2e0` | I |
| `0x7001185960` | reorders 16 bytes of `x1` into u8 lanes and stores at `x2` | I |
| `0x7001185b70` | adds four 32-bit vectors pairwise and stores two 16-byte results | I |
| `0x7001185cc0` | zero-extends six 16-bit vectors and stores the result at `x1` | I |
| `0x7001185db0` | computes packed absolute differences of four 32-bit vectors | I |
| `0x7001185ea0` | copies `0x80`-byte rows of 16-byte blocks from `x2` | I |
| `0x7001185fd0` | clears six 16-byte temporaries and calls `f_70011831a0` | I |
| `0x7001186300` | accumulates absolute differences over `0x200` bytes and returns 1 | I |
| `0x7001186350` | accumulates absolute differences over `0x100` bytes | I |
| `0x70011863a0` | sums absolute differences of three 64-bit vector pairs | I |
| `0x7001186460` | compares four 32-bit lanes between `x0` and `x1`, sums differences | I |
| `0x70011864c0` | compares 16-bit lanes of `x0` against three vectors at `x2` | I |
| `0x70011865b0` | same lane comparison, writes results at `x3+0x18` and `+0x28` | I |
| `0x7001186cf0` | dispatches a virtual call with constants `0x113c`/`0x1ea4`/`0x5a48` | I |
| `0x7001186da0` | reads context `+0x28` and calls `f_700117dee0` with constant `0x1244` | I |
| `0x7001186fa0` | calls `f_700117dee0` and stores `0x1034`/`0x1a84` at `+0xc4`/`+0xa0` | I |
| `0x7001187240` | indexes a `0x84`-stride table by `x17` and `0x2c`-stride by `x0` | I |
| `0x70011877b0` | links two objects through the `+0x228` and `+0x220` fields | I |
| `0x70011877e0` | compares 16 u16 lanes with the mask at `+0xac0`, assert `0x60` | I |
| `0x70011879e0` | re-inits: stores the frame count at `+0x21c` and clears `+0x220` | I |
| `0x70011880f0` | frees the `+0x230` list counted by the `+0x5c50` field | I |
| `0x7001189890` | dispatches on `+0x3c` then calls `f_700118dfb0`/`f_7001182990`/`f_700118af80` | I |
| `0x700118a610` | turns float comparisons into boolean flags then calls `f_700117e6d0` | I |
| `0x700118ac70` | decodes rows via `f_700118d950`/`f_700118dba0`, tails `f_700118b8a0` | I |
| `0x700118b8a0` | sizes the `0x420`-byte block at `+0x5bc8`, writes the `+0xe20` header, memcpy | I |
| `0x700118bbc0` | row loop calling `f_700118d950`/`f_700118dc20`/`f_700118dba0` with `+0x5c8` | I |
| `0x700118d590` | computes a sign: calls `f_700118d3e0` twice and negates | I |
| `0x700118d950` | scales `LD32[x0]` by `x2` and adds the `+0x4` offset | I |
| `0x700118dba0` | halves the `+0x0` value and adds the `+0x4` offset | I |
| `0x700118e210` | allocates a `0x400`-rounded buffer and zeroes its `0x18`-byte header | I |
| `0x700118e6a0` | reallocates to `+0x4` plus 7 bytes and memcpy's the data | I |
| `0x7001190400` | rejects sizes below 100, then allocates and clears the buffer | I |
| `0x70011911d0` | copies `0xdc` bytes into `+0x8` and stores 1.0f at `+0xe4` | I |
| `0x7001191240` | clamps the `+0x2c`/`+0x34` range and computes count/stride division | I |
| `0x7001191430` | loops `x1` rows calling `f_700115cb50` with the `x3` stride | I |
| `0x7001191560` | walks the `+0x38`..`+0x40` row range one step at a time | I |
| `0x70011916a0` | calls back through `+0x10` with the `+0x18` context | I |
| `0x70011916f0` | same `+0x10` callback then a long body, assert `0x10d` | I |
| `0x7001191b20` | resizes a vector of 24-byte elements using the `0xaaab` magic | I |
| `0x7001191c10` | grows the vector: operator new, frees the old, `f_7001191d84` | I |
| `0x7001191dac` | frees the `+0x38` storage unless the ownership bit is set | I |
| `0x7001192340` | clears the object then builds vectors via `f_70000a6e50` | I |
| `0x7001192850` | walks the list at `+0xd8` calling `f_70011d98b8` per element | I |
| `0x70011928a0` | allocates `+0xb8` elements and fills them via `f_7001191e50` | I |
| `0x7001192b10` | computes the element count (offset/12) and tails `f_7001192b40` | I |
| `0x7001192b40` | allocates a `0x80`-byte node and stores vectors at `+0x20`/`+0x40` | I |
| `0x7001192d30` | shifts the range with memmove, growing when the gap is small | I |
| `0x7001193000` | fills the `x4`..`x5` range by calling `f_7001192b40` per element | I |
| `0x7001193180` | grows a vector of 64-byte elements: new, free, `f_70011932d4` | I |
| `0x7001194fa0` | range insert: normalises the count by 64 and caps it at 5 | I |
| `0x7001195910` | indexes the `+0x5d8` table and merges two 32-bit lanes | I |
| `0x7001195d60` | rebuilds a node range using the `+0x5d8` table and float lanes | I |
| `0x70011964d8` | lazily creates the `+0x308` object under the memory-pool lock | I |
| `0x70011966a0` | iterates the `+0x308` container, destroying entries via `f_7001196950` | I |
| `0x7001196950` | destroys one element using the pools at `+0xd00`/`+0xa80` | I |
| `0x7001196b3c` | stores the shared block `+0x5e0+0x10` and lazily inits `+0xd08` | I |
| `0x7001196bc0` | creates a container element: pool lookups, operator new, `f_70011975b8` | I |
| `0x7001196e50` | builds a node: hashes via `f_70005a1b70` and sets `+0xba8`/`+0x318` | I |
| `0x7001197100` | erases elements from `x23`, calling `f_7001196950` on each | I |
| `0x7001197418` | initialises node fields at `+0x0`/`+0x18`/`+0x20` via `f_7001197460` | I |
| `0x7001197578` | recursively frees a binary tree then frees the node | I |
| `0x70011975d0` | clears the container and zeroes flags at `+0x38`/`+0x328` | I |
| `0x7001197710` | reserves `x1` 16-byte elements with `MemAlign` and `f_70011977fc` | I |
| `0x70011977fc` | initialises a 12-byte header: zero, `0x100`, flag 1 | I |
| `0x7001197814` | thread-safe singleton init with guard, operator new, `f_70011977fc` | I |
| `0x70011979d0` | forwards the `+0x0` pointer to `f_70011979e4` with flag 1 | I |
| `0x70011979e4` | tears down the `+0xd08` object via `f_700119908c`/`f_70011991c4` | I |
| `0x7001197be0` | converts the `+0x0` handle into a `f_7001197c10` call with flags | I |
| `0x7001197c10` | builds the object: memset then `f_7001198850`/`f_7001192340`/`f_7001198ef8` | I |
| `0x7001198640` | allocates `0x28`-byte elements and links them at `+0x18` | I |
| `0x7001198720` | releases nodes, decrementing the `+0x28` reference count | I |
| `0x700119883c` | loads the pointer at `x1` and tail-calls `f_7001198850` | I |
| `0x7001198ef8` | copies five fields at `x2+0xf0`..`0x108` into the node | I |
| `0x7001199084` | tail-calls `f_7001199204` with the `+0x8` child pointer | I |
| `0x700119908c` | recursively frees the `+0x60` chain then the node | I |
| `0x70011991c4` | recursively frees a two-child tree at `+0x0`/`+0x8` | I |
| `0x7001199204` | recursively frees a two-child tree then the node | I |
| `0x7001199244` | scales three floats by v3 and writes `+0x40`/`+0x4c` fields | I |
| `0x70011992bc` | multiplies by lane 6 and stores `+0x4c`/`+0x50` via `f_70013ea7ac` | I |
| `0x7001199360` | computes 0.5 plus the double cosine of the input angle | I |
| `0x700119940c` | scales lanes by the cosine and stores `+0x4c`/`+0x70` | I |
| `0x7001199550` | scales three floats and writes fields from constants 87 and 0.72 | I |
| `0x7001199610` | returns the constant 0 | I |
| `0x7001199620` | returns the constant 1 | I |
| `0x7001199630` | returns the constant 2 | I |
| `0x7001199640` | returns the constant 3 | I |
| `0x7001199650` | maps the byte at `+0x0` to 4 or 1 | I |
| `0x7001199670` | returns the constant 5 | I |
| `0x7001199680` | maps the byte at `+0x0` to 2 or 5 | I |
| `0x7001199698` | copies a `0x64`-byte name and stores `x2` at `+0x94`+4*`x1` | I |
| `0x70011996ec` | copies a `0x64`-byte name at `+0x30` and terminates `+0x93` | I |
| `0x700119971c` | moves a name entry in the `0x64`-stride table via strcpy | I |
| `0x7001199780` | scans a string for bytes above `0x80` and returns 0 | I |
| `0x70011997c8` | stores width, even-rounded stride and division at `+0x40`/`+0x48`/`+0x50` | I |
| `0x70011997f0` | builds a filename from the `+0x58` flag and loads it | I |
| `0x7001199a20` | stores the path at `+0x60` and resolves names via `f_7001199cd0` | I |
| `0x7001199cd0` | linear search of the `+0x20` name table using strcpy | I |
| `0x700119a030` | searches the `+0x28`-entry table for a matching name | I |
| `0x700119a1f0` | constructs the movie player: `+0x8`=7, flag 1 at `x20` | I |
| `0x700119a498` | attaches the shared `+0xd00` block and fetches the `+0xd08` service | I |
| `0x700119a580` | initialises the second player variant with `+0x8`=7 | I |
| `0x700119a860` | opens the video source, packing `x1`..`x5` into stack args | I |
| `0x700119ad10` | vtable slot 0 constructor: sets the `+0x0` vtable and opens | I |
| `0x700119af18` | opens the movie stream after checking the `+0xd08` service | I |
| `0x700119b2f0` | vtable slot 1 destructor: runs `f_700119ad10` then frees | I |
| `0x700119ba64` | allocates the decoded frame with `MemAlign`, resets `+0x288` | I |
| `0x700119c8e4` | allocates a `0x322a0`-byte player and stores it at `+0x0` | I |
| `0x700119c918` | allocates a `0x322a0`-byte player and dispatches its constructor | I |
| `0x700119c98c` | queries the Bink player state via `f_700119b314` and `f_7001c01220` | C |
| `0x700119c9e0` | if the `+0x369` flag is set, walks the `+0x640` movie list | C |
| `0x700119ca54` | releases the movie and decrements the `+0x369` reference count | C |
| `0x700119ca98` | forwards to `f_700119c5d0` when the `+0x0` player exists | I |
| `0x700119caa8` | returns the player when `+0x290` is 4 and `+0x11c` set | I |
| `0x700119cafc` | forwards playback flags to the Bink player `f_700119bc10` | C |
| `0x700119cb14` | forwards to `f_700119c4bc` on the `+0x0` player | I |
| `0x700119cb24` | forwards to the movie patrol `f_700119b5b8` on the `+0x0` player | C |
| `0x700119cb34` | returns the byte at `+0x295` of the player, else 0 | I |
| `0x700119cb4c` | stores `x1` at `+0x296` and forwards to `f_7001c005d0` | I |
| `0x700119cb6c` | returns the byte at `+0x296` of the player | I |
| `0x700119cb84` | returns bit 4 of `+0x26` under the `+0x128` object | I |
| `0x700119cba4` | returns the 32-bit field at `+0xc` of the `+0x128` object | I |
| `0x700119cbc0` | returns the 32-bit field at `+0x8` of the `+0x128` object | I |
| `0x700119cbdc` | returns field `+0x0` of the `+0x128` object, default 1 | I |
| `0x700119cbfc` | returns field `+0x4` of the `+0x128` object, default 1 | I |
| `0x700119cc1c` | computes a 0..1 progress ratio from the `+0x297` denominator | I |
| `0x700119cca4` | builds the movie path from `FileInterface`::s_pWorkingDirectory and opens it | C |
| `0x700119ce2c` | returns the `+0x18` sub-object or a fallback constant | I |
| `0x700119ce50` | empty body, returns `x0` unchanged | H |
| `0x700119ce60` | empty body, returns `x0` unchanged | H |
| `0x700119ce70` | empty body, returns `x0` unchanged | H |
| `0x700119ce80` | empty 16-byte body with no operations | H |
| `0x700119ce90` | empty 16-byte body with no operations | H |
| `0x700119cea0` | empty 16-byte body with no operations | H |
| `0x700119ceb0` | reads word at `+0x438` and walks list at `+0x488` | I |
| `0x700119d570` | empty 16-byte body with no operations | H |
| `0x700119d580` | waits on byte at `+0x431`, calling usleep in a loop | I |
| `0x700119d9e8` | registers a class in `FluxClassBroker` and copies its name | C |
| `0x700119dc40` | destructor: reinstalls vtable and releases the `+0x600` block | I |
| `0x700119dd2c` | deleting destructor: calls `0x700119dc40` then frees object | I |
| `0x700119dd54` | copies pointer from `+0x380` into `+0x5f8` | I |
| `0x700119de68` | compares `+0x5f8` handles of two objects and forwards | I |
| `0x700119debc` | virtual call through vtable `+0x18`, compares `+0x5f8` handles | I |
| `0x700119dff0` | tests flag bit at `+0x154` then calls `0x700119e20c` | I |
| `0x700119e20c` | lazily initialises a guarded static after checking `+0x154` flag | I |
| `0x700119e314` | allocates `0x84` bytes and sets header fields at `+0x28` | I |
| `0x700119e4b0` | computes vector norms with fma and two sqrt | I |
| `0x700119e684` | large render setup building `0x700119e314` payload, calls `0x70011f80a0` | I |
| `0x700119f84c` | gated render command: checks `+0xd90` then calls `0x700119e684` | I |
| `0x700119fa10` | calls `+0x5f8` object vtable slots `+0x38` and `+0x40` | I |
| `0x700119fc34` | subtracts `+0x350` vector from `+0x35c` vector | I |
| `0x700119fd30` | passes `+0x5f8` object to `0x700119fc34` with float arg | I |
| `0x700119fdac` | computes scale and offset then calls `0x70012e7450` | I |
| `0x700119fe18` | forwards `+0x5f8` object through `0x70012e7450` and `0x70013ecab8` | I |
| `0x700119ff1c` | returns zero or distance scaled by `+0x140`/`+0x144` fields | I |
| `0x700119ffc4` | reads rect fields `+0x4e8`/`+0x4fc` and builds screen rect | I |
| `0x70011a01b8` | computes exp/log falloff from point at `+0x140` | C |
| `0x70011a0300` | sets two flag bits in 16-bit field at `+0x7b5` | I |
| `0x70011a0338` | clears flag bits at `+0x7b5` and returns bit 2 | I |
| `0x70011a0370` | zeroes `+0x7a0` fields and sets mode 2 | I |
| `0x70011a0384` | clamps argument to 5 and stores at `+0x4f0` | I |
| `0x70011a0448` | tests counter at `+0x4f0` then tail calls `0x700119e684` | I |
| `0x70011a04d0` | checks counters then zeroes fields at +4 and `+0xc` | I |
| `0x70011a052c` | allocates a `0x82`-byte buffer and zeroes 16 bytes | I |
| `0x70011a0560` | large per-frame setup calling `0x700119e4b0` and allocating buffers | I |
| `0x70011a16ac` | qsort comparator on float keys at +4 and +8 | I |
| `0x70011a17b0` | sorts array with qsort using comparator `0x70011a16ac` | C |
| `0x70011a1df0` | returns 1 or -1 by comparing floats at +4 | I |
| `0x70011a1e08` | builds a layout from flags at `+0x70` and `+0x710` | I |
| `0x70011a2180` | registers Method_Broadcaster subscriber and links via `0x70011a24a4` | C |
| `0x70011a24a4` | unlinks node: compares `+0x20` pointers and frees | I |
| `0x70011a25e8` | allocates `0x10` bytes storing vtable`+0xce0` | I |
| `0x70011a2658` | destructor: resets vtable at `+0x10` and frees | I |
| `0x70011a26bc` | clones a `0x30`-byte base object from `+0x20` source | I |
| `0x70011a330c` | render entry: checks `+0xd90` context then calls `0x70011a3748` | I |
| `0x70011a3748` | copies `0x70012c54ec` output and halves the value | I |
| `0x70011a3a50` | empty 16-byte body with no operations | H |
| `0x70011a3a60` | decrements refcount at `+0x58` in a loop, releases | I |
| `0x70011a3efc` | compares `+0x20` owner with `+0x3b0` and forwards to `0x70011a40dc` | I |
| `0x70011a3fc0` | loads `FluxNodeArchive` at `+0x4f0` and builds sub-scene | C |
| `0x70011a40dc` | runs Method_Update and stores the result handle | C |
| `0x70011a42b0` | attaches a `FluxGroup` node to the scene | C |
| `0x70011a44c4` | tests flag at `+0x7f8` then forwards to `0x70011ec948` | I |
| `0x70011a4580` | gated render call loading `+0x4c8` and checking `+0xd90` | I |
| `0x70011a4630` | frame render: skips when `+0x18` flag `+0x124` and `+0x10` are zero | I |
| `0x70011a5160` | invokes Method_RenderDeferred and records the handle | C |
| `0x70011a5324` | runs Method_RenderTool over the list at `+0x590` | C |
| `0x70011a5744` | broadcasts to subscribers at `+0x7d0` and `+0x800` | C |
| `0x70011a5dd4` | destructor: resets vtable at `+0x10` and frees | I |
| `0x70011a5e38` | allocates a `0x30`-byte base object clone | I |
| `0x70011a5ee8` | destructor: resets vtable at `+0x10` then tail calls `0x7000607480` | I |
| `0x70011a5f4c` | allocates a `0x30`-byte base object clone | I |
| `0x70011a5ffc` | destructor: resets vtable at `+0x10` then tail frees | I |
| `0x70011a6060` | allocates and constructs a `0x30`-byte base object | I |
| `0x70011a6688` | resolves a `FluxHandle` and disposes node at `+0x7d8` | C |
| `0x70011a69e0` | computes a powf curve stored at `+0xa00` | C |
| `0x70011a6dd0` | resets the depth-of-field block at `+0x910` | C |
| `0x70011a7110` | gathers composite inputs from `+0xd00` and `+0xd38` | I |
| `0x70011a7280` | zeroes counters at `+0x908`, `+0xca8`, `+0xcb0`, `+0xcb8` | I |
| `0x70011a72c0` | compares counter pair at `+0xcd0` with `+0x28` offset | I |
| `0x70011a88d0` | binds graphics context at `+0xd90` via `0x70011d7968` | I |
| `0x70011a8930` | composite pass checking `+0xd90` context and mode 2 | I |
| `0x70011a8ef0` | composite draw: binds `+0xd90`, initialises `+0x970` block | I |
| `0x70011a95f0` | initialises the state block at `+0x978` with counts 2,1 | I |
| `0x70011a9660` | runs the `0x70011a8ef0` composite when `x0` is non-null | I |
| `0x70011a98e0` | indexes a `0x70`-byte record array and compares strings | C |
| `0x70011a99ac` | forwards record i*`0x70` then i*`0x18` to callees | I |
| `0x70011a9a00` | compares pair at `+0x38` and inserts via `0x70011a9c20` | I |
| `0x70011a9b54` | tail calls `0x70012a4660` with pointer at `+0x8` | I |
| `0x70011a9b68` | walks two offset tables to load a 32-bit element | I |
| `0x70011a9ba8` | clamps an index to count-1 from `+0x8` | I |
| `0x70011a9bc0` | clamps index and computes record address with `+0x2c` stride | I |
| `0x70011a9bf8` | returns table base at `+0x2c` plus 8-byte index | I |
| `0x70011a9c20` | grows a vector: allocates new storage and copies elements | C |
| `0x70011a9f10` | compares node at `+0x10` with owner at `+0xc18` | I |
| `0x70011aa38c` | sky render: walks list at `+0x858` and releases entries | I |
| `0x70011aaac4` | builds a string: strlen then allocate and memmove | C |
| `0x70011aab84` | sets up a 5x4 pass and marks `+0x15c` = 1 | I |
| `0x70011aad8c` | powf lighting term, stores mode 3 at `+0x188` | I |
| `0x70011ab3b0` | allocates `0x1e4` bytes and memcpys `0xe0` bytes | I |
| `0x70011ab9dc` | composes `0x70011aad8c` output into a render state | I |
| `0x70011abd14` | broadcasts Method_Broadcaster over list at `+0x848` | C |
| `0x70011abf74` | destructor: resets vtable at `+0x10` and frees | I |
| `0x70011abfd8` | allocates a `0x30`-byte base object clone | I |
| `0x70011ac72c` | frees pointer at `+0x8` then clears the pair | I |
| `0x70011ac764` | flags `+0x2684`=1 and calls `0x70012b41e0` with 4 | I |
| `0x70011ac780` | applies UI lighting block at `+0x2630`..`+0x2640` | I |
| `0x70011ac7b4` | UI lighting: validates inputs and uploads parameters | I |
| `0x70011acc24` | copies `0x30` bytes from `+0xd60` into `+0x2640` | I |
| `0x70011acc5c` | resolves `+0x5f8` owner then calls `0x700000ee04` | I |
| `0x70011acdcc` | writes a vertex record at index `+0x2604` times `0x40` | I |
| `0x70011ad110` | appends a `0x40`-byte record and increments `+0x2608` | I |
| `0x70011ad158` | decrements counters at `+0x2604` and `+0x2608` | I |
| `0x70011ad178` | decrements the record count at `+0x2608` | I |
| `0x70011ad188` | returns current or last record from ring `+0x2604`/`+0x2608` | I |
| `0x70011ad1c0` | appends a 4-byte entry at ring `+0x20a0` | I |
| `0x70011ad2c0` | returns current or default entry from ring `+0x20a0` | I |
| `0x70011ad2e8` | returns the previous ring entry at `+0x20a0` | I |
| `0x70011ad314` | writes a packed colour entry into ring `+0x20a0` | I |
| `0x70011ad77c` | texture compress: checks format byte at `+0xf4` and dispatches | C |
| `0x70011ad8ec` | reads flag `+0x26b2` and stores render sizes at `+0x480`/`+0xf50` | I |
| `0x70011ad954` | uploads texture data when `+0xf50` flag bit31 is clear | I |
| `0x70011ada68` | allocates `0x1af` bytes and memcpys block at `+0x2708` | C |
| `0x70011adaa8` | flushes UI lighting: clears `+0xe68` and applies `+0x2630` | I |
| `0x70011adbbc` | applies `+0x2630` lighting then dispatches vtable`+0x90` | I |
| `0x70011adc1c` | resets UI lighting to `+0x8c8` defaults and re-uploads | I |
| `0x70011ae39c` | returns `+0x30` of `+0xcd0` unless `+0xd70` flag set | I |
| `0x70011ae3c4` | returns `+0x34` of `+0xcd0` unless `+0xd70` flag set | I |
| `0x70011ae408` | queues a UI command at `+0x2614`, max `0x3e` | I |
| `0x70011ae74c` | selects pass at `+0x10` or `+0x18`, calls `0x70011ae79c` | I |
| `0x70011ae79c` | large UI draw dispatching through `0x70011d9044` with `+0x2600` state | I |
| `0x70011af384` | returns last queued entry at `+0x21a0` from `+0x2610` count | I |
| `0x70011af3f0` | allocates `0x1b1` bytes and copies `0x30` from `+0x8c8` | I |
| `0x70011af448` | re-applies `+0x2630` lighting when `+0x2670` changes | I |
| `0x70011af528` | queues a UI lighting draw into ring `+0x260c` | I |
| `0x70011af858` | UI draw using the light list at `+0x2610` | I |
| `0x70011afbfc` | expanded UI draw: applies lighting then submits `0x70012b4170` | I |
| `0x70011b0624` | applies UI lighting and closes the render state | I |
| `0x70011b0700` | guards on record count `+0x2604` versus `0x3f` then draws | I |
| `0x70011b07ec` | looks up and fills a `0x20`-byte entry at `+0x8d8` | I |
| `0x70011b09b8` | returns entry at `+0x8d8` + index*`0x20` when below 4 | I |
| `0x70011b09d4` | resets the entry at `x1` when mode is 1 or 2 | I |
| `0x70011b0a20` | UI draw applying lighting and submitting 3 vertices | I |
| `0x70011b0ea0` | walks queued entries at `+0x21a0` up to `+0x2610` | I |
| `0x70011b16d4` | main UI draw entry applying lighting and calling `0x70011acc5c` | I |
| `0x70011b23e0` | allocates graphics memory from the pool for `+0xd18` owner | C |
| `0x70011b25c8` | allocates graphics memory from the pool for `+0xd18` owner | C |
| `0x70011b27b0` | creates the `ElementRendererMain3D` renderer hanging off `+0xd98` | C |
| `0x70011b28c0` | frees the renderer block at `+0x27e0` | I |
| `0x70011b2a14` | builds a render packet from `+0xcd0` and zeroes `+0x78` | I |
| `0x70011b3154` | computes a powf curve and stores pair at `+0x20` | C |
| `0x70011b3478` | skips when `+0xda4` bit31 set, else lights and draws | I |
| `0x70011b373c` | compares `+0xf50` counter with `+0xbe8` then re-uploads | I |
| `0x70011b3c7c` | stores a colour at `+0x2708` + index*`0x10` when index<=3 | I |
| `0x70011b3ce0` | reallocates the renderer buffer at `+0x27e0` with new[] | I |
| `0x70011b3f00` | reads the `+0x27e0` renderer block for client `+0xd08` | I |
| `0x70011b4040` | resolves the `+0x27e0` renderer block for client `+0xd08` | I |
| `0x70011b4148` | deleting destructor: calls `0x70012b350c` then frees | I |
| `0x70011b4380` | cold error path restoring registers then calling throw helper | I |
| `0x70011b4f90` | parses a number: strspn then atoi, stores position | C |
| `0x70011b69d0` | initialises a parse record with fields at `+0x180`, `+0x210`, `+0x640` | I |
| `0x70011b6d90` | reads a token from an istream then clears +0 | C |
| `0x70011b6f48` | assigns a string: allocates when long, else copies inline | C |
| `0x70011b6fdc` | string copy constructor: allocates and memmoves contents | C |
| `0x70011b710c` | destroys two strings, freeing their heap buffers | I |
| `0x70011b7150` | destructor: releases tree at `+0x640`/`+0x648` and members | I |
| `0x70011b7400` | destructor: rebinds istream vtable bases then frees | C |
| `0x70011bb7f0` | parses a table row with atoi and strcspn into vectors | C |
| `0x70011beda0` | constructs a temporary string and appends entries | C |
| `0x70011beff0` | releases the object string and clears the `+0xc0` slot | I |
| `0x70011bf110` | frees buffers at `+0xc0` and `+0xa8` | I |
| `0x70011bf200` | frees the buffer at `+0x30` unless it equals `+0x38` | I |
| `0x70011bf32c` | constructs an object with sentinel shorts at `+0x48`/`+0x68`/`+0xa0` | I |
| `0x70011bf690` | destructor: frees buffers at `+0x290` and `+0x278` | I |
| `0x70011bfa00` | builds an array of `0xb8`-byte face records | I |

</details>
<details>
<summary><code>0x70011c0000</code> – <code>0x70011fffff</code> · 378 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70011c0250` | compares a string key with strlen and memcmp | C |
| `0x70011c03a0` | copies a mesh block into a new vector allocation | C |
| `0x70011c06e0` | resizes a vector: computes element count and reallocates | C |
| `0x70011c24d0` | inserts elements: allocates and throws on capacity overflow | I |
| `0x70011c2af0` | vector growth path calling `0x70011c4980` | I |
| `0x70011c3110` | initialises a struct with sentinel shorts and indices 2,3 | I |
| `0x70011c32f0` | constructs the same struct copying fields from `x1` and `x2` | I |
| `0x70011c34e0` | normalises triangle values and sets indices at `+0x38` | I |
| `0x70011c3600` | walks a `0xb8`-byte element array and frees each | I |
| `0x70011c3660` | large mesh builder filling the `0xb8`-byte vertex records | I |
| `0x70011c4840` | bounds-checks index against (end-begin)>>5 then inserts | I |
| `0x70011c4980` | grows the mesh vector: memmove, memset new capacity | I |
| `0x70011c4f14` | unpacks face-scan mesh: allocates, memcpy, memset | I |
| `0x70011c6160` | parses a `0x34`-byte chunk with tag 0xd | I |
| `0x70011c622c` | parses a `0x3c`-byte chunk with tag 0xf | I |
| `0x70011c6304` | parses a 0xc-byte chunk with tag 3 and powf | I |
| `0x70011c64fc` | second `0x34`-byte chunk with tag 0xd selects mode 1 | I |
| `0x70011c67c4` | loads a named sub-resource by allocating and copying | I |
| `0x70011c69e0` | disables recording and builds `POSITION`/`NORMAL` attribute lists | C |
| `0x70011c6ad4` | constructs the face-scan container from `+0xa80`/`+0xa88` | I |
| `0x70011c6ef8` | constructor: zeroes fields then tail calls `0x70011c6ad4` | I |
| `0x70011c6fa0` | releases the `+0xd08` face-scan resource and allocations | I |
| `0x70011c9420` | parses a floating-point literal using pow and ldexp | C |
| `0x70011c97f8` | recursively frees a binary tree then the node | I |
| `0x70011c9870` | destroys an istream: rebinds ios vtable then frees | C |
| `0x70011c98fc` | destroys the istream/streambuf pair then frees | C |
| `0x70011c9988` | destroys an istream using the `-0x18` vtable offset | C |
| `0x70011c9a30` | grows a vector of `0x18`-byte elements, allocating and copying | C |
| `0x70011c9c4c` | assigns a string/vector: allocates and copies the range | C |
| `0x70011c9dd0` | assigns a range of 12-byte elements into a vector | I |
| `0x70011c9e84` | grows a 4-byte element vector with memcpy/memmove | C |
| `0x70011c9fd0` | rebuilds storage and moves strings into a vector | C |
| `0x70011ca340` | frees buffer at `+0x48` unless it equals `+0x50` | I |
| `0x70011ca400` | releases two owned buffers and clears the slots | I |
| `0x70011ca5a0` | destructor: frees members at `+0xa8` and `+0x78` | I |
| `0x70011ca690` | compares two key blobs with memcmp, allocates on mismatch | C |
| `0x70011ca810` | builds temporary element, inserts it via `f_70011ca970` | I |
| `0x70011ca970` | vector insert with reallocation: memmove elements then `f_70011cb950` | I |
| `0x70011cb950` | range walk: loops elements `0x50` bytes apart calling `f_70011cba80` | I |
| `0x70011cba80` | compares element keys: memcmp over bytes at `+0x8` | I |
| `0x70011cbe84` | copy-constructs element into container storage, tail `f_70011cbfa4` | I |
| `0x70011cbfb8` | move-constructs ~`0x650`-byte object and zeroes source pointers | I |
| `0x70011cc680` | key comparison: reads length at `+0x8`, then compares bytes | I |
| `0x70011cc820` | allocates and copies vector of 24-byte elements | I |
| `0x70011cca00` | allocates and copies vector of 12-byte elements | I |
| `0x70011ccbf0` | copies vector of 24-byte elements into fresh storage | I |
| `0x70011ccde0` | copies vector of 32-byte elements, tail `f_70011ccfc4` | I |
| `0x70011ccfe0` | compares keys at `+0x8` with memcmp, empty check | I |
| `0x70011cd0f0` | builds temporary element, inserts via `f_70011cd240` | I |
| `0x70011cd240` | vector emplace with reallocation: memmove then `f_70011cd3f0` | I |
| `0x70011cd3f0` | clears element storage then copies, tail `f_70011cd5e0` | I |
| `0x70011cd600` | destroys `0xd8`-byte elements in a backward loop | I |
| `0x70011cd780` | allocates and zero-fills array of 24-byte elements | I |
| `0x70011cd960` | copies 12-byte-element vector, tail `f_70011cdb30` | I |
| `0x70011cdb50` | grows 4-byte-element vector using `MemAlign` allocator | I |
| `0x70011cdc40` | inserts element into vector, tail `f_70011ce104` | I |
| `0x70011cdf80` | shifts elements right to open an insert slot | I |
| `0x70011ce120` | reallocates 4-byte-element array and memmoves old contents | I |
| `0x70011ce3f0` | reallocates 8-byte-element array and memmoves old contents | I |
| `0x70011cf060` | relinks 12-byte-stride nodes, updating head and count | I |
| `0x70011cf190` | scans used slots of 5-entry table at `+0xaf4` | I |
| `0x70011cf550` | recomputes 12-byte-stride node addresses, swaps per-node word | I |
| `0x70011cf710` | wrapper: calls `f_70011cf550` then re-reads 12-byte node | I |
| `0x70011cf850` | compares pointer range ends then calls `f_70011cfc60` | I |
| `0x70011cfc60` | size guard then stores computed 4-byte block value | I |
| `0x70011cfdb0` | allocates and zero-fills array of 8-byte elements | I |
| `0x70011cffd0` | walks next-pointer chain at `+0x10`, rebuilding nodes | I |
| `0x70011d0370` | grows 4-byte-element container with `MemAlign` and memmove | I |
| `0x70011d0610` | hash-table rehash: `__next_prime` buckets, popcount of mask | I |
| `0x70011d09d0` | reserves room for 32-byte elements, tail `f_70011d11c0` | I |
| `0x70011d0fe0` | iterates node range releasing each via `f_700055b040` | I |
| `0x70011d11c0` | loops node range calling `f_700055b040` per node | I |
| `0x70011d1380` | compares 32-bit index triples, returns ordering flag | I |
| `0x70011d16a0` | unlinks node: saves next at `+0x8`, clears `+0x10` | I |
| `0x70011d1ad0` | relinks node pointers and 32-bit field at `+0x0` | I |
| `0x70011d1f10` | indexes node list: byte table at `+0xb00`, compares `f_70011d1380` | I |
| `0x70011d2250` | merge helper scanning 4-byte keys, calls `f_70011d1380` | I |
| `0x70011d2470` | wraps `f_70011d2250` and scans 4-byte keys | I |
| `0x70011d2730` | grows 32-byte slot array, writes map header fields | I |
| `0x70011d29b0` | drives insertion via `f_70011d2af0` then `f_70011d2c40` | I |
| `0x70011d2af0` | computes slot via table at `+0xf38`, releases node | I |
| `0x70011d2c40` | shifts 32-byte nodes to insert one at computed position | I |
| `0x70011d2e10` | resizes container to `x1` 4-byte elements using `MemAlign` | I |
| `0x70011d3020` | allocates node arrays, copies, computes sqrt distance | I |
| `0x70011d35b0` | inserts 4-byte element: memmove tail, tail `f_70011ce3d0` | I |
| `0x70011d3850` | inserts 4-byte element with memmove, tail `f_70000124cc` | I |
| `0x70011d4680` | validates node index then calls `f_70011d4a70` | I |
| `0x70011d4a70` | gathers three 4-byte values by index from base | I |
| `0x70011d4be0` | parses float from text: regex match then `std::stof` | C |
| `0x70011d4fb0` | resizes 4-byte-element vector, tail `f_70011d51a8` | I |
| `0x70011d50d0` | frees block at `+0x90` if size at `+0x98` matches | I |
| `0x70011d51d0` | hash-table insert: memcmp key, `__next_prime`, allocate node | I |
| `0x70011d5640` | allocates bucket array for 8-byte-aligned entries, tail `f_70011d58a0` | I |
| `0x70011d58a0` | hash-table lookup by key with memcmp, tail `f_70011d5d0c` | I |
| `0x70011d5d0c` | constructs `std::istream` base with vtable at `+0x70` | C |
| `0x70011d5d58` | destroys istream subobject then frees this | C |
| `0x70011d5dac` | constructs istream subobject at adjusted base `+0x70` | C |
| `0x70011d5e04` | destroys istream subobject at adjusted base then frees | C |
| `0x70011d5e64` | destroys streambuf subobject and frees object | C |
| `0x70011d5ed0` | forwards count at `+0x0` and data at `+0x8` to `f_70011a98e0` | I |
| `0x70011d5f70` | forwards count and data at `+0x0`/`+0x8` to `f_70011a99ac` | I |
| `0x70011d6000` | indexes 16-byte-stride array at `+0x8`, bounded by count | I |
| `0x70011d6020` | zero-initialises two words then calls `f_70011a9b54` | I |
| `0x70011d60b0` | starts pool-based teardown, tail `f_70011d6780` | I |
| `0x70011d6780` | continues teardown through pools, tail `f_70011d6e50` | I |
| `0x70011d6e50` | finishes pool release then tail `f_70011d7250` | I |
| `0x70011d7250` | vtable slot: releases subobjects at `+0x870` and `+0x109ce8` | I |
| `0x70011d78c0` | reads 32-bit counter at `+0x109c18`, clamps at 8 | I |
| `0x70011d7968` | pops entry: decrements counter at `+0x109c18`, returns slot | I |
| `0x70011d79e0` | clears flag-gated fields at `+0x108f10` and `+0x108f50` | I |
| `0x70011d7a18` | returns whether pointer at `+0x109c38` is set | I |
| `0x70011d7a30` | returns whether pointer at `+0x109c40` is set | I |
| `0x70011d7a48` | returns whether pointer at `+0x109c48` is set | I |
| `0x70011d7a60` | returns whether pointer at `+0x109c70` is set | I |
| `0x70011d7a78` | releases object at `+0x109c38` via `f_70005d4564` | I |
| `0x70011d7a90` | releases object at `+0x109c40` via `f_70005d4564` | I |
| `0x70011d7aa8` | stores new object at `+0x109c40`, caches it at `+0x720` | I |
| `0x70011d7aec` | releases object at `+0x109c48` via `f_70005d4564` | I |
| `0x70011d7b04` | releases object at `+0x109c70` via `f_70005d4564` | I |
| `0x70011d7b20` | sets up GPU state block at `+0x108ef8`, clears `+0x84` | I |
| `0x70011d8a30` | reads count at `+0x109b0` then calls `f_70005a90c4` | I |
| `0x70011d8ab0` | bounds-checks index against list at `+0xeb0` | I |
| `0x70011d8b30` | logs kick-hang diagnostic with thread-local state | C |
| `0x70011d8c0c` | validates index against `+0xeb0` then tail `f_70011d8cd0` | I |
| `0x70011d8cd0` | pushes graphics state for object at `+0x378` | I |
| `0x70011d8e88` | pops graphics state, tests pointer at `+0xd30` | I |
| `0x70011d9048` | allocates graphics memory via pool at `+0x918` | C |
| `0x70011d9194` | decodes flags at `+0x18` into two output bytes | I |
| `0x70011d96c0` | resolves named resource at `+0x458`, copies name with strncpy | I |
| `0x70011d98b8` | frees graphics resource at `+0xb0` through pools | I |
| `0x70011d9a88` | initialises named resource fields at `+0x20`, `+0x84`, `+0x9c` | I |
| `0x70011d9b68` | zero-initialises `0x80`-byte struct embedding base at `+0x198` | I |
| `0x70011d9bb0` | vtable ctor: sets vptr at `+0x1a8` then `f_70011d9bd0` | I |
| `0x70011d9bd0` | destroys node: decrements count at `+0x68`, frees payload | I |
| `0x70011d9d40` | vtable slot 1: destroy then free this | I |
| `0x70011d9d70` | attaches named child: reads head `+0x58`, compares key `+0x18` | I |
| `0x70011d9ee0` | walks table at `+0xd58` releasing three entries | I |
| `0x70011d9f30` | iterates nodes at `+0x38`, calls `f_70005477d0` on `+0xd0` | I |
| `0x70011d9f74` | formats `%d`%s key, increments counter at `+0x20` | C |
| `0x70011da370` | looks up child by name at `+0x58`, creates via `f_70011d96c0` | I |
| `0x70011da494` | resolves name then tail `f_70011da4d0` | I |
| `0x70011da4d0` | inserts named child into list at `+0x58` via `f_70011d9a88` | I |
| `0x70011da6b4` | initialises object with `0x100`-entry table at `+0xd98` | I |
| `0x70011da800` | reallocates array at `+0x18` with operator new[] and memset | I |
| `0x70011da9a0` | reallocates and zero-fills array, clears count at `+0xc` | I |
| `0x70011dab04` | inserts into 32-slot table at `+0x70` using counter `+0xc` | I |
| `0x70011dabe0` | frees list at `+0x38` and tail `f_70011daca0` | I |
| `0x70011dada0` | decodes node flags at `+0x58` into output word `+0x0` | I |
| `0x70011daeb0` | iterates list at `+0x80`, tail `f_70005c1610` | I |
| `0x70011db1d0` | lazily creates helper at `+0x140`, sets flag `+0x88` | I |
| `0x70011db260` | compares incoming set pointer with global at `+0xb98` | I |
| `0x70011db424` | constructs Flux broker, memsets `0x1e0` bytes at `+0x308` | C |
| `0x70011db5f0` | rebuilds set from table at `+0xd08`, memmoves nodes | I |
| `0x70011dbd50` | allocates and moves nodes of set at `+0xd08` | I |
| `0x70011dc170` | clears set state at `+0xbd8`, frees entries from `+0xd08` | I |
| `0x70011dc334` | allocates IDL node, logs index via `f_70012d9690` | C |
| `0x70011dc4c0` | deletes IDL node, updates free list at `+0xe08` | C |
| `0x70011dc984` | copies named entry from set at `+0xd08` into new string | I |
| `0x70011dcb90` | skips graphics allocation for entries, logs each skip | C |
| `0x70011dd17c` | forwards object at `+0x108` to `f_7000505950` | I |
| `0x70011dd190` | per-frame setup: calls `f_70012c54ec` then `f_70012d8754` | I |
| `0x70011dd55c` | dispatches broadcaster method using table at `+0xdd0` | C |
| `0x70011dd7a4` | vtable slot: destroys two members, tail `f_70006104f0` | I |
| `0x70011dd808` | vtable slot 4: allocates `0x30`-byte copy of members | I |
| `0x70011ddc6c` | invokes broadcaster method through table at `+0x2c8` | C |
| `0x70011ddf48` | allocates `0x10`-byte wrapper pointing at `+0x2c8` | I |
| `0x70011ddf88` | vtable slot: destroys members, tail `f_700061ccc0` | I |
| `0x70011ddfec` | slot 4: allocates `0x30` bytes and fills from vtable | I |
| `0x70011deae0` | destroys two members at `+0x478`, tail `f_70011deb20` | I |
| `0x70011dee54` | releases member at `+0x8` via `f_70005afbc4` | I |
| `0x70011dee7c` | runs draw setup when manager flag at `+0xf8` set | I |
| `0x70011df298` | creates `0x98`-byte shader object for DFLS_DefaultShader | C |
| `0x70011df2e0` | destroys shader pair: frees `+0x8` object, clears `+0x0` | I |
| `0x70011df3ac` | forwards member at `+0x8` to `f_70011dee7c` | I |
| `0x70011df3b8` | creates shader object from table at `+0xe68` | I |
| `0x70011df520` | invokes broadcaster methods through table at `+0x390` | C |
| `0x70011dfa28` | allocates `0x10`-byte wrapper pointing at `+0x390` | I |
| `0x70011dfa64` | slot 6: create or destroy shader by mode at `+0x10` | I |
| `0x70011dfad4` | vtable slot: destroys members, tail `f_7000607360` | I |
| `0x70011dfb38` | slot 4: allocates `0x30`-byte command object | I |
| `0x70011dfbe8` | vtable slot: destroys members, tail `f_700061ccc0` | I |
| `0x70011dfc4c` | slot 4: allocates `0x30` bytes then fills and dispatches | I |
| `0x70011e0278` | initialises command object: kind 7, vtable at `+0x490` | I |
| `0x70011e0300` | sets vptr from `+0x950` then calls `f_70011e04a0` | I |
| `0x70011e04a0` | releases render state at `+0xf8` through table at `+0xd00` | I |
| `0x70011e085c` | slot 1: destroy then free; else compares field `+0x2c` | I |
| `0x70011e08c0` | builds draw packet from state at `+0xd00` and `+0xd38` | I |
| `0x70011e1170` | finds nth set bit in occupancy mask at `+0x68` | I |
| `0x70011e1280` | finds nth set bit in occupancy mask at `+0x90` | I |
| `0x70011e1390` | finds nth set bit in occupancy mask at `+0x40` | I |
| `0x70011e14a0` | hash insert with `__next_prime` growth, tail `f_70011e1820` | I |
| `0x70011e1820` | allocates alignment-checked bucket array, tail `f_70011e1a80` | I |
| `0x70011e1c80` | destroys subobjects at `+0x100` and `+0x140` | I |
| `0x70011e1d78` | queries 3-entry table via `f_70005f6480`, returns `+0xbc8` | I |
| `0x70011e20e0` | destroys four members at `+0xc10`, tail `f_70011e2130` | I |
| `0x70011e2130` | destroys intensity members at `+0xf70`, tail `f_70011e21a0` | I |
| `0x70011e2a68` | constructs Flux broker, initialises handle at `+0xb0` | C |
| `0x70011e2ab0` | decrements reference count at `+0x58` of object `+0xb0` | I |
| `0x70011e2ba0` | compares node with global at `+0x6b8` then updates | I |
| `0x70011e2dc4` | stamps record id from `+0x4a8`, zeros fields `+0xc`..`+0x24` | I |
| `0x70011e2e48` | relinks object at `+0xb0` against global at `+0x3b0` | I |
| `0x70011e2f60` | destroys members at `+0x48` and `+0x28`, releases `+0x20` | I |
| `0x70011e3040` | recursive group walk calling Method_RecurseGroup | C |
| `0x70011e3284` | dispatches Method_Light for object at `+0xb0` | C |
| `0x70011e3308` | checks `0x41`-byte record tail, calls `f_70011efa80` | I |
| `0x70011e3734` | returns pointer to `+0xbf8` when flags at `+0xc00` allow | I |
| `0x70011e37d0` | constructs Texture-brokered object, reads flag at `+0x24` | C |
| `0x70011e39b0` | releases object at `+0x38` with refcount at `+0x58` | I |
| `0x70011e3ae0` | updates light type<=3, ORs flag byte at `+0x7c` | I |
| `0x70011e4040` | compares owner pointer with global at `+0x738`, notifies | I |
| `0x70011e4150` | copies light id from `+0x4a8` into output `+0x78` | I |
| `0x70011e421c` | packs position at `+0x58` and float at `+0x60` | I |
| `0x70011e42e4` | converts 2-float value at `+0xa4` into result `+0x9c` | I |
| `0x70011e431c` | light path for type<=3, reads and writes sub-records | I |
| `0x70011e4900` | computes spherical angles with atan2f, asinf, cosf | I |
| `0x70011e4a50` | large sample loop calling sinf and cosf | I |
| `0x70011e65d0` | initialises record: owner id `+0x4a8`, subobject at `+0x10` | I |
| `0x70011e665c` | destroys five string members at `+0x10` through `+0x48` | I |
| `0x70011e669c` | clamps and writes three components to output `x2` | I |
| `0x70011e68f4` | initialises record with id and subobject at `+0x20` | I |
| `0x70011e696c` | initialises record with id and subobject at `+0x18` | I |
| `0x70011e69e0` | applies madd chain to 3-float vector, matrix multiply | I |
| `0x70011e7b40` | computes 0.5-scaled parameter for light of type 3 | I |
| `0x70011e7df0` | normalises type at `+0x8` to 2, calls `f_70011e7b40` | I |
| `0x70011e7f00` | dispatches broadcaster methods through table at `+0xe28` | C |
| `0x70011ea240` | releases set entries from `+0xd08`, tears down `+0x58` list | I |
| `0x70011eaa14` | loads stadium `FlareNSW` assets listed at `+0xf68` | C |
| `0x70011eb134` | copy-assigns object at `+0x8` via `f_700054aabc` | I |
| `0x70011ec820` | initialises node from global `+0x3b0` and 0.1 float | I |
| `0x70011ec948` | rebuilds light rig on change, logs via `f_70011eb184` | C |
| `0x70011ecb14` | dispatches 0x1e0x0x40 grid job over lights at `+0xd30` | I |
| `0x70011ed470` | allocates and copies entries of set at `+0xd08` | I |
| `0x70011ed5c0` | indexes light array at `+0x150` with `0x18`-byte stride | I |
| `0x70011ed688` | serialises object to JSON with nlohmann calls | C |
| `0x70011ee074` | vtable slot: destroys members, tail `f_700061cd50` | I |
| `0x70011ee0d8` | slot 4: allocates `0x30`-byte object and clones members | I |
| `0x70011ee188` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011ee1ec` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011ee29c` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011ee300` | slot-4 thunk: copies `0x30` bytes then tail `f_70011ee76c` | I |
| `0x70011ee76c` | registers four Method_Broadcaster members into table at `+0x5b8` | C |
| `0x70011ef138` | slot-2 factory: new `0x10`-byte object holding vtable`+0x5b8` | I |
| `0x70011ef174` | slot-6 factory: switches on `LD32[x1+0x10]`, new `0xb8` | I |
| `0x70011ef1e4` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011ef248` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011ef2f8` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011ef35c` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011ef40c` | slot-1 thunk returning this plus `0xbc8` | I |
| `0x70011ef4fc` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011ef5ac` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011ef610` | slot-4 thunk: `0x30`-byte copy with unwind path `f_7000012630` | I |
| `0x70011efa80` | grows a 64-byte-element vector, reallocating storage | I |
| `0x70011efc30` | walks container entries at `+0x58`, erasing, calls `f_7000602130` | I |
| `0x70011efdb0` | rebuilds hash table: `__next_prime` sizing then rehash | C |
| `0x70011f0190` | allocates a hash node array, then links nodes | I |
| `0x70011f03f0` | hash insert: compares key with table at `+0x3b0` | I |
| `0x70011f1314` | copy-constructs `0x30`-byte object, frees it on unwind | I |
| `0x70011f1e6c` | slot-2 factory: new `0x10`-byte object holding vtable`+0xb90` | I |
| `0x70011f1ea8` | slot-6 factory: new `0x3f0`-byte `FlareNSW` object | C |
| `0x70011f1f18` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011f1f7c` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011f202c` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011f2090` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011f2140` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011f21a4` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011f2254` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011f22b8` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011f2368` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011f23cc` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011f247c` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011f24e0` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011f2590` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011f25f4` | slot-4 thunk: `0x30`-byte copy then tail `f_70006075a0` | I |
| `0x70011f27e4` | clones the `0x50`-byte sub-object pointed at `+0x40` | I |
| `0x70011f29a4` | relinks two list nodes at `+0x20`, frees the replaced | I |
| `0x70011f2ae8` | slot-2 factory: new `0x10` with vtable`+0xd98` | I |
| `0x70011f3440` | copies an 8-byte-element vector, throws via `f_7001c1fef0` | I |
| `0x70011f3730` | serialises the object to JSON and stores at `+0xd08` | C |
| `0x70011f3b3c` | slot-2 factory: new `0x10`-byte object holding vtable`+0xe28` | I |
| `0x70011f3b78` | slot-6 factory: new `0xc0` object via `f_70011e37d0` | I |
| `0x70011f3bf0` | relinks two object nodes at `+0x20`, frees the replaced | I |
| `0x70011f3d34` | slot-2 factory: new `0x10` with vtable`+0xe70` | I |
| `0x70011f3e1c` | slot-1 thunk returning this plus `0xbc8` | I |
| `0x70011f3f0c` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011f3fbc` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011f4020` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011f40d0` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011f4134` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011f41e4` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011f4248` | slot-4 thunk: new `0x30`, initialises `+0x4c0`, tail `f_70011f430c` | I |
| `0x70011f430c` | iterates lights, tests flag byte at `+0x5e`, gathers floats | I |
| `0x70011f4860` | destroys fields at `+0x18`/`+0x28` and deletes `+0x8` | I |
| `0x70011f4fc8` | creates a `0x88`-byte shader object via `FluxClassBroker` | C |
| `0x70011f5010` | destroys the object at `+0x8` then clears `+0x0` | I |
| `0x70011f50dc` | resolves a resource through `+0x180`/`+0x188` and forwards it | I |
| `0x70011f5120` | tail `f_70011f48e4` with pointer at `+0x8` (pixel shader) | C |
| `0x70011f5128` | resolves a resource through `+0x180`/`+0x188` and forwards it | I |
| `0x70011f5170` | lazily builds the lighting system object at `+0xd0` | I |
| `0x70011f52d8` | registers four Method_Broadcaster members at `+0xf98` | C |
| `0x70011f5c38` | slot-2 factory: new `0x10`-byte object holding vtable`+0xf98` | I |
| `0x70011f5c74` | slot-6 factory: new `0x10` then `f_70011f4fc8` | I |
| `0x70011f5ce4` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011f5d48` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011f5df8` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011f5e5c` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011f5f0c` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011f5f70` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011f6020` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011f6084` | slot-4 thunk: `0x30`-byte copy then tail `f_70000001d0` | I |
| `0x70011f6804` | lazily constructs the singleton object at `+0xf88` | I |
| `0x70011f6960` | initialises fields `+0x10`, `+0x18` and flag `+0x70`=1 | I |
| `0x70011f6b10` | queues a deferredSimple loading-screen pass with ST32 fields | C |
| `0x70011f6cb0` | render-state submit: checks `+0xcd8` then g_pRenderState path | C |
| `0x70011f7040` | releases counters at `+0xf90`, `+0xf94` and `+0xf98` | I |
| `0x70011f7090` | atomically decrements `+0xf90`, re-increments at zero | I |
| `0x70011f70e0` | builds a command header then kicks the graphics context | I |
| `0x70011f7240` | flushes the graphics context when the flag byte is set | I |
| `0x70011f72c0` | writes a 5-byte command at `+0x130` (`0xff7f0000`, 1) | I |
| `0x70011f7370` | returns the constant 1 | I |
| `0x70011f7380` | shader-bank loader walking `0x18`-byte entries, advances `+0x10` | C |
| `0x70011f7b00` | frees and rebuilds the shader cache at `+0xd10` | I |
| `0x70011f7ce0` | rebuilds shader entry list, clears `+0x60`, frees old | I |
| `0x70011f7fb0` | sets buffer fields: pointer `+0x10`, stride*count `+0x28` | I |
| `0x70011f8044` | clears flag bit1 at `+0x5` and returns pointer `+0x10` | I |
| `0x70011f805c` | stores pointer `+0x18` and size `+0x28`, sets flag bit1 | I |
| `0x70011f80a0` | kicks a draw through g_pGpuState, lazily creating `+0xd90` | I |
| `0x70011f8190` | kicks the `+0xd30` command buffer with g_pGpuState | I |
| `0x70011f82a0` | binds buffers and submits a draw via the graphics context | I |
| `0x70011f8494` | draws instanced geometry from the `+0x109000` block | I |
| `0x70011f8f50` | wraps `f_70011f8600` with a lazy `+0xd90` command and kick | I |
| `0x70011f9030` | binds buffers via `f_70005a8b18` then kicks the context | I |
| `0x70011f9150` | scans the `+0xf8` vector and returns `LD32[+0x64]` | I |
| `0x70011f91a0` | registers a render target at `+0x158`, tail `f_70012e6794` | I |
| `0x70011f93c4` | slot-0: forwards this`+0x10` of `+0x178` via `f_70012e794c` | I |
| `0x70011f940c` | deleting destructor: calls `f_70011f93c4` then frees | I |
| `0x70011f9430` | slot-6 draw: `f_70005a9810` bind then `f_700129f0b8` | I |
| `0x70011f95f0` | slot-7 draw: `f_70011d79e0` with `f_70012fdd20`, tail `f_70012e7974` | I |
| `0x70011f98d0` | builds the draw packet at `+0x40` from `+0xd00`/`+0xd38` | I |
| `0x70011f9d2c` | slot-13: calls `f_70011f98d0` then `f_70005aa190` | I |
| `0x70011f9ff0` | slot-14 per-thread draw using bytes at +0/`+0x8` | I |
| `0x70011fa3b8` | slot-17 draw: `f_70012e7550` then a context kick | I |
| `0x70011fa49c` | slot-16 draw: `f_70012e7464` then a context kick | I |
| `0x70011fa5a4` | slot-18: tail `f_70005aa10c` with the graphics context | I |
| `0x70011fa630` | slot-19: tail `f_70005a9374` with the graphics context | I |
| `0x70011fa6bc` | slot-21: `f_70005af040` then `f_70005aa0d4` | I |
| `0x70011fa7fc` | slot-10: returns 1 when the context pointer matches | I |
| `0x70011fa874` | initialises header `+0x8`/`+0x10`/`+0x14` then calls `f_70011faab0` | I |
| `0x70011fabe0` | copies a large object graph after comparing `+0xbb0` | I |
| `0x70011fb4e0` | destroys three vertex streams at `+0x18`/`+0x58`/`+0x98` | I |
| `0x70011fb650` | walks the `LD32[+0x2d8]` entries calling `f_70005ee6e0` per item | I |
| `0x70011fc3dc` | registers two Method_Broadcaster members at `+0x230` | C |
| `0x70011fc9a8` | slot-2 factory: new `0x10`-byte object holding vtable`+0x230` | I |
| `0x70011fc9e4` | slot-6 factory: new `0x150`-byte `CardSweepPtxWear` object | C |
| `0x70011fca54` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011fcab8` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70011fcb68` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70011fcbcc` | slot-4 clone writing 2 bytes at `+0x92` | I |
| `0x70011fd6b0` | destroys the `+0xb0` list walking nodes at `+0x58` | I |
| `0x70011fdb90` | loads a .tex asset, binds at `+0x78`, keeps handle `+0x98` | C |
| `0x70011fe68c` | constructs object: owner `+0x0`, counter `+0x8`, inits `+0x20`/`+0x40` | I |
| `0x70011fe710` | resets `+0x0` then compares with the value at `+0x48` | I |
| `0x70011fe7b4` | constructs second variant: owner `+0x0`, clears `+0x98` | I |
| `0x70011fe830` | appends an 8-byte element to the vector at `+0x8` | I |
| `0x70011fe940` | resolves an element at `+0x2b0`, tail `f_700054aabc` | I |
| `0x70011fe9c0` | copies one field from the `+0x8` element into the output | I |
| `0x70011fea70` | compares `+0x50` with `+0x2e0` then walks the `+0xdd8` list | I |
| `0x70011fed28` | registers a `FluxClassBroker` instance and zeroes members | C |
| `0x70011fed70` | destroys the tree at `+0x20` recursively, frees `+0x8` | I |
| `0x70011feeb0` | releases the resource tree rooted at `+0x28` | I |
| `0x70011ff070` | reloads from JSON, loads .tex, calls `f_70011ff2d0` | C |
| `0x70011ff2d0` | binds a Texture value into `+0x88`, then `f_70012084c0` | C |
| `0x70011ff480` | iterates a pointer range, destroying entries via `f_70012fdd20` | C |
| `0x70011ff5ec` | registers a class plus three sub-objects; inits maps | C |
| `0x70011ff710` | copies a struct containing three hash maps | C |
| `0x70011ff960` | frees the list at `+0xe8`/`+0xf0` until empty | I |
| `0x70011ffb50` | releases four map sub-objects at `+0x9a8`, `+0x6a8`, `+0x3a8`, `+0xa8` | I |
| `0x70011ffcac` | writes object fields as JSON at `+0x18`/`+0x8` | C |
| `0x70011ffe28` | lazily builds a string from `+0xc80` table under a guard | C |

</details>
<details>
<summary><code>0x7001200000</code> – <code>0x700123ffff</code> · 440 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001200440` | per-frame update over `+0x28` children using s_fDeltaTime | C |
| `0x7001200a28` | per-frame update over `+0x28` children, pool allocates | I |
| `0x7001200b9c` | per-frame update over `+0x28` children then frees | I |
| `0x7001201bc8` | slot-2 factory: new `0x10`-byte object holding vtable`+0x330` | I |
| `0x7001201c04` | slot-6 factory: new `0x170`-byte `AssociatedObjects` instance | C |
| `0x7001201db4` | clones the `0x50`-byte sub-object pointed at `+0x40` | I |
| `0x7001201f74` | relinks two nodes at `+0x20` and frees the replaced | I |
| `0x70012020b8` | slot-2 factory then tail `f_70011fd7ec` keyed on compare | I |
| `0x700120210c` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x7001202170` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x7001202220` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x7001202284` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x7001202334` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x7001202398` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x7001202448` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x70012024ac` | slot-4 thunk: `0x30`-byte copy, unwind via `f_7000012630` | I |
| `0x700120291c` | registers three Method_Broadcaster members at `+0x520` | C |
| `0x7001203198` | slot-2 factory: new `0x10`-byte object holding vtable`+0x520` | I |
| `0x70012031d4` | slot-6 factory: new `0x38`-byte object via `f_70011fed28` | I |
| `0x7001203384` | clones the `0x50`-byte sub-object pointed at `+0x40` | I |
| `0x7001203544` | relinks two nodes at `+0x20` and frees the replaced | I |
| `0x7001203688` | slot-2 factory then tail `f_70011ff070` | I |
| `0x70012036dc` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x7001203740` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x70012037f0` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x7001203854` | slot-4 thunk: `0x30`-byte copy with unwind via `f_7000012630` | I |
| `0x7001203cbc` | registers four Method_Broadcaster members at `+0x6a0` | C |
| `0x70012049fc` | slot-2 factory: new `0x10`-byte object holding vtable`+0x6a0` | I |
| `0x7001204a38` | slot-6 factory: new `0xcb0`-byte object via `f_70011ff5ec` | I |
| `0x7001204aa8` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x7001204b0c` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x7001204bbc` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x7001204c20` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x7001204cd0` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x7001204d34` | slot-4 thunk: allocates `0x30` bytes, runs three ctor helpers | I |
| `0x7001204de4` | slot-1 thunk: adds `0x10` to this and tail-dispatches | I |
| `0x7001204e48` | slot-4 thunk: `0x30`-byte copy then tail `f_70006075a0` | I |
| `0x7001205038` | clones the `0x50`-byte sub-object pointed at `+0x40` | I |
| `0x70012051f8` | relinks two nodes at `+0x20` and frees the replaced | I |
| `0x700120533c` | slot-2 factory: new `0x10` with vtable`+0x800`, rethrows | I |
| `0x7001205750` | copy-constructs a hash map: `__next_prime` then `f_70012059f0` | C |
| `0x70012058a0` | copy-constructs a second hash map | C |
| `0x70012059f0` | allocates the bucket array, throws bad_array_new_length when misaligned | C |
| `0x7001205c50` | rehashes: memcmp keys, memmove nodes, grows via `__next_prime` | C |
| `0x7001206120` | allocates the second map's bucket array | C |
| `0x7001206380` | rehashes the second map via memcmp and `f_70012067d8` | C |
| `0x70012067d8` | copies a string-keyed node: new plus memmove | C |
| `0x7001206910` | allocates and copies a vector of nodes, checks length | C |
| `0x7001206e00` | serialises members to JSON, throws with file and line | C |
| `0x7001207140` | reads JSON fields into the object at `+0xd98` | C |
| `0x7001207548` | recursively destroys a tree, then frees the `+0x20`/`+0x30` nodes | I |
| `0x70012077e0` | builds a JSON array of members for serialisation | C |
| `0x70012079d0` | assigns one object to another: copies strings and maps | I |
| `0x7001207b40` | finds-or-inserts a map node via `f_7001207c20` then copies | I |
| `0x7001207c20` | string-key lookup walking the map with strcmp | C |
| `0x7001207e54` | creates a `0x48`-byte string-keyed node with strlen/memmove | C |
| `0x7001207fc0` | compares keys with memcmp and descends the map | C |
| `0x70012084c0` | grows an 8-byte-element vector, reallocating and freeing old | C |
| `0x7001208b60` | destructor step: frees members of sub-object `+0x9b8`, tails to `f_7001208bd0` | I |
| `0x7001208bd0` | destructor step: frees members of sub-object `+0x9c8`, tails to `f_7001208c80` | I |
| `0x7001208c80` | destructor step: frees members of sub-object `+0x9d8`, tails to `f_7001208cf0` | I |
| `0x7001208cf0` | destructor step: frees members of sub-object `+0x9e8`, tails to `f_7001208d40` | I |
| `0x7001208d40` | destructor step: frees members of sub-object `+0x9f8`, tails to `f_7001208da0` | I |
| `0x7001208da0` | destructor step: frees sub-object `+0xa08` members `0x4b0-0x4d0`, tails `f_7001209030` | I |
| `0x7001209030` | destructor step: frees sub-object `+0xa18` members `0x4f0-0x510`, tails `f_70012092e0` | I |
| `0x70012092e0` | destructor step: frees sub-object `+0xa28` members, tails to `f_7001209320` | I |
| `0x7001209320` | final destructor step: frees `+0xa38` members, then tears down via `f_700120d3e0` | I |
| `0x700120a6c0` | accessor: returns this`+0xff0` | I |
| `0x700120a6d0` | accessor: returns this`+0x5a0` | I |
| `0x700120a6e0` | allocates a linked node with operator new, inserts it via `f_70005fbb40` | I |
| `0x700120a840` | lazily allocates and initialises the cached object at `+0x18` | I |
| `0x700120aa40` | lazily allocates and initialises the cached object at `+0x20` | I |
| `0x700120ac3c` | recursively frees tree nodes via `+0x0` and `+0x8`, then free | I |
| `0x700120ac80` | allocates a linked node with operator new, inserts it via `f_70005fbb40` | I |
| `0x700120ade0` | lazily allocates and initialises the cached object at `+0x18` | I |
| `0x700120afe0` | lazily allocates and initialises the cached object at `+0x20` | I |
| `0x700120b1dc` | recursively frees tree nodes via `+0x0` and `+0x8`, then free | I |
| `0x700120b220` | allocates a linked node with operator new, inserts it via `f_70005fbb40` | I |
| `0x700120b380` | lazily allocates and initialises the cached object at `+0x18` | I |
| `0x700120b580` | lazily allocates and initialises the cached object at `+0x20` | I |
| `0x700120b77c` | recursively frees tree nodes via `+0x0` and `+0x8`, then free | I |
| `0x700120b7c0` | allocates a linked node with operator new, inserts it via `f_70005fbb40` | I |
| `0x700120b920` | lazily allocates and initialises the cached object at `+0x18` | I |
| `0x700120bb20` | lazily allocates and initialises the cached object at `+0x20` | I |
| `0x700120bd1c` | recursively frees tree nodes via `+0x0` and `+0x8`, then free | I |
| `0x700120bd60` | allocates a linked node with operator new, inserts it via `f_70005fbb40` | I |
| `0x700120bec0` | lazily allocates and initialises the cached object at `+0x18` | I |
| `0x700120c0c0` | lazily allocates and initialises the cached object at `+0x20` | I |
| `0x700120c2bc` | recursively frees tree nodes via `+0x0` and `+0x8`, then free | I |
| `0x700120c300` | allocates a linked node with operator new, inserts it via `f_70005fbb40` | I |
| `0x700120c460` | lazily allocates and initialises the cached object at `+0x18` | I |
| `0x700120c660` | lazily allocates and initialises the cached object at `+0x20` | I |
| `0x700120c85c` | recursively frees tree nodes via `+0x0` and `+0x8`, then free | I |
| `0x700120c8a0` | allocates a linked node with operator new, inserts it via `f_70005fbb40` | I |
| `0x700120ca00` | lazily allocates and initialises the cached object at `+0x18` | I |
| `0x700120cc00` | lazily allocates and initialises the cached object at `+0x20` | I |
| `0x700120cdfc` | recursively frees tree nodes via `+0x0` and `+0x8`, then free | I |
| `0x700120ce40` | allocates a linked node with operator new, inserts it via `f_70005fbb40` | I |
| `0x700120cfa0` | lazily allocates and initialises the cached object at `+0x18` | I |
| `0x700120d1a0` | lazily allocates and initialises the cached object at `+0x20` | I |
| `0x700120d39c` | recursively frees tree nodes via `+0x0` and `+0x8`, then free | I |
| `0x700120d3e0` | allocates a linked node with operator new, inserts it via `f_70005fbb40` | I |
| `0x700120d540` | lazily allocates and initialises the cached object at `+0x18` | I |
| `0x700120d740` | lazily allocates and initialises the cached object at `+0x20` | I |
| `0x700120d93c` | recursively frees tree nodes via `+0x0` and `+0x8`, then free | I |
| `0x700120da90` | destroys members `+0x8`/`+0x10` and releases the ref-counted `+0x0` | I |
| `0x700120dcc8` | null-checks `+0x208`, initialises render state, writes `+0x1f0` | I |
| `0x700120de90` | null-checks `+0x208` then long render-state path, frees buffer | I |
| `0x700120eb3c` | allocates `0x10` bytes and stores this`+0x9b0` | I |
| `0x700120eb78` | type switch: constructs the `0x38`-byte line-width command or frees it | C |
| `0x700120ebe8` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006071b0` | I |
| `0x700120ec4c` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x700120ecfc` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006072d0` | I |
| `0x700120ed60` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x700120ee10` | dispatch thunk: loads vtable `+0x228` entry, tails `f_700061ccc0` | I |
| `0x700120ee74` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x700120f064` | allocates a `0x50`-byte callable comparing member `+0x40` via `f_700120f224` | I |
| `0x700120f224` | compares two objects' `+0x20` members and frees temporaries | I |
| `0x700120f368` | allocates `0x10` bytes and stores this`+0xad8` | I |
| `0x700120fde0` | releases `+0x10`/`+0x18` resources, tails to `f_70005c1610` | I |
| `0x70012100d4` | releases `+0x10`/`+0x18` then loads a .tex texture via `f_70012f73a0` | C |
| `0x7001210c40` | graphics submit path gated by flag `+0x48`, waits with 'hang in kick' | C |
| `0x7001211998` | allocates `0x10` bytes and stores this`+0xb68` | I |
| `0x70012119d4` | type switch: creates the `0xe0`-byte '<empty>' text item or frees it | C |
| `0x7001211b84` | allocates a `0x50`-byte callable comparing member `+0x40` via `f_7001211d44` | I |
| `0x7001211d44` | compares two objects' `+0x20` members and frees temporaries | I |
| `0x7001211e88` | allocates `0x10` bytes at this`+0xbe8`, compares type ids via `f_700120fb00` | I |
| `0x7001211edc` | dispatch thunk: loads vtable `+0x228` entry, tails `f_700061ccc0` | I |
| `0x7001211f40` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x7001211ff0` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006072d0` | I |
| `0x7001212054` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x7001212104` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006104f0` | I |
| `0x7001212168` | allocates a `0x30`-byte callable, returns pointer this`+0xbf0` | I |
| `0x7001212950` | constructs the ps5/`Gen5FieldTextures` object and zeroes its fields | C |
| `0x7001212bc0` | destructor: releases `+0xd0`/`+0xd8` and frees owned buffers | I |
| `0x7001213754` | constructs the `G5ScreenBloom` post-effect object | C |
| `0x7001213860` | destroys the bloom object: resets `+0x20` container, walks `+0x18` list | I |
| `0x7001213d34` | clears flag `+0x14`, binds `LightRig` and Camera from `+0x18` | C |
| `0x7001213de8` | applies render-state settings when the `+0x14` flag is dirty | I |
| `0x7001214948` | allocates `0x10` bytes and stores this`+0xd48` | I |
| `0x7001214984` | type switch: creates the `0x180`-byte Gen5 field-textures object or destroys it | C |
| `0x70012149f4` | dispatch thunk: loads vtable `+0x228` entry, tails `f_700061ccc0` | I |
| `0x7001214a58` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x7001214b08` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006075a0` | I |
| `0x7001214b6c` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x7001214c1c` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006072d0` | I |
| `0x7001214c80` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x7001214d30` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006104f0` | I |
| `0x7001214d94` | allocates a `0x30`-byte callable, then a 707-op body ending in free | I |
| `0x7001215c18` | allocates `0x10` bytes and stores this`+0xeb8` | I |
| `0x7001215c54` | type switch: creates the `0xc8`-byte `G5ScreenBloom` or frees it | C |
| `0x7001215cc4` | dispatch thunk: loads vtable `+0x228` entry, tails `f_700061ccc0` | I |
| `0x7001215d28` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x7001215dd8` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006075a0` | I |
| `0x7001215e3c` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x7001215eec` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006072d0` | I |
| `0x7001215f50` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x7001216000` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006104f0` | I |
| `0x7001216064` | allocates a `0x30`-byte callable, 566-op body, tails `f_70005c1610` | I |
| `0x7001216bc8` | initialises object: constructs base `f_7001218c50`, zeroes `+0x8`/`+0x10` | I |
| `0x7001216c00` | releases the ref-counted object at `+0x0` and clears it | I |
| `0x7001216cbc` | compares type id from `+0x678`, logs 'no `FluxAttributeConversion`' on mismatch | C |
| `0x7001216f6c` | constructs via `f_7001218e10` and clears the container with `f_70005f4f50` | I |
| `0x7001216fac` | lazily creates the object at `+0x428` and returns it | I |
| `0x7001217130` | returns cached item at `+0xf88`, creating via `f_7001216fac` when flagged | I |
| `0x7001217178` | enumerates Method_Broadcaster members from `+0xe0` via `f_70005f98f4` | C |
| `0x7001217a28` | allocates `0x10` bytes and stores this`+0x28` | I |
| `0x7001217a64` | type switch: creates the `0x18`-byte object or releases it | I |
| `0x7001217c14` | allocates a `0x50`-byte callable comparing member `+0x40` via `f_7001217dd4` | I |
| `0x7001217dd4` | compares two objects' `+0x20` members and frees temporaries | I |
| `0x7001217f18` | allocates `0x10` bytes and stores this`+0xa8` | I |
| `0x7001217f54` | JSON writer: picks `f_700061bf60` or `f_700061bda0` for the value | C |
| `0x7001217f80` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006104f0` | I |
| `0x7001217fe4` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x7001218094` | dispatch thunk: loads vtable `+0x228` entry, tails `f_7000607480` | I |
| `0x70012180f8` | allocates a `0x30`-byte callable, 208-op body, tail `f_7000012630` | I |
| `0x700121855c` | forwards member `+0x430` and a stack value to `f_7001218580` | I |
| `0x7001218784` | dispatch thunk: loads vtable `+0x228` entry, tails `f_7000607480` | I |
| `0x70012187e8` | allocates a `0x30`-byte callable, 566-op body, tails `f_70005c1610` | I |
| `0x7001219348` | constructs via `f_700121b6c0` and zeroes `+0x28`/`+0x50`/`+0x58` | I |
| `0x70012193c0` | releases `+0x50`/`+0x68` members and the ref-counted object at `+0x0` | I |
| `0x700121948c` | writes the object's `+0x10` and `+0x50` fields into JSON | C |
| `0x7001219620` | large reflection read: checks type id at `+0x10`, builds record `f_7001219c80` | I |
| `0x7001219c80` | initialises a record: copies the `+0x4a8` dword to `+0x8` | I |
| `0x7001219d00` | updates the list entry at `+0xdd8` matching the `+0x50` key | I |
| `0x7001219f1c` | binds the texture id at `+0x5c` as 'ball-normal' | C |
| `0x7001219f30` | enumerates reflected members from `+0x228` over the `+0xe0` list | I |
| `0x700121aa88` | allocates `0x10` bytes and stores this`+0x228` | I |
| `0x700121aac4` | type switch: creates the `0x70`-byte object or releases it | I |
| `0x700121ac74` | allocates a `0x50`-byte callable comparing member `+0x40` via `f_700121ae34` | I |
| `0x700121ae34` | compares two objects' `+0x20` members and frees temporaries | I |
| `0x700121af78` | allocates `0x10` bytes at this`+0x2a8` then writes JSON | I |
| `0x700121afcc` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006104f0` | I |
| `0x700121b030` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x700121b0e0` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006071b0` | I |
| `0x700121b144` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x700121b1f4` | dispatch thunk: loads vtable `+0x228` entry, tails `f_7000607480` | I |
| `0x700121b258` | allocates a `0x30`-byte callable, 426-op body, tails `f_70005c1610` | I |
| `0x700121bb08` | constructs via `f_700121d480`, sets float defaults -0.5 and 0.5 | I |
| `0x700121bbe0` | releases the `+0x28` member and the ref-counted object at `+0x0` | I |
| `0x700121bca0` | copies a record after checking the type id from the `+0x678` table | I |
| `0x700121bd70` | enumerates reflected members stored from `+0x3e0` over the `+0xe0` list | I |
| `0x700121c828` | allocates `0x10` bytes and stores this`+0x3e0` | I |
| `0x700121c864` | type switch: creates the `0x30`-byte object or releases it | I |
| `0x700121ca14` | allocates a `0x50`-byte callable comparing member `+0x40` via `f_700121cbd4` | I |
| `0x700121cbd4` | compares two objects' `+0x20` members and frees temporaries | I |
| `0x700121cd18` | allocates `0x10` bytes and stores this`+0x460` | I |
| `0x700121cd54` | JSON writer: dispatches to `f_700121d640` or `f_700121d800` | C |
| `0x700121cd80` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006104f0` | I |
| `0x700121cde4` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x700121ce94` | dispatch thunk: loads vtable `+0x228` entry, tails `f_7000607510` | I |
| `0x700121cef8` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x700121cfa8` | dispatch thunk: loads vtable `+0x228` entry, tails `f_7000607480` | I |
| `0x700121d00c` | allocates a `0x30`-byte callable then copies `0x122` bytes | I |
| `0x700121d800` | JSON reader building the object through nlohmann json and `+0x2a` flag | C |
| `0x700121ddc0` | destroys the object behind `+0x0`, including its `+0x28` part | I |
| `0x700121e0d0` | releases the `+0x28` object's buffers and resets its container | I |
| `0x700121e2b4` | writes the `+0x8` JSON attributes via `f_7001222ee0` | C |
| `0x700121f040` | reads the Engine::ePrecompiledBlending attribute and converts it | C |
| `0x700121f7b0` | initialises a record: `+0x4a8` dword to `+0x8`, sets `+0x28`/`+0x48` | I |
| `0x700121f830` | sets flag `+0x2a`, rebuilds buffers via `f_700121e0d0` and `f_7001223660` | I |
| `0x700121f990` | linear search of the `+0x68` list for the id at `+0x8` | I |
| `0x700121f9f0` | returns cached `+0x80` value, else rebuilds via `f_7001223838` | I |
| `0x70012200d0` | rebuilds the `+0x0`/`+0x28` object via `f_70005d4440`, frees the old | I |
| `0x7001220310` | empty body: does nothing and returns | H |
| `0x7001220320` | sets up and submits a render pass, writing flag `+0x1ed` | C |
| `0x7001220c50` | reads the `CameraBase` at `+0x18` and updates camera state | C |
| `0x700122121c` | enumerates reflected members from `+0x598` over the `+0xe0` list | I |
| `0x7001221fc8` | allocates `0x10` bytes and stores this`+0x598` | I |
| `0x7001222004` | type switch: creates the `0x158`-byte object or destroys it | I |
| `0x70012221b4` | allocates a `0x50`-byte callable comparing member `+0x40` via `f_7001222374` | I |
| `0x7001222374` | compares two objects' `+0x20` members and frees temporaries | I |
| `0x70012224b8` | allocates `0x10` bytes at this`+0x618` then writes JSON | I |
| `0x700122250c` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006104f0` | I |
| `0x7001222570` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x7001222620` | dispatch thunk: loads vtable `+0x228` entry, tails `f_700061ccc0` | I |
| `0x7001222684` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x7001222734` | dispatch thunk: loads vtable `+0x228` entry, tails `f_70006072d0` | I |
| `0x7001222798` | allocates a `0x30`-byte callable wrapping the member at `+0x20` | I |
| `0x7001222848` | dispatch thunk: loads vtable `+0x228` entry, tails `f_700061cd50` | I |
| `0x70012228ac` | allocates a `0x30`-byte callable then copies `0x122` bytes | I |
| `0x70012230a0` | JSON read path: copies `0x122` bytes then tails to `f_70012234e0` | C |
| `0x70012234e0` | builds the JSON object for reflection via `f_7000013438` | C |
| `0x7001223660` | grows a `std::vector:` operator new, capacity math, length check | C |
| `0x700122397c` | guarded singleton accessor returning the pointer at `+0xb18` | I |
| `0x7001223b74` | guarded first-use constructor: zeroes `+0x50`, calls `f_7001243a70` | I |
| `0x7001223c70` | allocates a `0x38`-byte object and dispatches a virtual from `+0x638` | I |
| `0x7001223ce4` | copies the `+0x40` pointer into `+0x48` and frees it | I |
| `0x7001224094` | lazily builds the Options object at `+0x360`, tails `f_70013e17f0` | C |
| `0x7001224780` | inserts an element at `+0x10` then redraws via `f_7001224898` | I |
| `0x7001224898` | draws the `ImGui` widget for the item at `+0x690` | C |
| `0x7001224c24` | checks the `+0x38` index, then inserts and redraws the item | I |
| `0x7001224c9c` | copies the dwords `+0x38`/`+0x3c`/`+0x40` to the destination | I |
| `0x7001225268` | reads objectLoaded/defaultState/eventPacket/clipChildren from the UI node | C |
| `0x7001225850` | hides the kitkat/pointer.bmp cursor when flag `+0x78` is set | C |
| `0x7001225868` | renders the UI overlay when `+0x78` is set, using `GraphicsContext` | I |
| `0x7001225a1c` | draws the panel with float rect math when `+0x78` is set | I |
| `0x7001225e64` | forwards a position pair to the panel draw `f_7001225a1c` | I |
| `0x7001225f88` | tests byte at `+0x78` then calls `f_70012fbc20` and `f_70012fcae4` | I |
| `0x70012260f0` | guards on `+0x78`, allocates and registers via `f_70012fbc20` | I |
| `0x70012263a0` | sets byte at `+0x389` and reads Engine g_pGpuState `+0xd30` | I |
| `0x7001226b98` | render-before-players pass writing 32-bit entries at indexed offsets | I |
| `0x7001227084` | frees the object at `+0x38` after reading byte `+0x790` | I |
| `0x70012270f0` | orders two objects by their `+0x20` keys | I |
| `0x700122722c` | orders two objects by their `+0x20` keys | I |
| `0x7001227368` | compares `+0x20` keys, ties forward to `f_70012274b8` | I |
| `0x70012274bc` | grows vector: allocates, memmoves elements, frees old storage | I |
| `0x7001227620` | operator new(`0x10`) clone storing class pointer `+0x7e8` | I |
| `0x7001227680` | operator new(`0x10`) clone storing class pointer `+0x830` | I |
| `0x7001227710` | operator new(`0x10`) clone storing class pointer `+0x878` | I |
| `0x7001227774` | operator new(`0x20`) then float divide of stored vectors | I |
| `0x7001227b40` | clears `+0xc` and fills the struct via `f_70011e669c` | I |
| `0x7001227ce0` | allocates a 4-element buffer and appends the <empty> label | C |
| `0x7001227d94` | extracts a colour byte, scales to float, calls `f_70012b4490` | I |
| `0x7001227dd8` | extracts a colour byte, scales to float, calls `f_70012b56c0` | I |
| `0x7001227e1c` | closes the render-state guard and appends an <empty> entry | C |
| `0x7001227f40` | render-state guard with `x1` forwarded to `f_70012b36b0` | I |
| `0x7001228070` | builds a render entry: `f_700119ffc4` then `f_70012b3990` | I |
| `0x7001228210` | builds a render entry with default colour 1.0 and 0.0 | I |
| `0x70012283d0` | builds a four-point draw entry from `x1` and `x3` | I |
| `0x70012286e0` | draws probe instances via `f_7001228510` and `f_70012283d0` | I |
| `0x7001228900` | rotates probe points with cosf/sinf then submits `f_7001227e1c` | C |
| `0x7001228a20` | allocates a vector and fills it with cosf/sinf rotated points | C |
| `0x7001228c00` | rotates points with cosf/sinf then appends via `f_70012b36b0` | C |
| `0x7001228da0` | large probe draw path: builds vectors then submits render entries | I |
| `0x7001229580` | builds a buffer via `f_7001228a20` and appends an <empty> entry | C |
| `0x7001229980` | one-time static init writing ints at `+0x78` and `+0x80` | C |
| `0x7001229e80` | rotates with cosf/sinf, compares floats, submits `f_70012b3990` | C |
| `0x700122a420` | builds a rotated quad with cosf/sinf and `f_70012b3d00` | C |
| `0x700122a5d0` | builds rotated geometry with cosf/sinf across 199 ops | C |
| `0x700122a948` | sets constant float params and tails `f_700122a420` with count 8 | I |
| `0x700122a9b0` | sets 0.25 and 0.9 float params, tails `f_700122a5d0` | I |
| `0x700122aa40` | interpolates floats from `x0` fields and stores into `x4` | I |
| `0x700122ac70` | loads a vec3 from `x2` and calls `f_700122aa40` | I |
| `0x700122ad70` | validates input with `f_70013efe54` and branches on its flag | I |
| `0x700122ae64` | qsort comparator computing cross and dot products | C |
| `0x700122aff0` | double comparator returning -1, 0 or 1 | I |
| `0x700122b008` | float vector math storing an interpolant and zero into `x2` | I |
| `0x700122b09c` | validates with `f_70013efe54` then fills via `f_70011e669c` | I |
| `0x700122b2fc` | acquires the graphics context and stores `0xffff` at `+0x8` | I |
| `0x700122b5e0` | checks the engine singleton and thread-local slot `0x11c0` | I |
| `0x700122b670` | reads `+0x298` and submits via `f_70012a2284`, tail `f_70005bd170` | I |
| `0x700122b720` | divides the int at `+0xa8` by the float at `+0x80` | I |
| `0x700122b740` | grows a vector of 24-byte elements using magic `0xaaab` | I |
| `0x700122b8b0` | writes matrix rows with 1.0 and 0.5 constants | I |
| `0x700122b9e0` | solid-angle math using acos, cos, cbrt and sqrt | C |
| `0x700122bc90` | computes lengths and angles with sqrt and `f_700122b9e0` | C |
| `0x700122c26c` | lazily initialises a singleton under `__cxa_guard_acquire` | C |
| `0x700122c3e0` | allocates `0x48` bytes then constructs via `f_70012424d0` | I |
| `0x700122c7b0` | allocates a `0x190`-byte object and constructs it | I |
| `0x700122c7f4` | constructor: `f_70012424d0` then zeroes `+0x10` through `+0x50` | I |
| `0x700122c970` | destructor: calls `f_700122c878` then frees the object | I |
| `0x700122d394` | advances the counter at `+0xe8` modulo 8, then reads `+0xec` | I |
| `0x700122d6e8` | sums two 3-vectors at +0/+8/`+0x10` and scales by 0.5 | I |
| `0x700122da50` | compares `x3+0x10` with the `+0x7d8` singleton, calls `f_700122dd10` | I |
| `0x700122dd10` | large handler: allocates arrays, builds via `f_7001230d24`, frees | I |
| `0x700122e47c` | builds call arguments from `+0x6b8`/`+0x5a0` and calls `f_7001245330` | I |
| `0x700122e510` | returns 0 | I |
| `0x700122e520` | compares `+0xe0` with the `+0x7f8` singleton then runs cleanup | I |
| `0x700122e700` | destroys the list at `+0x70`, stores vtable from `+0xc30` | I |
| `0x700122e770` | compares `+0xe0` with `+0x7d0` then calls `f_700122dd10` | I |
| `0x700122ea0c` | stores `x1` or the `+0x148` default at `+0x178`, calls `f_700122dd10` | I |
| `0x700122eca0` | copies a basic_string into `+0x38` and resizes a vector | I |
| `0x700122f038` | computes box corner deltas from four vectors at `+0x0`..`+0x18` | I |
| `0x7001230ba0` | grows a vector of 24-byte elements and rebuilds entries | I |
| `0x7001230d24` | fma matrix products into `x1`, clears `+0x5c` | I |
| `0x7001230e50` | matches a name with strlen and memcmp then calls `f_7001230f30` | C |
| `0x7001230f30` | returns whether the object id at `+0x28` equals `x1` | I |
| `0x7001230fe0` | sorts a vector with qsort then rebuilds and reallocates | C |
| `0x70012317a0` | compares two 3-vectors at `x8+0x2c`/`+0x34`/`+0x3c` | I |
| `0x7001231810` | builds geometry arrays with `f_7001a20100`/`f_7001a20840` and frees | I |
| `0x7001231be0` | subtracts 3-vectors at `+0x2c` and runs a long processing path | I |
| `0x7001232640` | creates a named object through the memory pools (basic_string) | I |
| `0x7001232820` | copies a manipulator vector, constructs boxToolNearFarPlaneManipulator | C |
| `0x7001232fe0` | parses a number with strtoul and sets the flag at `+0x144` | C |
| `0x7001233098` | fills a `0x20`-byte descriptor from `+0x5a0` and `+0x608` | I |
| `0x70012330bc` | fills a descriptor from `+0x5a0` and `+0x588` | I |
| `0x70012330e0` | fills a descriptor from `+0x5a0` and `+0x590` | I |
| `0x7001233104` | fills a descriptor from `+0x5a0` and `+0x598` | I |
| `0x7001233128` | fills a descriptor from `+0x5a0` and `+0x5b0` | I |
| `0x700123314c` | fills a descriptor from `+0x5a0` and `+0x5c0` | I |
| `0x7001233170` | fills a descriptor from `+0x5a0` and `+0x5f8` | I |
| `0x7001233194` | fills a descriptor from `+0x5a0` and `+0x5b8` | I |
| `0x70012331b8` | fills a descriptor from `+0x5a0` and `+0x5a8` | I |
| `0x70012331dc` | fills a descriptor from `+0x5a0` and `+0x600` | I |
| `0x7001233200` | fills a descriptor from `+0x5a0` and `+0x610` | I |
| `0x7001233230` | destructor freeing the `+0x70` list via `f_7000602130` | I |
| `0x700123329c` | copies floats from `+0x320`..`+0x334` and adds an offset into `x3` | I |
| `0x700123355c` | fills `x2` with a transform from `+0xbc0` and fma | I |
| `0x7001233838` | allocates `0x20` bytes, stores vtable `+0x968`, calls `f_70012338e0` | I |
| `0x70012338e0` | vector insert: allocates, memmoves elements, frees old block | I |
| `0x7001234460` | allocates `0x48` bytes then constructs via `f_70012424d0` | I |
| `0x70012347f0` | allocates a `0xe8`-byte object and constructs it | I |
| `0x7001234834` | constructor: `f_70012424d0` then zeroes `+0x10` through `+0x50` | I |
| `0x7001234958` | destructor: calls `f_70012348b8` then frees the object | I |
| `0x7001234980` | increments the counter at `+0x40` and compares with `+0xb8` | I |
| `0x7001234a50` | one-time init registering via `f_700122b2fc` and `f_7001228070` | I |
| `0x7001234c7c` | tests `x3+0x10` against singleton pointers `+0x468` and `+0x470` | I |
| `0x7001234ca8` | returns 0 | I |
| `0x7001234cb0` | returns 1 when `+0x38` is null, else runs the teardown chain | I |
| `0x7001234e88` | builds a call from `+0xcd0`/`+0xcd8` and calls `f_7001245330` | I |
| `0x7001234f20` | looks up `PropInstance` and creates it via `f_70012260f0` | C |
| `0x7001235290` | rebuilds the saved object graph via `f_70012369e0` and `f_70012353c0` | I |
| `0x70012364f4` | checks `+0x38` then processes via `f_70012369e0`, `f_700123329c` | I |
| `0x7001236620` | compares `+0x20` with the `+0x7f0` singleton then calls `f_70019f2af8` | I |
| `0x700123722c` | fills a descriptor from `+0xcd0` and `+0xd20` | I |
| `0x7001237250` | fills a descriptor from `+0xcd0` and `+0xca8` | I |
| `0x7001237274` | fills a descriptor from `+0xcd0` and `+0xcb0` | I |
| `0x7001237298` | fills a descriptor from `+0xcd0` and `+0xcb8` | I |
| `0x70012372bc` | fills a descriptor from `+0xcd0` and `+0xcc0` | I |
| `0x70012372e0` | fills a descriptor from `+0xcd0` and `+0xce0` | I |
| `0x7001237304` | fills a descriptor from `+0xcd0` and `+0xd08` | I |
| `0x7001237328` | fills a descriptor from `+0xcd0` and `+0xcc8` | I |
| `0x700123734c` | fills a descriptor from `+0xcd0` and `+0xcd8` | I |
| `0x7001237370` | fills a descriptor from `+0xcd0` and `+0xd10`, then frees | I |
| `0x7001237398` | allocates `0x20` bytes, stores vtable `+0x9f0` | I |
| `0x70012378f0` | allocates a `0x210`-byte object, constructs via `f_700124bdd4` | I |
| `0x7001237d2c` | zeroes transform fields at `+0x180` and sets a 1.0 row | I |
| `0x7001237e6c` | fills `x21` with floats at `+0x30` and `+0x38` | I |
| `0x7001238284` | destructor: calls `f_7001253620` then frees the object | I |
| `0x70012382a8` | copies `x1+0x30` into `+0x90` under guard-initialised state | C |
| `0x7001238548` | builds a 4x4 matrix from vec3s at `x1` `+0x0`..`+0x18` | I |
| `0x7001238c50` | allocates a `0x118`-byte object and constructs it | I |
| `0x7001238c94` | constructor: `f_70012424d0` then zeroes `+0x10` through `+0xf0` | I |
| `0x7001238cf0` | destructor: frees `+0x60` then calls `f_7001242680` | I |
| `0x7001238d30` | destructor: calls `f_7001238cf0` then frees the object | I |
| `0x7001239760` | advances the counter at `+0xa8` modulo 8, reads `+0xac` | I |
| `0x7001239bd0` | scans a list formatting names with `%s` (`%d`) | C |
| `0x7001239cb0` | scans the `+0x60` list via `f_7001239bd0` and `%s` (`%d`) | C |
| `0x7001239d80` | clears the flag at `+0x114` and calls `f_7001239e60` | I |
| `0x7001239e60` | allocates arrays and builds via `f_7001230d24`, stores `+0x38` | I |
| `0x700123a140` | returns 1 when `+0xa0` is null, else runs the teardown chain | I |
| `0x700123a3b0` | sets the byte at `+0x114` after a `f_7001245330` call | I |
| `0x700123a44c` | checks `+0xa0` against the `+0xc48` singleton, then processes | I |
| `0x700123ad50` | matches a name with strlen and memcmp then calls `f_700123ae30` | C |
| `0x700123ae30` | returns whether the object id at `+0x28` equals `x1` | I |
| `0x700123aee0` | grows a vector of 24-byte elements and frees the old | I |
| `0x700123b070` | sorts a vector with qsort then rebuilds and reallocates | C |
| `0x700123b820` | compares two 3-vectors at `x8+0x2c`/`+0x34`/`+0x3c` | I |
| `0x700123b890` | builds geometry arrays with `f_7001a20100`/`f_7001a20840` and frees | I |
| `0x700123bc60` | subtracts vectors at `+0x2c` then runs a long processing path | I |
| `0x700123cb14` | parses with strtoul and sets the flag at `+0x115` | C |
| `0x700123cbc4` | fills a descriptor from `+0xc38` and `+0xc60` | I |
| `0x700123cbe8` | fills a descriptor from `+0xc38` and `+0xbf8` | I |
| `0x700123cc0c` | fills a descriptor from `+0xc38` and `+0xc10` | I |
| `0x700123cc30` | fills a descriptor from `+0xc38` and `+0xc20` | I |
| `0x700123cc54` | fills a descriptor from `+0xc38` and `+0xc48` | I |
| `0x700123cc78` | fills a descriptor from `+0xc38` and `+0xc50` | I |
| `0x700123cc9c` | fills a descriptor from `+0xc38` and `+0xc28` | I |
| `0x700123ccc0` | fills a descriptor from `+0xc38` and `+0xc40` | I |
| `0x700123cce4` | fills a descriptor from `+0xc38` and `+0xc58` | I |
| `0x700123cd08` | fills a descriptor from `+0xc38` and `+0xc68`, then frees | I |
| `0x700123cd30` | allocates `0x20` bytes, stores vtable `+0xb20` | I |
| `0x700123d670` | allocates a `0x38`-byte object and constructs it | I |
| `0x700123d6b4` | constructor: `f_70012424d0`, `f_7001244194`, zeroes `+0x10`..`+0x30` | I |
| `0x700123d76c` | constructor: sets vtable `+0xb48` and calls `f_7001245330` | I |
| `0x700123d810` | destructor: calls `f_700123d76c` then frees the object | I |
| `0x700123d840` | `ImGui` panel: builds widgets with Dear `ImGui` and renders | C |
| `0x700123e0d0` | allocates `0x20` bytes, stores vtable `+0xbd0` | I |
| `0x700123e580` | allocates a `0x190`-byte object and constructs it | I |
| `0x700123e5c4` | constructor: sets vtable `+0x950` and calls `f_700123f918` | I |
| `0x700123e654` | constructor: sets vtable `+0x950` and calls `f_700123f904` | I |
| `0x700123e6c8` | destructor: calls `f_700123e654` then frees the object | I |
| `0x700123e740` | update handler: `f_70012655e0`, `f_7001264d30`, tail `f_7001265ae0` | I |
| `0x700123ec84` | draws via `f_7001265c40` under a one-time guard init | C |
| `0x700123f260` | allocates a `0xb0`-byte object and constructs it | I |
| `0x700123f2a4` | constructor: sets vtable `+0x988`, zeroes `+0x98`, stores `+0xac` | I |
| `0x700123f2ec` | destructor: releases `+0x98` then calls `f_7001264560` | I |
| `0x700123f328` | destructor: calls `f_700123f2ec` then frees the object | I |
| `0x700123f350` | draw handler: binds the graphics context and calls `f_70017be838` | I |
| `0x700123f664` | clears the byte at `+0xa8` and calls `f_7001264650` | I |
| `0x700123f684` | allocates `0x20` bytes, stores vtable `+0xd38` | I |
| `0x700123f904` | setter: stores `x1` at `+0x8` only when it changed | I |
| `0x700123f918` | initialises camera range floats at `+0x14`/`+0x20`/`+0x30`, tails `f_7001240480` | I |
| `0x700123f994` | computes the angle between two vectors with atan2f/acosf | C |
| `0x700123faa4` | destructor: calls `f_700123faa0` then frees the object | I |
| `0x700123fad0` | builds a rotated result with sinf/cosf then `f_70013ea228` | C |
| `0x700123fdf0` | sets flags at `+0x1c` and stores `x2` at `+0x38` when enabled | I |
| `0x700123fe1c` | clears `+0x1c` and stores `x1` at `+0x38` when enabled | I |
| `0x700123fe40` | computes the camera field of view with atanf and tanf | C |

</details>
<details>
<summary><code>0x7001240000</code> – <code>0x700127ffff</code> · 383 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70012401b0` | scales `+0x48` by the inputs and clamps against 1.0 | I |
| `0x7001240248` | multiplies the input by 3.0 then tail-calls virtual `+0x18` | I |
| `0x700124029c` | resets `+0x2c`/`+0x30` and calls `f_70003fb160`, tail `f_70005198a0` | I |
| `0x7001240480` | computes a projection with tanf and returns vec3 at `+0x2c` | C |
| `0x7001240790` | returns the lazily initialised singleton at `+0x130` | I |
| `0x7001240820` | allocates `0x10` bytes and constructs via `f_70012424d0` | I |
| `0x7001240864` | lazily creates the kkManagedObject stored at `+0xf8` | C |
| `0x70012408b0` | adds an entry to the vector and qsorts it | C |
| `0x7001240de0` | allocates `0x38` bytes, stores vtable `+0x9f0`, fills `+0x20` | I |
| `0x70012410c0` | searches the vector at `+0x38` by index | I |
| `0x7001241120` | searches the vector at `+0x40` by index | I |
| `0x7001241180` | formats names with `%s`%ld over the `+0x38` vector | C |
| `0x7001241900` | formats an object name with `f_70012414c0` `%s`%ld | C |
| `0x7001241b20` | iterates the owning vector behind `x0+0x10` | I |
| `0x7001241c00` | resizes a vector and rebuilds entries via `f_70012427b0` | I |
| `0x7001241ee0` | sets flag bit 8 at `+0x58` and rebuilds via `f_7001242240` | I |
| `0x7001242240` | resizes the vector at `+0x28`, allocating and freeing elements | I |
| `0x700124249c` | invokes the member function pointer from `x2`, returns 1 | I |
| `0x70012424d0` | writes vtable pointer at `+0x0` and second pointer at `+0x8` | I |
| `0x70012424f0` | compares two objects by name after memset and strcmp | I |
| `0x7001242680` | destructor resets vtable from `+0x9e0`, walks list at `+0x20` | I |
| `0x7001242780` | deleting destructor calls `f_7001242680` then operator delete | I |
| `0x70012427b0` | grows 8-byte-element vector at `+0x0` with memmove | I |
| `0x7001242a00` | grows 8-byte-element vector at `+0x0`, tail `f_7001242c34` | I |
| `0x7001242c50` | grows vector at `+0x0` then tail `f_7001242e98` | I |
| `0x7001242e98` | orders two objects by qword field at `+0x30` | I |
| `0x7001243564` | releases pointer at `+0x0` with operator delete | I |
| `0x7001243580` | pool-backed container copy calling `f_70012439a8`, tail `f_70012437cc` | I |
| `0x70012437cc` | copies container from pool `+0xd00`/`+0xd38`, tail `f_70000001d0` | I |
| `0x70012439fc` | allocates two byte arrays, second of `0xffff` | I |
| `0x7001243a30` | frees pointers at `+0x0` and `+0x8` | I |
| `0x7001243a70` | copies name string with strlen/strcpy, compares with strcmp | I |
| `0x7001243d30` | destructor releases `+0x18` when set, calls `f_7001243e60` | I |
| `0x7001243e28` | releases pointer at `+0x0` then stores null at `+0x8` | I |
| `0x7001243e40` | initializes object, zeroes fields and sets byte `+0x44` to 1 | I |
| `0x7001243e60` | frees pointers at `+0x20` and `+0x8` | I |
| `0x7001243eb0` | resizes 8-byte-element vector at `+0x8` using memmove | I |
| `0x7001244194` | null-checks `LD64[x2+0x20]` then calls `f_7001244260` | I |
| `0x7001244260` | large constructor calling `f_7001243e40`, `f_7001245e80`, `f_70012460c8`, `f_7001244820` | I |
| `0x7001244820` | grows vector at `+0x0`, tail `f_7001244a54` | I |
| `0x7001244a54` | dispatches through `[x0+0x60]` then calls `f_7001244260` | I |
| `0x7001244af8` | virtual call via `[x0+0x60]`, then `f_7001244260` | I |
| `0x7001244ba0` | pool-based container assign using `+0xd00`, calls `f_7001243eb0` | I |
| `0x7001244ed0` | assigns container via `f_7001241120`, `f_7001243eb0`, `f_7001243e60` | I |
| `0x7001245310` | forwards to `f_7001244ed0` with object`+0x8` | I |
| `0x7001245330` | container assign with memmove plus `f_7001243eb0` and `f_7001243e60` | I |
| `0x7001245740` | indexes vector at `+0x208`, tail-calls `f_70012440a0` | I |
| `0x7001245ad0` | sets byte `+0x44` from argument after `+0x208` lookup | I |
| `0x7001245b40` | reallocates buffer with operator new[] and memset | I |
| `0x7001245cf0` | frees and reallocates buffer, calls `f_7001243e60` | I |
| `0x7001245e80` | grows vector at `+0x0`, tail `f_70012460b4` | I |
| `0x70012460c8` | compares child pointers at `+0x20` then advances to `+0x7a8` | I |
| `0x70012463c0` | allocates `0x20`-byte object with vtable from `+0x920` | I |
| `0x7001246570` | allocates `0x28`-byte object with vtable from `+0x928` | I |
| `0x70012466e0` | allocates `0x30`-byte object with vtable from `+0x760` | I |
| `0x70012467f0` | allocates `0x20`-byte object, vtable `+0x768`, field `+0x1d8`=`0x98` | I |
| `0x7001246ad0` | allocates `0x98`-byte object, vtable `+0x690`, forwards `f_70013efe24` | I |
| `0x7001246b50` | allocates `0xa8`-byte object, vtable from `+0x7b0` | I |
| `0x7001246bf0` | allocates `0x38`-byte object, vtable from `+0x7b8` | I |
| `0x7001246e10` | allocates `0x40`-byte object, vtable from `+0xa50` | I |
| `0x7001246fc0` | allocates `0x30`-byte object, vtable from `+0xa60` | I |
| `0x70012471a0` | allocates `0x38`-byte object, vtable `+0xa70`, long init chain | I |
| `0x70012488b0` | allocates `0x60`-byte object, constructs via `f_70012496a0` | I |
| `0x7001248b00` | allocates `0x38`-byte object and zeroes all fields | I |
| `0x7001248d40` | allocates `0x18`-byte object and zeroes it | I |
| `0x7001248f40` | allocates `0x50`-byte object, vtable `+0xb20`, clears `+0x18` | I |
| `0x70012491c0` | allocates `0x60`-byte object, constructs via `f_7001249224` | I |
| `0x70012491f0` | deleting destructor calls `f_7001249840` then operator delete | I |
| `0x700124921c` | returns constant 0 | H |
| `0x7001249224` | zeroes `0x48` bytes of the object | I |
| `0x7001249240` | compares element at `+0x18`, calls `f_7001244260` and `f_7001249440` | I |
| `0x7001249350` | returns 0 for null arg3, else `f_70012424f0` and `f_7001249440` | I |
| `0x7001249440` | calls `f_7001245330` then `f_7001249240` after `+0x38` lookup | I |
| `0x7001249580` | walks child list from `+0x18`, calls `f_7001249e70` | I |
| `0x70012496a0` | constructs object vtable `+0xec0`, zeroes `+0x10`..`+0x58` | I |
| `0x70012496f0` | clears vtable `+0xb58`, releases `+0x58` via `f_7001245330` | I |
| `0x70012499c0` | deleting destructor calls `f_70012496f0` then operator delete | I |
| `0x70012499f0` | sorts list with qsort then calls `f_7001249440` | I |
| `0x7001249a74` | qsort comparator forwarding to `f_7001249440`, returns 0 | I |
| `0x7001249a90` | writes vtable pair from `+0xb80`/`+0xb68` then frees | I |
| `0x7001249ab8` | virtual factory allocates `0x20`-byte object, vtable from `+0xee0` | I |
| `0x7001249b4c` | writes vtable pair from `+0xb80`/`+0xb78` into object | I |
| `0x7001249b70` | writes vtable pair from `+0xb88`/`+0xb30` then frees | I |
| `0x7001249b98` | virtual factory allocates `0x20`-byte object, vtable from `+0xf28` | I |
| `0x7001249c2c` | writes vtable pair from `+0xb90`/`+0xb98` | I |
| `0x7001249c50` | forwards fields `+0x10`/`+0x38`/`+0x48` to `f_70012457c0` | I |
| `0x7001249c68` | vtable slot builds `0x20`-byte wrapper, calls `f_7001242680`, frees | I |
| `0x7001249d8c` | writes vtable pair from `+0xb38`/`+0xb40` | I |
| `0x7001249db0` | writes vtable pair from `+0xb38`/`+0xb50` then frees | I |
| `0x7001249dd8` | virtual factory allocates `0x20`-byte object, vtable from `+0xfd8` | I |
| `0x7001249e70` | grows vector at `+0x0`, tail `f_700124a0a4` | I |
| `0x700124a0b8` | orders two objects by qword field at `+0x50` | I |
| `0x700124ab10` | allocates `0x138`-byte object, constructs via `f_700124ab54` | I |
| `0x700124ab54` | initializes object vtable `+0xbe8`, zeroes `+0x10`..`+0x30` | I |
| `0x700124abdc` | destructor calls `f_700124abd8` then operator delete | I |
| `0x700124ac00` | builds stack temporary and forwards it to `f_7001244194` | I |
| `0x700124ad5c` | parses attributes with atoi into fields via `f_7001243a70` | I |
| `0x700124afac` | writes vtable pair from `+0xbf0`/`+0x738` then frees | I |
| `0x700124afd4` | virtual factory allocates `0x20`-byte object, vtable from `+0x40` | I |
| `0x700124b4c0` | allocates `0x160`-byte manipulator, constructs via `f_700124bdd4` | I |
| `0x700124b510` | allocates `0x160`-byte object, wires `+0x50` via `f_700124e980` | I |
| `0x700124b650` | allocates `0x160`-byte object, wires `+0x50` via `f_700124f25c` | I |
| `0x700124b780` | allocates `0x160`-byte object, wires `+0x50` via `f_70012507f4` | I |
| `0x700124b8b0` | allocates `0x170`-byte translate-pivot manipulator via `f_700124ffb0` | C |
| `0x700124b9e0` | allocates `0x160`-byte object, wires `+0x50` via `f_7001250c28` | I |
| `0x700124bb10` | allocates `0x160`-byte object, wires `+0x50` via `f_70012514ec` | I |
| `0x700124bc40` | allocates `0x160`-byte object, wires `+0x50` via `f_7001251db0` | I |
| `0x700124bd70` | allocates `0x28`-byte object, vtable from `+0x8c0` | I |
| `0x700124bdd4` | constructs manipulator, vtable `+0xc28`, zeroes through `+0xa0` | I |
| `0x700124bec0` | virtual destructor calls `f_7001253620` then operator delete | I |
| `0x700124bf10` | render pass sets GPU state from render state, calls `f_70005bd0d0` | I |
| `0x700124c394` | forwards `0x88`-byte element with flag 1 to `f_7001244194` | I |
| `0x700124c49c` | forwards `0x88`-byte element to `f_7001245330` | I |
| `0x700124c5a0` | builds `%s`.%s child name and resolves object at `+0xb0` | C |
| `0x700124ca18` | setter toggling byte `+0x58` then notifying `f_7001244194` | I |
| `0x700124cb10` | forwards property from `+0x358` to `f_7001253940` | I |
| `0x700124cc58` | setter toggling byte `+0x59` then notifying `f_7001245330` | I |
| `0x700124cf70` | finds property by name with strcmp over list at `+0x40` | I |
| `0x700124d1e8` | builds float vector from `[x2]` and allocates the result | I |
| `0x700124d76c` | computes angle with atan2f when flag bit 1 of `+0x18` set | I |
| `0x700124d840` | atan2f angle update writing dword field at `+0x6c` | I |
| `0x700124e980` | allocates `0xc0`-byte transform block built via `f_700054a338` | I |
| `0x700124f25c` | builds float 1.0 transform from six math sub-calls | I |
| `0x700124fdd0` | finds property by name with strcmp over `+0x40` list | I |
| `0x700124fedc` | one-time guarded init then string set via `f_7001243a70` | I |
| `0x70012503d8` | virtual destructor calls `f_70012502e0` then operator delete | I |
| `0x70012507f4` | builds float math block with 1.0f reading `+0xbd0` | I |
| `0x7001250c28` | builds float transform block, reads `+0xd98`, six sub-calls | I |
| `0x70012514ec` | builds float transform block, reads `+0xd98`, six sub-calls | I |
| `0x7001251db0` | largest float transform builder, 928 ops, six math calls | I |
| `0x7001252fd8` | constructs object from vtable `+0xc78` with mode values 2 and 5 | I |
| `0x7001253124` | destructor resets vtable `+0xc78`, calls `f_700054b114`, frees | I |
| `0x700125319c` | destructor resets vtable `+0xc78`, calls `f_700054b114`, frees | I |
| `0x70012531d0` | destructor resets vtable `+0xc78`, calls `f_700054b114`, frees | I |
| `0x70012537bc` | destructor resets vtable `+0xc78`, calls `f_700054b114`, frees | I |
| `0x70012537f0` | writes vtable from `+0xc68` and size tag `0x68` | I |
| `0x7001253814` | writes vtable from `+0xc68` and size tag `0x60` | I |
| `0x7001253838` | writes vtable from `+0xc68` and size tag `0x70` | I |
| `0x700125385c` | writes vtable from `+0xc68` and size tag `0x80` | I |
| `0x7001253880` | writes vtable from `+0xc68` and size tag `0x78` | I |
| `0x70012538a4` | writes vtable from `+0xc68` and size tag `0x88` | I |
| `0x70012538c8` | writes vtable from `+0xc68` and size tag `0x90` | I |
| `0x70012538ec` | destructor resets vtable `+0xc78`, calls `f_700054b114`, frees | I |
| `0x7001253940` | looks up property by name with strcmp and allocates result | I |
| `0x7001253a54` | virtual factory allocates `0x20`-byte object, vtable from `+0x7b8` | I |
| `0x7001253ae8` | recursively deletes tree nodes, then frees the node | I |
| `0x7001253b34` | virtual factory allocates `0x20`-byte object, vtable from `+0x800` | I |
| `0x7001256ab0` | allocates `0x40`-byte object, type tag `0x120` at `+0x68` | I |
| `0x7001256eb0` | allocates `0x120`-byte object, vtable `+0xdb0`, sub-object `+0x50` | I |
| `0x7001256f84` | forwards zero args and class from `+0x690` to `f_70012457c0` | I |
| `0x7001256fb4` | converts two int fields at `+0x44` to scaled floats | I |
| `0x7001256fe8` | releases and clears pointer at `+0x0` | I |
| `0x7001257014` | releases old pointer then loads a .bmp texture | C |
| `0x70012570e0` | one-time guarded render-state setup reading `+0xd78`/`+0xd80` | I |
| `0x7001257234` | deleting destructor calls `f_7001242680` then operator delete | I |
| `0x7001257258` | writes vtable pair from `+0xdc8`/`+0xdb8` then frees | I |
| `0x7001257280` | virtual factory allocates `0x20`-byte object, vtable from `+0x868` | I |
| `0x7001257314` | writes vtable pair from `+0xdc8`/`+0xdc0` | I |
| `0x7001257338` | destroys sub-objects at `+0x50` and `+0x90` | I |
| `0x7001257380` | destructor destroys sub-objects `+0x50`/`+0x90` then frees | I |
| `0x7001257790` | allocates `0x48`-byte object, constructs via `f_70012577ec` | I |
| `0x70012577c0` | deleting destructor calls `f_7001257804` then operator delete | I |
| `0x70012577ec` | zero-initializes `0x48`-byte object fields | I |
| `0x7001257804` | frees pointers at `+0x30` and `+0x18` | I |
| `0x7001257850` | grows buffer at `+0x38` via allocator `+0xd08` and memmove | I |
| `0x7001257ab0` | large buffer rebuild over `+0xd08` pool, calls `f_7001259028` | I |
| `0x7001258860` | checks char `0x21` then guarded parse via `f_7001243a70` | I |
| `0x7001258a10` | parses text through `+0xd08` pool calling `f_7001258860` | I |
| `0x7001258bd0` | copies buffer from `+0xd08` with memcpy then converts | I |
| `0x7001258dac` | allocates array and parses via `f_7001258a10` over `+0xd08` | I |
| `0x700125930c` | copies a string with strcpy into freshly allocated buffer | I |
| `0x70012594b8` | guarded init reading pointer `+0x10` and count `+0x4` | I |
| `0x70012595cc` | formats text with vsnprintf into `0x1000`-byte buffer | I |
| `0x70012596a0` | appends bytes growing buffer, memcpy, capacity check | I |
| `0x70012598d4` | formats and appends string with vsnprintf | I |
| `0x70012599d0` | stores strlen of string at `+0xca8` into `+0xd88` | I |
| `0x7001259a00` | allocates `0x48`-byte object, vtable `+0xd48`, clears `+0x10` | I |
| `0x7001259b60` | merges strings then formats via `f_70012595cc` | I |
| `0x700125a260` | allocates `0x80`-byte element, initializes `+0x38` sub-object | I |
| `0x700125a6f8` | deleting destructor calls `f_700125a550` then operator delete | I |
| `0x700125a71c` | destructor sets vtable `+0xd68`, `f_700125a550`, `f_7001242680` | I |
| `0x700125a750` | deleting destructor `f_700125a550`, `f_7001242680`, then frees | I |
| `0x700125a790` | grows vector of `0x20`-byte elements at `+0x0` | I |
| `0x700125acd0` | switches on code at `+0x5c` and calls parse helpers | I |
| `0x700125b46c` | copies substring at buffer`+0x38` selected by flag `+0x58` | I |
| `0x700125b590` | tokenizes buffer at `+0x38` using flag `+0x58` into output | I |
| `0x700125c9d0` | parses a float with atof from buffer at `+0x38` | I |
| `0x700125cc20` | parses a float with atof from buffer at `+0x38` | I |
| `0x7001263350` | allocates `0x28`-byte object, vtable `+0x9a0`, sub-object `+0x690` | I |
| `0x70012634f0` | allocates `0xe0`-byte object, constructs via `f_7001263534` | I |
| `0x7001263534` | constructs object vtable `+0x258`, zeroes `+0x98`..`+0xc8` | I |
| `0x7001263580` | destructor releases `+0x98` buffer, `f_7001264560`, then frees | I |
| `0x70012635f4` | deleting destructor calls `f_7001263580` then operator delete | I |
| `0x700126361c` | graphics update fetches `GraphicsContext`, calls `f_70017be838` and `f_70017bebe0` | I |
| `0x7001263764` | returns constant 0 | H |
| `0x700126376c` | builds `%s`.%s name then calls `f_700126468c` | C |
| `0x7001263aac` | virtual factory allocates `0x20`-byte object, vtable from `+0x9c0` | I |
| `0x70012644b0` | allocates `0x98`-byte object, constructs via `f_70012644f4` | I |
| `0x70012644f4` | initializes object vtable `+0x298`, clears `+0x10`/`+0x18` | I |
| `0x7001264650` | calls `f_700126468c` and returns 1 | I |
| `0x7001264668` | deleting destructor calls `f_7001264560` then operator delete | I |
| `0x700126468c` | rebuilds cached object at `+0x658` and re-registers it | I |
| `0x7001264d30` | rebuilds cached object at `+0x658` calling `f_700126468c` and `f_7001244194` | I |
| `0x7001265440` | iterates list from `+0x58` when flag `+0x50` set | I |
| `0x70012655e0` | walks `+0x70` sibling chain applying `f_70013f0190` to `+0x40` | I |
| `0x7001265640` | merges flag bytes `+0x78` into `+0x79`, calls `f_7001244af8` | I |
| `0x7001265990` | builds dotted-path name for element via `%s`.%s formatter | C |
| `0x7001265ae0` | builds dotted-path name for sibling chain via `%s`.%s formatter | C |
| `0x7001265c40` | emits dotted-path string, tail-calling `f_7001245990` | C |
| `0x7001266060` | adds two class entries via `f_7001244af8`, returns 1 | I |
| `0x70012660b4` | removes two class entries via `f_7001245310`, returns 1 | I |
| `0x7001266100` | writes type tag `0x10` and vtable from `+0x2a0` | I |
| `0x7001266124` | writes type tag `0x18` and vtable from `+0x2a0` | I |
| `0x7001266148` | writes type tag `0x20` and vtable from `+0x2a0` | I |
| `0x700126616c` | writes type tag `0x28` and vtable from `+0x2a0` | I |
| `0x7001266190` | writes type tag `0x30` and vtable from `+0x2a0` | I |
| `0x70012661b4` | writes type tag `0x58` and vtable from `+0x2a0` | I |
| `0x70012661d8` | writes type tag `0x38` and vtable from `+0x2a0` | I |
| `0x70012661fc` | returns class-tag pointer from `+0x2a0` with length `0x40` and arg | I |
| `0x7001266220` | returns class-tag pointer from `+0x2a0` with length `0x48` and arg | I |
| `0x7001266244` | returns field at `+0x968` from class tag `+0x2a0` plus arg | I |
| `0x7001266268` | returns field at `+0x268` from class tag `+0x2a0` plus arg | I |
| `0x700126628c` | returns field at `+0x2a8` from class tag `+0x2a0` plus arg | I |
| `0x70012662b0` | returns field at `+0x2b0` then tail `f_70005b19d0` | I |
| `0x70012662d8` | vtable slot 2: allocates `0x20`-byte wrapper from `+0xa98` tag | I |
| `0x70012666d0` | allocates `0x10` bytes then fills via `f_700126672c` | I |
| `0x7001266700` | destroyer: calls `f_7001266744` then operator delete | I |
| `0x700126672c` | copies pointer pair from nested `+0x18` into result | I |
| `0x7001266744` | empty stub, no operations present | H |
| `0x7001266750` | compares a double time at `+0x58` and runs guarded init | I |
| `0x70012679d0` | builds a select-composite object, calls `f_7001267c30` under guard | I |
| `0x7001267c30` | resolves `+0x300`/`+0x418` value by double compare, forwards to `f_70012a21d0` | I |
| `0x7001267d24` | lazily initialises g_pGpuState then reads TLS slot `+0x11c0` | I |
| `0x7001267d7c` | clamps a count to 5, stores at `+0x2f0`, then memcpy | I |
| `0x7001267f08` | allocates graphics pool memory for doppelganger instancing matrices | C |
| `0x70012680e0` | vtable slot 693: clears `+0x1c8`/`+0x1d8` then tail `f_70000001d0` | I |
| `0x700126823c` | allocates `0x108`-byte scratch texture pool stored at `+0xd28` | I |
| `0x7001268280` | zero-initialises pool object fields `+0x0` through `+0x38` | I |
| `0x7001268378` | initialises a large object, fields `+0x90` to `+0x298` | I |
| `0x700126890c` | allocates a `0x184`-byte record, copies id from `+0x2f4` | I |
| `0x7001268948` | per-frame hook: forwards `+0x260`/`+0x2fc`, caches flag at `+0x259` | I |
| `0x7001268994` | sets up a per-frame graphics job, allocates via `f_70005b15f0` | I |
| `0x7001268b4c` | PS4 lighting pass: `f_70012c54ec`/`f_70012c7ed4` then tail dispatch | I |
| `0x7001268dac` | zeroes `+0xa0` through `+0xd8` and stores pool pointer at `+0xb8` | I |
| `0x7001268e08` | fills config defaults: 2 at `+0x6c`, 6 at `+0xe4`, float constants | I |
| `0x7001268f10` | computes a ratio from `+0x460` and stores it at `+0xcb4` | I |
| `0x7001269220` | rain slice update using cosf and sinf, gated by byte `+0x0` | I |
| `0x7001269550` | forwards three args into `f_7001269600` and `f_70012697dc` | I |
| `0x7001269600` | steps an angle with `f_70018c1360` clamped near 20 | I |
| `0x70012697dc` | sine sample reading a base float at `+0x964` | I |
| `0x7001269974` | checks flags `+0x1`/`+0x2`, computes sine, calls `f_70005e6b40` | I |
| `0x7001269c04` | returns 1 when byte `+0x1` is zero, plus float `+0x28` | I |
| `0x7001269c1c` | returns 1 if flag byte `+0x1` or `+0x2` is set | I |
| `0x7001269c34` | sets floats `+0x40`/`+0x44` then tail `f_7001269220` | I |
| `0x7001269c40` | when flag `+0x1` set, walks `+0x68` node and updates | I |
| `0x7001269da0` | render-before-players hook: guards graphics context, calls `f_7001269fc8` | I |
| `0x7001269fc8` | large select-composite render pass setting render state and drawing | I |
| `0x700126a648` | picks a frame index from `+0x114` and writes three outputs | I |
| `0x700126a720` | returns flag `+0x3` and scales `+0x13c` float into output | I |
| `0x700126a750` | returns the `+0x8` value only when byte `+0x1` is nonzero | I |
| `0x700126af10` | constructs a `0x110`-byte object with three small helpers | I |
| `0x700126b09c` | frees sample subtree at `+0x18` then buffer at `+0x10` | I |
| `0x700126b0f0` | frees BVH buffers: top-level leaves, geometry, soft node data | C |
| `0x700126b26c` | updates the dynamic scene BVH by rebuilding through `f_700126b340` | C |
| `0x700126e400` | rebuilds an array, calls `f_7001a32090` and frees entries | I |
| `0x700126e604` | tests a BVH child at `+0x18` via `f_7001273134`, returns bit | I |
| `0x700126e650` | resizes the top-level BVH leaves vector then calls `f_700126e99c` | C |
| `0x700126e99c` | BVH buffer resize helper shared by nine callers | I |
| `0x700126ed70` | frees a BVH buffer: `f_700126eba8` then operator delete | I |
| `0x700126ed98` | vtable factory: allocates `0x18`-byte wrapper tied to `+0xb00` | I |
| `0x700126edf8` | vtable deleter: releases member `+0x8` then deletes | I |
| `0x700126ef20` | releases buffer at `+0x58` when size `+0x60` changed | I |
| `0x700126f048` | recursively frees a binary tree node and its two children | I |
| `0x700126f090` | recursively frees tree nodes and the buffer at `+0x20` | I |
| `0x700126f110` | tests a point against box bounds at `+0xe0` and `+0x400` | I |
| `0x700126f1c0` | builds `PropInstance` BVH entries and fills their vectors | C |
| `0x700126ffbc` | BVH buffer grow clone: `f_7001196b3c` then `f_700126eba8` | I |
| `0x70012701c8` | BVH buffer resize clone with graphics pool allocation | I |
| `0x70012703d4` | BVH buffer resize clone for a third buffer | I |
| `0x70012705e0` | BVH buffer resize clone with 152 operation lines | I |
| `0x70012707f0` | grows a BVH vector then refills via `f_7001270960` | I |
| `0x7001270960` | fills BVH builder: stores mode `+0x50`/`+0xa8`, builds arrays | I |
| `0x7001271130` | grows a 16-byte-stride vector and calls `f_7001271228` | I |
| `0x7001271250` | reserves a vector of Models via `f_70012b7f30` | C |
| `0x7001271420` | resizes a vector of `POSITION` entries via `f_70011975fc` | C |
| `0x70012715d0` | grows an 8-byte-stride vector and tail `f_7001271720` | I |
| `0x7001271720` | inserts an element into vector storage at `+0x20` | I |
| `0x70012718ac` | BVH buffer grow for soft-node data via `f_7001196b3c` | I |
| `0x7001271ab8` | BVH buffer grow clone, tail `f_7001271cd8` then free | I |
| `0x7001271cdc` | vtable factory: `0x10`-byte wrapper tied to `+0xb48` | I |
| `0x7001271d38` | vtable deleter: releases `+0x8` via `f_70005afbc4` then frees | I |
| `0x7001271d80` | vtable factory: `0x10`-byte wrapper tied to `+0xb90` | I |
| `0x7001271ddc` | vtable deleter: frees `+0x8` member via `f_700000e16c` | I |
| `0x7001271e20` | copies element bytes into vector storage with memcpy | I |
| `0x7001271f60` | releases a `PropInstance` handle stored at `+0x0` | C |
| `0x7001272090` | grows a 16-byte-stride vector and tail `f_7001272250` | I |
| `0x7001272270` | copies elements in, then tail `f_70012723a4` | I |
| `0x70012723a4` | recursively frees tree nodes and the buffer at `+0x28` | I |
| `0x70012723f8` | vtable factory: `0x10`-byte wrapper tied to `+0xbd8` | I |
| `0x7001272454` | vtable deleter: frees the `+0x8` member then deletes | I |
| `0x7001272490` | vtable factory: `0x10`-byte wrapper tied to `+0xc20` | I |
| `0x70012724ec` | vtable deleter: frees the `+0x8` member then deletes | I |
| `0x7001272528` | vtable factory: `0x10`-byte wrapper tied to `+0xc68` | I |
| `0x7001272584` | vtable deleter: frees the `+0x8` member then deletes | I |
| `0x70012725c0` | vtable factory: `0x10`-byte wrapper tied to `+0xcb0` | I |
| `0x700127261c` | vtable deleter: frees the `+0x8` member then deletes | I |
| `0x7001272964` | recursively frees binary tree nodes with operator delete | I |
| `0x70012729a4` | recursively frees tree nodes then the `+0x4c0` slot | I |
| `0x7001272a00` | ray-box intersection test producing t values from AABB floats | I |
| `0x7001273094` | recursively frees tree nodes and the `+0x28` buffer | I |
| `0x70012730e4` | recursively frees tree nodes and the `+0x28` buffer | I |
| `0x7001273134` | lazily allocates a `0x2d4`-byte resource under cxa guard | I |
| `0x7001273640` | recursively frees binary tree nodes with operator delete | I |
| `0x7001273680` | constructs object via `f_7001280f78`, sets `+0x80` and `+0xe0` | I |
| `0x7001273710` | walks `0x40`-byte entries from `+0x70`, destroys via `f_7001280fd0` | I |
| `0x7001273880` | iterates and destroys shader entries from `+0x70` | I |
| `0x7001273e60` | matches a material with strstr and looks up `RoughnessTexture` | C |
| `0x7001273f30` | walks the shader list at `+0x70` and rebinds via `f_70005d8f88` | I |
| `0x7001274000` | uploads skinning matrices and draws skinned geometry | C |
| `0x70012742c0` | walks material slots and sets the UV_LIGHTMAP entry | I |
| `0x700127442c` | assigns the name string at `+0xa8` then calls `f_7001273e60` | I |
| `0x7001274494` | zeroes a field then copies three pairs into `+0x40`..`+0x60` | I |
| `0x70012744e8` | fills state indices 3,1,2,3,4 at `+0x0` through `+0x20` | I |
| `0x7001274508` | sets state 4, clears `+0x20`, stores a byte at `+0x70` | I |
| `0x700127451c` | initialises a `0xe0`-byte object to defaults, calls `f_70013eb1ec` | I |
| `0x70012745a0` | destroys a vector of `0x40`-byte entries at `+0x28` | I |
| `0x7001274700` | frees `0x40`-byte entries of the vector at `+0x28` | I |
| `0x70012747bc` | assigns the name string at `+0x8` and stores a result at `+0x20` | I |
| `0x70012747f4` | copies six source fields into `+0xa8` through `+0xe0` | I |
| `0x7001274870` | resizes a `0x18`-byte-stride vector then tail `f_7001274af0` | I |
| `0x7001274af0` | bulk-copies an entry array and rebuilds its index | I |
| `0x7001274f14` | shrinks a 12-byte-stride array and recomputes bounds | I |
| `0x7001275180` | inserts or erases elements with memmove then `f_7001275538` | I |
| `0x7001275538` | tests overlap of two bounds, returns 0 or 1 | I |
| `0x70012756f0` | builds a point list calling `f_70012767bc` per element | I |
| `0x7001275e10` | subdivision pass appending new points via `f_7001276680` | I |
| `0x70012765b0` | sets up empty output containers then calls `f_700127b8c0` | I |
| `0x7001276680` | appends a 16-byte element and calls `f_70012767bc` | I |
| `0x70012767bc` | computes an atan2f angle and maps a five-entry table at `+0xb75` | I |
| `0x70012769e0` | builds a large point grid, fills a hash map via `f_700127f240` | I |
| `0x70012774c0` | loops levels above 1 appending points via `f_7001276680` | I |
| `0x70012776b0` | appends 16-byte elements to a vector via `f_70005dde6c` | I |
| `0x70012777f0` | second mesh build pass using `f_70012767bc` and `f_70012776b0` | I |
| `0x7001278adc` | computes plane distances, writes three floats to `x3` | I |
| `0x7001278cf0` | dispatches on `+0x20` and builds a mesh via `f_70012756f0` | I |
| `0x7001279230` | copies a string with strlen and appends points via `f_70012776b0` | I |
| `0x7001279640` | material build calling `f_70012777f0` then `f_7001279230` | I |
| `0x7001279b80` | builds a UV_LIGHTMAP material mesh via `f_70012756f0` | C |
| `0x7001279ce0` | builds a UV_LIGHTMAP mesh via `f_70012777f0` | C |
| `0x7001279e34` | forwards through `f_7001279e60` and returns 1 | I |
| `0x7001279e60` | clamps an index range from `+0x8`/`+0x14` and accumulates | I |
| `0x700127a1f0` | samples a triangle: `f_7001279e60` then `f_70012fbc20` and `f_70012fcae4` | I |
| `0x700127a5b0` | builds a triangle index list with `f_700127f830` | I |
| `0x700127ac60` | searches a 12-byte-stride array for a matching record | I |
| `0x700127acf0` | appends a 12-byte record to the container | I |
| `0x700127afc0` | linear search returning 1 when a record matches | I |
| `0x700127b100` | compares a record against `x1` fields, returns 1 or 0 | I |
| `0x700127b180` | frees `0x40`-byte records in the `+0x0` range | I |
| `0x700127b250` | grows a `0x40`-byte-stride vector and tail `f_700127b450` | I |
| `0x700127b450` | inserts or erases elements in a `0x40`-byte-stride array | I |
| `0x700127b6c0` | copies a 12-byte-stride array into new storage | I |
| `0x700127b8c0` | builds a vertex container: `f_700127c080` then `f_700127bb40` | I |
| `0x700127bb40` | appends nodes to a linked structure via `f_700127c4e0` | I |
| `0x700127bd80` | bulk build calling `f_700127bb40` and `f_700127c7f0` | I |
| `0x700127c080` | inserts items into the spatial index using indexCurve | C |
| `0x700127c4e0` | reallocates element storage then tail `f_700127c688` | I |
| `0x700127c6a0` | queries an index node then tests entries via `f_700127dc70` | I |
| `0x700127d130` | dispatches on a type index from the table at `+0xb80` | I |
| `0x700127d4d0` | sorts three nodes by their `+0x8` double key | I |
| `0x700127d670` | sorting step over a range of about sixteen nodes | I |
| `0x700127da40` | binary search for the node containing a key | I |
| `0x700127dc70` | grows index node storage and calls indexCurve `f_700127de10` | I |
| `0x700127df20` | tests a segment against a box using doubles | I |
| `0x700127e220` | computes the orientation of three points in doubles | I |
| `0x700127e2f0` | builds the index tree path via `f_700127e7b0` | I |
| `0x700127e7b0` | walks index nodes from `+0x50` and reinserts via `f_700127c080` | I |
| `0x700127ebb0` | orders two nodes by double keys at +8 and `+0x10` | I |
| `0x700127ecc0` | orders nodes by a 16-bit key at `+0x20` | I |
| `0x700127eff0` | grows a point vector and tail `f_700127f228` | I |
| `0x700127f240` | builds a hash map sized by `__next_prime` then `f_700127f5b0` | C |
| `0x700127f5b0` | initialises hash buckets and relinks entries via `f_700127f810` | I |
| `0x700127fde0` | point-in-triangle test on 3D floats | I |
| `0x700127ffa0` | closest-point triangle test writing a record before `x8` | I |

</details>
<details>
<summary><code>0x7001280000</code> – <code>0x70012bffff</code> · 404 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001280150` | triangle barycentric test writing outputs 1 and 2 | I |
| `0x70012802e0` | reserves a 12-byte-stride triangle array before testing | I |
| `0x70012805a0` | tests a triangle from the array and writes results | I |
| `0x7001280700` | wraps `f_70012805a0` with a second triangle | I |
| `0x70012808c0` | insert or erase in the triangle vector, writes 2 and 0 | I |
| `0x7001280a70` | inserts a triangle record at 12-byte stride | I |
| `0x7001280c50` | copies the triangle array and tails `f_70005c1610` | I |
| `0x7001280f78` | constructs a Flux class broker object and zeroes its fields | C |
| `0x7001280fd0` | destructor: frees the `+0x50` buffer then clears members | I |
| `0x7001281160` | walks the list at `+0x0` and frees child resources | I |
| `0x7001281410` | resolves a material chain at `+0x28` via `f_70005d6e74` | I |
| `0x70012817d0` | builds GPU draw data, walks `+0x38` and calls `f_70012830a8` | I |
| `0x7001282720` | compares a Texture `+0x48` pointer and releases it | C |
| `0x7001282800` | tears down a scene object then tails `f_70000001d0` | I |
| `0x70012831ec` | calls a virtual at `+0x4c0` and copies three pairs out | I |
| `0x7001283294` | spills args then resets a state block at `+0x4c0` | I |
| `0x70012832e0` | empty stub, no operations present | H |
| `0x70012832f0` | empty stub, no operations present | H |
| `0x7001283304` | zeroes fields then releases the object at `+0x492` | I |
| `0x7001283440` | frees the `+0x28` handle and clears the owner pointer | I |
| `0x7001283484` | computes remaining capacity, forwarding to `f_7000536f2c` | I |
| `0x70012834b0` | stores a new handle at `+0x20` and returns 1 | I |
| `0x70012834dc` | swaps the handle at `+0x20` and resets `+0x10` | I |
| `0x7001283550` | releases a matching handle, clears `+0x30` and frees | I |
| `0x7001283590` | GI probe debug draw calling `f_700054b114` on box pairs | C |
| `0x7001284450` | GI light-rig update touching the `+0x1800` and `+0x18e0` regions | I |
| `0x70012846d0` | rebuilds GI probe data when dirty flag `+0x60` is set | I |
| `0x70012855e4` | rebuilds the light rig at `+0x1330` after a change | C |
| `0x70012856c0` | applies a light-rig change record and calls `f_70012855e4` | I |
| `0x70012858a0` | GI probe integration job gated by flags `+0x60` and `+0x62` | C |
| `0x70012876f0` | kicks the GI probe integration job and waits | C |
| `0x7001287860` | constructs a `0x1ad0`-byte GI probe tree object | C |
| `0x70012878b0` | destroys the GI probe tree via `f_7001284450` then frees | I |
| `0x7001287a14` | sets dirty flags at `+0x71` and `+0x74` | I |
| `0x7001287a28` | compares a pointer and draws via `f_700054b114` | I |
| `0x7001287af8` | switches on `LD32[x1]` tag, calls `f_70012848dc`, stores byte at `+0x4` | I |
| `0x7001287b58` | walks owner at `[x0]+0x28` and rebuilds the render job list | I |
| `0x7001287da8` | forwards the member pointer at `+0x8` to `f_70012858a0` | I |
| `0x7001287db0` | iterates list at `[x0]+0x28`, calls `f_70012876f0`, reads `+0xd08` | I |
| `0x7001287f38` | iterates list at `[x0]+0x28`, refreshes entries via `f_700060163c` | I |
| `0x70012880b4` | forwards the member pointer at `+0x8` to `f_70012856c0` | I |
| `0x70012880bc` | tails `f_700060c320` on the member offset by `+0x1730` | I |
| `0x70012898ac` | allocates a `0x10`-byte callable holding object`+0xda0` | I |
| `0x70012898e8` | tag switch on `[x1+0x10]`: clone or destroy the `0x10`-byte thunk | I |
| `0x7001289958` | vtable thunk: this`+0x10`, two `f_700054b114` calls, tail `f_700061ccc0` | I |
| `0x70012899bc` | allocates `0x30`-byte functor copying `[x19+0x20]` and `[x8+0x228]` | I |
| `0x7001289a6c` | vtable thunk: this`+0x10` then tail-dispatch `f_700061cd50` | I |
| `0x7001289ad0` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x7001289b80` | vtable thunk: this`+0x10` then tail-dispatch `f_70006104f0` | I |
| `0x7001289be4` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x7001289c94` | vtable thunk: this`+0x10` then tail-dispatch `f_7000607630` | I |
| `0x7001289cf8` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x7001289da8` | vtable thunk: this`+0x10` then tail-dispatch `f_70006072d0` | I |
| `0x7001289e0c` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x7001289ebc` | vtable thunk: this`+0x10` then tail-dispatch `f_7000607480` | I |
| `0x7001289f20` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x7001289fd0` | vtable thunk: this`+0x10` then tail-dispatch `f_70006071b0` | I |
| `0x700128a034` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x700128a0e4` | vtable thunk: this`+0x10` then tail-dispatch `f_7000607240` | I |
| `0x700128a148` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x700128a1f8` | vtable thunk: this`+0x10` then tail-dispatch `f_7000607510` | I |
| `0x700128a25c` | allocates a `0x30`-byte functor and unwinds to `f_70006075a0` | I |
| `0x700128a44c` | allocates `0x50`-byte entry, checks `[x19+0x40]`, links via `f_700128a60c` | I |
| `0x700128a60c` | compares two nodes and their `+0x20` payloads, frees temporaries | I |
| `0x700128a750` | allocates a `0x10`-byte callable holding object`+0x18` | I |
| `0x700128a78c` | JSON thunk over the table at `+0x678` via nlohmann readers | C |
| `0x700128ae60` | resets two `+0x40`-spaced containers and zeroes the word at `+0x80` | I |
| `0x700128ae9c` | resets containers at `+0x0` and `+0x40`, clears word `+0x80` | I |
| `0x700128af98` | resolves gGpuState, then runs the thread block at offset `0x11c0` | I |
| `0x700128b544` | destroys member lists at `+0x20`, `+0x60`, `+0xa0`, `+0xe0` | I |
| `0x700128b580` | releases the four lists at `+0x20`..`+0xe0` via `f_70005afbc4` | I |
| `0x700128b8b0` | large rebuild of the gGpuState command block (1196 ops) | I |
| `0x700128cdd0` | destructor: frees lists at `+0x690`/`+0x6d0`/`+0x710`, calls `f_700128d0bc` | I |
| `0x700128d0bc` | initialises containers from globals `+0xdc8` and `+0xd18` | I |
| `0x700128d2a0` | gated on byte `+0x767`, runs the `FluxGroup` update path | C |
| `0x700128d650` | builds the MRT GBuffer set and memcpys the `+0x610` block | C |
| `0x700128dc98` | dispatches `RayTraceVarianceProbes` compute after `f_70005b15f0` with 3,1,`0x35c`,`0x40` | C |
| `0x700128e250` | guards on `+0xfc`/`+0x558`/`+0x55c` then dispatches probes, returns `+0xa18` | I |
| `0x700128ee10` | JSON read path: `+0x680` entry at `+0xf0`, tail `f_700061bf60` | C |
| `0x700128ef58` | creates the `0x790`-byte `AtlasIntermediate` and registers with `FluxClassBroker` | C |
| `0x700128efa0` | destroys the member at `+0x8` via `f_700128cdd0` then frees it | I |
| `0x700128f104` | stores a product of the `+0xc0`/`+0xc8` counts and sets the `+0x751` flag | I |
| `0x700128f140` | loads the `+0x680` table and builds a call object via `f_7000611d70` | I |
| `0x700128f4cc` | iterates the owner at `[x0]` and calls `f_700128d2a0` per entry | I |
| `0x700128f638` | forwards the member pointer at `+0x8` to `f_700128d650` | I |
| `0x700128f640` | iterates list at `[x0]+0x28`, calls `f_700128e354`, reads `+0xd08` | I |
| `0x700128f7c8` | draws instanced probes from `[x0]+0x28` via `f_700128e7b8` | I |
| `0x7001290b6c` | allocates a `0x10`-byte callable holding object`+0xa8` | I |
| `0x7001290ba8` | tag switch on `[x1+0x10]`: clones or destroys the `+0xa8` callable | I |
| `0x7001290c18` | vtable thunk: this`+0x10` then tail-dispatch `f_700061ccc0` | I |
| `0x7001290c7c` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x7001290d2c` | vtable thunk: this`+0x10` then tail-dispatch `f_70006104f0` | I |
| `0x7001290d90` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x7001290e40` | vtable thunk: this`+0x10` then tail-dispatch `f_70006072d0` | I |
| `0x7001290ea4` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x7001290f54` | vtable thunk: this`+0x10` then tail-dispatch `f_70006071b0` | I |
| `0x7001290fb8` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x7001291068` | vtable thunk: this`+0x10` then tail-dispatch `f_7000607240` | I |
| `0x70012910cc` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x700129117c` | vtable thunk: this`+0x10` then tail-dispatch `f_7000607510` | I |
| `0x70012911e0` | allocates a `0x30`-byte functor and unwinds to `f_70006075a0` | I |
| `0x70012913d0` | allocates `0x50`-byte entry, checks `[x19+0x40]`, links via `f_7001291590` | I |
| `0x7001291590` | compares two nodes and their `+0x20` payloads, frees temporaries | I |
| `0x70012916d4` | allocates a `0x10`-byte callable holding object`+0x278` | I |
| `0x7001291e60` | JSON walk: `f_70005695a8` then nlohmann readers over the `+0xd08` state | C |
| `0x7001292350` | iterates children at `+0x78` (stride `0x58`) after `f_70005f50e0` | I |
| `0x7001292644` | empty 12-byte body with no operations | H |
| `0x7001292650` | converts Flux attributes per type and logs the missing-conversion warning | C |
| `0x7001292e60` | constructor: registers the class with `FluxClassBroker`, zeroes members `+0x8`..`+0x30` | C |
| `0x7001293c34` | writes scratch-Z out-params selected by mode `x1` up to 5 | I |
| `0x7001293cbc` | branches on grass mode `x1` and calls `f_7001293d24`/`f_7001294bcc` | I |
| `0x7001295568` | grass pass branch on `x1` calling camera functions `f_70012955c4`/`f_70012958ec` | I |
| `0x7001295c6c` | computes a vector difference and length with sqrtf, writes a float | C |
| `0x7001295e08` | gathers a lighting vector via `f_7001295c6c` and memcpys it to GPU | C |
| `0x7001295efc` | copies `0xa00` bytes into the GPU scratch block | C |
| `0x7001295f84` | allocates per-light data by mode `x1` (3+), stores it at `+0x68` | I |
| `0x7001296238` | sets `+0x78` and mirrors it to `[x0+0x68]+0x1f8` | I |
| `0x7001296250` | sets up a light proxy: strcpy name, logf, stores index at `+0x1f8` | C |
| `0x700129637c` | resets light proxy fields and republishes the `+0x20e` index to `+0x1f8` | I |
| `0x70012963d4` | copies the `0xa00`-byte block for the `f_70005d4604` light | C |
| `0x7001296460` | queries `f_70012c54ec`/`f_70012c7ed4` then registers light `f_70005d4604` | I |
| `0x70012964f0` | packs four float4 arguments and forwards to `f_7001296690` | I |
| `0x7001296690` | computes light-proxy float parameters and writes type 16 at `+0x68` | I |
| `0x70012969d0` | builds a light proxy from the four-entry array at `+0xd00` | I |
| `0x7001296d64` | calls the grass draw `f_7001293d24` twice with reordered arguments | I |
| `0x7001296e30` | builds a float4 from `x1`/`x2` and finishes with tail `f_70005c1610` | I |
| `0x70012970a8` | broker ctor: zeroes `+0xd8`, resolves `+0x178`, stores a half at `+0x30` | I |
| `0x7001297120` | copies five floats from `[x1]` to `+0x8` through `+0x1c` | I |
| `0x7001297160` | computes light-proxy float parameters and writes type 1 at `+0x68` | I |
| `0x700129745c` | iterates objects at `[x0]` gated by byte `+0x5e`, calls `f_7000601320` | I |
| `0x7001297648` | render entry: calls Method_Render `f_70006072d0` then `f_7000600fbc` | C |
| `0x700129780c` | broadcasts over five handler variants at `+0xe0` (672 ops) | I |
| `0x70012985b8` | allocates a `0x10`-byte callable holding object`+0x308` | I |
| `0x70012985f4` | tag switch on `[x1+0x10]`; allocates a `0x140`-byte Associated Objects wrapper | I |
| `0x70012987a4` | allocates `0x50`-byte entry, checks `[x19+0x40]`, links via `f_7001298964` | I |
| `0x7001298964` | compares two nodes and their `+0x20` payloads, frees temporaries | I |
| `0x7001298aa8` | allocates a `0x10`-byte callable holding object`+0x388`, tail `f_700129247c` | I |
| `0x7001298afc` | vtable thunk: this`+0x10` then tail-dispatch `f_70006104f0` | I |
| `0x7001298b60` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x7001298c10` | vtable thunk: this`+0x10` then tail-dispatch `f_70006071b0` | I |
| `0x7001298c74` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x7001298d24` | vtable thunk: this`+0x10` then tail-dispatch `f_70006072d0` | I |
| `0x7001298d88` | allocates a `0x30`-byte functor for the `f_700054aabc` chain | I |
| `0x7001298e38` | vtable thunk: this`+0x10` then tail-dispatch `f_700061cd50` | I |
| `0x7001298e9c` | allocates a `0x30`-byte functor, unwinds, tail `f_700129930c` | I |
| `0x700129930c` | thunk adding `+0x530` and `+0x2b0`, forwards to `f_7001299380` | I |
| `0x70012997c8` | allocates `0x50`-byte entry, checks `[x19+0x40]`, links via `f_7001299988` | I |
| `0x7001299988` | compares two nodes and their `+0x20` payloads, frees temporaries | I |
| `0x7001299acc` | allocates a `0x10`-byte callable holding object`+0x530` (186 ops) | I |
| `0x7001299ecc` | thunk adding `+0x5f8` and `+0x2b0`, forwards to `f_7001299f40` | I |
| `0x700129a388` | allocates `0x50`-byte entry, checks `[x19+0x40]`, links via `f_700129a548` | I |
| `0x700129a548` | compares two nodes and their `+0x20` payloads, frees temporaries | I |
| `0x700129a68c` | allocates a `0x10`-byte callable holding object`+0x5f8` (375 ops) | I |
| `0x700129ae4c` | thunk adding `+0x708` and `+0x2b0`, forwards to `f_700129aec0` | I |
| `0x700129b308` | allocates `0x50`-byte entry, checks `[x19+0x40]`, links via `f_700129b4c8` | I |
| `0x700129b4c8` | compares two nodes and their `+0x20` payloads, frees temporaries | I |
| `0x700129b60c` | allocates a `0x10`-byte callable holding object`+0x708` (505 ops) | I |
| `0x700129c108` | `BanklightRig` build over objects at `[x0]` gated by byte `+0x5e` | I |
| `0x700129c890` | empty 16-byte body with no operations | H |
| `0x700129c8a0` | empty 16-byte body with no operations | H |
| `0x700129c8b0` | zeroes a `0x68`-byte struct and calls `f_700054a338` | I |
| `0x700129c980` | destroys the container at `+0x38` and the `+0x58`-stride list at `+0x8` | I |
| `0x700129ca00` | computes a powf curve from the `+0x1ba` field, stores float at `+0xc` | C |
| `0x700129cbec` | initialises a (1,0) float pair via `f_70013f0ff0`/`f_70013f1020` | I |
| `0x700129cc50` | clamps the float at `+0x10` against 0.05 with powf, stores `+0x58` entry | C |
| `0x700129cf50` | roughness mip setup: powf on the `+0x58` entry, writes `+0x10`/`+0x20` | C |
| `0x700129d120` | grass colourisation: powf over the `+0x20` block with constant `0x3b4d0000` | C |
| `0x700129e0e0` | submits a GPU kick and reports a hang via `f_70005a1700` | C |
| `0x700129ea00` | constructor of the `+0x240` member: zeroes fields, stores the `+0xd08` pointer | I |
| `0x700129ea74` | sets `ScratchTexturePool` parameters: writes 1216.0 and clears the `+0x6b0` flag | I |
| `0x700129eb90` | constructor of the `+0x5f8` member, also initialises `+0x6d0` via `f_70012fd448` | I |
| `0x700129ec48` | sets `+0x1c`, `+0x20`, `+0x28` and conditionally calls `f_70005c3158` | I |
| `0x700129ec80` | destroys sub-objects at `+0x5770`/`+0xa7e0` then calls `f_700129ecc0` | I |
| `0x700129ecc0` | memset-constructs the `+0x6f8` object and indexes the table at `+0xf40` | I |
| `0x700129f09c` | clamps the `f_70005bd360` result at zero, else returns -1 | I |
| `0x700129f0bc` | GPU kick submitter with hang diagnostic, 33 callers | C |
| `0x700129f194` | gGpuState accessor then tail `f_70011f8f40` with the TLS block | I |
| `0x700129f1e4` | gGpuState accessor then tail `f_70011f85f0` with the TLS block | I |
| `0x700129f234` | zeroes the record and writes the `0xdeadf00d` sentinel at `+0x18` | I |
| `0x700129f254` | destructor: calls `f_70011f8040` and `f_700129f418`, frees buffers, restores sentinel | I |
| `0x700129f2c8` | resets the record: `f_70011f8040`, sentinel `+0x18`, clears flag bits at `+0x5` | I |
| `0x700129f304` | copies the `0x40`-byte descriptor and tail-initialises via `f_70011f7fb0` | I |
| `0x700129f3b8` | returns 0 when bit 31 of `+0xc` is set, else `f_70005d8f88` | I |
| `0x700129f3cc` | zero-initialises the `0x70`-byte object, keeping `x8` at `+0x0` | I |
| `0x700129f3f4` | sets bit 31 at `+0x0` and copies `x1` fields to `+0x8`/`+0x10` | I |
| `0x700129f41c` | resolves gGpuState and the thread block at TLS offset `0x11c0` | I |
| `0x700129f4d0` | linear strcasecmp search of the `+0x4b8` name table (`0xdf` entries) | C |
| `0x700129f540` | looks up a 16-byte key in the table at `+0x7d8` | I |
| `0x700129f8bc` | searches the `+0x7d8` table and returns the `+0x130`/`+0x138` entry | I |
| `0x700129fb54` | looks up a shader by id in the map at `+0x6d8` | I |
| `0x700129fd60` | sets the byte at `[x8+0x50]` and the `+0xf10` flag, then continues | I |
| `0x70012a02c0` | clears a texture descriptor and sets the count 7 at `+0xf0` | I |
| `0x70012a030c` | GPU kick via `EngineBaseCommandContext` with the hang diagnostic | C |
| `0x70012a0418` | command-context accessor with 34 callers, then TLS block at `0x11c8` | C |
| `0x70012a0828` | zeroes shader-record fields then tail `f_70011f7ce0` | I |
| `0x70012a0850` | appends node `x1` to the list at `[x0]` and links `+0x70` | I |
| `0x70012a0874` | bounds-checked index into the `+0xb8` array (count `+0xc0`) | I |
| `0x70012a0f58` | large GPU kick (1112 ops) around `f_70011f9030` with the hang diagnostic | C |
| `0x70012a211c` | resolves element `x1` from the `+0x20` array (stride `0x40`) into `[x2]` | I |
| `0x70012a215c` | registers a per-thread table entry from the `+0xf0` index and `+0xda` byte | I |
| `0x70012a21d0` | per-thread table lookup with strcasecmp over the `+0xf0` slot | C |
| `0x70012a2284` | updates a per-thread table slot with the pointer at `+0x8` | I |
| `0x70012a22fc` | submits a render-state command: `f_70005d8be0` then `f_70011f8f50` | I |
| `0x70012a2500` | scans the `+0x4b8` table and sets flag `0x20` at `+0xec` | I |
| `0x70012a25a0` | scans the `+0x4b8` table up to `0x6f8` and sets `0x20` at `+0xec` | I |
| `0x70012a25ec` | resolves the per-thread entry for phdither and sets byte `+0x15` | I |
| `0x70012a2950` | walks a linked list comparing the name at `+0x8` with strcasecmp | C |
| `0x70012a29b0` | linear strcasecmp search of the `+0xb8` array (count `+0xc0`) | C |
| `0x70012a2a50` | calls `f_70012a030c` then adjusts the per-thread table at `0x1768` | I |
| `0x70012a2b00` | linear search of the `+0x300` table (`0x6f8` bytes) for id `x0` | I |
| `0x70012a2b44` | dispatch setup (3,1,`0xa1`,`0x80`) then writes the `+0x980` block | I |
| `0x70012a2e84` | copies the 32-bit field at `+0x4` to `+0x0` | I |
| `0x70012a35d0` | registers model dependencies unless bit 5 of `+0x194` is set | C |
| `0x70012a3810` | copies the model dependency table via memcpy, stores an entry at `[x25]` | C |
| `0x70012a3a90` | allocates and clears one dependency array (new[], memset, memcpy) | C |
| `0x70012a3d40` | builds the larger dependency array and frees the previous one | C |
| `0x70012a42e0` | patches a dependency record offset at `+0x14` from the `+0x1c0` base | I |
| `0x70012a4460` | searches the 16-bit id array at `+0x2e` and returns its index | I |
| `0x70012a44b0` | dispatches per record to `f_70012a3a90`/`f_70012a3d40` over the `+0x60` count | I |
| `0x70012a4610` | iterates the `+0x60` records calling `f_70012a42e0` | I |
| `0x70012a4660` | binary-searches the `+0x2e` id array using the range from `[x1]` | I |
| `0x70012a46c4` | initialises a descriptor: `0xff` at `+0x0` and `+0x48`, zeroes the rest | I |
| `0x70012a46f0` | aligned copy of `x1` bytes via memcpy into the `+0x8` buffer | C |
| `0x70012a4914` | grows the buffer for `x1` more bytes and copies via `f_70012a46f0` | I |
| `0x70012a496c` | appends an item through `f_70005d8f88` into the buffer with memcpy | C |
| `0x70012a4a80` | copies the record behind `+0xeb0` through memcpy after `f_70012b3460` | C |
| `0x70012a4b30` | binds the current thread block at `+0xe20` via `GetCurrentThread` | C |
| `0x70012a4bf0` | verifies the current thread `+0xe20` entry, 15 callers | C |
| `0x70012a4cd0` | builds a hash table: `__next_prime` bucket count, nodes via `f_70012a5070` | C |
| `0x70012a5070` | aligned array allocation with bad_array_new_length guard, then `f_70012a52d0` | C |
| `0x70012a52d0` | runs six setup calls and sets the flag at `+0x94c` | I |
| `0x70012a5660` | empty 16-byte body with no operations | H |
| `0x70012a5670` | writes zero to the byte at `+0x0` twice | I |
| `0x70012a56a0` | copies 16 bytes from `[x0]` to `x8+0x9fc` | I |
| `0x70012a56c0` | copies fields from `+0x9fc` and zeroes the float slots at `+0x0`/`+0xc` | I |
| `0x70012a56f0` | copies `x0`'s `0x20`-byte block into base`+0x770+0x9f8` | I |
| `0x70012a5720` | zeroes the `0x14`-byte record at `x8+0x9f8` | I |
| `0x70012a5e50` | spills `x19`-`x28`; 968-op body elided, purpose unknown | H |
| `0x70012a6e20` | memsets a buffer then fetches an element via `f_70012bb57c` | I |
| `0x70012a8020` | tail-forwards to `f_70012a8030` after copying 16 stack bytes | I |
| `0x70012a8900` | tail-forwards to `f_70012a8910` after copying 16 stack bytes | I |
| `0x70012a9cf0` | reads byte at `+0x60`, calls `SCREAM` audio `f_7000591760` | I |
| `0x70012a9e50` | reads byte at `+0x60`, calls `SCREAM` `f_7000590ce0` | I |
| `0x70012a9f50` | technique setup that warns on a null technique | C |
| `0x70012aa1a0` | returns 0 | I |
| `0x70012aa1b0` | null-checks `+0x1c0` then builds array with operator new[] | I |
| `0x70012aa4f0` | null-checks `+0x1c0`, reads `+0x258`, Null fallback | C |
| `0x70012aad10` | frees pointer at `+0x8` then zeroes dword at `+0x4` | I |
| `0x70012aad3c` | calls six setup functions in fixed order, stores result | I |
| `0x70012aadf4` | sets bit 0 of byte at object`+0xd0+0x109a08` | I |
| `0x70012aae40` | calls `f_70005b15f0`(3,1,`0x85`,`0x10`), zeroes 16-byte object | I |
| `0x70012aae8c` | virtual call through vtable`+0x50`, stores result at `+0x0` | I |
| `0x70012aaee0` | kick wait: logs hang in kick, tail `f_70000001d0` | C |
| `0x70012aaf90` | resolves shader bank entries `+0x422` and `+0xa4a` into `+0xaf0` | C |
| `0x70012ab24c` | constructs two sub-objects via `f_70012ad9b4`, clears fields | I |
| `0x70012ab290` | destroys members at `+0x88` and `+0xc8`, clears `+0x20` | I |
| `0x70012ab30c` | bails when argument null, else calls `f_70012ab380` | I |
| `0x70012ab8f4` | returns 1 when `LD64[x0]` equals magic `0x0cafef00dbad` | I |
| `0x70012ab910` | grows a vector to `x1` elements using `MemAlign` allocator | C |
| `0x70012abe3c` | stores 16 bytes then tails `f_7000597060` with chosen source | I |
| `0x70012ad424` | divides the float at `+0x134` by a constant | I |
| `0x70012ad440` | grows the vector at `+0x0` to `x1` elements with `MemAlign` | C |
| `0x70012ad518` | skips when count at `+0x28` is zero, else submits `f_70005af808` | I |
| `0x70012adafc` | validates the magic tag, frees and memsets members | I |
| `0x70012ae780` | destructor freeing owned pointers at `+0x0` and `+0x10` | I |
| `0x70012aeb24` | registers hair geometry, camera and player-alpha shader entries | C |
| `0x70012aeb74` | allocates `0x10`-byte object holding base`+0x788` pointer | I |
| `0x70012aebe0` | hash-map lookup comparing stored key bytes with memcmp | I |
| `0x70012aee10` | hash-map insert that grows buckets using `__next_prime` | C |
| `0x70012af280` | aligned array allocation, throws bad_array_new_length on bad size | C |
| `0x70012af4e0` | writes float parameter pairs at base`+0xaa8` and `+0xc8` | I |
| `0x70012af770` | ramp setup reading a field then calling `f_70012af8bc` | C |
| `0x70012afbb0` | second ramp setup variant calling `f_70012af8bc` | C |
| `0x70012b01b0` | reads the scalpTexture entry through `f_70012afee0` | C |
| `0x70012b0950` | builds a basic_string copy of a C string | C |
| `0x70012b0a60` | resolves `HairColorizationDefinition` under the $(`PLATFORM`) path | C |
| `0x70012b0f00` | bounds-checks an index against count at `+0x610`, returns flag | I |
| `0x70012b0f60` | string-keyed hash lookup using memcmp and memmove | I |
| `0x70012b1110` | lazily builds the hair colorization material when `+0x618` flag is clear | C |
| `0x70012b12c0` | copies a ramp element array into a new allocated buffer | I |
| `0x70012b14c0` | resizes a vector using count at `+0x8`, `MemAlign` and memset | C |
| `0x70012b1830` | passes ramp data through nlohmann JSON serialisation | C |
| `0x70012b1c38` | assigns a string range into a basic_string via memmove | C |
| `0x70012b1db0` | copies a `std::string` handling short and long forms | C |
| `0x70012b1f40` | reads string size then calls `f_70012b203c` per character | I |
| `0x70012b203c` | replaces a range inside a basic_string using memmove | I |
| `0x70012b2210` | rebuilds a vector of `0x20`-byte elements with operator new | I |
| `0x70012b2364` | zero-initialises a `0x68`-byte object's scalar fields | I |
| `0x70012b2384` | same field zeroing used when resetting the object | I |
| `0x70012b23a4` | installs vtable from base`+0x7b8`, zeroes fields, sets `+0x48` | I |
| `0x70012b2434` | destructor calling `f_70012b350c` then freeing this | I |
| `0x70012b24d0` | cleanup guarded by tls`+0xd08`, frees pool storage, resets object | I |
| `0x70012b2684` | virtual call at vtable`+0x18` then resets `+0x8`/`+0x18`/`+0x30` | I |
| `0x70012b26b8` | allocates and constructs a node into pool at `+0xd08` | I |
| `0x70012b2998` | initialises range fields from `x1`/`x2` when `x1` is non-null | I |
| `0x70012b2a20` | reads count `+0x30`, dispatches virtual `+0x18`, releases storage | I |
| `0x70012b2c00` | virtual call at `+0x10` with range from `+0x8`, flag 9 | I |
| `0x70012b2c90` | large reset touching `+0x3d8` and thread-local tpidr`+0x18` | I |
| `0x70012b31c4` | compares `f_70012b3530` thread index with dword at `+0x9b0` | I |
| `0x70012b31fc` | pushes one of two pointers onto a stack at `+0x50` | I |
| `0x70012b3230` | frees node storage then reinitialises it from pool `+0xd08` | I |
| `0x70012b33fc` | pops the stack at `+0x50` and frees the entry | I |
| `0x70012b3460` | copies slot `+0x18` into ring slots `+0x130`, `+0x248`, `+0x360` | I |
| `0x70012b34a4` | releases object at `+0xbc0` via virtual call then free | I |
| `0x70012b3530` | returns current thread index via `nn::os::GetCurrentThread` | C |
| `0x70012b36b0` | guards on graphics state `+0xd28` then memsets a descriptor | I |
| `0x70012b37c0` | memcpy of a descriptor under the `+0xd28` graphics-state check | I |
| `0x70012b3910` | small memcpy guarded by `+0xd28`, sets two int args | I |
| `0x70012b3990` | copies a three-int tuple then calls `f_70012a496c` | I |
| `0x70012b3d00` | larger guarded descriptor memcpy in the same family | I |
| `0x70012b3ea0` | registers shader parameter offsets `+0x515` and `+0x71d` | I |
| `0x70012b40c0` | copies a descriptor then tail-calls `f_70012a496c` | I |
| `0x70012b4170` | reads the tls`+0x1768` slot then calls `f_70012a4914` | I |
| `0x70012b41e0` | touches the tls`+0x1768` graphics slot and returns | I |
| `0x70012b4240` | zeroes a dword field of the tls`+0x1768` object | I |
| `0x70012b4290` | four-argument descriptor copy into the graphics state | I |
| `0x70012b43f0` | copies a three-int tuple with zero third then `f_70012a496c` | I |
| `0x70012b4490` | very large texture upload routine ending in `f_70012b3a30` | I |
| `0x70012b56c0` | texture copy variant for named assets, tail `f_70012b3a30` | I |
| `0x70012b5ce0` | reads dwords `+0x290` and `+0x294` of the tls`+0x1768` state | I |
| `0x70012b5d80` | enumerates GPU resources when tls`+0xd30` is set | I |
| `0x70012b60ec` | stores `x1` into `+0xb30` entry indexed by `LD32[x1+0xf0]` | I |
| `0x70012b6120` | searches the `0x28`-stride table and returns field `+0x8` | I |
| `0x70012b6180` | finds the table entry whose dword at `+0x4` equals `x1` | I |
| `0x70012b61b0` | case-insensitive search of a name table using strcasecmp | C |
| `0x70012b62d0` | `0x28`-stride table lookup returning the pointer at `+0x8` | I |
| `0x70012b6330` | counts matching entries in the `0x28`-stride table | I |
| `0x70012b63a0` | writes 16 bytes into the table slot picked by a 2-bit field | I |
| `0x70012b63f0` | finds a table entry by prefix-insensitive name match | C |
| `0x70012b67a0` | strcpy of a texture slot name then register via `f_70012b8b90` | C |
| `0x70012b6890` | returns early when id is -1, else calls `f_70011d5ed0` | I |
| `0x70012b6980` | registers a resource by id in `+0xb30`, memsets new entry | I |
| `0x70012b6ea0` | submits pass when `+0x60` count nonzero, uploads skinning matrices | C |
| `0x70012b6fe0` | clears bit `x1` in a bitmap covering `0x180` bits | I |
| `0x70012b7030` | vector construction and copy with the `MemAlign` allocator | C |
| `0x70012b71c0` | frees GPU storage at `+0x198` when `+0x190` bit 1 set | I |
| `0x70012b72a0` | frees resources, calling Null and LG + Batting Average helpers | C |
| `0x70012b7d1c` | allocates graphics memory for the `+0x1a8` buffer | C |
| `0x70012b8300` | teardown keyed on `+0x194` bit 5 and list at `+0x2c0` | I |
| `0x70012b8528` | creates a model from the tls`+0x17e0` cache, Null fallback | C |
| `0x70012b86a0` | walks the `+0x2c0` linked list while `+0x194` bit 5 clear | I |
| `0x70012b8b90` | model setup; checks `+0x190` bit 0 then loads sub-resources | I |
| `0x70012b98f0` | appends `x1` to the `+0x2c0` list and sets `+0x194` bit 5 | I |
| `0x70012ba090` | destroys three sub-objects at `+0x410`, `+0x460`, `+0x4b0` | I |
| `0x70012ba320` | initialises `0x50`-byte object, vtable from base`+0x808`, count 3 | I |
| `0x70012ba34c` | constructs an element from source at `+0x8` via `f_70005477d0` | I |
| `0x70012ba3cc` | destructor calling `f_70012ba34c` then freeing this | I |
| `0x70012ba540` | one-time guarded lookup of a modelled asset by name | C |
| `0x70012ba7c8` | compares `x0` against cached pointers at `+0x690` and `+0x6e0` | I |
| `0x70012ba9e0` | creates three items in the `+0x680` array from pool `+0xd58` | I |
| `0x70012baa80` | initialises a string table header with self pointer and count | I |
| `0x70012bad5c` | indexes a `0x18`-stride array at base`+0x4a8` by `LD32[x0]` | I |
| `0x70012bafe0` | matches a name against entries when `+0x38` count is at least 1 | I |
| `0x70012bb238` | uploads skinning matrices then frees when `+0x30` nonzero | C |
| `0x70012bb270` | draw loop over `+0x70` entries calling pass setup `f_70012a9f50` | I |
| `0x70012bb568` | returns 1 and calls `f_70011f80a0` when `+0x30` nonzero | I |
| `0x70012bb57c` | bounds-checked index into the `+0x68` array, stride `0x10` | I |
| `0x70012bb59c` | returns 0 | I |
| `0x70012bb5a4` | returns 0 (empty stub with four callers) | I |
| `0x70012bb5ac` | initialises a draw parameter struct with a constant at `+0x48` | I |
| `0x70012bb640` | vertex buffer lookup by the 16-bit id at `+0x6` | I |
| `0x70012bb678` | lookup by 16-bit id at `+0x6` then extract via `f_700129f3b8` | I |
| `0x70012bb8a0` | scans the `+0x68` array, count `+0x60`, stride `0x10` | I |
| `0x70012bb8ec` | frees two owned buffers and zeroes their fields | I |
| `0x70012bb940` | bounds-checked index into the `+0x78` array, stride `0x10` | I |
| `0x70012bb960` | id lookup with a -1 guard then calls `f_70011d5f70` | I |
| `0x70012bba50` | writes `x2` into the `+0x78` element's dword array | I |
| `0x70012bbb50` | allocates and memsets the `+0x68` array counted by `+0x60` | I |
| `0x70012bbd50` | range-checked accessor calling `f_70011d6020` | I |
| `0x70012bbe20` | case-insensitive search of the `+0xd0` name array | C |
| `0x70012bbed0` | second strcasecmp search over the `+0xd0`/`+0xd8` name array | C |
| `0x70012bc130` | strcasecmp search then calls `f_70012bc020` with the index | C |
| `0x70012bc200` | walks a length-prefixed record list at `+0x140`, rebuilding it | I |
| `0x70012bc2c0` | attaches the `POSITION_DELTA` attribute to the object | C |
| `0x70012bc4c0` | stores 16 bytes into the `+0x80` element selected by `x1` | I |
| `0x70012bc5c0` | builds strings for each of the `+0x70` entries | I |
| `0x70012bcac0` | case-insensitive search over the `+0xa8`/`+0xc0` name tables | C |
| `0x70012bcca0` | pointer-to-index conversion for the `0x10`-stride array at `+0x68` | I |
| `0x70012bccd0` | case-insensitive search over the `+0xc8` name table | C |
| `0x70012bcd7c` | builds a bar-name key and returns the matching `+0x78` entry | C |
| `0x70012bcdc0` | iterates the `+0x70` entries calling `f_70011d6000` | I |
| `0x70012bce7c` | same pointer-to-index conversion for the `+0x68` array | I |
| `0x70012bcea0` | range-checks a pointer against the `+0x1a8` buffer sized `+0x1b8` | I |
| `0x70012bcf0c` | strncpy of a name into `+0x4b0` with NUL at `+0x3f` | C |
| `0x70012bd0ec` | resolves the `POSITION` attribute then calls `f_70011f8030` | C |
| `0x70012bd1d4` | forwards eight arguments to `f_70012bd220` with `+0x1c0` buffer | I |
| `0x70012bd220` | runs a draw using the vertex buffer from `f_70012a211c` | I |
| `0x70012bd414` | draw-submit variant ending in a `f_70005db860` tail call | I |
| `0x70012bd5c8` | forwards to `f_70012bd220` with mode 1 and nine args | I |
| `0x70012bd620` | draw setup using the vertex-buffer id from `+0x8` | I |
| `0x70012bd800` | per-entry draw copying vertex data with memcpy | I |
| `0x70012bda20` | builds a string-keyed record then calls `f_70012bdca0` | I |
| `0x70012bdca0` | returns 0 or the count at `+0xa0`, tails `f_70012aa1a0` | I |
| `0x70012bdfb0` | compares `x0` with the cached pointer at base`+0xa00` then rebuilds | I |
| `0x70012be298` | extracts the filename with strrchr('/') and copies it | C |
| `0x70012be3f0` | destroys `0x70`-stride material elements stored from `+0x178` | C |
| `0x70012bea00` | large string and array rebuild with strlen, `MemAlign`, memmove | I |
| `0x70012bef00` | rebuilds a vector of `0x18`-byte elements, freeing the old | I |
| `0x70012bf510` | frees the `+0x18` sub-buffer when count at `+0x20` nonzero | I |
| `0x70012bf5e0` | grows a vector using operator new[] and the `MemAlign` allocator | I |
| `0x70012bfa18` | computes the element offset between the array pointers at `+0x8` | I |
| `0x70012bfa60` | large mesh setup storing `x1` at `+0x0` then drawing | I |
| `0x70012bfea0` | iterates the `+0x70` entries calling `f_70011a9b68` | I |
| `0x70012bff70` | destroys three Method_Broadcaster members and frees this | C |

</details>
<details>
<summary><code>0x70012c0000</code> – <code>0x70012fffff</code> · 254 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70012c092c` | allocates `0x10` bytes storing a pointer to base`+0x908` | I |
| `0x70012c0968` | creates the object only when state at `+0x10` is 0 or 1 | I |
| `0x70012c09d8` | destructor: two `f_700054b114` calls then free | I |
| `0x70012c0a3c` | allocates a `0x30`-byte node and constructs its sub-objects | I |
| `0x70012c0c2c` | allocates a `0x50`-byte container wiring the `+0x40` member | I |
| `0x70012c0dec` | compares and unlinks nodes by their `+0x20` members | I |
| `0x70012c0f30` | allocates `0x10` bytes storing a pointer to base`+0x9c0` | I |
| `0x70012c10e4` | second `0x50`-byte container variant allocating and wiring `+0x40` | I |
| `0x70012c12a4` | compares and unlinks `+0x20` members then frees, variant | I |
| `0x70012c13e8` | allocates `0x10` bytes storing a pointer to base`+0xa40` | I |
| `0x70012c1b80` | resizes a 2-byte-element container with `MemAlign` and memset | I |
| `0x70012c2110` | sort comparator for two 16-bit-keyed entries using strcasecmp | C |
| `0x70012c2220` | comparator on entry names and 16-bit keys | C |
| `0x70012c2370` | third sort comparator using strcasecmp and a 16-bit key | C |
| `0x70012c24e0` | sorts small runs of five via the `f_70012c2780` comparison | I |
| `0x70012c26b0` | insertion into a sorted run comparing 16-bit keys | I |
| `0x70012c2780` | wraps `f_70012c26b0` with another 16-bit key comparison | I |
| `0x70012c2870` | search comparator handling runs shorter than two entries | I |
| `0x70012c2a20` | comparator on the `x3` axis with 16-bit keys | I |
| `0x70012c2bb0` | builds a vector of `0x70`-byte materials from `+0x8` | I |
| `0x70012c2dc0` | copies a vector into new storage with memcpy | I |
| `0x70012c30a0` | vector assignment: length check, free old, allocate new | C |
| `0x70012c3220` | resizes a vector of 8-byte elements with `MemAlign` | I |
| `0x70012c3464` | frees the `+0x20` buffer with 8-byte header, clears fields | I |
| `0x70012c349c` | same `+0x20` buffer free and field clear, variant | I |
| `0x70012c34f0` | initialises a `0xb4`-byte object and bumps the refcount at base`+0x848` | I |
| `0x70012c3558` | releases a pool-backed object guarded by tls`+0xd08` | I |
| `0x70012c373c` | calls `f_70012c3558` then zeroes the count at `+0x60` | I |
| `0x70012c3760` | rebuilds a strided array with operator new[], memcpy and memset | I |
| `0x70012c3c00` | draw submit: skinning upload then `f_70012bb270` for the `+0x68` group | I |
| `0x70012c3d50` | second draw-submit variant calling `f_70012bb270` | I |
| `0x70012c3ea0` | recursively scans children at `+0x68`, OR-ing `f_70012b6330` results | I |
| `0x70012c4234` | allocates a buffer with new[] and fills it via memset/memcpy | I |
| `0x70012c4430` | compares the float at `+0x68` then calls `f_70012c4234` | I |
| `0x70012c4770` | same float path; stores `x1`/`x4` on stack then calls `f_70012c4234` | I |
| `0x70012c4980` | returns early when `+0x68` or `+0x18` is null, else calls `f_70012b63a0` | I |
| `0x70012c4a90` | guards on `+0x68`/`+0x18` then calls `f_70012b60ec` and returns 1 | I |
| `0x70012c4c78` | tail-calls `f_70012b6fe0` on this`+0x30` when `+0x68` non-null | I |
| `0x70012c4c94` | tests bit `x1` of the `+0x30` flag word using the `+0x70` shift | I |
| `0x70012c4ce0` | releases fields at `+0x28`,`+0x30`,`+0x38` then continues into `f_70012c4d40` | I |
| `0x70012c4d40` | releases fields at `+0xd8`,`+0xe0`,`+0xe8` of the `+0xf30` region | I |
| `0x70012c54ec` | lazily creates the singleton at `+0xdc0` with `MemAlign` and memset | I |
| `0x70012c5e9c` | resets fields `+0xc3c` and `+0x378` then calls `f_700129f540` | I |
| `0x70012c62a0` | toggles the int at `+0x101e38` between 0 and 1 when `+0xbf8` set | I |
| `0x70012c62d0` | long setup loading float 274.0f and zeroing a vector | I |
| `0x70012c6a14` | turns `+0x50` byte into a 0/1 argument for the shader loader | I |
| `0x70012c6a2c` | stores `x8` at `+0xba8` and `x1` at `+0x101ee0+0xe50`, returns mode==7 | I |
| `0x70012c6df8` | reads byte `+0xc43` and int `+0xb8`, returns comparison against 7 | I |
| `0x70012c6e5c` | computes a sin/cos pair and stores floats at `+0x101c48` | I |
| `0x70012c7568` | builds a `LightingProxy` and tests `f_700076ce78`()==7 | I |
| `0x70012c7ed4` | predicate on the `+0xc43` flag, the `+0xb8` field and a counter | I |
| `0x70012c8470` | one-time initialisation guarded by `__cxa_guard_acquire` | C |
| `0x70012c8ca4` | writes `x1` into byte `+0xc43` and returns whether it changed | I |
| `0x70012c8cbc` | returns float constants 0.0 and 5.0 plus `x8` | I |
| `0x70012c8cd0` | checks `+0xc43` then calls `f_7001297160` and five more helpers | I |
| `0x70012c9408` | indexes by `+0xd38` and reads byte `+0x101d56` before the call | I |
| `0x70012ca5f8` | computes an atan2f pair and stores floats at `+0x20`/`+0x30` | I |
| `0x70012cad00` | applies a powf curve across many float parameters | I |
| `0x70012cbb90` | walks the list at `+0x1018a8`, filtering entries by a byte | I |
| `0x70012d0920` | reads float `+0x14` and calls `f_70012d49b0` with 2.0f | I |
| `0x70012d0c20` | lazily constructs the singleton cached at `+0xdc0` | I |
| `0x70012d0f5c` | copies the index from `+0x180`/`+0x188` into `+0xc44` | I |
| `0x70012d0fcc` | sets byte `+0xc2d` then calls `f_70012d1e04` and `f_700076ce78` | I |
| `0x70012d1564` | stores byte `+0xc2f` then demotes state `+0xc44` from 5 to 2 | I |
| `0x70012d1584` | advances a phase timer with fmod and five f_7001269xxx helpers | I |
| `0x70012d1834` | splits a float with modff, copies bytes, calls `f_70012e5350` | I |
| `0x70012d1dd0` | writes two floats indexed by `+0xd38` through out pointers | I |
| `0x70012d1e04` | ORs `0x300` into the flags at `+0xd3c` after four helper calls | I |
| `0x70012d20a0` | calls `f_7000d52680` then reads the float at `+0x460` | I |
| `0x70012d2170` | creates the object cached at `+0x868` with `MemAlign` and memset | I |
| `0x70012d2468` | accumulates floats at `+0xd00`..`+0xd08`, releases the guard at `+0xd48` | I |
| `0x70012d49b0` | computes expf of a value scaled by 0.001f | I |
| `0x70012d4ce0` | sets `+0x3d8`=1, calls atanf and `f_70012a215c` using `+0x3c8` | I |
| `0x70012d55d0` | decrements the counter at `+0x948` when the `+0x50` byte is zero | I |
| `0x70012d5684` | reads and clears the float flag at `+0x3dc`, returning whether set | I |
| `0x70012d5710` | computes an expf falloff over the range [0, `x2`) | I |
| `0x70012d57a0` | loops while the count at `+0x24` exceeds 1, calling `f_70012a215c` | I |
| `0x70012d5848` | calls `f_70005b15f0`(3,1,`0x9e`,`0x400`) then memcpy | I |
| `0x70012d58d0` | sets flag `+0xc31` then allocates via `f_70005b15f0`(3,1,`0x9e`,`0x400`) | I |
| `0x70012d5940` | compares the handles at `+0x5d8`/`+0x5e0` and allocates a record | I |
| `0x70012d5bac` | writes `x1` low bit into byte `+0x9c0` when it changes | I |
| `0x70012d8510` | loads the handle id from `+0x5c`/`+0x5e` and calls `SetEnvironmentChanger` | C |
| `0x70012d85f4` | virtual dispatch on the object picked from `+0x180`/`+0x188` | I |
| `0x70012d8640` | loads the `+0x18` handle and calls the `LightRig` helper `f_70011e28b0` | C |
| `0x70012d8724` | tests bit `0x400000` of `+0x1013a4` and resets `+0xae8`/`+0xc31` | I |
| `0x70012d8768` | calls `f_70012d5bd0` with -1.0f then tail-calls `f_70012d8840` | I |
| `0x70012d8840` | large render setup: pool allocation, memset, GPU kick `f_70005a1700` | I |
| `0x70012d98a8` | copies at most 31 chars into `+0x41` and tail-calls `f_70012b2384` | I |
| `0x70012d99e4` | sets bit 12 of `+0x2c` from `x1` and marks `+0x160` | I |
| `0x70012d9a18` | ensures the cached object at `+0x868` exists and returns its status | I |
| `0x70012d9b00` | selects between the pointers at `+0xdd0` and `+0x17e0` by float compare | I |
| `0x70012d9c04` | stores `f_70005a1b80`'s result at `+0x16c` and returns 0 | I |
| `0x70012d9c6c` | clears six counters at `+0xca8`..`+0xcd0`, setting one to `0x400` | I |
| `0x70012d9cbc` | when `+0xb78` holds an object, fetches `+0xb90`/`+0x5f8` and calls it | I |
| `0x70012d9d10` | resolves a Model through `f_70012b7f30` and stores into `+0x3b8` | I |
| `0x70012d9e24` | indexes by `+0xd38` and calls four helpers with that index | I |
| `0x70012da15c` | computes a matrix block and stores it at `+0xa0`/`+0xb0` | I |
| `0x70012da7d0` | large matrix pass gated on game mode == 7 | I |
| `0x70012dd350` | bakes the night light rig, storing ints and byte `+0x1ed` | I |
| `0x70012dd728` | gated on `+0xce8`; renders PIP background textures via `f_70012dca58` | I |
| `0x70012e2c48` | frees the buffers listed from `+0x9c0` and `+0xd10` | I |
| `0x70012e2dd8` | constructs the Method_Broadcaster subobjects at `+0x880`/`+0x888` | C |
| `0x70012e32a4` | vtable slot 1 destructor releasing subobjects at `+0x10` and `+0x228` | I |
| `0x70012e3308` | vtable slot: allocates a `0x30`-byte object with operator new | I |
| `0x70012e33b8` | second vtable's destructor: destroys the `+0x10` and `+0x228` subobjects | I |
| `0x70012e341c` | vtable slot: allocates `0x30` bytes then calls `f_7000012630` | I |
| `0x70012e3890` | rebinds the light-rig pointer after comparing, calling `f_70011e28b0` | I |
| `0x70012e39d0` | rebinds the `FluxGroup` handle and clears the `+0xd0` field | C |
| `0x70012e3d94` | sets the base from `+0x2c8+0x10` and calls `f_70005afbc4` | I |
| `0x70012e4048` | initialises a proxy: stores 6 at `+0x44`/`+0x4c`, creates two objects | I |
| `0x70012e4220` | calls the `+0xdc0` singleton getter, a predicate, then creates a GPU object | I |
| `0x70012e42e0` | returns 0 after checking g_pGpuState for the `+0xd30` object | I |
| `0x70012e4374` | stores `x1` and commits the GPU object at `+0xd30` | I |
| `0x70012e4480` | creates the GPU object at `+0xd30` then runs its 850-op setup | I |
| `0x70012e52cc` | stores `x1` at `+0xe8` then tail-calls `f_70012e4570` | I |
| `0x70012e5300` | destructor: releases the `+0x2c8`-based subobject then frees this | I |
| `0x70012e5350` | converts angles with sinf, cosf, asinf, acosf and atan2f | I |
| `0x70012e6430` | fills float fields at `+0x10`/`+0x20`/`+0x2c`/`+0x78` then tail-calls `f_7001c203e0` | I |
| `0x70012e6794` | sets flag bits in `+0x154` and stores a pointer at `+0x30` | I |
| `0x70012e6894` | copies three float pairs from `x1` into `x0`, tail `f_70012e6944` | I |
| `0x70012e6944` | recomputes geometry from float `+0x124` when `+0x154` bit 0 clear | I |
| `0x70012e6ef0` | computes a UV/aspect transform from the floats at `+0x11c`/`+0x120` | I |
| `0x70012e7290` | returns the four floats at `+0x12c`, `+0x130`, `+0x134`, `+0x138` | I |
| `0x70012e7388` | offsets four floats by 0.5 and clears bit 3 of `+0x154` | I |
| `0x70012e7450` | writes the floats `+0x134` and `+0x138` to the out pointer | I |
| `0x70012e7464` | builds a sign-flipped min/max pair from `+0x120`/`+0x130`/`+0x138` | I |
| `0x70012e7550` | same sign-flipped min/max computation over `+0x120`/`+0x130`/`+0x138` | I |
| `0x70012e778c` | clears bit 4 of `+0x154`, rounds a float, stores at `+0x108` | I |
| `0x70012e794c` | vtable slot 3: clears nine pointer fields at `+0x10` through `+0x108` | I |
| `0x70012e7974` | chooses flags from bit 0 of `+0x154`, tail-calls `f_70005a1300` | I |
| `0x70012e79dc` | clears `+0x120`/`+0x20`/`+0x0` then tail-calls the texture loader | I |
| `0x70012e7ed0` | frees the array at `+0x8` through free and `f_700058d1e0` | I |
| `0x70012e7f64` | clears bytes `+0xd` then `+0xc`, guarding a null object | I |
| `0x70012e7f80` | scans the array at `+0x10`/`+0x18` for a matching entry | I |
| `0x70012e8050` | finds the table slot in `+0x8` matching `x1` and resets it | I |
| `0x70012e8170` | acquires a free slot, yielding the thread while it waits | I |
| `0x70012e843c` | clears a `0x480`-byte record and copies its name with strncpy | I |
| `0x70012e8740` | walks n entries at `+0x8`, clearing the `+0xc` field | I |
| `0x70012e87a0` | returns the 16-byte entry `x1` from the array at `+0x8` | I |
| `0x70012e87f4` | returns the int at `+0x8` of 16-byte entry `x1` | I |
| `0x70012e8820` | returns the first entry whose `+0xc` field is non-zero | I |
| `0x70012e8870` | linear-searches the array at `+0x8` for the value `x1` | I |
| `0x70012e88c0` | walks entries at `+0x8` then memsets a `0x144`-byte record | I |
| `0x70012e8d38` | vtable slot 1 destructor: resets base from `+0xee8` and destroys `+0xb18` | I |
| `0x70012e8d74` | deleting destructor: calls `f_70012e8d38` then frees this | I |
| `0x70012e8d98` | clears bit 6 of `+0x574` and frees the `+0xdd8` buffer | I |
| `0x70012e8e18` | vtable slot 14 GPU submit: builds a kick for `f_70005a1700` | I |
| `0x70012e91b8` | vtable slot 15: resets render state and zeroes the `+0xaec` counter | I |
| `0x70012e9294` | shadow-map setup with scale 1.0f, tail `f_70012e9960` | I |
| `0x70012e93e4` | chooses the scale from `+0xdd0`/`+0xdd8`, tail-calls `f_70012e9aa0` | I |
| `0x70012e94bc` | prepares render state at the `0x1760` thread offset for a shadow pass | I |
| `0x70012e96b0` | shadow pass with 0.25f scale, tail `f_70012e9960` | I |
| `0x70012e9804` | shadow pass with 2.0f scale, tail `f_70012e9960` | I |
| `0x70012e9960` | common shadow entry: calls `f_70013edc2c` then `f_70012e9aa0` | I |
| `0x70012e9aa0` | computes a depth range (20.0f/30.0f) and tail-calls `f_700130b394` | I |
| `0x70012e9d1c` | loads three floats, calls `f_700130b978`, returns its bool | I |
| `0x70012e9de0` | float multiply-add setup writing `+0x7c0`=1 and `+0xcc4`=0 | I |
| `0x70012ea0f0` | reads floats `+0xca0`..`+0xcb8` and walks the array at `+0xaf8` | I |
| `0x70012ea810` | multiplies six floats from `+0x130`..`+0x148`, stores at `+0x48` | I |
| `0x70012eaa00` | reads the path at `+0x18`/`+0x20`/`+0xc` and calls `f_70012eacb0` | I |
| `0x70012eacb0` | clamps against -0.1f and stores a three-float result | I |
| `0x70012eaee0` | virtual call then forwards to `f_70012ea810`/`f_70012eaa00` when `+0x4e8` set | I |
| `0x70012eaf50` | iterates the count at `+0xaec`, forwarding to `f_70012ea810`/`f_70012eaa00` | I |
| `0x70012eb20c` | resets `+0x9b4`/`+0x9bc` and calls log10f after a virtual call | I |
| `0x70012eb2c0` | builds a transform from six floats, stores 32 bytes at `+0x60` | I |
| `0x70012ebbec` | feeds `+0x320`/`+0x324`/`+0x38c` into `f_70012eb2c0` | I |
| `0x70012ebe70` | runs a six-call post-process chain over the object | I |
| `0x70012ec6c0` | selects one of two float pairs, sets `+0x64`=1 and `+0x68`=0 | I |
| `0x70012ec9b8` | indexes 32-byte records at `+0xaf8` and calls `f_70012ebe70` | I |
| `0x70012ecad0` | main render pass copying buffers, tail-calls `f_70012efa10` | I |
| `0x70012ef120` | initialiser zeroing `+0x0`/`+0x8`/`+0x10` and setting `+0x20`=1 | I |
| `0x70012ef138` | same field initialiser, then tail-calls `f_70012ef150` | I |
| `0x70012ef150` | reallocates a 64-byte-stride table with new[], freeing the old | I |
| `0x70012ef238` | grows the container via `f_70012ef280` and sets `+0x20`=1 | I |
| `0x70012ef280` | inserts an element into the vector at `+0x10` with a capacity check | I |
| `0x70012ef444` | erases through `f_70012ef480` and marks the container dirty | I |
| `0x70012ef480` | compares node keys at `+0x10` and unlinks the node | I |
| `0x70012ef5e8` | returns the 16-bit element `x1` of the array at `+0x28` | I |
| `0x70012ef608` | resets the container fields, preserving the top two flag bits of `+0x44` | I |
| `0x70012ef630` | resets then reserves space with new[] and memset | I |
| `0x70012ef80c` | reinitialises via `f_70012efa10` then allocates `x1` elements | I |
| `0x70012ef8e0` | frees the `+0x30` buffer if `+0x44` bit 4, then reallocates | I |
| `0x70012ef9b4` | copies `x1`'s element count into a `0x50`-stride view, tail `f_70012efaf0` | I |
| `0x70012efa10` | destructor: frees the owned buffer at `+0x20`, clears `+0x18` | I |
| `0x70012efaf0` | copies the source buffer at `+0x20` into a new array | I |
| `0x70012efc10` | destroys elements via `f_70013eb1ec` and frees the storage | I |
| `0x70012f002c` | tail-calls `f_70012efc10` with a null argument | I |
| `0x70012f0040` | copies `x1`'s key fields into `+0x38`/`+0x40`, clears `+0x44` bit 5 | I |
| `0x70012f0060` | rebuilds a container by copying `x1`'s element span into new storage | I |
| `0x70012f07a0` | looks up elements by a strcmp key, allocating when absent | I |
| `0x70012f0b30` | bulk-copies `x1`'s array into a freshly allocated block | I |
| `0x70012f0fa0` | scans the vector and returns the count minus `x1` | I |
| `0x70012f1558` | walks the container destroying entries via `f_70013eb1ec` | I |
| `0x70012f1920` | rebuilds the vector: allocates, copies elements, calls `f_70012f1ef0` | I |
| `0x70012f1ef0` | validates vector capacity as (end-start)/12, calls `f_70012f2090` | I |
| `0x70012f2090` | compares sizes then strcasecmp of names through `f_70013ecc10` | I |
| `0x70012f2200` | interpolates between the 16-byte records at `+0x10` using the `+0x28` weight | I |
| `0x70012f2250` | loads record `x1` from the array at `+0x10`, weighted by `+0x20` | I |
| `0x70012f2300` | same record lookup followed by a long neighbour loop | I |
| `0x70012f2cc0` | compares two records with strcmp, returning the ordering | I |
| `0x70012f2db0` | strcmp comparator over the names stored at `+0x0` | I |
| `0x70012f2ea0` | compares containers: element counts differ by 5, then compares entries | I |
| `0x70012f3070` | compares element keys via `f_70012f2db0` and strcmp | I |
| `0x70012f3150` | reallocates a vector of 12-byte elements using `MemAlign` | I |
| `0x70012f3428` | zeroes globals at `+0xc68`/`+0xf60` and stores 0.199f at `+0x3d0` | I |
| `0x70012f3560` | chains through globals clearing the flags at `+0x320`/`+0xa50`/`+0x1c8` | I |
| `0x70012f3604` | zeroes five global flags through pointers at `+0x320`..`+0xfb0` | I |
| `0x70012f3650` | reads the GPU state and tests the byte at `+0x328` | I |
| `0x70012f3740` | tears down render state when the byte at `+0x12b` is set | I |
| `0x70012f3938` | flush path submitting the GPU kick via `f_70005a1a90`/`f_70005a1700` | I |
| `0x70012f3ea8` | sets one flag to 1 and clears four globals, one to 8 | I |
| `0x70012f3f38` | packs three bytes and a float for the SPFX fade routine | C |
| `0x70012f4184` | tests the flag at `+0xfc8` then calls `f_70005e6b40` and `f_70013f1050` | I |
| `0x70012f4380` | clears byte `+0x12c` and releases the object behind `+0x264` | I |
| `0x70012f4418` | links list nodes and sets a global flag to 1 | I |
| `0x70012f44ac` | returns whether the byte at `+0x12b` is set | I |
| `0x70012f5820` | lazily allocates the object cached at `+0x50` from the `+0xd00` pool | I |
| `0x70012f5c30` | grows a vector with new[] and an overflow check through `f_7000011b30` | I |
| `0x70012f5ec0` | ensures the cache via `f_70012f5820` and returns the field at `+0x198` | I |
| `0x70012f5ee0` | decodes a texture block: allocates output, calls `f_70012fbc20`/`f_70012fcae4` | I |
| `0x70012f6710` | second codec path building output via `f_70012fc384`/`f_70012fcf68` | I |
| `0x70012f6ed0` | compresses a texture: dims check then `f_70012fbc20`/`f_70012fcae4` | I |
| `0x70012f7150` | reads the mip-size table at `+0xec` and kicks off the level copy | I |
| `0x70012f7290` | mip-level lookup at `+0xec` then calls `f_70012fc384`/`f_70012fcf68` | I |
| `0x70012f74c0` | converts a texture to BC1_UNORM_NO_ALPHA using `f_7000074c60` | C |
| `0x70012f81f0` | opens and parses a stream via `f_7000014430` and `f_70012f89b0` | I |
| `0x70012f8290` | unpacks a decoded image into the texture, then frees the buffer | I |
| `0x70012f89b0` | feeds a decoded stream through six helpers, returning status | I |
| `0x70012f8d90` | copies mip rows with memcpy and refreshes the decoder state | I |
| `0x70012f9bd0` | loads a .dds: allocates, copies rows, calls `f_70012fadb0`/`f_70012fb720` | I |
| `0x70012f9fd0` | vtable slot 0 destructor: calls `f_70012fa610` and frees the `+0x60` buffer | I |
| `0x70012fa0c8` | calls `f_70012f9fd0` then frees the object | I |
| `0x70012fa0f0` | increments counter at `+0x198`, builds string, memcpy | I |
| `0x70012fa610` | virtual dispatch via [obj`+0x18`]`+0x20` then tail `f_70012fa900` | I |
| `0x70012fa900` | frees buffer at `+0x0` and stores it at `+0x8` | I |
| `0x70012fa920` | rebuilds a `TEXTURE_COPY_TARGET` name string with new and memcpy | C |
| `0x70012fadb0` | copies a large vector with operator new[] and memcpy | I |
| `0x70012fb720` | copies width*height*4 bytes when strides match | I |
| `0x70012fba88` | appends elements to a vector, growing its buffer | I |
| `0x70012fbc40` | resolves BC1_UNORM_NO_ALPHA format and allocates object | C |
| `0x70012fc3a0` | same BC1_UNORM format resolution, tail `f_70012fcaf0` | C |
| `0x70012fcaf0` | reads handle at `+0x1e0` and its `LD16[+0x8]` | I |
| `0x70012fcf70` | same `+0x1e0` handle query, variant calling `f_7000087720` | I |
| `0x70012fd3f8` | releases `+0x1e0` sub-object flagged in `+0xe` bit 2 | I |
| `0x70012fd448` | clears fields `+0x4` through `+0x98` then tail `f_70012fd470` | I |
| `0x70012fd470` | destructor freeing `+0x18` and `+0x38`, clearing `+0x4` | I |
| `0x70012fd560` | computes 1 plus int(log2f(x)) | C |
| `0x70012fd580` | computes powf and builds texture via `f_70012fbc20` | C |
| `0x70012fd808` | zeroes `+0x0`..`+0x18`, stores `+0x28`, tail `f_70012fd820` | I |
| `0x70012fdaf0` | loads `+0xd00` and `+0xd38` fields, frees old storage | I |
| `0x70012fdd20` | lazily allocates object at `+0x70` via operator new | I |
| `0x70012fde88` | thread-local fallback at tpidr`+0x1760`, tail `f_70005a93ac` | I |
| `0x70012fdf14` | same thread-local fallback, calls `f_70005a8b04` and `f_70012a0418` | I |
| `0x70012fe270` | popcounts `+0x10` then calls `f_70012a0418` | I |

</details>
<details>
<summary><code>0x7001300000</code> – <code>0x700133ffff</code> · 417 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001300304` | tests (`LD8[+0x1c6]` & `0xfe`) == 4, tail `f_70012ffdb0` | I |
| `0x70013003b0` | hash-table insert with `__next_prime` rehash, sets state 3 | C |
| `0x7001300aa0` | destructor freeing `+0x130` and destroying container at `+0x128` | I |
| `0x7001300b7c` | JSON value compare then tail `f_7001207140` | C |
| `0x7001300d0c` | compares pointers at `+0x10` and rebuilds container | I |
| `0x700130143c` | registers Method_Broadcaster handlers `f_7001301620` through `f_7001301f60` | C |
| `0x7001302168` | allocates `0x10`-byte node holding base`+0x250` | I |
| `0x70013021a4` | switches on `LD32[+0x10]`, creates `0x150`-byte object | I |
| `0x7001302354` | allocates `0x50`-byte object and initialises list from `+0x40` | I |
| `0x7001302514` | unlinks list nodes comparing fields at `+0x20`, frees | I |
| `0x7001302658` | allocates `0x10`-byte node holding base`+0x2d0` | I |
| `0x70013026ac` | destroys two containers at `+0x10`, tail `f_70006104f0` | I |
| `0x7001302710` | allocates `0x30`-byte node copying list at `+0x20` | I |
| `0x70013027c0` | destroys two containers at `+0x10`, tail `f_70006071b0` | I |
| `0x7001302824` | allocates `0x30`-byte node copying list at `+0x20` | I |
| `0x70013028d4` | destroys two containers at `+0x10`, tail `f_7000607480` | I |
| `0x7001302938` | allocates `0x30`-byte node copying list at `+0x20` | I |
| `0x70013029e8` | destroys two containers at `+0x10`, tail `f_700061cd50` | I |
| `0x7001302a4c` | allocates `0x30`-byte node, copies string at `+0x8` | I |
| `0x7001303080` | grows a vector of formatted floats via operator new | I |
| `0x700130330c` | initialises `+0x18`..`+0x58` fields from `+0xd08` | I |
| `0x70013033b0` | rebuilds render data when byte `+0xb0` is set | I |
| `0x7001303784` | copies field `+0x38` into `+0x58` | I |
| `0x7001303790` | indexes table by `LD32[+0x60]` and memcpy's entry | I |
| `0x7001303c50` | allocates and fills a buffer from `+0xd00` | I |
| `0x7001303e80` | runs UI lighting-params callback once byte `+0xb0` is set | C |
| `0x700130461c` | builds render batch from `+0xd00`/`+0xd38` with three helpers | I |
| `0x70013047b8` | one-time guarded init of a static, calls `f_70013055d4` | C |
| `0x700130506c` | increments counter at `+0x8` then tail `f_7001305090` | I |
| `0x7001305090` | tears down batch, calls `f_70013033b0`, tail `f_70005c1610` | I |
| `0x70013055d4` | constructs `FluxClassBroker` object and registers it | C |
| `0x7001305660` | destructor freeing `+0x60` list and tree at `+0x78` | I |
| `0x7001305948` | recursively frees a tree node and its two children | I |
| `0x7001305998` | same recursive tree free, freeing payload at `+0x28` | I |
| `0x7001305dac` | recursive tree free calling `f_700000e16c` on `+0x28` | I |
| `0x7001305df4` | recursively frees tree nodes, tail free | I |
| `0x7001305e40` | allocates 8-aligned vector storage, calls `f_70013060a0` | I |
| `0x70013060a0` | allocates 8-aligned storage, calls `f_7001306300` | I |
| `0x7001306300` | rehashes hash map with `__next_prime`, rebuilds buckets | C |
| `0x7001306680` | same rehash, rebuilds through `f_70013060a0` | C |
| `0x7001306a00` | rehashes map using 64-bit hash constants, `f_7001306da0` | I |
| `0x7001306da0` | allocates map bucket array, tail `f_7001307000` | I |
| `0x7001307020` | rehash variant with 64-bit constant, calls `f_70013073c0` | I |
| `0x70013073c0` | allocates bucket array, tail `f_7001307620` | I |
| `0x7001307620` | hash lookup returning 0 when the bucket is empty | I |
| `0x7001307760` | inserts map node: key, value at `+0x18`, flag `+0x10` | I |
| `0x70013078c0` | looks up entry comparing `LD32[+0x20]`, frees on miss | I |
| `0x70013079b0` | hash lookup over bucket table, returns 0 on miss | I |
| `0x7001307af0` | inserts map node with key and value at `+0x18` | I |
| `0x7001307c50` | bucket scan comparing `+0x20` then tail `f_70005c1610` | I |
| `0x7001307fc0` | compares keys at `+0x10` and rebuilds JSON container | I |
| `0x700130843c` | compares two float4 values for equality | I |
| `0x700130860c` | copies `+0x128`..`+0x148` fields and ORs flags at `+0x574` | I |
| `0x7001308718` | copies `+0x508`..`+0x510` fields, ORs flags into `+0x574` | I |
| `0x7001308778` | sets exposure params at `+0x51c`/`+0x518` and flag `+0x574` | I |
| `0x70013088a4` | computes three scaled floats from `+0x130`..`+0x138` | I |
| `0x7001308918` | computes three scaled floats from `+0x110`..`+0x118` | I |
| `0x700130898c` | fills a matrix from `+0x4ec`/`+0x4f0` gated on `+0x51c` | I |
| `0x7001308a5c` | copies fields `+0x230`..`+0x288` into two outputs | I |
| `0x7001308ad0` | per-frame update calling six `f_7001308`* helpers | I |
| `0x7001309508` | advances float state `+0x140`..`+0x148`, sets `+0x140`=1 | I |
| `0x7001309620` | builds transform, sets state 3 at `+0x208` | I |
| `0x70013099a8` | computes view floats and stores `+0x370`=0, `+0x37c`=16 | I |
| `0x7001309bf0` | gated by sign bit of `+0x576`, calls `f_70013ecab8` | I |
| `0x700130a140` | copies struct into `+0x0`/`+0x8` and writes 128-bit blocks | I |
| `0x700130a81c` | computes from `+0x320`..`+0x328` and calls `f_700130a140` | I |
| `0x700130a9e4` | copies transform fields into `+0x4c4`..`+0x4e0` snapshot | I |
| `0x700130aa20` | clamps a value with fmin/fdiv, sets `+0x574` flag | I |
| `0x700130aab4` | toggles bit 0 of `+0x574`, updates `+0x510` | I |
| `0x700130ab30` | sets or clears bit 2 of `+0x574` from argument | I |
| `0x700130abb8` | transforms a 3-float point by `+0x15c`..`+0x17c` | I |
| `0x700130ac7c` | transforms point using `+0x15c`/`+0x16c`/`+0x17c`, subtracts | I |
| `0x700130ad60` | ray or sphere math with sqrtf over `+0x38c` fields | I |
| `0x700130b394` | virtual call through `+0x30` then compares result with 1 | I |
| `0x700130b450` | distance math with sqrtf over `+0x38c` fields | I |
| `0x700130b978` | SIMD vector operations over `+0x0`..`+0x20` blocks | I |
| `0x700130c69c` | clears `+0x4e8` and sets dirty bit `+0x574` | I |
| `0x700130c6b0` | clears `+0x4ec` and sets dirty bit `+0x574` | I |
| `0x700130c6c4` | returns 1 over sqrt, or 0.4 fallback | I |
| `0x700130c710` | divides a float by the 0.16 constant | I |
| `0x700130c728` | builds a quad from two float3 corners, kind 3 | I |
| `0x700130c7ac` | builds a quad with kind 0 from `+0x0` and `+0x14` | I |
| `0x700130c818` | builds a quad with kind 6, doubles a coordinate | I |
| `0x700130c8b0` | builds quad, gated on `x2` >= 1, kind 3 | I |
| `0x700130ca30` | reads 18-bit id at `+0x40` then tail `f_7001308ad0` | I |
| `0x700130cbe0` | forwards `+0x6e0` and `+0x7b8`/`+0x7c0` to handlers | I |
| `0x700130ce64` | destroys two containers at `+0x10`, tail `f_70006104f0` | I |
| `0x700130cec8` | allocates `0x30`-byte node, copies list, tail `f_70000001d0` | I |
| `0x700130d470` | writes interleaved vertex data and a zero byte | I |
| `0x700130d570` | same vertex-buffer conversion loop for `x4` elements | I |
| `0x700130d7bc` | reads pool fields `+0xcd0`/`+0x520` and writes a float | I |
| `0x700130d870` | dispatches material `0x114` or `0x117` to two callees | I |
| `0x700130d948` | same `0x114`/`0x117` material query via `f_70012c4980` | I |
| `0x700130d9f0` | material lookup `0x114`/`0x117` forwarded to `f_70019f03c0` | I |
| `0x700130daa0` | builds material params at `x2` using `GpuState` thread-local | I |
| `0x700130dc94` | rebuilds collision data from `+0xd08` via `f_700130de00` | I |
| `0x700130de00` | clears and frees container at `+0x0`, releasing children | I |
| `0x700130f480` | grows vector of 20-byte records via operator new | I |
| `0x700130f620` | grows 8-byte-element vector, tail `f_700130f74c` | I |
| `0x700130f74c` | zeroes return value then runs a large body | I |
| `0x700130fd60` | indexes table by `x3` and processes the entry | I |
| `0x700131116c` | initialises container `+0x0`..`+0x18` and byte `+0xb8` | I |
| `0x7001311250` | resets container at `+0x0`, calls `f_70016ec620` | I |
| `0x7001311420` | copies collision triangle vector with operator new | I |
| `0x7001311680` | allocates aligned string buffer, memmove, clears `+0x28`/`+0x80` | I |
| `0x70013134e4` | deallocates the resource recorded at `+0xd08` | C |
| `0x7001313660` | case-insensitive collision-shape name compare, frees entry | C |
| `0x7001313738` | builds debug string comparing body ids at `+0xd08` | I |
| `0x70013138b0` | resets vector storage with memset then `f_7001313b20` | I |
| `0x7001313b20` | copies vector from `x1`, allocating via operator new | I |
| `0x7001313c30` | allocates and memcpy's `x3` elements into a vector | I |
| `0x7001313d80` | grows 20-byte-record vector, freeing old storage | I |
| `0x7001313fb0` | allocates `0x10`-byte pair holder base`+0x588` | I |
| `0x7001314004` | converts a string, allocates aligned buffer, `f_7001314260` | I |
| `0x7001314260` | allocates aligned buffer for a vector, `f_70013143f8` | I |
| `0x7001314410` | parses a collision element list via `f_7001314670` | I |
| `0x7001314670` | builds a string with memmove and `f_7000537f88` | I |
| `0x7001314a94` | copies element fields and ORs the `0x800` flag | I |
| `0x7001314c40` | string copy handling short and long layout | I |
| `0x7001314d90` | allocates `0x10`-byte pair holder base`+0x5d0` | I |
| `0x7001314de4` | string conversion routine, tail `f_7001315730` | I |
| `0x7001315520` | case-insensitive string comparison using toupper | C |
| `0x7001315730` | case-insensitive compare of strings at `+0x18` | C |
| `0x7001315930` | case-insensitive compare over `std::string` layout | C |
| `0x7001315cc0` | compares strings with toupper, clears destination | C |
| `0x70013161d0` | case-insensitive compare variant, sets bit 0 of `x11` | C |
| `0x7001316610` | compares string arrays via `f_70013169a0` and `f_7001316bf0` | C |
| `0x70013169a0` | case-insensitive compare helper calling `f_7001315930` | C |
| `0x7001316bf0` | wrapper calling `f_70013169a0` for case-insensitive compare | C |
| `0x7001316f00` | compares strings of length two or more, writes terminator | C |
| `0x70013172b0` | dispatches to compare helpers when length reaches 25 | I |
| `0x7001317430` | compares strings with toupper for length `x2` | C |
| `0x70013175b0` | string compare writing a 16-bit terminator at `x23` | C |
| `0x70013177a0` | compares collision-triangle records in a long loop | I |
| `0x7001318450` | strcasecmp of record names at offset `+0x19` | C |
| `0x70013185a0` | strcasecmp comparing two record names at `+0x19` | C |
| `0x70013186e0` | compares arrays of five names with strcasecmp | C |
| `0x70013188f0` | clears a record then compares names via `f_70013185a0` | C |
| `0x7001318a48` | formats text with vsnprintf, stores length at `+0xc` | C |
| `0x7001318b08` | compares floats at `+0x8`/`+0xc` into a two-entry result | I |
| `0x7001318c04` | clips an interval against bounds, writes to `x1`/`x2` | I |
| `0x7001318cf0` | merges intervals using four `f_7001318`* helpers | I |
| `0x700131937c` | allocates `0x28`-byte interval node when `+0x8` is null | I |
| `0x70013193ec` | normalises interval bounds by magnitude, kind 1 | I |
| `0x7001319434` | checks pointers at `+0x10` and `+0x18` for null | I |
| `0x7001319550` | null-checks fields at `-0x10` and `+0x20` | I |
| `0x7001319670` | qsort then merges the sorted intervals | C |
| `0x7001319e8c` | recursively frees tree nodes at `+0x18` and `+0x20` | I |
| `0x7001319f30` | allocates `x1`-element array with operator new[] and memset | I |
| `0x700131a060` | frees an array when the count at `+0x10` allows | I |
| `0x700131a11c` | recursively frees tree nodes at `+0x18`/`+0x20` then frees | I |
| `0x700131a280` | compares two float4 vectors by size, returns difference | I |
| `0x700131a2cc` | indexes 12-byte records at `+0x30` and returns three floats | I |
| `0x700131a500` | destructor releasing buffers at `+0x98` through `+0x160` | I |
| `0x700131a598` | releases draw resources from `+0xa80` and `+0xc50` | I |
| `0x700131aa04` | allocates `x1` records of `0x34` bytes for stadium data | I |
| `0x700131ab20` | builds geometry using cosf and sinf | C |
| `0x700131b250` | downsamples the marching-cubes volume and submits render state | C |
| `0x700131bf84` | releases the buffer at `+0x10` when the `+0x8` flag is set | I |
| `0x700131c290` | constructs object, allocating `0x38` and `0x1c0` sub-objects | I |
| `0x700131c714` | destructor releasing sub-objects and freeing `+0x9d8` | I |
| `0x700131cac0` | allocates `0x20`-byte wrapper around `+0x228+0x10` | I |
| `0x700131cbf0` | gated on `x2` equal to 6 or 1, virtual call via `+0x58` | I |
| `0x700131cc70` | moves elements in the buffer at `+0x408` with memmove | I |
| `0x700131cd2c` | calls `f_7000d4cd4c` then frees the object | I |
| `0x700131ce20` | wires vtable at `+0x0`, initialises `+0xd0` and `+0x6e0` | I |
| `0x700131ce6c` | clears fields and destroys sub-objects at `+0x6e0` | I |
| `0x700131cebc` | calls `f_700131ce6c` then frees the object | I |
| `0x700131d284` | calls `f_7000d3ffb0` then frees the object | I |
| `0x700131d2a8` | stores pointers base`+0xa90+0x10` and base`+0xa90+0x720` | I |
| `0x700131d2e8` | sets two pointers then tail `f_7000e28e60` | I |
| `0x700131d314` | calls `f_700131d2e8` then frees the object | I |
| `0x700131d338` | adjusts this by -8, calls `f_700131d2e8`, frees | I |
| `0x700131d4b0` | allocates a `0x460`-byte object and constructs it | I |
| `0x700131d4dc` | allocates an 8-byte thunk storing base`+0x540` | I |
| `0x700131d504` | allocates an 8-byte thunk storing base`+0x5e0` | I |
| `0x700131d52c` | allocates an 8-byte thunk storing base`+0x818` | I |
| `0x700131d554` | allocates an 8-byte object and stores vtable`+0x870` at `+0x0` | I |
| `0x700131e05c` | returns 0 (constant, 8-byte body) | I |
| `0x700131e064` | clears `0x258` bytes at `+0x3a8+0x70` and zeroes `+0x2cc` | C |
| `0x700131e094` | zeroes `+0x3a8` struct fields and returns whether `+0x450` equals 5 | I |
| `0x700131e1dc` | vtable slot 9: releases member at `+0xf30` and frees subobjects | I |
| `0x700131e850` | constructs subobject at `+0x320` from base vtable at `+0x6b0` | I |
| `0x700131e904` | constructor: sets vtable pointers at `+0x0`/`+0x320` and calls `f_70018c34b4` | I |
| `0x700131e978` | destructor: calls `f_700131e904` then frees the object | I |
| `0x700131e99c` | adjusted-this destructor (this`-0x320`): calls `f_700131e904` then frees | I |
| `0x700131ea30` | vtable slot 8: rebuilds array at `+0x3a0` sized by `+0x39c` | I |
| `0x700131f348` | sets state `+0x450` to 0 and tail-calls `f_70018c4830`(`0x18ee`) | I |
| `0x700131f358` | sets state `+0x450` to 1 and tail-calls `f_70018c4830`(`0x15ce0`) | I |
| `0x700131f36c` | sets state `+0x450` to 2 and tail-calls `f_70018c4830`(`0x15ce6`) | I |
| `0x700131f380` | sets state `+0x450` to 3 and tail-calls `f_70018c4830`(`0x17f14`) | I |
| `0x700131f394` | sets state `+0x450` to 4 and tail-calls `f_70018c4830`(`0x17f15`) | I |
| `0x700131f3a8` | sets state `+0x450` to 5 and tail-calls `f_70018c4830`(`0x199d0`) | I |
| `0x700131f3bc` | resets or increments counter `+0x454` for ids `0x242` and `0x11c` | I |
| `0x700131f3e4` | constructor linking two nodes back via `+0x78` and clearing `+0x34` | I |
| `0x700131f41c` | fills a node record (`+0x16`/`+0x36`/`+0x38`) then tail-calls `f_7000df0950` | I |
| `0x700131f530` | guards count >= 1 and forwards the stack argument to `f_700131f7dc` | I |
| `0x700131f7dc` | vtable slot 6: switches on id`-0x17` and calls `f_7001323654` | I |
| `0x700131faf8` | vtable slot 2: allocates 8-byte facade bound to vtable`+0x440` | I |
| `0x700131fdac` | destructor: calls `f_7000d3209c` then frees the object | I |
| `0x7001320340` | vtable slot 3: allocates `0xaa0` bytes then calls two initialisers | I |
| `0x70013204d4` | destructor: calls `f_7000d71aa0` then frees the object | I |
| `0x7001320500` | adjusted-this destructor (this`-0x10`): calls `f_7000d71aa0` then frees | I |
| `0x7001320530` | adjusted-this destructor (this`-0x18`): calls `f_7000d71aa0` then frees | I |
| `0x7001320560` | adjusted-this destructor (this`-0x20`): calls `f_7000d71aa0` then frees | I |
| `0x7001320588` | destructor: calls `f_7000d6b658` then frees the object | I |
| `0x70013205c0` | lazily creates the object at `+0xba8` when null via operator new | I |
| `0x7001320698` | releases object at `+0xba8` and cancels its handles via `f_70005e69d0` | I |
| `0x7001320750` | dispatches on ids `0x47`/`0x6e`/`0x12b` and sets flag `+0x21` | I |
| `0x70013208e8` | concatenates the name at `+0x568` into a path buffer | C |
| `0x70013209b0` | refreshes the HUD: calls `f_700132418c` and `f_7001324890` then `f_70018450e8` | I |
| `0x7001320a84` | resets the `0x20`-byte list header at `+0x258` | I |
| `0x7001320ab0` | adds a unique value to the `+0xba8` list then rebuilds it | I |
| `0x7001320b30` | writes the `+0xbb0` pointer through an optional out-param | I |
| `0x7001320b60` | initialises manager fields `+0x238`..`+0x270` and a large trailing block | I |
| `0x7001322020` | releases three resource ids `0x3f`, `0x47`, `0x1ab` via `f_70005e69d0` | I |
| `0x7001322100` | batter entry update switching on `+0x574` and calling `f_700149c950` | I |
| `0x70013223c0` | stores owner at `+0x568` then refreshes entries via `f_700066c9d0` | I |
| `0x700132296c` | queries the manager at `+0x270` then calls `f_70014ba878`(7) | I |
| `0x7001322ab4` | tests flag `+0x5c0` and forwards to `f_70008f2200` | I |
| `0x7001322ad8` | resolves the transform object at `+0x128` and updates it via `f_70018450e8` | I |
| `0x7001322be0` | pitch handler: compares mode `+0x5c8` and counters `+0x590`/`+0x580` | I |
| `0x7001322dc0` | allocates a `0x200`-byte block via `f_70005e8834` then calls `f_70005e6b40` | I |
| `0x7001322e40` | refreshes via `f_7001328ee4` and returns 0 | I |
| `0x7001322e58` | slices entry at `+0x568` by index `+0x578` and calls `f_70014bac20` | I |
| `0x7001322ed0` | posts the round result using count `+0x5a4` and `f_7001824e94` | I |
| `0x7001322fb0` | tests the sub-object at `+0x728` and two float conditions | I |
| `0x7001323058` | clamps index against `+0x5a4` and returns `LD16[entry+0x130]` | I |
| `0x700132307c` | clamps index against `+0x5a4` and returns this+index*`0x80` | I |
| `0x70013230a0` | validates `+0x5a4` >= 1 then scans the list at `+0xa8` | I |
| `0x70013230f4` | returns false only when float `+0x588` <= 0 and `+0x580` is non-zero | I |
| `0x700132310c` | returns (`+0x574` > 0) AND `f_7001328ee4`() | I |
| `0x7001323140` | computes round status from `+0x574` and builds the status text | I |
| `0x70013233a8` | handles modes 4..6 and rebuilds the HUD from entry `+0x568` | I |
| `0x7001323614` | tests whether `+0x574` equals `+0x5a0`-1 with the manager live | I |
| `0x7001323654` | returns the `+0x400` array element for `x1` clamped by `+0x5a0` | I |
| `0x7001323680` | returns `+0x4d8` + `0x30`*(`x1`, or `+0x578` when `x1`<3) | I |
| `0x70013236a0` | steps the round: increments `+0x570` and calls three updaters | I |
| `0x7001323730` | per-round update gated on `+0x5be`, drives manager `f_70008f20f4` | I |
| `0x7001323a9c` | round update: loads `+0x574`/`+0x578` and calls `f_7001322100`/`f_70013223c0` | I |
| `0x7001323ce0` | clears entry `+0x10` then calls `f_7001322100` and `f_7001325620` | I |
| `0x7001323f70` | starts a round: sets `+0x5bf` and `+0x570` to 1 and zeroes `+0x580` | I |
| `0x7001324128` | appends a `0x7e` entry at index `+0x574` while below `+0x5a0` | I |
| `0x700132418c` | returns `LD64[+0x400 + 0x48*+0x574]` when the manager is live | I |
| `0x70013241f0` | adds an entry with three pointers through `f_7001325620` | I |
| `0x70013244e8` | builds the pitch record then tail-calls `f_7001322be0` | I |
| `0x70013247f0` | clears array entries while `+0x574` < `+0x5a0` and `+0x5a4` >= 1 | I |
| `0x7001324890` | resolves an index via `f_7001328f00` and compares `+0x5a0`/`+0x574` | I |
| `0x7001324938` | returns the pointer field of element `0x48`*idx+`x1`*8 at `+0x400` | I |
| `0x7001324984` | tests `+0x580`==1, byte `+0x59c` and `+0x590` against `+0x5ac`-1 | I |
| `0x70013249b8` | returns false only when `+0x594` and `+0x595` are both non-zero | I |
| `0x70013249d0` | checks flags `+0x594`/`+0x595`/`+0x59c` then compares two 64-bit values | I |
| `0x7001324a58` | returns whether `+0x574` equals `+0x57c` when the manager is live | I |
| `0x7001324a90` | returns whether `+0x574` equals 1 or `+0x5a0`-2 | I |
| `0x7001324ad0` | reads entry field `+0x2c` and calls `f_70013271e0` for the round | I |
| `0x7001324c10` | per-frame update gated on `+0x5b8`/`+0x5bf`, calls `f_7001323730` | I |
| `0x7001325264` | large dispatcher building UI batches via `f_7001329b78` and `f_700131f530` | I |
| `0x70013267b0` | merges entry lists through `f_7001327000` and compares values | I |
| `0x7001326a20` | compares two objects' `+0x30` fields after `f_7001328ee4` | I |
| `0x7001326ce0` | computes element count (`x1`-`x0`)/8 then merges via `f_70013267b0` | I |
| `0x7001327000` | merges one entry using `f_7001326a20` on the two pointer fields | I |
| `0x7001328370` | merges entry lists through `f_7001328bc0` and compares values | I |
| `0x70013285e0` | compares two objects' `+0x30` fields after `f_7001328ee4` | I |
| `0x70013288a0` | computes element count (`x1`-`x0`)/8 then merges via `f_7001328370` | I |
| `0x7001328bc0` | merges one entry using `f_70013285e0` on the two pointer fields | I |
| `0x7001328d94` | links the object into globals at `+0xf20` and `+0x1e40` | I |
| `0x7001328dbc` | allocates three UI elements `0x122`, `0x13e` and `0x12c` | I |
| `0x7001328e1c` | releases UI elements `0x122`, `0x13e` and `0x12c` | I |
| `0x7001328e6c` | checks the manager plus two subsystem predicates | I |
| `0x7001328ee4` | returns whether the global manager `f_70008e41d0`() is non-null | I |
| `0x7001328f00` | returns manager field `+0x694` or 0 | I |
| `0x7001328f20` | forwards `x1` to `f_70008f22b8`, returns 0xa when absent | I |
| `0x7001328f5c` | calls the manager method `f_70008f20e0` when the manager exists | I |
| `0x7001328f80` | reads count `+0x574` and updates via `f_70008f21dc`/`f_70008f21ec` | I |
| `0x7001329130` | runs the `+0x230` sequence via `f_700166180c`/`f_70016617c0`/`f_7001657330` | I |
| `0x70013292d0` | releases the object at `+0x408` and clears the manager flag | I |
| `0x7001329310` | walks 16-byte records at `+0x38` indexed by `+0x57c` and emits via `f_7000df0950` | I |
| `0x7001329b78` | submits a geometry batch through `f_7000df0e34` after `f_7000df0aa0` | I |
| `0x7001329d34` | clears pointers at `+0x238` and `+0x478` | I |
| `0x7001329d50` | calls `f_70004b8f34` on the object at `+0x2a0` when present | I |
| `0x700132a3a0` | vtable slot 2: emits colour-marked text and UI geometry | C |
| `0x700132ac98` | destructor: calls `f_700048a4fc` then frees the object | I |
| `0x700132add0` | pushes value 2 onto the stack whose top is `+0x1c` | I |
| `0x700132adf4` | pushes value 0 at the `+0x1c` stack index and returns 0 | I |
| `0x700132ae10` | round handler gated on object `+0x8`, builds HUD via `f_7001323140` | I |
| `0x700132b044` | event handler using sub-object `+0x8`, calls `f_700132e250` | I |
| `0x700132b16c` | event handler reading manager `+0xbb0` and entry `+0x18` | I |
| `0x700132b800` | destructor: calls `f_7000dc8610` then frees the object | I |
| `0x700132b864` | constructor: sets vtable from `+0xb38` and registers itself at `+0x898` | I |
| `0x700132b8a0` | constructor: sets vtable, clears `+0x250` pointer, tail `f_7000db7174` | I |
| `0x700132b8c0` | destructor: calls `f_700132b8a0` then frees the object | I |
| `0x700132baf0` | vtable slot 11: zeroes this`+0x8`..`+0x48` and allocates `0x740` bytes | I |
| `0x700132c83c` | builds the `CROSS`\Movies\`%s`.%s path from a name | C |
| `0x700132c93c` | checks a handle via `f_700088e520` then two follow-up helpers | I |
| `0x700132cadc` | updates flag `+0x24` and notifies `f_7000899ae4`/`f_700089c720` | I |
| `0x700132cb8c` | destructor: calls `f_7000dc8610` then frees the object | I |
| `0x700132cbd0` | adjusted-this destructor (this-8): calls `f_7000dc8610` then frees | I |
| `0x700132cc50` | constructor: sets vtable, clears `+0xb4`, registers itself in a global | I |
| `0x700132cc90` | constructor: sets vtable, clears `+0x248` pointer, tail `f_7000db7268` | I |
| `0x700132ccb0` | destructor: calls `f_700132cc90` then frees the object | I |
| `0x700132ccd4` | vtable slot 2: resets `+0x98`..`+0xb0` and allocates via operator new | I |
| `0x700132d270` | reads the `+0x94` pair and dispatches `f_700132daa8`/`f_700132de64` | I |
| `0x700132d538` | derby update using the entry at `+0x568` and several jobs | I |
| `0x700132d978` | stores the `+0x98` id, plays its sound via `f_7000d931e0`, refreshes | I |
| `0x700132d9c8` | restores the pending id from `+0x9c` to `+0x98` and plays it | I |
| `0x700132da88` | clears the `+0x34`..`+0x43` flag block and writes byte at this+`x1+0x34` | I |
| `0x700132e250` | large derby record builder using manager `+0xbb0` and `f_700132418c` | I |
| `0x700132fa00` | sorts entries with qsort after fetching them via `f_7001324938` | C |
| `0x700132fd64` | forwards the sub-object at `+0x8` with length `0xff` to `f_700089dba8` | I |
| `0x700132fd70` | forwards the sub-object at `+0x8` to `f_700089d900` | I |
| `0x700132fd78` | comparator: compares `+0x30` then floats at `+0x70` of two objects | I |
| `0x7001330350` | matches an id against `+0x8a8+0x11c` then tail-calls `f_7000df0dd4` | I |
| `0x7001330390` | destructor: calls `f_7000dc8610` then frees the object | I |
| `0x7001330400` | destructor: calls `f_7000dc8610` then frees the object | I |
| `0x7001330530` | starts the sub-object at `+0x8` when flag `+0x10` is 0 | I |
| `0x70013307b8` | destructor: calls `f_7000dc8610` then frees the object | I |
| `0x7001330edc` | calls `f_700132e250` for the `+0x248` object then checks `+0x595` | I |
| `0x7001331004` | returns the XOR of `f_7001328ee4` with two predicate calls | I |
| `0x700133103c` | reads manager `+0xbb0` and calls `f_700132310c` then `f_7001323680` | I |
| `0x7001331094` | reads `+0x124` of the object at `+0x728` and combines with `f_7001322fb0` | I |
| `0x700133119c` | maps the `+0x598` dword to 0, 1 or 2 | I |
| `0x70013311c0` | returns the AND of `f_7001322fb0` and the `+0x728` test | I |
| `0x7001331208` | forwards the manager at `+0xbb0` to `f_70013249d0` | I |
| `0x700133122c` | forwards the manager at `+0xbb0` to `f_70013249b8` | I |
| `0x7001331250` | forwards the manager at `+0xbb0` to `f_700132310c` | I |
| `0x7001331288` | returns 0 when `+0x580`-1 is below 2, else 1 | I |
| `0x70013312bc` | returns 0 (constant, 8-byte body) | I |
| `0x70013312c4` | calls `f_70013314e8` then returns 0 | I |
| `0x7001331710` | starts the `+0x8` sub-object when `+0x20` is 0, emits via `f_7000df0f50` | I |
| `0x70013320d8` | destructor: calls `f_7000dc8610` then frees the object | I |
| `0x700133213c` | vtable slot 2: resets `+0x3c` and allocates state via operator new | I |
| `0x70013327d4` | clears byte `+0x2a2` and calls `f_700133fcc0`(0,`0xff`,1) | I |
| `0x7001332834` | starts the 1ST `ROUND` label when flag `+0x30` is 0 | C |
| `0x7001332e84` | starts the sub-object when `+0x34` is 0 and sets it to 1 | I |
| `0x7001332f24` | when `+0x34` equals 2 calls `f_70008a18ac` on `+0x10` | I |
| `0x7001332fac` | starts the sub-object at `+0x18` when flag `+0x38` is 0 | I |
| `0x7001333078` | when `+0x18` is set and `+0x38` equals 2 calls `f_70008a18ac` | I |
| `0x7001333588` | UI builder resetting `+0x410`/`+0x19` and emitting via `f_7000df0e34` | I |
| `0x7001333d50` | destructor: calls `f_7000dc8610` then frees the object | I |
| `0x7001334160` | returns whether the dword at global`+0xe00` equals 3 | I |
| `0x7001334178` | parses an int with atoi and loads the `CROSS`\Movies path | C |
| `0x7001334244` | checks a handle, then calls `f_70008936a0` and `f_7000892620` | I |
| `0x7001334374` | returns 0 (constant, 8-byte body) | I |
| `0x700133437c` | returns 0 (constant, 8-byte body) | I |
| `0x7001334384` | starts the sub-object at `+0x44` with command 3 | I |
| `0x7001334438` | destructor: calls `f_7000dc8610` then frees the object | I |
| `0x700133447c` | adjusted-this destructor (this-8): calls `f_7000dc8610` then frees | I |
| `0x7001334608` | activates the `+0x8` sub-object and refreshes via `f_700132e250` | I |
| `0x70013349b4` | destructor: calls `f_7000dc8610` then frees the object | I |
| `0x7001334a30` | constructor: sets vtable from base `+0x228` | I |
| `0x7001334a60` | constructor: installs vtable then calls four member initialisers | I |
| `0x7001334de0` | vtable slot 9: copies entries with memcpy and calls two helpers | C |
| `0x70013350f8` | vtable slot 7: copies strings and buffers with strcpy/memcpy/memset | C |
| `0x7001335264` | constructor of the `+0x4620` sub-object, zeroes `+0x4628` | I |
| `0x70013352f8` | constructor: sets vtable, initialises `+0x40f0` and sets `+0x4638`=2 | I |
| `0x70013358f8` | sets byte `+0x69` to 1 and state `+0x4638` to 4 | I |
| `0x7001335910` | update at `+0x4634`: calls `f_7000dcfcd4` and a vtable`+0x30` method | I |
| `0x7001335adc` | reads opcode `x1` and drives `f_7000dcfcd4` plus five helpers | I |
| `0x7001335e24` | dispatches opcodes `0x13`..`0x16` and `0x20` to two handlers | I |
| `0x7001335e58` | rebuilds the `+0x4638` state via `f_7000dcfcd4` and three draw calls | I |
| `0x7001335fa8` | advances state `+0x4634` to 2 and sets its flag byte `+0x8` | I |
| `0x7001335fdc` | state machine on `+0x4634` calling `f_70016703f0` and `f_7000dcfcd4` | I |
| `0x700133643c` | resets the `+0x4634` sub-state and increments counter `+0xc` | I |
| `0x7001336554` | builds a `0x1d` sprite command and calls `f_700133724c` | I |
| `0x70013365c0` | on flag byte `+0x1` submits a `0x14` command via `f_70003d83f8` | I |
| `0x7001336994` | handles input ids `0x47`/`0x4c` and submits a `0x16` command | I |
| `0x7001336bac` | increments counter `+0x10` and queries `f_7000dcef8c` | I |
| `0x7001336e28` | on opcode `0x93` calls `f_70013576dc` on the `+0x18` payload | I |
| `0x7001336f0c` | handles opcodes `0x8a`/`0x8b`, sets byte `+0x1` and clears `+0xa` | I |
| `0x7001336f50` | maps opcode `0x132`/`0x135` to a flag then calls `f_7000dce8f4` | I |
| `0x700133724c` | if byte `+0x4620` is set, tears down the `+0x3908` sub-object | I |
| `0x700133730c` | clears `+0x45b0`/`+0x4630` and rebuilds the `+0x40f0` list | I |
| `0x70013373c0` | resets state `+0x4634` and rebuilds sub-objects via `f_700133724c` | I |
| `0x7001338e74` | constructor: initialises `+0x548`/`+0x558` with the (none) default | C |
| `0x7001338ed4` | constructor: sets vtable and initialises the `+0x558` member | I |
| `0x7001338fc8` | reloads save data via `ReloadSaveData` and PA_SAVE.BIN | C |
| `0x70013391a0` | SKAT parameter setup switching on type `+0x8`, warns if unset | C |
| `0x70013392c4` | saves registers, calls `f_70003dfc0c` on `x1`+8, dispatches via `+0x30` | I |
| `0x70013393b8` | calls `f_70003d3e5c` on field `+0x560` then resets child objects | I |
| `0x70013394a8` | once-guard on byte `+0x592`, then calls `f_70003ee6c8` and `f_7001328ee4` | I |
| `0x7001339540` | clears dword `+0x59c` and tail-calls `f_70003ee694` | I |
| `0x7001339550` | updates overlay state at `+0x59c`, clears `+0x595`, calls `f_70018c1360` | I |
| `0x7001339970` | once-guard on byte `+0x593` then calls `f_7000dcfcd4` and `f_7000dd9910` | I |
| `0x7001339a60` | tests byte `+0x590`, runs long update, clears it, calls `f_7000dd9728` | I |
| `0x700133a228` | tests byte `+0x5bc` through `+0xbb0` then calls `f_7000dcfcd4` and `f_7000dd9728` | I |
| `0x700133a470` | builds stack args then calls `f_70018450e8` and `f_7000dd4404` | I |
| `0x700133a898` | fetches object via `f_7000dcfcd4`, dispatches `+0x30`, branches on sign | I |
| `0x700133aa0c` | formats stack args, converts via `f_700181c83c`, tail-calls `f_70018a4748` at `+0xa79` | I |
| `0x700133ac44` | destructor: calls `f_70003d4138` then frees via `f_70005b19d0` | I |
| `0x700133ac68` | calls `f_70003d08b8`, stores result at +0, clears byte +8 | I |
| `0x700133acfc` | loads [`+0x0`], calls `f_70003d0924`, tail-calls `f_70005e6830`(`0x1c`) | I |
| `0x700133ad38` | if flag `+0xe` set, posts message `0x11e` then another with `x3`=3 | I |
| `0x700133add4` | sets blend to 1.0f via `f_70003d22b0`, clears +8, resumes `f_70003d0d4c` | I |
| `0x700133ae08` | stores 4 at [obj+8] and posts message `0x112` | I |
| `0x700133ae48` | forwards object at [`+0x0`] and int argument to `f_70003d2734` | I |
| `0x700133ae58` | switches on field +8, builds message `0x10e` via `f_70005e6b40` | I |
| `0x700133b03c` | sets byte +8, calls `f_70003d25c8`, then `f_70003d6ca0` if bit 0 | I |
| `0x700133b0d0` | stops sound `0x1c` via `f_70005e69d0` then starts sound `0x112` | I |
| `0x700133b1c0` | if byte `+0xe` set, tail-calls `f_70003d2ca4` | I |
| `0x700133b1d4` | calls `f_7000dcfce4` and stores sub-object at `+0x438` in this | I |
| `0x700133b56c` | switches on event ids `0x127-0x13d` then tail-calls `f_70005e69d0`(`0x262`) | I |
| `0x700133b7a4` | destructor: calls `f_7000d54c68` then frees the object | I |
| `0x700133b7c8` | constructs child at +8, allocates `0x10` bytes, posts `f_70005e6830` | I |
| `0x700133b9d0` | dispatches on event ids `0x11a`/`0x16c`/`0x135` then tail-calls `f_7000d74150` | I |
| `0x700133c224` | destructor: installs vtables from `+0x240`, calls `f_7000d74150`, frees | I |
| `0x700133c6b8` | resets fields `+0x18`..`+0x30` for event ids `0x242`/`0x11e` | I |
| `0x700133cec8` | reads `+0x18`, calls `f_7000e23cec`, then virtual `+0xb8` dispatch | I |
| `0x700133d0b8` | large builder: clears `+0x28` and loops to `0xc00`, tail `f_7001c1fb40` | I |
| `0x700133e0ec` | reads `+0x18`, calls `f_7000d6b8bc` on [`+0xb30`], updates state | I |
| `0x700133e40c` | virtual call at vtable`+0x148` then `f_700165b6d8` and `f_700133e580` | I |
| `0x700133e580` | queries `f_70008e41d0`, takes [`+0xc60`], calls `f_7001323654` | I |
| `0x700133efe4` | calls `f_70013403f0` twice then `f_7000d20cdc` and frees temp objects | I |
| `0x700133fcc0` | bounds-checks byte `x1` below 8, forwards to `f_7001340d98` | I |
| `0x700133fd90` | bounds-checks index `x0` below 8, calls `f_7001340ddc` on [`+0x7d8`] | I |
| `0x700133fe20` | bounds-checks index below 8, tests byte at entry+len+3 | I |
| `0x700133fec0` | selects 4 or byte [`+0x7d0`] by flag bit, calls `f_7001341060` | I |
| `0x700133ff80` | maps flag bit to 4 or byte [`+0x7d0`] then calls `f_7001341060` | I |

</details>
<details>
<summary><code>0x7001340000</code> – <code>0x700137ffff</code> · 715 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001340040` | compares record byte `+0xf33` with 1, initialises via `f_7001342ac4` | I |
| `0x70013400e0` | if record byte `+0xf33` below 1, sets up via `f_7001342ac4` | I |
| `0x7001340160` | compares argument byte to record `+0xf33` and table [`+0x7d8`] | I |
| `0x7001340250` | compares byte argument against entry byte from table [`+0x7d8`] | I |
| `0x70013402e0` | reads [`+0x678`], calls `f_7001340e18` then posts `f_70005e6b40` | I |
| `0x70013403d0` | indexes `0x790`-byte records at [`+0x7d8`], tail-calls `f_7001340e68` | I |
| `0x7001340410` | looks up record field `+0x510` then tail-calls `f_7001344274` | I |
| `0x7001340470` | checks flag bit and `+0xd68`, calls `f_7001341060` over tables `+0x7d0`/`+0x7d8` | I |
| `0x7001340640` | bounds-checks `x0` at most 7, recurses `f_7001340640` with `x1`=8 | I |
| `0x70013407e8` | installs vtable from `+0xc8` and zeroes fields +8/`+0x10` | I |
| `0x7001340800` | vtable slot 0: installs vtable `+0xc8`, walks list at +8 | I |
| `0x700134086c` | deleting destructor: calls `f_7001340800` then frees | I |
| `0x7001340890` | returns whether global at `+0xea0` is set, storing it at *`x0` | I |
| `0x70013408c0` | walks list at +8 with `x1`, clears count at *`x2` | I |
| `0x7001340950` | iterates list at +8 calling virtual slot `+0x30` | I |
| `0x70013409a0` | walks list at +8 to its tail then stores `x1` at `+0x18` | I |
| `0x7001340bb0` | initialises `0x4b8`-byte record: header `0xf00`, memset, clears `+0x510` | I |
| `0x7001340c94` | zeroes blocks of `0x194` and `0x308` bytes with memset | I |
| `0x7001340d6c` | calls `f_7001340950` on [`+0xd60`] then virtual `+0x40` | I |
| `0x7001340d98` | writes byte at +3+`x1`, updates counts `+0xc` and flags `+0x14` | I |
| `0x7001340ddc` | copies presence byte +5+`x1` to +3+`x1` and refreshes counts | I |
| `0x7001340e18` | if byte +2 set, initialises panel fields `+0x4c4`..`+0x4d8` | I |
| `0x7001340e68` | clears fields `+0x4c8`..`+0x4d8` and sets byte `+0x4c4` | I |
| `0x7001340e80` | invokes callback at [`+0x798`] then callback at `+0x10` | I |
| `0x7001340efc` | invokes callback at [`+0x7a0`] then callback at `+0x10` | I |
| `0x7001340f78` | stores argument byte at +2 then zeroes `0x194` bytes at `+0xc` | I |
| `0x7001341070` | scales integer `x2` by float 0.0332, clamps, returns result | I |
| `0x70013410e0` | clamps `x1` to 63, big switch on `x3`, calls `f_70013f1050` | I |
| `0x70013417d0` | counts shifted bits of `x1` selected by mask `0x160000` | I |
| `0x7001341800` | allocates record array, constructs via `f_7001340bb0`, dispatches `+0x40` | I |
| `0x7001341984` | finds or inserts key `x0` in table at [`+0xf28`]`+0xea8` | I |
| `0x7001341a34` | removes key `x0` from 4-slot table at `+0xea8`, zeroing entries | I |
| `0x7001341acc` | finds or inserts key `x0` in table at [`+0xf28`]`+0xee8` | I |
| `0x7001341b7c` | removes key `x0` from table `+0xee8` then tail-calls `f_7001341c20` | I |
| `0x7001341c20` | copies record from `x6` and calls four field-copy helpers | I |
| `0x7001341f74` | copies two bytes from `x1` to +7 and a byte string | I |
| `0x7001342070` | copies 4 bytes to `+0x528` and extracts two flag bits | I |
| `0x7001342140` | loops `0x40` records at `+0x748` calling `f_70013410e0` and `f_7001342620` | I |
| `0x700134223c` | computes rotation angles with atan2f over vector inputs | I |
| `0x7001342620` | builds quaternion from three floats with acosf, sinf, cosf | I |
| `0x70013427b0` | if `+0x554` equals 1, blends rotation via `f_70013f020c` and `f_70013f1050` | I |
| `0x7001342ac4` | stores args at `+0x1a4`..`+0x1b8` and a constant at `+0xf34` | I |
| `0x7001342b58` | zeroes struct fields and stores byte 7 at `+0x28` | I |
| `0x7001342b70` | constructs object then calls `nn::account::Initialize`, `TryOpenPreselectedUser`, `GetUserId` | C |
| `0x7001342f84` | deleting destructor: calls `f_7001342d50` then frees | I |
| `0x7001342fa8` | singleton: operator new, construct via `f_7001342b70`, store at `+0xea0` | I |
| `0x7001342ff0` | calls `f_7001341984` then tail-calls `f_7001341acc` with [`+0x7b8`] | I |
| `0x7001343028` | compares key `+0x20` and rewrites counter at [`+0x7c0`] | I |
| `0x7001343190` | scans bytes of string at `+0x18` comparing with counter | I |
| `0x70013432f4` | copies `0x20` bytes from `+0x30` and returns flag from `+0x48` | I |
| `0x700134331c` | polls `nn::oe::GetCurrentFocusState` and dispatches dashboard-enter work | C |
| `0x70013435a8` | zero-initialises fields +0 through `+0x84` of a struct | I |
| `0x70013435c4` | unlinks child at `+0x10` and frees it | I |
| `0x70013435e0` | enumerates `nn::hid` vibration devices and builds handle list | C |
| `0x7001343c60` | polls `nn::hid::GetSupportedNpadStyleSet` and maps pad state to input | C |
| `0x7001343fd0` | checks [`+0x840`] then sends `nn::hid::SendVibrationValue` | C |
| `0x70013441dc` | memcpy into vibration struct then `f_70005e8834` and `f_70005e6b40` | I |
| `0x7001344274` | builds `nn::hid::ControllerSupportArg` and calls `nn::hid::ShowControllerSupport` | C |
| `0x7001344390` | initialises npad and sets supported style set `0x1f` or 7 | C |
| `0x70013445a0` | vtable slot 0: installs vtable `+0x808`, frees `+0x20` buffer | I |
| `0x7001344610` | deleting destructor: calls `f_70013445a0` then frees | I |
| `0x700134483c` | queries `nn::hid::GetNpadState` and returns id 1 | C |
| `0x7001344a34` | returns bit 0 of `nn::hid::GetNpadStyleSet` | C |
| `0x7001344a50` | queries `nn::hid::GetNpadState` and returns 4 | C |
| `0x7001344c48` | returns bit 2 of `nn::hid::GetNpadStyleSet` | C |
| `0x7001344c64` | queries `nn::hid::GetNpadState` and maps to button 8 or `0x19` | C |
| `0x7001344df0` | returns bit 3 of `nn::hid::GetNpadStyleSet` | C |
| `0x7001344e0c` | queries `nn::hid::GetNpadState` and maps to button `0x10` or `0x19` | C |
| `0x7001344f98` | returns bit 4 of `nn::hid::GetNpadStyleSet` | C |
| `0x7001344fb4` | queries `nn::hid::GetNpadState` and returns 2 | C |
| `0x70013451ac` | returns bit 1 of `nn::hid::GetNpadStyleSet` | C |
| `0x70013451e4` | constructs object via `f_700134521c` and installs vtable from `+0x2d0` | I |
| `0x700134521c` | installs vtable from `+0x330` and zeroes fields +8..`+0x18` | I |
| `0x7001345248` | allocates `0x60`-byte touch object and calls `nn::hid::InitializeTouchScreen` | C |
| `0x70013452d8` | deleting destructor: calls `f_7001345294` then frees | I |
| `0x7001345310` | reads hid::`GetTouchScreenStates` and stores touch points | C |
| `0x700134546c` | constructs `0x308`-byte object and registers it via `f_7001346bcc` | I |
| `0x70013454f8` | installs two vtables from `+0x838` and unregisters via `f_7001346c00` | I |
| `0x700134554c` | deleting destructor: calls `f_70013454f8` then frees | I |
| `0x7001345570` | deleting destructor for embedded sub-object at -8, then frees | I |
| `0x7001345620` | touch handler: atan2f geometry and logging via `f_7001345e08` | I |
| `0x7001345f0c` | copies 13-character name with strncpy and terminates at `+0x1c` | I |
| `0x7001345f3c` | constructs save-slot struct: type 0xb and three sub-objects | I |
| `0x7001345ffc` | returns bit `x0` of constant `0x29` with bounds test below 6 | I |
| `0x7001346014` | looks up string offset in 11-entry table at `+0xb4`, base `+0xc29` | I |
| `0x700134603c` | constructs save-slot with vtable from `+0x840` and marks byte `+0x258` | I |
| `0x700134607c` | bounds-checks index below count `+0x20`, reads pointer at `+0x28`+32*i | I |
| `0x70013460a0` | validates source record type below 3 then copies callback entry | I |
| `0x7001346190` | creates thread objects via `nn::os::GetCurrentThread` and installs handler | C |
| `0x7001346280` | thread shutdown: signals, usleep, destroys mutex, frees object | C |
| `0x7001346390` | drains queue at `+0x20` calling virtual slot `+0x60` | I |
| `0x700134649c` | forwards to virtual `+0x20` on queue object at `+0x20` | I |
| `0x7001346528` | calls virtual `+0x20` on queued object at `+0x20` | I |
| `0x700134658c` | forwards four arguments to virtual slot 0 of object `+0x20` | I |
| `0x7001346634` | constructs touch object, clears `+0x20`/`+0x50`, vtable from `+0x860` | I |
| `0x7001346858` | deleting destructor: calls `f_70013466f0` then frees | I |
| `0x7001346bcc` | appends pointer to registry at `+0xf88` capped at 10 entries | I |
| `0x7001346c00` | linear search of registry at `+0xf88` for pointer `x0` | I |
| `0x7001346e30` | initialises fields `+0x80`..`+0x108` and vtable from `+0xfd8` | I |
| `0x7001346eb0` | constructs big object: allocates, memset, calls `f_7001347190` and `f_70013a86a0` | I |
| `0x7001347190` | allocates `0x20`-byte object and builds arrays via `f_70003cc218`/`f_70003cc314` | I |
| `0x7001347800` | bounds-checks index against `+0xc` then records entry via `f_700134c100` | I |
| `0x7001347970` | one-time `__cxa_guard` setup of table using [`+0xc80`]/[`+0xc88`] | I |
| `0x7001347be0` | bounds-checks slot `x1` below `0x12` and stores `x2` at entry`+0xc` | I |
| `0x7001347c2c` | allocates `0x30`-byte object and sets bytes `+0xe8`/`+0xe9` | I |
| `0x7001347ca0` | clears `0x98`-byte table then releases children via `f_7001347db0` | I |
| `0x7001347db0` | releases object at `+0x140` and frees buffers when `+0x28` set | I |
| `0x7001347f94` | bounds-checks slot `x1` and forwards to virtual `+0xd0` | I |
| `0x7001347fbc` | bounds-checks slot `x2` and forwards to virtual `+0xb0` with masked flag | I |
| `0x7001347fe4` | bounds-checks id from *`x2` and forwards to virtual `+0xb8` | I |
| `0x700134800c` | validates `x3` below `0x12` then calls `f_70003cdb10` on slot | I |
| `0x70013480fc` | bounds-checks slot `x2` and forwards to virtual `+0x60` with `x3`/`x4` | I |
| `0x7001348130` | bounds-checks slot, gets `+0x140`, calls `f_700134c100` then virtual `+0x30` | I |
| `0x70013481d8` | passes `x1` by address to `f_70003cc090` on object `+0x98` | I |
| `0x7001348210` | bounds-checks slot `x2` and tests its field, returns bool | I |
| `0x70013482b0` | bounds-checks slot `x2` and returns a field of the entry | I |
| `0x7001348340` | indexes slot `x2` and tail-calls `f_7001348360` with `x3`=`x4` | I |
| `0x7001348360` | allocator setup: operator new, memset, warns via `f_70005367c8` | I |
| `0x70013488c0` | bounds-checks slot `x2` and reads entry field | I |
| `0x70013489b0` | bounds-checks slot `x2`, dereferences table, returns field | I |
| `0x7001348aa0` | bounds-checks slot `x2` and returns a value from the entry | I |
| `0x7001348b84` | bounds-checks slot, forwards to virtual, returns `+0x10` field | I |
| `0x7001348bc0` | bounds-checks slot, calls virtual `+0x70`, reads `+0x10` | I |
| `0x7001348bf8` | bounds-checks slot and tail-calls `f_7001348c30` with `+0xc0`/`+0xc8` | I |
| `0x7001348c30` | copies `0xff`-byte name to `+0x38` and builds resource handle | I |
| `0x7001348ec0` | bounds-checks slot and tail-calls `f_7001348eec` with `+0xc0`/`+0xc8` | I |
| `0x7001348eec` | if `+0x20` set, copies name to `+0x38` and creates resource | I |
| `0x70013490a4` | reads ids `+0x28`/`+0x288` and tail-calls `f_70013490d0` on second slot | I |
| `0x70013490d0` | allocates array, sorts via `f_700134aff0`, stores count at `+0xc` | I |
| `0x700134946c` | bounds-checks slot `x1` and returns int field `+0xc` | I |
| `0x700134948c` | bounds-checks slot `x1` and returns int field `+0x10` | I |
| `0x70013494ac` | bounds-checks slot `x2` and computes a float from fields `+0xc`/`+0x10` | I |
| `0x7001349548` | compares entry field `+0xc` with `x1`, returns 0.0f or 1.0f | I |
| `0x7001349590` | tests entry field `+0xc` above `x1` then calls `f_7001349608` | I |
| `0x7001349608` | bounds-checks slot `x2` and resolves entry via `f_70003cc090` | I |
| `0x7001349700` | bounds-checks slot `x2` and forwards to virtual `+0x78` | I |
| `0x7001349760` | calls `f_7001349608` then tests entry flag against `x19` mask | I |
| `0x70013497b4` | builds a transform from entry, calling `f_70013ee99c`, `f_70013eafc8`, `f_70013ee578` | I |
| `0x7001349b20` | virtual call vtable`+0x20` on [`+0xf0`] then memcpy result | I |
| `0x7001349c3c` | two virtual calls (`+0x20` then `+0x30`) and clears byte -4 | I |
| `0x7001349c7c` | allocates and registers object using pool init and `f_70013a86a0` | I |
| `0x7001349ea8` | releases object: `f_70013a85f8` then free via `f_70012efa10` | I |
| `0x700134a054` | calls `f_70013497b4` with `x5`=1 and copies result to *`x19` | I |
| `0x700134a0c0` | resolves [`+0x898`] via `f_7001349608` then calls `f_70003cc63c` | I |
| `0x700134a150` | resolves [`+0x898`] with `x2`/`x3` and calls `f_70003cc63c` | I |
| `0x700134a1e0` | bounds-checks slot `x2` and calls virtual `+0x78` for a value | I |
| `0x700134a234` | bounds-checks slot `x2` and tail-calls `f_7001347800` | I |
| `0x700134a250` | resizes buffer for slot `x1` and stores count `x2` at entry`+0xc` | I |
| `0x700134a300` | indexes slot `x1` and tail-calls `f_700134a30c` | I |
| `0x700134a30c` | thread-safe lazy init of singleton using [`+0xc80`]/[`+0xc88`] | I |
| `0x700134a440` | copies id `+0x28c` and one element into slot `x1` array | I |
| `0x700134a4c0` | iterates 8-byte entries clearing them while flag `x22` set | I |
| `0x700134a544` | bounds-checks id from *`x2` and forwards to virtual `+0xa0` | I |
| `0x700134a570` | builds list: allocates via `f_700134c100` and formats via `f_70003cc5e0` | I |
| `0x700134a800` | constructs object: vtable from `+0x6a8`, zeroes `+0x10`..`+0x38` | I |
| `0x700134a82c` | deleting destructor: calls `f_700134e1bc` then frees | I |
| `0x700134a870` | loads asset: copies name, allocates buffers, calls `f_700134d5d8` | I |
| `0x700134ae48` | virtual `+0x78` then reads 16-bit count at `+0xc`, tail `f_7000574c40` | I |
| `0x700134afd0` | comparator: compares two dwords returning 0, 1 or -1 | I |
| `0x700134aff0` | sorts an array with qsort using count and comparator | C |
| `0x700134b190` | guarded static init comparing `LD32[x2]` float against 1 | C |
| `0x700134b360` | masks pointer from `LD32[x21]` and tails `f_700134b4f0` | I |
| `0x700134b4f0` | large update over object`+0x178` calling `f_700134ca40` and `f_700134cde0` | I |
| `0x700134c080` | constructor: clears `+0x8`, installs pointers at `+0x108` and `+0x130` | I |
| `0x700134c100` | virtual dispatch via `+0x58` then calls `f_70013a8c40` | I |
| `0x700134c280` | allocates array sized from `LD32[x0]` and fills elements | I |
| `0x700134c430` | recursive traversal dispatching through vtable `+0x0`/`+0x20`, calls `f_700134c280` | I |
| `0x700134ca40` | walks children via `f_700134ccc0` and `f_700134c570` | I |
| `0x700134ccc0` | tests flag `LD32[x19-0x18]` and calls `f_70005748e0` | I |
| `0x700134cde0` | calls `f_70013a8c2c` and `f_70013a90d0` then tails `f_7000574830` | I |
| `0x700134d4d0` | branches on `LD32[x19-0x50]`==2 and calls `f_700134dadc` | I |
| `0x700134d5d8` | initialises fields `+0xc`/`+0x30`/`+0x40` and calls `f_700012d020` | I |
| `0x700134d670` | destructor: frees `+0x48`, zeroes `+0x40` when `+0x44` set | I |
| `0x700134d6b8` | deleting destructor calling `f_700134d670` then free | I |
| `0x700134d6e0` | allocates buffer with new[] and calls `f_700134c100` | I |
| `0x700134d904` | calls `f_70005748e0` twice and stores result at object`-0x40` | I |
| `0x700134d94c` | virtual dispatch then calls `f_70013a8c2c` and `f_70013a90d0` | I |
| `0x700134da68` | returns sub-object from `LD64[this-0x30]` or null | I |
| `0x700134dadc` | iterates children calling `f_700134da68` under lock calls | I |
| `0x700134e154` | deleting destructor: restores vtable, calls `f_7001347db0`, frees | I |
| `0x700134e1bc` | sets vtable from `+0x698` then tails `f_7001347db0` | I |
| `0x700134e1d0` | deleting destructor: restores vtable, calls `f_7001347db0`, frees | I |
| `0x700134e370` | releases buffer at `+0x8` when `+0x4` non-zero | I |
| `0x700134e3f0` | large copy routine gated by `x1` calling `f_70013ee514` | I |
| `0x700134e9c0` | early-outs on `+0x190` bit 11 then calls `f_70013a8244` | I |
| `0x700134eb20` | allocates and memsets buffer, calls `f_7001346e24` and `f_7001349608` | I |
| `0x700134f0f4` | forwarder calling `f_7001346e24` then `f_7001349608` | I |
| `0x700134f154` | flag dispatcher calling `f_700134f250`, `f_700134f448`, `f_700134f5c8` | I |
| `0x700134f250` | clears `+0xf4` bits then runs `f_700134889c` and `f_70013872e4` | I |
| `0x700134f448` | calls `f_70013625d4` then tails `f_700134ff44` | I |
| `0x700134f5c8` | branches on `+0x44` to `f_700135029c` or `f_7001350494` | I |
| `0x700134f710` | initialises sub-object at `+0x18` and installs update callbacks | I |
| `0x700134f890` | clears `+0x9c` and `+0xf4` bits then calls `f_7001350f70` | I |
| `0x700134fad4` | tiny wrapper: `f_7001346e24` then tail `f_7001349448` | I |
| `0x700134fb00` | returns 1 when index `x0` exceeds `0x12` | I |
| `0x700134fb50` | clears [`+0x1a8`] when `+0x190` bit 1 set | I |
| `0x700134fb64` | clears `+0xf4` bit 0 and zeroes `+0x198`->`+0x7c` | I |
| `0x700134fb80` | iterates `LD32[x0+0x50]` entries calling `f_70013a8ae0` | I |
| `0x700134fc0c` | forwards `+0x198` and `+0x38` fields to `f_700134889c` | I |
| `0x700134fc50` | updates `+0x1e8` state via `f_700137f490` and `f_700137f7d0` | I |
| `0x700134fd6c` | forwards [`+0x20`]`+0x248` to `f_700137f490` family | I |
| `0x700134ff44` | computes sinf-based value then calls `f_70013500e8` | C |
| `0x70013500e8` | checks `+0x191` bit 3 and `+0x1f0` field then calls `f_70013890e8` | I |
| `0x7001350230` | null-guarded call to `f_70013ac3e0` returning its result | I |
| `0x700135027c` | returns float sum of `+0x198+0x6c` and `+0x70` | I |
| `0x700135029c` | runs `+0x44`-gated update calling `f_7001348bc0` and `f_7001350618` | I |
| `0x7001350494` | reads `LD16[+0x4a]` bit and tails `f_7001350618` | I |
| `0x7001350530` | writes float flag to `+0x90` then calls `f_700137f488` | I |
| `0x7001350618` | clears `+0xf4` bits and calls `f_7001349590` and `f_70013488c0` | I |
| `0x70013507c0` | reads 16-bit `+0x4c`/`+0x4e` fields and calls `f_700135898c` | I |
| `0x7001350900` | null-guarded wrapper calling `f_7001349448` and `f_70013a8e08` | I |
| `0x7001350960` | returns float 0.0 after calling `f_7001389094` and `f_7001349548` | I |
| `0x7001350a78` | looks up key at `+0x8`/`+0xc` then calls `f_7001350ca4` | I |
| `0x7001350c24` | returns [`+0x1c0`]`+0x40` when `+0x190` bit 2 set | I |
| `0x7001350c68` | tiny wrapper: `f_7001346e24` then tail `f_7001349548` | I |
| `0x7001350c94` | sets flag bit `0x100` in `+0xd4` | I |
| `0x7001350ca4` | `+0x190` bit 1 gate dispatching on index above `0x1a` | I |
| `0x7001350ee4` | null-guarded lookup calling `f_7001349608` and `f_70003ce320` | I |
| `0x7001350f44` | clears `+0x9c` bit 2 and `+0xf4` bit 3, writes `+0xf8` | I |
| `0x7001350f70` | `+0x191` bit 0 update calling `f_7001354600` and `f_700138646c` | I |
| `0x7001351190` | `+0x190` bit 6 gate calling `f_700134a054` and `f_7001355c18` | I |
| `0x7001351410` | bounded indexed lookup at [this + index*8] | I |
| `0x7001351540` | computes sin/cos rotation and calls `f_70013ee514` | C |
| `0x7001351648` | sequencer calling `f_7001360c3c`, `f_7001360d00`, `f_7001360e68` then tail `f_700134e9c0` | I |
| `0x7001351700` | dispatches on `+0xd4` low bits and stores byte at `+0x3c` | I |
| `0x7001351898` | `+0xd4`-gated call to `f_700134e3f0` then tail `f_7001361908` | I |
| `0x70013519b0` | `+0xd4`-gated call to `f_700134eb20` and `f_70013598e8` | I |
| `0x7001351af0` | constructor zeroing `+0x40`/`+0x50` and `+0x198` using `+0x928` vtables | I |
| `0x7001351ce0` | resets `+0x20`/`+0x30`/`+0x198` and calls `f_700055a810` | I |
| `0x7001351e50` | destructor setting vtables from `+0x928` and calling `f_7001351ef0` | I |
| `0x7001351ef0` | frees pointer array at `+0x58` and recurses into `f_7001351e50` | I |
| `0x7001352084` | deleting destructor: `f_7001351e50` then free | I |
| `0x70013520a8` | deleting destructor for sub-object at this`-0x18` | I |
| `0x70013520d0` | wrapper around `f_7001346e24` tailing `f_7001346eb0` or `f_7001352120` | I |
| `0x7001352120` | parses `AuxiliaryNodes` text with strtok and atof into an array | C |
| `0x7001352520` | rebuilds float array between `+0x0` and `+0x4` with new[] | I |
| `0x7001352770` | builds list of allocated nodes via `f_70013530b0` and `f_70013a8920` | I |
| `0x70013530b0` | copies buffer, freeing old and allocating new | I |
| `0x70013531d0` | constructor installing vtable from `+0xaa8` then tail `f_7000536690` | I |
| `0x70013532d0` | clears [`+0x1e0`]`+0x88` | I |
| `0x70013532e0` | index-bounded lookup calling `f_70012ef228` on `+0x28` | I |
| `0x7001353440` | index-bounded lookup calling `f_70012ef228` on `+0x28` | I |
| `0x700135359c` | bounded accessor: tails `f_70012ef228` or returns `+0x430` | I |
| `0x7001353610` | returns record at `+0x1b8` + index*`0x40` + `0x2d0` | I |
| `0x700135362c` | fills a record from `+0x1b8` + index*`0x40` when in range | I |
| `0x7001353768` | returns `+0x1b8+0x2d0` or null | I |
| `0x700135377c` | range checks index then tails `f_70013627f0` with table entry | I |
| `0x70013537cc` | `+0x190` bit 6 gate returning `f_70013624b4` result | I |
| `0x7001353888` | wrapper: `f_7001346e24` then tail `f_7001348bf8` | I |
| `0x70013538cc` | wrapper: `f_7001346e24` then tail `f_7001348ec0` | I |
| `0x7001353910` | memsets structure then initialises via `f_700134948c` and `f_7000536974` | I |
| `0x7001353bc4` | guarded one-time initialiser calling `f_700134b360` | C |
| `0x7001353d30` | lookup by key returning `LD64[found+0]` | I |
| `0x7001353d68` | wrapper: `f_7001346e24` then tail `f_7001347ca0` | I |
| `0x7001353d80` | iterates `+0x58` array calling `f_70013a8ac0` | I |
| `0x7001353dd4` | indexed lookup and float multiply via `f_70013494ac` | I |
| `0x7001353e70` | converts record then tails `f_7001350530` | I |
| `0x70013540a8` | returns field `+0xc` of record [`x8` + `x0`*`0x10` + `0xfe8`] | I |
| `0x70013540cc` | copies three floats from a table record to outputs | I |
| `0x70013540f4` | range-checked lookup with flag tests calling `f_7001349448` | I |
| `0x7001354288` | returns `LD32[[this+0x1b0]+0xb0`] | I |
| `0x70013542a4` | returns float at `+0x198+0x50` or `+0x54` by `x1` bit | I |
| `0x70013542d0` | gathers `+0x198` values then tails `f_7001383d14` | I |
| `0x7001354450` | calls `f_7001354488` then `f_700134f154`, returns low bit | I |
| `0x7001354488` | fills descriptor pointing at `x1` sub-objects, stores byte `+0x46` | I |
| `0x7001354600` | `+0x191` bit 0 gate calling `f_700138646c` then tail `f_7001354ad4` | I |
| `0x7001354888` | computes float from `+0xb0` then tails `f_700136269c` | I |
| `0x7001354a64` | index-bounded lookup returning 0 out of range | I |
| `0x7001354ad4` | public lookup building descriptor and calling `f_700134f154` | I |
| `0x7001354bd4` | tails `f_7001354c78` with `+0xf0` value | I |
| `0x7001354c78` | large state update gated by `+0xf5` bit 3 calling `f_7001350530` | I |
| `0x70013551c8` | indexed lookup with float blend then tail `f_7001350530` | I |
| `0x7001355340` | tests flags word at `+0x940` for index `x0` | I |
| `0x700135536c` | reads `+0x940` flags for index and calls `f_700135c574` | I |
| `0x70013553d8` | returns 1 when `x0`-3 is below 4 | I |
| `0x70013553f0` | returns float from `+0x198` gated by `+0xf5` bit 3 | I |
| `0x70013554f0` | zeroes a stack descriptor and calls `f_70013553f0` | I |
| `0x7001355554` | returns `f_7001362504` result gated by `+0x190` and `+0xf5` | I |
| `0x70013555a0` | tails `f_7001362564` with `+0x198+0x64` | I |
| `0x70013555c0` | computes float from `+0x198` via `f_7001362504` | I |
| `0x7001355820` | writes `+0x1b0` fields `+0xc0` and `+0xbc` to outputs | I |
| `0x700135583c` | maps id range `0x1aff` to `0x1e3d` to constant `0x13` | I |
| `0x7001355c18` | indexed lookup computing a float via `f_7001348210` | I |
| `0x7001355d58` | lookup using `+0x94` record and bound `0x12` | I |
| `0x7001355de0` | subtracts `+0x140` float after `f_70013f0a80` test | I |
| `0x7001355e6c` | subtracts `+0x140` float after `f_70013f0a80` test | I |
| `0x7001355ef8` | stores a three-float vector into `+0x140` | I |
| `0x7001355f6c` | clamps two floats between 0.5 and 1.5 into `+0x100`/`+0x104` | I |
| `0x7001355f98` | returns `0xff` from lookup unless `x3` set | I |
| `0x7001355ffc` | null-guarded lookup via `f_7001349608` | I |
| `0x7001356064` | lookup by (`x0`,`x1`) calling `f_70003ce390` | I |
| `0x70013560cc` | resolves `+0xa0`/`+0x94` record then calls `f_70003ce320` | I |
| `0x7001356190` | writes two out params from `+0x94` record | I |
| `0x7001356240` | allocates a vector buffer and calls `f_7001356440` | I |
| `0x7001356440` | vector reallocation then tails `f_7001356518` | I |
| `0x7001356518` | large per-entry update dispatching on `+0xa0` record | I |
| `0x7001356ad8` | largest per-entry animation update calling `f_7000de8de0` and `f_7001357a74` | I |
| `0x700135751c` | returns float from `+0xa0` or -1.0 when `+0xf4` bit 14 | I |
| `0x70013575c8` | returns float chosen from `+0x198`/`+0x80` via `f_70003c70ec` | I |
| `0x70013576b0` | returns -1.0 unless `+0xa0`, else tails `f_70013575c8` | I |
| `0x70013576dc` | most-called float getter using `+0xa0` with -1.0 fallback | I |
| `0x7001357770` | `+0x191` bit 0 gate; clears `+0xa0` and calls `f_70013a8704` | I |
| `0x7001357814` | sets or clears a `+0xf4` bit then tails `f_70013a9294` | I |
| `0x700135786c` | clears bits in `+0xd4` using mask `x9` | I |
| `0x7001357880` | clears bit 2 of `+0x74` | I |
| `0x7001357890` | sets bit 2 of `+0x74` | I |
| `0x70013578a0` | sets `+0x9c` bit `0x20` from `x1` and returns combined bit 5 | I |
| `0x70013578d4` | compares a sentinel float then calls `f_7001362504` and `f_7001351540` | I |
| `0x70013579a4` | calls `f_7001351648` when `+0xd4` bit 0 set | I |
| `0x7001357a20` | copies six pointers from `x1` into fields `+0x118` to `+0x148` | I |
| `0x7001357a64` | returns 1 when `x0`-7 is below 4 | I |
| `0x7001357a74` | checks table at `+0x990` then calls `f_7001388ffc` and `f_7001350ee4` | I |
| `0x7001357b74` | computes flags from `+0xf5` then calls `f_7001358394` | I |
| `0x700135809c` | queries `+0x1b8` record via `f_7000de87e0` with -1.0 fallback | I |
| `0x70013582b4` | adds `+0x144` offset then calls `f_7001356ad8` and `f_7000de8de0` | I |
| `0x7001358394` | tails `f_7000de8de0` with `+0x144` offset when enabled | I |
| `0x70013583e4` | returns `+0xd4` bit 0 or (`x1` AND bit 1) | I |
| `0x7001358400` | big per-frame pose update calling `f_7001358858` and `f_7001385bcc` | I |
| `0x7001358858` | writes two out params from `+0xa4` record | I |
| `0x7001358908` | compares `LD16[[+0x198]+0xb0`] with `x1` and returns a flag | I |
| `0x700135898c` | copies a record from `+0xa48` and calls `f_7001347fbc` | I |
| `0x7001358bb0` | very large animation solver step calling `f_70013593e8` | I |
| `0x70013593e8` | computes two floats into `+0x148`/`+0x14c` from `+0x1e0` | I |
| `0x70013597c0` | returns float at `+0x1b0+0xb4` or 0 | I |
| `0x70013597d8` | combines `+0xf4` and `+0x74` then calls `f_700136269c` | I |
| `0x70013598c8` | returns float at `+0x198+0x78` or 0 | I |
| `0x70013598e8` | converts a pose struct with `f_700136f030` then tails `f_70013ac5d0` | I |
| `0x7001359c48` | `+0x190` bits 1/6 gate calling `f_70013872f4` and `f_7001350900` | I |
| `0x700135a198` | returns `+0x1b8`+4 or the `+0x760` fallback | I |
| `0x700135a1b4` | copies `0x6c0` bytes into `+0x1b8+0x2d0` | C |
| `0x700135a1e0` | builds a transform from `+0xf0` and stores floats at `+0x4`/`+0xc` | I |
| `0x700135a390` | copies `+0x1b8` record fields `+0x10` and `+0x18` to outputs | I |
| `0x700135a3b4` | writes `+0x1b8` record when index above `0x1b` and flag set | I |
| `0x700135a3f4` | large update reading a bone record and calling `f_70013ebc04` | I |
| `0x700135a8c0` | conditional `f_70013a9294` then tail `f_70013acf20` | I |
| `0x700135aeb4` | returns whether `+0x1c8` field is in [0,`0x13`) | I |
| `0x700135aee0` | applies a `+0x1c8` record via `f_70013ac3e0` and `f_70013ac5d0` | I |
| `0x700135b008` | returns a float gated by `+0xf4` bit 1 | I |
| `0x700135b0f8` | large per-frame update calling `f_7001356518` and `f_7000de8de0` | I |
| `0x700135b4c8` | queries `+0x1e8` and `+0x248` via `f_700137f490` family | I |
| `0x700135b72c` | returns float from `+0x248` via `f_700135dcfc` with -1.0 fallback | I |
| `0x700135b848` | looks up a `+0x28` node and calls `f_7000de87e0` | I |
| `0x700135b9cc` | returns float from `+0x248` unless `+0xf6` bit 0 | I |
| `0x700135bac8` | large query over `+0x1e8` records returning `+0x430` sub-object | I |
| `0x700135be10` | virtual dispatch through [`+0x1d8`]`+0x18` when flag set | I |
| `0x700135be44` | applies a transform pair via `f_70013ac3e0` and `f_70013acf20` | I |
| `0x700135bec0` | sets bit `0x2000` in `+0x9c` | I |
| `0x700135bed0` | sets `+0xf4` bit `0x10` then tails `f_70013a86e4` | I |
| `0x700135bf0c` | returns a record float with -1.0 fallback, `+0xf4` bit 14 gate | I |
| `0x700135c0e8` | scales `f_700135bf0c` result and compares against 0 | I |
| `0x700135c234` | copies a 12-byte vector into `+0x198+0x58` | I |
| `0x700135c260` | sets bit 0 of `+0x9c` | I |
| `0x700135c270` | returns `+0x74` bit 4 AND `+0xd4` when `+0x9c` bit 4 clear | I |
| `0x700135c290` | returns `+0xd0` float and a flag from `+0xd4` bit 0 | I |
| `0x700135c2b0` | sets `+0x9c` bit 2 then optional callback | I |
| `0x700135c360` | sets or clears `+0xf4` bit 0 depending on FP sign | I |
| `0x700135c3a8` | returns `+0x198+0x7c` float or -988.0 sentinel | I |
| `0x700135c3d0` | returns `+0x1d0` pointer`+0x108` and count at `+0x208` | I |
| `0x700135c3f4` | zeroes [`+0x1d0`]`+0x208` | I |
| `0x700135c410` | builds a stack descriptor and calls `f_7001361e30` | I |
| `0x700135c4bc` | compares `x1` with `0x13`, calls `f_700135c574` and returns 1.0f | I |
| `0x700135c574` | gates on `+0x190` bit 7, scales floats via `f_700135583c` | I |
| `0x700135c64c` | writes two floats from `+0x1b0` into the out params | I |
| `0x700135c678` | returns 1 when the byte at `+0x1b8`+0 is nonzero | I |
| `0x700135c69c` | copies three floats inside the `+0x1b8` object | I |
| `0x700135c6e8` | stores `x1` at the `+0x1b0` object's `+0xb0` | I |
| `0x700135c6fc` | returns the float at `+0x1b0+0xb8`, else 0 | I |
| `0x700135c714` | returns the float at `+0x1b0+0xc`, else 0 | I |
| `0x700135c72c` | scales two floats by `x3` when `+0x190` bit 6 is set | I |
| `0x700135c79c` | copies a 12-byte pair from `+0x760` into `+0x198` | I |
| `0x700135c7e4` | sets or clears bit `0x1000` of `+0x9c` from `x1` | I |
| `0x700135c804` | sets bit `0x400` of `+0xd4` when `+0x1e8` is set | I |
| `0x700135c81c` | sets bit `0x10000` of `+0xf4` when `+0x1e8` and flag | I |
| `0x700135c83c` | sets `+0xf4` bit `0x400` and copies `x1` to `+0x1e8+0x7c` | I |
| `0x700135c864` | tail-calls `f_700135c87c` with `+0x1a0` when flag bit 0 | I |
| `0x700135c87c` | initialises a `0x5c`-byte structure at `x1` via `f_7001347fe4` | I |
| `0x700135cd0c` | tail-calls `f_700135cd24` with `+0x1a0` when flag bit 0 | I |
| `0x700135cd24` | clears `+0x58` bit 1 then calls six update helpers | I |
| `0x700135d0e4` | returns the pointer stored at `+0x1a8` | I |
| `0x700135d100` | returns pointer `+0x1e0+0x88`, else zero | I |
| `0x700135d118` | clears bit `0x800` of the `+0xf4` flags | I |
| `0x700135d128` | stores `x1` at `+0x1a8` when flag bit 1 is set | I |
| `0x700135d13c` | sets bit `0x800` of the `+0xf4` flags | I |
| `0x700135d14c` | calls `f_7001346e24` then tail-calls `f_7001348b84` | I |
| `0x700135d178` | tests `+0xd4` bits 3-4 and `x1`==`0x1b`, returns bool | I |
| `0x700135d1b4` | forwards to `f_7001349608` then calls `f_700135d240` | I |
| `0x700135d240` | builds and submits a request via `f_7001347fbc` and `f_70003cdacc` | I |
| `0x700135d47c` | rejects `x1` below `0x12` then calls `f_7001348bc0` | I |
| `0x700135d608` | patches `+0x220` and `+0x550` pointers into the `+0xe0` block | I |
| `0x700135d6b8` | iterates the `+0x1c8` list calling `f_700134946c` per element | I |
| `0x700135d760` | validates three pointers then calls `f_70013ac5d0` with flag 1 | I |
| `0x700135d7b0` | large update calling `f_700137f10c`, `f_700137f490` and `f_700135ef90` | I |
| `0x700135dcfc` | guards on `+0x1e8` then calls `f_700137f13c` and `f_700137f7d0` | I |
| `0x700135e248` | dispatches on `x1`==`0x1a` and calls `f_700135e4ec` | I |
| `0x700135e4ec` | computes an arcsine-based transform, calls `f_70013f04d8` | I |
| `0x700135eacc` | walks the `+0x38` table and advances the cursor by `0x430` | I |
| `0x700135ed4c` | converts the `x1`==`0x1a` case and calls `f_70013f0308` | I |
| `0x700135ef90` | releases the `+0xa0` sub-object and tests `+0x9d` bits | I |
| `0x700135f1dc` | guards `+0x1e8` then runs `f_7001356518` and `f_700137f124` | I |
| `0x700135f55c` | switches on the state word `+0x20+0x258` masked to `0x18` | I |
| `0x700135fb48` | when `+0xf5` bit 2 set, updates `+0x1e8` via `f_700137f124` | I |
| `0x700135fbfc` | duplicate `+0xf5` bit 2 gate calling `f_700137f124` | I |
| `0x700135fcb0` | returns the `+0x1b0` float indexed by `x1`, default 1.0f | I |
| `0x700135fcf0` | rebuilds the `+0x1d8` array then tails `f_7001386350` | I |
| `0x700135fe30` | stores `x1` at `+0x1d8+0x18` behind a flag gate | I |
| `0x700135fe44` | returns the 64-bit value at `+0x1d8+0x18` | I |
| `0x700135fe60` | compares `+0x1d8+0x18` with `x1` and returns a bool | I |
| `0x700135fe84` | returns the 32-bit count at `+0x1d8+0x0` | I |
| `0x700135fea0` | indexes the inline array at `+0x1d8+0x8` by `x1` | I |
| `0x700135fec0` | guards `+0x191` bit 0 then returns 0 or a value | I |
| `0x700135ff80` | decrements the `+0x1d8` counter when `x1` is reached | I |
| `0x700135ffe0` | stores `x1` into every `0x68`-stride slot of the `+0x48` array | I |
| `0x7001360010` | tail-calls `f_70013a8c2c` on the `+0x38` object | I |
| `0x7001360020` | iterates the `+0x40` list calling `f_70013a8724` per entry | I |
| `0x7001360094` | stores the low bit of `x1` at `+0x1b8`+1 | I |
| `0x70013600a8` | returns whether the `+0x1b8`+1 flag equals zero | I |
| `0x70013600c8` | returns the 64-bit pair at `+0x94` unless `+0xf5` bit 6 | I |
| `0x700136013c` | sets bit `0x800` of the `+0x9c` flags | I |
| `0x700136014c` | sets bit 8 of `+0x9c`, and of `+0x74` when `x1` set | I |
| `0x700136016c` | clears bit 8 in `+0x9c` and `+0x74`, returns bit 3 | I |
| `0x7001360194` | clears bit `0x40` in `+0x74`/`+0x9c` and `+0x1b0+0xb4` | I |
| `0x70013601c0` | iterates the `+0x50` list calling `f_70013a877c` | I |
| `0x7001360220` | calls `f_7001346e24` then tail-calls `f_7001349b20` | I |
| `0x7001360240` | calls `f_7001346e24` then tail-calls `f_7001349c3c` | I |
| `0x7001360260` | returns 1 when `x0` is 8 or 0xd | I |
| `0x7001360270` | compares two 32-bit words and returns -1/0/1 | I |
| `0x700136029c` | tears down the `+0x18` subtree via the f_70003c6xxx helpers | I |
| `0x7001360550` | reads the `+0x8` sub-object and calls `f_70013609c4` | I |
| `0x7001360770` | resolves the `+0x0` pointer through `f_70013608f4` | I |
| `0x70013608f4` | reads the `+0x60` descriptor rect at `+0x4c`/`+0x4e` | I |
| `0x70013609c4` | accumulates floats and calls `f_700135898c` | I |
| `0x7001360c3c` | dispatches on `+0xd4` low bits and `+0x9c` bit 6 | I |
| `0x7001360d00` | when `+0x8+0x10` is 4, dispatches the `+0x268` virtual | I |
| `0x7001360e68` | guards `+0x34` and `+0x18` bit 1, calls `f_700136f270` | I |
| `0x7001360fc8` | compares `+0x30` with 1e-5 and calls `f_70013507c0` | I |
| `0x70013610e4` | tests `+0xd4` low 3 bits then calls `f_700135898c` | I |
| `0x7001361294` | reads the rect at `+0x10+0xc` and calls `f_7001349548` | I |
| `0x7001361400` | gated on `+0x190` bit 5, calls `f_7001351410` | I |
| `0x70013615ac` | checks `+0x190` bit 6 and `+0xd4`, calls `f_70013f0260` | I |
| `0x700136178c` | needs `+0xd4` bit 0 and `+0x190` bit 6, calls `f_7001385be0` | I |
| `0x7001361908` | resets the `+0x18` object and points it into the `+0xb68` table | I |
| `0x7001361a6c` | destructor: restores vtable from `+0x930`, frees `+0x10` | I |
| `0x7001361ab4` | deleting destructor: frees `+0x10` then the object | I |
| `0x7001361e30` | copies an element with memcpy and binary-searches via bsearch | C |
| `0x7001362200` | allocates and memsets a node, returns 3 | I |
| `0x70013623e0` | constructs the `+0x8e8` object and memsets `+0xd0` | I |
| `0x70013624b4` | converts the `+0x4` value and stores a 16-byte vector | I |
| `0x70013624ec` | zeroes `+0x4` when `x1`==1 then clears the slot | I |
| `0x7001362504` | adds the `+0x4` float through `f_70013f1200` then clears it | I |
| `0x7001362564` | accumulates the `+0xc` float via `f_70013f1200` then clears it | I |
| `0x7001362590` | folds the `+0x4`/`+0xc` and `+0x8`/`+0xc` float pairs | I |
| `0x70013625d4` | adds the `+0x4` and `+0xc` floats, clears `+0x4` and `+0x8` | I |
| `0x7001362620` | adds two floats, clears them and sets `+0x0` to 1 | I |
| `0x7001362670` | adds the `+0x8` and `+0x4` floats and clears `+0x10` | I |
| `0x700136269c` | selects the `+0x4` member when `x1`==1, calls `f_70013ee99c` | I |
| `0x70013627f0` | null-guards `x0` then builds via `f_70013482b0` and `f_70003cc93c` | I |
| `0x7001362a10` | allocates a `0xa80`-byte object and stores `x19` at `+0x9e8` | I |
| `0x7001362a50` | checks a signed id against `+0x6c0`/`+0x48` lookups, returns 2 or 3 | I |
| `0x70013630d0` | sign-extends a 16-bit delta, takes abs, tails `f_7001362be0` | I |
| `0x7001363260` | reserves `0x7d00` slots and calls `f_7001363530` | I |
| `0x70013633f0` | frees the `+0x8` array, null-guarded | I |
| `0x7001363530` | reserves and copies a `0x28`-element array via `f_700136d980` | I |
| `0x7001363c90` | guard-protected static init calling `f_7001363de0` | C |
| `0x7001363de0` | grows the array at `+0x40` when its count hits capacity | I |
| `0x7001363f44` | copies a header and the `+0x8` block into the destination | I |
| `0x7001364050` | initialises a `0x48`-byte record and calls `f_7001362aa4` | I |
| `0x70013644c4` | when state `+0x0` is 2, zeroes `+0x50`..`+0x1e0` then resets | I |
| `0x7001364540` | validates a handle against the `+0xa68`/`+0xa70` tables | I |
| `0x70013646fc` | state-2 check on `+0x0`, tests `+0x50` and `+0x4c` counters | I |
| `0x7001364930` | fills a 2-entry descriptor at `x1` and looks up `f_70018450e8` | I |
| `0x7001364dd0` | walks the `+0x40` list, appends via `f_7001363f44`, tails `f_7001364bd0` | I |
| `0x7001364f48` | copies `+0x4`..`+0x14` fields and a dword into `+0x1d8` | I |
| `0x70013651b0` | creates a node via `f_700134a234` and registers it with `f_7001386830` | I |
| `0x7001365468` | counts the nonzero `+0x4c`/`+0x5c`/`+0x6c`/`+0x1dc` counters | I |
| `0x70013655a4` | tests the counters and returns the record at `x0+0x1d8` | I |
| `0x7001365a14` | initialises a range storing `x1`, `x8`, `x9` at `+0x0`..`+0x18` | I |
| `0x7001365a34` | sets the `+0x4`/`+0xc` pointers to `x8`, clears `+0x14` | I |
| `0x7001365a50` | constructs a `0x140`-byte range object via `f_7001365a14` | I |
| `0x7001365c10` | destructor: restores vtable, frees `+0x198` resources, calls `f_7001365a34` | I |
| `0x7001365ec0` | releases the `+0x198` resource keyed by `+0x258` | I |
| `0x7001365f74` | deleting destructor: calls `f_7001365c10` then frees | I |
| `0x7001365fd0` | matches `x1`,`x2` against `+0x4`/`+0x8`, returns 0/0xa/0xd | I |
| `0x7001366170` | large sequence routine allocating and calling `f_70013f25a0` | I |
| `0x7001367be0` | updates `+0x198` through `f_700134a544` and dispatches `f_7001367e68` | I |
| `0x7001367e68` | jump-table dispatch on `x1`-1 (0..9) calling `f_700021a568` | I |
| `0x7001368070` | queries `f_7001365fd0` then indexes the `+0xaa0` table | I |
| `0x70013680b8` | constructs four `0x1e8`-byte records at `+0x8`/`+0x1f0`/`+0x3d8`/`+0x5c0` | I |
| `0x7001368104` | tail-calls `f_70018b9350` with the `+0xc80` global | I |
| `0x7001368720` | matches the `+0x10` halfword then calls `f_70013646fc` and `f_7001368904` | I |
| `0x7001368904` | indexes the `0x1e8`-stride array at `+0x8` and runs `f_7001364dd0` | I |
| `0x7001368d98` | constructor: sets vtable `+0xab0` and builds sub-objects at `+0x808` | I |
| `0x7001368e44` | clears the `+0xa68`/`+0xa70` pointers and four stride records | I |
| `0x7001368edc` | builds a descriptor with `x9`=`0xffff` then calls `f_7001364930` | I |
| `0x7001368f80` | maps `x0+0x34` and `x1`<=`0x18` to an id, `0x7d13` default | I |
| `0x70013690f4` | resolves a style index via `f_7001368f80` then calls `f_7001364930` | I |
| `0x70013691f0` | virtual handler gated on `+0xac0` byte, tails `f_7001368904` with 3 | I |
| `0x7001369760` | halfword `+0x10` match then rebuilds via `f_7001364050` and `f_70013651b0` | I |
| `0x7001369a3c` | runs when `+0x838` equals 1 then tails `f_7001368904` with 2 | I |
| `0x7001369d80` | allocates a `0x8c0`-byte buffer, zeroes it, stores at `+0x138` | I |
| `0x700136a1bc` | allocates a `0x10`-byte pair holding a vtable and `+0x7f0` | I |
| `0x700136a1f8` | allocator init that warns when initialised twice, tails `f_70018b8ad8` | C |
| `0x700136a650` | guarded allocator init variant calling `f_700054963c` | I |
| `0x700136af80` | sign-extends the `+0x2` halfword and calls `f_700136b440` | I |
| `0x700136b440` | tests bit 5 of the `+0x48` byte after `+0x6c0` lookups | I |
| `0x700136b600` | dispatches a virtual with the `+0x7c` nibble on `+0x810` | I |
| `0x700136b638` | returns the `+0x7c` nibble selected from the `+0x810` table | I |
| `0x700136b78c` | bounds `x1`<=`0x1a` and fills two out params from `+0x4c` | I |
| `0x700136b7dc` | true when `x2`==1 and `x1` in the `0x6ec`/`0xaed` ranges | I |
| `0x700136b808` | true when `x2`==1 and `x1` in the `0x6fe`/`0xacb` ranges | I |
| `0x700136b834` | selects `+0x5f0` when its count is nonzero, else `+0x38` | I |
| `0x700136b850` | reads the `+0x810` dispatcher's vtable`+0x48`, calls `f_7001364930` | I |
| `0x700136bcd0` | tests bit `x2` (<=`0x19`) of the `+0xc` mask | I |
| `0x700136be80` | matches an id at `+0x1fc` and `+0xc4` in `0x796`..`0x7a6` | I |
| `0x700136c194` | constructor: sets vtable `+0xae8`, zeroes fields, tails `f_700136c230` | I |
| `0x700136c230` | updates the `+0x218` element then calls `f_700136c9b0` | I |
| `0x700136c4c0` | name copy via strncpy, sets `+0x20` to 2, tails `f_700136c7d0` | C |
| `0x700136c7d0` | checks the `+0x218` sign bit then sets `+0x20` to 3 | I |
| `0x700136c9b0` | copies the `+0x40` block into a new container element | I |
| `0x700136cc44` | constructor: installs vtable `+0xca8` and zeroes `+0x20`..`+0x38` | I |
| `0x700136cc6c` | destructor: installs vtable `+0xaf0` and releases `+0x20` | I |
| `0x700136ccd8` | releases `+0x20` and dispatches virtual slot 8 then destructs | I |
| `0x700136cd38` | deleting destructor: calls `f_700136cc6c` then frees | I |
| `0x700136cd5c` | deleting destructor for the object at `x0`-8 | I |
| `0x700136cd84` | allocates a `0x28`-byte object and constructs it via `f_700136db80` | I |
| `0x700136ce70` | forwards `+0x38` to `f_700136dcfc` when `+0x28` is set | I |
| `0x700136cee8` | virtual call on `+0x20`, memcpy copy, registers with `f_7001386790` | I |
| `0x700136d0ac` | builds `+0x808` and `+0x818`, returns (`x8`>>23)&3 | I |
| `0x700136d410` | checks the signed id against `+0x6c0`/`+0x48` flags then frees | I |
| `0x700136d4d0` | destructor: clears `+0x7f0`..`+0x808` and tails `f_7001368104` | I |
| `0x700136d540` | deleting destructor: clears `+0x7f0`..`+0x808` then frees | I |
| `0x700136d5d0` | replaces the `+0x8` array with a new[] of the `+0x4` size | I |
| `0x700136d750` | grows the `0x28`-byte-element vector via `f_700136d980` | I |
| `0x700136d980` | reallocates the `+0x8` array to the count at `x1` | I |
| `0x700136da84` | destructor: installs vtable `+0xa60`, frees `+0x48`, clears `+0x40` | I |
| `0x700136dacc` | deleting destructor freeing `+0x48` and copying `+0x4c` | I |
| `0x700136db80` | installs vtable `+0x880` and allocates an 8-byte `+0x20` pointer | I |
| `0x700136dbc0` | destructor: installs vtable `+0x880`, frees the `+0x10` buffer | I |
| `0x700136dc1c` | deleting destructor: calls `f_700136dbc0` then frees | I |
| `0x700136dc40` | returns early unless `+0x10` set, calls `f_7000547474` | I |
| `0x700136dda0` | copies the `+0xa08` pair and tests its first float | I |
| `0x700136ddcc` | constructor: installs vtable `+0xb00` and stores `0x10009` at `+0x8` | I |
| `0x700136ddf8` | deleting destructor for the `f_700136ddf4` object | I |
| `0x700136de1c` | calls `f_70013a2f4c` then tail-calls `f_70013a5240` | I |
| `0x700136de40` | calls `f_70013a2f4c` then tail-calls `f_70013a54f0` | I |
| `0x700136e054` | initialises the object from `x1`/`x2` and calls `f_70013890b0` | I |
| `0x700136e188` | returns early when `+0x288` bit 1 set, else calls `f_700134f0f4` | I |
| `0x700136e244` | loops over `x1`'s entries accumulating through `f_700136e364` | I |
| `0x700136e364` | compares `x8`'s entry values against 0.5 and returns flags | I |
| `0x700136e540` | reads the `+0x57c` record via `f_700136e680` and sets a flag | I |
| `0x700136e680` | builds a rect from `+0x4c`/`+0x4e` and calls `f_7001388fe0` | I |
| `0x700136e84c` | stores `x1` then runs `f_700136e244` and links `+0x18` | I |
| `0x700136e8d8` | stores 0.3f and evaluates flags from `x8`'s `+0x2c` byte | I |
| `0x700136eb48` | reads the `+0x0` object and calls `f_70013acf20` and `f_70013f1050` | I |
| `0x700136ecac` | loops `f_700136ee70` over indices 0..3 then tails with `0x1a` | I |
| `0x700136ee70` | dispatches on `x2`-2 and calls `f_70013efdb4` | I |
| `0x700136f030` | lookup table at `+0x5a4` indexed by `x0`-2 (0..`0x10`) | I |
| `0x700136f060` | tests `+0x258` and the `+0x2e8` flag, calls `f_700136f120` | I |
| `0x700136f120` | resolves nested objects via `f_7001674770` and calls `f_700135359c` | I |
| `0x700136f270` | orchestrates the five f_700136exxx updaters and returns a flag | I |
| `0x700136f3a0` | clamps the input and computes its acosf | C |
| `0x700136f4a4` | wraps float angle difference into range, stores it at `+0x4` | I |
| `0x700136f564` | initialises object: clears `+0x2a0`/`+0x2a8`, sets flags at `+0x328` | I |
| `0x700136f6d4` | destructor: resets vtable slots `+0x0`/`+0x298`, calls `f_7001383878` | I |
| `0x700136f744` | deleting destructor: calls `f_700136f6d4` then operator delete | I |
| `0x700136f768` | deleting destructor on adjusted pointer `x0-0x298`, then operator delete | I |
| `0x700136f790` | stores pointer `+0x2d0` and index `+0x2fc`, sets state 7 | I |
| `0x700136f7c4` | stores pointer `+0x2d0`, sets state byte `0x14` at `+0x328` | I |
| `0x700136f7e8` | copies two 12-byte vectors from `+0x2d8`/`+0x2e4` to outputs | I |
| `0x700136f810` | copies input vector to `+0x2d8`, then calls `f_700136f890` | I |
| `0x700136f890` | switches on `f_700138646c` result versus 0xe, returns flag | I |
| `0x700136fa5c` | clears timer `+0x2fc`/`+0x304` and masks flags `+0x328` with `0xffdd` | I |
| `0x700136fa88` | accumulates delta into `+0x300`, sets flag by sum sign | I |
| `0x700136fad4` | tests state bit 0x8 against global byte `+0xa28` | I |
| `0x700136fb2c` | checks `+0x330` then calls `f_700136f890` and tail `f_700136fdd0` | I |
| `0x700136fdd0` | angle solve with acosf, writes states 3/1/5 at `+0x2d8`..`+0x2e8` | I |
| `0x700137055c` | dot product of two 12-byte vectors, tail `f_700136fb2c` | I |
| `0x7001370690` | vtable slot 9 update using `f_70013f04a8` and `f_70016e08d0` | I |
| `0x7001370b90` | copies `+0x2a8` buffer of `+0x2a0` bytes into `x1+0x58` | I |
| `0x7001370bac` | copies `+0x10` buffer of `+0x8` bytes into `x1+0x58` | I |
| `0x7001370db0` | zero-fills `0x98` bytes starting at object`+0x325` (nine 16-byte stores) | I |
| `0x7001370dec` | reallocates `+0x2a0` buffer to `x1` bytes with operator new[] | I |
| `0x7001370ea4` | builds list via `f_70013839d0` and writes 1.0f scale | I |
| `0x7001370f84` | stores callbacks at `+0x330`/`+0x338` and writes through `+0x48` | I |
| `0x7001370fd4` | tests `+0x48` flag bit 1, calls `f_70013583e4`, writes `0xff` mask | I |
| `0x70013710c0` | large rebuild driven by `+0xa0` list and global `+0xdc8` | I |
| `0x7001371670` | large constructor copying input block and building sub-objects | I |
| `0x7001372c50` | iterates child list at `+0x18`, calling `f_70013b40e0` per index | I |
| `0x7001372cfc` | clears byte `+0x38` then tails into `f_7001372d10` | I |
| `0x7001372d10` | rebuilds child list, sets ready flag `+0x38` to 1 | I |
| `0x700137367c` | sets handle `+0x30`, clears `+0x38`, refreshes via `f_7001372d10` | I |
| `0x70013736d0` | update gated by global `+0x3bc`, calls `f_700137a160` | I |
| `0x7001373ac0` | scans `+0xa0`..`+0xa8` list for first nonzero float at `+0x8` | I |
| `0x7001373af8` | pose update loading `+0x48`, calls `f_70013798d0` and `f_700137675c` | I |
| `0x7001373e40` | gated update iterating table `+0xc18` via `f_70013b40e0` | I |
| `0x7001373f70` | gated pose evaluation writing `+0x10` via `f_70013b43a0` | I |
| `0x70013742c0` | sets 1.0f weight on `+0x48` object via `f_7001378570` | I |
| `0x70013742e0` | rebuild pass dispatching to `f_70013770b4`..`f_7001375450` then `f_7001378f58` | I |
| `0x7001374540` | if `+0x50` param positive, calls `f_7001376268` with `+0x30` handle | I |
| `0x70013745ac` | samples `+0x50` curve, calls `f_700137670c` then `f_70013784a4` | I |
| `0x7001374684` | advances animation via `f_7001376200` then calls `f_70013872d4` | I |
| `0x7001374a60` | clears `0x8e0` bytes then rebuilds table entries | I |
| `0x7001374bb0` | allocates object with operator new and constructs it via `f_700137b094` | I |
| `0x7001374c70` | allocates object with operator new and constructs it via `f_700137854c` | I |
| `0x7001374d30` | allocates object with operator new and constructs it via `f_7001375b6c` | I |
| `0x7001374df0` | allocates object with operator new and constructs it via `f_7001377d1c` | I |
| `0x7001374eb0` | allocates object with operator new and constructs it via `f_7001377a8c` | I |
| `0x7001374f70` | allocates object with operator new and constructs it via `f_7001376de8` | I |
| `0x7001375030` | allocates object with operator new and constructs it via `f_700137709c` | I |
| `0x70013750f0` | allocates object with operator new and constructs it via `f_700137740c` | I |
| `0x70013751b0` | allocates object with operator new and constructs it via `f_70013753e8` | I |
| `0x7001375270` | allocates object with operator new and constructs it via `f_7001378f40` | I |
| `0x7001375390` | locks twice via `f_700055a810` around clearing `+0x8` pair | I |
| `0x70013753e8` | constructor filling `+0x10`..`+0x74` from table `+0xc28+0x10` | I |
| `0x7001375450` | branches on `x2` equal `0x12` or 0xc, calls `f_70013b3e00` | I |
| `0x7001375528` | large pose blend, releases lock via tail `f_700055a810` | I |
| `0x7001375b6c` | constructor: stores `x1` at `+0x18`, 1.0f pair at `+0x5c` | I |
| `0x7001375bd8` | samples `f_7001379a80`, branches on its bit, calls `f_7001379b60` | I |
| `0x7001375da0` | pose solver calling `f_700135a8c0` and `f_70013a9294` | I |
| `0x7001376200` | advances float `+0x8` by `+0x14`, clears `+0x24`/`+0x2c` | I |
| `0x7001376268` | builds blended transform from `+0x50` scale via `f_70013ea2d0` | I |
| `0x700137670c` | computes vector length from `+0x50`/`+0x58`, stores at `+0x58` | I |
| `0x700137675c` | pose evaluation via `f_70013ee578` and `f_70013ebc74` | I |
| `0x7001376de8` | constructor stub: table `+0x258` into `+0x0`, clears `+0x10` | I |
| `0x7001376e00` | clamps `+0x8` to 0, sets defaults 2/1/0 at `+0x10`/`+0xc`/`+0x14` | I |
| `0x7001376e20` | pose blend gated on `+0x8` positive, calls `f_700134f0f4` | I |
| `0x700137709c` | constructor stub: table `+0x288` into `+0x0`, clears `+0x10` | I |
| `0x70013770b4` | blends entry at `x1+0x10` via `f_7001356190` and `f_700134f0f4` | I |
| `0x7001377164` | pose blend gated on `+0x8` positive, calls `f_700134f0f4` | I |
| `0x700137740c` | constructor stub: table `+0x2b8` into `+0x0`, clears `+0x30` | I |
| `0x7001377428` | copies 12-byte input to `+0x18` and table `+0xa48` to `+0x24` | I |
| `0x700137745c` | large pose solve calling `f_700135362c` and `f_700134f0f4` | I |
| `0x70013779d0` | iterates table `+0xc18`+4 applying `f_70013b40e0` per element | I |
| `0x7001377a8c` | constructor stub: table `+0xc60` into `+0x0`, clears `+0x10`/`+0x18` | I |
| `0x7001377aa8` | evaluates nodes via `f_70013b4150` and `f_70013b40e0` | I |
| `0x7001377d1c` | constructor stub: table `+0x318` into `+0x0`, stores `x1` at `+0x18` | I |
| `0x7001377d40` | node update via `+0x268` vtable, tails `f_70013779d0` | I |
| `0x70013784a4` | indexes table `+0xc18` by `+0x1c`, updates via `f_70013b3fa0` | I |
| `0x700137854c` | constructor stub: table `+0x348` into `+0x0`, clears `+0x10`..`+0x40` | I |
| `0x7001378574` | checks `+0x10` positive then calls `f_700137864c` | I |
| `0x700137864c` | samples with 0.25 weight via `f_700137893c` then updates nodes | I |
| `0x700137893c` | angle interpolation using acosf and `f_70013eebbc` | I |
| `0x7001378f40` | constructor stub: table `+0x378` into `+0x0`, clears `+0x10` | I |
| `0x7001378f58` | stores pointer at `+0x18`, conditionally writes `+0x8` | I |
| `0x7001378f6c` | if index at most `0x1a`, applies table `+0xc18` entry via `f_70013b4120` | I |
| `0x700137909c` | bounds-checks index against `0x1a` then calls `f_7001379180` | I |
| `0x7001379180` | builds rotation from sinf/cosf into a transform | I |
| `0x70013798d0` | checks `+0x8` positive then calls `f_7001378f6c` and `f_700137909c` | I |
| `0x7001379b60` | builds matrices via `f_70013ea2d0` from `f_70012ef5e8` result | I |
| `0x700137a160` | compares two floats within 1e-5, blends via `f_70012ef5e8` | I |
| `0x700137a520` | sets up animation blend and calls `f_70013872d4` | I |
| `0x700137a6fc` | tears down sub-objects at `+0x128` and `+0x120` via `f_700137ad50` | I |
| `0x700137ad50` | replaces owner pointer `+0x0` and releases old via `f_70013710c0` | I |
| `0x700137adfc` | lazily creates singleton and stores it at global`+0xb10` | I |
| `0x700137ae44` | destroys singleton at global`+0xb10` | I |
| `0x700137ae80` | looks up singleton and parses name and index with atoi | I |
| `0x700137b020` | vtable thunk: loads `+0x0` object, calls `f_7001373f70`, returns 1 | I |
| `0x700137b03c` | constructor: sets `+0x18`=1, `+0x8`=`x1`, links at `+0x10` | I |
| `0x700137b094` | constructor: table `+0xc98` into `+0x0`, `+0x28`=`0xffff`, flags `+0x8` | I |
| `0x700137b0c4` | constructor: sets vtable `+0x0` then calls `f_70013a2f4c`/`f_70013a54f0` | I |
| `0x700137b0f8` | deleting destructor: calls `f_700137b0c4` then operator delete | I |
| `0x700137b11c` | updates 16-bit handle `+0x28` and notifies via `f_70013a5240` | I |
| `0x700137b170` | vtable update: reads `+0x28` handle, memsets, rebuilds via `f_7001374a60` | I |
| `0x700137b5e0` | vtable method: memsets buffer and blends via `f_70013ee870` | I |
| `0x700137baa0` | gated on `+0x1450` at least 1, iterates global`+0xeb0` list | I |
| `0x700137bf90` | memsets `0x1458` bytes and initialises header pointers | I |
| `0x700137bfc8` | constructor: table `+0xcb0` into `+0x0`, `+0x8`=`0x30008` | I |
| `0x700137c00c` | deleting destructor: calls `f_700137bff8` then operator delete | I |
| `0x700137c030` | sets handle `+0x28`, clears `+0x2a`, calls `f_70013a5240` | I |
| `0x700137c064` | resets handle `+0x28` to `0xffff` after `f_70013a54f0` | I |
| `0x700137c094` | sets bit 0 of `+0x2a` and returns table entry for `+0x28` | I |
| `0x700137c284` | vtable update computing aim with acosf, dispatches virtual `+0x50` | I |
| `0x700137cdd4` | writes float constants `0x3edf66f3`/`0xbedf0000` at `+0x20` and `+0x28` | I |
| `0x700137ce34` | initialises default transform constants at `+0x1c`/`+0x2c`/`+0x3c`/`+0x44` | I |
| `0x700137cecc` | same constant init, clears `+0x8`/`+0xc`/`+0x70` | I |
| `0x700137cf60` | stores `+0x70` pointer and `+0x80` count, allocates arrays | I |
| `0x700137d040` | frees array `+0x78` and clears its count `+0x80` | I |
| `0x700137d070` | returns true when `+0x0` null or `+0x8` lacks flag `0x30` | I |
| `0x700137d090` | tests flag `0x30` of `+0x8` and reports node liveness | I |
| `0x700137d0d8` | copies float pair into `+0x5c`/`+0x6c`, gated by global `+0xff0` | I |
| `0x700137d1dc` | sets -1.0f at `+0x64`/`+0x6c` when state bits clear | I |
| `0x700137d290` | large blend: memcpy plus `f_700137d8a0` and `f_70013ea2d0` | I |
| `0x700137d8a0` | builds transform via `f_70013ea2d0` then `f_70013ee578` | I |
| `0x700137dae0` | pose blend chain via `f_70013eeb80` and `f_700137e8e0` | I |
| `0x700137e0d0` | writes vector result from `f_70013eae8c` and `f_70013eafc8` | I |
| `0x700137e490` | combines globals `+0xbd0`/`+0xbe8` data via `f_700137e8e0` | I |
| `0x700137e8e0` | angle between vectors via acosf then `f_70013f1200` | I |
| `0x700137ea70` | constructor filling `+0x0`..`+0x50`, copies float from `+0x8` | I |
| `0x700137eab8` | constructor with same field init as `f_700137ea70` | I |
| `0x700137eb00` | constructor copies three floats from `x2` to `+0x40`, stores `+0x50` | I |
| `0x700137eb48` | constructs two field records at `+0x0` and `+0x70`, tails `f_700137eb74` | I |
| `0x700137eb74` | initialises two records, clears `+0x60` and `+0x1e8` | I |
| `0x700137ed10` | fills `+0x19c` with 3.14 constant and allocates arrays | I |
| `0x700137eeb0` | copies 16-byte fields from `+0x50` into `+0x8`/`+0x20`/`+0x30`, clears `+0xd8` | I |
| `0x700137f0a8` | frees pointer `+0x290` and clears count `+0x298` | I |
| `0x700137f0d8` | tests state bits `0xc0`/`0x1800` against `+0x108`/`+0x110` pointers | I |
| `0x700137f10c` | returns whether `+0x178` has bits `0xc0` and `+0x108` set | I |
| `0x700137f124` | returns whether `+0x178` has bits `0x1800` and `+0x110` set | I |
| `0x700137f13c` | returns bits 6 and 7 of `+0x178` after checking `+0x108` | I |
| `0x700137f198` | compares against -988.0f and calls `f_70013f060c`/`f_70013f0684` | I |
| `0x700137f498` | returns pointer at this`+0x240` (base`+0x130`, then `+0x110`) | I |
| `0x700137f4a8` | returns this`+0x13c` address | I |
| `0x700137f4b0` | returns this`+0xec` address | I |
| `0x700137f4b8` | compares floats `+0x164` over `+0x168`, returns bool | I |
| `0x700137f4d0` | compares `+0x170` over `+0x174`, also returns `+0x188`/`+0x198`/`+0x19c` | I |
| `0x700137f500` | returns this`+0x18c` address | I |
| `0x700137f508` | copies five 16-byte fields at `+0x21c`..`+0x25c` to outputs | I |
| `0x700137f548` | returns byte at this`+0x3e0` (base`+0x1d0`, then `+0x210`) | I |
| `0x700137f558` | gated by global `+0xcb0`, runs `f_700137eeb0` and `f_700137f198` | I |
| `0x700137f7d0` | clears state bits `0x1240` (mask `0xdebf`) at `+0x178` | I |
| `0x700137f860` | calls `f_700137eeb0` with zero vector when global `+0xff0` clear | I |
| `0x700137f8e4` | clears `+0x110` and bits `0x1800`, zeroes `+0x16c`..`+0x174` | I |
| `0x700137f918` | dispatches to `f_700137fa60`, `f_700137ffac`, `f_700137fbdc` by state | I |
| `0x700137fa60` | blends toward 1.0 based on `+0x168`, calls `f_70013815f8` | I |
| `0x700137fbdc` | angle-blend update calling `f_70013805f0`, `f_700138082c`, `f_7001380b54` | I |
| `0x700137ffac` | larger angle-blend path using bits `0xc0` and `f_70013805f0` | I |

</details>
<details>
<summary><code>0x7001380000</code> – <code>0x70013bffff</code> · 524 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70013805f0` | tests magnitude under 1e-5, calls `f_70013ec458`/`f_70013ec4c4` | I |
| `0x700138082c` | returns 1 unless `+0x218` set, otherwise acosf blend | I |
| `0x7001380b54` | compares magnitude of `x1` with 1e-5 then calls `f_7001380d58` | I |
| `0x7001380c60` | calls `f_70013812e0` on `+0x70` with zero args | I |
| `0x7001380d58` | transforms matrices from `+0x50` source, writes back `+0x20`/`+0x30` | I |
| `0x70013812e0` | matrix copy/transform from `+0x50` writing `+0x0` and `+0x10` | I |
| `0x70013815f8` | gated on `+0x110` and bit `0x1800`, calls `f_70013ec458` | I |
| `0x7001381914` | gated on bit `0x20` of `+0x178`, calls `f_70013eb9ec`/`f_70013eb484` | I |
| `0x7001381f68` | main matrix compose using `f_70013eb9ec` and `f_70013eb484` | I |
| `0x7001382aa0` | calls `f_700137f918` then `f_7001381f68` | I |
| `0x7001382ed0` | constructs four records at `+0x10`/`+0x2b0`/`+0x550`/`+0x7f0` | I |
| `0x7001382f24` | destroys four records and frees `+0xa90` | I |
| `0x7001382f64` | clears byte at global`+0xff0` and qword at `+0x1fe8` | I |
| `0x7001382f80` | toggles global byte `+0xcb0`, returns whether previous was 0 | I |
| `0x7001382fa4` | sets owner `+0x0`, builds transform lists via `f_700137ed10`/`f_700137cf60` | I |
| `0x70013831a4` | sets `+0x18c`/`+0x190` and calls `f_700137eeb0` from `+0x110` | I |
| `0x7001383244` | per-frame update: `f_700137f918` then `f_700137d290`, tail on `+0x550` | I |
| `0x70013836fc` | frees `+0x8` buffer and clears `+0x0` pair | I |
| `0x7001383734` | frees allocation at `+0x8` minus 8, zeroes `+0x0` | I |
| `0x7001383770` | copies 7 characters into `+0x280`, NUL at `+0x287` | I |
| `0x700138379c` | returns this`+0x160` address | I |
| `0x70013837a4` | constructor: sets `+0x0` table, calls `f_7001351af0`/`f_7001351ce0`, `+0x288` | I |
| `0x7001383878` | constructor: table `+0x0`, calls `f_70013838b0` then `f_7001351e50` | I |
| `0x70013838b0` | tears down `+0x268` virtual objects and frees `+0x248` | I |
| `0x70013839a0` | deleting destructor: calls `f_7001383878` then operator delete | I |
| `0x7001383d14` | dispatches virtual at `+0x268` with 1.0f via `f_7001354450` | I |
| `0x7001383d98` | virtual dispatch on `+0x268` then tail-call slot `+0x30` | I |
| `0x7001383df0` | walks linked record list updating `+0x0`, tails `f_7001384894` | I |
| `0x7001384134` | gated on positive float, calls `f_7001384a1c` and `f_7001385198` | I |
| `0x7001384324` | thread-aware update calling `GetCurrentThread` and `f_700135bf00` | I |
| `0x7001384894` | resolves thread-local `+0xe20` via `nn::os::GetCurrentThread` | I |
| `0x700138497c` | gated on bit `0x80` of `+0x264` and bit 8 of `+0x105` | I |
| `0x7001384a1c` | large node update calling `f_70013a5f70` and `f_70013a3a80` | I |
| `0x700138511c` | compares `f_70013a4e98` result with `x19` then calls `f_70013a4340` | I |
| `0x7001385198` | virtual dispatch at `+0x268`, then calls `f_7001350c24` | I |
| `0x70013852d0` | loads PS4 Animation `AuxiliaryNodes`.txt, builds node table | C |
| `0x70013854dc` | sets readiness flag global`+0xc60` to 1, tails `f_7001353888` | I |
| `0x7001385510` | sets mode 2 at global`+0xde8` and initialises allocator | C |
| `0x7001385770` | iterates array at `x21`, calling `f_70013540f4` per entry | I |
| `0x7001385830` | shutdown: tears down four subsystems and frees buffers | I |
| `0x70013858f0` | thread-aware dispatch gated by flags `+0xc60`/`+0xde0` | I |
| `0x7001385a9c` | forwards `+0x48`->`+0x28` object to `f_70012ef228`, else `f_7001355f98` | I |
| `0x7001385ae8` | stores `x8` at `+0x0`, compares `x1` with 0.0427f, tails `f_7001356518` | I |
| `0x7001385b5c` | same 0.0427f test, calls `f_7001350c68`, tails `f_7001356518` | I |
| `0x7001385be0` | dispatches virtual at `+0x268` then calls `f_70013745ac` | I |
| `0x7001385ca8` | dispatches virtual slot `+0x20` on the object at `+0x268` | I |
| `0x7001385d1c` | dispatches `+0x268` virtual then tails `f_7001355c18` | I |
| `0x7001385d88` | calls `f_7001346e24` and `f_700134a054` with three saved args | I |
| `0x7001385e20` | reads word at `+0x0`, calls `f_700135c864` when non-zero | I |
| `0x7001385e90` | guards on `LD32[x19]` then tails `f_70013488b8` | I |
| `0x7001385ef8` | dispatches `+0x268` then virtual slot `+0x30` on `+0x10` | I |
| `0x7001385f50` | dispatches `+0x268` then tails `f_700135536c` and `f_700135c4bc` | I |
| `0x7001385fc8` | dispatches `+0x268` then tails `f_700135c574` and `f_700135d14c` | I |
| `0x7001386044` | sets byte at `+0xdd0` and clears byte at `+0xdd0+0x60` | I |
| `0x700138606c` | dispatches `+0x268` then calls `f_700137d0d8` and `f_70013742c0` | I |
| `0x70013860f4` | dispatches `+0x268` then tails `f_700135d178` and `f_7001355d58` | I |
| `0x7001386174` | follows `+0x58` then `+0x28` then `+0x10` chain, returns field | I |
| `0x70013861a4` | stores two dwords at `+0x258`/`+0x25c` then sets `+0x250` | I |
| `0x70013861f8` | sets `+0x250` from `f_700137ae80` unless a flag bit is set | I |
| `0x7001386244` | tests byte at [obj`+0x10`] then tails `f_700134a570` | I |
| `0x7001386270` | calls `f_70013898c8` when byte at `+0xc48` equals 1 | I |
| `0x700138628c` | dispatches `+0x268`, five helper calls, stores `x1` at `+0x220` | I |
| `0x7001386358` | tests bit 3 of byte `+0x105`, else calls `f_70013576dc` | I |
| `0x70013863c8` | sets bit 28 of the flag word at `+0x264` | I |
| `0x70013863dc` | sets bit 29 of the flag word at `+0x264` | I |
| `0x70013863f0` | clears bits 28 and 29 of the flag word `+0x264` | I |
| `0x7001386404` | sets bit 0 of the flag word at `+0x264` | I |
| `0x7001386630` | reads allocator at `+0xd0`, calls `f_7001389cf0` and `f_700138a1a8` | I |
| `0x7001386720` | allocates `0x10` bytes through `f_7001349790` | I |
| `0x7001386790` | calls `f_7001349790` with three saved args then `f_700134a234` | I |
| `0x7001386830` | reads allocator `+0xd0`, calls `f_7001368e34` and `f_700136a83c` | I |
| `0x700138690c` | loads a pitching animation .xbn file by name | C |
| `0x7001386b68` | creates the animation allocator once, guarded by `+0xdf8` | I |
| `0x7001386c64` | calls `f_700134946c` with type 0xc, else `f_7001348bf8` | I |
| `0x7001386ca4` | tails `f_7001347ca0` after `f_7001346e24` | I |
| `0x7001386f40` | dispatches `+0x268` then `f_70013a60f4` and `f_7001388f74` | I |
| `0x700138700c` | forwards `+0x250` pointer to `f_7001374684` when the flag is clear | I |
| `0x7001387020` | clears bit 2 at `+0x264` then tails `f_70013547a8` | I |
| `0x7001387040` | blends two float4s at `+0x30` using 1.0f and `0x999a` | I |
| `0x70013872d4` | forwards `+0x250` pointer to `f_70013742e0` | I |
| `0x70013872e4` | forwards `+0x250` pointer to `f_7001372c50` | I |
| `0x70013872f4` | stores `x1`, looks up `[x1+0x48]+0x28+0x10` via `f_7001349c7c` | I |
| `0x7001387328` | reads the pointer at `+0x8` and tails `f_7001349ea8` | I |
| `0x700138751c` | frees the buffer at `+0x8` when count `+0x4` non-zero | I |
| `0x7001387554` | frees the buffer at `+0xaa8` and clears the pair | I |
| `0x70013875a8` | frees the buffer at `+0xaa8` and clears the pair | I |
| `0x70013875fc` | allocates `0x20` bytes and pushes it into the list at `+0xb18` | I |
| `0x7001387650` | initialises a container header and allocates its array | I |
| `0x70013876f8` | hash lookup in the table at `+0x808` keyed by `+0x1c` | I |
| `0x7001387750` | resizes the array at `+0xb10` when the sizes differ | I |
| `0x7001387890` | scans the array at `+0xb18` selecting entries by key | I |
| `0x7001387be0` | allocates a `0x18`-byte object, zeroes `+0xd88`, sets `+0xd90`=`0x14` | I |
| `0x7001387c70` | destroys and frees the list at `+0x940` | I |
| `0x7001387eb0` | compares a name in list `+0x940` with strlen and memcmp | I |
| `0x7001387f90` | walks the structure at `+0xd88` and copies fields | I |
| `0x70013880d0` | destroys and frees the list at `+0x950` | I |
| `0x7001388490` | searches the hash table at `+0x950`, returns key slot `+0x18` | I |
| `0x70013885b0` | releases the node at `+0x950`, calls `f_700000e650` | I |
| `0x7001388630` | inserts a string into a vector, shifting with memmove | I |
| `0x7001388830` | grows a vector and reallocates its storage | I |
| `0x7001388940` | builds a hash map keyed by `x8`*1000+`x9`, `__next_prime` sizing | I |
| `0x7001388cf0` | rehashes the hash table: new storage, frees old | I |
| `0x7001389018` | forwards virtual slot at `+0x9a0` or returns `+0x374` | I |
| `0x7001389048` | forwards virtual slot at `+0x9a8`, default `+0xc70` | I |
| `0x7001389120` | forwards a virtual call through `+0x9d0` then `+0x9d8` | I |
| `0x7001389150` | frees the child list at `+0x0` then virtual-dispatches `+0x30` | I |
| `0x70013891e0` | destroys elements of the list at `+0x0`, virtual-dispatches `+0x30` | I |
| `0x7001389310` | waits on the job flags at `+0xe60`, yielding the thread | C |
| `0x7001389510` | runs the job over `+0xe90`..`+0xea8` then `f_70013999b0` | I |
| `0x7001389734` | dispatches virtual slots on `x21`, reads `+0xea8` | I |
| `0x70013897f0` | spins yielding the thread while byte `+0xa80` is set | C |
| `0x7001389828` | stores a value at `+0xe88` and signals the condition | C |
| `0x7001389880` | sets the byte flag at `+0xe78` and signals the condition | C |
| `0x70013898c8` | sets the byte flag at `+0xe80` and signals the condition | C |
| `0x7001389910` | waits on flags `+0xe78`/`+0xe80`, tail `f_70000001d0` | I |
| `0x7001389c60` | initialises the object and registers it at `+0xec0` | I |
| `0x7001389cf0` | lazily creates the object stored at `+0xbc8` | I |
| `0x7001389d40` | one-time constructs a `0x40`-byte static from `+0xaa8`/`+0xcb0` | I |
| `0x7001389f20` | destroys and frees the object at `+0xbc8` | I |
| `0x7001389f60` | memsets `0x1000` bytes to `0xff` then builds animation state | I |
| `0x700138a1a8` | branches on `x3` vs `0x18` then calls `f_700138a3d0` | I |
| `0x700138a3d0` | dispatches on type word `+0x18`, passes `+0x8` to `f_700138a600` | I |
| `0x700138a5cc` | advances an index into the table at `+0x2c` bounded by `+0x28` | I |
| `0x700138a600` | reads the index at `[x1]` and writes 16-bit frame entries | I |
| `0x700138a830` | frees the array at `+0x8`, destroying its elements | I |
| `0x700138a94c` | bounds-checks index `x1` against `0x28`, dispatches table `+0xed0` | I |
| `0x700138a9b4` | writes constant floats `0x3d088889` and `0xc4770000` at `+0x8` | I |
| `0x700138a9d0` | compares the `f_70013a4d4c` result with `0x2930c`, returns flag | I |
| `0x700138aa24` | computes an interval from `f_70013a4d4c` against `0x2930c` | I |
| `0x700138acf8` | virtual call slot `+0x70` then `f_70003c8cb0` and `f_70012ef228` | I |
| `0x700138aed8` | large pose blend applying `f_700138a94c` and `f_70013eafc8` | I |
| `0x700138b324` | matches type nibbles at `[x1]` and `[x19]`, tails `f_7000574c40` | I |
| `0x700138b5f8` | scales two float4 vectors in place | I |
| `0x700138b674` | zeroes a `0x28`-byte struct and stores `x8` at `+0x24` | I |
| `0x700138b69c` | initialises a `0x38`-byte struct with type 1 | I |
| `0x700138b6c4` | guards on byte `+0x3a` then evaluates the pose via `f_700138aed8` | I |
| `0x700138b7d4` | copies a `0xa6`-byte state struct including byte flags | I |
| `0x700138b900` | zeroes a `0x2a0`-byte struct, sets type 4 at `+0x0` | I |
| `0x700138b930` | interpolates between two keyframes with a float subtract | I |
| `0x700138bcd4` | builds a 2-entry keyframe list with memcpy, type 2 | I |
| `0x700138bfe0` | initialises a struct with type 3 at `+0x0` | I |
| `0x700138c000` | stores a 7-byte name at `+0x44` and id at `+0x40` | I |
| `0x700138c064` | tests whether the type at `+0x18` lies in 6..9 | I |
| `0x700138c088` | tests whether the type at `+0x18` lies in 0xa..0xd | I |
| `0x700138c0a4` | copies a 7-byte name to the buffer at `+0x8` | I |
| `0x700138c0d0` | walks list at `+0x20` computing a division, calls `f_70013ea9fc` | I |
| `0x700138c620` | builds a pose from float4 at `+0x30`/`+0x38` into `+0x8` | I |
| `0x700138cab0` | vtable slot 8: copies name from `+0x14`, fills via `f_700138cd94` | I |
| `0x700138cd94` | switch on low nibble of `[x1]` builds the entry, memcpy | I |
| `0x700138cfa0` | copies the 7-byte name at `+0x44` and the id at `+0x40` | I |
| `0x700138d1f4` | calls `f_700138cd94` then masks the type nibble at `+0x0` | I |
| `0x700138d360` | walks the array at `+0x20` accumulating 16-bit entries | I |
| `0x700138d470` | returns the entry at `+0x20` in *`x1` after a type check | I |
| `0x700138d5c0` | computes a float from the packed field word at [`+0x20`] | I |
| `0x700138d7d0` | converts pointer fields at `+0x20`/`+0x28` to self-relative offsets | I |
| `0x700138d7f0` | sets `+0x38` and converts `+0x20`/`+0x28` offsets back to pointers | I |
| `0x700138d830` | iterates children at `+0x20` calling `f_700138b6c4`, virtual `+0x20` | I |
| `0x700138d980` | vtable slot 4: rebuilds all pose tracks after memset | I |
| `0x700138def8` | walks the object at `+0x38` dispatching vtable slot `+0x28` | I |
| `0x700138e2b0` | if flag byte `+0x4d` set, samples keyframes via `f_700138bcd4` | I |
| `0x700138e718` | creates a track with length `0x3c` and flags 4,1 | I |
| `0x700138ead8` | zeroes `0x250` bytes and copies a track block | I |
| `0x700138f320` | iterates the array at `+0x20` computing per-element values | I |
| `0x700138f6e0` | walks array at `+0x20` with weights `0x13`/`0x42`, writes `+0xf0` | I |
| `0x700138f834` | clears fields, sets -1.0f at `+0xb4`, calls `f_700138c620` | I |
| `0x700138fc7c` | dispatch slot `+0x188` on `+0x38` then `f_700138fd74` | I |
| `0x700138fd74` | creates a `0x3c`-long track and applies `f_700138a94c` | I |
| `0x7001390154` | if bit 0 of `+0x36` clear, evaluates with `f_7001385ae0` | I |
| `0x7001390260` | checks float at `+0x50` positive then applies `f_7001385acc` | I |
| `0x7001390368` | builds a request with id `0x5d` and calls `f_7001385acc` | I |
| `0x70013904a0` | walks nodes by kind byte `+0x1` collecting values into `+0xb0` | I |
| `0x7001391034` | if the float at `+0x54` is positive, builds pose entries | I |
| `0x7001391418` | fills a `0x3c`-length track with 4 sub-channels | I |
| `0x7001391b80` | creates a `0x3c` track, writes -1 sentinels at `+0x1c`/`+0x24` | I |
| `0x7001391e70` | converts a float with the scale at `+0xdd8`, clamps to `0x3fffff` | I |
| `0x7001391eb0` | branches on kind byte `+0x1` (`0x17`/`0x18`), tails `f_70013931d8` | I |
| `0x7001392340` | copies curve data at `+0x10` via `f_700139b870`, masks `+0x28` | I |
| `0x7001392480` | samples floats at `+0x110`/`+0x114` and memcpys the result | I |
| `0x70013927d4` | composes several curve evaluations into the outputs | I |
| `0x7001392b20` | tests flag bits at `+0x4` then evaluates via `f_70013927d4` | I |
| `0x7001392c74` | evaluates curves with flag arguments 0 and 1 | I |
| `0x7001392dc4` | reads a 16-bit pair at `+0x28` and evaluates curve pairs | I |
| `0x70013931d8` | calls `f_7001392dc4` then finishes with `f_700139cd20` | I |
| `0x7001393380` | initialises a `0x28`-byte descriptor with `x8` at `+0x10`/`+0x24` | I |
| `0x7001393480` | initialises a `0x44`-byte descriptor with `x8` at three offsets | I |
| `0x70013937a0` | reads packed index at `+0x4`, scale at `+0x530`, tails `f_7001393894` | I |
| `0x7001393894` | large curve sampler emitting values via `f_700139cd20` | I |
| `0x7001394144` | classifies kind byte `+0x1` in `0x10`..`0x1b`, calls `f_7001394250` | I |
| `0x7001394250` | unpacks three 22-bit indices from `+0x18` and scales | I |
| `0x70013942c0` | rebases the packed offset at `+0x4` when `x1` is in range | I |
| `0x700139430c` | returns base pointer plus the offset at `+0x4`, or null | I |
| `0x7001394328` | handles kinds `0x15`..`0x18`, returns a scaled 16-bit value | I |
| `0x70013943fc` | handles kinds `0x15`..`0x18` then calls `f_70013f1050` | I |
| `0x70013945b8` | zeroes a `0x100`-byte struct and sets kind `0x10` | I |
| `0x7001394604` | zeroes `0x1e4` bytes and sets kind `0x11` | I |
| `0x7001394640` | samples the curve into outputs with the float helpers | I |
| `0x70013949d4` | zeroes a `0x8c`-byte struct and sets kind `0x13` | I |
| `0x7001394a10` | evaluates a blend and negates the three float outputs | I |
| `0x7001394d4c` | zeroes `0x118` bytes and sets kind `0x12` | I |
| `0x7001394d80` | large curve evaluation writing the float outputs | I |
| `0x7001395380` | evaluates a curve and clamps the result | I |
| `0x70013955a4` | samples using the 16-bit count at `+0xc`, branch on `+0x0` | I |
| `0x7001395a0c` | samples the curve using the 16-bit value at `+0x12` | I |
| `0x7001395ae8` | converts a float into the scaled 16-bit value at `+0x12` | I |
| `0x7001395bd0` | zeroes a small struct and sets kind `0x15` | I |
| `0x7001395bf0` | large evaluation path for one curve kind | I |
| `0x7001396310` | packs two 32-bit outputs and tails `f_70013a9440` | I |
| `0x70013963c8` | samples the curve and packs the two outputs | I |
| `0x700139659c` | zeroes a `0xc0`-byte struct and sets kind `0x16` | I |
| `0x70013965d8` | zeroes a `0x30`-byte struct and sets kind `0x1a` | I |
| `0x70013965f4` | scales by 65535.0f and calls `f_700139b780` | I |
| `0x7001396820` | zeroes a `0xd0`-byte struct and sets kind `0x1b` | I |
| `0x7001396860` | initialises a `0x3c`-byte struct with byte 1 at `+0x0` | I |
| `0x7001396884` | evaluates three curves with indices 3, 2, 1 | I |
| `0x7001396b40` | evaluates the spline at `+0xc0`, stores 16-bit at `+0x18` | I |
| `0x70013970d4` | evaluates curve values then calls `f_70013f1200` | I |
| `0x7001397388` | large curve evaluation via `f_70013f1200` and `f_70013f1700` | I |
| `0x7001397824` | zeroes a small struct and sets 16-bit kind 2 | I |
| `0x7001397840` | initialises a struct with byte kind 3 at `+0x0` | I |
| `0x700139785c` | sets byte `+0x1c`, ORs flag 2, calls `f_7001396b40` | I |
| `0x7001397a74` | allocates a `0x1e4`-byte curve entry and evaluates it | I |
| `0x7001397bf4` | clears the high index bits at `+0x4`, optional `f_70013583e4` | I |
| `0x7001397d80` | allocates a kind `0x13` entry and evaluates it | I |
| `0x7001397f24` | allocates a kind `0x12` entry and evaluates it | I |
| `0x70013983b0` | builds and evaluates a kind `0x15` curve entry | I |
| `0x7001398680` | builds a kind 2 entry and evaluates `f_7001396b40` | I |
| `0x70013989e0` | evaluates a curve entry, stores a 16-bit count at `+0xe` | I |
| `0x7001398f5c` | evaluates a curve entry then calls `f_7001397bf4` | I |
| `0x7001399234` | indexes the pointer array at `+0x8` by `+0x30`, tails `f_7001386348` | I |
| `0x7001399270` | evaluates a kind `0x10` entry, stores 16-bit value at `+0xe` | I |
| `0x7001399430` | builds a kind `0x1a` entry and evaluates `f_70013965f4` | I |
| `0x70013998ac` | builds a kind `0x1b` entry and evaluates it | I |
| `0x700139999c` | zeroes *`x1` then tails `f_70013999b0` | I |
| `0x70013999b0` | main curve dispatcher: switches on the kind byte | I |
| `0x700139aa40` | compares curve kinds `0x16`/`0x1a` and a byte at `+0xbd8` | I |
| `0x700139ab40` | reads a packed float index from `[x0+0x18]+0x4` | I |
| `0x700139acf0` | multiplies the packed index at `+0x20` by the scale at `+0x530` | I |
| `0x700139ad2c` | returns the scale for the packed index at `+0x20`, else 0 | I |
| `0x700139ad70` | constructs a curve object by kind via the `+0xb48` jump table | I |
| `0x700139b1a0` | searches against the scale at `+0xdd8`, writes two outputs | I |
| `0x700139b2b8` | constructs a curve via `f_700139ad70` and returns its scaled value | I |
| `0x700139b414` | sets -1.0f at `+0x8` and rebases `+0x18`/`+0x20` offsets | I |
| `0x700139b440` | rebases the offsets at `+0x18`/`+0x20` into pointers | I |
| `0x700139b540` | collects entries from `+0x18`, calls `f_7001394144`, frees | I |
| `0x700139b614` | returns 0.5*sin(pi*x) (vtable slot 6) | I |
| `0x700139b640` | computes cosf envelope then stores packed byte limits at `+0x1c` and `+0x24` | I |
| `0x700139b6f0` | zero-initialises fields `+0x10` to `+0x60` and stores `0x1b` at `+0x5c` | I |
| `0x700139b780` | repacks the header words at `+0x0`/`+0x8`/`+0xc` into the output object | I |
| `0x700139b870` | sign-extends a 12-bit field from `x1` and converts it to float | I |
| `0x700139b9a8` | decodes a 22-bit signed field from `x1` into floats | I |
| `0x700139bcb8` | runs three SIMD helpers then multiplies two float pairs at `+0x28` | I |
| `0x700139bd70` | blends pose data through `f_70013f1700`, `f_70013f1200` and `f_70013f1950` | I |
| `0x700139c2a0` | second pose blend using the same `f_70013f1` helper trio | I |
| `0x700139c7d0` | third pose blend variant through `f_70013f1700`/`f_70013f1200`/`f_70013f1950` | I |
| `0x700139cd20` | loops count at `+0x5c` calling `f_700139cde8` for each index | I |
| `0x700139cde8` | updates one entry of the `+0x8` array via six helper calls | I |
| `0x700139d1e0` | writes the `+0x64` value into the `+0x8` bone then tails `f_70013acf20` | I |
| `0x700139d32c` | forwards to `f_70013acf20` with a pointer to `+0x10` | I |
| `0x700139d33c` | tests flags at `x1+0x2b0` via `f_700137f0d8` then updates state | I |
| `0x700139da38` | reads two floats from `x1+0x2b0` and stores halves at `+0x44` | I |
| `0x700139dc1c` | same two-float read from `x1+0x10`, stores halves at `+0x62` | I |
| `0x700139de00` | sets up temporary state and calls `f_700139e0fc` and `f_700139e484` | I |
| `0x700139e0fc` | initialises the output struct at `x1` and reads table at `+0x760` | I |
| `0x700139e484` | second variant: initialises the struct and calls `f_700139f95c` | I |
| `0x700139e7e8` | drives both pose variants, calling `f_700139edf4` and `f_700139f4a4` | I |
| `0x700139edf4` | compares byte `+0x11` of two objects and early-outs | I |
| `0x700139f4a4` | compares byte `+0x12` of two objects and stores the result byte | I |
| `0x700139f6f4` | scales the uint16 at `+0x2a` by 0.002 then takes sqrtf | C |
| `0x700139f95c` | same 0.002 scaling and sqrtf using the uint16 field at `+0x48` | C |
| `0x700139fbc4` | caches sub-objects from `+0xaa8` and `+0xfc8` into `+0x78` and `+0xa0` | I |
| `0x700139fc84` | frees the buffer at `+0x70` and clears the range at `+0x68` | I |
| `0x700139fd20` | teardown: clears fields `+0x38` to `+0x68` and frees pool blocks | I |
| `0x70013a07f0` | resets `+0x4` and re-registers buffers through the `f_7000536` pool calls | I |
| `0x70013a0980` | searches the array at `+0x70` by id `x1`, returns entry fields | I |
| `0x70013a09c4` | sets flag `+0xbc` when the global at `+0x568` is at least 13 | I |
| `0x70013a09e4` | caches objects from `+0xaa8` and `+0xcb0` then starts at `x1+0x7f` | I |
| `0x70013a0aa4` | guard on `+0x38` then blend via `f_7001397d80` and `f_7001397f24` | I |
| `0x70013a0bfc` | guarded blend calling `f_700135aeb4`, `f_7001399270` and `f_70013989e0` | I |
| `0x70013a0dcc` | third guarded blend variant calling `f_700135aeb4` and `f_7001398680` | I |
| `0x70013a0f40` | returns 1 early when `+0x38` is zero, else applies `f_70013999b0` | I |
| `0x70013a10f0` | virtual call through `+0x30` when the `+0x48` count is set | I |
| `0x70013a1260` | array insert or resize using operator new[] and free | C |
| `0x70013a1490` | large frame update calling `f_700138f320`, `f_7001391034` and `f_70013a1b20` | I |
| `0x70013a1b20` | null-checks `x1`, reads `+0x230` and calls six evaluation helpers | I |
| `0x70013a1dbc` | sibling of `0x70013a1b20` processing another body with the same callees | I |
| `0x70013a1fe0` | guarded call to `f_7001397fd8` using the table at `+0xfe0` | I |
| `0x70013a21c0` | memset plus pool calls rebuild the container at `+0x78` | C |
| `0x70013a28c0` | iterates the `+0x38` entries writing the array pointer at `+0x70` | I |
| `0x70013a2a5c` | compares uint16 fields `+0x0`/`+0x2` against 12345 and 27 | I |
| `0x70013a2ac0` | walks the table at `+0x40`/`+0x70` and returns the `+0xc40` global | I |
| `0x70013a2f60` | reallocates the buffer at `+0x78` unless `+0x58` equals `0x28a` | C |
| `0x70013a30a4` | constructor: clears `+0x78`, links `+0xcb0` and fills `+0x160` | I |
| `0x70013a31c0` | destroy path: dispatches `+0x160` slot `0x20` then calls `f_700139fd20` | I |
| `0x70013a32ac` | destroys the global object at `+0xc40` and clears its pointer | I |
| `0x70013a32f0` | resets state: calls `f_7001389910` then a virtual method at `+0x160` | I |
| `0x70013a34f0` | virtual call on the `+0x160` object then calls `f_7000559c3c` | I |
| `0x70013a3580` | looks up BALLWU1 via `f_700139fe50` then calls `f_70013a2f60` | I |
| `0x70013a3770` | resets the sub-object at `+0x98` after a virtual call | I |
| `0x70013a37b8` | calls `f_70013a0aa4` when the `+0x3e8` flag is set | I |
| `0x70013a38d0` | virtual call on `+0x160` and returns the float result | I |
| `0x70013a392c` | calls `f_70013a0bfc` when the flag at `+0x3e8` is set | I |
| `0x70013a3a80` | calls the `f_70013a0dcc` pose variant behind the `+0x3e8` flag | I |
| `0x70013a3be4` | blend variant calling `f_700135aeb4` and `f_70013983b0` | I |
| `0x70013a3dec` | blend variant calling `f_700139acf0` and `f_7001399430` | I |
| `0x70013a4008` | blend variant calling `f_700139acf0` and `f_70013998ac` | I |
| `0x70013a41d0` | virtual forward when the `+0x3e8` flag and the `+0x88` pointer are set | I |
| `0x70013a4340` | calls `f_700138aa1c` guarded by the `+0x3e8` flag and `+0x88` pointer | I |
| `0x70013a4528` | double virtual dispatch on the object at `+0x160` | I |
| `0x70013a4578` | virtual call then returns the constant 1 | I |
| `0x70013a45e0` | virtual dispatch then calls `f_70013999b0` and `f_70013acf20` | I |
| `0x70013a46e4` | forwards to `f_70013a10f0` after a virtual dispatch | I |
| `0x70013a4750` | tail-calls `f_700139b540` with the `+0x90` and `+0x230` keys | I |
| `0x70013a47b0` | null-guarded tail call to `f_700138c0d0` via `+0x90` and `+0x50` | I |
| `0x70013a47d4` | virtual call through `+0x160` and returns its result | I |
| `0x70013a4880` | virtual dispatch then checks the `+0x90` pointer of `x20` | I |
| `0x70013a4900` | iterates entries and calls `f_70013a1490` for each one | I |
| `0x70013a4ba0` | applies `f_70013897f0` and the `f_700138c09c`/`f_700138c0a4` pair | I |
| `0x70013a4d4c` | virtual dispatch then reads the `+0x88` pointer | I |
| `0x70013a4dc0` | virtual dispatch then forwards on the `+0x88` sub-object | I |
| `0x70013a4e98` | indexes a table by the `+0x88` field and returns the entry | I |
| `0x70013a4ed0` | virtual dispatch then forwards on the `+0x90` sub-object | I |
| `0x70013a4fb0` | virtual call through `+0x160` then updates state from caller data | I |
| `0x70013a5118` | returns the float at `+0x90` to `+0x10`, or zero when null | I |
| `0x70013a5130` | virtual dispatch then calls `f_700138d470` on the `+0x90` object | I |
| `0x70013a51e4` | virtual dispatch and tail forward through the `+0x160` object | I |
| `0x70013a5240` | virtual dispatch then rebuilds buffers via `f_70013a2f60` with new[] | I |
| `0x70013a54f0` | virtual call through `+0x160` followed by a long state update | I |
| `0x70013a5794` | calls `f_7001389910` then `f_70013a1fe0` plus two small helpers | I |
| `0x70013a58a0` | guarded by the `+0x3e8` flag, calls `f_700138a9d0` | I |
| `0x70013a5978` | reads `+0xa80` and `+0xa88` then calls `f_70013a1260` | I |
| `0x70013a5b50` | common virtual dispatch wrapper on the `+0x160` object | I |
| `0x70013a5c00` | second common virtual dispatch wrapper with one argument | I |
| `0x70013a5ca4` | rebuilds the container: `f_70013a21c0` then `f_70013a28c0` | I |
| `0x70013a5d90` | virtual dispatch then `f_700139ab40`, tails `f_700012d020` | I |
| `0x70013a5e88` | lazily creates a thread and stores it at `+0xe20` | C |
| `0x70013a5f70` | returns 1 when the global pointer at `+0xc40` is non-null | I |
| `0x70013a5f88` | allocates `0x178` bytes, memsets it and stores globals | C |
| `0x70013a6044` | tail-calls `f_70013a3580` with the global fetched from `+0xf88` | I |
| `0x70013a6058` | virtual dispatch wrapper around `f_700139fd20` | I |
| `0x70013a60a8` | one-shot flag at `+0x3e8` then calls `f_70013a32f0` | I |
| `0x70013a60f4` | returns a float through `+0xf88` when the `+0x3e8` flag is set | I |
| `0x70013a6180` | combines byte flags at `+0x88` and `+0x6d8` then calls `f_70013a5794` | I |
| `0x70013a61f8` | moves a byte flag from `+0x88` to `+0x6d8` and clears the source | I |
| `0x70013a6218` | moves the flag from `+0x6d8` back to `+0x88` and returns `+0x3ec` | I |
| `0x70013a6248` | guarded update using the `+0xf98` flag and the `+0xf90` table | I |
| `0x70013a63b0` | runs only when the flag at `+0x3f5` is set | I |
| `0x70013a6504` | compares the `+0x6c8` float with 0.75 and tails `f_7001385e20` | I |
| `0x70013a6870` | reads the `+0xf88` global and forwards a virtual call at `+0x160` | I |
| `0x70013a6ad4` | virtual dispatch via the `+0xf88` object, returns it in `x0` | I |
| `0x70013a6b40` | virtual dispatch via the `+0xf88` object, returns a float | I |
| `0x70013a6bac` | virtual dispatch via the `+0xf88` object plus extra state update | I |
| `0x70013a6c58` | reads the float at `+0x3ec` then calls `f_700138d5c0` | I |
| `0x70013a6cf0` | fills the constant table at `+0x404` and zeroes `+0x130` | I |
| `0x70013a6e40` | opens a file: strncpy path then `f_70018c66d0` in rbFS mode | C |
| `0x70013a6f28` | clamped read: checks the offset against `+0x114` then tail-reads | I |
| `0x70013a6f60` | early-outs unless the `+0x130` object has a positive `+0x1c` float | I |
| `0x70013a7200` | decodes from the stream object at `+0x130` gated by `+0x1d4` | I |
| `0x70013a7428` | checks flag bit 5 at `x3+0x9` then calls `f_70013a7200` | I |
| `0x70013a7580` | allocates a `0x48`-byte object, registers it, tails `f_700134e1bc` | C |
| `0x70013a78d8` | destructor: calls `f_70013a77a0` then frees the object | I |
| `0x70013a816c` | destructor: releases the container at `+0x140` then frees | I |
| `0x70013a81c0` | allocates the array of `x1` elements with operator new[] | C |
| `0x70013a8234` | frees the pointer at `+0x8`, else reads the halfword at `+0x10` | I |
| `0x70013a8410` | iterates the linked list at `+0x8` calling `f_70003cc314` | I |
| `0x70013a85f8` | releases members `+0x28` and `+0x30` then clears `+0x28` | I |
| `0x70013a866c` | initialises three `0x14`-byte records at the global `+0xe38` | I |
| `0x70013a86a0` | zero-initialises members and stores 5 at `+0x68` | I |
| `0x70013a86c4` | sets or clears bit 1 of the flags at `+0x4a` | I |
| `0x70013a86e4` | sets or clears bit 2 of the flags at `+0x4a` | I |
| `0x70013a8704` | sets or clears bit 6 of the flags at `+0x4a` | I |
| `0x70013a8724` | sets or clears bit 3 of the flags at `+0x4a` | I |
| `0x70013a8744` | conditionally sets bit 0 of `+0x42` when `+0x30` is set | I |
| `0x70013a875c` | sets or clears bit 11 of the flags at `+0x4a` | I |
| `0x70013a877c` | sets the bit 10 flag then rebuilds the buffer at `+0x50` | I |
| `0x70013a886c` | when flag bit 10 is set, copies `+0x4c` into the `+0x570` global | I |
| `0x70013a8914` | empty body with no operations | H |
| `0x70013a8920` | copies `x1` into the object, allocating via `f_70013a81c0` | I |
| `0x70013a8a00` | constructor: clears members and allocates through `f_70013a81c0` | I |
| `0x70013a8ac0` | guarded tail call to `f_70012ef220` through the `+0x28` pointer | I |
| `0x70013a8ae0` | virtual dispatch then clears the state at `-0x40` | I |
| `0x70013a8bc4` | virtual dispatch and returns the packed float results | I |
| `0x70013a8c2c` | tail-calls `f_70003ce470` with the index at `+0x68` | I |
| `0x70013a8c40` | updates via `+0x70` virtual then `f_7001349448`, tails `f_700012d020` | I |
| `0x70013a8d1c` | lazily creates the thread kept at `+0xe20` | C |
| `0x70013a8e08` | virtual dispatch then calls `f_70013a8ea4` with a stack flag | I |
| `0x70013a8ea4` | starts an animation: writes ids to `+0x4c` and `+0x4e` | I |
| `0x70013a8fd8` | compares the requested anim id with `+0x40` before switching | I |
| `0x70013a90d0` | gated by bit 8 of `+0x4a`, runs three pose updates | I |
| `0x70013a9294` | drives the pose sub-evaluators `f_70013a9c20` through `f_70013abcb0` | I |
| `0x70013a9440` | sets flag bit 2 at `+0x4a` and applies the pose | I |
| `0x70013a9844` | requests pose `0x186a0` then calls `f_70013a9440` | I |
| `0x70013a9900` | clears bit 9 at `+0x1a` then calls six size helpers | I |
| `0x70013a9b20` | validates the animation record then calls `f_70013a9900` | I |
| `0x70013a9c20` | applies one pose channel after the `f_70013a9b20` guard | I |
| `0x70013a9f80` | second pose channel, gated by bit 0 of `+0x4a` | I |
| `0x70013aa2e0` | third pose channel with a `f_70003ce030` pre-step | I |
| `0x70013aa510` | fourth pose channel over the same guard and dump calls | I |
| `0x70013aa740` | larger pose channel using sqrtf behind the `f_70013a9b20` guard | I |
| `0x70013aac30` | sibling of `0x70013aa740`, another sqrtf pose channel | I |
| `0x70013ab110` | large channel: blends via `f_70013f0a80` and `f_7001347fbc` | I |
| `0x70013ab750` | pose channel applying `f_70013ef4a4` after the usual guard | I |
| `0x70013abcb0` | largest channel: sqrtf plus `f_70013eea6c` quaternion blend | I |
| `0x70013ac27c` | drives four channels after a virtual dispatch | I |
| `0x70013ac324` | drives the other four pose channels after virtual dispatch | I |
| `0x70013ac3e0` | copies the pose block with memcpy, size `x8` times four | C |
| `0x70013ac5a4` | wrapper calling `f_70013ac5d0` with an extra argument 1 | I |
| `0x70013ac5d0` | computes and writes a three-float result at `x14` | I |
| `0x70013ac8e0` | returns early when `LD16[x1+0x40]` is zero, else quaternion math | I |
| `0x70013aca20` | second quaternion blend gated by the `+0x40` count | I |
| `0x70013accc0` | virtual dispatch then `f_70012ef228` on the state at `-0x48` | I |
| `0x70013acd80` | virtual dispatch then `f_70012ef228`, returns a float pair | I |
| `0x70013ace20` | calls the virtual method on `+0x10` then `f_70012ef444` | I |
| `0x70013acf20` | common pose commit: memcpy plus `f_70012f0fa0` and `f_70013ed70c` | I |
| `0x70013ad1dc` | releases the reference at `+0xc4008` and clears its flag | I |
| `0x70013ad280` | lazy init: aligns the stack and calls `f_70013ad640` | I |
| `0x70013ad3d4` | bump-allocates a `0x10`-byte record tagged `0x19` | I |
| `0x70013ad46c` | reads the counter at `+0xa4` under the `+0xc4008` lock | I |
| `0x70013ad4cc` | guarded query of the queue at `+0xc4008` | I |
| `0x70013ad5a0` | appends a record to the queue at `+0xc4018` | I |
| `0x70013ad5e8` | bump-allocates a `0x30`-byte record tagged `0x15` | I |
| `0x70013ad640` | zeroes the first `0x70` bytes of the object in 16-byte pairs | I |
| `0x70013ad668` | rewinds the write cursor at `+0x20` by `+0x2c` | I |
| `0x70013ad67c` | copies a record with stride `+0x2c` and advances the cursor | C |
| `0x70013ad6a0` | copies fields from `x1` into `+0x28` through `+0x40` | I |
| `0x70013ad6c8` | stores the pointer at `x1+0x8` into `+0x58` | I |
| `0x70013ad6d4` | stores a pointer at `+0x48` and a count at `+0x50` | I |
| `0x70013ad6e8` | points the cursor at `+0x20` to `+0x80` and sets the end | I |
| `0x70013ad704` | copies `+0x2c` bytes from `x1+0x8`, advancing the cursor | C |
| `0x70013ad720` | copies a record at negative stride from the `+0x20` cursor | C |
| `0x70013ad740` | zero-fills the count(`+0x28`) records of `0x20` bytes | I |
| `0x70013ad778` | inserts a variable-length record: header then payload | I |
| `0x70013ad7c4` | inserts a record whose payload comes from `x1+0x8` | I |
| `0x70013ad810` | walks the count(`+0x28`) records of `0x40` bytes and updates each | I |
| `0x70013add8c` | copies count times `0x40` bytes from `+0x60` to `x1+0x8` | C |
| `0x70013adda4` | indexes the `0x40`-byte record at `+0x60` by id, uses sqrtf | I |
| `0x70013ae0ec` | fills the record at `+0x60`+(id<<6), sets `+0x30` and `+0x38` | I |
| `0x70013ae1a0` | allocates `0x20` bytes per entry at `+0x10` for count `+0x50` | I |
| `0x70013ae320` | copies `0x20` bytes from `+0x70` to `x1+0x8` | I |
| `0x70013ae33c` | copies the count(`+0x50`) times 16 bytes from `+0x68` | C |
| `0x70013ae360` | iterates (count and ~1) records of `0x70` bytes at `+0x60` | I |
| `0x70013ae410` | compares two record arrays based at `+0x60` and `+0x30` | I |
| `0x70013ae560` | largest record routine: rebuilds via `f_70013af580` with sqrtf | I |
| `0x70013aec70` | computes the record address from stride and writes 5 at `+0x0` | I |
| `0x70013aed10` | zeroes the run of records between the two byte indices | I |
| `0x70013aed70` | converts the record table to angles with acosf then sinf | C |
| `0x70013aef40` | dispatches on a byte table entry at `+0xb54`, stores result at `x2+0xc` | I |
| `0x70013af120` | reads count `+0x28`, advances pointer `+0x10` by count<<6, stores `+0x60` | I |
| `0x70013af338` | multiplies two float pairs from `x1` and `x0`, stores at `+0x28` | I |
| `0x70013af580` | reads count `+0x28` and pointer `x1+0x8`, calls `f_70003cc314` | I |
| `0x70013af750` | initialises fields `+0x0`/`+0x10`/`+0x18` then walks a list of `x1` elements | I |
| `0x70013afb14` | clears bit 6 of `+0x10`, adds `x1` to counter at `+0x28` | I |
| `0x70013afbec` | copies flag byte and short fields to `x1`, tails `f_70013af7fc` | I |
| `0x70013afc50` | compares `x4` qwords of `x0` and `x1`, returns 1 if equal | I |
| `0x70013afcd0` | xors `x3` qwords of `x0` into `x1`, writes to `x2` | I |
| `0x70013afd20` | unpacks nibble-encoded bytes into output, stores length at `x3` | I |
| `0x70013afec0` | memsets `x3`>>4*16 bytes to zero then adds base and length | I |
| `0x70013aff78` | tests flag at `x1`, selects `x2` or 0, calls `f_7001346e24` | I |
| `0x70013b00dc` | subtracts two vec4s and stores result at `+0x10` and `+0x18` | I |
| `0x70013b0170` | tests low nibble of `x1`, then calls `f_70013b81f4` and `f_70013b0410` | I |
| `0x70013b0410` | clears `+0x1c10` and runs 3346-op update loop calling `f_70013b82a0` | I |
| `0x70013b3270` | fills `0x30`-stride slots up to `+0x840` then sets `+0xcd8` to 1.0 | I |
| `0x70013b3360` | guards null and alignment, stores index+1 at `x1+0x0` | I |
| `0x70013b33e0` | transforms vec3 by stored matrix rows, stores at `+0x1c18` | I |
| `0x70013b3580` | calls `f_70013b9660` and returns 1 | I |
| `0x70013b35b0` | tests flag bit 0 of `+0xcc4`, builds pose down to `f_70013d0b70` | I |
| `0x70013b36a0` | tests bits 3/4/18 of `+0xcc4` and runs pose sub-passes | I |
| `0x70013b3910` | tests bits 9/11/12 of `+0xcc4` then tails `f_70013d436c` | I |
| `0x70013b39e0` | clears `+0xcc0` and dispatches pose passes on `+0xcc6` bits | I |
| `0x70013b3c00` | tests bit 5 of `+0xcc6` then tails `f_70013cc6a0` | I |
| `0x70013b3e00` | transforms vec3 using `0x30`-stride matrix at index `x1` | I |
| `0x70013b3fa0` | scales basis rows of `0x30`-stride entry by -0.5 into `x2` | I |
| `0x70013b40e0` | clamps float to 0..1 and stores at `+0x840`+16*index | I |
| `0x70013b4100` | clamps float to 0..1 and stores at `+0x844`+16*index | I |
| `0x70013b4120` | clamps float to 0..1 storing at `+0x848`, plus matching getter | I |
| `0x70013b4170` | resolves pool pointers at `+0x1c00`/`+0x1c08` then tails `f_70013cde90` | I |
| `0x70013b4270` | resolves pool pointers then tails `f_70013ce170` | I |
| `0x70013b43a0` | checks count at `x2`+0, then runs `f_70013b4170` and `f_70013bf8e0` | I |
| `0x70013b4820` | compares mode at `x2`+0 with 1, runs `f_70013bf470` pass | I |
| `0x70013b4c30` | clamps float to 0..1 and stores at `+0x84c`+16*index | I |
| `0x70013b4c60` | counts 2-bit fields, returns `0x1ee0` plus `0xf0`*count | I |
| `0x70013b4cd0` | counts set bits over `0x2b0` bytes, returns packed count | I |
| `0x70013b4d30` | returns the constant size `0xce0` | I |
| `0x70013b4d40` | initialises block at `+0x15f0` with base-relative pointers and zeros | I |
| `0x70013b4f50` | resolves `0xb0`-stride entry at `+0x15f0` and stores field at `+0xa0` | I |
| `0x70013b53c8` | main 2228-op pose update over `0xb0` entries via three helpers | I |
| `0x70013b7470` | indexes `0x178`-stride entry by `x4` and updates its fields | I |
| `0x70013b77dc` | copies pool entry fields into `+0x90` and `+0x80` | I |
| `0x70013b7b9c` | picks 9 or 12 by flag, stores -1 or `x9` at `+0x528` | I |
| `0x70013b81f4` | initialises sub-blocks with `f_70013b92d0` three times then memsets | I |
| `0x70013b82a0` | sets `+0x1c00`=`0x10` and runs `f_70013b8374` then `f_70013b53c8` | I |
| `0x70013b8374` | initialises `0x1c00` pool, writes `0x2a`/`0x2b` at `+0x1b80` | I |
| `0x70013b92d0` | initialises four `0xb0`-stride blocks and stores at `+0x544` | I |
| `0x70013b939c` | copies struct via `f_70013c09d0`, then `f_70013c36bc` | I |
| `0x70013b9660` | large 3338-op pose solver using sinf and cosf | C |
| `0x70013bc900` | evaluates rotation from angle `x3` through `f_70013c0c50` | I |
| `0x70013bcc3c` | resets transform fields `+0x70` to `+0xa8` | I |
| `0x70013bcc78` | resolves `0xb0` and `0x60`-stride entries then tails `f_70013bcca0` | I |
| `0x70013bcca0` | interpolates `0x60`-stride matrix entry with weight 1.0 | I |
| `0x70013bcefc` | resolves entry pointers then tails `f_70013bcf30` | I |
| `0x70013bcf30` | applies scaling to `0x60`-stride transform taken from `x3` | I |
| `0x70013bd1b0` | negates float into `+0x48` of the resolved `0x60`-stride entry | I |
| `0x70013bd398` | negates product of two entry floats, stores at `+0x10`/`+0x18` | I |
| `0x70013bd564` | stores negated 4 and 1 into entry `+0x40`/`+0x48` | I |
| `0x70013bd61c` | guards index then stores -0.0 and 5 at `+0x48` | I |
| `0x70013bd858` | divides two floats and stores the quotient at `+0x58` | I |
| `0x70013bdad4` | guards index match then stores float pair at `+0x10`/`+0x18` | I |
| `0x70013bdcf4` | stores 3 and -2 pair at `+0x10`/`+0x18` of the entry | I |
| `0x70013bddb0` | computes entry pointer from `+0x98` then calls `f_70013c15c8` | I |
| `0x70013bde50` | compares `+0x90` with 1 then blends eight transforms | I |
| `0x70013be480` | large 420-op matrix blend over `0x60`-stride entries | I |
| `0x70013bead8` | checks counter at `+0x70` then evaluates pose components | I |
| `0x70013becd0` | ORs `f_70013bead8` result with the `x4` flag, tails `f_70013bed90` | I |
| `0x70013bed90` | computes zero-centred transform from `0xb0` and `0x60` entries | I |
| `0x70013bf02c` | copies transform fields then tails `f_70013bcca0` | I |
| `0x70013bf07c` | snapshots transform fields, zeroes `+0x30`/`+0x3c`, tails `f_70013bf0c0` | I |
| `0x70013bf0c0` | composes a transform from two vec4 pairs | I |
| `0x70013bf214` | restores transform fields then tails `f_70013bcf30` | I |
| `0x70013bf270` | tests a bitmask for the index then tails `f_70013bf2d0` | I |
| `0x70013bf2d0` | composes the indexed entry transform into the output | I |
| `0x70013bf470` | compares `+0x90` with 1 then runs `f_70013bde50` | I |
| `0x70013bf8e0` | wrapper that runs the `f_70013be480` matrix blend | I |
| `0x70013bfdd0` | guards `+0x90` >= 1 then runs `f_70013becd0` | I |
| `0x70013bfe54` | copies vec4 then applies mode bits from `+0x18` | I |
| `0x70013bfef8` | builds rotation from angle with sinf/cosf, mode 0xc branch | C |

</details>
<details>
<summary><code>0x70013c0000</code> – <code>0x70013fffff</code> · 434 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70013c0310` | extracts Euler angles from a matrix using atan2f and asinf | C |
| `0x70013c09a0` | zero-initialises the `0x60`-byte transform structure | I |
| `0x70013c09d0` | copies eight floats from `x1` into `x0` fields | I |
| `0x70013c0a9c` | tests four floats for zero, writes zero components | I |
| `0x70013c0b0c` | tests vec4 components and zeroes `+0x18`/`+0x1c` | I |
| `0x70013c0c50` | builds a rotation from an angle using sinf and cosf | C |
| `0x70013c10b0` | calls `f_70013bfef8` on `+0x50` and applies `+0x6c` flags | I |
| `0x70013c125c` | copies vec4 to stack then calls `f_70013c0310` at `+0x50` | I |
| `0x70013c13d0` | projects vec3 by multiplying and dividing, stores `+0x50`/`+0x58` | I |
| `0x70013c15c8` | multiplies two vec2 pairs into `+0x20`/`+0x28` | I |
| `0x70013c17bc` | initialises transform fields with 1.0 pairs and zeros | I |
| `0x70013c1824` | copies `0x30`-stride entry selected by `+0xc0` into `x0` | I |
| `0x70013c1970` | copies entry at `x2+0xb00` indexed by `+0x118` into `+0x78` | I |
| `0x70013c1aa8` | stores `+0x78` fields back into the indexed `0x30` entry | I |
| `0x70013c1be0` | adds two vec2s scaled by a factor into `+0x30`/`+0x38` | I |
| `0x70013c1dd0` | multiplies vec2 by transform and negates into `+0x40`/`+0x48` | I |
| `0x70013c1efc` | copies about `0xa0` bytes of floats from `x1` to `x0` | I |
| `0x70013c2000` | copies indexed `0x30` entry into `+0x1f8` to `+0x204` | I |
| `0x70013c23c0` | fills `0x30`-stride slots with vec2 pairs from `x2` | I |
| `0x70013c24e0` | fills eight `0x30`-stride slots at `+0x14` from `x1` | I |
| `0x70013c25a0` | returns `x0` plus `0x2c0` | I |
| `0x70013c25b0` | computes lengths between `0x60`-stride entries using sqrtf | C |
| `0x70013c2a90` | computes joint angle with acosf then rotates via sinf/cosf | C |
| `0x70013c32cc` | divides by table value at `+0x840`+(idx<<4), guards `+0x4e0` | I |
| `0x70013c3454` | runs `f_70013c2a90` for the two indices at `+0x508`/`+0x50c` | I |
| `0x70013c36bc` | derives 0 or 1 from two flags, stores `+0x4d8`/`+0x4dc` | I |
| `0x70013c391c` | assembles a frame record through six copy helpers | I |
| `0x70013c3bd4` | copies `0x60`-stride entry fields into `x1` up to `+0x26c` | I |
| `0x70013c3f04` | copies counts and a table entry into `x1+0xfc`/`+0x10c` | I |
| `0x70013c40f0` | guards `+0x534` then copies `0x30`-stride entries via `f_70013cb420` | I |
| `0x70013c4208` | compares `+0x6b4`/`+0x6bc` then copies transform via `f_70013bcc78` | I |
| `0x70013c4824` | writes `0x2c` bytes from `x2` into a `0x60`-stride slot | I |
| `0x70013c4b54` | second frame-record assembler built on six helpers | I |
| `0x70013c4e30` | per-bone frame builder, 1101 ops calling six helpers | I |
| `0x70013c6098` | builds a frame record and calls `f_70013bd61c` last | I |
| `0x70013c63f0` | converts Euler angles and copies transforms between entries | I |
| `0x70013c68dc` | maps index through the `+0x514` table then updates entry | I |
| `0x70013c6b2c` | computes length with sqrtf then updates the `0x60`-stride entry | C |
| `0x70013c6f40` | calls `f_70013c63f0` then indexes the `0xa0`-stride table | I |
| `0x70013c6ff8` | checks flag byte `+0x114` then solves with sqrtf | C |
| `0x70013c759c` | evaluates six sub-transforms into one record | I |
| `0x70013c77e0` | computes dot products of vec pairs, stores `+0x60`/`+0x68` | I |
| `0x70013c7ae0` | computes a multi-joint pose record through six helpers | I |
| `0x70013c8010` | computes a pose record with a five-way blend | I |
| `0x70013c82ec` | computes squared length of a vec3, stores at `+0x284` | I |
| `0x70013c84f8` | dot products of `+0x40`/`+0x48` fields, stores at `+0x280` | I |
| `0x70013c8980` | updates an entry then tails `f_70013bcefc` | I |
| `0x70013c8d5c` | computes vec3 length with sqrtf against `x1+0x220` | C |
| `0x70013c8fe0` | maps index through `+0x514` and computes length with sqrtf | C |
| `0x70013c9274` | evaluates a joint angle with acosf, sinf and cosf | C |
| `0x70013c9764` | computes an angle via asinf and powf | C |
| `0x70013c995c` | computes pose angles with acosf/sinf/cosf from `+0x240` | C |
| `0x70013ca0e8` | large angle solver, 678 ops, using acosf and sinf | C |
| `0x70013caba8` | normalises direction from `+0x1e0` with sqrtf and -0.9375 | C |
| `0x70013caf98` | normalises direction from `+0x120` with sqrtf and -0.9375 | C |
| `0x70013cb388` | initialises record with 1.0 pairs and zeroed blocks | I |
| `0x70013cb420` | returns `x0` plus `0xb38` | I |
| `0x70013cb430` | resolves `+0x15f0` and `+0x1c00` entries and copies a field | I |
| `0x70013cb50c` | updates the `+0x15f0` record through four transform helpers | I |
| `0x70013cb79c` | indexes the `+0x15f0` record by counter at `+0x1600` | I |
| `0x70013cb800` | computes an angle with acosf then tails `f_70013bd564` | C |
| `0x70013cbcb0` | applies a 1e-6 epsilon with acosf, tails `f_70013bd564` | C |
| `0x70013cc008` | zeroes two transform blocks then calls `f_70013cc4c8` | I |
| `0x70013cc4c8` | computes an indexed vec3 in the `+0x15f0` record | I |
| `0x70013cc6a0` | loops `f_70013cc008` over the `x21` sub-blocks | I |
| `0x70013cc714` | calls `f_70013cc008` for two sub-blocks | I |
| `0x70013cc798` | calls `f_70013cc008` with the index from `+0xe8` | I |
| `0x70013cc810` | branches on flag, scales by plus/minus 1.0, calls `f_70013cc008` | I |
| `0x70013ccbe0` | builds a transform chain from the `+0x1ed8` offset | I |
| `0x70013cd6c0` | loops `f_70013c25a0` over `0x30`-stride slots starting at `+0x1c` | I |
| `0x70013cd810` | updates the `+0x15f0` records through three helpers | I |
| `0x70013cdad0` | large record update calling six helpers at `+0x15f0` | I |
| `0x70013cde90` | resolves `0x40`-stride pool entry and divides into `x3+0x8` | I |
| `0x70013ce170` | resolves pool entry and scales into `x3+0x0`/`+0x8` | I |
| `0x70013ce37c` | resolves a pool record and composes two transforms | I |
| `0x70013ce60c` | indexes by counter `+0x1600` and stores entry via `f_70013bdad4` | I |
| `0x70013ce854` | resolves a `0xb0`-stride record then calls `f_70013ce60c` | I |
| `0x70013ce968` | updates the `+0x15f0` record through three transform helpers | I |
| `0x70013cebb0` | large record builder using sqrtf and six helpers | C |
| `0x70013cf5c4` | scales two vec2 products by `0x3c230000` into `+0x8` | I |
| `0x70013cf7d4` | pose record assembler calling six helpers | I |
| `0x70013cfe64` | tests two `x4` floats positive then calls `f_70013ce968` | I |
| `0x70013d0494` | indexes a bit table from `+0x164` then tails `f_70013d48dc` | I |
| `0x70013d0594` | copies a record then runs five transform helpers | I |
| `0x70013d09a0` | computes length with sqrtf from `+0x930`/`+0x938` | C |
| `0x70013d0b70` | largest builder, 2738 ops calling seven helpers | I |
| `0x70013d3730` | selects mode `0x12`/`0x13` and converts two angles | I |
| `0x70013d3b10` | indexes `0x178`-stride entry by `+0x544` and runs five helpers | I |
| `0x70013d3d6c` | builds a `0x178`-stride record through six helpers | I |
| `0x70013d436c` | resolves entry flags then tails `f_70013d0494` | I |
| `0x70013d43c4` | computes vec2 difference products, stores at `+0x40`/`+0x48` | I |
| `0x70013d45d0` | computes vec2 difference products, stores at `+0x70`/`+0x78` | I |
| `0x70013d48dc` | dispatches three joint sub-solvers for joint `x6` | I |
| `0x70013d496c` | checks joint code >= 2 then solves with sqrtf | C |
| `0x70013d4df8` | solves joint angles through six helpers | I |
| `0x70013d53cc` | big joint solver, 1340 ops, using sqrtf | C |
| `0x70013d69b4` | computes an angle via acosf and sqrtf for the joint entry | C |
| `0x70013d6db8` | solves joint rotation with acosf, sinf and cosf | C |
| `0x70013d7428` | computes an angle with acosf/sinf/cosf, stores at `+0x8` | C |
| `0x70013d7980` | dispatches on `x3` value 0, 1 or 2 to two solvers | I |
| `0x70013d7a1c` | compares two floats and zeroes a vec3 at `+0x34` | I |
| `0x70013d7a90` | runs the two IK sub-solvers `f_70013d8204` and `f_70013d9eec` | I |
| `0x70013d8090` | checks the `+0x13c` sign then calls `f_70013db7d4` | I |
| `0x70013d8204` | huge IK chain solver, 1843 ops, calls `f_70013dadc0` | I |
| `0x70013d9eec` | IK solver with sqrtf calling `f_70013dadc0` | C |
| `0x70013dadc0` | computes vec3 difference and products into `+0x30`/`+0x38` | I |
| `0x70013daf70` | resolves joint entry from `+0x15f8` and normalises with sqrtf | C |
| `0x70013db128` | uses the `+0x16c` index and 0.5 weight then `f_70013daf70` | I |
| `0x70013db320` | wraps `f_70013db128` with saved registers | I |
| `0x70013db7d4` | selects 0xb or 0xe from `+0x10c`, stores at `+0x8` | I |
| `0x70013dbd20` | solves with asinf, sinf and cosf plus sqrtf | C |
| `0x70013dc6f4` | selects offset `0x48` or `0x4c` from a flag, indexes pool | I |
| `0x70013dc7f8` | pose solver using six helpers and sqrtf | C |
| `0x70013dd208` | guards `+0x4bc` nonzero then builds the record | I |
| `0x70013dd304` | builds a record then runs the final `f_70013dd770` solver | I |
| `0x70013dd770` | final-stage solver, 620 ops, with sqrtf | C |
| `0x70013de190` | accumulates the `+0x15f0` entry selected by counter `+0x1604` | I |
| `0x70013de2c0` | indexes a `0x40`-stride pool entry then returns counter+3 | I |
| `0x70013de420` | computes a joint transform with sqrtf then tails `f_70013bcefc` | C |
| `0x70013de810` | calls `f_70013de8f0` and returns its result | I |
| `0x70013de840` | bounds-checks index against `0xcf` and returns a table value | I |
| `0x70013de870` | indexes dword table at `+0x4f0` by id `x1` below `0xcf` | I |
| `0x70013de8e0` | returns constant `0x790` | I |
| `0x70013de8f0` | loops copying dwords from `+0x2d4c` into array at `x0+0x4` | I |
| `0x70013de940` | strcmp name match then tests flags at `+0x0` and `+0x38` | I |
| `0x70013df4e0` | saves `x1` on stack and calls `f_70013deb60` | I |
| `0x70013e0240` | checks bytes left versus limit, tails `f_70013df510` when full | I |
| `0x70013e0a80` | strncpy `0x20` bytes then compares counter at `+0x5f8` with 1 | I |
| `0x70013e0b40` | strcmp scan of table at `+0x898` then tails `f_70013e1930` | I |
| `0x70013e0dc0` | allocates `0x48`-byte node and stores type 5 | I |
| `0x70013e0e80` | allocates `0x48`-byte node, type 0, attaches text | I |
| `0x70013e0f60` | allocates `0x48`-byte node holding `x1` as value | I |
| `0x70013e1020` | allocates `0x48`-byte node and stores type 2 | I |
| `0x70013e1100` | allocates `0x48`-byte node and stores type 3 | I |
| `0x70013e11c0` | allocates `0x48`-byte node then appends text via `f_7001c203e0` | I |
| `0x70013e1380` | returns constant 2 | I |
| `0x70013e1390` | validates args, strcmp-matches and adds a node | I |
| `0x70013e1660` | walks list through `+0x8` and `+0x20` comparing node with `x1` | I |
| `0x70013e16b0` | duplicates a string with strlen, alloc and strcpy | C |
| `0x70013e16f0` | formats text with vsnprintf into `0x100` buffer then duplicates it | C |
| `0x70013e17c0` | returns allocator handle kept at tpidr`+0x40` | I |
| `0x70013e17f0` | links node `x8` into a three-pointer list, returns 0 | I |
| `0x70013e1850` | tail-dispatches through function pointer at TLS `+0x40` | I |
| `0x70013e1890` | calloc: multiplies sizes, allocates via TLS, then memsets | I |
| `0x70013e18f0` | two dispatches through TLS pointers `+0x8` and `+0x10` | I |
| `0x70013e1970` | huge routine: memcpy/memset then bit-reversed byte packing | I |
| `0x70013e2ea0` | wrapper calling `f_70013e1970` with `x5` set to 1 | I |
| `0x70013e2ef0` | very large routine over `0x4000`-offset state, memcpy/memset | I |
| `0x70013e5f50` | memmove block routine on `+0xbf8` arrays, returns 0 or -1 | I |
| `0x70013e6270` | memmove block routine using `+0xf38` offsets, returns 0 or -1 | I |
| `0x70013e65d0` | block copy and move of `x4`+`x5` bytes, returns 0 or -1 | I |
| `0x70013e6a30` | initialises `0x20`-byte begin/end descriptor, returns 1 | I |
| `0x70013e6a50` | large buffer routine driven by pointer at `+0x18` | I |
| `0x70013e6fb0` | memmove routine with `x1`-`x4` offset, returns 0 or -1 | I |
| `0x70013e72e0` | builds 64-bit multiplier constants then tails `f_70013e7750` | I |
| `0x70013e7440` | fills `0x40`-byte state with constants derived from base `x1` | I |
| `0x70013e74a0` | advances byte counter at `+0x0` by `x2` and copies data | I |
| `0x70013e7660` | rotates state halves then tails `f_70013e7750` | I |
| `0x70013e7750` | table-driven mixing loop returning a 32-bit hash | I |
| `0x70013e7ba0` | hash entry choosing path by length `x1`, above `0x10` or 9 | I |
| `0x70013e7f40` | hashes 1..`0x400` bytes reading four 128-bit tables | I |
| `0x70013e8350` | length-dispatched hash calling `f_70013e8760` | I |
| `0x70013e8760` | updates three counters at `+0x880` by `x2` and mixes | I |
| `0x70013e8fb0` | accumulates hash over two ranges with rotate-xor mixing | I |
| `0x70013e91ac` | unpacks 10-bit and 8-bit fields, tests `0x8f` and `0x71` | I |
| `0x70013e91e4` | repacks `x0` bits into the `0x1fffe000` field of a new word | I |
| `0x70013e9204` | copies three 12-byte records from `x1` into `x0` | I |
| `0x70013e9240` | dot products then writes indices 21/1/2/3 to record | I |
| `0x70013e963c` | computes vector length and sign flag, returns 0 or 1 | I |
| `0x70013e9720` | normalises a 3-vector and stores scaled components | I |
| `0x70013e9a1c` | builds vector record via `f_70013eafc8` then copies it back | I |
| `0x70013e9a78` | copies eight floats from `x1` into `x0` fields | I |
| `0x70013e9ac4` | computes cross product of `x1` and `x2` vectors | I |
| `0x70013e9c64` | copies `0x20` bytes then adds float into `+0x2c` | I |
| `0x70013e9d54` | builds transform from fields `+0x18` and `+0x20`, stores `+0x28` | I |
| `0x70013ea07c` | scales nine floats of `x0` by a scalar register in place | I |
| `0x70013ea0dc` | interpolates two 3-vectors using -1 and 1 constants | I |
| `0x70013ea228` | copies floats from `x1` then 12 bytes from `x2` | I |
| `0x70013ea2d0` | packs fields `+0x0`/`+0x8`/`+0x28` then calls `f_70013f19b0` | I |
| `0x70013ea7ac` | initialises `0x38`-byte record with identity constants | I |
| `0x70013ea8bc` | interpolates 3-vectors with -1 and 1 into fields past `+0x20` | I |
| `0x70013ea9fc` | quaternion helper calling `f_70013ee578` then `f_70013eea6c` | I |
| `0x70013eae8c` | computes two 3-vector lengths with sqrt | I |
| `0x70013eaef0` | rearranges and negates quaternion fields in place | I |
| `0x70013eafc8` | builds `0x40`-byte record from `x1` floats and zeroes fields | I |
| `0x70013eb074` | interpolates 3-vectors then loops with stride `0x40` | I |
| `0x70013eb484` | computes sinf/cosf weights then fma-blends orientation values | I |
| `0x70013eb854` | builds rotation from sinf/cosf of angle at `x1`+0 | I |
| `0x70013eb994` | converts a direction to yaw and pitch using atan2f, asinf | I |
| `0x70013eb9ec` | selects axis from byte `0x7a`/`0x79`/`0x78`, calls asinf | I |
| `0x70013ebc04` | computes cos and sin pair into `x19+0x0` and `+0x3c` | I |
| `0x70013ebc74` | builds `0x40`-byte rotation record from `x1` vectors | I |
| `0x70013ebd48` | writes `x0` columns as rows into `x1`, sets 0/1/2 | I |
| `0x70013ebdac` | multiplies 3x3 matrix rows by vector, stores `+0x28` | I |
| `0x70013ebe5c` | rotation build with angle constant `0x3c8e` and sinf/cosf | I |
| `0x70013ec01c` | repeat of the rotation build for a printf-style caller | I |
| `0x70013ec1dc` | calls `f_70013e9ac4` then zeroes fields and stores `+0x3c` | I |
| `0x70013ec250` | rotation with cosf/sinf writing fields `+0x8`/`+0x10`/`+0x20` | I |
| `0x70013ec458` | cos and sin pair into `x19+0x18` and `+0x3c` | I |
| `0x70013ec4c4` | negated cos and sin pair, zeroes the `0x18` block | I |
| `0x70013ec52c` | rotation using sinf/cosf then tails `f_7000574c40` | I |
| `0x70013ec754` | dot products over `x0` fields then calls `f_70013ee578` | I |
| `0x70013ec848` | fills `0x40`-byte record from two 3-vectors and 1.0 | I |
| `0x70013ec974` | multiplies quaternion `x0` by `x1` in place | I |
| `0x70013ecab8` | transforms vector by matrix rows at `+0x30` and `+0x38` | I |
| `0x70013ecb50` | writes `x0` columns as three rows into `x1`, sets `+0x38` | I |
| `0x70013ecc10` | tolerance compare of two 3-vectors, returns 0 or 1 | I |
| `0x70013ecd60` | point-in-bounds test writing result to `x5`, returns 1 | I |
| `0x70013ed028` | bounds test via `f_70013ecd60`, returns 0 or 1 | I |
| `0x70013ed28c` | closest-point distance between two segments, writes `x4`+4 | I |
| `0x70013ed340` | 2D box overlap test returning a bool | I |
| `0x70013ed408` | segment intersection maths with sqrtf, returns bool | I |
| `0x70013ed5fc` | normalises `x1` with sqrtf, returns 0 when zero length | I |
| `0x70013ed70c` | fills `0x40`-byte record at `x1`, scaling fields by 2.0 | I |
| `0x70013ed7c4` | distance from `x1` to plane at `x0+0x30` using sqrt | I |
| `0x70013ed8e4` | squared-distance variant subtracting the result into v8 | I |
| `0x70013eda54` | subtracts two vectors then calls `f_70013f0364` | I |
| `0x70013edb9c` | radial containment test using radius field `+0xc` | I |
| `0x70013edc2c` | derives a frame from fields `+0x20` through `+0x2c` | I |
| `0x70013edd80` | builds an output record with sinf/cosf, 353 ops | I |
| `0x70013ee310` | blends `x1`/`x2` by weight at `x2+0x28`, calls `f_70013edd80` | I |
| `0x70013ee514` | multiplies two 3-vectors element-wise into `x8` | I |
| `0x70013ee578` | normalises with sqrtf and clamps to 1.0/0.25/-0.5 | I |
| `0x70013ee808` | copies `x1` fields to stack record, calls `f_70013ee578` | I |
| `0x70013ee870` | scales four floats by 1e-5 and stores them back | I |
| `0x70013ee8e0` | orientation to angles using asinf then atan2f | I |
| `0x70013ee99c` | half-angle cos and sin then sets `+0x8` of `x20` | I |
| `0x70013eea6c` | axis-angle from acosf and sinf, stores `+0xc`=3 | I |
| `0x70013eeb80` | normalises 3-vector by reciprocal dot product | I |
| `0x70013eebbc` | sin and cos of half angle written into `x20` | I |
| `0x70013eec28` | angle between vectors via `f_70013f04d8` then sinf/cosf | I |
| `0x70013eed50` | quaternion angle: sqrt then acosf, reads `+0x1c` | I |
| `0x70013eedfc` | dot products of two 4-float vectors, stores `+0xc` | I |
| `0x70013eee90` | slerp entry calling `f_70013ef1c0` and acosf, tails sinf | I |
| `0x70013ef1c0` | slerp inner: acosf angle then sinf/cosf weights | I |
| `0x70013ef4a4` | combines `x1`, `x2`, `x3` and 1.0 into `x0` | I |
| `0x70013ef75c` | limit or curve computation using powf, acosf and sinf | I |
| `0x70013efdb4` | angle via dot product and acosf, zeroes `+0x18` | I |
| `0x70013efe2c` | copies two 12-byte vectors from `x1` and `x2`, zeroes `+0x18` | I |
| `0x70013efe54` | dot of `x2` with vector at `+0xc`, returns bool | I |
| `0x70013efec8` | subtracts `x1` from `x2`, blends with `x3`, writes at `x6` | I |
| `0x70013efff0` | selects `+0x0` or `+0x4` float by index `x2` | I |
| `0x70013f0038` | adds 2D vector `x1` into `x0` in place | I |
| `0x70013f0058` | subtracts 2D vector `x1` from `x0` in place | I |
| `0x70013f0078` | scales 2D vector at `x0` by scalar v0 | I |
| `0x70013f0090` | divides 2D vector at `x0` by scalar v0 | I |
| `0x70013f00ac` | 2D vector length via multiply, fma and sqrt | I |
| `0x70013f00c0` | squared length of 2D vector at `x0` | I |
| `0x70013f00d0` | normalises 2D vector in place with 1/sqrt | I |
| `0x70013f0100` | scales 2D vector `x0` by v0, result into `x8` | I |
| `0x70013f0118` | cos and sin pair stored to `x19+0x0` | I |
| `0x70013f0170` | negates both components at `x0` in place | I |
| `0x70013f0190` | adds 2D vectors `x0` and `x1` into `x8` | I |
| `0x70013f01b0` | scales 2D vector `x0` into `x8` by v0 | I |
| `0x70013f01d0` | divides 2D vector `x0` by v0 into `x8` | I |
| `0x70013f01f0` | 2D vector equality test returning 0 or 1 | I |
| `0x70013f020c` | rotates vector at `x19` using cosf and sinf | I |
| `0x70013f0260` | rotates 2D vector at `x19` by an angle with cosf/sinf | I |
| `0x70013f02b4` | second rotation variant applying cosf/sinf to `x19` | I |
| `0x70013f0308` | cos and sin rotation storing `+0x8` of `x19` | I |
| `0x70013f0364` | transforms vector `x0` by 3x3 rows at `x1` | I |
| `0x70013f03a0` | dot products of `x0` and `x1` into `+0x0` and `+0x8` | I |
| `0x70013f03e0` | swaps 12-byte vector contents of `x0` and `x1` | I |
| `0x70013f040c` | applies matrix at `x1` to produce three output floats | I |
| `0x70013f0458` | applies matrix at `x1` including row `+0x18` | I |
| `0x70013f04a8` | adds `x1` scaled by v0 into `x0`'s three floats | I |
| `0x70013f04d8` | angle between vectors: dot, clamp, tail acosf | I |
| `0x70013f0574` | clamped acosf angle variant, tails acosf | I |
| `0x70013f060c` | transforms `x1` by matrix rows at `x2+0x0` and `+0x20` | I |
| `0x70013f0684` | interval overlap test over `x2`, `x3`, `x4`, returns bool | I |
| `0x70013f0870` | blends with constants 5.0, 4.0 and 3.0 into `x0` | I |
| `0x70013f09a4` | cubic evaluation with constants 3, 2 and 1 | I |
| `0x70013f0a80` | compares field `+0x0` with -1e6, returns bool | I |
| `0x70013f0af8` | power and log curve over ratio `x8`, result to `x19+0x8` | I |
| `0x70013f0dd8` | wraps angle using modf into `x19` fields | I |
| `0x70013f0f2c` | transforms `x1` by matrix rows at `x2`, stores `+0xc` | I |
| `0x70013f0fc8` | copies two floats from `x1` and writes 0/1 flags | I |
| `0x70013f0ff0` | copies 12-byte vector to stack then calls `f_70013f1510` | I |
| `0x70013f1020` | copies 12-byte vector to stack then calls `f_70013f15e0` | I |
| `0x70013f1050` | inverse lerp (a-b)/(c-b) clamped to zero | I |
| `0x70013f1090` | clamped two-sided inverse lerp between bounds | I |
| `0x70013f1130` | weighted lerp with early-out comparison of v0 and v3 | I |
| `0x70013f1200` | angle helper using sign test, sinf, cosf and atan2f | I |
| `0x70013f13b0` | subtracts two vectors then calls `f_70013f0364` | I |
| `0x70013f1510` | clamps two floats and writes the selected value to `x1` | I |
| `0x70013f15e0` | chooses a bounds record (0, 1, 2) into `x1` | I |
| `0x70013f16e0` | atan2f of the 2D difference between two vectors | I |
| `0x70013f1700` | copies `0x20`-byte state to stack then calls `f_70013f1790` | I |
| `0x70013f1790` | quaternion dot then acosf angle with clamping | I |
| `0x70013f1950` | builds stack quaternion via `f_70013e9a1c`, calls `f_70013f1790` | I |
| `0x70013f1990` | zeroes `0x20` bytes and writes `x9` into three dwords | I |
| `0x70013f19b0` | initialises `0x40`-byte record with `x9` at four offsets | I |
| `0x70013f19dc` | calls `f_7001442f9c` with 8, stores state at `+0xbc` | I |
| `0x70013f1a10` | reads four runtime values into `+0xb6` and `+0x9c` | I |
| `0x70013f1ae0` | calls `f_7001442f44`, stores `x3` at `+0xbc`, tails setup | I |
| `0x70013f1b0c` | checks flag bit 0 at `+0x10` then calls `f_7001385acc` | I |
| `0x70013f1ca4` | tests flag bit and type 4, calls `f_7001368060` | I |
| `0x70013f1d50` | same flag and type-4 test variant, calls `f_7001368060` | I |
| `0x70013f1e18` | bitmask test on state value minus 5, below `0x40` | I |
| `0x70013f1e40` | calls `f_700144ed04` and returns its first pointer field | I |
| `0x70013f1e60` | calls operator new and prepares a `0x49`-byte copy | I |
| `0x70013f2118` | vtable slot 1 destructor calling `f_70013f2020` then free | I |
| `0x70013f2140` | walks list at `+0x18` with float step, calls `f_70013f1a10` | I |
| `0x70013f2478` | forwards six arguments to `f_70013f25a0` after `f_70018c16b0` | I |
| `0x70013f2524` | reorders six arguments then calls `f_70013f25a0` | I |
| `0x70013f25a0` | large routine calling `f_700144ed04` and `f_7001443d24` in a loop | I |
| `0x70013f2a58` | state machine on `x1` up to 0xb calling five helpers | I |
| `0x70013f2cf0` | vtable slot 1 destructor resetting `+0x0` and freeing | I |
| `0x70013f2ed0` | vtable slot 5: mul-xor over list elements at `+0x18` | I |
| `0x70013f3134` | vtable slot 1 destructor freeing the member at `+0x18` | I |
| `0x70013f3190` | grows a vector: allocates, copies elements, frees old | C |
| `0x70013f3440` | operator new[] of `0x280` and fills record header fields | I |
| `0x70013f36ac` | tails `f_70013872d4` on member `+0x20` with constants | I |
| `0x70013f36d0` | releases member `+0x20` then clears the field | I |
| `0x70013f3700` | walks count at `+0x0` over array `+0x8`, resets `+0x38` | I |
| `0x70013f3a50` | selects codes `0x16` or `0x1a` from flag, writes `x1`+4 | I |
| `0x70013f3d40` | large pose builder: operator new[] plus five skeletal helpers | I |
| `0x70013f4ee0` | compares keys at `+0x0` of two arrays, stores a record | I |
| `0x70013f5010` | walks five-dword records selecting codes `0x12`/`0x15`/`0x16` | I |
| `0x70013f5090` | large routine calling `f_700187966c` on a `0x610`-offset buffer | I |
| `0x70013f59ec` | reads limb data at `+0x20`, calls `f_700135359c` and `f_70013f1700` | I |
| `0x70013f5bb0` | resets interval fields at `+0x0`, `+0x4` and `+0x10` | I |
| `0x70013f5eb0` | loops until list at `+0x20` drains, then clears `+0x4d0` | I |
| `0x70013f5fd0` | initialises subsystem, clears flag byte and stores self pointer | I |
| `0x70013f6018` | clears pointer at `+0x4d0` then runs long routine | I |
| `0x70013f6e68` | fills `0x28` bytes with 0 and `0x100000001` constants | I |
| `0x70013f6e84` | builds interval entries from argument and zeroes descriptors | I |
| `0x70013f71ec` | returns whether field `+0x300` equals 1, stores self at `+0x4e0` | I |
| `0x70013f726c` | increments counter at `+0x8` capped at 0xd | I |
| `0x70013f7280` | reads `+0x4e0` pointer and returns its first byte | I |
| `0x70013f7310` | stores argument bit at `+0x4e0+0x2` | I |
| `0x70013f7330` | reads flag byte `+0x4e0+0x3` as boolean | I |
| `0x70013f7360` | sets flag byte at `+0x4e0+0x3` | I |
| `0x70013f7380` | reads flag byte `+0x4e0+0x4` as boolean | I |
| `0x70013f73b0` | sets flag byte at `+0x4e0+0x4` | I |
| `0x70013f73d0` | reads flag byte `+0x4e0+0x5` as boolean | I |
| `0x70013f7400` | sets flag byte at `+0x4e0+0x5` | I |
| `0x70013f7418` | constructs interval record and copies vector from `+0x760` | I |
| `0x70013f7528` | initialises interval record then frees via `f_700055a810` | I |
| `0x70013f75d8` | stores argument pointer at `+0x4e8` | I |
| `0x70013f75f0` | remaps state code `+0x258` and dispatches interval setter | I |
| `0x70013f7680` | remaps animation state id `0x21`..`0x25` to compact index | I |
| `0x70013f76b0` | tests whether argument value is at most 0xf | I |
| `0x70013f76c0` | tests whether argument value is at most 0xf | I |
| `0x70013f76d0` | tests whether argument minus 0xf is at most 3 | I |
| `0x70013f76e0` | calls `f_7001442f44` and stores result at `+0xbc` | I |
| `0x70013f7708` | rebuilds state from tagged handle, writes `+0xb6` | I |
| `0x70013f7a80` | branches on state code `+0xbc` values `0x11` and `0x23` | I |
| `0x70013f7b88` | looks up handle at `+0xc` in table `+0xb38`, returns float | I |
| `0x70013f7be0` | tests handle lookup in table `+0xb38` is nonzero | I |
| `0x70013f7c38` | looks up tagged handle in table `+0xb38` and compares | I |
| `0x70013f7cac` | tests whether bit at `+0xc4` matches argument bit | I |
| `0x70013f7cc0` | computes scaled float from tagged interval handle | I |
| `0x70013f7dac` | tests whether object at `+0xa0` has kind `0x12` | I |
| `0x70013f7dcc` | combines state 0xe with table lookup equal to 7 | I |
| `0x70013f7e24` | matches interval handle against table and flag bits | I |
| `0x70013f8148` | tests lookup value in table `+0x9e8` is at most 2 | I |
| `0x70013f8194` | tests interval id equals `0x4b6` | I |
| `0x70013f81b4` | tests interval id `0x2333` or `0x232b` | I |
| `0x70013f81e0` | tests masked interval id `0x2332` or `0x232a` | I |
| `0x70013f8210` | tests state code `+0xbc` against bit mask `0xc680` | I |
| `0x70013f82b8` | tests state code `+0xbc` against bit mask `0xc680` | I |
| `0x70013f8360` | tests interval id in `0x524-0x527` or `0x2d2` | I |
| `0x70013f8398` | tests interval id in range `0xeef-0xef2` | I |
| `0x70013f83c0` | tests masked interval ids with bit patterns and `0x2c0e` | I |
| `0x70013f843c` | tests interval id in range `0x80b-0x826` | I |
| `0x70013f846c` | tests interval id `0x318-0x31d` via shifted mask | I |
| `0x70013f849c` | tests interval id in range `0x7bb-0x7bf` | I |
| `0x70013f84d8` | tests interval id `0x811-0x824` via shifted mask | I |
| `0x70013f850c` | tests interval id in range `0x81f-0x821` | I |
| `0x70013f8530` | tests interval id near `0x25` after adding tag bit | I |
| `0x70013f858c` | tests interval id `0x484` or `0x211e` | I |
| `0x70013f85b4` | checks signed 16-bit interval id against `0x1780` table | I |
| `0x70013f8750` | tests interval id in range `0xc8d-0xc90` | I |
| `0x70013f8778` | tests interval flags in table `+0x808` against mask `0x47` | I |
| `0x70013f8878` | tests bit from state `+0xbc` against mask `0x7ffffffc0` | I |
| `0x70013f892c` | tests interval id in range `0xf8e-0xf93` | I |
| `0x70013f898c` | tests interval id `0x96e` or `0x971` | I |
| `0x70013f89b4` | tests table lookup value equals 6 | I |
| `0x70013f89fc` | tests state `+0xbc` equals 0xb and id at most 3 | I |
| `0x70013f8a38` | tests interval handle against ids `0x776` and variant | I |
| `0x70013f8ab4` | large interval validation calling six helpers | I |
| `0x70013f9014` | tests interval id equals `0x2b7` | I |
| `0x70013f9034` | tests table lookup value equals `0x28` | I |
| `0x70013f9080` | tests table lookup value equals 0 | I |
| `0x70013f90d4` | tests table lookup value equals `0x16` | I |
| `0x70013f912c` | scales table lookup value into a float by multiply | I |
| `0x70013f9188` | checks table lookup entry and returns boolean | I |
| `0x70013f9244` | tests interval id `0x7bc` or `0x7bd` | I |
| `0x70013f92b0` | state `0x14` handler calling `f_7001442e18` | I |
| `0x70013f93fc` | state `0x1f` handler calling `f_700017d330` and `f_700011e878` | I |
| `0x70013f96d0` | tests interval id equals `0x2b7` | I |
| `0x70013f96f0` | state `0x1f` branch calling `f_700017d330` | I |
| `0x70013f9868` | reads interval id and byte +8, calls `f_7001385acc` | I |
| `0x70013f9948` | tests interval id `0x2d` and state 0xb | I |
| `0x70013f9970` | tests interval id equals `0x42` | I |
| `0x70013f9990` | tests state code `+0xbc` against shifted mask `x11` | I |
| `0x70013f9a24` | tests interval id `0x2b4` then extracts shifted bit | I |
| `0x70013f9ad0` | tests interval handle equals 4 or `0x36` | I |
| `0x70013f9b44` | table lookup test with extra flag checks | I |
| `0x70013f9c24` | returns 8.0f when helper true and state `0x11` | I |
| `0x70013f9cbc` | tests table lookup value in range around `0x12` | I |
| `0x70013f9d28` | tests interval id equals `0x18bd` | I |
| `0x70013f9d4c` | tests interval id `0x390` or `0x193a` | I |
| `0x70013f9d74` | tests interval id within small range and `0x28e7` | I |
| `0x70013f9db8` | state 0xb handler doing tagged table lookup | I |
| `0x70013f9ea8` | tests state 0xa with table lookup | I |
| `0x70013f9f08` | tests state 0xa with table lookup | I |
| `0x70013f9f68` | reads tagged interval record and returns float pair | I |
| `0x70013fa0a4` | large interval evaluation calling two struct helpers | I |
| `0x70013fa8dc` | tests interval id equals `0x865` | I |
| `0x70013fa8fc` | searches wide string via wmemchr when state `0x12` | I |
| `0x70013faa0c` | tests interval id plus tag bit is at most 2 | I |
| `0x70013faa34` | tests interval id in range `0x774-0x777` | I |
| `0x70013faa70` | tests interval id in range `0x57d-0x580` | I |
| `0x70013faa98` | state `0x1b`/`0x1f` handler clearing `+0xc0` | I |
| `0x70013fabb8` | constructs transition record from argument, calls `f_7001443f10` | I |
| `0x70013fb300` | computes element count of list at `+0x18` by divide | I |
| `0x70013fb340` | allocates object with operator new after lookup `0x2a` | I |
| `0x70013fb400` | destroys object, freeing list based at `+0x38` | I |
| `0x70013fb4a4` | deleting destructor calling `f_70013fb400` then free | I |
| `0x70013fb4e0` | allocates `0x2f`-element vector through `f_7001405e40` | I |
| `0x70013fb720` | large state update, 730 omitted ops | I |
| `0x70013fc260` | large loco state update calling six helpers | I |
| `0x70013fd260` | computes durations from list at `+0x38` and forwards | I |
| `0x70013fd4b0` | indexes list at `+0x528` and returns element | I |
| `0x70013fd570` | bounds-checks index at most `0x29` then returns element | I |
| `0x70013fd630` | indexes list at `+0x520` and returns element | I |
| `0x70013fd6f0` | large loco transition routine, 428 omitted ops | I |
| `0x70013fddf0` | returns element for state code `+0xbc` from list | I |
| `0x70013fded0` | indexes list at `+0x68` and returns element | I |
| `0x70013fe000` | very large state update, 1639 omitted ops | I |
| `0x70013ff900` | builds transition list and allocates via `MemAlign` path | I |
| `0x70013ffd20` | large update calling `f_70013f1200` and `f_70013f9c24` | I |

</details>
