_Tags: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region D, part 1 of 3: 3,500 functions read from their own code (351 confirmed by a string or a named callee, 3,143 inferred from the operations, 6 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x7001000000</code> to <code>0x700103ffff</code> · 375 functions</summary>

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
<summary><code>0x7001040000</code> to <code>0x700107ffff</code> · 779 functions</summary>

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
| `0x7001071de8` | loads `PA_SAVE`.BIN via `f_70003eec94` and picks the mode from `[MODE: SEASON]`/`[MODE: EXHIBITION]`/... | C |
| `0x7001072224` | `GamePA` shutdown: `f_70003ed630`/`f_70003ee694`, saves `PA_SAVE`.BIN with `f_70003eec94` and issues the st... | C |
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
| `0x7001074628` | `GamePA` teardown: stops cue `0x1c`, saves `PA_SAVE`.BIN with `f_70003eec94` when `+0x538` is set, then f_7... | C |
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
<summary><code>0x7001080000</code> to <code>0x70010bffff</code> · 802 functions</summary>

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
| `0x700108d808` | dispatch routine: calls `f_70000aaea0` and `f_7000d9af58`, then the `IN_PITCH` handler `f_700108e610`; 5... | I |
| `0x700108d9d0` | `PLAYERS_SETUP` step: calls `f_70010a5544`, then dispatches the virtual `+0x80` method on the object it... | C |
| `0x700108daa0` | probes `f_70010a5544`, dispatches virtual `+0xc0`, calls `f_70010837d0` | I |
| `0x700108dba4` | dispatches virtual `+0xe8` on `+0xb40` object, ends putchar | C |
| `0x700108dca4` | batter-up state-`NONE` enter: clears the `+0x29`/`+0x2b`/`+0x2f` flags and calls `f_7000d81dd8`, `f_7000d827`... | C |
| `0x700108dd14` | when `+0x18`==0xa and `+0x30`==2, tails `f_70005e6830` with 3 | I |
| `0x700108dd48` | vtable slot 9 start method: three `f_70005e6830` calls with `x3`=3, ids `0x290` and `0x5b` shown | I |
| `0x700108debc` | state-`NONE` handler: clears `+0x18`, calls `f_7001080700`, then compares a value against `0x119` | C |
| `0x700108e1bc` | vtable slot 10 stop method: releases ids `0x290` and `0x5b` through `f_70005e69d0`, plus a `0x152` tail call | I |
| `0x700108e2e8` | returns 1 when `f_70000aa6c0` true, else reads `+0x680` object | I |
| `0x700108e328` | guard-flag helper: tests the acquire-load byte at `+0xc80` and fills the table reached from `+0xc88`... | I |
| `0x700108e4ec` | `MANAGER_MODE` handler: branches on the byte at `+0x28` and the Exit menu option before calling f_700... | C |
| `0x700108e610` | `IN_PITCH` handler: gets an object from `f_70002e2348` and dispatches its virtual `+0x60` method with `x1`=1 | C |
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
| `0x70010908d4` | state-`NONE` handler: dispatches `+0x80` on the `+0xb40` manager, logs, and clears the `+0x32` byte | C |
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
| `0x7001091988` | state-`NONE` handler: dispatches `+0x80` on the `+0xb40` manager and runs the dissolve effect through f... | C |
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
| `0x700109276c` | inning-over main update: runs the `START_INNING_PRES` / `CHECK_SUB` / `DONE` sub-states with 24 ind... | C |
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
| `0x70010936ec` | in-play `NULL` enter: prints the `+0xacb` name when `+0xc` was set, then clears `+0xc` through `+0x20` | C |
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
| `0x700109a6a8` | play-over `WAIT` enter: clears `+0x8`/`+0x1c`, starts the play-over sequence and decodes a `0xf000` field | C |
| `0x700109a978` | calls `f_7000d4be9c`(0) on `+0x6b8` object, reads int `+0x200` | I |
| `0x700109aa1c` | sets state `+0x20`=6, branches on byte `+0x19`, calls `f_70010e636c` | I |
| `0x700109ab58` | checks `f_7000d6d81c`/`f_7000d6d82c` on `+0xb30`, clears `+0x2c` | I |
| `0x700109ac2c` | play-over leave: calls `f_70005e6b40` with `0x229`/`0x14e` and clears the `+0x2c` field | I |
| `0x700109ac9c` | gates on `f_7000d7412c` for `+0x798` object, then `f_7000d55b00` | I |
| `0x700109ade4` | challenge handler: checks `f_7000d1b870` on `+0x128`, calls `f_7000d1f938` | I |
| `0x700109af70` | play-over main state machine for the `EXIT`, `PRES_GAMEOVER`, `POST_PLAY`, `PRES_ENDOFPLAY`,... | C |
| `0x700109c0b8` | `WAIT` timer: accumulates the float at `+0x8`, resets it and runs the wait check through `f_7000a8325c` | C |
| `0x700109c1b4` | play-over `PRES_LOAD`: stores 3 at `+0x24`, prints the state name and loads the next sequence | C |
| `0x700109c414` | dispatches virtual `+0x38` on `+0x128` object, calls `f_700109ac9c` | I |
| `0x700109c534` | passes `+0x24` to `f_7000e23cec`, dispatches virtual `+0xc0` on `+0xad0` | I |
| `0x700109c608` | `PRES_LOAD` step: dispatches `+0xc0` on the `+0xb40` manager and calls `f_70010e672c` with `f_70010a662c` | C |
| `0x700109c800` | reads `+0x24` state, calls three helpers, stores result at `+0x28` | I |
| `0x700109c8bc` | large game-over handler: six calls then tail `f_7000d9af58` | I |
| `0x700109cbe8` | play-over effect step: reads the `+0x3d` byte of the `+0x6b8` object and runs the `+0xad0` object with... | I |
| `0x700109cd28` | game-over setup reading `+0x24` and `+0x5d8`, tail `f_7001c1fb40` | I |
| `0x700109ce30` | `CHALLENGE_PLAY` state: dispatches `+0xc0` on the `+0xb40` manager and sets the `+0x24` stage | C |
| `0x700109cf7c` | play-over `EXIT`: gated on the `+0x1d` flag, runs the exit and teardown sequence on the `+0x6b8` object | C |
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
| `0x70010a6654` | clears the `+0x53` flag and drives the home-run animation through `f_7000f56410` (`ACT_HR_ANIM_QUICK_OFF`) | C |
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
| `0x70010a8acc` | closes the active OSD: reads `+0x108`/`+0x114`, then plays `ACT_OSD_EXIT` through `f_70010ae174` | C |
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
<summary><code>0x70010c0000</code> to <code>0x70010fffff</code> · 956 functions</summary>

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
<summary><code>0x7001100000</code> to <code>0x700113ffff</code> · 588 functions</summary>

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

</details>

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
