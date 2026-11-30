_Tags: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region C, part 3 of 4: 3,500 functions read from their own code (811 confirmed by a string or a named callee, 2,669 inferred from the operations, 20 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x7000d80000</code> to <code>0x7000dbffff</code> · 744 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000d8c9e4` | indexes table by byte at `+0x1380`, tail-calls `f_7000d91560` | I |
| `0x7000d8ca10` | bounds-checks index `x1` against `+0x1380`, returns entry | I |
| `0x7000d8ca44` | selects string pointer by comparing `x0` against `0x3b`/`0x45`/`0x59` | I |
| `0x7000d8ca90` | writes byte at `+0x1394` and calls `f_700066cc70`, `f_700069148c` | I |
| `0x7000d8cd20` | tests `f_700185bc80` then touches region at `+0x1394` | I |
| `0x7000d8cd94` | formats '`%d`-`%d`' into buffer at `+0x13b2`, size `0x100` | C |
| `0x7000d8cdcc` | large dispatcher comparing keys `0x87` and `0x88` near `+0x1381` | I |
| `0x7000d8d210` | 1131-line dispatch loop: walks a list at `0x18`-byte stride, calls `f_7000d8e250` and `f_7000d8e720`, o... | I |
| `0x7000d8e250` | computes element count by `0x18` division, calls `f_7000d8e720` | I |
| `0x7000d8e720` | compares float keys at `+0x8` across three records | I |
| `0x7000d8e8a0` | sibling 1137-line dispatch loop over the same `0x18`-stride list shape, calling `f_7000d8f8f0` and f_... | I |
| `0x7000d8f8f0` | computes element count by `0x18` division, calls `f_7000d8fdc0` | I |
| `0x7000d8fdc0` | compares float keys at `+0xc` across three records | I |
| `0x7000d8ff40` | third 1108-line dispatch loop of the same group, calling `f_7000d90f20` and `f_7000d913e0` | I |
| `0x7000d90f20` | computes element count by `0x18` division, calls `f_7000d913e0` | I |
| `0x7000d913e0` | compares float keys at `+0x10` across three records | I |
| `0x7000d91560` | fourth 1113-line dispatch loop of the group, called from `0x7000d8c9e4`; body calls `f_7000d92560` an... | I |
| `0x7000d92560` | computes element count by `0x18` division, calls `f_7000d92a30` | I |
| `0x7000d92a30` | compares int keys at `+0x14` and stores merged record | I |
| `0x7000d92bb0` | frees list head and stores pointer at `+0x8` | I |
| `0x7000d92bd0` | resets counters at `+0xaa8`/`+0xab0` and rebuilds list at `+0xab8` | I |
| `0x7000d92c38` | allocates `0x358`-byte object and initialises fields | I |
| `0x7000d93000` | compares the two 64-bit halves of the 128-bit value at `+0x128`, rewrites `+0x8` when they match, the... | I |
| `0x7000d930c0` | vector-like insert using operator new, frees old storage | C |
| `0x7000d931e0` | looks up entry at `+0xaa8` and dispatches [vtable`+0x18`] | I |
| `0x7000d93260` | walks vector bounds at `+0x128` comparing begin and end | I |
| `0x7000d93320` | inserts into vector at `+0x128`, tail-calls `f_70000001d0` | I |
| `0x7000d93410` | raises the `std::vector` length_error for the `vector` at `+0x4c0` via `f_700000e650` | C |
| `0x7000d93430` | vtable slot 561: zeroes the 16 bytes at `+0x8` of the object held at `+0xab8`, then tail-calls f_7000... | I |
| `0x7000d93454` | two virtual calls, `f_7000d88258`, tail dispatch [vtable`+0x48`] | I |
| `0x7000d934c8` | chains virtual calls via [vtable`+0x88`], `+0x50`, `+0x60` | I |
| `0x7000d9350c` | sets the state dword at `+0x14` to 2 and tail-dispatches the virtual at vtable`+0x58` | I |
| `0x7000d93530` | clears the state dword at `+0x14` to 0 when it is set, then dispatches the virtual at vtable`+0x60` | I |
| `0x7000d9354c` | empty vtable slot 0 of the 18-slot Bullet_Time action class: 5 lines, no operations | I |
| `0x7000d93550` | vtable slot 7 setter: writes `x9` into the 32-bit field at `+0x0` of the object in `x8` | I |
| `0x7000d9355c` | empty vtable slot 8 method of the `MainGroup` action: 7 lines, no operations in the body | I |
| `0x7000d93564` | empty vtable slot 9 method of the `MainGroup` action: 5 lines, prologue and return only | I |
| `0x7000d93568` | empty vtable slot 10 method of the `MainGroup` action, 5 lines with no operations | I |
| `0x7000d9356c` | empty vtable slot 11 of the Bullet_Time action class: 5 lines, no operations | I |
| `0x7000d93570` | empty vtable slot 12 of the Bullet_Time action class: 5 lines, no operations | I |
| `0x7000d93574` | empty vtable slot 16 method of the `MainGroup` action, 5 lines with no operations | I |
| `0x7000d93578` | unreachable trap stub, 1 `rt_udf` site: last (slot 17) entry of the `MainGroup` vtable | I |
| `0x7000d93580` | dispatches on bit flags `0x4000`/`0x2000`/`0x400`/`0x200` of `x0` | I |
| `0x7000d935f0` | tail-calls the table builder `f_7000d93600` that registers the `TARGET_PROMPT_TAB` rows | I |
| `0x7000d93600` | vtable slot 562: writes the `TARGET_`*/`BULLET_TIMER`* row names into the table at `+0xb20`, then c... | C |
| `0x7000d93718` | vtable slot 8 event dispatch: opens the iteration with `f_7000df0e34`, then skips event ids below 1... | I |
| `0x7000d938d0` | vtable slot 15 render hook: returns when the `+0x8` sub-object is null, else calls `f_70008b84b0`, f_... | I |
| `0x7000d93d80` | builds ACT_PITCH_FILL_%d action, resets `+0x18` and `+0x88` | C |
| `0x7000d93fa8` | writes 2 into the dword at `+0x10` and returns 0 | I |
| `0x7000d93fb8` | clears the dword at `+0x10` to 0 and returns 0 | I |
| `0x7000d93fc4` | getter: returns the 32-bit field at `+0xa0` | I |
| `0x7000d93fcc` | getter: returns the 32-bit field at `+0xa4` (the counter zeroed by `f_7000d94558`) | I |
| `0x7000d93fd4` | copies field `+0xa4` into `+0xa0`, clears `+0xc0` | I |
| `0x7000d93fe4` | two-level getter: follows `+0x2d8` to a sub-object and returns its dword at `+0x168` | I |
| `0x7000d93ff8` | clears the dword at `+0xc0` to 0 and returns 0 | I |
| `0x7000d94004` | branches on field `+0xc8` == 2, calls `f_7000dc8760` | I |
| `0x7000d9408c` | sets `+0xb0` to 8 or 9 from field `+0xa8` == 12 | I |
| `0x7000d940b4` | maps flag bits in `+0x110` to state written at `+0xb0` | I |
| `0x7000d94164` | indexes array at `+0x720` by counter `+0xa8` | I |
| `0x7000d941e8` | walks array at `+0x720` calling `f_70000dc68c` and `f_7000238ef4` | I |
| `0x7000d94420` | returns 0, an empty stub | I |
| `0x7000d94428` | returns object at `+0x288` then tail-calls `f_700089d4e0` | I |
| `0x7000d9445c` | empty vtable slot 9 of the Bullet_Time action class: 5 lines, no operations | I |
| `0x7000d94460` | empty vtable slot 10 of the Bullet_Time action class: 5 lines, no operations | I |
| `0x7000d94464` | vtable slot 4: marks the `+0x10` dword as 1 and calls `f_7000898620` then `f_700089c720` on the `+0x8` ob... | I |
| `0x7000d944b0` | vtable slot 5: sets state 3 and plays the "`ACT_EXIT`" string through `f_700089d4e0` | C |
| `0x7000d944d8` | vtable slot 3: for an input code up to `0x22` chooses between the state-2 helper `f_7000d9350c` and t... | I |
| `0x7000d94508` | vtable slot 6 update hook: tests a flag from `f_70000a7fa0`, then tail-calls the update at `f_7000d9`... | I |
| `0x7000d94558` | pitch-fill meter update: zeroes `+0xa4`, calls `f_7000d9524c` for the throw meter, and reports the "... | C |
| `0x7000d94668` | main update of the pitch-meter UI: runs only when `+0x10` is set and chains the six helpers that dr... | C |
| `0x7000d94848` | bounds-checks index `x1` <= `0x10` in table at `+0x18` | I |
| `0x7000d94864` | looks up and plays the "`HookSlide`" case on the object at `+0x8` via `f_700089de28` | C |
| `0x7000d9489c` | computes angle with cosf over pitch data at `+0x720` | C |
| `0x7000d94ab4` | updates `+0xa4` when flag `+0x160` set via `f_7000dc8bf8` | I |
| `0x7000d94b50` | recomputes `+0xa4` with `f_7000dc886c` when `+0x160` set | I |
| `0x7000d94c4c` | validates `+0x18`/`+0x20` pointers then calls `f_70016703f0` | I |
| `0x7000d94dc0` | shows the button-sequence prompt (format "`ShowButtonSequence%d`") when both `+0x28` and `+0x18` are set | C |
| `0x7000d94f14` | calls `f_70013f1050` when flag `+0x160` is set | I |
| `0x7000d94fe0` | large pitch-feedback routine ending in tail `f_70005e6830` | I |
| `0x7000d9524c` | drives the throw meter: moves the `ThrowTick`/`ThrowPerfect`/`ThrowGood` markers and plays "... | C |
| `0x7000d95580` | vtable slot 16: raises event ids `0x7f` and `0x85` through `f_70005e6830` with mode 3, plus a third in... | I |
| `0x7000d95618` | event handler: branches on event id `0x1bc`/`0x1bd` to play "`ThrowMeterFinished`", the Timing_* and... | C |
| `0x7000d957a8` | vtable slot 17: lowers event ids `0x7f`, `0x85` and `0x2b5` through `f_70005e69d0` | I |
| `0x7000d95824` | vtable slot 1: deletes the Bullet_Time action object via `f_70005b19d0` | C |
| `0x7000d95828` | vtable slot 2: returns the constant type id 0xb | I |
| `0x7000d95830` | vtable slot 7: returns the "`Bullet_Time`" name literal (base + `0xc1f`) through `f_70018a38a0` | C |
| `0x7000d9583c` | vtable slot 13: stores `x0` into the 64-bit pointer at `+0x288` | I |
| `0x7000d9584c` | vtable slot 14: clears the 64-bit pointer at `+0x288` | I |
| `0x7000d9585c` | slot 1 of a 3-slot interface: calls `f_700088feb8`, then tail-calls `f_70008b8530` | I |
| `0x7000d95880` | slot 2 of a 3-slot interface: delegate invoke thunk, rebases `x0` from (`+0x10`, `+0x20` >> 1) and disp... | I |
| `0x7000d958a0` | tail-calls the fielder-attribute table builder `f_7000d958b0` | I |
| `0x7000d958b0` | vtable slot 563: fills the fielder-attribute table reached from `+0xbb8` with the `FIELDER_`* row n... | C |
| `0x7000d95990` | vtable slot 8 of Field_Analysis: event dispatch that skips ids below 1 and calls `f_7000d1cd78`, f_... | C |
| `0x7000d95c18` | vtable slot 15 render hook of Field_Analysis: bails when `+0x8` is null, else `f_70008b84b0`/`f_700088`... | I |
| `0x7000d95d4c` | calls the virtual at vtable`+0x30` with vs0 zeroed, then returns 0 | I |
| `0x7000d95d70` | writes 2 into the dword at `+0x10` and returns 0 | I |
| `0x7000d95d80` | clears the dword at `+0x10` to 0 and returns 0 | I |
| `0x7000d95d8c` | empty vtable slot 9 method of the Field_Analysis action, 5 lines with no operations | I |
| `0x7000d95d90` | empty vtable slot 10 method of the Field_Analysis action, 5 lines with no operations | I |
| `0x7000d95d94` | empty vtable slot 3 method of the Field_Analysis action: 5 lines, no operations | I |
| `0x7000d95d98` | vtable slot 4: sets the `+0x10` dword to 1 and calls `f_7000898620` then `f_700089c720` on the object a... | I |
| `0x7000d95de4` | vtable slot 5: sets state 3 and starts the "`ACT_EXIT`" string through `f_700089d4e0` | C |
| `0x7000d95e10` | vtable slot 6 update: runs only when `+0x10` is set; calls `f_7000d1cd78` then the label helpers f_70... | I |
| `0x7000d95f54` | vtable slot 16: raises event ids `0x91` and `0x93` through `f_70005e6830` with mode 3 | I |
| `0x7000d95f9c` | routes event `0x93`/`0x91` to `f_7000d9350c`/`f_7000d93530` | I |
| `0x7000d95fc0` | vtable slot 17: lowers event ids `0x91` and `0x93` through `f_70005e69d0` | I |
| `0x7000d95ffc` | vtable slot 1: deletes the Field_Analysis action object via `f_70005b19d0` | C |
| `0x7000d96000` | vtable slot 2: returns 0, the type id of the Field_Analysis action | I |
| `0x7000d96008` | vtable slot 7: returns the "`Field_Analysis`" name literal (base + `0xd7c`) through `f_70018a38a0` | C |
| `0x7000d96014` | vtable slot 13: stores `x0` into the 64-bit pointer at `+0x398` | I |
| `0x7000d96024` | vtable slot 14: clears the 64-bit pointer at `+0x398` | I |
| `0x7000d96034` | slot 1 of a 3-slot interface: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000d96058` | slot 2 of a 3-slot interface: delegate invoke thunk rebasing `x0` from (`+0x10`, `+0x20` >> 1), dispatc... | I |
| `0x7000d96080` | tail-calls the throwing/diving table builder `f_7000d96090` | I |
| `0x7000d96090` | vtable slot 564: fills the throw/dive table reached from `+0xbf0` with the `THROW_`*/`DIVE_`* row n... | C |
| `0x7000d961fc` | vtable slot 8 of the Fielding class: event dispatch using the "`^b63^`"/"`^b5^`"/"`^b4^`" button... | C |
| `0x7000d96518` | vtable slot 15 render hook of the Fielding class: returns when `+0x8` is null, else calls the three... | I |
| `0x7000d96738` | writes state constants at `+0x10`, `+0x359` and `+0x368` | I |
| `0x7000d96740` | writes 2 into the dword at `+0x10` and returns 0 | I |
| `0x7000d96750` | clears the dword at `+0x10` and the byte at `+0x359` to 0, then returns 0 | I |
| `0x7000d96760` | sets the byte at `+0x368` to 1 and returns 0 | I |
| `0x7000d96770` | clears the byte at `+0x368` to 0 and returns 0 | I |
| `0x7000d9677c` | returns `f_7000d1fcd0`(object from `+0x128`, 0) as bool | I |
| `0x7000d967a4` | empty vtable slot 9 method of the Fielding action, 5 lines with no operations | I |
| `0x7000d967a8` | empty vtable slot 10 method of the Fielding action, 5 lines with no operations | I |
| `0x7000d967ac` | vtable slot 3: when `f_7000db7210` succeeds and `f_70000aa6c0` fails, calls `f_7000dbb784` then picks f... | I |
| `0x7000d96850` | vtable slot 4: sets the `+0x10` dword to 1 and calls `f_7000898620` / `f_700089c720` on the object at `+0x8` | I |
| `0x7000d9689c` | vtable slot 5: sets state 3 and plays the "`ACT_OFF`" string through `f_700089d4e0` | C |
| `0x7000d968c4` | vtable slot 6 update: chains the `PickoffRunner`, throw, switch and User_%d HUD updates | C |
| `0x7000d968f8` | builds the `PickoffRunner` HUD groups: gated on `+0x10`, resolves the `FielderGroup`/`SwitchGroup`/... | C |
| `0x7000d96ca0` | throw-sequence HUD update: plays "`ACT_THROW_START`"/"`ACT_THROW_END`" and reads the sub-object f... | C |
| `0x7000d971e4` | fielder-switch HUD update: when `+0x10` is set, plays "`ACT_SWITCH_START`"/"`ACT_SWITCH_END`" based... | C |
| `0x7000d972c0` | builds each user's HUD row (format "`User_%d`") with strncpy; 653 lines with three indirect calls | C |
| `0x7000d97bdc` | turns off the pickoff prompt: follows `+0x548` and plays "`ACT_PICKOFF_RUNNER_OFF`" through f_70008... | C |
| `0x7000d97c48` | shows the cutoff prompt: plays "`ACT_CUTOFF_START`" on the `+0x548` group and sets up "`BallGroup`" | C |
| `0x7000d97cbc` | hides the cutoff prompt: plays "`ACT_CUTOFF_END`" on the `+0x548` group and clears it through f_700... | C |
| `0x7000d97d24` | vtable slot 16: raises event ids `0x13f` and `0x41` through `f_70005e6830` with mode 3, plus more in th... | I |
| `0x7000d97e34` | event handler for the fielding prompts: maps event ids `0x131`/`0x132`/`0x2ad` onto the `PickoffRunner`... | C |
| `0x7000d98144` | vtable slot 17: lowers event ids `0x13f`, `0x41` and `0x2b5` through `f_70005e69d0` | I |
| `0x7000d98220` | vtable slot 1: deletes the Fielding action object via `f_70005b19d0` | C |
| `0x7000d98224` | vtable slot 2: returns the constant type id 0xc | I |
| `0x7000d9822c` | vtable slot 7: returns the "`Fielding`" name literal (base + `0xead`) through `f_70018a38a0` | C |
| `0x7000d98238` | vtable slot 13: stores `x0` into the 64-bit pointer at `+0x548` | I |
| `0x7000d98248` | vtable slot 14: clears the 64-bit pointer at `+0x548` | I |
| `0x7000d98258` | slot 1 of a 3-slot interface: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000d9827c` | slot 2 of a 3-slot interface: delegate invoke thunk rebasing `x0` from (`+0x10`, `+0x20` >> 1) and disp... | I |
| `0x7000d98298` | vtable slot 15 render hook: bails when the `+0x8` sub-object is null, else calls the three UI submi... | I |
| `0x7000d983cc` | calls the virtual at vtable`+0x30` with vs0 zeroed, then returns 0 | I |
| `0x7000d983f0` | writes 2 into the dword at `+0x10` and returns 0 | I |
| `0x7000d98400` | clears the dword at `+0x10` to 0 and returns 0 | I |
| `0x7000d9840c` | returns pointer at `+0x550` through out parameter | I |
| `0x7000d98440` | vtable slot 3: bit-tests the input code `x1` (limit `0x1f`, mask `0xc000140`) and tail-calls the clear... | I |
| `0x7000d98468` | vtable slot 4: sets the `+0x10` dword to 1 and calls `f_7000898620` / `f_700089c720` on the object at `+0x8` | I |
| `0x7000d984b4` | vtable slot 5: sets state 3 and plays the "`ACT_EXIT`" string through `f_700089d4e0` | C |
| `0x7000d984dc` | vtable slot 6: builds the "`MainGroup`" panel when `+0x10` is set; loads `+0x710` and calls `f_7000dc8`... | C |
| `0x7000d985fc` | tests virtual [vtable`+0xd8`] on `+0x728` object then `f_7000d1ed3c` | I |
| `0x7000d9865c` | vtable slot 1: deletes the action object via `f_70005b19d0` | C |
| `0x7000d98660` | vtable slot 2: returns the constant type id 1 | I |
| `0x7000d98668` | vtable slot 13: stores `x0` into the 64-bit pointer at `+0x550` | I |
| `0x7000d98678` | vtable slot 14: clears the 64-bit pointer at `+0x550` | I |
| `0x7000d98688` | slot 1 of a 3-slot interface: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000d986ac` | slot 2 of a 3-slot interface: delegate invoke thunk rebasing `x0` from (`+0x10`, `+0x20` >> 1) and disp... | I |
| `0x7000d986d0` | tail-calls the builder `f_7000d986e0` that registers the `ONLINE_VANITY_TEX_HOMEAWAY` rows | I |
| `0x7000d986e0` | vtable slot 565: fills the swing-feedback/ABS-challenge label table reached from `+0xc78`, then cal... | C |
| `0x7000d988bc` | vtable slot 8 of `OnlineChatView`: chat event dispatch that builds message lines and falls back to... | C |
| `0x7000d990d0` | vtable slot 15 render hook of `OnlineChatView`: returns when `+0x8` is null, else runs the 902-line U... | I |
| `0x7000d99ed0` | sets state `+0x10`=2 and branches on getter equal 6 | I |
| `0x7000d99f64` | clears the dword at `+0x10` to 0 and returns 0 | I |
| `0x7000d99f70` | writes 2 into the dword at `+0x30` and returns 0 | I |
| `0x7000d99f80` | clears the dword at `+0x30` to 0 and returns 0 | I |
| `0x7000d99f8c` | writes 2 into the dword at `+0x34` and returns 0 | I |
| `0x7000d99f9c` | clears the dword at `+0x34` to 0 and returns 0 | I |
| `0x7000d99fa8` | writes 2 into the dword at `+0x38` and returns 0 | I |
| `0x7000d99fb8` | clears the dword at `+0x38` to 0 and returns 0 | I |
| `0x7000d99fc4` | writes 2 into the dword at `+0x3c` and returns 0 | I |
| `0x7000d99fd4` | clears the dword at `+0x3c` to 0 and returns 0 | I |
| `0x7000d99fe0` | builds a swing-feedback line: looks up the "`SwingFeedback`" text, then lays it out with `f_7000dc`... | C |
| `0x7000d9a088` | sets the dword at `+0x40` to 2 and returns 0 | I |
| `0x7000d9a098` | zeroes the dword at `+0x40` and returns 0 | I |
| `0x7000d9a0a4` | sets the dword at `+0x44` to 2 and returns 0 | I |
| `0x7000d9a0b4` | zeroes the dword at `+0x44` and returns 0 | I |
| `0x7000d9a0c0` | sets the dword at `+0x48` to 2 and returns 0 | I |
| `0x7000d9a0d0` | zeroes the dword at `+0x48` and returns 0 | I |
| `0x7000d9a0dc` | sets the dword at `+0x4c` to 2 and returns 0 | I |
| `0x7000d9a0ec` | zeroes the dword at `+0x4c` and returns 0 | I |
| `0x7000d9a0f8` | sets the dword at `+0x50` to 2 and returns 0 | I |
| `0x7000d9a108` | zeroes the dword at `+0x50` and returns 0 | I |
| `0x7000d9a114` | parses atoi argument into field `+0x33c` | C |
| `0x7000d9a168` | sets the dword at `+0x54` to 2 and returns 0 | I |
| `0x7000d9a178` | zeroes the dword at `+0x54` and returns 0 | I |
| `0x7000d9a184` | sets the dword at `+0x58` to 2 and returns 0 | I |
| `0x7000d9a194` | zeroes the dword at `+0x58` and returns 0 | I |
| `0x7000d9a1a0` | draws the "`OnlineWait`" spinner row: follows `+0xda8` and calls `f_70014a68d8` plus the layout helpe... | C |
| `0x7000d9a2fc` | sets the dword at `+0x5c` to 2 and returns 0 | I |
| `0x7000d9a30c` | zeroes the dword at `+0x5c` and returns 0 | I |
| `0x7000d9a318` | combines two predicates and tests field `+0x9cc` == 3 | I |
| `0x7000d9a36c` | tail-calls atoi on the first string argument | C |
| `0x7000d9a38c` | parses atoi then calls `f_7000a57d6c`, clears `+0x6c` | C |
| `0x7000d9a418` | sets the dword at `+0x64` to 2 and returns 0 | I |
| `0x7000d9a428` | zeroes the dword at `+0x64` and returns 0 | I |
| `0x7000d9a434` | sets the dword at `+0x60` to 2 and returns 0 | I |
| `0x7000d9a444` | zeroes the dword at `+0x60` and returns 0 | I |
| `0x7000d9a450` | sets the dword at `+0x68` to 2 and returns 0 | I |
| `0x7000d9a460` | zeroes the dword at `+0x68` and returns 0 | I |
| `0x7000d9a46c` | sets the dword at `+0x6c` to 2 and returns 0 | I |
| `0x7000d9a47c` | zeroes the dword at `+0x6c` and returns 0 | I |
| `0x7000d9a488` | getter: returns the dword at `+0x34c`, the field `f_7000d9b8b8` stores the baserunning message id in | I |
| `0x7000d9a490` | queries table at `+0x680` for key `0x71` | I |
| `0x7000d9a514` | getter: returns the single byte at `+0x340` | I |
| `0x7000d9a51c` | returns pointer at `+0x780` through out parameter | I |
| `0x7000d9a550` | assign/copy operator using operator new, strcpy and memset | C |
| `0x7000d9a67c` | empty vtable slot 10 of the `OnlineChatView` action, 5 lines with no operations | I |
| `0x7000d9a680` | vtable slot 3: tail-calls `f_7000d9350c` when `x1` is non-zero, else the clear helper `f_7000d93530` | I |
| `0x7000d9a68c` | vtable slot 4: sets the `+0x10` dword to 1 and calls `f_7000898620` / `f_700089c720` on the object at `+0x8` | I |
| `0x7000d9a6d8` | vtable slot 5: sets state 3 and plays the "`ACT_EXIT`" string through `f_700089d4e0` | C |
| `0x7000d9a730` | vtable slot 6 update for `OnlineChatView`: handles the "`Hide_TopLeft`"/"`Unhide_TopLeft`" cases, c... | C |
| `0x7000d9aa7c` | branches on `+0x10` == 2, indexes dwords at `x0` + `x1`*4 | I |
| `0x7000d9ac20` | copies string and walks list from `+0x18` setting flags | C |
| `0x7000d9ae70` | tests dword at `+0x30` + `x0`*4 equals 2 | I |
| `0x7000d9ae9c` | if object at `+0x780` has `+0x10` == 2, calls `f_700089d4e0` | I |
| `0x7000d9af58` | walks `+0x780` object entries with `+0x10` == 2 | I |
| `0x7000d9b008` | copies name with strncpy/strcpy into object at `+0x780` | C |
| `0x7000d9b10c` | copies name with strncpy/strcpy into object at `+0x780` | C |
| `0x7000d9b21c` | assigns name fields at `+0x8` via strncpy and strcpy | C |
| `0x7000d9b318` | assigns string fields, clears stack buffer at `sp+0x208` | C |
| `0x7000d9b424` | gated by `f_70000a7360`, checks `+0x10` == 2, calls `f_700089d4e0` | I |
| `0x7000d9b4b0` | gated by `f_70000a7360`, checks `+0x10` == 2, calls `f_700089d4e0` | I |
| `0x7000d9b550` | tail-calls `f_7000d9b56c`(obj from `+0x780`, 1) | I |
| `0x7000d9b56c` | shows the per-player chat prompt: picks "`ACT_P1_CHAT_ON`"/"`ACT_P2_CHAT_ON`"/"`ACT_P3_CHAT_ON`"... | C |
| `0x7000d9b6f8` | tail-calls `f_7000d9b56c`(obj from `+0x780`, 0) | I |
| `0x7000d9b714` | co-op defensive-position prompt: selects the `ACT_COOP_DEF_`* or `ACT_COOP_OFF_`* strings based o... | C |
| `0x7000d9b850` | clears the co-op position prompt: plays "`ACT_COOP_OFF_POS_OFF`" or "`ACT_COOP_DEF_POS_OFF`" when... | C |
| `0x7000d9b8b8` | shows or hides the baserunning message: stores the id at `+0x34c` and plays the `ACT_SHOW`/... | C |
| `0x7000d9b924` | shows or hides the base-for-play banner: writes the id to `+0x34c`, calls `f_70005e6b40` with `0x1ff`,... | C |
| `0x7000d9b9ac` | sets `+0x33c` and flag `+0x340`, compares `+0x10` == 2 | I |
| `0x7000d9ba48` | stores id `+0x33c` and copies `0xff` bytes to `+0x134` | C |
| `0x7000d9baec` | plays the "`ACT_PAUSE_TIMER_EXPIRED`" string through `f_700089d4e0` | C |
| `0x7000d9bb08` | vtable slot 16: raises event ids 0x1 and `0x3a` with mode 3, then id `0xdc` with mode 6, through f_70... | I |
| `0x7000d9bc80` | challenge event handler: maps event ids `0x212`/`0x213` to "`ACT_CHALLENGE_PITCH_FAIL`" and hides the... | C |
| `0x7000d9c230` | handles event `0xdc`, stores `+0x344`, tail `f_70005e69d0` | I |
| `0x7000d9c274` | vtable slot 17: lowers event ids 0x1 and `0x3a` through `f_70005e69d0`, plus a third in the elided tail | I |
| `0x7000d9c3a4` | destructor: sets vtable slot 0 and frees pointer at `+0x18` | I |
| `0x7000d9c3cc` | deleting destructor: sets vtable from `+0xac0`, frees `+0x20` | I |
| `0x7000d9c40c` | vtable slot 2: returns the constant type id `0x2c` | I |
| `0x7000d9c414` | vtable slot 7: returns the "`Icon`" name literal (base + `0x91e`) through `f_70018a38a0` | C |
| `0x7000d9c420` | vtable slot 13: stores `x0` into the 64-bit pointer at `+0x780` | I |
| `0x7000d9c430` | vtable slot 14: clears the 64-bit pointer at `+0x780` | I |
| `0x7000d9c440` | slot 1 of a 3-slot interface: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000d9c464` | slot 2 of a 3-slot interface: delegate invoke thunk rebasing `x0` from (`+0x10`, `+0x20` >> 1) and disp... | I |
| `0x7000d9c480` | raises the `std::vector` length_error for the `vector` at `+0x4c0` via `f_700000e650` | C |
| `0x7000d9c4a0` | vector-like grow/copy using operator new, strcpy and `f_7000d9c630` | C |
| `0x7000d9c630` | one-line forwarder: tail-calls the next chain link `f_7000d9c640` | I |
| `0x7000d9c640` | second forwarder in the chain: tail-calls `f_7000d9c650` | I |
| `0x7000d9c650` | third forwarder in the chain: tail-calls the notification-table builder `f_7000d9c660` | I |
| `0x7000d9c660` | vtable slot 566: fills the notification panel at `+0xce0` from `NOTIFICATION`/`CHALLENGE`/... | C |
| `0x7000d9cc7c` | vtable slot 8 of `GameNotification`: routes each notification event to the "werSwing" (`f_7000d9cf00`... | C |
| `0x7000d9cf00` | builds the swing-result notification body tagged "`werSwing`", using `f_7000658704`/`f_7000443bb0` an... | C |
| `0x7000d9d53c` | builds the second notification detail row tagged "`BE*4`" from the `f_7000426da8` / `f_7000427344` ac... | C |
| `0x7000d9d830` | vtable slot 15 render hook of `GameNotification`: bails when `+0x8` is null, else calls `f_70008b84b0`/... | I |
| `0x7000d9dba0` | parses atoi with negative check, compares pair at `+0x20` | C |
| `0x7000d9dc30` | parses atoi argument into field `+0x18` | C |
| `0x7000d9dcb4` | writes 2 into the dword at `+0x18` and returns 0 | I |
| `0x7000d9dcc4` | clears the dword at `+0x18` to 0 and returns 0 | I |
| `0x7000d9dcd0` | returns 0, an empty stub | I |
| `0x7000d9dcd8` | validates atoi argument then returns 0 | C |
| `0x7000d9dd24` | validates atoi argument then returns 0 | C |
| `0x7000d9dd6c` | validates atoi argument then returns 0 | C |
| `0x7000d9ddb4` | atoi then `f_7000426eac`, returns its low byte | C |
| `0x7000d9de10` | atoi then returns field `+0x48` | C |
| `0x7000d9de54` | returns pointer at `+0xcd8` through out parameter | I |
| `0x7000d9de88` | vtable slot 9: clears the notification buffer from `+0x6e0` through `+0x710` and the dword at `+0x717` | I |
| `0x7000d9deb0` | empty vtable slot 10 of the `GameNotification` class: 5 lines, no operations | I |
| `0x7000d9deb4` | vtable slot 3: tail-calls `f_7000d9350c` when `x1` is non-zero, else the clear helper `f_7000d93530` | I |
| `0x7000d9dec0` | vtable slot 4: sets the `+0x10` dword to 1 and calls `f_7000898620` / `f_700089c720` on the object at `+0x8` | I |
| `0x7000d9df0c` | vtable slot 5: sets state 3 and plays the "`Exit`" string through `f_700089d4e0` | C |
| `0x7000d9df40` | vtable slot 6 update: shows or hides the notification title, copying the text with strcpy and pla... | C |
| `0x7000d9e5e0` | action handler calling `f_7000944008` and `f_7000503f80` | I |
| `0x7000d9e8b0` | action handler calling `f_7000dbb674` and `f_70001db950` | I |
| `0x7000d9eb2c` | copies string and reads object at `+0x5d8` | C |
| `0x7000d9ecc0` | memsets then formats text with sprintf and `f_7000440bb0` | C |
| `0x7000d9eef4` | builds a notification text line: three strings plus a signed count, appended after a strlen measu... | I |
| `0x7000d9f1e0` | copies names and calls `f_7000d1e244` with three arguments | C |
| `0x7000d9f368` | builds the "`XP Gain`" text: strncpy, strcat and strcpy into the notification buffer when f_70000... | C |
| `0x7000d9f4c8` | builds the hitting/pitching summary label: copies "`Hitting`" or "`Pitching`" with strncpy/strcpy... | C |
| `0x7000d9f630` | builds 'On Base' label via `f_7000a17e10` and `f_7000d1b870` | C |
| `0x7000d9fad4` | composes the "`Goals Completed`" goal text with strncpy/strcpy and refreshes the goal UI | C |
| `0x7000d9fc5c` | computes index difference `x20`-`x21` and formats with sprintf | C |
| `0x7000d9fdf0` | gated by byte `+0x71b`, formats then tail-calls `f_7000da4070` | C |
| `0x7000d9ff80` | formats the at-bat result text (`single`/`double`/`triple`/`home run`) with the `^f7^%d^f0^-%d` r... | C |
| `0x7000da08a0` | computes `x1`-`x0` through a magic-multiply and count-leading-zeros sequence, then tail-calls f_7000d... | I |
| `0x7000da08e0` | same signed `x1`-`x0` magic-multiply and clz sequence as its sibling, but tail-calls `f_7000da4070` | I |
| `0x7000da0918` | looks up via `f_70008e0510` then tail-calls `f_7000da0fc4` | I |
| `0x7000da0b80` | builds a two-part "`%s %s`" label from the `+0x5d8` sub-object and re-enters the same handler via t... | C |
| `0x7000da0fc4` | lookup-and-build routine using `f_70008e0510` and `f_700181a81c` | I |
| `0x7000da118c` | posts the "`New Goal Added!`" notification: copies the goal name with strncpy/strcpy then calls f... | C |
| `0x7000da12e0` | posts the "`Goal Complete`" notification, gated on bit 0 of `x3`; same strncpy/strcpy plus `f_700041`... | C |
| `0x7000da1438` | large routine returning via tail `f_70005e69d0` key `0x2c8` | I |
| `0x7000da1440` | formats a challenge reward line: "`+%d%%`" multiplier, or package/token reward, with an "... | C |
| `0x7000da1aa8` | hides the challenge element when the `+0x48` code is 2 and the `+0x40` pointer is set | C |
| `0x7000da1b04` | vtable slot 16 that registers the screen's UI element ids (`0x71`, `0xc3`, ...) through `f_70005e6830`... | I |
| `0x7000da1d20` | dispatches UI/notification event ids (`0x206-0x2a2` range tests) to the goal handlers, including f_... | I |
| `0x7000da2330` | vtable slot 17 releasing the same UI element ids (`0x71`, `0xc3`, ... `0x2c8`) through `f_70005e69d0` | I |
| `0x7000da24dc` | destructor: sets vtable from `+0xb68` and frees pointer at `+0x20` | I |
| `0x7000da2504` | deleting destructor: vtable from `+0xac8`, frees pointer `+0x20` | I |
| `0x7000da2544` | constant getter returning `0x2f` (the class's type/screen id) | I |
| `0x7000da254c` | returns the "`GameNotification`" element name: `x0` += `0x6b1` then tail-calls `f_70018a38a0` | C |
| `0x7000da2558` | setter storing `x0` into the pointer field at owner`+0xcd8` | I |
| `0x7000da2568` | clears the pointer field at owner`+0xcd8` to zero | I |
| `0x7000da2578` | small-interface vtable slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000da259c` | virtual-call thunk: rebases `x0` by (`x9` >> 1), loads the target from `[x0+0x10]` and dispatches throu... | I |
| `0x7000da25c0` | container builder with `0xaf8b` tag calling `f_7000da38b0` and `f_7000da3ae0` | I |
| `0x7000da3040` | copies key string with strcpy into node at `+0x18` | C |
| `0x7000da31c0` | inserts node: `f_7000da38b0` then `f_7000da3040` | I |
| `0x7000da3300` | rebalances container calling `f_7000da3e10`, constant `0xea1` | I |
| `0x7000da38b0` | orders nodes by float key at `+0x220`, calls `f_7000da3040` | I |
| `0x7000da3964` | copies key string with strcpy into node at `+0x18` | C |
| `0x7000da3ae0` | tree insert using strcpy and `f_7000da31c0` | C |
| `0x7000da3e10` | tree rotation/copy when count >= 2, uses strcpy | C |
| `0x7000da4070` | second container builder with `0xaf8b` tag, `f_7000da51c0`/`f_7000da5280` | I |
| `0x7000da4ad0` | inserts node: `f_7000da51c0` then `f_7000da3040` | I |
| `0x7000da4c10` | rebalances container calling `f_7000da55b0`, constant `0xea1` | I |
| `0x7000da51c0` | orders nodes by int key at `+0x21c` | I |
| `0x7000da5280` | tree insert with strcpy and `f_7000da4ad0` | C |
| `0x7000da55b0` | tree rotation/copy when count >= 2, uses strcpy | C |
| `0x7000da5808` | vector assign/insert with operator new, memcpy and memmove | C |
| `0x7000da5950` | nine-line shim that tail-calls `f_7000da5960`, the builder of the `GESTURE_DIRECTION_COLOR` table | C |
| `0x7000da5960` | builds the `GESTURE_DIRECTION_COLOR` stat descriptor: zeroes `+0x148`, writes the name/slot pointers,... | C |
| `0x7000da5ab0` | builds the pitch-feedback value text with "`%.2f`" and picks the variant from the mode in `x2` | C |
| `0x7000da5c38` | allocates and registers the pitch-feedback render widget (`x0` = `0x28`) when the `+0x8` pointer is set | C |
| `0x7000da5eac` | sets the state word at `+0x10` to 2 and clears the 4 bytes at `+0x28` | I |
| `0x7000da5ec0` | resets the state word at `+0x10` to 0 and returns 0 | I |
| `0x7000da5ecc` | returns true when `f_700024c084`() equals 4 | I |
| `0x7000da5eec` | getter returning the word at `+0x24` | I |
| `0x7000da5ef4` | returns 0 when the word at `+0x2c` equals 1, otherwise 1 (inverse state test) | I |
| `0x7000da5f04` | returns 1 only when the word at `+0x24` is zero | I |
| `0x7000da5f14` | returns 1 when the word at `+0x13c` is non-zero | I |
| `0x7000da5f24` | slot-3 input filter: accepts ids up to `0x21` whose bit is set in `0x300000000`, then forwards to f_7... | I |
| `0x7000da5f58` | slot-4 activation: sets the state word at `+0x10` to 1 and starts the widget animation via `f_700089`... | I |
| `0x7000da5fa4` | looks up the "`PitchFeedback`" element through `f_700089de28` and updates it via `f_7000dc88b0` and f... | C |
| `0x7000da623c` | slot-5 handler: when the state at `+0x10` is 2 it writes -1.0f (`0xbf800000`) and state 3, then calls... | I |
| `0x7000da62a0` | slot-6 handler: compares the type word of the `+0x700` sub-object with `0x18`, calls `f_700023103c`, th... | I |
| `0x7000da6344` | checks flag `+0x9d` then dispatches event `0x21d` | I |
| `0x7000da6410` | vtable slot 16 registering UI element `0x21d` on the manager at `+0xee8` with `f_70005e6830` | I |
| `0x7000da6428` | event `0x21d` handler building '`PitchFeedback`' UI | C |
| `0x7000da66d8` | vtable slot 17 unregistering UI element `0x21d` from the manager at `+0xee8` with `f_70005e69d0` | I |
| `0x7000da66ec` | vtable slot 1 is a bare deleting-destructor tail-call to free | C |
| `0x7000da66f0` | constant getter returning 3, the pitch-feedback class/screen id | I |
| `0x7000da66f8` | returns the "`Pitch_Feedback`" element name: `x0` += `0x37c` then tail-calls `f_70018a38a0` | C |
| `0x7000da6704` | setter storing `x0` into the pointer field at owner`+0xf30` | I |
| `0x7000da6714` | clears the pointer field at owner`+0xf30` | I |
| `0x7000da6724` | small-interface vtable slot 1: `f_700088feb8` then tail `f_70008b8530`, the same shape as the other s... | I |
| `0x7000da6748` | virtual-call thunk rebasing `x0` by (`x9` >> 1) and jumping to the pointer loaded from `[x0+0x10]` | I |
| `0x7000da6764` | selects table entry at `+0x60` indexed by `x0` | I |
| `0x7000da6790` | nine-line shim that tail-calls `f_7000da67a0`, the `CALLOUT_PITCH_INFO_ON` table builder | C |
| `0x7000da67a0` | builds the `CALLOUT_`* descriptor table starting at `+0x60` with packed float constants, then tail-... | C |
| `0x7000da6984` | slot-8 builder that fills the pitch-history table entries, including the "`0:CFV]`" label | C |
| `0x7000da6d28` | slot-15 constructor for the pitch-history widget tree: allocates (`x0` = `0x28`) and registers throug... | C |
| `0x7000da7090` | sets the state word at `+0x10` to 2 and returns 0 | I |
| `0x7000da70a0` | clears the state word at `+0x10` and returns 0 | I |
| `0x7000da70ac` | builds a 'Callout' when `f_700166a3c0` passes and `+0x304` != 4 | C |
| `0x7000da7140` | sets the second state word at `+0x18` to 2 and returns 0 | I |
| `0x7000da7150` | clears the second state word at `+0x18`; the body carries 1 unreachable trap site | I |
| `0x7000da7160` | 2850-line generated state machine of the pitch-history screen (switch-dispatched blocks, tail f_7... | I |
| `0x7000da8780` | sets the third state word at `+0x1c` to 2 and returns 0 | I |
| `0x7000da8790` | clears the third state word at `+0x1c` and returns 0 | I |
| `0x7000da879c` | builds pitch parameters from `+0x710`/`+0x920` then `f_7000db7210` | I |
| `0x7000da8880` | getter returning the word at `+0x24` of the pitch-history object | I |
| `0x7000da8888` | slot-9 reset zeroing the 8 bytes at `+0x18` and the 16-bit field at `+0x20` | I |
| `0x7000da8894` | empty function, 5 lines: prologue and return only (vtable slot 10 no-op) | I |
| `0x7000da8898` | slot-3 input filter: rejects ids above `0x24` without a bit in `0x1fe0000000`, else runs the history... | I |
| `0x7000da8a00` | branch calling `f_7000d1ed3c` and `f_700028f760` on `+0x728` object | I |
| `0x7000da8b1c` | slot-4 activation: clears `+0x18`, sets `+0x10` to 1, starts the animation and calls `f_700148f2dc` | I |
| `0x7000da8b80` | slot-5 stop handler: plays "`ACT_CALLOUT_OFF`"/"`ACT_HISTORY_OFF`" and resets the flash fields th... | C |
| `0x7000da8cac` | toggles the callout: chooses "`ACT_CALLOUT_ON`" or "`ACT_CALLOUT_OFF`" from the flag in `x1` and th... | C |
| `0x7000da8df0` | toggles the pitch-history display, playing "`ACT_HISTORY_ON`"/"`ACT_HISTORY_OFF`" and resetting f... | C |
| `0x7000da8ef0` | slot-6 per-frame update of the callout/history panel, gated by the `+0x22` enable byte; drives f_70... | C |
| `0x7000da9158` | builds the "`Callout`" text element and lays it out, guarded by the `+0x152` enable byte | C |
| `0x7000da9320` | formats the "`PH%d`" history label with sprintf and places it on the pitch-history panel | C |
| `0x7000da9600` | second "`PH%d`" label builder: sprintf, then sets the text through `f_7000dc865c`/`f_7000dc870c`/f_70... | C |
| `0x7000da9854` | picks one of the two "`Callout`" sub-elements by the state at `+0x10` (`x8`-1 <= 1) and updates its v... | C |
| `0x7000da99d8` | slot-16 registration of UI elements `0x224` and `0x230` on the manager at `+0xf58` | I |
| `0x7000da9a34` | routes events `0x224`/`0x230`/`0x29d` using `f_700148ecf0` | I |
| `0x7000da9b14` | slot-17 unregistration of UI elements `0x224`, `0x230` and `0x29d` from the manager at `+0xf58` | I |
| `0x7000da9b60` | destructor: sets vtable from `+0x158` and frees pointer at `+0x40` | I |
| `0x7000da9b88` | deleting destructor: vtable from `+0xaf8`, frees pointer `+0x40` | I |
| `0x7000da9bc8` | constant getter returning 4, the pitch-history class/screen id | I |
| `0x7000da9bd0` | returns the "`Pitch_History`" element name: `x0` += `0xee4` then tail-calls `f_70018a38a0` | C |
| `0x7000da9bdc` | setter storing `x0` into the pointer field at owner`+0x58` | I |
| `0x7000da9bec` | clears the pointer field at owner`+0x58` | I |
| `0x7000da9bfc` | small-interface vtable slot 1: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000da9c20` | virtual-call thunk rebasing `x0` by (`x9` >> 1) then jumping to `[x0+0x10]` through `rt_dispatch` | I |
| `0x7000da9c3c` | C++ `std::vector` bounds throw helper: reports the "`vector`" length_error through `f_700000e650`, th... | C |
| `0x7000da9c50` | vector-like copy using operator new, strcpy, then `f_7000da9db4` | C |
| `0x7000da9db4` | second `std::vector` length_error throw shim, same "`vector`" message, tail-calling `f_7000da9dc8` | C |
| `0x7000da9dc8` | virtual method allocating `0x28` bytes, calls `f_70008b84b0` | I |
| `0x7000da9f44` | stores field `+0x18` then calls Tick_Flash | C |
| `0x7000da9f64` | sets the state word at `+0x10` to 2 on the pitch-meter object and returns 0 | I |
| `0x7000da9f74` | clears the pitch-meter state word at `+0x10` and returns 0 | I |
| `0x7000da9f80` | parses atoi into `+0x10` when value <= 3 | C |
| `0x7000da9fbc` | returns pointer at `+0xc0`, then dispatches event `0x21d` | I |
| `0x7000da9ff0` | empty override stub, 5 lines: no operations at all (pitch-meter vtable slot 3) | I |
| `0x7000da9ff4` | slot-4 activation for the pitch meter: sets `+0x10` to 1 and calls `f_7000898620` then `f_700089c720` | C |
| `0x7000daa040` | slot-5 hide handler: sets `+0x10` to 3 and plays "`HidePitchMeter`" through `f_700089d4e0` | C |
| `0x7000daa068` | five-line shim tail-calling `f_7000daa06c`, the perfect-glow updater of the pitch meter | C |
| `0x7000daa06c` | pitch-meter glow update for the perfect case: drives the tick and perfect groups via `f_7000dbc2fc`... | C |
| `0x7000daa354` | updates the meter's `Tick_Flash`/`Tick_Pulse` elements, scaling the float at `+0x18` with -0.5f | C |
| `0x7000daa470` | vtable slot 16 registering UI element `0x21d` on the manager at `+0xf98` | I |
| `0x7000daa488` | event `0x21d` handler comparing ids at `+0x8` and `+0x10` | I |
| `0x7000daa4c8` | vtable slot 17 unregistering UI element `0x21d` from the manager at `+0xf98` | I |
| `0x7000daa4dc` | vtable slot 1 is a bare deleting-destructor tail-call to free for the pitch meter | C |
| `0x7000daa4e0` | constant getter returning 5, the pitch meter's class/screen id | I |
| `0x7000daa4e8` | returns the "`PitchMeter`" element name: `x0` += `0xc1` then tail-calls `f_70018a38a0` | C |
| `0x7000daa4f4` | setter storing `x0` into the pointer field at owner`+0xc0` | I |
| `0x7000daa504` | clears the pointer field at owner`+0xc0` | I |
| `0x7000daa514` | small-interface vtable slot 1: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000daa538` | virtual-call thunk that rebases `x0` and dispatches through `rt_dispatch`; the body also holds 3 trap... | I |
| `0x7000daa560` | nine-line shim tail-calling `f_7000daa570`, the `PITCH_TYPE_SHORT_STR` table builder | C |
| `0x7000daa570` | builds the `PITCH_TYPE_STR` / `PITCH_TYPE_SHORT_STR` / speed-range descriptor table and tail-call... | C |
| `0x7000daa90c` | slot-8 table build and refresh for the guess-pitch screen: entries `NONE`, `Normal`,... | C |
| `0x7000dab244` | maps pitch-type flag `0x2bab` to the nickname pairs ("`Dipsy-Doo`"/"`DIPSY`", "`Bee-Ball`") and ret... | C |
| `0x7000dab3f4` | copies up to `0xff` chars, terminates, then strcat | C |
| `0x7000dab428` | queries virtual [vtable`+0xd8`] on `+0x728` object then `f_700028f760` | I |
| `0x7000dab488` | branches on `x1` <= 4 then reads table at `+0x6f0` | I |
| `0x7000dab4e4` | slot-15 constructor of the pitch-select screen's widget tree: 1085 lines of allocation and regist... | C |
| `0x7000dac5c0` | builds the "`%d-%d MPH`" pitch-speed range text and positions it with `f_7000dae4e8` | C |
| `0x7000dac8d4` | sets state `+0x10`=2 and dispatches [vtable`+0xf8`] on `+0xb70` object | I |
| `0x7000dac944` | clears the pitch-select state word at `+0x10` and returns 0 | I |
| `0x7000dac950` | shows two widgets via `f_7000db2b80` and `f_7000db6368` | C |
| `0x7000dac96c` | hides two widgets via `f_7000db2bac` and `f_7000db6394` | C |
| `0x7000dac988` | returns 0, an empty stub | I |
| `0x7000dac990` | copies field `+0x20` to `+0x1c` | I |
| `0x7000dac9a0` | atoi-bounded setter calling `f_7000238ef4` and `f_70002317b8` | C |
| `0x7000daca1c` | atoi setter that also calls `f_70005e6b40` | C |
| `0x7000dacb28` | getter returning the word at `+0x1c` | I |
| `0x7000dacb30` | getter returning the word at `+0x20` | I |
| `0x7000dacb38` | checks byte `+0x39` and `f_70000a7fa0` then compares 2 | I |
| `0x7000dacb88` | compares ids around table at `+0x998` and returns index | I |
| `0x7000dacc40` | virtual [vtable`+0xd8`] check then `f_7000d1ed3c` and `f_700028f760` | I |
| `0x7000dacca0` | looks up id from `+0x788` in map at `+0xda0` | I |
| `0x7000dacdc4` | selects object by `+0xcc` < 5, reads bytes `+0x38`/`+0x39` | I |
| `0x7000dacde4` | getter returning the byte at `+0x38` | I |
| `0x7000dacdec` | getter returning the byte at `+0x39` | I |
| `0x7000dacdf4` | returns inverted `f_7000d1edc0`() on `+0x728` object | I |
| `0x7000dace1c` | returns `f_700027c760`() after `f_70002803f0`() as bool | I |
| `0x7000dace38` | if `f_7000d1ee18` false returns inverted `f_70000b770c` | I |
| `0x7000dace8c` | queries virtual [vtable`+0x68`] then table at `+0x680` key 6 | I |
| `0x7000dacee0` | atoi argument then `f_7000d20a10`, returns bool | C |
| `0x7000dacf20` | dispatches [vtable`+0x110`], reads `+0x660`, calls `f_70000c1230` | I |
| `0x7000dacfac` | same dispatch [vtable`+0x110`] with argument 2, `f_70000c1230` | I |
| `0x7000dad018` | virtual-call thunk through the `+0x728` object's vtable slot `+0x120`; returns the callback's low bit | I |
| `0x7000dad044` | tests bit 0xa of field `+0xc` via `f_70001b0bb4` | I |
| `0x7000dad0cc` | guards on `+0x24` then chains `f_70002e8160` and `f_700028f760` | I |
| `0x7000dad184` | combines `f_70002e8160`, `f_70002eaca0`, `f_70002e6b74` into bool | I |
| `0x7000dad230` | returns inverted `f_7000d1edc0` result on `+0x728` object | I |
| `0x7000dad280` | returns getter `0x13` == 6 when field `+0x58` is zero | I |
| `0x7000dad2c0` | if `f_7000d1ee18` false returns inverted `f_70000a8190` | I |
| `0x7000dad2fc` | returns `f_70002eaca0`() only when `f_70002e2348`() non-null | I |
| `0x7000dad31c` | chains checks `f_70002803f0`, `f_7000280404` and `f_7000289480` | I |
| `0x7000dad388` | queries [vtable`+0x50`] then `f_7001340470` and `f_7000d1e7b8` | I |
| `0x7000dad454` | returns inverted `f_70000a8190`() | I |
| `0x7000dad470` | calls `f_70000c1230` with 2 and tests result > 0 | I |
| `0x7000dad4b0` | returns 0, an empty stub | I |
| `0x7000dad4b8` | getter returning the word at `+0x574` | I |
| `0x7000dad4c0` | getter returning the word at `+0x578` | I |
| `0x7000dad4c8` | queries table at `+0x680` for key 3 | I |
| `0x7000dad4f0` | if `f_7000d1edc0` false, chains `f_70002803f0` and `f_700028f760` | I |
| `0x7000dad568` | tests table lookup key `0xac` equals 1 | I |
| `0x7000dad598` | if `f_70000a82d0` false, dispatches [vtable`+0x100`] on `+0xb70` | I |
| `0x7000dad5f0` | parses atoi into `+0x28` when value <= 3 | C |
| `0x7000dad62c` | returns field `+0x28` when 1..3, else 0 | I |
| `0x7000dad640` | parses atoi into `+0x2c` when value <= 3 | C |
| `0x7000dad67c` | clamps field `+0x2c` to 1..3 else returns 0 | I |
| `0x7000dad690` | atoi stored at `+0x30` when value 3 or less | C |
| `0x7000dad6cc` | clamps field `+0x30` to 1..3 else returns 0 | I |
| `0x7000dad6e0` | copies pointer at obj`+0x4b0` into out param | I |
| `0x7000dad714` | slot-9 reset that zeroes `+0x40` and `+0x3a`, then plays "`ACT_FLASH_RESET`" on the `+0x8` element | C |
| `0x7000dad738` | resets the flash fields (`+0x44`, `+0x41`, and `+0x3d`/`+0x3a` when bit 0 of `x1` is set), then plays "... | C |
| `0x7000dad768` | empty function, 5 lines: no operations, slot 10 no-op of the pitch-select class | I |
| `0x7000dad76c` | slot-3 input filter of the pitch-select screen: gates on `f_7000db7210`/`f_70000a7fa0` and handles id... | I |
| `0x7000dad870` | slot-4 activation of the flash sequence, gated on the "`ACT_FLASH_RESET`" action via `f_70000aa6c0`... | C |
| `0x7000dadad0` | slot-5 handler: sets state 3, clears `+0x41`, plays "`ACT_FLASH_RESET`" then restarts via `f_7000d9840c` | C |
| `0x7000dadb44` | shows the element held at owner`+0x4b0` by playing "`Show`" on it (`x1` += `0xdd`) | C |
| `0x7000dadb6c` | hides the element held at owner`+0x4b0` by playing "`Hide`" on it (`x1` += `0x8cf`) | C |
| `0x7000dadb94` | slot-6 update: copies `+0x574` into `+0x578` and, for codes `0x11-0x13` in the `+0x5b0` field, runs the a... | C |
| `0x7000dadc98` | drives the ambush flash sequence: builds the "`ACT_FLASH_%d`" action name and plays `Ambush_L`/... | C |
| `0x7000dae390` | ORs `0x40000` into flags word, clears field `-0x1e` | I |
| `0x7000dae4e8` | lays out an element under `MainGroup` with `MainLayout` and `SafeArea` insets, writing the result... | C |
| `0x7000daea44` | stores bool at element `+0x3a` and index at `+0x39` | I |
| `0x7000daea5c` | stores `x1` into the byte at `+0x39` and, when the `+0x10` state is set, applies "`ACT_UPDATE`" to the... | C |
| `0x7000daea80` | vtable slot 16 registering UI elements `0x61` and `0x213` on the manager at `+0x148` | I |
| `0x7000daeb04` | handles pitch-select action ids `0x21a`/`0x21b`/`0x2bd`, starting "`PS_START`" and copying a name with... | C |
| `0x7000daeee8` | vtable slot 17 unregistering UI elements `0x61`, `0x213` and `0x2bd` from the manager at `+0x148` | I |
| `0x7000daef54` | vtable slot 1 is a bare deleting-destructor tail-call to free for the pitch-select class | C |
| `0x7000daef58` | constant getter returning 6, the pitch-select class/screen id | I |
| `0x7000daef60` | returns the "`Pitch_Select`" element name: `x0` += `0x11f` then tail-calls `f_70018a38a0` | C |
| `0x7000daef6c` | setter storing `x0` into the pointer field at owner`+0x4b0` | I |
| `0x7000daef7c` | clears the pointer field at owner`+0x4b0` | I |
| `0x7000daef8c` | small-interface vtable slot 1: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000daefb0` | virtual-call thunk rebasing `x0` by (`x9` >> 1) and jumping through `rt_dispatch`; 1 trap site in the body | I |
| `0x7000daefd0` | nine-line shim tail-calling `f_7000daefe0`, the `RUNNER_RATING_TAB` table builder | C |
| `0x7000daefe0` | builds the target-base / pip / steal / runner-rating descriptor table, then tail-calls `f_7000df0950` | C |
| `0x7000daf1a0` | slot-8 build of the baserunner-advance controls: `ADV RUNNERS`, ADV/`RTN RUNNER`, `ADV ALL`,... | C |
| `0x7000daf8c0` | tests byte `+0x34` then tail-calls one of two handlers | I |
| `0x7000daf908` | dispatches event 0xc through object at `+0x998` | I |
| `0x7000daf964` | dispatches event 0xd through object at `+0x998` | I |
| `0x7000daf9c0` | runner helper clearing `+0x24` fields after argument check | I |
| `0x7000dafae0` | slot-15 constructor of the runner-advance widget tree: 615 lines of allocation and registration v... | C |
| `0x7000db0464` | updates the cutoff indicator: clears `+0x20`, stores `+0x3c` and plays "`ACT_CUTOFF_ON`"/"... | C |
| `0x7000db0504` | sets the state word at `+0x10` to 2 on the runner object and returns 0 | I |
| `0x7000db0514` | clears the state word at `+0x10` on the runner object | I |
| `0x7000db0520` | sets the word at `+0x24` to 2 and returns 0 | I |
| `0x7000db0530` | clears the word at `+0x24` and returns 0 | I |
| `0x7000db053c` | guard chain over `+0x728` object returning boolean | I |
| `0x7000db07d8` | reads `+0xb4` of `+0x128` object, compares with 14 | I |
| `0x7000db08ec` | getter returning the word at `+0x30` | I |
| `0x7000db08f4` | indexes table at `+0x32a0` by field `+0x30`, tail-calls | I |
| `0x7000db0934` | returns 100 when field `+0x8` equals 2 | I |
| `0x7000db0994` | passes field `+0x128` to predicate `f_70000b45a0` | I |
| `0x7000db09b4` | compares virtual `+0x110` result with a threshold | I |
| `0x7000db0a58` | returns whether sign bit of `+0x4` is clear | I |
| `0x7000db0af0` | constant getter returning 1 | I |
| `0x7000db0af8` | stores object at `+0x58`, reads `+0x6a8` table | I |
| `0x7000db0b70` | getter returning the word at `+0x58` | I |
| `0x7000db0b78` | getter returning the word at `+0x5c` | I |
| `0x7000db0b80` | empty stub returning 0 | H |
| `0x7000db0b88` | returns 2 if byte `+0x20` set, else parses atoi | I |
| `0x7000db0bfc` | large option handler parsing atoi then storing state at +0 | I |
| `0x7000db0f58` | parses the "`FIELDER_BASE_SELECT`" action: atoi on the argument, then resets HL/suggest and arms... | C |
| `0x7000db132c` | calls the Show pair on both subobjects | C |
| `0x7000db1348` | calls the Hide pair on both subobjects | C |
| `0x7000db1364` | forwards to `f_70000b4720` then returns 0 | I |
| `0x7000db1380` | empty stub returning 0 | H |
| `0x7000db1388` | forwards to `f_7001386044` then returns 0 | I |
| `0x7000db13a0` | forwards to `f_7001386058` then returns 0 | I |
| `0x7000db13b8` | getter returning the word at `+0x18` | I |
| `0x7000db13c0` | getter returning the word at `+0x1c` | I |
| `0x7000db13c8` | copies pointer at obj`+0x7c8` into out param | I |
| `0x7000db13fc` | slot-9 handler running `f_7000d88de4` and `f_7000d88ea4` with `x0` = 2 against the `+0x4b0` object | I |
| `0x7000db14c0` | empty function, 5 lines: no operations, slot 10 no-op of the runner-advance class | I |
| `0x7000db14c4` | slot-3 input filter for the runner screen: gates on `f_7000db7210` and handles ids around `0x22` | I |
| `0x7000db15ec` | slot-4 activation: checks the `+0x8` object via `f_70000aaae0` and refreshes the runner display throu... | I |
| `0x7000db1750` | builds runner arrow widget, stores byte at `+0x20` | I |
| `0x7000db1980` | slot-5 handler: sets state 3 at `+0x10` and plays "`ACT_EXIT`" on the element at `+0x8` | C |
| `0x7000db19a8` | slot-6 update: mirrors `+0x18` into `+0x1c` and, for codes `0x11-0x13`, redraws the runner arrows and t... | C |
| `0x7000db1a90` | 789-line builder that places the `"Runner%d_Arrow"` markers using `Measure_Dim`/`Measure_Mound` and... | C |
| `0x7000db25cc` | drives the "`SUGGEST_RESET`" suggested-runner overlay, refreshing the icons and their positions | C |
| `0x7000db2b80` | shows the runner element at owner`+0x7c8` by playing "`Show`" and clearing its `+0x20` byte | C |
| `0x7000db2bac` | hides the runner element at owner`+0x7c8` by playing "`Hide`" and setting its `+0x20` byte to 1 | C |
| `0x7000db2bdc` | state switch on `+0x728` object then virtual dispatch | I |
| `0x7000db2d14` | composes the "`Feedback_%s`"/"`FB_%s_%s`" element names with strncpy and strlen, then plays them | C |
| `0x7000db2ed8` | toggles the slide indicator between "`ACT_SLIDE_ON`"/"`ACT_SLIDE_OFF`", mirroring the `+0x10` word... | C |
| `0x7000db2f38` | vtable slot 16 registering UI elements `0x47` and `0x4c` (and more) on the manager at `+0x250` | I |
| `0x7000db3060` | dispatches runner-advance visual actions: cutoff on/off, tag-up, advance loop and return-all, key... | C |
| `0x7000db3514` | vtable slot 17 unregistering UI elements `0x47`, `0x4c` and `0x296` from the manager at `+0x250` | I |
| `0x7000db3600` | vtable slot 1 is a bare deleting-destructor tail-call to free for the runner-advance class | C |
| `0x7000db3604` | constant getter returning 2, the runner-advance class/screen id | I |
| `0x7000db360c` | returns the "`Lead_Runner`" element name: `x0` += `0x81a` then tail-calls `f_70018a38a0` | C |
| `0x7000db3618` | setter storing `x0` into the pointer field at owner`+0x7c8` | I |
| `0x7000db3628` | clears the pointer field at owner`+0x7c8` | I |
| `0x7000db3638` | small-interface vtable slot 1: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000db365c` | virtual-call thunk rebasing `x0` by (`x9` >> 1) and jumping through `rt_dispatch` | I |
| `0x7000db3678` | slot 1 of the seven-slot helper vtable: bare deleting-destructor tail-call to free | C |
| `0x7000db367c` | allocates `0x10`-byte object holding `+0x4b0` pointer and qword | C |
| `0x7000db36b0` | slot-3 of the helper vtable: writes owner`+0x4b0` and the owner's `+0x8` pointer into the 16-byte res... | I |
| `0x7000db36c8` | empty function, 5 lines: no operations, slot 4 no-op of the helper vtable | I |
| `0x7000db36cc` | slot 5 of the helper vtable: bare deleting-destructor tail-call to free | C |
| `0x7000db36d0` | empty function, 5 lines: no operations, slot 6 no-op of the helper vtable | I |
| `0x7000db36d4` | empty function, 5 lines: no operations, slot 0 of the helper vtable | I |
| `0x7000db36d8` | slot 1 of a second helper vtable: bare deleting-destructor tail-call to free | C |
| `0x7000db36dc` | allocates `0x10`-byte object holding `+0x4f8` pointer and qword | C |
| `0x7000db3710` | slot-3 of the second helper vtable: writes owner`+0x4f8` and the owner's `+0x8` pointer into the 16-b... | I |
| `0x7000db3728` | empty function, 5 lines: no operations, slot 4 no-op of the second helper vtable | I |
| `0x7000db372c` | slot 5 of the second helper vtable: bare deleting-destructor tail-call to free | C |
| `0x7000db3730` | unreachable trap stub: 8 lines with 3 `rt_udf` sites and no operations (slot 6) | I |
| `0x7000db3740` | resolves a pitch nickname by testing game flag `0x2bab`, choosing between the "`Dipsy-Doo`"/"... | C |
| `0x7000db38f0` | nine-line shim tail-calling `f_7000db3900`, the `ANALYSIS_BATTER_TEAM_ID` table builder | C |
| `0x7000db3900` | builds the swing-analysis stat table (`ANALYSIS_BATTER`, `LAST_PITCH_TYPE`/`SPEED`,... | C |
| `0x7000db3bbc` | slot-8 table build for the swing-analysis screen; fills the entries and calls `f_7000db3740` for th... | C |
| `0x7000db3ff0` | slot-15 constructor of the swing-analysis widget tree: allocates (`x0` = `0x28`) and registers via f_... | C |
| `0x7000db45a0` | 1331-line builder of the plate-coverage display: `Window_%d`, `PCI_%d`, `PCI_Inner_%d`,... | C |
| `0x7000db58b0` | sets state `+0x10` to 2, tests `+0x32a`, resets | I |
| `0x7000db5904` | clears the swing-analysis state word at `+0x10` and returns 0 | I |
| `0x7000db5910` | returns bit 0 of the byte at `+0x28`, sign-extended into a 32-bit mask | I |
| `0x7000db591c` | atoi stored at `+0x24` when value 3 or less | C |
| `0x7000db5958` | clamps field `+0x24` to 1..3 else returns 0 | I |
| `0x7000db596c` | shows or hides the swing-timing feedback: clears `+0x38`, tests the `+0x45` byte and bit 21, plays "... | C |
| `0x7000db5a2c` | tests `+0x128` predicate and returns byte `+0x38` | I |
| `0x7000db5a7c` | getter returning the byte at `+0x38` | I |
| `0x7000db5a84` | negates `f_700149053c` result on object `+0x1d0` | I |
| `0x7000db5aac` | checks flag bits 5 and 6 of a runner object | I |
| `0x7000db5b3c` | getter returning the word at `+0x2c` | I |
| `0x7000db5b44` | constant getter returning 1 (a plain boolean yes) | I |
| `0x7000db5b4c` | returns whether helper float reaches 1.0f | I |
| `0x7000db5b6c` | getter returning the byte at `+0x45` | I |
| `0x7000db5b74` | calls the Hide pair on both subobjects | C |
| `0x7000db5b90` | calls the Show pair on both subobjects | C |
| `0x7000db5bac` | copies pointer at obj`+0xad8` into out param | I |
| `0x7000db5be0` | empty function, 5 lines: no operations, vtable slot 9 no-op of the swing-analysis class | I |
| `0x7000db5be4` | empty function, 5 lines: no operations, vtable slot 10 no-op of the swing-analysis class | I |
| `0x7000db5be8` | slot-3 input filter of the swing-analysis screen: zeroes a stack slot, gates on `f_7000db7210` and... | I |
| `0x7000db5d60` | invokes vtable `+0xe8` then `f_70005e6830` with 3 | I |
| `0x7000db5f00` | dispatches into the object at owner`+0xb70` through its vtable slots `+0x78` and `+0x98`, then `f_70001e`... | I |
| `0x7000db5f9c` | slot-4 activation of the swing-analysis panel: resolves the `+0x8` object, calls `f_7000db5f00` and c... | I |
| `0x7000db622c` | slot-5 exit handler: stores state 3 at `+0x10` and plays "`ACT_EXIT`" through `f_700089d4e0` | C |
| `0x7000db6254` | slot-6 update that, when the state at `+0x10` is 2, walks the `+0x688` object and tail-calls `f_700149`... | I |
| `0x7000db6368` | shows the swing-analysis element at owner`+0xad8` by playing "`Show`" and clearing its `+0x28` byte | C |
| `0x7000db6394` | hides the swing-analysis element at owner`+0xad8` by playing "`Hide`" and setting its `+0x28` byte to 1 | C |
| `0x7000db63c4` | registers UI element ids `0x59` and `0x6e` via `f_70005e6830` with `x3`=3; vtable slot 16 of the `ACT_EXIT`... | I |
| `0x7000db6448` | routes event ids `0xa4`/`0xa5`/`0x11a` to Perfect handling | C |
| `0x7000db66f0` | unregisters element ids `0x59`, `0x6e` and `0x13f` with a zero argument through `f_70005e69d0` | I |
| `0x7000db675c` | free thunk: tails the free import on the pointer in `x0`; 4-byte vtable slot 1 of the `ACT_EXIT` help... | C |
| `0x7000db6760` | returns the constant 7; 8-byte vtable slot 2 accessor | I |
| `0x7000db6768` | returns the address of the "`Swing_Analysis`" name buffer at `+0xd81` | C |
| `0x7000db6774` | setter storing the `x0` argument into the 64-bit field at `+0xad8` | I |
| `0x7000db6784` | clears the 64-bit field at `+0xad8` to zero | I |
| `0x7000db6794` | initialiser pair: calls `f_700088feb8` then tails `f_70008b8530`; vtable `0x70021d3660` slot 1 | I |
| `0x7000db67b8` | iterator dispatch thunk: adds the offset at `+0x10` to `+0x20`>>1 and jumps through the loaded slot v... | I |
| `0x7000db67e0` | tail-calls `f_7000db67f0`, the prompt builder whose role is using `"NUM_SELECTIONS"` | C |
| `0x7000db67f0` | builds a UI struct from "`TITLE`"/"`SUBTITLE`"/"`BODY_STR`"/"`SELECTION_STR`" then tails `f_7000df`... | C |
| `0x7000db68b8` | clears `+0x410`/`+0x19`/`+0x10` then rebuilds the "`^b0^ CONTINUE`" prompt through `f_7000df0e34` and fri... | C |
| `0x7000db6afc` | copies pointer at `+0xbc8` into out and clears `+0x30` | I |
| `0x7000db6b2c` | vtable slot 2: resolves element `0x10` of the container at `+0x8` and rebuilds it with the list helpers | I |
| `0x7000db6d10` | sets the byte flag at `+0x30` to 1 and returns 0 | I |
| `0x7000db6d20` | clears the byte flag at `+0x30` and returns 0 | I |
| `0x7000db6d2c` | reads 16-bit value via `f_70008bb110` into `+0x2c` | I |
| `0x7000db6d6c` | reads 16-bit value and stores it at `+0x28`/`+0x2c` | I |
| `0x7000db6dac` | getter returning the byte at `+0x10` | I |
| `0x7000db6db4` | copies a name string then finds the matching widget | C |
| `0x7000db6e54` | tests the pointer at `+0x8` and the byte at `+0x30`, returns a bool, and takes the "`Exit`" call path... | C |
| `0x7000db6e9c` | clears the byte at `+0x10` and stores `x8` into the 64-bit field at `+0x28` | I |
| `0x7000db6eac` | allocates and copies a `0x100`-byte buffer, frees old | C |
| `0x7000db7018` | destructor resetting vtable pointer, clearing `+0x10`, calling `f_7000dc8610` | I |
| `0x7000db7074` | deleting destructor calling `f_7000dc8610` then freeing | C |
| `0x7000db70d8` | empty function, 4 bytes: no operations, vtable `0x70021d3688` slot 3 stub | I |
| `0x7000db70dc` | empty function, 4 bytes: no operations, vtable `0x70021d3688` slot 4 stub | I |
| `0x7000db70e0` | empty function, 4 bytes: no operations, vtable `0x70021d3688` slot 5 stub | I |
| `0x7000db70e4` | thunk dispatching the virtual at vtable `+0x28` (slot 5) of the object in `x0` | I |
| `0x7000db70f0` | empty function, 4 bytes: no operations, vtable `0x70021d3688` slot 7 stub | I |
| `0x7000db70f4` | empty function, 4 bytes: no operations, vtable `0x70021d3688` slot 8 stub | I |
| `0x7000db70f8` | empty function, 4 bytes: no operations, vtable `0x70021d3688` slot 9 stub | I |
| `0x7000db70fc` | empty function, 4 bytes: no operations, vtable `0x70021d3688` slot 10 stub | I |
| `0x7000db7100` | empty function, 4 bytes: no operations, vtable `0x70021d3688` slot 11 stub | I |
| `0x7000db7104` | thunk dispatching the virtual at vtable `+0x68` (slot 13) of the object in `x0` | I |
| `0x7000db7110` | empty function, 4 bytes: no operations, vtable `0x70021d3688` slot 13 stub | I |
| `0x7000db7114` | initialiser pair for vtable `0x70021d3708` slot 1: calls `f_700088feb8` then tails `f_70008b8530` | I |
| `0x7000db7138` | iterator thunk for vtable `0x70021d3708` slot 2: scales the `+0x20` offset, then jumps through the lo... | I |
| `0x7000db7154` | constructor installing vtable at `+0x0` and back-pointer `+0xbd0` | I |
| `0x7000db7174` | destructor reinstalling base vtable and clearing back-pointer `+0xbd0` | I |
| `0x7000db7194` | deleting destructor calling `f_7000db7174` then freeing | C |
| `0x7000db71b8` | zeroes the two int fields at `+0xbdc` and `+0xbe0`, then dispatches the virtual at vtable `+0x58` of th... | I |
| `0x7000db71dc` | thunk dispatching the virtual at vtable `+0x60` (vtable `0x70021d3730` slot 3); one caller | I |
| `0x7000db71e8` | empty function, 4 bytes: no operations, vtable `0x70021d3730` slot 4 stub | I |
| `0x7000db71ec` | empty function, 4 bytes: no operations, vtable `0x70021d3730` slot 5 stub | I |
| `0x7000db71f0` | empty function, 4 bytes: no operations, vtable `0x70021d3730` slot 6 stub | I |
| `0x7000db71f4` | empty function, 4 bytes: no operations, vtable `0x70021d3730` slot 7 stub | I |
| `0x7000db71f8` | empty function, 4 bytes: no operations, vtable `0x70021d3730` slot 8 stub | I |
| `0x7000db71fc` | empty function, 4 bytes: no operations, vtable `0x70021d3730` slot 9 stub | I |
| `0x7000db7200` | returns 0; vtable `0x70021d3730` slot 10 accessor | I |
| `0x7000db7208` | empty function, 4 bytes: no operations, vtable `0x70021d3730` slot 11 stub | I |
| `0x7000db720c` | empty function, 4 bytes: no operations, vtable `0x70021d3730` slot 12 stub | I |
| `0x7000db7210` | copies pointer at obj`+0xbf0` into out param | I |
| `0x7000db723c` | constructor clearing fields and storing self at `+0xbf0` | I |
| `0x7000db7268` | destructor reinstalling base vtable, clearing `+0xbf0` | I |
| `0x7000db7288` | deleting destructor calling `f_7000db7268` then freeing | C |
| `0x7000db72ac` | clears byte `+0x8` of child at `+0x70` | I |
| `0x7000db7360` | runs three update passes then notifies listener at `+0x5f8` | I |
| `0x7000db73a4` | largest update pass over the `+0x70` object graph | I |
| `0x7000db81fc` | second update pass walking `+0x70` lists | I |
| `0x7000db8624` | third update pass looping over `+0x128` entries | I |
| `0x7000db8aa4` | invokes virtual `+0x20` then stores flag at `+0x8` | I |
| `0x7000db8ae4` | calls `f_70014aac1c` with float constant 0.01 | I |
| `0x7000db8b78` | invokes virtual `+0x20` then stores flag at `+0x8` | I |
| `0x7000db8bb8` | calls `f_70014aac1c` with float constant 0.01 | I |
| `0x7000db8c4c` | clears byte `+0x8` of object at `+0x428` | I |
| `0x7000db8c64` | gated update touching the `+0x5e8` and `+0x728` objects | I |
| `0x7000db8dbc` | sets float pairs at `+0x560` to 1.0f | I |
| `0x7000db8e08` | gathers values then writes float `+0x560` | I |
| `0x7000db8fa8` | timeline check then drives drawing object `+0xd58` | I |
| `0x7000db91cc` | builds packed colour word ending `0xff000000` | I |
| `0x7000db96bc` | conditional update of the draw object at `+0xd58` | I |
| `0x7000db98f4` | updates widget float `+0x560` when state differs | I |
| `0x7000db9af8` | checks game state then routes to `f_7000db9ca8` | I |
| `0x7000db9ca8` | queries flag `0x16` through `f_70018688e4` on byte `+0x680` | I |
| `0x7000db9df4` | guarded call to `f_7000db9af8` then `f_700148ed8c` | I |
| `0x7000db9e38` | walks the collection at `+0xa08` with `f_7000d55688`/`f_7000d55b60` and refreshes each entry (368 bytes) | I |
| `0x7000db9fa8` | if helper nonzero, runs the UI setup call chain | I |
| `0x7000dba0e8` | queries mode `0x13` equals 3 then reads state | I |
| `0x7000dba2f4` | updates dialog when the `+0x128` predicate holds | I |
| `0x7000dba53c` | negates predicate `f_7000d1ee18` on object `+0x728` | I |
| `0x7000dba564` | lays out panel using `f_70002e2348` and `f_700149c950` | I |
| `0x7000dba970` | state-gated cleanup resetting the object at `+0x0` | I |
| `0x7000dbaa38` | posts UI command 4 to object `+0xd58` | I |
| `0x7000dbaa74` | posts command `0x14` and zeroes field `+0x14` | I |
| `0x7000dbaab4` | clears negative `+0x14` float and posts command `0x14` | I |
| `0x7000dbab5c` | sets command 0xa with float 0.0 on `+0xd58` | I |
| `0x7000dbac6c` | sine-driven animation pass using sinf and `f_700148ed58` | C |
| `0x7000dbb464` | posts command `0x11` to object `+0xd58` | I |
| `0x7000dbb49c` | reads float at `+0x3268` and tail-calls `f_700148fcf0` | I |
| `0x7000dbb5f0` | posts command `0x12` with the flag argument | I |
| `0x7000dbb628` | copies 12 bytes at `+0x1908` into call arguments | I |
| `0x7000dbb674` | tests game flag `0x9b` through `f_70018688e4` | I |
| `0x7000dbb6a8` | negates predicate `f_7000d1edc0` on object `+0x728` | I |
| `0x7000dbb6d0` | checks two `+0x128` predicates then tail-calls `f_70000a7360` | I |
| `0x7000dbb728` | returns negated UI-active flag from `f_70000b4650` | I |
| `0x7000dbb784` | enables four flags on `+0x128` object when inactive | I |
| `0x7000dbb7d8` | combines two predicates and compares result with 0 | I |
| `0x7000dbb838` | registers element ids `0x47`/`0x43` with group 3 | I |
| `0x7000dbb998` | layout pass computing 4.0f scale, calls `f_7000d9b318` | I |
| `0x7000dbc008` | unregisters ids `0x47`/`0x43`/`0x293` with zero argument | I |
| `0x7000dbc130` | builds packed colour `0x80ff6002` for element type `0x1f` | I |
| `0x7000dbc190` | empty function, 4 bytes: no operations, vtable `0x70021d37a8` slot 2 stub | I |
| `0x7000dbc194` | empty function, 4 bytes: no operations, vtable `0x70021d37a8` slot 3 stub | I |
| `0x7000dbc198` | empty function, 4 bytes: no operations, vtable `0x70021d37a8` slot 4 stub | I |
| `0x7000dbc19c` | empty function, 4 bytes: no operations, vtable `0x70021d37a8` slot 5 stub | I |
| `0x7000dbc1a0` | empty function, 4 bytes: no operations, vtable `0x70021d37a8` slot 6 stub | I |
| `0x7000dbc1a4` | empty function, 4 bytes: no operations, vtable `0x70021d37a8` slot 7 stub | I |
| `0x7000dbc1a8` | returns 1; vtable `0x70021d37a8` slot 8 accessor | I |
| `0x7000dbc1b0` | returns 0; vtable `0x70021d37a8` slot 9 with two unreachable trap sites | I |
| `0x7000dbc1c0` | writes a tuning block at `+0xc10`: constants built from `0x3dcc0000` and `0x4040000000000000`, plus a 0... | I |
| `0x7000dbc2fc` | resets 12-byte param block at `+0x2e` then calls `f_7000df0950` | I |
| `0x7000dbc330` | tail-calls `f_7000dbc340`, the widget builder whose role is using "HEADER" | C |
| `0x7000dbc340` | builds the "`HEADER`"/"`TEXT`" label at `+0xd18` from the `+0xa1c` template and tails `f_7000df0950` | C |
| `0x7000dbc394` | resets stream fields `+0x410`/`+0x19` and reprograms it | I |
| `0x7000dbc43c` | lays out the "`Header_Text`"/"`Body_Text`"/"`Body_Border`" widget set after resolving element `0x35` | C |
| `0x7000dbc760` | initialises vectors at `+0x40`/`+0x50` from `+0xd28` | I |
| `0x7000dbc7bc` | empty stub returning 0 | H |
| `0x7000dbc7c4` | empty stub returning 0 | H |
| `0x7000dbc7cc` | rebuilds the base-running widget set "`MainGroup`"/"`ControlGroup`"/"`StealPrompt`"/"`Finger`"/"... | C |
| `0x7000dbcc3c` | builds the finger/runner base-running buttons ("`Finger_Down`","`Runner_1`","`Button_2B`","`BR_1`") | C |
| `0x7000dbd460` | unregisters element ids `0x11b`, `0x1be` and `0x1eb` with a zero argument via `f_70005e69d0` | I |
| `0x7000dbd4cc` | releases the object at `+0x868` when non-null (tails `f_70002381b8`) | I |
| `0x7000dbd4e4` | returns zeroed 4-float vector after optional UI lookup | I |
| `0x7000dbd554` | returns 4-float vector, zeroed unless lookup succeeds | I |
| `0x7000dbd5c8` | interpolates two 2D points at 0.5 into local vector | I |
| `0x7000dbd61c` | tests float `+0x50` above zero then updates glow | I |
| `0x7000dbd690` | switches on the event id (`0x1bd`/`0x1be`/`0x1ea`/`0x1eb`) and refreshes the "`ExitScreen`" widgets | C |
| `0x7000dbd7d4` | shows/hides the "`ExitScreen`" text through `f_7000898620` and refreshes the panel | C |
| `0x7000dbd85c` | turns the footer text on ("`ACT_TEXT_ON`") and refreshes the header/footer widgets | C |
| `0x7000dbd938` | looks up the "`Footer_Text`" element and wraps the "`Body_Text`" content | C |
| `0x7000dbdab0` | lays out the four shade borders ("`TopShade`".."`RightShade`") and their "`HL_Top`"/"`HL_Bot`" hi... | C |
| `0x7000dbe5b4` | measures the "`Header_Text`"/"`Body_Text`" strings with strlen and lays out the border | C |
| `0x7000dbea50` | copies the "`Footer_Text`" string at `+0x348` into a new[] buffer and strcmp-compares it | C |
| `0x7000dbebe8` | creates the four shade widgets ("`TopShade`".."`RightShade`") from the element ids at `x1+0x3d2` | C |
| `0x7000dbef34` | large play-call handler: builds the "`TagUp_Prompt`"/"`MeasureCB`" prompts and updates "... | C |

</details>
<details>
<summary><code>0x7000dc0000</code> to <code>0x7000dfffff</code> · 1,081 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000dc0690` | builds options-table entry from index at `+0x0` | I |
| `0x7000dc075c` | creates the "`Header_Text`" options panel with "`LeftShade`"/"`RightShade`" and its option table | C |
| `0x7000dc0d00` | destructor prologue: installs the vtable/back-pointer from `+0x4a0`, clears `+0x458` and tails f_7000... | I |
| `0x7000dc0d20` | deleting destructor clearing `+0xcd0`, calling `f_7000dc8610`, freeing | C |
| `0x7000dc0d60` | initialiser pair for vtable `0x70021d3898` slot 1: calls `f_700088feb8` then tails `f_70008b8530` | I |
| `0x7000dc0d84` | iterator thunk for vtable `0x70021d3898` slot 2: builds `x0` = `+0x10` + (`+0x20`>>1) and jumps through t... | I |
| `0x7000dc0da0` | copies pointer at obj`+0xd48` into out param | I |
| `0x7000dc0dc4` | constructor wiring vtable, help panel and `+0xa08` child | I |
| `0x7000dc0e80` | constructs subobjects: installs three vtable pointers at +0/+8/`+0xa0` | I |
| `0x7000dc0edc` | this-adjusting destructor call: subtracts 8 from `x0` then tails `f_7000dc0e80` | I |
| `0x7000dc0ee4` | this-adjusting destructor call: subtracts `0xa0` from `x0` then tails `f_7000dc0e80` | I |
| `0x7000dc0eec` | deleting destructor calling `f_7000dc0e80` then freeing | C |
| `0x7000dc0f10` | destructor adjusting this by -8 then freeing | C |
| `0x7000dc0f38` | destructor adjusting this by `-0xa0` then freeing | C |
| `0x7000dc0f60` | builds the pause menu's row list ("`Main Menu`","`Settings`","`Controller Select`","`Exit`") into... | C |
| `0x7000dc1938` | combines menu predicates and reads byte `+0x348` | I |
| `0x7000dc19a8` | getter returning the byte at `+0x348` | I |
| `0x7000dc19b0` | calls `f_70005398c0` with constant `0xbbbdd089`, returns bool | I |
| `0x7000dc19d0` | finds the "`HitZone_`" element inside the "`MainMenuTable`" and returns it | C |
| `0x7000dc1a98` | sets the state word at `+0x338` to 2, clears the `+0x438` byte and returns 0 | I |
| `0x7000dc1aac` | resets option indices `+0x338`/`+0x348`/`+0x438` then queries | I |
| `0x7000dc1b10` | sets the `+0x380` flag then dispatches the game-over virtual for "`PM_Main_GameOver`" | C |
| `0x7000dc1b60` | clears the `+0x380` flag and returns 0 | I |
| `0x7000dc1b6c` | reads 16-bit value and applies `f_7000dc6b0c` to `+0x378` list | I |
| `0x7000dc1c18` | fetches object via `f_70008a78ac`, returns 1 on success | I |
| `0x7000dc1c64` | parses atoi up to 2 and triggers simulate-to-end action | C |
| `0x7000dc1cb8` | parses atoi then calls the menu-focus helper | C |
| `0x7000dc1cf8` | computes (field `+0x920` minus `+0x918`) divided by 28 | I |
| `0x7000dc1d30` | reads int `+0x5a4` after `f_7001320b30` | I |
| `0x7000dc1d70` | queries ids via `f_7001320b30`/`f_700132307c` and advances UI state | I |
| `0x7000dc1e78` | parses atoi and forwards it to `f_7001340450` | I |
| `0x7000dc1eb4` | parses atoi and sets supported controller styles | C |
| `0x7000dc1ee8` | reads bit 4 of byte `+0x1` when `+0xf30` is at least 1 | I |
| `0x7000dc1f1c` | empty stub returning 0 | H |
| `0x7000dc1f24` | empty stub returning 0 | H |
| `0x7000dc1f2c` | empty stub returning 0 | H |
| `0x7000dc1f34` | empty stub returning 0 | H |
| `0x7000dc1f3c` | reads 16-bit value, parses atoi, stores the option | I |
| `0x7000dc1fd4` | sets two option values from the parsed argument | I |
| `0x7000dc210c` | parses atoi index up to 4 then rebuilds the table | I |
| `0x7000dc2200` | reads 16-bit value, calls `f_7000dc4c7c` and `f_7000dc4a10` | I |
| `0x7000dc2280` | reads 16-bit value and applies option change `f_7000dc4a10` | I |
| `0x7000dc2304` | parses atoi and clamps to `0x18` before setting option | I |
| `0x7000dc24e8` | reads and returns a 16-bit option via `f_70008bbb90` | I |
| `0x7000dc2514` | guarded option write only when `+0x43c` is nonzero | I |
| `0x7000dc264c` | getter returning the 32-bit value at `+0x3d0` | I |
| `0x7000dc2654` | clamps field `+0x5b4` into the range 3..5 | I |
| `0x7000dc2674` | reads 16-bit value and calls `f_7000dc4c7c` with `+0x3d0` | I |
| `0x7000dc2728` | checks mode `0x13` equals 4 then fires practice action | I |
| `0x7000dc27a0` | returns table entry `+0x5b8`[`+0x3d8`] when index in range | I |
| `0x7000dc27f0` | getter returning the byte at `+0x438` | I |
| `0x7000dc27f8` | sets busy flag `+0x3cc` and configures practice type | C |
| `0x7000dc2a38` | reads int `+0xc` of looked-up object then rebuilds table | I |
| `0x7000dc2a8c` | looks up object then calls `f_700188a41c` | I |
| `0x7000dc2ac0` | virtual call vtable `+0x58` with arguments 0 and 1 | I |
| `0x7000dc2af4` | looks up object then calls `f_700188a314` | I |
| `0x7000dc2b28` | virtual call vtable `+0x58` with arguments 1 and 1 | I |
| `0x7000dc2b5c` | toggles state `+0x33c` and refreshes two UI parts | I |
| `0x7000dc2bbc` | resolves the "`HelpDescription`" element on the help panel at `+0x738` | C |
| `0x7000dc2c38` | sets the state word at `+0x33c` to 2 and returns 0 | I |
| `0x7000dc2c48` | clears the state word at `+0x33c` and returns 0 | I |
| `0x7000dc2c54` | empty function, 4 bytes: no operations at all (Options_Table help class area) | I |
| `0x7000dc2c58` | jump table over ids 0..13 then calls `f_7000dc4730` with 4 | I |
| `0x7000dc2dd4` | dispatches menu events 0..0xe through the jump table at `+0x413` ("`ACT_MENU_FOCUS`".."... | C |
| `0x7000dc2f34` | teardown clearing help override, lists and field `+0x378` | C |
| `0x7000dc2ffc` | vtable slot 6: acts only when the `+0x338` state equals 2, then runs the row update via `f_7000dc74e8` | I |
| `0x7000dc31ac` | tail-calls `f_70013403f0` from vtable `0x70021d38c0` slot 17 | I |
| `0x7000dc31b0` | calls the virtual at vtable `+0x88` and returns its result clamped to zero | I |
| `0x7000dc31d0` | applies the user settings ("`Hitting Discipline`","`Base Stealing`","`Fielding`","`Bat Control`")... | C |
| `0x7000dc3634` | handles "`ACT_MENU_EXIT`": raises the `+0x338` state and applies settings through `f_7000dc31d0` | C |
| `0x7000dc3750` | empty 16-byte stub with no operations | H |
| `0x7000dc3760` | large rebuild of the options table and menu list | I |
| `0x7000dc40f0` | fills the pause menu's action rows ("`Restart`","`Confirm Restart`","`Fast Forward`","`Exit`") | C |
| `0x7000dc460c` | caches the pointer returned by `f_70004dd064` at `+0x738` (zero when it returns null) | I |
| `0x7000dc4650` | caches the pointer returned by `f_70004dd064` at `+0x698` (zero when it returns null) | I |
| `0x7000dc4690` | updates score widgets from the panel at `+0x308` | I |
| `0x7000dc4730` | resolves the focused row via `f_7001320b30` and fires "`SELECT_ADVANCE`" or "`ACT_MENU_EXIT`" | C |
| `0x7000dc480c` | dispatches entry `+0x5b8`[`+0x3d8`] via `f_700183bb44` | I |
| `0x7000dc4a10` | maps option id through table `+0x42f` to action, stores `+0x438` | I |
| `0x7000dc4bdc` | switch over option id 0..4 returning 10 or 2 | I |
| `0x7000dc4c7c` | applies option change for id up to 4 via table `+0x44a` | I |
| `0x7000dc4e2c` | tests option id 9/16/25 against field `+0x3f8` | I |
| `0x7000dc4e8c` | tests option id bits then virtual dispatch | I |
| `0x7000dc4f10` | tail-calls `f_7000dc4f20`, the help-tab builder whose role is using `"CYCLING_HELP_TAB_QUERY"` | C |
| `0x7000dc4f20` | builds the cycling-help tab list ("`HEADER`","`ITEM`","`FOOTER`","`CYCLING_HELP_TEXT`") | C |
| `0x7000dc57b8` | home-run-derby HUD update: shows "`CURRENT SCORE`"/"`FINAL SCORE`" and the "`14_Medal_Gold`"/"... | C |
| `0x7000dc6910` | this-adjusting tail call: subtracts 8 from `x0` then re-enters `f_7000dc57b8`, the derby HUD update | I |
| `0x7000dc6918` | returns a pair: pointer at `+0x718+0x10` and the value at `+0x538` (vtable `0x70021d38c0` slot 14) | I |
| `0x7000dc693c` | returns the address of the "`Pause_Root`" name at `+0xe15` (vtable `0x70021d38c0` slot 15) | C |
| `0x7000dc6948` | same "`Pause_Root`" name accessor returning `+0xe15`, this time from vtable `0x70021d3970` slot 4 | C |
| `0x7000dc6954` | returns the same pair as slot 14 (pointer from `+0x718`, value from `+0x538`) in vtable `0x70021d3970`... | I |
| `0x7000dc6978` | initialiser pair for vtable `0x70021d3e40` slot 1: calls `f_700088feb8` then tails `f_70008b8530` | I |
| `0x7000dc699c` | iterator thunk for vtable `0x70021d3e40` slot 2: jumps through the slot at `+0x10` indexed by `+0x20` | I |
| `0x7000dc69b8` | free thunk for vtable `0x70021d3e68` slot 1: tails the free import on the pointer in `x0` | C |
| `0x7000dc69bc` | iterator thunk for vtable `0x70021d3e68` slot 2: jumps through the slot at `+0x10` indexed by `+0x20` | I |
| `0x7000dc69d8` | copies `0x20`-byte name and stores int at `+0x80` | C |
| `0x7000dc6aa0` | counts array entries in the `+0x8` list and clears `+0x78` | I |
| `0x7000dc6b0c` | sets selected index `+0x78` when below the count | I |
| `0x7000dc6b28` | invokes the callback at `+0x48` with the id at `+0x8`, or returns 0 when the callback is null | I |
| `0x7000dc6b4c` | zeroes a small struct: the 16-bit word at `+0x0`, the 32-bit at `+0x18` and the pair at `+0x8` | I |
| `0x7000dc6b60` | destroys array: frees entries and zeroes slots | C |
| `0x7000dc6be0` | iterates array calling `f_7000dc6aa0` per entry | I |
| `0x7000dc6c3c` | selects entry `x1`: stores index `+0x18` and pointer `+0x10` | I |
| `0x7000dc6c70` | allocates `0x88`-byte entry, copies name, appends to list | C |
| `0x7000dc6f40` | advances cursor `+0x10` to the next node via `+0x30` | I |
| `0x7000dc6f60` | allocates `0x50`-byte node, copies string, links list | C |
| `0x7000dc7134` | returns 2; vtable `0x70021d3f10` slot 0 accessor | I |
| `0x7000dc713c` | empty function, 4 bytes: no operations, vtable `0x70021d3f10` slot 1 stub | I |
| `0x7000dc7140` | free thunk for vtable `0x70021d3f10` slot 2: tails the free import | C |
| `0x7000dc7144` | getter returning the 64-bit value at `+0x30` | I |
| `0x7000dc714c` | forwards to the virtual at vtable `+0x48` with `x1` set to 1 | I |
| `0x7000dc715c` | forwards to the virtual at vtable `+0x50` with `x1` set to 1 | I |
| `0x7000dc716c` | forwards to the virtual at vtable `+0x58` with `x1` set to 1 | I |
| `0x7000dc717c` | forwards to the virtual at vtable `+0x60` with `x1` set to 1 | I |
| `0x7000dc718c` | returns 0; vtable `0x70021d3f10` slot 9 accessor | I |
| `0x7000dc7194` | returns 0; vtable `0x70021d3f10` slot 10 accessor | I |
| `0x7000dc719c` | returns 0; vtable `0x70021d3f10` slot 11 accessor | I |
| `0x7000dc71a4` | returns 0; vtable `0x70021d3f10` slot 12 accessor | I |
| `0x7000dc71ac` | invokes the callback at `+0x40` when non-null, otherwise returns 1 | I |
| `0x7000dc71c4` | returns 1; vtable `0x70021d3e90` slot 0 accessor | I |
| `0x7000dc71cc` | dispatches child[index at `+0x78`] of the table at `+0x50` through its vtable slot 0, then its `+0x18`... | I |
| `0x7000dc722c` | getter returning the 64-bit value at `+0x30` (vtable `0x70021d3e90` slot 4) | I |
| `0x7000dc7234` | same `+0x48` forwarder with `x1` = 1, now from vtable `0x70021d3e90` slot 5 | I |
| `0x7000dc7244` | forwards to the virtual at vtable `+0x50` with `x1` = 1 (vtable `0x70021d3e90` slot 6) | I |
| `0x7000dc7254` | forwards to the virtual at vtable `+0x58` with `x1` = 1 (vtable `0x70021d3e90` slot 7) | I |
| `0x7000dc7264` | forwards to the virtual at vtable `+0x60` with `x1` = 1 (vtable `0x70021d3e90` slot 8) | I |
| `0x7000dc7274` | returns 0 when the `+0x48` flag is clear, else invokes the callback at `+0x40` (trap site present) | I |
| `0x7000dc72a0` | deleting destructor clearing the entry list then freeing | C |
| `0x7000dc7330` | destructor: reinstalls the vtable from `+0xa88+0x10` and frees the child list | I |
| `0x7000dc73b8` | steps the index at `+0x78` back one (wrapping to count-1) and stores the resulting pair at `+0x7c` | I |
| `0x7000dc742c` | steps the index at `+0x78` forward one (wrapping to 0) and stores the resulting pair at `+0x7c` | I |
| `0x7000dc74a4` | dispatches the current child's (index `+0x78`) virtual at `+0x38` | I |
| `0x7000dc74bc` | dispatches the current child's (index `+0x78`) virtual at `+0x40` | I |
| `0x7000dc74d4` | returns 0; vtable `0x70021d3f90` slot 0 accessor | I |
| `0x7000dc74dc` | free thunk for vtable `0x70021d3f90` slot 2: tails the free import | C |
| `0x7000dc74e0` | returns 0; vtable `0x70021d3f90` slot 3 accessor | I |
| `0x7000dc74e8` | copies pointer at obj`+0x620` into out param | I |
| `0x7000dc7520` | creates the object at `+0x620` when the slot is empty | C |
| `0x7000dc7574` | frees and clears the object at `+0x620` | C |
| `0x7000dc75a4` | initialises descriptor fields, mapping type `0x18`..`0x1a` to `+0x10` | I |
| `0x7000dc75c8` | activates widget: sets flags then tail-calls `f_700133fcc0` | I |
| `0x7000dc769c` | deactivates widget and posts command via `f_700133fcc0` | I |
| `0x7000dc773c` | switch on state `+0x20` tail-calling one of two renderers | I |
| `0x7000dc7760` | large draw pass setting up layout and rendering | I |
| `0x7000dc7da0` | alternate draw pass reading `+0x14` and node `+0xda8` | I |
| `0x7000dc7fec` | writes the selected index into `+0xc8` of node chain | I |
| `0x7000dc8064` | updates child widget reached through the `+0xa08` chain | I |
| `0x7000dc8140` | loads custom camera file CustomCams_%d.cam | C |
| `0x7000dc8278` | stores mode `+0x20` and mirrors flag into `+0x9c`/`+0x9d` | I |
| `0x7000dc82ac` | clamps `+0x10` change to 4 then tail-calls `f_7000d5ab60` | I |
| `0x7000dc8304` | routes sign of argument to two `+0x620` setters | I |
| `0x7000dc835c` | routes sign of argument to `f_7000d1acd0`/`f_7000d1ace4` | I |
| `0x7000dc83c8` | formats "`Custom %d`" from the index at `+0x10` (entry `+0xc58` + index*`0x40`) into the pitch-type nam... | C |
| `0x7000dc84cc` | copies up to 255-byte camera name then virtual call | C |
| `0x7000dc8538` | strncpy of the 255-byte pitch-type name at `+0x744` ("`Analog`"/"`Pinpoint`"/"`Meter`") into the ca... | C |
| `0x7000dc85d0` | thunk forwarding the 32-bit word at `x1` to the virtual at vtable `+0x60` | I |
| `0x7000dc85e8` | attaches element `0x2c7` to help panel `+0x550` | I |
| `0x7000dc8610` | detaches element `0x2c7` from panel `+0x550` | I |
| `0x7000dc8638` | deleting destructor calling `f_7000dc8610` then freeing | C |
| `0x7000dc865c` | finds named UI element and returns its int id | I |
| `0x7000dc86ac` | returns 3D position of named UI element or zero | I |
| `0x7000dc870c` | scales `+0x10` float by -0.5, sets `0x40000` when `+0x4` nonzero | I |
| `0x7000dc8760` | guards two pointers then calls `f_700089e010` and two helpers | I |
| `0x7000dc886c` | divides float field `+0x30` and stores two out floats | I |
| `0x7000dc88b0` | tests `f_700089a3dc` predicate, calls `f_70007d52bc`, clears `+0x0` | I |
| `0x7000dc8964` | reorders arguments and forwards to `f_7000480138` | I |
| `0x7000dc899c` | formats an ordinal ("`%dth`") with sprintf, special-casing the 10..20 range | C |
| `0x7000dc8a30` | formats text with sprintf and copies it via memcpy | C |
| `0x7000dc8bf8` | calls four helpers, stores 1 or 2 from `+0x98` compare | I |
| `0x7000dc8d5c` | reads `+0x98` pointer and `+0x30`, multiplies floats | I |
| `0x7000dc8e94` | scales a float by 0.5 then calls `f_700089a3dc` | I |
| `0x7000dc8fa8` | empty function: 4-byte body with no operations at all, four callers | I |
| `0x7000dc8fac` | empty function: 4-byte body, vtable `0x70021d4010` slot 2 stub | I |
| `0x7000dc8fb0` | releases subobjects at `+0x78`/`+0xc0` and clears fields | I |
| `0x7000dc90a4` | vtable slot 0 destructor: destroys members, tails `f_70003d3d70` | I |
| `0x7000dc913c` | destructor: destroys the audio members via `f_7000dc90a4` then tails `f_70003d3d70` | I |
| `0x7000dc9160` | constructor: allocates `0x1c` bytes, builds audio members | I |
| `0x7000dc987c` | empty function: 4-byte body with no operations | I |
| `0x7000dc9880` | handles the on-screen keyboard events ("`CURSOR_UP`".."`TYPE_UP`") for the "`GUESSPITCH`" entry f... | C |
| `0x7000dc9a98` | clears field `+0x364` via `f_70003eb818` when set | I |
| `0x7000dc9ac8` | maps "`MENU_SFX_VOLUME`" events (ids `0xc4`/`0xb7`/`0x21`) to SFX ids and calls `f_70003e83fc` | C |
| `0x7000dc9b9c` | empty function: 4-byte body with no operations | I |
| `0x7000dc9ba0` | runs the mode's init-settings hook ("`COTW_InitSettings`".."`CRAS_Editor_InitSettings`") and its... | C |
| `0x7000dc9f10` | plays the gameplay sound cue for an event id ("`FOOT_TAG_BASE`","`HAND_CLAP`","`SLIDE_DIRT`","... | C |
| `0x7000dcaac4` | plays the bat and swing sound cues ("`BAT_SWING`","`BAT_HIT_TIP`","`BAT_DROP`","`SWING_BUNT`") | C |
| `0x7000dcb0b8` | plays contact and catch sound cues ("`SND_CS_CCATCH_HARD`","`BALL_HIT_GRASS`","`BAREHAND_CATCH`",... | C |
| `0x7000dcbfc4` | empty function: 4-byte body with no operations | I |
| `0x7000dcbfc8` | bounds-checks index+1 against 3 and loads table `+0xd74` | I |
| `0x7000dcbffc` | stops the "`SHOWTIME_BEARDOWN`" audio cue for event ids 0 and 1 | C |
| `0x7000dcc090` | plays the plate-contact cue ("`PM_PERFECT`","`PM_GOOD`","`PM_EARLY`","`PM_LATE`") for the swing r... | C |
| `0x7000dcc184` | tests bit `x8` in mask `0x15f`, tails `f_70003e83fc` | I |
| `0x7000dcc1c0` | calls `f_7000dcfcd4`, dispatches virtual `+0xc8`, then `f_70003e9a18` | I |
| `0x7000dcc2a8` | handles showtime events `0x81`/`0x82`, playing the "`SHOWTIMEQT_CATCH`"/"`SHOWTIMEQT_ACTIVE`" cues | C |
| `0x7000dcc390` | maps pause/menu event ids to `SCREAM` audio calls and sets the `+0x345` byte | C |
| `0x7000dcc450` | starts/stops the "`RTTS_DIALOGSCENE_START`"/"`RTTS_DIALOGSCENE_STOP`" cue and clears the `+0x345` byte | C |
| `0x7000dcc4bc` | sets audio parameter `0x29`/`0x2a` from a byte flag | I |
| `0x7000dcc4f8` | clears field `+0x318` via `f_70003eb818` with arg 1 | I |
| `0x7000dcc528` | handles event `0x25c` and the "`HIGH_PRESSURE`" state for the "`Pause Menu`" audio | C |
| `0x7000dcc84c` | clears field `+0x374` and flag byte at `+0x4e` | I |
| `0x7000dcc884` | copies byte from `x1+0x8` to object `+0x340` | I |
| `0x7000dcc8a0` | clears `+0x348` and tails audio `f_7001aa1de0`(0xb) | I |
| `0x7000dcc8b0` | copies byte and writes 16-bit `0x101` at `+0x346` | I |
| `0x7000dcc8c0` | stores `0x101` into the 16-bit field at `+0x346` | I |
| `0x7000dcc8cc` | checks index against 0xd, table `+0xda8`, tails `f_70003e83fc` | I |
| `0x7000dcc924` | pause-menu audio for events `0x262`..`0x26e`: drives the `SCREAM` stream through `f_7001aa1de0` | C |
| `0x7000dccbd8` | plays "`P_RUNNER_STEALING`" when the sign bit of the `+0xa8` word in the runner state is set | C |
| `0x7000dccc48` | tests two predicates, returns 1 or clears byte `+0x4e` | I |
| `0x7000dccc84` | clears the byte at `+0x4e` of the object addressed through `x8` | I |
| `0x7000dccc94` | clears field `+0x36c` via `f_70003eb818` when set | I |
| `0x7000dcccc4` | resets state bytes `+0x346`..`+0x34a` and releases `+0x35c` | I |
| `0x7000dccd30` | reads flag `+0x46`, drives audio and member updates | I |
| `0x7000dcd330` | builds settings object and copies a name with strncpy | C |
| `0x7000dcd510` | hot getter returning the float at `+0x320` in v0; 104 callers | I |
| `0x7000dcd518` | accumulates float at `+0x320` while flag `+0x390` set | I |
| `0x7000dcd530` | starts the ballpark ambience and flyby cues ("`Ballpark_Ambiances_CC`","`JETS_FLYBY_01`") when +0... | C |
| `0x7000dcd97c` | chains ambiance predicates and selects via `f_70010ad2c0` | I |
| `0x7000dcdb88` | empty function: 4-byte body, vtable `0x70021d4090` slot 8 stub with one caller | I |
| `0x7000dcdb8c` | gates on byte `+0x341` then calls `f_70001b0bb4` | I |
| `0x7000dcdbe4` | tests `+0x341` and delegates to `f_70002e8160`/`f_70002e6b74` | I |
| `0x7000dcdc44` | looks up an object via `f_70003e53e0` and re-calls it | I |
| `0x7000dcdc7c` | dispatches through `+0x180` and clears byte `+0x34` | I |
| `0x7000dcdce8` | constructor: calls `f_70003d4110`, installs the vtable at `+0x0` and the "`JetSoundTaskClass`" name a... | C |
| `0x7000dcdd2c` | picks the ballpark's jet sound ("`JET_CITI_CCSound`".."`JET_Petco_CCSound`") from an id compared... | C |
| `0x7000dcde6c` | stops sound id 4 via `f_70003e98c0` and clears the `+0x34` flag | I |
| `0x7000dcde98` | computes an angle with acosf and updates sound members | C |
| `0x7000dce12c` | empty function: 4-byte body, vtable `0x70021d4090` slot 6 stub | I |
| `0x7000dce130` | finds object and sets a flag via `f_70003e56bc` | I |
| `0x7000dce170` | vtable slot 1 destructor: destroys members then frees | C |
| `0x7000dce194` | empty function: 4-byte body, vtable `0x70021d4090` slot 7 stub | I |
| `0x7000dce198` | empty function: 4-byte body, vtable `0x70021d4090` slot 9 stub | I |
| `0x7000dce19c` | initialises members at `+0x2cd8`/`+0x32b0` with default string | C |
| `0x7000dce3c0` | vtable slot 0 destructor at `+0x3148`, tails `f_70003d3d70` | I |
| `0x7000dce4ec` | destructor: destroys the audio members via `f_7000dce3c0` then tails `f_70003d3d70` | I |
| `0x7000dce510` | constructor: zeroes `+0x38f8`, writes 1.0f pair at `+0x3268` | I |
| `0x7000dce600` | handles the "`THUNDERSTIX`"/"`COWBELLS`" crowd-instrument cues and writes the state byte at `x2`+0x... | C |
| `0x7000dce774` | empty function: 4-byte body with no operations | I |
| `0x7000dce778` | maps a mode (cmp 8) through table `+0xde4`, fires sounds | I |
| `0x7000dce8f4` | releases members at `+0x2cd8`/`+0x2f18`, tails `f_70003d3d70` | I |
| `0x7000dcea60` | post-game audio update: reads `+0x870`/`+0x8c8` and drives the speaker chain through `f_70003ea520` | I |
| `0x7000dcec5c` | clamps float `+0x3270` and tails `f_7000dced40`(0xd) | I |
| `0x7000dcecb0` | empty function: 4-byte body, vtable `0x70021d4130` slot 6 stub | I |
| `0x7000dcecb4` | picks the cue from the byte at `+0x3118` and tail-calls `f_7000dced40` with id 0xd | I |
| `0x7000dced40` | calls `f_70005e6b40`(0xf), `f_7000dcfcd4`, `f_7000dd5b20` | I |
| `0x7000dcee38` | filters the event with `f_70000a8dd0`, then runs the post-game cue sequence (`f_70018c1360` and friends) | I |
| `0x7000dcef8c` | classifies two floats into an index 0 to 3 | I |
| `0x7000dcefcc` | reads game state `+0x308` and queries six state helpers | I |
| `0x7000dcf218` | buckets a float by thresholds 30, 20, 15 | I |
| `0x7000dcf288` | returns low 16 bits unless low bits match, else 4 | I |
| `0x7000dcf29c` | returns low 16 bits or 2, tails `f_7000dd36f0` | I |
| `0x7000dcf2b0` | tail-calls `f_7000dd36f0` (the shared audio event routine) on behalf of three call sites | I |
| `0x7000dcf2b4` | checks mode via `f_7001824b74` then calls `f_700185bc80` | I |
| `0x7000dcf314` | reads pointer `+0x313c`, compares float `+0x838`, returns 5 or 1 | I |
| `0x7000dcf3b4` | reads `+0x998` container, field `+0xc`, tails `f_70003e92f4` | I |
| `0x7000dcf3d4` | reads `+0x998` container, field `+0xc`, tails `f_70003e92f4` | I |
| `0x7000dcf3f4` | checks flag `+0x47f`, reads 16-bit value and compares | I |
| `0x7000dcf4cc` | reads `+0x998` container, field `+0xc`, tails `f_70003e92f4` | I |
| `0x7000dcf4ec` | buckets float field `+0x1c` against thresholds, returns 2 | I |
| `0x7000dcf55c` | bounds-checks `x1`-1 against `0x38` and indexes table `+0xe54` | I |
| `0x7000dcf580` | queries six UI/audio helpers and combines their results | I |
| `0x7000dcf670` | clamps argument to 0..4 after `f_7001824b74`(`0x14`) | I |
| `0x7000dcf6b8` | stores `x1` into `+0x3134` when `x1` <= `0x96` | I |
| `0x7000dcf6d4` | computes float from `+0x28`..`+0x30`, returns `0x79` threshold | I |
| `0x7000dcf73c` | returns `x1` when equal to 4, else `x8` | I |
| `0x7000dcf74c` | returns `x1` when 3 or 2, else `x8` | I |
| `0x7000dcf764` | calls `f_7000dcfcd4`, virtual `+0xf8`, compares with 5 | I |
| `0x7000dcf7b8` | clamps `x1` to the range 0 to 11 | I |
| `0x7000dcf7d4` | checks mode `0x13` equals 6 and walks list at `x19` | I |
| `0x7000dcf8a0` | virtual dispatch via `+0xf8` then compares state | I |
| `0x7000dcf940` | combines predicates `f_70000a7360`/`f_7000dd6898` and calls `f_7000dd4280` | I |
| `0x7000dcfa24` | returns 2 when `f_7000dd679c` is true, else `f_7000dcf940` | I |
| `0x7000dcfa64` | tests whether `f_7001824b74`(9) lies in `0x53`..`0x77` | I |
| `0x7000dcfa88` | clears `+0x40` and registers element `0x8a` from the container at `+0x558`; returns 1 | I |
| `0x7000dcfab8` | sets the byte flag at `+0x40` to 1 | I |
| `0x7000dcfac4` | stops the sound handles at `+0x30` and `+0x34`, zeroes them, then unregisters the elements | I |
| `0x7000dcfb40` | returns 1 when the byte at `+0x40` is zero | I |
| `0x7000dcfb50` | clears `+0x38`, stores the timer at `+0x3c` and registers elements `0x132`/`0x8a`; returns 1 | I |
| `0x7000dcfbac` | sets the byte flag at `+0x38` to 1 | I |
| `0x7000dcfbb8` | stops the sound at `+0x30` through `f_7000dced40` and unregisters elements `0x132` and `0x8a` | I |
| `0x7000dcfc00` | decrements the float timer at `+0x3c` by 1.0 and returns 1 once it expires while `+0x38` is clear | I |
| `0x7000dcfc54` | vtable slot 1 destructor: destroys members then frees | C |
| `0x7000dcfc78` | vtable slot 1 destructor: destroys members then frees | C |
| `0x7000dcfc9c` | destroys object at `+0x630` via virtual `+0x8`, clears pointer | I |
| `0x7000dcfcd4` | hot getter returning the pointer at `+0x630`; 761 call sites | I |
| `0x7000dcfce4` | initialises scorer: writes doubles `+0x398`/`+0x3a0`, clears `+0x48f` | I |
| `0x7000dcff28` | vtable slot 0 destructor releasing `+0xc8`, tails `f_70003d3d70` | I |
| `0x7000dd004c` | destructor: releases the members via `f_7000dcff28` then tails `f_70003d3d70` | I |
| `0x7000dd0070` | initialises object: zeroes `+0x10`..`+0x18`, sets `+0x20`=1 | I |
| `0x7000dd0098` | vtable slot 2: first runs the object's own virtual at `+0x20`, then the `+0x188` update chain | I |
| `0x7000dd061c` | checks mode `0x13` equals 6 then queries four UI helpers | I |
| `0x7000dd06f0` | maps events `0x6b`/`0x69` to flag bytes `+0x482`/`+0x481` | I |
| `0x7000dd0714` | sets the byte flag at `+0x481` to 1 | I |
| `0x7000dd0720` | increments the counter at `+0x46c` | I |
| `0x7000dd0730` | resets -2 pair at `+0x40` and refreshes via `f_70002059d0` | I |
| `0x7000dd083c` | clears several state fields, copies byte from `x1+0x12` | I |
| `0x7000dd08f0` | dispatches virtual `+0xf8` on object from `+0x688` | I |
| `0x7000dd0ba0` | indexes table `+0x30` with byte `x1+0x8` into `+0xc` | I |
| `0x7000dd0bc8` | virtual call via `+0x48`, stores `+0x370` and clears `+0x4e8` | I |
| `0x7000dd0c80` | queries `f_7000289458` and stores its id+1 at `+0x404` | I |
| `0x7000dd0cb8` | detects change of id `+0x404` and counts repeats in `+0x410` | I |
| `0x7000dd0cf8` | maps byte `x1+0x1b8` through table `+0x7c` into `+0x24` | I |
| `0x7000dd0d20` | handles events `0xa6`/`0xa5` and resets `+0x1c` | I |
| `0x7000dd0dd4` | feeds floats `+0x3c0`/`+0x3c4` to `f_7000dd2914`, stores `+0x18` | I |
| `0x7000dd0e10` | large branch routine reading `+0x6a8`/`+0x1730`, calls three calculators | I |
| `0x7000dd132c` | clears flag `+0x35f` when `+0x35d` is set | I |
| `0x7000dd133c` | validates 8-entry id at `x1+0x14` then calls `f_7000de8094` | I |
| `0x7000dd1500` | increments the counter at `+0x408` | I |
| `0x7000dd1510` | decrements `+0x408` when it is non-zero | I |
| `0x7000dd1524` | sets flag `+0x35f` when `+0x35d` is set | I |
| `0x7000dd1538` | copies flag `+0x20`, converts coordinates via `f_7000dd2914` | I |
| `0x7000dd1640` | sets `+0x350` and chooses state 2 or 0 from `+0x482` | I |
| `0x7000dd16b8` | scores a request: checks `+0x1c` sign and `+0x20`==2 | I |
| `0x7000dd1848` | clears `+0x3fc` and sets state flag `+0x478` | I |
| `0x7000dd1864` | reads screen sizes `+0x258`/`+0x25c`, tails `f_7000dd26b4` | I |
| `0x7000dd19e0` | tail-calls `f_7000dd26b4` (a shared vtable-slot routine) | I |
| `0x7000dd19e8` | validates id >=1, looks up `+0x998`, stores id-5 at `+0x4ac` | I |
| `0x7000dd1b94` | counts events `0x52`/`0x4f` in `+0x414` and `+0x41c` | I |
| `0x7000dd1bd0` | two virtual calls (`+0xc8`, `+0xc0`), stores result at `+0x454` | I |
| `0x7000dd1ca0` | copies payload of event `0x4c` into `+0x45c` | I |
| `0x7000dd1cb8` | dispatches virtual `+0xc8` and tests byte at `x20` | I |
| `0x7000dd1d28` | resets `+0x4f8`/`+0x48a` and reads counter `+0x3f4` via `+0x630` | I |
| `0x7000dd1d80` | on a pair change resets `+0x498`, `+0x4a0`, `+0x4b8` | I |
| `0x7000dd1e00` | matches id `+0x158` then queries `f_7000206020`/`f_700032a7e4` | I |
| `0x7000dd1ee8` | copies word from `x1+0x8` to `+0x378` | I |
| `0x7000dd1ef4` | refreshes object via `f_70002059d0` and `f_700181c83c` | I |
| `0x7000dd1f6c` | increments one of two counters at `+0x4f0` chosen by `+0x120` bit | I |
| `0x7000dd1fd0` | copies pointer from `+0xa60`/`+0x1730` to `+0x500` | I |
| `0x7000dd1fec` | sets flag `+0x492` when `x1+0x4` is non-zero | I |
| `0x7000dd2000` | vtable slot 3: registers many objects via `f_70005e69d0` | I |
| `0x7000dd2348` | vtable slot 4: walks `+0xc8`/`+0xc0` lists, updates `+0x47b` | I |
| `0x7000dd2674` | computes a table index from `x1`,`x2` and clears *`x3` | I |
| `0x7000dd26b4` | branches on `+0x470`/`+0x48b` and calls four sim helpers | I |
| `0x7000dd2914` | large lookup/convert routine calling `f_70002803f0` and `f_700168856c` | I |
| `0x7000dd2f68` | returns `f_70003c60f0` result clamped to 1..5, default 6 | I |
| `0x7000dd2fa0` | computes branch result from `f_7001678648` floats and `f_70002803f0` | I |
| `0x7000dd33ec` | reads `x1+0x14` and queries game state helpers `f_700166f15c` | I |
| `0x7000dd36f0` | computes atan2 heading from floats `+0x30`/`+0x38`, calls `f_7000de8094` | C |
| `0x7000dd40a8` | bounds-checks `x1` against `0x49` and loads table `+0x90` | I |
| `0x7000dd40c8` | compares float from `f_7001661328` `+0x48` and returns 1 | I |
| `0x7000dd413c` | maps event id <=`0x22` through bitmask to table `+0x1b8` | I |
| `0x7000dd41b0` | indexes table `+0x274` with `x1`+1, returns `0x17` for `0x32` | I |
| `0x7000dd41dc` | validates pair bounds then queries `f_7000206468` | I |
| `0x7000dd4280` | validates ids then tests `f_7000206468` runner state | I |
| `0x7000dd4304` | clamps field `+0x354` minus one to at most 4 | I |
| `0x7000dd431c` | maps field `+0x358` range 2..5 to 1..4, else 0 | I |
| `0x7000dd4334` | looks up entity via `+0x660` and compares `+0x700` with `f_7000329ebc` | I |
| `0x7000dd4404` | returns low 16 bits of `f_7001824f80` compared with `0x7ec` | I |
| `0x7000dd4440` | returns 0; vtable `0x70021d42c0` slot 8 accessor | I |
| `0x7000dd4448` | reads object at `+0x100d88`, returns `f_700126a750` result <=6 | I |
| `0x7000dd4474` | reads stats at `+0x100d88` and blends a float via `f_700185a230` | I |
| `0x7000dd45c0` | clamps field `+0x40c` to the range 0 to 14 | I |
| `0x7000dd45f0` | queries entity `+0x6b0` and calls `f_70001b0c44`/`f_70016703f0` | I |
| `0x7000dd47bc` | returns the minimum of `x1` and `0x12` | I |
| `0x7000dd47cc` | stores `x1` in `+0x508` when 1..9, else 0 | I |
| `0x7000dd47e0` | virtual call `+0x100` then maps `+0x508`-1 into 0..8 | I |
| `0x7000dd4820` | returns 1; vtable `0x70021d42c0` slot 21 accessor | I |
| `0x7000dd4828` | returns 0; vtable `0x70021d42c0` slot 22 accessor | I |
| `0x7000dd4830` | calls the virtual at `+0xc8`, compares its float against -1.0f and takes the `f_70000a8980` path | I |
| `0x7000dd493c` | returns 0; vtable `0x70021d42c0` slot 14 with three unreachable trap sites | I |
| `0x7000dd4950` | ball-bounce handler: entity `+0x660`, five physics helpers | I |
| `0x7000dd4b70` | throw-release handler updating entity `+0x660` via four physics helpers | I |
| `0x7000dd4d40` | reads byte from 4x4 grid at `+0x304` indexed by `x1`,`x2` | I |
| `0x7000dd4d60` | ball-fielded handler updating entity `+0x660` via physics helpers | I |
| `0x7000dd4f30` | reads byte from 4x4 grid at `+0x314` indexed by `x1`,`x2` | I |
| `0x7000dd4f50` | ball-bounce variant updating entity `+0x660` through four sim calls | I |
| `0x7000dd5120` | copies grid bytes `+0x304`..`+0x313` down to `+0x2f5` | I |
| `0x7000dd5164` | ANDs eight flag bytes `+0x2f4`..`+0x2fb`, tests `0xff` | I |
| `0x7000dd51f0` | bounce handler updating entity `+0x660` via three sim calls | I |
| `0x7000dd5330` | fielding handler: entity `+0x660`, runs sim step helpers | I |
| `0x7000dd5480` | returns `0xff` for null, else maps `f_7000329fb8` result | I |
| `0x7000dd54d8` | returns `0xff` for null, else maps `f_7000329fb8` result | I |
| `0x7000dd5530` | returns the minimum of field `+0x410` and 5 | I |
| `0x7000dd5544` | dispatcher on `x1+0x30` node calling six UI/state helpers | I |
| `0x7000dd583c` | returns float `+0x3e8` or `+0x3ec` chosen by flag `+0x34c` | I |
| `0x7000dd5858` | reads hit data at `+0x560` (`+0xe0`, `+0xe8`, `+0x78c`) | I |
| `0x7000dd594c` | returns a value only for type 4 with non-zero `+0x3ec` | I |
| `0x7000dd5a70` | tails `f_7000de95d0` with hit struct `+0x560`,`+0xe0` | I |
| `0x7000dd5a90` | virtual call `+0xe0` on entity `+0x6b0`, compares with 1 | I |
| `0x7000dd5b20` | branches on virtual `+0xe0` result and calls `f_70007454f4` | I |
| `0x7000dd5ce0` | two virtual calls (`+0xf8`, `+0x0`), clamps result to 0xb | I |
| `0x7000dd5d38` | dispatcher for event id -2 walking a list to `f_70018450e8` | I |
| `0x7000dd5e7c` | virtual `+0x30` on object `+0x630` then UI helpers | I |
| `0x7000dd5f90` | checks flag `+0x478` then runs four sim calls, clamps 4 | I |
| `0x7000dd6068` | reads the table pointer at `+0xd48`, calls `f_7000dd609c` on the "`LI Tier`" entry and returns one of... | C |
| `0x7000dd609c` | copies a string into `std::string` at `+0x380` via operator new | C |
| `0x7000dd6180` | reads a value through `f_7001a20af4` and compares with `0xc35` | I |
| `0x7000dd61fc` | builds a UI structure: `f_70006e1d48` and five layout helpers | I |
| `0x7000dd6380` | walks list at `+0x900` and clamps a count to 10 | I |
| `0x7000dd6400` | searches list at `+0x900` for a matching index, returns flag | I |
| `0x7000dd6558` | virtual `+0xf8` query returning a boolean flag | I |
| `0x7000dd65e8` | copies a name string (tail strncpy) when float `+0x330` > 0 | C |
| `0x7000dd6684` | copies an inning-flow state label (`FF_NONE` to `FF_TO_INNING_QM`) with strncpy into a `0xff`-byte... | C |
| `0x7000dd679c` | returns true when `f_70008dc780` field `+0xc0` is not 3 | I |
| `0x7000dd67d4` | checks `+0xc0` differs from 3 then combines argument flag | I |
| `0x7000dd6898` | reads field `+0x8` of object at `+0xc00`, tests < 2 | I |
| `0x7000dd68d4` | virtual `+0xd0` query then a chain returning 0 | I |
| `0x7000dd69c0` | vtable slot 27: tail-calls `f_7000d468b8` on the object held at global`+0x818` | I |
| `0x7000dd69d0` | getter: returns the 32-bit field at `+0x18` of the object at global`+0x818` | I |
| `0x7000dd69e4` | getter: returns the 32-bit field at `+0x14` of the object at global`+0x818` | I |
| `0x7000dd69f8` | getter: returns the 32-bit field at `+0x10` of the object at global`+0x818` | I |
| `0x7000dd6a0c` | vtable slot 31: indexes the array at `+0x6b8` by (`x1` > 0) and returns the 32-bit field at `+0x8` of t... | I |
| `0x7000dd6a2c` | vtable slot 24: returns the `+0x20` field rotated right one bit (sign preserved) plus one | I |
| `0x7000dd6a48` | constant stub for vtable slot 25: always returns 0 | I |
| `0x7000dd6a50` | getter: returns the 32-bit field at `+0x158` of the object at global`+0x818` | I |
| `0x7000dd6a64` | constant stub for vtable slot 33: always returns 1 | I |
| `0x7000dd6a6c` | constant stub for vtable slot 34: always returns 1 | I |
| `0x7000dd6a74` | vtable slot 35: tail-calls `f_7000d43560` with the `+0x6b8` object and a zero second argument | I |
| `0x7000dd6a88` | vtable slot 36: tail-calls `f_7000d42450` on the object at global`+0x818` | I |
| `0x7000dd6a98` | vtable slot 37: tail-calls `f_7000d49734` on the object pointed to at `+0x6b8` | I |
| `0x7000dd6aac` | constant stub for vtable slot 38: returns 0 | I |
| `0x7000dd6ab4` | constant stub for vtable slot 56: returns 0 | I |
| `0x7000dd6abc` | constant stub for vtable slot 57: returns 1 | I |
| `0x7000dd6ac4` | constant stub for vtable slot 58: returns 0 | I |
| `0x7000dd6acc` | constant stub for vtable slot 59: returns 0 | I |
| `0x7000dd6ad4` | constant stub for vtable slot 60: returns the 64-bit value 0 | I |
| `0x7000dd6adc` | constant stub for vtable slot 61: returns the 64-bit value 0 | I |
| `0x7000dd6ae4` | vtable slot 63: clears the 12-byte output at `x2` (64-bit zero at `+0x0`, 32-bit zero at `+0x8`) | I |
| `0x7000dd6af0` | empty vtable slot 66: 8-byte body with no operations, prologue and return only | I |
| `0x7000dd6af8` | constant stub for vtable slot 64: returns the 64-bit value 0 | I |
| `0x7000dd6b00` | vtable slot 65: clears the 12-byte output at `x2` the same way slot 63 does | I |
| `0x7000dd6b0c` | constant stub for vtable slot 62: returns the 64-bit value 0 | I |
| `0x7000dd6b14` | constant stub for vtable slot 16: returns 0 | I |
| `0x7000dd6b1c` | constant stub for vtable slot 19: returns 0 | I |
| `0x7000dd6b24` | constant stub for vtable slot 20: returns 0 | I |
| `0x7000dd6b2c` | empty vtable slot 13: 8-byte body with no operations listed | I |
| `0x7000dd6b34` | constant stub for vtable slot 39: returns 0 | I |
| `0x7000dd6b3c` | constant stub for vtable slot 9: returns 0 | I |
| `0x7000dd6b44` | empty vtable slot 10: 8-byte body with no operations listed | I |
| `0x7000dd6b4c` | constant stub for vtable slot 11: returns 0 | I |
| `0x7000dd6b54` | constant stub for vtable slot 12: returns 0 | I |
| `0x7000dd6b5c` | empty vtable slot 40: 8-byte body with no operations listed | I |
| `0x7000dd6b64` | tests music buffer at `+0xfd0` against `0x62` via `f_7000a6d050` | I |
| `0x7000dd6bc8` | constant stub for vtable slot 41: returns 0 | I |
| `0x7000dd6bd0` | large presentation routine driving six UI/audio helpers | I |
| `0x7000dd7124` | three-way float compare of `[x0]` against `[x1]` | I |
| `0x7000dd713c` | vtable slot 43: queries `f_7001868fd4` with `0x3b` and compares the result against the float `0x3ec2`..... | I |
| `0x7000dd7190` | vtable slot 49: 1084-byte routine over the `+0xda0` member calling `f_700181c83c`, `f_700184aca0`, f_70... | I |
| `0x7000dd75cc` | vtable slot 42: walks the object at `x1`, calls `f_7001843da0`/`f_70018450e8` and returns 10 when a val... | I |
| `0x7000dd7650` | reads id `+0x464` then calls `f_70018450e8` with `x1` | I |
| `0x7000dd76a4` | vtable slot 44: queries `f_7001868fd4` with mode 0, compares against `0x3f2b`... and `0x3f4c`... and re... | I |
| `0x7000dd7718` | vtable slot 45: two `f_7001868fd4` queries (`x1`=2 then `x1`=1) pick a meter state; the null path retur... | I |
| `0x7000dd77f4` | vtable slot 46: queries `f_7001868fd4` with mode 4 and returns 0 or the queried value | I |
| `0x7000dd78bc` | vtable slot 47: queries `f_7001868fd4` with mode 2 and returns 0 or the queried value | I |
| `0x7000dd7940` | vtable slot 48: queries `f_7001868fd4` with mode 4, then mode 3, and returns 0 or the queried value | I |
| `0x7000dd79bc` | vtable slot 50: 672-byte routine over the `+0xda0` member that calls `f_700181c83c`, `f_700184aca0` and... | I |
| `0x7000dd7c5c` | vtable slot 51: queries `f_7001868fd4` with 0xf then `0x10` and returns one of two values by a less-t... | I |
| `0x7000dd7cf0` | packed event decoder calling six helpers including `f_70001db950` | I |
| `0x7000dd7e00` | bounds-checks an index <=1 then runs three lookup helpers | I |
| `0x7000dd8150` | same three lookup helpers; stores 8 into an array slot | I |
| `0x7000dd8260` | vtable slot 54: fills the out buffer at `x2` with `0xfffffffe` pairs and writes 8 into an index array... | I |
| `0x7000dd8440` | looks up `+0x998` entry, calls `f_700184b3a0` on `+0x50` | I |
| `0x7000dd8498` | returns the minimum of field `+0x46c` and 5 | I |
| `0x7000dd84ac` | returns `+0x998` entry field `+0xc` when < `0x9a`, else -1 | I |
| `0x7000dd84d4` | returns 1 or 2 comparing `f_7001824b74`(1) with argument | I |
| `0x7000dd8518` | virtual call `+0x60` on entity `+0x6b0`, returns 0 | I |
| `0x7000dd85b4` | compares two `f_700185c230` results after mode queries 1 and 2 | I |
| `0x7000dd85f4` | combines `f_7001824b74`(1)/(2) values over range `0x23`..`0x7c` | I |
| `0x7000dd863c` | vtable slot 17: queries `f_7001868fd4` with 0 and compares against `0x3f4c`... and `0x3f33`... | I |
| `0x7000dd86b0` | vtable slot 18: converts the `f_7001868fd4`(0) result to int and keeps it only when it lies in the... | I |
| `0x7000dd86f4` | vtable slot 52: clamps `x1` to the range 0..0xa and returns 0xb for anything at or above it | I |
| `0x7000dd8710` | constant stub for vtable slot 53: returns 1 | I |
| `0x7000dd8718` | vtable slot 55: looks the key up with `f_70017681bc` and adds 5.0 to the floats at `+0x190`/`+0x194` of... | I |
| `0x7000dd87ac` | empty vtable slot 6: 8-byte body with no operations listed | I |
| `0x7000dd87b4` | constant stub for vtable slot 5: returns 0 | I |
| `0x7000dd87bc` | empty vtable slot 7: 8-byte body with no operations listed | I |
| `0x7000dd87c4` | maps ids 5, `0x20`, `0x24` to field `+0x49c` | I |
| `0x7000dd87fc` | vtable slot 26: asks `f_7001824b74` for 4, virtual-dispatches `[x8+0xc0]` and returns the positive di... | I |
| `0x7000dd883c` | sends `0xffff` via `f_7001812590` when flag `+0x47f` set | I |
| `0x7000dd8858` | returns 6 minus `f_7000a6ed7c` result from buffer `+0xfd0` | I |
| `0x7000dd8898` | checks mode 0 then calls five music/UI helpers | I |
| `0x7000dd8aec` | compares 16-bit counter with `f_7001853010` result when gated | I |
| `0x7000dd8b60` | string-keyed lookup: strcasecmp against table via `f_70018bad50` | C |
| `0x7000dd8c10` | second string-keyed lookup by name (strcasecmp) at `+0x9e` | C |
| `0x7000dd8cb0` | searches a name table with strcasecmp over `x0` entries | C |
| `0x7000dd8d2c` | reads indexed field `+0x424` or `+0x44c` for id `0x25` | I |
| `0x7000dd8d5c` | when `+0x47f` set, clamps id via `f_7001824b74`/`f_7000768334` | I |
| `0x7000dd8e10` | looks up music/UI entry at `+0x998` and calls four helpers | I |
| `0x7000dd8f64` | scales by 0.1 via `f_700185a230` and buckets at 10.0 | I |
| `0x7000dd8ff0` | gated `+0x998` lookup, reads field `+0xc`, blends via `f_700185a230` | I |
| `0x7000dd90b8` | returns one of two values, gated by byte `+0x47f` and `+0x998` subobject | I |
| `0x7000dd9180` | subtracts clamped `+0x33c` and `+0x340`, compares difference with 7.0 | I |
| `0x7000dd91e0` | gated by byte `+0x47f`, calls `f_700181c83c` then compares two floats | I |
| `0x7000dd9320` | returns 1 or 2 after comparing argument with 1 | I |
| `0x7000dd9374` | clamps argument to 0 through 9 | I |
| `0x7000dd9390` | maps argument to bucket 6, 5, 2 or 1 by thresholds | I |
| `0x7000dd93ec` | reads `+0x728` object's `+0xa8` sign and `+0xac`, returns enum | I |
| `0x7000dd9448` | returns 1 when `+0x728` object's `+0xac` equals 1 | I |
| `0x7000dd94d4` | clamps argument to 0 through 9 | I |
| `0x7000dd94f0` | returns 0 if byte `+0x47f` set, else clamps to 7 | I |
| `0x7000dd9514` | tests argument pairs 2/`0x11`, `0x11` and `0x1b`/0xa | I |
| `0x7000dd959c` | checks type word `+0x1c4` equals `0x2743` after `f_70008dc780` | I |
| `0x7000dd965c` | clears temp slot, calls `f_700181c83c` on `+0xda0` object | I |
| `0x7000dd96d0` | increments counter `+0x400` when the argument differs | I |
| `0x7000dd96e4` | increments counter `+0x3fc` when the argument differs | I |
| `0x7000dd96f8` | reads word at `+0x40` plus index*4, index <= 3 | I |
| `0x7000dd9714` | writes word at `+0x40` plus index*4, index <= 3 | I |
| `0x7000dd9728` | iterates entries reading `+0x10` pointer and `+0x30` count | I |
| `0x7000dd9884` | when type byte is 3 calls `f_7001328ee4`, else returns 0 | I |
| `0x7000dd9910` | reads `+0xbb0` object's `+0x580`, calls `f_7001323654` when type 3 | I |
| `0x7000dd99b0` | calls `f_700066cdf0` then `f_70006aba54`, returns low bit | I |
| `0x7000dd99f8` | returns constant 0 | I |
| `0x7000dd9a00` | calls `f_700043b2d8` and returns 1 or -2 from low bit | I |
| `0x7000dd9a30` | reads halfword `+0x9a` of `+0x998` subobject, runs five helpers | I |
| `0x7000dd9c28` | checks sign bit of `+0xa8` on object fetched from `+0x128` | I |
| `0x7000dd9cec` | gates on `+0x728` flag, counts via `f_700066c9d0`, returns n+1 | I |
| `0x7000dd9d48` | returns low bit of `f_70006aba54` when argument nonzero | I |
| `0x7000dd9d70` | when type byte is 3 returns compare result 0 or 1 | I |
| `0x7000dd9e0c` | type-3 path rebuilding entries by calling `f_7000dd9728` | I |
| `0x7000dda0a4` | reads `+0xab0` object, calls `f_7000e533e0`, clamps result to 5 | I |
| `0x7000dda238` | returns `+0xab0` object's `+0x4c` clamped to 9 | I |
| `0x7000dda25c` | returns `+0xab0` object's `+0x48` clamped to 5 | I |
| `0x7000dda280` | calls `f_7000e533e0` and buckets result at `0x50` and `0x14` | I |
| `0x7000dda2e8` | resolves `+0x660` object, calls `f_70000c4650` and `f_700032a000` | I |
| `0x7000dda358` | virtual dispatch through `+0x6b0` object's vtable slot `+0x100` | I |
| `0x7000dda5f0` | compares argument to 1, dispatches vtable `+0x100`, calls `f_700032a60c` | I |
| `0x7000dda710` | reads table `+0x4c8` indexed by argument, default 6 | I |
| `0x7000dda738` | reads and clamps word `+0x60` plus index*4 into 0..4 | I |
| `0x7000dda75c` | rounds float `+0x6c` and clamps result to 0..4 | I |
| `0x7000dda7d4` | rounds float `+0x70` and clamps result to 0..4 | I |
| `0x7000dda84c` | rounds float `+0x74` and clamps result to 0..4 | I |
| `0x7000dda8c4` | checks `+0x105c` <= 6 after two object getters | I |
| `0x7000dda918` | combines sign flags `+0x170`, `+0x194` and inverted `+0x2b4` | I |
| `0x7000dda9c4` | mod-10 index then stores `+0x178`, `+0x184`, `+0x185`, `+0x18c` | I |
| `0x7000ddaa18` | mod-10 index, clears `+0x180` and sets `+0x18c` to 1 | I |
| `0x7000ddaa68` | writes word `+0x170` of the mod-10 indexed entry | I |
| `0x7000ddaa94` | clears word `+0x188` of the mod-10 indexed entry | I |
| `0x7000ddaac0` | writes word `+0x178` of the mod-10 indexed entry | I |
| `0x7000ddaaec` | writes byte `+0x184` of the mod-10 indexed entry | I |
| `0x7000ddab18` | writes byte `+0x17c` of the mod-10 indexed entry | I |
| `0x7000ddab44` | writes byte `+0x185` of the mod-10 indexed entry | I |
| `0x7000ddab70` | writes word `+0x180` of the mod-10 indexed entry | I |
| `0x7000ddab9c` | accesses `+0xda0` object, tail-calls `f_70003d3d50` with `0x80` | I |
| `0x7000ddacf8` | empty vtable slot 23: 4-byte body, no operations at all | I |
| `0x7000ddacfc` | registers the "`PlayerHistory`" table at `x2+0x716` through `f_70003d3d50` with entry size `0x80` | C |
| `0x7000ddad14` | thin tail thunk: jumps straight to `f_70003d3d70` with no field work of its own | I |
| `0x7000ddad18` | resets state block `+0xc`..`+0xc0` to `0xfffffffe` sentinel | I |
| `0x7000ddad94` | resets state block `+0xc`..`+0xc0` to `0xfffffffe` sentinel | I |
| `0x7000ddae10` | sets id `+0xc`, resetting cached state when the id changes | I |
| `0x7000ddae9c` | shifts `+0x18` into `+0x1c`, sets `+0x18`, clears `+0x4c` | I |
| `0x7000ddaf74` | on id change resets state and calls `f_7000dcfcd4` | I |
| `0x7000ddb020` | event dispatcher keyed on the `+0xc` field: compares it with `x1` and calls `f_7000dd9180`, `f_7000dd96f`... | I |
| `0x7000ddb4e8` | rebuilds state via `f_7000dcfcd4` when id `+0xc` changes | I |
| `0x7000ddb5dc` | moves byte `+0x20` to `+0x21`, sets `+0x20`, clears `+0x50` | I |
| `0x7000ddb6c0` | compares id `+0xc` and rebuilds through `f_7000dcfcd4` | I |
| `0x7000ddb7bc` | sets id `+0xc` and marks byte `+0x38` as 1 | I |
| `0x7000ddb850` | sets id `+0xc` and stores word `+0x64` | I |
| `0x7000ddb8e0` | sets id `+0xc` and stores word `+0x6c` | I |
| `0x7000ddb970` | sets id `+0xc` and stores word `+0x60` | I |
| `0x7000ddba08` | sets id `+0xc` and stores word `+0x68` | I |
| `0x7000ddba98` | sets id `+0xc` and stores word `+0x70` | I |
| `0x7000ddbb28` | sets id `+0xc` and stores word `+0x74` | I |
| `0x7000ddbbb8` | sets id `+0xc` and stores word `+0xd4` | I |
| `0x7000ddbc48` | sets id `+0xc` and stores word `+0xd8` | I |
| `0x7000ddbcd8` | sets id `+0xc`, byte `+0x39` from argument, caches `+0x5c` | I |
| `0x7000ddbdb0` | sets id `+0xc`, byte `+0x3a` from argument, caches `+0x5c` | I |
| `0x7000ddbe88` | resets state on id change and caches `f_7000dcfcd4` at `+0x5c` | I |
| `0x7000ddbf48` | sets id `+0xc` and marks byte `+0x3c` as 1 | I |
| `0x7000ddbfdc` | sets id `+0xc` and byte `+0x3d` from argument bit | I |
| `0x7000ddc070` | sets id `+0xc` and stores word `+0x54` | I |
| `0x7000ddc100` | sets id `+0xc` and stores word `+0x58` | I |
| `0x7000ddc190` | sets id `+0xc` and stores word `+0xcc` | I |
| `0x7000ddc220` | increments `+0xd0` when id or word `+0x40` changed | I |
| `0x7000ddc2dc` | sets id `+0xc` and stores word `+0x9c` | I |
| `0x7000ddc370` | sets id `+0xc` and stores word `+0x88` | I |
| `0x7000ddc40c` | sets id `+0xc` and stores word `+0x8c` | I |
| `0x7000ddc4a0` | sets id `+0xc` and stores word `+0xa0` | I |
| `0x7000ddc534` | increments `+0x44` when id or word `+0x40` changed | I |
| `0x7000ddc5f0` | sets id `+0xc` and stores word `+0xc0` | I |
| `0x7000ddc680` | sets id `+0xc` and stores word `+0xc4` | I |
| `0x7000ddc710` | sets id `+0xc` and stores word `+0xc8` | I |
| `0x7000ddc7a0` | sets id `+0xc` and stores word `+0x0` | I |
| `0x7000ddc82c` | sets id `+0xc` and stores word `+0x4` | I |
| `0x7000ddc8bc` | sets id `+0xc` and byte `+0x3e` from argument bit | I |
| `0x7000ddc950` | stores the argument pair at `+0x8` and `+0xc` | I |
| `0x7000ddc9d8` | sets id `+0xc` and byte `+0x3f` from argument bit | I |
| `0x7000ddca6c` | increments word `+0x24` of the entry at a computed index | I |
| `0x7000ddcb24` | increments `+0x7c`, clears blocks `+0x60` and `+0x70` | I |
| `0x7000ddcbc8` | increments `+0x80`, clears blocks `+0x70` and `+0x60` | I |
| `0x7000ddcc6c` | getter for the `+0xc` event/state id, read by 22 handlers | I |
| `0x7000ddcc74` | returns word `+0x18` when id `+0xc` matches, else resets | I |
| `0x7000ddcd14` | returns word `+0x1c` when id `+0xc` matches, else resets | I |
| `0x7000ddcdb4` | returns word `+0x10` when id `+0xc` matches, else resets | I |
| `0x7000ddce50` | returns word `+0x14` when id `+0xc` matches, else resets | I |
| `0x7000ddceec` | returns whether byte `+0x20` is set, else resets | I |
| `0x7000ddcf94` | returns whether byte `+0x21` is set, else resets | I |
| `0x7000ddd03c` | returns whether byte `+0x38` is set, else resets | I |
| `0x7000ddd0e4` | returns word `+0x64` when id `+0xc` matches | I |
| `0x7000ddd184` | returns word `+0x6c` when id `+0xc` matches | I |
| `0x7000ddd224` | returns word `+0x60` when id `+0xc` matches | I |
| `0x7000ddd2c4` | returns word `+0x68` when id `+0xc` matches | I |
| `0x7000ddd364` | returns word `+0x70` when id `+0xc` matches | I |
| `0x7000ddd404` | returns word `+0x74` when id `+0xc` matches | I |
| `0x7000ddd4a4` | returns word `+0xd4` when id `+0xc` matches | I |
| `0x7000ddd544` | returns word `+0xd8` when id `+0xc` matches | I |
| `0x7000ddd5e4` | returns whether byte `+0x39` is set, else resets | I |
| `0x7000ddd68c` | returns whether byte `+0x3a` is set, else resets | I |
| `0x7000ddd734` | compares id and a field with both arguments, returns 1/0 | I |
| `0x7000ddd7e8` | returns whether byte `+0x3c` is set, else resets | I |
| `0x7000ddd890` | returns whether byte `+0x3d` is set, else resets | I |
| `0x7000ddd938` | returns word `+0x54` when id `+0xc` matches | I |
| `0x7000ddd9d8` | returns word `+0x58` when id `+0xc` matches | I |
| `0x7000ddda78` | returns word `+0xcc` when id `+0xc` matches | I |
| `0x7000dddb18` | returns word `+0xd0` when id `+0xc` matches | I |
| `0x7000dddbb8` | returns word `+0x84` when id `+0xc` matches | I |
| `0x7000dddc58` | returns word `+0x78` when id `+0xc` matches | I |
| `0x7000dddcf8` | returns word `+0x44` when id `+0xc` matches | I |
| `0x7000dddd94` | returns word `+0x0` when id `+0xc` matches | I |
| `0x7000ddde30` | returns whether byte `+0x3e` is set, else resets | I |
| `0x7000ddded8` | returns whether byte `+0x3f` is set, else resets | I |
| `0x7000dddf80` | returns word `+0x8` when id `+0xc` matches | I |
| `0x7000dde01c` | returns word `+0x88` when id `+0xc` matches | I |
| `0x7000dde0b8` | returns word `+0x8c` when id `+0xc` matches | I |
| `0x7000dde154` | returns word `+0x90` when id `+0xc` matches | I |
| `0x7000dde1f0` | returns word `+0x94` when id `+0xc` matches | I |
| `0x7000dde28c` | returns word `+0x98` when id `+0xc` matches | I |
| `0x7000dde328` | returns word `+0x9c` when id `+0xc` matches | I |
| `0x7000dde3c4` | returns word `+0xa0` when id `+0xc` matches | I |
| `0x7000dde460` | returns word `+0xa4` when id `+0xc` matches | I |
| `0x7000dde4fc` | returns word `+0xa8` when id `+0xc` matches | I |
| `0x7000dde598` | returns word `+0xac` when id `+0xc` matches | I |
| `0x7000dde634` | returns word `+0xb0` when id `+0xc` matches | I |
| `0x7000dde6d0` | returns word `+0xb4` when id `+0xc` matches | I |
| `0x7000dde76c` | returns word `+0xb8` when id `+0xc` matches | I |
| `0x7000dde808` | returns word `+0xbc` when id `+0xc` matches | I |
| `0x7000dde8a4` | returns word `+0xc0` when id `+0xc` matches | I |
| `0x7000dde940` | returns word `+0xc4` when id `+0xc` matches | I |
| `0x7000dde9dc` | returns word `+0xc8` when id `+0xc` matches | I |
| `0x7000ddea78` | returns word `+0x24` of the entry indexed by second argument | I |
| `0x7000ddeb1c` | returns word `+0x7c` when id `+0xc` matches | I |
| `0x7000ddebbc` | returns word `+0x80` when id `+0xc` matches | I |
| `0x7000ddec5c` | copies pointer from `+0x638` object into the out parameter | I |
| `0x7000ddec7c` | pitch-meter widget update (class with "HideMeter"/"ChangePlayer"): passes id 0xe and this+8 to f_... | C |
| `0x7000ddeec0` | sets state word `+0x10` to 2 and returns 0 | I |
| `0x7000ddeec8` | sets the `+0x10` state field to 2 and returns 0 | I |
| `0x7000ddeed8` | clears `+0x10` and field `+0x1828` of `+0x6a8` object | I |
| `0x7000ddeef4` | parses text with atoi and stores small result at `+0x14` | C |
| `0x7000ddef30` | getter for the 32-bit field at `+0x18` | I |
| `0x7000ddef38` | sets `+0x18` to 5 then calls the `MeasureMinMax` helper `f_7000ddefac` | I |
| `0x7000ddef58` | vtable slot 3: registers id `0x2b5` with the `+0x838` member through `f_70005e69d0` | I |
| `0x7000ddef6c` | vtable slot 6: virtual dispatch through vtable slot `+0x68`, then tests the object's `+0x10` field | I |
| `0x7000ddefac` | builds the meter's "`MeasureMinMax`" table together with "`Tick`", "`Perfect`", "`Good`", "`Okay`... | C |
| `0x7000ddf374` | vtable slot 13 ("`ChangePlayer`"/"`HideMeter`"): compares the `+0x10`/`+0x14` indices and calls f_700... | C |
| `0x7000ddf430` | forces state word `+0x14` to 2 | I |
| `0x7000ddf448` | clears `+0x14`, unlinks `+0x8`, tail-calls `f_7000dc8610` | I |
| `0x7000ddf458` | "`StartMeter`": forces `+0x14` to 2, mirrors it into `+0x18` and tails `f_700089d4e0` | C |
| `0x7000ddf494` | "`StopMeter`": tails `f_700089d4e0` with the literal at `x1+0xdc6` and `0xff` | C |
| `0x7000ddf4b0` | "`Pulse`": when `x0` is `0x2b5` and the value at `x1+0x4` is at most 5, stores it at `+0x18` and tails f_... | C |
| `0x7000ddf4f0` | tail thunk into `f_7000ddf500`, the slot-576 routine that sets up the "RATING" table | C |
| `0x7000ddf500` | vtable slot 576: writes a "`NAME`"/"`RATING`" UI table entry (`0x40` bytes, `+0x95d`/`+0xc8c` text ids)... | C |
| `0x7000ddf550` | formats text with the control codes "`^b86^`" to "`^b89^`" through `f_7000df0f50` | C |
| `0x7000ddf71c` | vtable slot 0 of the pitch-meter class: points `x0` at the `+0x10` offset of the `+0x848` table, clears... | I |
| `0x7000ddf73c` | destructor: sets vtable from `+0x848`, clears `+0x638`, frees | I |
| `0x7000ddf77c` | vtable slot 1: construct/teardown pair, calls `f_700088feb8` then tails `f_70008b8530` | I |
| `0x7000ddf7a0` | vtable slot 2 thunk: resolves the member-function pointer at `+0x10`/`+0x20` and dispatches it, adjus... | I |
| `0x7000ddf7c0` | tail thunk into `f_7000ddf7d0`, the slot-577 routine that fills the `"PITCH_METER_NAME"` preset table | C |
| `0x7000ddf7d0` | vtable slot 577: builds the preset table entry holding "`PRESET_NAME`" and "`PITCH_METER_NAME`" (... | C |
| `0x7000ddf880` | `CameraEditor` slot 8: constructs the editor's option list via `f_7000df0e34` and labels items "Custo... | C |
| `0x7000ddf960` | when `f_7000dc74e8` holds, calls `f_7000dc8278` with 0 | I |
| `0x7000ddf998` | when `f_7000dc74e8` holds, calls `f_7000dc8278` with 1 | I |
| `0x7000ddf9d0` | when `f_7000dc74e8` holds, calls `f_7000dc82ac` with 1 | I |
| `0x7000ddfa08` | when `f_7000dc74e8` holds, calls `f_7000dc82ac` plain | I |
| `0x7000ddfa40` | when `f_7000dc74e8` holds, calls `f_7000dc8304` with 1 | I |
| `0x7000ddfa78` | when `f_7000dc74e8` holds, calls `f_7000dc8304` plain | I |
| `0x7000ddfab0` | when `f_7000dc74e8` holds, calls `f_7000dc835c` with 1 | I |
| `0x7000ddfae8` | when `f_7000dc74e8` holds, calls `f_7000dc835c` plain | I |
| `0x7000ddfb20` | when `f_7000dc74e8` holds, calls `f_7000dc7fec` | I |
| `0x7000ddfb54` | when `f_7000dc74e8` holds, calls `f_7000dc8064` | I |
| `0x7000ddfb88` | when `f_7000dc74e8` holds, calls `f_7000dc8140`, clears byte `+0x98` | I |
| `0x7000ddfbbc` | sets the `+0x98` byte flag to 1 and returns 0 | I |
| `0x7000ddfbcc` | clears the `+0x98` byte flag and returns 0 | I |
| `0x7000ddfbd8` | getter for the byte flag at `+0x98` | I |
| `0x7000ddfbe0` | constructor: sets vtable from `+0x6d0`, clears `+0x98`, calls `f_7000dc769c` | I |
| `0x7000ddfc14` | vtable slot 6: finds a widget with `f_7000dc74e8` and, when found, applies `f_7000dc75c8` to it | I |
| `0x7000ddfc44` | vtable slot 7: finds a widget with `f_7000dc74e8` and, when found, applies `f_7000dc769c` to it | I |
| `0x7000ddfc74` | destructor: calls `f_70007e10f0` then frees the object | I |
| `0x7000ddfc98` | `CameraEditor` slot 4: returns this`+0x915`, the widget's name/path field | C |
| `0x7000ddfca4` | `CameraEditor` slot 10: fills the out descriptor at `x8` from the `+0x868` table entry and the `+0x718` s... | I |
| `0x7000ddfcc8` | vtable slot 1: tail-calls free on this | C |
| `0x7000ddfccc` | vtable slot 2: bounds-checks against the `+0x18` count and inserts via `f_700089b3c0` | I |
| `0x7000ddfd58` | vtable slot 3: bounds check on `+0x18`, then a virtual call on the `+0xc0` object of `x1` plus `f_700089`... | I |
| `0x7000ddfda8` | getter for the 64-bit field at `+0x18` | I |
| `0x7000ddfdb0` | constant stub for vtable slot 5: returns 1 | I |
| `0x7000ddfdb8` | vtable slot 1 of the camera-settings view: construct/teardown pair, calls `f_700088feb8` then tails... | I |
| `0x7000ddfddc` | vtable slot 2 thunk: resolves the member-function pointer at `+0x10`/`+0x20` and dispatches it; holds... | I |
| `0x7000ddfe00` | tail thunk into `f_7000ddfe10`, the slot-578 routine that publishes `"IS_CUSTOM_CAMERA"` | C |
| `0x7000ddfe10` | vtable slot 578: writes the "`IS_CUSTOM_CAMERA`" table entry (`0x20` bytes, `+0x94d` text id) and cal... | C |
| `0x7000ddfe90` | `CameraSettings` slot 8: constructs the settings page with `f_7000df0e34` and adds option entries via... | C |
| `0x7000ddffc4` | clears byte `+0x2e61` and compares `+0x1470` with `+0x2d5c` | I |
| `0x7000de00b8` | bounded lookup by `+0x2d5c` against `+0x1470`, reads `+0xa8` entry | I |
| `0x7000de019c` | clears halfword `+0x2e62` and calls `f_70008bb110` | I |
| `0x7000de01c8` | passes halfword `+0x2e62` to `f_70008bb1a0` | I |
| `0x7000de01f0` | clears `+0x2e61` through `+0x2e63`, tail-calls `f_7000d563a4` | I |
| `0x7000de0230` | `CameraSettings` slot 6: creates an "OptionAnimatedSprite" option (`f_7000de3a60`) and applies f_7000... | C |
| `0x7000de02a8` | `CameraSettings` slot 7: calls `f_7000de3d18` and, when the flag in `x19` is negative, tail-calls f_700... | I |
| `0x7000de02f0` | destructor: sets vtable, frees `+0x2d40` buffer, calls `f_70007e10f0` | I |
| `0x7000de0380` | destructor path: sets vtable, releases `+0x2d40` buffer | I |
| `0x7000de040c` | `CameraSettings` slot 4: returns this`+0xd`, the page's name/id field | C |
| `0x7000de0418` | `CameraSettings` slot 10: fills the out descriptor at `x8` from the `+0x8a0` table entry and the `+0x718`... | I |
| `0x7000de043c` | vtable slot 1: tail-calls free on this | C |
| `0x7000de0440` | vtable slot 2: bounds-checks against the `+0x18` count and inserts via `f_700089b3c0` with element si... | I |
| `0x7000de04cc` | vtable slot 3: bounds check on `+0x18`, then a virtual call on the `+0xc0` object of `x1` plus `f_700089`... | I |
| `0x7000de051c` | getter for the 64-bit field at `+0x18` | I |
| `0x7000de0524` | constant stub for vtable slot 5: returns 1 | I |
| `0x7000de052c` | vtable slot 1: calls `f_700088feb8` then tails `f_70008b8530` | I |
| `0x7000de0550` | vtable slot 2 thunk: resolves the member-function pointer at `+0x10`/`+0x20` and dispatches it | I |
| `0x7000de0570` | tail thunk into `f_7000de0580`, the slot-579 routine for `"SUBCATEGORY_CURRENT_INDEX"` | C |
| `0x7000de0580` | vtable slot 579: builds the category/subcategory table entries ("`CATEGORY_NAME`", "... | C |
| `0x7000de0884` | large virtual update calling six state helper functions | I |
| `0x7000de0e94` | strncpy `0xff` bytes from `+0x744`, then compares with `0x59` | C |
| `0x7000de0fbc` | strncpy `0xff` bytes from `+0x744`, NUL at `+0xff`, calls `f_7000de0e94` | C |
| `0x7000de10f4` | clears `+0xa0`..`+0xf0` block then strncpy from `+0x744` | C |
| `0x7000de1280` | after predicate guard calls `f_7000deab58`, `f_7000de9cd0` and `f_70000a7360` | I |
| `0x7000de13f4` | after predicate guard calls `f_70017c2378` and `f_70018688e4` | I |
| `0x7000de14f0` | large initialiser: operator new, memcpy, writes `+0x2d58` block | C |
| `0x7000de207c` | resets `+0x2d58` flags and allocates 4 bytes | C |
| `0x7000de21cc` | clears `+0x2d58` flags then reallocates via operator new | C |
| `0x7000de2270` | allocates 4 bytes and clears the `+0x2d58` header fields | C |
| `0x7000de2300` | copies halfword `+0x14` to `+0x48` and calls six helpers | I |
| `0x7000de25a0` | builds the user-settings screen: walks "`Options_Table`" rows creating "`OptionSprite`"/"... | C |
| `0x7000de2a70` | computes element count from pointer difference divided by `0x18` | I |
| `0x7000de2a98` | checks element count <= 4 and byte `+0x2d58` | I |
| `0x7000de2ae8` | predicate `f_7000deb60c` then `f_70000a75a0` and `f_7000deba10` | I |
| `0x7000de2bc4` | queries id `0x2c5`, tests byte `+0x310`, calls five helpers | I |
| `0x7000de2fd8` | after predicate calls `f_7000debbd0` with ids `0x1474` and `0x13d` | I |
| `0x7000de3058` | reads element count and byte `+0x2d58`, calls `f_70005e6b40` | I |
| `0x7000de30ec` | returns constant 0 | I |
| `0x7000de30f4` | after `f_700088e530`, returns 0 or -2 from `+0x98` minus 1 | I |
| `0x7000de3148` | parses index with atoi then calls `f_7000de3f68` | C |
| `0x7000de31e4` | atoi index, then `f_7000de3f68` over the `+0x2d40` array | C |
| `0x7000de32b0` | converts halfword at stack`+0x1c` and calls `f_7000de3f68` | I |
| `0x7000de3334` | converts halfword then calls `f_7000de3f68` with count | I |
| `0x7000de33d4` | atoi argument, converts it, then calls `f_7000de40a0` | C |
| `0x7000de3474` | converts halfword `+0x1c` then calls `f_7000de40a0` | I |
| `0x7000de34ec` | reads element count and byte `+0x2d58`, calls `f_70005e6b40` | I |
| `0x7000de3660` | looks up an "`Options_Table`" row and reads its input flags at `+0x26` masked with `0x3f` | C |
| `0x7000de3770` | parses the value of an "`Options_Table`" row with atoi and stores the row fields; three trap sites | C |
| `0x7000de3920` | clears memory and initialises sub-object at `+0x2d60` | I |
| `0x7000de3a60` | `UserSettings` slot 6: creates an "`OptionAnimatedSprite`" option (`f_70007df4cc`, `f_700088e530`) and... | C |
| `0x7000de3c00` | null-guarded helper clearing `+0x0` and calling `f_70018a38a0` | I |
| `0x7000de3c8c` | same null-guarded helper, clears `+0x0` then `f_70018a38a0` | I |
| `0x7000de3d18` | vtable slot 7: resets `+0x18` handle and clears `+0x28` | I |
| `0x7000de3d58` | vector copy: zeroes fields then memmove or tail to `f_7000de3dc4` | I |
| `0x7000de3dc4` | vector range constructor: zeroes fields then memcpy path | I |
| `0x7000de3e30` | iterates option records via `f_7000deb60c`, `f_7000dea860`, `f_7000de9cd0` | I |
| `0x7000de3f68` | compares two bytes at `+0x2d58` and branches on a float test | I |
| `0x7000de40a0` | looks up entry at `+0x8` and calls `f_7000de3e30`, returns 1 | I |
| `0x7000de42d0` | destructor: frees `+0x2d40` allocation, resets vtable at `+0x0` | I |
| `0x7000de435c` | `UserSettings` slot 4: returns this`+0xc52`, the page's name/id field | C |
| `0x7000de4368` | `UserSettings` slot 10: fills the out descriptor at `x8` from the `+0x8d8` table entry and the `+0x718` s... | I |
| `0x7000de438c` | vtable slot 1: tail-calls free on this | C |
| `0x7000de4390` | vtable slot 2: bounds-checks against the `+0x18` count and inserts via `f_700089b3c0` | I |
| `0x7000de441c` | vtable slot 3: bounds check on `+0x18`, then a virtual call on the `+0xc0` object of `x1` plus `f_700089`... | I |
| `0x7000de446c` | getter for the 64-bit field at `+0x18` | I |
| `0x7000de4474` | constant stub for vtable slot 5: returns 1 | I |
| `0x7000de447c` | vtable slot 1: calls `f_700088feb8` then tails `f_70008b8530` | I |
| `0x7000de44a0` | vtable slot 2 thunk: resolves the member-function pointer at `+0x10`/`+0x20` and dispatches it | I |
| `0x7000de44c0` | plain tail thunk: forwards straight to `f_7000de44d0` with no work of its own | I |
| `0x7000de44d0` | second-stage thunk into `f_7000de44e0`, the slot-580 routine for `"MY_RANKING_VISIBLE"` | C |
| `0x7000de44e0` | vtable slot 580: fills the ranking table with "`PLAYER`", "`RANK`", "`POSITION`", "`VALUE`" and "... | C |
| `0x7000de466c` | bulk-builds variant records starting with `f_7000df0e34` and `f_7000df0dd4` | I |
| `0x7000de494c` | `RttsCombineLB` slot 8: builds the leaderboard page via `f_7000df0dd4`/`f_7000df0aa0` and adds rows wit... | C |
| `0x7000de4a2c` | boolean wrapper returning the low bit of `f_70003fe074` | I |
| `0x7000de4a44` | parses integer with atoi, rejects values above 3 | I |
| `0x7000de4b04` | atoi setter storing 0 at `+0x3538` when value is 3 or less | I |
| `0x7000de4b40` | atoi parse then `f_700088e520` and `f_700089de28` when value at most 3 | I |
| `0x7000de4c3c` | atoi parse then large option setup keyed on `x2` equal 1 | I |
| `0x7000de4ccc` | records the "`leaderboard_viewed`" telemetry event with "`user_ranking`", parsing values with ato... | C |
| `0x7000de5004` | increments the 32-bit counter at `+0x3538` by one | I |
| `0x7000de5020` | `RttsCombineLB` slot 6: 828-byte builder of the leaderboard rows through `f_7000d8c960`, `f_7000d8c98c`... | C |
| `0x7000de535c` | empty vtable slot 7 of the `RttsCombineLB` page: 4-byte body, no operations | I |
| `0x7000de5360` | vtable destructor: calls `f_70007e10f0` then frees this | I |
| `0x7000de5384` | `RttsCombineLB` slot 4: returns this`+0xd6e`, the page's name/id field | C |
| `0x7000de5390` | `RttsCombineLB` slot 10: fills the out descriptor at `x8` from the `+0x920` table entry and the `+0x718`... | I |
| `0x7000de53b4` | vtable slot 1: tail-calls free on this | C |
| `0x7000de53b8` | vtable slot 2: bounds-checks against the `+0x18` count and inserts via `f_700089b3c0` | I |
| `0x7000de5444` | vtable slot 3: bounds check on `+0x18`, then a virtual call on the `+0xc0` object of `x1` plus `f_700089`... | I |
| `0x7000de5494` | getter for the 64-bit field at `+0x18` | I |
| `0x7000de549c` | constant stub for vtable slot 5: returns 1 | I |
| `0x7000de54a4` | vtable slot 1: calls `f_700088feb8` then tails `f_70008b8530` | I |
| `0x7000de54c8` | vtable slot 2 thunk: resolves the member-function pointer at `+0x10`/`+0x20` and dispatches it | I |
| `0x7000de54e4` | vtable slot 1: tail-calls free on this | C |
| `0x7000de54e8` | vtable slot 2: bounds check on `+0x18` then inserts elements of size `0x20` via `f_700089ae80` | I |
| `0x7000de5550` | vtable slot 3: reads the 16-byte-stride element table and hands the `+0x930` table entry to f_70008... | I |
| `0x7000de55a0` | getter for the 64-bit field at `+0x18` | I |
| `0x7000de55a8` | constant stub for vtable slot 5: returns 3 | I |
| `0x7000de55b0` | vtable slot 1: tail-calls `f_70008b8530` with no setup | I |
| `0x7000de55b4` | vtable slot 2 thunk: resolves the member-function pointer at `+0x8`/`+0x18` and dispatches it | I |
| `0x7000de55d0` | vtable slot 3: equality comparator on two `0x18`-byte keys (field `+0x8` then the 128-bit `+0x10`) | I |
| `0x7000de5610` | tail thunk into `f_7000de5620`, the slot-581 routine that builds `"SCOUTING_REPORT_TAB"` | C |
| `0x7000de5620` | vtable slot 581: builds the scouting-report table entries ("`GAME_STATS`", "`GAME_GRADE`", combin... | C |
| `0x7000de58c4` | RTTSCombine_PM slot 8: builds the combine postgame menu with an "`Exit`" option labelled "... | C |
| `0x7000de5f0c` | boolean wrapper returning low bit of `f_70003fe074` | I |
| `0x7000de5f24` | thunk: virtual-dispatches through the `+0xb70` pointer at vtable `+0xd0` and returns the low bit of t... | I |
| `0x7000de5f50` | getter for the 32-bit field at `+0x300` | I |
| `0x7000de5f58` | atoi parse then returns field `+0x300` as the value | I |
| `0x7000de5fa8` | getter for the 32-bit field at `+0x304` | I |
| `0x7000de5fb0` | atoi setter stores parsed value at `+0x304` | I |
| `0x7000de600c` | getter for the 32-bit field at `+0x308` | I |
| `0x7000de6014` | atoi setter stores parsed value at `+0x308` | I |
| `0x7000de6070` | guarded call to `f_700188a41c` through object at `+0x18` | I |
| `0x7000de60c0` | virtual call through `+0x1e8` then dissolve effect helper `f_70012f3af4` | I |
| `0x7000de6174` | checks `f_70012f44ac` then issues a `0x1e`-argument call | I |
| `0x7000de61ec` | dispatch when byte behind `+0x998` is non-zero | I |
| `0x7000de6238` | returns 0; eight-byte stub with no work | H |
| `0x7000de6240` | RTTSCombine_PM slot 6: 2172-byte builder of the postgame lines such as "%s IP, %d ER" over the co... | C |
| `0x7000de6abc` | empty vtable slot 7 of the RTTSCombine postgame page: 4-byte body, no operations | I |
| `0x7000de6ac0` | RTTSCombine_PM slot 0: destroys the member at `+0x98` (`f_70004dcfc0`) then tail-calls the base destr... | I |
| `0x7000de6ae8` | destructor: destroys member at `+0x98` then frees this | I |
| `0x7000de6b18` | RTTSCombine_PM slot 4: returns this`+0x922`, the page's name/id field | C |
| `0x7000de6b24` | RTTSCombine_PM slot 10: fills the out descriptor at `x8` from the `+0x970` table entry and the `+0x718`... | I |
| `0x7000de6b48` | adjusting-this destructor trampoline: destroys the member at this`-0x98` and calls the base destruc... | I |
| `0x7000de6b6c` | destructor adjusting this by `-0x98` before destroying and freeing | I |
| `0x7000de6b98` | vtable slot 1: tail-calls free on this | C |
| `0x7000de6b9c` | vtable slot 2: bounds-checks against the `+0x18` count and inserts via `f_700089b3c0` | I |
| `0x7000de6c28` | vtable slot 3: bounds check on `+0x18`, then a virtual call on the `+0xc0` object of `x1` plus `f_700089`... | I |
| `0x7000de6c78` | getter for the 64-bit field at `+0x18` | I |
| `0x7000de6c80` | constant stub for vtable slot 5: returns 1 | I |
| `0x7000de6c88` | vtable slot 1: calls `f_700088feb8` then tails `f_70008b8530` | I |
| `0x7000de6cac` | vtable slot 2 thunk: resolves the member-function pointer at `+0x10`/`+0x20` and dispatches it | I |
| `0x7000de6cd0` | 2736-byte helper for the pitcher-line formatter: loops over rows through `f_7000de7780` and f_7000d... | I |
| `0x7000de7780` | compares two pointers distance against 5 and indexes byte table `+0x572` | I |
| `0x7000de7aa0` | sorts two records by float key at `+0x4`, swapping `+0x0` | I |
| `0x7000de7bac` | indexes 33-byte records at `+0x9a0`, falls back to `+0xc29` | I |
| `0x7000de7bd8` | checks bytes at `+0x7a4` and `+0x990` then calls `f_7000d74ba4` | I |
| `0x7000de7c28` | same byte guard then `f_700065eff0` and `f_7000bb29a0` | I |
| `0x7000de7c88` | memsets `0x16b` bytes at `+0x9a0` and clears byte at `+0x770` | I |
| `0x7000de7ca8` | queries `f_7000aa60e4` then dispatches virtual slot before `f_7000d74ba4` | I |
| `0x7000de7d2c` | copies a name with strncpy after `f_7001345ffc`, index at most 10 | I |
| `0x7000de7d9c` | maps a small id through `f_700076ce78` and, when it is 6, builds the "`%s%d`" name string with snpr... | C |
| `0x7000de7dfc` | empty function, 5 lines: prologue and return only, called from `0x7000d4e318` | I |
| `0x7000de7e00` | switch on 2/3/5 returning a float threshold 1.0 | I |
| `0x7000de7ec8` | selects a float vector for cases 2/3/5 from table `+0xa48` | I |
| `0x7000de7f70` | indexes 8-byte table at `+0x7f8` and calls `f_70013f0308` | I |
| `0x7000de8030` | clamps index to 1..4 then reads 12-byte records at `+0x718` | I |
| `0x7000de8094` | tests absolute x against 63.5 minus y, floats at `+0x0`/`+0x8` | I |
| `0x7000de80bc` | same 63.5 float test plus call to `f_70013f0574` | I |
| `0x7000de816c` | adds 63.5 to `+0x8` and compares vector with `+0xdc8+0x30` | I |
| `0x7000de81d0` | computes fma with -62.5 offset and returns absolute float | I |
| `0x7000de8238` | picks table `+0x340` or `+0x718` and indexes 12-byte rows | I |
| `0x7000de825c` | same table pick, returns float at row + 0x8 | I |
| `0x7000de8290` | atan2f of floats at `+0x0`/`+0x8` then stores at `+0xcc`/`+0xd4` | I |
| `0x7000de82f0` | vtable slot 582: writes a float pair (`+0xcc`/`+0xd4`) from `[x8+0x60]`/`[x8+0x68]` after seeding constan... | I |
| `0x7000de84b0` | checks state at `+0x18c` then strcpys via `f_70017cd144` and `f_70017cd174` | I |
| `0x7000de8700` | empty function, 5 lines: prologue and return only, called from `0x7000aa5ed4` | I |
| `0x7000de8704` | empty function, 5 lines: prologue and return only, called from `0x7000bb41f0` and `0x7000f3467c` | I |
| `0x7000de8708` | constant stub: returns `0x4b`, the row count used by the string formatter beside it | I |
| `0x7000de8710` | formats a "`%s %s`" pair with sprintf into the row selected by the `x0` * `0x1b4e81b5` / `0x4b` scaling... | C |
| `0x7000de87c0` | returns the constant 1 | I |
| `0x7000de87d0` | returns the constant 1 | I |
| `0x7000de87e0` | float range test on `+0x0` against 4.625 and 84.0 | I |
| `0x7000de8820` | scales float by 9.0 and 0.166 then compares with 4.625 | I |
| `0x7000de8870` | grass border math using three f_70013f00xx helpers over vertex floats | I |
| `0x7000de8c30` | float math with 9.0 offset over pair at `+0x0` | I |
| `0x7000de8de0` | long float routine calling `f_7000de9300` and building vectors | I |
| `0x7000de9300` | computes absolute differences then `f_70013ed5fc`, tail `f_7000de8de0` | I |
| `0x7000de94b0` | tail thunk into `f_7000de8de0`; three unreachable trap sites in its 16-byte body | I |
| `0x7000de94c0` | returns 3 or 4 from a plus or minus 62.75 float test | I |
| `0x7000de9560` | tests float at `+0x8` against plus or minus 62.75 | I |
| `0x7000de95d0` | dot product of `+0x0`/`+0x4` with `+0x8` returns a sign flag | I |
| `0x7000de9600` | computes -62.75 scaled dot and returns 0 or -1 | I |
| `0x7000de96a0` | one-time static initialisation building a table via `f_70019c7290` | C |
| `0x7000de9974` | calls `f_7000de96a0` then resets the float at `+0x4` | I |
| `0x7000de99cc` | tail thunk forwarding to `f_70012a56f0` with the arguments untouched | I |
| `0x7000de99d0` | calls `f_7000de96a0` with `+0x10`/`+0x20` then `f_70005b15f0` | I |
| `0x7000de9a30` | resolves a name from index at `+0x94`/`+0x96`, default `+0xc29` | I |
| `0x7000de9a84` | packs flag `0x100` from `+0x96` with index at `+0x94` | I |
| `0x7000de9a9c` | snprintf of the name into a `0x40`-byte caller buffer | C |
| `0x7000de9ad0` | counts linked nodes following `+0x68` until null | I |
| `0x7000de9aec` | applies relative offset fixups to pointers at `+0x40` through `+0x60` | I |
| `0x7000de9b70` | bounds-checked 16-bit table lookup at `+0x70` | I |
| `0x7000de9b94` | bounds-checked 16-bit lookup in table `+0x78` | I |
| `0x7000de9bb8` | bounds-checked 16-bit lookup in table `+0x80` | I |
| `0x7000de9be0` | validates index against `+0x94` and table `+0x80`, returns flag | I |
| `0x7000de9c8c` | bounds-checked 32-bit lookup into table `+0x88` | I |
| `0x7000de9cb8` | reports whether pointer at `+0x88` is set | I |
| `0x7000de9cd0` | iterates 16-bit count at `+0x8` calling `f_7000de9d60` | I |
| `0x7000de9d60` | matches key at `+0x0` and checks flag byte at `+0x2a` | I |
| `0x7000de9e00` | loops over 16-bit count calling `f_7000de9e90` per entry | I |
| `0x7000de9e90` | per-entry callback using child `+0x20` and `f_70007454f4` | I |
| `0x7000dea11c` | fixes the self-relative pointer stored at `+0x0` | I |
| `0x7000dea130` | bounds-checked 16-bit lookup returning `0xffff` when out of range | I |
| `0x7000dea154` | fixes the self-relative pointer stored at `+0x0` | I |
| `0x7000dea168` | applies self-relative fixups at `+0x0`, `+0x8` and `+0x10` | I |
| `0x7000dea19c` | compares 32-bit key at `+0x0` and stores into `+0x1c` | I |
| `0x7000dea1f0` | same 32-bit key compare and store to `+0x1c` | I |
| `0x7000dea244` | fixes `+0x0`, stores `x2+0x10` at `+0x8`, calls `f_7000dea290` | I |
| `0x7000dea254` | empty function, 5 lines: prologue and return only, called from `0x7000dea290` | I |
| `0x7000dea258` | vtable slot 2: constructs the member at `x2+0x10`, stores it at this`+0x8` and calls `f_7000dea290` | I |
| `0x7000dea290` | object loader: relocates pointers then runs six fixup helpers | I |
| `0x7000dea578` | empty vtable slot 3: 4-byte body, no operations at all | I |
| `0x7000dea57c` | allocates and fills a "`Texture`" option object from a caller string: strncpy, strchr for the sep... | C |
| `0x7000dea814` | bounds-checks index against `+0x6a` and returns `0x98`-byte record | I |
| `0x7000dea860` | computes record index from pointer minus base `+0x10` over `0x98` | I |
| `0x7000dea884` | returns address of 16-byte record from table `+0x30` into `x2` | I |
| `0x7000dea8c8` | returns 16-byte record address from the `+0x38` table | I |
| `0x7000dea90c` | bounds check then tail-calls `f_7000de9e00` on record `+0x30` | I |
| `0x7000dea940` | returns 16-byte record address from the `+0x40` table | I |
| `0x7000dea984` | returns 32-byte record address from the `+0x48` table | I |
| `0x7000dea9cc` | returns 16-byte record address from the `+0x58` table | I |
| `0x7000deaa10` | returns 4-byte record address from the `+0x60` table | I |
| `0x7000deaa60` | finds 32-bit key in `+0x50` table and frees scratch | I |
| `0x7000deaadc` | vtable slot 1: tail-calls free on this | C |
| `0x7000deaae0` | constructor: builds map via `f_7000deb680` and sets vtable `+0x158` | I |
| `0x7000deab18` | vtable slot 0: tail-calls `f_7000deb7ec` with no other work | I |
| `0x7000deab1c` | vtable destructor: calls `f_7000deab18` then frees this | I |
| `0x7000deab40` | forwards to `f_7000dea814` when member `+0x18` is set | I |
| `0x7000deab58` | forwards to `f_7000dea884` when member `+0x18` is set | I |
| `0x7000deab70` | forwards to `f_7000dea8c8` when member `+0x18` is set | I |
| `0x7000deab88` | vtable slot 3: dispatches on a 0..3 index through the `+0x9b4` byte table and calls the sprite-draw... | I |
| `0x7000deac3c` | vtable slot 4: reads the byte at `x29+0x30` and the word at `x29+0x38`, walks the `+0x9b8` table and ta... | I |
| `0x7000deae94` | vtable slot 5: ORs the result of `f_7000decd08` with the `+0x28` flag | I |
| `0x7000deaebc` | vtable slot 7: large update over `f_70008e0510` and `f_70008dc780` | I |
| `0x7000deb228` | vtable slot 9: calls `f_7000deb85c` then switches on the `+0x96` type bits masked with 7 | I |
| `0x7000deb328` | vtable slot 10: handles message type 1, routing through `f_700076bb90`/`f_70005e6b40`/`f_70005a2090` an... | I |
| `0x7000deb550` | lazily creates the object at `+0x288` with operator new | I |
| `0x7000deb5d4` | releases object at `+0x288` through its virtual slot 1 | I |
| `0x7000deb60c` | returns object at `+0x288` through out-param plus non-null flag | I |
| `0x7000deb63c` | same `+0x288` handle getter writing through out-param | I |
| `0x7000deb66c` | constant stub for vtable slot 6: returns the 64-bit value 0 (null) | I |
| `0x7000deb674` | vtable slot 8: returns the low bit of `x1` as a bool | I |
| `0x7000deb680` | constructor: allocates array and copies bounds from `+0x6a` | I |
| `0x7000deb6fc` | constructs an empty record with vtable from `+0x1c0` | I |
| `0x7000deb720` | constructor allocating count from `+0x6a` with operator new[] | I |
| `0x7000deb78c` | destructor freeing the `+0x20` and `+0x8` arrays | I |
| `0x7000deb7ec` | destructor: resets vtable then frees `+0x20` and `+0x8` | I |
| `0x7000deb85c` | vtable slot 4: switches on the `+0x96` type and calls `f_7000de9a84` | I |
| `0x7000deb8e0` | 16-bit setter into table `+0x20` bounded by `+0x6a` | I |
| `0x7000deb900` | 16-bit getter from table `+0x20` bounded by `+0x6a` | I |
| `0x7000deb930` | range-checks `x2` against `+0x6a` then calls `f_7000dea814` | I |
| `0x7000deba10` | range check then bulk write through `f_7000dea814` | I |
| `0x7000debbd0` | range check then bulk update via `f_7000dea814` | I |
| `0x7000debd00` | copies a name with strncpy after the `f_7000dea9cc` lookup | I |
| `0x7000debe60` | vtable slot 2: rejects index `0xffff` then calls `f_7000deaa10` | I |
| `0x7000debf44` | resolves entry at `+0x10` then applies `f_70007454f4` | I |
| `0x7000dec320` | wrapper over `f_7000debf44` with cached register arguments | I |
| `0x7000dec550` | entry writer using 16-bit tables via `f_7000de9b70` and `f_7000de9b94` | I |
| `0x7000dec8a0` | recursive entry copy over the `+0x40` and `+0x48` tables | I |
| `0x7000deca50` | builds the out value at `x1` (zeroed first) from the `+0x18` member and tails `f_7000dec8a0` | I |
| `0x7000decb1c` | keyed lookup via `f_7000deaa60` then `f_70012e8170` and `f_70012e8820` | I |
| `0x7000decc2c` | compares 32-bit key then calls `f_70012e8170` and `f_70012e8820` | I |
| `0x7000decd08` | vtable slot 5: queries `f_7001824b74` with `0x13` and maps result 1..6 | I |
| `0x7000decda4` | vtable slot 2: returns the low bit of `x5` as a bool | I |
| `0x7000decdb0` | transfers `+0x10` into a slot via `f_700055b040` and clears source | I |
| `0x7000dece50` | same transfer helper using `f_700055b040`, clears source slot | I |
| `0x7000decef0` | hash lookup in table `+0x2a0` returning bucket or `+0x28` | I |
| `0x7000ded060` | name normalisation: memset, strncpy then `f_7000dee050` per byte | I |
| `0x7000ded1c0` | maps every byte of the string through `f_7000dee050` | I |
| `0x7000ded210` | hash lookup against the `+0x2c8` table | I |
| `0x7000ded380` | hash lookup at `+0x2a0` followed by a long insert path | I |
| `0x7000ded4e0` | builds "`%s_%s`" asset names into the caller buffer using the `AssetNames`.csv table (`f_7000ded630`)... | C |
| `0x7000ded630` | lazily loads and parses "`$(PLATFORM)/Characters/AssetNames.csv`" into a name table, keyed with atoi | C |
| `0x7000ded940` | copies and normalises a name string with memset and strncpy | I |
| `0x7000deda30` | name copy plus very long bulk path, null-guarded | I |
| `0x7000dedb20` | lazily loads "`$(PLATFORM)/Characters/JzNameOverrides.csv`" to override player names by id | C |
| `0x7000dee050` | maps a byte in `0xc1`..`0xfa` through the "`NAEIOUnaeiou`" accent table to a plain `ASCII` letter | C |
| `0x7000dee0e0` | normalises position names ("`1st Baseman`".."`Reliever`") with strcasecmp/toupper/strcmp and maps... | C |
| `0x7000dee5c8` | guarded singleton accessor for the character-CSV cache at this`+0x100420`, replacing it with free a... | C |
| `0x7000dee9b0` | hash map insert: probes buckets, may grow through `__next_prime` | C |
| `0x7000deed50` | allocates a bucket array of 8-byte entries via `f_700055b040` | I |
| `0x7000deeff0` | second hash map insert growing through `__next_prime` and `f_7000def390` | C |
| `0x7000def390` | allocates the bucket array then tail-calls `f_70000001d0` | I |
| `0x7000def630` | initialises the block at `x19+0x298`: stores two float constants, zeroes `+0x10`/`+0x18`, then tail-cal... | I |
| `0x7000def7b0` | returns the pointer `x0` plus `0xc29` | I |
| `0x7000def7c0` | clamps index to 40, selects table `+0x228` or `+0x370` | I |
| `0x7000def800` | string lookup: selects the base `+0x4b8` or `+0x600` by `x1`&1, loads table`[x0]`, or returns the literal... | C |
| `0x7000def834` | returns `x1` when `x0` is 0, otherwise `x0` plus 2 | I |
| `0x7000def844` | splits a value around 2 into the two out parameters | I |
| `0x7000def868` | reads flag byte at `+0xa2` with `f_70018450e8` fallback | I |
| `0x7000def8c8` | same `+0xa2` flag accessor with `f_70018450e8` fallback | I |
| `0x7000def924` | returns 0; constant stub used by seven callers | I |
| `0x7000def92c` | returns 0; empty virtual stub | H |
| `0x7000def934` | returns 0; empty virtual stub | H |
| `0x7000def93c` | returns 0; empty virtual stub | H |
| `0x7000def944` | returns 0; empty virtual stub | H |
| `0x7000def94c` | returns 0; empty virtual stub | H |
| `0x7000def954` | returns 0; empty virtual stub | H |
| `0x7000def95c` | returns 0; empty virtual stub | H |
| `0x7000def964` | returns 0; empty virtual stub | H |
| `0x7000def96c` | stores `x8+0x758` (an interface pointer) into the first 8 bytes of the object at `x0` | I |
| `0x7000def980` | empty function, 5 lines: prologue and return only (vtable `0x70021d5758` slot 0) | I |
| `0x7000def984` | vtable destructor: calls `f_7000def980` then frees this | I |
| `0x7000def9a8` | unreachable trap stub, 1 `rt_udf` site (vtable `0x700217e1d0` slot 1) | I |
| `0x7000def9b0` | writes a "`NAME=`" record: measures the string with strlen under a `__cxa_guard` and stores the obj... | C |
| `0x7000defe08` | vtable slot 2: forwards to `f_7000df0dd4` with `x1` and `x2` cleared | I |
| `0x7000defe20` | one tail-call thunk to `f_7000defe30`; no other work | I |
| `0x7000defe30` | clears the target via `f_7000defecc`, writes a small header (ST16 `+0x16`, ST64 `+0x18`) and tails f_70... | C |
| `0x7000defea4` | virtual dispatch: calls slot `+0x10` of the object at `[x0]` when non-null, else calls `f_7000df0dd4` w... | I |
| `0x7000defecc` | zeroes the first 8 bytes of the object at `x0` | I |
| `0x7000defed4` | empty function, 5 lines: prologue and return only; no callers | I |
| `0x7000defed8` | large initialiser building records via `f_7000deff40` and `f_7000df0c00` | C |
| `0x7000deff40` | rebuilds the object once `x1` and `[x0]` are non-null; 600+ elided ops ending by zeroing `+0x7ee0`/`+0x7ee8` | C |
| `0x7000df0950` | allocates a string of `x2` over 32 characters via operator new | I |
| `0x7000df0aa0` | scans up to `x2` 32-bit entries of the array at `x0` and returns the matching index, else 0 | I |
| `0x7000df0b20` | copy-constructs a record copying `+0x0`, `+0x8`, `+0x410` and `+0x10` | I |
| `0x7000df0c00` | same record copy including `+0x410` pointer and `+0x10` field | I |
| `0x7000df0cc0` | constructs a tag-5 variant record with payload `x1` | I |
| `0x7000df0ce0` | initialises a descriptor at `x0`: header 6/`0x200000000`, `x1` at `+0x8`, `x2` at `+0x10`, clears `+0x410`, set... | I |
| `0x7000df0d00` | constructs a tag-3 variant record from `x1` and `x2` | I |
| `0x7000df0d20` | constructs a tag-4 variant record from `x1` and `x2` | I |
| `0x7000df0d40` | constructs a tag-5 variant record from `x1` and `x2` | I |
| `0x7000df0d60` | constructs a tag-6 variant record from `x1` and `x2` | I |
| `0x7000df0d7c` | constructs a tag-7 variant record with 8-byte payload | I |
| `0x7000df0d98` | constructs a tag-8 variant record with 8-byte payload | I |
| `0x7000df0db4` | constructs a tag-9 variant record with zero payload | I |
| `0x7000df0dd4` | constructs a tag-1 record with payload `x1` and `x2` | I |
| `0x7000df0df8` | constructs a tag-6 record with 8-byte field at `+0x8` | I |
| `0x7000df0e18` | constructs a tag-7 record from `x1` and `x2` | I |
| `0x7000df0e34` | initialises a descriptor at `x0`: header 8/`0x800000008`, `x1` at `+0x8`, `x2` at `+0x10`, clears `+0x410`, set... | I |
| `0x7000df0e50` | constructs a tag-11 record copying a 32-bit payload | I |
| `0x7000df0e74` | constructs a tag-12 variant record from `x1` and `x2` | I |
| `0x7000df0e90` | constructs a tag-9 variant record with zero payload | I |
| `0x7000df0eb0` | constructs a tag-12 variant record from `x1` and `x2` | I |
| `0x7000df0ed0` | constructs a tag-10 record and copies a small string | I |
| `0x7000df0f50` | constructs a tag-10 record, terminates the copied string | I |
| `0x7000df0fd0` | constructs a record, starts tag 0xa and ends tag 0xb | I |
| `0x7000df1080` | constructs a record ending with the tag 11 value | I |
| `0x7000df1124` | copies a record then strcpys through `+0xaa0` when tag is 11 | I |
| `0x7000df11cc` | strcpy of the `+0xaa0` payload into offset `+0x10` | I |
| `0x7000df1240` | same payload copy, converts the length to float | I |
| `0x7000df12c4` | constructs a tag-5 record with 32-bit payload `x1` | I |
| `0x7000df12e8` | constructs a tag-6 record copying `x1` into `+0x8` | I |
| `0x7000df1308` | payload copy helper returning the byte at `+0x9` | I |
| `0x7000df138c` | second payload copy helper returning the `+0x9` flag | I |
| `0x7000df1410` | payload copy converting the `+0x9` flag to an integer | I |
| `0x7000df1494` | payload copy returning a sign-extended 64-bit value | I |
| `0x7000df151c` | payload copy then returns the 32-bit field at `+0x10` | I |
| `0x7000df1590` | initialises a static record and registers itself at base`+0x6e0` | I |
| `0x7000df15ac` | stores the low byte of `x0` into the global flag byte at `x8+0x6e0` | I |
| `0x7000df15bc` | allocates a zeroed array with operator new[]/memset and fills each entry through `f_7000df1850` und... | I |
| `0x7000df1850` | formats a "`LE%s`" name with snprintf, copies it into a new buffer and stoi-converts it; stores +... | C |
| `0x7000df1b00` | memcpy of a payload shortened by 9 bytes | I |
| `0x7000df1be4` | releases cached buffers, guarded by `__cxa_guard_acquire` | C |
| `0x7000df1d00` | advances the counter at `+0x30` by `x1` when the pointer at `+0x20` is set, returning `x1`, else 0 | I |
| `0x7000df1d30` | memcpy with length `x2` minus 9 then plus 8 | I |
| `0x7000df1e90` | formats a 16-byte key and creates a node via operator new | I |
| `0x7000df2050` | walks the tag table, logging "`DISCARDING UNMAPPED TAG %s`" for tags it cannot map and keeping th... | C |
| `0x7000df241c` | returns the count difference: `LD32[x0+0x30]` minus `LD32[x0+0x20]` | I |
| `0x7000df2430` | compares tag names with strcmp then walks the `+0x20` buffer | C |
| `0x7000df26a8` | three-way switch on `x2` writing `+0x30` from `x1` | I |
| `0x7000df270c` | looks up the "`[DESC]`" entry (kind 4) through `f_7000df1d30` and returns 1 when the result is 0 | C |
| `0x7000df2774` | writes a 4-byte value at `+0xc` via `f_7000df1d30` | I |
| `0x7000df27d4` | looks up the "`[DATA]`" entry (kind 6) through `f_7000df1d30` and returns 1 when the result is 0 | C |
| `0x7000df2810` | returns 1; constant stub with six callers | I |
| `0x7000df2818` | tag writer: strncmp and strncpy feeding `f_7000df2430` | C |
| `0x7000df2a2c` | strncmp over the buffer span from `+0x20` to `+0x30` | C |
| `0x7000df2ab0` | clears many fields from `+0x28` through `+0xb0` | I |
| `0x7000df2b10` | sets vtable from `+0xab0` and releases `+0x58` via `f_70015410b4` | I |
| `0x7000df2b8c` | destructor: calls `f_7000df2b10` then frees the object | I |
| `0x7000df2bb0` | returns `x0+0xaf8`, the address of a member field (accessor used by 55 callers) | I |
| `0x7000df2bbc` | when the `AudioProfile` telemetry gate byte at `x8+0xbe0` is set, prints the string at `x0+0x2ed` with... | C |
| `0x7000df2bdc` | emits the "`PresentationInfo`" telemetry event with `PRES_TYPE`, `FIRST_ITEM_TYPE` and... | C |
| `0x7000df2f1c` | emits the "`PresOptInInfo`" event with `UID_LEAD`, `UID_QUEUED` and `OPTED_IN` fields | C |
| `0x7000df31b0` | emits the "`OsdInGameInfo`" event with `SCREEN_NAME`, `GAME_UUID` and `OSD_SUBMIT_ID` | C |
| `0x7000df346c` | emits the "`CustomizedAudio`" event with `PLAYER_ID`, `TEAM_ID`, `AUDIO_TYPE` and `AUDIO_SLOT` | C |
| `0x7000df36ac` | emits the "`CustomizedAudio`" event carrying `AUDIO_UUID` and `GAME_UUID`, substituting... | C |
| `0x7000df39bc` | looks up global id `0x13` twice, stores low byte at `+0xc` | I |
| `0x7000df3a24` | emits the "`MediaBites`" event with `media_id`, `elapsed_time`, `clip_length` and `was_x_out` | C |
| `0x7000df3bf0` | emits the "`UnlimitedProgramReward`" event with `program_id`, `reward_id` and `stub_amount` | C |
| `0x7000df3eec` | emits the "`StorylineMomentFailedSelection`" event with `moment_id`, `selection` and `group_id` | C |
| `0x7000df41d0` | emits the "`CameraSettingChanged`" event with `game_id`, `game_mode`, `arena_submode` and `inning` | C |
| `0x7000df4810` | emits the "`CRAS_Exit`" event with `StadiumID`, `Parent_StadiumID`, `Stadium_Name` and `Version` | C |
| `0x7000df4ea0` | emits the "`GriefReport`" event with `report_type`, the two user ids, `vault_id` and `stadium_id` | C |
| `0x7000df5154` | emits the "`SwitchInterfaceProfile`" event with `game_id`, `console_interface` and... | C |
| `0x7000df53d0` | emits the "`PitchSuggest`" event with `game_id`, `captain`, `inning`, `role` and `pitch_type` | C |
| `0x7000df5870` | formats the three ids from `x4` as "`[%ld,%ld,%ld]`" into the `team_user_ids` field | C |
| `0x7000df5a04` | reads the coop mode from `f_70008dc780` (`+0xc8`) and stores it as text under the `coop_mode_type` key | C |
| `0x7000df5b60` | emits the "`RTTSQuestEnd`" event with `quest_type`, `quest_reward_type`, `curr_year` and... | C |
| `0x7000df63a0` | shared telemetry emit helper (112 callers): two gate calls, then builds the event through f_70009... | I |
| `0x7000df64d8` | reads `+0xae0` object and sets flags `0x2b0`/`0x2b1` | I |
| `0x7000df6568` | vtable slot 0 dispatcher: switches on the event id between `0x252` and `0x2b1` and tail-calls the mat... | I |
| `0x7000df66c4` | builds a "`FrameRateSummary`" record: allocates `0x2b0` bytes and fills it from the `+0xae0` member | C |
| `0x7000df68c0` | fills a summary record: float at `+0x68`, pointers at `+0x70` | I |
| `0x7000df6a00` | fills a game-start record header: ST32 `+0x8` = `x1`, `+0xc` = `x2`, ST8 `+0x10` = `x3`, zeroes `+0x11`/`+0x18`,... | C |
| `0x7000df6be0` | reads `+0xae0`, sets flags `0x2b0`/`0x2b1`, long telemetry body | I |
| `0x7000df6d2c` | emits the game-start telemetry record with `team_size`, `user_id_captain`, `stadium_id` and the d... | C |
| `0x7000df7b28` | stores `x1` into the 32-bit field at `+0x14` | I |
| `0x7000df7b30` | composes the "`%s%03d%03d%03d`" key with snprintf from a prefix and three numbers | C |
| `0x7000df7d2c` | emits the "`PresentationInfoExit`" event with `GAME_UUID` and `PRES_SUBMIT_COUNT` | C |
| `0x7000df7fc0` | vtable slot 2: builds the game-start option record (`game_mode`, `play_mode`, num_innings, retrom... | C |
| `0x7000df9068` | clears flags `0x2b0` and `0x2b1` via `f_70005e69d0` | I |
| `0x7000df9180` | vtable slot 1: the huge per-pitch plate-appearance record with `plate_appearance_id`,... | C |
| `0x7000dffbf0` | vtable slot 3: emits the fielding record with `position_id`, `throwing_error` and `target_base` | C |

</details>
<details>
<summary><code>0x7000e00000</code> to <code>0x7000e3ffff</code> · 265 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000e003a0` | vtable slot 4: emits the baserunning record with `position_id`, `recievers_position_id` and... | C |
| `0x7000e01530` | rebuilds a string: strlen then memmove inside its buffer | I |
| `0x7000e01680` | tests two predicates then dispatches through `f_7000a3b7e0` | I |
| `0x7000e017f0` | formats three ids as "`[%ld,%ld,%ld]`" into the `opponent_user_ids` field | C |
| `0x7000e01990` | writes the six selected player ids as "`[%d,%d,%d,%d,%d,%d]`" under a `user%d_selected_players` key | C |
| `0x7000e01b60` | writes the `team_user_coop_ratings` triple, sprintf-formatted as "`[%ld,%ld,%ld]`" | C |
| `0x7000e01d00` | writes the `opponent_user_coop_ratings` triple, sprintf-formatted as "`[%ld,%ld,%ld]`" | C |
| `0x7000e01eb0` | writes the `defense_roles` triple as "`[%d,%d,%d]`", reading the count at `+0x8` of the shared object | C |
| `0x7000e02070` | writes the `offense_roles` triple as "`[%d,%d,%d]`" from the array whose count sits at `+0x8` | C |
| `0x7000e02264` | maps the plate-appearance result code to its name (`Strikeout Swinging`, `Intentional Walk`,... | C |
| `0x7000e02550` | emits the "`Dashboard Enter`" record with `screen_name`, `game_time_sec` and `Dashboard_UID` | C |
| `0x7000e02b98` | in-play state record: `game_mode`, `arena_submode`, `plate_appearance_id`, `stadium_id` and... | C |
| `0x7000e03780` | emits the "`OnlineHangRecover`" record with `play_time` and the in-play ids, gated by the `+0xd08`... | C |
| `0x7000e03ea0` | builds the end-of-game summary ("`MblEndOfGameSummary`"/"`EndOfGameSummary`") with... | C |
| `0x7000e077e0` | returns whether global 0 low byte differs from 8 | I |
| `0x7000e07820` | builds the plate-appearance summary ("`MblEndPlateAppearanceSummary`") with `half_inning` and the... | C |
| `0x7000e0f820` | zeroes two output ints then checks two predicates | I |
| `0x7000e0f980` | reads `+0x678` then `+0x9c8`, calls `f_70000b2000` | I |
| `0x7000e0fb10` | the 79 KB game-mode description builder naming modes such as "`HR Derby`", "`Retro Mode`" and "... | C |
| `0x7000e232a0` | vtable slot 585: writes double constants into the block at `+0xbe4` (`+0x50`/`+0x58`) then tails f_7000... | I |
| `0x7000e233f0` | walks a `0x340`-byte table clearing 16-bit fields, then frees | I |
| `0x7000e23460` | vtable slot 586: allocates a `0x30`-byte node and fills it with an achievement line such as "... | C |
| `0x7000e23ca0` | empty function, 5 lines: prologue and return only; 25 callers treat it as a no-op | I |
| `0x7000e23ca4` | vtable slot 2: loads the constant `0xbbbd0000` and tail-calls `f_70005398c0` | I |
| `0x7000e23cb0` | initialises a `0x24`-byte record: vtable from `+0xb10`, zeroes `+0x8`/`+0x10`/`+0x18`/`+0x20`, then memset of... | I |
| `0x7000e23cd4` | vtable `0x70021d57b0` slot 1 destructor: tail-calls free on this | I |
| `0x7000e23cd8` | unreachable trap stub, 1 `rt_udf` site (vtable `0x70021d57b0` slot 0) | I |
| `0x7000e23ce0` | vtable slot 587: forwards to `f_7000e23cb0` on the sub-object at `+0xfe8` | I |
| `0x7000e23cec` | clears `+0x708`/`+0x728` and tail-calls `f_7000df0950` | I |
| `0x7000e23d40` | one tail-call thunk to `f_7000e23d50`; no other work | I |
| `0x7000e23d50` | vtable slot 588: fills the card-hand block at `+0x890` with `HAND_SIZE`, `HAND_MOMENTUM` and... | C |
| `0x7000e24700` | scene setup: `f_7000df0e34`, `f_7000df0aa0`, then indirect dispatch | I |
| `0x7000e2594c` | bounds-checks `x1`<=3 then indexes the `+0xbc0` table | I |
| `0x7000e25bb0` | indexes the `+0xbc4` table by an 8-bit key in the `+0x140` block | I |
| `0x7000e25d40` | copies the `+0x40` buffer of `+0x38` bytes into a new[] block | I |
| `0x7000e25fe0` | switches on `x2` values `0x4b`/`0x3e`/`0x3d` over the `+0x140` block | I |
| `0x7000e26134` | calls `f_7000a1bbb4` and `f_7000e26460`, tests a returned bit | I |
| `0x7000e261f8` | reads the `+0x928` object, calls `f_70003461e4`, selects `0x1d` or `0x1e` | I |
| `0x7000e26460` | reads the `+0xfd0` pointer, calls `f_7000a6d050` | I |
| `0x7000e265b0` | checks byte `+0x1169` then queries `f_70009b69f8` | I |
| `0x7000e26604` | fills a record from `+0x14` to `+0x98` with defaults | I |
| `0x7000e26690` | destructor: frees the `+0x58` list, tail `f_7000dc8610` | I |
| `0x7000e268ac` | deleting destructor: `f_7000e26690` then free | I |
| `0x7000e268d0` | card-select screen slot 2: drives the "CARDSELECT SCREEN ACTIVE" path through the `+0x98` selection... | C |
| `0x7000e26de8` | compares `f_7000819fc8` 16-bit result with the key at `+0x14` | I |
| `0x7000e26e3c` | returns 1 unless the 32-bit field at `+0x18` equals -1 | I |
| `0x7000e26e4c` | stores `f_7000819fc8` low 16 bits at `+0x14` | I |
| `0x7000e26e80` | compares the key with `+0x38` and scans the `+0x40` buffer | I |
| `0x7000e26eec` | stores 5 into the 64-bit field at `+0xc` and returns 0 | I |
| `0x7000e26efc` | calls `f_7000a46f28` and `f_7000346090`, ends in `f_7000e28640` | I |
| `0x7000e27020` | validates `+0x14` and `+0x38` then stores mode 5 at `+0x10` | I |
| `0x7000e27060` | stores 5 into the 32-bit field at `+0x10` and returns 0 | I |
| `0x7000e27070` | sets mode 6 and clears byte `+0x35` of the `+0xac8` object | I |
| `0x7000e2709c` | returns the 32-bit field at `+0x8c` | I |
| `0x7000e270a4` | clamps the `+0x88`/`+0x8c` counter pair | I |
| `0x7000e270d4` | returns the 32-bit field at `+0x88` | I |
| `0x7000e270dc` | compares the two ints at `+0x28` and `+0x2c` | I |
| `0x7000e270f4` | decrements the `+0x2c` counter when it is nonzero | I |
| `0x7000e2710c` | increments the `+0x2c` counter up to 9 | I |
| `0x7000e27128` | returns the byte at `+0xa` | I |
| `0x7000e27130` | vtable slot 3: passes the `+0x98` object and its `+0xa0` member to `f_700089ac04` when non-null | I |
| `0x7000e27148` | sets state 2 at `+0xc` and `+0x14`, calls `f_7000e27ba0` | I |
| `0x7000e27290` | dumps the board delta report, printing "`DELTA INFORMATION FOR: %s`" and "... | C |
| `0x7000e27ba0` | clears the `+0x58` list, frees entries, calls `f_7000d1cd98` | I |
| `0x7000e28210` | resets the header to `0x01000100` and frees the `+0x58` list | I |
| `0x7000e2832c` | sets state 3 on the `+0x98` object, tail `f_700089d4e0` | I |
| `0x7000e28368` | vtable slot 14: prints the string at `x0+0x835` with puts | C |
| `0x7000e28374` | empty function, 5 lines: prologue and return only (vtable `0x70021d57d8` slot 15) | I |
| `0x7000e28378` | vtable slot 6: forwards through virtual slot `+0x68` of the object's vtable | I |
| `0x7000e28384` | vtable slot 13: range-checks the value at `+0xc` (minus 5), stores it back and tail-calls `f_700089d`... | C |
| `0x7000e283d0` | validates the three ints at `+0x8`, `+0x10`, `+0x18` | I |
| `0x7000e28640` | copies a `0x148`-stride array into a new[] block, then dispatches | I |
| `0x7000e28b58` | vtable `0x70021d5868` slot 1 destructor: tail-calls free on this | I |
| `0x7000e28b5c` | empty function, 5 lines: prologue and return only (vtable `0x70021d5868` slot 4) | I |
| `0x7000e28b60` | empty function, 5 lines: prologue and return only (vtable `0x70021d5868` slot 5) | I |
| `0x7000e28b64` | vtable slot 1: runs `f_700088feb8` and then tail-calls `f_70008b8530` | I |
| `0x7000e28b88` | vtable slot 2: dispatches the member function pointer at `+0x10` with the this-adjustment at `+0x20` | I |
| `0x7000e28ba4` | stores a pointer at `+0x958` and fills `+0x16`/`+0x36`/`+0x38` | I |
| `0x7000e28bd8` | sets the payoff fields at `+0x1c`/`+0x20` then requests the "`ACT_MOMENT_PAYOFF`" animation through f... | C |
| `0x7000e28c1c` | clears the `+0x20` flag, writes `+0x1c` and plays the "`ACT_PAYOFF_OUT`" animation via `f_700089d4e0` | C |
| `0x7000e28c50` | one tail-call thunk to `f_7000e28c60`; no other work | I |
| `0x7000e28c60` | vtable slot 589: writes the "`PLAYER_ON_BASE`" record into the `+0x300` buffer (flags at `+0x16`/`+0x3`... | C |
| `0x7000e28cb0` | resets via `f_7000df0e34`/`f_7000df0aa0` then calls `f_7000339338` | I |
| `0x7000e28e24` | zeroes `+0x300`/`+0x3a0` and installs two pointers from `f_700178d8a0` | I |
| `0x7000e28e60` | `PresEngineBase` slot 0: a bare tail-call to `f_700178dea8` | C |
| `0x7000e28e64` | adjusts this by `-0x8` and tail-calls `f_7000e28e60` | I |
| `0x7000e28e6c` | unreachable trap stub, 1 `rt_udf` site (vtable `0x70021d58f0` slot 1) | I |
| `0x7000e28e70` | unreachable trap stub, 1 `rt_udf` site (vtable `0x70021d6000` slot 1) | I |
| `0x7000e28e74` | lazily loads the presentation data files (SPresData.spf / SPresData_PlayGo.spf) once, behind a __... | C |
| `0x7000e28f3c` | virtual call slot `+0x6b0`, result stored at `+0x78` | I |
| `0x7000e290c4` | vtable slot 209: dispatches virtual slot `+0x18` of the `+0xa0` object when it exists | I |
| `0x7000e290dc` | allocates a large object, passes it to `f_7001793608` | I |
| `0x7000e2910c` | releases the `+0xa8` and `+0xc0` objects through `f_70018c3290` | I |
| `0x7000e29148` | if `+0x90` is set, allocates `0x40` bytes and initialises it | I |
| `0x7000e29224` | destroys the `+0x78` object, clears the pointer, frees buffers | I |
| `0x7000e29354` | vtable slot 164: switches on the byte at `[x0+0xf0]`+0 (== 0xc), dispatches one virtual call and ta... | I |
| `0x7000e29450` | vtable slot 178: clamps `x3` against `LD8[x1]` and walks the structure calling `f_70018c16b0` and f_700... | I |
| `0x7000e29574` | vtable slot 177: builds the `0x881` mask from the byte at `[x1]` and dispatches virtual slot `+0x6e8` w... | I |
| `0x7000e29598` | vtable slot 206: passes `LD8[x1+0x8]` minus `LD16[x1+0x24]` through virtual slot `+0x590` with `x2`/`x4` ze... | I |
| `0x7000e29620` | virtual call `+0x6f8`, then resets the `+0x3a0` object | I |
| `0x7000e29680` | vtable slot 153: reads the signed byte at `+0x202` of the `f_70008dc780` singleton and passes it to f... | I |
| `0x7000e296d0` | vtable slot 55: loops `0x21` items, looking each up through `f_70017651d0`/`f_700176629c` and tail-call... | I |
| `0x7000e29930` | vtable slot 56: queries `f_7000d1e798`/`f_7000d1e7b8` on entry and resolves the result through the 23... | I |
| `0x7000e29ce4` | empty function, 5 lines: prologue and return only (vtable `0x70021d58f0` slot 92) | I |
| `0x7000e29ce8` | allocates `0x88` bytes with `f_7001a407a8` after a virtual call at `+0x2e0`, reads `+0xbc` and returns vi... | I |
| `0x7000e29e4c` | vtable slot 199: calls `f_7000897d38` on the `+0x3a0` member with four zero arguments | I |
| `0x7000e29e64` | vtable slot 2 (`0x70021d6000`): calls `f_7000897d38` on the `+0x398` member with four zero arguments | I |
| `0x7000e29e7c` | vtable slot 5: a bare tail-call to `f_700178df58` | I |
| `0x7000e29e80` | empty function, 5 lines: prologue and return only (vtable `0x70021d58f0` slot 61) | I |
| `0x7000e29e84` | empty function, 5 lines: prologue and return only (vtable `0x70021d58f0` slot 115) | I |
| `0x7000e29e88` | empty function, 5 lines: prologue and return only (vtable `0x70021d58f0` slot 116) | I |
| `0x7000e29e8c` | returns 0; constant stub at slot 0 of the vtable `0x70021d5fa0` | I |
| `0x7000e29e94` | returns 0; constant stub at slot 1 of the vtable `0x70021d5fa0` | I |
| `0x7000e29e9c` | returns 0; constant stub at slot 2 of the vtable `0x70021d5fa0` | I |
| `0x7000e29ea4` | returns 0; constant stub at slot 3 of the vtable `0x70021d5fa0` | I |
| `0x7000e29eac` | returns 0 from slot 4 with three unreachable trap sites in the 10-line body | I |
| `0x7000e29ec0` | copies a struct from `x1` into `x0` using operator new[] | I |
| `0x7000e2a150` | builds a large structure with operator new[] and `f_700056e7a0` | I |
| `0x7000e2aac0` | large geometry routine calling `f_7000e2b8a0` and `f_70013ed5fc` | I |
| `0x7000e2b8a0` | vector float math: subtract then two fused multiply-adds | I |
| `0x7000e2ba34` | returns the pointer at `+0x9a8` through `x0` | I |
| `0x7000e2ba60` | caches the `+0xb28` object at *`x19` and sets flag 1 | I |
| `0x7000e2bb40` | clears the `+0x5e0` pointer, clears flag 1, tail `f_7000d1b8d8` | I |
| `0x7000e2bc04` | deleting destructor: `f_7000e2bb40` then free | I |
| `0x7000e2bc28` | vtable slot 7: gated by `f_70000a7430` and `f_7000d1e2bc`, then runs the pitcher-change bookkeeping (... | I |
| `0x7000e2be18` | vtable slot 20: calls virtual slot `+0xf8` of the `+0x688` object with `x1` = 1 and returns the boolean | I |
| `0x7000e2be90` | vtable slot 22: dispatches virtual slot `+0x100` of the `+0x688` object, then calls `f_70000b71cc` | I |
| `0x7000e2bf00` | vtable slot 24: returns `f_7000239478`'s flag, or (when that is false) the low bit of `f_70000b7014` | I |
| `0x7000e2bf48` | vtable slot 25: dispatches virtual slot `+0x120` of the `+0x688` object, then follows up with f_70000... | I |
| `0x7000e2c078` | vtable slot 27: dispatches virtual slot `+0x100` on the `+0xb70` object and returns the inverted result | I |
| `0x7000e2c0d0` | vtable slot 28: returns the inverse of `f_70000aa6c0`'s boolean | I |
| `0x7000e2c0ec` | vtable slot 29: returns the inverse of `f_70000aa6c0`'s boolean | I |
| `0x7000e2c108` | vtable slot 38: forwards to virtual slot `+0x128` of the `+0xb70` object | I |
| `0x7000e2c120` | vtable slot 9: dispatches virtual slot `+0x120` of the `+0x688` object with `x1`, then calls `f_70000b7698` | I |
| `0x7000e2c1f4` | vtable slot 43: dispatches virtual slot `+0x120` of the `+0x688` object, then calls `f_70000b7224` and... | I |
| `0x7000e2c264` | vtable slot 44: virtual slot `+0x48` check, else calls `f_70000b7224` on [this+8]`+0x58` and returns 1 | I |
| `0x7000e2c2b4` | vtable slot 39: calls `f_70000b727c` on [this+8]`+0x58` and returns its inverse | I |
| `0x7000e2c2d8` | vtable slot 42: dispatches virtual slot `+0x108` of the `+0xab0` object and returns 0 or 1 | I |
| `0x7000e2c340` | resets five subsystems from `f_7000d81dd8` through `f_70017b6a44` | I |
| `0x7000e2c3a0` | vtable slot 19: fast-forward bullpen fix-up that logs "Pitcher %s was removed from the bullpen" a... | C |
| `0x7000e2ca0c` | reads the `+0x6f8` manager, calls `f_7000d83330` and virtual `+0x100` | I |
| `0x7000e2ce0c` | vtable slot 47: dispatches virtual slot `+0x80` with `x1` = 5, then `f_700108e2e8` and another virtual... | I |
| `0x7000e2ce60` | guards on the `+0xad0` object then calls `f_70010e6780` | I |
| `0x7000e2d090` | gated by `f_70000a8ef0`, drives `f_7000427f28` and `f_7000428390` | I |
| `0x7000e2d700` | gated by `f_70000a8ef0`, calls `f_7000427f28` and `f_70004272f4` | I |
| `0x7000e2da50` | scene build: `f_70001db950`, `f_70001e3f98`, clears flag `0x2a2` | I |
| `0x7000e2e148` | vtable slot 48: three `f_70005e6830` calls on the `+0xb30` member (ids 1, `0x13e` and a third), the las... | I |
| `0x7000e2e208` | switch on the event id (`0x214`/`0x13e`/`0x13f`/...): dispatches `f_7000e2d090` or `f_7000e2da50` and tails... | I |
| `0x7000e2e31c` | vtable slot 49: calls `f_70005e69d0` for ids 1, `0x13e` and `0x2a2` on the `+0xb30` member | I |
| `0x7000e2e3b8` | constructs two sub-objects of `0x40` and `0x38` bytes at `+0x80` | I |
| `0x7000e2e4b0` | large vtable handler querying id `0x13`, calls `f_7000a47490` | I |
| `0x7000e2eadc` | `MainSystem` slot 17: initialises the subsystems by calling `f_7000d4eaf4`, `f_7000ed2780` and `f_7000ed`... | I |
| `0x7000e2ec20` | `MainSystem` slot 52: queries `f_7001824b74`(`0x13`), runs the `f_70017a0b4c`/`f_70017a0b78` setup and a fi... | I |
| `0x7000e2ef50` | `MainSystem` slot 59: runs `f_7000ed2194`, then `f_7000d87c90`, then tails `f_7000f20908` | I |
| `0x7000e2ef68` | `MainSystem` slot 58: when the flag at `[x8+0x408]` is set, builds a `0x48`-byte object and refreshes s... | I |
| `0x7000e2f2dc` | `MainSystem` slot 12 "`Enter Game Loop`": sets up and enters the main loop through `f_70005398c0`/f_7... | C |
| `0x7000e2f3e4` | `MainSystem` slot 61: when `f_70000a74f0` passes, calls `f_7000a4a58c` on the `+0xa98` member | I |
| `0x7000e2f418` | `MainSystem` slot 62: when `f_70009b6a1c` returns an object whose `+0x1a9` byte is set, takes the insta... | C |
| `0x7000e2f6a0` | `MainSystem` slot 57: when the byte at `[x8+0xb70]+0x5a` is set, tails `f_7000ecbb50` | I |
| `0x7000e2f6d0` | `MainSystem` slot 14 "`Exit Game Loop`": writes the loop-exit message through the guarded log strea... | C |
| `0x7000e2f77c` | `MainSystem` slot 44: dumps the pitcher scores as "`StarterSubScore: %d`" and "... | C |
| `0x7000e2fa84` | `MainSystem` slot 47: runs `f_7000d51364` and `f_7000e637e4` and, when the `+0x408` pointer exists, passe... | I |
| `0x7000e2faf0` | appends a `0x20`-byte entry to the `+0xb58` vector | I |
| `0x7000e2fc20` | stores `x19` into a byte field when `x2` is 6 or 1 | I |
| `0x7000e2fcb0` | memmoves entries out of the `+0x408` table | I |
| `0x7000e2fd78` | deleting destructor: `f_7000d4cd4c` then free | I |
| `0x7000e2fd9c` | `MainSystem` slot 2: returns the literal "`GAME`" at `x0+0x431` | C |
| `0x7000e2fda8` | vtable slot 1: calls `f_7001541118` on this and returns | I |
| `0x7000e2fdcc` | vtable slot 2: dispatches the member function pointer at `+0x8` with the this-adjustment at `+0x18` | I |
| `0x7000e2fde8` | vtable slot 3: allocates a `0x20`-byte object with `f_7001541064` and copies the `+0x400`/`+0x410` block... | I |
| `0x7000e2fe2c` | vtable slot 4: compares the `+0x8` and `+0x10` fields of the two objects and returns the equality result | I |
| `0x7000e2fe6c` | returns the pointer stored at `x8+0x228` | I |
| `0x7000e2fe7c` | memsets a `0x5b0` record and installs the default slot names | I |
| `0x7000e2ff6c` | gameplay event slot 2: fetches the `+0x728` game context with `f_7000dcfcd4` and gates on `f_7000d1f99`... | I |
| `0x7000e30068` | mode setup: clears `+0x42a`, runs `f_7000dcfcd4` chain, sets state 9 | I |
| `0x7000e3127c` | logs the active game mode ("`[MODE: EXHIBITION]`"/"`[MODE: SEASON]`"/"`[MODE: RTTS]`") and runs t... | C |
| `0x7000e32088` | gameplay event slot 4: mode dispatch that logs "`[MODE: EXHIBITION]`" and jumps into the mode vta... | C |
| `0x7000e32230` | half-inning start handler: clears the event buffer ("`[Half Inning Start: Cleared Event Buffer]`"... | C |
| `0x7000e326b0` | game pause handler: stores the thread value from `f_70003e9f70` at `+0x258` and dispatches virtual sl... | C |
| `0x7000e32710` | game resume handler for event ids `0xdd`/`0x135`: refreshes the thread value and clears the `+0x41e` flag | C |
| `0x7000e327e4` | moments-mode start handler: logs "`[MOMENTS MODE START]`" and stores the virtual `+0xc8` result at... | C |
| `0x7000e32864` | pitch-selected handler: copies the pitch id into `+0x2cc` and `+0x70`, sets `+0x46a` and clears the pos... | C |
| `0x7000e3298c` | inverts the virtual `+0xc8` test, calls `f_7000dd2674` | I |
| `0x7000e32b80` | large handler gated by the byte at `+0x418`: copies state with memmove and tails `f_70003d3e5c` | I |
| `0x7000e3307c` | switch on `x0` in `0x69`..`0x6f` stores 2 or 0 at `+0x190` | I |
| `0x7000e33150` | virtual `+0xc8` test then `f_700184ac24` and `f_70000c1230` | I |
| `0x7000e333b4` | ball-bounce handler: when the sign bit at `+0x1c` is set, bumps the bounce counters and stops the e... | C |
| `0x7000e33588` | guards `+0x416`, tests `+0x84` plus 2, clears `+0x514` | I |
| `0x7000e33768` | reads the `+0x688` object, stores `+0x3da` and state `+0x240` | I |
| `0x7000e33a9c` | sets the 32-bit field at `+0x240` of the object at `x2` to 2 | I |
| `0x7000e33aa8` | guards `+0x416`/`+0x394`, calls `f_7000e359e0`, dispatches virtual `+0x1e8` | I |
| `0x7000e33bb8` | passes a `+0x68` flag comparison to `f_700181c83c` | I |
| `0x7000e33c34` | virtual `+0x70` then `f_7000e43584`/`f_7000e43678`, tail `f_70003e1ef4` | I |
| `0x7000e33cc4` | writes state 2 at `+0x8`, clears the `+0x4c0` pointer and tails `f_70003e1ef4` with the "... | C |
| `0x7000e33d00` | join-in-progress handler: sets `+0x3d2` and clears the script phrases ("... | C |
| `0x7000e34348` | fast-forward handler for ids `0x25a`/`0x25c`: clears the event buffer and issues the manual audio sto... | C |
| `0x7000e34440` | fast-forward runner: prints "`FF Mode: %s`" and drives the FF sequence through `f_70003e93f0`/f_700... | C |
| `0x7000e34a90` | fast-forward screen handler: on event 1 stops the FF screen ("`[FastForwardScreenHandler: Stop]`"... | C |
| `0x7000e34b60` | pitcher-warmup handler: when `+0x2f4` equals 1, clears the event buffer and tails `f_70003e1ef4` | C |
| `0x7000e34ba4` | copies `+0x28` to `+0x2e60` and sets two flag bytes | I |
| `0x7000e34bb8` | sets the byte flag at `+0x45a` of the object at `x2` to 1 | I |
| `0x7000e34bc4` | on `x0`==`0x184` copies 24 bytes into `+0x2f0c` | I |
| `0x7000e34c0c` | hit-by-pitch handler: builds the award path with `f_7000dd2674`/`f_700181c83c` and records the "... | C |
| `0x7000e35050` | clears the conversation follow-up list ("`[Cleared Conversation Follow Ups]`") after `f_70003d5970`... | C |
| `0x7000e353d0` | batter intro handler: when the byte at `+0x488` is set, clears the event buffer ("... | C |
| `0x7000e35964` | sets the 32-bit field at `+0x20` of the object at `x2` to 1 | I |
| `0x7000e35970` | clears `+0x20`, `+0x378`, `+0x471`, `+0x5a0` and seeds `+0x3514` | I |
| `0x7000e35990` | tests state `+0x8` against 0xd, sets `+0x43f` and `+0x9c` | I |
| `0x7000e359e0` | hit-prediction handler naming "`HitPredictFoulReact`"/"`HitPredictFairBallRISP`" that runs the ba... | C |
| `0x7000e36664` | sets the byte flag at `+0x43f` of the object at `x2` to 1 | I |
| `0x7000e36670` | sets the 32-bit field at `+0x9c` of the object at `x2` to 4 | I |
| `0x7000e3667c` | event handler for codes 0..8, calls `f_7000dd36f0` | I |
| `0x7000e36e00` | empty function, 5 lines: prologue and return only | I |
| `0x7000e36e04` | sets `+0x168` for codes `0x2c1`/`0x2c2`, tail `f_7000e46e50` | I |
| `0x7000e36e20` | end-of-game handler: clamps the event code (1..`0x3d`) and tails `f_7000e46e50` with the "... | C |
| `0x7000e36f28` | switch on the `x1` codes 1..3, calls `f_700032a000` | I |
| `0x7000e37038` | tests `+0x68` and 3.0f, calls `f_7000206020` | I |
| `0x7000e37224` | runner-touched-base handler: reads the base index at `+0x4`/`+0x8` and records the "... | C |
| `0x7000e37630` | baserunning result dispatcher settling "`BaseResultHandler`"/"`PickoffStealResult`"/"... | C |
| `0x7000e38b10` | reads `+0x660`, calls `f_70000c1230`(7) then `f_700032a000` | I |
| `0x7000e38cd4` | stores `f_70000a9420`(1) at `+0x67c`, calls `f_7000e45384` | I |
| `0x7000e38df4` | fills a 4-entry table at `+0x1588` from `x1+0x10` | I |
| `0x7000e38f14` | sets `+0x1fc` from code `0x1f`..`0x21` and a flag byte | I |
| `0x7000e38f60` | clears flag bytes `+0x3f3`, `+0x3f5`, `+0x449`, `+0x490`, `+0x491` | I |
| `0x7000e39050` | play handler clearing `+0x114` and calling `f_700032a000` | I |
| `0x7000e39b60` | branches on `f_70000aa500`, else dispatches virtual `+0x318` | I |
| `0x7000e39d18` | thunk that dispatches virtual slot `+0x140` of the object at `[x2]` | I |
| `0x7000e39d28` | end-game: when the state at `+0x8` is at most 0xf, sets it to `0x10` and tails `f_70003e1ef4` with the... | C |
| `0x7000e39d6c` | commercial-break handler: when the fade flag at `+0x13` is clear, clears the event buffer and sets... | C |
| `0x7000e39df4` | indexes the `+0x720` table by byte `+0xa` into `+0x1e4` | I |
| `0x7000e39e3c` | throw-release handler: records "`ThrowReleasedHandler`" and updates the throw and fielding state | C |
| `0x7000e3ab70` | switch on `x1+0x14` values 0..8, calls `f_7001657330` | I |
| `0x7000e3b1c0` | sets `+0x3f6`/`+0x3f7` then reads `f_70016703f0` result `+0x8` | I |
| `0x7000e3b208` | fly-out handler: when `+0x416` is set it clears `+0x474` and stops the fly-out sequence ("... | C |
| `0x7000e3b660` | ball-fielded handler: dispatches on the result code (<=8) and records "`BallFieldedHandler`" with... | C |
| `0x7000e3bf00` | sets `+0x491` or `+0x2e44` from the `+0x4` byte of `x1` | I |
| `0x7000e3bf58` | stores `f_7000e462cc` result at `+0xec`, compares `f_7000e465cc` with 4 | I |
| `0x7000e3c070` | gates on `+0x3e0`/`+0x409` and `x0`==`0xfc`, then table index | I |
| `0x7000e3c0d4` | fielder-missed-catch handler: on event 1 clears the event buffer and stops the sequence ("... | C |
| `0x7000e3ccf0` | copies three fields to `+0x3cc`/`+0x2e44`/`+0x2e48`, picks 6 or `0x28` | I |
| `0x7000e3cd98` | empty function, 5 lines: prologue and return only | I |
| `0x7000e3cd9c` | ball-deflected event handler: clears the event buffer, fires the stop cue and runs the dive/glove... | C |
| `0x7000e3d404` | reads the `+0x394` object `+0x5b0` field, calls `f_700032a000` | I |
| `0x7000e3d474` | tests `+0x4`==1 and `+0x30`==`0x15`, sets `+0x3f8` | I |
| `0x7000e3d4e8` | sets the byte at `+0x3f8` of `x2` to 1; one-store flag setter | I |
| `0x7000e3d4f4` | guards `+0x3f5`, calls `f_7000e45140`, dispatches virtual `+0x390` | I |
| `0x7000e3d68c` | guards `+0x485`/`+0x394`, reads `+0x470`, calls `f_7000dd36f0` | I |
| `0x7000e3d830` | homerun handler: builds the homerun message with sprintf/strncpy into the buffer at `x2+0x415` | C |
| `0x7000e3dc40` | checks `+0x416` and `+0x402` then clears `+0x416` | I |
| `0x7000e3dc70` | pitcher pre-pitch handler: strncpy's the handler name, then dispatches the vtable method at `+0xf8` | C |
| `0x7000e3dd74` | pitch event router: clears the PBP batter intro on pitch trigger and the post-pitch buffer on pit... | C |
| `0x7000e3e1bc` | large handler: `f_700181c83c` guard, `f_7000ed2780`, virtual `+0x80` | I |
| `0x7000e3e530` | clears the conversation follow-up buffer (`0x98` bytes) and a `0x21`-byte buffer, then tail-dispatche... | C |
| `0x7000e3e5a4` | post-pitch entry: flushes the conversation follow-up buffer and dispatches the play-result handlers | C |
| `0x7000e3f100` | conversation update: loads the 32-bit value at `x1+0x4`, seeds 4.0 and 8.0 floats and tail-dispatch... | C |
| `0x7000e3f3f8` | sets `+0x47f`=1, calls `f_7000ddd4a4` and `f_7000ddbbb8` | I |
| `0x7000e3f69c` | tests `+0x310`==0xb, copies the `+0x331` byte to `+0x45c` | I |
| `0x7000e3f6f4` | tests state `+0x8`==0xe then sets `+0x416` | I |
| `0x7000e3f774` | virtual `+0x130` then `f_7000d16568` and `f_7000d19630` | I |
| `0x7000e3f8c4` | on flag `x1` copies `+0x68` into `+0x114`, calls `f_7000ddb020` | I |
| `0x7000e3f94c` | switches on *`x1` equalling 3 or 5, calls `f_7000dcd510` | I |
| `0x7000e3f9f4` | increments one of two `+0x658` counters, sets `+0x404` | I |
| `0x7000e3fa2c` | virtual `+0xf0` then tests the result against 4 | I |
| `0x7000e3fb14` | copies `x1` into `+0x328` and one of the `+0x730` counters | I |
| `0x7000e3fb30` | large event handler testing `x0`==`0x167`, calls `f_7000dd2674` | I |

</details>
<details>
<summary><code>0x7000e40000</code> to <code>0x7000e7ffff</code> · 506 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000e404e4` | marks a `+0x780` table slot when the `x1` flags allow | I |
| `0x7000e40550` | compares the `+0x780` counter with `x1+0x10`, dispatches `+0x3e0` | I |
| `0x7000e40588` | empty function, 5 lines: prologue and return only (4-byte body) | I |
| `0x7000e4058c` | thunk: loads the vtable from `LD64[x2]` and tail-calls the virtual at offset `+0x3e0` | I |
| `0x7000e4059c` | stores `x1` into `+0x17c`/`+0x180` for events `0x2a8`/`0x2a9` | I |
| `0x7000e405c4` | on `x1+0x10`==7 clears `+0x416` and sets `+0x486` | I |
| `0x7000e405e0` | uses the `+0x68` flag, calls `f_70002803f0` and `f_700028f184` | I |
| `0x7000e406e8` | sets `+0x3d0` from an `x1` byte, dispatches virtual `+0x3f0` | I |
| `0x7000e406fc` | empty function, 5 lines: prologue and return only; no fields read or written | I |
| `0x7000e40700` | thunk that tail-calls the virtual at vtable offset `+0x3f0` with `x1` = `x0` | I |
| `0x7000e4071c` | copies `x1+0xc` into `+0x2b4` behind two flag tests | I |
| `0x7000e4075c` | thunk passing the two words loaded from `x1` to the virtual at vtable offset `+0x3c0` | I |
| `0x7000e4077c` | thunk forwarding the pointer at `x1`+0 and the 32-bit field at `x1+0x8` to the virtual at `+0x3c8` | I |
| `0x7000e407a0` | thunk forwarding `x1`'s first word to the virtual at vtable offset `+0x3d0` | I |
| `0x7000e407c0` | thunk forwarding `x1`'s first word to the virtual at vtable offset `+0x3d8` | I |
| `0x7000e407e0` | quick-time-event start: if the object at `+0x2d8` exists, compares its elapsed time with 2.0 and co... | C |
| `0x7000e40880` | copies the `x1` value into `+0x2f58` when its flag is set | I |
| `0x7000e40894` | copies `+0x520` to `+0x524` and reads `+0x240` | I |
| `0x7000e40908` | walks `+0xb40` to the `+0xc0` object `+0x32c`, dispatches `+0x268` | I |
| `0x7000e4097c` | checks two flag bytes then calls `f_7000dcd510` via `+0x960` | I |
| `0x7000e409c8` | on `x1+0x8`==1 clears the `+0x3514` counter, tail `f_70003e5444` | I |
| `0x7000e40a14` | vtable slot 3 of `0x70021d6448`: event pump that checks the `+0x728` sub-object and tail-calls f_7000... | I |
| `0x7000e41550` | returns 0; empty vtable slot 11 override (7 lines, 8-byte body) | I |
| `0x7000e41558` | empty vtable slot 12 stub: 4-byte body, prologue and return only | I |
| `0x7000e4155c` | no-op vtable override, slot 13 of `0x70021d6448`: 5 lines, no loads or stores | I |
| `0x7000e41560` | unimplemented vtable method (slot 14): bare return, nothing read or written | I |
| `0x7000e41564` | empty function for vtable slot 15: 5 generated lines, empty body | I |
| `0x7000e41568` | stub override at slot 16: only the standard prologue/epilogue, no work | I |
| `0x7000e4156c` | empty vtable slot 17 stub: 4-byte body, prologue and return only | I |
| `0x7000e41570` | no-op vtable override, slot 18 of `0x70021d6448`: 5 lines, no loads or stores | I |
| `0x7000e41574` | unimplemented vtable method (slot 19): bare return, nothing read or written | I |
| `0x7000e41578` | empty function for vtable slot 20: 5 generated lines, empty body | I |
| `0x7000e4157c` | stub override at slot 21: only the standard prologue/epilogue, no work | I |
| `0x7000e41580` | empty vtable slot 22 stub: 4-byte body, prologue and return only | I |
| `0x7000e41584` | no-op vtable override, slot 23 of `0x70021d6448`: 5 lines, no loads or stores | I |
| `0x7000e41588` | unimplemented vtable method (slot 24): bare return, nothing read or written | I |
| `0x7000e4158c` | empty function for vtable slot 25: 5 generated lines, empty body | I |
| `0x7000e41590` | stub override at slot 26: only the standard prologue/epilogue, no work | I |
| `0x7000e41594` | empty vtable slot 27 stub: 4-byte body, prologue and return only | I |
| `0x7000e41598` | no-op vtable override, slot 28 of `0x70021d6448`: 5 lines, no loads or stores | I |
| `0x7000e4159c` | unimplemented vtable method (slot 29): bare return, nothing read or written | I |
| `0x7000e415a0` | empty function for vtable slot 30: 5 generated lines, empty body | I |
| `0x7000e415a4` | stub override at slot 31: only the standard prologue/epilogue, no work | I |
| `0x7000e415a8` | empty vtable slot 32 stub: 4-byte body, prologue and return only | I |
| `0x7000e415ac` | no-op vtable override, slot 33 of `0x70021d6448`: 5 lines, no loads or stores | I |
| `0x7000e415b0` | unimplemented vtable method (slot 34): bare return, nothing read or written | I |
| `0x7000e415b4` | empty function for vtable slot 35: 5 generated lines, empty body | I |
| `0x7000e415b8` | stub override at slot 36: only the standard prologue/epilogue, no work | I |
| `0x7000e415bc` | empty vtable slot 37 stub: 4-byte body, prologue and return only | I |
| `0x7000e415c0` | no-op vtable override, slot 38 of `0x70021d6448`: 5 lines, no loads or stores | I |
| `0x7000e415c4` | unimplemented vtable method (slot 39): bare return, nothing read or written | I |
| `0x7000e415c8` | empty function for vtable slot 40: 5 generated lines, empty body | I |
| `0x7000e415cc` | stub override at slot 41: only the standard prologue/epilogue, no work | I |
| `0x7000e415d0` | empty vtable slot 42 stub: 4-byte body, prologue and return only | I |
| `0x7000e415d4` | no-op vtable override, slot 43 of `0x70021d6448`: 5 lines, no loads or stores | I |
| `0x7000e415d8` | unimplemented vtable method (slot 44): bare return, nothing read or written | I |
| `0x7000e415dc` | empty function for vtable slot 45: 5 generated lines, empty body | I |
| `0x7000e415e0` | stub override at slot 46: only the standard prologue/epilogue, no work | I |
| `0x7000e415e4` | empty vtable slot 47 stub: 4-byte body, prologue and return only | I |
| `0x7000e415e8` | no-op vtable override, slot 48 of `0x70021d6448`: 5 lines, no loads or stores | I |
| `0x7000e415ec` | unimplemented vtable method (slot 49): bare return, nothing read or written | I |
| `0x7000e415f0` | empty function for vtable slot 50: 5 generated lines, empty body | I |
| `0x7000e415f4` | stub override at slot 51: only the standard prologue/epilogue, no work | I |
| `0x7000e415f8` | empty vtable slot 52 stub: 4-byte body, prologue and return only | I |
| `0x7000e415fc` | no-op vtable override, slot 53 of `0x70021d6448`: 5 lines, no loads or stores | I |
| `0x7000e41600` | unimplemented vtable method (slot 54): bare return, nothing read or written | I |
| `0x7000e41604` | empty function for vtable slot 55: 5 generated lines, empty body | I |
| `0x7000e41608` | stub override at slot 56: only the standard prologue/epilogue, no work | I |
| `0x7000e4160c` | empty vtable slot 57 stub: 4-byte body, prologue and return only | I |
| `0x7000e41610` | no-op vtable override, slot 58 of `0x70021d6448`: 5 lines, no loads or stores | I |
| `0x7000e41614` | unimplemented vtable method (slot 59): bare return, nothing read or written | I |
| `0x7000e41618` | empty function for vtable slot 60: 5 generated lines, empty body | I |
| `0x7000e4161c` | stub override at slot 61: only the standard prologue/epilogue, no work | I |
| `0x7000e41620` | empty vtable slot 62 stub: 4-byte body, prologue and return only | I |
| `0x7000e41624` | no-op vtable override, slot 63 of `0x70021d6448`: 5 lines, no loads or stores | I |
| `0x7000e41628` | unimplemented vtable method (slot 64): bare return, nothing read or written | I |
| `0x7000e4162c` | empty function for vtable slot 65: 5 generated lines, empty body | I |
| `0x7000e41630` | stub override at slot 66: only the standard prologue/epilogue, no work | I |
| `0x7000e41634` | empty vtable slot 67 stub: 4-byte body, prologue and return only | I |
| `0x7000e41638` | no-op vtable override, slot 68 of `0x70021d6448`: 5 lines, no loads or stores | I |
| `0x7000e4163c` | unimplemented vtable method (slot 69): bare return, nothing read or written | I |
| `0x7000e41640` | empty function for vtable slot 70: 5 generated lines, empty body | I |
| `0x7000e41644` | stub override at slot 71: only the standard prologue/epilogue, no work | I |
| `0x7000e41648` | empty vtable slot 72 stub: 4-byte body, prologue and return only | I |
| `0x7000e4164c` | no-op vtable override, slot 73 of `0x70021d6448`: 5 lines, no loads or stores | I |
| `0x7000e41650` | unimplemented vtable method (slot 74): bare return, nothing read or written | I |
| `0x7000e41654` | empty function for vtable slot 75: 5 generated lines, empty body | I |
| `0x7000e41658` | stub override at slot 76: only the standard prologue/epilogue, no work | I |
| `0x7000e4165c` | empty vtable slot 77 stub: 4-byte body, prologue and return only | I |
| `0x7000e41660` | no-op vtable override, slot 78 of `0x70021d6448`: 5 lines, no loads or stores | I |
| `0x7000e41664` | unimplemented vtable method (slot 79): bare return, nothing read or written | I |
| `0x7000e41668` | empty function for vtable slot 80: 5 generated lines, empty body | I |
| `0x7000e4166c` | stub override at slot 81: only the standard prologue/epilogue, no work | I |
| `0x7000e41670` | empty vtable slot 82 stub: 4-byte body, prologue and return only | I |
| `0x7000e41674` | no-op vtable override, slot 83 of `0x70021d6448`: 5 lines, no loads or stores | I |
| `0x7000e41678` | unimplemented vtable method (slot 84): bare return, nothing read or written | I |
| `0x7000e4167c` | empty function for vtable slot 85: 5 generated lines, empty body | I |
| `0x7000e41680` | stub override at slot 86: only the standard prologue/epilogue, no work | I |
| `0x7000e41684` | empty vtable slot 87 stub: 4-byte body, prologue and return only | I |
| `0x7000e41688` | no-op vtable override, slot 88 of `0x70021d6448`: 5 lines, no loads or stores | I |
| `0x7000e4168c` | unimplemented vtable method (slot 89): bare return, nothing read or written | I |
| `0x7000e41690` | empty function for vtable slot 90: 5 generated lines, empty body | I |
| `0x7000e41694` | stub override at slot 91: only the standard prologue/epilogue, no work | I |
| `0x7000e41698` | empty vtable slot 92 stub: 4-byte body, prologue and return only | I |
| `0x7000e4169c` | no-op vtable override, slot 93 of `0x70021d6448`: 5 lines, no loads or stores | I |
| `0x7000e416a0` | unimplemented vtable method (slot 94): bare return, nothing read or written | I |
| `0x7000e416a4` | empty function for vtable slot 95: 5 generated lines, empty body | I |
| `0x7000e416a8` | stub override at slot 96: only the standard prologue/epilogue, no work | I |
| `0x7000e416ac` | empty vtable slot 97 stub: 4-byte body, prologue and return only | I |
| `0x7000e416b0` | no-op vtable override, slot 98 of `0x70021d6448`: 5 lines, no loads or stores | I |
| `0x7000e416b4` | unimplemented vtable method (slot 99): bare return, nothing read or written | I |
| `0x7000e416b8` | empty function for vtable slot 100: 5 generated lines, empty body | I |
| `0x7000e416bc` | stub override at slot 101: only the standard prologue/epilogue, no work | I |
| `0x7000e416c0` | empty vtable slot 102 stub: 4-byte body, prologue and return only | I |
| `0x7000e416c4` | no-op vtable override, slot 103 of `0x70021d6448`: 5 lines, no loads or stores | I |
| `0x7000e416c8` | unimplemented vtable method (slot 104): bare return, nothing read or written | I |
| `0x7000e416cc` | empty function for vtable slot 105: 5 generated lines, empty body | I |
| `0x7000e416d0` | stub override at slot 106: only the standard prologue/epilogue, no work | I |
| `0x7000e416d4` | empty vtable slot 107 stub: 4-byte body, prologue and return only | I |
| `0x7000e416d8` | no-op vtable override, slot 108 of `0x70021d6448`: 5 lines, no loads or stores | I |
| `0x7000e416dc` | unimplemented vtable method (slot 109): bare return, nothing read or written | I |
| `0x7000e416e0` | empty function for vtable slot 110: 5 generated lines, empty body | I |
| `0x7000e416e4` | stub override at slot 111: only the standard prologue/epilogue, no work | I |
| `0x7000e416e8` | empty vtable slot 112 stub: 4-byte body, prologue and return only | I |
| `0x7000e416ec` | no-op vtable override, slot 113 of `0x70021d6448`: 5 lines, no loads or stores | I |
| `0x7000e416f0` | unimplemented vtable method (slot 114): bare return, nothing read or written | I |
| `0x7000e416f4` | empty function for vtable slot 115: 5 generated lines, empty body | I |
| `0x7000e416f8` | stub override at slot 116: only the standard prologue/epilogue, no work | I |
| `0x7000e416fc` | empty vtable slot 117 stub: 4-byte body, prologue and return only | I |
| `0x7000e41700` | no-op vtable override, slot 118 of `0x70021d6448`: 5 lines, no loads or stores | I |
| `0x7000e41704` | unimplemented vtable method (slot 119): bare return, nothing read or written | I |
| `0x7000e41708` | empty function for vtable slot 120: 5 generated lines, empty body | I |
| `0x7000e4170c` | stub override at slot 121: only the standard prologue/epilogue, no work | I |
| `0x7000e41710` | empty vtable slot 122 stub: 4-byte body, prologue and return only | I |
| `0x7000e41714` | no-op vtable override, slot 123 of `0x70021d6448`: 5 lines, no loads or stores | I |
| `0x7000e41718` | unimplemented vtable method (slot 124): bare return, nothing read or written | I |
| `0x7000e4171c` | empty function for vtable slot 125: 5 generated lines, empty body | I |
| `0x7000e41720` | stub override at slot 126: only the standard prologue/epilogue, no work | I |
| `0x7000e41724` | empty vtable slot 127 stub: 4-byte body, prologue and return only | I |
| `0x7000e41728` | no-op vtable override, slot 128 of `0x70021d6448`: 5 lines, no loads or stores | I |
| `0x7000e4172c` | initialises a record: zeroes `+0x14`..`+0x30`, stores `x8` at `+0x10` | I |
| `0x7000e41754` | returns the smaller of byte `+0x3b4` and 5 | I |
| `0x7000e41780` | queries ids 1 and 2, returns whether they differ | I |
| `0x7000e417c0` | compares the byte flag of global id `0x13` with 6 | I |
| `0x7000e41810` | returns the `+0xc` field when `x1` is at most 1 | I |
| `0x7000e41840` | forwards to `f_70002803f0` then tail-calls `f_7000289458` | I |
| `0x7000e41860` | frees the whole linked list hanging off `+0x10` | I |
| `0x7000e418b4` | virtual `+0x1c0`, then `f_700184afa0` and `f_700183f6e4` | I |
| `0x7000e41a00` | guards byte `+0x41`, resets the buffer through `f_70003e1fcc` | I |
| `0x7000e41ae0` | reads the 16-bit result of `f_7001854000`, calls `f_7000dd2674` | I |
| `0x7000e41d40` | handler on `+0x68` and `+0x660`, calls `f_70001db950` and `f_70001e23d8` | I |
| `0x7000e42684` | returns the low bit of `f_700027c760` only when `f_70002803f0` is set | I |
| `0x7000e426c0` | tests `x1` against a `0x3a`-bit mask, calls `f_700183f6e4` | I |
| `0x7000e42878` | maps `x1` value 0 to 1, 1 to 0, else -2 | I |
| `0x7000e42890` | queries the `+0x18` object for code `0xbb`, calls `f_700066cc70` | I |
| `0x7000e42a5c` | reads the `+0x998` context, calls `f_7000dd61fc` and `f_700066c834` | I |
| `0x7000e42b9c` | clears the conversation follow-up buffer (`0x98`) and the `0x21`-byte buffer, then tail-calls f_70003... | C |
| `0x7000e42bf4` | guards on `f_7000dcfcd4` then calls `f_7000ddb020` and `f_7000ddae9c` | I |
| `0x7000e42c90` | large dispatch routine: walks the `+0x20d8` and `+0x2608` sub-objects and tail-calls `f_70003d3e5c` | I |
| `0x7000e43584` | walks the `+0x698` list, calls `f_700015f5f0` | I |
| `0x7000e43678` | walks the `+0x698` list, calls `f_70001607e8` and `f_7000160810` | I |
| `0x7000e437e8` | clears `+0x40e`, stores `+0x214`, calls `f_7000e42c90` | I |
| `0x7000e43c00` | forwards `x1` and `x2` to virtual slot `+0xf8` | I |
| `0x7000e43cc0` | calls virtual `+0xf8` and clamps the value it returns | I |
| `0x7000e43d54` | guards `+0x3d2`, virtual `+0xc0` then reads byte `+0x12` | I |
| `0x7000e43e40` | tests the sign of the `+0x170` and `+0x11d0` flags | I |
| `0x7000e43f40` | resolves a handle via `f_70018450e8`/`f_7001843da0`, compares with 9 | I |
| `0x7000e44008` | clamps `x1` between `0x44` and `0x6a` | I |
| `0x7000e44024` | returns the `+0x400` byte, or 2 when `+0x40f` is set | I |
| `0x7000e44050` | clears `+0x500` and `+0x42e`, calls `f_70000c1230` with 3 | I |
| `0x7000e440e8` | clears the pointer at `+0x500` and the 16-bit field at `+0x42e` of `x0` | I |
| `0x7000e440f4` | maps `x1` to a small state code, tail-calls `f_7000dd36f0` | I |
| `0x7000e4410c` | thin tail-call wrapper into `f_7000dd36f0`; called from 21 sites | I |
| `0x7000e44110` | initialises a bitmask at `+0x8c`, calls `f_70013f0574` | I |
| `0x7000e443f8` | queries `f_700166a640` and checks the `+0x402` byte | I |
| `0x7000e444b4` | resolves global id 9 then tail-calls `f_70003e86d0` | I |
| `0x7000e444cc` | virtual `+0x208` then compares the returned float | I |
| `0x7000e44570` | guards `+0x42a`, resolves id `0x13`, calls `f_700183aab0` | I |
| `0x7000e4464c` | tests `+0x416`/`+0x402`, calls `f_70005e6b40` and `f_70016703f0` | I |
| `0x7000e448dc` | returns the `+0x13d0` table entry indexed by `x1` | I |
| `0x7000e448f8` | decodes an event word and compares its code with `0x17` | I |
| `0x7000e4494c` | ball-fielded handler selecting `0x18` or `0x15`, calls `f_70000e8814` | I |
| `0x7000e44d70` | tests an event code in the range `0x2b`..`0x2d` | I |
| `0x7000e44de8` | decodes an event word and compares its code with 0 | I |
| `0x7000e44e7c` | reads the `+0x142a` flag table indexed by `x1`, may return 4 | I |
| `0x7000e44f4c` | returns the `+0x720` table entry indexed by `x1` | I |
| `0x7000e44f6c` | tests `+0xc0`==`0x45` and an event code equal to 2 | I |
| `0x7000e44fc0` | guards `+0x479`, calls `f_7000e45238` and `f_70000a9420` | I |
| `0x7000e45140` | returns 1 when the `+0x170` flag is negative | I |
| `0x7000e45238` | compares `+0x16c` with `x1` and then an event code | I |
| `0x7000e45384` | reads the `+0xa60` object `+0xf0` field, calls `f_700143db54` | I |
| `0x7000e454a4` | zeroes `x1` and a float, then tests the `+0x170` flag | I |
| `0x7000e45720` | tests the `+0x13d0` entry against `0x1f` and `0x14` | I |
| `0x7000e45764` | counts `+0x2e74` and walks the `+0x161c` table | I |
| `0x7000e45974` | resolves the `+0xf10` handle via `f_70000c4650`, tail `f_700032a3ac` | I |
| `0x7000e459b0` | uses `f_7000e45764` then `f_70000c1230` and `f_700032a3ac` | I |
| `0x7000e45a90` | returns 1 when the `x2` or `x4` bits are set, else `x20` | I |
| `0x7000e45af0` | branches on `+0x465` and the `+0x818` code, calls `f_7000329ed4` | I |
| `0x7000e45cf8` | virtual `+0xd8` then `f_7000de8094` and `f_7000dd36f0` | I |
| `0x7000e45ec0` | tests `+0x2c8`, calls `f_7000329fb8`, writes an out flag | I |
| `0x7000e46084` | clears the `+0x2f28` record then calls `f_700032abb0` and `f_700032a130` | I |
| `0x7000e461b4` | resolves the `+0xf10` handle, compares `f_7000329fb8` with 3 | I |
| `0x7000e46224` | returns 3 unless `+0x418` is clear and `+0x2e70` at most 5 | I |
| `0x7000e462cc` | computes a ball angle with acosf, asinf, sinf, cosf | I |
| `0x7000e465cc` | returns 0 for a non-positive argument, else reads `+0x300` | I |
| `0x7000e46784` | clamps the high-water mark between `+0x3a0` and 0xb | I |
| `0x7000e467b8` | returns the smaller of `x1` and 0xa | I |
| `0x7000e467c8` | large handler calling `f_7000ddcdb4`, `f_7000ddb020` and `f_7000ddc100` | I |
| `0x7000e46d50` | maps the `+0x108` and `+0x12c` states to 1, 2 or -2 | I |
| `0x7000e46da4` | stores virtual `+0x30` result at `+0x33c`, logs the manual fade | I |
| `0x7000e46e50` | guards `+0x43e` then calls `f_7000d1fd84` and a virtual | I |
| `0x7000e46f1c` | tests two bits of the `+0x70` field after `f_700181a6bc` | I |
| `0x7000e46f6c` | guards on `+0x320`, calls `f_7000dd8518` and `f_70006b3748` | I |
| `0x7000e4714c` | calls `f_7000329ecc` then `f_7000329d3c`, excludes result 1 | I |
| `0x7000e471b0` | copies `0x18` bytes from `x1` into `x0+0x2fe8` | I |
| `0x7000e47254` | indexes `+0x998` by `+0x68` test, long float compare | I |
| `0x7000e472cc` | fielder-missed-catch handler (vtable slot 5): clears its event buffer, fires the next-action fade... | C |
| `0x7000e48730` | compares `+0x550` with `+0x554`-1, then a byte field | I |
| `0x7000e4878c` | indexes eight-entry int table at `+0xcd8` by `x1`-1 | I |
| `0x7000e487b0` | tests bit `x1` below `0x22` in a mask | I |
| `0x7000e487cc` | gathers values then tail-calls `f_7001c1fbe0` with length `0xff` | I |
| `0x7000e488fc` | resets the `0x80`-byte result block at `x8` to zero and copies the home-run reason text over the default | C |
| `0x7000e48974` | argument dispatch calling six f_7000ddXXXX event helpers | I |
| `0x7000e48eb0` | loops nine entries guarded by empty `+0x2c8` | I |
| `0x7000e48f8c` | virtual call at vtable`+0xe0`, compares result with 3 | I |
| `0x7000e490f4` | copies the byte at `x1+0x3d0` into the 32-bit field at `+0x30` of `x0` | I |
| `0x7000e49104` | resets the timer float at `+0x30` to 0 and returns whether it had run out (old value <= 0) | I |
| `0x7000e4911c` | steal task update: stores the float at `+0x30`, calls virtual `+0xe0` and returns 1 unless the result... | C |
| `0x7000e4918c` | steal task tick: subtracts from the `+0x30` timer, strncpy's the task name and returns a comparison... | C |
| `0x7000e49260` | guards flag `+0x428` then calls `f_700185c230` and `f_70007703f0` | I |
| `0x7000e49430` | stores compare result byte at `x19`, calls `f_70007703f0` | I |
| `0x7000e49524` | guards `+0x428`, calls `f_700185c230` then `f_70007703f0` | I |
| `0x7000e49664` | bounds `x1`<=8 and tests bit in `+0x13d0` entry | I |
| `0x7000e49698` | `0x13` lookup, branches on result 6, returns base+index | I |
| `0x7000e4978c` | looks up `+0xda0` object, offsets result by `0x50` | I |
| `0x7000e49adc` | float result from `+0x42a` flag via `f_7000e49b74`/e49c3c | I |
| `0x7000e49b74` | computes float from `0x13` lookup when `+0x42a` set | I |
| `0x7000e49c3c` | same `+0x42a` guarded float computation, separate variant | I |
| `0x7000e49d10` | tests sign bit `+0xa8` then resolves `+0x998` and helpers | I |
| `0x7000e49ddc` | `0x13` lookup guarded by `+0x42a`, returns summed index | I |
| `0x7000e49ec0` | compares id with `0x2c` then calls two builder helpers | I |
| `0x7000e49f9c` | jump table at `+0x2f2` on `x1-0x25` returns `0x14`/`0x15` | I |
| `0x7000e49fe0` | checks byte at `+0x161c` then `f_70000c1230`/`f_700032a3ac` | I |
| `0x7000e4a14c` | range test between bounds at `+0x11bc` and `+0x11c0` | I |
| `0x7000e4a178` | maps `f_700066c9d0` result to 1 or 2, tail call | I |
| `0x7000e4a19c` | tests `+0x68` then calls `f_7000d1cd78`/`f_70002059d0`/`f_700181c83c` | I |
| `0x7000e4a204` | guards `+0x428`, compares 16-bit result from `f_7001853010` | I |
| `0x7000e4a278` | three-way float compare of `x0` and `x1`, returns -1/0/1 | I |
| `0x7000e4a290` | returns the 32-bit field at `x1` minus the field at `x0`; integer comparison helper | I |
| `0x7000e4a2a0` | loop calling `f_70004abf90` with `0x1c` and 8 constants | I |
| `0x7000e4a320` | queries `f_70000c1230` with id 0xb from `+0x660` object | I |
| `0x7000e4a3c0` | float result from `f_7001824b74`/`f_70006e1d48` chain, -1 default | I |
| `0x7000e4a5e8` | `0x13` lookup, type 6 branch, calls `f_70006e948c` | I |
| `0x7000e4a6b4` | guards `+0x3d2` then virtual dispatch at vtable`+0xc8` | I |
| `0x7000e4a7c4` | accumulates floats via `+0x42a` guarded `0x13` lookups | I |
| `0x7000e4a8e4` | interpolates float from three floats at `x1`+0/+4/+8 | I |
| `0x7000e4a9c4` | optional `f_7001822a34` lookup then `f_70007a9d74`/`f_70000a91c0` | I |
| `0x7000e4aa44` | optional lookup then range test x-2 <= 3 | I |
| `0x7000e4ab48` | bitmask test on `x1` bounded by `0x28` | I |
| `0x7000e4ab68` | validates `x1` then calls `f_70007bdeb8` and `f_70007bde50` | I |
| `0x7000e4ade0` | allocates `0x800` bytes for `0x100` records, calls `f_700107bcd0` | C |
| `0x7000e4ae90` | vtable slot 9: logs the conversation-kill line and clears the conversation event buffer | C |
| `0x7000e4b004` | indexes the pointer table at `+0x18` by `x1` (0..8) and hands the entry to `f_7000197424`; returns 0 wh... | I |
| `0x7000e4b078` | indexes pointer array at `+0x18` by `x1`, calls `f_7000197424` | I |
| `0x7000e4b0f4` | slot 6 dispatcher: bounds-checks `x1` (<= 9) and `x2` (<= 1) then calls `f_7000ddcdb4` | I |
| `0x7000e4b198` | slot 7 dispatcher: same index bounds as slot 6 (`x1` <= 9, `x2` <= 1) but calls `f_7000ddce50` | I |
| `0x7000e4b23c` | clamps `x1` into range 0..7 | I |
| `0x7000e4b258` | lookup at `+0x998` then tail `f_70003e92f4` with `+0xc` | I |
| `0x7000e4b288` | buckets `x1` by thresholds `0x9857`, `0x946f`, `0x9087` | I |
| `0x7000e4b400` | classifies float at `+0x838` against 0.99 and 0.75 | I |
| `0x7000e4b484` | tests bits `0x1800000` of `+0x74` against `0x800000` | I |
| `0x7000e4b508` | casts `x1` via `f_7001843da0` then `f_700183bb44`(0) | I |
| `0x7000e4b764` | reads object at `+0xfd0` and its `+0x8` field | I |
| `0x7000e4b7b4` | indexes by `f_700066c9d0` then gathers via `f_700181c83c` | I |
| `0x7000e4b8fc` | finds object, virtual call at `+0x88`, returns byte `+0x16` | I |
| `0x7000e4b930` | picks one of two int tables at `+0x2e2c`/`+0x2e34` | I |
| `0x7000e4b978` | calls `f_700070ce04` then reads 16-bit field `+0x150` | I |
| `0x7000e4b9c4` | virtual call at `+0x100` then reads `+0x2e70` | I |
| `0x7000e4bb50` | queries `+0x660` object with ids 4 and 3 | I |
| `0x7000e4bba8` | maps `x1`==1 to 1, `x1`==0 to 0 | I |
| `0x7000e4bbc0` | optional `f_700180ef20` lookup then `f_700185be70`/`f_700180f528` | I |
| `0x7000e4bdf4` | guards `+0x41b` then calls `f_7000dd5a70` on the context | I |
| `0x7000e4be3c` | converts `x1` via `f_700183bb94`(0xd), bounds result `0x31`..`0x59` | I |
| `0x7000e4bed0` | queries `f_70003e93f0`/`f_700043b2d8` and inverts result | I |
| `0x7000e4bf44` | maps byte at `+0x2fc` to 2 or 3 | I |
| `0x7000e4bfa8` | resolves `+0x68`/`+0x728` object then queries six helpers | I |
| `0x7000e4c0d4` | state mapper used by 67 callers: turns the byte from `f_70003fe200` into a `0x24`-entry index and ret... | I |
| `0x7000e4c2cc` | increments counter from `f_70003fe200` while below 9 | I |
| `0x7000e4c304` | sign bit `+0xa8` guard then `+0x998` resolution and helpers | I |
| `0x7000e4c4fc` | same `+0x728`/`+0xa8` guard walking the `+0x998` container | I |
| `0x7000e4c6f4` | guards `+0xa8` then calls `f_7000e4c4fc` and `f_7000e4c304` | I |
| `0x7000e4c824` | selects offset `0x454` or `0x458` from `x1` bit | I |
| `0x7000e4c870` | compares `+0x2f4` with `0x15` then branches | I |
| `0x7000e4cac4` | reads `+0x68` then calls four `f_7000dd` helpers | I |
| `0x7000e4cc00` | indexes `+0x998` by `+0x68` test then walk helpers | I |
| `0x7000e4cd34` | `0x13` lookup requiring type 4, reads `+0x460` pointer | I |
| `0x7000e4cd98` | extracts 3-bit field at `+0x61` high bits | I |
| `0x7000e4ce20` | guards 16-bit `+0x0` then `f_70001e3f98`/`f_70001e3d88` | I |
| `0x7000e4cea0` | reads `+0x6b8` object field `+0x20` and multiplies by `0xb60b` | I |
| `0x7000e4cfe4` | looks up `+0xda0` then walks 260 ops of container | I |
| `0x7000e4d3e8` | buckets a float against 16, 15, 14 thresholds | I |
| `0x7000e4d540` | maps `+0x3f0` value to 0, 1 or 2 | I |
| `0x7000e4d580` | resolves `+0x128` object then `f_70001f7720`/`f_7000ed2780` | I |
| `0x7000e4d760` | popcounts bits of `+0x9b8` then returns `+0x14` count | I |
| `0x7000e4d86c` | guards `x1+0x30` then `f_700183e8e0` with id 5 | I |
| `0x7000e4d930` | indexes `+0x740` int array from `f_70001e23d8` index | I |
| `0x7000e4dc48` | `0x13` lookup with type 6 branch | I |
| `0x7000e4dcd0` | bounds `x2`<=2 then `f_70006b3748`/`f_70006abc34` | I |
| `0x7000e4ddf0` | same `x2`<=2 dispatch via `f_70006b3748`/`f_7000446bec` | I |
| `0x7000e4def8` | combines four argument test flags into one result | I |
| `0x7000e4df80` | tests `+0x6b8` object then `f_7000d43ce0`/`f_70016703f0` | I |
| `0x7000e4e01c` | reads `+0x18c` after magic-multiplying index by `0xcccccccd` | I |
| `0x7000e4e064` | maps `x1` to 0, 1 or 2 | I |
| `0x7000e4e088` | destructor: calls `f_70003d4138` then frees object | C |
| `0x7000e4e0ac` | destructor: `f_70003d4138` then free, `f_70003e5418` cleanup | C |
| `0x7000e4e0d0` | destructor: installs the vtable at `+0xb78+0x10`, destroys the sub-objects at `+0x2f78` and `+0x2fb0` a... | I |
| `0x7000e4e118` | destructor (2 trap sites): same `+0x2f78`/`+0x2fb0` teardown but tail-calls `f_70003e53a4` | I |
| `0x7000e4e170` | hash table resize via operator new and `__next_prime` | C |
| `0x7000e4e4e0` | allocates aligned node block with bad_array_new_length guard | C |
| `0x7000e4e740` | copies table then rehashes via `f_7000e4e170` | C |
| `0x7000e4e8ec` | lazily creates the `PitchCom` object and caches it at `+0xaa0`, returning the existing one if present | C |
| `0x7000e4e948` | getter: returns the pitch-com pointer cached at `+0xaa0` | I |
| `0x7000e4e958` | stores `+0x10` offset at `x0` and clears `+0x538` | I |
| `0x7000e4e98c` | constructor installing offset `+0x8e0` then tail `f_70003d4e8c` | I |
| `0x7000e4e9a0` | two-step constructor: runs the `+0x8e0` base constructor then tail-calls `f_70003d3d70` | I |
| `0x7000e4e9c4` | releases object at `+0xaa0` via virtual slot `+0x8` | I |
| `0x7000e4e9fc` | binds slots `0x1c` and `0x16e` to `x1` fields | I |
| `0x7000e4eb10` | queries virtual slot `+0x20`, stores flag at `+0x538` | I |
| `0x7000e4eb50` | checks `+0x13` flag then `f_70018688e4` and `f_7000e4f0a8` | I |
| `0x7000e4ec08` | seeds srand from time, compares state `0x10e`, fades | C |
| `0x7000e4ecfc` | switch on ids `0x134`, `0x135`, `0x25a`, `0x25c` | I |
| `0x7000e4ed54` | branches on id `0x267` to two different tails | I |
| `0x7000e4ed74` | unbinds slot `0x1c` then handles `+0x538` flag | I |
| `0x7000e4ee6c` | audio marker method: applies `f_70003ddcb4` then `f_70003d94e0` for index 0 and again for index 1 | I |
| `0x7000e4eeb4` | if the byte at `+0x538` is set, calls `f_70003ef85c` for indices 0 and 1 | I |
| `0x7000e4eef0` | pitch-com audio bank setup: loads the MRK/TBL/CTL/SKX bank for the `PITCHCOM` audio marker pool | C |
| `0x7000e4f044` | forwards `x1+0x8` to `f_70003dfc0c` and returns 1 | I |
| `0x7000e4f060` | constant-return stub: 7 lines that set `x0` = 1 and return | I |
| `0x7000e4f068` | pitch-com event handler: reports the event id and parameter through `f_70003e92d4` and returns `0xfffc` | C |
| `0x7000e4f0a8` | maps id 5 to `0x13`, reads `+0x120`, casts result | I |
| `0x7000e4f134` | links node into list at `+0x88`, tail `f_70005e6830` | I |
| `0x7000e4f1b0` | destructor clearing `+0x8` and unbinding slot `0x2ba` | I |
| `0x7000e4f248` | deleting destructor: calls `f_7000e4f1b0` then frees | C |
| `0x7000e4f26c` | frees the buffer at `+0x10` when `+0xc` is non-zero, then rebuilds it by calling `f_7000e4f350` | I |
| `0x7000e4f350` | parses the `CrowdEventData` table into freshly allocated arrays for the crowd event list | C |
| `0x7000e4faf0` | linear search of the entry array at `+0x10` for an element whose id (`LD32[x10]`) equals `x1`; returns 0 | I |
| `0x7000e4fb30` | virtual update: memmove then `f_7000dd5b20` dispatch | C |
| `0x7000e501d8` | sets flags `+0x28`/`+0x29` from virtual slot `+0x30` | I |
| `0x7000e50248` | copies ints at `+0x18`, `+0x1c`, `+0x20` to outputs | I |
| `0x7000e50264` | switch on ids `0x155`/`0x299`, forwards to `f_700112d428` | I |
| `0x7000e50660` | zeros fields, binds slots `0x11e` and `0x123` | I |
| `0x7000e506ec` | destructor unbinding slots `0x11e`/`0x123` and freeing | C |
| `0x7000e50794` | lazily allocates and constructs object at `+0xab0` | I |
| `0x7000e507dc` | destroys and clears object at `+0xab0` | C |
| `0x7000e50820` | team-standing narrative selector: picks a division/wild-card/prospect/world-series line when the... | C |
| `0x7000e5146c` | switch on ids `0x121`/`0x122`/`0x2c3` to four builders | I |
| `0x7000e5184c` | resolves `+0x998` then builds array via `f_7000e53230` | I |
| `0x7000e51cd0` | `0x13` lookup then large builder with operator new[] | I |
| `0x7000e52960` | clears `+0x24` then large evaluation via `f_70000a7f60` | I |
| `0x7000e52fe4` | clamps float against 11.0 and zero, then rebuilds | I |
| `0x7000e530e0` | rebuilds array of count at `+0x0` via operator new[] | C |
| `0x7000e53230` | copies count-at-`+0x0` array into fresh storage | C |
| `0x7000e533e0` | switch `x1` in 0..4 then calls `f_70000a82f0` | I |
| `0x7000e53518` | resolves the `base`-runner record at `+0xd48` and passes it under the "`base`" key to `f_70010e68e0` | C |
| `0x7000e535cc` | initialises `+0x1b000+0xa8` and stores pointer at `+0x58c` | I |
| `0x7000e53620` | runs four sub-initialisers in sequence | I |
| `0x7000e53654` | large init: memset/memcpy at `+0x25f34` then `f_7000e54c00` | C |
| `0x7000e54080` | computes index times 100 and stores at `+0x290` | I |
| `0x7000e543a4` | gathers three subobjects at `+0x57c`/`+0xd38`/`+0xe64` | I |
| `0x7000e545f0` | fills `+0x2e4` from six helper calls over `+0x25000` | I |
| `0x7000e54c00` | iterates `0x17` records at `+0x1b000` via `f_70017cee44` | I |
| `0x7000e55584` | optional lookup then `f_7001822a8c`/`f_7001822ab8` sequence | I |
| `0x7000e557b0` | walks `+0x25fbc` list with casts from `f_700184aca0` | I |
| `0x7000e55c80` | fills `+0x2fc` record and copies a name via strcpy | C |
| `0x7000e56068` | reads `+0x2fc` record then `f_700076e290`/`f_700184aa20` | I |
| `0x7000e562b0` | updates counters at `+0x25f5c` for `x1` above 1 | I |
| `0x7000e5640c` | full rebuild running four sub-builders then lookups | I |
| `0x7000e56e4c` | clears out pointers then calls `f_700181a6bc` | I |
| `0x7000e56f64` | validates `x1`<4 and `x2`<`0x17`, writes `x4` | I |
| `0x7000e56fd0` | bounds `x1`<4 and `x2`<`0x17`, compares via `f_70018450e8` | I |
| `0x7000e57048` | writes `x8` through `x4` then bounds via `f_70018450e8` | I |
| `0x7000e57528` | loads `+0x6a0` object then compares float with zero | I |
| `0x7000e578c0` | looks up `+0xda0` then casts via `f_7001843da0`/`f_700183bb94` | I |
| `0x7000e57a18` | resolves `+0x120` entry then reads float at `+0x190` | I |
| `0x7000e57a98` | `0x13` lookup then `f_7001822a34`/`f_70006e2f54` build | I |
| `0x7000e57d70` | nine-entry table at `+0xe10` selected by `x1-0xa` | I |
| `0x7000e57da0` | walks `+0x998` container via `f_70001e23d8` and casts | I |
| `0x7000e58190` | sibling `+0x998` walk reusing `f_70001e23d8` casts | I |
| `0x7000e58590` | third `+0x998` walk variant with six helpers | I |
| `0x7000e58990` | fourth `+0x998` walk variant with six helpers | I |
| `0x7000e58d90` | same walk plus extra `f_7000d1cd98` lookup | I |
| `0x7000e592e0` | increments counter at `+0x25f9c` indexed by `x1` | I |
| `0x7000e59390` | increments counter at `+0x25fa4` indexed by `x1` | I |
| `0x7000e59440` | increments counter at `+0x25fac` indexed by `x1` | I |
| `0x7000e594f0` | guards byte `+0x1f` then fills `+0x26000+0x28c` | I |
| `0x7000e59810` | array getter: returns the 32-bit word at `+0x25fb4` indexed by `x1` (`x0` + `x1`*4) | I |
| `0x7000e59824` | scalar getter: returns the 32-bit counter at `+0x26164` | I |
| `0x7000e59834` | scalar getter: returns the 32-bit field at `+0x1ae68` | I |
| `0x7000e59844` | selects int at `+0x1b060` by `x1` then returns `+0x8` | I |
| `0x7000e59890` | selects int at `+0x26300` group by `x1` | I |
| `0x7000e598b8` | selects int at `+0x26318` group by `x1` | I |
| `0x7000e598e0` | selects int at `+0x2630c` group by `x1` | I |
| `0x7000e59908` | returns LD32 at `x0+0x26324` | I |
| `0x7000e59920` | guards `x2` then calls `f_700185c420` and `f_7000ed2780` | I |
| `0x7000e59ae0` | memmoves `0x48` bytes then calls five helpers | C |
| `0x7000e59c50` | large PXP text emitter: formats the play-by-play line into the caller's buffer and dispatches it | C |
| `0x7000e5efbc` | binds slot `0x1b8` via `f_70005e8834` | I |
| `0x7000e5f044` | checks slot id `0x1b8` from `f_70005e8890` | I |
| `0x7000e5f0bc` | binds slots `0x1b`/`0x30` then tail `f_7000e603b8` | I |
| `0x7000e5f7f8` | unbinds slots `0x1b`/`0x30` and clears `0x2004` bytes | C |
| `0x7000e5fdc0` | zeroes `0x2004` bytes through memset; buffer-clear thunk with one trap site | I |
| `0x7000e5fdd0` | linear search of up to `0x3ff` entries from `x0+0x10` | I |
| `0x7000e5fe30` | scans up to `0x3ff` records comparing field with `x1` | I |
| `0x7000e5fe80` | same `0x3ff` scan loop, second variant | I |
| `0x7000e5fed0` | same `0x3ff` scan loop, third variant | I |
| `0x7000e5ff20` | inserts id/value pair into ring table at `+0x2000` | I |
| `0x7000e5ff60` | scans `0x2000` bytes clearing matching 8-byte entry | I |
| `0x7000e5ffa8` | memsets `0xa00` bytes and fills -1 sentinels | C |
| `0x7000e60064` | appends id/value pair while count at `+0x80` below 16 | I |
| `0x7000e60090` | searches entry list at `+0x0` matching `x1` | I |
| `0x7000e600f0` | scans list at `+0x4` for a matching id | I |
| `0x7000e60150` | finds entry by id and returns its payload int | I |
| `0x7000e60190` | dispatches on `x2` below 9 via `f_7001356190` | I |
| `0x7000e602c0` | checks counter at `+0xaac` indexed by `x2`<=9 | I |
| `0x7000e603b8` | binds slot `0x144` to `x1+0x1c8` | I |
| `0x7000e603d0` | handler for message `0x144` dispatching to `f_7000e60190` | I |
| `0x7000e6181c` | unbinds slot `0x144` from `x1+0x1c8` | I |
| `0x7000e61830` | initialises two counter pairs to `0xff`/0xa then allocates | I |
| `0x7000e61918` | destructor unbinding slots `0x12c`/`0x3f` and freeing | C |
| `0x7000e619c8` | lazily constructs object at `+0xab8` via `f_7000e61830` | I |
| `0x7000e61a10` | destroys and clears object at `+0xab8` | C |
| `0x7000e61a50` | allocates and clears array with count at `+0x0` | C |
| `0x7000e61d30` | builds query from four args via `f_700149c950`/`f_70014b528c` | I |
| `0x7000e62098` | switch on `x2` reading case index from `+0x362` table | I |
| `0x7000e62450` | frees each element of array at `+0x0` via `f_70014bbd4c` | C |
| `0x7000e62520` | rebuilds array with count at `+0x10` via operator new[] | C |
| `0x7000e62730` | sibling array rebuild with count at `+0x10` | C |
| `0x7000e62940` | scans byte records at `x8+0x8` for `x2` | I |
| `0x7000e62990` | counts entries matching `x2`, capped by `0x28` | I |
| `0x7000e62a20` | third array rebuild with count at `+0x10` | C |
| `0x7000e62c40` | large array rebuild from count at `+0x10` | C |
| `0x7000e630cc` | forwards table entry at `+0x24` to `f_70014bbd4c` | I |
| `0x7000e630f0` | returns whether byte at entry`+0x21` is set | I |
| `0x7000e63120` | finds `0x30`-byte record and copies fields to `x1` | I |
| `0x7000e631c0` | same `0x30`-byte record lookup writing to `x2` | I |
| `0x7000e63280` | indexes last `0x30`-byte record from count at `+0x0` | I |
| `0x7000e632e0` | cleanup dispatcher: switches on the id in `x0` (`0x3f`, `0x11b`, `0x12b`) and frees the matching buffers | I |
| `0x7000e635b8` | guard wrapper: tail-calls `f_7000e635c8` only when `x0` equals `0x11b` | I |
| `0x7000e635c8` | tests flags at `+0x8` and `+0x3e`, sets a masked bit | I |
| `0x7000e637e4` | forwards event `0x11b` with field `+0x438` to `f_70005e6830` | I |
| `0x7000e637fc` | forwards event `0x11b` with field `+0x438` to `f_70005e69d0` | I |
| `0x7000e63810` | thin wrapper that tail-calls `f_7000e63820`, the pitch-clock HUD field writer | I |
| `0x7000e63820` | HUD field writer: stores the balls/strikes/outs and score values into the widget at `+0x450` then t... | C |
| `0x7000e63968` | clears synth fields at `+0x410` and `+0x19`, then inits voice | I |
| `0x7000e63bc0` | gets singleton at `+0xc48`, allocating it when null | I |
| `0x7000e63c00` | frees singleton at `+0xc48` and clears the slot | C |
| `0x7000e63c30` | thin wrapper that tail-calls `f_7000e63c40`, the headline-logo-tab widget setter | I |
| `0x7000e63c40` | headline widget setter: writes the headline text/team fields at `+0xcd8` and tail-calls `f_7000df0950` | C |
| `0x7000e63df8` | zeroes a 16-byte field then tails `f_7000e63e00` | I |
| `0x7000e63e00` | branches on `f_7001824b74`(`0x13`) and picks a news headline | I |
| `0x7000e63f08` | frees member at `+0x8` then clears a 16-byte field | C |
| `0x7000e63f40` | gets singleton at `+0xc50`, constructing it via `f_7000e63df8` | I |
| `0x7000e63f88` | destroys singleton at `+0xc50` with `f_7000e63f08` then free | I |
| `0x7000e63fc4` | validates count at `x2` and sets up voice params via `f_7000df0f50` | I |
| `0x7000e641c0` | extra-innings comeback story: formats the rally-from-behind line into the news buffer | C |
| `0x7000e64dd0` | dispatches on manager field `+0xda8` and calls `f_7000e6b690` | I |
| `0x7000e652c0` | promotion story: picks `Double-A`/`Triple-A` and formats the call-up news line | C |
| `0x7000e65be0` | clinch story: formats the clinch-title line from strcpy-assembled arguments | C |
| `0x7000e66d80` | trade story: formats the acquire-in-exchange-for line with both player and team names | C |
| `0x7000e673c0` | designate-for-assignment story: formats the DFA line with the story id `0x13` | C |
| `0x7000e680d0` | bullpen story: formats the bullpen ERA and saves line, with a two-decimal ERA | C |
| `0x7000e684c0` | home-run streak story: formats the consecutive-games HR streak line | C |
| `0x7000e68730` | series story: with the `sweep` flag formats the runs-per-game and home-run series line | C |
| `0x7000e69330` | league offense story: qsorts the team run totals and formats the three-team top-offense line | C |
| `0x7000e697c0` | allocates a buffer and formats an announcement via `f_7000e80880` | I |
| `0x7000e6a0a0` | holiday and opening-day story: picks among the Easter/Opening Day templates and formats the netwo... | C |
| `0x7000e6b690` | long text builder calling `f_70007635b0` and `f_7001811944` | I |
| `0x7000e6b950` | `SCREAM` audio library code: prepares the audio text fragment and posts it through the formatter calls | C |
| `0x7000e6c0d0` | RBI story: formats the collects-N-RBI-in-series line from the box score | C |
| `0x7000e6d1e4` | hit-streak chase story: builds the shy-of-the-record headline and calls `f_7000e75d30` with the sto... | C |
| `0x7000e6e760` | prospect-rank text builder: selects among the MLB Prospect rank variants and formats the tag | C |
| `0x7000e704c0` | hit-streak story: allocates the argument node and formats the extends-hit-streak line | C |
| `0x7000e70c5c` | home-run lead story: formats the leading-HR-total and on-pace line | C |
| `0x7000e70fd8` | Triple Crown story: formats the inches-closer-to-the-Triple-Crown line | C |
| `0x7000e71504` | record story: formats the ties-Charles-Radbourn single-season win record line | C |
| `0x7000e71f18` | save-streak record story: formats the ties-Eric-Gagne save streak line | C |
| `0x7000e72cb0` | second prospect-rank builder: same rank-variant family over the parameter block at `LD64[x2+0x0]` | C |
| `0x7000e74690` | news builder whose own string fragment is the user-inventory tag: allocates an 8-byte node and fo... | C |
| `0x7000e75108` | strikeout-race story: formats the collects-strikeout-now-tied-for-the-lead line | C |
| `0x7000e75804` | builds the Triple Crown progress headline, formatting player and stat fragments through the stat-... | C |
| `0x7000e75d30` | copies argument text with strcpy then forwards to `f_7000e80880` | C |
| `0x7000e75ddc` | formats a small number with its ordinal suffix by dividing `x1` by 10 and tail-calling `f_700047f10c` | C |
| `0x7000e75e60` | length-checks and searches a substring with strlen and strstr | C |
| `0x7000e75ec0` | builds the Pitchers of the Month news item, joining several player/team name pairs into one line | C |
| `0x7000e76680` | large news-text builder that embeds menu-string fragments and drives six text helpers | C |
| `0x7000e78390` | builds the Top 100 Prospects rankings headline, allocating its text buffer with operator new[] | C |
| `0x7000e78aa0` | builds the MLB Top Prospect Highlight text, joining prospect rank and name fragments with commas | C |
| `0x7000e7a670` | builds the `Opening Day` news item; sorts the club list with qsort before writing the text | C |
| `0x7000e7b400` | compares two records by bytes at `+0x8` and word at `+0x4` | I |
| `0x7000e7b49c` | builds the MVP, Cy Young and ROTY Favorites award-prediction headlines from three format strings | C |
| `0x7000e7c200` | builds the season win-total Projection headline, choosing the improve or decrease wording and cop... | C |
| `0x7000e7c590` | builds the closing-in-on-career-strikeouts item using a temporary operator new[] buffer that it f... | C |
| `0x7000e7e440` | builds the Trade Deadline buyer/seller note and the Teams Reportedly Seeking headline | C |
| `0x7000e7ee90` | grows a heap array, reading count at `+0x0` and freeing old | C |
| `0x7000e7f040` | builds a Trade Rumor headline, picking one of three templates and copying team/player names with... | C |
| `0x7000e7f6e0` | builds the nine-figure free-agency report headline, choosing between `deal` and `deals` | C |

</details>
<details>
<summary><code>0x7000e80000</code> to <code>0x7000ebffff</code> · 463 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000e80880` | allocates a `0x10c`-byte text buffer, memsets, strcpy, frees | C |
| `0x7000e80b30` | builds a random challenge text using rand and strcpy | C |
| `0x7000e81880` | copies a string list into a new heap buffer | C |
| `0x7000e81dc0` | walks count at `+0x0` and copies each string with strcpy | C |
| `0x7000e81e80` | zeroes a `0x109`-byte buffer with memset then strcpy | C |
| `0x7000e81fa0` | builds the win-series and take-sole-possession-of-first standings headline | C |
| `0x7000e82534` | builds the losing-streak matchup headline naming both clubs and the games-back deficit | C |
| `0x7000e828d0` | builds announcement text through `f_70007677fc` and `f_70006ec4d8` | I |
| `0x7000e82a40` | function-local static initialiser guarded at `+0xdb0` | C |
| `0x7000e82a98` | converts a small integer to ordinal text in a stack buffer with strncpy; no direct callers | C |
| `0x7000e82b9c` | formats a number plus ordinal suffix into a stack buffer, dividing with the `0x6667` magic constant | C |
| `0x7000e82c70` | registers ids `0x122` and `0x11e` via `f_70005e6830` | I |
| `0x7000e82cf0` | unregisters ids `0x122`, `0x11e` and `0x215` | I |
| `0x7000e82d5c` | builds a 16-byte view from base`+0xd9c` and tails `f_7000e82d90` | I |
| `0x7000e82d80` | thunk whose only operation is a tail call to the jumbotron layout builder `f_7000e82d90` | C |
| `0x7000e82d90` | vtable slot 594: writes the jumbotron panel dropline/notable/percentile fields, then tails f_7000... | C |
| `0x7000e82f60` | large setup: resets `+0x175`, allocates, calls `f_70018450e8` | I |
| `0x7000e83ad4` | removes ids `0x12c` and `0x236`, frees tree at `+0x6b58` | I |
| `0x7000e83b48` | creates singleton at `+0xdb8` via operator new and `f_7000e82f60` | I |
| `0x7000e83b90` | destroys singleton at `+0xdb8` via `f_7000e83ad4` and free | I |
| `0x7000e83bcc` | matches id `0x236` and range `0xc2000+0x58c`, calls `f_7000e83c20` | I |
| `0x7000e83c20` | long inline text-buffer builder that loads the invalid-voice-context error literal; only two calls | C |
| `0x7000e844f8` | validates voice index, copies name with strlen/strcpy, calls `f_7000df0dd4` | C |
| `0x7000e84620` | builds player stat summary via `f_7000e84d10` and `f_7000e85188` | I |
| `0x7000e84d10` | builds the Last N Games hot/cold player-card lines (batting AVG, OPS, runs) | C |
| `0x7000e85188` | builds the career milestone lines for hits and home runs, with the season count in parentheses | C |
| `0x7000e85a80` | builds a regular-season stat resume line into a `0x308`-byte stack buffer | C |
| `0x7000e865f4` | branches on `f_7001824b74`(`0x13`) then calls `f_70018263f8` | I |
| `0x7000e866b8` | builds the league ranking line that names a player and his average placement | C |
| `0x7000e87960` | builds a player-and-team summary line, copying names with strncpy; one indirect dispatch | C |
| `0x7000e882f0` | builds the monthly-award accomplishment list (Player/Pitcher/Rookie of the Month), parsing years... | C |
| `0x7000e8a540` | builds the All-Star appearance and vote-ranking lines, ranking through `GetAllStarVotePlayerRank` | C |
| `0x7000e8a974` | builds the single-season home-run record lines, including the broke-the-record sentence | C |
| `0x7000e8c220` | builds the extra-base-hit line, switching between `Triple` and `Double` phrasing by count | C |
| `0x7000e8d8c0` | builds the career-stats-versus-this-opponent lines (AVG, HR, RBI over N at-bats) | C |
| `0x7000e8e82c` | builds the compact extra-base line combining doubles and triples for the stat card | C |
| `0x7000e8fdb0` | reads word at `+0x6b50` or returns 0 when pointer null | I |
| `0x7000e8fdd0` | computes a stat rank summary through `f_700183f6e4` and `f_7001849974` | I |
| `0x7000e9008c` | dispatch helper: indexes a byte jump table with (`x1` and `0xff`) minus `0x16` and tail-calls `f_70004d29d4` | I |
| `0x7000e9016c` | builds the Silver Slugger award line, appending the most-recent year through `f_7000e999a0` | C |
| `0x7000e905f0` | parses a value with atoi and reads a table at `+0x350` | C |
| `0x7000e90750` | builds team rank text via `f_7000e91ff0` and allocates a buffer | I |
| `0x7000e90d50` | builds the `online`-versus-CPU stat comparison text, selecting wording from the mode strings | C |
| `0x7000e91ff0` | builds the active-team ranking line; returns early when the pointer at `x0+0x0` is null | C |
| `0x7000e93060` | big stat-line generator: clears the output at `+0x0`, then emits career-high and All-Star voting lines | C |
| `0x7000e96cb0` | rebuilds an array of `0x18`-byte entries with operator new[] | C |
| `0x7000e96e10` | builds a name-plus-qualifier-on-team line using the two-name format | C |
| `0x7000e97090` | fills a record: clears `+0x12`, stores flag at `+0xf` | I |
| `0x7000e972bc` | builds the two-name-in-team line, copying text with strncpy and writing flags at `+0xf` and `+0x12` | C |
| `0x7000e975b8` | rolls rand and gates on positive arguments `x1` to `x4` | C |
| `0x7000e97900` | builds the active-roster stat line from the two-name format, reading the pool at `+0xc29` | C |
| `0x7000e97dbc` | sets out flag `x3` to 1 and clears `x4` and `x5` | I |
| `0x7000e97dd8` | checks season word at `+0xa8` then calls `f_7000e90750` and `f_7000e84620` | I |
| `0x7000e97ee0` | builds the regular-season line, then tails `f_7000e98e40` for the mode-specific block | C |
| `0x7000e98274` | builds the season extra-base line from doubles and triples counts; zeroes the first output byte | C |
| `0x7000e98780` | builds the This Season hit line and prefixes it with `POST:` for post-season games | C |
| `0x7000e98b50` | builds the slash-line summary of average, OPS, home runs and RBI | C |
| `0x7000e98e40` | builds the mode-prefixed stat block, choosing the `ONLINE:` or `VS CPU:` prefix | C |
| `0x7000e997a0` | picks a random index and strcpy-copies text into `+0x6b50` | C |
| `0x7000e999a0` | appends the Most Recent year line with strcat and zeroes the `0xc0`..`0xf0` output fields | C |
| `0x7000e99b5c` | builds a wins-losses record line, testing `x3` for the optional suffix pointer | C |
| `0x7000e9a050` | builds a label-and-value line with snprintf for the record field | C |
| `0x7000e9a44c` | recursively frees a binary tree, freeing data at `+0x30` | C |
| `0x7000e9a4a0` | zeroes five flag bytes and registers via `f_70005e6830` | I |
| `0x7000e9a55c` | unregisters ids `0x215`, `0x71` and `0x5e` | I |
| `0x7000e9a5d8` | creates singleton at `+0xf28` via operator new and `f_7000e9a4a0` | I |
| `0x7000e9a620` | destroys singleton at `+0xf28` via `f_7000e9a55c` and free | I |
| `0x7000e9a65c` | maps id `0x5e`+index to a bit mask, calls `f_7000e9a770` | I |
| `0x7000e9a770` | builds a one-decimal rating line from the values reached through `x8+0x104` and `x8+0x13c` | C |
| `0x7000e9ae70` | thunk whose only operation is a tail call to the preseason-value layout builder `f_7000e9ae80` | C |
| `0x7000e9ae80` | vtable slot 595: writes the preseason/midseason stat panel fields, then tails `f_7000df0950` | C |
| `0x7000e9b0d0` | initialises lists at `+0x2f8`/`+0x300`/`+0x310`, calls `f_7000e9e790` | I |
| `0x7000e9b510` | scans a stat string for the literal `2020` with strstr, then formats the result; one indirect dis... | C |
| `0x7000e9bfe0` | builds a two-name attribution line, delegating the date-aware part to `f_7000ea03a0` | C |
| `0x7000e9cde0` | builds another two-name stat line, refilling the text through `f_7000ea0120` and `f_70007679b4` | C |
| `0x7000e9da50` | stat-line builder shaped like its siblings; the map's `SCREAM` audio label rests only on the window... | I |
| `0x7000e9e790` | builds a two-name stat line for the next category; early-returns when `x1` is null | C |
| `0x7000e9f1b4` | frees two lists at `+0x2f8` and `+0x310` via `f_7000ea5a9c` | I |
| `0x7000e9f1e4` | creates singleton at `+0xf30` via operator new and `f_7000e9b0d0` | I |
| `0x7000e9f22c` | destroys singleton at `+0xf30` via `f_7000e9f1b4` and free | I |
| `0x7000e9f268` | resets `+0x410` and `+0x19` then runs state machine `f_7000e9f900` | I |
| `0x7000e9f900` | resumable state machine on `pc`, formats with `f_7001859b50` | I |
| `0x7000e9fee0` | allocates and copies a list node with operator new/strcpy/memset | C |
| `0x7000ea0120` | builds a list of `LD16[x0+0x98]` entries with operator new and strcpy | C |
| `0x7000ea03a0` | builds the date-attributed stat text, scanning for the literal `2020` with strstr | C |
| `0x7000ea13e0` | date-aware stat text builder like `f_7000ea03a0`, saving one fewer register pair | C |
| `0x7000ea22f0` | computes geometry with pow and sqrtf, calls `f_7000ea2d20` | C |
| `0x7000ea2d20` | compares floats at `+0xc` and `+0x10`, returns a flag | I |
| `0x7000ea3128` | evaluates an interpolation curve with powf and float fused multiply-add | C |
| `0x7000ea3860` | large float model update calling `f_7000ea4708`, sqrtf and pow | C |
| `0x7000ea4708` | compares floats at `+0x154` and `+0x158`, returns flags | I |
| `0x7000ea4b80` | rebuilds a list via `f_7000ea51b0` and frees the old one | I |
| `0x7000ea51b0` | indexes a 16-byte-element array, growing it with operator new[] | C |
| `0x7000ea5330` | same rebuild as `f_7000ea4b80` with a boolean mode argument | I |
| `0x7000ea5944` | converts counts at `+0x14`/`+0x18`/`+0x1c` to floats and stores them | I |
| `0x7000ea5a9c` | recursively frees a tree of nodes via free | C |
| `0x7000ea5ae0` | thunk whose only operation is a tail call to the storyline-logo layout builder `f_7000ea5af0` | C |
| `0x7000ea5af0` | vtable slot 596: writes the storyline panel text/team/logo/count fields, then tails `f_7000df0950` | C |
| `0x7000ea5ca8` | zeroes a 24-byte record then tails `f_7000ea5cb4` | I |
| `0x7000ea5cb4` | selects a game-preview announcement by mode, calls `f_7000ea6078` | I |
| `0x7000ea5d90` | frees member at `+0x8` then clears a 16-byte field | C |
| `0x7000ea5dc8` | creates singleton at `+0x120` via operator new and `f_7000ea5ca8` | I |
| `0x7000ea5e10` | destroys singleton at `+0x120` via `f_7000ea5d90` and free | I |
| `0x7000ea5e4c` | builds voice params from a non-empty list, calls `f_700185be70` | I |
| `0x7000ea6078` | builds the Starting Pitching Duel preview line naming both starters and their clubs | C |
| `0x7000ea62a4` | builds the brooms-out sweep line when the series length equals 3 | C |
| `0x7000ea6530` | builds the pitcher-looks-to-snap-a-losing-streak matchup line | C |
| `0x7000ea74e0` | builds the enters-tie-for-the-league-home-run-lead line | C |
| `0x7000ea8710` | builds the `extra-inning` `loss`-streak note, selecting the `extra-inning` wording | C |
| `0x7000ea8da0` | builds the last-N-games team form line with runs per game, average and home runs | C |
| `0x7000ea96a8` | builds the possible-postseason-preview note for an early-season matchup | C |
| `0x7000ea9ac8` | builds the player-wins-Pitcher-of-the-Month-Award line | C |
| `0x7000eaa924` | builds the last-N-games record line, choosing `extend` or `snap` wording from the int at `+0x18` | C |
| `0x7000eab064` | builds the Wild Card positioning line for two clubs from the pool at `+0x998` | C |
| `0x7000eaba84` | emits the draft-day or deadline-day headline, picking between the two fixed sentences | C |
| `0x7000eabd20` | queries table at `+0xda0` via `f_700181c8f8` and builds a stat line | I |
| `0x7000eabf40` | iterates records at `+0xda0` formatting stats via `f_700184aca0` | I |
| `0x7000eac2d0` | copies six arguments into a record at `+0x24`, calls `f_7000eac850` | C |
| `0x7000eac3d0` | resolves two records and formats text via `f_700075a844` | I |
| `0x7000eac580` | computes a last-N-games stat line via `f_70007679b4` | I |
| `0x7000eac6e0` | computes a last-N-games stat line variant via `f_70007679b4` | I |
| `0x7000eac850` | builds a `0x128`-byte text record with new[], memset, strcpy, free | C |
| `0x7000eacbfc` | constructor: installs vtable and subobject at `+0x98` | I |
| `0x7000eacc58` | destructor: restores vtable at `+0x98`, frees `+0xb8`, calls `f_70007e10f0` | C |
| `0x7000eacca4` | destructor adjustor thunk: subtracts `0x98` from this and tail-calls `f_7000eacc58`; vtable slot 0 | I |
| `0x7000eaccac` | deleting destructor: calls `f_7000eacc58` then frees the object | C |
| `0x7000eaccd0` | adjusting deleting destructor for the `+0x98` subobject, then free | C |
| `0x7000eaccf8` | zeroes the `+0xf0` field and tail-calls the `GameLog` box constructor `f_7000eacd00`; vtable slot 6 | I |
| `0x7000eacd00` | `GameLog` text-box constructor: sets `+0xd4` = 0xe, clears `+0x100` and configures the text callbacks | C |
| `0x7000eacda0` | empty function, 5 lines: prologue and return only; `GameLog` box vtable slot 7 | I |
| `0x7000eacda4` | virtual query returning 1 when the `+0xd0` byte is set and the mode at `+0x698` matches; one indirect... | I |
| `0x7000eace04` | the same boolean query as slot 11 but reads the flag byte at `+0x38`; `HelpDescription` slot 24 | I |
| `0x7000eace64` | parses an integer argument with atoi and calls `f_7000ead89c` | C |
| `0x7000eacea8` | setter: clears the byte at `+0x200` and returns 0 | I |
| `0x7000eaceb4` | clamps index at `+0xfc` to 1..11 and strcmp-compares a name | C |
| `0x7000ead064` | clamps index at `+0xfc` to 0..10 then strcmp-compares a name | C |
| `0x7000ead100` | two-hop thunk: its only operation is a tail call to `f_7000ead110` | I |
| `0x7000ead110` | thunk whose only operation is a tail call to the strategy-panel layout builder `f_7000ead120` | C |
| `0x7000ead120` | vtable slot 597: writes the strategy panel lineup/bench/at-bat-logo fields, then tails `f_7000df0950` | C |
| `0x7000ead258` | Controls slot 8: resets the record text nodes with `f_7000df0e34` and refills them via `f_7000ead368` | I |
| `0x7000ead2e4` | Controls slot 9: the same reset-and-refill as slot 8 for the second text node | I |
| `0x7000ead368` | formats the score line from the index at `+0xf8` over `0x58`-byte records, comparing names with strcmp | C |
| `0x7000ead4e8` | constructor: installs vtable at `+0x0` and memsets member state | C |
| `0x7000ead6ac` | destructor: restores vtable at `+0x98`, frees `+0xb8`, calls `f_70007e10f0` | I |
| `0x7000ead6f8` | destructor adjustor thunk: subtracts `0x98` from this and tail-calls `f_7000ead6ac`; vtable slot 0 | I |
| `0x7000ead700` | deleting destructor: calls `f_7000ead6ac` then frees the object | C |
| `0x7000ead724` | adjusting deleting destructor for the `+0x98` subobject, then free | C |
| `0x7000ead74c` | resets object: memset `0x2710` bytes at `+0x278`, clears `+0x200` | C |
| `0x7000ead774` | setter: clears the byte at `+0xd0`; Controls vtable slot 7 | I |
| `0x7000ead77c` | Controls slot 11: returns 1 only when the `+0xd0` flag is set and the `+0x698` mode agrees | I |
| `0x7000ead80c` | `HelpDescription` slot 24: the same flag and mode boolean test, reading the byte at `+0x38` | I |
| `0x7000ead89c` | Strategy Text Box constructor: clears `+0xf0` and formats the label text at `+0xf8` with snprintf | C |
| `0x7000ead984` | toggles flag at `+0xe0` then calls `f_7000eaddb0` with new state | I |
| `0x7000ead9b0` | `BattingOrder` slot 8: forwards to `f_7000ead9d4` and returns its result unchanged | I |
| `0x7000ead9d4` | updates a voice context via `f_7000df0e34`/`f_7000df0c00`, calls `f_70002059d0` | I |
| `0x7000eadca8` | constructor: installs vtable and subobject at `+0x98` with `+0xd40` | I |
| `0x7000eadd00` | destructor: restores vtable at `+0x98`, frees `+0xb8`, calls `f_70007e10f0` | I |
| `0x7000eadd4c` | destructor adjustor thunk: subtracts `0x98` from this and tail-calls `f_7000eadd00`; vtable slot 0 | I |
| `0x7000eadd54` | deleting destructor: calls `f_7000eadd00` then frees the object | C |
| `0x7000eadd78` | adjusting deleting destructor clearing `+0xe0` before freeing | C |
| `0x7000eadda0` | clears the byte at `+0xe0` and tail-calls `f_7000eaddb0` with `x1` = 0; `BattingOrder` slot 6 | I |
| `0x7000eaddb0` | large refresh: rebuilds display lists via `f_700184a010` and `f_700184bf70` | I |
| `0x7000eae3bc` | empty function, 5 lines: prologue and return only; `BattingOrder` vtable slot 7 | I |
| `0x7000eae3c0` | `BattingOrder` slot 11: reads the `+0x698` mode byte and `+0x7d8` pointer, calls `f_7000899ae4`, returns 0 | I |
| `0x7000eae43c` | `HelpDescription` slot 24: the same `+0x698` and `+0x7d8` lookup as slot 11, also returning 0 | I |
| `0x7000eae4b8` | returns the `GameLog` literal plus `0x581` as this panel's name string | C |
| `0x7000eae4c4` | copies two pointers from the `+0x608` global and the `+0x718` sub-object into the out struct at `x8` | I |
| `0x7000eae4e8` | constant getter: returns 0; `HelpDescription` vtable slot 15 | I |
| `0x7000eae4f0` | constant getter: returns 0; `HelpDescription` vtable slot 16 | I |
| `0x7000eae4f8` | constant getter: returns 0; `HelpDescription` vtable slot 17 | I |
| `0x7000eae500` | constant getter: returns 0; `HelpDescription` vtable slot 18 | I |
| `0x7000eae508` | constant getter: returns 0; `HelpDescription` vtable slot 19 | I |
| `0x7000eae510` | empty function, 5 lines: prologue and return only; `HelpDescription` vtable slot 20 | I |
| `0x7000eae514` | empty function, 5 lines: prologue and return only; `HelpDescription` vtable slot 21 | I |
| `0x7000eae518` | empty function, 5 lines: prologue and return only; `HelpDescription` vtable slot 22 | I |
| `0x7000eae51c` | empty function, 5 lines: prologue and return only; `HelpDescription` vtable slot 23 | I |
| `0x7000eae520` | constant getter: returns 0; `HelpDescription` vtable slot 25 | I |
| `0x7000eae528` | constant getter: returns 0; `HelpDescription` vtable slot 26 | I |
| `0x7000eae530` | constant getter: returns 0; `HelpDescription` vtable slot 27 | I |
| `0x7000eae538` | constant getter: returns 0; `HelpDescription` vtable slot 28 | I |
| `0x7000eae540` | getter: returns the flag byte at `+0x38`; `HelpDescription` vtable slot 29 | I |
| `0x7000eae548` | setter: writes `x1` into the flag byte at `+0x38`; `HelpDescription` vtable slot 30 | I |
| `0x7000eae550` | constant getter: returns the 64-bit zero; `HelpDescription` vtable slot 31 | I |
| `0x7000eae558` | constant getter: returns 1; `HelpDescription` vtable slot 32 | I |
| `0x7000eae560` | setter: writes the 64-bit `x1` to `+0x30`; `HelpDescription` vtable slot 33 | I |
| `0x7000eae568` | setter: writes the 64-bit `x1` to `+0x28`; `HelpDescription` vtable slot 34 | I |
| `0x7000eae570` | returns the `Controls` literal plus `0x60d` as this panel's name string | C |
| `0x7000eae57c` | copies pointers from the `+0x610` global and the `+0x718` sub-object into the out struct at `x8` | I |
| `0x7000eae5a0` | returns the `BattingOrder` literal plus `0x483` as this panel's name string | C |
| `0x7000eae5ac` | copies pointers from the `+0x618` global and the `+0x718` sub-object into the out struct at `x8` | I |
| `0x7000eae5d0` | operator delete thunk: tail-calls free on this; vtable slot 1 | C |
| `0x7000eae5d4` | container slot 2: exits when the count at `+0x18` is below `x3`, strides `0x18`-byte elements and tails... | I |
| `0x7000eae660` | bounds-checked element access: exits on null `x1`, index past `+0x18` or null `+0xc0` slot, else one di... | I |
| `0x7000eae6b0` | getter: returns the element count at `+0x18`; vtable slot 4 | I |
| `0x7000eae6b8` | constant getter: returns 1; vtable slot 5 | I |
| `0x7000eae6c0` | three-entry vtable slot 1: calls `f_700088feb8`, then tails `f_70008b8530` | I |
| `0x7000eae6e4` | thunk: `x0` = base(`+0x10`) + (flags(`+0x20`) >> 1); with the low flag bit set it takes the virtual slo... | I |
| `0x7000eae700` | operator delete thunk: tail-calls free on this; vtable slot 1 | C |
| `0x7000eae704` | container slot 2 of a second instance: identical count check and `0x18`-stride tail call to f_70008... | I |
| `0x7000eae790` | bounds-checked element access, same three guards as `0x7000eae660` then one virtual dispatch | I |
| `0x7000eae7e0` | getter: returns the element count at `+0x18`; vtable slot 4 of the second instance | I |
| `0x7000eae7e8` | constant getter: returns 1; vtable slot 5 of the second instance | I |
| `0x7000eae7f0` | three-entry vtable slot 1: calls `f_700088feb8`, then tails `f_70008b8530` | I |
| `0x7000eae814` | thunk resolving the element pointer from `+0x10` and `+0x20` then dispatching its virtual call | I |
| `0x7000eae830` | fetches object at `+0xa80` and caches it in the out pointer | I |
| `0x7000eae860` | constructor: joins list at `+0x678` and stores base at `+0xfb0` | I |
| `0x7000eae8bc` | destructor: clears list head at `+0x678`, tails `f_7000dc8610` | I |
| `0x7000eae8dc` | deleting destructor: calls `f_7000eae8bc` then frees the object | C |
| `0x7000eae900` | large list rebuild: zeroes the node fields at `x20+0x8` and `x20+0x10`, then pushes `0x3b` and `0x6974`-k... | I |
| `0x7000eaf0e0` | `BaseGroup` setup: stores a zero float at `+0x38`, builds the named node via `f_7000dc86ac` and calls f... | C |
| `0x7000eaf124` | setter: writes 2 to the int at `+0x28` and returns 0 | I |
| `0x7000eaf134` | setter: clears the int at `+0x28` and returns 0 | I |
| `0x7000eaf140` | getter: returns the int at `+0x10` of the object reached through `+0x818` | I |
| `0x7000eaf154` | getter: returns the int at `+0x14` of the object reached through `+0x818` | I |
| `0x7000eaf168` | getter: returns the int at `+0x18` of the object reached through `+0x818` | I |
| `0x7000eaf17c` | reads bit 0 of word at `+0x20` through pointer at `+0x818` | I |
| `0x7000eaf194` | tiny stub writing 2 then 0 to field `+0x2c` | I |
| `0x7000eaf19c` | setter: writes 2 to the int at `+0x2c` and returns 0 | I |
| `0x7000eaf1ac` | setter: clears the int at `+0x2c` and returns 0 | I |
| `0x7000eaf1b8` | tiny stub writing 2 then 0 to field `+0x30` | I |
| `0x7000eaf1c0` | setter: writes 2 to the int at `+0x30` and returns 0 | I |
| `0x7000eaf1d0` | setter: clears the int at `+0x30` and returns 0 | I |
| `0x7000eaf1dc` | setter: writes 2 to the int at `+0x34` and returns 0 | I |
| `0x7000eaf1ec` | setter: clears the int at `+0x34` and returns 0 | I |
| `0x7000eaf1f8` | vtable slot 3: fires UI event ids `0x13f` and `0x51` through `f_70005e69d0` from the pool at `+0x708` | I |
| `0x7000eaf234` | empty function, 5 lines: prologue and return only; vtable slot 6 | I |
| `0x7000eaf238` | empty function, 5 lines: prologue and return only; vtable slot 10 | I |
| `0x7000eaf23c` | toggles the `TURN_OFF` visibility label from the flag at `+0x28` through four UI helpers | C |
| `0x7000eaf2e8` | updates the `BaseGroup` scene object: walks the list at `+0x6a8` of the object at `+0x8`, then tails... | C |
| `0x7000eaf4e0` | the same `TURN_OFF` label toggle for the flag at `+0x2c` and the child object at `+0x10`; three trap... | C |
| `0x7000eaf590` | places the base and runner locator nodes in the field scene by name lookup | C |
| `0x7000eafa04` | toggles the `TEXT_OFF` label from the flag at `+0x30` and the child object at `+0x18` | C |
| `0x7000eafac4` | animates the float at `+0x3c` down by the `+0xcd0` value and pushes the `TEXT_OFF` label | C |
| `0x7000eafb08` | restores the float at `+0x3c` and writes the `TEXT_ON` label, copying text with strncpy | C |
| `0x7000eafb90` | sets `+0x34` to 1 and drives `f_7000898620`/`f_7000898ac0`/`f_700089c720` | I |
| `0x7000eafbe0` | refreshes the `UPDATE` label only for event ids `0x13f` and `0x51` while the object at `x2+0x8` exists | C |
| `0x7000eafc10` | thunk whose only operation is a tail call to the feedback-panel layout builder `f_7000eafc20` | C |
| `0x7000eafc20` | vtable slot 598: fills the pitch-feedback panel text/subtext/pip/zone fields, then tails `f_7000df`... | C |
| `0x7000eafce8` | voice setup: `f_7000df0e34` then `f_7001a4ed84` and `f_70002e2348` | I |
| `0x7000eafec8` | three-entry vtable slot 1: calls `f_700088feb8`, then tails `f_70008b8530` | I |
| `0x7000eafeec` | thunk resolving the element pointer from `+0x10` and `+0x20` then dispatching its virtual call | I |
| `0x7000eaff08` | builds a small record at `+0x0`..`+0xb` and registers via `f_70005e6830` | I |
| `0x7000eb009c` | resets three state fields: writes `x8` into `+0x58` and the pair at `+0x60`, and into `+0x70` | I |
| `0x7000eb00b0` | message-box dispatch: switches on (`x0 - 0x121`) over 31 entries and calls the per-box handlers | I |
| `0x7000eb03d8` | returns true when state word at `+0x48` equals 3 | I |
| `0x7000eb042c` | forwards object at `+0xab0` to `f_7001083c74`, returns bit 0 | I |
| `0x7000eb0450` | destroys the object at `+0x78` through its vtable slot 1, clears the pointer, then fires message bo... | I |
| `0x7000eb0504` | reloads pointer at `+0x88` from the singleton at `+0xae0` | I |
| `0x7000eb0524` | empty function, 5 lines: prologue and return only; one caller, so an unreachable stub in practice | I |
| `0x7000eb0528` | per-frame score-post wait: logs the waiting message, builds a timestamp and polls the score-post... | C |
| `0x7000eb0a20` | builds the seconds-suffix clock string into a `0xff`-byte stack buffer | C |
| `0x7000eb0bf4` | queries `f_700108656c`, and if not 1 tails `f_70010834d8` | I |
| `0x7000eb0c38` | advances the score-post state, polling `f_70000a75a0` and `f_7001086c48` | I |
| `0x7000eb0d2c` | closes a message box via `f_7000eb3b94` and `f_700133fcc0` | I |
| `0x7000eb108c` | returns 1 while the online score post is still running and 0 once it is done | C |
| `0x7000eb1170` | clears UI with `f_700133fcc0` then virtual-calls slot `0x58` | I |
| `0x7000eb11b0` | checks word at `+0x30` and calls `f_7000a57d6c` on the `+0x678` object | I |
| `0x7000eb127c` | tests a bit of mask `0x3c1` by index at `+0x0` | I |
| `0x7000eb1298` | calls `f_700108656c` then `f_7001083520` on the `+0x798` object | I |
| `0x7000eb12e0` | opens a message box after checking `f_70008dc780` state | I |
| `0x7000eb1474` | tests `+0x18c` equal to 1 and stores a flag at `+0x2c` | I |
| `0x7000eb150c` | on state check, calls `f_7000f34460` and clears word at `+0x398` | I |
| `0x7000eb1544` | shows the re-connect-account prompt when the account check comes back false | C |
| `0x7000eb15c8` | clears one of six slots at `+0x30` indexed by `x1` | I |
| `0x7000eb15dc` | stores the `f_7000a4a668` result bit at `+0x19` | I |
| `0x7000eb1610` | empty stub returning 0 | H |
| `0x7000eb1618` | combines checks on `+0xe58`==7 and `f_70008e0510` results | I |
| `0x7000eb171c` | returns `f_70000a7660` result masked by the flag at `+0x14` | I |
| `0x7000eb174c` | setter: stores the byte `x1` at (`x0` + `x2`) + `0x15` | I |
| `0x7000eb1758` | tests whether slot `x1` at `+0x30` equals 1 | I |
| `0x7000eb1780` | predicate: returns 1 when the int at `+0x0` equals 2 | I |
| `0x7000eb1790` | returns true when state word at `+0x0` is 10 or 12 | I |
| `0x7000eb17a4` | getter: returns the byte at `+0x2c`; read by the pitcher-selecting caller `0x7000f2bc50` | I |
| `0x7000eb17ac` | game-state update reading the `+0x778` object with four virtual dispatches, then tail-calls f_7000d... | I |
| `0x7000eb21b0` | handles the interactive-prompt exit via `f_70010a5544` and `f_70010a7764` | I |
| `0x7000eb2410` | ORs flags from `+0xc` into `+0x54`, calls `f_70010a5544` | I |
| `0x7000eb2554` | fires id `0x1ba` through `f_70005e8834` and `f_70005e6b40` | I |
| `0x7000eb25b8` | reads state word `0x9c8` from the manager at `+0xc00` | I |
| `0x7000eb2640` | compares state word at `+0x9cc` against its argument | I |
| `0x7000eb2690` | compares counters `0x9cc` and `0x9d4` with a byte at `+0x17` | I |
| `0x7000eb26e0` | fires id `0x151` through `f_70005e8834` and `f_70005e6b40` | I |
| `0x7000eb271c` | fires id `0x152` through `f_70005e8834` and `f_70005e6b40` | I |
| `0x7000eb2758` | fires id `0x153` through `f_70005e8834` and `f_70005e6b40` | I |
| `0x7000eb27a0` | sums state counters `0x9c8` and `0x9cc` and compares | I |
| `0x7000eb287c` | converts `+0x50` to a bool, calls `f_70005e8638`, clears `+0x58` | I |
| `0x7000eb2918` | indexes a slot by `f_7000a57d6c` result and fires `f_70005e8834` | I |
| `0x7000eb29a8` | sets state 6, tears down the message box, clears `+0xd` | I |
| `0x7000eb2a00` | formats counters `0x9c8` and `0x9cc` into a timer string | I |
| `0x7000eb2ac0` | operator delete thunk: tail-calls free on this; vtable slot 1 | C |
| `0x7000eb2ac4` | thunk resolving the element pointer from `+0x10` and `+0x20` then dispatching its virtual call | I |
| `0x7000eb2ae0` | stores the message-box state at `+0x4` and shows the teammate-quit text through the display helper | C |
| `0x7000eb2c60` | thunk whose only operation is a tail call to the opponent-panel layout builder `f_7000eb2c70` | C |
| `0x7000eb2c70` | vtable slot 599: writes the opponent panel pause times, level, captain and pause flags, then tail... | C |
| `0x7000eb2e6c` | loads the `DisplayText` UI resource, builds the message with snprintf and hands it to `f_7000eb2ae0` | C |
| `0x7000eb30fc` | destructor: installs the vtable at `+0x0`, destroys the child at `+0xb70`, frees it and tails f_7000d... | I |
| `0x7000eb3198` | deleting destructor: calls `f_7000eb30fc` then frees the object | C |
| `0x7000eb31bc` | fills a two-part label with a seconds suffix, resetting and refilling the text nodes around f_700... | C |
| `0x7000eb35f0` | setter: writes 2 to the int at `+0x18` and returns 0 | I |
| `0x7000eb3600` | setter: writes -1 into the int at `+0x18` and 0 into the following int | I |
| `0x7000eb3610` | looks up table at `+0x884` by value at `+0x1c` minus 4 | I |
| `0x7000eb3638` | looks up table at `+0x8b0` by value at `+0x1c` minus 1 | I |
| `0x7000eb3660` | getter: returns the byte at `+0x40` | I |
| `0x7000eb3668` | `TurnOFFMessageBox` handler: jumps through a byte table on the box id at `+0x1c` minus 4 to hide the... | C |
| `0x7000eb3b94` | logs the turn-off of message box id from `+0x18` and forwards the hide to `f_7000899ae4` | C |
| `0x7000eb3c50` | logs the turn-on of a message box with both ids, then shows it through the display helpers | C |
| `0x7000eb3d9c` | second turn-off path: handles box ids 2 and 5 with separate teardown branches | C |
| `0x7000eb40bc` | tests `f_7000d88258`(`0x32`, this`+0x10`) then plays UI sounds | I |
| `0x7000eb4318` | message-box button handler: sends the two select buttons to the turn-off paths `f_7000eb3668` and f... | C |
| `0x7000eb45b4` | returns true when `+0x1c` is `0x10` and `+0x18` in 1..3 | I |
| `0x7000eb45e0` | on state `0x10` calls `f_7000ec03c0` and the sound helpers | I |
| `0x7000eb466c` | on state `0x10` and `+0x18` in 1..2 tails `f_7000899ae4` | I |
| `0x7000eb46b0` | if object at `+0x10` exists, tails `f_7000899ae4` with -1.0f | I |
| `0x7000eb46d0` | thin thunk: its only operation is a tail call to `f_7000eb40bc`; vtable slot 2 | I |
| `0x7000eb46d4` | empty function, 5 lines: prologue and return only; vtable slot 3 of the message-box class | I |
| `0x7000eb46d8` | operator delete thunk: tail-calls free on this; vtable slot 1 | C |
| `0x7000eb46dc` | empty function, 5 lines: prologue and return only; vtable slot 4 | I |
| `0x7000eb46e0` | empty function, 5 lines: prologue and return only; vtable slot 5 | I |
| `0x7000eb46e4` | three-entry vtable slot 1: calls `f_700088feb8`, then tails `f_70008b8530` | I |
| `0x7000eb4708` | thunk resolving the element pointer from `+0x10` and `+0x20` then dispatching its virtual call | I |
| `0x7000eb4724` | parses an argument with atoi then updates via `f_700065efb0`/`f_700065f2e0` | C |
| `0x7000eb4870` | parses an argument with atoi, calls `f_7001868870` and `f_700065f2e0` | C |
| `0x7000eb49e0` | parses an argument with atoi then updates via `f_700065efb0`/`f_700065f8e0` | C |
| `0x7000eb4b3c` | parses an argument with atoi, calls `f_7001868870` and `f_700065f2e0` | C |
| `0x7000eb4cf4` | parses an argument with atoi, calls `f_7001868870` and `f_700065f2e0` | C |
| `0x7000eb4eac` | virtual-calls slot `+0x80` with selector 0xb, then `f_70000b4430` | I |
| `0x7000eb5294` | sets supported controller style 3 and initialises once | C |
| `0x7000eb53c0` | fires UI event `0x33` via `f_70005e6b40` | I |
| `0x7000eb53f0` | parses an argument with atoi and sends it to `f_70005e6b40` | C |
| `0x7000eb5438` | parses an argument with atoi and sends it to `f_70005e6b40` | C |
| `0x7000eb5480` | fires UI event `0x36` via `f_70005e6b40` | I |
| `0x7000eb54b0` | thunk whose only operation is a tail call to the dummy-panel layout builder `f_7000eb54c0` | C |
| `0x7000eb54c0` | vtable slot 600: writes the dummy panel pointers and a size of `0x20`, then tails `f_7000df0950` | C |
| `0x7000eb5530` | OnRamp_Panels slot 8: resets with `f_7000df0e34` and fills the first panel text when the index is a... | I |
| `0x7000eb5594` | OnRamp_Panels slot 9: the same reset-and-refill for the second panel text node, one call shorter | I |
| `0x7000eb55f0` | constructor: installs vtable and zeroes word at `+0x98` | I |
| `0x7000eb5624` | tail-call stub: vtable slot 0 of the OnRamp_Panels panel, forwards straight to `f_70007e10f0` | I |
| `0x7000eb5628` | deleting destructor: calls `f_7000eb5624` then frees the object | C |
| `0x7000eb564c` | empty-body tailcall to `f_70007df4cc`; vtable slot 6 of the OnRamp_Panels panel class | I |
| `0x7000eb5650` | empty-body tailcall to `f_70007df4d0`; vtable slot 7 of the OnRamp_Panels panel class | I |
| `0x7000eb5654` | name getter: returns the address of the "`OnRamp_Panels`" literal at `x0+0x1e9` | C |
| `0x7000eb5660` | writes a 24-byte descriptor into *`x8`: pointer to the `+0x718` sub-object's data and the `+0x8d0` field | I |
| `0x7000eb5684` | deleting-destructor thunk: tail-calls free on `x0` (vtable slot 1 of 6) | C |
| `0x7000eb5688` | container insert: compares the double at `+0x18` with `x3`, then tail-calls `f_700089b3c0` on the `+0x10`... | I |
| `0x7000eb5714` | virtual-call trampoline: bails when `x1`, its `+0xc0` field or the `+0x18` double check fails, else one... | I |
| `0x7000eb5764` | getter: returns the 64-bit field at `+0x18` (vtable slot 4) | I |
| `0x7000eb576c` | constant getter: always returns 1 (vtable slot 5) | I |
| `0x7000eb5774` | destructor helper: runs `f_700088feb8`, then tail-calls `f_70008b8530` (vtable slot 1 of 3) | I |
| `0x7000eb5798` | adjustor thunk: adds (*(`x0+0x20`)>>1) to the pointer at `+0x10`, then forwards the virtual call | I |
| `0x7000eb57c0` | tail-call stub into `f_7000eb57d0`, the function that quotes "Both Foul Poles" | C |
| `0x7000eb57d0` | stadium-creator prop setup: fills the "`Create Prop`"/"`Stadium`"/"`Camera`" option tables, then... | C |
| `0x7000eb6890` | grows a vector of 8-byte elements with operator new and memmove | C |
| `0x7000eb6ab4` | empty stub returning 0 | H |
| `0x7000eb6abc` | fetches an object with `f_70003e8730` and dispatches to `f_7001913954` | I |
| `0x7000eb6b74` | inserts into a vector using memcpy/memmove, operator new and delete | C |
| `0x7000eb6cb8` | free thunk: single tail call to free; vtable slot 1 of 6 | C |
| `0x7000eb6cbc` | adjustor thunk forwarding through `x2`: object = *(`x0+0x10`) + (*(`x0+0x20`)>>1), then dispatch | I |
| `0x7000eb6cd8` | free thunk for the next sibling vtable: one tail call to free; slot 1 of 6 | C |
| `0x7000eb6cdc` | same insert shape as its twin: double compare at `+0x18` against `x3`, then tail-call `f_700089b3c0` | I |
| `0x7000eb6d68` | virtual-call trampoline: null and `+0xc0` checks on `x1` plus the `+0x18` double, then one indirect dis... | I |
| `0x7000eb6db8` | getter: returns the 64-bit field at `+0x18` of this vtable's object | I |
| `0x7000eb6dc0` | constant getter: returns 1 at slot 5 of this vtable | I |
| `0x7000eb6dc8` | destructor helper: call `f_700088feb8` then tail-call `f_70008b8530` | I |
| `0x7000eb6dec` | adjustor thunk using `x4` as the target register: adjusts `+0x10` by (*(`x0+0x20`)>>1) then dispatches | I |
| `0x7000eb6e10` | allocates aligned storage with operator new, throwing bad_array_new_length | C |
| `0x7000eb7070` | initialises a small header: base pointer, `+0x8` zero, `+0x14` two | I |
| `0x7000eb7088` | sets the screen state id at `+0x14` to 2 (stadium-creator screen, vtable slot 3) | I |
| `0x7000eb7094` | stadium-creator start: calls `f_7000f2598c` with id `0x11` on the `+0x5d8` object, touches `+0xaa8`, clea... | I |
| `0x7000eb7108` | sets the `+0x220` byte to 1, calls `f_7001087120` on the `+0x798` object, then clears the same word | I |
| `0x7000eb717c` | stadium-creator update: virtual call through the `+0x128` object's slot `+0x38`, then `f_7000f34134`/f_... | I |
| `0x7000eb72a0` | empty function, 5 lines: prologue and return only (stadium-creator vtable slot 8) | I |
| `0x7000eb72a4` | empty function, 5 lines: prologue and return only (slot 9) | I |
| `0x7000eb72a8` | empty function, 5 lines: prologue and return only (slot 10) | I |
| `0x7000eb72ac` | empty function, 5 lines: prologue and return only (slot 0) | I |
| `0x7000eb72b0` | free thunk: single tail call to free (stadium-creator vtable slot 1) | C |
| `0x7000eb72b4` | state-name getter: returns the address of the "`GAME_STATE_STADIUM_CREATOR`" literal at `x0+0x4d0` | C |
| `0x7000eb72c0` | empty function, 5 lines: prologue and return only (slot 4) | I |
| `0x7000eb72c4` | returns 0 (stadium-creator vtable slot 11) | I |
| `0x7000eb72cc` | returns 0 (vtable slot 12) | I |
| `0x7000eb72d4` | returns 0 (vtable slot 13) | I |
| `0x7000eb72dc` | returns 0 (vtable slot 14) | I |
| `0x7000eb72e4` | returns 0 (vtable slot 15) | I |
| `0x7000eb72ec` | returns 0 (vtable slot 16) | I |
| `0x7000eb72f4` | returns 0 (vtable slot 17) | I |
| `0x7000eb72fc` | returns 0 (vtable slot 18) | I |
| `0x7000eb7304` | returns 0 (vtable slot 19) | I |
| `0x7000eb730c` | returns 0 (vtable slot 20) | I |
| `0x7000eb7314` | returns 0 (vtable slot 21) | I |
| `0x7000eb731c` | returns 0 (vtable slot 22) | I |
| `0x7000eb7324` | returns 0 (vtable slot 23) | I |
| `0x7000eb732c` | returns 1 (vtable slot 24) | I |
| `0x7000eb7334` | returns 0 (vtable slot 25) | I |
| `0x7000eb733c` | returns 0 (vtable slot 26) | I |
| `0x7000eb7344` | returns 0 (vtable slot 27) | I |
| `0x7000eb734c` | returns 0 (vtable slot 28) | I |
| `0x7000eb7354` | returns 0 (vtable slot 29) | I |
| `0x7000eb735c` | returns 1 (vtable slot 30) | I |
| `0x7000eb7364` | unreachable trap stub: 12-byte body holding 2 `rt_udf` sites (vtable slot 31) | I |
| `0x7000eb7370` | tail-call stub into `f_7000eb7380`, the lineup-position builder | C |
| `0x7000eb7380` | lineup-position setup: zeroes the `+0xb0`..`+0xf0` slots of the `+0xab0` object and copies `0x20` bytes f... | C |
| `0x7000eb7448` | looks up player data at `+0x760` by id `0xd06`, extracts packed float | I |
| `0x7000eb7554` | builds a summary via `f_700076c1e0` and `f_7000574c40` | I |
| `0x7000eb77c0` | calls `f_70004102c0` once and returns 0 | I |
| `0x7000eb77d8` | virtual voice-parameter setter with strlen check, calls `f_7000df0f50` | C |
| `0x7000eb788c` | virtual voice-parameter setter variant, calls `f_7000df0f50` | C |
| `0x7000eb7938` | constructor: installs vtable, clears `+0x98` and `+0xa4`, sets `+0xa0` | I |
| `0x7000eb7978` | `TodaysGames` screen init: calls `f_700075aaac` on the `+0x98` sub-object and fetches text id `0xd06` | C |
| `0x7000eb79e0` | builds a path with `f_7000497130`, puts, clears flag at `+0xa90` | C |
| `0x7000eb7a9c` | prints with puts then builds a `%s`/`%s` path via `f_7000497130` | C |
| `0x7000eb7b7c` | guards on pointer at `+0xda8` and reads `LD16[+0x32]` before formatting | I |
| `0x7000eb7c64` | deleting destructor: calls `f_70007e10f0` then frees the object | C |
| `0x7000eb7c88` | name getter: returns the address of the "`TodaysGames`" literal at `x0+0x186` | C |
| `0x7000eb7c94` | writes a 24-byte descriptor from the `+0xac0` object's `+0x10` data and its first field into *`x8` | I |
| `0x7000eb7cb8` | free thunk: one tail call to free; slot 1 of the `TodaysGames` helper vtable | C |
| `0x7000eb7cbc` | container insert: double compare at `+0x18` against `x3`, then tail-call `f_700089b3c0` for the `+0x10` a... | I |
| `0x7000eb7d48` | virtual-call trampoline: checks `x1`, its `+0xc0` field and the `+0x18` double before one indirect disp... | I |
| `0x7000eb7d98` | getter: returns the 64-bit field at `+0x18` | I |
| `0x7000eb7da0` | constant getter: returns 1 | I |
| `0x7000eb7da8` | destructor helper: `f_700088feb8` then tail-call `f_70008b8530` | I |
| `0x7000eb7dcc` | adjustor thunk: adds (*(`x0+0x20`)>>1) to *(`x0+0x10`) and dispatches through `x4` | I |
| `0x7000eb7de8` | allocates one byte, constructs via `f_7000eb7e68`, stores at `+0x478` | C |
| `0x7000eb7e1c` | destroys the object at `+0x478` via `f_7000eb7eb4` and free | C |
| `0x7000eb7e58` | hot accessor (17 callers): returns the pointer at `+0x478` of `x8` | I |
| `0x7000eb7e68` | constructor: clears `+0x0` and registers ids `0x215` and `0x1b3` | I |
| `0x7000eb7eb4` | unregisters ids `0x215` and `0x1b3` | I |
| `0x7000eb7ef0` | dispatches ids `0x1b3` and `0x215` to `f_7000eb7f38` | I |
| `0x7000eb7f38` | resolves the object at `+0xb38` and tails `f_7001823874` | I |
| `0x7000eb86e0` | reads player at `+0x6a0` and calls `f_7000eb8850` with stack arguments | I |
| `0x7000eb8850` | sets up a plate appearance via `f_7001823914` and `f_70018238c8` | I |
| `0x7000eb8e60` | game-event handler: reads `+0xb38` and `+0x5e0`, calls `f_7000ebb1d0` | I |
| `0x7000eb9760` | at-bat assignment pass: logs "`Pitcher in DH game does not get at-bats assigned.`" after 1,630 el... | C |
| `0x7000ebb1d0` | walks a player list formatting with `f_700184ad00` and `f_700184aecc` | I |
| `0x7000ebb848` | zeroes the 3-byte record at `x0` (`+0x0` u16 and `+0x2` u8) | I |
| `0x7000ebb854` | creates the object for slot `+0x480` via operator new and `f_70005e6830` | C |
| `0x7000ebb904` | destroys slot `+0x480`: frees, unregisters id `0x11b` | C |
| `0x7000ebb994` | dispatches at-bat result events and sets byte at `+0x1` | I |
| `0x7000ebba0c` | handles a pinch-run at bat: tests bit 4 of `+0xc` | I |
| `0x7000ebbc04` | at-bat record handler: reads the type byte at `+0xe` and builds the recorded-at-bat message via f_7... | C |
| `0x7000ebc418` | overturned-call path: skips when the `+0xe58` object is null, else builds the removed-at-bat messag... | C |
| `0x7000ebc5b0` | pinch-runner at-bat branch: only for `x2` <= 2, logs through `f_7001833948` and `f_7000505298`'s format | C |
| `0x7000ebc75c` | tail-call stub into `f_7000ebb854`; only caller `0x7000e2e4b0` | I |
| `0x7000ebc760` | tail-call stub into `f_7000ebb904`; 16-byte body with 3 trap sites | I |
| `0x7000ebc770` | builds bullpen and offense summary text via `f_700075a844` | I |
| `0x7000ebc9c0` | builds a last-N-games summary via `f_700075a844` and `f_70007639d0` | I |
| `0x7000ebcc70` | sums five packed stat counters over games into floats | I |
| `0x7000ebcee0` | loops game records via `f_7001811944`, writes five sums | I |
| `0x7000ebd110` | totals stats then writes three floats via `f_700076df98` | I |
| `0x7000ebd3a0` | counts games meeting a filter, converts count to float | I |
| `0x7000ebd5d0` | sums two counters over games and writes floats | I |
| `0x7000ebd850` | walks records via `f_7001811970` and stores six stats | I |
| `0x7000ebda60` | looks up a game via `f_7001812650`, aggregates six stats | I |
| `0x7000ebdce0` | per-game aggregate builder using `f_700076df98` and `f_700076e004` | I |
| `0x7000ebdfa0` | aggregates this-series offense stats into eight floats | I |
| `0x7000ebe2b0` | aggregates this-series pitching stats and stores totals | I |
| `0x7000ebe530` | aggregates last-series offense stats via `f_700076d884` | I |
| `0x7000ebe8a0` | aggregates last-series pitching stats into output fields | I |
| `0x7000ebeb70` | decodes packed game records and totals streak counters | I |
| `0x7000ebed40` | computes last-N-game averages and writes eight outputs | I |
| `0x7000ebef90` | computes four last-N-game stat blocks | I |
| `0x7000ebf280` | computes last-N-appearance pitching totals | I |
| `0x7000ebf530` | computes a last-N-game batting split | I |
| `0x7000ebf8a0` | computes appearance stats, writes ten halfword fields | I |
| `0x7000ebfc20` | builds a two-number record summary from game data | I |
| `0x7000ebff90` | builds a record summary, stores twelve halfwords | I |

</details>
<details>
<summary><code>0x7000ec0000</code> to <code>0x7000efffff</code> · 441 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000ec02cc` | compares two float pointers, returns 0 or 1 | I |
| `0x7000ec0320` | float compare then forwards to `f_70004b8eb8` | I |
| `0x7000ec037c` | stores `x0` into the `+0xb48` slot and tail-calls `f_70004b8eb8` with the "`onlineig`" display text at... | C |
| `0x7000ec03a4` | clears the two qwords at `+0x488` and `+0x490` | I |
| `0x7000ec03c0` | getter: forwards `+0x490` field to `f_70004b8f34` | I |
| `0x7000ec03f0` | getter: forwards `+0xb50` field and flag to `f_70004b900c` | I |
| `0x7000ec0424` | forwards three arguments to `f_70004b9054` through `+0xb50` | I |
| `0x7000ec0460` | initialises a big struct and sets `+0x9c` to 1 | I |
| `0x7000ec04b4` | releases three heap buffers and resets `+0x18`/`+0x30` | I |
| `0x7000ec051c` | registers resource ids `0x13f` and `0xdc` via `f_70005e6830` | I |
| `0x7000ec07d0` | releases resource ids `0x13f`, `0xdc`, `0x2b5` via `f_70005e69d0` | I |
| `0x7000ec0a00` | state handler: branches on state 3 and rebuilds two vectors | I |
| `0x7000ec1174` | state dispatcher: calls `f_7001824b74`(`0x15`), branches on the returned byte, then runs one of four... | I |
| `0x7000ec15ac` | resets flags `+0x1`/`+0x3` then tests state 4 or 5 | I |
| `0x7000ec1778` | calls two virtual slots `+0xf8` then tests a condition | I |
| `0x7000ec1914` | tests object flag `+0x28` and builds an entry vector | I |
| `0x7000ec1ab8` | queries two virtual slots and returns a constant result | I |
| `0x7000ec1b74` | on flag `+0x3`, formats a name and sets `+0x8d` | I |
| `0x7000ec1db8` | double virtual dispatch then formats and appends a record | I |
| `0x7000ec20c4` | on flag `+0x1`, rebuilds the two entry vectors | I |
| `0x7000ec2180` | large handler: fills name buffers and rebuilds stat vectors | I |
| `0x7000ec3214` | resets a container, freeing buffers above `0x20`/`0x41f`, clears `+0x6` | I |
| `0x7000ec32d4` | builds entries and stores a count at `+0x9c` | I |
| `0x7000ec3430` | indexes the `+0x18` array by the `+0x14` field | I |
| `0x7000ec34a4` | guarded handler: on flag `+0x6` walks objects into vectors | I |
| `0x7000ec38a8` | compares two players' packed stats via `f_700181a81c` | I |
| `0x7000ec3ae4` | checks three flags then tail-dispatches virtual slot `+0xe8` | I |
| `0x7000ec3b6c` | on flag `+0x1`, compares two stat ids and records a match | I |
| `0x7000ec3cf8` | formats a player name into `+0x60` and sets `+0x8c` | I |
| `0x7000ec3f58` | compares flags `+0x3` and `+0x4` then calls `f_7000ec4c28` | I |
| `0x7000ec4028` | reads stat id `+0x4` and sets flags `+0x20`/`+0x21` | I |
| `0x7000ec41a8` | fills a `0x20`-byte record from a stat id lookup | I |
| `0x7000ec44f0` | prepares a record then inserts it via `f_7000ec4d30` | I |
| `0x7000ec467c` | if type `+0x8` equals 6, looks up entry and clears `+0x22` | I |
| `0x7000ec46f0` | grows a vector of `0x28`-byte elements via operator new | I |
| `0x7000ec48b0` | grows a `0x40`-stride vector then tail-calls `f_7000ec4a24` | I |
| `0x7000ec4a24` | compares two player ids and returns 0 or 1 | I |
| `0x7000ec4ab0` | clears a name buffer then copies and appends text | I |
| `0x7000ec4b68` | rebuilds a name string then calls `f_700185d334` | I |
| `0x7000ec4c28` | returns whether the player qualifies (flag checks, count `0x28`) | I |
| `0x7000ec4d30` | grows the vector at `+0x40` then tail-calls `f_7000ec4e64` | I |
| `0x7000ec4e64` | lazily creates and initialises the `+0x498` object | I |
| `0x7000ec4eac` | frees the `+0x498` object and clears the pointer | I |
| `0x7000ec4ef4` | sets the byte flag `+0x6` through the `+0xb58` object | I |
| `0x7000ec4f0c` | tail-calls `f_7000ec3214` on the `+0x498` object | I |
| `0x7000ec4f1c` | `std::vector` length-error path: calls the throw helper `f_700000e650` for the `+0x4c0` `vector`, then... | C |
| `0x7000ec4f30` | second `std::vector` length-error helper: calls `f_700000e650` on the `+0x4c0` `vector` then chains to... | C |
| `0x7000ec4f44` | `std::vector` length-error helper: calls `f_700000e650` for the `+0x4c0` `vector` and returns; 2 traps | C |
| `0x7000ec4f60` | tail-call stub into `f_7000ec4f70`, the half-inning table builder | C |
| `0x7000ec4f70` | half-inning table data: writes the `CURRENT_PITCHER`/`CURRENT_BATTER`/`AB_OFFSET` keys, then tail... | C |
| `0x7000ec5c24` | very large routine (3,688 elided ops) that quotes "`Found Home!`" and "`Tonight`" and ends by cal... | C |
| `0x7000ec9624` | hashes `x1` (times `0x6667` then divide-by-10 magic) and tail-calls `f_70001ea690`; the other path adds... | I |
| `0x7000ec96a8` | tests entry type `0x16` and the `0xffff` sentinel | I |
| `0x7000ec9750` | writes four entry fields from an indexed table | I |
| `0x7000ec98b0` | finds an entry by index up to 15 and compares its id | I |
| `0x7000ec9934` | resets the entry fields `+0x240` through `+0x268` | I |
| `0x7000ec9c98` | fetches a singleton and returns its `+0x8` field | I |
| `0x7000ec9cc8` | clears two buffer ranges and stores the `0xffff` sentinel | I |
| `0x7000ec9d14` | lazily allocates the `+0x4a0` buffer and registers it | I |
| `0x7000ec9e00` | frees the `+0x4a0` buffer and releases its handle | I |
| `0x7000ec9ec0` | builds a player-name block: zeroes `+0x8`/`+0x1c`/`+0xe0`/`+0xf0` and picks among "`Goldy`", "... | C |
| `0x7000eca668` | randomised id dispatch: calls rand, compares `x0` with `0x247` and `0x173`, and jumps through the `+0xba`... | I |
| `0x7000ecaaa8` | returns whether a `+0x4a0` object exists, storing it | I |
| `0x7000ecaad8` | constructs an object, storing the `+0xa48` vtable at `+0x0` | I |
| `0x7000ecab18` | slot 35: copies a string and tests a `0x100000` bit | I |
| `0x7000ecad78` | indexes the `0x790`-byte record table at `+0x7d8` with (`x1` & `0x7f`) and returns the record's `+0x14` int | I |
| `0x7000ecad98` | setter for the current index at `+0x8` (vtable slot 10) | I |
| `0x7000ecada0` | advances the index at `+0x8`, wrapping to 0 when it would reach the `+0x14` count; returns 1 | I |
| `0x7000ecadc0` | steps the index at `+0x8` back one, wrapping to the `+0x14` count; returns 1 | I |
| `0x7000ecade0` | maps the `+0x8` index to a 12-byte entry in the `+0x20` table and tail-calls `f_7000f30020` unless the... | I |
| `0x7000ecae18` | slot 0: installs vtable then frees the `+0x20` buffer | I |
| `0x7000ecae60` | slot 1: installs vtable, frees `+0x20` then this | I |
| `0x7000ecaea8` | initialises an object against the `+0xcc8` sub-object | I |
| `0x7000ecaf90` | slot 0: locks a mutex, takes the thread, installs vtable | I |
| `0x7000ecb140` | slot 1: runs `f_7000ecaf90` then frees the object | I |
| `0x7000ecb164` | help overlay constructor: allocates `0x40` bytes, loads the help layout ("`help-ig`") and installs... | C |
| `0x7000ecb300` | copies name bytes into four objects at `+0xd40`..`+0xd60` | I |
| `0x7000ecb458` | slot 11: allocates and constructs about twenty sub-objects | I |
| `0x7000ecb97c` | help overlay teardown: releases the `+0x778` object with `f_7000f325e4`, then tail-calls `f_7000db71dc` | I |
| `0x7000ecb9b0` | help overlay update: sets the `+0x850` flag, calls `f_7001824b74`(`0x13`) and runs the `f_7000d1b870`/f_7... | I |
| `0x7000ecbb50` | copies names and sets type bytes `+0xa3`..`+0xa5` | I |
| `0x7000ecbd5c` | help overlay draw: checks the `+0xbd8` byte, then runs `f_7000ed2780`/`f_7000ed54b0` and `f_7000ecc12c` | I |
| `0x7000ecc12c` | clears fields selected by an 8-bit mask | I |
| `0x7000ecc2c8` | forwards through the `+0x8` child's virtual method at vtable `+0x38`, then processes the result (110... | I |
| `0x7000ecc47c` | forwards through the `+0x8` child's vtable slot `+0x48`, then works on the object at `+0x10` | I |
| `0x7000ecc5e0` | forwards through the `+0x8` child's vtable slot `+0x50` and handles the result; 32 indirect calls, 3... | I |
| `0x7000ecc890` | clears the help override: runs `f_70004ef9d4`(`"Help_ClearOverride"`) and `f_70010ad304`, then nulls th... | C |
| `0x7000ecc9c4` | shared stub (15 callers): passes 0 as the first argument to `f_70005e85a0` and tail-calls it | I |
| `0x7000ecc9cc` | pause-menu helper: calls the `+0x798` object's virtual slot `+0x58` with `x1`=1, then `f_7000ea5cb4`/f_70... | I |
| `0x7000ecca64` | checks state `0x15` then applies sub-state 0xf | I |
| `0x7000eccab4` | returns whether the `+0x18` sub-object matches a value | I |
| `0x7000eccaec` | forwards the boolean (`x1` & 1) to `f_7000f1e988` on the `+0xac8` object when that object exists | I |
| `0x7000eccb08` | queries the `+0xac0` object: returns non-zero when its `+0x58` int is set, 0 when the object is null | I |
| `0x7000eccb30` | functor deleting-destructor thunk: tail-calls free (vtable slot 1 of 7) | C |
| `0x7000eccb34` | allocates a `0x10`-byte functor holding vtable `+0xbf0` | I |
| `0x7000eccb58` | functor vtable install: stores the vtable at `+0xbf0` into *`x1` | I |
| `0x7000eccb68` | empty function, 5 lines: prologue and return only (functor vtable slot 4) | I |
| `0x7000eccb6c` | functor destroy thunk: one tail call to free (slot 5) | C |
| `0x7000eccb70` | functor invoke: loads the int at *`x1`, calls `f_70010ad2c0`, then tail-calls `f_70010af8a0` | I |
| `0x7000eccb94` | second functor's destroy thunk: tail-calls free (vtable `0x70021dbc38` slot 1) | C |
| `0x7000eccb98` | allocates a `0x10`-byte functor with vtable `+0xc38` | I |
| `0x7000eccbbc` | functor vtable install for the second family: stores the vtable at `+0xc38` into *`x1` | I |
| `0x7000eccbcc` | empty function, 5 lines: prologue and return only (second functor vtable slot 4) | I |
| `0x7000eccbd0` | second functor's destroy thunk: one tail call to free (slot 5) | C |
| `0x7000eccbd4` | second functor invoke: calls `f_70010ad2c0` then tail-calls `f_70010afae4`; 2 traps | I |
| `0x7000eccbf0` | calls `f_700185d104` twice: on the object `+0x138` and on the sub-object `0x550` past that pointer | I |
| `0x7000eccc1c` | registers handle `0x236` with a small vtable object | I |
| `0x7000eccc90` | dispatches ids `0x22f` to `0x231` to `f_7000eccd74` | I |
| `0x7000ecccf4` | releases handles `0x236` and `0x230` via `f_70005e69d0` | I |
| `0x7000eccd50` | destroys via `f_7000ecccf4` then frees the object | I |
| `0x7000eccd74` | switches on an index up to 8 to fill the stat result | I |
| `0x7000ecd0e8` | on flag `+0x8`, writes a field and notifies `f_7000db8b78` | I |
| `0x7000ecd1b8` | slot 2: fills a table from `+0x728` sub-object getters | I |
| `0x7000ecd594` | stores `x8` into the `+0x2c` field and returns 0 | I |
| `0x7000ecd5a4` | sets the `+0x20` field to 2 and returns 0 | I |
| `0x7000ecd5b4` | clears the `+0x20` field to 0 and returns 0 | I |
| `0x7000ecd5c0` | tests a per-index counter at `+0x12c` against 2 | I |
| `0x7000ecd600` | sets `+0x2c` from whether the `+0x30` state is below 7 | I |
| `0x7000ecd624` | sets state `+0x24` to 2 and branches on `+0x30` (8 or 9) | I |
| `0x7000ecd688` | resets `+0x24` and clears `+0x30` when it is at least 7 | I |
| `0x7000ecd6a4` | sets `+0x28` to 2 and clears the `+0x23c` flag | I |
| `0x7000ecd6ac` | clears the `+0x23c` byte and sets the `+0x28` field to 2, returning 0 | I |
| `0x7000ecd6c0` | clears `+0x28` and conditionally `+0x38` and `+0x23c` | I |
| `0x7000ecd6dc` | empty function, 5 lines: prologue and return only (box vtable slot 3) | I |
| `0x7000ecd6e0` | box timer tick: subtracts 1 from the float at `+0x2c` and, when it is no longer positive, tests +0x... | I |
| `0x7000ecd770` | dispatches by entry type through the `f_700089`* accessors | I |
| `0x7000ecd860` | handles type 2 by calling four `f_700089`* accessors | I |
| `0x7000ecd924` | empty function, 5 lines: prologue and return only; called from the challenge-play state at `0x7001`... | I |
| `0x7000ecd928` | returns whether the `+0x30` state lies in 1 to 6 | I |
| `0x7000ecd93c` | empty function, 5 lines: prologue and return only; single caller `0x700109e964` | I |
| `0x7000ecd940` | dispatches the `+0x28` state to `f_7000ecda2c` | I |
| `0x7000ecda2c` | manager-signal selector: stores `x1` at `+0x34` and picks "`Offspeed`"/"`Fastball`"/"... | C |
| `0x7000ecdb94` | on state 2, stores the `+0x23c` flag and animates `+0x38` | I |
| `0x7000ecdc10` | tail-call stub into `f_7000ecdc20`, the challenge-timer builder | C |
| `0x7000ecdc20` | challenge-timer screen data: writes the `CHALLENGE_TIMER`/`CALL`/`RESULT`/`TEAM`/`TIP_HEADER` key... | C |
| `0x7000ecdd8c` | manager-suggestion prompt: formats "`:%02d To Challenge`" around "`Manager Suggestion`" and clear... | C |
| `0x7000ece1ac` | slot 1: runs `f_7000dc8610` then frees this | I |
| `0x7000ece1d0` | destructor helper for the challenge vtable: `f_700088feb8` then tail-call `f_70008b8530` | I |
| `0x7000ece1f4` | adjustor thunk: object = *(`x0+0x10`) + (*(`x0+0x20`)>>1), then indirect dispatch through `x4` | I |
| `0x7000ece210` | returns whether the `+0xca8` object pointer is set | I |
| `0x7000ece240` | tail-call stub into `f_7000ece250`, the confirm-bar builder | C |
| `0x7000ece250` | confirm-bar screen data: writes `ACCEPT`/`CANCEL_CONFIRM_BAR_`* and `MESSAGE` keys from `+0xe98`, t... | C |
| `0x7000ece52c` | Game Complete summary: strncpy's the title and formats "`Game %d Complete`" before `f_70008e0510`/f... | C |
| `0x7000ecea9c` | `MomentResult` screen build: tests `f_7000d88258`(`0x22`) and fills the `+0x8` panel (217 elided ops) | C |
| `0x7000ecef18` | queries the `+0x728` object via `f_7000d1f840` and `f_7000d1f898` | I |
| `0x7000ecef68` | reads two `+0xfd0` flags and calls `f_70008e0510` | I |
| `0x7000eceffc` | returns whether the mapped entry's `+0x1c` float is below 1.0 | I |
| `0x7000ecf058` | returns 2 when bit `0x40` is set, else the float test | I |
| `0x7000ecf0c8` | menu "`Quit`" action: copies the label and calls `f_7000d1f898`, then `f_7000ecf714` with the `+0x7e8`... | C |
| `0x7000ecf170` | "`Retry`" action: copies `0xff` bytes from the label at `+0x58`, then calls `f_7000ecf714` and touches... | C |
| `0x7000ecf1d4` | "`RetryTutorial`" action: copies the label at `+0x35b`, then runs `f_7000ecf714` and `f_7001080700` | C |
| `0x7000ecf254` | returns the `f_70000a82d0` result masked to one bit | I |
| `0x7000ecf26c` | returns the `f_70008e1cb0` bit and updates the `+0x728` object | I |
| `0x7000ecf2d8` | returns the `f_70008e1930` bit and updates the `+0x728` object | I |
| `0x7000ecf350` | parses the moment result ("`response`"/"`goals`"/"`criteria`"/"`status`") and stashes the... | C |
| `0x7000ecf5b8` | "`Skip to Next Episode`" action: reads the `+0x7e8` object and copies the "... | C |
| `0x7000ecf65c` | clears entry fields and fills `0xff` bytes via `f_700089d4e0` | I |
| `0x7000ecf6f8` | forwards the "`ExitScreen`" name (`0xff` max) to `f_700089d4e0` on the `+0x8` widget | C |
| `0x7000ecf714` | handles a storyline-failure selection and copies its label | C |
| `0x7000ecf7d4` | `MomentResult` destructor: points `x0` at the `+0x808` sub-object, zeroes the `+0x790` slot and detaches... | C |
| `0x7000ecf838` | slot 1: releases the `+0x808` sub-object then frees this | I |
| `0x7000ecf8a4` | writes a 24-byte descriptor from the `+0x810` object's `+0x10` data and its first field into *`x8` | I |
| `0x7000ecf8c8` | name getter: returns the address of the "`MomentResult`" literal at `x0+0x53c` | C |
| `0x7000ecf8d4` | destructor helper for the moment-result panel vtable: `f_700088feb8` then tail-call `f_70008b8530` | I |
| `0x7000ecf8f8` | adjustor thunk: adds (*(`x0+0x20`)>>1) to *(`x0+0x10`) and dispatches through `x4` | I |
| `0x7000ecf914` | destructor helper for the next sibling vtable: `f_700088feb8` then tail-call `f_70008b8530` | I |
| `0x7000ecf938` | adjustor thunk for that sibling: adds (*(`x0+0x20`)>>1) to *(`x0+0x10`) then dispatches through `x4` | I |
| `0x7000ecf954` | screen build for id `0x1c`: tests `f_7000d88258`(`0x1c`) and fills the `+0x8` panel (132 elided ops) | I |
| `0x7000ecfc14` | sets the `+0x10` field to 2 and returns 0 | I |
| `0x7000ecfc24` | clears the `+0x10` field and returns 0 | I |
| `0x7000ecfc30` | copies the `+0x24` field into `+0x20` | I |
| `0x7000ecfc40` | calls virtual slot `+0x80` with 11 and sets `+0x3b` | I |
| `0x7000ecfc7c` | empty function, 5 lines: prologue and return only (movie vtable slot 3) | I |
| `0x7000ecfc80` | on type 2, fills `+0x10` and `+0x1c` from these getters | I |
| `0x7000ecfd8c` | Exit handler: when the `+0x10` state is 1 or 2 it stores 3, then calls `f_70000a7fa0` and `f_700089d4e`... | C |
| `0x7000ecfe18` | shows the auto-pitching widget: clears `+0x18` then sends the "`ShowAutoPitching`" name (`0xff`) to f... | C |
| `0x7000ecfe38` | hides auto-pitching: stores `x8` at `+0x18` and sends "`HideAutoPitching`" to the `+0x8` widget | C |
| `0x7000ecfe5c` | shows auto-hitting: sets `+0x18` to 1 and sends the "`ShowAutoHitting`" name at `+0xf7c` | C |
| `0x7000ecfe80` | hides auto-hitting: stores `x8` at `+0x18` and sends "`HideAutoHitting`" at `+0x369` to `f_700089d4e0` | C |
| `0x7000ecfea4` | picks "`PlayScoreAnim`" when the `+0x28` value equals `x2`, otherwise "`PlayGoalChangeAnim`", through... | C |
| `0x7000ecff80` | tail-call stub into `f_7000ecff90`, the `CHALLENGE_SCORE_NEXT` builder | C |
| `0x7000ecff90` | warm-up screen data: writes `IS_WARM`/`WARMTH`/`WARMUP_PITCHES`/`ON_RAMP_`* keys from `+0xc0`, then... | C |
| `0x7000ed00c4` | builds a list of stat entries via `f_7000df0e34` and `f_7000df0aa0` | I |
| `0x7000ed02b4` | slot 1: runs `f_7000dc8610` then frees this | I |
| `0x7000ed02d8` | destructor helper for the warm-up vtable: `f_700088feb8` then tail-call `f_70008b8530` | I |
| `0x7000ed02fc` | adjustor thunk: adds (*(`x0+0x20`)>>1) to *(`x0+0x10`) and forwards through `x4` | I |
| `0x7000ed0318` | resets the options-on-ramp screen state: `+0x8`=0, `+0x20`=5, `+0x30`=4, `+0x38`=1, `+0x3c`=1, `+0x18`=0 | I |
| `0x7000ed0350` | options-on-ramp enter: resets `+0x26`/`+0x30`, calls `f_7000a83284` and logs "... | C |
| `0x7000ed05b8` | resets the screen state and rebuilds its option list | I |
| `0x7000ed09f4` | options-on-ramp leave: clears `+0x34` and the `+0x6e0` fields, then tail-calls `f_7000a83284` with 1 | I |
| `0x7000ed0b40` | installs two widget controllers: calls `f_70005e6830` for ids `0x215` and `0xf8` with `x3`=3 | I |
| `0x7000ed0b88` | if state `+0x20` equals 11, dispatches virtual slot `+0x78` | I |
| `0x7000ed0bc8` | removes the two widget controllers (`0x215` and `0xf8`) through `f_70005e69d0` | I |
| `0x7000ed0c04` | options-on-ramp per-frame update: dispatches through the `+0x128` object's slot `+0x38` and calls f_7... | I |
| `0x7000ed12b8` | shows the `AutoPitching` and `AutoHitting` rows, stores `+0x1c` | C |
| `0x7000ed13e8` | checks option `+0x300` equals 3 then plays the goal animation | I |
| `0x7000ed15e8` | steps the goal field through states, calls `f_7000ed1c3c` | I |
| `0x7000ed1738` | hides the `AutoPitching` and `AutoHitting` rows, stores `+0x1c` | C |
| `0x7000ed1800` | updates goal state `+0x2c`/`+0x34` and plays its animations | I |
| `0x7000ed1c38` | empty function, 5 lines: prologue and return only (options-on-ramp vtable slot 8) | I |
| `0x7000ed1c3c` | advances the goal animation state at `+0x18` and `+0x30` | I |
| `0x7000ed1d5c` | only when the `+0x18` state is 5: tests `f_70000a7fa0` and `f_70002803f0`/`f_7000280404`, then the f_7000... | I |
| `0x7000ed1dd4` | maps goal id `+0x34` to animation flags `+0x38` to `+0x44` | I |
| `0x7000ed1fb0` | dispatches through the `+0xad0` object's vtable `+0xb8`, then calls `f_70005e6b40` with 0xb on the `+0x7`... | I |
| `0x7000ed2030` | same body as the options-on-ramp slot 32, reached by vtable `0x70021dbfe8` slot 3: `+0xad0` dispatch... | I |
| `0x7000ed20b0` | selects `f_7000d1e798` or `f_7000d1e7b8` by `+0x20` | I |
| `0x7000ed20c8` | empty function, 5 lines: prologue and return only (child vtable slot 0) | I |
| `0x7000ed20cc` | free thunk for the options-on-ramp object: one tail call to free | C |
| `0x7000ed20d0` | state-name getter: returns the address of the "`GAME_STATE_OPTIONS_ON_RAMP`" literal at `x0+0x279` | C |
| `0x7000ed20dc` | state predicate: returns 1 when the `+0x18` field equals 4 | I |
| `0x7000ed20ec` | state predicate: returns 1 when the `+0x18` field equals 5 | I |
| `0x7000ed20fc` | state predicate: returns 1 when the `+0x18` field equals 6 | I |
| `0x7000ed210c` | state predicate: returns 1 when the `+0x18` field equals 7 | I |
| `0x7000ed211c` | state predicate: returns 1 when the `+0x18` field equals 9 | I |
| `0x7000ed212c` | state predicate: returns 1 when the `+0x18` field equals 8 (slot 21, out of numeric order) | I |
| `0x7000ed213c` | constant getter: returns 1 (slot 23) | I |
| `0x7000ed2144` | constant getter: returns 0 (slot 24) | I |
| `0x7000ed214c` | range predicate: returns 1 when the `+0x18` state is in 5..8 | I |
| `0x7000ed2160` | state predicate: returns 1 when the `+0x18` field equals 6 (again, at slot 28) | I |
| `0x7000ed2170` | empty function, 5 lines: prologue and return only (child vtable `0x70021dbfe8` slot 0) | I |
| `0x7000ed2174` | deleting destructor: subtracts the `0x10`-byte base offset from `x0` and tail-calls free | C |
| `0x7000ed217c` | empty function, 5 lines: prologue and return only (child vtable slot 2) | I |
| `0x7000ed2180` | empty function, 5 lines: prologue and return only (child vtable slot 4) | I |
| `0x7000ed2184` | empty function, 5 lines: prologue and return only (child vtable slot 5) | I |
| `0x7000ed2188` | constant getter: returns 0 (child vtable slot 6) | I |
| `0x7000ed2190` | empty function, 5 lines: prologue and return only (child vtable slot 7) | I |
| `0x7000ed2194` | allocates a `0x39e8`-byte object and stores it at `+0x118` | I |
| `0x7000ed21c8` | destroys and frees the `+0x118` object | I |
| `0x7000ed2204` | constructs the `0x39e8`-byte object and clears its flag bytes | I |
| `0x7000ed23d8` | destroys subobjects, calls the `+0x40` virtual and frees buffers | I |
| `0x7000ed2534` | releases handles `0x11e` and `0x123` via `f_70005e69d0` | I |
| `0x7000ed2780` | hot accessor (319 callers): returns the pointer at `+0x118` of `x8` | I |
| `0x7000ed2790` | initialises the subsystem, allocating its `0x28`-byte objects | I |
| `0x7000ed2920` | clears a `0x110`-byte table to `0xff` and formats a message | I |
| `0x7000ed2ba4` | registers handles `0x11e` and `0x123` on the `+0xd70` object | I |
| `0x7000ed2e80` | clears `+0x22` and returns whether `+0x25` is zero | I |
| `0x7000ed2e94` | initialises a stats block at `+0x998` and clears `+0x22` | I |
| `0x7000ed2f8c` | getter: returns the byte at `+0x32` | I |
| `0x7000ed2f94` | clears the byte at `+0x34` and returns 1 | I |
| `0x7000ed2fa0` | rebuilds tables of ints by copying indexed arrays | I |
| `0x7000ed3720` | formats the "`%2.1f`" readout: calls `f_7001824b74`(`0x13`) then the `f_70007454f4`/`f_7000745edc` text h... | C |
| `0x7000ed4130` | rebuilds a table with operator new[] buffers, freeing old ones | I |
| `0x7000ed46c0` | resets comparison fields `+0x3458` to `+0x3474` to -1 | I |
| `0x7000ed4a60` | builds the stats page from many per-entry getters | I |
| `0x7000ed4e50` | dispatcher: calls `f_70008e0510`, then the "mlb26" helpers `f_7000edad40` and `f_7000edae60`, finishing... | C |
| `0x7000ed5490` | compares the `+0x6af` and `+0xd70` bytes and returns 0 or 1 | I |
| `0x7000ed54b0` | waits for the score post and logs the waiting message | C |
| `0x7000ed5504` | if state `+0x388` is 2, writes 100 via `f_7000f32490` | I |
| `0x7000ed5528` | fills a two-field result from the `+0x6af` and `+0xd70` bytes | I |
| `0x7000ed5624` | returns the low bit of its second argument | I |
| `0x7000ed562c` | pitcher-change confirmation: formats the bring-in prompt and "... | C |
| `0x7000ed5838` | posting-result screen: clears `+0x32` and shows "`Posting Result`"/"`Please wait...`" via `f_70008a7`... | C |
| `0x7000ed58b0` | rebuilds a stat array from entries, reallocating buffers | I |
| `0x7000ed62a4` | checks three stat gates and returns the combined result | I |
| `0x7000ed6410` | duplicate stat-gate check using the `+0xe58` and `+0x8` fields | I |
| `0x7000ed657c` | combines the stat-gate check with three predicate helpers | I |
| `0x7000ed65e0` | returns the `+0xda8` table entry for an index up to 28 | I |
| `0x7000ed664c` | reads both players' `+0xc` values and branches on the pair | I |
| `0x7000ed678c` | looks up id `0xffff` and calls `f_700066c4f0` when found | I |
| `0x7000ed67bc` | returns 0 when the `0xffff` lookup succeeds, else `f_700066c4f0` | I |
| `0x7000ed67e8` | copies a per-index entry from tables `+0x35a4` and `+0x3624` | I |
| `0x7000ed6870` | builds a last-N-games stat-line text for a player | I |
| `0x7000ed6c60` | variant stat-line text builder using `f_7000763f14` | I |
| `0x7000ed7100` | stat-line builder averaging values with `f_70006ec3d4` | I |
| `0x7000ed751c` | builds a stat line using five `f_700076d8`* setters | I |
| `0x7000ed7750` | switches on a 1..30 value to build a draft text block | I |
| `0x7000ed7d30` | sorts the top-prospect table with qsort and copies entries | I |
| `0x7000ed83f0` | zeros a `0x320`-byte table and sorts its 30 entries | I |
| `0x7000ed85a0` | computes three stat outputs and formats them into text | I |
| `0x7000ed86d4` | compares the `+0x98` halfwords of two player lookups | I |
| `0x7000ed87ac` | computes a stat with powf from two getter values | I |
| `0x7000ed89d8` | second powf stat variant using `f_70008877b4` and `f_7000887898` | I |
| `0x7000ed8c04` | when id equals 12, returns the inverse of `f_7000660b6c` | I |
| `0x7000ed8c30` | very large play-result formatter (1,631 elided ops) that names "`Home Run`", "`Sacrifice Fly`" an... | C |
| `0x7000eda810` | builds the slugging-percentage percentile block | C |
| `0x7000edaa38` | clears a `0x80`-byte struct then formats text into it | I |
| `0x7000edab90` | builds the innings-pitched percentile block | C |
| `0x7000edad40` | builds the "`mlb26`" user-id query: calls `f_70009aa190` (the h_user_id query builder) and reuses i... | C |
| `0x7000edae60` | twin of the `mlb26` query builder: same body but calls `f_70009aa650` instead of `f_70009aa190` | C |
| `0x7000edaf80` | id dispatcher: compares `x0` with `0x208` and `0xdb` and reads the `+0x363c` table relative to `x2` | I |
| `0x7000edb9d0` | zeroes a `0x50`-byte block taken from the `+0x998` record | I |
| `0x7000edbb90` | fills the comparison table from player records | I |
| `0x7000edc7dc` | writes a count derived from `+0x6a0` via `f_700184abb4` | I |
| `0x7000edc858` | builds the batting stat text and sets a type id | I |
| `0x7000edcc20` | formats a "`%d for %d, %s`" line, passing the object at `+0x998` and a stack slot to `f_700181cac4` | C |
| `0x7000edcfe0` | sorts a table of 30 records with qsort | I |
| `0x7000edd1b0` | sorts 30 entries and returns the best one | I |
| `0x7000edd2bc` | sorts 30 entries and copies the top ten | I |
| `0x7000edd6c0` | zeros the `0x320`-byte table and sorts its entries | I |
| `0x7000edd79c` | sorts an array of 29 entries with qsort | I |
| `0x7000edd844` | increments two counters at `+0x58` and `+0x60` via `f_7000000f10` | I |
| `0x7000edd920` | zeroes five 16-byte field pairs at `x0+0x38e4` (`+0xc0`..`+0xf8`), then tail-calls `f_7000000f10` | I |
| `0x7000edda00` | returns a `+0x6f0`-derived value clamped below 100 | I |
| `0x7000edda58` | tests player one's `+0xc` value via `f_700185bc90` | I |
| `0x7000eddaa4` | returns whether `f_7001824b74` of zero equals 1 | I |
| `0x7000eddac4` | returns whether `f_70008e0510` returns non-null | I |
| `0x7000eddae0` | returns whether `f_700076ce78` is zero after state 9 | I |
| `0x7000eddb04` | compares both players' `+0xc` values against 4 | I |
| `0x7000eddb60` | copies per-team name bytes into a comparison buffer | I |
| `0x7000ede14c` | copies 46 dwords from `+0x33a0` into the output block | I |
| `0x7000ede2c0` | copies eight dwords from `+0x3458` into the output | I |
| `0x7000ede304` | returns 3 unless the player `+0xc` lookup matches | I |
| `0x7000ede3f4` | returns the `+0x18` count minus one, clamped to zero | I |
| `0x7000ede43c` | picks a text via `f_700074bad0` after checking eligibility | I |
| `0x7000ede4bc` | resolves both players then returns 30 | I |
| `0x7000ede4f8` | on flag `+0x59c`, updates the `+0x788` block | I |
| `0x7000ede6f0` | copies a `+0x363c` block and two flag bytes | I |
| `0x7000ede7a8` | indexes a `0x1014`-stride table and adds byte at `+0x363c` | I |
| `0x7000ede814` | resolves `f_7000d1e7b8` then calls `f_700181c83c` and `f_700184aca0` | I |
| `0x7000ede910` | returns table int at `+0x810` minus int at `+0xc10` | I |
| `0x7000ede968` | chooses `f_7000d1e7b8` or `f_7000d1e798` by bit 0 of `x3` | I |
| `0x7000edea04` | stores `x2` at `+0x168` and conditionally at `+0x16c` | I |
| `0x7000edea18` | loads the int at `+0x168` or `+0x16c` chosen by `x1` | I |
| `0x7000edea30` | formats a text line with sprintf and `f_7001824b74` | C |
| `0x7000eded8c` | tests `f_7000d1f9b0` against the object at `+0x128` | I |
| `0x7000edef48` | checks byte `+0x22` then parses args and calls `f_7000eded8c` | I |
| `0x7000edefe8` | calls `f_70000c1230`(3) on the `+0x660` handle, returns flag | I |
| `0x7000edf028` | tail-calls `f_70000c4290` on the handle at `+0xf10` | I |
| `0x7000edf038` | combines `f_7000d1ee18` and `f_7000d1edc0` tests on `+0x728` | I |
| `0x7000edf08c` | gets a handle via `f_70000c38a0` then calls `f_7000329c8c` | I |
| `0x7000edf2f0` | predicate on the 32-bit field at `+0x60`: adds 1, compares to zero and returns 0 or 1 | I |
| `0x7000edf300` | selects `+0x60`/`+0x120`/`+0x150` by `x1` at stride 0xc | I |
| `0x7000edf32c` | selects `+0x64`/`+0x124`/`+0x154` by `x1` at stride 0xc | I |
| `0x7000edf358` | selects `+0x68`/`+0x128`/`+0x158` by `x1` at stride 0xc | I |
| `0x7000edf384` | returns constant 0 with no other work | I |
| `0x7000edf38c` | returns constant 0 with no other work | I |
| `0x7000edf394` | parses an int argument and builds a `CROSS`\Movies path | C |
| `0x7000edf504` | parses an int argument and builds a `CROSS`\Movies path | C |
| `0x7000edf674` | argument handler calling `f_700088e520` then `f_70008936a0` | I |
| `0x7000edf730` | argument handler calling `f_700088e520` then `f_7000893620` | I |
| `0x7000edf7f0` | argument handler calling `f_700088e520` then `f_7000893620` | I |
| `0x7000edf8b0` | sign-extends bit 0 of the int at `+0x818+0x20` | I |
| `0x7000edf8d0` | calls vtable`+0x78` then vtable`+0xc8` and returns bit 0 | I |
| `0x7000edf908` | returns constant 0 | I |
| `0x7000edf910` | gated by `f_70000a7660`, calls `f_7000eb1618` and `f_7000eb171c` | I |
| `0x7000edfa88` | true when `f_70000a7360` or `f_70008dc780` succeeds | I |
| `0x7000edfad0` | tail-calls `f_7000f2ba64` with zeroed arguments | I |
| `0x7000edfaf4` | when mode `f_7001824b74`(`0x13`) is 4 calls `f_70002803f0` | I |
| `0x7000edfb30` | tests mode 4 and `f_700066cdf0`, returns a bool | I |
| `0x7000edfba0` | returns constant 0 | I |
| `0x7000edfba8` | checks the `+0xc00` record field `+0x4` equals 3 | I |
| `0x7000edfbd0` | atoi argument forwarded to `f_7000d4bec0` | C |
| `0x7000edfc0c` | passes int at `+0x9e4` to `f_7000d18070` after `f_7000d16568` | I |
| `0x7000edfc74` | compares a team string with "`DEFENSE`"/"`OFFENSE`" via strcmp and picks a branch from the result | C |
| `0x7000edfd4c` | checks byte `+0x125` on two objects and logs no pitchers left | C |
| `0x7000edfdc4` | same `HOME`/`AWAY` side lookup as `f_7000edfc74` but also parses the trailing number with atoi | C |
| `0x7000edfee8` | returns 1 when `f_70000a7360`, else tests `+0xa98` | I |
| `0x7000edff34` | passes `+0xbf0` and int at `+0xe0` to `f_7000f26054` | I |
| `0x7000edff6c` | mode 5 returns 1, mode 9 returns `f_70000a7360` | I |
| `0x7000edffcc` | guarded static initialisation calling `f_70005398c0` | C |
| `0x7000ee0104` | guarded singleton access then virtual call vtable`+0x140` | I |
| `0x7000ee01a0` | parses a stack out-param via `f_700181c784` from `+0x788` | I |
| `0x7000ee02a4` | returns constant 0 | I |
| `0x7000ee02ac` | guarded tail dispatch through vtable slot `+0x160` | I |
| `0x7000ee034c` | guarded virtual call through vtable slot `+0x140` | I |
| `0x7000ee03e4` | tests `f_70005398c0` with the packed constant `0xd089` | I |
| `0x7000ee0404` | reads `+0x640`, zeroes values above 1, calls `f_7000660b10` | I |
| `0x7000ee0430` | loops on `f_70018c16b0` and stores masked value at `+0x347c` | I |
| `0x7000ee04a0` | loops on `f_70018c16b0` and stores masked value at `+0x347c` | I |
| `0x7000ee0508` | checks the `+0xbf0` record field `+0x24` equals `0x11` | I |
| `0x7000ee0524` | tests bitmask `0x142` of the `+0xe90` value, returns 0 | I |
| `0x7000ee0558` | returns whether `f_70008e0510` returned non-null | I |
| `0x7000ee0574` | true when `f_70008e0510` is set and `f_70008e1b3c` true | I |
| `0x7000ee05a8` | checks field `+0xc0` of the `f_70008dc780` result equals 2 | I |
| `0x7000ee05fc` | returns low bit of `f_700066c4f0` | I |
| `0x7000ee0614` | maps an atoi argument to `0x2bc` and calls `f_70005e6b40` | C |
| `0x7000ee0660` | returns low bit of `f_70000a8e40` | I |
| `0x7000ee0678` | guarded virtual dispatch through vtable slot `+0x160` | I |
| `0x7000ee0710` | guarded call via the `+0xc80` singleton with flag `0x101` | I |
| `0x7000ee07f4` | calls `f_70000c4290`(1) twice on the `+0x660` handle | I |
| `0x7000ee084c` | calls `f_70000c4290` with 1 and returns its bit | I |
| `0x7000ee0874` | calls `f_70000c4290` with 2 and returns its bit | I |
| `0x7000ee089c` | calls `f_70000c4290` with 3 and returns its bit | I |
| `0x7000ee08c4` | getter: returns the 32-bit field at `+0x15c` reached from `x8` | I |
| `0x7000ee08d4` | fills a stack struct from the "`player`"/"`player_num`" UI fields, based at `x0+0xd71` | C |
| `0x7000ee09e8` | tests a field against "`right`" with strcmp and calls one of the two `f_70002ea` setters afterwards | C |
| `0x7000ee0a38` | maps a mode/team string ("`REGIONAL`", "`REPLAY`", "`DEFENSE`", "`HOME`") to a branch, then calls... | C |
| `0x7000ee0c18` | calls `f_70000c4290`(1) on `+0x660` and combines bits | I |
| `0x7000ee0c84` | compares the argument against "`FIRST`" and "`SECOND`" with strcmp and returns a 0/1 flag | C |
| `0x7000ee0d20` | looks up time_capsule_id and calls `f_7000a6d050` | C |
| `0x7000ee0da4` | calls `f_7000f30020` with 0xc when `+0xaa8` is set | I |
| `0x7000ee0de0` | returns whether int at `+0x818+0xc0` equals 1 | I |
| `0x7000ee0dfc` | tail-calls `f_700032a000` when `f_70000c38a0` returns a handle | I |
| `0x7000ee0e30` | builds the player card text for "`Career AVG`"/"`Season`", reading the record behind `+0x6a0` | C |
| `0x7000ee2770` | formats a line with sprintf via `f_7001860370` and `f_700185c0f0` | C |
| `0x7000ee2918` | formats an ordinal "`%dth`" string with sprintf, choosing the suffix from ranges below 0xb and `0x65` | C |
| `0x7000ee29e0` | builds projected-average rows via `f_700181ab84` and `f_700185be70` | I |
| `0x7000ee2bb0` | builds the "`Lineup Outlook`"/"`Projections`" screen text pool; 3 indirect calls, 1998 elided ops | C |
| `0x7000ee4f70` | copies one of two strings with tail strcpy | C |
| `0x7000ee5264` | getter: returns the 32-bit field at `+0x18` behind the pointer held at `+0x818` | I |
| `0x7000ee5278` | getter: returns the 32-bit field at `+0x14` behind the pointer held at `+0x818` | I |
| `0x7000ee528c` | getter: returns the 32-bit field at `+0x10` behind the pointer held at `+0x818` | I |
| `0x7000ee52a0` | strcpy-shaped: copies `x1` into `+0x172` or `+0x272` of the object depending on a zero test | C |
| `0x7000ee52b8` | strcpy-shaped twin: copies `x1` into `+0x372` or `+0x472` depending on a zero test | C |
| `0x7000ee52d0` | reads an atoi argument and copies it with strncpy | C |
| `0x7000ee538c` | builds the presentation transition names ("`Trans`") for replay and inning cutscenes from the arg... | C |
| `0x7000ee6bf8` | setter: stores 1 into the byte at `+0x573` and returns 0 | I |
| `0x7000ee6c08` | getter: returns the 32-bit field at `+0xe00` | I |
| `0x7000ee6c18` | returns whether the int at `+0xe00` equals 3 | I |
| `0x7000ee6c30` | compares the int pair at `+0x818` and calls `f_700074bad0` | I |
| `0x7000ee6d08` | parses via `f_700181cac4` then calls `f_700076e8b0` and `f_700076ed30` | I |
| `0x7000ee6d9c` | true when both objects' `+0x125` bytes are clear | I |
| `0x7000ee6dd4` | returns 0 and tail-calls `f_700076c6b0` | I |
| `0x7000ee6ddc` | one-line forwarder: tail-calls `f_700076c6b0` | I |
| `0x7000ee6de0` | virtual call vtable`+0x10` then branching on the result | I |
| `0x7000ee6e80` | builds entries via `f_7000763fe0` and `f_7000764250` | I |
| `0x7000ee7030` | sibling builder initialising `0xffff` then calling `f_7000764580` | I |
| `0x7000ee71dc` | atoi argument forwarded to `f_7000ee7210` | C |
| `0x7000ee7210` | walks entries calling `f_7001824b74` and `f_700184aca0` | I |
| `0x7000ee7530` | returns constant 0 | I |
| `0x7000ee7538` | tail-calls `f_7000f1ed58` on the object at `+0xac8` | I |
| `0x7000ee7548` | parses int `+0x120` via `f_700181c784` and clears the `+0x334` record | I |
| `0x7000ee75ec` | vtable slot 1 destructor for `0x70021dc038`: tail-calls free | C |
| `0x7000ee75f0` | small-object trampoline (`std::function` shape): indirect-jumps to the callable at `+0x10`, adding fl... | I |
| `0x7000ee7610` | writes float constants (`0x3dcc0000`, `0x3fa00000`, `0x40400000`) and zeroes the fields at `+0x334` | I |
| `0x7000ee77f4` | zero-initialises a record then tail-calls `f_7000ee7820` | I |
| `0x7000ee7818` | empty function, 5 lines: prologue and return only; called by `f_7000ed23d8` | I |
| `0x7000ee781c` | one-line forwarder: tail-calls `f_7000ee7820` | I |
| `0x7000ee7820` | registers sound ids `0x43`, `0x55`, `0x1bd` via `f_70005e6830` | I |
| `0x7000ee79a8` | one-line forwarder: tail-calls `f_7000ee79ac` | I |
| `0x7000ee79ac` | stops sound ids `0x43`, `0x55`, `0x1bd` via `f_70005e69d0` | I |
| `0x7000ee7ae8` | large state update calling `f_7000d1f624` and `f_7000d9b924` | I |
| `0x7000ee7eb4` | after `f_7000d1fdec` test fires `ACT_SHOW_BASERUNNING_MSG` | C |
| `0x7000ee7f8c` | plays an action via `f_7000d9b8b8` built from `f_70016703f0` | I |
| `0x7000ee8220` | guarded on byte `+0x8` then calls `f_70002e2348` and `f_70001b080c` | I |
| `0x7000ee82d8` | state dispatcher calling `f_7000ee866c` and `f_7000ee883c` | I |
| `0x7000ee866c` | advances index `x1`+1 then dispatches `f_7001678648` | I |
| `0x7000ee883c` | tests `f_7000d1fdec` and byte `+0x1f1` then plays an action | I |
| `0x7000ee8960` | one-line forwarder to the `"OSD_MOVIE_FILE_NAME"` control setup `f_7000ee8970` | C |
| `0x7000ee8970` | 13 KB control builder: registers the "`PLAYER`"/"`SCORER`"/"`OSD_MOVIE_FILE_NAME`" keys then tail... | C |
| `0x7000eebe9c` | links a node: stores base`+0xc8` at +0 and a back-pointer | I |
| `0x7000eebed8` | destructor: resets vtable and clears the `+0xb8` owner link | I |
| `0x7000eebef8` | deleting destructor calling `f_7000eebed8` then free | C |
| `0x7000eebf1c` | vtable slot 3 thunk: indirect-jumps to the virtual method at vtable `+0x20` with selector `0x166` | I |
| `0x7000eebf38` | 51 KB slot-2 body of the online/pause screen: draws "`Press ^b0^ To Exit`", 54 indirect calls | C |
| `0x7000ef8760` | formats the " `%s %d, %s %d (F%d)`" score line into a stack buffer using strncpy | C |
| `0x7000ef8c00` | builds the pitcher decision line, defaulting to "`NO DECISION`", and copies it with strncpy | C |
| `0x7000ef906c` | builds the series summary text ("`Series Tied %d-%d`", default "`Game 1`") and tail-calls f_70000... | C |
| `0x7000ef92c0` | measures the string at `x0` with strlen before copying | C |
| `0x7000ef9390` | replaces a string using operator new[], strcpy and free | C |
| `0x7000ef9468` | reads manager `+0x538` then calls `f_7000a1e990` and `f_7000a1ea20` | I |

</details>

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
