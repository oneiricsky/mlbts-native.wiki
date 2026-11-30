_Tags: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region C, part 2 of 4: 3,500 functions read from their own code (756 confirmed by a string or a named callee, 2,743 inferred from the operations, 1 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x7000c80000</code> to <code>0x7000cbffff</code> · 418 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000ca94a0` | parses string argument with atoi and applies it via `f_700076c200` | I |
| `0x7000ca9570` | parses a script argument into fields near `+0x59a8` | I |
| `0x7000ca99d0` | when flag `+0x5a20` set, sorts and calls `f_7000c9c330` TeamSelect_ToAdvance | C |
| `0x7000ca9afc` | reads the halfword at `+0x29e2` and allocates `0x70` bytes with `f_7001541064` for a "`GM_DATA`" row | C |
| `0x7000ca9b7c` | early-outs on the byte at `+0x5a20` being zero, otherwise runs `f_700076c680`/`f_700068b5ec` into the "... | C |
| `0x7000ca9c1c` | walks the "`GM_DATA`" table at `+0x58b8` while the byte at `+0x16a` stays set, calling `f_7000c9c244` a... | C |
| `0x7000ca9ee8` | reads a value then calls `f_7001824c18`(`0x1b`, value) | I |
| `0x7000ca9f2c` | forwards 16-bit field `+0x29e2` to `f_7001824c18`(`0x1b`) and `f_700185c110` | I |
| `0x7000ca9f90` | parses arg and forwards `+0x29e2` to `f_70007accbc`, returns 2 | I |
| `0x7000caa02c` | if `f_70007accbc` finds an object, calls `f_70007ad8fc`(obj,1) | I |
| `0x7000caa064` | if `f_70007accbc` finds an object, calls `f_70007ad8fc`(obj,0) | I |
| `0x7000caa0a0` | tail-call thunk into `f_7000caa0b0`, slot 513, using `"USER_TEAM_RECENT_LIST_INDEX"` | C |
| `0x7000caa0b0` | fills the team table at `x0+0x68` with the `0x3e190000` constant and the `0x4000000000000000`/`0x4040000`... | C |
| `0x7000caa300` | TeamSelect_Franchise list build (slot 8): `f_7000df0e34` then team rows with the `"-$%.2fM"` salary t... | C |
| `0x7000caa5f4` | sets flags at `+0x59a8+0x78`, `+0x58b8` and `+0x5a18` to 1 | I |
| `0x7000caa760` | marks the save dirty through `SaveUtil` `f_70004dda60` then `f_70004dde54` | C |
| `0x7000caa83c` | on index >= 1 calls `f_700076c320`/`f_70007b15dc` and ends with `f_70004dde54` ("`ResetOnlineKeyboardSta`... | C |
| `0x7000caa880` | builds `GM_DATA` rows, seeding floats with -1.0 and calling `f_7000cab2e0` | I |
| `0x7000caadb0` | returns `0x1d` when field `+0x74` equals a computed value | I |
| `0x7000caaef4` | TeamSelect_Franchise slot 11: compares the `+0x29e2` halfword against the table at `+0x59a8` (and +0x... | C |
| `0x7000cab15c` | destructor: calls `f_7000c9b6d4` then frees this | I |
| `0x7000cab180` | returns the `+0x302` name pointer; the "`TeamSelect_Franchise`" screen identifier | C |
| `0x7000cab18c` | writes a 3-word view struct at `x8` from [`+0x210`] and [`+0x718`]`+0x10` (TeamSelect_Franchise vtable sl... | I |
| `0x7000cab1b0` | slot-1 free thunk of vtable `0x70021c9648`: frees `x0` with no destructor work of its own | C |
| `0x7000cab1b4` | slot 2 (vtable `0x70021c9648`): `+0x18` key compared with `x3`, then tail `f_700089b3c0` over the `+0x10` t... | I |
| `0x7000cab240` | slot 3 (vtable `0x70021c9648`): the null/key/`+0xc0` triple guard, then a musttail dispatch through `x1` | I |
| `0x7000cab290` | slot 4 getter (vtable `0x70021c9648`): returns the qword at `+0x18` | I |
| `0x7000cab298` | slot 5 of vtable `0x70021c9648`: returns the constant 1 | I |
| `0x7000cab2a0` | calls `f_700088feb8` then tail-calls `f_70008b8530` with `x19` saved (vtable `0x70021c9688` slot 1) | I |
| `0x7000cab2c4` | adjustor thunk: this-pointer = `+0x10` + (`+0x20` >> 1), then jump through slot `x4` (vtable `0x70021c9688`) | I |
| `0x7000cab2e0` | grows a vector from begin/end at +0 via `f_7000cab450` | I |
| `0x7000cab450` | vector throw path at `+0x4c0`: calls the length_error reporter `f_700000e650` and never returns; 3 tr... | C |
| `0x7000cab470` | tail-call thunk into `f_7000cab480`, slot 514, which uses `"TRAINING_PROGRESSION_MODIFY"` | C |
| `0x7000cab480` | fills the training-progression descriptor from `+0x238`/`+0x268` using the `+0x507` and `+0x42f` string o... | C |
| `0x7000cab5c4` | parses int argument into `+0xa0` through `f_7000cac100`, returns 2 | I |
| `0x7000cab634` | parses the "`left`" key: loads the string from `x3`, walks its first byte and hands it to strcmp pl... | C |
| `0x7000cab8e0` | handles the "`FranchiseTrainingExit`" payload: works over the `calendar_date`/`player_ids`/... | C |
| `0x7000cac084` | reads the `PlayerCardPrev`/Next input and compares it with the dword at `+0xa4`, returning 2 when it... | C |
| `0x7000cac100` | clears a buffer and fills entries in a loop via `f_700183bb94` | I |
| `0x7000cac3d0` | stores script int as pair at `+0x98` and `+0x9c` | I |
| `0x7000cac47c` | constructor: memsets `0x4a9` bytes at `+0x1040` then tail `f_7000cac100` | I |
| `0x7000cac760` | `TrainingAssignments` list build (slot 8): `f_7000df0e34`, rows via `f_70004365f8`/`f_70006587a8`, closin... | C |
| `0x7000cacb3c` | stores the mode 2 at `+0x98` and copies `x8` into `+0xa0` after `f_70007df4cc`, then tail `f_7000cac100` | I |
| `0x7000cacb70` | tail-call thunk to `f_70007df4d0`, slot 7 of the `TrainingAssignments` vtable | C |
| `0x7000cacb74` | memsets a buffer described by pointer and length at `x2` | I |
| `0x7000cacbdc` | destructor: calls `f_70007e10f0` then frees this | I |
| `0x7000cacc00` | returns the `+0x4a8` name pointer; the "`TrainingAssignments`" screen identifier | C |
| `0x7000cacc0c` | writes a 3-word view struct at `x8` from [`+0x248`] and [`+0x718`]`+0x10` (`TrainingAssignments` vtable slo... | I |
| `0x7000cacc30` | free-only slot 1 thunk of vtable `0x70021c97a8`: tail `f_70005b19d0`, nothing else | C |
| `0x7000cacc34` | slot 2 (vtable `0x70021c97a8`): `+0x18`-vs-`x3` key guard, then tail `f_700089b3c0` with the `+0x10` table... | I |
| `0x7000caccc0` | slot 3 (vtable `0x70021c97a8`): guards on `x1`, the `+0x18` key and [`+0xc0`], then dispatches virtually... | I |
| `0x7000cacd10` | slot 4 getter (vtable `0x70021c97a8`): returns the qword at `+0x18` | I |
| `0x7000cacd18` | slot 5 of vtable `0x70021c97a8`: returns the constant 1 | I |
| `0x7000cacd20` | calls `f_700088feb8` then tail-calls `f_70008b8530`, keeping `x19` in `sp+0x10` (vtable `0x70021c97e8` slot 1) | I |
| `0x7000cacd44` | adjustor thunk from `+0x10` plus half of `+0x20`, jumping through the slot index in `x4` (vtable `0x7002`... | I |
| `0x7000cacd60` | checks option keys `0x24` and `0x26`, then reads `+0x578` | I |
| `0x7000cace10` | queries option `0x96`, stores byte at `+0x574` and sorts `0x960` bytes | I |
| `0x7000cacf0c` | stores script int argument at `+0x570` | I |
| `0x7000cacf4c` | stores script int argument at `+0x578` | I |
| `0x7000cacf8c` | formats the scout hire/fire confirmation with snprintf from "`Hire %1 to your pool of scouts?`" a... | C |
| `0x7000cad170` | tail-call thunk into `f_7000cad180`, slot 515, the routine that uses `"CURRENT_ANNUAL_SALARY"` | C |
| `0x7000cad180` | fills the scout-staff table at `x0+0x508` (`0x260` bytes, `x12`=0x5) from `+0x290`/`+0x2a0`/`+0x2b0`, then ta... | C |
| `0x7000cad3f8` | `HireScout` list build (slot 8): `f_7000df0e34` then scout rows via `f_7000761c84`/`f_7000761c10` with "... | C |
| `0x7000cad9f0` | constructor: installs vtable and copies `+0xa80` pointer to `+0x560` | I |
| `0x7000cada7c` | when low byte of `+0x578` is not `0x95`, tail-calls `f_7000cace10` | I |
| `0x7000cadb58` | calls `f_70007df4cc` then tail-calls `f_7000cace10` (`HireScout` vtable `0x70021c9888` slot 6) | C |
| `0x7000cadb7c` | tail-call thunk to `f_70007df4d0`, slot 7 of the `HireScout` vtable | C |
| `0x7000cadb80` | sort comparator on ints at `+0x8`, tail `f_70007e10f0` | I |
| `0x7000cadba8` | non-deleting destructor stub for the `HireScout` widget: bare tail into `f_70007e10f0` | C |
| `0x7000cadbac` | destructor: calls `f_70007e10f0` then frees this | I |
| `0x7000cadbd0` | returns the `+0xa83` name pointer; the "`HireScout`" screen identifier | C |
| `0x7000cadbdc` | writes a 3-word view struct at `x8` from [`+0x290`] and [`+0x718`]`+0x10` (`HireScout` vtable slot 10) | I |
| `0x7000cadc00` | slot-1 free thunk (vtable `0x70021c98f0`): the deleting destructor is just a tail call to free | C |
| `0x7000cadc04` | slot 2 (vtable `0x70021c98f0`): compares the `+0x18` key with `x3`, then tail `f_700089b3c0` with the +0x... | I |
| `0x7000cadc90` | slot 3 (vtable `0x70021c98f0`): null `x1`, low key or empty [`+0xc0`] all return early; otherwise a mus... | I |
| `0x7000cadce0` | slot 4 getter (vtable `0x70021c98f0`): returns the qword at `+0x18` | I |
| `0x7000cadce8` | slot 5 of vtable `0x70021c98f0`: returns the constant 1 | I |
| `0x7000cadcf0` | calls `f_700088feb8` then tail-calls `f_70008b8530` preserving `x19` (vtable `0x70021c9930` slot 1) | I |
| `0x7000cadd14` | adjustor thunk using `+0x10` and half of `+0x20`, dispatching through slot `x4` (vtable `0x70021c9930`) | I |
| `0x7000cadd30` | free-only slot 1 thunk of vtable `0x70021c9958`: releases `x0` without a destructor body | C |
| `0x7000cadd34` | adjustor thunk: this-pointer = `+0x10` + (`+0x20` >> 1), then jump through the slot in `x4` (vtable 0x7... | I |
| `0x7000cadd50` | zeroes the 24-byte pool header at `x0`: clears `+0x10` and the `+0x0`/`+0x8` pair; called once when the "... | C |
| `0x7000cadd60` | plain tail-call thunk into `f_7000cadd70`, the first hop toward the All-Star ballot table builder | I |
| `0x7000cadd70` | second hop: tail-calls `f_7000cadd80`, slot 516, the routine that uses `"IS_PITCHER_STATS_TAB"` | C |
| `0x7000cadd80` | builds the All-Star ballot table from `+0x2b8` ("`VOTES`", "`CURR_POS`", "`LEAGUE_STR`") and passes... | C |
| `0x7000cadee4` | gets a list element via `f_7000df0e34` and reads it | I |
| `0x7000cadfa4` | compares argument string with text at `+0x896` using strcasecmp | I |
| `0x7000cae03c` | matches argument against `+0x896` then calls RStick_Up/RStick_Down handlers | C |
| `0x7000cae110` | reads the `PlayerCardPrev`/Next input, masks the code to a byte and compares it with `0x31`, returning 0 | C |
| `0x7000cae184` | `AllStarVoting` list build (slot 8): `f_7000df0e34` then rows via `f_7000def844`/`f_700047f664`, closing... | C |
| `0x7000cae35c` | constructor: zeroes `+0x98`..`+0xb8` then tail `f_7000cae600` | I |
| `0x7000cae398` | creates the "`AllStarVotingView Pool`": operator new[]\(`0x4b0`), zeroes the header via `f_7000cadd5`... | C |
| `0x7000cae600` | reads count at `+0x6c0+0x38` and loops building rows | I |
| `0x7000cae700` | frees buffer at `+0xb8`, zeroes it, tail teardown `f_70007df4d0` | I |
| `0x7000cae770` | formats one stat line by snprintf using the "`%d K`" template, after reshuffling the three regist... | C |
| `0x7000cae968` | destructor: calls `f_70007e10f0` then frees this | I |
| `0x7000cae98c` | returns the `+0x887` name pointer; the "`AllStarVoting`" screen identifier | C |
| `0x7000cae998` | writes a 3-word view struct at `x8` from [`+0x2d0`] and [`+0x718`]`+0x10` (`AllStarVoting` vtable slot 10) | I |
| `0x7000cae9bc` | slot-1 free thunk of vtable `0x70021c9a30`: tail `f_70005b19d0` and nothing else | C |
| `0x7000cae9c0` | slot 2 (vtable `0x70021c9a30`): the `+0x18`-vs-`x3` key guard, then tail `f_700089b3c0` over the `+0x10` table | I |
| `0x7000caea4c` | slot 3 (vtable `0x70021c9a30`): checks `x1`, the `+0x18` key and [`+0xc0`] before a musttail dispatch thr... | I |
| `0x7000caea9c` | slot 4 getter (vtable `0x70021c9a30`): returns the qword at `+0x18` | I |
| `0x7000caeaa4` | slot 5 of vtable `0x70021c9a30`: returns the constant 1 | I |
| `0x7000caeaac` | calls `f_700088feb8` then tail-calls `f_70008b8530`, with `x19` kept in `sp+0x10` (vtable `0x70021c9a70` sl... | I |
| `0x7000caead0` | adjustor thunk from `+0x10` plus half of `+0x20` with one unreachable trap site; dispatches through s... | I |
| `0x7000caeaf0` | plain tail-call thunk into `f_7000caeb00`, the first hop toward the player-name table builder | I |
| `0x7000caeb00` | second hop: tail-calls `f_7000caeb10`, slot 517, the routine that uses `"PLAYERS_FIRSTNAME"` | C |
| `0x7000caeb10` | builds the player-name table from `+0x2f8` ("`PLAYERS_FIRSTNAME`", "`PLAYERS_LASTNAME`", "... | C |
| `0x7000caed54` | walks a list via `f_7000df0e34` and tests byte at `+0x34` | I |
| `0x7000caf204` | zeroes `0x2a0` bytes of an object, tail memset | I |
| `0x7000caf214` | handles the "`down`" navigation key: loads the string from `x3`, strcasecmp's it and reads the dwor... | C |
| `0x7000caf344` | compares the `PlayerCardPrev`/Next input code with the byte at `+0xa7` and routes into `f_700180ef20`/f... | C |
| `0x7000caf3f8` | parses int argument then updates fields via `f_700180ef20`/`f_700180f368` | I |
| `0x7000caf4d0` | clears `0x4510` bytes at `+0x98` then rebuilds via `f_7000caf850` | I |
| `0x7000caf850` | fills a table, comparing names and formatting floats with %1.2f | I |
| `0x7000cb0094` | view slot 8 walks the list with `f_7000df0e34` and calls `f_7000caed54` | I |
| `0x7000cb0470` | copies at most `0xff` chars, terminates, then strcat | I |
| `0x7000cb04a4` | constructor: zeroes `+0x98`..`+0xa8` and installs vtable | I |
| `0x7000cb04dc` | non-deleting destructor stub for the Awards widget: tail `f_70007e10f0`, called by the deleting des... | C |
| `0x7000cb04e0` | destructor: calls `f_7000cb04dc` then frees this | I |
| `0x7000cb0504` | stores `0x1900` at `+0xa4` and `f_700185be70` result at `+0xa0` | I |
| `0x7000cb05c4` | looks up option `0x13` and stores `0x1918` or a default | I |
| `0x7000cb069c` | allocates the `+0x98` buffer when null then tail `f_7000cb0504` | I |
| `0x7000cb0800` | frees buffer at `+0x98` and tail-calls `f_70007df4d0` | I |
| `0x7000cb0838` | returns the `+0x250` name pointer; the "`Awards`" screen identifier | C |
| `0x7000cb0844` | writes a 3-word view struct at `x8` from [`+0x310`] and [`+0x718`]`+0x10` (Awards vtable slot 10) | I |
| `0x7000cb0868` | slot-1 free thunk of vtable `0x70021c9b48`: a bare tail call to free on `x0` | C |
| `0x7000cb086c` | slot 2 (vtable `0x70021c9b48`): `+0x18` key vs `x3` early-out, then tail `f_700089b3c0` with `+0x10` in `x8` | I |
| `0x7000cb08f8` | slot 3 (vtable `0x70021c9b48`): the three guards on `x1`, the `+0x18` key and [`+0xc0`], then dispatch th... | I |
| `0x7000cb0948` | slot 4 getter (vtable `0x70021c9b48`): returns the qword at `+0x18` | I |
| `0x7000cb0950` | slot 5 of vtable `0x70021c9b48`: returns the constant 1 | I |
| `0x7000cb0958` | calls `f_700088feb8` then tail-calls `f_70008b8530` with `x19` saved (vtable `0x70021c9b88` slot 1) | I |
| `0x7000cb097c` | adjustor thunk (`+0x10` plus half of `+0x20`) dispatching through slot `x4` (vtable `0x70021c9b88`); two... | I |
| `0x7000cb09a0` | plain tail-call thunk into `f_7000cb09b0`, the first hop toward the mug-index table builder | I |
| `0x7000cb09b0` | second hop: tail-calls `f_7000cb09c0`, slot 518, the routine that uses `"CURR_MUG_INDEX"` | C |
| `0x7000cb09c0` | builds the player status table from `+0x338` ("`STATUS`", "`SHORT_STATUS`", "`CURR_DATA`") and hand... | C |
| `0x7000cb0b54` | walks the list with `f_7000df0e34` ending in `f_7000df0f50` | I |
| `0x7000cb0c24` | large handler: parses two 16-bit args via `f_7001812190` then dispatches | I |
| `0x7000cb14f0` | parses args with `f_7001812190`, clears table, fills via `f_700181a6bc` | I |
| `0x7000cb18a4` | indexes dword array `+0x138` by byte `+0xa0` and tests it | I |
| `0x7000cb190c` | reads the `PlayerCardPrev`/Next input and returns 0 unless the byte at `+0xa0` is at most `0x10` | C |
| `0x7000cb1990` | advances byte cursor at `+0xa0` wrapping at `0x10`, clears `+0x9c` | I |
| `0x7000cb19b4` | decrements byte cursor at `+0xa0` wrapping to `0x10`, clears `+0x9c` | I |
| `0x7000cb19dc` | `ContractStatus` list build (slot 8): copies the dword at `[x1]` to the stack, then fills rows via f_... | C |
| `0x7000cb1c24` | constructor: zeroes `+0x98`..`+0xa8` and stores allocation at `+0x130` | I |
| `0x7000cb1c98` | indexes the row table at `+0x308` by (`x1`-1) and allocates its view data through `f_700055b900`/f_7000... | C |
| `0x7000cb2004` | teardown: resets fields when arg non-negative, tail `f_70007df4d0` | I |
| `0x7000cb20c0` | reads 16-bit id at `x8` and counts matches via `f_7001843da0` | I |
| `0x7000cb217c` | destructor: calls `f_70007e10f0` then frees this | I |
| `0x7000cb21a0` | returns the `+0xb` name pointer; the "`ContractStatus`" screen identifier | C |
| `0x7000cb21ac` | writes a 3-word view struct at `x8` from [`+0x358`] and [`+0x718`]`+0x10` (`ContractStatus` vtable slot 10) | I |
| `0x7000cb21d0` | slot-1 free thunk of vtable `0x70021c9c90`: tail `f_70005b19d0` releases `x0` directly | C |
| `0x7000cb21d4` | slot 2 (vtable `0x70021c9c90`): the `+0x18`-vs-`x3` key guard, then tail `f_700089b3c0` over the `+0x10` table | I |
| `0x7000cb2260` | slot 3 (vtable `0x70021c9c90`): rejects null `x1`, a key below `x3` or [`+0xc0`]==0, else a musttail disp... | I |
| `0x7000cb22b0` | vtable `0x70021c9c90` slot 4 getter: returns the pointer stored at `+0x18` of the object at `x0` | I |
| `0x7000cb22b8` | vtable `0x70021c9c90` slot 5 constant: returns 1 (a type/flag predicate) | I |
| `0x7000cb22c0` | vtable `0x70021c9cd0` slot 1: saves `x19`, calls `f_700088feb8` and tail-calls `f_70008b8530` | I |
| `0x7000cb22e4` | pointer-to-member thunk: rebases this from `+0x10` by `+0x20`>>1 and tail-jumps through the loaded slot | I |
| `0x7000cb2300` | builds a roster view from fields `+0xf2` and `+0x1a6` | I |
| `0x7000cb2654` | reads a script byte and forwards it to `f_7001824c18`(`0x1b`) | I |
| `0x7000cb2790` | reads script byte, calls `f_7001824c18`(`0x1b`) then `f_70008a7b70` | I |
| `0x7000cb28a4` | accepts 16-bit arg up to `0x1d` then rebuilds strings with `EMPTY` | I |
| `0x7000cb2a4c` | reads 16-bit arg and calls `f_70007567f0` with it | I |
| `0x7000cb2bd0` | loops `0x13` entries at `+0xf2` comparing against `f_7001824b74` results | I |
| `0x7000cb2d30` | resolves an object via `f_7000cf3e84` then calls `f_7000cf46f4` | I |
| `0x7000cb2d94` | resolves via `f_7000cf3e84` then calls `f_7000cf4530` on `+0xa5a` | I |
| `0x7000cb2e00` | one-line thunk tail-calling `f_7000cb2e10`, the table builder that uses `"LINEUP_INVALID"` | I |
| `0x7000cb2e10` | builds the vtable slot 519 UI table: writes the `LINEUP_INVALID`/`ROSTER_INVALID`/`40MAN_INVALID`... | C |
| `0x7000cb2f7c` | CPURosterControl slot 8: walks all teams and rosters to fill the view via `f_7000df0e34`/`f_7000df0aa0` | C |
| `0x7000cb3330` | constructor: installs vtable and zeroes `0x12c` bytes | I |
| `0x7000cb336c` | 4-byte base teardown thunk: vtable `0x70021c9db8` slot 0 tail-calls `f_70007e10f0` | I |
| `0x7000cb3370` | destructor: calls `f_7000cb336c` then frees this | I |
| `0x7000cb3394` | slot 6 of vtable `0x70021c9db8`: calls `f_70007df4cc`, clears the `+0x948` byte, sets the `+0x388` flag,... | I |
| `0x7000cb33fc` | maps a mode-transition id to one of the CPURosterCtrl transition names and copies it out with str... | C |
| `0x7000cb35c0` | slot 7 of vtable `0x70021c9db8`: calls `f_70007df4d0`/`f_7000736690` then rewrites the low 9 bits of th... | I |
| `0x7000cb3740` | returns the name string "`CPURosterControl`" at this`+0x345` for vtable slot 4 | C |
| `0x7000cb374c` | slot 10 of vtable `0x70021c9db8`: writes a 3-word result (value from `+0x3b0`, pointer from `+0x718`+0x... | I |
| `0x7000cb3770` | vtable `0x70021c9e20` slot 1 delete thunk: tail free(this) | C |
| `0x7000cb3774` | pointer-to-member thunk for vtable `0x70021c9e20` slot 2: rebases this and tail-jumps through the slot | I |
| `0x7000cb3790` | vtable `0x70021c9e48` slot 1 delete thunk: tail free(this) | C |
| `0x7000cb3794` | vtable `0x70021c9e48` slot 2 grow/insert helper: compares the `+0x18` capacity with `x3`, calls f_70008... | I |
| `0x7000cb3820` | vtable `0x70021c9e48` slot 3: guards on `x1`, the `+0x18` extent and the `+0xc0` pointer, then dispatches... | I |
| `0x7000cb3870` | vtable `0x70021c9e48` slot 4 getter: returns the 64-bit field at `+0x18` | I |
| `0x7000cb3878` | vtable `0x70021c9e48` slot 5 constant: returns 1 | I |
| `0x7000cb3880` | vtable `0x70021c9e88` slot 1: save `x19`, call `f_700088feb8`, tail `f_70008b8530` | I |
| `0x7000cb38a4` | pointer-to-member thunk for vtable `0x70021c9e88` slot 2 | I |
| `0x7000cb38c0` | initialises three pointers at +0..`+0x20` to base`+0xc29` | I |
| `0x7000cb38d8` | builds a label row: stores `x1` at `+0x0`, calls `f_700186a76c`, formats a number-plus-text line with s... | I |
| `0x7000cb39a0` | thin thunk tail-calling `f_7000cb39b0` | I |
| `0x7000cb39b0` | thunk tail-calling `f_7000cb39c0`, the table builder for `CURRENT_INJURY_STR` | I |
| `0x7000cb39c0` | vtable slot 520 injury-list table: fills `PLAYER`/`HEADER`/`DL_TIME`/`INJURY_TYPE`/`NUM_LINES` ce... | C |
| `0x7000cb3bc4` | walks a list via `f_7000df0e34` and formats items with `f_7000df0f50` | I |
| `0x7000cb3cd4` | when `+0xd00` set, resolves a key via `f_7000cb5760` and reads it | I |
| `0x7000cb3db0` | largest routine in batch: multi-state update calling `f_7000c9dfe0` and view helpers | I |
| `0x7000cb4350` | parses text and int args into fields, returns 2 | I |
| `0x7000cb4494` | prev/next injured-player action: if `+0xd08` is set calls `f_70004d76d0` with this`+0x148` and this`+0x3`... | C |
| `0x7000cb44d0` | prev/next manage-player action: if `+0xd08` is set calls `f_70004d76d0` with this`+0x1a` and this`+0xb32`... | C |
| `0x7000cb450c` | stores `x1` at `+0xd20` and links itself into list at `+0x3e8` | I |
| `0x7000cb49c8` | stores `+0xd20`, joins two strings with `%s` `%s`, resolves injury key | I |
| `0x7000cb4b98` | returns 2 after checking option `0x13` equals 4 | I |
| `0x7000cb4c18` | injury tab setup: calls `f_700076c680`/`f_700076bc80`, tests menu id `0x26` and stores the tab value at... | C |
| `0x7000cb4cf0` | second injury-tab setup path with two trap sites; returns 2 when the `0x26` menu test fails | C |
| `0x7000cb4dd0` | resolves injury-table entry then calls `f_700183acb4` on it | I |
| `0x7000cb500c` | resolves a key then reads the counter at `+0xcf8` | I |
| `0x7000cb5200` | increments index `+0xcf8` wrapping at `0x6b` and copies to `+0xcfc` | I |
| `0x7000cb5268` | decrements index `+0xcf8` with wrap to `0x6c` and copies to `+0xcfc` | I |
| `0x7000cb52d4` | increments `+0xcfc` while it stays below the `f_7001869ba0` result | I |
| `0x7000cb5314` | decrements `+0xcfc` when above the `f_7001869bb4` result by 2 | I |
| `0x7000cb5358` | resets index `+0xcf8` to 2 and stores converted value at `+0xcfc` | I |
| `0x7000cb53b8` | parses int argument and looks up an injury-table entry, returns bool | I |
| `0x7000cb54c4` | `DisabledList` slot 8 row builder: calls `f_7000df0e34`/`f_7000df0aa0` and the `DISABLED_LIST_INJURY_TAB`... | C |
| `0x7000cb5760` | looks up and tests the `DISABLED_LIST_INJURY_TABLE` entry; returns 0/1, nine callers | C |
| `0x7000cb5830` | constructor: zeroes `+0xcf0`..`+0xd08` and installs vtable | I |
| `0x7000cb589c` | handles command 3 by resolving a table entry and updating it | I |
| `0x7000cb599c` | switch on action id 1,2,3 calling `f_7000cb5adc` or `f_7000cb3db0` | I |
| `0x7000cb5adc` | builds text for entry `+0xd08` with `%s`. `%s` | I |
| `0x7000cb5db8` | same text build for `+0xd08` using `f_700184a7f0` | I |
| `0x7000cb6130` | acquires the `RosterView` Pool, allocates `+0xd10` buffer, tail `f_7000cb3db0` | C |
| `0x7000cb61d8` | frees buffers at `+0xd10` and `+0xd18` | I |
| `0x7000cb6218` | destructor: calls `f_7000cddcf0` then frees this | I |
| `0x7000cb623c` | returns the name string "`DisabledList`" at this`+0xe41` for vtable slot 4 | C |
| `0x7000cb6248` | slot 10 of vtable `0x70021ca078`: writes a 3-word result from `+0x410` and `+0x718+0x10` through `x8` | I |
| `0x7000cb626c` | vtable `0x70021ca0e0` slot 1 delete thunk: tail free(this) | C |
| `0x7000cb6270` | vtable `0x70021ca0e0` slot 2 container grow helper: bounds-checks `+0x18` against `x3` before `f_70008b8`... | I |
| `0x7000cb62fc` | vtable `0x70021ca0e0` slot 3: validates `x1`, the `+0x18` extent and the `+0xc0` pointer, then indirect-d... | I |
| `0x7000cb634c` | vtable `0x70021ca0e0` slot 4 getter for the `+0x18` field | I |
| `0x7000cb6354` | vtable `0x70021ca0e0` slot 5 constant returning 1 | I |
| `0x7000cb635c` | vtable `0x70021ca120` slot 1: call `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000cb6380` | pointer-to-member thunk for vtable `0x70021ca120` slot 2 | I |
| `0x7000cb639c` | vtable `0x70021ca148` slot 1 delete thunk: tail free(this) | C |
| `0x7000cb63a0` | pointer-to-member thunk for vtable `0x70021ca148` slot 2, with one unreachable trap site | I |
| `0x7000cb63c0` | thunk tail-calling `f_7000cb63d0` | I |
| `0x7000cb63d0` | thunk tail-calling `f_7000cb63e0`, the draft-board table builder using `NUM_DRAFTED_PLRS` | I |
| `0x7000cb63e0` | vtable slot 521 draft board: fills `DRAFT_PLAYER`/`ELIGIBLE_PLR`/`DRAFT_PICK_TEAM` cells from +0x... | C |
| `0x7000cb67a8` | `Rule5Draft` slot 8: 545-line layout of the draft board rows using the "`^c%d^`" colour prefix and... | C |
| `0x7000cb6f80` | resets output cursor at `x4` and enumerates via `f_7000def8c8` | I |
| `0x7000cb70a0` | looks up index up to 0xb via `f_7000def844` and writes to `x3` | I |
| `0x7000cb7190` | vtable `0x70021ca290` slot 0 teardown thunk: tail-calls `f_7000ccff84`; three callers | I |
| `0x7000cb7194` | resets the "`DraftView Pool`" container: calls `f_70007df4cc`, looks up "TempPoolName" via `f_700055`... | C |
| `0x7000cb7280` | draft transition switch: routes `x1` in 0..4 to the `Rule5Draft`/`ExitDraftSelection` transition ids an... | C |
| `0x7000cb7544` | teardown: clears `0x7e90`-byte table at `+0x2a10`, sets `+0x2a60` flag | I |
| `0x7000cb75bc` | clears the byte flag at this`+0x2a60` and returns 0 | I |
| `0x7000cb75cc` | sets the byte flag at this`+0x2a60` to 1 and returns 0 | I |
| `0x7000cb75e0` | loops roster entries from `+0x6c0` calling `f_70007359f0` per index | I |
| `0x7000cb7720` | increments index `+0x2a5c` wrapping at count from `+0xef8` | I |
| `0x7000cb7748` | decrements index at `+0x2a5c` and clamps at zero | I |
| `0x7000cb7780` | initialises the `FantasyDraftRoundsScroller` state: zeroes `+0x2a68` and stores the scroller index... | C |
| `0x7000cb77f4` | picks `DraftRoundsScroller` or `FantasyDraftRoundsScroller` from the `+0x2a60` flag and copies the... | C |
| `0x7000cb7908` | clears `0x7e90` and `0x6838`-byte tables at `+0x2a10`/`+0x2a48` | I |
| `0x7000cb7948` | returns byte at `+0x434` from the pointer in `x8` | I |
| `0x7000cb7960` | stores `+0x2868`, memsets `0xd070` bytes then rebuilds via `f_7000def844` | I |
| `0x7000cb7c5c` | reads key at `+0xef8+0x8`, calls `f_7000666d38`, stores index `+0x2a5c` | I |
| `0x7000cb7ef8` | `DraftRoundsScroller` variant of the scroller init: zeroes `+0x2a68`, calls `f_7000aac4c4` and writes t... | C |
| `0x7000cb7f6c` | parses int argument and applies it via `f_7000717d50` | I |
| `0x7000cb7fd4` | prev/next player card step: reads the delta into a stack halfword, calls `f_70008bb110` and f_70006... | C |
| `0x7000cb8064` | checks flag at `+0xef8+0x14` then rebuilds list via `f_7000c9dba4` | I |
| `0x7000cb838c` | constructor: base `f_7000ccff20` then memsets `0x168` bytes at `+0x2a64` | I |
| `0x7000cb8418` | destructor: `f_7000cb7190` then free, tail `f_7000cb7194` | I |
| `0x7000cb843c` | vtable `0x70021ca290` slot 6: 4-byte tail thunk to the `DraftView` pool reset `f_7000cb7194` | I |
| `0x7000cb8440` | stores script int argument at `+0x2a54` | I |
| `0x7000cb8480` | stores script int argument at `+0x2a58` | I |
| `0x7000cb84c0` | advances cursor byte `+0x2868`, reads `+0x2a54`, calls `f_7000cb7c5c` | I |
| `0x7000cb85b0` | rebuilds the draft list with memset `0x188`, qsort and count `+0x2868` | I |
| `0x7000cb8760` | zeros the 32-bit field at this`+0x2a58` and returns 0 | I |
| `0x7000cb876c` | zeros the 32-bit field at this`+0x2a54` and returns 0 | I |
| `0x7000cb8778` | initialises the player-position tab from the `FantasyDraftPlayerPositionTab` node and stores the... | C |
| `0x7000cb8828` | prev/next left-player card step: tests `f_70008bb110` then the `+0x2868` index and shows the card via... | C |
| `0x7000cb8958` | prev/next right-player card step: 118 lines over `f_70008bb110`, `f_7000cd0660` and `f_700076c680`, the... | C |
| `0x7000cb8af8` | returns plus or minus 1 by comparing first char with `0x31` | I |
| `0x7000cb8b54` | getter for the scroller index: adds `0x420` to `x8` and returns the 32-bit field at `+0x10` | I |
| `0x7000cb8b64` | `DraftPlayers` slot 8 row builder: `f_7000df0e34`/`f_7000df0aa0` then `f_7000cb67a8` and `f_700066373c` | C |
| `0x7000cb8d5c` | constructor: base `f_7000ccff20`, clears `+0x3b6c`, memsets `0x168` bytes | I |
| `0x7000cb8e10` | destructor: `f_7000cb7190` then free; stores `+0x3b60` afterwards | I |
| `0x7000cb8e34` | resets `DraftPlayers` state: calls `f_7000cb7194`, sets the `+0x3b70` flag and writes all-ones into +0x... | I |
| `0x7000cb8e74` | teardown: clears `0x7e90` and `0x6838`-byte tables, tail `f_70007df4d0` | I |
| `0x7000cb8f18` | calls `f_7001824c18`(`0x14`,1) then `f_7000717f8c`(0,0) | I |
| `0x7000cb8f44` | runs `f_70007b15b0` only when option `0x13` equals 3 | I |
| `0x7000cb8f70` | `FantasyDraftToDraftSelection` transition: tests the `+0x420` flag, calls `f_7000cb75e0` then `f_7000666`... | C |
| `0x7000cb9064` | calls `f_7000cb75e0` when byte at `+0x434` is set | I |
| `0x7000cb908c` | `FantasyDraft` to playoffs/franchise transition: calls `f_7001824c18`(`0x14`, 2) then the mode change v... | C |
| `0x7000cb9158` | sets `x0`=1 and calls `f_7000717d8c` when byte `+0x434` is set | I |
| `0x7000cb9188` | constructor: base `f_7000ccff20` then memsets `0x168` bytes at `+0x2a64` | I |
| `0x7000cb9214` | destructor: calls `f_7000cb7190` then frees this | I |
| `0x7000cb9238` | returns the name string "`Rule5Draft`" at this`+0xdb3` for vtable slot 4 | C |
| `0x7000cb9244` | slot 10 of vtable `0x70021ca290`: stores a 3-word result built from `+0x478` and `+0x718+0x10` through `x8` | I |
| `0x7000cb9268` | returns the name string "`DraftPlayers`" at this`+0xb23` for vtable slot 4 | C |
| `0x7000cb9274` | slot 10 of vtable `0x70021ca4c0`: writes the `+0x480` field and the `+0x718+0x10` pointer into `x8` | I |
| `0x7000cb9298` | returns the name string "`FantasyDraft`" at this`+0x5e4` for vtable slot 4 | C |
| `0x7000cb92a4` | slot 10 of vtable `0x70021ca690`: writes the `+0x488` field and the `+0x718+0x10` pointer into `x8` | I |
| `0x7000cb92c8` | vtable `0x70021ca6f8` slot 1 delete thunk: tail free(this) | C |
| `0x7000cb92cc` | pointer-to-member thunk for vtable `0x70021ca6f8` slot 2 | I |
| `0x7000cb92e8` | vtable `0x70021ca720` slot 1 delete thunk: tail free(this) | C |
| `0x7000cb92ec` | vtable `0x70021ca720` slot 2 element reserve helper: checks `+0x18` against `x3` and tail-calls f_70008... | I |
| `0x7000cb9378` | vtable `0x70021ca720` slot 3: extent and `+0xc0` checks, then indirect dispatch via `f_700089b6b0` | I |
| `0x7000cb93c8` | vtable `0x70021ca720` slot 4 getter for the `+0x18` field | I |
| `0x7000cb93d0` | vtable `0x70021ca720` slot 5 constant returning 1 | I |
| `0x7000cb93d8` | vtable `0x70021ca760` slot 1: call `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000cb93fc` | pointer-to-member thunk for vtable `0x70021ca760` slot 2 | I |
| `0x7000cb9418` | vtable `0x70021ca788` slot 1 delete thunk: tail free(this) | C |
| `0x7000cb941c` | vtable `0x70021ca788` slot 2 grow helper: compares the `+0x18` size with `x3` and tail `f_700089b3c0` | I |
| `0x7000cb94a8` | vtable `0x70021ca788` slot 3: guards on `x1`, the `+0x18` extent and `+0xc0`, then dispatches through `x1` | I |
| `0x7000cb94f8` | vtable `0x70021ca788` slot 4 getter for `+0x18` | I |
| `0x7000cb9500` | vtable `0x70021ca788` slot 5 constant returning 1 | I |
| `0x7000cb9508` | vtable `0x70021ca7c8` slot 1: call `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000cb952c` | pointer-to-member thunk for vtable `0x70021ca7c8` slot 2 | I |
| `0x7000cb9548` | vtable `0x70021ca7f0` slot 1 delete thunk: tail free(this) | C |
| `0x7000cb954c` | vtable `0x70021ca7f0` slot 2 grow helper: `+0x18` vs `x3` check, then `f_70008b84b0`/`f_700088fe80` and tai... | I |
| `0x7000cb95d8` | vtable `0x70021ca7f0` slot 3: bounds and null checks before the indirect dispatch via `f_700089b6b0` | I |
| `0x7000cb9628` | vtable `0x70021ca7f0` slot 4 getter for `+0x18` | I |
| `0x7000cb9630` | vtable `0x70021ca7f0` slot 5 constant returning 1 | I |
| `0x7000cb9638` | vtable `0x70021ca830` slot 1: call `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000cb965c` | pointer-to-member thunk for vtable `0x70021ca830` slot 2 | I |
| `0x7000cb9678` | vtable `0x70021ca858` slot 1 delete thunk: tail free(this); its sibling slot 2 is the container gro... | C |
| `0x7000cb967c` | grows a container: compares size `+0x18` with `x3`, allocates `0x18`-byte slots | I |
| `0x7000cb9710` | vtable `0x70021ca858` slot 3: extent and `+0xc0` checks, then indirect dispatch through `f_700089bd00` | I |
| `0x7000cb9760` | vtable `0x70021ca858` slot 4 getter for the `+0x18` field | I |
| `0x7000cb9768` | vtable `0x70021ca858` slot 5 constant returning 7 (element size hint, unlike the 1s elsewhere) | I |
| `0x7000cb9770` | vtable `0x70021ca898` slot 1 delete thunk: tail free(this) | C |
| `0x7000cb9774` | pointer-to-member thunk for vtable `0x70021ca898` slot 2 | I |
| `0x7000cb9790` | clears `0x341c` bytes then reports an assignment error via `f_7000720980` | C |
| `0x7000cb97f4` | parses int argument then writes it near `+0x4b7c` | I |
| `0x7000cb9850` | when byte `+0x6fe` equals `0x0b`, writes value at `+0x4b7c` | I |
| `0x7000cb98c4` | parses int argument and applies it via `f_7001824b74` | I |
| `0x7000cb9970` | initialises the `+0x4b78` block and enumerates via `f_7000def8c8` | I |
| `0x7000cb9a38` | uses the `+0x4b7c` table and calls `f_7000ce4430` | I |
| `0x7000cb9af0` | checks `+0x4b78` block validity then calls `f_7000cca730` | I |
| `0x7000cb9bf4` | parses an argument with `f_70008bb4d0` and updates rows via `f_7000ce45b0` | I |
| `0x7000cb9e70` | prev/next free-agent step: reads the `0x4b78` record at `x0`, checks `+0xc` and calls `f_7000def8c8`/f_70... | C |
| `0x7000cb9f64` | prev/next team-player step using the `0x4b7c` record: reads `+0x4`/`+0xc` and calls `f_7000ce45b0`/f_7000... | C |
| `0x7000cba010` | checks the `0x1ff` bitfield at object`+0x70` before refreshing | I |
| `0x7000cba140` | fills the `+0x4b78` block while its id stays below `0x7cf` | I |
| `0x7000cba2dc` | refreshes the right carousel: calls `f_70006b3c50` on the `+0xcf0` node, then `f_70007215f8`/`f_7000cba010` | C |
| `0x7000cba360` | thunk tail-calling `f_7000cba370`, the table builder using `TEAMPLAYER_INDEX` | I |
| `0x7000cba370` | vtable slot 522 roster table: fills `NUM_FREE_AGENTS`/`TEAM_PLR`/`CUR_VIEWED_POS` cells and tail... | C |
| `0x7000cba584` | `FreeAgents` slot 8 row builder: 275 lines over `f_7000df0e34`/`f_7000df0aa0`, `f_7000cba960` and f_7000c... | C |
| `0x7000cba960` | looks up index `x1`+1 in the `+0x4b78` block | I |
| `0x7000cbaa0c` | forwards to `f_7000ce4430` with base`+0x760` | I |
| `0x7000cbaa90` | enumerates entries and writes a result when `x3` is supplied | I |
| `0x7000cbaba4` | resolves entry `x1` in the `+0x4b7c` table via `f_7000ce45b0` | I |
| `0x7000cbac54` | constructor: sets up `+0x4b78` and `+0xcf8` blocks, tail `f_7000cddcf0` | I |
| `0x7000cbacc0` | vtable `0x70021ca9b0` slot 0 teardown thunk: tail-calls `f_7000cddcf0`; sole caller is the destructor | I |
| `0x7000cbacc4` | destructor: calls `f_7000cbacc0` then frees this | I |
| `0x7000cbace8` | slot 6 init: acquires `RosterView` Pool, initialises the `+0x4b7c` table | C |
| `0x7000cbae14` | vtable `0x70021ca9b0` slot 7: 12-byte tail thunk to `f_7000ce5324` holding two unreachable trap sites | I |
| `0x7000cbae20` | rebuilds and sorts the `+0x4b78` entry table with bound `0x7d0` | I |
| `0x7000cbb004` | returns the name string "`FreeAgents`" at this`+0x63b` for vtable slot 4 | C |
| `0x7000cbb010` | slot 10 of vtable `0x70021ca9b0`: writes the `+0x538` field and the `+0x718+0x10` pointer into `x8` | I |
| `0x7000cbb034` | vtable `0x70021caa18` slot 1 delete thunk: tail free(this) | C |
| `0x7000cbb038` | vtable `0x70021caa18` slot 2 grow helper: `+0x18` vs `x3` check, then `f_70008b84b0`/`f_700088fe80` and tai... | I |
| `0x7000cbb0c4` | vtable `0x70021caa18` slot 3: null/extent/`+0xc0` checks then indirect dispatch via `f_700089b6b0` | I |
| `0x7000cbb114` | vtable `0x70021caa18` slot 4 getter for `+0x18` | I |
| `0x7000cbb11c` | vtable `0x70021caa18` slot 5 constant returning 1 | I |
| `0x7000cbb124` | vtable `0x70021caa58` slot 1: call `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000cbb148` | pointer-to-member thunk for vtable `0x70021caa58` slot 2 | I |
| `0x7000cbb164` | vtable `0x70021caa80` slot 1 delete thunk: tail free(this) | C |
| `0x7000cbb168` | pointer-to-member thunk for vtable `0x70021caa80` slot 2 with three trap sites (40-byte span) | I |
| `0x7000cbb190` | thunk tail-calling `f_7000cbb1a0` | I |
| `0x7000cbb1a0` | thunk tail-calling `f_7000cbb1b0`, the table builder for `AWAY_SCORE_STR` | I |
| `0x7000cbb1b0` | vtable slot 523 scoreboard table: fills `TEAM`/`RECORD_STR`/`PITCHER_STR`/`RUNS_STR`/`HITS_STR`/... | C |
| `0x7000cbb4ac` | walks a list via `f_7000df0e34` into `f_700185cc34` for drawing | I |
| `0x7000cbb810` | clears `0x190` bytes at `+0x194` and zeroes pointer fields | I |
| `0x7000cbb87c` | sets flag `+0x1f4` to 1 then calls `f_7000cbc280` | I |
| `0x7000cbb89c` | clears flag `+0x1f4` then calls `f_7000cbc280` | I |
| `0x7000cbb8b8` | parses int argument and applies it via `f_70006ec3d4` | I |
| `0x7000cbb994` | reads a script byte and stores it at `+0x1e9` | I |
| `0x7000cbba98` | resolves an object then uses `+0x578` and `f_7000cbec10` | I |
| `0x7000cbbd70` | clears flag `+0xc1` then refreshes rows via `f_7000cbcdb0` | I |
| `0x7000cbbecc` | calls `f_700075c35c` on object at `+0x98` if present | I |
| `0x7000cbbeec` | compares cursor bytes `+0x1e8`/`+0x1e9` (limit `0x1d`) then refreshes rows | I |
| `0x7000cbc088` | when cursors `+0x1e9` and `+0x1e8` differ, reads `+0xcb0` and rebuilds rows | I |
| `0x7000cbc280` | sorts and fills the `GamesViewScroller` game list; six callers, calls qsort and `f_70018356fc` | C |
| `0x7000cbc5e8` | calls `f_70007aa380` and returns 0 | I |
| `0x7000cbc600` | parses int argument and forwards it to `f_7000cbeed0`, the simulator processor | C |
| `0x7000cbc654` | `TodaysGames` slot 8 row builder: 252 lines over `f_7000df0e34`/`f_7000df0aa0`, `f_7000df0ed0` and f_7000... | C |
| `0x7000cbc9b0` | constructor: installs vtable, zeroes `+0x1d0`/`+0x1d8` and `+0x1ec` | I |
| `0x7000cbca68` | vtable `0x70021cabc8` slot 0 teardown thunk: tail-calls `f_70007e10f0`; sole caller is the destructor | I |
| `0x7000cbca6c` | destructor: calls `f_7000cbca68` then frees this | I |
| `0x7000cbca90` | allocates the `+0x1d8` buffer and clears byte at `+0x359` | I |
| `0x7000cbcc54` | frees `+0x1d8`, zeroes the `+0x5a8` slot, tail `f_70007df4d0` | I |
| `0x7000cbcc98` | clamps value stored through pointer `+0x570` against `f_7001825e70`() | I |
| `0x7000cbccfc` | starts the sim processor: sets the byte at `+0x1f5` on the `+0xa30` object then calls `f_70008974fc` an... | C |
| `0x7000cbcdb0` | builds a formatted row with `%d`%s%d%s%d from option `0x1c` | I |
| `0x7000cbd044` | goes to the launch pad: sets `+0x1f5` on the `+0xa30` sim object, then runs the `f_7000aac4c4`/`f_70008a`... | C |
| `0x7000cbd0b0` | second `GamesViewScroller` list pass: 337 lines over the games array with `f_7000651f40`/`f_70018356`... | C |
| `0x7000cbd578` | formats a win-loss record with "`(%d-%d)`"; the body also carries the tc-codec footprint.cc asser... | C |
| `0x7000cbe260` | assembles a team name/record/abbreviation label: memset plus strcat over the record fields, 673 l... | I |
| `0x7000cbec10` | indexes dword table `+0xa0` by `x1` (0..`0x1d`) skipping -1 entries | I |
| `0x7000cbed00` | refreshes the games list when the `+0x1e9` index differs from `+0x1e8`: calls `f_7000cbc280`, `f_7001826`... | C |
| `0x7000cbeed0` | sim processor command handler: switches `x1` in 0..8 and re-sorts/refreshes via `f_7000cbc280` and f_... | C |
| `0x7000cbf178` | returns the name string "`TodaysGames`" at this`+0x186` for vtable slot 4 | C |
| `0x7000cbf184` | slot 10 of vtable `0x70021cabc8`: writes the `+0x5c0` field and the `+0x718+0x10` pointer into `x8` | I |
| `0x7000cbf1a8` | vtable `0x70021cac30` slot 1 delete thunk: tail free(this) | C |
| `0x7000cbf1ac` | vtable `0x70021cac30` slot 2 grow helper: `+0x18` vs `x3` check then `f_70008b84b0`/`f_700088fe80` and tail... | I |
| `0x7000cbf238` | vtable `0x70021cac30` slot 3: null/extent/`+0xc0` checks then indirect dispatch via `f_700089b6b0` | I |
| `0x7000cbf288` | vtable `0x70021cac30` slot 4 getter for `+0x18` | I |
| `0x7000cbf290` | vtable `0x70021cac30` slot 5 constant returning 1 | I |
| `0x7000cbf298` | vtable `0x70021cac70` slot 1: call `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000cbf2bc` | pointer-to-member thunk for vtable `0x70021cac70` slot 2 | I |
| `0x7000cbf2d8` | vtable `0x70021cac98` slot 1 delete thunk: tail free(this) | C |
| `0x7000cbf2dc` | pointer-to-member thunk for vtable `0x70021cac98` slot 2 | I |
| `0x7000cbf2f8` | constructor: base `f_7000cbfba8`, vtable from `+0xcb0`, tail `f_7000cbfbf0` | I |
| `0x7000cbf328` | slot 0 of vtable `0x70021cacc0`: 4-byte tail thunk to `f_7000cbfbf0` (base reset); nine callers | I |
| `0x7000cbf32c` | destructor: calls `f_7000cbf328` then frees this | I |
| `0x7000cbf350` | slot 6 init: calls `f_700186aa90` on `+0x780` then tail `f_70007df4d0` | I |
| `0x7000cbf394` | slot 7 of vtable `0x70021cacc0`: 4-byte tail thunk to `f_70007df4d0`, reached from two callers | I |
| `0x7000cbf398` | calls `f_70007c8da0` and returns 0 | I |
| `0x7000cbf3b0` | zeroes stack structs and formats rows via `f_7000480d58` | I |
| `0x7000cbf99c` | resolves an object via `f_70008a78ac` then calls `f_7000cbf3b0` | I |
| `0x7000cbfb2c` | returns the name string "`RTTS_Anywhere_Base`" at this`+0xd70` for vtable slot 4 | C |
| `0x7000cbfb38` | slot 10 of vtable `0x70021cacc0`: writes the `+0x740` field and the `+0x718+0x10` pointer into `x8`; one... | I |
| `0x7000cbfb60` | thunk tail-calling `f_7000cbfb70`, the `DUMMY` table builder | I |
| `0x7000cbfb70` | vtable slot 524 dummy row: writes the "`DUMMY`" label, sets a `0x20` size at `+0x16` and tail f_7000d... | C |
| `0x7000cbfba8` | constructor: base ctor, sets byte `+0x98` to `0xff`, installs vtable | I |
| `0x7000cbfbf0` | installs vtable from `+0x730` and destroys the `+0xb0` object | I |
| `0x7000cbfc58` | destructor: calls `f_7000cbfbf0` then frees this | I |
| `0x7000cbfc7c` | copies *`x1` to a stack temp and calls `f_7000df0aa0` with `+0x738` | I |
| `0x7000cbfcb8` | tests `f_7001825110` byte result and branches before calling `f_70008e04b0` | I |
| `0x7000cbff90` | reads the `+0xda8` object then calls `f_70018263f8` and `f_7001824f30` | I |

</details>
<details>
<summary><code>0x7000cc0000</code> to <code>0x7000cfffff</code> · 888 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000cc00f0` | allocates `0x28` and copies a `0x40`-byte string with strncpy | I |
| `0x7000cc01bc` | compares the field against "`HOME`" with strcmp and returns 0 or 2 depending on `f_7000cbfcb8` | C |
| `0x7000cc01f4` | roster position filter: strcasecmp against "`pitcher`"/"`positionplayer`" then walks the player list | C |
| `0x7000cc0350` | thunk tail-calling `f_7000cc0360`, the table builder using `HAVE_INDUCTEES` | I |
| `0x7000cc0360` | vtable slot 525 Hall of Fame table: fills `INDUCTEE`/`NUM_INDUCTEES`/`HOF_PLAYER`/`INDUCTEE_ROLE`... | C |
| `0x7000cc04dc` | virtual refresh: resolves list entry at `+0x98` and formats via `f_7000df0e34` | I |
| `0x7000cc0924` | constructor: vtable from `+0x600`, clears `+0x98`, stores `f_700183a6f4` result | I |
| `0x7000cc0b84` | vtable `0x70021c65f0` slot 0 base teardown thunk: tail-calls `f_70007e10f0`; two callers | I |
| `0x7000cc0b88` | `HallOfFameView` pool setup: clears the byte at `+0x3d90` and allocates the pool through `f_700055b900` | C |
| `0x7000cc0c30` | destructor: destroys the base and releases the object at `+0x308` | I |
| `0x7000cc0d00` | clears `0x190` bytes at `+0x98` then rebuilds via `f_70018265ac` | I |
| `0x7000cc0e70` | constructor: calls `f_7000cc0924` then sets vtable from `+0xe00` | I |
| `0x7000cc0ea0` | destructor: calls `f_7000cc0b84` then tail frees the object | I |
| `0x7000cc0ed0` | `HallOfFameInductees` slot 6: resets the `+0x3d90` pool byte and rebuilds the inductee list via f_700... | C |
| `0x7000cc0fc0` | returns the name string "`HallOfFameInductees`" at this`+0x1bf` for vtable slot 4 | C |
| `0x7000cc0fcc` | slot 10 of vtable `0x70021cae10`: writes the `+0x610` field and the `+0x718+0x10` pointer into `x8` | I |
| `0x7000cc0ff0` | vtable `0x70021cae78` slot 1 delete thunk: tail free(this) | C |
| `0x7000cc0ff4` | vtable `0x70021cae78` slot 2 grow helper: `+0x18` vs `x3` check, then `f_70008b84b0`/`f_700088fe80` and tai... | I |
| `0x7000cc1080` | vtable `0x70021cae78` slot 3: null/extent/`+0xc0` checks then indirect dispatch via `f_700089b6b0` | I |
| `0x7000cc10d0` | vtable `0x70021cae78` slot 4 getter for `+0x18` | I |
| `0x7000cc10d8` | vtable `0x70021cae78` slot 5 constant returning 1 | I |
| `0x7000cc10e0` | vtable `0x70021caeb8` slot 1: call `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000cc1104` | pointer-to-member thunk for vtable `0x70021caeb8` slot 2 | I |
| `0x7000cc1120` | constructor: zeros `+0x12d8` and `0x12c0` bytes, tails `f_7000cc158c` | I |
| `0x7000cc1190` | formats a label with sprintf and resets the `+0x12e8` state block | I |
| `0x7000cc158c` | allocates `0x28` via `f_70008b84b0` and builds a UI widget | I |
| `0x7000cc1694` | loads the `0x7c58` constant then calls `f_70008a1be0` and `f_7000cc2358` | I |
| `0x7000cc1700` | option parser: strcasecmp against "`false`", then applies the setting through `f_7000725020`/f_7000... | C |
| `0x7000cc1970` | walks the linked list at `+0x8` freeing nodes via `f_7000cc2358` | I |
| `0x7000cc1a00` | inserts an item: allocates via `f_70008b84b0`, calls `f_700072b690` | I |
| `0x7000cc1de0` | writes bool to `+0x12e9` from `+0x12d8` then calls `f_7000cc1e70` | I |
| `0x7000cc1e70` | clears word `+0x12ea`, tests `f_7000725020`, calls `f_700072b334` | I |
| `0x7000cc2028` | returns whether the object at `+0xa0` reports a count <= 3 | I |
| `0x7000cc2054` | returns whether the word field `+0x25c` equals zero | I |
| `0x7000cc2070` | queries `f_7000725020` then clears the `+0xe` text field | I |
| `0x7000cc2200` | thunk tail-calling `f_7000cc2210`, the table builder for `ONSCREEN_NOTIFICATION_LEVEL` | I |
| `0x7000cc2210` | vtable slot 526: writes the notification-level table at `+0xd48` from the `f_70008a8954` lookup, tail... | C |
| `0x7000cc2298` | dispatches on `x2`<1 and updates text via `f_7000cc2070` | I |
| `0x7000cc2338` | vtable `0x70021caee0` slot 1 delete thunk: tail free(this) | C |
| `0x7000cc233c` | pointer-to-member thunk for vtable `0x70021caee0` slot 2 | I |
| `0x7000cc2358` | recursively frees list nodes and their `+0x28` child via `f_70008b8530` | I |
| `0x7000cc23a8` | vtable `0x70021caf08` slot 1: call `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000cc23cc` | pointer-to-member thunk for vtable `0x70021caf08` slot 2 | I |
| `0x7000cc23e8` | libc++ `std::vector` bounds guard: rebases to `+0x4c0` and throws length_error through `f_700000e650` | C |
| `0x7000cc2400` | grows the vector at `+0x0`/`+0x10` with memmove and reallocates | I |
| `0x7000cc2568` | parses an int with atoi and handles RStick_Up/RStick_Down | C |
| `0x7000cc2698` | rejects an empty string then calls `f_7000cf3e84` and `f_7000cf4f2c` | I |
| `0x7000cc2808` | parses int with atoi then picks `f_7000cc36b0` or `f_7000cc3750` | I |
| `0x7000cc2858` | stores `0x100` at `+0x3c0` and creates a CARD UI element | C |
| `0x7000cc2914` | prev/next player card step using the `+0x3bc` index: tests `f_70008bb110` then shows the card with f_... | C |
| `0x7000cc2990` | calls `f_7001824b74`(`0x1c`) then returns `f_7000745060` masked to one bit | I |
| `0x7000cc29b0` | thunk tail-calling `f_7000cc29c0`, the table builder for `CURR_LEAGUE_STR` | I |
| `0x7000cc29c0` | vtable slot 527 league-leaders table: fills `NUM_LEADERS`/`PLAYER`/`CURR_STAT_STR`/... | C |
| `0x7000cc2ac0` | `LeagueLeaders` slot 8 row builder: 222 lines over `f_7000df0e34`/`f_7000df0aa0` and the label builders... | C |
| `0x7000cc2de0` | builds a name string with strlen and strcat from `f_70004b9498` | I |
| `0x7000cc2ef0` | label dispatch: switches on `x1` (0..1) and the byte at `+0x3c2`, appending field text with strlen/st... | I |
| `0x7000cc332c` | formats the stat value text: branches on the `+0x3c1` type byte and appends the text with strcat | C |
| `0x7000cc3574` | constructor: vtable from `+0x680`, clears `0x190` bytes at `+0x98` | I |
| `0x7000cc362c` | `LeagueLeaders` slot 6: resets the card widgets, tests menu id `0x1c` and rebuilds rows through f_700... | C |
| `0x7000cc36a0` | slot 7 of vtable `0x70021cafc0`: 16-byte tail thunk to `f_70007df4d0` with three trap sites | I |
| `0x7000cc36b0` | increments byte `+0x3c1` clamped at 25 and refreshes the CARD element | I |
| `0x7000cc3750` | decrements byte `+0x3c1` clamped at zero and refreshes the CARD element | I |
| `0x7000cc3800` | label dispatch on the `x1` selector 0..13: concatenates field text with strlen/strcat from `f_70004b`... | I |
| `0x7000cc3be0` | builds a player `CARD` widget: 354 lines, six callers, over `f_7001825e40`/`f_7000675970` and the 0x1... | C |
| `0x7000cc40c0` | label dispatch on the `x1` selector 0xe..`0x19`: builds the text with strlen/strcat from `f_70004b981c`... | I |
| `0x7000cc44d4` | destructor: calls `f_70007e10f0` then tail frees the object | I |
| `0x7000cc44f8` | returns the name string "`LeagueLeaders`" at this`+0x5c0` for vtable slot 4 | C |
| `0x7000cc4504` | slot 10 of vtable `0x70021cafc0`: writes the `+0x688` field and the `+0x718+0x10` pointer into `x8` | I |
| `0x7000cc4528` | vtable `0x70021cb028` slot 1 delete thunk: tail free(this) | C |
| `0x7000cc452c` | vtable `0x70021cb028` slot 2 grow helper: `+0x18` vs `x3` check, then `f_70008b84b0`/`f_700088fe80` and tai... | I |
| `0x7000cc45b8` | vtable `0x70021cb028` slot 3: null/extent/`+0xc0` guards then indirect dispatch via `f_700089b6b0` | I |
| `0x7000cc4608` | vtable `0x70021cb028` slot 4 getter for `+0x18` | I |
| `0x7000cc4610` | vtable `0x70021cb028` slot 5 constant returning 1 | I |
| `0x7000cc4618` | vtable `0x70021cb068` slot 1: call `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000cc463c` | pointer-to-member thunk for vtable `0x70021cb068` slot 2 | I |
| `0x7000cc4658` | queries `f_70008bb110` for an int then stores `x19` at `+0xc58` | I |
| `0x7000cc46a8` | queries `f_70008bb110` for an int then stores `x19` at `+0xc60` | I |
| `0x7000cc46f8` | sets the `+0x948` flag and `0xff` in the `+0x3971` block | I |
| `0x7000cc4780` | writes `0xff` at `+0x3971`+2 and calls `f_7000cc640c` | I |
| `0x7000cc47f4` | prev/next lineup-player card step: tests the `+0x396c` bits `0xfc` then advances and shows the card v... | C |
| `0x7000cc4884` | prev/next bench-player card step: same `+0x396c` bit test `0xfc` as the lineup variant but over the b... | C |
| `0x7000cc4914` | initialises the `+0x396c` and `+0x3971` blocks via `f_700184f140` | I |
| `0x7000cc4a24` | clamps field `+0x396c` to 1..4 and calls `f_700072e7e0` | I |
| `0x7000cc4b10` | resets `0xbc0` bytes at `+0x98` then rebuilds UI via `f_700184a010` | I |
| `0x7000cc4e18` | parses a boolean/number attribute at this`+0x3971`: strcasecmp against "`true`" plus atoi, then the... | C |
| `0x7000cc4eec` | checks bytes `+0x3971` against `0xff` then clears `+0xc58` | I |
| `0x7000cc4fd0` | sets the `+0x948` flag then applies the option via `f_7000cc65fc` | I |
| `0x7000cc5110` | returns byte `+0x3970` only when `f_7001824b74`(`0x13`) equals 3 | I |
| `0x7000cc515c` | returns 2 and tail-calls `f_7000cc5180` | I |
| `0x7000cc5164` | returns the constant 2; the 12-byte body also holds one unreachable trap site | I |
| `0x7000cc5170` | thunk tail-calling `f_7000cc5180`, the routine whose body uses `LINEUP_SEL_CLR` | I |
| `0x7000cc5180` | builds a `0x140`-byte UI data block at `+0xff0` for the lineup selector (`CURR_LINEUP`/... | C |
| `0x7000cc52d0` | virtual slot 8 of the Lineups widget: opens a UI build with `f_7000df0e34` and emits colour-marked... | C |
| `0x7000cc57a8` | constructor: vtable `+0x6c0`, initialises `+0x396c`, clears `0x38d4` bytes | I |
| `0x7000cc57f8` | slot 6 activate of the Lineups widget: base refresh, then re-reads the `+0x3971` sub-object and re-... | I |
| `0x7000cc5954` | 12-byte slot 7 stub that tail-calls `f_70007df4d0`; two `rt_udf` trap sites make part of it unreachable | I |
| `0x7000cc5960` | guards index and size then builds an entry at `+0xb40` with strcat | I |
| `0x7000cc5e40` | writes the list into `x4` and appends rows via `f_700184a010` | I |
| `0x7000cc617c` | builds rows from the `+0x760` list via `f_700181acf0` and `f_700184a3f0` | I |
| `0x7000cc640c` | validates `x1`<=`0x27` and fills the `+0x760` list row by row | I |
| `0x7000cc65fc` | opens the `+0x760` option then calls `f_7000cc4b10` to rebuild | I |
| `0x7000cc67c0` | resolves the `+0x760` entry and returns 9 after `f_700184ae7c` | I |
| `0x7000cc6b34` | formats the full name from the `+0x7c` bitfield using `%s`. `%s` | I |
| `0x7000cc6c88` | destructor: calls `f_70007e10f0` then tail frees the object | I |
| `0x7000cc6cac` | slot 4 name getter: returns the pointer at `+0xca4`, the widget name "`Lineups`" | C |
| `0x7000cc6cb8` | slot 10 getter: copies the `+0x718+0x10` pointer and the word from `+0x6c8` into the three-word struc... | I |
| `0x7000cc6cdc` | deleting destructor slot: 4-byte tail call to free on `x0` | C |
| `0x7000cc6ce0` | slot 2 of vtable `0x70021cb260`: ordering predicate comparing the `+0x18` key with `x3`, tail to f_7000... | I |
| `0x7000cc6d6c` | slot 3 of vtable `0x70021cb260`: bails unless `x1` and its `+0xc0` are set and the key matches, else ta... | I |
| `0x7000cc6dbc` | slot 4 getter returning the qword at `+0x18` of the object | I |
| `0x7000cc6dc4` | slot 5 constant getter: returns 1 regardless of the object | I |
| `0x7000cc6dcc` | slot 1 of vtable `0x70021cb2a0`: calls `f_700088feb8` then tail-calls `f_70008b8530` (container teardow... | I |
| `0x7000cc6df0` | adjusts-this virtual thunk: recovers the object from `+0x10`/`+0x20`, then tail-jumps through the vta... | I |
| `0x7000cc6e10` | 16-byte forwarder that tail-calls `f_7000cc6e20`, the panel builder that uses `"HLDR_FIRST_NAME"` | C |
| `0x7000cc6e20` | fills the holder card rows at `+0x6f0` with the `HLDR_`* keys and their text offsets, then tail-cal... | C |
| `0x7000cc6ee8` | virtual slot 8 of the MLBRecords widget: starts a UI data build and walks the record entries into... | C |
| `0x7000cc7240` | constructor: sets vtable from the `+0x2b8` table entry | I |
| `0x7000cc7270` | slot 6 stub: 4-byte tail call to the base refresh `f_70007df4cc` | I |
| `0x7000cc7274` | slot 7 stub: 4-byte tail call to `f_70007df4d0`, the base deactivate | I |
| `0x7000cc7278` | destructor: calls `f_70007e10f0` then tail frees the object | I |
| `0x7000cc729c` | slot 4 name getter: returns the pointer at `+0x945`, the string "`MLBRecords`" | C |
| `0x7000cc72a8` | slot 10 getter: writes the `+0x718+0x10` pointer and the qword loaded from `+0x700` into the struct a... | I |
| `0x7000cc72d0` | parses an int with atoi and dispatches to `f_70007107e4`/`f_7000710ac0` | I |
| `0x7000cc793c` | reads a short via `f_70008bb110` and stores its low byte at `+0x1c4` | I |
| `0x7000cc7990` | reads the object at `+0xe8` then builds content with `f_7000706648` | I |
| `0x7000cc7e44` | probes `f_7001824b74`(`0x24`) and the `+0x120` handle, returns 1 | I |
| `0x7000cc7ebc` | opens the `PlayerCard` menu via `f_70004d76d0` with the `+0x710` context | C |
| `0x7000cc7eec` | tests byte `+0x1d0` plus `f_7001824b74`(`0x13`)==3 and returns a bool | I |
| `0x7000cc7f40` | 16-byte forwarder to `f_7000cc7f50`, the payroll panel builder that uses `"TEAM_PAYROLL_AFTER"` | C |
| `0x7000cc7f50` | fills the payroll rows at `+0x610` with the `TEAM_PAYROLL`/`CASH_FLOW_BEFORE` keys, then tail-calls... | C |
| `0x7000cc848c` | virtual slot 8 of the `ContractNegotiation` widget: builds the negotiation rows and formats year `sp`... | C |
| `0x7000cc9068` | picks a player-role label (`None`/`Star`/`Everyday`/`Platoon`/`Depth`/`Closer`) by index and strn... | C |
| `0x7000cc91c8` | formats the season-range label "`1-%d`" for the contract page, keyed off the byte at `+0x1d1` and t... | C |
| `0x7000cc9524` | sibling of `0x7000cc91c8`: formats the "`%d-%d`" contract span, reading the halfword at `+0xa0` inste... | C |
| `0x7000cc9888` | reads `+0x1d1` and object `+0xe8`, calls `f_700071228c` then `f_7000416b40` | I |
| `0x7000cc9b1c` | formats a money label with the $%.1fM format via `f_70004babc8` | C |
| `0x7000cc9ee4` | constructor: vtable `+0x740`, initialises `+0x98` via `f_70017fa724` | I |
| `0x7000cc9f78` | predicate for the "`EnterShowShop`" event: returns 1 unless the event lookup yields a handler off... | C |
| `0x7000cc9fd0` | slot 6 activate of `ContractNegotiation`: base refresh, stores the index from `f_700076c680` into +0x... | I |
| `0x7000cca454` | clears `+0xa8`/`+0x10` and formats a salary string via `f_70004babc8` | I |
| `0x7000cca60c` | resets the `+0x750` counter and the `+0xa3c`/`+0x628` fields | I |
| `0x7000cca71c` | slot 7 deactivate: zeroes the `0x18`-byte structure at `x8+0x628` and tail-calls `f_70007df4d0` | I |
| `0x7000cca730` | stores `x0` at `+0x710` and `x1` at `+0x718`, zeroing `+0x750`/`+0x730` | I |
| `0x7000cca770` | stores `x0` at `+0x710`, `x1` at `+0x718`, `x2` at `+0x720` | I |
| `0x7000cca7b0` | sets mode 1 at `+0x750` and stores the coach argument | C |
| `0x7000cca800` | builds the franchise payout record from the list at `+0x710` (`franchise_id`, `player_id`,... | C |
| `0x7000ccba10` | handles the "`CloseContractNegotiationPage`" event: resolves the handler by name and tears the pa... | C |
| `0x7000ccbb30` | follows `+0xe8`/`+0xda8` and builds the coach list via `f_7000704e50` | I |
| `0x7000ccbe30` | formats numbers with snprintf and `std::to_string` into the `+0x189` text | I |
| `0x7000ccc0a8` | destructor: calls `f_70007e10f0` then tail frees the object | I |
| `0x7000ccc0cc` | slot 4 name getter: returns the pointer at `+0xcdd`, the string "`ContractNegotiation`" | C |
| `0x7000ccc0d8` | slot 10 getter: writes the `+0x718+0x10` pointer and the qword from `+0x758` into the struct at `x8` | I |
| `0x7000ccc0fc` | deleting destructor slot: 4-byte tail call to free (slot 1 of vtable `0x70021cb428`) | C |
| `0x7000ccc100` | adjusts-this virtual thunk for vtable `0x70021cb428`: applies the `+0x10`/`+0x20` pointer fixup then ta... | I |
| `0x7000ccc11c` | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cb450`) | C |
| `0x7000ccc120` | slot 2 of vtable `0x70021cb450`: key-ordering predicate comparing `+0x18` with `x3`, tail to `f_700089b3c0` | I |
| `0x7000ccc1ac` | slot 3 of vtable `0x70021cb450`: validates `x1` and its `+0xc0`, then tail-dispatches through the funct... | I |
| `0x7000ccc1fc` | slot 4 getter returning the qword at `+0x18` | I |
| `0x7000ccc204` | slot 5 constant getter returning 1 | I |
| `0x7000ccc20c` | slot 1 of vtable `0x70021cb490`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000ccc230` | adjusts-this virtual thunk for vtable `0x70021cb490`: pointer fixup from `+0x10`/`+0x20` then tail-jump... | I |
| `0x7000ccc24c` | indexes the `+0x130` array by cursor `+0x9c` and formats its name | I |
| `0x7000ccc3f0` | compares the `+0x896` string with strcasecmp then calls `f_7000ccf390` | I |
| `0x7000ccc4b0` | sets mode 13 at `+0x98` then calls `f_7000ccf390` | I |
| `0x7000ccc4d0` | looks up the "`OffSeasonFreeAgentScroller`" UI element and returns it through `f_70008bb110`; retur... | C |
| `0x7000ccc56c` | bounds-checks the `+0x9c` index against the count at `+0xa8` and returns element `+0x130` for the prev/... | C |
| `0x7000ccc5b4` | calls `f_7000ccf390` and stores the `f_7000704b34` result at `+0xac` | I |
| `0x7000ccc5f8` | iterates entries `+0x9c`..`+0xa8` setting `+0xb7` and refreshing rows | I |
| `0x7000cccf5c` | clears the byte flag at `+0xb7` and returns 0; two trap sites | I |
| `0x7000cccf70` | builds an `EMPTY` placeholder row when `f_70008a78ac` succeeds | C |
| `0x7000ccd0e0` | formats a negative salary with the -$%.2fM format for the selected entry | C |
| `0x7000ccd268` | clamps field `+0xa0` between two fixed limits | I |
| `0x7000ccd2a8` | resolves the `+0x130` entry selected by `+0x9c` and calls `f_70007107e4` | I |
| `0x7000ccd3a8` | parses an int with atoi and passes it to `f_7000ccf390` | I |
| `0x7000ccd3f0` | 16-byte forwarder to `f_7000ccd400`, the free-agent header builder that uses `"CURR_POS_TITLE_TAB"` | C |
| `0x7000ccd400` | fills the free-agent panel at `+0x8b8` with `CURR_POS_TITLE_TAB`/`PEND_OFFERS`/`PREV_SAL` keys, the... | C |
| `0x7000ccd6b4` | virtual slot 8 of the `ContractManagement` widget: opens a UI build and rebuilds the contract rows | C |
| `0x7000ccdb14` | validates the index against `+0xa8` and refreshes the `+0x130` entry | I |
| `0x7000ccdd74` | constructor: vtable `+0x798`, mode 13 at `+0x98`, clears `+0x474` | I |
| `0x7000ccddc4` | checks `f_70006abb1c` for `x1` then calls `f_700071228c` | I |
| `0x7000ccde1c` | shows the "`OffseasonFA_ShowArbitrationPopup`" popup for the entry selected by the `+0x9c` index; r... | C |
| `0x7000cce48c` | runs the "`OffSeasonFreeAgentToNegotiation`" transition: same list bounds check, then builds the... | C |
| `0x7000cce728` | writes the qualifying-offer record (`franchise_id`, `calendar_date`, `player_id`,... | C |
| `0x7000ccf390` | resets cursor `+0xa8` and the `0x320`-byte array at `+0x130` | I |
| `0x7000ccf570` | clears `+0xb4` and resolves the selected row via `f_700183aa74` | I |
| `0x7000ccf6c0` | clamps `+0xa4` to 1..4 and updates the `+0x197` row | I |
| `0x7000ccfa00` | slot 6 activate of `ContractManagement`: base refresh, rebuilds the `+0x8d0` sub-block, caches the in... | I |
| `0x7000ccfa60` | slot 7 stub: 4-byte tail call to `f_70007df4d0` | I |
| `0x7000ccfa64` | destructor: calls `f_70007e10f0` then tail frees the object | I |
| `0x7000ccfa88` | slot 4 name getter: returns the pointer at `+0x672`, the string "`ContractManagement`" | C |
| `0x7000ccfa94` | slot 10 getter: writes the `+0x718+0x10` pointer and the qword from `+0x7a8` into the struct at `x8` | I |
| `0x7000ccfab8` | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cb658`) | C |
| `0x7000ccfabc` | adjusts-this virtual thunk for vtable `0x70021cb658`: pointer fixup from `+0x10`/`+0x20` then tail-jump... | I |
| `0x7000ccfad8` | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cb680`) | C |
| `0x7000ccfadc` | slot 2 of vtable `0x70021cb680`: key-ordering predicate comparing `+0x18` with `x3`, tail to `f_700089b3c0` | I |
| `0x7000ccfb68` | slot 3 of vtable `0x70021cb680`: validates `x1` and its `+0xc0`, then tail-dispatches through the point... | I |
| `0x7000ccfbb8` | slot 4 getter returning the qword at `+0x18` | I |
| `0x7000ccfbc0` | slot 5 constant getter returning 1 | I |
| `0x7000ccfbc8` | slot 1 of vtable `0x70021cb6c0`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000ccfbec` | adjusts-this virtual thunk for vtable `0x70021cb6c0` with two trap sites: pointer fixup then tail-j... | I |
| `0x7000ccfc10` | 16-byte forwarder to `f_7000ccfc20`, the org-player panel builder that uses `"VIEWED_ORG_POS_INX"` | C |
| `0x7000ccfc20` | fills the org-player block at `+0x988` (`0xa0` bytes) with `ORG_PLAYER`/`VIEWED_ORG_POS_INX` keys, th... | C |
| `0x7000ccfcd0` | virtual refresh: formats text via `f_7000df0e34` and handles `EMPTY` | I |
| `0x7000ccff20` | constructor: vtable `+0x7e0`, clears `0x27d0` bytes at `+0x98` | I |
| `0x7000ccff84` | shared 12-byte thunk with four call sites that tail-calls the widget constructor `f_70007e10f0` | I |
| `0x7000ccff90` | initialises lists at `+0x98` and `+0x2868` via `f_700181acb8` | I |
| `0x7000cd041c` | matches its argument against "`AMATEUR_DRAFT`" with strcasecmp and configures the draft filter wh... | C |
| `0x7000cd0494` | advances cursor `+0x2868` bounded by the flag at `+0x28a4` | I |
| `0x7000cd04d0` | decrements cursor `+0x2868` with a bound from `+0x28a4` | I |
| `0x7000cd050c` | reads a short via `f_70008bb110` and stores it at `+0x28a0` | I |
| `0x7000cd054c` | zeroes the dword at `+0x28a0` and returns 0 | I |
| `0x7000cd0558` | advances the org-player card index at `+0x2868` by one (masked to a byte) for the prev/next org-pla... | C |
| `0x7000cd05dc` | returns the word at `+0x286c` indexed by `x1` when index <= 12 | I |
| `0x7000cd05fc` | validates index <=12 and char <=`0x61`, writes the result via `x3` | I |
| `0x7000cd0660` | second variant: validates index and char bounds and writes through `x3` | I |
| `0x7000cd06c4` | builds rows from the vector at `x20` using the `EMPTY` placeholder | I |
| `0x7000cd0aa0` | clears four temp strings then formats transaction text via `f_7000416b40` | I |
| `0x7000cd0d50` | sorts the transaction list with qsort and rebuilds the rows | I |
| `0x7000cd104c` | steps the transaction card index at `+0x198` and refuses to go past 2, for the prev/next transactio... | C |
| `0x7000cd10cc` | reads a selection via `f_70008bb110` and fills a text buffer | I |
| `0x7000cd1578` | parses an index with atoi and selects a transaction via `f_7000cd0aa0` | I |
| `0x7000cd15f0` | 16-byte forwarder to `f_7000cd1600`, the short-status panel builder that uses `"SHORT_STATUS"` | C |
| `0x7000cd1600` | fills the short-status panel at `+0x7e8` with `CURR_TAB`/`MUG_INDEX`/`TAB_STR`/`NUM_PLAYERS` rows,... | C |
| `0x7000cd176c` | virtual slot 8 of the `PendingTransactions` widget: rebuilds the transaction rows, formatting numbe... | C |
| `0x7000cd19e4` | constructor: vtable `+0x7a0`, clears `+0x198`, tails `f_7000cd0d50` | I |
| `0x7000cd1a30` | slot 6 activate of `PendingTransactions`: base refresh, takes the "`PendingTransactionsView Pool`"... | C |
| `0x7000cd1c34` | clears a `0x200`-byte buffer and fills text via `f_7000480d58` | I |
| `0x7000cd2160` | destructor: clears `+0x1a0`..`+0x1c8` and releases the `+0x308` pointer | I |
| `0x7000cd21c0` | destructor: calls `f_70007e10f0` then tail frees the object | I |
| `0x7000cd21e4` | slot 4 name getter: returns the pointer at `+0x2f`, the string "`PendingTransactions`" | C |
| `0x7000cd21f0` | slot 10 getter: writes the `+0x718+0x10` pointer and the qword from `+0x808` into the struct at `x8` | I |
| `0x7000cd2214` | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cb818`) | C |
| `0x7000cd2218` | adjusts-this virtual thunk for vtable `0x70021cb818`: pointer fixup from `+0x10`/`+0x20` then tail-jump... | I |
| `0x7000cd2234` | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cb840`) | C |
| `0x7000cd2238` | slot 2 of vtable `0x70021cb840`: key-ordering predicate comparing `+0x18` with `x3`, tail to `f_700089b3c0` | I |
| `0x7000cd22c4` | slot 3 of vtable `0x70021cb840`: validates `x1` and its `+0xc0`, then tail-dispatches through the point... | I |
| `0x7000cd2314` | slot 4 getter returning the qword at `+0x18` | I |
| `0x7000cd231c` | slot 5 constant getter returning 1 | I |
| `0x7000cd2324` | slot 1 of vtable `0x70021cb880`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000cd2348` | adjusts-this virtual thunk for vtable `0x70021cb880`: pointer fixup from `+0x10`/`+0x20` then tail-jump... | I |
| `0x7000cd2364` | zeroes the dword at `+0xc0` and returns 0 | I |
| `0x7000cd2370` | shows or hides the P5 pitcher-selection clips named in its strings (left/right show and hide) and... | C |
| `0x7000cd26a4` | hides the right P5 pitcher card ("`Pitcher Select Hide P5 Right Ex`") and stores the fetched half... | C |
| `0x7000cd27e4` | parses a "`left`"/"`right`" string argument with strcmp+atoi and forwards the resulting side to f... | C |
| `0x7000cd2880` | copies the container at `+0x400` with memmove then tails `f_7000cd2ce8` | I |
| `0x7000cd2ce8` | releases the `+0xfd0` object via `f_7000a6d050` and `f_7000a6c650` | I |
| `0x7000cd2d30` | checks `f_70008e16f0` then refreshes via `f_70008e21c4` and `f_7000cd62e0` | I |
| `0x7000cd358c` | clears bit 0 of the `+0x4e0` flags on the object at `+0xb8`, then calls `f_7000cd6028` to start the PS... | C |
| `0x7000cd3648` | forces the result to 2 when the bytes at `+0xc4` and `+0xc5` are clear, then calls the "... | C |
| `0x7000cd36d4` | compares its argument with "`AWAY`" via strcasecmp and dispatches to `f_7000cd640c` when it matches | C |
| `0x7000cd3744` | left-player card paging: acts only when the `+0xd0` object's `+0x18c` equals 1, then runs `f_7000cd62e`... | C |
| `0x7000cd37f4` | right-player card paging: same `+0xd0`/`+0x18c` guard as the left version, then runs `f_7000cd62e0`; th... | C |
| `0x7000cd38b0` | handles the "`NORESET`" option string and adjusts the local team's starter/closer/reliever counts... | C |
| `0x7000cd3b10` | queries modes 2 and 1 via `f_7001824b74` then calls `f_7000cd5f08` | I |
| `0x7000cd3b5c` | compares its argument with "`HOME`" via strcmp and toggles the home-side ready state on the objec... | C |
| `0x7000cd3d64` | second "`HOME`" handler: strcmp at `+0x6c7` then updates the home ready flags through `f_70008974fc`/... | C |
| `0x7000cd3fdc` | handles "`TO HOME`": compares the argument with strcmp and clears the caller's flag byte through... | C |
| `0x7000cd41fc` | enables the away and home pitcher scrollers (`SELECT_PITCHER_AWAY_SCROLLER_EX`,... | C |
| `0x7000cd4394` | calls `f_7000cbff90` then formats a `%s` `%s` row | I |
| `0x7000cd44f0` | 16-byte forwarder to `f_7000cd4500`, the pitcher panel builder that uses `"ANYWHERE_CHECKMARK"` | C |
| `0x7000cd4500` | fills the pitcher panel at `+0xdb0` (`PITCHER`/`NUM_PITCHERS`/`VIS_PITCHER_INX`/`PLAYNOW_RATING` ke... | C |
| `0x7000cd48f4` | resets a vector and dispatches on field `+0xc0` against 4 | I |
| `0x7000cd49ac` | virtual slot 8 of the dd_SelectStarter widget: builds the starter-picker rows and shows the "... | C |
| `0x7000cd5218` | returns early when `x3` is null, else calls `f_7000cd62e0` | I |
| `0x7000cd5298` | fills the `+0x320` array using the `f_7000934774` accessors | I |
| `0x7000cd55dc` | constructor: vtable `+0xad0`, clears `+0xb8`..`+0x188` state fields | I |
| `0x7000cd56a0` | virtual refresh: reads the `+0xad0` object and rebuilds via `f_70018263f8` | I |
| `0x7000cd59b0` | three-way dispatcher on `x1` (0, 1, 2) that runs the pitcher-select timer decrement and the to-line... | C |
| `0x7000cd5c70` | loops over the pitcher list from `+0x6c0`/`+0xda0` filling rows | I |
| `0x7000cd5e48` | calls `f_7000cbf394` then a virtual method via slot `+0x58` | I |
| `0x7000cd5f08` | resolves the `+0x760` list and calls `f_7000cd62e0` with it | I |
| `0x7000cd6028` | returns whether byte `+0x418` of the `f_70008dc780` object is zero | I |
| `0x7000cd612c` | branches on `f_7001825110` result 1 and calls `f_700089de28` | I |
| `0x7000cd62e0` | writes through `x3` and fills rows via `f_7001849974` and `f_700184bf70` | I |
| `0x7000cd640c` | reads word `+0xc8` at index `x1` and builds its row text | I |
| `0x7000cd658c` | reads mode `f_7001824b74`(`0x13`) and stores the `+0x178` handle | I |
| `0x7000cd66f8` | destructor: calls `f_7000cbf328` then tail frees the object | I |
| `0x7000cd671c` | slot 4 name getter: returns the pointer at `+0x306`, the string "`SelectStarter`" | C |
| `0x7000cd6728` | slot 10 getter: writes the `+0x718+0x10` pointer and the qword from `+0x858` into the struct at `x8` | I |
| `0x7000cd674c` | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cbbc8`) | C |
| `0x7000cd6750` | slot 2 of vtable `0x70021cbbc8`: key-ordering predicate comparing `+0x18` with `x3`, tail to `f_700089b3c0` | I |
| `0x7000cd67dc` | slot 3 of vtable `0x70021cbbc8`: validates `x1` and its `+0xc0`, then tail-dispatches through the point... | I |
| `0x7000cd682c` | slot 4 getter returning the qword at `+0x18` | I |
| `0x7000cd6834` | slot 5 constant getter returning 1 | I |
| `0x7000cd683c` | slot 1 of vtable `0x70021cbc08`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000cd6860` | adjusts-this virtual thunk for vtable `0x70021cbc08`: pointer fixup from `+0x10`/`+0x20` then tail-jump... | I |
| `0x7000cd687c` | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cbc30`) | C |
| `0x7000cd6880` | allocates a `0x18`-byte node with operator new and links it | I |
| `0x7000cd6914` | slot 3 of vtable `0x70021cbc30`: validates `x1` and its `+0xc0`, then tail-dispatches through the point... | I |
| `0x7000cd6964` | slot 4 getter returning the qword at `+0x18` | I |
| `0x7000cd696c` | slot 5 constant getter returning 6 | I |
| `0x7000cd6974` | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cbc70`) | C |
| `0x7000cd6978` | adjusts-this virtual thunk for vtable `0x70021cbc70`: pointer fixup then tail-jump through the slot... | I |
| `0x7000cd6994` | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cbc98`) | C |
| `0x7000cd6998` | slot 2 of vtable `0x70021cbc98`: compares the `+0x18` key with `x3`, then tail-calls `f_700089ae80` with... | I |
| `0x7000cd6a00` | slot 3 of vtable `0x70021cbc98`: checks the `+0x18` key, indexes the `+0x10` table by `x3`<<4 and calls f... | I |
| `0x7000cd6a50` | slot 4 getter returning the qword at `+0x18` | I |
| `0x7000cd6a58` | slot 5 constant getter returning 3 | I |
| `0x7000cd6a60` | slot 1 of vtable `0x70021cbcd8`: 4-byte tail call to `f_70008b8530` | I |
| `0x7000cd6a64` | adjusts-this virtual thunk for vtable `0x70021cbcd8`: pointer fixup from `+0x8`/`+0x18` then tail-jump... | I |
| `0x7000cd6a80` | handle equality test: compares the `+0x8` words and the `+0x10` pairs of the two objects and returns... | I |
| `0x7000cd6ac0` | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cbd08`) | C |
| `0x7000cd6ac4` | adjusts-this virtual thunk for vtable `0x70021cbd08`: pointer fixup from `+0x10`/`+0x20` then tail-jump... | I |
| `0x7000cd6ae0` | pregame ready handler: compares flags and launches game moments or a mini season ("... | C |
| `0x7000cd6e3c` | returns 1 when the argument equals "`HOME`" and the `+0x678` lobby object exists, else 0 | C |
| `0x7000cd6eac` | switches the pregame ready state between home and away from a "`TO HOME`" string compare | C |
| `0x7000cd7080` | sets the PGL ready flag chosen by a "`HOME`" strcmp result | C |
| `0x7000cd722c` | reads a short via `f_70008bb110` and stores it at `+0xf0` | I |
| `0x7000cd72ac` | reads a short via `f_70008bb110` and stores it at `+0xf4` | I |
| `0x7000cd732c` | stores 1 into the dword at `+0x10c` and returns 0 | I |
| `0x7000cd733c` | gates on subsystem `0x13`'s mode byte (returns early unless it equals 5) and then updates the prega... | C |
| `0x7000cd76cc` | checks the `+0xc00` object type field against 3 | I |
| `0x7000cd772c` | variant with `f_7000cdac2c`(1): checks the `+0xc00` type is 3 | I |
| `0x7000cd778c` | handles a "`LEFT`" string argument via strcasecmp and dispatches through `f_70008bb440` and f_7000c... | C |
| `0x7000cd7838` | returns early unless the `+0xc00` object has type 3 | I |
| `0x7000cd7890` | second variant checking the `+0xc00` type before `f_7000b70898` | I |
| `0x7000cd78e8` | updates `+0xf8`/`+0x100` when unset then calls `f_7000cdb5c4` | I |
| `0x7000cd7994` | updates `+0xfc`/`+0x104` when unset then calls `f_7000cdb5c4` | I |
| `0x7000cd7a40` | returns 2 when `f_7000cdb0b8` reports true, else 0 | I |
| `0x7000cd7a60` | left-player card paging: guards on the `+0xd0` object's `+0x18c` == 1, then calls `f_700184a1d0` with x... | C |
| `0x7000cd7b78` | right-player card paging: same `+0x18c` guard as the left version, then re-renders through `f_700184`... | C |
| `0x7000cd7c90` | returns whether the `+0xf8`/`+0x100` pending flags are clear | I |
| `0x7000cd7ca8` | returns whether the `+0xfc`/`+0x104` pending flags are clear | I |
| `0x7000cd7cc0` | sets both `+0xf8` and `+0x100` flags and notifies object `+0xe0` | I |
| `0x7000cd7ce8` | sets both `+0xfc` and `+0x104` flags and notifies object `+0xe8` | I |
| `0x7000cd7d10` | checks field `+0xc0` of the `f_70008dc780` object, calls `f_70007a50c0` | I |
| `0x7000cd7d70` | opens the "`StadiumSelect`" page via `f_700088e520` and builds it with `f_70007de56c`; returns 0 when... | C |
| `0x7000cd7e04` | byte getter: loads the byte at `+0x60` of the object and returns it | I |
| `0x7000cd7e14` | starts the `DiamondDynasty` nav flow rooted at `+0xfd0` | C |
| `0x7000cd7ed0` | checks the `+0xc00` type 3 then calls `f_7000b733b0` | I |
| `0x7000cd7f20` | checks the `+0xc00` type 3 then calls `f_7000b73558` | I |
| `0x7000cd7f70` | checks the `+0xc00` type 3 then calls `f_70000a7d10` and `f_7000a5aa90` | I |
| `0x7000cd7fe4` | compares handle `+0xe0` with `x1` and builds a row via `f_7000cdaee0` | I |
| `0x7000cd814c` | calls `f_7000cbff90` then formats two names as `%s` `%s` | I |
| `0x7000cd82b4` | tests the `+0x350` handle and calls `f_7001824e54`/`f_70018547b0` | I |
| `0x7000cd82f8` | returns field `+0x1110` of the `f_70008e0510` singleton | I |
| `0x7000cd8320` | 16-byte forwarder to `f_7000cd8330`, the lineup panel builder that uses `"CAN_SHOW_PITMUG_ARENA"` | C |
| `0x7000cd8330` | fills the lineup block at `+0x100` with `LINEUP_PLR`/`VISIBLE_PLR`/`HILIGHT`/`POS_CLR`/`LINEUP_INX`... | C |
| `0x7000cd86dc` | virtual slot 8 of the `PreGameLineup` widget: rebuilds the lineup rows with snprintf and "`^c%d^`"... | C |
| `0x7000cd906c` | zeroes *`x3` then lists entries from `+0xda0` via `f_7000cdaee0` | I |
| `0x7000cd9154` | copies a string with strcpy/strncpy when shorter than 255 | I |
| `0x7000cd91b8` | copies the `std::string` at `+0x6e0` with memmove | I |
| `0x7000cd9268` | copies the `std::string` at `+0x6b0` with memmove | I |
| `0x7000cd9318` | constructor: vtable from base`+0x98`, clears `+0xb8` and `+0x10c` | I |
| `0x7000cd93b0` | slot 6 activate of `PreGameLineup`: base refresh, resolves "`PREGAME_AWAY`"/"`PREGAME_HOME`" and... | C |
| `0x7000cd96b0` | sets both flag words at index `x1` then calls `f_70008bb440` | I |
| `0x7000cd96dc` | "`PreGameCheckGameTimeDec`": indexes the table at `+0x20c` by `x1` (0..3) and toggles the ready/not-r... | C |
| `0x7000cd9c50` | builds player rows with snprintf and the `%s` (`%d`-`%d`, %.2f) format | I |
| `0x7000cd9ce0` | guards on `CoOpLobby` state and the Pregame_HomeNotReady view | C |
| `0x7000cd9d9c` | slot 7 of the `StartingLineup` view: clears `+0xe0` and `+0x10c` and releases the row list for the gi... | C |
| `0x7000cd9eb0` | formats one lineup row as "`%s (%d-%d, %.2f)`" (name, wins-losses, rating) using snprintf | C |
| `0x7000cda1f0` | virtual call via slot `+0x58` then rebuilds the lineup rows | I |
| `0x7000cda49c` | opens or refreshes the "`PreGameLineup`" page via `f_700088e520`/`f_70007de56c`; returns immediately... | C |
| `0x7000cda52c` | sets the pregame ready and not-ready labels for home and away from the lobby state at `+0xc00` | C |
| `0x7000cda888` | validates the index then lists entries via `f_7000cdaee0` | I |
| `0x7000cdac2c` | indexes a word array by `x1` and fills rows via `f_7000cdaee0` | I |
| `0x7000cdae6c` | checks the `+0xc00` object then tails `f_7000cd9eb0` | I |
| `0x7000cdaed4` | 12-byte forwarder to `f_7000cd9eb0`, the lineup row formatter that uses "%s (%d-%d, %.2f)" | C |
| `0x7000cdaee0` | returns 0 for null, else builds a row via `f_700184aa20` | I |
| `0x7000cdb0b8` | reads mode `f_7001824b74`(`0x13`) and builds the pregame lineup | I |
| `0x7000cdb5c4` | checks the `+0xc00` type 3 then notifies via `f_700076cb20` | I |
| `0x7000cdb700` | formats `%s`. `%s` name text from the `+0x7c` bitfield | I |
| `0x7000cdb884` | checks the `x21`/`x19` handles and builds text via `f_70018450e8` | I |
| `0x7000cdb9b0` | lists rows via `f_7000cdaee0` when the `+0xb8` pointer is set | I |
| `0x7000cdbae0` | slot 0 of vtable `0x70021cc0a8`: 4-byte tail call into `f_7000cbf328` (the base destructor path) | I |
| `0x7000cdbae4` | destructor: calls `f_7000cbf328` then tail frees the object | I |
| `0x7000cdbb08` | slot 4 name getter: returns the pointer at `+0xc71`, the string "`PreGameLineup`" | C |
| `0x7000cdbb14` | slot 10 getter: writes the `+0x718+0x10` pointer and the qword from `+0x8f0` into the struct at `x8` | I |
| `0x7000cdbb38` | slot 11 constant getter returning 1 | I |
| `0x7000cdbb40` | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cc118`) | C |
| `0x7000cdbb44` | slot 2 of vtable `0x70021cc118`: key-ordering predicate comparing `+0x18` with `x3`, tail to `f_700089b3c0` | I |
| `0x7000cdbbd0` | slot 3 of vtable `0x70021cc118`: validates `x1` and its `+0xc0`, then tail-dispatches through the point... | I |
| `0x7000cdbc20` | slot 4 getter returning the qword at `+0x18` | I |
| `0x7000cdbc28` | slot 5 constant getter returning 1 | I |
| `0x7000cdbc30` | slot 1 of vtable `0x70021cc158`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000cdbc54` | adjusts-this virtual thunk for vtable `0x70021cc158`: pointer fixup from `+0x10`/`+0x20` then tail-jump... | I |
| `0x7000cdbc70` | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cc180`) | C |
| `0x7000cdbc74` | operator new `0x18`-byte node then builds a `+0x20` sub-object | I |
| `0x7000cdbd08` | slot 3 of vtable `0x70021cc180`: validates `x1` and its `+0xc0`, then tail-dispatches through the point... | I |
| `0x7000cdbd58` | slot 4 getter returning the qword at `+0x18` | I |
| `0x7000cdbd60` | slot 5 constant getter returning 6 | I |
| `0x7000cdbd68` | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cc1c0`) | C |
| `0x7000cdbd6c` | adjusts-this virtual thunk for vtable `0x70021cc1c0`: pointer fixup then tail-jump through the slot... | I |
| `0x7000cdbd88` | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cc1e8`) | C |
| `0x7000cdbd8c` | adjusts-this virtual thunk for vtable `0x70021cc1e8`: pointer fixup from `+0x10`/`+0x20` then tail-jump... | I |
| `0x7000cdbda8` | slot 1 of vtable `0x70021cc210`: saves `x0` on the stack and calls `f_7001541118` (constructor-time init) | I |
| `0x7000cdbdcc` | slot 2 allocator: allocates a `0x20`-byte node with `f_7001541064` and links the `+0x200` table pointer... | I |
| `0x7000cdbe10` | adjusts-this virtual thunk for vtable `0x70021cc210`: pointer fixup from `+0x8`/`+0x18`, masks `x4` to on... | I |
| `0x7000cdbe30` | handle equality test: compares the `+0x8` words and the `+0x10` pairs and returns 1 when they match | I |
| `0x7000cdbe70` | 16-byte forwarder that tail-calls `f_7000cdbe80`, the next hop toward the team/player panel builder | I |
| `0x7000cdbe80` | 16-byte forwarder to `f_7000cdbe90`, the team/player panel builder that uses `"NUM_PLAYERS"` | C |
| `0x7000cdbe90` | fills the team/player block at `+0x940` with `TEAM`/`PLAYER`/`REASON`/`TEAM_STR`/`TEAM_VALID`/... | C |
| `0x7000cdbfd0` | refresh: clears text via `f_7000df0e34` then fills via `f_7000df0aa0` | I |
| `0x7000cdc0f0` | compares the fetched halfword with the byte at `+0xa0` to decide the prev/next player card step ("... | C |
| `0x7000cdc160` | logs the retired-player message then calls `f_700077b2f0` and `f_700077c534` | C |
| `0x7000cdc180` | virtual slot 8 of the Retirement widget: opens a UI data build and rebuilds the retirement rows | C |
| `0x7000cdc2b8` | constructor: vtable `+0x268`, clears `+0x98` and `+0xa0` | I |
| `0x7000cdc2f0` | builds the "`Free Agent`" retirement row when the player pointer at `+0x98` is non-null; returns ot... | C |
| `0x7000cdc430` | slot 6 activate of Retirement: base refresh, takes the "`RetirementView Pool`" via `f_700055b900`,... | C |
| `0x7000cdc4dc` | destructor: clears `+0x98` and releases the `+0x308` object | I |
| `0x7000cdc530` | destructor: calls `f_70007e10f0` then tail frees the object | I |
| `0x7000cdc554` | slot 4 name getter: returns the pointer at `+0xfa9`, the string "`Retirement`" | C |
| `0x7000cdc560` | slot 10 getter: writes the `+0x718+0x10` pointer and the qword from `+0x958` into the struct at `x8` | I |
| `0x7000cdc584` | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cc2e0`) | C |
| `0x7000cdc588` | slot 2 of vtable `0x70021cc2e0`: key-ordering predicate comparing `+0x18` with `x3`, tail to `f_700089b3c0` | I |
| `0x7000cdc614` | slot 3 of vtable `0x70021cc2e0`: validates `x1` and its `+0xc0`, then tail-dispatches through the point... | I |
| `0x7000cdc664` | slot 4 getter returning the qword at `+0x18` | I |
| `0x7000cdc66c` | slot 5 constant getter returning 1 | I |
| `0x7000cdc674` | slot 1 of vtable `0x70021cc320`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000cdc698` | adjusts-this virtual thunk for vtable `0x70021cc320`: pointer fixup from `+0x10`/`+0x20` then tail-jump... | I |
| `0x7000cdc6b4` | decrements the `+0x1d54` index with wrap 14 and refreshes | I |
| `0x7000cdc6e0` | increments the `+0x1d54` index capped at 13 and refreshes | I |
| `0x7000cdc710` | rebuilds the roster table: zeroes `+0x1d50`, memsets the row buffer, refills rows via `f_7000def868`... | C |
| `0x7000cdcbe0` | compares the fetched halfword with the roster index at `+0x1d50` for the prev/next player card; one... | C |
| `0x7000cdcc50` | 16-byte forwarder to `f_7000cdcc60`, the no-players tab builder that uses `"NO_PLAYERS_TAB"` | C |
| `0x7000cdcc60` | fills the no-players tab block at `+0x3e0` (`0xe0` bytes) with `YEAR`/`ACQUIRED`/`LEAGUE`/... | C |
| `0x7000cdcd60` | virtual slot 8 of the `RosterFoundation` widget: opens a UI data build and rebuilds the roster rows | C |
| `0x7000cdd06c` | constructor: vtable `+0x988`, clears `0x1cb6` bytes at `+0x98` | I |
| `0x7000cdd0ac` | slot 6 activate of `RosterFoundation`: base refresh, clears `+0x1d54`, then tail-calls the roster reb... | I |
| `0x7000cdd0d4` | slot 7 stub: 4-byte tail call to `f_70007df4d0` | I |
| `0x7000cdd0d8` | destructor: calls `f_70007e10f0` then tail frees the object | I |
| `0x7000cdd0fc` | slot 4 name getter: returns the pointer at `+0xc06`, the string "`RosterFoundation`" | C |
| `0x7000cdd108` | slot 10 getter: writes the `+0x718+0x10` pointer and the qword from `+0x990` into the struct at `x8` | I |
| `0x7000cdd12c` | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cc410`) | C |
| `0x7000cdd130` | slot 2 of vtable `0x70021cc410`: key-ordering predicate comparing `+0x18` with `x3`, tail to `f_700089b3c0` | I |
| `0x7000cdd1bc` | vtable slot 3 thunk: if `x1` is non-null and passes the `x0+0x18` type check, tail-dispatches `x1`'s vt... | I |
| `0x7000cdd20c` | getter returning the pointer stored at `+0x18` (vtable slot 4 of 6) | I |
| `0x7000cdd214` | constant stub that returns 1 (vtable slot 5 of 6) | I |
| `0x7000cdd21c` | trivial vtable slot 1 body: calls `f_700088feb8` with `x19` saved, then tail-calls `f_70008b8530` | I |
| `0x7000cdd240` | this-adjusting trampoline: adds `+0x10` to `x0` plus half of the `+0x20` offset, then indirect-dispatch... | I |
| `0x7000cdd25c` | parses a string with strtoull and stores it in the `+0x110` string | I |
| `0x7000cdd7a0` | validates the `+0x110` string against `+0x5c8` then calls `f_700088e520` | I |
| `0x7000cdd838` | reads the `PlayerCardPrevPlayer`/`NextPlayer` action state and compares it with the `+0x5c8` field | C |
| `0x7000cdd8a4` | reads a short via `f_70008bb110` and compares it with `+0x5c8` | I |
| `0x7000cdd8f8` | constructor: vtable `+0x9b8`, sets the `+0x598` string and clears `+0x110` | I |
| `0x7000cddcf0` | vtable slot 0 of 11: tail-calls `f_70007e10f0`, the widget constructor | I |
| `0x7000cddcf4` | destructor: calls `f_7000cddcf0` then tail frees the object | I |
| `0x7000cddd20` | `SCREAM` audio MP3 wave-file setup; reports "... | C |
| `0x7000cde730` | formats a message with vsnprintf into the `+0x80` buffer | I |
| `0x7000cde7b4` | vtable slot 7 thunk tail-calling `f_70007df4d0` (no own code) | I |
| `0x7000cde7b8` | stores the `+0x110` path and `+0x108` id, builds a `%s`/`%s` path | I |
| `0x7000cde870` | builds a "`%s/%s`" path from fields of the object at `x0` and hands it to the string helpers | C |
| `0x7000cdefc0` | one-line wrapper tail-calling `f_7000cdefd0` (the `TOT_ON_ROSTER` update) | C |
| `0x7000cdefd0` | vtable slot 538: writes the "`PLAYER`" row set with `ACTIVE_STR`/`INACTIVE_STR`/`MLB_STR`, then t... | C |
| `0x7000cdf2e4` | virtual refresh: fills the label via `f_7000df0e34` and `f_7000df0aa0` | I |
| `0x7000cdf8e4` | returns the object's own name string at `+0xdfe` ("`RosterInfo`") | C |
| `0x7000cdf8f0` | fills a 24-byte result: pointer from `+0x718` plus `0x10`, and the value read from `+0x9c8` | I |
| `0x7000cdf914` | deleting-destructor thunk: tail-calls free | C |
| `0x7000cdf918` | vtable slot 2: when the `+0x18` type check passes, calls `f_70008b84b0`/`f_700088fe80` then tail-calls... | I |
| `0x7000cdf9a4` | vtable slot 3 thunk: type-checks `x1` and its `+0xc0` field, then tail-dispatches the `+0x18` vtable slot | I |
| `0x7000cdf9f4` | getter returning the pointer at `+0x18` (vtable slot 4) | I |
| `0x7000cdf9fc` | constant stub returning 1 (vtable slot 5) | I |
| `0x7000cdfa04` | vtable `0x70021cc580` slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000cdfa28` | trampoline adjusting this by `+0x10` plus a stored offset then indirect-dispatching; 3 unreachable... | I |
| `0x7000cdfa50` | reads an input short then updates the matchup via `f_7000886f2c` | I |
| `0x7000cdfb60` | reads mode `0x13` and builds the matchup list via `f_7000ce4430` | I |
| `0x7000ce0300` | walks the `+0xcc0` entries up to 14 calling `f_7000ce0d80` | I |
| `0x7000ce03a0` | walks the `+0xcc0` entries downward calling `f_7000ce0d80` | I |
| `0x7000ce0440` | reads the `PlayerCardPrevPlayer`/`NextPlayer` action and forwards the result to `f_700076c7e0` and f_... | C |
| `0x7000ce04c0` | checks `f_70008a78ac` and mode `0x13` then builds the view | I |
| `0x7000ce0558` | reads a byte via `f_70008bbc30` and stores it at `+0xcc5` | I |
| `0x7000ce059c` | checks `f_7000aac4f8` then sets up the matchup view via `f_7000ce45b0` | I |
| `0x7000ce0658` | guards on byte `+0x738` then logs the pitcher-reset message | C |
| `0x7000ce07ac` | queries `f_7000692524` and forwards the result to `f_7000699bd4` | I |
| `0x7000ce07e8` | second variant: checks `f_7000aac4f8` and sets up the matchup view | I |
| `0x7000ce08a4` | second variant calling `f_7000692524` then `f_7000699bd4` | I |
| `0x7000ce08e0` | tests `f_70005398c0` and stores a bool at `+0xce8` | I |
| `0x7000ce093c` | sets the byte flag at `+0xce8` to 1 and returns 0 | I |
| `0x7000ce094c` | returns the byte flag at `+0xce8` | I |
| `0x7000ce0954` | combines bytes at `+0x731`/`+0x732`/`+0x733` into a flag | I |
| `0x7000ce09c0` | returns the byte flag at `+0x733` of the object passed in `x8` | I |
| `0x7000ce09d0` | parses numeric string arg with atoi, concatenates with strcat | C |
| `0x7000ce0afc` | handles message `0x10`, forwards field `+0xce0` to `f_70006b3c50` and `f_7000ce0b58` | I |
| `0x7000ce0b58` | stores selector 1 and calls `f_7000ce19c0` with the object | I |
| `0x7000ce0bf0` | message `0x10` handler: reads `+0xce0`, runs six helper calls | I |
| `0x7000ce0d80` | rebuilds the roster player list when `+0xcc8` is set, showing the "`No players`" label when the lis... | C |
| `0x7000ce0f08` | message `0x10` handler: reads `+0xce0`, calls `f_700185c700` and `f_7000753d14` | I |
| `0x7000ce10c8` | message `0x10` handler: reads `+0xce0`, calls `f_700185c760` and `f_7000753d14` | I |
| `0x7000ce1274` | message `0x10` handler: reads `+0xce0`, calls `f_700185c7c0` and `f_7000753d14` | I |
| `0x7000ce1420` | message `0x10` handler: reads `+0xce0`, calls `f_70007a77a0`, returns 1 | I |
| `0x7000ce1498` | message `0x10` handler: reads `+0xce0`, calls `f_70007a77a0`, returns `x19` | I |
| `0x7000ce1510` | message `0x10` handler: reads `+0xce0`, calls `f_70007a77a0`, returns 1 | I |
| `0x7000ce1588` | message `0x10` handler: reads `+0xce0`, calls `f_70007a77a0`, returns `x19` | I |
| `0x7000ce1600` | message `0x10` handler: reads `+0xce0`, calls `f_70007a77a0`, returns `x19` | I |
| `0x7000ce1678` | message `0x10` handler: reads `+0xce0`, calls `f_70007a77a0`, returns `x19` | I |
| `0x7000ce16f0` | message `0x10` handler: reads `+0xce0`, calls `f_70007aa010`, returns 2 | I |
| `0x7000ce17ac` | message `0x10` handler: reads `+0xce0` then six setup calls | I |
| `0x7000ce1928` | rebuilds list via `f_7000ce19c0` and `f_7000ce0d80`, then `f_70006ef4a0` | I |
| `0x7000ce197c` | message `0x10` handler: calls `f_700071e5ac` and `f_7000ce0d80`, returns 2 | I |
| `0x7000ce19c0` | checks flag `+0xcc4`, memsets, then 1669-op roster list rebuild | I |
| `0x7000ce1c08` | stores the byte argument `x1` into `+0xcc4` | I |
| `0x7000ce1c10` | sets the text at `+0x760` using the "`(%s)`" format, then refreshes the widget | C |
| `0x7000ce1e1c` | big handler for the roster edit-player buttons: `DoImport`/`DoExport` and `RosterViewEditPlayer`/... | C |
| `0x7000ce35b0` | queries state `0x13`, compares to 3, tails `f_7000df0950` | I |
| `0x7000ce3950` | wrapper tail-calling `f_7000ce3960`, the `SHOW_SEASON_STATS_TAB` update | C |
| `0x7000ce3960` | vtable slot 539: writes the `NUM_PLAYERS`/`ACTIVE_PLAYER`/`CUR_ACTIVE_PLR` elements, `NO_PLAYERS`... | C |
| `0x7000ce3ee4` | vtable slot 8: `f_7000df0e34` setup then 292-op update | I |
| `0x7000ce43c8` | inits object: memset `0x108` bytes at `+0xbb8`, stores vtable at +0 | C |
| `0x7000ce4430` | checks flag `+0xcc4` then runs rebuild through `f_7000def868` | I |
| `0x7000ce45b0` | checks `+0xbb8` and arg, rebuilds via `f_7000def8c8` | I |
| `0x7000ce47d0` | compares two name pointers with strcmp, 261 more ops | C |
| `0x7000ce4c38` | fetches object via `f_70008a78ac`, then calls `f_7000ce4430` | I |
| `0x7000ce50cc` | builds the `RosterView` player scroller: copies its name and "`RosterView Pool`" strings and wires... | C |
| `0x7000ce5324` | vtable slot 7 reset: clears `+0xbb8`/`+0xcc8`/`+0xcd0` and memsets | C |
| `0x7000ce53bc` | destructor: calls `f_7000cddcf0` then tail `f_70005b19d0` free | C |
| `0x7000ce53e0` | returns the name string at `+0xe4e` ("`ManageRoster`") | C |
| `0x7000ce53ec` | fills a 24-byte result: pointer from `+0x718` plus `0x10`, and the value at `+0xb20` | I |
| `0x7000ce5410` | deleting-destructor thunk: tail-calls free | C |
| `0x7000ce5414` | this-adjusting trampoline: `x0` = base + half of the `+0x20` offset, then indirect dispatch | I |
| `0x7000ce5430` | deleting-destructor thunk: tail-calls free (vtable `0x70021cc7e8` slot 1) | C |
| `0x7000ce5434` | vtable slot 2: type-checks `+0x18`, calls `f_70008b84b0` and `f_700088fe80`, then tail-calls `f_700089b3c0` | I |
| `0x7000ce54c0` | vtable slot 3 thunk: checks `x1` and its `+0xc0` field, then tail-dispatches the `+0x18` slot | I |
| `0x7000ce5510` | getter returning the pointer at `+0x18` | I |
| `0x7000ce5518` | constant stub returning 1 | I |
| `0x7000ce5520` | vtable `0x70021cc828` slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000ce5544` | this-adjusting trampoline for the second base class: `x0` = base + (offset >> 1), then indirect dis... | I |
| `0x7000ce5560` | stores `+0xd0`, reads flag `+0xd4`, forwards to `f_7000ce7488` | I |
| `0x7000ce5654` | sets byte `+0x948` and calls `f_7000ce7d5c` after `f_70008bb110` | I |
| `0x7000ce56bc` | increments counter at `+0xc4`, compares `+0xcc`, calls `f_70008bb440` | I |
| `0x7000ce5720` | reads `f_70008bb110` result and calls `f_7000ce797c` with `+0xc8` | I |
| `0x7000ce5778` | clears flag `+0xd4` and stores pointer at `+0xb0` | I |
| `0x7000ce578c` | sets flag `+0xd4` to 1 and stores pointer at `+0xb8` | I |
| `0x7000ce57b0` | reads flag `+0xd4`, parses atoi, calls `f_7000ce7488`, returns 2 | I |
| `0x7000ce5920` | `PlayerCard` rotation-player action: reads `+0xd0` and the `+0x6c0` object, then calls `f_700181a7e8` | C |
| `0x7000ce59d4` | `PlayerCard` bullpen-player action: reads the action id, calls `f_700076c850`, then `f_7000ce7488` | C |
| `0x7000ce5a4c` | resets counters `+0xc4`/`+0xcc` and clears `+0xb0`/`+0xb8` | I |
| `0x7000ce5a94` | forwards to `f_7000ce7120` and returns 0 | I |
| `0x7000ce5aac` | clears flag `+0xc0` when state `0x13` equals 3 | I |
| `0x7000ce5af4` | sets selector 3, checks `+0xa8`, calls `f_70008bb110` | I |
| `0x7000ce5bb0` | returns whether flag `+0xd4` equals 1 and arg is set | I |
| `0x7000ce5c18` | compares arg with `+0xb8`, picks slot, calls `f_70008bb110` | I |
| `0x7000ce5d80` | queries object at `+0xb8` through `f_70008bb3e0` | I |
| `0x7000ce5de4` | queries object at `+0xb0` through `f_70008bb3e0` | I |
| `0x7000ce5e48` | combines state `0x13`==3 with byte `+0x98` and counter comparison | I |
| `0x7000ce5e84` | returns 1 when the `+0xc4` field is not -1 (compares field+1 against zero) | I |
| `0x7000ce5e94` | returns 1 when the `+0xcc` field is not -1 (compares field+1 against zero) | I |
| `0x7000ce5ea4` | returns whether bytes `+0x98` and `+0x99` both equal `0xff` | I |
| `0x7000ce5ec0` | sets selector 2, checks `+0xa8`, queries `f_70008bb110` | I |
| `0x7000ce5f3c` | resets `+0x98` to `0xffff` then rebuilds via `f_7000ce7120` | I |
| `0x7000ce5fd8` | checks arg and `+0xa8`, queries `f_70008bb110` and `f_70008bb3e0` | I |
| `0x7000ce60cc` | checks arg and `+0xa8`, calls `f_70008bb110`, `f_700181ab84`, `f_70008bb440` | I |
| `0x7000ce620c` | loads entry via `f_700076c7e0` then 382-op list update | I |
| `0x7000ce6320` | wrapper tail-calling `f_7000ce6330`, the `CURR_TABLE_FOCUS` update | C |
| `0x7000ce6330` | vtable slot 540: writes the `ROT_PLR`/`BULLPEN_PLR`/`OPENER_PLR` table-focus elements then tail-c... | C |
| `0x7000ce650c` | vtable slot 8 of the `PitchingRotation` screen: creates its widgets through `f_7000df0e34`/`f_7000df0a`... | C |
| `0x7000ce68c4` | inits widget: `+0x98`=`0xffff`, memset, calls `f_70008bb440` | C |
| `0x7000ce692c` | vtable slot 6: tests the `f_7001824b74` result, then calls `f_7000ce69d0` and `f_7000ce6b54` to build t... | I |
| `0x7000ce69d0` | reads `+0x6c0` object, formats text with `f_7000ce75f4` | I |
| `0x7000ce6b54` | resets `+0x98` to `0xffff` then 354-op card rebuild | I |
| `0x7000ce7120` | entry init: memset, stores `+0xa8` from mode `0x1c`, tails `f_70007df4d0` | C |
| `0x7000ce7484` | vtable slot 7 thunk tail-calling `f_70007df4d0` | I |
| `0x7000ce7488` | looks up `+0x6c0` entry and fills output via `f_700184c80c` | I |
| `0x7000ce75f4` | formats label into buffer with strlen and 225 ops | C |
| `0x7000ce797c` | builds selection text from `+0x6c0` entry, tails `f_70008bb440` | I |
| `0x7000ce7c4c` | memsets `0x200` bytes and formats two strings via `f_70004811f0` | C |
| `0x7000ce7d5c` | loads entry via `f_700076c850`, calls `f_700184bcf0` and `f_700183acb4` | I |
| `0x7000ce7f54` | destructor: calls `f_70007e10f0` then tail `f_70005b19d0` free | C |
| `0x7000ce7f78` | returns the name string at `+0x976` ("`PitchingRotation`") | C |
| `0x7000ce7f84` | fills a 24-byte result from the `+0xb60` table pointer (`+0x718` plus `0x10`) and its first qword | I |
| `0x7000ce7fa8` | deleting-destructor thunk: tail-calls free | C |
| `0x7000ce7fac` | vtable slot 2: type-checks `+0x18`, calls `f_70008b84b0`/`f_700088fe80`, then tail-calls `f_700089b3c0` | I |
| `0x7000ce8038` | vtable slot 3 thunk: checks `x1` and its `+0xc0` field, then tail-dispatches the `+0x18` vtable slot | I |
| `0x7000ce8088` | getter returning the pointer at `+0x18` | I |
| `0x7000ce8090` | constant stub returning 1 | I |
| `0x7000ce8098` | vtable `0x70021ccb68` slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000ce80bc` | this-adjusting trampoline: `x0` = base + (offset >> 1), then indirect dispatch through the result's... | I |
| `0x7000ce80d8` | checks sub-object at `+0x3ad8` then refreshes via `f_7000ceb688` | I |
| `0x7000ce8184` | refreshes view then stores fields `+0x3f0` and `+0x3d8` | I |
| `0x7000ce81e0` | rebuilds text lines at `+0x410`/`+0x588`/`+0x700` then formats a pair | I |
| `0x7000ce838c` | clears flags at `+0x3788`, `+0x378a` and `+0x4b8` | I |
| `0x7000ce83ac` | forwards to `f_70007aa380` and returns 0 | I |
| `0x7000ce83c4` | checks the `ScheduleExitObject` record at `x0+0x7e90` (byte `+0x2`) and runs the exit sequence via f_... | C |
| `0x7000ce8470` | gates on `f_70018199e4` and state `0x13`==4, tests `+0x30` | I |
| `0x7000ce8570` | compares names with strcmp and formats a float with %.1f | C |
| `0x7000ce86ec` | computes (`+0x378c` + 0xb) index then refreshes highlight `f_7000cedf14` | I |
| `0x7000ce8850` | computes (`+0x378c` + 1) index then refreshes highlight `f_7000cedf14` | I |
| `0x7000ce89b4` | forwards selector 0 to `f_7000cef6f0` | I |
| `0x7000ce89d0` | forwards selector 1 to `f_7000cef6f0` | I |
| `0x7000ce89ec` | forwards selector 2 to `f_7000cef6f0` | I |
| `0x7000ce8a08` | forwards selector 3 to `f_7000cef6f0` | I |
| `0x7000ce8a24` | resolves selection via `f_7000cf3e84` then steps with `f_7000cf4530` | I |
| `0x7000ce8a8c` | resolves selection via `f_7000cf3e84` then steps with `f_7000cf46f4` | I |
| `0x7000ce8af4` | compares `+0x3794` with `f_700076c7e0` result, then 263 ops | I |
| `0x7000ce8f54` | sets flag `+0x4bc` and calls `f_700075c35c` and `f_7000aa617c` | I |
| `0x7000ce8fb8` | `ScheduleGoToGame` / `ScheduleGoToCareerGame` action: reads the `+0xda8` pointer and schedules the game | C |
| `0x7000ce9120` | compares the argument with "`this`" via strcasecmp and clears the `+0x4bb` byte | C |
| `0x7000ce9178` | strcasecmp against "`this`" then parses the relative path with `f_700181a6bc`/`f_70018450e8` and clea... | C |
| `0x7000ce92bc` | resume handler: compares against "`resume`", clears `+0x3788` and `+0x4bc`, then restarts the schedule | C |
| `0x7000ce959c` | clears view flags and stores `+0x350` field into `+0x3780` | I |
| `0x7000ce95f8` | returns 2 unless state `0x13`==4 and sub-object exists | I |
| `0x7000ce9660` | parses atoi argument then calls `f_7000ceedac` | I |
| `0x7000ce96dc` | posts event `0x33` with 1 to `+0xc80` via `f_70007aa010` | I |
| `0x7000ce971c` | resets view, stores `f_7000ceece4` at `+0x3784`, loads mode | I |
| `0x7000ce97a8` | sets `+0x378a`, stores `f_7000691bd8` result at `+0x3784` | I |
| `0x7000ce9818` | computes index via `f_7000ceb5bc`, clamps below `f_7001825e70` | I |
| `0x7000ce9858` | builds the career schedule from the "`Spring Training^e^`"/"`Season`"/"`Postseason^e^`" section n... | C |
| `0x7000cea500` | sets up the "`Simulation Input Handler`" object and starts the simulation via `f_70006ec4d8` | C |
| `0x7000cea6ac` | looks up "`GameInProgress`" through `f_70007e1280` and calls `f_7000c0ce28` when the object exists | C |
| `0x7000cea6e4` | looks up "`GameInProgress`" then calls `f_7000c0b8d0` with a zero index | C |
| `0x7000cea728` | looks up "`GameInProgress`" then calls `f_7000c0d1f8`, `f_7000886f2c`, `f_700088717c` and `f_7000887d88` | C |
| `0x7000cea7cc` | finds the "`PreGameLineup`" child at `+0xf18` and calls `f_7000cd9c50` on it | C |
| `0x7000cea800` | returns the byte flag at `+0xdcc` | I |
| `0x7000cea810` | clears byte in sub-object at `+0xce0` | I |
| `0x7000cea824` | returns 0 unless state `0x13`==5 and `f_700076963c` holds | I |
| `0x7000cea8a4` | posts event `0x2b` to `+0xc80` then calls `f_70006ef4a0` | I |
| `0x7000cea8f0` | forwards to `f_7000c72fa0` and returns 0 | I |
| `0x7000cea908` | `StadiumSelect` action: finds the widget with `f_70007de56c` and then calls `f_7000c89700` | C |
| `0x7000cea99c` | `StadiumSelect` action variant that ends in `f_7000c89f5c` instead of `f_7000c89700` | C |
| `0x7000ceaa30` | `StadiumSelect` action variant that ends in `f_7000c8ae70`, which logs the lineup indices | C |
| `0x7000ceaac4` | clamps counter `+0x3a68` against limits `0x2710` and `0x186a0` | I |
| `0x7000ceab04` | resolves name id `0xd06` at `+0x760`, then `f_700183aa74` with follow-up | I |
| `0x7000ceabc4` | resolves name id `0xd06` at `+0x760`, then `f_700183aa74` | I |
| `0x7000ceac40` | memsets `0x200` bytes then formats via `f_7000490070` | C |
| `0x7000cead20` | checks state 1 and sub-object, calls `f_70004ba12c`/`f_70004ba284` | I |
| `0x7000ceae0c` | returns `f_70018260c0` result masked to a bool | I |
| `0x7000ceae24` | returns the 32-bit field at `+0x3780` | I |
| `0x7000ceae2c` | parses the "`true`"/number argument with atoi/strcasecmp and stores the flag byte at `+0x3a6c` | C |
| `0x7000ceae98` | returns the byte flag at `+0x3a6c` | I |
| `0x7000ceaea4` | builds request from `f_700076c7e0` and sends via `f_7000759f40` | I |
| `0x7000ceaf60` | calls `f_700076c990` with `0x48` and returns 0 | I |
| `0x7000ceaf80` | returns the 32-bit field at `+0x7e0` of the object passed in `x8` | I |
| `0x7000ceaf90` | combines `f_700076c680` and `f_700076c200` results into bool | I |
| `0x7000ceafac` | returns the byte flag at `+0x3a6e` | I |
| `0x7000ceafb8` | sets the byte flag at `+0x3a6e` to 1 and returns 0 | I |
| `0x7000ceafcc` | posts event `0x33` with value 0 to `+0xc80` | I |
| `0x7000ceb008` | returns `f_70003fde9c` result masked to a bool | I |
| `0x7000ceb020` | returns whether state `0x13` equals 4 | I |
| `0x7000ceb044` | returns the byte flag at `+0xe15` of the object in `x8` | I |
| `0x7000ceb054` | clears byte at sub-object `+0x90` | I |
| `0x7000ceb068` | sets byte `+0x80` and calls `f_70004313b0` with `+0x32` halfword | I |
| `0x7000ceb0bc` | returns the byte flag at `+0xe13` of the object in `x8` | I |
| `0x7000ceb0cc` | clears byte at sub-object `+0x80` | I |
| `0x7000ceb0e0` | sets flag `+0x3788` and stores halfword at `+0x3784` | I |
| `0x7000ceb104` | returns the byte flag at `+0x378b` | I |
| `0x7000ceb110` | clears three flags and calls `f_7000cefe20` | I |
| `0x7000ceb148` | returns the byte flag at `+0xe14` of the object in `x8` | I |
| `0x7000ceb158` | calls `f_70006e04b0` with `0x1a` | I |
| `0x7000ceb174` | returns the byte flag at `+0xe16` of the object in `x8` | I |
| `0x7000ceb184` | copies halfword `+0x32` into field `+0x3784` | I |
| `0x7000ceb1d8` | returns true when `+0x768` halfword is not above sub-object `+0x32` | I |
| `0x7000ceb234` | returns true when `+0x768` halfword is below sub-object `+0x32` | I |
| `0x7000ceb290` | sets byte at sub-object `+0x198` to 1 | I |
| `0x7000ceb2a8` | returns `f_7000432e64` result masked to a bool | I |
| `0x7000ceb2c0` | returns `f_7000424fac` result masked to a bool | I |
| `0x7000ceb2d8` | calls `f_70004250a4` with 1 | I |
| `0x7000ceb2f4` | gets sub-object via `f_700066cc70` and passes it to `f_7001843d80` | I |
| `0x7000ceb364` | refreshes view, clears `+0x4b8`, updates `+0x3f0`, calls `f_7000aba500` | I |
| `0x7000ceb3a0` | follows `+0x4c0` to its `+0x8` object and tail-dispatches that object's vtable `+0x10` method | I |
| `0x7000ceb3c4` | "`Navigation Handler`" teardown: clears `+0x4b8`, tests the `+0x318` byte and calls `f_7000ce81e0` then... | C |
| `0x7000ceb4e8` | tests halfword `+0x32` then refreshes rows via `f_7000ceb688` | I |
| `0x7000ceb5bc` | loads indices `+0x378c`/`+0x3790` and resolves entries via `f_7000ced9c0` | I |
| `0x7000ceb688` | builds highlight entry then tails `f_7000cedf14` | I |
| `0x7000ceb7b8` | formats four text slots then tails `f_7000cef9bc` | I |
| `0x7000ceb960` | guards byte `+0xe14` then 152-op update via `f_700075a844` | I |
| `0x7000cebc00` | looks up id `0xd06` then 410-op build, tails `f_7000df0950` | I |
| `0x7000cebcb0` | plain wrapper tail-calling `f_7000cebcc0` | I |
| `0x7000cebcc0` | wrapper tail-calling `f_7000cebcd0`, the `BACKGROUND_TYPE` update | C |
| `0x7000cebcd0` | vtable slot 541: writes the `HAS_GAME`/`TEAM_NAME`/`OPP_NAME`/`DAY_VALUE` header elements then ta... | C |
| `0x7000cec3ec` | big object setup: `f_7000df0e34` then 1079 more ops | I |
| `0x7000cec588` | builds a coloured "`^c%d^%d`" calendar cell label from the entry flags | C |
| `0x7000cecb28` | vtable slot 8 of the Schedule screen: constructs the calendar widgets through `f_7000df0e34` and f_... | C |
| `0x7000ced5ac` | switches on index up to 4, reads table at `+0x3a74` | I |
| `0x7000ced754` | zeroes a `0x78`-byte record, sets `+0x4` to `0xffff` | I |
| `0x7000ced790` | initialises record (`+0xe`=`0xffff`) then fills via `f_7000ced84c` | I |
| `0x7000ced84c` | resolves player from `+0xda8` and fills record via `f_7001824f80` | I |
| `0x7000ced9c0` | clamps halfword `+0x0` from `f_7001811bf0` lookup | I |
| `0x7000cedcb0` | resets `+0x379c` view and memsets record via `f_7000ced754` | C |
| `0x7000cedef0` | follows `+0x4c0` to its `+0x18` object and tail-dispatches the vtable `+0x10` method | I |
| `0x7000cedf14` | sets the `+0x3790` highlight index with a "`Highlight %d`" label and refreshes the `CalendarList` r... | C |
| `0x7000cee038` | resolves player from `+0xda8` and fills a card line | I |
| `0x7000cee140` | caches date at `+0x3794` then rebuilds rows via `f_7000ced790` | I |
| `0x7000cee400` | `ScheduleGoToGame` action: disables menu items 0xf/`0x10`/`0x11` via `f_7001824c18` and clears `+0x4b8` | C |
| `0x7000cee490` | schedule input handler: dispatches the `ScheduleToHRDerby` / `ScheduleToViewTeamsGames` /... | C |
| `0x7000ceec90` | `ScheduleExitObject` action: finds the object via `f_7000aac4c4`/`f_700089de28` and calls `f_70008a0b00` | C |
| `0x7000ceece4` | returns 16-bit id resolved from state `0x27` | I |
| `0x7000ceedac` | sets index from `f_7000cf3e84` selection, compares with `+0x32` | I |
| `0x7000ceef30` | large list builder: memset then 382 ops filling records | C |
| `0x7000cef608` | resolves player from `+0xda8` then 2080-op update | I |
| `0x7000cef6f0` | small dispatcher on the row index (0..3) that refreshes calendar rows through `f_7000cedf14` and f_... | I |
| `0x7000cef9bc` | formats the "`(%d-%d)`" wins-losses line for a schedule row and calls `f_7000cefae8` for the cell text | C |
| `0x7000cefae8` | builds the row labels with the "`L: %s`" and "`W: %s`" formats and refreshes the row widgets | C |
| `0x7000cefe20` | fills the season stat tokens (`games_remaining`, `games_back`, `session_wins`, `season_wins`, ...... | C |
| `0x7000cf19c0` | dispatches virtual call through `+0x4c0` sub-object `+0x28` | I |
| `0x7000cf19f0` | follows `+0x4c0` to its `+0x58` object and tail-dispatches the vtable `+0x10` method | I |
| `0x7000cf1a14` | opens the `CareerEnterGameInProgressPrompt` dialog and sets the bytes at `+0x3789` and `+0x3789+0x2e`... | C |
| `0x7000cf1c14` | checks state `0x13` then reads career prompt data | I |
| `0x7000cf1d8c` | `CareerEnterGameAtStartPrompt`: copies up to `0xff` bytes of prompt text with strncpy then runs f_700... | C |
| `0x7000cf1e08` | if state `0x13`==4 dispatch virtual call from `f_7000aba470` | I |
| `0x7000cf1eb0` | dispatches virtual call through `+0x4c0` sub-object `+0x38` | I |
| `0x7000cf1ee0` | fills output list from table, tails `f_7000ce81e0` | I |
| `0x7000cf2370` | vtable slot 6 of the Schedule view: allocates and attaches the child widgets via operator new and... | C |
| `0x7000cf25b0` | null-guarded tail call to `f_7000ce81e0` | I |
| `0x7000cf25bc` | queries `f_7000aa60e4` then finishes with `f_70007df4d0` | I |
| `0x7000cf2608` | vtable slot 7 of the Schedule view: clears `+0x3a6c` and releases the child widgets built in slot 6 | I |
| `0x7000cf271c` | calls `f_700075aaac` and stores field `+0x3f0` | I |
| `0x7000cf2760` | follows `+0x4c0` to its `+0x48` object and tail-dispatches the vtable `+0x10` method | I |
| `0x7000cf2784` | destructor: calls `f_7000c566cc` then tail `f_70005b19d0` free | C |
| `0x7000cf27a8` | returns the name string at `+0xf92` ("`Schedule`") | C |
| `0x7000cf27b4` | fills a 24-byte result from the `+0xbf0` table pointer (`+0x718` plus `0x10`) and its first qword | I |
| `0x7000cf27d8` | deleting-destructor thunk: tail-calls free (vtable `0x70021cd3a8` slot 1) | C |
| `0x7000cf27dc` | `std::basic_string`-shaped virtual (slot 2): copies the string with strlen and memmove into the cal... | C |
| `0x7000cf2a24` | `std::basic_string`-shaped virtual (slot 3): assign/copy path using strlen and memmove | C |
| `0x7000cf2b84` | getter returning the string pointer at `+0x18` | I |
| `0x7000cf2b8c` | constant stub returning 2 | I |
| `0x7000cf2b94` | vtable `0x70021cd3e8` slot 1: releases the stored pointer via `f_7001541118` | I |
| `0x7000cf2bb8` | trampoline over the `+0x8` pointer plus the stored `+0x18` offset, then indirect dispatch | I |
| `0x7000cf2bd4` | allocates `0x20` bytes via `f_7001541064` and fills them with the vtable at `+0x3d8+0x10` and the store... | I |
| `0x7000cf2c18` | equality operator: compares the `+0x8` pointer and the `+0x10` pair of both objects, returns 1 when e... | I |
| `0x7000cf2c58` | deleting-destructor thunk: tail-calls free (vtable `0x70021cd420` slot 1) | C |
| `0x7000cf2c5c` | vtable slot 2: type-checks `+0x18`, calls `f_70008b84b0`/`f_700088fe80`, then tail-calls `f_700089b3c0` | I |
| `0x7000cf2ce8` | vtable slot 3 thunk: checks `x1` and its `+0xc0` field, then tail-dispatches the `+0x18` vtable slot | I |
| `0x7000cf2d38` | getter returning the pointer at `+0x18` | I |
| `0x7000cf2d40` | constant stub returning 1 | I |
| `0x7000cf2d48` | vtable `0x70021cd460` slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000cf2d6c` | this-adjusting trampoline: `x0` = base + (offset >> 1), then indirect dispatch through the result | I |
| `0x7000cf2d88` | deleting-destructor thunk: tail-calls free (vtable `0x70021cd488` slot 1) | C |
| `0x7000cf2d8c` | thunk over the `+0x10` base plus the stored `+0x20` offset, then indirect dispatch | I |
| `0x7000cf2da8` | vtable `0x70021cd4b0` slot 1: releases the stored pointer via `f_7001541118` | I |
| `0x7000cf2dcc` | adjusting trampoline that dispatches slot `x1` of the `+0x8` object's vtable | I |
| `0x7000cf2de8` | allocates `0x20` bytes via `f_7001541064` and fills them with the vtable at `+0x4a0+0x10` and the store... | I |
| `0x7000cf2e2c` | equality operator: compares the `+0x8` pointer and the `+0x10` pair of both objects | I |
| `0x7000cf2e6c` | returns flag whether state `0x13` equals 5 | I |
| `0x7000cf2e94` | forwards to `f_7001824d40` and returns 0 | I |
| `0x7000cf2eac` | posts event `0x3a` to `+0xc80` via `f_70007aa010` | I |
| `0x7000cf2ed4` | loads state `0x13`, resolves team via `f_7000cf2f24`, 954 ops | I |
| `0x7000cf2f24` | stores the viewed-team selection parsed from "`leftright`"/"`updown`"/"`both`" into `UserTeam`/... | C |
| `0x7000cf3258` | second, larger copy of the `leftright`/`updown`/`both` team-view parser (202 lines, 26-register s... | C |
| `0x7000cf350c` | parses the "`false`" keyword (or a number with atoi) and stores the resulting flag byte | C |
| `0x7000cf35f0` | wrapper tail-calling `f_7000cf3600`, the `VIEWED_LEAGUE_STR` update | C |
| `0x7000cf3600` | vtable slot 542: writes the `VIEWED_ORG_INX`/`VIEWED_TEAM_INX`/`YEAR` elements then tail-calls f_... | C |
| `0x7000cf3788` | builds the schedule screen for the "`Season`"/"`Postseason^e^`" modes via `f_7000df0e34` (410 elide... | C |
| `0x7000cf3e00` | zeroes the 5-byte flag record at `x0` (32-bit field plus the byte at `+0x4`) | I |
| `0x7000cf3e0c` | lazily allocates `+0x4f8` sub-object with operator new | C |
| `0x7000cf3e54` | frees `+0x4f8` sub-object and clears the pointer | C |
| `0x7000cf3e84` | returns the `+0x4f8` pointer through an out-parameter | I |
| `0x7000cf3eb4` | dispatches on the argument (1..3) to set `LeftRight`/`ViewedTeam`/`ViewedLeague` and calls f_7000... | C |
| `0x7000cf3fdc` | converts selection via `f_700185c420`/`f_700185c230` then 238 ops | I |
| `0x7000cf4184` | shows or hides the "NextGame" button according to the mode flag returned by `f_7001824b74` | C |
| `0x7000cf43ac` | applies signed delta via `f_7000cf4530`/`f_7000cf46f4` then `f_7000ab1504` | I |
| `0x7000cf4530` | next-item step for state `0x13`==5 via `f_7000cf5ac0` | I |
| `0x7000cf46f4` | previous-item step for state `0x13`==5 via `f_7000cf5990` | I |
| `0x7000cf4870` | draws the `+0x4f8` list with `f_70008b84b0` and `f_700088fe80` | I |
| `0x7000cf4cb0` | parses atoi then steps selection via `f_7000cf5990`/`f_7000cf5ac0` | I |
| `0x7000cf4ec8` | parses atoi argument and forwards to `f_7000cf3fdc` | I |
| `0x7000cf4f2c` | parses atoi and fills list via `f_70007454f4`/`f_7000745114` | I |
| `0x7000cf5094` | maps the league name ("`triple-a`", "`double-a`", ...) to its index and stores it | C |
| `0x7000cf51f0` | calls `f_700076c950` when `f_700076c650` is below `0x1e` | I |
| `0x7000cf5328` | sets mode `0x1c` from byte arg then calls `f_7000cf51f0` | I |
| `0x7000cf535c` | draws the `+0x4f8` selection list, calls `f_700089b3c0` | I |
| `0x7000cf5530` | handles the `CHANGE_TEAM` / `SET_VIEWED_TEAM` / `VIEWED_TEAM_UP`/DOWN / `CHANGE_LEAGUE` commands... | C |
| `0x7000cf5690` | guards flag `+0x388` then sets mode and calls `f_7000cf4184` | I |
| `0x7000cf5810` | guards flag `+0x388` then calls `f_700076c950` and `f_7000cf4184` | I |
| `0x7000cf5990` | decrements selection index with `0x1e` limit and updates | I |
| `0x7000cf5ac0` | advances selection index with `0x1e` limit and updates | I |
| `0x7000cf5c6c` | vtable `0x70021cd4e8` slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000cf5c90` | this-adjusting trampoline: `x0` = base + (offset >> 1), then indirect dispatch | I |
| `0x7000cf5cac` | zeroes a `0x8c`-byte record, stores `x8` at `+0x18` | I |
| `0x7000cf5cf4` | lazily allocates `+0x6c8` sub-object with operator new | C |
| `0x7000cf5d3c` | frees `+0x6c8` sub-object and clears the pointer | C |
| `0x7000cf5d6c` | gates on `f_70007695f8` then refreshes text via `f_7000cf64f4` | I |
| `0x7000cf5e10` | compares arg with `+0x896` using strcasecmp then calls `f_7000cf64f4` | C |
| `0x7000cf5eb8` | checks mode `0x1c` then calls `f_7000cf64f4` | I |
| `0x7000cf5f18` | copies query byte into `+0x5b3` | I |
| `0x7000cf5f60` | loops entries from `+0x5b2`, formats via `f_7000cf6854`, tails `f_7000df0950` | I |
| `0x7000cf6040` | wrapper tail-calling `f_7000cf6050`, the `WILDCARD_KEY_TAB` update | C |
| `0x7000cf6050` | vtable slot 543: writes the `TEAM_NAME`/`NUM_TEAMS`/`TEAM_RANK` wildcard-tab elements then tail-c... | C |
| `0x7000cf61f0` | inits object: memset `0x51c` bytes and stores vtable pointer | C |
| `0x7000cf6230` | vtable slot 6 reset: memsets `0x299` bytes at `+0x318` then rebuilds | C |
| `0x7000cf6458` | resolves current entry, calls `f_7000cf64f4`, tails `f_70007df4d0` | I |
| `0x7000cf64f0` | vtable slot 7 thunk tail-calling `f_70007df4d0` (vtable `0x70021cd588`) | I |
| `0x7000cf64f4` | formats the label: memset then `f_7000cf690c` with state `0x13` | C |
| `0x7000cf6854` | picks index `0x10`/`0x11` from `+0x5b1` and calls `f_70007711b0` | I |
| `0x7000cf690c` | fills a standings row with a "`%s%s`" pair, calling `f_7000cf6854` and the team-strength helpers f_... | C |
| `0x7000cf6a60` | vtable slot 8: 293-op rebuild using `f_7000cf6854` | I |
| `0x7000cf6f70` | returns whether `f_7000cf6854` entry passes `f_70006650b0` | I |
| `0x7000cf6fe4` | returns whether `f_7000cf6854` entry passes `f_7000664e3c` | I |
| `0x7000cf7058` | destructor: calls `f_70007e10f0` then tail `f_70005b19d0` free | C |
| `0x7000cf707c` | returns the name string at `+0x8a1` ("`Standings`") | C |
| `0x7000cf7088` | fills a 24-byte result from the `+0xce0` table pointer (`+0x718` plus `0x10`) and its first qword | I |
| `0x7000cf70ac` | deleting-destructor thunk: tail-calls free (vtable `0x70021cd5f0` slot 1) | C |
| `0x7000cf70b0` | vtable slot 2: type-checks `+0x18`, calls `f_70008b84b0`/`f_700088fe80`, then tail-calls `f_700089b3c0` | I |
| `0x7000cf713c` | vtable slot 3 thunk: checks `x1` and its `+0xc0` field, then tail-dispatches the `+0x18` vtable slot | I |
| `0x7000cf718c` | getter returning the pointer at `+0x18` | I |
| `0x7000cf7194` | constant stub returning 1 | I |
| `0x7000cf719c` | vtable `0x70021cd630` slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000cf71c0` | this-adjusting trampoline: `x0` = base + (offset >> 1), then indirect dispatch | I |
| `0x7000cf71dc` | copies name with strncpy then calls `f_700089dea0`/`f_700085c454` | C |
| `0x7000cf72f0` | clears `+0x6c9` then refreshes the list via `f_7000cf8170` | I |
| `0x7000cf736c` | only when `+0x6c9`==2 parses atoi and calls `f_7000cf8170` | I |
| `0x7000cf73e8` | parses atoi, resets `+0x6c4`/`+0x6c6`, calls `f_7000856a80` | I |
| `0x7000cf74d8` | parses atoi index, selects entry, calls `f_7000cf43ac` | I |
| `0x7000cf7560` | reads index `+0x6c0` and byte `+0x6b8`, calls `f_7000cf8170` | I |
| `0x7000cf7580` | appends to a name buffer with strlen/strcat over 373 ops | C |
| `0x7000cf7ad8` | bounds-checks the `+0x6c4` index against `+0x6bc` and reads the `PlayerCard` entry from the `+0x98` array | C |
| `0x7000cf7b20` | if `+0x6b0` set, resolves via `f_7000aac4c4` then `f_7000856760` | I |
| `0x7000cf7bbc` | checks mode `0x1c` and returns 2 | I |
| `0x7000cf7c20` | wrapper tail-calling `f_7000cf7c30`, the `IS_LEAGUE_STATS` update | C |
| `0x7000cf7c30` | vtable slot 544: writes the `PLAYER`/`CUR_COLUMN`/`CURR_TAB`/`IS_LEAGUE_STATS` statistics-table e... | C |
| `0x7000cf7dec` | inits object: clears bytes `+0xa0`..`+0x5a0` and stores vtable | I |
| `0x7000cf7e58` | vtable slot 6: builds the "`StatView Pool`" from the `TempPoolName` pool via `f_700055b900` and store... | C |
| `0x7000cf7f1c` | vtable slot 7: releases `+0x308` object via `f_700055c460` | I |
| `0x7000cf7f6c` | vtable slot 8 of the statistics view: sets up its widgets with `f_7000df0e34`/`f_7000df0aa0`/`f_7000df`... | C |
| `0x7000cf8170` | dispatches on mode `+0x6c7` to `f_7000cf71dc`/`f_7000cf8acc`/`f_7000cf8968` | I |
| `0x7000cf83b0` | jump-table dispatcher on the command id: (`x2 - 0x3e8`) beyond `0x4f` returns, else dispatches to a f... | I |
| `0x7000cf8830` | only for `+0x6c8` in {4,2}: memset then fills rows | I |
| `0x7000cf8968` | gathers six arguments then tails the `f_7000cf8bd0` list build | I |
| `0x7000cf8acc` | filters rows via `f_70006b7070` then calls `f_7000cf8830` | I |
| `0x7000cf8bd0` | sorts rows with qsort and builds the list via `f_7000cf83b0` | C |
| `0x7000cf8db4` | destructor: calls `f_70007e10f0` then tail `f_70005b19d0` free | C |
| `0x7000cf8dd8` | returns the name string at `+0xfd8` ("`Statistics`") | C |
| `0x7000cf8de4` | fills a 24-byte result from the `+0xd18` table pointer (`+0x718` plus `0x10`) and its first qword | I |
| `0x7000cf8e08` | deleting-destructor thunk: tail-calls free (vtable `0x70021cd7b0` slot 1) | C |
| `0x7000cf8e0c` | vtable slot 2: type-checks `+0x18`, calls `f_70008b84b0`/`f_700088fe80`, then tail-calls `f_700089b3c0` | I |
| `0x7000cf8e98` | vtable slot 3 thunk: checks `x1` and its `+0xc0` field, then tail-dispatches the `+0x18` vtable slot | I |
| `0x7000cf8ee8` | getter returning the pointer at `+0x18` | I |
| `0x7000cf8ef0` | constant stub returning 1 | I |
| `0x7000cf8ef8` | vtable `0x70021cd7f0` slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000cf8f1c` | this-adjusting trampoline with indirect dispatch and 2 unreachable trap sites | I |
| `0x7000cf8f40` | plain wrapper tail-calling `f_7000cf8f50` | I |
| `0x7000cf8f50` | wrapper tail-calling `f_7000cf8f60`, the `PLAYER_STAT` update | C |
| `0x7000cf8f60` | vtable slot 545: writes the `PLAYER_STAT`/`PLACE_STR`/`TEAM_STAT` cells from the `+0xd48`/`+0xd50` ta... | C |
| `0x7000cf9134` | copies source record with strncpy after `f_7000df0e34` setup | C |
| `0x7000cf932c` | zeroes six pointer pairs at `+0x0`..`+0x50` then `f_7001844850` | I |
| `0x7000cf938c` | gates on `f_70006b7f54` then builds entries via `f_7000745060` | I |
| `0x7000cf9580` | queries `f_70006b7f54` and returns bit 0 as boolean | I |
| `0x7000cf96f0` | player card handler: guards object, calls `f_7000cf9580` then dispatches via `f_700047f664` | I |
| `0x7000cf9d0c` | decrements int at `+0xa0`, wrapping to `0x21` | I |
| `0x7000cf9d28` | increments int at `+0xa0`, wrapping after `0x20` | I |
| `0x7000cf9d40` | calls `f_700076c620` and stores result at `+0xa4` | I |
| `0x7000cf9d68` | virtual init: builds object via `f_7000df0e34` and copies text with strncpy | C |
| `0x7000cfa0e8` | constructor: stores vtable at `+0x0` and memsets `0x231` bytes | C |
| `0x7000cfa138` | vtable slot 0: tail-calls `f_70007e10f0`, the widget constructor (`TeamRankings` view) | C |
| `0x7000cfa13c` | destructor: calls `f_7000cfa138` then frees object | C |
| `0x7000cfa160` | vtable slot 6: allocates the m_pppViewData[i][j] table with operator new[] and reports failures w... | C |
| `0x7000cfa410` | fills the team-rankings rows with "`T-%s`" team labels and the rotation-angle text (443 elided ops) | C |
| `0x7000cfab60` | virtual cleanup checking `+0xd08` pointer and freeing members | I |
| `0x7000cfacdc` | indexes a 34-entry table at `+0xa40` and tail-calls `f_7000baf364` with the entry, or falls back to t... | C |
| `0x7000cfad08` | builds one team-rankings row (`x1` = column, `x2` = value) with the "`EMPTY`" fallback, starting with... | C |
| `0x7000cfb1bc` | second identical copy of the preceding team-rankings row builder (same 398 lines, same "`EMPTY`"... | C |
| `0x7000cfb670` | returns the name string at `+0x405` ("`TeamRankings`") | C |
| `0x7000cfb67c` | fills a 24-byte result from the `+0xd70` table pointer (`+0x718` plus `0x10`) and its first qword | I |
| `0x7000cfb6a0` | deleting-destructor thunk: tail-calls free (vtable `0x70021cd8c8` slot 1) | C |
| `0x7000cfb6a4` | vtable slot 2: type-checks `+0x18`, calls `f_70008b84b0`/`f_700088fe80`, then tail-calls `f_700089b3c0` | I |
| `0x7000cfb730` | vtable slot 3 thunk: checks `x1` and its `+0xc0` field, then tail-dispatches the `+0x18` vtable slot | I |
| `0x7000cfb780` | getter returning the pointer at `+0x18` | I |
| `0x7000cfb788` | constant stub returning 1 | I |
| `0x7000cfb790` | vtable `0x70021cd908` slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000cfb7b4` | this-adjusting trampoline: `x0` = base + (offset >> 1), then indirect dispatch | I |
| `0x7000cfb7d0` | guards byte `+0xac` then runs `f_7001864c78` sequence | I |
| `0x7000cfb994` | returns negated boolean combining `f_700076c680` and `f_700077cff4` | I |
| `0x7000cfb9b4` | reads `+0x7b0` and `+0x7b4` then calls `f_7001824b74` | I |
| `0x7000cfbb90` | returns the 32-bit field at `+0x9c` | I |
| `0x7000cfbb98` | strcmp against string at `+0x31c` then calls `f_7000d02640` | C |
| `0x7000cfbcc0` | rebuilds the player list behind `+0x7b8`: zeroes `+0x51e0`/`+0x51e8`, writes "`^c%d^`" rows and "... | C |
| `0x7000cfbfa0` | trade-scroller setter: compares the argument with "`MakeTradeScroller_OtherGuy`"/"... | C |
| `0x7000cfc33c` | strcmp at `+0x31c` then formats label via `f_7000d04140` | C |
| `0x7000cfc3f0` | handles the "`eSetupPartyMatch`" command: rebuilds the trade lists via `f_7000cffca0`/`f_7000d02710` | C |
| `0x7000cfc708` | guards byte `+0xad`, memsets buffer, builds `EMPTY` label | C |
| `0x7000cfc810` | party-match setup: atoi parses the argument, then `f_7000cf3e84`/`f_7000cf5690`/`f_7000cf5810` run the... | C |
| `0x7000cfcb64` | compares `+0x840` with `+0x820`, stores 2 or 0 at `+0x188` | I |
| `0x7000cfcb80` | rebuilds the trade partner list (MakeTradeScroller_OtherGuy) after `f_7000663d54` succeeds, zeroing... | C |
| `0x7000cfccf4` | refills the visible player rows at `+0x7b8` and stores the row count at `+0x7b4` | C |
| `0x7000cfce60` | parses string arg with atoi and memmoves a token | C |
| `0x7000cfd0f4` | checks `f_70006ef4a0` then emits No players message | C |
| `0x7000cfd194` | parses string argument with atoi and memmoves a token | C |
| `0x7000cfd3dc` | guards `+0xad` and formats `EMPTY` label for empty list | C |
| `0x7000cfd4d0` | gates on the `+0xad` byte, looks up UI nodes `0x1f` and `0x26`, then runs the decline-trade confirmatio... | C |
| `0x7000cfd614` | resolves the offered/left/right player-card key strings into a database_index and formats the car... | C |
| `0x7000cfd8dc` | returns the low bit of the `+0xad` byte shifted into bit 1, as 0 or 2 | I |
| `0x7000cfd8f0` | walks the `TRADES` table at `+0x30170` reading the prop_org and decOrg fields of each trade | C |
| `0x7000cfdc00` | builds the trade list rows for the table at `+0x30170` and stores the row count at `+0xc` | C |
| `0x7000cfe088` | tests `f_7000788670`(obj`+0x51f0`, `0x7d0`) result <= 0 | I |
| `0x7000cfe0b0` | atoi of string parameter, 0 when absent | C |
| `0x7000cfe0f4` | parses the `Trade.vcount` string with atoi, then refreshes the trade player lists and salaries | C |
| `0x7000cfe1c0` | rebuilds one trade row at `+0x30170` and the `+0x5234` side table, re-parsing values with atoi | C |
| `0x7000cfe40c` | trade screen: formats %.2fM and reads total_trade_suggestions | C |
| `0x7000cfe4b0` | fills a trade panel row: builds the row via `f_7000d028d0` and formats a `"%.2fM"` amount with snprintf | C |
| `0x7000cfe6a0` | clears the `0x620`-byte trade list at `+0x190` with memset, then rebuilds its rows via `f_7000d028d0` | I |
| `0x7000cfe868` | invokes menu action TradeDetails_Exit with argument 2 | C |
| `0x7000cfe884` | returns whether `f_7001824b74`(`0x13`) equals 3, gated on `+0xaf` | I |
| `0x7000cfe8e0` | matches the widget key at `x1+0x31c` with strcmp, resolves it with `f_70008bb110` and formats the "... | C |
| `0x7000cfeb30` | resolves a trade entry's asking or offered player database_index from a widget key, after clearin... | C |
| `0x7000cfec50` | clears `0x200`-byte buffer and rebuilds list from `+0x4c` | C |
| `0x7000cfeff0` | clears `0x200`-byte buffer, rebuilds list from `+0x4c` | C |
| `0x7000cff34c` | reads `+0x7b0` and calls `f_700076c360` with mode 6 | I |
| `0x7000cffb18` | zeroes `0x50`-byte trade struct then fills from `+0x7b0` | I |
| `0x7000cffca0` | formats a colour-tagged "`^c%d^`" label for a row index, guarded by a bound check on `x1`+1 | C |
| `0x7000cffe90` | sorts and rebuilds player list using qsort | C |

</details>
<details>
<summary><code>0x7000d00000</code> to <code>0x7000d3ffff</code> · 867 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000d000cc` | dispatches the `TradeDetails_Exit` action: switches on argument 1..5 and runs the matching row up... | C |
| `0x7000d00550` | formats a salary amount into "`%.2fM`" text using a `0x423f`-packed float constant; 13 callers | C |
| `0x7000d00990` | builds one trade suggestion row: money text via `f_7000d00550`, budget check via `f_7000d03260`, "... | C |
| `0x7000d00d00` | tail-call thunk into the `POS_SEEKING_TAB` build method at `f_7000d00d10` | C |
| `0x7000d00d10` | `POS_SEEKING_TAB` build method: fills the `NUM_PLRS_L`/R, `PLAYER_L`/R and `SELECTED_INX` model fie... | C |
| `0x7000d01404` | `MakeTrade` widget render method: writes `Trade[%d].trade_budget_delta` and draws the "`x %.2f`" an... | C |
| `0x7000d02640` | reads byte behind `+0xf00` pointer and tests indices | I |
| `0x7000d02710` | appends label with strcat then calls UI helpers `f_70007807a4` and `f_7000780878` | C |
| `0x7000d028d0` | loads one trade row from the database: prop/dec org, num_offering, num_asking and the offered pla... | C |
| `0x7000d02cd0` | builds the `MakeTradeScroller` ME and `OtherGuy` scroll widgets for the trade screen | C |
| `0x7000d02e00` | fills the trade's asking and offering player lists at `+0x30174` with database_index values read fr... | C |
| `0x7000d03260` | recomputes `asking_total_salary`, `offering_total_salary` and the offering_available_budget, allo... | C |
| `0x7000d038a0` | `TransactionHandbook` page constructor reading `+0x30000` region and `+0xdb8` | C |
| `0x7000d039cc` | virtual activate: allocates via operator new and shows No players | C |
| `0x7000d03a60` | refreshes a trade scroller after checking the counter at `+0xe70`, then rebuilds scrollers and the... | C |
| `0x7000d03d44` | `MakeTrade` vtable slot 7: on the sign bit of `x1`, releases the `TRADES` table object at `+0x30188` an... | C |
| `0x7000d03e10` | renders a trade row tagged with "`^c%d^`", taking the money text from `f_7000d00550` | C |
| `0x7000d04140` | renders a table of trade rows for indices 0..10: recomputes the budget and formats each "`^c%d^`"... | C |
| `0x7000d047f0` | sorts the trade player list with qsort by `overall`/`potential` and refreshes the salary text via... | C |
| `0x7000d05080` | saves the trade suggestion state: strncpy of `franchise_id`, `calendar_date` and `trade_accepted`... | C |
| `0x7000d057fc` | destructor: calls `f_70007e10f0` then frees object | C |
| `0x7000d05820` | returns the name pointer at `+0x48f` of the `MakeTrade` widget | C |
| `0x7000d0582c` | fills a 3-qword label/value descriptor from `+0xdc0` and the text at `+0x718+0x10` | I |
| `0x7000d05850` | vtable slot 1 of `0x70021cdcc8`: frees the object at `x0` by tail-calling free | C |
| `0x7000d05854` | container slot 2: compares the size at `+0x18` with `x3` and, when it fits, tail-calls the growth hel... | I |
| `0x7000d058e0` | container slot 3: null and size guards, then indirect dispatch of the callback stored at `x1+0xc0` | I |
| `0x7000d05930` | getter returning the `+0x18` size field for the `0x70021cdcc8` container | I |
| `0x7000d05938` | constant getter returning 1 for this container type | I |
| `0x7000d05940` | slot 1 of the `0x70021cdd08` vtable: runs `f_700088feb8` then tail-calls `f_70008b8530` on the saved +0... | I |
| `0x7000d05964` | adjustor thunk: adds the base offset `x9`>>1 to `x8`, then tail-dispatches the virtual at vtable`[x4]` | I |
| `0x7000d05980` | vtable slot 1 of `0x70021cdd30`: frees the object at `x0` by tail-calling free | C |
| `0x7000d05984` | second adjustor thunk of the same shape: base + (`x9`>>1) then a tail dispatch through vtable`[x4]` | I |
| `0x7000d059a0` | 16-byte forwarder that tail-calls `f_7000d059b0` with its arguments unchanged | I |
| `0x7000d059b0` | middle link of the forwarder chain: tail-calls `f_7000d059c0`, called only from `0x7000d059a0` | I |
| `0x7000d059c0` | tail-call link into the `HAS_INTERESTED_TEAM` tab builder `f_7000d059d0` | C |
| `0x7000d059d0` | `HAS_INTERESTED_TEAM` build method: sets `VIEWED_POS_STR`, `TEAM_RANK_POS`, `PLYR_OFFR_STATUS` and... | C |
| `0x7000d05cc0` | slot 0 of the `UpdateTradingBlock` object: tail-calls `f_7000ccff84`, the shared base teardown | I |
| `0x7000d05cc4` | appends a " `- %s`" line to the trading block, bumping the `+0x2868` counter and writing `+0x28a8` | C |
| `0x7000d05d80` | case-insensitive compare of argument against string at `+0x896` | C |
| `0x7000d05ec8` | case-insensitive match of the key at `x1+0x896` (strcasecmp) before appending the trading-block "... | C |
| `0x7000d05fdc` | parses uint16 via `f_70008bb110` then calls option helpers `f_700079b2a8` | I |
| `0x7000d060a8` | reads uint16 via `f_70008bb110` and applies `f_700079c1cc` | I |
| `0x7000d06190` | returns whether `f_7001824b74`(`0x13`) equals 3 | I |
| `0x7000d061b4` | `UpdateTradingBlock` render method: opens with `f_7000df0e34`, emits rows and closes with `f_7000df0ed0` | C |
| `0x7000d063e0` | constructor: stores base vtable and memsets `0x141` bytes at `+0x28ac` | C |
| `0x7000d06428` | destructor: calls `f_7000d05cc0` then frees object | C |
| `0x7000d0644c` | vtable slot 6: refreshes the trading block via `f_7000d05cc4` then zeroes the `+0x29e9` counter | I |
| `0x7000d0647c` | vtable slot 7: calls the players_on_trade_block text builder `f_7000d064b0` then tail-calls f_70007... | C |
| `0x7000d064b0` | builds the trading-block text at `+0x29e9` by sprintf/strcat of `num_players`, `players_added` and... | C |
| `0x7000d06e00` | resets the trading-block UI: reads the `+0x2868` index, adds 1 and calls the `UTB_AllReset` helpers | C |
| `0x7000d06f44` | formats `%d`%s label after `AMATEUR_DRAFT` lookup | C |
| `0x7000d070cc` | compares count from `+0x3098` and returns GE flag | I |
| `0x7000d071ac` | gated on `+0x3098` pointer, calls `f_700076c650` then returns 0 | I |
| `0x7000d0726c` | atoi parameter then updates selection via `f_7000ab13a8` | C |
| `0x7000d07334` | atoi parameter then rebuilds list via `f_7000d07fd0` | C |
| `0x7000d073c8` | indexes `0x1308`-byte records at `+0x3098` by id `+0x28a8` | I |
| `0x7000d07458` | zeroes word at [`+0x590`] and indexes `0x1308`-byte record table | I |
| `0x7000d07534` | stores parsed uint16 into `+0x3084` and returns 2 | I |
| `0x7000d075bc` | steps the player card cursor at `+0x28a8` into the `0x1308`-byte array at `+0x3098` and calls the Playe... | C |
| `0x7000d07664` | passes byte at `+0x3088` to `f_7001824c18` with id `0x1b` | I |
| `0x7000d07688` | builds `%s` `%d` label from `+0x3098` record | C |
| `0x7000d07760` | `ViewTradingBlock` render method: opens with `f_7000df0e34` and formats the "`%s %s`" team and player... | C |
| `0x7000d07dec` | constructor: sets `+0x28a8`, mode byte `+0x308c`, clears `+0x30a0` | I |
| `0x7000d07e5c` | destructor: calls `f_7000d05cc0` then frees object | C |
| `0x7000d07e80` | virtual update checking `+0x3098` and `+0x30a0` then rebuilding via `f_7000d07fd0` | I |
| `0x7000d07fd0` | rebuilds `+0x3098` record list and sorts it | I |
| `0x7000d084c0` | clears `+0x3080` and reinitialises `0x28b0` buffer | C |
| `0x7000d08730` | virtual teardown: frees `+0x3098` buffer and zeroes `+0x3080` | C |
| `0x7000d08780` | formats and strcat-appends text into a buffer | C |
| `0x7000d08890` | entry point checking `+0x3098` then delegating to `f_7000d084c0` | I |
| `0x7000d089e8` | returns the name pointer at `+0x267` of the `UpdateTradingBlock` object | C |
| `0x7000d089f4` | fills a 3-qword label/value descriptor from `+0xe18` and the text at `+0x718+0x10` | I |
| `0x7000d08a18` | returns the name pointer at `+0xe8` of the `ViewTradingBlock` object | C |
| `0x7000d08a24` | fills a 3-qword descriptor from `+0xe20` and the text at `+0x718+0x10` for the `ViewTradingBlock` row | I |
| `0x7000d08a48` | vtable slot 1 of `0x70021cdfc0`: frees the object at `x0` with a tail call to free | C |
| `0x7000d08a4c` | container slot 2: size check at `+0x18` against `x3`, then a tail call to the growth helper `f_700089b3c0` | I |
| `0x7000d08ad8` | container slot 3 of `0x70021cdfc0`: null and size guards, then dispatch of the callback at `x1+0xc0` | I |
| `0x7000d08b28` | getter returning the `+0x18` size field for the `0x70021cdfc0` container | I |
| `0x7000d08b30` | constant getter returning 1 for the `0x70021cdfc0` container | I |
| `0x7000d08b38` | slot 1 of `0x70021ce000`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000d08b5c` | adjustor thunk: base + (`x9`>>1) then tail dispatch through the vtable entry `x4` | I |
| `0x7000d08b78` | vtable slot 1 of `0x70021ce028`: frees the object at `x0` by tail-calling free | C |
| `0x7000d08b7c` | container slot 2: size at `+0x18` versus `x3`, then the growth helper `f_700089b3c0` in tail position | I |
| `0x7000d08c08` | container slot 3: guards on `x1`, the size and `+0xc0`, then dispatches the stored callback | I |
| `0x7000d08c58` | getter returning the `+0x18` size field for the `0x70021ce028` container | I |
| `0x7000d08c60` | constant getter returning 1 for the `0x70021ce028` container | I |
| `0x7000d08c68` | slot 1 of `0x70021ce068`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000d08c8c` | adjustor thunk: adds `x9`>>1 to `x8` and tail-dispatches vtable`[x4]` | I |
| `0x7000d08ca8` | allocates array sized from count `+0x9a`, stores at `+0xa8` | I |
| `0x7000d08d24` | parses index with atoi then sets selection via `f_7000cf43ac` | C |
| `0x7000d08dc4` | parses index with atoi then refreshes via `f_7000d09880` | C |
| `0x7000d08e60` | tail-call link into the `NUM_TRANSACTIONS` build method at `f_7000d08e70` | C |
| `0x7000d08e70` | `NUM_TRANSACTIONS` build method: sets `DESCRIPTION`, `DATE` and `NUM_LINES` model fields, then tail... | C |
| `0x7000d08fa4` | `CompletedTransactions` render method: opens rows with `f_7000df0e34` and shows the `EMPTY` placeholder... | C |
| `0x7000d091b0` | lays out completed-transaction rows: clears the `+0xa4` count, walks the `+0xa8` list and formats the... | C |
| `0x7000d097ec` | constructor: sets mode byte `+0x98` to 0xf, clears `+0x9c` | I |
| `0x7000d09854` | slot 0 of the `CompletedTransactions` class: tail-calls the widget teardown `f_70007e10f0` | I |
| `0x7000d09858` | destructor: calls `f_7000d09854` then frees object | C |
| `0x7000d09880` | builds transaction list: clears `+0xa0`, calls `f_7001864fe4` chain | I |
| `0x7000d09adc` | vtable slot 6: refreshes with `f_70007df4cc` and allocates the `+0xa8` transaction list when it is null | I |
| `0x7000d09b24` | vtable slot 7: releases the `+0xa8` list with `f_70008b8530`, zeroes the pointer and tail-calls f_700... | I |
| `0x7000d09b5c` | returns the name pointer at `+0xd2` of the `CompletedTransactions` object | C |
| `0x7000d09b68` | fills a 3-qword label/value descriptor from `+0xe78` and the text at `+0x718+0x10` | I |
| `0x7000d09b8c` | vtable slot 1 of `0x70021ce140`: frees the object at `x0` with a tail call to free | C |
| `0x7000d09b90` | container slot 2: size check at `+0x18` against `x3`, then tail-calls `f_700089b3c0` | I |
| `0x7000d09c1c` | container slot 3: guards then indirect dispatch of the callback at `x1+0xc0` | I |
| `0x7000d09c6c` | getter returning the `+0x18` size field for the `0x70021ce140` container | I |
| `0x7000d09c74` | constant getter returning 1 for the `0x70021ce140` container | I |
| `0x7000d09c7c` | slot 1 of `0x70021ce180`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000d09ca0` | adjustor thunk: base + (`x9`>>1), then dispatch of the virtual at vtable`[x4]` | I |
| `0x7000d09cbc` | opens `PlayerCard` for object `0xd06` via `f_70004d76d0` | C |
| `0x7000d09cf0` | thin wrapper calling `f_7000c8681c` and returning 0 | I |
| `0x7000d09d08` | mode`-0x14` gate then calls `f_70006fb7cc` and `f_70007695f8` | I |
| `0x7000d09e34` | looks up object `0xd06` and returns `f_70006e0864` flag | I |
| `0x7000d09e60` | looks up `0xd06` twice and compares `f_700185c230` result | I |
| `0x7000d09ed8` | returns boolean from `f_70007695f8` | I |
| `0x7000d09ef0` | checks mode `0x13` equals 4 then looks up `+0x760` | I |
| `0x7000d09fc0` | forwards command `0x2d` to `f_70007aa010` on member `+0xc80` | I |
| `0x7000d09fe8` | maps the string at `x1+0x3a0` to the `COLLEGE` or `COMBINE` case with strcasecmp, then calls f_7000... | C |
| `0x7000d0a074` | checks `0xd06` object and mode flags, returns 2 | I |
| `0x7000d0a17c` | tests bytes in struct returned by `f_70008898c4` at `+0x7e90` | I |
| `0x7000d0a1dc` | tests the `PACKAGE_SHOW` flag via `f_7000aa56c0` and then queries the widget field at `+0x427` | C |
| `0x7000d0a228` | getter returning the byte at `+0xd30` of the object in `x8` | I |
| `0x7000d0a238` | getter returning the byte at `+0xd31` of the object in `x8` | I |
| `0x7000d0a248` | getter returning the byte at `+0xe5d` of the object in `x8` | I |
| `0x7000d0a258` | returns 3 when `f_70018260f0` holds, else 0 | I |
| `0x7000d0a370` | iterates container at `+0x16cf8` updating entries via `f_700041dae0` | I |
| `0x7000d0a540` | clears flag byte behind `+0xdd8` pointer, tails `f_7000d0a570` | I |
| `0x7000d0a560` | tail-call link into the `NUM_AVAILABLE_BOOST_ATTRIBUTES` build method at `f_7000d0a570` | C |
| `0x7000d0a570` | `NUM_AVAILABLE_BOOST_ATTRIBUTES` build method: writes double constants at `+0x64` and stores `x8` at +0... | C |
| `0x7000d0aa24` | saves inventory: logs `SaveUserInventory` `START` and walks `+0x16cf0` | C |
| `0x7000d0aa80` | builds the `missions_progress` save string, appending each completed `mission` id with snprintf a... | C |
| `0x7000d0ad20` | `RttSHomeMain` render method: walks the `PM_DATA` package list and formats `item` values with `",00%d"` | C |
| `0x7000d0b544` | checks `0xd06` object validity via `f_700183b3c0`, returns flag | I |
| `0x7000d0b614` | compares `f_700043e828`(0) with `f_700043e828`(1) plus one | I |
| `0x7000d0b660` | strncpy into vector at `+0x16cf8` indexed by byte argument | C |
| `0x7000d0b70c` | copies `x2` bytes into vector element at `+0x16cf8` | C |
| `0x7000d0b76c` | resets the `+0x16cec` section and tails `f_7000c86730` | I |
| `0x7000d0b7bc` | vtable slot 6: passes the `+0x16cec` member and id `0xd06` to `f_7000c86758` | I |
| `0x7000d0b83c` | vtable slot 7: calls `f_7000c867e4` on the `+0x16cf8` vector and resets its `+0x8` cursor to the `+0x0` head | I |
| `0x7000d0b868` | slot 0: installs the vtable from `+0xeb8` at `+0x0`, releases the `+0x16cf8` vector and tail-calls f_70... | I |
| `0x7000d0b8b0` | virtual destructor freeing vector at `+0x16cf8`, sets vtable | C |
| `0x7000d0b900` | returns the name pointer at `+0xd60` of the `RttSHomeMain` object | C |
| `0x7000d0b90c` | fills a 3-qword descriptor from `+0xec0` and the text at `+0x718+0x10` | I |
| `0x7000d0b930` | vtable slot 1 of `0x70021ce440`: frees the object at `x0` by tail-calling free | C |
| `0x7000d0b934` | container slot 2: size at `+0x18` versus `x3`, then tail-call growth helper `f_700089b3c0` | I |
| `0x7000d0b9c0` | container slot 3 of `0x70021ce440`: null and size guards, then dispatch of the callback at `x1+0xc0` | I |
| `0x7000d0ba10` | getter returning the `+0x18` size field for the `0x70021ce440` container | I |
| `0x7000d0ba18` | constant getter returning 1 for the `0x70021ce440` container | I |
| `0x7000d0ba20` | slot 1 of `0x70021ce480`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000d0ba44` | adjustor thunk: base + (`x9`>>1), then tail dispatch through vtable`[x4]` | I |
| `0x7000d0ba60` | vtable slot 1 of the basic_string-like container at `0x70021ce4a8`: frees `x0` via free | C |
| `0x7000d0ba64` | string container slot 2: size check at `+0x18`, then a strlen/memmove based insertion of `x1` | I |
| `0x7000d0bcac` | string container slot 3: same `+0x18` size check, then a strlen/memmove move of the stored text | I |
| `0x7000d0be0c` | getter returning the 64-bit size field at `+0x18` of the string container | I |
| `0x7000d0be14` | constant getter returning 2, the container's element kind | I |
| `0x7000d0be1c` | slot 1 of the `0x70021ce4e8` vtable: calls `f_7001541118` and returns | I |
| `0x7000d0be40` | adjustor thunk using the `+0x8`/`+0x18` pair: base + (`x9`>>1), then dispatch vtable`[x4]` | I |
| `0x7000d0be5c` | slot 3: allocates a `0x20`-byte node with `f_7001541064` and fills its vtable, `+0x8` and `+0x10` fields | I |
| `0x7000d0bea0` | slot 4: compares the `+0x8` ids and the `+0x10` pair of two nodes and returns 1 when they match | I |
| `0x7000d0bee0` | tail-call link into the `SPAN_START` build method at `f_7000d0bef0` | C |
| `0x7000d0bef0` | `SPAN_START` build method: wires the `SPAN_START`/`SPAN_END` and `STAT_NAME`/`STAT_VAL` model strin... | C |
| `0x7000d0bfec` | constructor: clears `+0x108` to `+0x158` block, calls `f_7000d0c2a0` | I |
| `0x7000d0c0a0` | `RetirementMain` render method: brackets the view with `f_7000df0e34` and emits its rows | C |
| `0x7000d0c23c` | constructor: sets vtable and zeroes `+0x98`, `+0xa8`, `+0x158` | I |
| `0x7000d0c2a0` | fills object from `0xd06` lookup at `+0x760` with strncpy | C |
| `0x7000d0c5a4` | destructor: calls `f_70007e10f0` then frees object | C |
| `0x7000d0c5c8` | returns the name pointer at `+0xbdc` of the `RetirementMain` object | C |
| `0x7000d0c5d4` | fills a 3-qword descriptor from `+0xf18` and the text at `+0x718+0x10` | I |
| `0x7000d0c5f8` | vtable slot 1 of `0x70021ce5a0`: frees the object at `x0` by tail-calling free | C |
| `0x7000d0c5fc` | container slot 2: size check at `+0x18` against `x3`, then the growth helper `f_700089b3c0` in tail pos... | I |
| `0x7000d0c688` | container slot 3: guards on `x1` and its `+0xc0` pointer, then dispatches that callback | I |
| `0x7000d0c6d8` | getter returning the `+0x18` size field for the `0x70021ce5a0` container | I |
| `0x7000d0c6e0` | constant getter returning 1 for the `0x70021ce5a0` container | I |
| `0x7000d0c6e8` | slot 1 of `0x70021ce5e0`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000d0c70c` | adjustor thunk: base + (`x9`>>1) and a tail dispatch through vtable`[x4]` | I |
| `0x7000d0c728` | sets flag byte at `+0x29e0` then calls `f_700076c9e0` | I |
| `0x7000d0c804` | increments uint16 at `+0x29e4` up to `0x1d`, refreshes | I |
| `0x7000d0c83c` | decrements uint16 at `+0x29e4` wrapping to `0x1d`, refreshes | I |
| `0x7000d0c878` | wrapper calling `f_7000d0cb2c` and returning 0 | I |
| `0x7000d0c890` | tail-call link into the `FIELD_TEXTURE_TAB` build method at `f_7000d0c8a0` | C |
| `0x7000d0c8a0` | `FIELD_TEXTURE_TAB` build method: sets the `+0xf50`/`+0xf60` model pointers and tail-calls `f_7000df0950` | C |
| `0x7000d0c928` | TeamSelect_Career render method: opens with `f_7000df0e34` and emits the home and away team slots | C |
| `0x7000d0caa4` | constructor: zeroes `+0x58b8` block and stores vtable | I |
| `0x7000d0cae0` | slot 0 of the TeamSelect_Career vtable: tail-calls the base teardown `f_7000c9b6d4` | I |
| `0x7000d0cae4` | destructor: calls `f_7000d0cae0` then frees object | C |
| `0x7000d0cb08` | vtable slot 6: calls `f_7000c9b6fc` then tail-calls `f_7000d0cb2c` | I |
| `0x7000d0cb2c` | looks up `0xd06` at `+0x760` and applies `f_70018385d0` | I |
| `0x7000d0cc88` | vtable slot 7: refreshes via `f_7000c7c4e0` and, when bit 31 of `x1` is set, tail-calls `f_70004381b0` | I |
| `0x7000d0ccd8` | returns the name pointer at `+0xfe6` of the `TeamSelect_Career` object | C |
| `0x7000d0cce4` | fills a 3-qword descriptor from `+0xf50` and the text at `+0x718+0x10` | I |
| `0x7000d0cd08` | vtable slot 1 of `0x70021ce6f0`: frees the object at `x0` by tail-calling free | C |
| `0x7000d0cd0c` | container slot 2: compares the size at `+0x18` with `x3` then tail-calls `f_700089b3c0` | I |
| `0x7000d0cd98` | container slot 3: null and size guards, then dispatch of the callback stored at `x1+0xc0` | I |
| `0x7000d0cde8` | getter returning the `+0x18` size field for the `0x70021ce6f0` container | I |
| `0x7000d0cdf0` | constant getter returning 1 for the `0x70021ce6f0` container | I |
| `0x7000d0cdf8` | slot 1 of `0x70021ce730`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000d0ce1c` | adjustor thunk with two trap sites: base + (`x9`>>1), then tail dispatch through vtable`[x4]` | I |
| `0x7000d0ce40` | 16-byte forwarder that tail-calls `f_7000d0ce50` with its arguments unchanged | I |
| `0x7000d0ce50` | middle link of the forwarder chain: tail-calls `f_7000d0ce60`, called only from `0x7000d0ce40` | I |
| `0x7000d0ce60` | tail-call link into the `NEGOT_OPTION_STR_TAB` build method at `f_7000d0ce70` | C |
| `0x7000d0ce70` | `NEGOT_OPTION_STR_TAB` build method: fills the `O_NUM`, `O_ORG` and `O_CONTRACT_LEN` fields, then t... | C |
| `0x7000d0d20c` | formats a value with snprintf and `std::to_string` | C |
| `0x7000d0d304` | clears `0x300` bytes at `+0x98` then calls `f_700043b308` | C |
| `0x7000d0d368` | parses two uint16 parameters via `f_70008bb4d0` and `f_70008bb110` | I |
| `0x7000d0d3e8` | zeroes the int behind the `+0xf88` pointer | I |
| `0x7000d0d3fc` | stores 1 or 2 based on `f_70007695f8` into `+0xf88` target | I |
| `0x7000d0d42c` | returns value at `+0xf88` target clamped to 2 | I |
| `0x7000d0d44c` | atoi parameter, returns 1 unless value equals 1 | C |
| `0x7000d0d49c` | handles argument cases 1 and 3 through `f_7000439678` | I |
| `0x7000d0d5c8` | `ContractOffers` render method: opens with `f_7000df0e34` and lists the contract offer rows | C |
| `0x7000d0d808` | constructor: sets vtable from `+0xf98` and memsets `0x300` | C |
| `0x7000d0d844` | updates `+0xf78` state field then calls `f_700043a5e8` chain | I |
| `0x7000d0de30` | builds the contract-offer rows: formats the "`%d-%d`" record from the offer table at `+0xf80` | C |
| `0x7000d0e438` | converts `+0x1c8` value into `%d`.%d string via `f_7000d0edec` | C |
| `0x7000d0e4b0` | checks mode `0x13` equals 4 then formats `%d`.%d string | C |
| `0x7000d0e55c` | divides `+0x1c8` by `+0x1cc` and formats `%d`.%d | I |
| `0x7000d0e5f0` | divides `+0x1c8` by `+0x1cc` when above 2, formats | I |
| `0x7000d0e674` | returns `+0x1d0` clamped to 3 when `+0x1cc` >= 2 | I |
| `0x7000d0e6b4` | returns `+0x1d0` minus one clamped, gated on `+0x1cc` | I |
| `0x7000d0e6f8` | sets `+0xf88` target to 2 when `f_700040f21c` holds | I |
| `0x7000d0e72c` | tests whether `+0x1c8` and `+0x1cc` differ from `+0x1d4` and `+0x1d8` | I |
| `0x7000d0e768` | returns boolean from `f_70018199e4` | I |
| `0x7000d0e780` | passes `+0x1d4` and the `+0xf80` value to `f_7000439430` | I |
| `0x7000d0e7ac` | getter returning the 32-bit value at `+0xb50` of the object in `x8` | I |
| `0x7000d0e7bc` | virtual init: sets up via `f_7000df0e34` and tests mode flags | I |
| `0x7000d0ecd4` | constructor: clears `+0x1b8`, initialises and formats a string | C |
| `0x7000d0ed6c` | runs the `ContractSigning_ShowSigExit` action: reads the offer id at `+0xf80` and calls `f_700043943`... | C |
| `0x7000d0edec` | formats the contract record text: ints at `+0x1c8` and `+0x1cc` turned into text and snprintf'ed as "... | C |
| `0x7000d0ef24` | destructor: calls `f_70007e10f0` then frees object | C |
| `0x7000d0ef48` | returns the name pointer at `+0xb63` of the `ContractOffers` object | C |
| `0x7000d0ef54` | fills a 3-qword descriptor from `+0xfc0` and the text at `+0x718+0x10` | I |
| `0x7000d0ef78` | slot 0 of the `ContractSigning` vtable: tail-calls the widget teardown `f_70007e10f0` | I |
| `0x7000d0ef7c` | destructor: calls `f_70007e10f0` then frees object | C |
| `0x7000d0efa0` | returns the name pointer at `+0x20d` of the `ContractSigning` object | C |
| `0x7000d0efac` | fills a 3-qword descriptor from `+0xfc8` and the text at `+0x718+0x10` | I |
| `0x7000d0efd0` | vtable slot 1 of `0x70021cea08`: frees the object at `x0` by tail-calling free | C |
| `0x7000d0efd4` | container slot 2: size check at `+0x18` against `x3` then tail-calls `f_700089b3c0` | I |
| `0x7000d0f060` | container slot 3: guards on `x1` and `+0xc0`, then indirect dispatch of that callback | I |
| `0x7000d0f0b0` | getter returning the `+0x18` size field for the `0x70021cea08` container | I |
| `0x7000d0f0b8` | constant getter returning 1 for the `0x70021cea08` container | I |
| `0x7000d0f0c0` | slot 1 of `0x70021cea48`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000d0f0e4` | adjustor thunk: base + (`x9`>>1) then tail dispatch of vtable`[x4]` | I |
| `0x7000d0f100` | vtable slot 1 of `0x70021cea70`: frees the object at `x0` with a tail call to free | C |
| `0x7000d0f104` | container slot 2: compares `+0x18` with `x3`, then the growth helper `f_700089b3c0` in tail position | I |
| `0x7000d0f190` | container slot 3: null check plus callback dispatch at `x1+0xc0` | I |
| `0x7000d0f1e0` | getter returning the `+0x18` size field for the `0x70021cea70` container | I |
| `0x7000d0f1e8` | constant getter returning 1 for the `0x70021cea70` container | I |
| `0x7000d0f1f0` | slot 1 of `0x70021ceab0`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000d0f214` | adjustor thunk: base + (`x9`>>1), then a tail dispatch through vtable`[x4]` | I |
| `0x7000d0f230` | vtable slot 1 of `0x70021cead8`: frees the object at `x0` by tail-calling free | C |
| `0x7000d0f234` | adjustor thunk of the `0x70021cead8` vtable: base + (`x9`>>1) then dispatch vtable`[x4]` | I |
| `0x7000d0f250` | large list builder allocating entries with operator new | C |
| `0x7000d11b60` | 16-byte forwarder from the `0x7000d0f250` caller into `f_7000d11b70` | I |
| `0x7000d11b70` | tail-call link into the `CS_STAT_HEADER` build method at `f_7000d11b80` | C |
| `0x7000d11b80` | `CS_STAT_HEADER` build method: writes the `YEAR_STR`/`LEAGUE_STR`/`STAT` header columns into the +0... | C |
| `0x7000d11e54` | initialises via `f_7000df0e34` and calls `f_700183dbe0` when arg present | I |
| `0x7000d11fd0` | tests packed bits at `+0x26` against `0x1d` | I |
| `0x7000d12140` | parses and validates a key with strcmp and `f_70008bb200` | C |
| `0x7000d12818` | wrapper calling `f_70004902c4` and returning 0 | I |
| `0x7000d12830` | wrapper calling `f_7000490540` and returning 0 | I |
| `0x7000d12848` | toggles byte at `+0xb48` and refreshes via `f_7000d13b60` | I |
| `0x7000d1286c` | toggles byte at [`+0x318`]`+0x30` then calls `f_7000d13530` | I |
| `0x7000d128a0` | returns boolean from `f_700040f390` | I |
| `0x7000d128b8` | constructor: allocates `0xa6a`-byte buffer and stores at `+0xb4c` | C |
| `0x7000d12950` | destructor-like teardown freeing member and calling `f_70007e10f0` | C |
| `0x7000d129d0` | destroying destructor: calls `f_7000d12950` then frees | C |
| `0x7000d129f4` | sets byte at `+0xb48` from `f_700043b308` and refreshes | I |
| `0x7000d12bb8` | `LockerRoom` render method: opens with `f_7000df0e34` and emits the locker room rows via `f_7000d11e54`... | C |
| `0x7000d134a8` | vtable slot 6: queries id `0xd06`, stores the returned bit at `+0xb48` and tail-calls `f_7000d13b60` | I |
| `0x7000d13530` | refresh from `0xd06` lookup at `+0x760`, calls `f_700074554c` | I |
| `0x7000d13b60` | rebuilds string list from `+0x9a8` using strncpy and `EMPTY` | C |
| `0x7000d14358` | vtable slot 7 of the `LockerRoom` object: tail-calls `f_70007df4d0` | I |
| `0x7000d1435c` | returns the name pointer at `+0xeb6` of the `LockerRoom` object | C |
| `0x7000d14368` | fills a 3-qword descriptor from `+0x30` and the text at `+0x718+0x10` | I |
| `0x7000d1438c` | libstdc++ `vector` length_error path for the container at `+0x4c0`, then tail-calls `f_7000d143a0` | C |
| `0x7000d143a0` | the same `vector` length_error path at `+0x4c0`, ending in operator delete via `f_7000d143b4` | C |
| `0x7000d143b4` | vtable slot 1 of the vector class: the operator delete tail that frees `x0` | C |
| `0x7000d143b8` | container slot 2: size check at `+0x18` against `x3`, then tail-call to `f_700089b3c0` | I |
| `0x7000d14444` | container slot 3: guards on `x1` and `+0xc0`, then indirect dispatch of the callback | I |
| `0x7000d14494` | getter returning the `+0x18` size field for the `0x70021cec10` container | I |
| `0x7000d1449c` | constant getter returning 1 for the `0x70021cec10` container | I |
| `0x7000d144a4` | slot 1 of `0x70021cec50`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000d144c8` | adjustor thunk: base + (`x9`>>1) then tail dispatch through vtable`[x4]` | I |
| `0x7000d144e4` | creates helper object for `+0x610` slot via operator new | C |
| `0x7000d1455c` | releases helper at `+0x610` through virtual slot 1 | I |
| `0x7000d14594` | constructor setting vtable via `f_70004ef294` (Help) | C |
| `0x7000d145c4` | slot 0 of the team-select controller vtable: tail-calls the base teardown `f_70004ef4f0` | I |
| `0x7000d145c8` | destructor: calls `f_7000d145c4` then frees object | C |
| `0x7000d145f0` | `TEAMSELECT_CONTROLLER_NSW` action: resolves the `GAMEMODESMAIN`/`AROUNDTHELEAGUEMAIN` names and bu... | C |
| `0x7000d1529c` | constructor: inits member at `+0x2ce0` and clears `+0x4a08` | I |
| `0x7000d1530c` | teardown releasing member at `+0x44b0` and storing -1.0f | I |
| `0x7000d15424` | vtable slot 1 of the audio object: runs the `f_7000d1530c` teardown then tail-calls `f_70003d3d70` | I |
| `0x7000d15448` | releases the `SimCrowdSound` object at `+0x258`, clears the pointer and rebuilds it via `f_7000d1529c` | C |
| `0x7000d154a8` | vtable slot 2: zeroes the `+0x2cd1` marker state and the `+0x4a00` word, then tail-calls `f_70005e6830`... | I |
| `0x7000d155fc` | loads the stadium audio banks: `STADIUMSFX`.MRK/.TBL/.SKX and `YELLS`.TBL through the audio marke... | C |
| `0x7000d157c8` | forwards the `MLBAudio` object at `+0xfc0` to `f_70003e97f4` after storing `x8` at `+0x8` of `x2` | C |
| `0x7000d157dc` | tests the `+0x64` and `+0x4a00` flags and tail-calls the `SCREAM` helper `f_7001aa2720` with 0.0f or -1.0f | C |
| `0x7000d1581c` | stores float at `+0x8` based on `+0x64` and `+0x4a00` flags | I |
| `0x7000d15870` | walks `0x70`-stride records and calls `f_70003d83f8` when `+0x2cd1` set | I |
| `0x7000d159d8` | handles codes `0xb1` and `0xb2` for manual fade | C |
| `0x7000d15abc` | handles request type 2 at `+0x4`, logs manual fade | C |
| `0x7000d15b40` | handles type 6 at `+0x0`: issues manual stop | C |
| `0x7000d15bc4` | handles event `0x10e` and logs fade transition | C |
| `0x7000d15d40` | `YellsFirstIDs` action: loads id `0x1c` and the `+0x68` argument into the `+0x2cd1` marker table | C |
| `0x7000d16054` | empty function, 5 lines: prologue and return only (4-byte body, no callers) | I |
| `0x7000d16058` | loads the crowd-reaction audio marker set ("`REACT`") through the audio marker pool | C |
| `0x7000d16160` | vtable slot 5 of the post-game audio class: checks byte `+0x2cd1` then refreshes the "`YellsFirstIDs`... | C |
| `0x7000d16250` | vtable slot 27: builds the float constant `0x446f0000` plus `0x65` and tails the post-game audio help... | I |
| `0x7000d163ac` | vtable slot 28: same post-game audio hand-off as slot 27 but with constants `0x51eb0000` and `0x64` | I |
| `0x7000d164f8` | allocates `0x790`-byte object and stores it at `+0x618` | C |
| `0x7000d1652c` | frees the object at `+0x618` after calling `f_7000d168a8` | C |
| `0x7000d16568` | returns the first pointer of the block at base`+0x618`; 79 callers read a shared singleton this way | I |
| `0x7000d16578` | constructor: calls `f_7000d16640` then registers sounds `0x89` and `0x224` | I |
| `0x7000d16640` | constructor: zeroes `0x780` bytes and clears `+0x780` and `+0x784` | C |
| `0x7000d168a8` | unregisters sound handles `0x89`, `0x224` and `0x157` | I |
| `0x7000d16944` | dispatches on event code ranges to `f_7000d169b8` or `f_7000d16fd0` | I |
| `0x7000d169b8` | records event into `0x3c0`-stride table field `+0x3b8` | I |
| `0x7000d16fd0` | lookup in `0x3c0`-stride table, calls `f_700181cbdc` | I |
| `0x7000d1743c` | finds table entry by id, matching `+0x8` and `+0x3a8` | I |
| `0x7000d17a54` | reads field `+0x3ac` from `0x3c0`-stride table entry | I |
| `0x7000d18070` | returns pointer field from `0x3c0`-stride entry matched by id | I |
| `0x7000d185a0` | resolves id via `f_7000d18070` then reads `+0xb8` | I |
| `0x7000d1868c` | iterates list at `+0xb8` calling `f_7000d18070` | I |
| `0x7000d18774` | updates `0x3c0`-stride entry via `f_700020623c` and `f_70005e6b40` | I |
| `0x7000d18cac` | large `0x3c0`-table update matching ids at `+0x8` and `+0x3a8` | I |
| `0x7000d19424` | checks byte `+0x27` then calls `f_7000d17a54` | I |
| `0x7000d194a0` | dispatches event to `f_7000d18cac` and `f_7000d1743c` | I |
| `0x7000d195a0` | forwards to `f_7000d18cac` for entry `x2` in `0x3c0` table | I |
| `0x7000d19630` | scans `0x3c0`-stride table for id at `+0x130` | I |
| `0x7000d19674` | tests whether table entry `x1` matches id `x2` | I |
| `0x7000d199c0` | scans `0x3c0`-stride table and returns a compare result | I |
| `0x7000d19a4c` | scans `0x3c0`-stride table and returns field `+0xc` | I |
| `0x7000d19ea0` | stores `x2` into `+0x3cc` of matching `0x3c0`-stride entry | I |
| `0x7000d19f20` | scans `0x3c0`-stride table, returns 1 or 2 on match | I |
| `0x7000d19fd0` | sets state 2 at `+0x0` of `0x3c0`-stride entry | I |
| `0x7000d1a0e0` | initialises `0x3c0` table entries writing `+0x3cc` | I |
| `0x7000d1a2cc` | counts how many fields of `0x3c0` entry equal 2 | I |
| `0x7000d1a440` | lookup in `0x3c0`-stride table returning field `+0x18` | I |
| `0x7000d1ab50` | sets flag byte `+0x784` then calls `f_70005e8834` | I |
| `0x7000d1abd4` | initialises transform-like struct: 1.0f pair at `+0x3c` | I |
| `0x7000d1aca0` | empty function, 5 lines: prologue and return only | I |
| `0x7000d1aca4` | increments int at `+0x0` up to `0x32` | I |
| `0x7000d1acb8` | decrements int at `+0x0`, wrapping to `0x33` | I |
| `0x7000d1acd0` | increments int at `+0x4` up to cap | I |
| `0x7000d1ace4` | decrements int at `+0x4`, wrapping at 2 | I |
| `0x7000d1acfc` | builds a custom-camera file name "`CustomCams_%d.cam`" into a `0x100`-byte stack path and loads it | C |
| `0x7000d1aebc` | longer custom-camera loader: fills the `0x100`-byte path from "`CustomCams_%d.cam`" and opens the c... | C |
| `0x7000d1b138` | indexes the 64-byte table at `+0xc58`, reads its `+0x8` int and formats the "`Custom %d`" camera label | C |
| `0x7000d1b23c` | switches on a camera-preset index and copies the matching "`Pitcher Center`"/"`Pitcher Wide`"/"... | C |
| `0x7000d1b4e0` | vtable slot 554: walks to the `+0x620` member, calls `f_7000d1abd4` and forwards with its `+0x1d8` field | I |
| `0x7000d1b51c` | allocates sub-object with operator new, zeroes `+0xc4` and `+0xcc` | C |
| `0x7000d1b870` | returns whether byte `+0x1169` of the object returned by `f_70008e0510` is non-zero; 42 callers | I |
| `0x7000d1b8d8` | destructor: frees members at `+0x78` and `+0x28` | C |
| `0x7000d1bb04` | destroying destructor: calls `f_7000d1b8d8` then frees | C |
| `0x7000d1bb28` | virtual reset: resets `f_7001671588` handle and zeroes counters | C |
| `0x7000d1bddc` | forwards member `+0x88` to `f_70002353bc` if non-null | I |
| `0x7000d1bdec` | vtable slot 48: emits `0x41`/3 and `0x98`/0 through `f_70005e6830`, then stores the `+0x218` pointer at +... | I |
| `0x7000d1bf44` | compares event range then logs working ring | C |
| `0x7000d1c1d4` | reads `+0x728` object field `+0xa8` sign and `+0x998` value | I |
| `0x7000d1c224` | forwards to `f_70003c23f0` with member `+0x98` if set | I |
| `0x7000d1c254` | branches on `f_70000a8ef0` and `f_7001824f30` to two tails | I |
| `0x7000d1c2a8` | 5-line thunk: tail-calls `f_70000ab210` | I |
| `0x7000d1c2ac` | 5-line thunk: tail-calls `f_70000a99e0` | I |
| `0x7000d1c2b0` | releases sound handles `0x41` and `0x98`, zeroes `+0xd0` block | I |
| `0x7000d1c3ac` | virtual update: resets pitch state and logs no pitches thrown | C |
| `0x7000d1c460` | vtable slot 5: when `f_70000a7f40` is true it requests resource 0xb via `f_7001824b74` and runs a 397... | I |
| `0x7000d1c9e0` | vtable slot 6: queries resource `0x13` with `f_7001824b74` and branches on whether the low byte equals 4 | I |
| `0x7000d1cc04` | returns whether `f_7001824f30` on member `+0x350` indicates invalid | I |
| `0x7000d1cc50` | updates `+0xa8` value and refreshes via `f_700181c83c` | I |
| `0x7000d1ccfc` | invokes `f_7000203bb0` on entry `+0x18` of list at `+0x128` | I |
| `0x7000d1cd78` | picks member from `+0x728` table by byte `+0x124` | I |
| `0x7000d1cd98` | picks index 0 or 1 from byte `+0x124` of the `+0x20` object and returns one of the two pointers at +0... | I |
| `0x7000d1cdc0` | sets state bytes `+0xbc` and `+0xcc` then starts pitch via `f_7001688770` | I |
| `0x7000d1d190` | clears byte `+0xbd` and resets via `f_7001671720`(0) | I |
| `0x7000d1d1ac` | reads object at `+0x428` and toggles `f_70016617c0` twice | I |
| `0x7000d1d314` | sets 0.5 float parameter and calls `f_70005e6b40` with code `0x75` | I |
| `0x7000d1d3bc` | loads global object at `+0xfd0`, calls `f_7000219fb0`, tails `f_7000183cf4` | I |
| `0x7000d1d484` | stores flag byte `+0xbc`, calls `f_7000d1d610` and `f_7000d1d1ac`, tails `f_70003aaed8` | I |
| `0x7000d1d610` | memsets `0x11c` bytes at `+0xa90` to `0xff`, clears `+0x94`/`+0xb8` | C |
| `0x7000d1d8bc` | selects `+0x128` array slot by byte `+0x124`, tails `f_700015540c` | I |
| `0x7000d1d980` | releases child objects at `+0x18` and `+0x20`, tails `f_70001559e8` | I |
| `0x7000d1db34` | 437-op body reading the `+0x128` array, tails `f_70001559e8` | I |
| `0x7000d1e244` | bounds-checks index `0x20`, returns element `+0x18` or `+0x48` | I |
| `0x7000d1e2bc` | vtable slot 7 update; tests `f_70000a7430` then calls `f_7001824b74` | I |
| `0x7000d1e4a0` | vtable slot 8: dispatches virtual `+0x148` on the `+0x688` object, then runs the update through f_700... | I |
| `0x7000d1e798` | returns 1 when global `+0x728` object byte `+0x124` is zero | I |
| `0x7000d1e7b8` | returns byte `+0x124` of the global `+0x728` object | I |
| `0x7000d1e7d0` | clamps index under 3, returns `+0x128` element field `+0x18` | I |
| `0x7000d1e89c` | clamps index under 3, indexes `+0x128`, returns element `+0x18` | I |
| `0x7000d1e970` | returns byte `+0x125` of the `+0x128` slot chosen by `+0x124` | I |
| `0x7000d1e99c` | returns byte `+0x125` of the indexed `+0x728` array entry | I |
| `0x7000d1e9c0` | validates `+0x258` index against `0x20`, returns array element `+0x48` | I |
| `0x7000d1ea3c` | tests index+1 and the `0x20` bound, returns element `+0x10` | I |
| `0x7000d1eaf4` | null-checks object, bounds `+0x258`/`+0x25c` indices, returns `+0x10` | I |
| `0x7000d1ebb0` | bounds-checks index then tails `f_70003488e0` | I |
| `0x7000d1ec74` | bounds-checks index and returns the entry field `+0x148` | I |
| `0x7000d1ed3c` | selects `+0x728` slot by byte `+0x124`, tails `f_7000206034` | I |
| `0x7000d1ed64` | reads `+0x18` handle, returns field `+0x10` at index `x1-0x25` | I |
| `0x7000d1ed98` | indexes the `+0x48` table with (`x1-0x21`) and returns the entry's `+0x10` pointer; 15 callers | I |
| `0x7000d1edac` | indexes the `+0x28` table with (`x1-0x25`) and returns the entry's `+0x10` pointer; 43 callers | I |
| `0x7000d1edc0` | returns 1 when `f_70000a7870` true, else tails `f_7000280404` | I |
| `0x7000d1ee18` | returns 1 when `f_70000a77f0` true, else tails `f_7000206468` | I |
| `0x7000d1ee5c` | clears byte `+0xb8` and the `+0x428` child byte `+0x22` | I |
| `0x7000d1ee78` | tests `+0xba` flag and six mode predicates, compares byte 0xc | I |
| `0x7000d1eef4` | game-state update: reads `+0xb70` child byte `+0x5b`, calls six handlers | I |
| `0x7000d1f30c` | state dispatch: when byte `+0x5b` of the `+0xb70` object is set it sends event id 0x2 through 13 virt... | I |
| `0x7000d1f504` | tests five mode predicates then dispatches vtable slot `+0x38` | I |
| `0x7000d1f5a4` | vtable slot 46: loads `+0xd50`, memsets, tails `f_7000394680` | I |
| `0x7000d1f624` | wraps `f_7000d1f640` and returns its `+0x10` field | I |
| `0x7000d1f640` | resolves an entry from `+0xa8`/`+0xac`/`+0xb0` fields | I |
| `0x7000d1f75c` | returns the `+0x10` field plus `0x158`, tails `f_70017a0b4c` | I |
| `0x7000d1f784` | fetches the `+0xda8` object, creates it with `f_70018263f8` when null, then tails `f_70017a0b4c` with (... | I |
| `0x7000d1f7f4` | returns `+0x998` member of the `+0x128` entry unless flag set | I |
| `0x7000d1f840` | tests singleton `f_70008e0510` byte `+0x1169`, reads `+0xfd0` | I |
| `0x7000d1f898` | tests singleton byte `+0x1169` then reads global `+0xfd0` | I |
| `0x7000d1f8e8` | tests singleton byte `+0x1169`, forwards to `f_7000a17740` | I |
| `0x7000d1f938` | guards the `+0x1169` flag then calls `f_7000a166f0` (reward_item_id) | C |
| `0x7000d1f998` | returns 1 when the global `+0x70` pointer is non-null | I |
| `0x7000d1f9b0` | forwards the `+0x70` pointer and a bool to `f_70009faac0` | I |
| `0x7000d1f9cc` | returns byte `+0x6c` minus byte `+0x69` of the `+0x70` object | I |
| `0x7000d1f9f4` | returns byte `+0x69` of the `+0x70` object | I |
| `0x7000d1fa14` | returns the dword `+0x6c` of the `+0x70` object | I |
| `0x7000d1fa34` | returns dword `+0x70` minus byte `+0x68` of the `+0x70` object | I |
| `0x7000d1fa5c` | forwards the `+0x70` object `+0x60` to `f_70009ffc70` | I |
| `0x7000d1fa7c` | forwards the `+0x70` object `+0x60` to `f_70009ffdf0` | I |
| `0x7000d1fa98` | calls `f_70009ff5d0` then `f_70009ff5e8` on the `+0x60` sub-object | I |
| `0x7000d1fadc` | calls `f_70009ff600` on `+0x60` and returns 2 when absent | I |
| `0x7000d1fb0c` | null-guards `x1` and the object, tails `f_70009ff540` | I |
| `0x7000d1fb2c` | forwards the `+0x60` sub-object to `f_70009ff630`, returns 0 if absent | I |
| `0x7000d1fb4c` | builds a 3-byte stack arg and calls `f_70009ffea0` on `+0x60` | I |
| `0x7000d1fb8c` | forwards the `+0x60` sub-object to `f_70009ffcf0` | I |
| `0x7000d1fbac` | resolves the node via `f_7000d1f640`, returns bool from `f_7000302848` | I |
| `0x7000d1fcd0` | resolves the node then reads `f_70001b0418` field `+0x124` | I |
| `0x7000d1fd84` | returns 1 when the node field `+0x170` equals 0xc | I |
| `0x7000d1fdb8` | returns 1 when the node field `+0x170` equals `0x14` | I |
| `0x7000d1fdec` | returns 1 when the node field `+0x170` equals `0x10` | I |
| `0x7000d1fe20` | tests node field `+0x170` masked with `0xfffffffb` equals `0x10` | I |
| `0x7000d1fe5c` | compares field `+0xac` with the `+0x728` byte `+0x124`, returns match | I |
| `0x7000d1fea0` | resolves the current `+0x728` slot, calls `f_700076e640` then `f_70017651d0` | I |
| `0x7000d1ff90` | resolves `+0x728` slot and calls `f_700076e3b0`/`f_700076e640`/`f_70017651d0` | I |
| `0x7000d20080` | selects the slot by `+0x124` then calls `f_7001822a34`/`f_7001822ab8` | I |
| `0x7000d20180` | empty body; no operations recovered | H |
| `0x7000d20190` | indexes `0xba8`-byte records at `+0xc88`, reads word `+0x30` | I |
| `0x7000d20238` | sets byte `+0xbd` and calls `f_7001671720`(1) and `f_7000d1d1ac` | I |
| `0x7000d2025c` | vtable slot 12: 5-line tail-call to `f_70000aa530` | I |
| `0x7000d20260` | tests `f_70000a7f40` mode, applies values via `f_7000a59174` | I |
| `0x7000d2042c` | returns 1 when the `f_7000d81dd8` result dword `+0x40` is set | I |
| `0x7000d2044c` | constant vtable slot 17: returns 1 | I |
| `0x7000d20454` | constant vtable slot 18: returns 1 | I |
| `0x7000d2045c` | calls `f_7000d16568` then `f_7000d18070` on the saved args | I |
| `0x7000d20494` | dispatches virtual `+0x138` on the `+0xb70` object, then `+0x90` | I |
| `0x7000d20518` | dispatches virtual `+0x138` on the `+0xb70` manager, tails `f_7000280404` | I |
| `0x7000d2058c` | vtable slot 30: asks virtual `+0x100` on the `+0xb70` object, then tests `f_70000a7870` and tails f_700... | I |
| `0x7000d2060c` | vtable slot 31: the same `+0x100` virtual query and `f_70000a7870`/`f_7000280404` hand-off as slot 30 | I |
| `0x7000d2068c` | reads the `+0x6d0` object at offset `0xa5ec`, calls `f_7000239204` | I |
| `0x7000d20788` | tests the `+0xb70` object dword `+0x48` then calls `f_7000238ef4` | I |
| `0x7000d20814` | vtable slot 33: calls virtual `+0xf8` with arg 1 on the `+0x688` object, then `f_70000b5f90`; returns a... | I |
| `0x7000d2089c` | vtable slot 34: the same `+0xf8` virtual query as slot 33 but followed by `f_70000b5fe8` | I |
| `0x7000d20924` | vtable slot 35: shortest of the `+0xf8` group (31 lines): virtual `+0xf8` with arg 1, returns the low... | I |
| `0x7000d20988` | vtable slot 36: the `+0xf8` virtual query with arg 1 followed by `f_70000b6040` | I |
| `0x7000d20a10` | compares the `+0xcc` index then calls `f_70001b0bec` and presentation helpers | I |
| `0x7000d20bd0` | clamps the index under 4 then calls `f_70018688e4`/`f_70013402e0` | I |
| `0x7000d20c64` | clamps the index under 4, forwards to `f_70018688e4` then `f_70013402e0` | I |
| `0x7000d20cdc` | indexes `0x790`-byte records, ORs fields `+0x14`/`+0xf34`/`+0x16c4` | I |
| `0x7000d20d2c` | indexes `0x790`-byte records, ORs fields `+0xc`/`+0xf2c`/`+0x16bc` | I |
| `0x7000d20d7c` | tests bits of `+0x14`/`+0x7a4`/`+0x16c4`, returns 3 or -1 | I |
| `0x7000d20dd8` | selects slot 0 or 1 by byte `+0x124`, returns dword `+0x12c` | I |
| `0x7000d20e18` | forwards the `+0x970` object to `f_7000d55c14` | I |
| `0x7000d20e28` | forwards the `+0x970` object to `f_7000d55ae4` | I |
| `0x7000d20e38` | loads the `+0xa08` object and calls `f_7000d55688` with false | I |
| `0x7000d20e4c` | tests `f_7000d55b00` on `+0xa08` then resolves `f_7000d1f640` | I |
| `0x7000d20ec0` | dispatches virtual `+0x30` then `+0xd8` on the `+0x1e8` object | I |
| `0x7000d20f28` | constant vtable slot 9: returns 1 | I |
| `0x7000d20f30` | constant vtable slot 10: returns 1 | I |
| `0x7000d20f38` | constant vtable slot 11: returns 0 | I |
| `0x7000d20f40` | constant vtable slot 13: returns 1 | I |
| `0x7000d20f48` | constant vtable slot 14: returns 0 | I |
| `0x7000d20f50` | constant vtable slot 15: returns 1 | I |
| `0x7000d20f58` | vtable slot 16 thunk: forwards to the method at vtable offset `+0x78` of the object | I |
| `0x7000d20f64` | empty vtable slot 19: prologue and return only, 4-byte body | I |
| `0x7000d20f68` | constant vtable slot 20: returns 1 | I |
| `0x7000d20f70` | constant vtable slot 21: returns 1 | I |
| `0x7000d20f78` | constant vtable slot 22: returns 1 | I |
| `0x7000d20f80` | constant vtable slot 23: returns 1 | I |
| `0x7000d20f88` | constant vtable slot 24: returns 1 | I |
| `0x7000d20f90` | constant vtable slot 25: returns 0 | I |
| `0x7000d20f98` | constant vtable slot 26: returns 1 | I |
| `0x7000d20fa0` | constant vtable slot 27: returns 0 | I |
| `0x7000d20fa8` | constant vtable slot 28: returns 1 | I |
| `0x7000d20fb0` | constant vtable slot 29: returns 0 | I |
| `0x7000d20fb8` | constant vtable slot 32: returns 1 | I |
| `0x7000d20fc0` | constant vtable slot 37: returns 1 | I |
| `0x7000d20fc8` | constant vtable slot 38: returns 0 | I |
| `0x7000d20fd0` | constant vtable slot 39: returns 1 | I |
| `0x7000d20fd8` | constant vtable slot 40: returns 1 | I |
| `0x7000d20fe0` | constant vtable slot 41: returns 0 | I |
| `0x7000d20fe8` | constant vtable slot 42: returns 0 | I |
| `0x7000d20ff0` | constant vtable slot 43: returns 1 | I |
| `0x7000d20ff8` | vtable slot 44 thunk: forwards to the method at vtable offset `+0x158` of the object | I |
| `0x7000d21004` | constant vtable slot 45: returns 1 | I |
| `0x7000d2100c` | constant vtable slot 47: returns 1 | I |
| `0x7000d21014` | constructs descriptor: vtable from `+0x238`, zeroes `+0x18`..`+0x34` | I |
| `0x7000d21048` | resets descriptor bytes `+0x18`/`+0x19` and dwords `+0x30`/`+0x34` | I |
| `0x7000d21090` | sets vtable from `+0xf80` and releases `+0x28` via `f_70015410b4` | I |
| `0x7000d210e0` | unreachable trap stub, 1 `rt_udf` site: 5-line body with no operations | I |
| `0x7000d210e4` | getter returning the 32-bit field at `+0x8`; 15 callers | I |
| `0x7000d210ec` | getter returning the 32-bit field at `+0xc`; 9 callers | I |
| `0x7000d210f4` | getter returning the 32-bit field at `+0x10`; 6 callers | I |
| `0x7000d210fc` | loads the pointer at `+0x48` and stores `x1` at its `+0x30` | I |
| `0x7000d21104` | getter returning the 32-bit field at `+0x30`; 9 callers | I |
| `0x7000d2110c` | setter storing `x1` into the `+0x30` field; called by the quantity writer | I |
| `0x7000d21114` | writes an `item`'s JSON fields: `type_id` from `+0x8`, `rarity_id` from `+0xc`, then `name`,... | C |
| `0x7000d211d8` | reader counterpart: parses `type_id`, `rarity_id`, `name` and `is_new` into `+0x8` of two output ob... | C |
| `0x7000d21328` | builds descriptor from the `+0x240` table, clears `+0x38`/`+0x50`/`+0x68` | I |
| `0x7000d21430` | deserialises one item template: `description`, `texture_name`, `gender_restriction`, `slot_count`... | C |
| `0x7000d21b98` | virtual ctor: vtable from `+0x240`, calls `f_7000d21090`/`f_7001541118` | I |
| `0x7000d21c54` | virtual constructor slot 1 for the item-template vtable: runs `f_7000d21b98`, stores `x19` at `+0x18`,... | I |
| `0x7000d21c80` | bounds-checks byte index at most `0x1d`, returns dword `+0x80` | I |
| `0x7000d21ce8` | bounds-checks byte index at most `0x1d`, returns dword `+0xf8` | I |
| `0x7000d21d4c` | scans entries, counts field `+0x174`, calls `f_70006aba54` | I |
| `0x7000d22030` | item-template vtable slot 2: serialises the template starting with `f_7000d21114`; the attribute_ca... | C |
| `0x7000d22634` | builds descriptor from the `+0x248` table, calls `f_70008e5760` | I |
| `0x7000d22690` | reads a second item-template flavour from JSON: `description`, `texture_name`, `brand_id` and the... | C |
| `0x7000d229d0` | virtual ctor: vtable from `+0x248`, calls `f_7000d21090`/`f_7001541118` | I |
| `0x7000d22a78` | virtual constructor slot 1 for the bonus-item vtable: `f_7000d229d0`, store `+0x18`, register f_70015... | I |
| `0x7000d22aa4` | bounds-checks byte index against the `+0x70` vector, tails `f_7000d256a0` | I |
| `0x7000d22ad0` | bonus-item serialiser: writes `brand_id` and formats "`bonus_%d_name`"/"`bonus_%d_short_name`" fo... | C |
| `0x7000d22ce4` | builds descriptor from `+0x250`, clears `+0x38`/`+0x50`/`+0x7c`, calls `f_7000d22da0` | I |
| `0x7000d22da0` | reads an item template whose extra keys are `series_id` and `behavior`/`behavior2`/`behavior3` | C |
| `0x7000d23168` | virtual ctor: vtable from `+0x250`, calls `f_7000d21090` then `f_7001541118` | I |
| `0x7000d231ec` | virtual constructor slot 1 for the perk vtable (`0x70021cf008`): `f_7000d23168`, store `+0x18`, f_70015... | I |
| `0x7000d23218` | bounds-checks byte index at most `0x13`, returns dword at `+0xbc`+4i | I |
| `0x7000d23238` | bounds-checks byte index at most `0x13`, returns dword at `+0x10c`+4i | I |
| `0x7000d23258` | counts non-negative dwords in the `+0xbc`..`+0xc4` array | I |
| `0x7000d23330` | perk serialiser: writes `category`, `is_pitcher_perk`, `vs_cpu_mode`, `pvp_mode` and the per-inde... | C |
| `0x7000d235cc` | copies `+0x18`/`+0x50` members into `+0x58`/`+0x88` via `f_70000e3b50` | I |
| `0x7000d236a0` | builds descriptor with table `+0x260`, clears `+0x38`/`+0x50`/`+0x68` | I |
| `0x7000d236f4` | builds descriptor storing the -1 pattern at `+0x80`, calls `f_7000d23774` | I |
| `0x7000d23774` | reads an equipment-style template: `style_name`, `texture_name`, `is_official`, `brand_id` and... | C |
| `0x7000d23bb8` | virtual ctor: vtable from `+0x260`, calls `f_7000d21090`/`f_7001541118` | I |
| `0x7000d23c64` | virtual constructor slot 1 for the style vtable (`0x70021cf030`): `f_7000d23bb8`, store `+0x18`, f_7001... | I |
| `0x7000d23c90` | builds a basic_string from a name-table entry via strlen/memmove | C |
| `0x7000d23d68` | bounds-checks byte index at most 4, returns dword at `+0x90`+4i | I |
| `0x7000d23d88` | bounds-checks byte index at most 4, returns dword at `+0xa4`+4i | I |
| `0x7000d23da8` | counts set dwords at `+0x90`..`+0xa0` and returns the total | I |
| `0x7000d23de0` | resets item descriptor bytes `+0x38`/`+0x39`/`+0x50` | I |
| `0x7000d23eb0` | style serialiser: writes `style_name`, `texture_name`, `is_official`, `has_item` and `brand_id` | C |
| `0x7000d242c4` | packs item descriptor from six accessors into `+0x8`/`+0xc`/`+0xc8` | I |
| `0x7000d243ec` | builds descriptor from the `+0x270` table and tails `f_7000a63c90` | I |
| `0x7000d2443c` | reads an unlock template: `unlock_id`, `unlock_id2`, `category_id`, `sub_category_id` and... | C |
| `0x7000d24598` | virtual ctor: vtable from `+0x270`, tails `f_7000a63c90` | I |
| `0x7000d24644` | virtual constructor slot 1 for the unlock vtable (`0x70021cf058`): `f_7000d24598`, store `+0x18`, f_700... | I |
| `0x7000d24670` | getter returning the 32-bit field at `+0x38`; 4 callers | I |
| `0x7000d24678` | getter returning the 32-bit field at `+0x40`; 3 callers | I |
| `0x7000d24680` | getter returning the 32-bit field at `+0x44`; 2 callers | I |
| `0x7000d24688` | unlock serialiser: writes the `+0x38` and `+0x3c` ints as `unlock_id` and `unlock_id2` | C |
| `0x7000d24764` | zeroes the `+0x10`/`+0x28` fields then builds an `order`/`name`/`short_name` entry and tails `f_7000a6`... | C |
| `0x7000d247f0` | releases the `+0x30` member via `f_70015410b4` when `+0x20` is set | I |
| `0x7000d2485c` | zeroes a `0xf0`-byte structure and clears the `+0xa0` pointer | I |
| `0x7000d248b0` | copies the `+0xe0` range into `+0xe8`, calls `f_70008d9520` | I |
| `0x7000d24afc` | saves the item-template table: logs "`SaveItemTemplates START`", writes each template, logs END | C |
| `0x7000d24d24` | saves the user inventory: logs "`SaveUserInventory START`", writes the `items` list and the INV id | C |
| `0x7000d25010` | saves one inventory `item`: reads the list at `+0xa0`, calls the `+0x30` setter and writes `quantity`... | C |
| `0x7000d25390` | compares two `f_7000d210f4` results, returns first >= second | I |
| `0x7000d253d0` | compares two `f_7000d210f4` results, returns first <= second | I |
| `0x7000d25404` | binary-searches a vector for the key via `f_7000d27090` | I |
| `0x7000d25470` | bounds-checks the index against vector `+0x8` and returns the element | I |
| `0x7000d254e0` | scans the vector until `f_7000d210e4` matches, returns the iterator | I |
| `0x7000d25570` | divides the `+0x20` vector count by 24 and returns element `x1` | I |
| `0x7000d255c0` | divides the `+0x50` vector count by 24 and returns element `x1` | I |
| `0x7000d25610` | bounds-checks the `0x38`-stride vector `+0x50`, returns element or null | I |
| `0x7000d25650` | divides the `+0x68` vector count by 24 and returns element `x1` | I |
| `0x7000d256a0` | divides the `+0x80` vector count by 24 and returns element `x1` | I |
| `0x7000d256f0` | searches the tree at `+0xa0` by key `+0x1c`, returns found | I |
| `0x7000d25740` | walks the `0x38`-stride vector `+0x50` calling `f_7000d282e0` | I |
| `0x7000d25780` | builds the "`INV_%lu`" save name (or `INV_ANON`) for the current user and loads that inventory; 2... | C |
| `0x7000d25870` | destroys vector `+0x8` entries via `f_7000d247f0`, then `f_70008d9520` | I |
| `0x7000d259bc` | parses inventory JSON via `f_7000d25f90`, logs the parse-failure string | C |
| `0x7000d25ca4` | parses quantity/items JSON via `f_7000d25010`, logs parse failure | C |
| `0x7000d25f8c` | empty function, 5 lines: prologue and return only | I |
| `0x7000d25f90` | loads the item database from JSON: `info`, `version`, `brands`/`brand`, `rarities`/`rarity` and t... | C |
| `0x7000d26ea4` | lazily allocates the `+0x730` object and constructs it with `f_7000d2485c` | I |
| `0x7000d26eec` | destroys and frees the `+0x730` object, clears the pointer | I |
| `0x7000d26f28` | resets the `+0xe8` read cursor to the begin pointer `+0xe0` | I |
| `0x7000d26f40` | looks up an id in vector `+0xe0` with wmemchr, throws on miss | C |
| `0x7000d27090` | large dispatch loop with 45 indirect calls that visits entries via `f_7000d279e0`/`f_7000d27d30`/f_70... | I |
| `0x7000d279e0` | sorts a vector of at most 5 elements via `f_7000d27d30` | I |
| `0x7000d27d30` | invokes the comparator vtable slot 0 on two elements | I |
| `0x7000d27e80` | reorders the element range `x0`..`x1` with a 255-op rotation loop | I |
| `0x7000d282e0` | large container rebuild using `f_7000d29cf0` and `f_7000d2a300` | I |
| `0x7000d29ac0` | erases container elements, calling `f_7000d2a300` and `f_7000d2a1c0` | I |
| `0x7000d29cf0` | compares sort keys `+0x4` of three elements, calls `f_7000d2a1c0` | I |
| `0x7000d29f50` | partitions a `0x38`-stride range by key, calls `f_7000d29cf0` | I |
| `0x7000d2a1c0` | copies a string element (inline or heap) and calls `f_7000d2a300` | C |
| `0x7000d2a300` | relinks elements comparing `+0x4` keys, calls `f_7000d29cf0` | I |
| `0x7000d2a4b0` | builds a sorted vector copy via `f_7000d2a618` then `f_7000d2a62c` | C |
| `0x7000d2a618` | `std::vector` length_error path on the `+0x4c0` `vector`, then tails `f_7000d2a62c` | C |
| `0x7000d2a62c` | second `std::vector` length_error guard on the `+0x4c0` `vector`; tails the continuation `f_7000d2a640` | C |
| `0x7000d2a640` | builds descriptor from the `+0x268` table, tails `f_7000a64d90` | I |
| `0x7000d2a68c` | reads a kit template: `description`, `texture_name`, `group_luid`, `kit_id` and `category_id` | C |
| `0x7000d2a7a0` | virtual ctor: vtable from `+0x268`, calls `f_7000a65150` | I |
| `0x7000d2a824` | virtual constructor slot 1 for the kit vtable (`0x70021cf080`): `f_7000d2a7a0`, store `+0x18`, `f_700154`... | I |
| `0x7000d2a850` | kit serialiser: writes `has_item`, `group_luid`, `kit_id` and `category_id` via `f_7000a6501c`/f_70... | C |
| `0x7000d2a904` | builds descriptor from `+0x258` for supported_archetypes, calls `f_70008e5760` | C |
| `0x7000d2a960` | reads a pitch template: `pitch_id`, `supported_archetypes`, `first_choice_boost` and... | C |
| `0x7000d2ad18` | virtual ctor: vtable from `+0x258`, calls `f_7000d21090` | I |
| `0x7000d2adc0` | virtual constructor slot 1 for the pitch vtable (`0x70021cf0a8`): `f_7000d2ad18`, store `+0x18`, f_7001... | I |
| `0x7000d2adec` | pitch serialiser: writes `pitch_id` and `texture_name`, but only when the base writer `f_7000d2111`... | C |
| `0x7000d2ae58` | stores two vtable pointers from `+0xc0` and calls `f_70008a8954` | I |
| `0x7000d2aee4` | destructor: restores vtable `+0x2b0`, frees `+0x10` via `f_700178a5a4` | I |
| `0x7000d2af48` | deleting-destructor thunk: subtracts 8 from `x0` and tails the destructor `f_7000d2aee4` | I |
| `0x7000d2af50` | deleting destructor: calls `f_7000d2aee4` then frees the object | I |
| `0x7000d2af74` | deleting destructor of the base at `-0x8`, then frees | I |
| `0x7000d2af9c` | copies the dialog scene path "`$(PLATFORM)/PRESENTATION/DialogSceneGame.dsd`", allocates `0x68` byt... | C |
| `0x7000d2b018` | setter storing `x1` at `+0x378` and returning 0 | I |
| `0x7000d2b024` | vtable slot 16: frees the owned `+0x10` object | I |
| `0x7000d2b05c` | slot 22: compares `f_70017897dc`'s result for the `+0x20` sub-object against `0x78` and returns a bool | I |
| `0x7000d2b090` | slot 23 event handler: acts only when the `+0xc0` field equals 7, then matches event id `0x4159` | I |
| `0x7000d2b1c8` | slot 26: looks the id at `[x1]` up with `f_700179e000`, returns 0 when unhandled, else runs `f_7000d2cda4` | I |
| `0x7000d2b290` | slot 27: queries `f_700179e050` for the argument, then updates through `f_7000d1e798`/`f_7000d1e7b8` an... | I |
| `0x7000d2b610` | slot 5: returns early when the `+0x20` sub-object is null, else checks bit 2 of its `+0x24` flags and... | I |
| `0x7000d2b74c` | slot 6 thunk: reaches the `+0x728` object behind the `+0x20` sub-object and forwards to its vtable +0... | I |
| `0x7000d2b770` | slot 7: acts only when `[x1+0x258]`+1 is non-zero, then resolves `f_7000d1e9c0` and tails `f_700015540`... | I |
| `0x7000d2b7a4` | checks menu byte `+0x170` then calls `f_70004cc400` (Exit) | C |
| `0x7000d2b7f0` | slot 9: bails when the `+0x20` sub-object or its `+0x28` field is null, else calls `f_70017242d0` and f... | I |
| `0x7000d2ba4c` | slot 10: returns whether byte `+0x170` of the object fetched by `f_70004c94dc` is zero | I |
| `0x7000d2ba94` | slot 32: stores `x8` into `[x1]` and zeroes `[x2]`; the body also holds 3 unreachable trap sites | I |
| `0x7000d2bab0` | slot 35: zeroes [`+0x18`] and, when `f_7000db6afc` returns true, builds the dialog via `f_7000db6e9c`/f... | I |
| `0x7000d2bb90` | slot 36: saves an RTTS quest dialog with `dialog_id`, `body_text`, `calendar_date`, `quest_type`... | C |
| `0x7000d2c494` | calls `f_7000db6afc` then `f_7000db6e54` (Exit) when true | C |
| `0x7000d2c4c4` | slot 38: dispatches virtual `+0x30` on the `+0xff0` object and reads its `+0xb0` field | I |
| `0x7000d2c530` | constant vtable slot 39: returns 1 | I |
| `0x7000d2c538` | slot 40: plays the background movie by calling `f_70004cc464` (`PlayMovieBkgd`) with the `+0x10`/`+0x18`... | C |
| `0x7000d2c58c` | slot 41: stops the background movie through `f_70004cc564` (`StopMovie`) | C |
| `0x7000d2c5bc` | slot 42: returns whether byte `+0x8b4` of the current object is zero, else 0 | I |
| `0x7000d2c610` | rebuilds an array from the `+0x20` count, calls `f_7000d55e08` | I |
| `0x7000d2c814` | slot 46: range-checks `[x1+0x24]`-7 against `0x34` then records the "TsunamiEpisodePlayed" event | C |
| `0x7000d2cb54` | compares `+0x740` state with `x2`/`x3` words, calls `f_70004bc4f0` | I |
| `0x7000d2cc08` | empty vtable slot 17: 4-byte body, prologue and return only | I |
| `0x7000d2cc0c` | empty vtable slot 20: 4-byte body, prologue and return only | I |
| `0x7000d2cc10` | constant vtable slot 25: returns 6 | I |
| `0x7000d2cc18` | constant vtable slot 28: returns 0 | I |
| `0x7000d2cc20` | empty vtable slot 43: 4-byte body, prologue and return only | I |
| `0x7000d2cc24` | empty vtable slot 44: 4-byte body, prologue and return only | I |
| `0x7000d2cc28` | constant vtable slot 51: returns 0 | I |
| `0x7000d2cc30` | empty vtable slot 52: 4-byte body, prologue and return only | I |
| `0x7000d2cc34` | deleting-destructor slot 1: tail-calls free on the object | C |
| `0x7000d2cc38` | slot 2: recovers the pointer at `+0x10` (adjusted by the `+0x20` tag bit) and dispatches through it | I |
| `0x7000d2cc60` | slot 555: writes constant pairs into the `+0x740` block then calls `f_70018a38a0`; the "`SYNC`"/"... | C |
| `0x7000d2cda4` | huge switch dispatching virtual `+0x30` on the `+0xff0` object | I |
| `0x7000d2cea0` | huge vtable slot 2 handler: only enters its event path when the event code equals `0x3ea`; 15 indir... | I |
| `0x7000d30520` | slot 3: for event `0x3ea` it resolves the event object with `f_7000d3399c` then continues with f_7001... | I |
| `0x7000d305ec` | slot 10: reads the `0x3ea` event through `f_7000d3399c` and tails `f_70017662bc` | I |
| `0x7000d30870` | slot 4: passes a stack-built argument block (`x3` = `sp`-8) into `f_700181a730` and the scene helpers;... | I |
| `0x7000d30b98` | slot 5 thunk: forwards to virtual slot `+0x30` with an extra zero argument on the stack | I |
| `0x7000d30bc4` | vtable slot 6 state update switching on event code `0x3ea` | I |
| `0x7000d31910` | slot 7: maps the `0x3ea` event through `f_7000d3399c`, subtracts `0x75` and tails `f_700176612c` | I |
| `0x7000d31954` | slot 8: the same event`-0x3ea` mapping but with offset `0x32` and tail `f_700176629c` | I |
| `0x7000d31998` | slot 9: gets two objects via `f_7000d1e798`/`f_7000d1e7b8` and checks byte `+0x4d` before deciding with... | I |
| `0x7000d31b04` | slot 11: resolves the `0x3ea` event, calls `f_7001824b74`/`f_7000d1e798` and tails `f_700179e050` | I |
| `0x7000d31e80` | slot 12: dispatches virtual `+0x20` on itself, returns early when that yields null, else reads via... | I |
| `0x7000d31fbc` | slot 13: two chained virtual queries (`+0x20` then `+0x88`) that both must succeed; otherwise returns 0 | I |
| `0x7000d32008` | slot 14: calls `f_700181c83c` on the `+0xda0` object with 1 and compares the `+0x50` int it gets back | I |
| `0x7000d32080` | empty vtable slot 0: 4-byte body, prologue and return only | I |
| `0x7000d32084` | deleting-destructor slot 1: tail-calls free on the object | C |
| `0x7000d32088` | initialises a two-word descriptor: stores base`+0x370` and a null second pointer; 3 callers | I |
| `0x7000d3209c` | slot 0: stores base`+0x370` into `[x0]`, then releases the held pointer through its virtual `+0x8` | I |
| `0x7000d320c4` | unreachable trap stub, 1 `rt_udf` site: 4-byte body | I |
| `0x7000d320c8` | allocates an 8-byte object holding vtable from `+0x2d8` | I |
| `0x7000d32100` | constructs object with vtable from `+0x3d8` and calls `f_70018c16b0` | I |
| `0x7000d32200` | destructor restoring vtable `+0x2d8`, frees members, tails `f_700179e340` | I |
| `0x7000d32360` | deleting destructor: calls `f_7000d32200` then frees the object | I |
| `0x7000d32384` | slot 50: calls `f_700179f3c0` and stores `x19` into the `+0xb8` field | I |
| `0x7000d323ac` | allocates a `0x2a8b0`-byte object and constructs ARHomeColorSecondary | C |
| `0x7000d323e0` | slot 45: when `[x0+0x28]` is non-zero it dispatches virtual `+0x20` on the `+0x30` object | I |
| `0x7000d32454` | empty vtable slot 46: 4-byte body, prologue and return only | I |
| `0x7000d32458` | allocates a `0x38`-byte object and constructs it via `f_7000d3df64` | I |
| `0x7000d32490` | builds an upper-case crowd-body path and allocates aligned memory | C |
| `0x7000d32660` | frees and rebuilds objects at `+0xd08` using the memory-pool init | C |
| `0x7000d32940` | builds the crowd head/body asset paths ("`_Pres_Head`", femaleHandAnim, maleHandAnim) and loads them | C |
| `0x7000d333b8` | allocates `0xb8` and `0x11c` buffers and calls `f_7000d32940` | I |
| `0x7000d33434` | 11-line thunk: forwards to virtual `+0x48` of the object, doing nothing when it is null | I |
| `0x7000d33448` | forwards the `+0x308` member to `f_7001765070` with flags 0,1 | I |
| `0x7000d3345c` | slot 3: dispatches virtual `+0x38` with (0,1), allocates `0xb8` bytes and tails `f_7000d32660` | I |
| `0x7000d334d8` | switches on the asset kind `0x13e`/`0xb8`/`0x11c` and routes to `f_7000d33568` or `f_7000d1cd98` | I |
| `0x7000d33568` | resolves a node via `f_70001b0c6c` and reads its `+0x8` dword | I |
| `0x7000d336f4` | copies `+0x158`/`+0x15c` into `+0x130`/`+0x134` then dispatches `+0x50` | I |
| `0x7000d33728` | slot 7: calls `f_700179f900`, clears the byte at `+0x4ff` and stores an int at `+0xc0` | I |
| `0x7000d33770` | getter returning the int at `+0x130` + 4*index, a per-slot int array | I |
| `0x7000d3377c` | thunk: forwards to virtual `+0x50` of the `+0xb0` object, returning nothing when it is null | I |
| `0x7000d33798` | resolves a handle and compares dwords, calls `f_7001798dfc` | I |
| `0x7000d33890` | guards the `+0xb8` handle and dispatches virtual `+0x2e0` | I |
| `0x7000d338d4` | slot 39: requires `f_700179f2ac` and `f_7000d33798` to both succeed, then increments the `+0xc0` counter | I |
| `0x7000d3399c` | forwards the `+0xb8`/`+0x20` handle through `f_7001797cec` | I |
| `0x7000d339c0` | forwards the `+0xb8`/`+0x20` handle to `f_7001797c8c` | I |
| `0x7000d339dc` | dispatches virtual `+0x60` then calls `f_7000d2cda4` and `f_7001356190` | I |
| `0x7000d33a6c` | tests `f_7001796b78` on the `+0x18` object's `+0x40` handle | I |
| `0x7000d33b24` | dispatches virtual `+0x140` on the `+0xb8` handle | I |
| `0x7000d33b58` | dispatches virtual `+0x300` on the `+0x18` object's `+0x20` handle | I |
| `0x7000d33bd4` | thunk: takes `x2` or falls back to the `+0xb8` object and dispatches its virtual `+0x2e8` | I |
| `0x7000d33bf8` | the same fallback-to-`+0xb8` thunk but for virtual `+0x2f0` | I |
| `0x7000d33c1c` | the same `+0xb8` fallback thunk, here for virtual `+0x2f8` | I |
| `0x7000d33c40` | the same `+0xb8` fallback thunk for virtual `+0x300`, returning 0 when the object is absent | I |
| `0x7000d33c64` | defaults the argument to the `+0xb8` handle, tails `f_700179c3e8` | I |
| `0x7000d33c88` | defaults the argument to the `+0xb8` handle, tails `f_700179c410` | I |
| `0x7000d33ca8` | defaults the argument to the `+0xb8` handle, tails `f_700179c4b4` | I |
| `0x7000d33cc4` | calls `f_7001797c60` on the `+0xb8` handle and returns its dword | I |
| `0x7000d33cf8` | defaults the argument to the `+0xb8` handle, tails `f_7001797c48` | I |
| `0x7000d33d14` | team colour setup: reads the `ARColorPrimary`/ARHomeColor/`AwayColor` pairs and writes the `+0x29000`... | C |
| `0x7000d34090` | scene constructor slot 0: initialises the `+0x29000` blocks (at `+0xfd0`) then tails `f_70017a0744`; 7... | I |
| `0x7000d34328` | adjusted-this thunk: subtracts 8 from `x0` and tails the scene constructor `f_7000d34090` | I |
| `0x7000d34330` | adjusted-this thunk: subtracts `0x10` from `x0` and tails `f_7000d34090` | I |
| `0x7000d34338` | adjusted-this thunk: subtracts `0x108` from `x0` and tails `f_7000d34090` | I |
| `0x7000d34340` | deleting destructor: calls `f_7000d34090` then frees the object | I |
| `0x7000d34364` | deleting destructor of the base at `-0x8`, then frees | I |
| `0x7000d3438c` | deleting destructor of the base at `-0x10`, then frees | I |
| `0x7000d343b4` | deleting destructor of the base at `-0x108`, then frees | I |
| `0x7000d343dc` | slot 3: emits event `0x2da` with kind 3 using the pointer at `+0x320`, through `f_70005e6830` | I |
| `0x7000d34410` | handles the `0x2da` scene event: picks the ar_ overlay name by comparing the passed kind against 8... | C |
| `0x7000d34620` | slot 4: allocates and memsets the window buffers and formats the "`SCwd%d`"/"`SCVn%d`" names | C |
| `0x7000d34d50` | slot 18: gated on the byte at `+0xc8`, calls `f_700000acf8` on the `+0xff0` object and tails `f_7001797ae0` | I |
| `0x7000d34f08` | 5-line slot 6 thunk that tails `f_7001797a68` | I |
| `0x7000d34f0c` | clears the large `+0x23000`..`+0x29000` buffers and calls `f_7000d352c0` | I |
| `0x7000d352c0` | streams buffers at `+0x17e8` via `f_700196e998` and `f_7001756b80` | I |
| `0x7000d354e0` | slot 17: dispatches virtual `+0x20` on the object in `x2` then runs the `f_7001480268`/`f_700147ed90` pair | I |
| `0x7000d356f0` | slot 70: when given a non-null argument it updates the `+0x29000+0xfd0` block via `f_700197da18` | I |
| `0x7000d35818` | 7-line slot 48 thunk that tails `f_7001364540` | I |
| `0x7000d35820` | slot 89: walks `+0xc8` then `+0x0` then `+0xb0` and dispatches virtual `+0x60` before calling `f_7000d2cda4` | I |
| `0x7000d358a0` | slot 36: the same `+0xc8`/`+0xb0` virtual `+0x60` dispatch then `f_7000d2cda4` and `f_7001797c60` with two... | I |
| `0x7000d3593c` | slot 86: repeats the slot-89 chain (`+0xc8` then `+0xb0` then virtual `+0x60`) followed by `f_7000d2cda4` | I |
| `0x7000d359bc` | slot 87: the same `+0xc8`/`+0xb0` virtual `+0x60` chain and `f_7000d2cda4` hand-off as slots 86 and 89 | I |
| `0x7000d35a3c` | slot 88: the fourth copy of the `+0xc8`/`+0xb0` virtual `+0x60` chain, ending in `f_7000d2cda4` | I |
| `0x7000d35abc` | walks the `+0xc8` to `+0xb0` handle chain, tails `f_7000d1cd78` | I |
| `0x7000d35b58` | slot 79: the `+0xc8`/`+0xb0` virtual `+0x60` chain plus `f_7000d2cda4`/`f_7001797c60`, returning the low bit | I |
| `0x7000d35bf8` | slot 80: the same `+0xc8`/`+0xb0` virtual `+0x60` chain, then `f_7000d2cda4` only; returns a bool | I |
| `0x7000d35c84` | slot 81: the slot-79 pattern again, with `f_7001797c60`, returning a bool | I |
| `0x7000d35d24` | slot 54: three-argument variant of the `+0xc8`/`+0xb0` virtual `+0x60` chain, forwarding `x1`, `x2` and `x3` | I |
| `0x7000d35e10` | slot 95: loops over the entries reached via `f_7001797c48`/`f_7001797c60` and returns the int at the... | I |
| `0x7000d35ee0` | slot 96: scans from `x1`+1 through `f_7001797c48`/`f_7001797c60` and returns 0 or the value found | I |
| `0x7000d35f80` | slot 55: the largest of the `+0xc8`/`+0xb0` scene methods, with 9 virtual calls and `f_7000d1cd98`/f_70... | I |
| `0x7000d369c0` | slot 41: takes two arguments and drives 27 virtual calls over the `+0xc8`/`+0xb0` chain | I |
| `0x7000d36fe8` | slot 34: the `+0xc8`/`+0xb0` virtual `+0x60` chain followed by `f_7000d2cda4` with two arguments | I |
| `0x7000d37084` | slot 35: bounds-checks `x1` against `f_7001797c48` and writes it through `f_7001797c60`; returns 0 | I |
| `0x7000d370e0` | slot 85: tries `f_700179dbf0` then `f_700179df50` on `x1` and tails `f_7000d1e9c0` with whichever matched | I |
| `0x7000d37160` | slot 37: uses the `+0xc8` sub-object and calls `f_700179d690`/`f_700179d704` with 7 virtual calls | I |
| `0x7000d375f8` | slot 58: reads the id via `f_7001797c60`, tests it with `f_700179def0` and runs the `f_700175bb14`/f_70... | I |
| `0x7000d37784` | slot 49: computes (`f_7001798dfc`() - `0x12e0f`) and range-checks it against 3 before its 4 virtual c... | I |
| `0x7000d37b80` | loops over the records found by `f_7001797c48`, one increment of `x20` per entry, then tails `f_7000d1`... | I |
| `0x7000d37d10` | large scene update reading `+0x728` flags and calling `f_70016703f0` | I |
| `0x7000d38394` | creates two resources (`0x12`, 0xc) then calls `f_7001674708` | I |
| `0x7000d38448` | clears the byte at `+0xd2` and the 8 bytes at `+0xca`; a 24-byte reset whose only other content is 3... | I |
| `0x7000d38460` | when `x1` is non-null, spills the float registers, sets vector 8 to -1.0 and calls `f_7001664f40` (sl... | I |
| `0x7000d38550` | tests the byte at `+0x128` of the object at `[x8+0x6b8]` and then dispatches through a function point... | I |
| `0x7000d386e4` | returns 1 when any of the flag bytes at `+0xca`, `+0xcb`, `+0xcc`, `+0xcd`, `+0xcf` is set (slot 40) | I |
| `0x7000d38734` | virtual-calls slot `+0x10` of the object at `x0` and, when true, reads the pointer at `+0x280` then tai... | I |
| `0x7000d38884` | reads the sub-object pointer at `+0xb0` of `[x8+0x808]`; returns 0 if null, else passes `x2` as the new... | I |
| `0x7000d388f0` | indexed lookup: compares `x1` with the float at `+0x1948` and returns field `+0x1960` of the `0x17f0`-byt... | I |
| `0x7000d38cb8` | compares `x1` with the int at `+0x29fc0` and returns the `0x18`-byte-stride table entry at `+0x20000`, el... | I |
| `0x7000d38d18` | when the low bit of `x1` is set, virtual-calls slot `+0xf8`, stores the result at `+0x70` of `x19` and go... | I |
| `0x7000d38e10` | rebuilds an array sized by the `+0x20` object's `+0x50` count | I |
| `0x7000d391a0` | rebuilds an array sized by the `+0x20` object's `+0x60` count | I |
| `0x7000d39524` | slot-77 thunk: a 4-byte body that tail-jumps to `f_700179aea0` with `x0` unchanged | I |
| `0x7000d39528` | clears float sign bit 23, branches on flag bits 6-8 | I |
| `0x7000d39600` | if the code at `[x1]` is not `0xf6`, runs the setstyle path that loads the "... | C |
| `0x7000d397c4` | walks the "`StandardMale/BodyMeta_StandardMale_LowLod`" entries, counting where `x22` differs from... | C |
| `0x7000d39f38` | copies 16 bytes from `x1` then chains to `f_7001878ef0` | I |
| `0x7000d39f6c` | empty function, 5 lines: prologue and return only; slot 12 of `0x70021cf598` does nothing | I |
| `0x7000d39f70` | when (`x1` & ~1) == `0x20`, clears the byte at `+0xc18` and the one `0x9c4` further on, then tails f_7001... | I |
| `0x7000d39fa0` | slot-59 update: sets a 0.5 float constant, calls `f_70011f70e0` and compares (result - `0x12000`) wit... | I |
| `0x7000d3a190` | updates the resolved scene object, calls `f_700135359c` and `f_7001674708` | I |
| `0x7000d3a930` | if `f_700179a17c`'s bit test fails, loads the pointer at `+0x1e8`, virtual-calls its slot `+0x30` and f... | I |
| `0x7000d3a9a8` | reads a byte through `f_7001824b74` and compares `x1` with `0x19` and that byte with 3, returning a 0/1... | I |
| `0x7000d3a9dc` | 12-byte predicate: compares `x1` with `0x19` and returns 0 or 1 (slot 75) | I |
| `0x7000d3a9e8` | fetches the global pointer at `+0x728`, virtual-calls its slot `+0x68` and on success calls `f_7000d37`... | I |
| `0x7000d3aad0` | resets the 16-byte block at `+0x158` of the object at `+0x29000` and rebuilds the sub-object at `+0x29`... | I |
| `0x7000d3ae90` | frame update reading `+0x118`/`+0x11c`, calls `f_7000d3b680` | I |
| `0x7000d3b680` | resolves handles via `f_7001797c48`/`f_7001797c60` and updates objects | I |
| `0x7000d3b9d0` | builds GPU buffers via `f_700197da64`/`f_7001951a50`, dispatches `+0x58` | I |
| `0x7000d3be00` | gated on the byte at `+0x49`: runs the slot-19 update and finally dispatches vtable slot `+0x58` with... | I |
| `0x7000d3c2b0` | guard on lookup `f_7001797c48`, then 1767-op walk of `+0xc8` container | I |
| `0x7000d3c3d0` | bounds-checks the count at `+0x70` against the limit at `+0x78` of the object at `+0x20` and tails f_70... | I |
| `0x7000d3c460` | the same bounds check one field over: count at `+0x80`, limit at `+0x88`, tail call to `f_7000d391a0` (... | I |
| `0x7000d3c4e8` | when `f_7001797f8c`'s result is not `0x19` and the pointer at `+0x70` is set, calls through `+0xff0` and... | I |
| `0x7000d3c55c` | empty function, 5 lines: prologue and return only; slot 64 of `0x70021cf598` is a no-op | I |
| `0x7000d3c560` | loops up to `0x7fd` times (counter `x20`) over the records from `+0xb84`, calling the `f_700179dbf0`/f_70... | I |
| `0x7000d3c6b8` | actor start-up: gets the kinematics and logs "WARNING, StartActor failed to get kinematics [" whe... | C |
| `0x7000d3cbd0` | 12-byte predicate at slot 73: compares `x1` with `0x19` and returns 0 or 1, the twin of the slot-75 test | I |
| `0x7000d3cbdc` | returns whether `x1` == `0x19` or `x2` != 0, then compares `f_7001798dfc`'s value plus 2 against zero (sl... | I |
| `0x7000d3cc1c` | reads the pointer at `+0xda0`, seeds an `0x92af` / `0xc0000` constant and calls `f_700181c83c` plus the f... | I |
| `0x7000d3d0c0` | string-compares uniform names such as "`Home_Primary_Basecolor`" and "`Away_Secondary_Basecolor`"... | C |
| `0x7000d3d374` | works on the `+0x2a870` sub-object (reads its `+0x18` pointer) and calls the `f_70008875ec`/`f_70008876d`... | I |
| `0x7000d3da50` | reads the byte at `+0x10` of the object at `+0x20`, builds a float with a 5.0 constant and calls f_70... | I |
| `0x7000d3dc90` | slot-15 update: reads the int at `+0x60`, zeroes float vector 8 and runs the update through f_7000d... | I |
| `0x7000d3df64` | constructor: base `f_700179fc04`, stores pointer at `+0x0`, `x19` at `+0x30` | I |
| `0x7000d3df9c` | allocates `0x2a8b0` bytes then calls `f_7000d33d14` | I |
| `0x7000d3dfcc` | virtual-calls the colour-table object at `+0x28` (slot `+0x128`) and re-inits the vector at `+0x10`; a... | C |
| `0x7000d3e260` | dereferences `+0xc8` then `+0xb0` chain and calls `f_7000d2cda4` | I |
| `0x7000d3e404` | unless `+0x28` slot is null, queries it via `f_7001797c60` | I |
| `0x7000d3e520` | computes an angle using atan2f and `f_70019c7bf0` helpers | I |
| `0x7000d3e77c` | maps `x1` to `x1 + 0x17` under an unsigned compare against 9 and returns ~0 otherwise (slot 90 index... | I |
| `0x7000d3e78c` | table lookup: returns the int at `+0xd40` + `x2`*4 when `x1`'s low bit is set and `x2` is small, else `x2`... | I |
| `0x7000d3e7c0` | slot-38 update: zeroes float vector 8, calls `f_7001797c48` as the object getter and drives the f_7... | I |
| `0x7000d3ea80` | after `f_7001797c48`, reads the pointer at `+0xc8` and walks it calling `f_7000d2cda4` and `f_7000d3eba0`... | I |
| `0x7000d3eba0` | reads `+0x0` field, saves `x2`, then calls `f_7000d3eda0` | I |
| `0x7000d3eda0` | 601-op routine keyed on boolean `x1`, reads `+0x128`, calls `f_700184ad00` | I |
| `0x7000d3f000` | builds the body-colour material name by formatting "`body_%s-color`" from the body part ("... | C |
| `0x7000d3f65c` | takes the pointer at `+0x2a0f0` and, when it is non-null, runs `f_7000d352c0` on the sub-object at +0... | I |
| `0x7000d3f844` | initialises `+0x17d0` and `+0x17c8` after `f_7001754ff0`, stores `+0x10` | I |
| `0x7000d3f894` | zeroes `+0xe58`, `+0x10c0` and `+0x1678` fields then tail `f_70017550b4` | I |
| `0x7000d3f8c4` | deleting destructor: calls `f_7000d3f894` then free | I |
| `0x7000d3f8e8` | builds the "`LHCM%d`"/"`RHCM%d`" catcher-mitt resource names and allocates the object with operat... | C |
| `0x7000d3fb48` | gated on the byte at `+0x17e8`: updates the "PresentationCrowd" sub-objects through `f_7001756e84` an... | C |
| `0x7000d3fc40` | deleting destructor: calls `f_700179fc20` then free | I |
| `0x7000d3fc64` | constant-return stub, 8 bytes: the lifter kept only the return, so it hands back one fixed value | I |
| `0x7000d3fc6c` | second 8-byte constant stub, right after `0x7000d3fc64`: prologue and a fixed return value only | I |
| `0x7000d3fc74` | returns 0; slot 0 of the six-slot vtable `0x70021cf3a8` | I |
| `0x7000d3fc7c` | returns 0; slot 1 of the small six-method vtable `0x70021cf3a8` | I |
| `0x7000d3fc84` | returns 0; slot 2 of vtable `0x70021cf3a8`, the third of its zero-returning slots | I |
| `0x7000d3fc8c` | constant stub, 8 bytes, slot 3 of `0x70021cf3a8`: the return value was folded away by the lifter | I |
| `0x7000d3fc94` | returns 0; slot 4 of vtable `0x70021cf3a8` | I |
| `0x7000d3fc9c` | getter: returns the 64-bit field at `+0x8` (slot 5 of vtable `0x70021cf3a8`) | I |
| `0x7000d3fca4` | setter: stores `x1` into the 32-bit field at `+0x16c` (slot 11 of vtable `0x70021cf598`) | I |
| `0x7000d3fcac` | returns the constant 1 (slot 20 of vtable `0x70021cf598`) | I |
| `0x7000d3fcb4` | empty function, 5 lines: prologue and return only; slot 2 of the crowd vtable `0x70021cf9d8` | I |
| `0x7000d3fcb8` | empty function, 5 lines: prologue and return only; slot 3 of the crowd vtable `0x70021cf9d8` | I |
| `0x7000d3fcbc` | empty function, 5 lines: prologue and return only; slot 4 of the crowd vtable `0x70021cf9d8` | I |
| `0x7000d3fcc0` | returns 0 (slot 5 of the crowd vtable `0x70021cf9d8`) | I |
| `0x7000d3fcc8` | returns 0 (slot 6 of the crowd vtable `0x70021cf9d8`) | I |
| `0x7000d3fcd0` | returns 0 (slot 7 of the crowd vtable `0x70021cf9d8`) | I |
| `0x7000d3fcd8` | returns 0 (slot 8 of the crowd vtable `0x70021cf9d8`) | I |
| `0x7000d3fce0` | getter: loads the pointer at `+0xe58` and returns it plus `0x190` (slot 9, a sub-object accessor) | I |
| `0x7000d3fcec` | combines the low two bits of the 16-bit field at `+0x20` with the byte at `+0x22` into one 0/1 predic... | I |
| `0x7000d3fd08` | two-way getter: returns the int at `+0xe50` when `x1` is not positive and the one at `+0xe54` when it i... | I |
| `0x7000d3fd1c` | two-way setter: writes `x2` at `+0xe50` or `+0xe54` chosen by whether `x1` is above zero (slot 14) | I |
| `0x7000d3fd30` | returns 0 (slot 17 of the crowd vtable `0x70021cf9d8`) | I |
| `0x7000d3fd38` | returns 0 (slot 18 of the crowd vtable `0x70021cf9d8`) | I |
| `0x7000d3fd40` | getter: returns the 64-bit field at `+0x1678` (slot 19) | I |
| `0x7000d3fd48` | getter: returns the 64-bit field at `+0x1680`, the partner of the `+0x1678` accessor (slot 20) | I |
| `0x7000d3fd50` | returns 0 (slot 21 of the crowd vtable `0x70021cf9d8`) | I |
| `0x7000d3fd58` | returns 0 (slot 22 of the crowd vtable `0x70021cf9d8`) | I |
| `0x7000d3fd60` | returns 0 (slot 23 of the crowd vtable `0x70021cf9d8`) | I |
| `0x7000d3fd68` | returns 0 (slot 24 of the crowd vtable `0x70021cf9d8`) | I |
| `0x7000d3fd70` | returns 0 (slot 25 of the crowd vtable `0x70021cf9d8`) | I |
| `0x7000d3fd78` | returns 0 (slot 26 of the crowd vtable `0x70021cf9d8`) | I |
| `0x7000d3fd80` | returns 0 (slot 27 of the crowd vtable `0x70021cf9d8`) | I |
| `0x7000d3fd88` | empty function, 5 lines: prologue and return only; slot 28 of the crowd vtable `0x70021cf9d8` | I |
| `0x7000d3fd8c` | empty function, 5 lines: prologue and return only; slot 31 of the crowd vtable `0x70021cf9d8` | I |
| `0x7000d3fd90` | returns a zeroed float vector: sets v0 to 0.0 and returns (slot 32) | I |
| `0x7000d3fd98` | empty function, 5 lines: prologue and return only; slot 34 of the crowd vtable `0x70021cf9d8` | I |
| `0x7000d3fd9c` | returns 0 (slot 46 of the crowd vtable `0x70021cf9d8`) | I |
| `0x7000d3fda4` | returns 1 (slot 48 of the crowd vtable `0x70021cf9d8`), the only non-zero constant among these slots | I |
| `0x7000d3fdac` | returns 0 (slot 49 of the crowd vtable `0x70021cf9d8`) | I |
| `0x7000d3fdb4` | writes the same 32-bit value `x8` through both pointers `x3` and `x4` (slot 50, a two-output copy) | I |
| `0x7000d3fdc4` | empty function, 5 lines: prologue and return only; slot 51 of the crowd vtable `0x70021cf9d8` | I |
| `0x7000d3fdc8` | empty function, 5 lines: prologue and return only; slot 52 of the crowd vtable `0x70021cf9d8` | I |
| `0x7000d3fdcc` | deleting destructor: calls `f_7001383878` then free | I |
| `0x7000d3fdf0` | returns 0; slot 3 of vtable `0x70021cfbc0`, the Kinematics class whose ids are formatted with `"NULL%d"` | I |
| `0x7000d3fdf8` | returns 1 (slot 4 of the Kinematics/`NULL`-id vtable `0x70021cfbc0`) | I |
| `0x7000d3fe00` | returns 0 (slot 5 of vtable `0x70021cfbc0`) | I |
| `0x7000d3fe08` | returns 0 (slot 6 of vtable `0x70021cfbc0`) | I |
| `0x7000d3fe10` | returns 0 (slot 7 of vtable `0x70021cfbc0`) | I |
| `0x7000d3fe18` | `std::string` member accessor: offsets the string by `+0x73b` and throws the out_of_range abort, then... | C |
| `0x7000d3fe2c` | constructs object from `+0x398`/`+0x388` bases, zeroes `+0x10` block | I |
| `0x7000d3ffb0` | initialiser: sets `+0x0` from `+0xc08`, `f_7000d4c940`, zeroes `+0x818` | I |
| `0x7000d3ffe0` | empty function, 5 lines: prologue and return only; slot 0 of the 5-slot vtable `0x70021cfc98` | I |
| `0x7000d3ffe4` | deleting destructor: calls `f_7000d3ffb0` then free | I |

</details>
<details>
<summary><code>0x7000d40000</code> to <code>0x7000d7ffff</code> · 1,157 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000d40008` | virtual-calls its own slot `+0x20` and, when `x1`'s low bit is set, tail-dispatches the vtable's `+0x6`... | I |
| `0x7000d40050` | virtual-calls slot `+0x28`, clears the 64-bit field at `+0x158`, then tails `f_7000d47d50` (slot 3) | I |
| `0x7000d40080` | zeroes `+0x158` then tail-calls `f_7000d47d50` | I |
| `0x7000d40090` | initialiser: zeroes `+0x128`, seeds `+0x18` and `+0x20`, writes `0x200000002` at `+0x12c`, then tail-dispat... | I |
| `0x7000d40138` | calls `f_7001824b74` with 4, stores masked result at `+0x24` | I |
| `0x7000d40168` | reset routine: zeroes `+0x144`, `+0x138`, `+0x158` and `+0x1e0`, clears a 16-bit field and calls `f_700055`... | I |
| `0x7000d40278` | setter: zeroes the 32-bit field at `+0x1f4` (slot 9) | I |
| `0x7000d40280` | when the byte at `+0x188` is set, runs `f_7000d40368`, then the `f_7000d40504`/`f_7000d40aa0` reset chain... | I |
| `0x7000d40368` | checks `+0x170` flag, clears `+0x188`, calls `f_70000c44b0` | I |
| `0x7000d40504` | reads flag `+0x167` and float `+0x3bc`, calls `f_70005e6b40` | I |
| `0x7000d40630` | 315-line update gated on `+0x18` field compared with 2, calls `f_7001664f40` | I |
| `0x7000d40aa0` | bails when `+0x18` > 2, else calls `f_7001664f40` after 156 ops | I |
| `0x7000d40d80` | gated on `f_70000a77f0` result, then 399 ops and `f_7000206020` | I |
| `0x7000d413bc` | after `f_70000a7f40`, fetches the global at `+0x728`, virtual-calls its slot `+0x90` and continues in f... | I |
| `0x7000d41438` | sets `+0x170`=1 and `+0x171`=arg, then calls `f_70016703f0` | I |
| `0x7000d4156c` | sets `+0x176`=1 then calls `f_7000d41660` with 5 args | I |
| `0x7000d41660` | bails when `+0xe5c` > 19, else 626-op state routine | I |
| `0x7000d42004` | stores `f_700166f8f4` result at `+0x176` then calls `f_7000d41660` | I |
| `0x7000d42074` | reads `+0x1f0` guard, then `+0x1e8`->`+0x6c` count compared with 4 | I |
| `0x7000d42098` | reads the flag at `+0x144` (`x0` = 1 when set), calls `f_7000d1cd98` and `f_7000205960` and tests the byt... | I |
| `0x7000d420e0` | indexes `+0x660` table then calls `f_70000c1230` with index 3 | I |
| `0x7000d421e0` | looks up `+0x660` entry with key 3, then `f_7000329ff4` | I |
| `0x7000d422e0` | calls `f_7000339338` on `+0x6a8+0x32a0` record, returns comparison | I |
| `0x7000d423a0` | invokes `f_7000339338` on the `+0x32a0` sub-record and returns result | I |
| `0x7000d42450` | looks up `+0x6a8+0x3210` via `f_70001c7360`, tests byte `+0x41` | I |
| `0x7000d42488` | reads frame byte `+0x68` then forwards to `f_70005e8834`/`f_70005e6b40` | I |
| `0x7000d42554` | writes `LD32[+0xe64]` through `x1`, returns x+1 != 0 | I |
| `0x7000d4256c` | sets `+0xe60`=1, then update unless flag bit `x2` set | I |
| `0x7000d42618` | issues event id `0x2a1` via `f_70005e8834` and `f_70005e6b40` | I |
| `0x7000d42678` | returns `+0xe5c` only when byte `+0xe62` is non-zero | I |
| `0x7000d4268c` | indexes `0x9c`-stride array at `+0x22c`, compares float fields | I |
| `0x7000d426dc` | compares `+0x18` with `+0x14`, then 513-op loop via `f_7000206020` | I |
| `0x7000d42e6c` | linear search of 16-byte entries between `+0x18c` and `+0x1cc` | I |
| `0x7000d42f20` | 246-op update of vector at `+0x1d0`, gated on arg bit | I |
| `0x7000d43350` | returns whether float `x1` appears in vector at `+0x1d0` | I |
| `0x7000d433b0` | walks the `+0x1d0` vector via `f_700032a000`/`f_7000329ecc`/`f_7000329ff4` | I |
| `0x7000d43560` | returns whether `x1` matches an entry of the `+0x148` vector | I |
| `0x7000d435e0` | bails unless `+0x22c` == 5, then reads `+0x172`, 174 ops | I |
| `0x7000d438d4` | tests `+0x170` flag plus value at `+0x700` against 25 and 9..11 | I |
| `0x7000d43950` | compares `+0x310` minus 9 range, calls `f_7000d49010` | I |
| `0x7000d43b90` | iterates `+0xe5c` entries of the `+0x1d0` vector via `f_7000d433b0` | I |
| `0x7000d43ce0` | large 1235-op routine gated on `+0x165`/`+0x166` flags | I |
| `0x7000d45100` | container build via `f_7000329f5c`, `f_700032a138`, `f_700032b648` | I |
| `0x7000d45240` | 443-op rebuild over `+0x1d0` entries comparing `+0x18c` field | I |
| `0x7000d45934` | returns the int at `+0x18c` of the `0x10`-byte record chosen by `x1` & 3, one of four slots; 8 callers | I |
| `0x7000d45944` | looks up `+0x6a8+0x3210` and tests byte `+0x42` | I |
| `0x7000d45984` | getter: returns the byte at `+0x168`; the most used accessor here, with 26 callers | I |
| `0x7000d4598c` | forwards four args to `f_7000d41660` when flag `x2` is set | I |
| `0x7000d45a60` | invokes `f_7000339338` on `+0x6a8+0x32a0` record, returns 0 | I |
| `0x7000d45ae0` | invokes `f_7000339338` on the `+0x32a0` sub-record, returns 0 | I |
| `0x7000d45b60` | queries container via `f_7000206020` then `f_7000329fb8`/`f_700032b640` | I |
| `0x7000d45cb0` | 529-op update over vector at `+0x148`, clears node `+0x38` | I |
| `0x7000d465c8` | increments `+0x184`, stores `x2` at `+0x220`, tail `f_7000d45cb0` | I |
| `0x7000d465f4` | for arg 1 or 5 calls `f_70000a7360` family, tail `f_7000d4ba20` | I |
| `0x7000d467c8` | tests the three bytes at `+0x160`..`+0x162`; when all are zero it calls `f_70002803f0` and tails f_7000... | I |
| `0x7000d468b8` | returns whether game field `+0x308` equals 2 | I |
| `0x7000d468dc` | slot-10 update: reads the pointer at `+0xfc0`, calls `f_700186d244`/`f_700186d294` and compares a float... | I |
| `0x7000d46cd8` | UI update on `+0xfc0` list, compares a float with 3.0 | I |
| `0x7000d47198` | combines `+0x177` flag with `x1` `+0x310` and `+0x32a` | I |
| `0x7000d471bc` | if `+0x128` is clear, virtual call through vtable `+0x58` | I |
| `0x7000d47220` | slot-11 handler: keeps `x1`/`x2`/`x3` in `x22`/`x21`/`x19` while calling `f_70000a82e0` and folds the `x24` test... | I |
| `0x7000d47544` | calls `f_70000a7fb0`, virtual vtable`+0x40`, stores `+0x136` | I |
| `0x7000d47660` | true when `f_7000d1e798` returns 1 and `+0x20` >= `x9` | I |
| `0x7000d476bc` | reads floats at `+0x710`->`+0x14` and selects between -1.0 and 1.0 | I |
| `0x7000d4783c` | calls `f_7000d476bc` and `f_7000658994` on the `+0xda0` object | I |
| `0x7000d478dc` | queries via `f_7000206094` and `f_7000202030`, reads result field | I |
| `0x7000d479a8` | clears the byte at `+0x168` and stores `x8` into the int at `+0x16c`; the write half of the `+0x168` acce... | I |
| `0x7000d479b8` | gated on `+0x165`/`+0x166`, compares field `+0xb` with `0x1f` | I |
| `0x7000d47c40` | reads vtable field `+0xc` and `+0x808` table, compares ids | I |
| `0x7000d47cd0` | logs HInning then stores `+0x20` and calls `f_7001824c18` | C |
| `0x7000d47d14` | tail-calls `f_7000d80688` with inverted flag from `+0x20` | I |
| `0x7000d47d50` | copies `+0x144` into `+0x18c` and `+0x19c`, calls `f_70000c3780` | I |
| `0x7000d47e5c` | queries `+0x128` owner via `f_7000d1f9b0` and returns bool | I |
| `0x7000d47ed0` | branches on `f_7000329fb8` result <= 3, returns 5 or 0 | I |
| `0x7000d47ff0` | checks bytes `+0x160`/`+0x161`/`+0x162` then calls `f_7000d45cb0` | I |
| `0x7000d480b4` | sets `+0x168`=1 and `+0x16c`=arg, tests `+0x144`/`+0x177` | I |
| `0x7000d48110` | 690-op routine taking min of `+0x198` and `x23` | I |
| `0x7000d48bd0` | gated on `+0x144`/`+0x177`, calls `f_70000c1230` and `f_70005e6b40` | I |
| `0x7000d48f30` | ORs bit 2 into each `0x9c`-stride entry counted by `+0xe5c` | I |
| `0x7000d48f80` | if `+0x1e0` empty, calls `f_70000c3780` with 5 and 6 | I |
| `0x7000d49010` | bails when `+0x19c` is empty, else queries `f_7000206020` | I |
| `0x7000d49170` | record lookup `+0x6a8+0x32a0` then `f_70000c44b0` with 6 | I |
| `0x7000d493a0` | logs Score: `%d` to `%d` then 193-op state update | C |
| `0x7000d49734` | returns early when `+0x18` <= 2 and `+0x128` clear | I |
| `0x7000d49920` | guarded lookup through `+0x818` testing byte `+0x164` | I |
| `0x7000d49a9c` | 4404-byte routine: 1064 ops, `f_70000bebe4` and `f_70000beca0` | I |
| `0x7000d4abd0` | reads `+0x148` node, validates fields `+0x8`/`+0x10` against `0x1c` | I |
| `0x7000d4ad30` | tests type `+0xbc` == 0xf and nested byte `+0x5` | I |
| `0x7000d4add0` | checks `f_7000329c38` result type 6 and byte `+0x10` | I |
| `0x7000d4ae90` | predicate combining `f_70013f843c` with `LD32[+0xbc]` | I |
| `0x7000d4aee0` | returns whether type is 6 and byte `+0x10` set | I |
| `0x7000d4af8c` | issues event `0x286` via `f_70005e8834` and `f_70005e6b40` | I |
| `0x7000d4afdc` | reads `+0x660` table field `+0xe0`, calls `f_70000c2edc` | I |
| `0x7000d4b280` | bails when arg > 9, else finds `+0x1d0` entry, calls `f_7000d4afdc` | I |
| `0x7000d4b3e0` | searches `0x9c`-stride array at `+0x22c` for value `x1` | I |
| `0x7000d4b430` | 302-op call with count `0x11` on the `+0xda0` object | I |
| `0x7000d4b934` | state setup calling `f_70002077d8`, stores flag `+0xe6c` | I |
| `0x7000d4ba20` | checks `+0x158` count then calls `f_7000d45cb0` | I |
| `0x7000d4bbbc` | sets `+0x14` to 2 when arg is 2 and current differs | I |
| `0x7000d4bc18` | advances inning counter `+0x20` then logs HInning | C |
| `0x7000d4bcc8` | predicate chain `f_700032c9c0`/`f_70000a77f0` then clears `+0x218` | I |
| `0x7000d4be3c` | returns `LD32[x0 + x1*16 + 0x190]` when `x1` <= 3 | I |
| `0x7000d4be58` | returns float at `x0` + `x1`*16 + `0x194` when `x1` <= 3 | I |
| `0x7000d4be70` | returns `+0x138`-indexed dword chosen by `f_7000d1e798` result | I |
| `0x7000d4be9c` | picks `f_7000d1e7b8` or `f_7000d1e798` from `+0x200` value and `x1` | I |
| `0x7000d4bec0` | tests `LD32[x0 + x1*4 + 0x12c]` > 0 | I |
| `0x7000d4bee0` | walks the array at `+0xd0` (count at `+0x120`) after `f_7000d80d60` and tails a release with `x3` = 3 (sl... | I |
| `0x7000d4c210` | a switch on the mode code in `x0` (compared with `0xdb` and `0x38`) that dispatches to the `f_7000d467c8`... | I |
| `0x7000d4c940` | walks the count at `+0x120` entries of 8 bytes from `+0xd0` and tails `f_70005e69d0` with `x2` = 0 (slot 13) | I |
| `0x7000d4cbf0` | sign-extends low byte, +1, bounds `0x13`, reads `+0xe04`, tail | I |
| `0x7000d4cc18` | 4-byte thunk: tail-jumps to `f_7000d80cd0`; two callers share this one entry point | I |
| `0x7000d4cc1c` | reads `+0x58` count and float `+0x50`, converts to int | I |
| `0x7000d4cc60` | getter: returns the byte at `+0x160`, the companion of the `+0x168` byte accessor (slot 8) | I |
| `0x7000d4cc68` | deleting-destructor thunk: a 4-byte body that tail-jumps to free (slot 1 of vtable `0x70021cfc98`) | I |
| `0x7000d4cc6c` | stores `x8 + 0xc88` + `0x10` as the pointer at `x0` and null at `x0+0x8` (an alias pair setter, slot 2) | I |
| `0x7000d4cc80` | zeroes both return registers, handing back a null pointer pair (slot 3) | I |
| `0x7000d4cc8c` | empty function, 5 lines: prologue and return only; slot 4 of vtable `0x70021cfc98` | I |
| `0x7000d4cc90` | adapter thunk: passes `x0` through as `x1` and tail-dispatches vtable slot `+0x20` of the object in `x2` | I |
| `0x7000d4ccac` | opens the "`GameSystem`" resource named at `x1 + 0x45`, reads it through `f_700054aab8`/`f_7000005b8c`... | C |
| `0x7000d4cd4c` | vtable slot 0 of `MainSystem`: pure tail call to `f_7000005bdc`, no work of its own | C |
| `0x7000d4cd50` | deleting destructor: calls `f_7000d4cd4c` then free | I |
| `0x7000d4cd74` | logs Full load time then calls the LoadingScreens_IG loader | C |
| `0x7000d4d070` | hid setup: `SetSupportedNpadStyleSet`(0) after `f_7000007b10` | C |
| `0x7000d4d088` | calls `f_7000006bc4` and then zeroes the 32-bit field at `+0x50` (a `MainSystem` reset step, slot 18) | I |
| `0x7000d4d0ac` | writes one 32-bit value into the globals at `+0x90` and at `+0x90+0xb5c`, calls `f_70005398c0` and tail... | I |
| `0x7000d4d164` | logs the Setting Online to `ONLINE_INGAME` transition and walks the object at `+0x198` between f_7000... | C |
| `0x7000d4d2e8` | 4-byte thunk at `MainSystem` slot 20: tail-jumps to `f_7000006cc0` with the arguments untouched | I |
| `0x7000d4d2ec` | builds the "`GAME_%s_%s`" identifier: two `f_7001824b74` lookups (9 and `0x61`) then snprintf (slot 21) | C |
| `0x7000d4d36c` | one-time (guard-initialised) loader that opens the file at `+0xc80` and reports "Failed to open %s"... | C |
| `0x7000d4d540` | parses the "`options`" and "`quirks`" sections under the "$(PLATFORM)" path, formatting keys with... | C |
| `0x7000d4db0c` | checks resource `0xbbbdd089` via `f_70005398c0`, compares with 6 | I |
| `0x7000d4db50` | initialises thread pools via TLS g_currentMemoryPool/g_currentGraphicsPool | C |
| `0x7000d4dc9c` | initialises the game-UI task object: zeroes `+0x58`, stores `0x1e` at `+0x60` and later the state 3 or... | I |
| `0x7000d4e0ac` | the "`Init Game UI Thread`" routine: sets up the memory and graphics pools and starts the game UI... | C |
| `0x7000d4e294` | reads byte `+0x1e` of `f_7000a6edc0` result | I |
| `0x7000d4e2c4` | loads the `+0x1e8` object, runs `f_7000d50928`, calls `f_7000592f30` | I |
| `0x7000d4e2f0` | empty function, 5 lines: prologue and return only; slot 28 of `MainSystem` vtable `0x70021cfcd0` | I |
| `0x7000d4e2f4` | fixed startup sequence: four subsystem calls in order (`x0` = `0x290` for the second) ending in a tai... | I |
| `0x7000d4e318` | guard-initialised creation of the player object ("CreatePlayer"), stored in the global at `+0xc80`... | C |
| `0x7000d4e560` | logs "`Kinematics::LoadAnimBin (%p)`" with sprintf and loads the animation bin through `f_70013869`... | C |
| `0x7000d4e950` | loads home umpire index array via Kinematics::`CreateLoadHomeUmpIndexArrayAnd` | C |
| `0x7000d4ea4c` | if `f_7001751d98` returns non-null, tail-calls `f_7001753720` on the result, otherwise returns straig... | I |
| `0x7000d4ea6c` | 4-byte thunk at `MainSystem` slot 56: tail-jumps to `f_7000d81d4c` for its three callers | I |
| `0x7000d4ea70` | virtual dispatch vtable`+0x1c0` then 683 ops, tail `f_7000d88b18` | I |
| `0x7000d4eaf4` | logs the Setting Online to `ONLINE_NOT` transition, clears the global at `+0x768` and releases the ob... | C |
| `0x7000d4ee20` | the `main` per-frame system update ("`main`"): reads and decrements the int at `+0x3e0` and walks t... | C |
| `0x7000d4f494` | multiplies the value from `f_700023978c` into float vector 0 and zeroes the float at `+0xc` and the o... | I |
| `0x7000d4f5a4` | loads the float at `+0xc` into v0 and tails `f_7000d88b18` after calling `f_700000b750` (slot 22) | I |
| `0x7000d4f5c8` | 1114-op scene setup gated on `+0xb70` object byte `+0x5a` | I |
| `0x7000d4f658` | combines the results of `f_7000007ec8` and `f_70000ab7f0` with the int at `+0xb74` into one boolean and... | I |
| `0x7000d4f6e0` | toggles the byte at `+0xc18` with the inverted byte from `+0x458` and sets the int at `+0x3e0` to 4 (sl... | I |
| `0x7000d4f710` | slot-42 update: virtual-calls its own slot `+0x20` then runs the render setup through `f_7000002a88`... | I |
| `0x7000d4fb5c` | returns 1 unless `f_70000ab7f0` reports busy while the counter at `+0xb74` is still below zero (a can... | I |
| `0x7000d4fb9c` | the eye-stereo right-camera pass: logs "`RightCamera (eyestereo)`" and submits through `f_700119d9`... | C |
| `0x7000d4fc4c` | swaps the render-state pointers at `+0x30` and `+0x40` inside the `"Render_BeforePlayers"` scope, then... | C |
| `0x7000d4fcf0` | reads the float at `+0x11c` of the render object at `[x0+0x30]+0x5f8`, scales it by a 0.5 constant an... | I |
| `0x7000d4fe4c` | chooses `0x438` or `0x870` from the int at `+0x10` (equal to 1) and passes it into the "Render_BeforePl... | C |
| `0x7000d4fee8` | the same `+0x30`/`+0x40` pointer swap as the slot-35 step plus a read of the render object's `+0x5f8` f... | I |
| `0x7000d4ffe8` | empty function, 5 lines: prologue and return only; slot 40 of `MainSystem` vtable `0x70021cfcd0` | I |
| `0x7000d4ffec` | fetches the global pointer at `+0x728` and tail-dispatches its vtable slot `+0x170` (slot 46) | I |
| `0x7000d50020` | getter: returns the byte at `+0x1e` of the `MainSystem` object (slot 45) | I |
| `0x7000d50030` | builds the controller debug overlay text: formats "`PAD %d:`" labels and the "`SELECT`" marker fr... | C |
| `0x7000d503ec` | the debug HUD draw: prints the pitch location/type and swing widget toggles and the "... | C |
| `0x7000d50928` | initialises subsystem from `+0xdc8`, `+0xd08` and `+0xd30` slots | I |
| `0x7000d50ab8` | thunk: loads `+0x1e8` field and tail-calls `f_7000d50ac8` | I |
| `0x7000d50ac8` | clears `+0xc`, calls `f_700058a9f0`/`f_700058a9e0` and `f_70005a1700` | I |
| `0x7000d50dac` | starts SPFX Dissolve effect, passing `0x3c`/`0x2d`/`0x1e` | C |
| `0x7000d50df0` | spawns SPFX Fade with seven forwarded arguments | C |
| `0x7000d50e94` | calls `f_70012f44a8` with 0.25/0.75/0.5 float arguments | I |
| `0x7000d50ee4` | when the pointer at `+0x80` is non-null, saves and restores the byte at `+0x574` around a call made t... | I |
| `0x7000d50fa4` | picks the "SPFX - Fade" or "SPFX - Dissolve" screen effect from the int at `+0x54` after a slot +0x... | C |
| `0x7000d510a4` | queries the object at `+0xb8` through vtable slot `+0x50` and folds that answer with a byte flag into... | I |
| `0x7000d51130` | returns 1 when the byte at `+0x12b` (base `+0x128` + 3) is non-zero (slot 53 predicate) | I |
| `0x7000d51148` | when `f_7000db13c8` succeeds and the count at `+0x10` is non-zero, compares the int at `+0x3c` plus one... | I |
| `0x7000d511cc` | takes `x2` as an optional flag, zeroes the stack slot at `sp+0x18` and starts the item walk with f_70... | I |
| `0x7000d51274` | empty function, 5 lines: prologue and return only; slot 49 of `MainSystem` vtable `0x70021cfcd0` | I |
| `0x7000d51278` | constant-return stub answering 1, shared by the `"LoadingScreens_IG"` loader path and one other caller | C |
| `0x7000d51280` | duplicates a string (max `0x3f` chars) into `+0xe08` | C |
| `0x7000d512c4` | duplicates a string into `+0xe10` with the same `0x3f` clamp | C |
| `0x7000d51308` | three-way predicate: needs the byte at `+0x27a`, `f_70000a7360`'s result and an examined value equal... | I |
| `0x7000d51354` | loads the pointer at `+0x970` and tails `f_7000d54ea4` on it (slot 8) | I |
| `0x7000d51364` | calls `f_70005e6830` for ids `0x61`/`0x65`, tail `f_700058a940` | I |
| `0x7000d51474` | range switch on `x0` (against `0x212` and `0x162`) that routes to the "SPFX - Fade" effect code and tai... | C |
| `0x7000d51748` | calls `f_70005e69d0` for ids `0x61` and `0x65` | I |
| `0x7000d51824` | empty function, 5 lines: prologue and return only; slot 31 of `MainSystem` vtable `0x70021cfcd0` | I |
| `0x7000d51828` | getter: returns the 64-bit field at `+0x90` (slot 6 of `MainSystem`) | I |
| `0x7000d51830` | empty function, 5 lines: prologue and return only; slot 52 of `MainSystem` vtable `0x70021cfcd0` | I |
| `0x7000d51834` | empty function, 5 lines: prologue and return only; slot 55 of `MainSystem` vtable `0x70021cfcd0` | I |
| `0x7000d51838` | empty function, 5 lines: prologue and return only; slot 58 of `MainSystem` vtable `0x70021cfcd0` | I |
| `0x7000d5183c` | empty function, 5 lines: prologue and return only; slot 59 of `MainSystem` vtable `0x70021cfcd0` | I |
| `0x7000d51840` | empty function, 5 lines: prologue and return only; slot 61 of `MainSystem` vtable `0x70021cfcd0` | I |
| `0x7000d51844` | returns the constant 1 from a 12-byte body that also holds one trap site (slot 62) | I |
| `0x7000d51850` | fills the "`GameSystem`" block at `+0x874` (clears its `+0x10` word, seeds float constants such as 0x... | C |
| `0x7000d51a10` | switch on id `0x12c`/`0x121`/`0x11e` dispatching two handlers | I |
| `0x7000d51a6c` | reads get_LiveGameStats and calls `f_700184aca0` | C |
| `0x7000d51c68` | handler calling get_LiveGameStats twice, then `f_700184aca0` | C |
| `0x7000d51e1c` | calls `f_70005e6830` for ids `0x11e`/`0x12c`/`0x121` on `+0x2a0` | I |
| `0x7000d51e74` | calls `f_70005e69d0` for ids `0x11e`/`0x12c`/`0x121` on `+0x2a0` | I |
| `0x7000d51ec0` | reads away_pitcher_num and live stats, calls `f_7001830398` | C |
| `0x7000d52100` | 200-op update via `f_700182e3d4` and `f_70017cef24` | I |
| `0x7000d52460` | allocates a `0xa88`-byte object and stores it at `+0x9e8` | I |
| `0x7000d52494` | constructor: sets vtable at `+0x0`, zeroes `+0xa78` and `+0xa80` | I |
| `0x7000d524cc` | destructor: releases `+0xa78`/`+0xa80` then calls `f_700136d4d0` | I |
| `0x7000d52514` | deleting destructor: calls `f_7000d524cc` then free | I |
| `0x7000d52538` | release routine: when `+0xa78` is set, clears `+0xa80` through `f_70018a9290` and returns the new point... | I |
| `0x7000d52570` | the counterpart: hands the pointer at `+0xa80` to `f_70018a9188` and then clears `+0xa80` (slot 29) | I |
| `0x7000d525a0` | picks `f_7000d1cd98` or `f_7000d1cd78` on the low bit of `x2`, then runs `f_70002059d0`/`f_700184abb4` with... | I |
| `0x7000d52640` | loads the pointer at `+0xb30` and tails `f_7000d6d108` on it (slot 31) | I |
| `0x7000d52650` | 12-byte tail call: passes the sub-object at `+0x998` to `f_700181a6bc` (slot 32) | I |
| `0x7000d5265c` | returns the constant 2 from an 8-byte body (slot 33 of the streamer vtable `0x70021cfee8`) | I |
| `0x7000d52664` | empty function, 5 lines: prologue and return only; slot 35 of the streamer vtable `0x70021cfee8` | I |
| `0x7000d52668` | empty function, 5 lines: prologue and return only; slot 0 of vtable `0x70021f5e98` | I |
| `0x7000d5266c` | returns 0 (slot 12 of the streamer vtable `0x70021cfee8`) | I |
| `0x7000d52674` | empty function, 5 lines: prologue and return only; slot 13 of the streamer vtable `0x70021cfee8` | I |
| `0x7000d52678` | setter: stores `x1` into the 64-bit buffer pointer at `+0xa78` (slot 27) | I |
| `0x7000d52680` | mode/UI setup calling `f_700184e4bc` and `f_7000d529c0` | I |
| `0x7000d529c0` | compares float at `+0x468` with epsilon via `f_70018c16b0` | I |
| `0x7000d52b1c` | stores value in `+0x4c8`/`+0x4d0` then virtual dispatch `+0x50` | I |
| `0x7000d52b68` | setter plus virtual call: stores `x1` at `+0x8` and the byte `x2` at `+0x18`, then tail-dispatches slot +... | I |
| `0x7000d52b7c` | copies 16-byte blocks between records at `+0x18`/`+0x38`/`+0x48` | I |
| `0x7000d53578` | copies record fields from `+0xa38` source into `+0x10` destination | I |
| `0x7000d53fcc` | writes `x1` into `+0xb80`[index], notifies `f_7000d543e0` | I |
| `0x7000d53ff0` | switch on arg`-0x25` (0..3) dispatching `f_7000d54070` | I |
| `0x7000d54070` | dispatch handler: `f_70005a1b80`, `f_70005e86c0`, `f_7001385a9c` | I |
| `0x7000d5422c` | returns field `+0x30` of object selected by arg`-0x25` | I |
| `0x7000d5428c` | returns field `+0x20` of object selected by arg`-0x25` | I |
| `0x7000d542ec` | calls `SetView` then writes the `+0xb80` slot | C |
| `0x7000d543b4` | stores `x1` into `+0x4c8`[flag], notifies `f_7000d543e0` | I |
| `0x7000d543e0` | the big record-list update at `+0x4e0`: advances the counter and clears the sign bit of the byte at... | I |
| `0x7000d54a8c` | indexes `+0x7d8` table with `x1` & `0x7f`, stride `0x790` | I |
| `0x7000d54bb4` | empty function, 5 lines: prologue and return only; slot 0 of vtable `0x70021d0030` | I |
| `0x7000d54bb8` | deleting-destructor thunk: a 4-byte body that tail-jumps to free (slot 1 of vtable `0x70021d0030`) | I |
| `0x7000d54bbc` | empty function, 5 lines: prologue and return only; slot 3 of vtable `0x70021d0030` | I |
| `0x7000d54bc0` | empty function, 5 lines: prologue and return only; slot 4 of vtable `0x70021d0030` | I |
| `0x7000d54bc4` | empty function, 5 lines: prologue and return only; slot 5 of vtable `0x70021d0030` | I |
| `0x7000d54bc8` | empty function, 5 lines: prologue and return only; slot 6 of vtable `0x70021d0030` | I |
| `0x7000d54bcc` | empty function, 5 lines: prologue and return only; slot 7 of vtable `0x70021d0030` | I |
| `0x7000d54bd0` | empty function, 5 lines: prologue and return only; slot 10 of vtable `0x70021d0030` | I |
| `0x7000d54bd4` | empty function, 5 lines: prologue and return only; slot 11 of vtable `0x70021d0030` | I |
| `0x7000d54bd8` | getter: returns the 32-bit field at `+0x10` of the record (slot 12) | I |
| `0x7000d54be0` | allocates `0x3ae0` bytes and constructs Camera via `f_7000d55fe8` | C |
| `0x7000d54c68` | destructor: calls `f_7000d54ce0` then free | I |
| `0x7000d54ce0` | destroys sub-objects at `+0x3310`/`+0x3260`/`+0x31d0` | I |
| `0x7000d54ddc` | unreachable trap stub, 1 `rt_udf` site in a 4-byte body; slot 1 of vtable `0x70021d00a8` never runs | I |
| `0x7000d54de0` | calls `f_70003f15d4` then virtual dispatch via `f_70003f1650` | I |
| `0x7000d54ea4` | stores byte flag at object`+0x8` -> `+0x1690` | I |
| `0x7000d54eb4` | vtable ctor: allocates `0xc00`-stride slots, calls `f_7000d64c90` | I |
| `0x7000d5516c` | virtual-calls slot `+0x48`, frees the object at `+0x8` through `f_70003f16b8`, then tails `f_7000d56140`... | I |
| `0x7000d551a0` | constructor zeroing `+0x28`/`+0x2c`/`+0x33` and writing 6 | I |
| `0x7000d551cc` | gated on the byte at `+0x28`: when set and the object at `+0x10` has a non-zero int at `+0x10`, sends i... | C |
| `0x7000d552a8` | the `x1`-flag variant of the phnet send: builds a `0x3d08` float constant and tails `f_7000d55364` on t... | C |
| `0x7000d55364` | the "`phnet`" packet builder: reads the object at `+0x760` and fills `0xc00` bytes through `f_70013089`... | C |
| `0x7000d55688` | checks state `+0x10` == 3 then dispatches `f_7000d5f184` | I |
| `0x7000d55768` | if `+0x1690` flag set, calls `f_7000d5628c`(1) | I |
| `0x7000d557f0` | calls `f_7000d56324` on `+0x10` then tests `+0x1690` | I |
| `0x7000d55838` | forwards `x1` to `f_7000d563a4` on `+0x10`, tests `+0x1690` | I |
| `0x7000d55888` | clears counter `+0x3ad0` on object and `+0x18` unit | I |
| `0x7000d558b0` | thunk: tail-calls `f_7000d562b4` on the `+0x10` object | I |
| `0x7000d558b8` | resets child via `f_7000d65518` then `f_7000d562b4`(1,1) | I |
| `0x7000d558f8` | second reset thunk: `f_7000d65518` then `f_7000d562b4`(1,1) | I |
| `0x7000d55938` | resets `+0x18` unit then tail-calls `f_700000bc00` | I |
| `0x7000d5599c` | selects `0xc00`-stride slot `+0x1808` then calls `f_70003f9f14` | I |
| `0x7000d559d8` | stores flag byte into current `0xc00`-stride slot and `+0x34` | I |
| `0x7000d559f0` | stores the byte `x1` at `+0x34` of the object at `x0` | I |
| `0x7000d559f8` | stores boolean at nested object field `+0x5a` | I |
| `0x7000d55a14` | resets via `f_7000d6550c` then tail-calls `f_7000d5a670` | I |
| `0x7000d55a58` | walks `x0+0x10` to a nested record, tests its `+0x30` byte, then tail-calls `f_7000d5a670` with the der... | I |
| `0x7000d55ae4` | returns whether nested `+0x10` object byte `+0x30` is nonzero | I |
| `0x7000d55b00` | predicate on state 4 and flags `+0x28`/`+0x2a` | I |
| `0x7000d55b48` | returns whether byte at `+0x278` is set | I |
| `0x7000d55b60` | tests state 3/4 and returns a masked bit | I |
| `0x7000d55bc4` | thunk: tail-calls `f_7000d5b1c4` on nested object | I |
| `0x7000d55bd8` | returns nested byte `+0x30` when state is 4 | I |
| `0x7000d55c14` | getter: returns the byte at `+0x30` of the record two pointer hops below `x0+0x10` | I |
| `0x7000d55c28` | checks state 2 and nested value in 5..7 | I |
| `0x7000d55c5c` | tests `f_7000d5b3c8`, otherwise tail-calls `f_7000d5e870` | I |
| `0x7000d55ca8` | returns `LD32[+0x28]` of nested object when state is 1 | I |
| `0x7000d55cd0` | camera choice: dispatches vtable`+0x68` with id `0x45` and warns through `f_70003f1bb0` when no qualifi... | C |
| `0x7000d55e08` | forwards camera lookup to `f_7000d55cd0`, the no-camera warning | C |
| `0x7000d55e20` | copies float pair `+0x140`/`+0x148` of current slot into `x1` | I |
| `0x7000d55e48` | copies float pair `+0x130`/`+0x138` of current slot into `x1` | I |
| `0x7000d55e70` | returns `+0x28` of the `+0xa40` slot, or zero | I |
| `0x7000d55e94` | returns float at `+0x4fc` of the slot object | I |
| `0x7000d55eb0` | vtable slot 2: compares a value fetched through `f_70003f1ad8` against zero and returns 0 or 1 | I |
| `0x7000d55edc` | vtable slot 3: runs `f_70003f1ad8` and `f_70003f4d88`, writes fields through `f_7000d65518`, returns 1 | I |
| `0x7000d55fd4` | empty function, 5 lines: prologue and return only; vtable `0x70021d00a8` slot 8 override | I |
| `0x7000d55fd8` | empty function, 5 lines: prologue and return only; vtable `0x70021d00a8` slot 9 override | I |
| `0x7000d55fdc` | constant stub: returns 0 in `x0`; vtable `0x70021d00a8` slot 10 | I |
| `0x7000d55fe4` | empty function, 5 lines: prologue and return only; vtable `0x70021d0108` slot 2 of 3 | I |
| `0x7000d55fe8` | constructs the "`Camera`" subsystem: zeroes `+0x8`/`+0x0`, inits sub-objects at `+0xab0` and `+0xb40`, cl... | C |
| `0x7000d560a4` | reallocates the `+0x10` array with operator new[]/free | I |
| `0x7000d56108` | stores `x2` in slot array then virtual call vtable`+0x10` | I |
| `0x7000d56140` | frees an array of entries counted by byte `+0x0` | I |
| `0x7000d56210` | iterates counted entries then virtual dispatch vtable `+0x28` | I |
| `0x7000d56268` | thunk: when the `+0x0` flag byte is set, tail-dispatches vtable`+0x20` on the object picked by the in... | I |
| `0x7000d5628c` | thunk like `0x7000d56268` but via vtable`+0x28`, forwarding `x1` masked to one bit | I |
| `0x7000d562b4` | compares `+0x10` with `x1` then virtual call vtable `+0x18` | I |
| `0x7000d56324` | early-out when counter `+0x3ad0` > 2, else compares `+0x10` | I |
| `0x7000d563a4` | decrements `+0x3ad0` and dispatches entry at stride `0x1390` | I |
| `0x7000d56460` | iterates units counted by byte `+0x0` | I |
| `0x7000d564b8` | constructor: calls `f_7000d52b1c`, zeroes `+0x28`/`+0x38`/`+0x48` | I |
| `0x7000d564f4` | empty function, 5 lines: prologue and return only; vtable `0x70021d0130` slot 0 | I |
| `0x7000d564f8` | deleting destructor: calls `f_7000d564f4` then free | I |
| `0x7000d5651c` | vtable slot 2 init body: after `f_7000d52b68` clears the pointer slots `+0xd0`, `+0xd8`, `+0xe0` and sets... | I |
| `0x7000d5666c` | vtable slot 3: zeroes `+0x38`/`+0x40`, sets the flag word reached from `+0x138` to 1, tail-calls f_7000... | I |
| `0x7000d566cc` | reads `+0x120` object and allocates via operator new | I |
| `0x7000d56a84` | stores two ints at `+0x1c`/`+0x20`, tail `f_7000d56460` | I |
| `0x7000d56ba8` | vtable slot 7 teardown: frees the `+0x48` buffer, clears the flag reached from `+0x128`, tail-calls f... | I |
| `0x7000d56c00` | installs pointer to global `+0x1a8` at object `+0x0` | I |
| `0x7000d56c30` | empty function, 5 lines: prologue and return only; vtable `0x70021d01a8` slot 0 | I |
| `0x7000d56c34` | deleting destructor: calls `f_7000d56c30` then frees this | I |
| `0x7000d56c58` | vtable slot 2 init body: zeroes the pointer/flag slots at `+0x1a0` through `+0x1d0` after calling f_7... | I |
| `0x7000d56ccc` | zeroes `+0x1c`..`+0x2c`, stores flag at `+0x38`, tail `f_7000d56d64` | I |
| `0x7000d56d18` | vtable slot 3: clamps the dword at `+0x14` of the `+0xb30` record into 1..10, stores it at `+0x38`, tai... | I |
| `0x7000d56d44` | bounds-checks index from global `+0xb30` (1..10), tail `f_7000d581b4` | I |
| `0x7000d56d64` | switches on the `+0x38` index (1..8) through the byte table at `+0xec0` and calls one of six handler... | I |
| `0x7000d56f1c` | vtable slot 4 tick: adds to the float at `+0x40`, range-checks `+0x38` to 1..8, runs six handlers and... | I |
| `0x7000d5707c` | switches on state `+0x3c` (6 or 3) to update handlers | I |
| `0x7000d57198` | state switch at `+0x3c` routes to `f_7000d6a288` and `f_7000d6cf78` | I |
| `0x7000d57330` | when state `+0x3c` is 1, sets label `0x5e33` at `+0x14` | I |
| `0x7000d574bc` | state-5 branch loads `+0x790` array and calls `f_7000d6a02c` | I |
| `0x7000d575f8` | state-7 branch writes label `0x5ec4` at `+0x14` | I |
| `0x7000d576c0` | reads two ints at `+0x18`/`+0x1c`, drives `f_7000d57ee8` update | I |
| `0x7000d57964` | handles states 2 and 4, storing label `0x5e34`, clearing `+0x10` | I |
| `0x7000d57a48` | vtable slot 7: dispatches vtable`+0x18` with `x1`=0 on the object at `+0xff0`, calls `f_70011a0338`, clea... | I |
| `0x7000d57a88` | formats string id `0x5e26` with int from `+0x550` into `+0x3c` | I |
| `0x7000d57b54` | formats string id `0x5e28` with int from `+0x550` into `+0x3c` | I |
| `0x7000d57c54` | stores label `0x5e28` at `+0x14`, formats via `+0x18` object | I |
| `0x7000d57d40` | stores label `0x5ec5` at `+0x14` and formats text into `+0x3c` | I |
| `0x7000d57dfc` | queries replay state via `f_7000d6dc28`/`f_7000d57ee8`, clears `+0x3c` | I |
| `0x7000d57ee8` | builds float angle 1.5708 into text row, tail `f_7000d542ec` | I |
| `0x7000d58090` | state-1 branch sets label `0x5e32` and emits a row | I |
| `0x7000d581b4` | state-1 branch sets label `0x5e34` and posts event `0x60` | I |
| `0x7000d582dc` | vtable slot 10: hands the `+0x530` and `+0x538` pointers to `f_70005e6830` with ids `0x264` and `0x60` | I |
| `0x7000d58324` | packs two bytes from `x1` into bitfield at `+0x34` | I |
| `0x7000d5834c` | copies three ints into `+0x1c`..`+0x24`, clears flag bit | I |
| `0x7000d58384` | vtable slot 11: releases the `+0x530` and `+0x538` pointers through `f_70005e69d0` with ids `0x264` and `0x60` | I |
| `0x7000d583b8` | destructor stub, 6 lines: tail-calls free on `x0`; one unreachable trap site | I |
| `0x7000d583c0` | reads global `+0x558`, installs pointer at `+0x0`, walks table | I |
| `0x7000d5844c` | vtable slot 3 setup: calls `f_70005e6b40` with `0x95`, writes 2 to `+0x908`, then runs `f_7000d1cd78` and... | I |
| `0x7000d58618` | sets label `0x64dc` then emits text through `f_7000d54a8c` | I |
| `0x7000d586d4` | vtable slot 4 tick: adds to the float at `+0x34`, range-checks `+0x10` to 1..7, runs six handlers, ta... | I |
| `0x7000d587fc` | virtual call via vtable`+0x148`, then branches on state `+0x10` | I |
| `0x7000d589c4` | virtual call vtable`+0x148` gates `f_700029b5c8` and `f_7000293424` | I |
| `0x7000d58aac` | virtual vtable`+0x148` then emits text and calls `f_7000d5a784` | I |
| `0x7000d58ba0` | publishes float 15.0 and calls `f_7000d59078`, `f_7000d5a9cc` | I |
| `0x7000d58c98` | tests a virtual flag through vtable`+0x148`, then runs `f_70016703f0`/`f_7001664f40` and tail-calls f_7... | I |
| `0x7000d58dc4` | tests flag at `+0x31c0+0x24` then runs two update tails | I |
| `0x7000d58f78` | vtable slot 7: branches on the `+0x10` state (8, 6, 5) and runs the matching update, then `f_700000b`... | I |
| `0x7000d59070` | vtable slot 8 override, 5 lines: tail-jumps to the shared `f_7000d52b7c` implementation | I |
| `0x7000d59074` | vtable slot 9 override, 5 lines: tail-jumps to the shared field-copy routine `f_7000d53578` | C |
| `0x7000d59078` | large replay-vault update calling `f_70000bd358` and `f_7000d59948` | I |
| `0x7000d59948` | large gated dispatcher: returns early unless `f_70000a7fa0` is true and (`f_70000a7260`-7) is below 9... | I |
| `0x7000d59e24` | tests whether a pointer falls in table range `0x197ca`+ | I |
| `0x7000d59e38` | bounds-checked int lookup in table at `+0xa8`, index <=`0x33` | I |
| `0x7000d59e5c` | compares input with `0xaf0e` and returns a bool | I |
| `0x7000d5a008` | forwards to two init calls, then tail `f_700027c760` | I |
| `0x7000d5a020` | computes float ratio then returns 0 or 1 from sign | I |
| `0x7000d5a05c` | clears `+0x30` when state `+0x10` equals 4, loops on float | I |
| `0x7000d5a168` | reads `+0x128` sub-object then calls `f_7000d20518` and helpers | I |
| `0x7000d5a524` | runs only when `f_70000ab040` is true and `f_70000a7fa0` false, then calls `f_70002803f0`, `f_700028cfa0`... | I |
| `0x7000d5a670` | tests flag `+0x30`, either returns early or emits a row | I |
| `0x7000d5a784` | when `f_70000a75a0` true, reads `+0xc00` object field `+0x8` | I |
| `0x7000d5a9cc` | virtual call via `+0x118` gates an update, returns 1 | I |
| `0x7000d5ab60` | switches on arg-1 (0..3) reading table via `+0xda8` | I |
| `0x7000d5adf0` | looks up index from `+0xc58`, emits row, calls `f_7000d1cd98` | I |
| `0x7000d5af90` | forwards flag to `f_70019c7c24` as `0x19` or `0x1d` | I |
| `0x7000d5afd0` | table lookup at `+0x178` for result of `f_700076c6b0` | I |
| `0x7000d5b008` | switch over 26 codes returning hashed label values | I |
| `0x7000d5b1c4` | range-checks an id against `0x1ae79`, returns 0 or 1 | I |
| `0x7000d5b3c8` | checks field `+0xa30+0x8` lies in table range `0x2ae1e` | I |
| `0x7000d5b3e8` | tests raw pointer against table range `0x2ae1e`..`0x2ae21` | I |
| `0x7000d5b3fc` | destructor: virtual calls vtable`+0x78` twice, then frees | I |
| `0x7000d5b4d8` | vtable slot 10: sends `f_70005e6830` ids `0x13f` and `0x171` for the `+0x590` object | I |
| `0x7000d5b520` | handles ids `0x171` and `0x13f`: runs `f_7000d5a05c`/`f_7000d59078` and loops on a virtual `+0xa8` call unt... | I |
| `0x7000d5b654` | vtable slot 11: releases the `f_70005e69d0` entries `0x13f` and `0x171` on the `+0x590` object | I |
| `0x7000d5b690` | destructor stub, 8 lines: tail-calls free on `x0`; three unreachable trap sites | I |
| `0x7000d5b6a0` | constructor stores 8 at `+0x38` and `+0x3c`, inits fields | I |
| `0x7000d5b758` | vtable slot 3: when `+0x10` is clear and `f_7001664f40` accepts, tail-dispatches vtable`+0x20` on the o... | I |
| `0x7000d5b7d4` | vtable slot 7 reset: clears `+0x74` and copies one value into both `+0x1c` and `+0x14`; two trap sites | I |
| `0x7000d5b7f0` | pickoff-runner actor's main update (5 KB body): reads `+0x688`, calls `f_7000d5cbc0`/`f_70018c16b0`/f_7... | I |
| `0x7000d5cbc0` | fills `+0x2c`/`+0x30` and drives update via `f_7000d5d604` | I |
| `0x7000d5d468` | queries `f_7001824b74` for value 6 then gathers five values | I |
| `0x7000d5d604` | stores `x1` at `+0x38` and runs six init helpers (`f_7000d5e904`, `f_70003f17d8`, `f_70003f9628`/630/658, f... | I |
| `0x7000d5d81c` | guards on `f_7000d5d468` then checks `f_7000d20e18` | I |
| `0x7000d5d94c` | builds bitmask 1<<field`+0x300` and calls `f_7000d5dd7c` | I |
| `0x7000d5db00` | gates on `f_7001664f40` and sets text row to `0x14` | I |
| `0x7000d5dc58` | sets state `+0x20` to 3 and posts event `0xb026` | I |
| `0x7000d5dd7c` | copies `+0x560` sub-object field `+0xe8` into `+0x44` | I |
| `0x7000d5ded4` | empty function, 5 lines: prologue and return only; vtable `0x70021d0310` slot 6 | I |
| `0x7000d5ded8` | vtable slot 10: registers `f_70005e6830` ids `0x60` and `0x61` and more on the `+0x608` object | I |
| `0x7000d5e04c` | id-range event handler (`0xe1`..`0x171` and small ids): switches and calls `f_7000d5b3e8`, `f_7000d438d4`... | I |
| `0x7000d5e744` | vtable slot 11: releases `f_70005e69d0` ids `0x60`, `0x61` and `0x2a3` on the `+0x608` object | I |
| `0x7000d5e870` | returns whether `+0xa30+0x8` lies in the `0x2ae1e` range | I |
| `0x7000d5e904` | state step sets mode 4 after `f_7000d5d468` and `f_70000aa6c0` | I |
| `0x7000d5ed24` | computes an angle with atanf for a measured text row | I |
| `0x7000d5f02c` | builds an entry with stride `0xc00` and calls `f_70003efdf0` | I |
| `0x7000d5f144` | maps a float to index `0x42-0x44` and reads table `+0x2a4` | I |
| `0x7000d5f184` | when `+0x1c` is `0x57` posts event `0xb026` with `+0xa30` data | I |
| `0x7000d5f1b4` | empty destructor override, 5 lines: tail-calls free; vtable `0x70021d0310` slot 1 | I |
| `0x7000d5f1b8` | vtable slot 2 init body: after `f_7000d52b68` clears `+0x20`, the `+0x2d` byte, `+0x34` and the `+0xf0` pair | I |
| `0x7000d5f24c` | vtable slot 10: registers `f_70005e6830` ids `0x38` and `0x61` and more on the `+0x618` object | I |
| `0x7000d5f3ac` | 3.9 KB replay-state routine calling `f_7000d1f640` and `f_7000202030` | I |
| `0x7000d602f0` | vtable slot 11: releases `f_70005e69d0` ids `0x38`, `0x61` and `0x2b6` on the `+0x618` object | I |
| `0x7000d6040c` | vtable slot 3: clears the two state bytes at `+0x2c` and `+0x2e` | I |
| `0x7000d60418` | vtable slot 7 reset: clears `+0x2c`, stores `0x100` at `+0x28` and rebuilds the `+0x20` buffer via f_7000... | I |
| `0x7000d60474` | vtable slot 4 update: skips unless the float at `+0xfc` is above zero, then runs six helpers incl.... | I |
| `0x7000d606f4` | 4.2 KB routine calling `f_70003488e0` and `f_70001551bc` | I |
| `0x7000d61794` | 13 KB state-machine body calling `f_70003488e0` and `f_70001551bc` | I |
| `0x7000d64b68` | virtual calls vtable`+0x78`/`+0x98`, then tail-forwards vtable`+0xb0` | I |
| `0x7000d64bc8` | virtual calls then tail-forwards through vtable`+0xa8` | I |
| `0x7000d64c88` | empty function, 5 lines: prologue and return only; vtable `0x70021d0388` slot 6 | I |
| `0x7000d64c8c` | empty destructor override, 5 lines: tail-calls free; vtable `0x70021d0388` slot 1 | I |
| `0x7000d64c90` | constructor zeroes fields and tail-calls `f_7000d64f64` | I |
| `0x7000d64cf8` | vtable slot 3: with `+0x1e8` live, clears `+0x78`, reads the `+0x630` record, runs `f_7001768370`/f_70017... | I |
| `0x7000d64e9c` | empty function, 5 lines: prologue and return only; vtable `0x70021d0400` slot 4 | I |
| `0x7000d64ea0` | empty function, 5 lines: prologue and return only; vtable `0x70021d0400` slot 6 | I |
| `0x7000d64ea4` | vtable slot 7: reads the `+0x1e8` pointer, works with a `0xc00` stride, calls `f_70003f098c`, `f_70005e6`... | I |
| `0x7000d64f60` | vtable slot 14 override, 5 lines: tail-jumps to `f_7000d64f64` | I |
| `0x7000d64f64` | large update reading `+0xa08` object with six helper calls | I |
| `0x7000d6542c` | adjustor thunk: subtracts `0x20` from `x0` and tail-jumps to `f_7000d64f64` | I |
| `0x7000d65434` | "`phnet`" vtable slot 15: bails on null `x1`, then binds the `+0xa08` object through `f_7000d559f0`, f_... | C |
| `0x7000d654fc` | adjustor thunk: subtracts `0x20` from `x0` and tail-jumps to the phnet slot 15 routine `f_7000d65434` | I |
| `0x7000d65504` | empty function, 5 lines: prologue and return only; vtable `0x70021d0400` slot 16 | I |
| `0x7000d65508` | empty function, 5 lines: prologue and return only; vtable `0x70021d04c8` slot 8 | I |
| `0x7000d6550c` | stores `x1` at `+0x2c` and the 64-bit `x2` at `+0x30` | I |
| `0x7000d65518` | stores `x1` at `+0x28`, zeroes `+0x2c` and stores `x2` at `+0x30` | I |
| `0x7000d65524` | vtable slot 13: reads the `+0x790` object, queries `f_7000d6d83c`/`f_7000d6d0a8`/`f_7000d6cfd8`/`f_7000d1e`... | I |
| `0x7000d65680` | vtable slot 17 predicate: only id `0x3eb` passes, then checks the `+0x790` object via `f_7000d6d80c`/f_... | I |
| `0x7000d65718` | second vtable's copy of the slot 17 predicate: same id`-0x3eb` gate and `+0x790` sub-state checks, re... | I |
| `0x7000d657b0` | vtable slot 19: resolves the `+0xb30` object via `f_7000d2cda4`, tests it with `f_7000d6d83c` and calls... | I |
| `0x7000d65854` | second vtable's copy of slot 19: same `f_7000d2cda4` / `+0xb30` / `f_7000d6d83c` test and `f_7001709b24`... | I |
| `0x7000d658f8` | vtable slot 20: gets the `+0xa30` pointer through `+0x8` and returns it plus `0x28` (or null) after f_7... | I |
| `0x7000d65964` | second vtable's copy of slot 20 with a `-0x18` this-adjustment on the `+0xa30` pointer lookup | I |
| `0x7000d659d0` | vtable slot 18: stores arg at `+0x1c`, calls `f_7000d65b74` | I |
| `0x7000d65b74` | reads descriptor word from `x3` and calls five d33c accessors | I |
| `0x7000d66024` | adjustor thunk: subtracts `0x20` from `x0` and tail-jumps to `f_7000d659d0` | I |
| `0x7000d6602c` | wrapper calling `f_7000d65b74` then posting event `0x163` | I |
| `0x7000d66064` | vtable slot 10: registers `f_70005e6830` ids `0x11e`, `0x122` and `0x163` on the `+0x648` object | I |
| `0x7000d66130` | switch on code `0x3f`/`0x61`/`0x6d`/`0x11d` returning `+0x20`/`+0x24` | I |
| `0x7000d66370` | vtable slot 11: releases `f_70005e69d0` ids `0x11e`, `0x122` and `0x163` for the `+0x648` object | I |
| `0x7000d6640c` | empty destructor override, 5 lines: tail-calls free; vtable `0x70021d0400` slot 1 | I |
| `0x7000d66410` | getter: returns the float at `+0x40` as v0 | I |
| `0x7000d66418` | getter: returns the float at `+0x44` as v0 | I |
| `0x7000d66420` | getter: returns the float at `+0x20` as v0 (adjusted-vtable partner of the `+0x40` getter) | I |
| `0x7000d66428` | getter: returns the float at `+0x24` as v0 (adjusted-vtable partner of the `+0x44` getter) | I |
| `0x7000d66430` | constructor zeroes fields, installs pointer from global `+0x510` | I |
| `0x7000d6647c` | destructor frees buffer at `+0x20` and reinstalls base pointer | I |
| `0x7000d664b8` | deleting destructor: calls `f_7000d6647c` then frees this | I |
| `0x7000d664dc` | allocates `0x50`-byte object and stores it at `+0x20` | I |
| `0x7000d66558` | vtable slot 3 reset: clears `+0x14`/`+0x30`/`+0x3d`/`+0x5c`, copies the `+0xa48` pair into `+0x44`, calls f_7... | I |
| `0x7000d665bc` | vtable slot 7: dispatches vtable`+0x18` with `x1`=0 on the `+0xff0` object, then calls `f_70011a0338` | I |
| `0x7000d66630` | vtable slot 4, 1.3 KB body: calls `f_70003e8730` twice, compares against `0x1b8d`, then `f_7001925d54`/... | I |
| `0x7000d66b5c` | gates on `f_70003e8730` and drives `f_7000d675e0`, `f_7000d6746c` | I |
| `0x7000d66dbc` | dispatches vtable`+0x18` with `x1`=0 on the `+0xff0` object, then walks six f_70011a03xx helpers plus f... | I |
| `0x7000d66ecc` | checks `f_700076ce78` result equals 6, then lays out text | I |
| `0x7000d6727c` | if `+0x30` set, adds floats and calls `f_7001925d54` | I |
| `0x7000d6746c` | stores value at `+0x30` and two flags at `+0x3d`/`+0x3e` | I |
| `0x7000d675e0` | 2.1 KB text-layout routine using `f_7001768370` and `f_700176629c` | I |
| `0x7000d67e2c` | resets `+0x30`/`+0x3d` and releases `+0x28` sub-object | I |
| `0x7000d67e60` | vtable slot 10: registers `f_70005e6830` ids `0x267` and `0x26e` on the `+0x680` object | I |
| `0x7000d67ea8` | handles codes `0x267`/`0x26e`, copies arg+4 into `+0x38` | I |
| `0x7000d67f00` | vtable slot 11: releases `f_70005e69d0` ids `0x267` and `0x26e` for the `+0x680` object | I |
| `0x7000d67f3c` | initialises a `0x150`-byte structure with memset and `0xff` | I |
| `0x7000d680f8` | empty function, 5 lines: prologue and return only; two callers (`0x7000d6b658`, `0x7000d71aa0`) | I |
| `0x7000d680fc` | forwards to `f_7000d68120` then tail-calls `f_7000d683ec` | I |
| `0x7000d68120` | resets `+0x40` and rebuilds a string through `f_700181c83c` | I |
| `0x7000d683ec` | registers handlers `0x61` and `0x6d`, then tail `f_7000d68730` | I |
| `0x7000d6872c` | tail-forward stub, 5 lines: jumps to `f_7000d68730` without touching the arguments | I |
| `0x7000d68730` | unregisters handlers `0x61`, `0x6d` and `0x29d` | I |
| `0x7000d689cc` | guards on `f_7000d68ae0` and state `+0x40`, then updates | I |
| `0x7000d68ae0` | state-machine step comparing `+0x194` with 2, calls `f_7000d69b14` | I |
| `0x7000d6931c` | range-checks state `+0x40` then builds a text row | I |
| `0x7000d69500` | sets float fields and dispatches on state `+0x40` | I |
| `0x7000d69608` | returns whether state `+0x40` is at least `0x1d` | I |
| `0x7000d69620` | maps state `+0x40` (5..10) through table at `+0x58d` | I |
| `0x7000d69760` | switch on state `+0x40` values 0xb..`0x10` via table `0x593` | I |
| `0x7000d69a20` | compares timer `+0x4c` with 0.0166 s and resets `+0x4` | I |
| `0x7000d69acc` | stores a 16-byte record at `+0x360` + index*`0x10` | I |
| `0x7000d69af4` | increments counter `+0x460` up to `0x10`, returns done flag | I |
| `0x7000d69b14` | clears flag bits at `+0x464` and syncs several subsystems | I |
| `0x7000d69c80` | iterates entries via `+0x6b8`, advancing index `+0x30c` | I |
| `0x7000d69e1c` | switch over 32 codes via table `+0x599`, returns byte `+0x168` | I |
| `0x7000d69fb0` | getter: returns the byte at `+0x168` | I |
| `0x7000d69fb8` | compares bytes `+0x6af` and `+0xd70` for an off-by-one | I |
| `0x7000d6a02c` | bounds-checked float read at `+0x348`+index*4, else -1.0f | I |
| `0x7000d6a04c` | reads float at `+0xd8` + index*`0x18`, defaults -1.0f | I |
| `0x7000d6a070` | reads float at `+0x150` + index*4, defaults -1.0f | I |
| `0x7000d6a090` | getter: returns the float at `+0x344` | I |
| `0x7000d6a098` | reads float from `+0x188` array when index below `+0x194` | I |
| `0x7000d6a0b8` | computes a float from flags `+0x1b4`, `+0x1b8` and `+0x1c8` | I |
| `0x7000d6a1a0` | inverse branch: float from flags `+0x1b4`, `+0x1b8`, `+0x1c8` | I |
| `0x7000d6a288` | reads float at `+0x60` + index*`0x18`, defaults -1.0f | I |
| `0x7000d6a2ac` | reads one of three floats at `+0x198` behind flag `+0x1a4` | I |
| `0x7000d6a2d0` | returns one of three bytes at `+0x195` + index | I |
| `0x7000d6a2f8` | ring-buffer slot lookup at `+0x31c` then reads field `+0x40` | I |
| `0x7000d6a31c` | getter: returns the 32-bit field at `+0x40` | I |
| `0x7000d6a324` | getter: returns the byte at `+0x3e8` of the caller-supplied pointer in `x8` | I |
| `0x7000d6a334` | empty function, 5 lines: prologue and return only; caller `0x70010a5488` | I |
| `0x7000d6a338` | 3.4 KB routine: calls `f_7000d6b560` first, then `f_7000d1cd98`/`f_700020584c`/`f_70014adf00`; branches o... | I |
| `0x7000d6b0b8` | returns cached `+0x228` or queries `f_70013a5118` when flag set | I |
| `0x7000d6b0dc` | bit test of mask `0x017d3c00` for codes below `0x19` | I |
| `0x7000d6b0f8` | index modulo 3 into int array at `+0x310` | I |
| `0x7000d6b11c` | index modulo 6 into int array at `+0x16c` | I |
| `0x7000d6b148` | reads floats `+0x224` and `+0x28`, calls `f_70017651d0` | I |
| `0x7000d6b208` | reads float at `+0x27c` + (index mod 6)*4 | I |
| `0x7000d6b234` | reads float at `+0x264` + (index mod 6)*4 | I |
| `0x7000d6b260` | counts `+0x14c` up to 9 then clears float `+0x2c0` | I |
| `0x7000d6b2fc` | reads float at `+0x234` + (index mod 6)*4 | I |
| `0x7000d6b328` | reads float at `+0x24c` + (index mod 6)*4 | I |
| `0x7000d6b354` | reads floats `+0x2b4` and `+0x2b8` after a mod-6 index | I |
| `0x7000d6b380` | getter: returns the float at `+0x2ac` | I |
| `0x7000d6b388` | getter: returns the float at `+0x2b0` | I |
| `0x7000d6b390` | getter: returns the float at `+0x2b4` | I |
| `0x7000d6b398` | getter: returns the float at `+0x2b8` | I |
| `0x7000d6b3a0` | writes double 32.0 at `+0xe4` and `+0x74` for a slot | I |
| `0x7000d6b3d0` | writes a block of tuning constants at `+0xa44` (zeroes `+0x10`, stores `0x4040`-built doubles at `+0xe4`/... | I |
| `0x7000d6b560` | acquires the drawing lock then tail-calls `f_70013a38d0` | I |
| `0x7000d6b574` | constructor installs vtable and inits `+0x530` buffers via `f_7000d67f3c` | I |
| `0x7000d6b658` | destructor releases `+0x560` buffer and the `+0x530` list | I |
| `0x7000d6b6c8` | deleting destructor via `f_7000d6b658` then free | I |
| `0x7000d6b6ec` | initialises replay subsystem: registers pointers, builds sub-objects | I |
| `0x7000d6b84c` | virtual call vtable`+0x20` then clears subsystem pointers | I |
| `0x7000d6b8a4` | calls `f_7000d6b8bc` then tail-calls `f_70013a3770` | I |
| `0x7000d6b8bc` | ORs two global flags and spawns `PuffSprite` sprites | I |
| `0x7000d6b994` | replay-frame step keyed on `+0x518` using `f_70013a6bac`/`f_70013a6238` | I |
| `0x7000d6bab8` | spawns replay/puff effects: gates on `f_700140ffb0`, calls `f_7000d69a20`, writes 1 to `+0x10f8` and 2... | I |
| `0x7000d6bd64` | decrements the `+0x1188` counter while non-negative, then runs `f_70013a6248`/`f_70013a6238`/`f_7000d69a`... | I |
| `0x7000d6c0b0` | draws replay UI: sets transforms then calls `f_7000d73a60` | I |
| `0x7000d6c2a8` | enables replay mode: sets `+0x518` to `0x200000002` | I |
| `0x7000d6c33c` | if `+0x528` set, rebuilds `+0x530` list then tail `f_70012d1dd0` | I |
| `0x7000d6c414` | clears `+0x541` and re-lays-out the replay UI rows | I |
| `0x7000d6c784` | turns replay off: clears `+0x520` and calls `ReplayOff` helper | C |
| `0x7000d6c8e8` | if `+0x528` set, rebuilds entries via `f_7000d704c0` and `f_7000d71518` | I |
| `0x7000d6caec` | toggle: when replay active rebuilds rows via `f_7000d6c33c` | I |
| `0x7000d6cbe0` | if replay active, calls `f_7000d73750` and the `ReplayOn` helper | C |
| `0x7000d6ccc0` | replay-off path calling `ReplayOff` then `f_7000d6c8e8` | C |
| `0x7000d6cdc4` | single-shot replay on: calls `ReplayOn` and rebuilds rows | C |
| `0x7000d6ce90` | reads key `+0x7b0` and enables replay when code is 2 | I |
| `0x7000d6cf44` | tail-calls `f_7000d73030` with mode 1 on `+0xf30` object | I |
| `0x7000d6cf58` | tail-forwards the global `+0xb60` object to `f_7000d73750` | I |
| `0x7000d6cf68` | tail-forwards the global `+0xb60` object to `f_7000d739c4` | I |
| `0x7000d6cf78` | reads setting `0x2020` then calls `f_7000d71274` | I |
| `0x7000d6cfd8` | reads setting `0x2020` then calls `f_7000d7126c` | I |
| `0x7000d6d034` | reads setting `0x2020` then calls `f_7000d71440` | I |
| `0x7000d6d0a8` | reads setting `0x2020` then calls `f_7000d71494` | I |
| `0x7000d6d108` | reads setting `0x2020` then calls `f_7000d7149c` | I |
| `0x7000d6d164` | reads setting `0x2020` then calls `f_7000d714a4` | I |
| `0x7000d6d1c0` | reads setting `0x2020` then calls `f_7000d714ac` | I |
| `0x7000d6d22c` | checks `+0x3e8` byte and `+0x529`, rebuilds UI via `f_7000d68120` | I |
| `0x7000d6d4c0` | tail-forward stub, 5 lines: jumps to `f_70013a61f8`; eight call sites share it | I |
| `0x7000d6d4c4` | tail-forward stub, 5 lines: jumps to `f_70013a6218`; eight call sites share it | I |
| `0x7000d6d4c8` | updates state then tail-forwards to `f_7000d71c60` with 1 | I |
| `0x7000d6d4fc` | guards on flag `+0xc48` then releases lock and redraws | I |
| `0x7000d6d524` | tail-forward stub, 5 lines: jumps to `f_70013a6238`; ten callers incl. `0x7000d56f1c` and `0x7000d574bc` | I |
| `0x7000d6d528` | tail-forward stub, 6 lines: jumps to `f_70013a6bac`; six callers and one unreachable trap site | I |
| `0x7000d6d530` | builds inning and outs status text from `+0x998` scores | I |
| `0x7000d6d65c` | empty function, 5 lines: prologue and return only; called from the swing-widget HUD update | I |
| `0x7000d6d660` | builds the debug HUD text with sprintf: "`Inning(%d) %d Outs %d Balls, %d Strikes`", "... | C |
| `0x7000d6d808` | tail-forward stub, 5 lines: jumps to `f_70013a6ad4`; four callers | I |
| `0x7000d6d80c` | predicate: returns 1 when the dword at `+0x51c` equals 4 | I |
| `0x7000d6d81c` | getter: returns the byte at `+0x3e8`; nine callers use it as a game-state test | I |
| `0x7000d6d82c` | getter: returns the byte at `+0x3f4` | I |
| `0x7000d6d83c` | predicate: replay enabled and flag `+0x3e8` is zero | I |
| `0x7000d6d85c` | forwards two ints to `f_70013a5130` under the drawing lock | I |
| `0x7000d6d888` | forwards one value to `f_70013a47d4` under the drawing lock | I |
| `0x7000d6d8ac` | creates a 4-entry buffer record with memset and `f_7000536690` | I |
| `0x7000d6d9fc` | advances a cursor at `+0x238` then reads several settings | I |
| `0x7000d6daa4` | logs the auto-hit and prepitch random tables: tests `f_7001656040` on `+0xea0`, then prints "... | C |
| `0x7000d6dbe4` | adds float fields `+0x10fc` and `+0x10ec` into `+0x10e0`/`+0xb68` | I |
| `0x7000d6dc28` | tail-forward stub, 5 lines: jumps to `f_70013a6c58`; three callers | I |
| `0x7000d6dc2c` | stores `x1` both at `+0x10e0` and at `+0xb68` | I |
| `0x7000d6dc40` | looks up `+0x10e0` via `f_7000d730c0`, returns -1 if missing | I |
| `0x7000d6dc7c` | predicate on mode `+0x1194` using `f_7000def924` | I |
| `0x7000d6dd28` | checks mode `+0x1194` equals 2 with `f_7000def924` result | I |
| `0x7000d6dd80` | when mode is 1 and `f_7000def924` true, calls `f_7000def934`(0) | I |
| `0x7000d6ddb4` | clears mode `+0x1194` and toggles focus sprite state | I |
| `0x7000d6ddfc` | predicate: returns 1 when the dword at `+0x1194` equals 4 | I |
| `0x7000d6de0c` | predicate: returns 1 when the dword at `+0x1194` equals 3 | I |
| `0x7000d6de1c` | predicate: returns 1 when the dword at `+0x1194` equals 7 | I |
| `0x7000d6de2c` | setter: clears the dword at `+0x1194` | I |
| `0x7000d6de34` | empty function, 5 lines: prologue and return only; vtable `0x70021d0598` slot 2 | I |
| `0x7000d6de38` | empty function, 5 lines: prologue and return only; vtable `0x70021d0598` slot 3 | I |
| `0x7000d6de3c` | empty function, 5 lines: prologue and return only; vtable `0x70021d0598` slot 4 | I |
| `0x7000d6de40` | empty function, 5 lines: prologue and return only; vtable `0x70021d0598` slot 5 | I |
| `0x7000d6de44` | initialises `0x1a28`-byte record: clears fields, sets type `0x1f680005` | I |
| `0x7000d6de74` | allocates `0x1a28` bytes, constructs record, stores it at `+0xb58` | I |
| `0x7000d6dec8` | vtable slot 8: clears `+0x2c` and sets the `+0x28` byte to 1 | I |
| `0x7000d6ded8` | vtable slot 9: clears `+0x2c` and sets the `+0x28` byte to 0 | I |
| `0x7000d6dee4` | vtable slot 11: clears the dword at `+0x1a20` | I |
| `0x7000d6deec` | empty function, 5 lines: prologue and return only; vtable `0x70021d05d8` slot 12 | I |
| `0x7000d6def0` | copies record fields at `+0xb58` when the record is active | I |
| `0x7000d6df50` | vtable slot 10: serialises record via `0x10`-byte memcpy | I |
| `0x7000d6e050` | vtable slot 26: compares the float at `+0x1a20` with zero and calls `f_70005e6b40` | I |
| `0x7000d6e170` | constant getter: returns 1 in `x0`; vtable `0x70021d05d8` slot 15 | I |
| `0x7000d6e178` | vtable slot 17: dispatches vtable`+0x18` with size constant `0x1a28` on `x2`, then calls `f_7000d6de44` i... | I |
| `0x7000d6e1c0` | vtable slot 16: memcpy then virtual dispatch to vtable`+0x10` | I |
| `0x7000d6e344` | vtable slot 18: resolves via `f_7000d6de44`, then compares the 16-bit field at `+0xa` with `0x1f68` and... | I |
| `0x7000d6e3b0` | unreachable trap stub, 8 lines: three `rt_udf` sites and no operations; vtable `0x70021d05d8` slot 0 | I |
| `0x7000d6e3c0` | walks the linked list at `x1+0x18` and sums `LD32[node+0x8]`*`0x530`, returning 0 when the list is empty | I |
| `0x7000d6e3f4` | empty destructor override, 5 lines: tail-calls free; vtable `0x70021d05d8` slot 1 | I |
| `0x7000d6e3f8` | constant stub: returns 0 (64-bit) in `x0`; vtable `0x70021d05d8` slot 2 | I |
| `0x7000d6e400` | constant stub: returns 0 in `x0`; vtable `0x70021d05d8` slot 3 | I |
| `0x7000d6e408` | setter: stores `x1` at `+0x10` | I |
| `0x7000d6e410` | empty function, 5 lines: prologue and return only; vtable `0x70021d05d8` slot 5 | I |
| `0x7000d6e414` | empty function, 5 lines: prologue and return only; vtable `0x70021d05d8` slot 6 | I |
| `0x7000d6e418` | vtable slot 7: zeroes the 16-byte pair at `+0x18` | I |
| `0x7000d6e420` | vtable slot 13: builds a range [`x1`, `x1`+`LD32[x1]`] when `+0x18` is live, then tail-dispatches vtable+... | I |
| `0x7000d6e4cc` | empty function, 5 lines: prologue and return only; vtable `0x70021d05d8` slot 14 | I |
| `0x7000d6e4d0` | constant stub: returns 0 in `x0`; vtable `0x70021d05d8` slot 19 | I |
| `0x7000d6e4d8` | constant stub: returns 0 in `x0`; vtable `0x70021d05d8` slot 20 | I |
| `0x7000d6e4e0` | constant stub: returns 0 (64-bit) in `x0`; vtable `0x70021d05d8` slot 21 | I |
| `0x7000d6e4e8` | converts the pointers at `+0x18` and `+0x20` into self-relative offsets in place | I |
| `0x7000d6e504` | converts the stored offsets at `+0x18` and `+0x20` back into absolute pointers (`x0` + offset) | I |
| `0x7000d6e520` | writes a self-relative offset at `+0x8` and a scaled 16-bit value at `x1+0x4` from the float multiply | I |
| `0x7000d6e56c` | thunk: reloads `x0` from `+0x10` and tail-dispatches vtable`+0x10` with `x3`=1; three trap sites | I |
| `0x7000d6e590` | allocates `0x420`-byte object, builds replay UI, registers handler | I |
| `0x7000d6e84c` | if `f_7001410340` non-null, sets a flag from `f_7000d1e7b8` | I |
| `0x7000d6e898` | constructor: clears `+0x8`, installs vtable, inits `+0x284` | I |
| `0x7000d6e8fc` | destructor clears `+0x18` then recurses on this`-0x10` | I |
| `0x7000d6e930` | adjustor thunk: subtracts `0x10` from `x0` and tail-jumps to the destructor `f_7000d6e8fc` | I |
| `0x7000d6e938` | deleting destructor via `f_7000d6e8fc` then frees this | I |
| `0x7000d6e95c` | deleting destructor on this`-0x10` via `f_7000d6e8fc` | I |
| `0x7000d6e984` | vtable slot 2: returns 0 unless the `+0x18` object has `+0x175` bit 6 set and a non-negative `+0x184`,... | I |
| `0x7000d6e9a8` | empty function, 5 lines: prologue and return only; vtable `0x70021d06c8` slot 72 | I |
| `0x7000d6e9ac` | empty function, 5 lines: prologue and return only; vtable `0x70021d0920` slot 2 of 3 | I |
| `0x7000d6e9b0` | vtable slot 32: forwards the `+0x18` object to `f_70016617c0` | I |
| `0x7000d6e9b8` | getter: returns `LD64[+0x18]+0x560` plus `0xb0`, the sub-object's field block | I |
| `0x7000d6e9c8` | vtable slot 25: calls `f_7001661328`, indexes the result by `LD32[+0x184]` and tail-calls `f_700165f26`... | I |
| `0x7000d6ea00` | vtable slot 26: gates on `f_7001664f40`, then reads `+0x560`, calls `f_7001481088`/`f_7001661328`, adds a... | I |
| `0x7000d6eb14` | vtable slot 60: resolves via `f_70016703f0`, then `f_7001481088`/`f_7001661328`/`f_7001660160` and return... | I |
| `0x7000d6ebac` | vtable slot 23: forwards the `+0x560` sub-object to `f_70014810ac` | I |
| `0x7000d6ebb8` | vtable slot 16: forwards the `+0x560` sub-object to `f_7001481088` | I |
| `0x7000d6ebc4` | vtable slot 17: forwards the `+0x560` sub-object to `f_7001481090` | I |
| `0x7000d6ebd0` | vtable slot 19: sets the flag byte `+0xf0` of the `+0x560` object and copies four 64-bit fields from... | I |
| `0x7000d6ec24` | vtable slot 22: forwards the `+0x560` sub-object to `f_7001481704` | I |
| `0x7000d6ec30` | vtable slot 37: returns 1.0 or 0.0 depending on whether `LD8[LD64[+0xd68]+0x30`] equals zero | I |
| `0x7000d6ec50` | getter: returns the 32-bit field at `+0x398` of the `+0x18` object | I |
| `0x7000d6ec5c` | vtable slot 70: tail-calls `f_7001668e28` on the `+0x18` object's `+0x350` pointer when it is live | I |
| `0x7000d6ec70` | argument-swapping thunk: puts `x2` into `x1` and the old `x1` into `x2`, then tail-calls `f_7001669a00` | I |
| `0x7000d6ec84` | vtable slot 27: calls `f_7001660900` with an out-parameter initialised to 0 and returns the written... | I |
| `0x7000d6ecb0` | vtable slot 28: when the `+0x18` object exists, calls `f_7001660900` with an out-parameter and f_7001... | I |
| `0x7000d6ed8c` | vtable slot 29: rebuilds `+0x18` sub-object with memset and memcpy | I |
| `0x7000d6f074` | vtable slot 30: tail-calls `f_7001660e30` on `x0+0x284` | I |
| `0x7000d6f07c` | vtable slot 5: predicate combining `f_7001664f40` with a non-null `+0x350` pointer of the `+0x18` object | I |
| `0x7000d6f0c8` | setter: stores the byte `x1` at `+0x60` of the `+0x560` sub-object | I |
| `0x7000d6f0d8` | predicate: returns 1 when the dword at `+0x300` of the `+0x18` object equals 4 | I |
| `0x7000d6f0ec` | getter: returns `LD32[+0x25c]` of the `+0x350` record when it is non-null | I |
| `0x7000d6f108` | returns the `+0x3b0` float when the `+0x350` record exists, else the `+0x3ac` value or the `+0x3cc`/`+0x3b`... | I |
| `0x7000d6f148` | getter: returns the `+0x3b4` float when the `+0x350` record exists, otherwise 0.0 | I |
| `0x7000d6f164` | vtable slot 13: combines the `+0x300` state with the `+0x30c` flags and returns a scaled float | I |
| `0x7000d6f1a8` | vtable slot 14: forwards the `+0x18` object to `f_7001662598` | I |
| `0x7000d6f1b0` | vtable slot 38: forwards the `+0x18` object to `f_7001666588` | I |
| `0x7000d6f1b8` | constructor installs vtable, zeroes `+0x20`/`+0x30`, deep body | I |
| `0x7000d6f1f4` | thunk: if the `+0x10` pointer is live, tail-dispatches vtable`+0x10` on it | I |
| `0x7000d6f20c` | vtable slot 5: returns 1 only when the `+0x10` object's `+0x1a0` byte is clear, `+0x1b4` is 1 and `+0x28`... | I |
| `0x7000d6f250` | vtable slot 48: returns 0 when the `+0x1a0` byte is set, otherwise queries the `+0x10` object through... | I |
| `0x7000d6f2ec` | getter: returns the byte at `+0x1a0` of the `+0x10` object | I |
| `0x7000d6f2f8` | vtable slot 50: tail-calls `f_700148a48c` on the `+0x10` object | I |
| `0x7000d6f300` | predicate: returns 1 when the 16-bit field at `+0x472` of the `+0x10` object is non-zero | I |
| `0x7000d6f314` | getter: returns the float at `+0x474` of the `+0x10` object | I |
| `0x7000d6f320` | setter: clears the 16-bit `+0x472` and the 32-bit `+0x474` of the `+0x10` object | I |
| `0x7000d6f330` | getter: returns `LD32[+0x25c]` of the `+0x280` record when it is non-null | I |
| `0x7000d6f34c` | getter: returns `LD32[+0x258]` of the `+0x280` record when it is non-null (partner of the `+0x25c` getter) | I |
| `0x7000d6f368` | getter: returns the byte at `+0x2b0` of the `+0x10` object | I |
| `0x7000d6f374` | predicate: calls `f_7001674708` and returns 1 when the `+0x1b0` dword of the result is non-zero | I |
| `0x7000d6f394` | vtable slot 40: tail-calls `f_7001488a98` when `+0x1b4` and `+0x280` are both non-zero, else returns 0 | I |
| `0x7000d6f3b4` | predicate: returns 1 when `LD32[+0x1b4]` of the `+0x10` object equals 4 (slot 67 copy) | I |
| `0x7000d6f3c8` | predicate: returns 1 when `LD32[+0x1b4]` of the `+0x10` object equals 4 (slot 66 copy) | I |
| `0x7000d6f3dc` | vtable slot 42: tail-calls `f_700148abb0` on the `+0x10` object | I |
| `0x7000d6f3e4` | reads `x1`'s `+0x104` flag bit `0x10`, builds `+0x2b0`/`+0x10` pointers from `x1+0x248`, calls `f_700137f4b8` a... | I |
| `0x7000d6f450` | vtable slot 41, 1 KB body: compares the `+0x280` pointer with `x1`, then runs six f_70013xxxx helpers... | I |
| `0x7000d6f868` | vtable slot 53: tail-calls `f_7001385fc8` on the `+0x280` pointer of the `+0x10` object when it is live | I |
| `0x7000d6f87c` | getter: returns the 64-bit field at `+0x2b8` of the `+0x10` object | I |
| `0x7000d6f888` | returns 1 when the impl at `+0x10` has byte `+0x1a0` set and the byte `+0x4d9` of its `+0x68` object is n... | I |
| `0x7000d6f8b4` | forwarding thunk: loads the impl pointer at `+0x10` and tail-calls `f_70014837a0` on it | I |
| `0x7000d6f8bc` | forwarding thunk: loads the impl pointer at `+0x10` and tail-calls `f_7001483888` on it | I |
| `0x7000d6f8c4` | forwarding thunk: loads the impl pointer at `+0x10` and tail-calls `f_700148583c` on it | I |
| `0x7000d6f8cc` | forwarding thunk: loads the impl pointer at `+0x10` and tail-calls `f_7001486b74` on it | I |
| `0x7000d6f8d4` | returns the pointer held at `+0x170` of the impl object found at `+0x10` | I |
| `0x7000d6f8e0` | returns the address of the `+0x1c0` sub-object inside the impl at `+0x10` | I |
| `0x7000d6f8ec` | passes the impl pointer at `+0x10` to `f_70014888e8` with `x4` = 0 and a zeroed vector register | I |
| `0x7000d6f8fc` | returns the 32-bit value at `+0x1a8` of the impl object in v0 (single-precision field getter) | I |
| `0x7000d6f908` | forwarding thunk: loads the impl pointer at `+0x10` and tail-calls `f_7001483790` on it | I |
| `0x7000d6f910` | virtual thunk: loads the impl at `+0x10` and tail-dispatches its own vtable slot `+0x48` with a zero... | I |
| `0x7000d6f924` | forwarding thunk: loads the impl pointer at `+0x10` and tail-calls `f_70014857b4` on it | I |
| `0x7000d6f92c` | sets impl byte `+0x1ad` = 1 and copies `x1`'s `+0x20`..`+0x38` quad into the impl at `+0xd0`..`+0xe8` | I |
| `0x7000d6f97c` | copies four 16-byte vectors from `x1` (`+0x0`,`+0x10`,`+0x20`,`+0x30`) into the impl at `+0x70`,`+0x80`,`+0x90`,+... | I |
| `0x7000d6f9a4` | writes `x1` into the 32-bit field `+0x1b0` of the impl object at `+0x10` | I |
| `0x7000d6f9b0` | clears the flag byte `+0x1ad` of the impl object at `+0x10` | I |
| `0x7000d6f9bc` | returns the address of the `+0xb0` sub-object inside the impl at `+0x10` | I |
| `0x7000d6f9c8` | returns the address of the `+0x70` sub-object inside the impl at `+0x10` | I |
| `0x7000d6f9d4` | forwarding thunk: loads the impl pointer at `+0x10` and tail-calls `f_700148364c` on it | I |
| `0x7000d6f9dc` | maps the float argument in v0 to a 0/1/2 tier and stores it at `+0x60` of the impl object | I |
| `0x7000d6fa00` | virtual thunk: reloads the impl at `+0x10` and tail-dispatches its vtable slot `+0x10` | I |
| `0x7000d6fa10` | returns 1 when `+0x1b4` is set; otherwise indexes the `0x140`-byte record array at `+0x3d0` and tail-ca... | I |
| `0x7000d6fa60` | forwarding thunk: loads the impl pointer at `+0x10` and tail-calls `f_700148ac30` on it | I |
| `0x7000d6fa68` | constructor sets two 1.0f floats at `+0x18` and `+0x20` | I |
| `0x7000d6fa90` | returns 1 when the impl pointer at `+0x10` is non-null (null check of the impl) | I |
| `0x7000d6faa0` | returns 1 when the impl's 32-bit state field `+0x60` equals 1 | I |
| `0x7000d6fab4` | virtual thunk: loads the impl at `+0x10` and tail-dispatches impl vtable slot `+0x20` | I |
| `0x7000d6fac4` | forwarding thunk: loads the impl pointer at `+0x10` and tail-calls `f_700147f390` on it | I |
| `0x7000d6facc` | forwarding thunk: loads the impl pointer at `+0x10` and tail-calls `f_700147f3a8` on it | I |
| `0x7000d6fad4` | virtual thunk: loads the impl at `+0x10` and tail-dispatches impl vtable slot `+0x18` | I |
| `0x7000d6fae4` | slot 39: only when state `+0x60` is 1 and impl`+0x88` exists, calls `f_700135359c`, `f_7001712b70` and f_... | I |
| `0x7000d6fbb4` | empty function, 4-byte body: pure-virtual placeholder in slot 23 of vtable `0x70021d0b98` | I |
| `0x7000d6fbb8` | forwarding thunk: loads the impl pointer at `+0x10` and tail-calls `f_700147f1a0` on it | I |
| `0x7000d6fbc0` | virtual thunk: loads the impl at `+0x10` and tail-dispatches impl vtable slot `+0x28` | I |
| `0x7000d6fbd0` | returns 1 only when state `+0x60` is 2 and the float at `+0x54` is exactly 0.5 | I |
| `0x7000d6fbfc` | constructor installs vtable and clears byte `+0x60` | I |
| `0x7000d6fc1c` | returns 1 when the impl at `+0x10` exists and its byte `+0x301` differs from 1, else 0 | I |
| `0x7000d6fc3c` | slot 45: only when bit 31 of `x1` is clear, calls `f_70017651d0`(`x2`) and reads `+0x10` of the returned... | I |
| `0x7000d6fc78` | caches the impl's byte `+0x312` into this`+0x60`, writing 0 when the impl is null | I |
| `0x7000d6fc90` | returns the 32-bit field `+0x25c` reached through impl`+0x308` and `+0xe58`, 0 when a link is null | I |
| `0x7000d6fcb4` | returns 1 on every path: the comparison of impl byte `+0x301` with 1 is overwritten by the trailing... | I |
| `0x7000d6fcd4` | slot 15: tail-calls `f_7001713bb8` with the impl's `+0x308`/`+0x10c0` object, passing `x1` = 0 or this+0x... | I |
| `0x7000d6fd10` | returns the 32-bit field `+0x258` reached through impl`+0x308` and `+0xe58` | I |
| `0x7000d6fd34` | copies eight 64-bit fields from `x1` (`+0x0` to `+0x38`) into this (`+0x20` to `+0x58`) | I |
| `0x7000d6fd78` | virtual thunk: when impl`+0x308` is non-null, tail-dispatches impl vtable slot `+0x38`; otherwise ret... | I |
| `0x7000d6fd9c` | slot 39: calls `f_700135359c` on impl`+0x308`/`+0xe58+0x10` with `x1` = 6, then `f_7001712b70` and `f_70013e`... | I |
| `0x7000d6fe08` | slot 25: same `+0xe58` lookup with `x1` = 6, calling `f_700135359c` then `f_7001712b70` and returning `x0` | I |
| `0x7000d6fe6c` | constant stub: returns 0 from slot 3 of the 73-slot vtable `0x70021d06c8` | I |
| `0x7000d6fe74` | constant stub: returns 0 from slot 4 of vtable `0x70021d06c8` | I |
| `0x7000d6fe7c` | constant stub: returns 0 from slot 6 of vtable `0x70021d06c8` | I |
| `0x7000d6fe84` | returns the floating constant 0.0 in v0 from slot 7 of vtable `0x70021d06c8` | I |
| `0x7000d6fe8c` | empty function, 4-byte body: slot 8 of vtable `0x70021d06c8` has no operations | I |
| `0x7000d6fe90` | constant stub: returns a null pointer from slot 18 of vtable `0x70021d06c8` | I |
| `0x7000d6fe98` | constant stub: returns a null pointer from slot 20 of vtable `0x70021d06c8` | I |
| `0x7000d6fea0` | empty function, 4-byte body: slot 21 of vtable `0x70021d06c8` does nothing | I |
| `0x7000d6fea4` | returns three zero vectors in v0, v1 and v2 from slot 31 of vtable `0x70021d06c8` | I |
| `0x7000d6feb4` | constant stub: returns 1 from slot 33 of vtable `0x70021d06c8` | I |
| `0x7000d6febc` | empty function, 4-byte body: slot 34 of vtable `0x70021d06c8` does nothing | I |
| `0x7000d6fec0` | empty function, 4-byte body: slot 35 of vtable `0x70021d06c8` does nothing | I |
| `0x7000d6fec4` | empty function, 4-byte body: slot 36 of vtable `0x70021d06c8` does nothing | I |
| `0x7000d6fec8` | empty function, 4-byte body: slot 39 of vtable `0x70021d06c8` does nothing | I |
| `0x7000d6fecc` | constant stub: returns 0 from slot 40 of vtable `0x70021d06c8` | I |
| `0x7000d6fed4` | empty function, 4-byte body: slot 41 of vtable `0x70021d06c8` does nothing | I |
| `0x7000d6fed8` | constant stub: returns 0 from slot 42 of vtable `0x70021d06c8` | I |
| `0x7000d6fee0` | empty function, 4-byte body: slot 43 of vtable `0x70021d06c8` does nothing | I |
| `0x7000d6fee4` | constant stub: returns 0 from slot 44 of vtable `0x70021d06c8` | I |
| `0x7000d6feec` | empty function, 4-byte body: slot 45 of vtable `0x70021d06c8` does nothing | I |
| `0x7000d6fef0` | constant stub: returns 0 from slot 46 of vtable `0x70021d06c8` | I |
| `0x7000d6fef8` | empty function, 4-byte body: slot 47 of vtable `0x70021d06c8` does nothing | I |
| `0x7000d6fefc` | constant stub: returns 0 from slot 48 of vtable `0x70021d06c8` | I |
| `0x7000d6ff04` | constant stub: returns 0 from slot 49 of vtable `0x70021d06c8` | I |
| `0x7000d6ff0c` | constant stub: returns 0 from slot 50 of vtable `0x70021d06c8` | I |
| `0x7000d6ff14` | constant stub: returns 0 from slot 51 of vtable `0x70021d06c8` | I |
| `0x7000d6ff1c` | empty function, 4-byte body: slot 52 of vtable `0x70021d06c8` does nothing | I |
| `0x7000d6ff20` | constant stub: returns a null pointer from slot 53 of vtable `0x70021d06c8` | I |
| `0x7000d6ff28` | constant stub: returns a null pointer from slot 54 of vtable `0x70021d06c8` | I |
| `0x7000d6ff30` | empty function, 4-byte body: slot 55 of vtable `0x70021d06c8` does nothing | I |
| `0x7000d6ff34` | returns the floating constant 0.0 in v0 from slot 56 of vtable `0x70021d06c8` | I |
| `0x7000d6ff3c` | empty function, 4-byte body: slot 57 of vtable `0x70021d06c8` does nothing | I |
| `0x7000d6ff40` | empty function, 4-byte body: slot 58 of vtable `0x70021d06c8` does nothing | I |
| `0x7000d6ff44` | empty function, 4-byte body: slot 59 of vtable `0x70021d06c8` does nothing | I |
| `0x7000d6ff48` | empty function, 4-byte body: slot 62 of vtable `0x70021d06c8` does nothing | I |
| `0x7000d6ff4c` | empty function, 4-byte body: slot 63 of vtable `0x70021d06c8` does nothing | I |
| `0x7000d6ff50` | empty function, 4-byte body: slot 64 of vtable `0x70021d06c8` does nothing | I |
| `0x7000d6ff54` | constant stub: returns 0 from slot 65 of vtable `0x70021d06c8` | I |
| `0x7000d6ff5c` | constant stub: returns 0 from slot 66 of vtable `0x70021d06c8` | I |
| `0x7000d6ff64` | constant stub: returns 0 from slot 67 of vtable `0x70021d06c8` | I |
| `0x7000d6ff6c` | constant stub: returns 0 from slot 68 of vtable `0x70021d06c8` | I |
| `0x7000d6ff74` | constant stub: returns 1 from slot 71 of vtable `0x70021d06c8` | I |
| `0x7000d6ff7c` | deleting-destructor slot: tail-calls free on the pointer in `x0` with no body of its own | C |
| `0x7000d6ff80` | constant stub: returns 0 from slot 9 of vtable `0x70021d0948` | I |
| `0x7000d6ff88` | returns the floating constant 0.0 in v0 from slot 11 of vtable `0x70021d0948` | I |
| `0x7000d6ff90` | returns the floating constant 0.0 in v0 from slot 12 of vtable `0x70021d0948` | I |
| `0x7000d6ff98` | returns the floating constant 0.0 in v0 from slot 13 of vtable `0x70021d0948` | I |
| `0x7000d6ffa0` | empty function, 4-byte body: slot 15 of vtable `0x70021d0948` does nothing | I |
| `0x7000d6ffa4` | empty function, 4-byte body: slot 25 of vtable `0x70021d0948` does nothing | I |
| `0x7000d6ffa8` | re-initialises the `0x40`-byte structure at `x1`: zeroes `+0x4`/`+0xc`/`+0x18`/`+0x2c`/`+0x34` and stamps `x8` at... | I |
| `0x7000d6ffd4` | constant stub: returns 0 from slot 27 of vtable `0x70021d0948` | I |
| `0x7000d6ffdc` | constant stub: returns 0 from slot 28 of vtable `0x70021d0948` | I |
| `0x7000d6ffe4` | constant stub: returns 0 from slot 29 of vtable `0x70021d0948` | I |
| `0x7000d6ffec` | empty function, 4-byte body: slot 30 of vtable `0x70021d0948` does nothing | I |
| `0x7000d6fff0` | returns the floating constant 1.0 in v0 from slot 37 of vtable `0x70021d0948` | I |
| `0x7000d6fff8` | returns three zero vectors in v0, v1 and v2 from slot 38 of vtable `0x70021d0948` | I |
| `0x7000d70008` | returns 1 when the 32-bit field `+0x30` of this is nonzero | I |
| `0x7000d70018` | writes the low bit of `x1` into the 32-bit field `+0x30` of this | I |
| `0x7000d70024` | returns the three 32-bit values at `+0xa48`, `+0xa4c` and `+0xa50` of `x8` in v0, v1 and v2 | I |
| `0x7000d70038` | re-initialises the same `0x40`-byte structure as slot 26, here through `x5`: zeroes `+0x4`/`+0xc`/`+0x18`/+... | I |
| `0x7000d70064` | constant stub: returns 0 from slot 69 of vtable `0x70021d0948` | I |
| `0x7000d7006c` | constant stub: returns 0 from slot 70 of vtable `0x70021d0948` | I |
| `0x7000d70074` | constant stub: returns the class tag 2 from slot 71 of vtable `0x70021d0948` | I |
| `0x7000d7007c` | deleting-destructor slot: tail-calls free on `x0` for vtable `0x70021d0b98` | C |
| `0x7000d70080` | constant stub: returns a null pointer from slot 16 of vtable `0x70021d0b98` | I |
| `0x7000d70088` | empty function, 4-byte body: slot 17 of vtable `0x70021d0b98` does nothing | I |
| `0x7000d7008c` | empty function, 4-byte body: slot 19 of vtable `0x70021d0b98` does nothing | I |
| `0x7000d70090` | empty function, 4-byte body: slot 32 of vtable `0x70021d0b98` does nothing | I |
| `0x7000d70094` | constant stub: returns the class tag 3 from slot 71 of vtable `0x70021d0b98` | I |
| `0x7000d7009c` | empty function, 4-byte body: slot 0 of vtable `0x70021d0948`, the base destructor placeholder, has... | I |
| `0x7000d700a0` | deleting-destructor slot: tail-calls free on `x0` for vtable `0x70021d0de8` | C |
| `0x7000d700a4` | empty function, 4-byte body: slot 23 of vtable `0x70021d0de8` does nothing | I |
| `0x7000d700a8` | returns the byte at `+0x60` of this, the flag cached by slot 43 | I |
| `0x7000d700b0` | constant stub: returns 1 from slot 68 of vtable `0x70021d0de8` | I |
| `0x7000d700b8` | constant stub: returns the class tag 4 from slot 71 of vtable `0x70021d0de8` | I |
| `0x7000d700c0` | initialises a `0xb68`-byte buffer: header 7 then memset | I |
| `0x7000d700e8` | initialises a `0xb68`-byte buffer: header 7 then memset | I |
| `0x7000d70110` | empty function, 5 lines: contains no operations at all; called from two sites | I |
| `0x7000d70114` | initialises buffer header then calls `f_7000d70170` and `f_7000d70360` | I |
| `0x7000d70170` | measures text at `+0x14c` with width `0x158` into `f_7000d70d8c` | I |
| `0x7000d70360` | lays out text: checks code `+0x18` against `0x42`, tail `f_7000d70780` | I |
| `0x7000d704c0` | branches on the kind byte at `x0+0x0` (only value 7 shown) and loops calling `f_7000d705e0` before ta... | I |
| `0x7000d70570` | loops 33 times calling `f_70017651d0` | I |
| `0x7000d705e0` | checks header bytes then calls `f_7000d71284` and `f_700181cc30` | I |
| `0x7000d70780` | large text-layout pass over the list at `+0x18` | I |
| `0x7000d70d8c` | measures and draws wrapped text, ends with a guard release | I |
| `0x7000d7126c` | returns the byte at `+0x3` of the object | I |
| `0x7000d71274` | returns 1 when the byte at `+0x3` of the object is nonzero | I |
| `0x7000d71284` | static-init guarded routine: `__cxa_guard_acquire`/release around a body comparing `+0x38` with a flo... | C |
| `0x7000d71440` | scans records of stride `0x2c`, returns field `+0x14` | I |
| `0x7000d71494` | returns the 32-bit field `+0x8` of the object | I |
| `0x7000d7149c` | returns the 32-bit field `+0xc` of the object | I |
| `0x7000d714a4` | returns the 32-bit field `+0x14` of the object | I |
| `0x7000d714ac` | measures a string from record `+0x998` into a result | I |
| `0x7000d71518` | clears the byte at `+0x2` of the object | I |
| `0x7000d71520` | allocates `0x50` bytes and stores count 10 at `+0x0` | I |
| `0x7000d71570` | iterates the list at `+0xda0` measuring each row | I |
| `0x7000d717ec` | returns the 64-bit pointer held in the global block at `+0xb60` | I |
| `0x7000d71800` | allocator init: warns if already initialised, news an arena | C |
| `0x7000d7199c` | thread-safe lazy init using `__cxa_guard_acquire` and guard release | C |
| `0x7000d71aa0` | destructor: installs vtable at `+0x0` and chains base destructors | I |
| `0x7000d71b1c` | destructor thunk: subtracts `0x10` from this and tail-calls `f_7000d71aa0` | I |
| `0x7000d71b24` | destructor thunk: subtracts `0x18` from this and tail-calls `f_7000d71aa0` | I |
| `0x7000d71b2c` | destructor thunk: subtracts `0x20` from this and tail-calls `f_7000d71aa0` | I |
| `0x7000d71b34` | deleting destructor: calls `f_7000d71aa0` then frees the block | I |
| `0x7000d71b58` | deleting destructor on this`-0x10`: runs `f_7000d71aa0` then frees | I |
| `0x7000d71b80` | deleting destructor on this`-0x18`: runs `f_7000d71aa0` then frees | I |
| `0x7000d71ba8` | deleting destructor on this`-0x20`: runs `f_7000d71aa0` then frees | I |
| `0x7000d71bd0` | writes `x0` into the global 64-bit slot at `+0xb60`, the setter paired with `0x7000d717ec` | I |
| `0x7000d71be0` | clears the global at `+0xf30` and resets the object at `+0x28` | I |
| `0x7000d71c14` | returns 1 when counters at `+0x6a0` and `+0x8d0` match | I |
| `0x7000d71c60` | copies a replay name after checking state at `+0x698` | I |
| `0x7000d71e04` | resets then calls the virtual at `+0x160` and `f_7000d71ea0` | I |
| `0x7000d71ea0` | replay-vault load: builds the "`%s/ReplayD%d.bin`" path, strcpy's it and reads the file via f_700... | C |
| `0x7000d726d0` | slot 17: tail-calls the replay loader `f_7000d71ea0` with `x1` = 1 | I |
| `0x7000d726d8` | slot 2 of the 3-slot replay sub-vtable: subtracts `0x18` from this and tail-calls the loader with x... | I |
| `0x7000d726f0` | rebuilds a heap buffer from the length stored at `+0x0` | I |
| `0x7000d728e0` | grows the `0x1b4`-byte replay entry array and copies entries | I |
| `0x7000d72c70` | calls `f_70000a7360` and then resets the replay-vault state word `+0x698` to 0 | I |
| `0x7000d72c94` | calls `f_70000a7360` and then resets the base-object state word `+0x688` to 0, the slot-5 variant of... | I |
| `0x7000d72cc0` | decrements the refcount at `+0x590` and copies a string | I |
| `0x7000d72e68` | tail-calls `f_7000d72cc0` after subtracting `0x10` from this (slot 6 upcast) | I |
| `0x7000d72e70` | decrements the counter at `+0x590`, strcpy, thunk at `-0x10` | I |
| `0x7000d73018` | tail-calls `f_7000d72e70` after subtracting `0x10` from this (slot 7 upcast) | I |
| `0x7000d73020` | clears `+0x6a0`, `+0x8d0` and `+0xa98` then tails `f_7000d7199c` | I |
| `0x7000d73030` | walks the entry table at `+0x6a8` (count `+0x6a0`) and forwards the match to `f_7000d7312c` | I |
| `0x7000d730c0` | same `+0x6a0`/`+0x6a8` table walk but ends by calling only `f_7000000f10`; 20 callers | I |
| `0x7000d7312c` | replay-vault file work: branches on (state `+0x698` - 4) and calls `f_70013a2f4c`, `f_70005477d0` and f... | C |
| `0x7000d734e4` | slot 2: branches on state `+0x698` == 2, calls `f_70018b9250` and `f_7000536974`, then stores a new sta... | I |
| `0x7000d735cc` | slot 3: state machine on `+0x698` (1 or 2) calling `f_70013a2ac0`, `f_70013a0980` and `f_70013a28c0` | I |
| `0x7000d736a4` | slot 4: when state `+0x698` is 2 and `f_70018b9350` returns false, sets the state to 5 | I |
| `0x7000d736e4` | writes 5 into the replay-vault state word `+0x698` | I |
| `0x7000d736f0` | moves the state word `+0x698` from 3 to 4 | I |
| `0x7000d73708` | same 3-to-4 state bump applied to the `+0x678` word of the second replay object | I |
| `0x7000d73720` | moves the state word `+0x698` from 3 to 4 (slot 10, duplicate of slot 9) | I |
| `0x7000d73738` | moves the `+0x678` state word from 3 to 4 (slot 3, duplicate of slot 2) | I |
| `0x7000d73750` | returns 1 when the replay-vault state word `+0x698` equals 4 | I |
| `0x7000d73760` | returns 1 when the replay-vault state word `+0x698` equals 5 | I |
| `0x7000d73770` | resets `+0x698` then calls the virtual method at `+0x160` | I |
| `0x7000d73810` | copies a catalogue entry through the `+0x6a8` table (count `+0x6a0`) using memcpy and `f_70013a4528` | I |
| `0x7000d73940` | memcpys a table entry and leaves the result pointer in this`+0x90`, pointing at the inline buffer +... | I |
| `0x7000d739c4` | resets `+0x698` and tail-dispatches the virtual at `+0x160` | I |
| `0x7000d73a58` | returns the 32-bit field `+0x7b0` of the object; 10 callers in transitions and sound code | I |
| `0x7000d73a60` | returns a dword from the last `0x1b4`-byte replay entry | I |
| `0x7000d73a90` | replay save path through the global at `+0xb60`: uses `+0xb68` and calls `f_7000d7312c` with the table... | I |
| `0x7000d73bf0` | returns the address of an entry in the `0x1b4`-byte array | I |
| `0x7000d73c40` | zeroes the `0x1b4`-byte entry chosen from count `+0x6a0` | I |
| `0x7000d73c84` | clears `0x1b4` bytes at `x0`: tail-call to memset with a zero fill | C |
| `0x7000d73c90` | walks the `+0x998` list while count at `+0x9d0` is set | I |
| `0x7000d73d24` | returns this`+0x4c2`, the address of the embedded "`ReplayVault`" name string | C |
| `0x7000d73d30` | constant stub: returns 0 from slot 11 of the `ReplayVault` vtable `0x70021d1038` | I |
| `0x7000d73d38` | empty function, 4-byte body: slot 12 of the `ReplayVault` vtable does nothing | I |
| `0x7000d73d3c` | constant stub: returns 1 from slot 16 of the `ReplayVault` vtable | I |
| `0x7000d73d44` | constant stub: returns 1 from slot 8 of vtable `0x70021d10d8` | I |
| `0x7000d73d4c` | virtual thunk: tail-dispatches slot `+0x18` of this object's own vtable | I |
| `0x7000d73d58` | zeroes the two overlapping words at `+0x58` and `+0x5b` of this, clearing the flow-state byte flags | I |
| `0x7000d73d64` | empty function, 4-byte body: slot 4 of the 54-slot flow-state vtable does nothing | I |
| `0x7000d73d68` | clears `+0x5b` or `+0x5d` by the byte at `+0x5d`, clears `+0x5e`, then tail-calls `f_7000d74844` with this`+0x8` | I |
| `0x7000d73d90` | flow-state tick: runs the transition with the "`none`" state name through `f_7000d74858` and f_7000... | C |
| `0x7000d73f88` | slot 53: calls vtable `+0x1b0` on the object at `+0xff0` and only when it returns 0 runs `f_7000d51278`... | I |
| `0x7000d740ec` | selects this`+0x8` or this`+0x30` depending on whether `+0x48` is zero, then tail-calls `f_7000d746a8` | I |
| `0x7000d74104` | passes this`+0x30` to `f_7000d74920` in slot 14 | I |
| `0x7000d7411c` | sets the three flow-state bytes `+0x5b`, `+0x5d` and `+0x5e` from `x1`, `x2` and `x3` | I |
| `0x7000d7412c` | returns 1 if `f_70000aa500` is true, else tails `f_70000aa6c0` | I |
| `0x7000d74150` | destructor: installs the vtable at `+0x0` and clears `+0x688` | I |
| `0x7000d74270` | deleting destructor: calls `f_7000d74150` then frees the block | I |
| `0x7000d74294` | empty function, 4-byte body: slot 5 of the flow-state vtable does nothing | I |
| `0x7000d74298` | empty function, 4-byte body: slot 8 of the flow-state vtable does nothing | I |
| `0x7000d7429c` | empty function, 4-byte body: slot 9 of the flow-state vtable does nothing | I |
| `0x7000d742a0` | empty function, 4-byte body: slot 10 of the flow-state vtable does nothing | I |
| `0x7000d742a4` | empty function, 4-byte body: slot 11 of the flow-state vtable does nothing | I |
| `0x7000d742a8` | tail-calls `f_7000d74844` with this`+0x30` and `x3` = 0 | I |
| `0x7000d742b4` | returns the element indexed by the byte at `+0x20` from the pointer array at `+0x18` | I |
| `0x7000d742c4` | returns element (`x1` & `0xff`) of the pointer array at `+0x18` | I |
| `0x7000d742d4` | returns the element indexed by the byte at `+0x48` from the second pointer array at `+0x40` | I |
| `0x7000d742e4` | returns element (`x1` & `0xff`) of the second pointer array at `+0x40` | I |
| `0x7000d742f4` | notification stub in slot 19: returns 0 and touches no state | I |
| `0x7000d742fc` | notification stub in slot 20: returns 0 and touches no state | I |
| `0x7000d74304` | notification stub in slot 21: returns 0 and touches no state | I |
| `0x7000d7430c` | notification stub in slot 22: returns 0 and touches no state | I |
| `0x7000d74314` | notification stub in slot 23: returns 0 and touches no state | I |
| `0x7000d7431c` | notification stub in slot 24: returns 0 and touches no state | I |
| `0x7000d74324` | notification stub in slot 25: returns 0 and touches no state | I |
| `0x7000d7432c` | notification stub in slot 26: returns 0 and touches no state | I |
| `0x7000d74334` | notification stub in slot 27: returns 0 and touches no state | I |
| `0x7000d7433c` | notification stub in slot 28: returns 0 and touches no state | I |
| `0x7000d74344` | notification stub in slot 29: returns 0 and touches no state | I |
| `0x7000d7434c` | notification stub in slot 30: returns 0 and touches no state | I |
| `0x7000d74354` | notification stub in slot 31: returns 0 and touches no state | I |
| `0x7000d7435c` | notification stub in slot 32: returns 0 and touches no state | I |
| `0x7000d74364` | notification stub in slot 33: returns 0 and touches no state | I |
| `0x7000d7436c` | notification stub in slot 34: returns 0 and touches no state | I |
| `0x7000d74374` | notification stub in slot 35: returns 0 and touches no state | I |
| `0x7000d7437c` | returns the constant 0 (false); 8-byte stub in slot 36 of the 54-slot vtable at `0x70021d1188` | I |
| `0x7000d74384` | returns the constant 0; 8-byte vtable slot 37 stub with no other work | I |
| `0x7000d7438c` | returns the constant 0; 8-byte vtable slot 38 stub of the same 54-slot class | I |
| `0x7000d74394` | slot 39: if the dword at `+0x48` is set, dispatches the object's `+0x78` method, then tail-jumps thro... | I |
| `0x7000d743c8` | returns 1 when the dword at `+0x48` is zero, else 0; equality predicate for the class at `0x70021d1188` | I |
| `0x7000d743d8` | returns 1 when the dword at `+0x48` is nonzero, else 0; the inverse of the previous slot | I |
| `0x7000d743e8` | returns the constant 0; 8-byte stub in vtable slot 42 | I |
| `0x7000d743f0` | returns the constant 0; 8-byte stub in vtable slot 43 | I |
| `0x7000d743f8` | returns the constant 0; 8-byte stub in vtable slot 44 | I |
| `0x7000d74400` | returns the constant 0; 8-byte stub in vtable slot 45 | I |
| `0x7000d74408` | returns the constant 0; 8-byte stub in vtable slot 46 | I |
| `0x7000d74410` | returns the constant 0; 8-byte stub in vtable slot 47 | I |
| `0x7000d74418` | returns the constant 0; 8-byte stub in vtable slot 48 | I |
| `0x7000d74420` | returns the zero 128-bit vector in v0; 8-byte slot 49 stub | I |
| `0x7000d74428` | returns the zero 128-bit vector in v0; second zero-vector stub, slot 50 | I |
| `0x7000d74430` | empty function, 5 lines / 4 bytes: prologue and return only, vtable slot 51 | I |
| `0x7000d74434` | unreachable trap stub, 2 `rt_udf` sites, 12-byte body; vtable slot 52 | I |
| `0x7000d74440` | destructor frees the element array at `+0x8` when flagged | I |
| `0x7000d744d0` | destructor-shaped teardown: installs a vtable from the global at `+0x798` and frees the `+0x8` member... | C |
| `0x7000d74558` | constructor: sets the vtable at `+0x0` and zeroes `+0x8`..`+0x24` | I |
| `0x7000d74584` | reallocates the array at `+0x10` and copies the old items | I |
| `0x7000d745f0` | indexes the array at `+0x10` and dispatches vtable slot `+0x40` | I |
| `0x7000d74688` | indexed thunk: takes element `x8` of the pointer array at `+0x10` and tail-dispatches its `+0x38` vtabl... | I |
| `0x7000d746a8` | same indexed thunk as its neighbour but dispatching the element's `+0x40` vtable entry; 2 trap sites | I |
| `0x7000d746d0` | compares counts at `+0x8` and `+0x9` and rebuilds the array | I |
| `0x7000d74844` | stores state at `+0x1c` and `+0x24` then logs the flow exit | C |
| `0x7000d74858` | state tick: compares the two dwords at `+0x18` and, unless the `+0x24` flag blocks it, writes `+0x20` a... | C |
| `0x7000d74920` | gets a slot object, calls its vtable`+0x30` and clears it | I |
| `0x7000d74960` | empty function, 5 lines / 4 bytes: prologue and return only, called from `0x70007c1da0` | I |
| `0x7000d74964` | lazily creates the object cached at `+0xb80` with `MemAlign` | C |
| `0x7000d749c8` | copies the pointer at `+0x7a0` to the out-param when non-null | I |
| `0x7000d749f0` | calls `f_7000d77d64` then dispatches the virtual at vtable`+0x0` | I |
| `0x7000d74a38` | lazily allocates the singleton cached at `+0xb78` | C |
| `0x7000d74a80` | zeroes `+0xc`..`+0x34` and constructs the sub-object at `+0x390` | I |
| `0x7000d74b1c` | handles message ids `0x2e4-0x2e6` setting `+0xc` and `+0xe0` | I |
| `0x7000d74b7c` | empty function, 5 lines / 4 bytes, no operations; its single caller is `0x7000d74b80` | I |
| `0x7000d74b80` | deleting destructor: calls `f_7000d74b7c` then frees the block | I |
| `0x7000d74ba4` | publishes the global pointer at `+0xb78` into *`x0` and returns 0; 68 call sites read the singleton t... | I |
| `0x7000d74bd4` | copies the singleton at `+0xb78` out, returns 1 if set | I |
| `0x7000d74c04` | queries global `0x13` and returns 0 for mode 4 else 8 | I |
| `0x7000d74c6c` | maps a mode name to an id by strcmp against "`SEASON`", "`ROAD TO THE SHOW`", "`FRANCHISE`", "... | C |
| `0x7000d74e4c` | stores the callback at `+0xd8`, formats the name, clears `+0xc0` | I |
| `0x7000d74f14` | empties the list at `+0xc0`: nulls the pointer at `+0xc0` and zeroes the count at `+0xc8` | I |
| `0x7000d74f20` | zeroes the object then snprintfs `0x80` bytes at offset `0xa2d` | I |
| `0x7000d74f60` | starts a save: stores mode in `+0x20`/`+0xe9` then runs pipeline | I |
| `0x7000d750f0` | stores the handler at `+0xd8` and reports the vtable call result | I |
| `0x7000d75160` | runs the save job for mode at `+0x20` after memset | I |
| `0x7000d7543c` | save driver for `save_type` 0 and 2: branches on the `+0xc` field and calls the `New_Save_Name` hel... | C |
| `0x7000d75900` | returns early when `+0xe0` is 2, else advances the save state | I |
| `0x7000d75a94` | switch on the `+0x20` field for values 0..5 through the byte jump table at `+0x88e`, then tail-calls... | I |
| `0x7000d75b08` | sets the list at `+0xc0`: stores pointer `x1` at `+0xc0` and count `x2` at `+0xc8` | I |
| `0x7000d75b14` | copies a name after testing flags at `+0x6c0` and `+0x44` | I |
| `0x7000d75c78` | runs the save pipeline: `f_7000d761dc`, `f_70011f70e0`, `f_7000d76b4c` | I |
| `0x7000d75cbc` | builds a save file name: zeroes a `0x240` buffer, snprintfs the "`New_Save_File`" path and copies i... | C |
| `0x7000d760e8` | maps `f_700076bd10` result 3..5 to a save mode and starts it | I |
| `0x7000d76134` | checks the job mode at `+0x20` and resets the buffer | I |
| `0x7000d761dc` | indexes the size table at `+0x894` by mode at `+0x20` | I |
| `0x7000d7630c` | advances the save state machine on `+0xe0` states 1 and 2 | I |
| `0x7000d764a0` | stores job mode in the global at `+0xf98` and copies the name | I |
| `0x7000d76590` | dispatches on flags `+0xe8`/`+0xe9` and the state at `+0xc` | I |
| `0x7000d76790` | save sibling: gates on the `+0xc` save_type (0 or 2), memsets its buffer and calls `f_700043b2d8`/f_7... | C |
| `0x7000d76a4c` | resumes a save from state `+0xc` using the callback at `+0x10` | I |
| `0x7000d76b4c` | builds LE%s file names and fills the save buffer via `+0xd8` | C |
| `0x7000d76ee0` | serialises the save with memmove after the `+0xd8` callback | I |
| `0x7000d7746c` | dispatches the `+0xd8` subobject's `+0x98` method, then calls `f_700043b438` with the `+0x20` value | I |
| `0x7000d774c8` | copies a `0x20`-byte name to `+0x1d8` then notifies listeners | I |
| `0x7000d7759c` | returns 1 when the type dword at `+0xc` is zero, else 0; 3 callers | I |
| `0x7000d775ac` | writes `+0x18` and `+0xcc` into optional out-pointers | I |
| `0x7000d775c8` | creates a `0x188`-byte thread-local task at `+0xe20` | I |
| `0x7000d77798` | queues a save job when the ready bit is set, querying `0x13` | I |
| `0x7000d77904` | snprintfs the formatted name into `+0x24`, returns 1 | C |
| `0x7000d77948` | returns the pointer to the buffer at `+0xee8` | I |
| `0x7000d77960` | scans the `0x20`-byte entries at `+0xda0` for a match | I |
| `0x7000d779a8` | sets mode 6 and tails `f_7000d7543c` with `+0xc0`/`+0xc8` | I |
| `0x7000d779c4` | decodes image bytes through libwebp into the target buffer | C |
| `0x7000d77b48` | libwebp routine for the "`.webp`"/"`editor_snapshot`" path: rejects inputs under `0x68` and runs th... | C |
| `0x7000d77d48` | `SaveDataPoolClient` vtable slot 1: deleting-destructor thunk that tail-calls free | C |
| `0x7000d77d4c` | `SaveDataPoolClient` vtable slot 2: empty, 5 lines / 4 bytes, no operations | I |
| `0x7000d77d50` | `SaveDataPoolClient` vtable slot 3: returns the constant `0x12`, the pool type id | I |
| `0x7000d77d58` | `SaveDataPoolClient` slot 4: returns `x0 + 0x487`, a fixed rodata offset (class-name accessor) | C |
| `0x7000d77d64` | inserts new nodes into the list at `+0x7e8` via operator new | C |
| `0x7000d77e04` | returns the free space of the mount at `+0x800` | C |
| `0x7000d77e40` | save mount maintenance: Unmount, `GetSaveDataSize`, `ExtendSaveData` then `MountSaveData` on the save m... | C |
| `0x7000d77f24` | forwards straight to `nn::os::GetSystemTick`; slot 0 of the 24-slot path-manager vtable | C |
| `0x7000d77f28` | table lookup: for `x1` <= 10 returns the byte at `+0x8c0[x1]`, otherwise the constant 1 | I |
| `0x7000d77f48` | unmounts and remounts the save data mount: `nn::fs::Unmount`, a memset of the mount state, then Mou... | C |
| `0x7000d7813c` | unmounts the `nn::fs` volume when the flag at `+0xc` is set | C |
| `0x7000d781a0` | directory scan: snprintfs "`%s:/`", then `OpenDirectory`/`ReadDirectory` with strncmp name filtering... | C |
| `0x7000d78410` | lists a save directory via "`%s:/%s`": `OpenDirectory` plus `GetDirectoryEntryCount`, memsetting the... | C |
| `0x7000d78670` | splits a path with strlen/strncmp and stores kind 0xb | I |
| `0x7000d78890` | creates the numbered save file: builds "`%s/%s%03d`", then `CreateDirectory`/`CreateFile`/`OpenFile`/Se... | C |
| `0x7000d78cb0` | reads the numbered save file back: "`%s/%s%03d`", `OpenFile`/`GetFileSize`/`ReadFile`/`CloseFile` | C |
| `0x7000d79050` | opens or creates a file and moves its bytes through `nn::fs` | C |
| `0x7000d79150` | recursive save-directory delete/recreate: `DeleteDirectoryRecursively`, `CreateDirectory` and an Open... | C |
| `0x7000d797d0` | deletes the "`%s:/%s`" save file and then commits the save data with `nn::fs::Commit` | C |
| `0x7000d79898` | path-manager slot 6: returns the constant 0 (no path) | I |
| `0x7000d798a0` | formats a path with snprintf under a one-time initialiser guard | C |
| `0x7000d799d0` | path-manager slot 11: empty 4-byte body, no operations | I |
| `0x7000d799d4` | path-manager slot 12: empty 4-byte body; nothing is computed | I |
| `0x7000d799d8` | path-manager slot 13: returns 0 as a 64-bit constant | I |
| `0x7000d799e0` | path-manager slot 14: returns the dword at `+0x8` of the object | I |
| `0x7000d799e8` | path-manager slot 16: returns the constant 1 | I |
| `0x7000d799f0` | path-manager slot 17: returns the constant 1 as well | I |
| `0x7000d799f8` | path-manager slot 18: returns the constant 4 | I |
| `0x7000d79a00` | path-manager slot 19: returns the constant 1 | I |
| `0x7000d79a08` | snprintfs the formatted string when the argument is non-null, returns 1 | C |
| `0x7000d79a4c` | returns the byte flag at `+0x80d` after one-time initialisation | I |
| `0x7000d79ae4` | returns the byte flag at `+0x80d` (slot 22) after one-time init | I |
| `0x7000d79b7c` | returns the byte flag at `+0x80d` (slot 23) after one-time init | I |
| `0x7000d79c14` | formats the mount path string when the flag at `+0xc` is set | I |
| `0x7000d79c94` | slot 9: serialises the entry through its `+0x10` method, walks the `+0x48` child and returns the `+0x5`... | I |
| `0x7000d79d24` | slot 10: dispatches the other object's `+0x68` method, tests the result with `f_7000d7e868` and retur... | I |
| `0x7000d79dd8` | slot 14: returns the constant 0 as a null result | I |
| `0x7000d79de0` | deleting destructor: calls `f_7000d7e694` then frees the block | I |
| `0x7000d79e04` | slot 2: releases the `+0x48` child through its `+0x20` method and zeroes the `+0x50` pointer | I |
| `0x7000d79e3c` | slot 3: returns the constant 0xa (entry type 10) | I |
| `0x7000d79e44` | resets the object with memset/strncpy and sets type 7 | I |
| `0x7000d79ea8` | slot 5: returns the constant 0 | I |
| `0x7000d79eb0` | slot 6: forwards to the `+0x48` child's `+0x10` method with `x3` = 0 | I |
| `0x7000d79ed0` | slot 7: returns the constant 1 | I |
| `0x7000d79ed8` | slot 8: returns the constant 0 | I |
| `0x7000d79ee0` | slot 11: fills the caller's struct at `x1` from the `+0x48` child's handle and the `+0x50` value; 0 whe... | I |
| `0x7000d79f24` | slot 12: same two-field export as slot 11 but with a `f_7000536f2c` reference call on the `+0x48` child | I |
| `0x7000d79f84` | slot 15: returns the constant 0 | I |
| `0x7000d79f8c` | slot 16: returns a 64-bit zero constant | I |
| `0x7000d79f94` | slot 17: returns the constant 0 | I |
| `0x7000d79f9c` | slot 18: returns the constant 1 | I |
| `0x7000d79fa4` | empty function, 5 lines / 4 bytes; slot 19 of the `0x70021d1570` vtable does nothing | I |
| `0x7000d79fa8` | stores the two arguments into the 16-byte member at `+0x68`: pointer `x1` at `+0x68`, value `x2` at `+0x70` | I |
| `0x7000d79fb0` | slot 4: fetches the object with `f_7000d74ba4` then forwards it plus `x2` to `f_7000d77904`, returning... | I |
| `0x7000d7a014` | slot 9 of the stadium-entry class: dispatches `+0x10`, then the `"LE%s"` serialise path and returns +... | C |
| `0x7000d7a0e8` | slot 10: returns 0 unless `x1` and the singleton at `+0xe58` are set, then runs the `"LE%s"` path | C |
| `0x7000d7a1e8` | slot 14: returns a packed 64-bit constant built from `0xf000` OR'd with `0xa0000` (size/type word) | I |
| `0x7000d7a1f4` | deleting destructor for vtable `0x70021d1620`, frees after `f_7000d7e694` | I |
| `0x7000d7a218` | slot 3: returns the constant 7 (entry type id) | I |
| `0x7000d7a220` | slot 7: returns the constant 0 | I |
| `0x7000d7a228` | clears 16 bytes at `x0` (both qwords zeroed); used to reset list entries | I |
| `0x7000d7a230` | stores `x1` into the `+0x68` member; 2 callers | I |
| `0x7000d7a238` | third entry class slot 4: the same load-and-forward through `f_7000d74ba4` and `f_7000d77904` | I |
| `0x7000d7a29c` | slot 9: returns early from the `+0x59` gate, otherwise the `"LE%s"` serialise path ending in the `+0x5`... | C |
| `0x7000d7a39c` | slot 10: requires one of the `+0x58`/`+0x59` flags before the `f_7000d7e868` and `"LE%s"` path | C |
| `0x7000d7a4b8` | slot 14: returns the constant `0x4400` | I |
| `0x7000d7a4c0` | deleting destructor for vtable `0x70021d16d0`, frees after `f_7000d7e694` | I |
| `0x7000d7a4e4` | slot 3: returns the constant 4; one unreachable trap site | I |
| `0x7000d7a4f0` | stores the input byte at `+0xc18` and runs the save step | I |
| `0x7000d7a570` | initialises the `+0x1f000` region and allocates list nodes | I |
| `0x7000d7a804` | clears `+0xc1a` when `+0xc19` is set, then releases handle `0x156` | I |
| `0x7000d7a854` | reads the singleton at `+0xf80` and dispatches through it, with a `f_700134649c` call in the same path | I |
| `0x7000d7a8b8` | sorts and copies save entries into the buffer at `+0x1fe08` | C |
| `0x7000d7a9e8` | compares two objects by the `+0xf8` field, returns -1/0/1 | I |
| `0x7000d7aa24` | save-slot writer (2508 bytes): formats "`%s%016X`" keys, memcpy's records under `+0x1f000`/`+0xe08` a... | C |
| `0x7000d7b3f0` | loop of 11 iterations resetting entries of the array at `+0xc8` (running to `+0xff00`) of the object... | I |
| `0x7000d7b4b4` | builds the directory listing string with snprintf under a static guard | C |
| `0x7000d7b6a0` | path builder slot 1: dispatches `+0xa8` then snprintfs "`%s//%s`" and parses the numbers back with... | C |
| `0x7000d7bd90` | path builder slot 3: snprintfs the "`%s/%s%03d`" form under a `__cxa_guard`, reading the `+0xc80`/+0x... | C |
| `0x7000d7c3c0` | path routine slot 4: returns 3 for null arguments, else formats "`%s/%s%03d`" and copies it with... | C |
| `0x7000d7c680` | path routine slot 5: lazily guarded snprintf of "`%s/%s`" with `__cxa_guard_acquire`/`__cxa_guard_re`... | C |
| `0x7000d7c800` | resolves a path against the mount table using strncmp | C |
| `0x7000d7ca80` | builds the "`savedata/%s`" path after dispatching the object's `+0xb8` method, with memset and snpr... | C |
| `0x7000d7d180` | builds a savedata/`%s` path and opens the save container | C |
| `0x7000d7d37c` | path routine slot 8: memsets a `0x400`-byte buffer then snprintfs the "`%s/%s`" form under a `__cxa_`... | C |
| `0x7000d7d554` | zeroes the output then fills it when the `+0x5` flag is set | I |
| `0x7000d7d644` | empty function, 5 lines / 4 bytes; called from the save-slot writer `0x7000d7aa24` | I |
| `0x7000d7d648` | slot 10: returns the member address base`+0xd90+0x1f8` | I |
| `0x7000d7d658` | slot 11: stores `x1` in the `+0xf98` field, clears the stack slot and validates the object with f_700... | I |
| `0x7000d7d698` | constructs from the singletons at `+0x888`/`+0x890` and clears `+0xf80` | I |
| `0x7000d7d6dc` | unreachable trap stub, 1 `rt_udf` site, 4-byte body, no operations | I |
| `0x7000d7d6e0` | teardown thunk: installs the vtable at `+0x7e0+0x10` and releases the `+0x8` member through its `+0x8`... | I |
| `0x7000d7d708` | same teardown with the `+0x890` vtable: releases the `+0x8` member then tail-calls free | C |
| `0x7000d7d74c` | installs the "`SaveServiceUIScreenLock`" object into the `+0xf80` global and links its `+0x10` pair | C |
| `0x7000d7d80c` | slot 9: reads the `+0xf80` singleton, its `+0xa0` pointer and the `+0xb38` field, with an `f_7001541064`... | I |
| `0x7000d7d87c` | constructor: installs the vtable from `+0x8a0` then calls `f_7000573a90` | I |
| `0x7000d7d960` | deleting destructor: calls `f_7000d7d87c` then frees the block | I |
| `0x7000d7d984` | copies the pointer at `+0x8a8` out, returns 1 when non-null | I |
| `0x7000d7d9b0` | sets type 4 at `+0x8` and posts message `0x2e8` | I |
| `0x7000d7d9cc` | handles message `0x2e8` by setting the flag at `+0x90` | I |
| `0x7000d7d9e0` | zeroes the `0x7f8`-byte save object and runs the New_Save_File sequence | C |
| `0x7000d7dca8` | sets the flag dword at `+0x8` to 1 | I |
| `0x7000d7dcb4` | runs the task on the thread-local allocator at `+0xe20` | I |
| `0x7000d7de38` | queues a `0x188` task through the thread-local slot at `+0xe20` | I |
| `0x7000d7dfe0` | slot 7: passes `x1` to `f_70004bb910` with flag 1, then to `f_70005e6b40` with 0 | I |
| `0x7000d7e038` | slot 8: returns the byte flag at `+0x90` | I |
| `0x7000d7e040` | drives the save state machine from the pointer at `+0x8a8` | I |
| `0x7000d7e220` | constructs the sub-object at `+0x260` and calls `f_7000d7a570` | I |
| `0x7000d7e290` | constructor: sets the vtable from `+0x870` then tails `f_7000d7a804` | I |
| `0x7000d7e2a8` | slot 1: runs the constructor `f_7000d7e290`, parks the object in the stack slot and calls `f_7001541118` | I |
| `0x7000d7e2d4` | formats the `%s`%016X key then yields the thread | C |
| `0x7000d7e2ec` | slot 10: validates through `f_7000d77d64` and passes `x1` masked to a byte when it succeeds | I |
| `0x7000d7e33c` | slot 6: returns the dword at `+0x2002c` only when the type word at `+0x2006c` equals 6 | I |
| `0x7000d7e354` | slot 7: same type-6 test but returning the dword at `+0x20030` | I |
| `0x7000d7e36c` | slot 3: returns the byte at `+0x200c0` | I |
| `0x7000d7e37c` | slot 2: returns 1 when the type word at `+0x2006c` equals 6 | I |
| `0x7000d7e394` | slot 4: returns the pointer at `+0x200a0` advanced by 5 bytes | I |
| `0x7000d7e3a8` | slot 9: returns the byte held in the global at `+0xb20` | I |
| `0x7000d7e3c0` | slot 8: indexes the 16-byte records at `+0xc8` of the `+0x200a0` table by `x10` and adds `x0` to the reco... | I |
| `0x7000d7e438` | slot 5: bounds-checked read of record `x1` (stride `0x10`) at `+0xc8`, null when out of range | I |
| `0x7000d7e468` | slot 3: returns the constant 1 | I |
| `0x7000d7e470` | slot 11: empty 4-byte body, no operations | I |
| `0x7000d7e474` | slot 13: clears the byte flag at `+0x258` | I |
| `0x7000d7e47c` | slot 14: reads the byte flag at `+0x258` | I |
| `0x7000d7e484` | second copy of the `+0x890` teardown: releases the `+0x8` member and tail-calls free; no vtable slot... | C |
| `0x7000d7e4c8` | slot 1: stores the object pointer in the stack slot and calls `f_7001541118` | I |
| `0x7000d7e4ec` | slot 2 virtual thunk: adjusts this (`+0x8` + half of `+0x18`) and tail-dispatches through the vtable... | I |
| `0x7000d7e508` | slot 3: allocates `0x20` bytes via `f_7001541064`, installs the `+0x918` vtable and copies the `+0x8`/+0x... | I |
| `0x7000d7e54c` | slot 4 equality operator: compares the `+0x8` handles then the 16-byte `+0x10` value, returning 1 on... | I |
| `0x7000d7e58c` | constructs from the singletons at `+0xad0`/`+0xaa8`, sets `+0x8` | I |
| `0x7000d7e620` | constructs with the `+0xaa8` singleton and sets the `+0x60` slot | I |
| `0x7000d7e694` | installs the vtable and releases the `+0x680` member when `+0x58` set | I |
| `0x7000d7e6e0` | frees the `+0x680` member and clears the `+0x58` flag | I |
| `0x7000d7e71c` | unreachable trap stub, 1 `rt_udf` site, 4-byte body; slot 1 of the `0x70021d1960` vtable | I |
| `0x7000d7e720` | stores `x1` in the `+0x50` field of the entry object | I |
| `0x7000d7e728` | lazily builds the `+0x680` member while `+0x58`/`+0x59` are clear | I |
| `0x7000d7e7a0` | returns early without `+0x48`, else reads archive version 1.2.12 | C |
| `0x7000d7e868` | reads archive entries and memmoves them when `+0x48` is set | I |
| `0x7000d7ea44` | loads the `D_CSTM_SETTINGS` custom settings archive and LE%s names | C |
| `0x7000d7ec64` | empty function, 5 lines / 4 bytes; called from `0x7000d74a80` | I |
| `0x7000d7ec68` | slot 9: dispatches its `+0x10` method with the fixed tuple (1,3,4,0) and returns the `+0x50` field | I |
| `0x7000d7ecb4` | slot 10: dispatches the other object's `+0x68` method, tests `f_7000d7e868` then calls the `f_7000d774`... | I |
| `0x7000d7ed38` | slot 14: returns the constant `0x6400` | I |
| `0x7000d7ed40` | snprintfs the formatted string into the given buffer, returns 1 | C |
| `0x7000d7ed84` | deleting destructor: calls `f_7000d7e694` then frees the block | I |
| `0x7000d7eda8` | slot 3: returns the constant 9 (entry type id) | I |
| `0x7000d7edb0` | resets the object with memset/strncpy and sets type 6 | I |
| `0x7000d7ee14` | slot 7: returns the constant 1 | I |
| `0x7000d7ee1c` | slot 16: caches the `+0x48` child's `+0x8` pointer at `+0x68` and returns its `+0x4c` dword | I |
| `0x7000d7ee30` | texture-class slot 9: libwebp path gated on `+0x58` that memcpy's the image bytes and frees the "... | C |
| `0x7000d7f220` | handles command 1 by memmoving one element out of the array | C |
| `0x7000d7f39c` | texture-class slot 10: libwebp path for the "`editor_snapshot`" file, gated on `+0x58` and `f_700076`... | C |
| `0x7000d7f554` | libwebp writer helper: returns 0 when the length is under `0x68` or the `+0x68` buffer pointer is null | C |
| `0x7000d7f718` | constant-returning slot 14 stub: 7 lines / 8 bytes, no operations listed | I |
| `0x7000d7f720` | slot 11 size query: reports `0x68` plus the record size, 8-byte aligned, through the out struct at `x1` | I |
| `0x7000d7f7cc` | slot 12 record access: gates on the `+0x58` flag and calls `f_700076d68c` on the `+0x68` record | I |
| `0x7000d7f900` | deleting destructor: calls `f_7000d7e694` then frees the block | I |
| `0x7000d7f924` | slot 3: returns the constant 8 (entry type id) | I |
| `0x7000d7f92c` | copies a name into the `+0x68` buffer after memset | C |
| `0x7000d7f9a0` | slot 18: returns the constant 0 | I |
| `0x7000d7f9a8` | slot 19: tail-calls `f_700076d688` | I |
| `0x7000d7f9ac` | tests six predicate calls `f_70000a7360`..`f_70000a8dd0` short-circuiting | I |
| `0x7000d7fae0` | guarded by `f_7000d7f9ac`, then runs `f_70001db950` and `f_70001e3f98` | I |
| `0x7000d7fc00` | updates the `+0x10` field when the `f_7000d7f9ac` predicate holds | I |
| `0x7000d7fcc8` | UI update: runs only when the `+0x14` flag is set and the `+0x10` state is 0 or 1, then the `f_70001db`... | I |
| `0x7000d7fdf4` | constructs: stores kind at `+0x10` and count `0x100` at `+0x14` | I |
| `0x7000d7ffe8` | advances the cursor over the array at `+0x8` bounded by `+0x10` | I |

</details>
<details>
<summary><code>0x7000d80000</code> to <code>0x7000dbffff</code> · 170 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000d8005c` | slot 3: returns the member base`+0x910` with id 7 | I |
| `0x7000d8006c` | action dispatch for ids `0x11b`..`0x13f`: handles them and sets the `+0xc` state word to 1 | I |
| `0x7000d80448` | slot 1: deleting-destructor thunk that tail-calls free | C |
| `0x7000d8044c` | slot 2: installs the vtable from `+0x398+0x10` and zeroes the `+0x10`..`+0x1b` fields | I |
| `0x7000d80470` | slot 3: returns the member base`+0x948` with id 2 | I |
| `0x7000d80480` | slot 4: handles ids `0x67` and `0x5b`, decrementing the `+0x8` counter, and calls `f_70000aaea0` | I |
| `0x7000d80500` | slot 3: returns the member base`+0x958` with id 4 | I |
| `0x7000d80510` | slot 4: handles ids `0x71`/`0x122`/`0x167`, clearing the `+0x18` pointer and the `+0x10` or `+0x14` word | I |
| `0x7000d805b8` | slot 3: returns the member base`+0x978` with id 3 | I |
| `0x7000d805c8` | slot 4: handles ids `0xdc`/`0x122`/`0x168` by zeroing `+0x8` and storing `x8` into `+0x14` | I |
| `0x7000d80688` | increments the counter at `+0x8` and resets the `+0xc` entry | I |
| `0x7000d806c4` | slot 1: deleting-destructor thunk, tail-calls free; `0x70021d1ba8` class | C |
| `0x7000d806c8` | slot 2: installs the `+0xb98` vtable and sets the `+0x8` counter to 1 | I |
| `0x7000d806e4` | slot 1: deleting-destructor thunk, tail-calls free; `0x70021d1be0` class | C |
| `0x7000d806e8` | slot 2: installs the `+0xbd0` vtable and zeroes both the `+0x0` and `+0x10` qword pairs | I |
| `0x7000d80700` | slot 1: deleting-destructor thunk, tail-calls free; `0x70021d1c18` class | C |
| `0x7000d80704` | slot 2: installs the `+0xc08` vtable, zeroes `+0x8` and `+0xc` and stores `x8` at `+0x14` | I |
| `0x7000d80728` | tests `f_7000d807d8` and `f_7000d8087c` then updates the `+0x8` vector | I |
| `0x7000d807d8` | queries action `0xa1` through `f_70018688e4` and returns the flag | I |
| `0x7000d8087c` | calls the virtual at `+0x178` of the object at `+0xb70` | I |
| `0x7000d8095c` | slot 3: returns the member base`+0x990` with id 7 | I |
| `0x7000d8096c` | slot 4: dispatches ids `0x14f`..`0x219`, writing the `+0x10` state word and calling `f_7000d1e99c` | I |
| `0x7000d80ab4` | slot 1: deleting-destructor thunk, tail-calls free; `0x70021d1c50` class | C |
| `0x7000d80ab8` | slot 2: installs a vtable from `+0x3a0`, sets a `+0x8` constant containing `0x417f0000` and clears `+0x1`... | I |
| `0x7000d80adc` | returns 1 when the counter at `+0x8` is greater than 2; 9 callers | I |
| `0x7000d80aec` | checks mode `0x19` at `+0x5b0` then runs the input predicate chain | I |
| `0x7000d80bb8` | slot 3: returns the member base`+0x9c8` with id 7 | I |
| `0x7000d80bc8` | slot 4: handles ids `0x150`/`0x200`/`0x20c` and falls through to a tail dispatch of the `+0x10` method | I |
| `0x7000d80c80` | returns `f_70000a7360` AND whether `+0xc` is at most 2 | I |
| `0x7000d80cb0` | slot 1: deleting-destructor thunk, tail-calls free; `0x70021d1c88` class | C |
| `0x7000d80cb4` | slot 2: installs the `+0xc78` vtable and clears the `+0x10` byte; 1 trap site | I |
| `0x7000d80cd0` | queries global `0x13` and indexes `+0x128` when it is 6 | I |
| `0x7000d80d60` | acquires resources `0x2a0` and `0x2a1`, then a third | I |
| `0x7000d80dd0` | reads two ints at `x1`, calls `f_7000d1e798`, tails `f_7000d81570` | I |
| `0x7000d80e10` | reads ints at `x1`+8/`+0x10`, calls `f_7000d1e7b8`, tails `f_7000d81570` | I |
| `0x7000d80e50` | forwards the `+0x0`/`+0x8` message via `f_7000d1e798` to `f_7000d81570` | I |
| `0x7000d80e90` | builds the `+0x8` message reply from the stats accessors | I |
| `0x7000d81510` | releases resources `0x29f`, `0x2a0`, `0x2a1` and `0x2a2` | I |
| `0x7000d81570` | large reply builder reading `+0x688` and the stats getters | I |
| `0x7000d81d4c` | allocates a `0x148`-byte object and stores it at `+0x228` | C |
| `0x7000d81d9c` | destroys and clears the singleton cached at `+0xb68` | I |
| `0x7000d81dd8` | reads the global singleton pointer at `+0xb68`; 121 call sites use it | I |
| `0x7000d81de8` | allocates a `0x168`-byte array and stores count 10 at `+0x4` | C |
| `0x7000d81e1c` | frees the `+0x900` object and releases resources `0x5f`/`0x71` | I |
| `0x7000d81ee0` | acquires resources `0x5f` and `0x71` then tails `f_7000d821c0` | I |
| `0x7000d820a8` | stores the `+0x908` pointer into the `+0x6f8` global slot at `+0xa1e8` | I |
| `0x7000d820d0` | resets the message: zeroes `+0x19`..`+0x40` and the pointers | I |
| `0x7000d821c0` | fills the table from the `+0xda0` object using the card getters | I |
| `0x7000d82570` | dispatches on (`x0`-1) at most 3 through the `+0x20` table | I |
| `0x7000d82690` | clears the message fields at `+0x19`, `+0x21` and `+0x40` | I |
| `0x7000d826b0` | scans the list at `+0x0` comparing entries while counting | I |
| `0x7000d82738` | resets the flags at `+0x18` and `+0x14` | I |
| `0x7000d82750` | runs the state update when `f_70000a8ef0` is true | I |
| `0x7000d82db0` | core message handler dispatching on the id in `x1`..`x3` | I |
| `0x7000d832f0` | forwards `x1`..`x3` to `f_7000d82db0` then `f_7000d85204` | I |
| `0x7000d83330` | reads the `+0x9e4` count of the `+0x6a0` object then forwards | I |
| `0x7000d835b4` | walks the `+0x998` list at `0x50` stride collecting entries | I |
| `0x7000d83a34` | forwards (`x1`, `x2`), saved across a `f_7000d16568` call, to a tail `f_7000d1a440` | I |
| `0x7000d83a60` | switches on action ids `0x154-0x1ff` for bullpen changes | I |
| `0x7000d83cb0` | applies the pitcher change to the `+0xda0` roster object | I |
| `0x7000d83eb0` | bullpen screen handler: logs "`ATT_SCREEN: No more pitchers left.`" and builds the list through f... | C |
| `0x7000d840a0` | sets the byte flag at `+0x22` from `x1`; 3 callers | I |
| `0x7000d840b0` | appends an entry to the vector at `+0x8` when the count allows | I |
| `0x7000d84380` | updates every entry in the `+0x8` array via `f_7000d1e798`/`f_7000d1e7b8` | I |
| `0x7000d845c0` | big dispatcher over the message array at `+0x8` with count `+0x10` | I |
| `0x7000d84f40` | indexes the `+0x128` pointer table by (`x1`>0) and reads `+0x18` | I |
| `0x7000d84fd8` | iterates the `0x24`-byte elements at `+0x8` and applies an update | I |
| `0x7000d85204` | resolves the entry through the `+0x128` table then broadcasts it | I |
| `0x7000d85350` | iterates `0x24`-byte entries and posts resource `0x2ac` | I |
| `0x7000d855fc` | runs the six sub-updates of the pre-play state | I |
| `0x7000d857b0` | large pre-play update gated by `f_70000a82e0`, ends in `f_7000d840b0` | I |
| `0x7000d86250` | reads the `+0x120` count and updates the pitcher rows | I |
| `0x7000d863d4` | handles the `+0x120` selection for the pre-play prompt | I |
| `0x7000d86820` | processes the pending action list when the `+0x21` flag is set | I |
| `0x7000d86b04` | handles the `+0x26` flag path then tails `f_7000d18774` | I |
| `0x7000d86c90` | dispatch chain into the UI: `f_7000d16568`, `f_7000d18070`(...,0), `f_7000d1a2cc`/`f_7000d18cac` and a ta... | I |
| `0x7000d86e04` | queries entry availability at `+0x9e4` for the `+0xda0` object | I |
| `0x7000d86ea0` | sends type 3 to the `+0x660` object via `f_70000c1230` | I |
| `0x7000d86f50` | fills a bullpen row by walking the `+0x998` list | I |
| `0x7000d87120` | fills the next bullpen row from the same `+0x998` list | I |
| `0x7000d8721c` | returns whether the `0x24`-byte entry at `+0x10` is inside `+0x0` | I |
| `0x7000d8728c` | calls `f_7000d840b0` then tails `f_7000d19fd0` with flag 1 | I |
| `0x7000d87334` | stores `x1` and `x2` into the two dwords at `+0x34` and `+0x38` | I |
| `0x7000d8733c` | forwards (`x1`, `x2`) to `f_7000d19fd0` with `x3` = 0 and `x4` = 1 after a `f_7000d16568` call | I |
| `0x7000d87370` | checks pitcher availability and shows the no-pitchers screen | I |
| `0x7000d874ec` | lazily creates the help overlay cached at `+0xb70` | C |
| `0x7000d87564` | destroys the `+0xb70` object through vtable slot 1 and clears it | I |
| `0x7000d8759c` | constructs the Help object whose vtable comes from `+0xcb0` | C |
| `0x7000d875cc` | slot 0 of the game-over dialog vtable: tail-calls `f_70004ef4f0` | I |
| `0x7000d875d0` | deleting destructor: calls `f_7000d875cc` then frees the block | I |
| `0x7000d87600` | picks the pause-menu variant name: snprintfs one of "`PM_Main_GameOver`", "... | C |
| `0x7000d877c0` | walks the `+0x9f8` pool at a `0x4100`-byte stride, following each entry's `+0x20` list and tail-calling... | I |
| `0x7000d878e0` | clears the `0x4100`-byte table based at `+0x9f8` | I |
| `0x7000d87944` | Home Run Derby UI setup: allocates 8 bytes, copies "`ui\hrderby`"/"`HRDerby`" names and sprintf's... | C |
| `0x7000d87a88` | loads the "`Texture`" asset: strncpy's the name, operator new for the wrapper and registers it wi... | C |
| `0x7000d87c90` | constructs the "`SubMenu Selection Box 2`" screen: `Dialog`, `Keyboard`, `Notification` and "... | C |
| `0x7000d88258` | looks up entry `x0` (max `0x4f`) in the `0xd0`-byte table | I |
| `0x7000d882a0` | queues the "`Texture`" draw job: reads the thread-local `+0xe20` slot (tpidr`+0x188`) and calls f_700... | C |
| `0x7000d88630` | loads from the `+0xa20` object and runs the menu update | I |
| `0x7000d88b18` | unreachable trap stub, 1 `rt_udf` site, 8-byte body; called from `0x7000d4f5a4` | I |
| `0x7000d88b20` | reads slot `+0x23c8` of the `+0x9f8` table and notifies | I |
| `0x7000d88c60` | reads the `+0x23c8` object of the `+0x9f8` pool and the `+0xd98` handle, then tail-calls `f_70011af130` | I |
| `0x7000d88d58` | returns the `0x18`-byte entry at `+0xa08` indexed by `x0` | I |
| `0x7000d88db4` | copies the pointer at `+0xf38` to the out-param, returns 1 | I |
| `0x7000d88de4` | gets entry `x0` from the `0xd0` table and moves its `+0x10` | I |
| `0x7000d88ea4` | gets entry `x0` from the `0xd0` table and moves its `+0x40` | I |
| `0x7000d88f64` | gets entry `x0` and hands its `+0xa0` to `f_700033e974` | I |
| `0x7000d89024` | walks the `+0xa08` list writing per-entry data | I |
| `0x7000d890b0` | huge screen update (949 lines / 3328 bytes) driving `f_7000d89f20`, `f_7000d8a080`, `f_7000d8a2e0`, f_7... | I |
| `0x7000d89db0` | swaps two list nodes via `f_7000d8a2e0` when both are non-null | I |
| `0x7000d89f20` | splices nodes between the three linked lists at `x0`/`x1`/`x2` | I |
| `0x7000d8a080` | sorts a bucket chain, switching on (`x1`-`x0`)/8 at most 5 | I |
| `0x7000d8a2e0` | merges two sorted lists by comparing the keys at node`+0x0` | I |
| `0x7000d8a3f4` | compares two objects by their `+0x20` back-links | I |
| `0x7000d8a530` | matches the id at `+0x918` then calls the `f_70008b84b0` helpers | I |
| `0x7000d8a604` | returns true when global query `0x13` yields 4 | I |
| `0x7000d8a628` | maps query 0 results 3..9 through the `+0xaf0` table | I |
| `0x7000d8a664` | returns true when global query 0 yields 9 | I |
| `0x7000d8a684` | returns true when global query 0 yields 3 | I |
| `0x7000d8a6a4` | returns true when global query 0 yields 8 | I |
| `0x7000d8a6c4` | returns true when global query 0 yields 3 or 8 | I |
| `0x7000d8a700` | returns `f_70000a8220`() result as a low bit | I |
| `0x7000d8a718` | returns `f_70000a8df0`() result as a low bit | I |
| `0x7000d8a730` | returns `f_70000a8e40`() result as a low bit | I |
| `0x7000d8a748` | returns `f_70000a8f20`() result as a low bit | I |
| `0x7000d8a760` | returns negated flag bit at `+0xa8` from `+0x728` object | I |
| `0x7000d8a77c` | tests getter `f_7001824b74`(`0x15`) against zero | I |
| `0x7000d8a79c` | tests getter `f_7001824b74`(`0x48`) greater than zero | I |
| `0x7000d8a7bc` | returns `f_70000a7360`() result as a low bit | I |
| `0x7000d8a7d4` | checks byte getter `f_7001824b74`(`0x13`) equals 6 | I |
| `0x7000d8a7f8` | if `f_7000d1f998` true, sets flag via `f_7000d1f9b0`(obj,1) | I |
| `0x7000d8a844` | dispatches virtual [vtable`+0xd0`] on object at `+0xb70` | I |
| `0x7000d8a880` | returns inverted `f_7000d1e970`() on `+0x728` object | I |
| `0x7000d8a8a8` | returns inverted `f_7000d1e99c`() on `+0x728` object | I |
| `0x7000d8a8d0` | returns inverted `f_7000d1edc0`() on `+0x728` object | I |
| `0x7000d8a8f8` | tests `f_7000d1ee18` then `f_70001b0bb4` on field `+0x20` | I |
| `0x7000d8a940` | guarded call to `f_700088e520` and `f_700089de28`, returns 0 | I |
| `0x7000d8a9d8` | guarded call to `f_700088e520` and `f_700089de28`, returns 0 | I |
| `0x7000d8aa70` | calls `f_70008898c4` then tests byte at `+0x7e92` | I |
| `0x7000d8aad0` | compares a caller name against "`MENU`"/"`CAMERA_EDITOR`" and calls the camera-editor hooks f_700... | C |
| `0x7000d8ab98` | returns 0, an empty stub | I |
| `0x7000d8aba0` | sets `x0`=0 and tail-jumps to `f_7000d8a530` | I |
| `0x7000d8aba8` | 6-line tail thunk to `f_7000d8a530` with one unreachable trap site | I |
| `0x7000d8abb0` | compares field `+0x918` with argument, clears `+0x1c8` | I |
| `0x7000d8ac30` | slot 560: writes a packed constant into the `+0x918` object, inits via `f_70008a8954`/`f_70008a8948` an... | I |
| `0x7000d8aef8` | returns pointer at `+0x110` through out parameter | I |
| `0x7000d8af28` | reads subobject `+0x8` of pointer at `+0x110`, dispatches [vtable`+0x40`] | I |
| `0x7000d8af5c` | thread-local job slot at tpidr`+0x188`: takes the `+0xe20` pointer through operator new and tail-call... | C |
| `0x7000d8b120` | slot 2: loads the singleton at `+0xbd0` and tail-dispatches through its vtable entry at `+0x10` | I |
| `0x7000d8b138` | pause-menu builder: 639 lines creating the "`PM_Main_Alternate`" screen objects via `f_7000dc0da0`/... | C |
| `0x7000d8bad4` | thread-local job variant: reads the `+0xe20` pointer (tpidr`+0x188`), calls `f_7000573b00`, then tail f... | I |
| `0x7000d8bc80` | slot 4: loads the `+0xbd0` singleton and tail-dispatches through its vtable entry at `+0x18` | I |
| `0x7000d8bc98` | slot 5: releases the `+0x8` member through its vtable `+0x8` entry and clears the field | I |
| `0x7000d8bccc` | thunk: forwards to the `+0xbd0` singleton's vtable entry at `+0x28`; called from `0x7000d88630` | I |
| `0x7000d8bce4` | thunk: forwards to the `+0xbd0` singleton's vtable entry at `+0x30`; second call site in `0x7000d88630` | I |
| `0x7000d8bcfc` | thunk: forwards to the `+0xbd0` singleton's vtable entry at `+0x38`; caller `0x7000d88b20` | I |
| `0x7000d8bd14` | thunk: forwards to the `+0xbd0` singleton's vtable entry at `+0x40`; caller `0x7000d88b20` | I |
| `0x7000d8bd2c` | empty vtable slot 0 of the Pause_Menu class: 5 lines, prologue and return only | I |
| `0x7000d8bd30` | vtable slot 1: deletes the object by tail-calling `f_70005b19d0` | C |
| `0x7000d8bd34` | returns pointer at `+0x118` through out parameter | I |
| `0x7000d8bd6c` | returns pointer at `+0x118` through out parameter | I |
| `0x7000d8bd9c` | lazily allocates and memsets object stored at `+0x118` | I |
| `0x7000d8bde4` | frees object at `+0x118` and clears the pointer | I |
| `0x7000d8be14` | memset helper: fills `0x13b3` bytes of the caller's buffer with zero | C |
| `0x7000d8be20` | memsets `0x1380` bytes and clears byte at `+0x1380` | I |
| `0x7000d8c080` | memsets `0x780` bytes then builds data via `f_70001db950` | I |
| `0x7000d8c388` | long routine calling `f_70003fde34` and saving 16 registers | I |
| `0x7000d8c960` | indexes table by byte at `+0x1380`, tail-calls `f_7000d8d210` | I |
| `0x7000d8c98c` | indexes table by byte at `+0x1380`, tail-calls `f_7000d8e8a0` | I |
| `0x7000d8c9b8` | indexes table by byte at `+0x1380`, tail-calls `f_7000d8ff40` | I |

</details>

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
