_Tags: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region C, part 1 of 4: 3,500 functions read from their own code (1,276 confirmed by a string or a named callee, 2,222 inferred from the operations, 2 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x7000c00000</code> to <code>0x7000c3ffff</code> · 1,377 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000c0006c` | handles the Amateur big-board player-card commands: Prev/`NextBigBoardPlayer` and Prev/`NextProspect`... | C |
| `0x7000c00254` | atoi parses league id then calls `f_7000679d9c` and `f_7000c02344` | I |
| `0x7000c0038c` | sets franchise option 8 through `f_700076c360` | C |
| `0x7000c003d4` | reads 16-bit arg, if below 10 calls `f_7000c00e30` | I |
| `0x7000c0042c` | sets franchise option 9 through `f_700076c360` | C |
| `0x7000c00474` | forwards to `f_7000c00c80` and returns 0 | I |
| `0x7000c0048c` | atoi parses arg, calls `f_7000c00c80` unless `+0x596` set | I |
| `0x7000c004f4` | atoi parses value, then indexes table by `+0x598` | I |
| `0x7000c005b4` | atoi parses value and updates the `+0x597` mode field | I |
| `0x7000c00614` | reads 16-bit arg, validates <=2, rebuilds via `f_7000df0950` | I |
| `0x7000c00660` | one-instruction forwarder to the scout-page command builder that uses `CURR_SCOUT_INDEX` | C |
| `0x7000c00670` | fills the `0x4c0`-byte scout-page block at `+0xf78` with `CURRENT_PAGE`, `DAYS_UNTIL_SIGN` and... | C |
| `0x7000c00b24` | constructs object: zeroes `+0x118`, memsets `+0x14c` with `0xff` | I |
| `0x7000c00bc8` | `AmateurBigBoard` slot 6 activate: clears `+0x58a`/`+0x58d`, stores a boolean at `+0x58b`, then tail-call... | C |
| `0x7000c00c80` | resets container: memsets `+0x14c` then rebuilds via `f_7000c04060` | I |
| `0x7000c00e30` | clears `+0x588`, rebuilds entries from id at `+0x148` | I |
| `0x7000c01030` | clears pointer pairs `+0xe8`..`+0x108`, repopulates via `f_7000c02344` | I |
| `0x7000c01260` | looks up id `+0x148` via `f_7000761c10` then rebuilds | I |
| `0x7000c01378` | `AmateurBigBoard` slot 7: forwarder to `f_70007df4d0` | C |
| `0x7000c0137c` | `AmateurBigBoard` slot 8 board update: resets the list via `f_7000df0e34` then fills the row widgets... | C |
| `0x7000c020f8` | selects list at `+0xe8`/`+0x100` and tests it non-null | I |
| `0x7000c021a4` | resolves id `+0x148` to a slot via `f_700180e51c` | I |
| `0x7000c02268` | picks active list by `+0x58b` then calls `f_7000c021a4` | I |
| `0x7000c02344` | large league rebuild: `f_700067933c` then tail `f_7000c03e44` | I |
| `0x7000c02790` | loads the amateur big board from the save data: `franchise_id`, `big_board_type`, `calendar_date`... | C |
| `0x7000c03e44` | tests membership via `f_70006529e0`, reads flag bits at `+0x70` | I |
| `0x7000c04060` | clears `+0x98`/`+0xa8`, repopulates from `f_70017cd080` and `f_7000667aac` | I |
| `0x7000c04280` | memsets the `0x21c0`-byte table at `+0x1c8` and fills entries | I |
| `0x7000c045d0` | destructor: `f_70007e10f0` then operator delete | I |
| `0x7000c045f4` | returns &object[`0xa10`], the `AmateurBigBoard` widget's sub-view accessor | C |
| `0x7000c04600` | `AmateurBigBoard` slot 10: writes the `+0xef8` interface pointer and the `+0x718` string into the outpu... | I |
| `0x7000c04624` | free-tail stub for vtable `0x70021bc800` (slot 1 of 6) | C |
| `0x7000c04628` | vtable `0x70021bc800` slot 2: checks `+0x18` against `x3`, then tail-calls `f_700089b3c0` with the `+0x10`... | I |
| `0x7000c046b4` | vtable `0x70021bc800` slot 3: returns early on null `x1` or null `+0xc0`, else dispatches through `x1` | I |
| `0x7000c04704` | vtable `0x70021bc800` slot 4 getter: returns the pointer field at `+0x18` | I |
| `0x7000c0470c` | vtable `0x70021bc800` slot 5 constant: always returns 1 | I |
| `0x7000c04714` | vtable `0x70021bc840` slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c04738` | virtual-dispatch thunk: `x0` = `+0x10` base + (`+0x20` tag >> 1), then jumps through `x4` | I |
| `0x7000c04754` | queries `f_70008898c4` then passes result to `f_7000889c18` | I |
| `0x7000c04788` | forwards to `f_700066c3e4` and returns 0 | I |
| `0x7000c047a0` | forwards to `f_700066c3a8` and returns 0 | I |
| `0x7000c047b8` | forwards to `f_700066c370` and returns 0 | I |
| `0x7000c047d0` | rebuilds the big table at `+0x5e80+0x2f7a` with memsets | I |
| `0x7000c04a30` | builds and posts the `AmateurDraftSimmed` event from `franchise_id`, `season_date` and `num_picks` | C |
| `0x7000c04d60` | tests `+0x318` field via `f_700071c780` walking table at `+0x5e80` | I |
| `0x7000c04ed0` | rebuilds `+0x5e80` entries keyed by halfword `+0x31a` | I |
| `0x7000c05190` | reads 16-bit value via `f_70008bbb90`, indexes block `+0x5e88` | I |
| `0x7000c052a8` | forwards to `f_70004d7534` and returns 0 | I |
| `0x7000c052c0` | scans the halfword table at `+0x61ae` for non-zero entries | I |
| `0x7000c054a8` | returns low bit of `f_700071c830` | I |
| `0x7000c054c0` | tests byte `+0x7e92` of the object returned by `f_70008898c4` | I |
| `0x7000c0550c` | returns the byte flag at `+0x618d` | I |
| `0x7000c05518` | compares bytes at `+0x618e` and `+0x434`, returns flag | I |
| `0x7000c0553c` | indexes array at `+0x61ae` by count from `+0x5e88` | I |
| `0x7000c0556c` | reads 16-bit arg via `f_70008bb110`, returns less-than test | I |
| `0x7000c055fc` | compares counters `+0x8` and `+0x0` when flag `+0x30e` set | I |
| `0x7000c05628` | tests halfword `+0x6194` equal to `0xffff` | I |
| `0x7000c0563c` | applies 16-bit arg read by `f_70008bbb90` to `+0x5e88` block | I |
| `0x7000c056d8` | applies 16-bit arg read by `f_70008bb110` to `+0x5e88` block | I |
| `0x7000c05770` | returns constant 0, no memory access | I |
| `0x7000c05778` | clears flag bytes at `+0x618f` and `+0x6191` | I |
| `0x7000c0579c` | clears the byte at `+0x6191` and returns 0 | I |
| `0x7000c057b0` | large update pass over `+0x608c` block calling `f_7000c084f0` | I |
| `0x7000c05d50` | appends names with strlen/strcat into buffer at `+0x5e8c` | C |
| `0x7000c05fb0` | atoi parses index, branches on its low byte | I |
| `0x7000c05ff4` | sets the 16-bit field at `+0x6194` to `0xffff` and rebuilds the `ResultsTableLeft`/... | C |
| `0x7000c0610c` | atoi parses value then rebuilds via `f_700066c370`/`f_700066c3e4` | I |
| `0x7000c06170` | dispatches the `DraftQueue` / `AmateurList` / `RoundPick` table actions for the amateur draft screen | C |
| `0x7000c06338` | handles `DraftQueue`/`AmateurList`/`RoundPick` commands and refreshes the `ResultsTableLeft` /... | C |
| `0x7000c06474` | handles the `PlayerCardPrev`/`NextPickedPlayer` and `PlayerCardPrevQueuePlayer` commands of the draft... | C |
| `0x7000c06650` | atoi parses slot, calls `f_7000c08b10` on `+0x5e88` block | I |
| `0x7000c066c0` | validates count at `+0x5e88` (<=`0x1d`) then memsets entries | I |
| `0x7000c067fc` | atoi parses slot and calls `f_7000c08b10` | I |
| `0x7000c06868` | reads 16-bit arg via `f_70008bbb90`, updates count at `+0x5e88` | I |
| `0x7000c06914` | reads 16-bit arg via `f_70008bb110`, updates count at `+0x5e88` | I |
| `0x7000c069bc` | stores `f_70008bb110` result as byte at `+0x61a4` | I |
| `0x7000c06a10` | rebuilds the `+0x2f7a` table after memset via `f_7000c08b10` | I |
| `0x7000c06c00` | atoi sets entry at `+0x61a1`, calls `f_7000c07ec0` | I |
| `0x7000c06c80` | forwarder to the draft-page command builder that uses `IS_USER_TEAM_INX` | C |
| `0x7000c06c90` | fills the `0x3e0`-byte draft-page block at `+0x388` with `IS_IN_QUEUE`/`IS_DRAFTING`/`IS_ON_CLOCK`/... | C |
| `0x7000c07064` | constructor zeroing `+0x5e78` and `+0x60`, memsets `+0x5f8c` | I |
| `0x7000c07160` | vtable method rebuilding the `+0x5f8c` block via `f_700076c680` | I |
| `0x7000c07424` | `AmateurDraftBoard` slot 7: forwarder to `f_70007df4d0` | C |
| `0x7000c07428` | `AmateurDraftBoard` slot 8 draw: resets via `f_7000df0e34`, then builds the rows through `f_7000c07b9c`... | C |
| `0x7000c07b9c` | reads flag `+0x30d` and count `+0x0` of `+0x5e80` block | I |
| `0x7000c07c18` | calls `f_70006674f4` with `+0x5e80` id when flag `+0x30d` set | I |
| `0x7000c07c78` | exchanges the two bytes at `+0x329`/`+0x32a` via `f_7000718538` | I |
| `0x7000c07d00` | builds a name with strcpy from the `+0x5e80` id | C |
| `0x7000c07de0` | copies one of two names with strcpy based on mode | C |
| `0x7000c07ec0` | resets `+0x5e58` counters and reloads entries with `f_7000666a80` | I |
| `0x7000c08110` | loops slots 0..`0x1d` calling `f_7000c08310` | I |
| `0x7000c08310` | clears one slot (<=`0x1d`) then tail-calls `f_7000c08b10` | I |
| `0x7000c084f0` | rebuilds `+0x2f7c` table, copying data via `f_70006667dc` | I |
| `0x7000c08880` | validates slot <=`0x1d`, copies via `f_7000667440` then `f_7000c08110` | I |
| `0x7000c08b10` | copies one slot's data with memset and `f_70006667dc` | I |
| `0x7000c08e10` | destructor: `f_70007e10f0` then operator delete | I |
| `0x7000c08e34` | returns &object[`0xed1`], the `AmateurDraftBoard` widget's sub-view accessor | C |
| `0x7000c08e40` | `AmateurDraftBoard` slot 10: writes the `+0xf30` interface pointer and the `+0x718` string into the str... | I |
| `0x7000c08e64` | free-tail stub for vtable `0x70021bcc90` (slot 1 of 6) | C |
| `0x7000c08e68` | vtable `0x70021bcc90` slot 2: range-checks `+0x18` against `x3` and tail-calls `f_700089b3c0` with `+0x10` | I |
| `0x7000c08ef4` | vtable `0x70021bcc90` slot 3: rejects null `x1` / null `+0xc0` / stale `+0x18`, else dispatches through `x1` | I |
| `0x7000c08f44` | vtable `0x70021bcc90` slot 4 getter: returns the pointer field at `+0x18` | I |
| `0x7000c08f4c` | vtable `0x70021bcc90` slot 5 constant: always returns 1 | I |
| `0x7000c08f54` | vtable `0x70021bccd0` slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c08f78` | virtual-dispatch thunk over the `+0x10`/`+0x20` pair, jumping to the method in `x4` | I |
| `0x7000c08fa0` | forwarder to the World Series lottery page builder that uses `WORLD_SERIES_WINNER` | C |
| `0x7000c08fb0` | fills the `0x100`-byte lottery block at `+0x4b8` with `WORLD_SERIES_WINNER`, `PRE_LOTTERY`,... | C |
| `0x7000c090c4` | constructor: base `f_70007e0f90`, clears `+0x98`, tail `f_70007df4cc` | I |
| `0x7000c09444` | `AmateurLottery` slot 6 init: calls `f_700076ab04`, stores the `f_700185c420` result at `+0x458`, then f_... | C |
| `0x7000c09490` | walks the list at `+0xa4` via `f_70017ccc58` and `f_700076c200` | I |
| `0x7000c09800` | `AmateurLottery` slot 7: forwarder to `f_70007df4d0` | C |
| `0x7000c09804` | `AmateurLottery` slot 8 draw: formats each pick's odds with snprintf using "`%.2f%%`" and fills the... | C |
| `0x7000c09b04` | destructor: `f_70007e10f0` then operator delete | I |
| `0x7000c09b28` | returns &object[`0x76e`], the `AmateurLottery` widget's accessor | C |
| `0x7000c09b34` | `AmateurLottery` slot 10: writes the `+0xf68` interface pointer and the `+0x718` string into the struct... | I |
| `0x7000c09b58` | free-tail stub for vtable `0x70021bcd60` (slot 1 of 6) | C |
| `0x7000c09b5c` | vtable `0x70021bcd60` slot 2: compares `+0x18` with `x3` then tail-calls `f_700089b3c0` on the `+0x10` pointer | I |
| `0x7000c09be8` | vtable `0x70021bcd60` slot 3: early-out on null `x1` or null `+0xc0`, else tail-dispatches through `x1` | I |
| `0x7000c09c38` | vtable `0x70021bcd60` slot 4 getter: returns the pointer field at `+0x18` | I |
| `0x7000c09c40` | vtable `0x70021bcd60` slot 5 constant: always returns 1 | I |
| `0x7000c09c48` | vtable `0x70021bcda0` slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c09c6c` | virtual-dispatch thunk: `x0` = `+0x10` base + (`+0x20` tag >> 1), then `pc` = `x4` | I |
| `0x7000c09c90` | two-hop forwarder: tail-calls `f_7000c09ca0` with the same arguments | I |
| `0x7000c09ca0` | forwarder to the draft `TABLE_INDEX` page builder at `f_7000c09cb0` | C |
| `0x7000c09cb0` | fills the draft-table block at `+0x5a8` with `PLAYER`/`IS_VALID`/`DATA`/`TABLE_INDEX`/`NUM_DRAFTED`... | C |
| `0x7000c09dcc` | builds a list view: `f_7000df0e34` then `f_7000df0aa0` rows | I |
| `0x7000c09e90` | sets view pointers `+0x170`..`+0x180` to sub-objects `+0x1e8`/`+0x240` | I |
| `0x7000c0a0a4` | stores the `f_70008bb110` halfword into `+0xa4` | I |
| `0x7000c0a0f0` | rebuilds `+0xa8` entry from `f_700076c680` and `f_7000668090` | I |
| `0x7000c0a294` | tests flags &0xf of object at `+0xb0` then `f_7000c0a0f0` | I |
| `0x7000c0a37c` | handles the `PlayerCardPrevPlayer` / `PlayerCardNextPlayer` commands and returns 2 when the `+0xa8`... | C |
| `0x7000c0a440` | `ViewDraftPicks` slot 8 draw: resets via `f_7000df0e34` and shows the "`No Players`" placeholder thro... | C |
| `0x7000c0a5a8` | constructor: base ctor then builds `+0xb0` sub-object | I |
| `0x7000c0a86c` | `ViewDraftPicks` destructor slot: tail-calls the widget destructor `f_70007e10f0` | C |
| `0x7000c0a870` | destructor: `f_7000c0a86c` then operator delete | I |
| `0x7000c0a894` | `ViewDraftPicks` slot 6 setup: memsets the view, reads the `TempPoolName` pool via `f_700055b900`, then... | C |
| `0x7000c0aa70` | vtable slot 7: tests `+0x1c8` and `+0xa0` then virtual-dispatches | I |
| `0x7000c0aadc` | returns &object[`0x7d7`], the `ViewDraftPicks` widget's accessor | C |
| `0x7000c0aae8` | `ViewDraftPicks` slot 10: writes the `+0xda8` interface pointer and the `+0x718` string into the struct... | I |
| `0x7000c0ab0c` | free-tail stub for vtable `0x70021bce90` (slot 1 of 6) | C |
| `0x7000c0ab10` | vtable `0x70021bce90` slot 2: guarded `+0x18` comparison, then tail-call into `f_700089b3c0` | I |
| `0x7000c0ab9c` | vtable `0x70021bce90` slot 3: null-checks `x1` and `+0xc0`, then dispatches through `x1` | I |
| `0x7000c0abec` | vtable `0x70021bce90` slot 4 getter: returns the pointer field at `+0x18` | I |
| `0x7000c0abf4` | vtable `0x70021bce90` slot 5 constant: always returns 1 | I |
| `0x7000c0abfc` | vtable `0x70021bced0` slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c0ac20` | vtable `0x70021bced0` slot 2 thunk: `x0` = `+0x10` base + (`+0x20` tag >> 1), then jumps to the method in `x4` | I |
| `0x7000c0ac3c` | lazily allocates the `+0xa48` singleton with operator new | I |
| `0x7000c0ac84` | releases the `+0xa48` singleton through its virtual destructor | I |
| `0x7000c0acc0` | forwarder to the page builder that uses `CONTROLLER_IS_CAPTAIN` | C |
| `0x7000c0acd0` | fills the `0x1c8`-byte block at `+0x790` with `SEASON`/`TOP_LEVEL`/`INBOX`/`ONLINE`/`FE_TEXTURE`/... | C |
| `0x7000c0af34` | installs vtable pointer from `+0xee8+0x10` into the object | I |
| `0x7000c0af64` | `TeamSelect` destructor slot: tail-calls `f_7000aa7088` | C |
| `0x7000c0af68` | destructor: `f_7000c0af64` then operator delete | I |
| `0x7000c0af8c` | `TeamSelect` slot 2: dispatches the team-select commands with strcmp on "`TeamSelect`" and rebuilds... | C |
| `0x7000c0b330` | forwarder to the `TEXTURE` page entry builder | C |
| `0x7000c0b340` | fills a `0x20`-byte `TEXTURE` entry at `+0x7b8` from the `+0xe80` resource handle, then tail `f_7000df0950` | C |
| `0x7000c0b378` | builds `TeamSelect` list via `f_7000df0e34`, branches on mode 1 | C |
| `0x7000c0b460` | allocates `0x78` bytes and fills them from `+0xc98` FE system | C |
| `0x7000c0b4d0` | front-end system object slot 1: deleting destructor that tail-calls free | C |
| `0x7000c0b4d4` | allocates `0x10` bytes and loads the roster file via `f_70009a385c` | C |
| `0x7000c0b528` | reads the two bytes at `+0x74` and `+0x75` and tail-calls `f_7000bb36dc` with them as two arguments | I |
| `0x7000c0b538` | front-end slot 54: bare forwarder to `f_7000aa57c4` | I |
| `0x7000c0b53c` | front-end slot 55: forwarder to `f_7000c0b568` | I |
| `0x7000c0b540` | front-end slot 56: forwarder to `f_7000c0b5a0` | I |
| `0x7000c0b544` | destructor: `f_7000ab5338` then operator delete | I |
| `0x7000c0b568` | registers a `SoundMan` object, storing it at `+0xa58` | C |
| `0x7000c0b5a0` | releases the object stored at `+0xa58` through its virtual slot 1, zeroes the slot, then tail-calls... | I |
| `0x7000c0b5dc` | front-end audio slot 2: tears down `UmpireBaseAudio` and PA_Announcer, then tails into the FEPlayBy... | C |
| `0x7000c0b638` | front-end audio slot 3: guards on the `+0x8` byte, calls the `f_7000ab7244` global and its virtual sl... | I |
| `0x7000c0b6a8` | front-end audio slot 5: same guarded pattern as slot 3 but keyed on `f_70003ed5e8`, then tail f_700... | I |
| `0x7000c0b718` | slot 6: passes `x2` through to `f_7000ab7bb0` when the `f_7000ab7244` global is non-null | I |
| `0x7000c0b758` | slot 7: passes `x2` through to `f_7000ab7d00` when the `f_7000ab7244` global is non-null | I |
| `0x7000c0b798` | slot 8: returns 1 when the `f_7000ab7244` global's `+0x8` byte is non-zero, else 0 | I |
| `0x7000c0b7c0` | slot 9: tail-calls `f_70003e54e4` with the `f_7000ab7244` global, doing nothing when it is null | I |
| `0x7000c0b7e4` | installs vtable pointer from `+0x158+0x10` into the object | I |
| `0x7000c0b814` | empty slot 0 destructor: 5 lines, prologue and return only, no operations | I |
| `0x7000c0b818` | slot 1: calls the empty `f_7000c0b814` then tail-calls `f_70003e5cfc` | I |
| `0x7000c0b83c` | slot 10: loads `+0x868` from the `f_7000ab7244` global and tail-calls `f_700057385c` | I |
| `0x7000c0b860` | FE_InitSettings: registers the two scene-sound names at `+0x6e4` and `+0xe86` through `f_70003e83fc` wi... | C |
| `0x7000c0b8d0` | walks the live-game base runners and logs "`Found runner at index %d`" for each one found | C |
| `0x7000c0c320` | atoi parses the argument, then a long data rebuild follows | I |
| `0x7000c0c380` | forwarder to the `INNING_SCORES` scorebug page builder | C |
| `0x7000c0c390` | fills the `+0xac8` scorebug block with `CURR_BATTER`, `CURR_PITCHER`, `OUTS`, `CUR_INNING` and... | C |
| `0x7000c0c7a0` | `GameInProgress` slot 8 draw: chooses between `TODAY`'S / `SPRING` / `PLAYOFF` / `SEASON STATS` and... | C |
| `0x7000c0cddc` | constructor: base ctor, memsets `+0xa8` (`0x130` bytes), vtable at `+0x0` | I |
| `0x7000c0ce28` | resets the `+0xa8` block (`0x130` bytes) and clears `+0x1e0` | I |
| `0x7000c0ce4c` | resets the `GameInProgress` view: memsets `0x130` bytes at `+0xa8`, clears `+0x98`, then calls `f_7000c0`... | C |
| `0x7000c0ced0` | allocates `0x20` bytes, copies two pointers at `+0x10` | I |
| `0x7000c0cfe8` | releases the four list pointers `+0x98`..`+0xb0` via `f_7000c0d240` | I |
| `0x7000c0d028` | `GameInProgressView` destructor slot: tail-calls the widget destructor `f_70007e10f0` | C |
| `0x7000c0d02c` | destructor: `f_7000c0d028` then operator delete | I |
| `0x7000c0d050` | resets `+0x98` and memsets `+0xa8` with `0x130` bytes | I |
| `0x7000c0d08c` | `GameInProgress` slot 7: forwarder to `f_70007df4d0` | C |
| `0x7000c0d090` | formats text with snprintf after `f_7001823640` lookup | C |
| `0x7000c0d1f8` | looks up id `+0x1dc` in the `+0x998` map, returns `+0xc` | I |
| `0x7000c0d21c` | looks up id `+0x1d8` in the `+0x998` map, returns `+0xc` | I |
| `0x7000c0d240` | walks a list node, releasing entries via `f_7000893fa0` | I |
| `0x7000c0d330` | returns &object[`0x7f2`], the `GameInProgress` widget's accessor | C |
| `0x7000c0d33c` | `GameInProgress` slot 10: writes the `+0x8e8` interface pointer and the `+0x718` string into the struct... | I |
| `0x7000c0d360` | free-tail stub for vtable `0x70021bd298` (slot 1 of 6) | C |
| `0x7000c0d364` | vtable `0x70021bd298` slot 2: compares `+0x18` against `x3` then tail-calls `f_700089b3c0` with `+0x10` | I |
| `0x7000c0d3f0` | vtable `0x70021bd298` slot 3: rejects null `x1` and null `+0xc0`, then dispatches through `x1` | I |
| `0x7000c0d440` | vtable `0x70021bd298` slot 4 getter: returns the pointer field at `+0x18` | I |
| `0x7000c0d448` | vtable `0x70021bd298` slot 5 constant: always returns 1 | I |
| `0x7000c0d450` | vtable `0x70021bd2d8` slot 1: calls `f_700088feb8` and tail-calls `f_70008b8530` | I |
| `0x7000c0d474` | virtual-dispatch thunk on the `+0x10`/`+0x20` pair, jumping to the method in `x4` | I |
| `0x7000c0d490` | vtable `0x70021bd300` slot 1: bare tail-call to `f_70008b8530` | I |
| `0x7000c0d494` | thunk over the `+0x8` function pointer and `+0x18` tag: `x0` = `x8` + (`x9` >> 1), then jumps to `x1` | I |
| `0x7000c0d4b0` | equality operator for the `0x20`-byte handle type: compares the `+0x8` and `+0x10` pointer pairs and re... | I |
| `0x7000c0d4f0` | reads the `chosen_roster` argument and applies it through the `ModeEntryRoster` event path | C |
| `0x7000c0d6bc` | maps `f_7000c7c52c` result to 0 or 2 | I |
| `0x7000c0d6dc` | returns the negation of `f_7000c7d830`'s bit | I |
| `0x7000c0d6f8` | forwards to `f_70007c84e8` and returns 0 | I |
| `0x7000c0d710` | forwards to `f_70007c8674` and returns 0 | I |
| `0x7000c0d728` | parses a ROAD TO THE SHOW argument via `f_7000d74ba4` then `f_7000d75160` | C |
| `0x7000c0d7b8` | queries `f_7000aa60e4` and virtual-dispatches slot `+0x68` | I |
| `0x7000c0d82c` | parses the command argument with atoi and strcasecmp against "`true`" and applies it via `f_700076`... | C |
| `0x7000c0d89c` | forwards to `f_7001824d40` and returns 0 | I |
| `0x7000c0d8b4` | passes float bits `0x411b0000` to `f_70005398c0` | I |
| `0x7000c0d8d4` | looks up the "`Announcements`" image table and shows the image widget through `f_70007df6f8` / f_70... | C |
| `0x7000c0d960` | forwarder to the `SHOW_DYNAMIC_PANELS` page builder | C |
| `0x7000c0d970` | fills the `0x80`-byte panel block at `+0xc58` with `HAS_ANNOUNCEMENTS`, `ANNOUNCMENT_NUMBER`,... | C |
| `0x7000c0da4c` | `GameModesMain` slot 6: initialises `SaveUtil` and the announcement panels, then tails into `f_7000c0db00` | C |
| `0x7000c0db00` | builds the `DYNAMIC_PANELS` list: looks up the "`Tiles`" / "`item`" nodes and creates... | C |
| `0x7000c0dc54` | `GameModesMain` slot 7: calls `f_70007df4d0` then the `ResetOnlineKeyboardState` helper `f_70004dde54` | C |
| `0x7000c0dc6c` | `GameModesMain` slot 8 draw: walks the `Announcements` entries (`total`, `total_time`, `image`,... | C |
| `0x7000c0df24` | constructor clearing `+0x124`, vtable from `+0x428+0x10` | I |
| `0x7000c0df5c` | `GameModesMain` destructor slot: tail-calls `f_7000ab41f8` | C |
| `0x7000c0df60` | destructor: `f_7000c0df5c` then operator delete | I |
| `0x7000c0df84` | returns &object[`0x84e`], the `GameModesMain` widget's accessor | C |
| `0x7000c0df90` | `GameModesMain` slot 10: writes the `+0x928` interface pointer and the `+0x718` string into the struct... | I |
| `0x7000c0dfb4` | free-tail stub for vtable `0x70021bd4a0` (slot 1 of 6) | C |
| `0x7000c0dfb8` | vtable `0x70021bd4a0` slot 2: guarded `+0x18` comparison then tail-call into `f_700089b3c0` | I |
| `0x7000c0e044` | vtable `0x70021bd4a0` slot 3: null-checks `x1` and its `+0xc0` field, then dispatches through `x1` | I |
| `0x7000c0e094` | vtable `0x70021bd4a0` slot 4 getter: returns the pointer field at `+0x18` | I |
| `0x7000c0e09c` | constant stub: returns 1 | I |
| `0x7000c0e0a4` | vtable `0x70021bd4e0` slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c0e0c8` | virtual-dispatch thunk computing the target from the `+0x10`/`+0x20` pair and jumping to `x4` | I |
| `0x7000c0e0e4` | free-tail stub for vtable `0x70021bd508` (slot 1 of 6) | C |
| `0x7000c0e0e8` | libc++ `std::basic_string` assignment: strlen of `x1`, memmove into the object at `x0`, old buffer rele... | C |
| `0x7000c0e330` | libc++ `std::basic_string` second assign path: strlen/memmove based rewrite of the object at `x0`, ca... | C |
| `0x7000c0e490` | vtable `0x70021bd508` slot 4: returns the `+0x18` pointer (basic_string data accessor) | C |
| `0x7000c0e498` | vtable `0x70021bd508` slot 5 constant: always returns 2 | I |
| `0x7000c0e4a0` | slot 1 of vtable `0x70021bd548`: calls `f_7001541118` and returns | I |
| `0x7000c0e4c4` | thunk over the `+0x8`/`+0x18` pair: `x0` = `x8` + (`x9` >> 1), then jumps to `x4` | I |
| `0x7000c0e4e0` | allocates a `0x20`-byte node with `f_7001541064` and fills its vtable (`+0x538+0x10`) and the `+0x8`/`+0x1`... | I |
| `0x7000c0e524` | equality operator for the allocated node type: compares the `+0x8` and `+0x10` pointer pairs of `x0` an... | I |
| `0x7000c0e570` | forwarder: tail-calls `f_7000c0e580` | I |
| `0x7000c0e580` | tail-calls `f_7000df0950` with sub-object at `+0xc60` | I |
| `0x7000c0e598` | looks up a rating via `f_70007cf940` then `f_70007cfa98` key 4 | I |
| `0x7000c0e6c8` | formats the value from `f_7000c9d404` with snprintf | C |
| `0x7000c0e75c` | renders progress text with `f_7000c9dde0` and snprintf | C |
| `0x7000c0e7d0` | builds the `GM_DATA` owner-expectations record from `rating`, `rating_delta`, `security`,... | C |
| `0x7000c0eed4` | formats a string via snprintf after `f_7000c9dde0` | C |
| `0x7000c0ef88` | returns the byte flag at `+0x98` | I |
| `0x7000c0ef90` | calls `f_7001824c18` with codes `0x15` and 1 | I |
| `0x7000c0efb0` | sets the flag byte at `+0xcb0` to 1 | I |
| `0x7000c0efc8` | stores the atoi result at `+0x99` | I |
| `0x7000c0f004` | stores the atoi result at `+0x9a` | I |
| `0x7000c0f040` | returns the byte flag at `+0x99` | I |
| `0x7000c0f048` | returns the byte flag at `+0x9a` | I |
| `0x7000c0f050` | calls `f_700076c990` with codes `0x48` and 1 | I |
| `0x7000c0f070` | constructor: clears `+0x98`..`+0x9c`, vtable from `+0x630` | I |
| `0x7000c0f0b0` | `LaunchPad` destructor slot: tail-calls the widget destructor `f_70007e10f0` | C |
| `0x7000c0f0b4` | destructor: `f_7000c0f0b0` then operator delete | I |
| `0x7000c0f0d8` | `LaunchPad` slot 6 init: queries modes 1 and 2 via `f_7001824b74`, wires the launch-pad entries and t... | C |
| `0x7000c0f238` | `LaunchPad` slot 7: forwarder to `f_70007df4d0` | C |
| `0x7000c0f240` | forwarder to the page builder that uses `IS_ALL_STAR_GAME` | C |
| `0x7000c0f250` | fills the `0x60`-byte block at `+0xcf0` with `PITCHER`, `IS_ALL_STAR_GAME` and `VIEWED_TEAM`, then ta... | C |
| `0x7000c0f2f0` | `LaunchPad` slot 8 draw: resets via `f_7000df0e34` then fills the launch-pad tiles from `f_700181c7f8`... | C |
| `0x7000c0f45c` | returns &object[`0x7a1`], the `LaunchPad` widget's accessor | C |
| `0x7000c0f468` | `LaunchPad` slot 10: writes the `+0x9a0` interface pointer and the `+0x718` string into the struct at `x8` | I |
| `0x7000c0f48c` | free-tail stub for vtable `0x70021bd6a8` (slot 1 of 6) | C |
| `0x7000c0f490` | vtable `0x70021bd6a8` slot 2: compares `+0x18` with `x3`, then tail-calls `f_700089b3c0` using the `+0x10`... | I |
| `0x7000c0f51c` | vtable `0x70021bd6a8` slot 3: returns on null `x1` or null `+0xc0`, else dispatches through `x1` | I |
| `0x7000c0f56c` | vtable `0x70021bd6a8` slot 4 getter: returns the pointer field at `+0x18` | I |
| `0x7000c0f574` | vtable `0x70021bd6a8` slot 5 constant: always returns 1 | I |
| `0x7000c0f57c` | vtable `0x70021bd6e8` slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c0f5a0` | virtual-dispatch thunk on the `+0x10`/`+0x20` pair, jumping to `x4` | I |
| `0x7000c0f5c0` | handles the "`RIGHT`" command argument: strcasecmp against it, then routes into `f_700181a81c` | C |
| `0x7000c0f710` | forwarder to the page builder that uses `BATTERS_STRIKEOUTS` | C |
| `0x7000c0f720` | fills the `0x180`-byte block at `+0xea0` with `PLAYER`, `VALID_PLAYER`, `BATTERS_AT_BATS`,... | C |
| `0x7000c0f8c0` | `MatchupStats` slot 8 draw: resets via `f_7000df0e34` and rebuilds the matchup rows by table index (L... | C |
| `0x7000c0fcc4` | constructor: clears `+0x98`/`+0xa5`, vtable from `+0x718` | I |
| `0x7000c0fd00` | `MatchupStats` slot 6: clears `+0x98` and `+0x10`, walks the players and logs "... | C |
| `0x7000c0fe6c` | `MatchupStats` slot 7: forwarder to `f_70007df4d0` | C |
| `0x7000c0fe70` | destructor: `f_70007e10f0` then operator delete | I |
| `0x7000c0fe94` | returns &object[`0xd6a`], the `MatchupStats` widget's accessor | C |
| `0x7000c0fea0` | `MatchupStats` slot 10: writes the `+0x9d8` interface pointer and the `+0x718` string into the struct a... | I |
| `0x7000c0fec4` | free-tail stub for vtable `0x70021bd790` (slot 1 of 6) | C |
| `0x7000c0fec8` | vtable `0x70021bd790` slot 2: guarded `+0x18` comparison then tail-call into `f_700089b3c0` | I |
| `0x7000c0ff54` | vtable `0x70021bd790` slot 3: null-checks `x1` and `+0xc0` then dispatches through `x1` | I |
| `0x7000c0ffa4` | vtable `0x70021bd790` slot 4 getter: returns the pointer field at `+0x18` | I |
| `0x7000c0ffac` | vtable `0x70021bd790` slot 5 constant: always returns 1 | I |
| `0x7000c0ffb4` | vtable `0x70021bd7d0` slot 1: calls `f_700088feb8`, then tail-calls `f_70008b8530` | I |
| `0x7000c0ffd8` | vtable `0x70021bd7d0` slot 2 thunk: `x0` = `+0x10` base + (`+0x20` tag >> 1), then `pc` = `x4` | I |
| `0x7000c10000` | forwarder: tail-calls `f_7000c10010` | I |
| `0x7000c10010` | tail-calls `f_7000df0950` with sub-object at `+0xeb0` | I |
| `0x7000c10028` | constructor installing vtable pointer from `+0x7e8+0x10` | I |
| `0x7000c10058` | `LockerMain` destructor slot: tail-calls the widget destructor `f_70007e10f0` | C |
| `0x7000c1005c` | destructor: `f_7000c10058` then operator delete | I |
| `0x7000c10080` | `LockerMain` slot 6: forwarder to `f_70007df4cc` | C |
| `0x7000c10084` | `LockerMain` slot 7: forwarder to `f_70007df4d0` | C |
| `0x7000c10088` | `LockerMain` slot 8: copies the 32-bit id at `x1+0x0` onto the stack and calls `f_7000df0aa0` with the... | C |
| `0x7000c100c4` | returns &object[`0xfe2`], the `LockerMain` widget's accessor | C |
| `0x7000c100d0` | `LockerMain` slot 10: writes the `+0xa68` interface pointer and the `+0x718` string into the struct at `x8` | I |
| `0x7000c10100` | forwarder to the page builder that uses `TOTAL_COLLECTED` | C |
| `0x7000c10110` | fills the collection-progress entry behind the `+0xa78` handle with `TOTAL_COLLECTED` and... | C |
| `0x7000c101fc` | reads the collection-group index at `+0x9c` (limited to `0x270`) and rebuilds the "... | C |
| `0x7000c1027c` | writes the `collection_group_id` at `+0x9c` and rebuilds the "`collections`" `DATA_CS` list through... | C |
| `0x7000c10310` | writes `collection_id`, `page` and `per_page` from `+0xa0`/`+0xa4`, then builds the `CARD%d` reward i... | C |
| `0x7000c105b0` | writes `collection_id` from `+0xa0` and rebuilds the `DATA_C` `items`, `collection_index` and... | C |
| `0x7000c10a2c` | reads the `DATA_C_CURRENT` `item_id` argument, looks it up via `f_70007dbf20` and applies it with f... | C |
| `0x7000c10aa4` | reads the `total_pages` argument with atoi into the `+0xa4` page count and rebuilds the collection... | C |
| `0x7000c10b6c` | returns the 32-bit field at `+0x98` of the object at `x0` | I |
| `0x7000c10b74` | returns 0, 1 or 2 from the two dwords at `+0x9c` | I |
| `0x7000c10b90` | looks up the `DATA_CGS` `collection_group` record and the `DATA_CS` `collection` record, resolvin... | C |
| `0x7000c10cd0` | resolves `DATA_C_CURRENT` then the `items`/`item` record reached at `+0x384` | C |
| `0x7000c10dac` | resolves `DATA_C_REWARD_ITEM` and its `rewards`/`reward`/`item` records at `+0x7d1` | C |
| `0x7000c10ea0` | tests for `DATA_C_CURRENT` at `+0x384` and returns 2 when the lookup fails | C |
| `0x7000c10f30` | scans the `items` table by `collection_index` and reads the `quantity` and `is_collectable` fields | C |
| `0x7000c110a0` | reads `collection_index` and `quantity` from `DATA_C_CURRENT` and calls `f_7000c117d0` with them | C |
| `0x7000c11180` | walks the `items`/`item` list at record offset `+0x8fe` looking for a `collection_index` | C |
| `0x7000c11288` | forwards to `f_7000a90178` and returns 0 | I |
| `0x7000c112a0` | builds the `COLLECT OPTIONS` menu entries (`View in Marketplace`, `Auto Select`) for a collectabl... | C |
| `0x7000c113d8` | constructor: clears `+0xa8`, vtable from `+0xa30+0x10` | I |
| `0x7000c11414` | vtable `0x70021bda40` slot 0: tail-call to `f_70007e10f0`, the shared base teardown | I |
| `0x7000c11418` | destructor: `f_7000c11414` then operator delete | I |
| `0x7000c1143c` | Collections vtable slot 6: compares `x20` with 1.0 then reads `+0x1d8` of the object returned by f_70... | I |
| `0x7000c114c0` | Collections vtable slot 7: returns early on a negative index (sign bit), else tail-calls `f_700094`... | I |
| `0x7000c114fc` | formats a `FIRST_CARD_%d` key from the id table at `+0xa78` and fills the list row | C |
| `0x7000c115e0` | populates the `collection` card list, walking `items`/`item` and building `FIRST_CARD_%d` keys | C |
| `0x7000c117d0` | copies `+0xb4` into `+0xb0`, then finds the `items`/`item` entry at `+0x8fe` by `collection_index` | C |
| `0x7000c118c8` | Collections vtable slot 4: returns the embedded name pointer `x0 + 0xa75` | I |
| `0x7000c118d4` | Collections vtable slot 10: writes the 3-word descriptor at `x8` from `+0xa80` and `+0x718` | I |
| `0x7000c118f8` | vtable `0x70021bdaa8` slot 1 deleting destructor: tail-calls free on `x0` | I |
| `0x7000c118fc` | string-holder virtual slot 2: checks the `+0x18` length against `x3`, then grows and copies with strl... | C |
| `0x7000c11b44` | string-holder virtual slot 3: same `+0x18` length check, shorter strlen/memmove copy path; entered... | C |
| `0x7000c11ca4` | string-holder slot 4: returns the length field at `+0x18` | I |
| `0x7000c11cac` | string-holder slot 5: returns the constant 2 | I |
| `0x7000c11cb4` | vtable `0x70021bdae8` slot 1: spills `x0` and calls `f_7001541118`, returning nothing | I |
| `0x7000c11cd8` | adjustor thunk: forms the real object pointer from `+0x8` + (`+0x18` >> 1) and jumps through `x4` | I |
| `0x7000c11cf4` | clone-like slot 3: allocates `0x20` bytes, installs the table at vtable`+0xad8+0x10` and copies `+0x8`.... | I |
| `0x7000c11d38` | equality helper: compares the key at `+0x8` and the pointer pair at `+0x10`, returning 1 when equal | I |
| `0x7000c11d78` | vtable `0x70021bdb20` slot 1 deleting destructor: tail-calls free | I |
| `0x7000c11d7c` | container vtable slot 2: `+0x18` capacity check, then tail-calls `f_700089b3c0` on the buffer | I |
| `0x7000c11e08` | container slot 3: returns unless `x1` and `x1+0xc0` are set, otherwise tail-dispatches through `x1` | I |
| `0x7000c11e58` | container vtable slot 4: returns the count at `+0x18` | I |
| `0x7000c11e60` | container vtable slot 5: returns the constant 1 | I |
| `0x7000c11e68` | 3-slot table slot 1: calls `f_700088feb8`, then tail-calls `f_70008b8530` to finish the teardown | I |
| `0x7000c11e8c` | adjustor thunk over `+0x10`/`+0x20`: recomputes the object pointer and jumps through `x4` | I |
| `0x7000c11ea8` | vtable `0x70021bdb88` slot 1 deleting destructor: tail-calls free | I |
| `0x7000c11eac` | vtable slot 2: allocates `0x18`-byte nodes, copies via `f_70008a8948` | I |
| `0x7000c11f40` | map vtable slot 3: same null-`x1` / short-`+0x18` / null-`+0xc0` guards, then dispatches through `x1` | I |
| `0x7000c11f90` | map vtable slot 4: returns the size at `+0x18` | I |
| `0x7000c11f98` | map vtable slot 5: returns the constant 6 | I |
| `0x7000c11fa0` | vtable `0x70021bdbc8` slot 1 deleting destructor: tail-calls free | I |
| `0x7000c11fa4` | adjustor thunk that fixes up the object pointer and dispatches through register `x7` | I |
| `0x7000c11fc0` | thin wrapper: tail-calls `f_7000c11fd0` with the caller's arguments | I |
| `0x7000c11fd0` | vtable `0x700215c000` slot 447: fills an invite/buddy descriptor (sizes `0x80`, name at `+0x18`, `+0x28`... | C |
| `0x7000c120e8` | builds the `LG_CREATE_LIST` `league_settings`/`game_settings` request and calls `f_7000c13af0` for... | C |
| `0x7000c12260` | league-creation reply: fills the `LG_CREATE_GAME_LIST` fields for the new `league` and snprintf's... | C |
| `0x7000c125c0` | player search: packs `search_text`/`substring`/`search_type`/`result_limit` and walks the... | C |
| `0x7000c12b30` | continuation of the search flow: appends the `name` field to the `LG_CREATE_LIST` entry | C |
| `0x7000c12d18` | reads the `+0x408` list and tests flags `+0xe0`/`+0xe1` | I |
| `0x7000c12d74` | handler for the `Enter Username` dialog: stores the typed string and atoi's the selected index | C |
| `0x7000c12e90` | walks the `BuddyList` container at `+0x20e` and fills the friend rows | C |
| `0x7000c130bc` | builds a string from the `BuddyList` table, reserving strlen`+0x10` bytes and comparing the result... | C |
| `0x7000c13280` | same string build as `0x7000c130bc` but reading the `InvitedTable` table | C |
| `0x7000c13444` | sets the 32-bit flag at `+0x98` to 1 and returns 0 | I |
| `0x7000c13454` | clears the 32-bit flag at `+0x98` and returns 0 | I |
| `0x7000c13460` | reads a 16-bit argument into `+0x9c` via `f_70008bb110` | I |
| `0x7000c13484` | parses a number with strtoul into the `+0xb8` field | C |
| `0x7000c13510` | builds the 3-entry invite menu (`Invite Friend`, `Invite By Name`, `Cancel`) by packing label byt... | C |
| `0x7000c13570` | fills the `SEARCH RESULTS` prompt and snprintf's `No players found matching %s.` when the search... | C |
| `0x7000c136bc` | constructor: clears `+0x98`..`+0xe0`, vtable from `+0xd48` | I |
| `0x7000c13708` | vtable slot 0: releases `+0xd0` via `f_7000c14350` then `f_70007e10f0` | I |
| `0x7000c137d4` | destructor: `f_7000c13708` then operator delete | I |
| `0x7000c137f8` | lg_Create vtable slot 6: clears the small-string flag at `+0xa0`, then releases `+0xd0` via `f_7000c14350` | I |
| `0x7000c13848` | lg_Create vtable slot 7: same `+0xa0` reset and `+0xd0` release, entered through `f_70007df4d0` | I |
| `0x7000c13898` | lg_Create vtable slot 8: formats 4 keys from the id at `x1`+0 and the `+0xb00` table and drives the i... | I |
| `0x7000c13af0` | reads the `playoff_teams` option and applies it alongside `max_teams` to the new league | C |
| `0x7000c13c4c` | lg_Create vtable slot 4: returns the embedded name pointer `x0 + 0xa18` | I |
| `0x7000c13c58` | lg_Create vtable slot 10: writes the 3-word descriptor at `x8` from `+0xb08` and `+0x718` | I |
| `0x7000c13c7c` | vtable `0x70021bddc0` slot 1 deleting destructor: tail-calls free | I |
| `0x7000c13c80` | string-holder virtual slot 2: `+0x18` length check, then the strlen/memmove grow-and-copy path | C |
| `0x7000c13ec8` | string-holder virtual slot 3: same `+0x18` length check then the copy path, called from slot 2 | C |
| `0x7000c14028` | string-holder slot 4: returns the length field at `+0x18` | I |
| `0x7000c14030` | string-holder slot 5: returns the constant 2 | I |
| `0x7000c14038` | vtable `0x70021bde00` slot 1: spills `x0` and calls `f_7001541118` | I |
| `0x7000c1405c` | adjustor thunk: pointer fix-up from `+0x8` and `+0x18`, then dispatch through `x4` | I |
| `0x7000c14078` | clone-like slot 3: allocates `0x20` bytes, installs the table at vtable`+0xdf0+0x10` and copies `+0x8` | I |
| `0x7000c140bc` | equality helper: key at `+0x8` plus the `+0x10` pointer pair, returning 1 when both match | I |
| `0x7000c140fc` | vtable `0x70021bde38` slot 1 deleting destructor: tail-calls free | I |
| `0x7000c14100` | container vtable slot 2: `+0x18` capacity check then tail-calls `f_700089b3c0` | I |
| `0x7000c1418c` | container slot 3: null/length/`+0xc0` guards on `x1`, then tail-dispatch through `x1` | I |
| `0x7000c141dc` | container vtable slot 4: returns the count at `+0x18` | I |
| `0x7000c141e4` | container vtable slot 5: returns the constant 1 | I |
| `0x7000c141ec` | 3-slot table slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c14210` | adjustor thunk over `+0x10`/`+0x20`, dispatching through `x4` | I |
| `0x7000c1422c` | vtable `0x70021bdea0` slot 1 deleting destructor: tail-calls free | I |
| `0x7000c14230` | vtable slot 2: allocates `0x18`-byte node, copies via `f_70008a8948` | I |
| `0x7000c142c4` | map slot 3: null-`x1`, short-`+0x18` and null-`+0xc0` guards, then dispatch through `x1` | I |
| `0x7000c14314` | map vtable slot 4: returns the size at `+0x18` | I |
| `0x7000c1431c` | map vtable slot 5: returns the constant 6 | I |
| `0x7000c14324` | vtable `0x70021bdee0` slot 1 deleting destructor: tail-calls free | I |
| `0x7000c14328` | adjustor thunk (`x7` target) with three unreachable trap sites in the fix-up | I |
| `0x7000c14350` | finds or inserts an entry keyed by `+0x8` | I |
| `0x7000c1440c` | vtable `0x70021bdf08` slot 1: spills `x0` and calls `f_7001541118` | I |
| `0x7000c14430` | adjustor thunk: pointer fix-up from `+0x8` and `+0x18`, dispatch through `x4` | I |
| `0x7000c1444c` | clone-like slot 3: allocates `0x20` bytes, installs the table at vtable`+0xef8+0x10`, copies `+0x8` | I |
| `0x7000c14490` | equality helper comparing `+0x8` and the `+0x10` pointer pair, returning 1 on a match | I |
| `0x7000c144d0` | grows the hash table: `f_700154104c`, `f_7000c14620`, resize `f_7000c147ec` | I |
| `0x7000c14620` | copies a string then memmoves into the `f_7000c147ec` vector | C |
| `0x7000c147ec` | `std::vector` length_error path: adds `0x4c0` to `x0`, calls the length_error thrower, then tails f_700... | C |
| `0x7000c14800` | erases or relinks an entry keyed by `+0x10` | I |
| `0x7000c148c0` | builds a Leagues record with commissioner_platform_id via `f_7000937d90` | C |
| `0x7000c14be0` | builds the `league_ids` list into a `0x400`-byte buffer using memmove and `f_7000a14e70` | C |
| `0x7000c14e20` | looks up the `MY_LEAGUES_DATA` record at `+0x610` and hands the found object to `f_70007dc2bc` | C |
| `0x7000c14e60` | logs the `stats.bin` read failure with `f_70009a34ac` | C |
| `0x7000c14ee8` | reports a `stats.bin` failure then calls `f_7001824c18`(`0x13`) | C |
| `0x7000c14f2c` | reads `MY_LEAGUES_DATA_CURRENT` and searches it for the matching `mlb_team_id` | C |
| `0x7000c15024` | returns the byte at `+0xb0` of the object at `x0` | I |
| `0x7000c1502c` | constructor: clears `+0x98`..`+0xc8`, vtable from `+0xb80` | I |
| `0x7000c15080` | vtable slot 0: releases `+0xc0` via `f_7000c15a40` | I |
| `0x7000c15150` | destructor: `f_7000c15080` then operator delete | I |
| `0x7000c15180` | lg_Entry vtable slot 6: clears `+0xb0`, writes 0 to the entry column at `+0x6c8` and releases the string | I |
| `0x7000c1521c` | lg_Entry vtable slot 7: tail-call to `f_70007df4d0`, the other base slot entry | I |
| `0x7000c15220` | unreachable trap stub, 9 lines: 2 `rt_udf` sites and no operations | I |
| `0x7000c15230` | serialises an lg_Entry record with memmove and `f_70000e3894` | C |
| `0x7000c15460` | lg_Entry vtable slot 4: returns the embedded name pointer `x0 + 0x501` | I |
| `0x7000c1546c` | lg_Entry vtable slot 10: writes the 3-word descriptor at `x8` from `+0xb88` and `+0x718` | I |
| `0x7000c15490` | vtable `0x70021be050` slot 1 deleting destructor: tail-calls free | I |
| `0x7000c15494` | string-holder virtual slot 2: `+0x18` length check, then strlen/memmove grow-and-copy | C |
| `0x7000c156dc` | string-holder virtual slot 3: `+0x18` length check then the copy path, called from slot 2 | C |
| `0x7000c1583c` | string-holder slot 4: returns the length field at `+0x18` | I |
| `0x7000c15844` | string-holder slot 5: returns the constant 2 | I |
| `0x7000c1584c` | vtable `0x70021be090` slot 1: spills `x0` and calls `f_7001541118` | I |
| `0x7000c15870` | adjustor thunk: pointer fix-up from `+0x8` and `+0x18`, dispatch through `x4` | I |
| `0x7000c1588c` | clone-like slot 3: allocates `0x20` bytes, installs the table at vtable`+0x80+0x10`, copies `+0x8`..`+0x18` | I |
| `0x7000c158d0` | equality helper comparing `+0x8` and the `+0x10` pointer pair, returning 1 on a match | I |
| `0x7000c15910` | vtable `0x70021be0c8` slot 1 deleting destructor: tail-calls free | I |
| `0x7000c15914` | container vtable slot 2: `+0x18` capacity check then tail-calls `f_700089b3c0` | I |
| `0x7000c159a0` | container slot 3: null/length/`+0xc0` guards on `x1`, then tail-dispatch through `x1` | I |
| `0x7000c159f0` | container vtable slot 4: returns the count at `+0x18` | I |
| `0x7000c159f8` | container vtable slot 5: returns the constant 1 | I |
| `0x7000c15a00` | 3-slot table slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c15a24` | adjustor thunk over `+0x10`/`+0x20`, dispatching through `x4` | I |
| `0x7000c15a40` | recursively frees a linked list, both children then node | I |
| `0x7000c15ab8` | vtable `0x70021be130` slot 1: spills `x0` and calls `f_7001541118` | I |
| `0x7000c15adc` | clone-like slot 2: allocates `0x20` bytes, installs the table at vtable`+0x120+0x10`, copies `+0x8` | I |
| `0x7000c15b20` | adjustor thunk for a 4-argument method: masks `x3`/`x4` to one bit each, then dispatches through `x5` | I |
| `0x7000c15b44` | equality helper with three unreachable trap sites behind the `+0x8` / `+0x10` comparisons | I |
| `0x7000c15b90` | builds the `0x4000`-byte league-browser query from `search_text`, `sort_column`, `sort_ascending` a... | C |
| `0x7000c15f50` | reads `FIND_DATA_CURRENT` at `+0x829` and resolves the currently selected league record | C |
| `0x7000c1600c` | fills the league-option fields (`num_teams`, `membership`, `atmosphere`, the three difficulty set... | C |
| `0x7000c161b0` | compares the request name with `FORMING`, `FRIENDS`, `LEAGUENAME` and `COMNAME` and sets the byte... | C |
| `0x7000c16280` | handles the `FIND_DATA`/`leagues` reply: atoi's `total_pages` and stores the paging count | C |
| `0x7000c163a0` | the `Search` button handler: collects the typed text and atoi's the selected result index | C |
| `0x7000c16508` | resolves the string at `+0xc0` and stores it at `+0xa1` | I |
| `0x7000c16534` | reads `FIND_DATA_CURRENT` and compares `commissioner_platform` / `commissioner_platform_id` to pi... | C |
| `0x7000c166cc` | builds the league popup entries (`League Options`, `Join League`, `View Members`) from... | C |
| `0x7000c168cc` | view initialiser: clears `+0x98`, sets the byte at `+0xa0` to `0x12` and stores the pointer at `+0xa1` | I |
| `0x7000c1692c` | vtable slot 0: installs vtable, releases `+0xd0`, `f_70007e10f0` | I |
| `0x7000c169b0` | destructor: `f_7000c1692c` then operator delete | I |
| `0x7000c169d4` | lg_Find vtable slot 6: takes the index at `x1`, clears `+0x98` and refills the row when the index is... | I |
| `0x7000c16a5c` | lg_Find vtable slot 7: on a negative index it writes the team/page count at `+0xd8` | I |
| `0x7000c16b10` | empty function, 7 lines: prologue and return only (lg_Find slot 8) | I |
| `0x7000c16b18` | lg_Find vtable slot 4: returns the embedded name pointer `x0 + 0xaef` | I |
| `0x7000c16b24` | lg_Find vtable slot 10: writes the 3-word descriptor at `x8` from `+0xba8` and `+0x718` | I |
| `0x7000c16b48` | vtable `0x70021be2a8` slot 1 deleting destructor: tail-calls free | I |
| `0x7000c16b4c` | string-holder virtual slot 2: `+0x18` length check, then grows and copies with strlen/memmove | C |
| `0x7000c16d94` | string-holder virtual slot 3: `+0x18` length check then the copy path, called from slot 2 | C |
| `0x7000c16ef4` | string-holder slot 4: returns the length field at `+0x18` | I |
| `0x7000c16efc` | string-holder slot 5: returns the constant 2 | I |
| `0x7000c16f04` | vtable `0x70021be2e8` slot 1: spills `x0` and calls `f_7001541118` | I |
| `0x7000c16f28` | adjustor thunk: pointer fix-up from `+0x8` and `+0x18`, dispatch through `x4` | I |
| `0x7000c16f44` | clone-like slot 3: allocates `0x20` bytes, installs the table at vtable`+0x2d8+0x10`, copies `+0x8` | I |
| `0x7000c16f88` | equality helper comparing `+0x8` and the `+0x10` pointer pair, returning 1 on a match | I |
| `0x7000c16fc8` | vtable `0x70021be320` slot 1 deleting destructor: tail-calls free | I |
| `0x7000c16fcc` | container vtable slot 2: `+0x18` capacity check then tail-calls `f_700089b3c0` | I |
| `0x7000c17058` | container slot 3: null/length/`+0xc0` guards on `x1`, then tail-dispatch through `x1` | I |
| `0x7000c170a8` | container vtable slot 4: returns the count at `+0x18` | I |
| `0x7000c170b0` | container vtable slot 5: returns the constant 1 | I |
| `0x7000c170b8` | 3-slot table slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c170dc` | adjustor thunk over `+0x10`/`+0x20`, dispatching through `x4` | I |
| `0x7000c170f8` | vtable `0x70021be388` slot 1 deleting destructor: tail-calls free | I |
| `0x7000c170fc` | vtable slot 2: allocates `0x18`-byte map node, copies via `f_70008a8948` | I |
| `0x7000c17190` | map slot 3: null-`x1`, short-`+0x18` and null-`+0xc0` guards, then dispatch through `x1` | I |
| `0x7000c171e0` | map vtable slot 4: returns the size at `+0x18` | I |
| `0x7000c171e8` | map vtable slot 5: returns the constant 6 | I |
| `0x7000c171f0` | vtable `0x70021be3c8` slot 1 deleting destructor: tail-calls free | I |
| `0x7000c171f4` | adjustor thunk that fixes up the object pointer and dispatches through register `x7` | I |
| `0x7000c17210` | builds the `LG_GAMES` request with `dynamic_filters` and `ary_moment` from `league_id` and... | C |
| `0x7000c1742c` | resolves the `CURRENT_GAME` record at `+0xe24` by `league_id` and `league_game_id` | C |
| `0x7000c174f0` | builds a league game-entry row from `CURRENT_GAME` fields (`has_winner`, `NO_STATS`, `SINGLE`) th... | C |
| `0x7000c17970` | walks the `LG_GAMES`/`league_games`/`league_game` table filling `has_winner`, `opp_mlb_team_id` a... | C |
| `0x7000c17b20` | the league game viewer: fills `league.team_view` from the `LG_GAMES` team data, including... | C |
| `0x7000c1836c` | compares the request key against `CURRENT` and `OPPONENT` and sets the side flag at `+0xc9` | C |
| `0x7000c183f4` | reads the `can_sim` flag from the `LG_GAMES` `league_team` record and reports it as a boolean | C |
| `0x7000c18478` | constructor: clears `+0x98`..`+0xcc`, vtable from `+0x488` | I |
| `0x7000c184dc` | vtable slot 0: releases `+0xa0` via `f_70015410b4` | I |
| `0x7000c18534` | destructor: `f_7000c184dc` then operator delete | I |
| `0x7000c18558` | lg_GameManagement vtable slot 6: clears `+0x98` and `+0xbc` and resets the visible row range at `+0xa0`... | I |
| `0x7000c185bc` | lg_GameManagement slot 7: bounds-checks the entry against the `CC_FILTER` list, then re-selects it | C |
| `0x7000c1861c` | empty function, 7 lines: prologue and return only (lg_GameManagement slot 8) | I |
| `0x7000c18624` | fills the league_team_stats request from `league_id` and `mlb_team_id`, reading the mode byte at... | C |
| `0x7000c186a8` | virtual-dispatches to the `+0x8` object then allocates `0x20` bytes | I |
| `0x7000c18708` | lg_GameManagement vtable slot 4: returns the embedded name pointer `x0 + 0x7c6` | I |
| `0x7000c18714` | lg_GameManagement vtable slot 10: writes the 3-word descriptor at `x8` from `+0xbe0` and `+0x718` | I |
| `0x7000c18738` | vtable `0x70021be500` slot 1 deleting destructor: tail-calls free | I |
| `0x7000c1873c` | string-holder virtual slot 2: `+0x18` length check, then strlen/memmove grow-and-copy | C |
| `0x7000c18984` | string-holder virtual slot 3: `+0x18` length check then the copy path, called from slot 2 | C |
| `0x7000c18ae4` | string-holder slot 4: returns the length field at `+0x18` | I |
| `0x7000c18aec` | string-holder slot 5: returns the constant 2 | I |
| `0x7000c18af4` | vtable `0x70021be540` slot 1: spills `x0` and calls `f_7001541118` | I |
| `0x7000c18b18` | adjustor thunk: pointer fix-up from `+0x8` and `+0x18`, dispatch through `x4` | I |
| `0x7000c18b34` | clone-like slot 3: allocates `0x20` bytes, installs the table at vtable`+0x530+0x10`, copies `+0x8`..`+0x18` | I |
| `0x7000c18b78` | equality helper comparing `+0x8` and the `+0x10` pointer pair, returning 1 on a match | I |
| `0x7000c18bb8` | vtable `0x70021be578` slot 1 deleting destructor: tail-calls free | I |
| `0x7000c18bbc` | container vtable slot 2: `+0x18` capacity check then tail-calls `f_700089b3c0` | I |
| `0x7000c18c48` | container slot 3: null/length/`+0xc0` guards on `x1`, then tail-dispatch through `x1` | I |
| `0x7000c18c98` | container vtable slot 4: returns the count at `+0x18` | I |
| `0x7000c18ca0` | container vtable slot 5: returns the constant 1 | I |
| `0x7000c18ca8` | 3-slot table slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c18ccc` | adjustor thunk over `+0x10`/`+0x20` with two trap sites, dispatching through `x4` | I |
| `0x7000c18cf0` | rebuilds the `league_teams_left` / league_teams_right split for a `league_id` from the... | C |
| `0x7000c19068` | reads the `LG_NEWS_CHAT_DATA` chat log from `from_index` for a `league_id` | C |
| `0x7000c190f0` | sets the league `special` option `ADV_AI_ON` to the value passed in | C |
| `0x7000c1916c` | sends the `new_commissioner_id` from `+0x9c` to the league service for a `league_id` | C |
| `0x7000c191d0` | small request builder: forwards `league_id` to `f_7000a15228` and returns 0 | C |
| `0x7000c1921c` | posts the blocked account lists and `chat_text` for a `league_id` (chat send) | C |
| `0x7000c19348` | sends the `CHECKRESTRICTID` request for a `team_id` and reads back `RESTRICT_RESULT` | C |
| `0x7000c193e8` | league home lookup: reads the `HOME_DATA_CURRENT` player row (`player_id`, `mlb_team_id`) and val... | C |
| `0x7000c1965c` | same `HOME_DATA_CURRENT` home lookup as `0x7000c193e8`, but its column read goes through `f_7000a63c`... | C |
| `0x7000c198b4` | refreshes the `LG_NEWS_CHAT_DATA` table (key `0x1a`) after a chat post | C |
| `0x7000c19940` | handler for the `Enter chat text` dialog: takes the typed line and writes it into the chat buffer | C |
| `0x7000c19d20` | logs 'Replaced `%s` with `%s`' while swapping a roster entry | C |
| `0x7000c19ea0` | tests whether the string at `+0xb8` is empty | I |
| `0x7000c19ec0` | looks up `LG_NEWS_CHAT_DATA` and hands the chat object to `f_70007dc2bc` | C |
| `0x7000c19f10` | reads `commissioner_id` out of `HOME_DATA`/`league` into a 32-bit output slot | C |
| `0x7000c19fac` | reads the `league_teams_coms` / `league_team` communicator row and stores the player id at `+0x9c` | C |
| `0x7000c1a0c8` | returns the 32-bit field at `+0xd0` of the object at `x0` | I |
| `0x7000c1a0d0` | stores the atoi result at `+0xd0`, then updates state | I |
| `0x7000c1a11c` | fills the `FORMING OPTIONS` label pair into `x3` and returns 0 | C |
| `0x7000c1a134` | builds the `CHALLENGE OPTIONS` menu from the `HOME_DATA_CURRENT` player row (`player_platform`,... | C |
| `0x7000c1a498` | builds the `ABANDON OPTIONS` prompt (with a `CANCEL` entry) for the `league_teams_coms` row | C |
| `0x7000c1a59c` | constructor: clears `+0x9c`..`+0xb4`, vtable from `+0xbf0` | I |
| `0x7000c1a60c` | vtable slot 0: installs vtable, releases `+0xc8` | I |
| `0x7000c1a668` | destructor: `f_7000c1a60c` then operator delete | I |
| `0x7000c1a68c` | lg_Home vtable slot 6: resets through `f_70007df4cc`, then tail-calls `f_7000c1a6a0` to scroll the ne... | I |
| `0x7000c1a6a0` | scrolls `LeagueNewsTable` and `LeagueNewsTable1` to their last row, logging the Error setting ...... | C |
| `0x7000c1a78c` | vtable slot 7 of the lg_Home class: zeroes `+0xd0`, clears the `+0x98` member, then tails `f_70007df4d0` | I |
| `0x7000c1a79c` | empty function, 7 lines / 8 bytes: unused slot 8 of the lg_Home vtable, no operations | I |
| `0x7000c1a7a4` | registers the LG news/chat handler: bumps the key base by `+0x439` and calls `f_70008eefc0` (first_en... | C |
| `0x7000c1a820` | writes block_platform_acct_ids to a stream via `f_7000c1b710` | C |
| `0x7000c1ab60` | reads block_platform_acct_ids back from a stream | C |
| `0x7000c1ae98` | league news/chat virtual dispatch: walks the `+0xf18` object to `+0x10`, calls through [vtable`+0x20`],... | I |
| `0x7000c1af54` | copies the `+0x20` sub-object from the `+0xbf8` map entry | I |
| `0x7000c1afb0` | returns this`+0x2b0` as the class's `lg_Home` name/member pointer | C |
| `0x7000c1afbc` | slot 10: fills a 3-word descriptor from the `+0xc00` field and the global at `+0x718+0x10` | I |
| `0x7000c1afe0` | copies the `+0x20` sub-object then frees the source | I |
| `0x7000c1b048` | 4-byte destructor thunk, slot 1 of `0x70021be860`: tail-calls free | C |
| `0x7000c1b04c` | string-table slot 2: rejects when `+0x18` < `x3`, else a 584-byte strlen/memmove rewrite ending in a... | I |
| `0x7000c1b294` | string-table slot 3: calls `f_70008dc780`, sets `x9` = `0x18` and copies the string with strlen/memmove | I |
| `0x7000c1b3f4` | getter, slot 4 of the `0x70021be860` string table: returns the payload pointer at `+0x18` | I |
| `0x7000c1b3fc` | type-tag getter, slot 5 of `0x70021be860`: returns the constant 2 | I |
| `0x7000c1b404` | slot 1 of `0x70021be8a0`: stashes this on the stack and calls the release routine `f_7001541118` | I |
| `0x7000c1b428` | virtual thunk: rebases this to `[x0+0x8]` + (`[x0+0x18]`>>1) and tail-dispatches the slot held in `x4` | I |
| `0x7000c1b444` | factory: allocates `0x20` bytes and stores a pointer just past `+0x890` plus the member from `x19+0x8` | I |
| `0x7000c1b488` | equality predicate: returns 1 only when `+0x8` and the `+0x10` pair both match the other object | I |
| `0x7000c1b4c8` | destructor thunk, slot 1 of `0x70021be8d8`: 4-byte body, tail-calls free | C |
| `0x7000c1b4cc` | list slot 2 of `0x70021be8d8`: `+0x18` bound check, reads the `+0x10` node array, tails `f_700089b3c0` | I |
| `0x7000c1b558` | visitor slot 3: aborts unless `x1` and its `+0xc0` are non-null, then tail-dispatches through `x1` | I |
| `0x7000c1b5a8` | getter, slot 4 of `0x70021be8d8`: returns the node pointer stored at `+0x18` | I |
| `0x7000c1b5b0` | type-tag getter, slot 5 of `0x70021be8d8`: returns the constant 1 | I |
| `0x7000c1b5b8` | slot 1 of `0x70021be918`: calls `f_700088feb8` with this, then tail-calls `f_70008b8530` (two-step tear... | I |
| `0x7000c1b5dc` | virtual thunk: rebases this to `[x0+0x10]` + (`[x0+0x20]`>>1) and tail-dispatches slot `x4` | I |
| `0x7000c1b5f8` | destructor thunk, slot 1 of the `0x70021be940` tree table (slot 2 allocates `0x18`-byte nodes): tails... | C |
| `0x7000c1b5fc` | vtable slot 2: allocates `0x18`-byte node, copies via `f_70008a8948` | I |
| `0x7000c1b690` | visitor slot 3 of `0x70021be940`: null-checks `x1` and `x1+0xc0`, then tail-dispatches through `x1` | I |
| `0x7000c1b6e0` | getter, slot 4 of the `0x18`-byte-node tree vtable `0x70021be940`: returns the `+0x18` pointer | I |
| `0x7000c1b6e8` | type-tag getter, slot 5 of `0x70021be940`: returns the constant 6 | I |
| `0x7000c1b6f0` | destructor thunk, slot 1 of `0x70021be980`: 4-byte tail call to free | C |
| `0x7000c1b6f4` | virtual thunk: rebases this to `[x0+0x10]` + (`[x0+0x20]`>>1) and tail-dispatches the slot in `x7` | I |
| `0x7000c1b710` | looks up an entry via `f_7000c1b840` then copies its string | C |
| `0x7000c1b840` | compares keys with memcmp while searching the tree at `+0x8` | C |
| `0x7000c1bc50` | compares two strings by strlen then copies them | C |
| `0x7000c1bda0` | 792-byte league dispatcher: 4 indirect calls plus Leagues / commissioner_platform_id lookups; bai... | C |
| `0x7000c1c0b8` | returns 0 after resolving the `LI_DATA` key at `+0xea5` through `f_70007df6f8` / `f_70007dc2bc` | C |
| `0x7000c1c0f8` | looks up the `league_id` key (`+0x2e`) under `LI_CURRENT_DATA` into a stack temp and returns 0 | C |
| `0x7000c1c1a0` | walks the `league_ids` array: allocates a `0x400` buffer and copies entries with memmove | C |
| `0x7000c1c3e0` | checks the `league_invites` store via `f_70008bb110`, then reads `LI_DATA` / `LI_CURRENT_DATA`; ret... | C |
| `0x7000c1c524` | byte getter with no vtable: returns the flag stored at `+0xb0` | I |
| `0x7000c1c52c` | constructor: clears `+0x98`..`+0xc8`, vtable from `+0xc30` | I |
| `0x7000c1c580` | vtable slot 0: releases `+0xc0` via `f_7000c15a40` | I |
| `0x7000c1c650` | destructor: `f_7000c1c580` then operator delete | I |
| `0x7000c1c680` | lg_Invites slot 6: rebinds the `+0x98` member via `f_70007df4cc` and clears the byte flag at `+0xb0` | C |
| `0x7000c1c70c` | slot 7 forwarder of `0x70021bea38`: single 4-byte tail call to `f_70007df4d0` | I |
| `0x7000c1c710` | empty slot 8, 9 lines / 16 bytes with 2 trap sites: unreachable trap stub | I |
| `0x7000c1c720` | serialises an lg_Invites record with memmove and `f_70000e3894` | C |
| `0x7000c1c950` | returns this`+0xd77` as the `lg_Invites` name pointer (slot 4) | C |
| `0x7000c1c95c` | slot 10: builds a 3-word descriptor from the `+0xc38` field and the global at `+0x718+0x10` | I |
| `0x7000c1c980` | destructor thunk, slot 1 of the `0x70021beaa0` string table: 4-byte tail to free | C |
| `0x7000c1c984` | `0x70021beaa0` string slot 2: `+0x18` bound check then a 584-byte strlen/memmove rewrite | I |
| `0x7000c1cbcc` | `0x70021beaa0` string slot 3: calls `f_70008dc780`, sets `x9` = `0x18` and copies with strlen/memmove | I |
| `0x7000c1cd2c` | getter, slot 4 of `0x70021beaa0`: returns the `+0x18` string pointer | I |
| `0x7000c1cd34` | constant getter, slot 5 of `0x70021beaa0`: returns 2 | I |
| `0x7000c1cd3c` | slot 1 of `0x70021beae0`: saves this on the stack and calls the release routine `f_7001541118` | I |
| `0x7000c1cd60` | virtual thunk: rebases this to `[x0+0x8]` + (`[x0+0x18]`>>1) and tail-dispatches slot `x4` | I |
| `0x7000c1cd7c` | factory: allocates `0x20` bytes, stamps a pointer just past `+0xad0` and copies the member from `x19+0x8` | I |
| `0x7000c1cdc0` | equality predicate: compares `+0x8`, then the `+0x10` pair, and returns 1 only on a full match | I |
| `0x7000c1ce00` | destructor thunk, slot 1 of `0x70021beb18`: 4-byte tail call to free | C |
| `0x7000c1ce04` | list slot 2 of `0x70021beb18`: `+0x18` bound check, reads the `+0x10` array and tails `f_700089b3c0` | I |
| `0x7000c1ce90` | visitor slot 3 of `0x70021beb18`: refuses a null `x1` or a null `+0xc0`, else dispatches through `x1` | I |
| `0x7000c1cee0` | getter, slot 4 of `0x70021beb18`: returns the `+0x18` node pointer | I |
| `0x7000c1cee8` | type-tag getter, slot 5 of `0x70021beb18`: returns the constant 1 | I |
| `0x7000c1cef0` | slot 1 of `0x70021beb58`: calls `f_700088feb8`, then tail-calls `f_70008b8530` to finish the teardown | I |
| `0x7000c1cf14` | virtual thunk: rebases this to `[x0+0x10]` + (`[x0+0x20]`>>1) and tail-dispatches slot `x4` | I |
| `0x7000c1cf30` | slot 1 of `0x70021beb80`: stores this and calls `f_7001541118` (release) | I |
| `0x7000c1cf54` | slot 2: allocates `0x20` bytes and stamps the vtable-area pointer at `+0xb70+0x10` with the member fr... | I |
| `0x7000c1cf98` | virtual thunk: rebases to `+0x8`, masks `x3` and `x4` to one bit each, then dispatches slot `x5` | I |
| `0x7000c1cfbc` | equality predicate for the bool-carrying objects: compares `+0x8` and the `+0x10` pair, returns 0 or 1 | I |
| `0x7000c1cffc` | lineup editor command: reads `CURRENT_PLAYER`, strcmp branches on `LINEUPS` / `BENCH` and touches... | C |
| `0x7000c1d1f8` | reads the `CURRENT_PLAYER` record and forwards its `type_id` (key at `+0xb91`) to `f_7000a64520` | C |
| `0x7000c1d274` | applies a lineup slot: strcmp against `DONTSET`, then writes `lineup_position` /... | C |
| `0x7000c1d3f4` | writes the `name` / `name_active` fields of the selected lineup player, honouring `is_bench` | C |
| `0x7000c1d5c4` | 988-byte lineup refresh: rebuilds `LG_LINEUP_FILTER` for the league and the selected player, then... | C |
| `0x7000c1d9a0` | sets `lineup_position_num` on the current lineup entry after filtering with `LG_LINEUP_FILTER` | C |
| `0x7000c1daf0` | assigns the picked slot: writes `lineup_position_num` and `order_index` for... | C |
| `0x7000c1dd54` | constructor: stores vtable base`+0xc50` window, tail-calls the base constructor | I |
| `0x7000c1dd84` | vtable slot 0 of the lg_Lineups class: 4-byte tail call to `f_70007e10f0` (base setup) | C |
| `0x7000c1dd88` | deleting destructor: runs `f_7000c1dd84` then frees the object | C |
| `0x7000c1ddac` | lg_Lineups slot 6: 4-byte forwarder to `f_70007df4cc` (member rebind) | C |
| `0x7000c1ddb0` | lg_Lineups slot 7: rebuilds `LG_LINEUP_FILTER` by re-reading the `+0x8` / `+0x15c` fields and calling... | C |
| `0x7000c1de10` | fills the defensive position table `DEF_1`..`DEF_6` from the lineup records at `+0xd77` / `+0x91a` | C |
| `0x7000c1e0c8` | returns this`+0xf1c` as the `lg_Lineups` name pointer (slot 4) | C |
| `0x7000c1e0d4` | slot 10: builds a 3-word descriptor from the `+0xc58` field and the global at `+0x718+0x10` | I |
| `0x7000c1e0f8` | destructor thunk, slot 1 of `0x70021becc8`: tails free | C |
| `0x7000c1e0fc` | list slot 2 of `0x70021becc8`: `+0x18` bound check then reads the `+0x10` array and tails `f_700089b3c0` | I |
| `0x7000c1e188` | visitor slot 3 of `0x70021becc8`: requires `x1` and `x1+0xc0`, then tail-dispatches through `x1` | I |
| `0x7000c1e1d8` | getter, slot 4 of `0x70021becc8`: returns the `+0x18` node pointer | I |
| `0x7000c1e1e0` | type-tag getter, slot 5 of `0x70021becc8`: returns the constant 1 | I |
| `0x7000c1e1e8` | slot 1 of `0x70021bed08`: calls `f_700088feb8`, then tail-calls `f_70008b8530` | I |
| `0x7000c1e20c` | virtual thunk: rebases this to `[x0+0x10]` + (`[x0+0x20]`>>1) and tail-dispatches slot `x4` | I |
| `0x7000c1e228` | destructor thunk, slot 1 of `0x70021bed30`: 4-byte tail to free | C |
| `0x7000c1e22c` | `0x70021bed30` string slot 2: `+0x18` bound check then a 584-byte strlen/memmove rewrite, tailing f_7... | I |
| `0x7000c1e474` | `0x70021bed30` string slot 3: calls `f_70008dc780`, sets `x9` = `0x18`, copies with strlen/memmove | I |
| `0x7000c1e5d4` | getter, slot 4 of `0x70021bed30`: returns the `+0x18` pointer | I |
| `0x7000c1e5dc` | constant getter, slot 5 of `0x70021bed30`: returns 2 | I |
| `0x7000c1e5e4` | slot 1 of `0x70021bed70`: saves this and calls `f_7001541118` (release) | I |
| `0x7000c1e608` | virtual thunk: rebases this to `[x0+0x8]` + (`[x0+0x18]`>>1) and tail-dispatches slot `x4` | I |
| `0x7000c1e624` | factory: allocates `0x20` bytes and stamps a pointer just past `+0xd60` with the member from `x19+0x8` | I |
| `0x7000c1e668` | equality predicate with 2 trap sites: compares `+0x8` and the `+0x10` pair, returns 0 or 1 | I |
| `0x7000c1e6b0` | 9-line forwarder: tail-calls `f_7000c1e6c0` (the `CURRENT_FILTER` handler) | C |
| `0x7000c1e6c0` | big UI vtable slot 448: fills the parameter block at this`+0xe0` (keys `+0x54` / `+0x64`) with float co... | C |
| `0x7000c1e8c8` | roster breakdown query for `mlb_team_id`: reads `ROSTER` / `ROSTER_BREAKDOWN`, then calls f_7000c... | C |
| `0x7000c1eb14` | reads `CURRENT_PLAYER` and copies `league_player_id` into the caller's out slot at `x29+0x18` | C |
| `0x7000c1eb8c` | toggles the current player's `is_active` for `item_id`, resolving the league by `league_id` | C |
| `0x7000c1ec9c` | reads `league_id` and reaches the `mode` key at `+0xa8e` through `f_7000a15228`; 100-byte body with o... | C |
| `0x7000c1ed00` | builds a `ROSTER` / `filter` query with snprintf over the `league_player` row's `pos_id` | C |
| `0x7000c1ee90` | returns early unless `f_70008bb110` reports a `CURRENT_ROSTER`, then edits the `CURRENT_PLAYER` row | C |
| `0x7000c1ef80` | builds the `CURRENT_ROSTER` list and drives the two large helpers `f_7000c208d0` / `f_7000c21b20` (45... | C |
| `0x7000c1f254` | loads `CURRENT_PLAYER`'s `player_id` and calls `f_7000abd38c`, returning 2 when the read succeeds | C |
| `0x7000c1f308` | resets flags at `+0xb0`..`+0xb6` then calls `f_70007df6f8` | I |
| `0x7000c1f324` | same `CURRENT_PLAYER` / `type_id` read as `0x7000c1d1f8`: resolves the key at `+0xb91` and stores the... | C |
| `0x7000c1f3a0` | parses the `player` index with atoi and applies it to the `CURRENT_ROSTER` `filter` view (reads t... | C |
| `0x7000c1f524` | name dispatch: two strcmp tests against `x1+0x608` and `x1+0x21d` | C |
| `0x7000c1f5fc` | player-options action: copies the `Deactivate player` / `is_active` pair into the options table a... | C |
| `0x7000c1f738` | builds the release-confirmation text with sprintf("... | C |
| `0x7000c1f87c` | constructor: vtable base`+0xc70`, clears `+0x98` block, stores `+0xb8` | I |
| `0x7000c1f8d0` | destructor: stores vtable, releases the member pointer at `+0x98` | I |
| `0x7000c1f99c` | deleting destructor: runs `f_7000c1f8d0` then frees the object | C |
| `0x7000c1f9c0` | builds a string: strlen, allocates, memmove into the buffer | C |
| `0x7000c1faf0` | lg_ManageRoster slot 7: rebinds the `+0x98` member through `f_70007df4d0` after an equality test | C |
| `0x7000c1fb84` | slot 8: copies the 4-byte id at `x1` into a local and calls `f_7000df0aa0` with the string at `x1+0xc7`... | I |
| `0x7000c1fc00` | roster sort helper: builds `position` / `role` / `name` sort keys for `league_player` rows and fi... | C |
| `0x7000c1fe80` | roster `filter` pass: applies `filter` over `league_player` rows using `position` / `role` /... | C |
| `0x7000c20170` | forwards fields `+0x30` and `+0x158` to `f_7000a64520` | I |
| `0x7000c201d0` | returns this`+0x766` as the `lg_ManageRoster` name pointer (slot 4) | C |
| `0x7000c201dc` | slot 10: builds a 3-word descriptor from the `+0xc80` field and the global at `+0x718+0x10` | I |
| `0x7000c20200` | destructor thunk, slot 1 of `0x70021bef60`: 4-byte tail to free | C |
| `0x7000c20204` | `0x70021bef60` string slot 2: `+0x18` bound check then a 584-byte strlen/memmove rewrite | I |
| `0x7000c2044c` | `0x70021bef60` string slot 3: calls `f_70008dc780`, sets `x9` = `0x18`, copies with strlen/memmove | I |
| `0x7000c205ac` | getter, slot 4 of `0x70021bef60`: returns the `+0x18` string pointer | I |
| `0x7000c205b4` | constant getter, slot 5 of `0x70021bef60`: returns 2 | I |
| `0x7000c205bc` | slot 1 of `0x70021befa0`: stores this and calls `f_7001541118` (release) | I |
| `0x7000c205e0` | virtual thunk: rebases this to `[x0+0x8]` + (`[x0+0x18]`>>1) and tail-dispatches slot `x4` | I |
| `0x7000c205fc` | factory: allocates `0x20` bytes and stamps a pointer just past `+0xf90` with the member from `x19+0x8` | I |
| `0x7000c20640` | equality predicate: compares `+0x8` and the `+0x10` pair of two objects, returns 0 or 1 | I |
| `0x7000c20680` | destructor thunk, slot 1 of `0x70021befd8`: tails free | C |
| `0x7000c20684` | list slot 2 of `0x70021befd8`: `+0x18` bound check, reads the `+0x10` array, tails `f_700089b3c0` | I |
| `0x7000c20710` | visitor slot 3 of `0x70021befd8`: bails on null `x1` or null `+0xc0`, else dispatches through `x1` | I |
| `0x7000c20760` | getter, slot 4 of `0x70021befd8`: returns the `+0x18` node pointer | I |
| `0x7000c20768` | type-tag getter, slot 5 of `0x70021befd8`: returns the constant 1 | I |
| `0x7000c20770` | slot 1 of `0x70021bf018`: calls `f_700088feb8`, then tail-calls `f_70008b8530` | I |
| `0x7000c20794` | virtual thunk: rebases this to `[x0+0x10]` + (`[x0+0x20]`>>1) and tail-dispatches slot `x4` | I |
| `0x7000c207b0` | destructor thunk, slot 1 of `0x70021bf040`: 4-byte tail to free | C |
| `0x7000c207b4` | compares `+0x18` with `x3`, then allocates a `0x18`-byte object | I |
| `0x7000c20848` | visitor slot 3 of `0x70021bf040`: null-checks `x1` and `x1+0xc0` then tail-dispatches through `x1` | I |
| `0x7000c20898` | getter, slot 4 of the `0x18`-byte-node vtable `0x70021bf040`: returns `+0x18` | I |
| `0x7000c208a0` | type-tag getter, slot 5 of `0x70021bf040`: returns the constant 6 | I |
| `0x7000c208a8` | destructor thunk, slot 1 of `0x70021bf080`: tails free | C |
| `0x7000c208ac` | virtual thunk with 2 trap sites: rebases to `[x0+0x10]` + (`[x0+0x20]`>>1) and dispatches slot `x7` | I |
| `0x7000c208d0` | huge generated visitor, 2384 bytes: 45 indirect dispatches plus calls to `f_7000c21220` / `f_7000c21`... | I |
| `0x7000c21220` | merge-sorts 8-byte elements in runs of five | I |
| `0x7000c21570` | invokes a comparator through the vtable pointer at `x4` | I |
| `0x7000c216c0` | merge loop over an element range, equality test on `x0`/`x1` | I |
| `0x7000c21b20` | second huge visitor, 2464 bytes: 46 indirect dispatches and calls to `f_7000c224c0` / `f_7000c22820`... | I |
| `0x7000c224c0` | merge-sort helper on 8-byte elements, calls `f_7000c22820` | I |
| `0x7000c22820` | virtual comparator call on the elements just before `x1` and `x3` | I |
| `0x7000c22970` | large merge routine over 8-byte records, returns zero | I |
| `0x7000c22e10` | 9-line forwarder: tail-calls `f_7000c22e20`, the `HIGHLIGHT_ORIG` handler | C |
| `0x7000c22e20` | big UI vtable slot 449: writes the highlight filter block at this`+0x370` with `ORIG_IDX` /... | C |
| `0x7000c23118` | reads `league_id`, resolves the league record and passes `LD32[x0+0x6c8]` as the `trade_id` argument | C |
| `0x7000c23180` | builds the `trades` / `TRADELIST` view for a `team_id` out of `league_teams` and `ROSTER_TEAMS` | C |
| `0x7000c23454` | fills the trade side: copies `ROSTERLEFT` / `ROSTERRIGHT` into the CUR_ variants using the `SIDE`... | C |
| `0x7000c23750` | writes the trade offer slots `offer_1`..`offer_3` and `wanted_1` for a `trade_id` | C |
| `0x7000c239bc` | same offer writer as `0x7000c23750` but keyed by `mlb_team_id` instead of trade_id | C |
| `0x7000c23c40` | stores the trade record's `+0x118` block under the key at `+0x662` for a `league_id` / `trade_id` pair | C |
| `0x7000c23ca4` | twin of `0x7000c23c40`: identical 100-byte `trade_id` / `league_id` store at `+0x662` from `+0x118` | C |
| `0x7000c23d08` | name dispatch: strcmp(`x1+0x54a`) then clears byte `+0xb4` | C |
| `0x7000c23d54` | reads the `CUR_PLAYER` record's `type_id` (key at `+0xcc0`) and forwards it through `f_7000a64520` | C |
| `0x7000c23dd0` | picks the left or right roster view (`x2` == 1 means `CUR_ROSTERLEFT`) and applies the `player` index | C |
| `0x7000c24004` | name dispatch: strcmp against `x1+0x608` and `x1+0x21d` | C |
| `0x7000c240dc` | edits the left-side trade roster: guards on `CUR_ROSTERLEFT` and writes the `CUR_PLAYERLEFT` row | C |
| `0x7000c24204` | right-side twin of `0x7000c240dc`: guards on `CUR_ROSTERRIGHT` and writes the `CUR_PLAYERRIGHT` row | C |
| `0x7000c24330` | copies the left selection into `SEL_ORIG1`..`SEL_ORIG3` with memmove after checking `CUR_PLAYERLEFT` | C |
| `0x7000c245e0` | copies the right selection into `SEL_DEST1`..`SEL_DEST3` with memmove after checking... | C |
| `0x7000c24890` | resets counters: `+0xb8` set, `+0xe8` copied to `+0xf0` and `+0x100` to `+0x108` | I |
| `0x7000c24960` | trade builder, 1884 bytes: resets [`+0x108`] from [`+0x100`] and seeds `CUR_TRADE` from the... | C |
| `0x7000c250bc` | commits the picks as a `trade` in `TRADELIST`; guarded by `f_70008bb110` and fed by the `SEL_ORIG`... | C |
| `0x7000c25490` | parses a name/value string: strlen, atoi and memmove copy | C |
| `0x7000c25640` | parses the destination index with atoi and writes `SEL_DEST1`..`SEL_DEST3` | C |
| `0x7000c25780` | constructor: vtable base`+0xc60`, ids at `+0xb8`/`+0xbc`, builds members | I |
| `0x7000c258f0` | destructor: vtable base`+0xce8`, releases member from `+0x100` | I |
| `0x7000c25a04` | deleting destructor: runs `f_7000c258f0` then frees the object | C |
| `0x7000c25a28` | serialises the object to text: strlen and memmove into a buffer | C |
| `0x7000c25b50` | restores `+0xf0`/`+0x108` from `+0xe8`/`+0x100` then reads input | I |
| `0x7000c25bf4` | lg_OfferTrade slot 8: 1228-byte callback resolving `username` / `league_team` from `ROSTER_TEAMS`... | C |
| `0x7000c260c0` | clone of `0x7000c1fc00` for the trade screen: same `position` / `role` / `name` sort keys over... | C |
| `0x7000c26340` | appends an offer to the vector then calls lg_OfferTrade | C |
| `0x7000c2644c` | returns this`+0x80` as the `lg_OfferTrade` name pointer (slot 4) | C |
| `0x7000c26458` | slot 10: builds a 3-word descriptor from the `+0xcf8` field and the global at `+0x718+0x10` | I |
| `0x7000c2647c` | destructor thunk, slot 1 of `0x70021bf2f0`: 4-byte tail to free | C |
| `0x7000c26480` | `0x70021bf2f0` string slot 2: `+0x18` bound check then a 584-byte strlen/memmove rewrite | I |
| `0x7000c266c8` | `0x70021bf2f0` string slot 3: calls `f_70008dc780`, sets `x9` = `0x18`, copies with strlen/memmove | I |
| `0x7000c26828` | getter, slot 4 of `0x70021bf2f0`: returns the `+0x18` pointer | I |
| `0x7000c26830` | constant getter, slot 5 of `0x70021bf2f0`: returns 2 | I |
| `0x7000c26838` | slot 1 of `0x70021bf330`: stores this and calls `f_7001541118` (release) | I |
| `0x7000c2685c` | virtual thunk: rebases this to `[x0+0x8]` + (`[x0+0x18]`>>1) and tail-dispatches slot `x4` | I |
| `0x7000c26878` | factory: allocates `0x20` bytes and stamps a pointer just past `+0x320` with the member from `x19+0x8` | I |
| `0x7000c268bc` | equality predicate: compares `+0x8` and the `+0x10` pair, returning 0 or 1 | I |
| `0x7000c268fc` | destructor thunk, slot 1 of `0x70021bf368`: tails free | C |
| `0x7000c26900` | list slot 2 of `0x70021bf368`: `+0x18` bound check then the `+0x10` array walk and tail to `f_700089b3c0` | I |
| `0x7000c2698c` | visitor slot 3 of `0x70021bf368`: requires a non-null `x1` and `+0xc0`, then tail-dispatches through `x1` | I |
| `0x7000c269dc` | getter, slot 4 of `0x70021bf368`: returns the `+0x18` node pointer | I |
| `0x7000c269e4` | type-tag getter, slot 5 of `0x70021bf368`: returns the constant 1 | I |
| `0x7000c269ec` | slot 1 of `0x70021bf3a8`: calls `f_700088feb8`, then tail-calls `f_70008b8530` | I |
| `0x7000c26a10` | virtual thunk: rebases this to `[x0+0x10]` + (`[x0+0x20]`>>1) and tail-dispatches slot `x4` | I |
| `0x7000c26a2c` | pitching-rotation editor: strcmp decides `ROTATION` (`LG_ROTATION_DATA`) versus `BULLPEN` (... | C |
| `0x7000c26bb0` | reads `CURRENT_PLAYER` into a stack temp and calls `f_70007df6bc` once the read succeeds | C |
| `0x7000c26c20` | formats a colour-coded label with snprintf("`^c%d^%s`") from `display_name` and stores it as... | C |
| `0x7000c26dbc` | writes the `LG_PR_DATA` summary out of `LG_ROTATION_DATA` / `LG_BULLPEN_DATA` for a `league_id` | C |
| `0x7000c26f1c` | records the two picked rotation slots (`SEL_1_SLOT` / `SEL_1_TYPE`, `SEL_2_`...) together with th... | C |
| `0x7000c2711c` | constructor: stores vtable base`+0x438` window, tail-calls base constructor | I |
| `0x7000c2714c` | vtable slot 0 of lg_PitchingRotation: 4-byte tail call to `f_70007e10f0` | C |
| `0x7000c27150` | deleting destructor: runs `f_7000c2714c` then frees the object | C |
| `0x7000c27174` | lg_PitchingRotation slot 6: single tail call to `f_70007df4cc` (member rebind) | C |
| `0x7000c27178` | lg_PitchingRotation slot 7: single tail call to `f_70007df4d0` | C |
| `0x7000c2717c` | returns this`+0xf36` as the `lg_PitchingRotation` name pointer (slot 4) | C |
| `0x7000c27188` | slot 10: builds a 3-word descriptor from the `+0xd48` field and the global at `+0x718+0x10` | I |
| `0x7000c271ac` | destructor thunk, slot 1 of `0x70021bf4b0`: 4-byte tail to free | C |
| `0x7000c271b0` | list slot 2 of `0x70021bf4b0`: `+0x18` bound check, `+0x10` array read, tail to `f_700089b3c0` | I |
| `0x7000c2723c` | visitor slot 3 of `0x70021bf4b0`: bails on null `x1` or null `+0xc0`, else tail-dispatches through `x1` | I |
| `0x7000c2728c` | getter, slot 4 of `0x70021bf4b0`: returns the `+0x18` node pointer | I |
| `0x7000c27294` | type-tag getter, slot 5 of `0x70021bf4b0`: returns the constant 1 | I |
| `0x7000c2729c` | slot 1 of `0x70021bf4f0`: calls `f_700088feb8`, then tail-calls `f_70008b8530` | I |
| `0x7000c272c0` | virtual thunk: rebases this to `[x0+0x10]` + (`[x0+0x20]`>>1) and tail-dispatches slot `x4` | I |
| `0x7000c272dc` | destructor thunk, slot 1 of `0x70021bf518`: 4-byte tail to free | C |
| `0x7000c272e0` | `0x70021bf518` string slot 2: `+0x18` bound check then a 584-byte strlen/memmove rewrite | I |
| `0x7000c27528` | `0x70021bf518` string slot 3: calls `f_70008dc780`, sets `x9` = `0x18`, copies with strlen/memmove | I |
| `0x7000c27688` | getter, slot 4 of `0x70021bf518`: returns the `+0x18` pointer | I |
| `0x7000c27690` | constant getter, slot 5 of `0x70021bf518`: returns 2 | I |
| `0x7000c27698` | slot 1 of `0x70021bf558`: stores this and calls `f_7001541118` (release) | I |
| `0x7000c276bc` | virtual thunk: rebases this to `[x0+0x8]` + (`[x0+0x18]`>>1) and tail-dispatches slot `x4` | I |
| `0x7000c276d8` | factory: allocates `0x20` bytes and stamps a pointer just past `+0x548` with the member from `x19+0x8` | I |
| `0x7000c2771c` | equality predicate: compares `+0x8` and the `+0x10` pair of two objects and returns 0 or 1 | I |
| `0x7000c2775c` | league settings writer: maps `setting` / `game_settings` onto `LG_SETTINGS_LIST` /... | C |
| `0x7000c2796c` | resets `LG_SETTINGS_GAME_LIST` by calling `f_70018a38a0` on the `+0x4ab` sub-key; 3 trap sites | C |
| `0x7000c27a10` | adds one named game setting: allocates `0x28` bytes and reports missing options through `f_70008bf2b0` | C |
| `0x7000c27c60` | constructor: vtable `+0xd70`, allocates `0x28` bytes to `+0x98` | I |
| `0x7000c27ca4` | destructor: frees the member at `+0x98` via `f_70015411f0` | I |
| `0x7000c27ce4` | deleting destructor: runs `f_7000c27ca4` then frees the object | C |
| `0x7000c27d08` | lg_Settings slot 6: single 4-byte tail call to `f_70007df4cc` | C |
| `0x7000c27d0c` | lg_Settings vtable slot 7 hook: no operations of its own, tail-calls `f_70007df4d0` | C |
| `0x7000c27d10` | empty stub: lg_Settings vtable slot 8, prologue and return only | I |
| `0x7000c27d18` | reads the `max_teams` and `playoff_teams` settings of a league and logs a failed named-option lookup | C |
| `0x7000c27e74` | returns the `lg_Settings` class name: adds `0x93e` to the string base in `x0` (RTTI name helper) | C |
| `0x7000c27e80` | builds a `0x18`-byte descriptor at `x8` from the `+0xd78` and `+0x718` vtable-relative pointers (slot-10... | I |
| `0x7000c27ea4` | deleting-destructor slot: tail-calls free on `x0` and returns | C |
| `0x7000c27ea8` | full string assign for the object at `x0`: `+0x18` length check, realloc via `f_70008dc780`, memmove th... | I |
| `0x7000c280f0` | short in-place string copy: keeps the `0x18`-byte buffer, strlen plus memmove, returns through the... | I |
| `0x7000c28250` | returns the pointer stored at `+0x18` of `x0` (slot-4 getter) | I |
| `0x7000c28258` | returns the constant 2 (slot-5 type tag of the string family) | I |
| `0x7000c28260` | stores `x0` in the stack slot and calls `f_7001541118`, leaving the same value in `x0`; slot-1 vtable hook | I |
| `0x7000c28284` | virtual adjustor thunk: re-bases `x0` from `+0x8` plus half of `+0x18` and tail-dispatches through the... | I |
| `0x7000c282a0` | allocates a `0x20`-byte clone via `f_7001541064`, sets its vptr from `+0x670` and copies the `+0x8`/`+0x10`... | I |
| `0x7000c282e4` | equality operator: compares the `+0x8` pointers then the 16-byte `+0x10` field, returning 1 when both... | I |
| `0x7000c28324` | delete thunk for the second container family: tail-calls free, nothing else | C |
| `0x7000c28328` | container slot 2: checks the `+0x18` bound and hands the `+0x10` element with size `0x18` to `f_700089b3c0` | I |
| `0x7000c283b4` | guards on `x1`, the `+0x18` bound and the `+0xc0` member of `x1`, then tail-dispatches through the pointe... | I |
| `0x7000c28404` | returns `LD64[x0+0x18]`; element-pointer getter of the container vtable | I |
| `0x7000c2840c` | returns the constant 1, the slot-5 type tag of this container family | I |
| `0x7000c28414` | slot-1 teardown pair: calls `f_700088feb8` on `x0`, then tail-calls `f_70008b8530` | I |
| `0x7000c28438` | virtual thunk over the `+0x10`/`+0x20` subobject: re-bases `x0` and tail-dispatches through `x4` | I |
| `0x7000c28454` | slot-1 hook that hands `x0` to `f_7001541118` and returns; no other work | I |
| `0x7000c28478` | adjustor thunk using the `+0x8` pointer and half of the `+0x18` length; tail dispatch through `x4` | I |
| `0x7000c28494` | allocates a `0x20`-byte copy via `f_7001541064` with vptr from `+0x710`, then copies the `+0x8` and `+0x10`... | I |
| `0x7000c284d8` | compares `+0x8` and then the 16-byte `+0x10` pair of two objects, returning 1 on equality; 2 trap sites | I |
| `0x7000c28520` | player-filter setup: reads `league_id` and `team_id`, then writes the `FILT_POS`,... | C |
| `0x7000c28878` | resolves the selected category index into the `category_filters` list and fills the... | C |
| `0x7000c28990` | formats the `ARENACARD%d` key under `DD_MS_DATA` using the league and team ids | C |
| `0x7000c28a40` | fills the DD lineup screen: writes the `DD_LINEUP_FILTER` and `LINEUPS` blocks from `league_id`,... | C |
| `0x7000c29220` | writes the `slot_from`, `slot_to`, `type1` and `type2` fields of a lineup swap message | C |
| `0x7000c29310` | writes `item_mlb_player_id`, `slot` and `type` for one lineup entry and refreshes the... | C |
| `0x7000c2942c` | two-slot lineup message: writes only `slot_from` and `slot_to`, no player ids; 3 trap sites | C |
| `0x7000c294f0` | nine-line forwarder: tail-calls `f_7000c29500`, the `TOK_LEAGUE_ID` token handler | C |
| `0x7000c29500` | fills the UI packet at `+0x4c0` with the `TOK_LEAGUE_ID` and `TOK_TEAM_ID` values, then tail-calls... | C |
| `0x7000c296e8` | lg_Squad slot 8: loops over the requested count building squad rows and formats ids with `f_700153`... | C |
| `0x7000c29848` | constructor: vtable base`+0x9b8`, then tail-calls the base constructor | I |
| `0x7000c29878` | lg_Squad slot 6 forwarder: a single tail call to `f_7000b170bc` | I |
| `0x7000c2987c` | lg_Squad slot 7 forwarder: tail-calls `f_7000b172f0` with the same arguments | I |
| `0x7000c29880` | deleting destructor: runs `f_7000b17014` then frees the object | C |
| `0x7000c298a4` | returns the `lg_Squad` class name by adding `0x8dd` to the string base | C |
| `0x7000c298b0` | slot-10 typeinfo helper building the two-word descriptor at `x8` from `+0xda0` and `+0x718` | I |
| `0x7000c298d4` | frees `x0` and returns: slot-1 delete thunk of the lg_Squad container vtable | C |
| `0x7000c298d8` | container slot 2: bound check on `+0x18`, then the `+0x10` element with size `0x18` is passed to f_7000... | I |
| `0x7000c29964` | slot 3: null and `+0xc0` member guards on `x1`, then an indirect tail dispatch through `x1` | I |
| `0x7000c299b4` | returns the `+0x18` pointer of `x0` unchanged | I |
| `0x7000c299bc` | returns the constant 1 as this container family build tag | I |
| `0x7000c299c4` | two-call teardown: `f_700088feb8` then a tail call to `f_70008b8530` | I |
| `0x7000c299e8` | adjustor thunk on the `+0x10`/`+0x20` subobject, tail-dispatching through `x4` | I |
| `0x7000c29a04` | operator-delete thunk: tail-calls free with `x0` unchanged | C |
| `0x7000c29a08` | full string assign in the lg_Squad family: `+0x18` length check, realloc via `f_70008dc780` and memmo... | I |
| `0x7000c29c50` | short string copy path: `0x18`-size buffer, strlen and memmove, ending in the slot-4 getter f_7000c... | I |
| `0x7000c29db0` | element-pointer getter: returns `LD64[x0+0x18]` | I |
| `0x7000c29db8` | returns the constant 2 for this string-family vtable slot | I |
| `0x7000c29dc0` | slot-1 hook calling `f_7001541118` with `x0` and returning | I |
| `0x7000c29de4` | virtual thunk re-basing `x0` by `+0x8` plus half of `+0x18` and dispatching through `x4` | I |
| `0x7000c29e00` | allocates a `0x20`-byte copy whose vptr comes from `+0xac8`, then copies the `+0x8` and `+0x10` fields | I |
| `0x7000c29e44` | two-stage equality: `+0x8` pointer compare then the `+0x10` pair; returns 1 or 0; 3 trap sites | I |
| `0x7000c29e90` | nine-line forwarder to `f_7000c29ea0`, the `STAT_DESC` row builder | C |
| `0x7000c29ea0` | sets the `STAT_DESC` text row: writes the string pointer and the `+0x16` flag in the node at `+0xdf0`... | C |
| `0x7000c29f4c` | stores `sort_column` and `sort_asc` into the `LG_STANDINGS_DATA` standings table at `+0x98` | C |
| `0x7000c29ff0` | walks `leaderboard.team[%d].team_id` entries of `LG_STANDINGS_DATA` and copies the `team` ids int... | C |
| `0x7000c2a140` | matches `leaderboard_columns.column[%d].name` against a string with memcmp and reports how many p... | C |
| `0x7000c2a2cc` | binds a 1-byte field at `+0xb2` through `f_70008bbd80` | I |
| `0x7000c2a304` | constructor: vtable base`+0xb80`, clears `+0x98` through `+0xb2` | I |
| `0x7000c2a344` | destructor: frees `+0xa8` when byte `+0x98` is set | I |
| `0x7000c2a3a0` | deleting destructor: runs `f_7000c2a344` then frees the object | C |
| `0x7000c2a3c4` | lg_Standings slot 6 init: after `f_70007df4cc` it sets the `+0x98` flag byte to 8 and zeroes `+0xb2` | C |
| `0x7000c2a420` | lg_Standings slot 7 reset: zeroes `+0x98`/`+0xa0` or clears the byte at `+0xa8`, then tail-calls f_7000... | C |
| `0x7000c2a440` | lg_Standings slot 8: looks the 4-byte key from `x1` up in the table at `+0xdf0` and finalises the row... | C |
| `0x7000c2a4d4` | returns the `lg_Standings` class name by adding `0x898` to the string base | C |
| `0x7000c2a4e0` | slot-10 typeinfo helper: writes the two-word descriptor at `x8` from `+0xe00` and `+0x718` | I |
| `0x7000c2a504` | slot-1 deleting destructor: tail-calls free | C |
| `0x7000c2a508` | full string assign in the lg_Standings family: `+0x18` length check, `f_70008dc780` realloc, memmove;... | I |
| `0x7000c2a750` | in-place copy of the string at `+0x18`, `x9` = `0x18`, ending in the slot-4 getter `f_7000c2a8b0` | I |
| `0x7000c2a8b0` | returns the `+0x18` pointer of `x0` (element getter) | I |
| `0x7000c2a8b8` | returns 2, the slot-5 tag of the lg_Standings string vtable | I |
| `0x7000c2a8c0` | slot-1 vtable hook passing `x0` to `f_7001541118` | I |
| `0x7000c2a8e4` | adjustor thunk: `+0x8` base plus half the `+0x18` length, then dispatch through `x4` | I |
| `0x7000c2a900` | allocates a `0x20`-byte clone with vptr from `+0xc28` and copies the `+0x8`/`+0x10` fields | I |
| `0x7000c2a944` | equality test on the `+0x8` pointer and the `+0x10` pair of two objects | I |
| `0x7000c2a984` | delete thunk tail-calling free for the lg_Standings container | C |
| `0x7000c2a988` | container slot 2: `+0x18` bound test then `f_700089b3c0` with the `+0x10` element and size `0x18` | I |
| `0x7000c2aa14` | slot 3: guards on `x1`, the `+0x18` bound and `LD64[x1+0xc0]`, then indirect dispatch through `x1` | I |
| `0x7000c2aa64` | returns `LD64[x0+0x18]` as the element pointer | I |
| `0x7000c2aa6c` | returns the constant 1 for slot 5 | I |
| `0x7000c2aa74` | calls `f_700088feb8` and tail-calls `f_70008b8530`; slot-1 teardown pair of a 3-slot vtable | I |
| `0x7000c2aa98` | adjustor thunk on the `+0x10`/`+0x20` subobject; 3 trap sites sit in the body | I |
| `0x7000c2aac0` | forwarder to `f_7000c2aad0`, the `VIS_INDEX` bar-row builder | C |
| `0x7000c2aad0` | fills the standings bar widget at `+0xe50` with the `VIS_INDEX`, `NODATA`, `MY_COL`, `BAR_INFO`,... | C |
| `0x7000c2ac30` | player-statistics query: writes `league_id`, `CC_FILTER`, `mlb_team_id`, `position`, `page` and... | C |
| `0x7000c2aeec` | increments index `+0xa8` modulo 13 and clears `+0xb8`/`+0xc8` | I |
| `0x7000c2af3c` | decrements index `+0xa8`, wrapping zero back to twelve | I |
| `0x7000c2af90` | returns whether `+0x9c` equals `+0xa4` minus two | I |
| `0x7000c2afb0` | reads `leaderboard_columns.column[%d].name` from `LG_STATS_DATA` and memcmp-matches it to pick th... | C |
| `0x7000c2b15c` | reads the `leaderboard` node of `LG_STATS_DATA` and passes it to `f_70007e5188` | C |
| `0x7000c2b1dc` | checks for the `LG_STATS_DATA_CURRENT_PLAYER` entry and returns the current player's stats block | C |
| `0x7000c2b244` | fills `leaderboard.player[%d].mlb_team_id` rows of `LG_STATS_DATA` from the current `player`'s entry | C |
| `0x7000c2b3e0` | parses `leaderboard.page` with atoi, checks it against `leaderboard.total_pages` and stores the p... | C |
| `0x7000c2b504` | writes an 8-byte immediate constant into `x3` and reads `leaderboard.player.vcount` into the sort r... | C |
| `0x7000c2b5bc` | constructor: vtable base`+0xe48`, clears `+0x98` through `+0xc8` | I |
| `0x7000c2b600` | destructor: frees the member at `+0xc0` when `+0xb0` set | I |
| `0x7000c2b65c` | deleting destructor: runs `f_7000c2b600` then frees the object | C |
| `0x7000c2b680` | lg_PlayerStatistics slot 6 init: clears `+0xa8`/`+0x98` and the `+0xb0` flag, then stores a pointer at... | C |
| `0x7000c2b6dc` | lg_PlayerStatistics slot 7: rebuilds the `CC_FILTER` list and resets the widget with `f_70007df4d0` | C |
| `0x7000c2b768` | fills the stats `leaderboard` rows, or a `No qualifying players` text when the `leaderboard` come... | C |
| `0x7000c2b97c` | returns the `lg_PlayerStatistics` class name by adding `0xcf2` to the string base | C |
| `0x7000c2b988` | slot-10 typeinfo helper building the descriptor at `x8` from `+0xe68` and `+0x718` | I |
| `0x7000c2b9ac` | slot-1 deleting destructor tail-calling free | C |
| `0x7000c2b9b0` | full string assign for the player-stats strings: `+0x18` length check, realloc via `f_70008dc780`, me... | I |
| `0x7000c2bbf8` | short copy path: `0x18`-byte string buffer, strlen/memmove, then the slot-4 getter `f_7000c2bd58` | I |
| `0x7000c2bd58` | returns the pointer at `+0x18` of `x0` | I |
| `0x7000c2bd60` | returns the constant 2 as slot-5 tag | I |
| `0x7000c2bd68` | slot-1 hook handing `x0` to `f_7001541118` | I |
| `0x7000c2bd8c` | virtual thunk re-basing `x0` by `+0x8` and half of `+0x18`, dispatching through `x4` | I |
| `0x7000c2bda8` | allocates a `0x20`-byte clone with vptr from `+0xe60` and copies the `+0x8`/`+0x10` fields | I |
| `0x7000c2bdec` | compares the `+0x8` pointers and the `+0x10` pairs, returning 1 on equality | I |
| `0x7000c2be2c` | delete thunk: tail-calls free | C |
| `0x7000c2be30` | container slot 2 handing the `+0x10` element and size `0x18` to `f_700089b3c0` after the `+0x18` bound check | I |
| `0x7000c2bebc` | slot 3: null/`+0xc0` guards on `x1` then indirect tail dispatch through `x1` | I |
| `0x7000c2bf0c` | returns `LD64[x0+0x18]` | I |
| `0x7000c2bf14` | returns the constant 1 for slot 5 | I |
| `0x7000c2bf1c` | `f_700088feb8` followed by a tail call to `f_70008b8530` | I |
| `0x7000c2bf40` | adjustor thunk over `+0x10`/`+0x20` that tail-dispatches through `x4` | I |
| `0x7000c2bf5c` | slot-1 delete thunk; the class note puts the real work in slot 2 at `0x7000c2bf60` | C |
| `0x7000c2bf60` | compares `+0x18` then allocates a `0x18`-byte object | I |
| `0x7000c2bff4` | slot 3: guards on `x1` and `+0xc0`, then tail-dispatches through `x1` using `f_700089bee0` | I |
| `0x7000c2c044` | returns the `+0x18` pointer of `x0` | I |
| `0x7000c2c04c` | returns the constant 6 as this family's slot-5 tag | I |
| `0x7000c2c054` | delete thunk tail-calling free, first slot of a 3-entry vtable | C |
| `0x7000c2c058` | adjustor thunk over `+0x10`/`+0x20` dispatching through the pointer in `x7` | I |
| `0x7000c2c074` | writes `league_id` into the `JP_TEAM_DATA` table and reads the team entry back with `f_70007dc2bc` | C |
| `0x7000c2c0f0` | writes the `+0x98` integer as `mlb_team_id` in the league table | C |
| `0x7000c2c154` | rebuilds `JP_TEAM_DATA_CURRENT`: zeroes the `+0xb8` counter and walks the `ROSTER`/`CUR_ROSTER`/cur... | C |
| `0x7000c2c3a4` | follows the `CUR_ROSTER`/`league_player` path from `CUR_PLAYER` and returns the selected league p... | C |
| `0x7000c2c490` | parses the `filter` index with atoi and writes the matching `CUR_ROSTER` `player`'s fields from... | C |
| `0x7000c2c614` | returns the byte flag at `+0xbd` of `x0`; one trap site follows the load | I |
| `0x7000c2c620` | builds the league team list: walks `league_teams` entries of `JP_TEAM_DATA` and uses... | C |
| `0x7000c2cb04` | returns the byte flag at `+0xbc` of `x0`, the companion of the `+0xbd` getter | I |
| `0x7000c2cb0c` | fills the `TEAM JOIN OPTIONS` and `JOIN TEAM` entries with `is_available` and `mlb_team_id` from... | C |
| `0x7000c2cc70` | constructor: vtable base`+0x40`, clears `+0x98` through `+0xb6` | I |
| `0x7000c2ccb0` | destructor: releases the list at `+0xa0` | I |
| `0x7000c2cd7c` | deleting destructor: runs `f_7000c2ccb0` then frees the object | C |
| `0x7000c2cda0` | serialises the object to text: strlen and memmove copy | C |
| `0x7000c2ced0` | lg_TeamSelect slot 7: walks and frees the list at `+0xa0` and zeroes the `+0x98` count | C |
| `0x7000c2cf5c` | empty stub: lg_TeamSelect vtable slot 8 with no operations, prologue and return only | I |
| `0x7000c2cf70` | builds one `league_player` row (`name`, `position`, `role`) for the lg_TeamSelect list at `+0xa0`;... | C |
| `0x7000c2d150` | searches a flat map at `x2` for a matching key | I |
| `0x7000c2d198` | returns the `lg_TeamSelect` class name by adding `0xf1c` to the string base | C |
| `0x7000c2d1a4` | slot-10 typeinfo helper building the descriptor at `x8` from `+0xee8` and `+0x718` | I |
| `0x7000c2d1c8` | slot-1 deleting destructor tail-calling free | C |
| `0x7000c2d1cc` | full string assign for lg_TeamSelect: `+0x18` length check, `f_70008dc780` realloc, memmove; grow pat... | I |
| `0x7000c2d414` | `0x18`-byte string copy path ending in the slot-4 getter `f_7000c2d574` | I |
| `0x7000c2d574` | returns `LD64[x0+0x18]` | I |
| `0x7000c2d57c` | returns the constant 2 as slot-5 tag | I |
| `0x7000c2d584` | slot-1 hook calling `f_7001541118` with `x0` | I |
| `0x7000c2d5a8` | adjustor thunk on `+0x8`/`+0x18`, dispatching through `x4` | I |
| `0x7000c2d5c4` | allocates a `0x20`-byte clone with vptr from `+0xe8` and copies the `+0x8`/`+0x10` fields | I |
| `0x7000c2d608` | equality test on the `+0x8` pointer and the `+0x10` pair | I |
| `0x7000c2d648` | delete thunk tail-calling free | C |
| `0x7000c2d64c` | container slot 2 handing the `+0x10` element with size `0x18` to `f_700089b3c0` after the bound check | I |
| `0x7000c2d6d8` | slot 3: null and `+0xc0` guards then indirect tail dispatch through `x1` | I |
| `0x7000c2d728` | returns the `+0x18` pointer of `x0` | I |
| `0x7000c2d730` | returns the constant 1 for slot 5 | I |
| `0x7000c2d738` | `f_700088feb8` followed by tail call to `f_70008b8530` | I |
| `0x7000c2d75c` | adjustor thunk over `+0x10`/`+0x20` tail-dispatching through `x4` | I |
| `0x7000c2d778` | slot-1 free thunk; the class note points at `0x7000c2d77c` for the `+0x18` compare and `0x18`-byte allo... | C |
| `0x7000c2d77c` | compares `+0x18` then allocates a `0x18`-byte object | I |
| `0x7000c2d810` | slot 3: guards on `x1` and `+0xc0` then dispatches through `x1` using `f_700089bee0` | I |
| `0x7000c2d860` | returns `LD64[x0+0x18]` | I |
| `0x7000c2d868` | returns the constant 6 for slot 5 | I |
| `0x7000c2d870` | delete thunk tail-calling free, slot 1 of a 3-entry vtable | C |
| `0x7000c2d874` | adjustor thunk over `+0x10`/`+0x20` dispatching through `x7` | I |
| `0x7000c2d890` | slot-1 hook passing `x0` to `f_7001541118` | I |
| `0x7000c2d8b4` | allocates a `0x20`-byte clone with vptr from `+0x1f0` and copies the `+0x8`/`+0x10` fields | I |
| `0x7000c2d8f8` | three-argument adjustor thunk: masks `x3` and `x4` to one bit each and dispatches through `x5` | I |
| `0x7000c2d91c` | equality test on the `+0x8` pointer and the `+0x10` pair; one trap site in the body | I |
| `0x7000c2d960` | forwarder to `f_7000c2d970`, the `STAT_DESC` row builder of the team-stats screen | C |
| `0x7000c2d970` | sets the `STAT_DESC` text row from the node at `+0xf10` (string pointer plus the `+0x16` flag) and th... | C |
| `0x7000c2da1c` | stores `sort_column` and `sort_asc` into the `LG_TEAMSTATS_DATA` table at `+0x98` | C |
| `0x7000c2dac0` | walks `leaderboard.team[%d].team_id` entries of `LG_TEAMSTATS_DATA` and copies the ids into the... | C |
| `0x7000c2dc10` | matches `leaderboard_columns.column[%d].name` of `LG_TEAMSTATS_DATA` against a string with memcmp | C |
| `0x7000c2dd9c` | binds a 1-byte field at `+0xb2` through `f_70008bbd80` | I |
| `0x7000c2ddd4` | constructor: vtable base`+0x288`, clears `+0x98` through `+0xb0` | I |
| `0x7000c2de14` | destructor: frees `+0xa8` when byte `+0x98` is set | I |
| `0x7000c2de70` | deleting destructor: runs `f_7000c2de14` then frees the object | C |
| `0x7000c2de94` | lg_TeamStats slot 6 init: after `f_70007df4cc` it sets the `+0x98` flag byte to 8 and zeroes `+0xb2` | C |
| `0x7000c2def0` | lg_TeamStats slot 7 reset: clears `+0x98`/`+0xa0` or the buffer at `+0xa8`, then tail-calls `f_70007df4d0` | C |
| `0x7000c2df10` | lg_TeamStats slot 8: looks the 4-byte key from `x1` up in the `+0xf10` table and finalises with f_700... | C |
| `0x7000c2dfa4` | returns the `lg_TeamStats` class name by adding `0x1dc` to the string base | C |
| `0x7000c2dfb0` | slot-10 typeinfo helper building the descriptor at `x8` from `+0xf20` and `+0x718` | I |
| `0x7000c2dfd4` | slot-1 deleting destructor tail-calling free | C |
| `0x7000c2dfd8` | full string assign in the lg_TeamStats family: `+0x18` length check, `f_70008dc780` realloc, memmove;... | I |
| `0x7000c2e220` | `0x18`-byte string copy path ending in the slot-4 getter `f_7000c2e380` | I |
| `0x7000c2e380` | returns `LD64[x0+0x18]` | I |
| `0x7000c2e388` | returns the constant 2 for slot 5 | I |
| `0x7000c2e390` | slot-1 hook calling `f_7001541118` with `x0` | I |
| `0x7000c2e3b4` | adjustor thunk on `+0x8`/`+0x18` dispatching through `x4` | I |
| `0x7000c2e3d0` | allocates a `0x20`-byte clone with vptr from `+0x330` and copies the `+0x8`/`+0x10` fields | I |
| `0x7000c2e414` | equality test on the `+0x8` pointer and the `+0x10` pair | I |
| `0x7000c2e454` | delete thunk tail-calling free | C |
| `0x7000c2e458` | container slot 2 handling the `+0x10` element with size `0x18` after the `+0x18` bound check | I |
| `0x7000c2e4e4` | slot 3: null and `+0xc0` guards then indirect tail dispatch through `x1` | I |
| `0x7000c2e534` | returns the `+0x18` pointer of `x0` | I |
| `0x7000c2e53c` | returns the constant 1 for slot 5 | I |
| `0x7000c2e544` | `f_700088feb8` then tail call to `f_70008b8530` | I |
| `0x7000c2e568` | adjustor thunk over `+0x10`/`+0x20` with 3 trap sites; dispatches through `x4` | I |
| `0x7000c2e590` | forwarder to `f_7000c2e5a0`, the card-needs widget builder | C |
| `0x7000c2e5a0` | fills the card-needs rows at `+0xf70` with the `TEAM_NEEDS_MAX` / `POSITIONAL_NEEDS_MAX` /... | C |
| `0x7000c2e750` | builds the trade-block card list: formats `CARD%d` keys, reads `RANK`/`rank` and writes the... | C |
| `0x7000c2eb90` | writes `mlb_team_id`, `needs` and `tbFlags` plus the `discard%d` entries of the trade-block table | C |
| `0x7000c2edf8` | reads a 16-bit index via `f_70008bb110` and returns element four times it | I |
| `0x7000c2eeac` | reads a 16-bit selector then indexes the `x19` array by four | I |
| `0x7000c2ef60` | parses an integer position with atoi then calls `f_7000c2fba0` | C |
| `0x7000c2efbc` | reads the `CARD%u` entry and its `tbFlags` and returns 1 when the lookup succeeds | C |
| `0x7000c2f0c0` | second `CARD%u`/`tbFlags` lookup with its own branch targets; also returns 1 on success | C |
| `0x7000c2f1c4` | CARD%u/`tbFlags` lookup that returns 0 instead of 1 on the success path; 2 trap sites | C |
| `0x7000c2f2b0` | reads the `POSITIONS` table and the `tbFlags` mask for the current trade-block card | C |
| `0x7000c2f384` | constructor: vtable `+0xf68`, initialises SP/PR codes at `+0x330` | I |
| `0x7000c2f61c` | destructor: checks flags `+0x2a8`/`+0x290`, frees, resets vtable | I |
| `0x7000c2f87c` | deleting destructor: runs `f_7000c2f61c` then frees the object | C |
| `0x7000c2f8a0` | lg_TradeBlockUpdate slot 6: a single tail call to `f_70007df4cc`, no work of its own | I |
| `0x7000c2f8b0` | lg_TradeBlockUpdate slot 7: formats the `CARD%d`/`RANK` keys and rebuilds the `POSITIONS` rows wh... | C |
| `0x7000c2f950` | lg_TradeBlockUpdate slot 8: reads the 4-byte key from `x1`, formats `CARD%d` and rewrites the... | C |
| `0x7000c2fba0` | stores `x1` in the byte at `+0x342` and walks the `CARD%d`/`POSITIONS` rows counted by the `+0x341` byte | C |
| `0x7000c2fcec` | returns the `lg_TradeBlockUpdate` class name by adding `0xadb` to the string base | C |
| `0x7000c2fcf8` | slot-10 typeinfo helper building the descriptor at `x8` from `+0xf78` and `+0x718` | I |
| `0x7000c2fd1c` | slot-1 deleting destructor tail-calling free | C |
| `0x7000c2fd20` | full string assign for the trade-block family: `+0x18` length check, `f_70008dc780` realloc, memmove;... | I |
| `0x7000c2ff68` | `0x18`-byte string copy path of the trade-block family; strlen/memmove then `f_70000e3894` on the gro... | I |
| `0x7000c300c8` | slot-4 getter returning the 64-bit member at `+0x18` of the object in `x0` | I |
| `0x7000c300d0` | vtable slot-5 constant returning 2 (small type tag); no memory access | I |
| `0x7000c300d8` | spills `x0` to the stack and calls `f_7001541118`, then returns; slot-1 vtable method | I |
| `0x7000c300fc` | virtual-call thunk: rebases through `+0x8`/`+0x18` and dispatches to the loaded method | I |
| `0x7000c30118` | allocates a `0x20`-byte object, installs the vtable at base`+0x560`, copies `[x19+0x8]` to `+0x8` | I |
| `0x7000c3015c` | member-wise equality of the `+0x8` and `+0x10` fields of two objects; returns 0 or 1 | I |
| `0x7000c3019c` | tail-calls free on `x0`; deleting-destructor stub | C |
| `0x7000c301a0` | bounds-checks index `x3` against the length at `+0x18`, then tail-calls `f_700089b3c0` | I |
| `0x7000c3022c` | guards `x1` non-null and its `+0xc0` pointer, then tail-dispatches through `x1`; else empty return | I |
| `0x7000c3027c` | slot-4 getter returning the 64-bit member at `+0x18` | I |
| `0x7000c30284` | slot-5 constant returning 1 (boolean tag) | I |
| `0x7000c3028c` | calls `f_700088feb8` then tail-calls `f_70008b8530`; teardown of the base member | I |
| `0x7000c302b0` | virtual-call thunk over `+0x10`/`+0x20` with one unreachable trap site | I |
| `0x7000c302d0` | tail-call forwarder to the `SELECTED_TEAM_UNTOUCHABLES_CARD_COUNT` accessor | C |
| `0x7000c302e0` | writes the `TEAM_`* display name/value pairs into the `+0xad0` property list and calls `f_7000df0950` | C |
| `0x7000c30484` | league request handler: keys off `league_id` and `teams`, then fills card rows via `f_7000c30794` | C |
| `0x7000c30568` | reads byte `+0x194` then forwards it to `f_7000c30c90` | I |
| `0x7000c305a4` | constructor: vtable base`+0x620`, clears `+0x178` through `+0x194` | I |
| `0x7000c306b4` | destructor: releases the member at `+0x1b0` | I |
| `0x7000c30730` | deleting destructor: runs `f_7000c306b4` then frees the object | C |
| `0x7000c30754` | vtable slot 6 forwarder: tail-calls `f_70007df4cc` (trade-block view base) | I |
| `0x7000c30758` | slot-7 handler: reads `TEAMS` at `+0xf3c`, rebuilds the cards, tails into `f_70007df4d0` | C |
| `0x7000c30794` | formats `CARD%d` labels and appends row entries; shared by three league views | C |
| `0x7000c308c0` | builds trade-block rows per `team`, indexing the vectors through `f_7000c317a8` | C |
| `0x7000c30c90` | rebuilds the trade-block list from `TEAMS` and `needs`, then tails into `f_7000c311c8` | C |
| `0x7000c311c8` | slot-4 getter returning the class-name pointer at `+0xc3c` (`lg_TradeBlockView`) | C |
| `0x7000c311d4` | slot-10 out-param fill: stores `[x9+0xfd0]` and the `+0x718` table entry into `x8` | I |
| `0x7000c311f8` | tail-calls free on `x0`; deleting-destructor stub | C |
| `0x7000c311fc` | basic_string writer: checks the range at `+0x18`, then strlen/memmove into the buffer | C |
| `0x7000c31444` | second basic_string writer: calls `f_70008dc780` then strlen/memmove on the `+0x18` buffer | C |
| `0x7000c315a4` | getter returning the 64-bit member at `+0x18`; one caller | I |
| `0x7000c315ac` | constant 2 return from vtable slot 5 | I |
| `0x7000c315b4` | spills `x0` and calls `f_7001541118`; slot-1 vtable method returning nothing | I |
| `0x7000c315d8` | virtual-call thunk rebasing through `+0x8`/`+0x18` then dispatching through `x4` | I |
| `0x7000c315f4` | allocates `0x20` bytes, installs vtable base`+0x778`, copies `[x19+0x8]` to `+0x8` | I |
| `0x7000c31638` | member-wise equality of the `+0x8` and `+0x10` fields of two objects | I |
| `0x7000c31678` | tail-calls free on `x0`; deleting-destructor stub | C |
| `0x7000c3167c` | bounds-check then tail-call `f_700089b3c0` with the indexed array element | I |
| `0x7000c31708` | guards `x1` and its `+0xc0` pointer, then tail-dispatches through `x1` | I |
| `0x7000c31758` | getter returning the member at `+0x18` (vtable `0x70021c07b0`) | I |
| `0x7000c31760` | constant 1 return from vtable slot 5 | I |
| `0x7000c31768` | calls `f_700088feb8`, then tail-calls `f_70008b8530` to release the member | I |
| `0x7000c3178c` | virtual-call thunk over the `+0x10`/`+0x20` pair; no other work | I |
| `0x7000c317a8` | vector out-of-range failure path: throws for the container at `+0x4c0` | C |
| `0x7000c317c0` | tail-call forwarder to the `BUDDY_LIST_TOTAL_USERS` accessor | C |
| `0x7000c317d0` | writes the buddy/invite UI bindings (`BUDDY_LIST_USERNAME`, `INVITE_TOTAL_USERS`) then calls f_70... | C |
| `0x7000c318e8` | reads the `league_id` member as `LGUM_DATA` and forwards it to `f_7000a15228` | C |
| `0x7000c31964` | league-permission query: `league_id` + `player_id` + `league_permission_type`, answering... | C |
| `0x7000c319f0` | league/player permission lookup that reads the id at `+0x9c`; three trap sites | C |
| `0x7000c31a60` | builds the `invite_account_ids` payload from `league_id`, formatting ids with snprintf | C |
| `0x7000c31cb4` | fills the `REPORT_OPTIONS` complaint list (`report_option_list`) for the given `complaint_type` | C |
| `0x7000c31d34` | league complaint submission: reads `DATA_CURRENT`, builds the `uuid`/`name` payload from... | C |
| `0x7000c31f80` | player search: reads `substring`/`search_text` with `search_type` and `result_limit` and fills th... | C |
| `0x7000c32534` | deserialises two bytes at `+0x98`/`+0x9a` and returns two | I |
| `0x7000c32568` | dialog action handler: atoi of `childName` into `+0xa4`, then reads the `prompt`/`link` fields | C |
| `0x7000c3272c` | allocates a type`-0x26` container and copies a string into it | C |
| `0x7000c32828` | resolves a player from the `platform_id` string with strtoull and calls `f_70009b69f8` | C |
| `0x7000c328e4` | reads optional string `+0x110` (else `+0x108`) and calls `f_70009b6a1c` | I |
| `0x7000c32934` | username-entry dialog: takes the text from the `Enter Username` prompt and validates it via f_700... | C |
| `0x7000c32a50` | builds the `BuddyList` overlay rows through `f_70009b6a1c` and the f_7001526xxx helpers | C |
| `0x7000c32c50` | walks the `+0x160` vector range and frees its entries | I |
| `0x7000c32cd0` | parses a number with strtoul then toggles a permission | C |
| `0x7000c32de8` | user-management action: picks the `Member`/`Invite Users` row and edits `league_teams` through f_... | C |
| `0x7000c33230` | builds the invite dialog: fills `description`/`body`/`childName`/`arena` and strcpy's the text, t... | C |
| `0x7000c335d8` | emits the three invite menu entries (`Invite Friend`, `Invite By Name`, `Cancel`) and returns 3 | C |
| `0x7000c33640` | search-results dialog: formats the no-players-found message and offers `Invite this player?` | C |
| `0x7000c33784` | constructor: vtable base`+0x9e8`, clears `+0x98` through `+0x160` | I |
| `0x7000c33800` | destructor: frees the vector at `+0x160` | I |
| `0x7000c33a7c` | deleting destructor: runs `f_7000c33800` then frees the object | C |
| `0x7000c33aa0` | lg_UserManagement slot 6: clears `+0x98`/`+0xa0` and the `+0x130` flag after `f_70007df4cc` | C |
| `0x7000c33bb0` | lg_UserManagement slot 7: clears `+0x128`/`+0x98`/`+0xa0` and the `+0x130` byte | C |
| `0x7000c33cb8` | lg_UserManagement slot 8 message handler: id 4 through `f_7000df0aa0` then buddy-entry refresh | C |
| `0x7000c33f00` | grows a vector of 12-byte records then calls lg_UserManagement | I |
| `0x7000c34040` | slot-4 getter returning the class-name pointer at `+0x8ef` (`lg_UserManagement`) | C |
| `0x7000c3404c` | slot-10 out-param: stores the `+0x718` table pointer and `[x9+0x28]` into `x8` | I |
| `0x7000c34070` | tail-calls free on `x0`; deleting-destructor stub (vtable `0x70021c0a60`) | C |
| `0x7000c34074` | basic_string range-checked writer: strlen/memmove into the `+0x18` buffer, slot 2 | C |
| `0x7000c342bc` | basic_string slot-3 writer: `f_70008dc780` then strlen/memmove on the `+0x18` buffer | C |
| `0x7000c3441c` | getter returning the `+0x18` member (vtable `0x70021c0a60`) | I |
| `0x7000c34424` | constant 2 return from vtable slot 5 | I |
| `0x7000c3442c` | spills `x0` and calls `f_7001541118`; slot-1 vtable method | I |
| `0x7000c34450` | virtual-call thunk rebasing through `+0x8`/`+0x18` and dispatching through `x4` | I |
| `0x7000c3446c` | allocates `0x20` bytes, installs vtable base`+0xa90+0x10`, copies `[x19+0x8]` | I |
| `0x7000c344b0` | member-wise equality of the `+0x8` and `+0x10` fields, returning 0 or 1 | I |
| `0x7000c344f0` | tail-calls free on `x0`; deleting-destructor stub (vtable `0x70021c0ad8`) | C |
| `0x7000c344f4` | bounds-check at `+0x18` then tail-call `f_700089b3c0` | I |
| `0x7000c34580` | guards `x1` and `[x1+0xc0]`, then tail-dispatches through `x1` | I |
| `0x7000c345d0` | getter returning the member at `+0x18` (vtable `0x70021c0ad8`) | I |
| `0x7000c345d8` | constant 1 return from vtable slot 5 | I |
| `0x7000c345e0` | calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c34604` | virtual-call thunk over `+0x10`/`+0x20` dispatching through `x4` | I |
| `0x7000c34620` | tail-calls free on `x0`; deleting-destructor stub (vtable `0x70021c0b40`) | C |
| `0x7000c34624` | compares `+0x18` then allocates a `0x18`-byte object | I |
| `0x7000c346b8` | guards `x1` and `[x1+0xc0]`, then dispatches through the pointer `x1` into `f_700089bee0` | I |
| `0x7000c34708` | getter returning the `+0x18` member (vtable `0x70021c0b40`) | I |
| `0x7000c34710` | constant 6 return from vtable slot 5 (type tag) | I |
| `0x7000c34718` | tail-calls free on `x0`; deleting-destructor stub (vtable `0x70021c0b80`) | C |
| `0x7000c3471c` | virtual-call thunk over `+0x10`/`+0x20` dispatching through `x7`; two trap sites | I |
| `0x7000c34740` | copies a vector of 32-byte records into a new buffer | I |
| `0x7000c349e4` | vector length-check failure path for the container at `+0x4c0`, tailing into `f_7000c349f8` | C |
| `0x7000c349f8` | shared `vector` length_error throw site at `+0x4c0`; three callers | C |
| `0x7000c34a10` | reallocates a vector of 12-byte elements and moves them | I |
| `0x7000c34c20` | program-group team assignment: matches `AffinityTeamID`/`team_id` against `DATA_PG_CURRENT` and... | C |
| `0x7000c34e34` | program selection: strcmp on the `program` name and sets `active_program` from `programs` | C |
| `0x7000c34f84` | reads `DATA_PG_CURRENT` and looks the active entry up in `programs` | C |
| `0x7000c3505c` | reads the `DATA_PG_CURRENT` id and returns its value through `f_7000a64520` | C |
| `0x7000c350d4` | stores a 16-bit value into the global at `+0x1138` | I |
| `0x7000c35114` | tests the sign of `+0x1138` and dispatches to five helpers | I |
| `0x7000c351d4` | constructor: stores vtable base`+0xc28` window, tail-calls base constructor | I |
| `0x7000c35204` | deleting destructor of ol_ProgramGroups, tail into `f_70007e10f0` | C |
| `0x7000c35208` | deleting destructor: runs `f_7000c35204` then frees the object | C |
| `0x7000c3522c` | ol_ProgramGroups slot 6 forwarder: tail-calls `f_70007df4cc` | C |
| `0x7000c35230` | ol_ProgramGroups slot 7: `f_70007df4d0` then stores a value at `+0x1d8` when `x1` has bit 31 set | C |
| `0x7000c3526c` | slot-4 getter returning the class-name pointer at `+0xf94` (`ol_ProgramGroups`) | C |
| `0x7000c35278` | slot-10 out-param: stores `[x9+0x240]` and the `+0x718` table pointer | I |
| `0x7000c3529c` | tail-calls free on `x0`; deleting-destructor stub (vtable `0x70021c0ca0`) | C |
| `0x7000c352a0` | basic_string range-checked writer: strlen/memmove into the `+0x18` buffer (slot 2) | C |
| `0x7000c354e8` | basic_string slot-3 writer: `f_70008dc780` then strlen/memmove | C |
| `0x7000c35648` | getter returning the `+0x18` member (vtable `0x70021c0ca0`) | I |
| `0x7000c35650` | constant 2 return from vtable slot 5 | I |
| `0x7000c35658` | spills `x0` and calls `f_7001541118`; slot-1 vtable method | I |
| `0x7000c3567c` | virtual-call thunk over `+0x8`/`+0x18` dispatching through `x4` | I |
| `0x7000c35698` | allocates `0x20` bytes, installs vtable base`+0xcd0+0x10`, copies `[x19+0x8]` | I |
| `0x7000c356dc` | member-wise equality of the `+0x8` and `+0x10` fields; returns 0 or 1 | I |
| `0x7000c3571c` | tail-calls free on `x0`; deleting-destructor stub (vtable `0x70021c0d18`) | C |
| `0x7000c35720` | bounds-check at `+0x18` then tail-call `f_700089b3c0` | I |
| `0x7000c357ac` | guards `x1` and `[x1+0xc0]`, then tail-dispatches through `x1` | I |
| `0x7000c357fc` | getter returning the `+0x18` member (vtable `0x70021c0d18`) | I |
| `0x7000c35804` | constant 1 return from vtable slot 5 | I |
| `0x7000c3580c` | calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c35830` | virtual-call thunk over `+0x10`/`+0x20` with one trap site | I |
| `0x7000c35850` | forwarder to the `PROGRAM_LIST_INDEX` accessor | C |
| `0x7000c35860` | writes the program/moment HUD bindings (`PROGRAM_TIMER`, `MISSION_TIMER`, `REWARD_COUNT`) then ca... | C |
| `0x7000c35b40` | program XP/reward update: reads `program_id` and `consume_xp`, walks stages and rewrites... | C |
| `0x7000c36544` | registers two keys at `+0x8f4` and `+0x19d` then reads `+0x110` | I |
| `0x7000c3654c` | mission refresh: reads `DATA_M_CURRENT`/`DATA_M` and rewrites the `refresh_time` field | C |
| `0x7000c3664c` | mission lookup by `mission_id` against `DATA_M_CURRENT`; three trap sites | C |
| `0x7000c366d0` | builds the `SinglesMission` set from `moment_ids` with `GroupId`/`SetsId`/`StartDate` | C |
| `0x7000c36fb0` | mission resolution: walks the `mission_id` through `f_7000a6d050` and `f_7000a67a10` | C |
| `0x7000c37144` | reads the current program `reward` chain `DATA_P_CURRENT_REWARD` to `rewards` to `reward`/`item` | C |
| `0x7000c37238` | enumerates `DATA_PCURRENT_GOALS` goals and formats `CARD_0_%d` labels for their `items` | C |
| `0x7000c373fc` | reads the `mission` `reward` chain `DATA_M_CURRENT` to `DATA_M_CURRENT_REWARD` to `item` | C |
| `0x7000c37520` | moment lookup: reads the `MOMENT_DATA` entry for the current `moment` id | C |
| `0x7000c37674` | returns whether the optional string at `+0xb0` is non-empty | I |
| `0x7000c376a0` | stores `+0x8c0` into `+0x8c8` on the object at `+0xfd0` | I |
| `0x7000c37738` | stage setter: atoi of the argument, then writes `DATA_PCURRENT_STAGE` into `stages` | C |
| `0x7000c37878` | reads the criterion id at `+0x8` and calls `f_7000c38e00` | I |
| `0x7000c378d0` | reads `DATA_PCURRENT_STAGE` `goals` and hands them to `f_7000c38e00` | C |
| `0x7000c37a64` | reads `tickets_earned` and `max_program_tickets` from the `DATA_P` record | C |
| `0x7000c37adc` | reads the `just_completed_program` flag from `DATA_P` and returns it | C |
| `0x7000c37be4` | reads `unlimited_tickets_earned`/`max_bonus_tickets` and the `has_unlimited_reward` flag from... | C |
| `0x7000c37d0c` | reads the `has_unlimited_reward` boolean from `DATA_P` and returns it | C |
| `0x7000c37df4` | reads the `ui_type` value from `DATA_P` and returns it | C |
| `0x7000c37ee8` | compares float `+0x98` against zero when byte `+0x9e` is set | I |
| `0x7000c37f10` | reads `unlimited_tickets_earned` as an integer from `DATA_P` | C |
| `0x7000c37fa4` | duplicate of `0x7000c37d0c`: returns the `has_unlimited_reward` boolean of `DATA_P` | C |
| `0x7000c3808c` | clears the byte at `+0x9c` and returns 0 | I |
| `0x7000c38098` | sets the byte at `+0x9d` to 1 and returns 0 | I |
| `0x7000c380a8` | passes the incoming value to `f_7000a64520` as `num_rewards_redeemed` of `DATA_P` | C |
| `0x7000c38120` | reads the `rewards` array of `DATA_P` and returns the `reward` entries | C |
| `0x7000c381d4` | decrements the counter at `+0xf4` when it is positive | I |
| `0x7000c381ec` | searches the `DATA_P` `rewards` array and returns the matching `reward` or 0 | C |
| `0x7000c38318` | reads the `unlimited_rewards` array of `DATA_P` | C |
| `0x7000c38390` | builds the mission options dialog (`Exchange Items`, `Collect Mission`, `CANCEL`) from the... | C |
| `0x7000c384ac` | checks `can_discard` on `DATA_M_CURRENT` and raises the discard-mission prompt | C |
| `0x7000c385b0` | calls `f_70008c2508` on `+0x108` and clears `+0x98` | I |
| `0x7000c38604` | loads `DATA_P` and zeroes the int at `+0x98` of the object in `x19` | C |
| `0x7000c386a8` | constructor: vtable base`+0x90`, sets `+0x9c` to one | I |
| `0x7000c38720` | destructor: releases `+0x108` via `f_70008b8530`, resets vtable | I |
| `0x7000c38820` | deleting destructor: runs `f_7000c38720` then frees the object | C |
| `0x7000c38844` | ol_Program slot 6: resets `+0x98`/`+0x9c`/`+0x9e` then calls `f_7000a68310` | C |
| `0x7000c388f8` | ol_Program slot 7: on a negative argument refreshes through `f_7000a68360` and `f_70008e0510` | C |
| `0x7000c38960` | ol_Program slot 8: builds the program row text (`^b76^ Earned`, `^c2^EXPIRED`, `REWARD%d`) from... | C |
| `0x7000c38d10` | walks a list and builds display entries for each item | I |
| `0x7000c38e00` | evaluates singles-`moment` criteria: walks `MOMENT_DATA` goals against `SINGLES_MOMENT_CRITERIA`... | C |
| `0x7000c39604` | slot-4 getter returning the class-name pointer at `+0x6df` (`ol_Program`) | C |
| `0x7000c39610` | slot-10 out-param: stores `[x9+0x268]` and the `+0x718` table pointer | I |
| `0x7000c39634` | tail-calls free on `x0`; deleting-destructor stub (vtable `0x70021c1108`) | C |
| `0x7000c39638` | basic_string range-checked writer: strlen/memmove into the `+0x18` buffer (slot 2) | C |
| `0x7000c39880` | basic_string slot-3 writer: `f_70008dc780` then strlen/memmove | C |
| `0x7000c399e0` | getter returning the `+0x18` member (vtable `0x70021c1108`) | I |
| `0x7000c399e8` | constant 2 return from vtable slot 5 | I |
| `0x7000c399f0` | spills `x0` and calls `f_7001541118`; slot-1 vtable method | I |
| `0x7000c39a14` | virtual-call thunk over `+0x8`/`+0x18` dispatching through `x4` | I |
| `0x7000c39a30` | allocates `0x20` bytes, installs vtable base`+0x138+0x10`, copies `[x19+0x8]` | I |
| `0x7000c39a74` | member-wise equality of the `+0x8` and `+0x10` fields; returns 0 or 1 | I |
| `0x7000c39ab4` | tail-calls free on `x0`; deleting-destructor stub (vtable `0x70021c1180`) | C |
| `0x7000c39ab8` | bounds-check at `+0x18` then tail-call `f_700089b3c0` | I |
| `0x7000c39b44` | guards `x1` and `[x1+0xc0]`, then tail-dispatches through `x1` | I |
| `0x7000c39b94` | getter returning the `+0x18` member (vtable `0x70021c1180`) | I |
| `0x7000c39b9c` | constant 1 return from vtable slot 5 | I |
| `0x7000c39ba4` | calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c39bc8` | virtual-call thunk over `+0x10`/`+0x20` dispatching through `x4` | I |
| `0x7000c39be4` | tail-calls free on `x0`; deleting-destructor stub (vtable `0x70021c11e8`) | C |
| `0x7000c39be8` | compares `+0x18` then allocates a `0x18`-byte object | I |
| `0x7000c39c7c` | guards `x1` and `[x1+0xc0]`, then dispatches through `x1` into `f_700089bee0` | I |
| `0x7000c39ccc` | getter returning the `+0x18` member (vtable `0x70021c11e8`) | I |
| `0x7000c39cd4` | constant 6 return from vtable slot 5 (type tag) | I |
| `0x7000c39cdc` | tail-calls free on `x0`; deleting-destructor stub (vtable `0x70021c1228`) | C |
| `0x7000c39ce0` | virtual-call thunk over `+0x10`/`+0x20` dispatching through `x7` | I |
| `0x7000c39cfc` | tail-calls free on `x0`; deleting-destructor stub (vtable `0x70021c1250`) | C |
| `0x7000c39d00` | bounds-checks the index, builds a `0x20`-byte value from `[x1+0xc0]` and tails into `f_700089ae80` | I |
| `0x7000c39d68` | indexes 16-byte elements at the bound index and calls `f_700089b160` with `[x1+0xc0]` | I |
| `0x7000c39db8` | getter returning the `+0x18` member (vtable `0x70021c1250`) | I |
| `0x7000c39dc0` | constant 3 return from vtable slot 5 | I |
| `0x7000c39dc8` | slot-1 forwarder that tail-calls `f_70008b8530` (member release) | I |
| `0x7000c39dcc` | virtual-call thunk over `+0x8`/`+0x18` dispatching through `x1` | I |
| `0x7000c39de8` | equality comparison with the operands swapped: `+0x8` then `+0x10`; two trap sites | I |
| `0x7000c39e30` | forwarder to the `TAB_ACTIVE_COLOR` accessor | C |
| `0x7000c39e40` | writes the lineup/draft tab bindings (`ACTIVE_TAB`, `TAB_ACTIVE_COLOR`, `SLOT_COLORNAME`) then ca... | C |
| `0x7000c3a0e4` | arena-card lookup for `SELL_CARD`: matches `roster_player_id`/`type_id` inside `DD_MS_DATA`... | C |
| `0x7000c3a2fc` | reads the `SELL_CARD` record and returns its 16-bit value from the stack buffer | C |
| `0x7000c3a378` | handles the `LEFT`/`RIGHT`/`DOWN` directions over the `DD_MS_DATA` `arena_cards` list | C |
| `0x7000c3a4e0` | parses a lineup index with atoi then loads `DD_LINEUP_DATA` | C |
| `0x7000c3a590` | compares the two 32-bit fields at `+0xc4` and returns 1 when the first is below the second | I |
| `0x7000c3a5a0` | `VIEW_PLAYER` handler: reads `position` from `DD_LINEUP_DATA` and the `SELL_CARD` flag | C |
| `0x7000c3a6c4` | derives byte `+0xcc` (one or two) from flags `+0xcc`/`+0xcd` | I |
| `0x7000c3a6f4` | sets `+0xcc` to one and clears `+0xcc` on the other object | I |
| `0x7000c3a720` | clears the byte at `+0xcc` and returns 0 | I |
| `0x7000c3a72c` | builds three big-endian shorts with htons then calls `f_7000a49db0` | C |
| `0x7000c3a780` | parses an int with atoi and stores it as byte `+0xb8` | C |
| `0x7000c3a7b4` | sets byte `+0x7e` on the raid object at `+0x70` | I |
| `0x7000c3a7e4` | queries virtual `+0x1c8` and stores the resulting byte at `+0xcd` | I |
| `0x7000c3a854` | clears `+0xcd` then invokes the virtual method at `+0x1c8` | I |
| `0x7000c3a898` | reads `BR_LINEUP` through `f_7000a8e694`, then the 16-bit field at `+0x2a` of the result | C |
| `0x7000c3a990` | builds `ARENACARD%d` keys from `raid_team_id` to find entries in `DD_MS_DATA` `arena_cards` | C |
| `0x7000c3aaf0` | looks `item_mlb_player_id` up from the id at `+0xb0` and obtains `raid_team_id` via `f_7000a15228` | C |
| `0x7000c3ab68` | DD lineup filter: resolves `raid_team_id`, checks `CURRENT_PLAYER`/`LINEUPS` and applies... | C |
| `0x7000c3acd4` | constructor: clears `+0xa0`..`+0xb0`, sets byte `+0xb8` to `0xff` | I |
| `0x7000c3ad38` | deleting destructor of r_Draft, tail into `f_70007e10f0` | C |
| `0x7000c3ad3c` | deleting destructor: runs `f_7000c3ad38` then frees the object | C |
| `0x7000c3ad60` | r_Draft slot 6: resets `+0x98`/`+0xbc`/`+0xcc` then calls `f_700169ead8` | C |
| `0x7000c3ae5c` | r_Draft slot 7: calls the `+0x1c8` callback of the `+0xd0` object and stores the result byte at `+0xb8` | C |
| `0x7000c3aecc` | r_Draft slot 8: builds the `ARENACARD%d` row text with the `^c2^` colour prefix | C |
| `0x7000c3b0a8` | `RefreshFromMessage` handler: calls `f_7000aac4c4` then `f_700089d4e0` with `0xff` | C |
| `0x7000c3b0e4` | validates the `+0xa0`/`+0xb0` slots of the DD lineup and calls `f_7000c3b238` to test the `position` fi... | C |
| `0x7000c3b238` | matches the `DD_MS_FILTER` entry against `filter_pos_name` and reports unknown options via f_7000... | C |
| `0x7000c3b340` | slot-4 getter returning the class-name pointer at `+0x44c` (`r_Draft`) | C |
| `0x7000c3b34c` | slot-10 out-param: stores `[x9+0x310]` and the `+0x718` table pointer | I |
| `0x7000c3b370` | tail-calls free on `x0`; deleting-destructor stub (vtable `0x70021c14d8`) | C |
| `0x7000c3b374` | bounds-check at `+0x18` then tail-call `f_700089b3c0` | I |
| `0x7000c3b400` | guards `x1` and `[x1+0xc0]`, then tail-dispatches through `x1` after `f_700089b6b0` | I |
| `0x7000c3b450` | vtable `0x70021c14d8` slot 4 getter: returns the pointer held at `+0x18` of the object | I |
| `0x7000c3b458` | vtable `0x70021c14d8` slot 5: returns the constant 1 (a type or mode tag) | I |
| `0x7000c3b460` | vtable `0x70021c1518` slot 1: calls `f_700088feb8`, then tail-calls `f_70008b8530` with `x19` restored | I |
| `0x7000c3b484` | adjusting dispatch thunk: adds `+0x10` and half of `+0x20` to recover the real object, then jumps thr... | I |
| `0x7000c3b4a0` | deleting destructor slot: tail-calls free on the object in `x0` | C |
| `0x7000c3b4a4` | string buffer method: bails when the `+0x18` limit is below `x3`, else rebuilds the text with strlen... | C |
| `0x7000c3b6ec` | vtable `0x70021c1540` slot 3 string rebuild: guards the `+0x18` limit against `x3`, then copies via str... | C |
| `0x7000c3b84c` | vtable `0x70021c1540` slot 4 getter: returns the pointer at `+0x18` | I |
| `0x7000c3b854` | vtable `0x70021c1540` slot 5: returns the constant 2 | I |
| `0x7000c3b85c` | vtable `0x70021c1580` slot 1: saves `x0` on the stack and calls `f_7001541118` (teardown helper) | I |
| `0x7000c3b880` | adjusting dispatch thunk: base from `+0x8`, offset from `+0x18`, then indirect jump through the resol... | I |
| `0x7000c3b89c` | allocates a `0x20`-byte object, points it at the table near `0x580` and copies a pointer plus 16 byte... | I |
| `0x7000c3b8e0` | equality comparator: returns 1 when the `+0x8` pointers and the 16 bytes at `+0x10` of both objects m... | I |
| `0x7000c3b920` | vtable `0x70021c15b8` slot 1: saves `x0` and calls `f_7001541118` | I |
| `0x7000c3b944` | virtual dispatch thunk that spills `x1` and its high half, then tail-dispatches through `+0x8`/`+0x18` | I |
| `0x7000c3b988` | allocates a `0x20`-byte node pointing near `0x5b8`, then copies one pointer and 16 bytes | I |
| `0x7000c3b9cc` | pointer/payload equality comparator with one unreachable trap site; returns 1 on a full match | I |
| `0x7000c3ba10` | thin stub that tail-calls the `"SELECTED_AVAILABLE_RAID"` data filler at `f_7000c3ba20` | C |
| `0x7000c3ba20` | fills the raid-home UI slots keyed "`SELECTED_AVAILABLE_RAID`": pointers at `+0xf0+0x4`/`+0x54` and t... | C |
| `0x7000c3bc10` | builds the raid entry tile from "`response`": reads "`entry_fee`", "`is_free`", "`timed`", "... | C |
| `0x7000c3c198` | binds the 1-byte field at `+0x98` via `f_70008bbc30` | I |
| `0x7000c3c1c0` | binds the 1-byte field at `+0x9a` via `f_70008bbc30` | I |
| `0x7000c3c1e8` | looks the "`raid`" record of "`AVAILABLE_RAIDS`" up through `f_70007df6f8` and returns 0 after the... | C |
| `0x7000c3c29c` | same lookup as its available-`raid` twin but on the "`INPROGRESS_RAIDS`" list; returns 0 | C |
| `0x7000c3c350` | CRaidHomeMainView::`JoinSession` logs the coop mode as "`true`"/"`false`" and builds the session ob... | C |
| `0x7000c3c4a8` | parses the "`REWARD_ITEM`" of an "`AVAILABLE_RAIDS`"/"`raid`" entry: "`throw_hand`", "`bat_hand`"... | C |
| `0x7000c3c65c` | strcmp test that tells an "`avail`" raid from an "`inprog`" one and returns a flag | C |
| `0x7000c3c710` | builds the "`AVAILABLE_RAIDS`"/"`raid`" entry through `f_70007df6f8`/`f_70007dbf20`/`f_70009faa50` and... | C |
| `0x7000c3c7e4` | reads the signed id at `+0x38` then calls `f_70009faa50` | I |
| `0x7000c3c828` | loads `RAID_PLAYERS` from the global at `+0xf08` | C |
| `0x7000c3c854` | finds the raid object and copies the string at `+0x575` into its `+0x18` field for the "`team_id`" op... | C |
| `0x7000c3c8a0` | constructor: vtable base`+0x700`, clears `+0x98` and `+0x9c` | I |
| `0x7000c3c8d8` | r_HomeMain view destructor slot: tail-calls `f_70007e10f0` | C |
| `0x7000c3c8dc` | deleting destructor: runs `f_7000c3c8d8` then frees the object | C |
| `0x7000c3c900` | r_HomeMain activation: calls `f_70007df4cc`, then for mode index >= 1 runs `f_7000a68310`, `f_70009fa2`... | C |
| `0x7000c3c940` | r_HomeMain deactivation: calls `f_70007df4d0`, and when the sign bit of `x1` is set stores to `+0x1138` | C |
| `0x7000c3c98c` | child-widget update: looks up the widget id from `x1+0x360` with `f_7000df0aa0` and then calls f_7000... | I |
| `0x7000c3c9fc` | returns the `r_HomeMain` view member pointer at `+0x938` | C |
| `0x7000c3ca08` | builds a 3-field value at `x8`: the `+0x718` pointer (`+0x10`) and the `+0x368` object's first field | I |
| `0x7000c3ca2c` | deleting destructor of vtable `0x70021c1778`: tail-calls free | C |
| `0x7000c3ca30` | container insert/copy slot: guards the `+0x18` limit against `x3`, then tail-calls `f_700089b3c0` after... | I |
| `0x7000c3cabc` | gate that forwards to `x1`'s `+0xc0` vtable method after checking `x1`, the `+0x18` limit and `+0xc0` | I |
| `0x7000c3cb0c` | vtable `0x70021c1778` slot 4 getter: returns the `+0x18` pointer | I |
| `0x7000c3cb14` | vtable `0x70021c1778` slot 5: returns the constant 1 | I |
| `0x7000c3cb1c` | vtable `0x70021c17b8` slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` with `x19` restored | I |
| `0x7000c3cb40` | adjusting dispatch thunk over the `+0x10` base and the `+0x20` offset | I |
| `0x7000c3cb5c` | deleting destructor of vtable `0x70021c17e0`: tail-calls free | C |
| `0x7000c3cb60` | string rebuild slot: refuses sizes above the `+0x18` limit, else copies with strlen and memmove | C |
| `0x7000c3cda8` | the 103-line twin of that rebuild: guards `+0x18`, calls `f_70008dc780` and copies with strlen/memmove | C |
| `0x7000c3cf08` | vtable `0x70021c17e0` slot 4 getter: returns the `+0x18` pointer | I |
| `0x7000c3cf10` | vtable `0x70021c17e0` slot 5: returns the constant 2 | I |
| `0x7000c3cf18` | vtable `0x70021c1820` slot 1: saves `x0` and calls `f_7001541118` | I |
| `0x7000c3cf3c` | adjusting dispatch thunk: `+0x8` base, `+0x18` offset, then indirect jump | I |
| `0x7000c3cf58` | allocates a `0x20`-byte node pointing near `0x820` and copies a pointer plus 16 bytes | I |
| `0x7000c3cf9c` | equality comparator on `+0x8` and the `+0x10` pairs, with one unreachable trap site | I |
| `0x7000c3cfe0` | stub that tail-calls the `"EQUIPPED_INDEX"` data filler `f_7000c3cff0` | C |
| `0x7000c3cff0` | fills the "`CARD`" UI node with the "`EQUIPPED_INDEX`" and "`IS_EQUIPPED`" values, storing throug... | C |
| `0x7000c3d0d0` | builds the arena-card rows for "`RAID_PERKS`"/"`arena_cards`", naming each with snprintf "... | C |
| `0x7000c3d490` | reads the "`arena_card`" element of "`arena_cards`" under "`RAID_PERKS`" and returns it | C |
| `0x7000c3d5c4` | maps the direction text "`down`", "`left`" or "`right`" to a view offset by strcmp | C |
| `0x7000c3d690` | getter for the 16-bit field at `+0x9a` | I |
| `0x7000c3d698` | tests whether the list at view `+0x98` holds an "`arena_card`" of "`RAID_PERKS`"; returns a bool | C |
| `0x7000c3d7a8` | fills the "`arena_card`" row of the "`arena_cards`" list under "`RAID_PERKS`" and returns it | C |
| `0x7000c3d97c` | parses an index with atoi, checks 0..2, indexes `x19` | C |
| `0x7000c3d9e0` | applies an arena-card change: "`add_item_id`"/"`remove_item_id`" on the "`raid_team_id`" card set... | C |
| `0x7000c3db5c` | constructor: vtable base`+0x908`, clears `+0x98` through `+0xa0` | I |
| `0x7000c3dba4` | r_Perks view destructor slot: tail-calls `f_70007e10f0` | C |
| `0x7000c3dba8` | deleting destructor: runs `f_7000c3dba4` then frees the object | C |
| `0x7000c3dbcc` | r_Perks mode switch: calls `f_70007df4cc` and for index >= 1 clears `+0x98`, `+0x9c` and `+0xa0` | C |
| `0x7000c3dc10` | r_Perks slot 7: tail-calls `f_70007df4d0` | C |
| `0x7000c3dc14` | looks up and updates the "`ARENACARD%d`" widget for one card through `f_7000df0aa0`/`f_7000df0fd0` | C |
| `0x7000c3ddb8` | returns the `r_Perks` screen member at `+0x231` | C |
| `0x7000c3ddc4` | packs the `+0x718` pointer (`+0x10`) and the `+0x3c0` object's first field into the out struct | I |
| `0x7000c3dde8` | deleting destructor of vtable `0x70021c1980`: tail-calls free | C |
| `0x7000c3ddec` | container copy slot: guards `+0x18`, runs `f_70008b84b0` and `f_700088fe80` then tail-calls `f_700089b3c0` | I |
| `0x7000c3de78` | forwards to `x1`'s `+0xc0` method when `x1`, the `+0x18` limit and `+0xc0` are non-zero | I |
| `0x7000c3dec8` | vtable `0x70021c1980` slot 4 getter: returns the `+0x18` pointer | I |
| `0x7000c3ded0` | vtable `0x70021c1980` slot 5: returns the constant 1 | I |
| `0x7000c3ded8` | vtable `0x70021c19c0` slot 1: calls `f_700088feb8` and tail-calls `f_70008b8530` | I |
| `0x7000c3defc` | adjusting dispatch thunk over `+0x10` base and `+0x20` offset | I |
| `0x7000c3df18` | deleting destructor of vtable `0x70021c19e8`: tail-calls free | C |
| `0x7000c3df1c` | string buffer slot: compares the `+0x18` limit with `x3`, then rebuilds the text with strlen and memmove | C |
| `0x7000c3e164` | 103-line companion of that rebuild, called by `0x7000c3df1c`: same `+0x18` guard then `f_70008dc780`/st... | C |
| `0x7000c3e2c4` | vtable `0x70021c19e8` slot 4 getter: returns the `+0x18` pointer | I |
| `0x7000c3e2cc` | vtable `0x70021c19e8` slot 5: returns the constant 2 | I |
| `0x7000c3e2d4` | vtable `0x70021c1a28` slot 1: saves `x0` and calls `f_7001541118` | I |
| `0x7000c3e2f8` | adjusting dispatch thunk: `+0x8` base, `+0x18` offset | I |
| `0x7000c3e314` | allocates a `0x20`-byte node pointing near `0xa28` and copies a pointer plus 16 bytes | I |
| `0x7000c3e358` | equality comparator on `+0x8` and `+0x10` with two unreachable trap sites | I |
| `0x7000c3e3a0` | stub that tail-calls the `"PLAYER_REWARDHASH"` data filler `f_7000c3e3b0` | C |
| `0x7000c3e3b0` | fills the draft-reward node: "`DRAFT_TEXT`", the two reward hashes and the "`NODE_HIGHLIGHT`"/"... | C |
| `0x7000c3e4f0` | builds `StartingSituationData` for the current raid | C |
| `0x7000c3e760` | builds the trade-proposal text and refreshes the raid entry | C |
| `0x7000c3eb04` | sets the hidden-until-moment flag from a string argument | C |
| `0x7000c3eb60` | builds one `moment` row ("`name`", "`description`", "`difficulty`") from "`response`", showing "... | C |
| `0x7000c3eed0` | exits the current raid through `f_70009f9f8c` | C |
| `0x7000c3eef8` | returns true when the raid is active and `+0xb4` non-zero | I |
| `0x7000c3ef38` | forwards the raid field `+0x9c` to `f_70008bb1a0` | I |
| `0x7000c3ef7c` | tests `f_70009fd390`(1) and the raid pointer, returns three | I |
| `0x7000c3f050` | reads the global flag byte at `+0x7e90` plus two | I |
| `0x7000c3f0b0` | returns whether the raid state at `+0x98` equals three | I |
| `0x7000c3f148` | tests state `+0x98` against three using a `0x48` code | I |
| `0x7000c3f1b8` | checks the "`NodeList`" at view `+0x53c` and returns the matching entry, or 0 | C |
| `0x7000c3f234` | tests state `+0x98` against three for a `0x48` code | I |
| `0x7000c3f288` | computes the difference of the `+0xa8` pair with count `+0x9c` | I |
| `0x7000c3f2e0` | returns true when the field at `+0x10` equals seven | I |
| `0x7000c3f320` | builds the singles mission set: "`moment_ids`", "`GroupId`"/"`SetsId`"/"`StartDate`" for "... | C |
| `0x7000c3fdf4` | writes the raid "`team_id`" and asks `f_70009fbc60` for the `"quick_sell_value"` | C |
| `0x7000c3fe6c` | formats the "`team_id`" into a text buffer using the "0123456789abcdef" nibble table and stores it | C |
| `0x7000c3ff10` | reads "`needs_draft`" from the "`raid`" record and formats "`raid_team_id`" for the draft check | C |
| `0x7000c3fffc` | records a "`raid_success`" result against "`player_id`"/"`team_id`"/"`raid_id`"/"`node_index`" in... | C |

</details>
<details>
<summary><code>0x7000c40000</code> to <code>0x7000c7ffff</code> · 1,163 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000c400c4` | constructor: vtable base`+0x408`, clears `+0x98` through `+0xb2` | I |
| `0x7000c40114` | destructor: releases the member at `+0xa0` via `f_7000b45428` | I |
| `0x7000c4014c` | deleting destructor: runs `f_7000c40114` then frees the object | C |
| `0x7000c40170` | r_Progress activation: after `f_70007df4cc` refreshes "SinglesChecksum" through `f_7000a68398` and cl... | C |
| `0x7000c401c8` | r_Progress slot 7: tail-calls `f_70007df4d0` | C |
| `0x7000c401cc` | lays out the progress screen: "`NODE%d`" rows, reward labels and the "`Resume Draft`"/"... | C |
| `0x7000c404e4` | returns the `r_Progress` screen member at `+0xaa3` | C |
| `0x7000c404f0` | packs the `+0x718` pointer (`+0x10`) and the `+0x418` object's first field into the out struct | I |
| `0x7000c40514` | deleting destructor of vtable `0x70021c1ca8`: tail-calls free | C |
| `0x7000c40518` | container copy slot: `+0x18` limit check, then the two helpers and tail `f_700089b3c0` | I |
| `0x7000c405a4` | gate that forwards to `x1`'s `+0xc0` method when the `+0x18` limit allows it | I |
| `0x7000c405f4` | vtable `0x70021c1ca8` slot 4 getter: returns the `+0x18` pointer | I |
| `0x7000c405fc` | vtable `0x70021c1ca8` slot 5: returns the constant 1 | I |
| `0x7000c40604` | vtable `0x70021c1ce8` slot 1: calls `f_700088feb8`, then tail-calls `f_70008b8530` | I |
| `0x7000c40628` | adjusting dispatch thunk over `+0x10` base and `+0x20` offset | I |
| `0x7000c40644` | deleting destructor of vtable `0x70021c1d10`: tail-calls free | C |
| `0x7000c40648` | string buffer slot: `+0x18` limit check against `x3`, then a rebuild via strlen and memmove | C |
| `0x7000c40890` | 103-line companion of that rebuild, called by `0x7000c40648`; same guard and memmove copy | C |
| `0x7000c409f0` | vtable `0x70021c1d10` slot 4 getter: returns the `+0x18` pointer | I |
| `0x7000c409f8` | vtable `0x70021c1d10` slot 5: returns the constant 2 | I |
| `0x7000c40a00` | vtable `0x70021c1d50` slot 1: saves `x0` and calls `f_7001541118` | I |
| `0x7000c40a24` | adjusting dispatch thunk: `+0x8` base and `+0x18` offset | I |
| `0x7000c40a40` | allocates a `0x20`-byte node pointing near `0xd50` and copies a pointer plus 16 bytes | I |
| `0x7000c40a84` | equality comparator on `+0x8` and the `+0x10` pairs, with three unreachable trap sites | I |
| `0x7000c40ad0` | stub that tail-calls the `"PLAYER_REWARDHASH"` node filler `f_7000c40ae0` | C |
| `0x7000c40ae0` | fills one node reward row ("`NUM_NODE_REWARDS`" plus the two reward hashes) and resets `+0x28` | C |
| `0x7000c40bd0` | calls the boss-score hook `f_70009fac10` with null arguments | C |
| `0x7000c40c08` | builds the "`REWARD_DATA`" list of "`rewards`" from "`response`" with the `"player_reward"` helper | C |
| `0x7000c40d0c` | returns true when the raid count at `+0x78` is positive | I |
| `0x7000c40d3c` | getter for the byte flag at `+0x98` | I |
| `0x7000c40d44` | exits the current raid through `f_70009f9f8c` | C |
| `0x7000c40d6c` | loads `RAID_PLAYERS` through `f_70009fb1e8` | C |
| `0x7000c40d98` | inverts the result of `f_7001538cb0` on member `+0x18` | I |
| `0x7000c40dcc` | returns true when state `+0x98` equals two | I |
| `0x7000c40e00` | parses a reward id with atoi and loads `REWARD_DATA` | C |
| `0x7000c40e68` | reads the signed id `+0x8` and builds the reward entry | I |
| `0x7000c40ed0` | sets "`TeamId`" on the raid found by "`raid_id`" and frees the temporary with operator delete | C |
| `0x7000c40fbc` | joins "`player_ids`" into a comma list with ",%lu" and writes "`StateId`" for the "`team_id`"/"... | C |
| `0x7000c410dc` | constructor: vtable base`+0xe98`, clears `+0x98` through `+0x9c` | I |
| `0x7000c41118` | r_StartNew view destructor slot: tail-calls `f_70007e10f0` | C |
| `0x7000c4111c` | deleting destructor: runs `f_7000c41118` then frees the object | C |
| `0x7000c41140` | r_StartNew activation: calls `f_70007df4cc` and touches the object at `+0xfd0` when index >= 1 | C |
| `0x7000c4118c` | r_StartNew deactivation: `f_70007df4d0`, then tail `f_7000a68360` when the sign bit of `x1` is set | C |
| `0x7000c411bc` | looks up the "`RAID_REWARD%d`" and "`PLAYER_REWARD%d`" widgets (`x2` = 4 keys) with `f_7000df0aa0` | C |
| `0x7000c412fc` | returns the `r_StartNew` screen member at `+0x6fa` | C |
| `0x7000c41308` | packs the `+0x718` pointer (`+0x10`) and the `+0x470` object's first field into the out struct | I |
| `0x7000c4132c` | deleting destructor of vtable `0x70021c1f10`: tail-calls free | C |
| `0x7000c41330` | container copy slot: `+0x18` limit check then the two helpers and tail `f_700089b3c0` | I |
| `0x7000c413bc` | gate that forwards to `x1`'s `+0xc0` method after the `+0x18` and `+0xc0` checks | I |
| `0x7000c4140c` | vtable `0x70021c1f10` slot 4 getter: returns the `+0x18` pointer | I |
| `0x7000c41414` | vtable `0x70021c1f10` slot 5: returns the constant 1 | I |
| `0x7000c4141c` | vtable `0x70021c1f50` slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c41440` | adjusting dispatch thunk over `+0x10` base and `+0x20` offset | I |
| `0x7000c4145c` | deleting destructor of vtable `0x70021c1f78`: tail-calls free | C |
| `0x7000c41460` | string buffer slot: `+0x18` limit against `x3`, then a strlen/memmove rebuild | C |
| `0x7000c416a8` | 103-line companion of that rebuild, called by `0x7000c41460`; same guard, `f_70008dc780` and memmove | C |
| `0x7000c41808` | vtable `0x70021c1f78` slot 4 getter: returns the `+0x18` pointer | I |
| `0x7000c41810` | vtable `0x70021c1f78` slot 5: returns the constant 2 | I |
| `0x7000c41818` | vtable `0x70021c1fb8` slot 1: saves `x0` and calls `f_7001541118` | I |
| `0x7000c4183c` | adjusting dispatch thunk: `+0x8` base and `+0x18` offset | I |
| `0x7000c41858` | allocates a `0x20`-byte node pointing near `0xfb8` and copies a pointer plus 16 bytes | I |
| `0x7000c4189c` | equality comparator on `+0x8` and `+0x10` with one unreachable trap site | I |
| `0x7000c418e0` | stub that tail-calls the `"EXCLUSIVE_PLR_INX"` filler `f_7000c418f0` | C |
| `0x7000c418f0` | fills the raid schedule panel: "`CURR_DATE`", "`DAYS_UNTIL`", "`PHASE`", "`END_MONTH`"/"`END_DAY`... | C |
| `0x7000c422ec` | team-select handler of the raid flow (844 lines): drives widgets with `f_7000df0e34`/`f_7000df0aa0` a... | I |
| `0x7000c42e60` | 32-bit setter used by the `TeamSelect` handler: writes `x1` to `+0x0` | I |
| `0x7000c42e68` | looks up the table at `+0x6c0` and calls `f_700181a81c` | I |
| `0x7000c42f2c` | parses an int with atoi and stores byte `+0x13c` | C |
| `0x7000c42f78` | getter for the byte flag at `+0x13c` | I |
| `0x7000c42f80` | clears the counter at `+0x138` when it equals one | I |
| `0x7000c42f98` | compares the 16-bit value read with the byte at `+0x13e` | I |
| `0x7000c42fe4` | advances session state from byte `+0x13d` and refreshes it | I |
| `0x7000c430e0` | bounds-checks the player-card cursor (`+0x13d` <= 9, `+0x138` <= 1) and returns the card slot at inde... | C |
| `0x7000c43138` | returns true when `f_7001824b74`(8) is positive | I |
| `0x7000c43158` | name dispatch via strcmp(`x1+0x54a`) then stores two strings | C |
| `0x7000c431c0` | stub that tail-calls the `"POS_IN_ORDER"` filler `f_7000c431d0` | C |
| `0x7000c431d0` | fills the player/order panel: "`PLAYER`", "`TEAM`", "`OPP_PITCHER`", "`SEL_PLR_INX`", "... | C |
| `0x7000c432d0` | constructor: vtable, sets `+0x138` to one and `+0x13e` to nine | I |
| `0x7000c4333c` | `PlayerLock` view destructor slot: tail-calls `f_70007e10f0` | C |
| `0x7000c43340` | deleting destructor: runs `f_7000c4333c` then frees the object | C |
| `0x7000c43364` | `PlayerLock` view setup: zeroes `+0x80`, `+0x90` and `+0x98`, then queries the roster with `f_700181c83c`/f... | C |
| `0x7000c43818` | `PlayerLock` slot 7: tail-calls `f_70007df4d0` | C |
| `0x7000c4381c` | `PlayerLock` row update: for count `x2` > 0 fills the lock rows via `f_700181c83c`/`f_700184aca0`/f_70018... | C |
| `0x7000c43ae4` | returns the `PlayerLock` screen member at `+0x266` | C |
| `0x7000c43af0` | packs the `+0x718` pointer (`+0x10`) and the `+0x4f8` object's first field into the out struct | I |
| `0x7000c43b14` | deleting destructor of vtable `0x70021c2118`: tail-calls free | C |
| `0x7000c43b18` | container copy slot: `+0x18` limit check, the two helpers, then tail `f_700089b3c0` | I |
| `0x7000c43ba4` | gate that forwards to `x1`'s `+0xc0` method when the `+0x18` and `+0xc0` checks pass | I |
| `0x7000c43bf4` | vtable `0x70021c2118` slot 4 getter: returns the `+0x18` pointer | I |
| `0x7000c43bfc` | vtable `0x70021c2118` slot 5: returns the constant 1 | I |
| `0x7000c43c04` | vtable `0x70021c2158` slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c43c28` | adjusting dispatch thunk with three unreachable trap sites; `+0x10` base, `+0x20` offset | I |
| `0x7000c43c50` | stub that tail-calls the `"HAS_MLB_AFFILIATE"` filler `f_7000c43c60` | C |
| `0x7000c43c60` | fills the player "`STAT_TAB`": "`PLAYER`", "`SELECTED_PLAYER`", "`NUM_PLAYERS`" and the "... | C |
| `0x7000c43d90` | free-agent/contract editor dialog (1187 lines): edits "`first_name`", "`last_name`", "... | C |
| `0x7000c44e04` | reads the `+0x98` range and updates the contract counters | I |
| `0x7000c44ec4` | bounds-checks index `+0xb0` against the `+0x98` vector, returns two | I |
| `0x7000c44f2c` | returns the `+0x98` vector element indexed by `+0xb0` | I |
| `0x7000c44f6c` | player-card paging: probes `f_70008bb110`, then clamps the cursor against the card list at `+0x98` | C |
| `0x7000c44fdc` | extracts the 2-bit field at bits 2-3 of `+0xb0` and returns it masked with 2 | I |
| `0x7000c44fec` | formats a string with strcpy and refreshes the `+0xb0` entry | C |
| `0x7000c4523c` | `PlayerSearch` list update: clears the widget tree with `f_7000df0e34`, then rebuilds rows via f_7001... | C |
| `0x7000c4541c` | constructor: vtable base`+0x218`, clears `+0x98` through `+0xa8` | I |
| `0x7000c4545c` | `PlayerSearch` activation: calls `f_70007df4cc`, then tail-calls the filter-table builder `f_7000c45480` | I |
| `0x7000c45480` | builds every `PlayerSearch` filter row ("`POSITION`", "`spos`", "`first_name`", "`last_name`", "... | C |
| `0x7000c48c04` | copies the contract list `+0x98` to `+0xa0` then parses input | I |
| `0x7000c48c58` | destructor: releases the list at `+0x98` | I |
| `0x7000c48cb0` | deleting destructor: runs `f_7000c48c58` then frees the object | C |
| `0x7000c48cd4` | parses the min_ and `_max` contract keys then copies strings | C |
| `0x7000c49178` | registers the "`_min`"/"`_max`" option pairs of `PlayerSearch` and reports "named option '`%s`' could... | C |
| `0x7000c495f0` | matches the "`min_`"/"`max_`" prefixed `PlayerSearch` options with memcmp and files each pair | C |
| `0x7000c49cac` | compares option names with memcmp and reports unknown options | C |
| `0x7000c49dd0` | parses the "`ind_at1`".."`ind_at4`" indices and the "`ind#_min,ind#_max`" spec for `PlayerSearch` | C |
| `0x7000c4a108` | formats a `PlayerSearch` option key with `"%s%d%s"` and appends it to the list | C |
| `0x7000c4a2d0` | registers the four contract filters: length and remaining, min and max | C |
| `0x7000c4a440` | builds the "`league`"/"`level`" filter rows, parsing with atoi and formatting the text with snprintf | C |
| `0x7000c4b2ec` | maps the stat abbreviations ("STA,CLT,`H_PER_BF_L`") to `PlayerSearch` stat filter rows, keyed by "... | C |
| `0x7000c4be4c` | walks a collection calling `f_7001843da0` for each entry | I |
| `0x7000c4bee8` | applies the "`POSITION`" filter: atoi the option and hand it to `f_70018450e8` | C |
| `0x7000c4c020` | applies the "`spos`" position code via atoi and `f_7001844d48` | C |
| `0x7000c4c3e0` | formats a key with snprintf then searches it with strstr | C |
| `0x7000c4c530` | parses an option with atoi and checks its upper bound | C |
| `0x7000c4c5e4` | parses an option with atoi and checks its lower bound | C |
| `0x7000c4c698` | resolves a named option to an integer value | C |
| `0x7000c4c710` | applies the "`level`" filter: atoi then `f_700185bc80`/`f_700185bf90`/`f_700185bf80` | C |
| `0x7000c4c800` | applies the "`free_agent`" flag: atoi the option and store it through `f_70018450e8` | C |
| `0x7000c4c8b0` | loops the four "`ind_at1`".."`ind_at4`" indicator filters, formatting their names with "`ind%d_`" | C |
| `0x7000c4ce50` | builds the player-search indicator rows including "`pitch_type`", naming them with "`ind%d_`" (88... | C |
| `0x7000c4da9c` | returns the `PlayerSearch` screen member at `+0xb8e` | C |
| `0x7000c4daa8` | packs the `+0x718` pointer (`+0x10`) and the `+0x548` object's first field into the out struct | I |
| `0x7000c4dacc` | deleting destructor of vtable `0x70021c2490`: tail-calls free | C |
| `0x7000c4dad0` | container copy slot: `+0x18` limit check then the two helpers and tail `f_700089b3c0` | I |
| `0x7000c4db5c` | gate that tail-dispatches into another object after the `+0x18`/`+0xc0` checks; calls `f_700089bee0` first | I |
| `0x7000c4dbac` | vtable `0x70021c2490` slot 4 getter: returns the `+0x18` pointer | I |
| `0x7000c4dbb4` | vtable `0x70021c2490` slot 5: returns the constant 1 | I |
| `0x7000c4dbbc` | vtable `0x70021c24d0` slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c4dbe0` | adjusting dispatch thunk over `+0x10` base and `+0x20` offset | I |
| `0x7000c4dbfc` | deleting destructor slot of the small object class whose sibling compares `+0x18` and allocates 0x1... | C |
| `0x7000c4dc00` | compares `+0x18` then allocates a `0x18`-byte object | I |
| `0x7000c4dc94` | gate that tail-dispatches into another object after the `+0x18`/`+0xc0` checks; calls `f_700089bee0` first | I |
| `0x7000c4dce4` | vtable `0x70021c24f8` slot 4 getter: returns the `+0x18` pointer | I |
| `0x7000c4dcec` | vtable `0x70021c24f8` slot 5: returns the constant 6 (a type tag) | I |
| `0x7000c4dcf4` | deleting destructor of vtable `0x70021c2538`: tail-calls free | C |
| `0x7000c4dcf8` | dispatch thunk that resolves the target into `x7` (not `x4`) and jumps through it | I |
| `0x7000c4dd14` | vtable `0x70021c2560` slot 1: saves `x0` and calls `f_7001541118` | I |
| `0x7000c4dd38` | adjusting dispatch thunk: `+0x8` base and `+0x18` offset | I |
| `0x7000c4dd54` | allocates a `0x20`-byte node pointing near `0x560` and copies a pointer plus 16 bytes | I |
| `0x7000c4dd98` | equality comparator on `+0x8` and the `+0x10` pairs, two unreachable trap sites | I |
| `0x7000c4dde0` | table-driven dispatch over 45 indirect calls: picks the per-entry routine `f_7000c4e730`, `f_7000c4e`... | I |
| `0x7000c4e730` | merge-sort step over 8-byte elements, calls `f_7000c4ea80` | I |
| `0x7000c4ea80` | virtual comparator call on two 8-byte elements | I |
| `0x7000c4ebd0` | merge loop over an element range, 255 more operations | I |
| `0x7000c4f024` | switches on (byte `+0x9c`)-1 and stores the code at `+0x98` | I |
| `0x7000c4f0a4` | sets byte `+0x9c` when the name matches case-insensitively | C |
| `0x7000c4f110` | sets the 16-bit field `+0x98` on a case-insensitive name match | C |
| `0x7000c4f188` | sets byte `+0x9b` on a case-insensitive name match | C |
| `0x7000c4f214` | sets byte `+0x9b` on a second case-insensitive name match | C |
| `0x7000c4f2b8` | matches a name case-insensitively then loads its resource | C |
| `0x7000c4f4f0` | tail thunk into `f_7000c4f500`, the writer of the `"DATABASE_INDEX"` parameter table | C |
| `0x7000c4f500` | fills a `0xc0`-byte UI parameter table at `+0x158` with the "`DATABASE_INDEX`"/"`PLAYER`"/"... | C |
| `0x7000c4f600` | `PlayerStatsEditor` widget virtual (slot 8): runs the `f_7000df0e34` setup, then `f_7000c4f75c` to rebu... | C |
| `0x7000c4f75c` | bounded strncpy of the text at `x1+0x30d` (length-1) and rebuild of the "`EMPTY`" label via f_70004... | C |
| `0x7000c4f910` | looks up the 16-bit id `+0x98` in the table at `+0x760` | I |
| `0x7000c4faf0` | constructor: vtable base`+0x618`, clears `+0x98` and `+0x9c` | I |
| `0x7000c4fb28` | `PlayerStatsEditor` slot 6: calls `f_70007df4cc`, compares a float against 1, then calls `f_7001824b74`... | I |
| `0x7000c4fb90` | vtable `0x70021c2628` slot 7 thunk: tail-calls `f_70007df4d0` | I |
| `0x7000c4fb94` | destructor: calls `f_70007e10f0` then frees the object | C |
| `0x7000c4fbb8` | returns the class-name pointer `x0+0xe55` ("`PlayerStatsEditor`") | C |
| `0x7000c4fbc4` | slot 10 descriptor getter: reads the `+0x5a8` table and stores a string pointer plus a value at `+0x10` | I |
| `0x7000c4fbe8` | vtable `0x70021c2690` slot 1: tail-calls free (object deallocator) | I |
| `0x7000c4fbec` | vtable `0x70021c2690` slot 2: bounds check on `+0x18` against `x3`, then tail-calls `f_700089b3c0` | I |
| `0x7000c4fc78` | vtable `0x70021c2690` slot 3: null and `+0xc0` checks, then indirect tail dispatch into the element a... | I |
| `0x7000c4fcc8` | vtable `0x70021c2690` slot 4 getter: returns the 64-bit count/pointer at `x0+0x18` | I |
| `0x7000c4fcd0` | vtable `0x70021c2690` slot 5: constant getter returning 1 | I |
| `0x7000c4fcd8` | vtable `0x70021c26d0` slot 1: calls `f_700088feb8` with `x19` saved, then tail-calls `f_70008b8530` | I |
| `0x7000c4fcfc` | vtable `0x70021c26d0` slot 2 virtual thunk: dispatches into the sub-object at `x0+0x10` with one extr... | I |
| `0x7000c4fd18` | vtable `0x70021c2740` slot 1: tail-calls free | I |
| `0x7000c4fd1c` | vtable `0x70021c2740` slot 2: bounds check on `+0x18` against `x3` then tail-calls `f_700089b3c0` | I |
| `0x7000c4fda8` | vtable `0x70021c2740` slot 3: validates `x1` and its `+0xc0` pointer, then dispatches through `x1` | I |
| `0x7000c4fdf8` | vtable `0x70021c2740` slot 4 getter: returns `x0+0x18` | I |
| `0x7000c4fe00` | vtable `0x70021c2740` slot 5: constant getter returning 1 | I |
| `0x7000c4fe08` | vtable `0x70021c2780` slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c4fe2c` | vtable `0x70021c2780` slot 2 virtual thunk over the pair at `x0+0x10` and `x0+0x20` | I |
| `0x7000c4fe48` | returns the negation of `f_7001a35a38` on global `+0x188` | I |
| `0x7000c4fe80` | consumes the one-shot flag at `+0x4a4` and notifies | I |
| `0x7000c4fef0` | returns two unless bit five of byte `+0xd` is set | I |
| `0x7000c4ff50` | tail thunk into `f_7000c4ff60`, the `"CONFIRM_BAR_CURRENT"` table writer | C |
| `0x7000c4ff60` | fills a `0xa0`-byte parameter table at `+0x228` with the reveal and confirm-bar keys and three 16-bit... | C |
| `0x7000c50048` | Presentation widget virtual (slot 8): sets up via `f_7000df0e34`, then loops over up to `x21`-1 rows... | C |
| `0x7000c50270` | Presentation slot 6: clears the pointer at `+0x18`, sets a byte from the `+0x748` table, calls f_7000... | C |
| `0x7000c50318` | Presentation slot 7: polls `f_7001824b74`(`0x13`) and returns early unless the byte result is 4, othe... | I |
| `0x7000c504a8` | destructor: calls `f_70007e10f0` then frees the object | C |
| `0x7000c504cc` | returns the class-name pointer `x0+0xb11` ("`Presentation`") | C |
| `0x7000c504d8` | slot 10 descriptor getter reading the `+0x608` table into a string pointer plus `+0x10` value | I |
| `0x7000c504fc` | vtable `0x70021c2858` slot 1: tail-calls free | I |
| `0x7000c50500` | vtable `0x70021c2858` slot 2: bounds check on `+0x18` against `x3` then tail-calls `f_700089b3c0` | I |
| `0x7000c5058c` | vtable `0x70021c2858` slot 3: null and `+0xc0` checks, then indirect tail dispatch through `x1` | I |
| `0x7000c505dc` | vtable `0x70021c2858` slot 4 getter: returns the field at `x0+0x18` | I |
| `0x7000c505e4` | vtable `0x70021c2858` slot 5: constant getter returning 1 | I |
| `0x7000c505ec` | vtable `0x70021c2898` slot 1: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000c50610` | vtable `0x70021c2898` slot 2 virtual thunk adjusting to the sub-object at `x0+0x10` | I |
| `0x7000c5062c` | adds a parsed int to the 16-bit counter at `+0x98` | C |
| `0x7000c50690` | tail thunk into `f_7000c506a0`, the "PLAYER" parameter-table writer | C |
| `0x7000c506a0` | writes the "`PLAYER`" entry into the table at `x0+0x278` (16-bit `+0x10`, 64-bit `+0x18`) and tails f_7... | C |
| `0x7000c50724` | `RecentGames` widget virtual (slot 8): `f_7000df0e34` setup then per-row work while `x21` is non-zero | C |
| `0x7000c507e4` | constructor: vtable base`+0x8c8`, clears the 16-bit field `+0x98` | I |
| `0x7000c50818` | `RecentGames` slot 6: writes `0xd06` into the 16-bit field at `+0x98` when `f_7001824b74`(`0x13`) returns 4... | I |
| `0x7000c50854` | `RecentGames` slot 7 thunk: tail-calls `f_70007df4d0` | I |
| `0x7000c50858` | destructor: calls `f_70007e10f0` then frees the object | C |
| `0x7000c5087c` | returns the class-name pointer `x0+0xd21` ("`RecentGames`") | C |
| `0x7000c50888` | slot 10 descriptor getter over the `+0x640` table | I |
| `0x7000c508ac` | vtable `0x70021c2940` slot 1: free thunk | I |
| `0x7000c508b0` | vtable `0x70021c2940` slot 2: `+0x18` bounds check against `x3` then tail `f_700089b3c0` | I |
| `0x7000c5093c` | vtable `0x70021c2940` slot 3: guards on `x1` and `x1+0xc0`, then indirect tail dispatch | I |
| `0x7000c5098c` | vtable `0x70021c2940` slot 4 getter: returns `x0+0x18` | I |
| `0x7000c50994` | vtable `0x70021c2940` slot 5: constant getter returning 1 | I |
| `0x7000c5099c` | vtable `0x70021c2980` slot 1: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000c509c0` | vtable `0x70021c2980` slot 2 virtual thunk (one unreachable trap site in the body) | I |
| `0x7000c509e0` | tail thunk into `f_7000c509f0`, the `"SCOUT_POS_STR"` table writer | C |
| `0x7000c509f0` | fills the scout-report labels (`LAST_NAME`, `FIRST_NAME`, `REGION_STR`, `DISC_POS_STR`,... | C |
| `0x7000c50aec` | wrapper: calls `f_7000c50b10` and returns its result | I |
| `0x7000c50b10` | builds the team-select menu then tail-calls `f_7000c9e938` | I |
| `0x7000c50d4c` | formatting shim: maps `x0`&`0xfc` to the string at `+0xc29` and tail-calls `f_7000c9e9b0` | I |
| `0x7000c50d64` | formatting shim: for codes above 4 returns the string at `+0xc29`, otherwise forwards `x1`&1 to f_700... | I |
| `0x7000c50d80` | increments byte `+0x127a` then calls `f_7000c53bb0` | I |
| `0x7000c50da8` | sends command `0x4e` to the object at `+0xc80` | I |
| `0x7000c50dd0` | scans the `0x32` slots at `+0x468` comparing ids | I |
| `0x7000c50e6c` | loads `PlayerCard` data for the selected card at `+0x448` | C |
| `0x7000c50f24` | creates the object at `+0x350` via `f_70018263f8` | I |
| `0x7000c50f88` | `ScheduleGoToTradeHub` action: tests `f_7000aa617c`(`0x1a`) and pushes the trade-hub screen | C |
| `0x7000c51050` | indexes the `0x160`-byte slot array at `+0x468` by `+0x127a` | I |
| `0x7000c51098` | `ScheduleGoToCounterTrade` action: indexes the `0x160`-stride array by `LD8[x0+0x127a]` and schedules t... | C |
| `0x7000c51140` | copies a name with strcpy into the slot at `+0x1279` | C |
| `0x7000c5127c` | parses an index with atoi and selects a card | C |
| `0x7000c5134c` | parses an int with atoi and rewrites the slot at `+0x1279` | C |
| `0x7000c513d0` | tail thunk into `f_7000c513e0`, the `"IS_PAST_TRADE_DEADLINE"` table writer | C |
| `0x7000c513e0` | builds the `0x400`-byte trade-deadline table at `+0x7d0` with the budget keys, counter-trade org and... | C |
| `0x7000c517d4` | `BlockbusterTrade` widget slot 8: lays out the salary rows, formatting negative amounts with `"-$%.2fM"` | C |
| `0x7000c52004` | matches record type six and updates the card state | I |
| `0x7000c520f0` | formats a label with snprintf from the card fields | C |
| `0x7000c52304` | initialises the trade screen data at `+0x1124` | I |
| `0x7000c52550` | rebuilds the trade rows from the slot array at `+0x468` | I |
| `0x7000c52af8` | iterates the slot array at `+0x468` looking up entries | I |
| `0x7000c52db0` | initialises the trade screen at `+0x1124` then base constructor | I |
| `0x7000c53014` | `BlockbusterTrade` vtable slot 0 thunk: tail-calls the widget constructor `f_70007e10f0` | I |
| `0x7000c53018` | deleting destructor: runs `f_7000c53014` then frees the object | C |
| `0x7000c5303c` | creates the trade screen via `f_7000c52db0` | I |
| `0x7000c530a0` | `BlockbusterTrade` screen routine: strcasecmp-matches "`Miscellaneous\BlockbusterTrade`" and regist... | C |
| `0x7000c53994` | clears a flag byte in the `+0x6a0` table, tail-calls `f_7000c53bb0` | I |
| `0x7000c539ec` | sibling "`Miscellaneous\BlockbusterTrade`" screen routine: strcasecmp name match then builds the... | C |
| `0x7000c53b78` | `BlockbusterTrade` slot 6: zeroes the byte at `+0x127a` and tail-calls `f_7000c53bb0` | I |
| `0x7000c53bb0` | sorts and rebuilds the record array at `+0x127a` with qsort | I |
| `0x7000c54448` | `BlockbusterTrade` slot 7: clears the `+0x18` pointer and resolves the object at `+0x6a0` when `f_700088`... | I |
| `0x7000c544a0` | validates a table at `+0x58` then rebuilds it with memset/qsort | I |
| `0x7000c54cb8` | returns the class-name pointer `x0+0xf81` ("`BlockbusterTrade`") | C |
| `0x7000c54cc4` | slot 10 descriptor getter over the `+0x6b8` table | I |
| `0x7000c54ce8` | vtable `0x70021c2b18` slot 1: free thunk | I |
| `0x7000c54cec` | vtable `0x70021c2b18` slot 2: `+0x18` bounds check against `x3`, tail `f_700089b3c0` | I |
| `0x7000c54d78` | vtable `0x70021c2b18` slot 3: validates `x1` and `x1+0xc0` then dispatches through `x1` | I |
| `0x7000c54dc8` | vtable `0x70021c2b18` slot 4 getter: returns `x0+0x18` | I |
| `0x7000c54dd0` | vtable `0x70021c2b18` slot 5: constant getter returning 1 | I |
| `0x7000c54dd8` | vtable `0x70021c2b58` slot 1: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000c54dfc` | vtable `0x70021c2b58` slot 2 virtual thunk through `x0+0x10` and `x0+0x20` | I |
| `0x7000c54e18` | formats the "`%d/%d`" page counter and a "%s. %s" caption with a `"%1.2f"` value into a memset buff... | C |
| `0x7000c5512c` | toggles counter `+0x28c` and refreshes the `%d`/`%d` label | C |
| `0x7000c55160` | checks the `f_7001812610` result, updates the `%d`/`%d` counter | C |
| `0x7000c55228` | compares the query result with 3, relabels the counter | C |
| `0x7000c552e4` | builds the `PlayerCard` call from `+0x288`/`+0x28c`, sets `+0x290` | C |
| `0x7000c55348` | sets the 32-bit selector at `x0+0x290` to 0 and returns 0 | I |
| `0x7000c55354` | sets the selector at `x0+0x290` to 1 and returns 0 | I |
| `0x7000c55364` | sets the selector at `x0+0x290` to 2 and returns 0 | I |
| `0x7000c55374` | queries `f_70006e0374` with index 0, returns a flag | I |
| `0x7000c553c4` | queries `f_70006e0374` with index 1, returns 0 | I |
| `0x7000c5541c` | queries `f_70006e0374` with index 2 then builds entries | I |
| `0x7000c55480` | tail thunk into `f_7000c55490`, the `"CURR_LEAGUE_STR"` table writer | C |
| `0x7000c55490` | builds the `0x3a0`-byte awards table at `+0xba0` from the league, month, award and pitcher keys | C |
| `0x7000c55824` | `PlayerOfTheMonth` widget slot 8: initialises and fills the month/award rows, substituting "EMPTY"... | C |
| `0x7000c55d68` | looks up `f_70006e0374`(arg), returns the entry at `+0xc29` | I |
| `0x7000c55ddc` | looks up `f_70006e0374`(arg), returns 0 when missing | I |
| `0x7000c55e2c` | returns 1 when the `f_70006e0374` lookup hits | I |
| `0x7000c55e84` | looks the entry up then returns data at `+0xc29` | I |
| `0x7000c55eec` | selects one of two records, `+0x25a` or `+0xc29` | I |
| `0x7000c55f4c` | queries `f_70006e0374` index 0, returns a non-zero flag | I |
| `0x7000c55f9c` | queries `f_70006e0374` index 1, returns 0 | I |
| `0x7000c55ff4` | queries `f_70006e0374` index 2, returns 0 | I |
| `0x7000c5604c` | constructor: base init, zeroes `0x1d2` bytes at `+0x98` | I |
| `0x7000c560a8` | destructor: installs vtable, conditionally releases, tail-calls base dtor | I |
| `0x7000c560ec` | deleting destructor: runs `f_7000c560a8` then frees this | I |
| `0x7000c56110` | `PlayerOfTheMonth` slot 6: resets `+0x28c` and rebuilds the `"%d/%d"` page text at `+0x98` from `f_7001812`... | C |
| `0x7000c56168` | `PlayerOfTheMonth` slot 7 thunk: tail-calls `f_70007df4d0` | I |
| `0x7000c5616c` | returns the class-name pointer `x0+0xb2d` ("`PlayerOfTheMonth`") | C |
| `0x7000c56178` | slot 10 descriptor getter over the `+0x6f0` table | I |
| `0x7000c5619c` | vtable `0x70021c2cd8` slot 1: free thunk | I |
| `0x7000c561a0` | vtable `0x70021c2cd8` slot 2: `+0x18` bounds check against `x3` then tail `f_700089b3c0` | I |
| `0x7000c5622c` | vtable `0x70021c2cd8` slot 3: guards `x1` and `x1+0xc0` then indirect dispatch | I |
| `0x7000c5627c` | vtable `0x70021c2cd8` slot 4 getter: returns `x0+0x18` | I |
| `0x7000c56284` | vtable `0x70021c2cd8` slot 5: constant getter returning 1 | I |
| `0x7000c5628c` | vtable `0x70021c2d18` slot 1: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000c562b0` | vtable `0x70021c2d18` slot 2 virtual thunk (one trap site) | I |
| `0x7000c562d0` | tail thunk into `f_7000c562e0`, the `"MILB_ROUND1"` table writer | C |
| `0x7000c562e0` | writes the minor-league round results (`WINS`, `WINNER`, `TEAM`, `MILB_ROUND1`..3) into the block... | C |
| `0x7000c563a8` | copies the `+0x128` record name with strncpy and relinks it | I |
| `0x7000c56690` | constructor: clears `0x2e6` bytes at `+0x128`, installs vtable | I |
| `0x7000c566cc` | Schedule screen vtable slot 0: tail-calls `f_7000ab41f8`, the base teardown its destructor reuses | I |
| `0x7000c566d0` | initialises the object: clears `+0x408` and formats its strings | I |
| `0x7000c56950` | clears `0x228` bytes at `+0x128` and formats strings | I |
| `0x7000c56b3c` | queries mode `0x13` and stores a byte at `+0x40b` | I |
| `0x7000c56c4c` | lazily allocates a new object and stores it at `+0x2a0` | I |
| `0x7000c56c94` | calls the virtual at `+0x2a0` then clears the pointer | I |
| `0x7000c56ccc` | constructor: installs the vtable at table`+0xd98`, tail-calls `f_7000aac6fc` | I |
| `0x7000c56cfc` | vtable `0x70021c2da8` slot 0 thunk: tail-calls `f_7000aac6fc` | I |
| `0x7000c56d00` | deleting destructor: runs `f_7000c56cfc` then frees this | I |
| `0x7000c56d24` | Schedule screen slot 7: strcmp-matches the screen name and opens it through `f_700075aaac` and f_70... | C |
| `0x7000c56e9c` | vtable slot 8 thunk: forwards the call to the virtual at vtable`+0x48` | I |
| `0x7000c56ec8` | validates a string argument then dispatches to `f_7000cc2028`/`f_7000cc2054` | I |
| `0x7000c571c4` | slot 11: range-checks `x1` against `0x63` and the 16-bit count at `+0x150c`, returning the entry pointe... | I |
| `0x7000c57210` | slot 12: clears the counter at `+0x1508` and re-populates the message list at `+0x150e` | I |
| `0x7000c57494` | slot 13: allocates `0x160` bytes and opens the arena screen named by the "`ol_MarketplaceBrowse`"/"... | C |
| `0x7000c5783c` | slot 14: constructs the `0x98`-byte "`Inbox`" widget from the string at `x1+0xc12` and pushes it | C |
| `0x7000c5789c` | slot 15: reads the two list heads at `+0x5d0` and `+0x5d8` and rebuilds the message rows through f_70... | I |
| `0x7000c5799c` | slot 16: fills the 9-byte buffer at `+0x5b8` with `0x01` bytes and re-renders the "Y057" label | C |
| `0x7000c57bd0` | slot 17: raises the "`Are you sure you want to delete this message?`" confirm, bailing out when t... | C |
| `0x7000c57d38` | slot 18: raises the "`Are you sure you want to delete all messages?`" confirm, leaving early when... | C |
| `0x7000c57e60` | slot 19: parses the 16-bit selection with `f_70008bb110` and re-renders the "Y057" label via f_7000... | C |
| `0x7000c57f88` | slot 20: looks up the `0xd06` entry of the `+0x6c0` table and stores it after polling `f_7001824b74`(`0x13`) | I |
| `0x7000c57fec` | deleting destructor: runs `f_7000aae764` then frees this | I |
| `0x7000c58010` | tail thunk into `f_7000c58020`, the `"MISSION_REFRESH_TIMER"` table writer | C |
| `0x7000c58020` | writes the mission timer pair (`MISSION_TIMER`, `MISSION_REFRESH_TIMER`) into the block at `x1+0x1a8` | C |
| `0x7000c58130` | walks the "`missions`"/"`mission`" table and fills the timed-tab rows with their "`refresh_time`" | C |
| `0x7000c5845c` | returns the "`mission_id`" of the current mission (`DATA_M_CURRENT`) via the JSON key walk | C |
| `0x7000c584d4` | fills the `DATA_M_CURRENT_REWARD` row from the current `mission`'s "`reward`"/"`item`" fields | C |
| `0x7000c585f4` | builds the `MISSION OPTIONS` menu with "`Exchange Items`", "`Collect Mission`" and "`CANCEL`" ent... | C |
| `0x7000c58710` | pops the "`Discard mission for a new one?`" confirm when the current mission's `can_discard` flag... | C |
| `0x7000c58820` | compares `+0xa0` with the inline buffer `+0xa8`, copies the text | I |
| `0x7000c588d0` | constructor: base init, clears `+0xa0`..`+0xb8`, installs vtable | I |
| `0x7000c58920` | destructor: destroys the list at `+0xa0`, tail-calls base dtor | I |
| `0x7000c589ec` | deleting destructor: runs `f_7000c58920` then frees this | I |
| `0x7000c58a10` | ol_Missions slot 6: releases the list nodes between `+0x8` and the `+0xa0` sentinel through `f_7000b1dc9c` | I |
| `0x7000c58ac0` | ol_Missions slot 7: same node release between `+0x8` and `+0xa0`, entered through `f_70007df4d0` | I |
| `0x7000c58b70` | ol_Missions slot 8: renders the mission timer line ("`^c2^EXPIRED`" or "`^c2^NEXT DAILY READY!`")... | C |
| `0x7000c58ca4` | returns the class-name pointer `x0+0x2e2` ("`ol_Missions`") | C |
| `0x7000c58cb0` | slot 10 descriptor getter over the `+0x1b0` table | I |
| `0x7000c58cd4` | vtable `0x70021c2fb0` slot 1: free thunk | I |
| `0x7000c58cd8` | basic_string vtable slot 2: assign path calling strlen then memmove into the string buffer | C |
| `0x7000c58f20` | basic_string vtable slot 3: append/insert path using `f_70008dc780`, strlen and memmove | C |
| `0x7000c59080` | basic_string vtable slot 4 getter: returns the length/field at `x0+0x18` | I |
| `0x7000c59088` | basic_string vtable slot 5: constant getter returning 2 | I |
| `0x7000c59090` | vtable `0x70021c2ff0` slot 1: stores `x0` on the stack and forwards to `f_7001541118` | I |
| `0x7000c590b4` | vtable `0x70021c2ff0` slot 2 virtual thunk over the sub-object at `x0+0x8` | I |
| `0x7000c590d0` | vtable `0x70021c2ff0` slot 3: allocates a `0x20`-byte node with `f_7001541064` and copies the key pair... | I |
| `0x7000c59114` | equality predicate: compares the `+0x8` field then the 16-byte pair at `+0x10`, returning 1 when both... | I |
| `0x7000c59154` | vtable `0x70021c3028` slot 1: free thunk | I |
| `0x7000c59158` | vtable `0x70021c3028` slot 2: `+0x18` bounds check against `x3`, tail `f_700089b3c0` | I |
| `0x7000c591e4` | vtable `0x70021c3028` slot 3: validates `x1` and `x1+0xc0` then tails via `f_700089b6b0` | I |
| `0x7000c59234` | vtable `0x70021c3028` slot 4 getter: returns `x0+0x18` | I |
| `0x7000c5923c` | vtable `0x70021c3028` slot 5: constant getter returning 1 | I |
| `0x7000c59244` | vtable `0x70021c3068` slot 1: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000c59268` | vtable `0x70021c3068` slot 2 virtual thunk through `x0+0x10` and `x0+0x20` | I |
| `0x7000c59284` | vtable `0x70021c3090` slot 1: free thunk (sibling slot 2 grows the container) | I |
| `0x7000c59288` | grows a container: capacity check at `+0x18`, operator new | I |
| `0x7000c5931c` | vtable `0x70021c3090` slot 3: guards on `x1` and `+0xc0` then dispatches to `f_700089bee0` | I |
| `0x7000c5936c` | vtable `0x70021c3090` slot 4 getter: returns `x0+0x18` | I |
| `0x7000c59374` | vtable `0x70021c3090` slot 5: constant getter returning 6, the element stride tag | I |
| `0x7000c5937c` | vtable `0x70021c30d0` slot 1: free thunk | I |
| `0x7000c59380` | vtable `0x70021c30d0` slot 2 thunk dispatching with the 5th argument in `x7` | I |
| `0x7000c5939c` | vtable `0x70021c30f8` slot 1: free thunk | I |
| `0x7000c593a0` | vtable `0x70021c30f8` slot 2: allocates a `0x20`-byte element and tail-calls `f_700089ae80` with the ke... | I |
| `0x7000c59408` | vtable `0x70021c30f8` slot 3: indexes the 16-byte-stride element at `x3` and passes it plus the `+0xc0`... | I |
| `0x7000c59458` | vtable `0x70021c30f8` slot 4 getter: returns `x0+0x18` | I |
| `0x7000c59460` | vtable `0x70021c30f8` slot 5: constant getter returning 3 | I |
| `0x7000c59468` | vtable `0x70021c3138` slot 1: tail-calls `f_70008b8530` (element release) | I |
| `0x7000c5946c` | vtable `0x70021c3138` slot 2 thunk dispatching with the first argument in `x1` | I |
| `0x7000c59488` | equality predicate over the `+0x8` field and the 16-byte pair at `+0x10`, with the two objects swapped | I |
| `0x7000c594d0` | tail thunk into `f_7000c594e0`, the `"MISSION_TIMERS"` table writer | C |
| `0x7000c594e0` | writes the "`MISSION_TIMERS`" entry at `x0+0xd88` and walks the `0x20`-byte stride list at `x1+0x110` | C |
| `0x7000c595d8` | fills the mission-group category rows by walking "`mission_groups`" and reading "... | C |
| `0x7000c59670` | builds the per-group `mission` list (`DATA_MS`) from "`missions`"/"`mission`" selected by "... | C |
| `0x7000c59a60` | reads the string at `+0xa0` and count `+0x98` into an output | I |
| `0x7000c59abc` | returns the selected mission group: parses the 16-bit index then looks up "`mission_group`" under... | C |
| `0x7000c59b84` | fills `DATA_MS_CURRENT_REWARD` from the current group `mission`'s "`reward`"/"`item`" fields | C |
| `0x7000c59ca4` | builds the `MISSION OPTIONS` menu for a group mission, gated on `is_complete` and keyed by... | C |
| `0x7000c59dd0` | forms a string from `+0xc0` with its inline buffer at `+0xc8` | I |
| `0x7000c59e5c` | constructor: installs vtable, clears `+0x98` through `+0xd0` | I |
| `0x7000c59eb0` | destructor: destroys the string at `+0xc0`, tail-calls base dtor | I |
| `0x7000c59f98` | deleting destructor: runs `f_7000c59eb0` then frees this | I |
| `0x7000c59fc0` | removes element `x1` from the vector, memmoves the remainder | I |
| `0x7000c5a190` | vector slot 7: moves elements and destroys the tail | I |
| `0x7000c5a280` | ol_MissionGroup slot 8: writes the group timer line, using "`^c2^EXPIRED`" once the time has run out | C |
| `0x7000c5a37c` | returns the class-name pointer `x0+0xe76` ("`ol_MissionGroup`") | C |
| `0x7000c5a388` | slot 10 descriptor getter over the `+0x118` table | I |
| `0x7000c5a3ac` | vtable `0x70021c3270` slot 1: free thunk | I |
| `0x7000c5a3b0` | basic_string vtable slot 2: assign path with strlen and memmove for the group-name string | C |
| `0x7000c5a5f8` | basic_string vtable slot 3: append/insert path for the group-name string | C |
| `0x7000c5a758` | basic_string vtable slot 4 getter: returns the field at `x0+0x18` | I |
| `0x7000c5a760` | vtable `0x70021c3270` slot 5 (the group-name basic_string): constant getter returning 2 | I |
| `0x7000c5a768` | vtable `0x70021c32b0` slot 1: forwards the object to `f_7001541118` | I |
| `0x7000c5a78c` | vtable `0x70021c32b0` slot 2 virtual thunk over the sub-object at `x0+0x8` | I |
| `0x7000c5a7a8` | vtable `0x70021c32b0` slot 3: allocates a `0x20`-byte node and copies the key pair from `x8+0x2a0` | I |
| `0x7000c5a7ec` | equality predicate comparing the `+0x8` field then the 16-byte pair at `+0x10` | I |
| `0x7000c5a82c` | vtable `0x70021c32e8` slot 1: free thunk | I |
| `0x7000c5a830` | vtable `0x70021c32e8` slot 2: `+0x18` bounds check against `x3` then tail `f_700089b3c0` | I |
| `0x7000c5a8bc` | vtable `0x70021c32e8` slot 3: guards `x1` and `x1+0xc0` then indirect dispatch | I |
| `0x7000c5a90c` | vtable `0x70021c32e8` slot 4 getter: returns `x0+0x18` | I |
| `0x7000c5a914` | vtable `0x70021c32e8` slot 5: constant getter returning 1 | I |
| `0x7000c5a91c` | vtable `0x70021c3328` slot 1: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000c5a940` | vtable `0x70021c3328` slot 2 virtual thunk through `x0+0x10` and `x0+0x20` | I |
| `0x7000c5a95c` | vtable `0x70021c3350` slot 1: free thunk (sibling slot 2 grows the container) | I |
| `0x7000c5a960` | grows a container: capacity check at `+0x18`, operator new | I |
| `0x7000c5a9f4` | vtable `0x70021c3350` slot 3: guards `x1` and `+0xc0` then dispatches to `f_700089bee0` | I |
| `0x7000c5aa44` | vtable `0x70021c3350` slot 4 getter: returns `x0+0x18` | I |
| `0x7000c5aa4c` | vtable `0x70021c3350` slot 5: constant getter returning 6 | I |
| `0x7000c5aa54` | vtable `0x70021c3390` slot 1: free thunk | I |
| `0x7000c5aa58` | vtable `0x70021c3390` slot 2 thunk dispatching with the 5th argument in `x7` | I |
| `0x7000c5aa74` | vtable `0x70021c33b8` slot 1: free thunk | I |
| `0x7000c5aa78` | vtable `0x70021c33b8` slot 2: allocates a `0x20`-byte element and tail-calls `f_700089ae80` with the ke... | I |
| `0x7000c5aae0` | vtable `0x70021c33b8` slot 3: indexes the 16-byte-stride element at `x3` and calls `f_700089b160` with... | I |
| `0x7000c5ab30` | vtable `0x70021c33b8` slot 4 getter: returns `x0+0x18` | I |
| `0x7000c5ab38` | vtable `0x70021c33b8` slot 5: constant getter returning 3 | I |
| `0x7000c5ab40` | vtable `0x70021c33f8` slot 1: tail-calls `f_70008b8530` | I |
| `0x7000c5ab44` | vtable `0x70021c33f8` slot 2 thunk dispatching with the first argument in `x1` | I |
| `0x7000c5ab60` | equality predicate over the `+0x8` field and the 16-byte pair at `+0x10` of a string-like pair | I |
| `0x7000c5aba0` | tail thunk into `f_7000c5abb0`, the `"FEED_TOTAL_ITEMS"` table writer | C |
| `0x7000c5abb0` | writes the item-feed row keys (`FEED_ITEM_NAME`/QTY/TYPE/`RARITY`/RANK, `FEED_TOTAL_ITEMS`) into... | C |
| `0x7000c5ad40` | builds the "`CARD%d`" `feed` cards for one `page` of the mission's `DATA_ME` `items` | C |
| `0x7000c5b140` | writes the advancement result lines (`item_ids`, `item_qtys`, `advancement_results`) into... | C |
| `0x7000c5b548` | walks the `+0x18` list while `f_700088fec0` reports another entry | I |
| `0x7000c5b5e8` | returns whether `f_700089067c` yields a non-zero value | I |
| `0x7000c5b630` | reads the `item` `quantity` and `is_feed` flags out of the `DATA_ME` `items` list | C |
| `0x7000c5b8e8` | fills an `item`'s `name`/`type_id`/`rarity_id` from the `DATA_ME` `items` list, parsing the ids w... | C |
| `0x7000c5bd10` | matches a `DATA_ME` `item` by its `feed_value` (atoi) and `is_feed`/`quantity` flags and returns... | C |
| `0x7000c5c08c` | predicate: returns 1 when the two 64-bit fields at `+0xb0` and `+0xb8` differ | I |
| `0x7000c5c09c` | returns the "`state_id`" of the `DATA_ME_ADV` entry, or 0 when the lookup fails | C |
| `0x7000c5c10c` | reads "`total_pages`" of `DATA_ME` and returns it as an integer through atoi | C |
| `0x7000c5c1d4` | returns the `type_id` of the selected `DATA_ME` `item`, using the 16-bit selection index | C |
| `0x7000c5c2dc` | constructor: installs vtable, sets `+0x98`=1, clears `+0xc0` | I |
| `0x7000c5c330` | destructor: destroys the pair at `+0xb0`, tail-calls base dtor | I |
| `0x7000c5c438` | deleting destructor: runs `f_7000c5c330` then frees this | I |
| `0x7000c5c460` | vtable `0x70021c3530` slot 6: calls `f_70007df4cc`, compares `x1` with 1 and reads the 16-byte pair at... | I |
| `0x7000c5c500` | vtable slot 7: calls `f_70007df4d0`, then branches when bit 31 of `x1` is set before restoring the sa... | I |
| `0x7000c5c5b0` | vtable slot 8: copies the id at `x1+0x0` to the stack, looks up `+0x98`, then formats the "`%d/%d`" t... | C |
| `0x7000c5c8e0` | compares the key at `x1+0x30` with `+0x8`, updates the entry | I |
| `0x7000c5c9e0` | clears `+0xa0`/`+0xa8`, then reads the `DATA_ME` `mission` record and fills `display_type`,... | C |
| `0x7000c5cb5c` | inserts a feed_value entry: memmove then string copy | I |
| `0x7000c5cc40` | stores a 4-`DWORD` record then copies its string with memmove | I |
| `0x7000c5cd04` | reads flag `+0x18` and pointer `+0x28`, releases via `f_70015410b4` | I |
| `0x7000c5cd44` | returns `x0 + 0x1b5`, its "`ol_MissionExchange`" UI name string | C |
| `0x7000c5cd50` | vtable slot 10: fills the caller's buffer `x8` with the `+0x718` table entry plus `0x10` and the object... | I |
| `0x7000c5cd74` | frees the object: tail call to free, vtable `0x70021c3598` slot 1 (basic_string helper) | C |
| `0x7000c5cd78` | basic_string assign helper: length check on `+0x18`, then strlen/memmove through an indirect dispat... | C |
| `0x7000c5cfc0` | second half of the basic_string helper: rechecks `+0x18`, copies `0x18` bytes via `f_70008dc780` then m... | C |
| `0x7000c5d120` | getter: returns the length field at `+0x18` of the string object | I |
| `0x7000c5d128` | returns the constant 2 (string kind tag for the vtable dispatch) | I |
| `0x7000c5d130` | vtable `0x70021c35d8` slot 1: saves `x0` at `sp+0x8` and calls `f_7001541118` | I |
| `0x7000c5d154` | virtual-call thunk: this = `LD64[x0 + 0x8]` + (`LD64[x0 + 0x18]` >> 1), then dispatches on `x4` | I |
| `0x7000c5d170` | allocates `0x20` bytes via `f_7001541064` and fills them with the string helper table at `+0x5d8`, the... | I |
| `0x7000c5d1b4` | compares two objects by the `+0x8` pointer and the 16-byte pair at `+0x10`; returns 1 when both match | I |
| `0x7000c5d1f4` | frees the object: tail call to free, vtable `0x70021c3610` slot 1 | C |
| `0x7000c5d1f8` | vector erase: capacity check on `+0x18`, then `f_70008b84b0`/`f_700088fe80` and a tail call to `f_700089`... | I |
| `0x7000c5d284` | erase helper: skips when `x1` is null, the `+0x18` count is exceeded or `+0xc0` is empty, else tail-dis... | I |
| `0x7000c5d2d4` | getter: returns the element count at `+0x18` | I |
| `0x7000c5d2dc` | returns the constant 1 (container element kind) | I |
| `0x7000c5d2e4` | vtable `0x70021c3650` slot 1: calls `f_700088feb8` (payload teardown) then tail-calls `f_70008b8530` | I |
| `0x7000c5d308` | virtual-call thunk: this = `LD64[x0 + 0x10]` + (`LD64[x0 + 0x20]` >> 1), then dispatches on `x4` | I |
| `0x7000c5d324` | frees the map node: tail call to free, vtable `0x70021c3678` slot 1 | C |
| `0x7000c5d328` | grows a container: operator new then virtual dispatch on the tail | I |
| `0x7000c5d3bc` | node lookup: rejects a null `x1`, a `+0x18` count overrun and an empty `+0xc0`, else tail-dispatches th... | I |
| `0x7000c5d40c` | getter: returns the map node count at `+0x18` | I |
| `0x7000c5d414` | returns the constant 6 (map node kind tag) | I |
| `0x7000c5d41c` | frees the object: tail call to free, vtable `0x70021c36b8` slot 1 | C |
| `0x7000c5d420` | virtual-call thunk with one unreachable trap site: this = `+0x10` + (`+0x20` >> 1), dispatch on `x7` | I |
| `0x7000c5d440` | reallocates the `0xaa`-byte-stride table, memmoving the entries | I |
| `0x7000c5d70c` | vector bounds failure: adds `0x4c0` to `x0` and calls the length_error thrower `f_700000e650`, then f_7... | C |
| `0x7000c5d720` | thin wrapper: tail-calls `f_7000c5d730`, the table slot that uses `"HEADER_TOTAL_USERS"` | C |
| `0x7000c5d730` | UI table builder: loads the header/tab and `MYSTATS` keys into the table object through `f_7000df0950` | C |
| `0x7000c5d8b8` | parses the argument with atoi and applies it against `+0xf8` | I |
| `0x7000c5d9e8` | returns 2 or 3 depending on flag `+0xf5` and `+0x98` | I |
| `0x7000c5da18` | getter: returns the byte flag at `+0xf5` | I |
| `0x7000c5da20` | tests whether the field at `+0xf8` masked by ~1 equals 2 | I |
| `0x7000c5da38` | reads a 16-bit value via `f_70008bb110`, compares it with `+0xec` | I |
| `0x7000c5dac8` | toggles flag `+0xf5` and sets state `+0xe0` to 1 | I |
| `0x7000c5dae4` | steps page index `+0xe0` back one, clamped to 1, relabels | I |
| `0x7000c5dc24` | advances page index `+0xe0` and reformats its label | I |
| `0x7000c5dd60` | steps index `+0xe0` back by `0x19` and reformats the label | I |
| `0x7000c5dea4` | advances index `+0xe0` by one page and reformats the label | I |
| `0x7000c5dfec` | fills the leaderboard player rows from `LB_VIEW_DATA`: player_id, username, platform and platform... | C |
| `0x7000c5e268` | returns the byte at `+0xd8` rotated left by 1 and masked with `0xfffffffe` (bit 0 lands in bit 1) | I |
| `0x7000c5e274` | maps the state at `+0xf8` in 1..5 to a code, else 0 | I |
| `0x7000c5e288` | picks the online mode by strcmp against `COTW` / `ARENA_EVENT` / `KOTH` and applies the switch th... | C |
| `0x7000c5e36c` | logs the online-mode switch when flag `+0xfc` is set | C |
| `0x7000c5e390` | returns 0 immediately | I |
| `0x7000c5e398` | builds the friends leaderboard request: `LEADERBOARD_FILTER` with `game_type`, `page`, `per_page`... | C |
| `0x7000c5e6e4` | builds the individual leaderboard request: `type` `INDIVIDUAL` with `page`, `per_page` and... | C |
| `0x7000c5e9c8` | fills a `leaderboard` query: `type`, `page`, `per_page`, `limit`, `friends_only` and the sort col... | C |
| `0x7000c5ec18` | same query fill for the arena event board: `type` `ARENAEVENT` plus `page`, `per_page`, `limit` a... | C |
| `0x7000c5ee68` | duplicate of `0x7000c5e6e4`: individual leaderboard request with `type` `INDIVIDUAL`, `page`,... | I |
| `0x7000c5f14c` | rate gate: if the `+0xd8` flag is set and the float at `+0xdc` is below 0.5, clears `+0xd8` and fetches... | C |
| `0x7000c5f22c` | rebuilds the current player row: reads `CURRENT_PLAYER` and `username`, and warns through f_7000a... | C |
| `0x7000c5f3f0` | initialises the marketplace browse screen, clears `+0xa0`, looks up `EMPTY` | C |
| `0x7000c5f730` | sets the byte flag at `+0xfe` to 1 | I |
| `0x7000c5f73c` | destructor: installs both vtables, releases `+0x108` | I |
| `0x7000c5f7e4` | deleting destructor: runs `f_7000c5f73c` then frees this | I |
| `0x7000c5f810` | leaderboard setup: clears the `+0xc0` flag or takes `+0xd0`, writes the page into `+0xa0`, then tail-ca... | I |
| `0x7000c5f8c0` | builds a `0x60`-byte leaderboard request: parses the `LIFETIME`/`WEEKLY`/`MONTHLY` `type` with strc... | C |
| `0x7000c5fda4` | resets the request state: zeroes the `+0xd8` flag, the `+0xdc` float and the `+0xfc` flag | I |
| `0x7000c5fdb4` | vtable slot 8: looks up the `CURRENT_ROW` `username` via `f_7000df0aa0` and renders the row with f_... | C |
| `0x7000c5ff84` | loads the `LB_VIEW_MYSTATS` row text for the `username`, branching on the `+0xf8` view mode against 4 | C |
| `0x7000c600ec` | loads the leaderboard column headers: `COLUMN.VCOUNT` and `COLUMN[%d].NAME`, then writes... | C |
| `0x7000c601f8` | returns `x0 + 0xcb5`, its "`ol_Leaderboard`" UI name string | C |
| `0x7000c60204` | vtable slot 10: fills the caller's buffer `x8` with the `+0x718` table entry plus `0x10` and the object... | I |
| `0x7000c60228` | frees the object: tail call to free, vtable `0x70021c3aa0` slot 1 | C |
| `0x7000c6022c` | erase helper: capacity check on `+0x18`, then `f_70008b84b0`/`f_700088fe80` and a tail call to `f_700089`... | I |
| `0x7000c602b8` | element helper: guards a null `x1`, the `+0x18` count and an empty `+0xc0`, else tail-dispatches throug... | I |
| `0x7000c60308` | getter: returns the element count at `+0x18` | I |
| `0x7000c60310` | returns the constant 1 (container element kind) | I |
| `0x7000c60318` | vtable `0x70021c3ae0` slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c6033c` | virtual-call thunk: this = `+0x10` + (`+0x20` >> 1), dispatch on `x4` | I |
| `0x7000c60358` | frees the string object: tail call to free, vtable `0x70021c3b08` slot 1 | C |
| `0x7000c6035c` | basic_string assign helper, same 163-line body as `0x7000c5cd78`: `+0x18` length check then strlen/me... | C |
| `0x7000c605a4` | string copy body: rechecks `+0x18`, calls `f_70008dc780` and moves `0x18` bytes before the tail | I |
| `0x7000c60704` | getter: returns the string length at `+0x18` | I |
| `0x7000c6070c` | returns the constant 2 (string kind tag) | I |
| `0x7000c60714` | vtable `0x70021c3b48` slot 1: saves `x0` at `sp+0x8` and calls `f_7001541118` | I |
| `0x7000c60738` | virtual-call thunk using the `+0x8` pointer and the `+0x18` offset, dispatch on `x4` | I |
| `0x7000c60754` | allocates a `0x20`-byte string header via `f_7001541064` with the helper table at `+0xb48` and copies t... | I |
| `0x7000c60798` | compares `+0x8` and the 16-byte pair at `+0x10` of both objects; returns 1 when they match | I |
| `0x7000c607d8` | frees the object: tail call to free, vtable `0x70021c3b80` slot 1 | C |
| `0x7000c607dc` | vector insert of one `0x20`-byte element: takes the source at `+0xc0` and tail-calls `f_700089ae80` aft... | I |
| `0x7000c60844` | erase one element: indexes the `+0x10` array by `x3`*16, reads `+0x320` and the source at `+0xc0`, calls... | I |
| `0x7000c60894` | getter: returns the element count at `+0x18` | I |
| `0x7000c6089c` | returns the constant 3 (container kind tag) | I |
| `0x7000c608a4` | vtable `0x70021c3bc0` slot 1: tail-calls `f_70008b8530` (container teardown) | I |
| `0x7000c608a8` | virtual-call thunk: this = `+0x8` + (`+0x18` >> 1), dispatch on `x1` | I |
| `0x7000c608c4` | compares `+0x8` and the `+0x10` pair with the operands in reverse order; returns 1 when equal | I |
| `0x7000c60904` | frees the container node: tail call to free, vtable `0x70021c3bf0` slot 1 | C |
| `0x7000c60908` | grows a container: capacity check at `+0x18`, operator new | I |
| `0x7000c6099c` | node dispatch helper: rejects a null `x1`, a `+0x18` count overrun and an empty `+0xc0`, else `f_700089bee0` | I |
| `0x7000c609ec` | getter: returns the node count at `+0x18` | I |
| `0x7000c609f4` | returns the constant 6 (container kind tag) | I |
| `0x7000c609fc` | frees the object: tail call to free, vtable `0x70021c3c30` slot 1 | C |
| `0x7000c60a00` | virtual-call thunk: this = `+0x10` + (`+0x20` >> 1), dispatch on `x7` | I |
| `0x7000c60a1c` | vtable `0x70021c3c58` slot 1: saves `x0` at `sp+0x8` and calls `f_7001541118` | I |
| `0x7000c60a40` | virtual-call thunk: this = `+0x8` + (`+0x18` >> 1), dispatch on `x2` | I |
| `0x7000c60a5c` | allocates a `0x20`-byte object via `f_7001541064` with the helper table at `+0xc58` and copies the `+0x8`... | I |
| `0x7000c60aa0` | compares `+0x8` and the 16-byte pair at `+0x10` of both objects; returns 1 when they match | I |
| `0x7000c60ae0` | thin wrapper: tail-calls `f_7000c60af0`, the table slot that uses `"LINKED_ACCOUNT"` | C |
| `0x7000c60af0` | fills a cloud save table row: `DESCRIPTION`, `MODE_NAME`, `TIME_STAMP` and `LINKED_ACCOUNT` keys,... | C |
| `0x7000c60bdc` | cloud save download step: reads the `CSDATA` `description` (falls back to "`No description.`") an... | C |
| `0x7000c61458` | reads `CSDATA` `cloud_saves.total` and returns that count, adding one when the stored value compa... | C |
| `0x7000c614d4` | refreshes the data table behind `f_70008a78ac`, touches `+0x120` | I |
| `0x7000c6158c` | parses the cloud save `response`: reads the `type` field and calls `f_7000a62db4` when the result o... | C |
| `0x7000c616b4` | reads `name`, `description`, `uuid` and `data` from the cloud save and formats the `uuid` with f_... | C |
| `0x7000c61d90` | reads `CSDATA` `cloud_saves.cloud_save[0].id` through `f_70007dbe00` and returns it, or 0 when the... | C |
| `0x7000c61e08` | constructor: installs vtable `+0xd80`, clears `+0x2b8`..`+0x2d0` | I |
| `0x7000c61e9c` | destructor: releases via `f_70009b55d0`, tail-calls base dtor | I |
| `0x7000c61ed0` | deleting destructor: runs `f_7000c61e9c` then frees this | I |
| `0x7000c61ef4` | calls `f_70007df4cc` and `f_7000aa60e4`, then returns whether the fetched byte equals the value 5 | I |
| `0x7000c621d4` | cloud storage slot 7: calls `f_70007df4d0`, then the entry fetch `f_7000aa60e4` and acts with the cod... | I |
| `0x7000c622ec` | vtable slot 8: dispatches on the id at `x1+0x0` to `f_7000df0aa0` and renders the cloud save name/des... | C |
| `0x7000c6257c` | cloud save upload: formats `cloud_saves.cloud_save[0].uuid` and calls `f_700053a690`, logging the m... | C |
| `0x7000c62830` | returns 1 when the byte at `+0x121` is zero | I |
| `0x7000c62840` | returns `x0 + 0x935`, its "`ol_CloudStorage`" UI name string | C |
| `0x7000c6284c` | vtable slot 10: fills the caller's buffer `x8` with the `+0x718` table entry plus `0x10` and the object... | I |
| `0x7000c62870` | frees the object: tail call to free, vtable `0x70021c3d88` slot 1 | C |
| `0x7000c62874` | erase helper: capacity check on `+0x18`, then `f_70008b84b0`/`f_700088fe80` and a tail call to `f_700089`... | I |
| `0x7000c62900` | element helper: guards a null `x1`, the `+0x18` count and an empty `+0xc0`, else tail-dispatches throug... | I |
| `0x7000c62950` | getter: returns the element count at `+0x18` | I |
| `0x7000c62958` | returns the constant 1 (container element kind) | I |
| `0x7000c62960` | vtable `0x70021c3dc8` slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c62984` | virtual-call thunk: this = `+0x10` + (`+0x20` >> 1), dispatch on `x4` | I |
| `0x7000c629a0` | frees the string object: tail call to free, vtable `0x70021c3df0` slot 1 | C |
| `0x7000c629a4` | basic_string assign helper, same 163-line body as `0x7000c5cd78`: `+0x18` length check then strlen/me... | C |
| `0x7000c62bec` | string copy body: rechecks `+0x18`, calls `f_70008dc780` and moves `0x18` bytes before the tail | I |
| `0x7000c62d4c` | getter: returns the string length at `+0x18` | I |
| `0x7000c62d54` | returns the constant 2 (string kind tag) | I |
| `0x7000c62d5c` | vtable `0x70021c3e30` slot 1: saves `x0` at `sp+0x8` and calls `f_7001541118` | I |
| `0x7000c62d80` | virtual-call thunk using the `+0x8` pointer and the `+0x18` offset, dispatch on `x4` | I |
| `0x7000c62d9c` | allocates a `0x20`-byte object via `f_7001541064` with the helper table at `+0xe30` and copies the `+0x8`... | I |
| `0x7000c62de0` | compares `+0x8` and the 16-byte pair at `+0x10` of both objects; returns 1 when they match | I |
| `0x7000c62e20` | frees the object: tail call to free, vtable `0x70021c3e68` slot 1 | C |
| `0x7000c62e24` | virtual-call thunk: this = `+0x10` + (`+0x20` >> 1), dispatch on `x4` | I |
| `0x7000c62e40` | thin wrapper: tail-calls `f_7000c62e50`, the table slot that uses `"PICKS_REMAINING"` | C |
| `0x7000c62e50` | draft picks table row: writes the `PICKS_REMAINING`, `PICK_INDEX` and `ROUND_RARITY_ID` widgets a... | C |
| `0x7000c6308c` | writes the `item_id` at `+0x98` into the draft query and calls `f_7000c63d30` to refresh the previous... | C |
| `0x7000c630e0` | parses a draft pack: reads `picks_current` and `item_draft_pack_id` and fills the `item_pick_ids`... | C |
| `0x7000c63394` | writes `item_draft_pack_id` (`+0x98`) and `current_round` (`+0x9c`) into the request and refreshes th... | C |
| `0x7000c63400` | resolves `DP_DATA_PICK_CURRENT` `picks_current` `item` and leaves 2 in `x0` on the not-found path | C |
| `0x7000c63544` | looks up the current draft pick (`DP_DATA` `picks_current` by `pick_index`) and returns 0 when th... | C |
| `0x7000c63650` | queries the draft `item` by `type_id` and leaves 2 in `x0` when the lookup fails | C |
| `0x7000c6377c` | returns whether picks_current (`f_7000c63c40`) is non-zero | C |
| `0x7000c63798` | returns 1 when the 32-bit field at `+0xa0` is zero | I |
| `0x7000c637a8` | reads `can_sell` and `quantity` for the current draft pick from `DP_DATA` and returns the lookup... | C |
| `0x7000c638b8` | allocates `0x61` bytes and copies a string with strcpy | I |
| `0x7000c6397c` | constructor: installs vtable, clears `+0x98` and `+0xa0` | I |
| `0x7000c639b4` | vtable `0x70021c3f80` slot 0 (destructor): tail-calls `f_70007e10f0` | I |
| `0x7000c639b8` | deleting destructor: runs `f_7000c639b4` then frees this | I |
| `0x7000c639dc` | vtable slot 6: caches the pack id at `+0x1b0` into `+0x98`, zeroes `+0x9c` and rewrites `+0x1b0` | I |
| `0x7000c63a18` | vtable slot 7: zeroes the `+0x98` id, rewrites the `+0x1b0` field through `f_70008dc780` and clears `+0x9c` | I |
| `0x7000c63a4c` | vtable slot 8: renders the draft pack row from `DP_DATA` `picks_current` `item`, `rarity_id` and... | C |
| `0x7000c63c40` | resolves the current pick `item`: reads the `+0xa0` index and looks up `picks_current`/`pick_index`... | C |
| `0x7000c63d30` | builds the `draft` pick card: formats the `CARD%d` widget name from `round_current`/`picks_total`... | C |
| `0x7000c63f60` | returns `x0 + 0x209`, its "`ol_DraftPacks`" UI name string | C |
| `0x7000c63f6c` | vtable slot 10: fills the caller's buffer `x8` with the `+0x718` table entry plus `0x10` and the object... | I |
| `0x7000c63f90` | frees the string object: tail call to free, vtable `0x70021c3fe8` slot 1 | C |
| `0x7000c63f94` | basic_string assign helper: length check on `+0x18`, then strlen/memmove through an indirect dispatch | C |
| `0x7000c641dc` | string copy body: rechecks `+0x18`, calls `f_70008dc780` and moves `0x18` bytes before the tail | I |
| `0x7000c6433c` | getter: returns the string length at `+0x18` | I |
| `0x7000c64344` | returns the constant 2 (string kind tag) | I |
| `0x7000c6434c` | vtable `0x70021c4028` slot 1: saves `x0` at `sp+0x8` and calls `f_7001541118` | I |
| `0x7000c64370` | virtual-call thunk using the `+0x8` pointer and the `+0x18` offset, dispatch on `x4` | I |
| `0x7000c6438c` | allocates a `0x20`-byte object via `f_7001541064` with the table entry at `+0x28` and copies the `+0x8` f... | I |
| `0x7000c643d0` | compares `+0x8` and the 16-byte pair at `+0x10` of both objects; returns 1 when they match | I |
| `0x7000c64410` | frees the object: tail call to free, vtable `0x70021c4060` slot 1 | C |
| `0x7000c64414` | erase helper: capacity check on `+0x18`, then `f_70008b84b0`/`f_700088fe80` and a tail call to `f_700089`... | I |
| `0x7000c644a0` | element helper: guards a null `x1`, the `+0x18` count and an empty `+0xc0`, else tail-dispatches throug... | I |
| `0x7000c644f0` | getter: returns the element count at `+0x18` | I |
| `0x7000c644f8` | returns the constant 1 (container element kind) | I |
| `0x7000c64500` | vtable `0x70021c40a0` slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c64524` | virtual-call thunk: this = `+0x10` + (`+0x20` >> 1), dispatch on `x4` | I |
| `0x7000c64540` | frees the node table: tail call to free, vtable `0x70021c40c8` slot 1 | C |
| `0x7000c64544` | grows a container: operator new and relinks the elements | I |
| `0x7000c645d8` | node dispatch helper: rejects a null `x1`, a `+0x18` count overrun and an empty `+0xc0`, else `f_700089bee0` | I |
| `0x7000c64628` | getter: returns the node count at `+0x18` | I |
| `0x7000c64630` | returns the constant 6 (container kind tag) | I |
| `0x7000c64638` | frees the object: tail call to free, vtable `0x70021c4108` slot 1 | C |
| `0x7000c6463c` | virtual-call thunk: this = `+0x10` + (`+0x20` >> 1), dispatch on `x7` | I |
| `0x7000c64658` | returns the constant 1 | I |
| `0x7000c64660` | sets flag 1 on the object at `f_70009d5320`()`+0x350` | I |
| `0x7000c6468c` | parses a challenger profile: reads `team_id` and `league_id` from the `team` data via `f_700092960`... | C |
| `0x7000c64770` | builds the league settings list: reads `league_settings` `GAME_OPTIONS` and fills each `setting`'... | C |
| `0x7000c64fb8` | constructor: installs vtable from the table at `+0x180` | I |
| `0x7000c64fe8` | vtable `0x70021c4190` slot 0 (destructor): tail-calls `f_70007e10f0` | I |
| `0x7000c64fec` | deleting destructor: runs `f_7000c64fe8` then frees this | I |
| `0x7000c65010` | vtable slot 6: calls `f_70007df4cc` then tail-calls `f_7000c65034`, which reads `CHALLENGE_TYPE` | C |
| `0x7000c65034` | reads the `CHALLENGETYPE` `type` field and builds the challenge row through `f_7001541064`, logging... | C |
| `0x7000c65108` | vtable slot 7: tail-calls `f_70007df4d0` (base refresh) | I |
| `0x7000c6510c` | returns `x0 + 0x6d9`, its "`ol_ChallengeLeagueReview`" UI name string | C |
| `0x7000c65118` | vtable slot 10: fills the caller's buffer `x8` with the `+0x718` table entry plus `0x10` and the object... | I |
| `0x7000c6513c` | frees the object: tail call to free, vtable `0x70021c41f8` slot 1 | C |
| `0x7000c65140` | erase helper: capacity check on `+0x18`, then `f_70008b84b0`/`f_700088fe80` and a tail call to `f_700089`... | I |
| `0x7000c651cc` | element helper: guards a null `x1`, the `+0x18` count and an empty `+0xc0`, else tail-dispatches throug... | I |
| `0x7000c6521c` | getter: returns the element count at `+0x18` | I |
| `0x7000c65224` | returns the constant 1 (container element kind) | I |
| `0x7000c6522c` | vtable `0x70021c4238` slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c65250` | virtual-call thunk: this = `+0x10` + (`+0x20` >> 1), dispatch on `x4` | I |
| `0x7000c6526c` | frees the string object: tail call to free, vtable `0x70021c4260` slot 1 | C |
| `0x7000c65270` | basic_string assign helper: length check on `+0x18`, then strlen/memmove through an indirect dispatch | C |
| `0x7000c654b8` | string copy body: rechecks `+0x18`, calls `f_70008dc780` and moves `0x18` bytes before the tail | I |
| `0x7000c65618` | getter: returns the string length at `+0x18` | I |
| `0x7000c65620` | returns the constant 2 (string kind tag) | I |
| `0x7000c65628` | vtable `0x70021c42a0` slot 1: saves `x0` at `sp+0x8` and calls `f_7001541118` | I |
| `0x7000c6564c` | virtual-call thunk using the `+0x8` pointer and the `+0x18` offset, dispatch on `x4` | I |
| `0x7000c65668` | allocates a `0x20`-byte object via `f_7001541064` with the table entry at `+0x2a0` and copies the `+0x8`... | I |
| `0x7000c656ac` | compares `+0x8` and the 16-byte pair at `+0x10` of both objects; returns 1 when they match | I |
| `0x7000c656ec` | reads `CHALLENGE_FORCED_OPTIONS` and loads the forced `ChallengeOptions` rows for the... | C |
| `0x7000c65820` | sets flag 1 on the singleton at `+0x350` and returns 0 | I |
| `0x7000c65844` | returns 0 immediately | I |
| `0x7000c6584c` | reads one `ChallengeOptions` entry at `+0xf2a` and warns "We have a Option that's not an Enum or In... | C |
| `0x7000c658d0` | thin wrapper: tail-calls `f_7000c658e0`, the table slot that uses `"CHALLENGE_OPTION"` | C |
| `0x7000c658e0` | challenge option table row: writes the `CHALLENGE_OPTION` widget at `+0x3b8` with its layout values... | C |
| `0x7000c65a88` | constructor: installs vtable from the table at `+0x328` | I |
| `0x7000c65ab8` | vtable `0x70021c4338` slot 0 (destructor): tail-calls `f_70007e10f0` | I |
| `0x7000c65abc` | deleting destructor: runs `f_7000c65ab8` then frees this | I |
| `0x7000c65ae0` | vtable slot 6: tail-calls `f_70007df4cc` (base refresh of the challenge options list) | I |
| `0x7000c65ae4` | vtable slot 7: tail-calls `f_70007df4d0` | I |
| `0x7000c65ae8` | vtable slot 8: indexes the `ChallengeOptions` table by the id at `+0xb30` and calls `f_70008be218` fo... | C |
| `0x7000c65d00` | returns `x0 + 0x880`, its "`ol_ChallengeInviteRequest`" UI name string | C |
| `0x7000c65d0c` | vtable slot 10: fills the caller's buffer `x8` with the `+0x718` table entry plus `0x10` and the object... | I |
| `0x7000c65d30` | frees the object: tail call to free, vtable `0x70021c43a0` slot 1 | C |
| `0x7000c65d34` | erase helper: capacity check on `+0x18`, then `f_70008b84b0`/`f_700088fe80` and a tail call to `f_700089`... | I |
| `0x7000c65dc0` | element helper: guards a null `x1`, the `+0x18` count and an empty `+0xc0`, else tail-dispatches throug... | I |
| `0x7000c65e10` | getter: returns the element count at `+0x18` | I |
| `0x7000c65e18` | returns the constant 1 (container element kind) | I |
| `0x7000c65e20` | vtable `0x70021c43e0` slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c65e44` | virtual-call thunk: this = `+0x10` + (`+0x20` >> 1), dispatch on `x4` | I |
| `0x7000c65e60` | thin wrapper: tail-calls `f_7000c65e70`, the table slot that uses `"IS_RETRIEVING_DATA"` | C |
| `0x7000c65e70` | initialises the UI table at `+0x5a8` with constant doubles (0.125, 2.0, 2.5) and its BS_ row labels... | C |
| `0x7000c660f0` | queries the `games` table for one player's `games` by `game_mode` and `page`, keyed by "`DHASH`"... | C |
| `0x7000c66540` | loads the `GAME_DETAILS` and `box_score` rows for `CURRENT_GAME_DATA`'s `mlb_game_id` and... | C |
| `0x7000c669c0` | picks a `report_option_list` entry for a `complaint_type`, choosing the string at `+0x2f4` or `+0xb9`... | C |
| `0x7000c66a54` | builds a `GAME_HISTORY` complaint record for the current game, resolving `home_player_id` and... | C |
| `0x7000c66d50` | parses a key/value argument pair with atoi and stores it | I |
| `0x7000c66ddc` | parses `GAME_LIST_DATA`'s "`total_pages`" with atoi, compares it with 1 and returns status 2 | C |
| `0x7000c66ed8` | sets the 32-bit flag at `+0x98` of `x0` to 1 and returns 0 | I |
| `0x7000c66ee8` | fills the current-`game` summary from `home_mlb_team_id` and the `away_runs`/`home_runs` counters... | C |
| `0x7000c672a4` | looks up `CURRENT_GAME_DATA`'s `game_uuid` and returns the matching record, or 0 when the query c... | C |
| `0x7000c67384` | converts the "`childName`" argument with atoi into the `+0xc0` index and resolves the `prompt`/... | C |
| `0x7000c67548` | allocates `0x26` records and appends a string entry | I |
| `0x7000c67644` | returns the string at `+0x128` through `f_70009b6a1c` | I |
| `0x7000c67694` | copies `CURRENT_GAME_DATA`'s `opponent_platform_id` string into a freshly allocated buffer | C |
| `0x7000c677dc` | assembles a home/away player key with strcpy for the current game's `home_player_id`,... | C |
| `0x7000c67a70` | parses the `childName`/`body`/`description`/`arena` fields and fills the dialog object whose sub-... | C |
| `0x7000c67e1c` | draw method for the ol_GameHistory list: formats colour codes with snprintf("`^c%d^`") and emits... | C |
| `0x7000c680b4` | constructor: installs vtable, sets `+0x98`=1, clears `+0x158` | I |
| `0x7000c68150` | destructor: frees the vector at `+0x158`, tail-calls base dtor | I |
| `0x7000c682f4` | deleting destructor: runs `f_7000c68150` then frees this | I |
| `0x7000c68320` | erases an element, allocating an array with operator new[] | I |
| `0x7000c684b0` | erases the vector at `+0x150` and frees each element | I |
| `0x7000c685d0` | rebuilds the log text from the vector at `+0x100` | I |
| `0x7000c688f0` | formats a `GameLogTextBox` line with snprintf using "`^c%d^%s`" / "`^c%d^%d`" and appends it to the... | C |
| `0x7000c69110` | formats a decimal `GameLogTextBox` line with "`^c%d^%.1f`" and appends it to the log text | C |
| `0x7000c696f0` | formats a length-limited string field with "`^c%d^%.*s`" and compares labels case-insensitively b... | C |
| `0x7000c698f0` | fills one batter stat row: clears `+0x8`/`+0x20`/`+0x30` of `x21` and reads the "`p_inx`"/"`player_name`"... | C |
| `0x7000c69a30` | builds the "`batting_totals`" row, zeroing `+0x0`/`+0x18`/`+0x30`/`+0x38` of the output slots before the... | C |
| `0x7000c69b64` | duplicate of `0x7000c698f0`: the same batter-row filler, clearing `+0x8`/`+0x20`/`+0x30` of `x21` from "... | I |
| `0x7000c69ca4` | builds the "`pitching_totals`" row, clearing `+0x8`/`+0x20`/`+0x28` before the `p_inx`/`player_name` lo... | C |
| `0x7000c69dc8` | builds the two-line "`highlight`"/"`players`" table entry at `x0`, reading `x1 + 0x806` and tail-call... | C |
| `0x7000c69e20` | fills a team's batting and pitching stat tables from `team_name`/`team_id`, `batting_stats` and... | C |
| `0x7000c6a6dc` | virtual name getter: returns the pointer at `+0xde9`, which holds "`ol_GameHistory`" | C |
| `0x7000c6a6e8` | type_info-style getter for slot 10: builds a descriptor from `LD64[x9 + 0xf38]` and LD64[`x10 + 0x71`... | I |
| `0x7000c6a710` | iterates the vector at `+0x0` destroying its entries | I |
| `0x7000c6a7d0` | deleter stub: tail-calls free on `x0`, 5 lines and a 4-byte span | C |
| `0x7000c6a7d4` | string-vector grow: compares the capacity at `+0x18` with the requested `x3`, then reallocates and me... | I |
| `0x7000c6aa1c` | string-vector append: reserves `0x18`-byte elements, memmoves the tail and updates the `+0x18` elemen... | I |
| `0x7000c6ab7c` | getter: returns the vector's `+0x18` size field | I |
| `0x7000c6ab84` | constant getter returning the literal 2 | I |
| `0x7000c6ab8c` | destructor thunk: saves `x0` at `sp+0x8` and enters `f_7001541118` | I |
| `0x7000c6abb0` | virtual-call thunk: this = `LD64[x0 + 0x8]` + (`LD64[x0 + 0x18]` >> 1), then dispatches through the x... | I |
| `0x7000c6abcc` | clone helper: allocates `0x20` bytes, sets the vtable to `+0x608+0x10` and copies the `+0x8`/`+0x10` pair | I |
| `0x7000c6ac10` | equality operator: compares the `+0x8` pointer and the `+0x10` pair, returning 1 when both match | I |
| `0x7000c6ac50` | deleter stub for vtable `0x70021c4650`: tail-calls free | C |
| `0x7000c6ac54` | map insert: checks the capacity at `+0x18`, allocates `0x18`-byte nodes and tail-calls `f_700089b3c0` | I |
| `0x7000c6ace0` | dispatcher: bails out on null `x1` or a cleared `+0xc0`, otherwise musttails into the stored handler | I |
| `0x7000c6ad30` | getter: returns the container's `+0x18` count | I |
| `0x7000c6ad38` | constant getter returning 1 | I |
| `0x7000c6ad40` | two-step cleanup: calls `f_700088feb8` and then tail-calls `f_70008b8530` | I |
| `0x7000c6ad64` | virtual-call thunk: this from `+0x10`/`+0x20` adjusted by (`x9` >> 1), dispatched through `x4` | I |
| `0x7000c6ad80` | deleter stub for vtable `0x70021c46b8`: tail-calls free | C |
| `0x7000c6ad84` | grows a container: operator new and relinks the elements | I |
| `0x7000c6ae18` | dispatcher with the same 27-line shape as `0x7000c6ace0`, reached through vtable `0x70021c46b8` slot... | I |
| `0x7000c6ae68` | getter: returns the `+0x18` field of the vtable `0x70021c46b8` object | I |
| `0x7000c6ae70` | constant getter returning 6 | I |
| `0x7000c6ae78` | deleter stub for vtable `0x70021c46f8`: tail-calls free | C |
| `0x7000c6ae7c` | virtual-call thunk through the `x7` slot after adjusting this by (`x9` >> 1), with two trap sites | I |
| `0x7000c6aea0` | appends a log paragraph and refreshes the log view | I |
| `0x7000c6b010` | copies a log node and updates its sibling lists | I |
| `0x7000c6b2ec` | copies a `std::string` member with memmove and basic_string | I |
| `0x7000c6b430` | moves a vector into the node after an alignment check | I |
| `0x7000c6b598` | vector bounds-error path: advances `x0` by `0x4c0` and calls the length_error thrower `f_700000e650` | C |
| `0x7000c6b5b0` | moves a vector into the node through `f_7000c6b718` | I |
| `0x7000c6b718` | second `vector` bounds-error site: `+0x4c0`, `f_700000e650`, then tail-calls `f_7000c6b72c` | C |
| `0x7000c6b72c` | third `vector` bounds-error site with 3 callers: `+0x4c0`, `f_700000e650`, tail `f_7000c6b740` | C |
| `0x7000c6b740` | copies a log entry: string copy plus vector move | I |
| `0x7000c6b878` | fourth `vector` bounds-error site, reached from `f_7000c6b740`: `+0x4c0` then `f_700000e650` | C |
| `0x7000c6b890` | rebuilds the `0x60`-stride array at `+0x0`, moving entries | I |
| `0x7000c6bb30` | rebuilds a `0x60`-stride array through `f_7000c6b718` | I |
| `0x7000c6bdd0` | copies `ChallengeOptions` rows into the list | C |
| `0x7000c6bf4c` | looks up `CHALLENGETYPE`.`type` in the `ChallengeOptions` table and returns 1 when the row exists... | C |
| `0x7000c6c0c4` | checks the singleton's mode byte `+0x26` lies in 5..9 | I |
| `0x7000c6c120` | getter: returns the 32-bit field at `+0x9c` | I |
| `0x7000c6c128` | parses a base-10 string with strtol and stores it | I |
| `0x7000c6c168` | focus change onto an `OptionsTable` row taken from the 16-bit value at `sp-0x4`, logging "... | C |
| `0x7000c6c25c` | when the `+0xa6` flag is set, moves focus to `OptionsTable`/`ButtonTable` and logs "... | C |
| `0x7000c6c304` | returns byte `+0x30` of the singleton object | I |
| `0x7000c6c328` | accepts the `Challenge_Failed` dialog by calling the virtual method at `[x8 + 0x18]` and branching... | C |
| `0x7000c6c4c4` | calls `f_7000c705d8` with `x1` = 1 and returns 0 or 2 depending on its answer | I |
| `0x7000c6c548` | copies the 32-bit field at `+0xebc` into `ST32[x19 + 0x98]` and passes it to the challenge object at... | I |
| `0x7000c6c5f4` | returns true when `f_70009b7c94` and `f_70008f54b4` both succeed | I |
| `0x7000c6c624` | reads the resource list at `+0x408` and its first entry | I |
| `0x7000c6c730` | toggles byte `+0xa9` and walks the `+0x778` list | I |
| `0x7000c6c788` | getter: returns the byte flag at `+0xa6` | I |
| `0x7000c6c790` | parses a decimal argument with strtol and stores it | I |
| `0x7000c6c7e8` | returns 1 immediately | I |
| `0x7000c6c7f0` | virtual method returning the literal 1 | I |
| `0x7000c6c7f8` | iterates the `+0x408` list calling `f_70009b7c94` | I |
| `0x7000c6c9a8` | posts a `0x1c`-code message through `f_7000abd38c` and returns 2 | I |
| `0x7000c6ca10` | handles the "`ddTournaments`" challenge: memcmp of the 0xd-byte key at `x1 + 0x729`, then the tourn... | C |
| `0x7000c6cf68` | returns byte `+0x418` of the object from `f_70008dc780` | I |
| `0x7000c6cf80` | reads the `StadiumSelect` widget and stores its resulting flag into `ST8[x19 + 0xac]` | C |
| `0x7000c6d00c` | rebuilds the "`TABLE::VoiceChat`" table: seeds `f_7000c9e1a0` with `0x1f` and fills the rows | C |
| `0x7000c6d1b0` | forwarder into the `CHALLENGE_OPTION_COUNT` vtable method `f_7000c6d1c0` | C |
| `0x7000c6d1c0` | initialises the challenge-option panel at `+0x9b8` with layout constants and registers the... | C |
| `0x7000c6d63c` | queries the "`LIFETIME`" leaderboard for one `acct_id`/`lb_type`, branching on the `+0xa0` mode fie... | C |
| `0x7000c6d814` | fills the `MY_CH_LG_STATS` and `OPP_CH_LG_STATS` rows from a `team`/league `leaderboard` query | C |
| `0x7000c6d930` | builds the `GAME_OPTIONS` list from `league_settings` rows (`setting`, `display_name`,... | C |
| `0x7000c6e178` | fills the `platform_username` at `+0x178` of `x19` from the `player`/`platform_id` query and returns 0 | C |
| `0x7000c6e21c` | runs the Tournament Advance path (`f_7000c6fef0`) when the `+0xa5` flag is set, else tails `f_7000c700a0` | C |
| `0x7000c6e2e8` | constructor: installs vtable `+0x3d0`, clears `+0x98`..`+0xb0` | I |
| `0x7000c6e398` | sets the byte flag at `+0x111` to 1 | I |
| `0x7000c6e3a4` | destructor: frees the `+0x188` vector when `+0x178` is set | I |
| `0x7000c6e500` | rebuilds the stat rows from the vector at `+0x20` | I |
| `0x7000c6e658` | deleting destructor: runs `f_7000c6e3a4` then frees this | I |
| `0x7000c6e680` | stat-panel draw slot 6: clears the `+0xcd8` flag and walks the stat table head loaded from `+0xa98` | C |
| `0x7000c6e8a0` | counts rows by `0xaa` stride then calls `f_7000c71af0` | I |
| `0x7000c6e980` | frees the `+0x20` range and rebuilds the stat rows | I |
| `0x7000c6eb48` | stat-panel slot 7: calls `f_7000c6e980` on `+0xe0` and walks the `+0xa98` rows with the column lookups | C |
| `0x7000c6ecfc` | the big stat-panel draw method: emits the "`icon_theshow_logo`" image plus the MY_CH_/OPP_CH_ col... | C |
| `0x7000c6f470` | fills the `GAME_OPTION` map from the `ChallengeOptions` table at `+0xf2a` and returns its entry cou... | C |
| `0x7000c6f530` | looks up `GAME_OPTION`[index].`NAME`, reporting "option index out of range" for a bad index | C |
| `0x7000c6f644` | looks up `GAME_OPTION`[index].`VALUE` with the same bounds check and "option index out of range"... | C |
| `0x7000c6f7d0` | builds the "`COLUMN[%d].DISPLAY_NAME`" key for `MY_CH_STAT_COLS` and copies the looked-up name | C |
| `0x7000c6f914` | writes the `0x3002` tag at `x19` and fills the `MY_CH_STAT_DATA` row from `COLUMN[%d].NAME` /... | C |
| `0x7000c6fa64` | reads the `"nameplate_equipped_lg"` of `UniversalProfileState` into the sub-object at `+0x160` | C |
| `0x7000c6fb2c` | second copy of the same nameplate lookup: `UniversalProfileState` `+0xce` into the object at `+0x160` | C |
| `0x7000c6fbf4` | opponent-team twin of `0x7000c6f7d0`: builds "`COLUMN[%d].DISPLAY_NAME`" for `OPP_CH_STAT_COLS` | C |
| `0x7000c6fd38` | opponent-team twin of `0x7000c6f914`: `0x3002` tag, then `OPP_CH_STAT_DATA` from `OPP_CH_LG_STATS` | C |
| `0x7000c6fe88` | returns the pointer at `+0x38` of the singleton object | I |
| `0x7000c6feac` | clears a pointer then walks `+0x318` from `f_70008dc780` | I |
| `0x7000c6fef0` | Tournament Advance handler: branches on the `+0x2c0` mode being 6 and logs "... | C |
| `0x7000c700a0` | Ready Advance handler: drives the ready toggles through `f_7000c707b4`/`f_7000c70934` and then checks... | C |
| `0x7000c70200` | finds the singleton at `+0x350` and copies the invite data | I |
| `0x7000c702bc` | Game Boot Invite: builds the Diamond Dynasty co-op invite dialog through `f_700092c450`/`f_700092c5c0` | C |
| `0x7000c705d0` | clears the byte flag at `+0xa4` | I |
| `0x7000c705d8` | toggles voice chat, logging "`Enabling voice chat`" or "`friendInfo null, disabling voice chat`"... | C |
| `0x7000c707b4` | sets the local ready toggle: logs "`Challenge Lobby: %s Ready Toggle - %lu`" and flips... | C |
| `0x7000c70934` | challenger-side ready toggle: same ready log line, flipping Ready_Challenger_ON/OFF | C |
| `0x7000c70a64` | both-parties-ready check: tests the lobby byte at `+0x30` and logs "... | C |
| `0x7000c70b50` | parses a text record with memchr and strtol into fields | I |
| `0x7000c70dbc` | builds the `COLUMN` display name for a table row | I |
| `0x7000c70f00` | stores a port with htons and rebuilds rows via `f_7000c71af0` | I |
| `0x7000c71078` | virtual name getter: returns the pointer at `+0x553`, which holds "`ol_ChallengeLobby`" | C |
| `0x7000c71084` | type_info-style getter for slot 10, storing `LD64[x9 + 0x410]` and `LD64[x10 + 0x718]` + `0x10` into `x8` | I |
| `0x7000c710a8` | deleter stub: tail-calls free, 4-byte body | C |
| `0x7000c710ac` | map insert: capacity check at `+0x18`, `0x18`-byte nodes, tail-call to `f_700089b3c0` | I |
| `0x7000c71138` | dispatcher: returns early for null `x1` or a cleared `+0xc0`, otherwise musttails into the stored han... | I |
| `0x7000c71188` | getter: returns the `+0x18` element count of the vtable `0x70021c4ac0` container | I |
| `0x7000c71190` | constant getter returning 1 for vtable `0x70021c4ac0` slot 5 | I |
| `0x7000c71198` | cleanup thunk: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c711bc` | virtual-call thunk through `x4` after adjusting this from `+0x10`/`+0x20` by (`x9` >> 1) | I |
| `0x7000c711d8` | deleter stub for vtable `0x70021c4b28`: tail-calls free | C |
| `0x7000c711dc` | grows a container: capacity check at `+0x18`, operator new | I |
| `0x7000c71270` | dispatcher behind `f_700089bee0`: guards null `x1` and `+0xc0`, then musttails into the handler | I |
| `0x7000c712c0` | getter: returns the `+0x18` field of the vtable `0x70021c4b28` object | I |
| `0x7000c712c8` | constant getter returning 6 for vtable `0x70021c4b28` slot 5 | I |
| `0x7000c712d0` | deleter stub for vtable `0x70021c4b68`: tail-calls free | C |
| `0x7000c712d4` | virtual-call thunk through the `x7` slot after adjusting this by (`x9` >> 1) | I |
| `0x7000c712f0` | deleter stub for vtable `0x70021c4b90`: tail-calls free | C |
| `0x7000c712f4` | string-vector grow: compares the `+0x18` capacity with `x3` and reallocates the string elements with... | I |
| `0x7000c7153c` | string-vector append: reserves a `0x18`-byte element, memmoves and stores the new `+0x18` size | I |
| `0x7000c7169c` | getter: returns the `+0x18` size of the string vector | I |
| `0x7000c716a4` | constant getter returning 2 for the string-vector vtable | I |
| `0x7000c716ac` | destructor thunk: saves `x0` at `sp+0x8` and enters `f_7001541118` | I |
| `0x7000c716d0` | virtual-call thunk: this = `LD64[x0 + 0x8]` + (`LD64[x0 + 0x18]` >> 1), dispatched through `x4` | I |
| `0x7000c716ec` | clone helper: allocates `0x20` bytes and points the copy's vtable at `+0xbc0+0x10` | I |
| `0x7000c71730` | equality operator comparing the `+0x8` pointer and the `+0x10` pair, returning 1 when equal | I |
| `0x7000c71770` | deleter stub for vtable `0x70021c4c08`: tail-calls free | C |
| `0x7000c71774` | insert of a `0x20`-byte node built from `LD64[x1 + 0xc0]`, tail-calling `f_700089ae80` | I |
| `0x7000c717dc` | indexed element access at (`x3` << 4) passed to `f_700089b160` | I |
| `0x7000c7182c` | getter: returns the `+0x18` element count | I |
| `0x7000c71834` | constant getter returning 3 | I |
| `0x7000c7183c` | thunk that tail-calls `f_70008b8530` | I |
| `0x7000c71840` | virtual-call thunk dispatching through the `x1` slot after adjusting this | I |
| `0x7000c7185c` | equality operator with reversed operands: compares `+0x8` and the `+0x10` pair | I |
| `0x7000c7189c` | destructor thunk saving `x0` at `sp+0x8` and entering `f_7001541118` | I |
| `0x7000c718c0` | virtual-call thunk dispatching through the `x2` slot | I |
| `0x7000c718dc` | clone helper: allocates `0x20` bytes with the vtable at `+0xc68+0x10` | I |
| `0x7000c71920` | equality operator on the `+0x8` pointer and the `+0x10` pair | I |
| `0x7000c71960` | destructor thunk into `f_7001541118` | I |
| `0x7000c71984` | virtual-call thunk through `x2` for vtable `0x70021c4cb0` | I |
| `0x7000c719a0` | clone helper allocating `0x20` bytes with the vtable at `+0xca0+0x10` | I |
| `0x7000c719e4` | equality operator on `+0x8` and the `+0x10` pair of the `+0xca0` vtable object | I |
| `0x7000c71a24` | destructor thunk into `f_7001541118` for vtable `0x70021c4ce8` | I |
| `0x7000c71a48` | virtual-call thunk through `x2` for vtable `0x70021c4ce8` | I |
| `0x7000c71a64` | clone helper allocating `0x20` bytes with the vtable at `+0xcd8+0x10` | I |
| `0x7000c71aa8` | equality operator on `+0x8` and the `+0x10` pair, with two trap sites after the compare | I |
| `0x7000c71af0` | inserts a `0xaa`-stride row at `+0x20`, moving elements | I |
| `0x7000c72080` | moves elements and releases them, memmove over the range | I |
| `0x7000c72210` | copies a `0x58`-stride element with memmove | I |
| `0x7000c723b0` | one-line forwarder into `f_7000c723c0` | I |
| `0x7000c723c0` | one-line forwarder into `f_7000c723d0` | I |
| `0x7000c723d0` | forwarder into the `NUM_PLAYERS_SEL_LIST` vtable method `f_7000c723e0` | C |
| `0x7000c723e0` | builds the home-run-derby player list: `HRD_PLR`/`NUM_DERBY_PLRS`/`TEAM_INX` rows, ending in a ta... | C |
| `0x7000c72620` | initialises the `SCREAM` audio nodes and branches on argument `x2` | I |
| `0x7000c727d8` | counts non-null entries at `+0xa80` then tail-calls `f_70007e10f0` | I |
| `0x7000c72834` | `BatterSelect` base cleanup thunk: tail-calls `f_70007e10f0`, reached from four destructor paths | C |
| `0x7000c72840` | reads the saved lineup counts and applies them | I |
| `0x7000c729c0` | clears the five slots at `+0x760` and relinks them | I |
| `0x7000c72ac4` | handles the "`HRD_PLAYERS_SCROLLER_LEFT`" event and scrolls the derby player list | C |
| `0x7000c72d90` | `PlayerCardPrevPlayer`/`NextPlayer` handler: accepts values 0..7 and drives the `PlayerCard` widget | C |
| `0x7000c72df4` | counts the occupied lineup slots at `+0xa80` | I |
| `0x7000c72fa0` | walks the "`Schedule`" table through `LD64[x26 + 0x760]` and builds the schedule list with the f_70... | C |
| `0x7000c732b8` | finds the first empty slot in the `+0x760` table | I |
| `0x7000c73464` | validates a player index below 8 and applies it | I |
| `0x7000c73548` | clears the four lineup slots at `+0xa80` | I |
| `0x7000c73564` | returns the `DWORD` at table `+0x770` indexed by the argument | I |
| `0x7000c7358c` | returns the `DWORD` at table `+0x768` indexed by the argument | I |
| `0x7000c735b4` | returns the `DWORD` at table `+0x778` indexed by the argument | I |
| `0x7000c735dc` | sets the byte flag at `+0x21c` to 1 and returns 0 | I |
| `0x7000c735ec` | roster name search for the "`Jeff`"/"`Bagwell`" pair: atoi on the id plus the `f_700185bf60`/f_7001... | C |
| `0x7000c73a80` | qsorts the lineup and resets the counter at `+0x210` | I |
| `0x7000c73c44` | `PlayerCardPrevPlayer` handler: compares the event value with the index at `+0x210` and moves the pla... | C |
| `0x7000c73cb0` | clears byte `+0x21c` and validates through `f_700088e520` | I |
| `0x7000c73cf4` | `HitZone` handler: maps the event value against the `+0x210` index and calls `f_7000480db0` | C |
| `0x7000c73dec` | handles the "`HRD_PLAYER_SCROLLER`" event and applies the scroll through `f_700089de28` | C |
| `0x7000c73e78` | parses an integer and adds it to the counter at `+0x214` | I |
| `0x7000c73ed4` | checks `+0x98` against the array at `+0xa80`[`+0x214`] | I |
| `0x7000c73f08` | parses an index below 8 and advances `+0x214` up to 3 | I |
| `0x7000c73f9c` | getter: returns the `+0x214` index plus one, or 0 once it reaches 3 | I |
| `0x7000c73fac` | maps state `+0x214` (0,1,2) to codes 6 or 7 | I |
| `0x7000c740a0` | parses an integer into `+0x218` and compares it with `0x22` | I |
| `0x7000c740f0` | draws the hrd_BatterSelect list: calls `f_7000df0e34` and fills up to `x2` rows | C |
| `0x7000c74380` | constructor: clears `0x168` bytes at `+0xa0`, sets `+0x218` | I |
| `0x7000c74440` | deleting destructor: runs `f_7000c72834` then frees this | I |
| `0x7000c74464` | resets the screen state and switches the input mode on | C |
| `0x7000c744f4` | clears the supported pad style through `nn::hid::SetSupportedNpadStyleSet` | C |
| `0x7000c74528` | resets the lineup table then refreshes the Schedule screen | C |
| `0x7000c74544` | reads a 16-bit value via `f_70008bbd80` and clears `+0x9c` | I |
| `0x7000c745c4` | clears the byte at `+0x9c` and returns 0 | I |
| `0x7000c745d0` | parses a decimal argument into the byte at `+0x9c` | I |
| `0x7000c74624` | `StadiumSelect` handler: reads the widget value and applies it to the lineup before `f_7000c8ae70`'s... | C |
| `0x7000c746b8` | draws the Lineup list, formatting each row's rating with snprintf and "`%.1f`" | C |
| `0x7000c74a0c` | constructor: base init, clears the four pairs at `+0x760` | I |
| `0x7000c74ab0` | deleting destructor: runs `f_7000c72834` then frees this | I |
| `0x7000c74ad4` | virtual name getter: returns the pointer at `+0x2c`, which holds "`BatterSelect`" | C |
| `0x7000c74ae0` | type_info-style getter for slot 10 using `LD64[x9 + 0x7b8]` and `LD64[x10 + 0x718]` + `0x10` | I |
| `0x7000c74b04` | virtual name getter: returns the pointer at `+0xbcf`, which holds "`Lineup`" | C |
| `0x7000c74b10` | type_info-style getter for the Lineup vtable, using `LD64[x9 + 0x7c0]` | I |
| `0x7000c74b34` | deleter stub for vtable `0x70021c5018`: tail-calls free | C |
| `0x7000c74b38` | map insert: capacity check at `+0x18`, `0x18`-byte nodes, tail-call `f_700089b3c0` | I |
| `0x7000c74bc4` | dispatcher: guards null `x1` and `+0xc0`, then musttails into the stored handler | I |
| `0x7000c74c14` | getter: returns the `+0x18` field of the vtable `0x70021c5018` container | I |
| `0x7000c74c1c` | constant getter returning 1 for vtable `0x70021c5018` slot 5 | I |
| `0x7000c74c24` | cleanup thunk: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c74c48` | virtual-call thunk through `x4` after adjusting this from `+0x10`/`+0x20` | I |
| `0x7000c74c64` | deleter stub for vtable `0x70021c5080`: tail-calls free | C |
| `0x7000c74c68` | second copy of the map insert: capacity check at `+0x18` then tail `f_700089b3c0` | I |
| `0x7000c74cf4` | dispatcher behind `f_700089b6b0`: guards null `x1`/`+0xc0` then musttails the handler | I |
| `0x7000c74d44` | getter: returns the `+0x18` element count of vtable `0x70021c5080`'s container | I |
| `0x7000c74d4c` | constant getter returning 1 for vtable `0x70021c5080` slot 5 | I |
| `0x7000c74d54` | cleanup thunk: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000c74d78` | virtual-call thunk through `x4`, 16 lines with three trap sites | I |
| `0x7000c74da0` | builds the `LoadingScreenTips`/`TipsTab` widget tree, fetching the screen set and the tips list | C |
| `0x7000c75200` | runs the four-phase state machine at `+0x1dc` | I |
| `0x7000c754f4` | picks the "`loadscreens_background`" then the `DynamicLoadingScreens` path, clearing the `+0x1e4` flag | C |
| `0x7000c75614` | background-free twin of `0x7000c754f4`: clears `+0x1e4` and calls `f_7000c76c00` for... | C |
| `0x7000c756d0` | checks the mode query with id 13 against value 6 | I |
| `0x7000c75748` | notifies `f_7000539920` and returns 2 when `+0x1d4` differs | I |
| `0x7000c75794` | parses an argument into `+0x1d8` based on state `+0x1d4` | I |
| `0x7000c75824` | loads the selected player's data and copies it in | I |
| `0x7000c75a30` | returns 2 when the object at `+0x140` has `+0x58c0` set | I |
| `0x7000c75a8c` | starts a movie from the `CROSS` Movies path with a formatted name | C |
| `0x7000c75b80` | forwarder into the `CAN_CYCLE_LOADING_SCREENS` vtable method `f_7000c75b90` | C |
| `0x7000c75b90` | initialises the loading-screen widget at `+0xf64` and registers `CAN_CYCLE_LOADING_SCREENS`/... | C |
| `0x7000c75e6c` | draws up to `x2` `LoadingScreens` rows, returning immediately when the count is zero or less | C |
| `0x7000c76160` | reads the pitching-matchup mode and two values | I |
| `0x7000c76250` | constructor: base init, clears `+0x98` through `+0x1e4` | I |
| `0x7000c762f0` | destructor: frees the tree at `+0xa0`, tail-calls base dtor | I |
| `0x7000c76328` | deleting destructor: runs `f_7000c762f0` then frees this | I |
| `0x7000c76350` | `LoadingScreens` slot 6: raises the `+0xdd8` flag on the screen set returned by `f_7000891edc` | C |
| `0x7000c76454` | `LoadingScreens` slot 7: sets the `+0xdd8` byte, updates the screen set, then clears it again | C |
| `0x7000c764bc` | empty function, 5 lines: prologue and return only; one caller at `0x7000bb5ffc` | I |
| `0x7000c764c0` | empty stub, 5 lines: returns immediately; one caller at `0x7000bb68d4` | I |
| `0x7000c764c4` | launches a game from the `LaunchGame` handler: allocates a `0x98`-byte object and wires the... | C |
| `0x7000c769f8` | clears state `+0x1dc` and six fields from `+0xb0` | I |
| `0x7000c76a34` | parses the game-mode string ("`Normal`"/"`Training`"/"`OnlineFake`") with strcasecmp and sets the... | C |
| `0x7000c76c00` | resolves the "`DynamicLoadingScreens`" path, splitting it with strchr while the `+0x1d4` count is a... | C |
| `0x7000c76cf8` | virtual name getter: returns the pointer at `+0xe42`, which holds "`LoadingScreens`" | C |
| `0x7000c76d04` | type_info-style getter using `LD64[x9 + 0x818]` and `LD64[x10 + 0x718]` + `0x10` | I |
| `0x7000c76d28` | deleter stub for vtable `0x70021c5240`: tail-calls free | C |
| `0x7000c76d2c` | map insert: capacity check at `+0x18` then tail `f_700089b3c0` | I |
| `0x7000c76db8` | dispatcher: guards null `x1` and `+0xc0`, then musttails into the stored handler | I |
| `0x7000c76e08` | getter: returns the container's `+0x18` element count | I |
| `0x7000c76e10` | constant getter returning 1 for vtable `0x70021c5240` slot 5 | I |
| `0x7000c76e18` | recursively frees both children of the tree via `f_70008b8530` | I |
| `0x7000c76e60` | forwarder into the `TEAM_RECORD` vtable method `f_7000c76e70` | C |
| `0x7000c76e70` | initialises the `TEAM_RECORD`/`STARTER` widget at `+0x70` with layout constants and a `STARTER` row... | C |
| `0x7000c76ff8` | draws the `PitchingMatchup` list, using the "2500+" label from `f_7000cd49ac` | C |
| `0x7000c77120` | constructor of `GriffeyMode_PitchingMatchup`: calls `f_7000cd55dc` and zeroes the `+0x1c0`/`+0x1d0` sub... | C |
| `0x7000c771c0` | allocates a `0x20`-byte node holding the `+0x4d8` string | I |
| `0x7000c772d8` | gathers roster data from `+0xda0` for the screen | I |
| `0x7000c774c8` | formats the pitcher's record as "`%d-%d`" with snprintf for the `PitchingMatchup` widget | C |
| `0x7000c775c8` | deleting destructor: runs `f_7000cbf328` then frees this | I |
| `0x7000c775ec` | virtual name getter: returns the pointer at `+0x412`, which holds "`PitchingMatchup`" | C |
| `0x7000c775f8` | type_info-style getter for the `PitchingMatchup` vtable using `LD64[x9 + 0x4e0]` | I |
| `0x7000c7761c` | vtable slot 11: returns 0 | I |
| `0x7000c77624` | vtable `0x70021c52f8` slot 1: 4-byte trampoline that tail-calls `f_70008b8530` | I |
| `0x7000c77628` | slot 2 adjustor thunk: derives `x0` from `LD64[x0+0x8]` plus half of `LD64[x0+0x18]` and musttail-dispa... | I |
| `0x7000c77644` | two-field equality helper for `0x18`-byte records: equal `+0x8` words and equal `+0x10` pairs yield 1 | I |
| `0x7000c77684` | factory for the "`PlayoffBracket`" widget: calls `f_7000c56690` and stores `x8+0x340` as the vtable a... | C |
| `0x7000c776f0` | allocates a `0x20`-byte node holding the `+0x5e0` string | I |
| `0x7000c77810` | loops `0x17` team rows then tail-calls `f_7000c566cc` | I |
| `0x7000c778cc` | slot 0 of the `PlayoffBracket` vtable `0x70021c5340`: tail-calls `f_7000c566cc` | I |
| `0x7000c778d0` | deleting destructor: runs `f_7000c778cc` then frees this | I |
| `0x7000c778f4` | returns the class name at `+0x396`: "`PlayoffBracket`" | C |
| `0x7000c77900` | writes a 3-word record at `x8`: pointer from `+0x5e8` and the string at `LD64[x10+0x718]+0x10` | I |
| `0x7000c77924` | deleting-destructor slot 1 of vtable `0x70021c53a8`: tail-calls free | C |
| `0x7000c77928` | list insert for vtable `0x70021c53a8`: guards the `+0x18` count, takes the `+0x10` base, tail-calls f_7... | I |
| `0x7000c779b4` | virtual dispatch helper: skips when `x1` or its `+0xc0` word is null, else musttail through the table... | I |
| `0x7000c77a04` | getter: returns `LD64[x0 + 0x18]` | I |
| `0x7000c77a0c` | constant getter: returns 0x1 regardless of the object | I |
| `0x7000c77a14` | teardown slot of vtable `0x70021c53e8`: calls `f_700088feb8`, then tail-calls `f_70008b8530` | I |
| `0x7000c77a38` | slot 2 adjustor thunk of vtable `0x70021c53e8`: dispatches the `x4` slot after the `+0x20` half-offset | I |
| `0x7000c77a54` | slot 1 of vtable `0x70021c5410`: bare 4-byte tail-call to `f_70008b8530` | I |
| `0x7000c77a58` | slot 2 adjustor thunk of vtable `0x70021c5410`: dispatches the `x1` slot through the adjusted `x0` | I |
| `0x7000c77a74` | equality helper for the `0x70021c5410` family: compares the `+0x8` word and the `+0x10` pair | I |
| `0x7000c77ab4` | 16-byte forwarder with no vtable that tail-calls `f_7000c727d8` | I |
| `0x7000c77ab8` | constructor: builds on `f_7000c74a0c`, installs vtable `+0x448` | I |
| `0x7000c77ae8` | slot 0 of the `HomeRunDerbyLineup` vtable `0x70021c5458`: tail-calls `f_7000c72834` | C |
| `0x7000c77aec` | deleting destructor: runs `f_7000c77ae8` then frees this | I |
| `0x7000c77b10` | returns the name string at `+0x898`: "`HomeRunDerbyLineup`" | C |
| `0x7000c77b1c` | writes a 3-word record at `x8` from the `+0x980` pointer and the `+0x718` string base | I |
| `0x7000c77b40` | deleting destructor slot 1 of vtable `0x70021c54c0`: tail-calls free | C |
| `0x7000c77b44` | insert path for the `0x70021c54c0` record list: `+0x18` count guard, base `+0x10`, tail `f_700089b3c0` | I |
| `0x7000c77bd0` | dispatch helper for vtable `0x70021c54c0`: null-checks `x1` and `x1+0xc0` before the musttail call | I |
| `0x7000c77c20` | getter for the `0x70021c54c0` object: returns `LD64[x0 + 0x18]` | I |
| `0x7000c77c28` | constant getter for slot 5: returns 0x1 | I |
| `0x7000c77c30` | slot 1 of vtable `0x70021c5500`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c77c54` | slot 2 adjustor thunk of vtable `0x70021c5500`: dispatches the `x4` slot | I |
| `0x7000c77c70` | 16-byte forwarder to `f_7000c77c80`, the "DUMMY" entry binder | C |
| `0x7000c77c80` | binds the "`DUMMY`" record (string base`+0x7ec`, flag at `+0x16`) as `0x20` bytes at `x0+0x160`, then tai... | C |
| `0x7000c77cb8` | COWLoading slot 8 row build: copies the 32-bit key at `x1` and calls `f_7000df0aa0`/`f_7000df0c00`/f_70... | I |
| `0x7000c77d5c` | constructor: installs vtable `+0x518` and hooks the `+0xc48` event | I |
| `0x7000c77dc0` | allocates a `0x20`-byte node holding the `+0xc50` string | I |
| `0x7000c77ed8` | advances the day: checks `+0x6e4` then calls `f_700181a81c` | I |
| `0x7000c77f88` | slot 0 of vtable `0x70021c5528`: 4-byte tail-call into `f_7000ae4b58` | I |
| `0x7000c77f8c` | deleting destructor: runs `f_7000c77f88` then frees this | I |
| `0x7000c77fb0` | slot 6 of vtable `0x70021c5528`: tail-calls the refresh routine `f_70007df4cc` | I |
| `0x7000c77fb4` | returns the name at `+0x1cf`: "`COWLoading`" | C |
| `0x7000c77fc0` | writes a 3-word record at `x8` from the `+0xc58` pointer and the `+0x718` string base | I |
| `0x7000c77fe4` | slot 1 of vtable `0x70021c5590`: tail-calls `f_70008b8530` | I |
| `0x7000c77fe8` | slot 2 adjustor thunk of vtable `0x70021c5590`: dispatches the `x1` slot | I |
| `0x7000c78004` | two-field equality for the `0x70021c5590` records (`+0x8` word, `+0x10` pair) with 3 unreachable trap s... | I |
| `0x7000c78050` | 16-byte forwarder to `f_7000c78060`, the `"OPP_TEAM_INX"` binder | C |
| `0x7000c78060` | binds "`OPP_TEAM_INX`" (base`+0xa3e`) as a `0x20`-byte record at `x0+0x190`, then tail-calls `f_7000df0950` | C |
| `0x7000c78098` | constructor: installs vtable from the table at `+0x5b0` | I |
| `0x7000c780c8` | slot 0 of the ls_CareerScoutingReport vtable `0x70021c55c0`: tail-calls `f_70007e10f0` | C |
| `0x7000c780cc` | deleting destructor: runs `f_7000c780c8` then frees this | I |
| `0x7000c780f0` | ls_CareerScoutingReport slot 8: zero-clears with `f_7000df0e34` then fills the row for `x2` via f_700... | I |
| `0x7000c781b0` | slot 6: refresh with `f_70007df4cc`, then format the `"%d-%d"` pair via `f_700047af10` when `f_700047ac0`... | C |
| `0x7000c781e8` | returns the name at `+0x8e1`: "`ls_CareerScoutingReport`" | C |
| `0x7000c781f4` | 3-word record at `x8` built from the `+0x4e0` pointer; 2 unreachable trap sites | I |
| `0x7000c78220` | 16-byte forwarder to `f_7000c78230`, which builds the "DESCRIPTION" table | C |
| `0x7000c78230` | builds the scorebug binding table at `x0+0x580`: layout doubles at `+0x54`/`+0x64` plus "`NAME`"/"... | C |
| `0x7000c78738` | matches the requested key against "`first`"/"`second`"/"`third`" with strcmp and returns a bit ta... | C |
| `0x7000c78824` | adds `0x2d6b` to field `+0x8` of the object at `+0xfd0` | I |
| `0x7000c78874` | decodes an image with libwebp from the string at `+0xa0` | I |
| `0x7000c78980` | `MomentsLoading` slot 8 table build: 683 elided ops fill the "`moment_arena_logo`" entries and call... | C |
| `0x7000c79450` | constructor: installs vtable `+0x658`, clears `+0x98`..`+0xb0` | I |
| `0x7000c79490` | destructor: frees `+0xb0` when `+0xa0` is set, base dtor last | I |
| `0x7000c794ec` | deleting destructor: runs `f_7000c79490` then frees this | I |
| `0x7000c79510` | slot 6 refresh: zeroes `+0x98` then rebuilds the mode entries "`ASYNCMATCH`"/"`CAPSULES`"/"... | C |
| `0x7000c79d2c` | slot 7 stub: no-op check then tail-calls `f_70008ba5e0` | I |
| `0x7000c79d40` | returns the name at `+0xd7f`: "`MomentsLoading`" | C |
| `0x7000c79d4c` | writes a 3-word record at `x8` from the `+0xa10` pointer and the `+0x718` string base | I |
| `0x7000c79d70` | deleting destructor slot 1 of vtable `0x70021c56d0`: tail-calls free | C |
| `0x7000c79d74` | list insert for vtable `0x70021c56d0`: `+0x18` count guard, base `+0x10`, tail `f_700089b3c0` | I |
| `0x7000c79e00` | dispatch helper for vtable `0x70021c56d0`: returns early on null `x1` or null `+0xc0`, else musttail | I |
| `0x7000c79e50` | getter for the `0x70021c56d0` object: returns `LD64[x0 + 0x18]` | I |
| `0x7000c79e58` | constant getter for slot 5: returns 0x1 | I |
| `0x7000c79e60` | slot 1 of vtable `0x70021c5710`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c79e84` | slot 2 adjustor thunk of vtable `0x70021c5710`: dispatches the `x4` slot | I |
| `0x7000c79ea0` | deleting destructor slot 1 of vtable `0x70021c5738`: tail-calls free | C |
| `0x7000c79ea4` | append for vtable `0x70021c5738`: `+0x18` count guard, element size `0x20`, `+0xc0` value, tail `f_700089ae80` | I |
| `0x7000c79f0c` | reads the 16-byte element `x3` of the `+0x10`/`+0x18` array and calls `f_700089b160` with the `+0xa20` field | I |
| `0x7000c79f5c` | getter for the `0x70021c5738` object: returns `LD64[x0 + 0x18]` | I |
| `0x7000c79f64` | constant getter: returns 0x3 (slot 5 of vtable `0x70021c5738`) | I |
| `0x7000c79f6c` | slot 1 of vtable `0x70021c5778`: tail-calls `f_70008b8530` | I |
| `0x7000c79f70` | slot 2 adjustor thunk of vtable `0x70021c5778`: dispatches the `x1` slot | I |
| `0x7000c79f8c` | equality helper for the `0x70021c5778` records: the `+0x8` word and the `+0x10` pair must match | I |
| `0x7000c79fcc` | constructor: installs vtable from the table at `+0x798` | I |
| `0x7000c79ffc` | slot 6 of the `RttsAmateurGame` vtable `0x70021c57a8`: tail-calls the refresh routine `f_70007df4cc` | C |
| `0x7000c7a000` | slot 7 of the `RttsAmateurGame` vtable `0x70021c57a8`: tail-calls `f_70007df4d0` | C |
| `0x7000c7a004` | deleting destructor: base dtor `f_70007e10f0` then frees this | I |
| `0x7000c7a028` | returns the name at `+0xdae`: "`RttsAmateurGame`" | C |
| `0x7000c7a034` | writes a 3-word record at `x8` from the `+0xd78` pointer and the `+0x718` string base | I |
| `0x7000c7a058` | constructor: installs vtable from the table at `+0x800` | I |
| `0x7000c7a088` | slot 6 of the `RttsCombineMode` vtable `0x70021c5810`: tail-calls `f_70007df4cc` | C |
| `0x7000c7a08c` | slot 7 of the `RttsCombineMode` vtable `0x70021c5810`: tail-calls `f_70007df4d0` | C |
| `0x7000c7a090` | deleting destructor: base dtor `f_70007e10f0` then frees this | I |
| `0x7000c7a0b4` | returns the name at `+0x800`: "`RttsCombineMode`" | C |
| `0x7000c7a0c0` | writes a 3-word record at `x8` from the `+0xd88` pointer and the `+0x718` string base | I |
| `0x7000c7a0e4` | constructor: installs vtable from the table at `+0x868` | I |
| `0x7000c7a114` | slot 0 of the Jeter_Loading vtable `0x70021c5878`: tail-calls `f_70007e10f0` | C |
| `0x7000c7a118` | deleting destructor: runs `f_7000c7a114` then frees this | I |
| `0x7000c7a13c` | slot 6 of the Jeter_Loading vtable `0x70021c5878`: tail-calls `f_70007df4cc` | C |
| `0x7000c7a140` | slot 7 of the Jeter_Loading vtable `0x70021c5878`: tail-calls `f_70007df4d0` | C |
| `0x7000c7a144` | returns the name at `+0xc6b`: "`Jeter_Loading`" | C |
| `0x7000c7a150` | 3-word record at `x8` built from the `+0x190` pointer; 3 unreachable trap sites | I |
| `0x7000c7a180` | 16-byte forwarder to `f_7000c7a190`, which binds the `"HOME_TEAM_TEXTURE"` entry | C |
| `0x7000c7a190` | binds "`HOME_TEAM_TEXTURE`"/"`AWAY_TEAM_TEXTURE`" images at `x0+0x6a8` with layout constants, then... | C |
| `0x7000c7a318` | constructor: base ctor `f_70007e0f90`, clears `+0x98`, sets `+0xa8`=2 | I |
| `0x7000c7a35c` | slot 0 of the DiamondDynasty_IN vtable `0x70021c58e0`: tail-calls `f_70007e10f0` | C |
| `0x7000c7a360` | destructor: calls `f_7000c7a35c` then frees the object | I |
| `0x7000c7a384` | DiamondDynasty_IN slot 6: zeroes `+0x98`, stores a handle at `+0xa4` and rebuilds the "... | C |
| `0x7000c7a548` | big update: reads `+0xb8` and `+0xd00`, allocates via memory pool | I |
| `0x7000c7a66c` | caches the arena team logos: logs "`Caching home logo`"/"`Caching away logo`" and fills "... | C |
| `0x7000c7a8f0` | returns the name at `+0x75b`: "`DiamondDynasty_IN`" | C |
| `0x7000c7a8fc` | writes a 3-word record at `x8` from the `+0x4c8` pointer and the `+0x718` string base | I |
| `0x7000c7a920` | 16-byte forwarder to `f_7000c7a930`, which binds the `"RTTS_PLAYER_IDX"` records | C |
| `0x7000c7a930` | binds the RTTS boost fields ("`PLAYERS`"/"`RTTS_PLAYER_IDX`"/"`PLAYER_REL_LVL`"/"`NUM_BOOSTS`") a... | C |
| `0x7000c7ac40` | `RttsRelationshipsBoosts` slot 8: clears with `f_7000df0e34` then fills the boost rows via `f_700066cd`... | I |
| `0x7000c7ae98` | factory for the `RttsRelationshipsBoosts` widget: calls `f_70007e0f90` and stores `x8+0x948` as the v... | C |
| `0x7000c7af00` | allocates `0x20` bytes via `f_70008b84b0`, stores two pointers at `+0x10` | I |
| `0x7000c7b020` | checks `f_700066cdf0` result, reads `+0xda0`, tail `f_700049b450` | I |
| `0x7000c7b168` | slot 6 of vtable `0x70021c5948`: calls `f_70007df4cc` then tail-calls `f_700049b450` | I |
| `0x7000c7b17c` | destructor: calls `f_70007e10f0` then frees the object | I |
| `0x7000c7b1a0` | returns the name at `+0xd8e`: "`RttsRelationshipsBoosts`" | C |
| `0x7000c7b1ac` | writes a 3-word record at `x8` from the `+0x688` pointer and the `+0x718` string base | I |
| `0x7000c7b1d0` | slot 1 of vtable `0x70021c59b0`: tail-calls `f_70008b8530` | I |
| `0x7000c7b1d4` | slot 2 adjustor thunk of vtable `0x70021c59b0`: dispatches the `x1` slot | I |
| `0x7000c7b1f0` | equality helper for the `0x70021c59b0` records: the `+0x8` word and the `+0x10` pair must match | I |
| `0x7000c7b230` | 16-byte forwarder to `f_7000c7b240`, which binds the `"CURR_SETTINGS_INX"` settings page | C |
| `0x7000c7b240` | binds the tunable-setting fields ("`STG_NAME`"/"`STG_VAL`"/"`STG_VSTR`"/"`STG_NUM`"/"`STG_DEPTH`"... | C |
| `0x7000c7b458` | forwards to virtual `+0x48` of the option-sprite vtable; 4 callers use it as the update entry point | I |
| `0x7000c7b484` | `TeamSelect` slot 9: clears with `f_7000df0e34` and installs the "`TS_OptionsScrollerHome`"/"... | C |
| `0x7000c7b998` | clears fields `+0xc0` to `+0xf8` and formats text via `f_7000deb60c` | I |
| `0x7000c7bb14` | returns the entry from `f_7000deb60c` when `x19` and lookup succeed | I |
| `0x7000c7bc34` | tests half value below `0x13c` and returns a boolean | I |
| `0x7000c7bd20` | initialises `0x29d0`-byte object: base `f_7000ab40f4`, array at `+0x124`, memset | I |
| `0x7000c7be24` | shared slot 0 with 7 callers: 4-byte tail-call into `f_7000ab41f8` | I |
| `0x7000c7be28` | option sprite build: copies the `+0x860`/`+0x868` word pair into the node at `+0x10` and calls `f_700088`... | I |
| `0x7000c7bf50` | switch on `x1` (0..7) that rebuilds a "`TeamAssociation`" record: memcpy of the "`profileIndex`"/"... | C |
| `0x7000c7c4e0` | vtable slot 5: calls `f_7000ab13a8` when `f_7000ab0188` holds | I |
| `0x7000c7c52c` | reads option `0x13`, applies `f_7000ab44b4` when set, returns 1 | I |
| `0x7000c7c560` | clears `0x9498` bytes at `+0x848` and rebuilds option text tables | I |
| `0x7000c7c660` | rebuilds the "`UserSettings`" tree: early-outs on `f_70018250a0`, then merges the "`TopLevel`" sett... | C |
| `0x7000c7d280` | compares bytes at `+0x970` and `+0x780`, updates team tables | I |
| `0x7000c7d830` | queries `f_700088fec0` then runs `f_70008bb040` and `f_70004d2a2c`, returns 1 | I |
| `0x7000c7d964` | builds an option sprite, calling `f_7000c7da50` after `f_700088e520` checks | I |
| `0x7000c7da50` | option row refresh: when `f_700088e520` succeeds it rebuilds the sprite/animation strings from `+0xbdf` | C |
| `0x7000c7ddbc` | reads option `0x13`, applies setting, sets flag byte to 1 | I |
| `0x7000c7de3c` | clears indexed word at `+0x124` and stores flag `x0` | I |
| `0x7000c7dea4` | matches the "`STADIUM_SELECT`" key with strcmp against the string at `x1+0x4d9` and clears the byte... | C |
| `0x7000c7df14` | constructs a menu entry from `x1`..`x4`, calls `f_7000c7e004` and `f_7000c7d964` | I |
| `0x7000c7e004` | stores four arguments and dispatches `CoOpLobby` check `f_7000b70898` | C |
| `0x7000c7e144` | constructs menu entry from `x1`..`x4`, calls `f_7000c7e004` and `f_7000c7d964` | I |
| `0x7000c7e240` | builds a temporary string via `f_7000deb60c` then `f_7000dea90c` | I |
| `0x7000c7e33c` | true when `x1` and `x2` non-null and `f_7000de9cd0` succeeds | I |
| `0x7000c7e3b0` | validates two ids through `f_7000de9cd0` and `f_700076bb50`, returns bool | I |
| `0x7000c7e530` | tests bytes at `+0xd4` and nested `+0x870` then `+0xd6` | I |
| `0x7000c7e590` | compares strings with strcmp, then reads option `0x22` | I |
| `0x7000c7e740` | issues selector `0x22` by tail-calling `f_7001824b74`; 2 unreachable trap sites | I |
| `0x7000c7e750` | initialises object: clears `+0x124`, sets `+0x29d0`=1, memsets `+0x130` | I |
| `0x7000c7e860` | same initialiser with mode byte 9 at `+0x29d0`, memsets `0x13d0` at `+0x130` | I |
| `0x7000c7e970` | builds the "`Franchise_Entry_Options`" rows: reads the franchise-mode byte at `+0x29d0` and copies... | C |
| `0x7000c7ec54` | builds an option list of `0x100` entries via `f_70007c6fa0` and `f_70007b42a0` | I |
| `0x7000c7ef60` | constructor: base `f_7000ab40f4`, memsets up to `+0x29d0`, installs vtable | I |
| `0x7000c7f070` | destructor: calls `f_7000c7be24` then frees the object | I |
| `0x7000c7f094` | slot 6 of the Options_Season vtable `0x70021c5b08`: tail-calls the option-sprite builder `f_7000c7be28` | C |
| `0x7000c7f098` | slot 7: for `x1` >= 1 calls `f_70007b15dc`/`f_7000ab0188`/`f_7000ab13a8`, then tail-calls `f_70007df4d0` | I |
| `0x7000c7f0f0` | reads counter `+0xe0` after `f_7000d74bd4`, returns 1 or 2 | I |
| `0x7000c7f13c` | apply-changes path for edited settings: tests `f_7000c7e590` and the "... | C |
| `0x7000c7f30c` | checks byte at `+0x890` then calls `f_7000c7e590` and `f_70008a78ac` | I |
| `0x7000c7f414` | save-changes path: checks the byte at `+0x890` and the "`GAMETUNING_SAVE_OPTIONS`"/"... | C |
| `0x7000c7f5f0` | constructor clone: base `f_7000ab40f4`, memsets from `+0x130`, installs vtable | I |
| `0x7000c7f704` | destructor: calls `f_7000c7be24` then frees the object | I |
| `0x7000c7f728` | returns the name at `+0x8d`: "`Options_Season`" | C |
| `0x7000c7f734` | writes a 3-word record at `x8` from the `+0x8a8` pointer and the `+0x718` string base | I |
| `0x7000c7f758` | returns the name at `+0x3bf`: "`MySliders`" | C |
| `0x7000c7f764` | writes a 3-word record at `x8` from the `+0x8b0` pointer and the `+0x718` string base | I |
| `0x7000c7f788` | deleting destructor slot 1 of vtable `0x70021c5cb0`: tail-calls free | C |
| `0x7000c7f78c` | slot 2 adjustor thunk of vtable `0x70021c5cb0`: dispatches the `x4` slot | I |
| `0x7000c7f7a8` | deleting destructor slot 1 of vtable `0x70021c5cd8`: tail-calls free | C |
| `0x7000c7f7ac` | list insert for vtable `0x70021c5cd8`: `+0x18` count guard, base `+0x10`, tail `f_700089b3c0` | I |
| `0x7000c7f838` | dispatch helper for vtable `0x70021c5cd8`: null `x1` or null `+0xc0` returns early, else musttail | I |
| `0x7000c7f888` | getter for the `0x70021c5cd8` object: returns `LD64[x0 + 0x18]` | I |
| `0x7000c7f890` | constant getter for slot 5: returns 0x1 | I |
| `0x7000c7f898` | slot 1 of vtable `0x70021c5d18`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c7f8bc` | slot 2 adjustor thunk of vtable `0x70021c5d18`: dispatches the `x4` slot | I |
| `0x7000c7f8d8` | deleting destructor slot 1 of vtable `0x70021c5d40`: tail-calls free | C |
| `0x7000c7f8dc` | list insert for vtable `0x70021c5d40`: `+0x18` count guard, base `+0x10`, tail `f_700089b3c0` | I |
| `0x7000c7f968` | dispatch helper for vtable `0x70021c5d40`: null-checks `x1` and `x1+0xc0` before the musttail call | I |
| `0x7000c7f9b8` | getter for the `0x70021c5d40` object: returns `LD64[x0 + 0x18]` | I |
| `0x7000c7f9c0` | constant getter for slot 5: returns 0x1 | I |
| `0x7000c7f9c8` | slot 1 of vtable `0x70021c5d80`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c7f9ec` | slot 2 adjustor thunk of vtable `0x70021c5d80`: dispatches the `x4` slot | I |
| `0x7000c7fa08` | reads player pointer at `+0x28a8` and builds a 16-bit id | I |
| `0x7000c7fbf4` | checks state byte at `+0xcbab0`, calls `f_7000c814f0` and `f_7000c9e044` | I |
| `0x7000c7fd30` | left card page: queries `f_70008bb4d0` on the `+0x28a8` index and drives the "... | C |
| `0x7000c7fdb8` | right card page: queries `f_70008bb4d0` on the `+0x28b0` index and drives the "... | C |
| `0x7000c7fe40` | parses a text argument with atoi and applies `f_70008bb440` | I |
| `0x7000c7feac` | parses an id with atoi then builds the table via `f_7000c816e0` | I |
| `0x7000c7ffa0` | 16-byte forwarder to `f_7000c7ffb0`, which binds the `"IS_TEAM_FREE_AGENT"` field table | C |
| `0x7000c7ffb0` | binds the free-agent fields ("`IS_VALID_CURR`"/"`TEAM_INX`"/"`CURR_PLAYER`") at `x0+0x400` with a 0... | C |

</details>
<details>
<summary><code>0x7000c80000</code> to <code>0x7000cbffff</code> · 960 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000c800c8` | `PlayerMovement` slot 8: clears with `f_7000df0e34`, fills rows via `f_7000ccfcd0`/`f_7000c804c4` and cla... | I |
| `0x7000c804c4` | validates index under 1, zeroes the output slot, calls `f_70008bb4d0` | I |
| `0x7000c805b0` | queries the card at `+0xcbab0` and reads fields from `+0xcb908` | I |
| `0x7000c806c0` | writes `0x101` at `+0xcbab1` then memcpy of card data | I |
| `0x7000c807a8` | slot 6 of the `PlayerMovement` vtable `0x70021c5e38`: refresh then tail-call `f_7000c807d0` (the "PMLTa... | C |
| `0x7000c807d0` | rebuilds the "`PMLTable`"/"`PMRTable`" blocks at `x0+0xcb000`: memset of `0xc26f0` bytes, then memcpy... | C |
| `0x7000c80a34` | slot 7: reads the byte at `+0xcbae0` and passes it to `f_7001824c18` with op `0x1b`, then tail-calls f_... | I |
| `0x7000c80a70` | large card update: two `f_7000c81e34` calls over the `0x92f8` table | I |
| `0x7000c814f0` | reads flag bytes at `+0xcba90` through `+0xcbaad`, returns bool | I |
| `0x7000c816e0` | sorts a table with qsort and reports duplicates through `f_7000720980` | C |
| `0x7000c81a6c` | reads option `0x13`, compares to 3, fills `EMPTY` placeholder strings | C |
| `0x7000c81bf4` | clone of `0x7000c81a6c`: option `0x13` check then `EMPTY` strings | C |
| `0x7000c81d7c` | validates `x2` via `f_700185bf60` then fills card fields | I |
| `0x7000c81e34` | validates `x2` then calls `f_7001849380` and `f_700073b34c` | I |
| `0x7000c81f08` | slot 0 of the `PlayerMovement` vtable `0x70021c5e38`: tail-calls `f_7000ccff84` | C |
| `0x7000c81f0c` | destructor: calls `f_7000ccff84` then frees the object | I |
| `0x7000c81f30` | returns the name at `+0x810`: "`PlayerMovement`" | C |
| `0x7000c81f3c` | writes a 3-word record at `x8` from the `+0x920` pointer and the `+0x718` string base | I |
| `0x7000c81f60` | deleting destructor slot 1 of vtable `0x70021c5ea0`: tail-calls free | C |
| `0x7000c81f64` | list insert for vtable `0x70021c5ea0`: `+0x18` count guard, base `+0x10`, tail `f_700089b3c0` | I |
| `0x7000c81ff0` | dispatch helper for vtable `0x70021c5ea0`: null `x1` / null `+0xc0` short-circuits, else musttail | I |
| `0x7000c82040` | getter for the `0x70021c5ea0` object: returns `LD64[x0 + 0x18]` | I |
| `0x7000c82048` | constant getter for slot 5: returns 0x1 | I |
| `0x7000c82050` | slot 1 of vtable `0x70021c5ee0`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c82074` | slot 2 adjustor thunk of vtable `0x70021c5ee0`: dispatches the `x4` slot | I |
| `0x7000c82090` | deleting destructor slot 1 of vtable `0x70021c5f08`: tail-calls free | C |
| `0x7000c82094` | slot 2 adjustor thunk of vtable `0x70021c5f08`: dispatches the `x4` slot | I |
| `0x7000c820b0` | reads a 16-bit id then copies its name with strncpy | I |
| `0x7000c821b0` | reads team at `+0x950` and player at `+0xda8`, fills card text | I |
| `0x7000c82300` | parses id with atoi then copies card strings with strncpy | I |
| `0x7000c82500` | parses an index with atoi and writes the card name via strncpy | I |
| `0x7000c8266c` | reads a 16-bit id, copies the name, then calls `f_7000df0f50` | I |
| `0x7000c82730` | 16-byte forwarder to `f_7000c82740`, which binds the `"SELECTED_INDEX"` team-select fields | C |
| `0x7000c82740` | binds the team-select fields ("`TEAM_INDEX`"/"`PLACE_STR`"/"`SELECTED_INDEX`"/"`NUM_TEAMS`") at x... | C |
| `0x7000c827f8` | builds the "`PlayoffTeamSelectTable`" rows: clears with `f_7000df0e34`, copies labels with strncpy,... | C |
| `0x7000c829ec` | validates index under 0xb then formats a row via `f_7001824d40` | I |
| `0x7000c82a90` | slot 6 selection handler: for `x1` >= 1 calls `f_7000c9b6fc`, touches `+0x29e0` then locks input via f_... | I |
| `0x7000c82b48` | slot 7: calls `f_7000c7c4e0` and, when `x1`'s sign bit is set, tail-calls `f_7001824d40` | I |
| `0x7000c82b78` | destructor: calls `f_7000c9b6d4` then frees the object | I |
| `0x7000c82b9c` | returns the name at `+0xb78`: "`TeamSelect_Playoffs`" | C |
| `0x7000c82ba8` | writes a 3-word record at `x8` from the `+0x960` pointer and the `+0x718` string base | I |
| `0x7000c82bcc` | deleting destructor slot 1 of vtable `0x70021c6030`: tail-calls free | C |
| `0x7000c82bd0` | list insert for vtable `0x70021c6030`: `+0x18` count guard, base `+0x10`, tail `f_700089b3c0` | I |
| `0x7000c82c5c` | dispatch helper for vtable `0x70021c6030`: null `x1` / null `+0xc0` short-circuits, else musttail | I |
| `0x7000c82cac` | getter for the `0x70021c6030` object: returns `LD64[x0 + 0x18]` | I |
| `0x7000c82cb4` | constant getter for slot 5: returns 0x1 | I |
| `0x7000c82cbc` | slot 1 of vtable `0x70021c6070`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c82ce0` | slot 2 adjustor thunk of vtable `0x70021c6070`: dispatches the `x4` slot | I |
| `0x7000c82cfc` | resets the `+0x998` object then writes 4 values at `+0x98` | I |
| `0x7000c82d88` | reads options `0x18` and `0x13` and returns a derived value | I |
| `0x7000c82dd0` | finds the `f_70003fde14` object, looks up id `0xd06` at `+0x6c0` | I |
| `0x7000c82e60` | 16-byte forwarder to `f_7000c82e70`, which binds the `"SILVER_TRAINING_PTS"` fields | C |
| `0x7000c82e70` | binds the training fields ("`MODE`"/"`LEVEL`"/"`GOLD_TRAINING_PTS`"/"`SILVER_TRAINING_PTS`") at x... | C |
| `0x7000c82fc0` | `PracticeMode` slot 8: forwards to virtual `+0x48` of the object's vtable and returns | I |
| `0x7000c82fec` | `PracticeMode` slot 9: clears with `f_7000df0e34`, then sets the rows and calls `f_7001824b74`/`f_700044`... | I |
| `0x7000c831ac` | constructor: installs vtable, clears `+0x98`, sets `+0xa0`=`0xff` | I |
| `0x7000c831e8` | destructor: calls `f_70007e10f0` then frees the object | I |
| `0x7000c8320c` | returns the name at `+0x8ab`: "`PracticeMode`" | C |
| `0x7000c83218` | writes a 3-word record at `x8` from the `+0x998` pointer and the `+0x718` string base | I |
| `0x7000c8323c` | deleting destructor slot 1 of vtable `0x70021c6148`: tail-calls free | C |
| `0x7000c83240` | list insert for vtable `0x70021c6148`: `+0x18` count guard, base `+0x10`, tail `f_700089b3c0` | I |
| `0x7000c832cc` | dispatch helper for vtable `0x70021c6148`: null `x1` / null `+0xc0` short-circuits, else musttail | I |
| `0x7000c8331c` | getter for the `0x70021c6148` object: returns `LD64[x0 + 0x18]` | I |
| `0x7000c83324` | constant getter for slot 5: returns 0x1 | I |
| `0x7000c8332c` | slot 1 of vtable `0x70021c6188`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c83350` | slot 2 adjustor thunk of vtable `0x70021c6188`: dispatches the `x4` slot | I |
| `0x7000c8336c` | reads a 16-bit value via `f_70008bb110` and returns 0 | I |
| `0x7000c833d0` | constructor: clears `+0x98` and `+0x9f`, installs vtable | I |
| `0x7000c83408` | `SaveData` slot 6: zeroes the 12 bytes at `+0x98`, sends command `0x13` and tests the flag at `+0xa2` | I |
| `0x7000c83550` | 16-byte forwarder to `f_7000c83560`, which binds the `"IS_MODIFIED"` save fields | C |
| `0x7000c83560` | binds the save-dialog fields ("`SAVE_TYPE`"/"`IS_MODIFIED`"/"`NUM_ENTRIES`") at `x0+0x6b0`, then ta... | C |
| `0x7000c835fc` | `SaveData` slot 8 row build: clears via `f_7000df0e34` then fills the rows with `f_7000df0aa0`/`f_7000df`... | I |
| `0x7000c83734` | destructor: calls `f_70007e10f0` then frees the object | I |
| `0x7000c83758` | returns the name at `+0x91a`: "`SaveData`" | C |
| `0x7000c83764` | writes a 3-word record at `x8` from the `+0x9d0` pointer and the `+0x718` string base | I |
| `0x7000c83788` | deleting destructor slot 1 of vtable `0x70021c6230`: tail-calls free | C |
| `0x7000c8378c` | list insert for vtable `0x70021c6230`: `+0x18` count guard, base `+0x10`, tail `f_700089b3c0` | I |
| `0x7000c83818` | dispatch helper for vtable `0x70021c6230`: null `x1` / null `+0xc0` short-circuits, else musttail | I |
| `0x7000c83868` | getter for the `0x70021c6230` object: returns `LD64[x0 + 0x18]` | I |
| `0x7000c83870` | constant getter for slot 5: returns 0x1 | I |
| `0x7000c83878` | slot 1 of vtable `0x70021c6270`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000c8389c` | slot 2 adjustor thunk of vtable `0x70021c6270`: dispatches the `x4` slot | I |
| `0x7000c838b8` | maps the `f_70007d02e8` boolean to 1 or 2 | I |
| `0x7000c838d8` | builds a `0x10`-byte cursor struct and returns one byte | I |
| `0x7000c83944` | builds a cursor struct, calls `f_700076963c` and `f_7001824b74` | I |
| `0x7000c839c0` | checks the `+0x350` pointer and 16-bit id before `f_700067d35c` | I |
| `0x7000c83a10` | builds a `0xffff`-terminated cursor struct and applies `f_700076c680` | I |
| `0x7000c83aec` | clamps the `f_7001812610` result at 0xd, returns a boolean | I |
| `0x7000c83b44` | returns `f_70018260c0` result as a boolean | I |
| `0x7000c83b5c` | maps the `f_70007695f8` result to 2 or 0 | I |
| `0x7000c83b7c` | reads option `0x26` and returns it as a boolean | I |
| `0x7000c83ba0` | clears `+0x418` and `+0x420`, stores `x8` at `+0x410` | I |
| `0x7000c83bb8` | returns the byte at `+0x16bac` | I |
| `0x7000c83bc0` | boolean getter: reads the byte at `+0x16bac` of `x0` | I |
| `0x7000c83bd0` | when option `0x14` is 8, calls `f_70007aa010` with `0x2b` | I |
| `0x7000c83c74` | stores `x9` at `+0x16bb0` then calls `f_70007aa010` with `0x39` | I |
| `0x7000c83cb0` | sorts the team-assignment table with qsort and formats values as "`%.2fM`", logging duplicate-tea... | C |
| `0x7000c83f54` | formats 16 bytes at `+0x13cbc` with the ,00%d pattern | C |
| `0x7000c84244` | parses a text argument with atoi into byte `+0x16bac` | I |
| `0x7000c84290` | checks flag `+0xdf2` then builds list rows via `f_700076c7e0` | I |
| `0x7000c844a0` | copies player id from `+0xda8` to `+0x432`, compares `+0x430` | I |
| `0x7000c84640` | returns early unless `+0x428` is set, then updates rows | I |
| `0x7000c8484c` | maps the `f_7000c7c52c` result to 2 or 0 | I |
| `0x7000c8486c` | calls `f_70007aa380` and returns 0 | I |
| `0x7000c84884` | stores `x9` at `+0x16bb0` and tail-dispatches vtable `+0x58` | I |
| `0x7000c848c0` | 16-byte forwarder to `f_7000c848d0`, which builds the `"NO_TRADING_BLOCK_PLAYERS_TAB"` table | C |
| `0x7000c848d0` | binds the trading-block tabs ("`TRADING_BLOCK_PLAYER`"/"`SEEKING_POS_TAB`"/"`FREE_AGENT_PLAYER`")... | C |
| `0x7000c85074` | `PlayoffsHomeMain` slot 8: clears with `f_7000df0e34` then fills the playoff series rows via `f_700079`... | C |
| `0x7000c85d30` | formats a two-part row label via `f_7001825e70` and `f_7001c1fbf0` | I |
| `0x7000c85e10` | builds a "`(%d-%d, %s)`" label: strncpy of `x8`-1 bytes into the buffer at `x19` and format calls thr... | C |
| `0x7000c85ee0` | formats a "`%d-%d`" series record with snprintf from values fetched via `f_70007695b8`/`f_70006ec7f0` | C |
| `0x7000c86080` | collects list state via `f_700076c7e0` and applies `f_700076963c` | I |
| `0x7000c86370` | builds a cursor struct, runs `f_7000c86080`, returns its byte | I |
| `0x7000c863dc` | applies the three setters `f_700075a538`, `f_700075a558` and `f_700075a578` | I |
| `0x7000c865ec` | initialises the block at `+0x16bac` with memset then `f_7000c566cc` | I |
| `0x7000c86730` | base destructor of vtable `0x70021b7c78`: tail-calls `f_7000c566cc` | I |
| `0x7000c86734` | destructor: calls `f_7000c86730` then frees the object | I |
| `0x7000c86758` | resets `+0x13cb8` and refreshes artwork via `f_70007bb4cc` | I |
| `0x7000c867c0` | stores `x9` at `+0x16bb0` of the object at `x0`, then tail-dispatches the virtual slot at vtable`+0x58` | I |
| `0x7000c867e4` | vtable slot 7: removes artwork via `f_70007bb4f4` then `f_70007df4d0` | I |
| `0x7000c8681c` | tail-calls `f_70007aa010` with `+0xc80` and `0x39` | I |
| `0x7000c86830` | handles the "`ModeEntryListSave`"/"`ModeHomeExit`" menu commands: switches on `x1`, sets the `+0xdf1`... | C |
| `0x7000c86900` | returns unless `+0x428` is set, then updates rows and calls `f_70008a0b00` | I |
| `0x7000c86a30` | writes 1 to the 16-bit field at `+0xdf1` | I |
| `0x7000c86a44` | handles the "`SeasonGoToLaunchPad`" command: clears the `+0xdf2` byte, then looks up the name at +0... | C |
| `0x7000c86ab4` | clears bytes at `+0x16cdb` and `+0x16ce8`, calls `f_7000745aa0` | I |
| `0x7000c86eb0` | validates index under `0x1d` and sets `+0x16cd8` via `f_7000770c60` | I |
| `0x7000c86f50` | builds a table: memset then fill via `f_700079f8e4` and `f_700079fb38` | I |
| `0x7000c871cc` | builds cursor struct then updates rows via `f_700075a724` and `f_7000764f30` | I |
| `0x7000c8755c` | vtable slot 11 activate: runs `f_700076c680`, `f_7000c86f50`, `f_7000690394`, `f_7000c871cc`, `f_7000c86eb`... | I |
| `0x7000c875a8` | returns the pointer to the "`SeasonHome`" name, at object`+0xfed` | C |
| `0x7000c875b4` | slot 10 result builder: writes the descriptor at `+0xa28` and the `+0x718` vtable pointer into `x8`'s 2... | I |
| `0x7000c875d8` | deleting destructor of vtable `0x70021c6548`: tail-calls free | I |
| `0x7000c875dc` | virtual thunk over the subobject at `x0+0x10` with the `+0x20`>>1 adjustment, tail-dispatching slot `x4` | I |
| `0x7000c875f8` | deleting destructor of vtable `0x70021c6570`: frees the object through free | I |
| `0x7000c875fc` | bounds-checks the index `x3` against the count at `+0x18`, then tail-calls `f_700089b3c0` with a `0x18`-b... | I |
| `0x7000c87688` | slot 3: validates index `x3`, `x1` and the `+0xc0` pointer of `x1`, then tail-dispatches through `x1`; else... | I |
| `0x7000c876d8` | getter: returns the element count held at `+0x18` | I |
| `0x7000c876e0` | constant getter returning 1 (slot 5 of vtable `0x70021c6570`) | I |
| `0x7000c876e8` | slot 1: calls `f_700088feb8` (saving `x19`) then tail-calls `f_70008b8530` | I |
| `0x7000c8770c` | virtual thunk: resolves the subobject at `x0+0x10` with the `+0x20`>>1 adjustment and jumps to slot x... | I |
| `0x7000c87730` | clears `0x190` bytes at `+0x98` and fills a row via `f_7000723860` | I |
| `0x7000c878c0` | thin tail call into `f_7000c878d0`, the binder that writes the `"PREV_RECORD"` label | C |
| `0x7000c878d0` | label binder writing the "`WS_TITLES`"/"`PENANTS`"/"`DIV_TITLES`"/"`WILD_CARDS`"/"`100_WINS`"/"... | C |
| `0x7000c87ac4` | Achievements screen layout: `f_7000df0e34` allocates the row list, then `f_700185a744`/`f_7001860228` p... | C |
| `0x7000c87d88` | clears `0x3c0` bytes at `+0x3d91` then calls `f_7000cc0c30` | I |
| `0x7000c87dd0` | Achievements slot 6: rebuilds the view from the "HallOfFameView Pool" and lays out rows with f_70... | C |
| `0x7000c87ef4` | tail-calls `f_7000cc0c30` from vtable slot 7 (the Achievement screen's teardown hook) | I |
| `0x7000c87ef8` | destructor: calls `f_7000cc0b84` then frees the object | I |
| `0x7000c87f1c` | returns the pointer to the "`Achievements`" name, at object`+0xaa8` | C |
| `0x7000c87f28` | slot 10 result builder: writes the `+0xa70` descriptor and the `+0x718` vtable pointer into `x8`'s stri... | I |
| `0x7000c87f4c` | deleting destructor of vtable `0x70021c6658`: tail-calls free | I |
| `0x7000c87f50` | vtable `0x70021c6658` slot 2: range-checks `x3` against the `+0x18` count then tail-calls `f_700089b3c0` | I |
| `0x7000c87fdc` | slot 3 of vtable `0x70021c6658`: guards `x1`, `x3` and `x1`'s `+0xc0`, then tail-dispatches through `x1` | I |
| `0x7000c8802c` | getter: returns the count at `+0x18` (slot 4 of vtable `0x70021c6658`) | I |
| `0x7000c88034` | constant getter returning 1 (slot 5 of vtable `0x70021c6658`) | I |
| `0x7000c8803c` | slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` (vtable `0x70021c6698`) | I |
| `0x7000c88060` | virtual thunk at `+0x10` with the `+0x20`>>1 adjustment, tail-dispatching slot `x4` (vtable `0x70021c6698`) | I |
| `0x7000c8807c` | parses id with atoi and passes it to the album-art loader | C |
| `0x7000c880dc` | compares a 16-bit id with `+0xe2` and calls `f_70003d4960`, returns 2 | I |
| `0x7000c88170` | reads a 16-bit id, compares it against `+0xe2`, returns 2 | I |
| `0x7000c881e8` | forwards to `f_7000c88200` with `x0` zeroed | I |
| `0x7000c881f0` | thin tail call into `f_7000c88200`, the binder for the `"IS_CURR_PLAYING"` label | C |
| `0x7000c88200` | label binder for "`SONG`"/"`IS_PLAYED`"/"`IS_NOT_PLAYED`"/"`CURR_ALBUM_ART`"/"`ALBUM_ART`"/"... | C |
| `0x7000c88300` | Jukebox slot 8 screen layout: `f_7000df0e34` allocates the list, rows filled through `f_70003d4960`/f... | C |
| `0x7000c88604` | allocates from both pools, calls `f_700058e2ac` and `f_700058e7b4` | I |
| `0x7000c887cc` | creates the "`PlayListIcon`" sprite: `f_70007e0f90` resolves the pool, `f_700058e2c0` builds the icon... | C |
| `0x7000c8882c` | Jukebox vtable slot 0 base destructor: tail-calls `f_70007e10f0` | C |
| `0x7000c88830` | destructor: calls `f_7000c8882c` then frees the object | I |
| `0x7000c88854` | Jukebox slot 7 update: tests the sign of the `+0xb4` counter, then calls `f_70003d4960` / `f_70005e6b4`... | I |
| `0x7000c888d0` | loads album art through pool `f_700058d1e0` then frees buffers | I |
| `0x7000c88ac0` | loads the album-art textures named "`AlbumArtTex%d`" and allocates their records (operator new[],... | C |
| `0x7000c88e34` | returns the pointer to the "`Jukebox`" name, at object`+0x95b` | C |
| `0x7000c88e40` | slot 10 result builder: writes the `+0xaa8` descriptor and the `+0x718` vtable pointer into `x8`'s stri... | I |
| `0x7000c88e64` | deleting destructor of vtable `0x70021c6788`: tail-calls free | I |
| `0x7000c88e68` | vtable `0x70021c6788` slot 2: range-checks `x3` against `+0x18` then tail-calls `f_700089b3c0` | I |
| `0x7000c88ef4` | slot 3 of vtable `0x70021c6788`: guards `x1`, `x3` and `x1`'s `+0xc0`, then tail-dispatches through `x1` | I |
| `0x7000c88f44` | getter: returns the count at `+0x18` (slot 4 of vtable `0x70021c6788`) | I |
| `0x7000c88f4c` | constant getter returning 1 (slot 5 of vtable `0x70021c6788`) | I |
| `0x7000c88f54` | slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` (vtable `0x70021c67c8`) | I |
| `0x7000c88f78` | virtual thunk at `+0x10` with the `+0x20`>>1 adjustment, jumping to slot `x4` (vtable `0x70021c67c8`) | I |
| `0x7000c88f94` | validates the selection with `f_70004a2770` then calls `f_700074c10c` | I |
| `0x7000c89090` | stadium-list builder that enables only MLB stadiums; its dialog text is "... | C |
| `0x7000c893c0` | near-duplicate of `f_7000c89090`: second MLB-only stadium filter, 191 ops in the elided middle, 3 t... | C |
| `0x7000c89700` | large stadium-select update: reads options 0x1 and `0x13`, writes `+0x29e0` | I |
| `0x7000c89f38` | sets the `+0x29e4` mode word to 3 and returns 0 | I |
| `0x7000c89f48` | packs stadium id `0x519` with variant 1 into the `+0x29e0` descriptor (`0x100000519`) and returns 0 | I |
| `0x7000c89f5c` | sets mode 2 at `+0x29e4` and reads option `0x13` for the list | I |
| `0x7000c8a0bc` | stores the 64-bit value `0x519` at `+0x29e0` (variant 0) and returns 0 | I |
| `0x7000c8a0cc` | stores `0x400000519` at `+0x29e0`: stadium id `0x519` with variant 4; returns 0 | I |
| `0x7000c8a0e0` | clears `+0x29e4` and stores option `0x61` at `+0x29e0` | I |
| `0x7000c8a110` | calls `f_7000c8d980` then sets mode 5 and option `0x61` | I |
| `0x7000c8a148` | stores `0x600000519` at `+0x29e0`: stadium id `0x519` with variant 6; returns 0 | I |
| `0x7000c8a15c` | sets the `+0x29e4` mode word to 7 and returns 0 (1 trap site) | I |
| `0x7000c8a170` | matches stadium names with strcasecmp and fills the `+0x29e8` list | C |
| `0x7000c8aae4` | checks `+0x18c` equals 1 then calls `f_70006629d0` and `f_7000662934` | I |
| `0x7000c8acac` | switches on option `0x13` (1 or 5) and calls `f_70009d5320` | I |
| `0x7000c8ae70` | lineup consistency checker for `StadiumSelect`: compares m_Leagues/m_Teams/m_LineupPlayers rows whe... | C |
| `0x7000c8b06c` | sets options 0 and `0x13` via `f_7001824c18` then `f_70007a9574` | I |
| `0x7000c8b0c8` | sets option 0, calls `f_700076c990` with `0x48`, then `f_70007a9574` | I |
| `0x7000c8b124` | calls `f_700076c6b0` then `f_70007a9464`, returns 0 | I |
| `0x7000c8b140` | when `+0x29e4` is 4, resets the `+0x350` object via `f_7001824e54` | I |
| `0x7000c8b1c4` | returns 2 or 0 from state `+0x630` and byte `+0x634` | I |
| `0x7000c8b200` | calls `f_700076d3c0` then branches on state `+0x630` | I |
| `0x7000c8b260` | opponent-lineup checker: formats "... | C |
| `0x7000c8ba38` | dispatches screen vtable `+0x10` and reads field `+0xc0`, returns 2 | I |
| `0x7000c8bab4` | returns whether the screen field `+0xc0` equals 4 | I |
| `0x7000c8bae0` | if option `0x13` is 6, checks the `DiamondDynasty` screen and calls `f_70008c9ec8` | C |
| `0x7000c8bba4` | reads list count at `+0xd00` and calls `f_70008f2598` | I |
| `0x7000c8bbf0` | returns whether `f_70008e41d0` returned non-null | I |
| `0x7000c8bc10` | large list rebuild: reads option table, calls `f_700076cf48` and `f_700076c060` | I |
| `0x7000c8c290` | guarded static init: `f_70008c9788` then `__cxa_guard_release` | C |
| `0x7000c8c500` | when `+0x29e4` is 5, refreshes the stadium list via `f_70008c9788` | I |
| `0x7000c8c650` | returns true when state `+0x630` is 6, via `f_70008e1cd4` | I |
| `0x7000c8c704` | when byte `+0x29e9` is set, calls `f_700076d66c` then `f_7000abd38c` | I |
| `0x7000c8c760` | parses an id with atoi and opens the `CoOp` lobby flow | C |
| `0x7000c8c82c` | when screen field `+0xc0` is 4, calls lobby `f_7000b70898` then `f_7000b73860` | I |
| `0x7000c8c8a0` | same lobby check plus returns the byte at `+0x29ea` | I |
| `0x7000c8c914` | getter: returns the byte at object`+0x29ea` | I |
| `0x7000c8c920` | getter: returns the byte at `x8+0x60` (field of a subobject passed in `x8`) | I |
| `0x7000c8c930` | returns whether the screen field `+0xc0` equals 3 | I |
| `0x7000c8c958` | returns the `f_70008e16f0` boolean when a screen exists | I |
| `0x7000c8c97c` | gets an object via `f_7000aa60e4` then dispatches its `+0xc0` vtable slot | I |
| `0x7000c8ca0c` | guarded static init: `f_70005485d0` under `__cxa_guard_acquire` and release | C |
| `0x7000c8caa4` | predicate: returns 1 when the `+0x29e4` mode word equals 7 | I |
| `0x7000c8cab4` | branches on screen field `+0xc0`, calls `f_7000aa56c0` and `f_700089aa98` | I |
| `0x7000c8cb50` | saves the chosen `stadium` record: reads `+0x1a0`, looks up the "`player_id`" key (`f_7000a148e8`) an... | C |
| `0x7000c8cc70` | creates or looks up the "`player_creation`" `STADIUM` record through four virtual calls, testing... | C |
| `0x7000c8d030` | thin tail call into `f_7000c8d040`, the binder for the `"DLC_ICON_INDEX"` label | C |
| `0x7000c8d040` | binder for "`DLC_ICON_INDEX`": sets the `+0x4`/`+0x54`/`+0x64` anchor fields (`0x3e190000` float) on `x0`+0... | C |
| `0x7000c8d210` | resets the `StadiumSelect` list head and re-adds entries through `f_700088e520` / `f_70008a1448` | C |
| `0x7000c8d2a0` | constructor: base `f_7000c7bd20`, clears `+0x29e0` and `+0x29e8` | I |
| `0x7000c8d2d8` | `StadiumSelect` vtable slot 0 base destructor: tail-calls `f_7000c7be24` | C |
| `0x7000c8d2dc` | destructor: calls `f_7000c8d2d8` then frees the object | I |
| `0x7000c8d300` | `StadiumSelect` slot 6 setup: builds an "OptionAnimatedSprite" via `f_7000c7be28`, then resolves game... | C |
| `0x7000c8d3a4` | resolves the object via `f_7000aa60e4` then tail `f_7000c7c4e0` | I |
| `0x7000c8d3f0` | `StadiumSelect` slot 7: when bit 31 of `x1` is clear calls `f_7000c8d4ac`, refreshes data refs, then ta... | I |
| `0x7000c8d4ac` | reads option `0x13` then applies `f_700074c0bc` and `f_70007698d8` | I |
| `0x7000c8d58c` | `StadiumSelect` slot 8 layout: `f_7000df0e34` allocates the draw list, rows added by `f_70004a2028` and... | I |
| `0x7000c8d690` | when option `0x13` is 6, checks the `DiamondDynasty` screen via `f_70009062fc` | C |
| `0x7000c8d80c` | validates a stadium choice via `f_70004a27b0` then applies `f_700074c10c` | I |
| `0x7000c8d8d4` | dispatches screen vtable `+0x10` then refreshes via `f_70008c9788` | I |
| `0x7000c8d980` | rebuilds the `+0x29e8` list from option 0x1 and calls `f_7000c8d690` | I |
| `0x7000c8dc34` | `StadiumSelectList` value setter: when `x1` matches the index at `+0x630` it applies the selection via... | C |
| `0x7000c8dcbc` | fills the `StadiumSelectList`: for modes 0 to 7 it calls the MLB-only filters `f_7000c89090` and f_... | C |
| `0x7000c8de44` | tail-calls `f_7000c7e004` with `x4` set to 1 | I |
| `0x7000c8de4c` | returns the pointer to the "`StadiumSelect`" name, at object`+0x3cc` | C |
| `0x7000c8de58` | slot 10 result builder: writes the `+0xaf8` descriptor and the `+0x718` vtable pointer into `x8`'s stri... | I |
| `0x7000c8de7c` | `SaveDataPoolClient` deleting destructor: tail-calls free | C |
| `0x7000c8de80` | empty function, 5 lines: prologue and return only (vtable `0x70021c6d38` slot 2, no operations) | I |
| `0x7000c8de84` | constant getter returning `0x12` (slot 3 of vtable `0x70021c6d38`) | I |
| `0x7000c8de8c` | returns the pointer to the "`SaveDataPoolClient`" name, at object`+0x487` | C |
| `0x7000c8de98` | deleting destructor of vtable `0x70021c6d70`: tail-calls free | I |
| `0x7000c8de9c` | vtable `0x70021c6d70` slot 2: range-checks `x3` against `+0x18` then tail-calls `f_700089b3c0` | I |
| `0x7000c8df28` | slot 3 of vtable `0x70021c6d70`: guards `x1`, `x3` and `x1`'s `+0xc0`, then tail-dispatches through `x1` | I |
| `0x7000c8df78` | getter: returns the count at `+0x18` (slot 4 of vtable `0x70021c6d70`) | I |
| `0x7000c8df80` | constant getter returning 1 (slot 5 of vtable `0x70021c6d70`) | I |
| `0x7000c8df88` | slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` (vtable `0x70021c6db0`) | I |
| `0x7000c8dfac` | virtual thunk at `+0x10` with the `+0x20`>>1 adjustment, jumping to slot `x4` (vtable `0x70021c6db0`) | I |
| `0x7000c8dfc8` | deleting destructor of the string-like vtable `0x70021c6dd8`: tail-calls free | I |
| `0x7000c8dfcc` | `std::__1::basic_string`-style slot 2: range-checks `+0x18`, then copies the string with strlen/memmo... | C |
| `0x7000c8e214` | string slot 3: same strlen/memmove copy as slot 2 but sourced from `f_70008dc780`'s result; ends by... | C |
| `0x7000c8e374` | getter: returns the count at `+0x18` (slot 4 of the basic_string-like vtable `0x70021c6dd8`) | I |
| `0x7000c8e37c` | constant getter returning 2 (slot 5 of vtable `0x70021c6dd8`) | I |
| `0x7000c8e384` | slot 1 of vtable `0x70021c6e18`: saves `x0` at `sp+0x8` and calls `f_7001541118` | I |
| `0x7000c8e3a8` | virtual thunk using the `+0x8` base and `+0x18`>>1 adjustment, jumping to slot `x4` | I |
| `0x7000c8e3c4` | slot 3: allocates a `0x20`-byte holder with `f_7001541064` and fills it with the `+0xe08+0x10` descript... | I |
| `0x7000c8e408` | equality comparison of two holders: compares `+0x8` and the `+0x10`/`+0x18` pair, returning 1 on a match | I |
| `0x7000c8e450` | thin tail call into `f_7000c8e460`, the binder for the `"TEAM_RECORD"` label | C |
| `0x7000c8e460` | binder for "`BAT_AVG`"/"`TEAM_RECORD`"/"`AWAY_CLR`"/"`HOME_CLR`": fills the `+0x2f0` label record a... | C |
| `0x7000c8e618` | `StartingLineup` slot 8: builds the row list with `f_7000df0e34` and colours each name through the "^... | C |
| `0x7000c8e934` | constructor: base `f_7000cd9318`, clears `+0x778` through `+0x790` | I |
| `0x7000c8e9bc` | `StartingLineup` vtable slot 0 base destructor: tail-calls `f_7000cbf328` | C |
| `0x7000c8e9c0` | destructor: calls `f_7000c8e9bc` then frees the object | I |
| `0x7000c8e9f0` | `StartingLineup` slot 6 builder: sizes `0x13` entries through `f_7000cd93b0` and fills the lineup rows,... | C |
| `0x7000c8efb8` | returns the pointer to the "`StartingLineup`" name, at object`+0xed8` | C |
| `0x7000c8efc4` | slot 10 result builder: writes the `+0xb50` descriptor and the `+0x718` vtable pointer into `x8`'s stri... | I |
| `0x7000c8efe8` | constant getter returning 0 (slot 11 of vtable `0x70021c6e50`) | I |
| `0x7000c8eff0` | parses an id with atoi and looks it up via `f_7000aa60e4` | I |
| `0x7000c8f040` | constructor: base `f_7000ab258c`, installs vtable, tail `f_7000ab2648` | I |
| `0x7000c8f070` | `StateFrontend` vtable slot 0 base destructor: tail-calls `f_7000ab2648` | C |
| `0x7000c8f074` | destructor: calls `f_7000c8f070` then frees the object | I |
| `0x7000c8f098` | returns the pointer to the "`StateFrontend`" name, at object`+0x34a` | C |
| `0x7000c8f0a4` | slot 10 result builder: writes the `+0xb60` descriptor and the `+0x718` vtable pointer into `x8`'s stri... | I |
| `0x7000c8f0c8` | deleting destructor of vtable `0x70021c7258`: tail-calls free | I |
| `0x7000c8f0cc` | vtable `0x70021c7258` slot 2: range-checks `x3` against `+0x18` then tail-calls `f_700089b3c0` | I |
| `0x7000c8f158` | slot 3 of vtable `0x70021c7258`: guards `x1`, `x3` and `x1`'s `+0xc0`, then tail-dispatches through `x1` | I |
| `0x7000c8f1a8` | getter: returns the count at `+0x18` (slot 4 of vtable `0x70021c7258`) | I |
| `0x7000c8f1b0` | constant getter returning 1 (slot 5 of vtable `0x70021c7258`) | I |
| `0x7000c8f1b8` | slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` (vtable `0x70021c7298`) | I |
| `0x7000c8f1dc` | virtual thunk at `+0x10` with the `+0x20`>>1 adjustment, jumping to slot `x4` (vtable `0x70021c7298`) | I |
| `0x7000c8f1f8` | deleting destructor of the string-like vtable `0x70021c72c0`: tail-calls free | I |
| `0x7000c8f1fc` | `std::__1::basic_string`-style slot 2: range-checks `+0x18` then copies via strlen/memmove (`f_7001541`... | C |
| `0x7000c8f444` | string slot 3 of vtable `0x70021c72c0`: same bounds check plus strlen/memmove copy, sourced from f_... | C |
| `0x7000c8f5a4` | getter: returns the count at `+0x18` (slot 4 of vtable `0x70021c72c0`) | I |
| `0x7000c8f5ac` | constant getter returning 2 (slot 5 of vtable `0x70021c72c0`) | I |
| `0x7000c8f5b4` | slot 1 of vtable `0x70021c7300`: saves `x0` at `sp+0x8` and calls `f_7001541118` | I |
| `0x7000c8f5d8` | virtual thunk using the `+0x8` base and `+0x18`>>1 adjustment, jumping to slot `x4` | I |
| `0x7000c8f5f4` | slot 3: allocates a `0x20`-byte holder with `f_7001541064` and fills it with the `+0x2f0+0x10` descript... | I |
| `0x7000c8f638` | equality comparison of two holders over `+0x8` and the `+0x10`/`+0x18` pair, returning a bool | I |
| `0x7000c8f678` | reads the "`storyline_groups`" table ("`storyline_group`" key) out of `DATA_SL` and applies it vi... | C |
| `0x7000c8f71c` | copies the "`storyline_group`" entry from `DATA_SL_CURRENT` into `DATA_SL` and posts it through f... | C |
| `0x7000c8f7fc` | parses with atoi, applies `f_70005e6b40`, returns the `f_7000a64ba0` out value | I |
| `0x7000c8f874` | reads the "`intro_watched`" int from `DATA_SL_CURRENT` through `f_70007dbf20` and returns it | C |
| `0x7000c8f8c0` | constructor: zeroes `+0x98` and installs the vtable | I |
| `0x7000c8f8f4` | Storylines_Select vtable slot 0 base destructor: tail-calls `f_70007e10f0` | C |
| `0x7000c8f8f8` | destructor: calls `f_7000c8f8f4` then frees the object | I |
| `0x7000c8f91c` | Storylines_Select slot 6: clears the `+0x188` flag of the object at `+0xa98`, then tail-calls f_70007... | I |
| `0x7000c8f93c` | Storylines_Select slot 7: after `f_70007df4d0`, when bit 31 of `x1` is set it resolves `f_70008dc780` a... | I |
| `0x7000c8f9ac` | returns the pointer to the "`Storylines_Select`" name, at object`+0xba6` | C |
| `0x7000c8f9b8` | slot 10 result builder: writes the `+0xb80` descriptor and the `+0x718` vtable pointer into `x8`'s stri... | I |
| `0x7000c8f9dc` | deleting destructor of the string-like vtable `0x70021c7400`: tail-calls free | I |
| `0x7000c8f9e0` | `std::__1::basic_string`-style slot 2: range-checks `+0x18` then copies via strlen/memmove (`f_7001541`... | C |
| `0x7000c8fc28` | string slot 3 of vtable `0x70021c7400`: bounds check plus strlen/memmove copy sourced from `f_70008d`... | C |
| `0x7000c8fd88` | getter: returns the count at `+0x18` (slot 4 of vtable `0x70021c7400`) | I |
| `0x7000c8fd90` | constant getter returning 2 (slot 5 of vtable `0x70021c7400`) | I |
| `0x7000c8fd98` | slot 1 of vtable `0x70021c7440`: saves `x0` at `sp+0x8` and calls `f_7001541118` | I |
| `0x7000c8fdbc` | virtual thunk using the `+0x8` base and `+0x18`>>1 adjustment, jumping to slot `x4` (vtable `0x70021c7440`) | I |
| `0x7000c8fdd8` | slot 3: allocates a `0x20`-byte holder with `f_7001541064` and fills it with the `+0x430+0x10` descript... | I |
| `0x7000c8fe1c` | equality comparison of two holders over `+0x8` and the `+0x10`/`+0x18` pair, returning 1 on a match | I |
| `0x7000c8fe5c` | deleting destructor of vtable `0x70021c7478`: tail-calls free | I |
| `0x7000c8fe60` | vtable `0x70021c7478` slot 2: range-checks `x3` against `+0x18` then tail-calls `f_700089b3c0` | I |
| `0x7000c8feec` | slot 3 of vtable `0x70021c7478`: guards `x1`, `x3` and `x1`'s `+0xc0`, then tail-dispatches through `x1` | I |
| `0x7000c8ff3c` | getter: returns the count at `+0x18` (slot 4 of vtable `0x70021c7478`) | I |
| `0x7000c8ff44` | constant getter returning 1 (slot 5 of vtable `0x70021c7478`) | I |
| `0x7000c8ff4c` | slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` (vtable `0x70021c74b8`) | I |
| `0x7000c8ff70` | virtual thunk at `+0x10` with the `+0x20`>>1 adjustment, jumping to slot `x4` (1 trap site) | I |
| `0x7000c8ff90` | thin tail call into `f_7000c8ffa0`, the binder for the `"LOADING_TEXTURE"` label | C |
| `0x7000c8ffa0` | binder for "`LOADING_TEXTURE`"/"`NAME_TEXTURE`": fills the `+0x440` label record and tail-calls f_7... | C |
| `0x7000c90198` | Storylines_Loading slot 3: walks the `+0xa9` list using the `+0xa8` flag and loads its textures via f... | I |
| `0x7000c9023c` | constructor: clears `+0xd8` and three pointer pairs, installs vtable | I |
| `0x7000c90280` | vtable slot 0: releases the `+0xd0` subobject then `f_70007e10f0` | I |
| `0x7000c90304` | destructor: calls `f_7000c90280` then frees the object | I |
| `0x7000c90328` | slot 6 update: memmoves the `+0x2d8` string list, rebuilds via `f_700154104c` | I |
| `0x7000c9042c` | Storylines_Loading slot 7: tail-calls `f_70007df4d0` (the shared state update) | C |
| `0x7000c90430` | Storylines_Loading slot 8: looks up the string at `+0xba0` with `f_7000df0aa0` and sets the label tex... | I |
| `0x7000c904b8` | returns the pointer to the "`Storylines_Loading`" name, at object`+0xcb5` | C |
| `0x7000c904c4` | slot 10 result builder: writes the `+0xba8` descriptor and the `+0x718` vtable pointer into `x8`'s stri... | I |
| `0x7000c904e8` | deleting destructor of vtable `0x70021c7558`: tail-calls free | I |
| `0x7000c904ec` | vtable `0x70021c7558` slot 2: range-checks `x3` against `+0x18` then tail-calls `f_700089b3c0` | I |
| `0x7000c90578` | slot 3 of vtable `0x70021c7558`: guards `x1`, `x3` and `x1`'s `+0xc0`, then tail-dispatches through `x1` | I |
| `0x7000c905c8` | getter: returns the count at `+0x18` (slot 4 of vtable `0x70021c7558`) | I |
| `0x7000c905d0` | constant getter returning 1 (slot 5 of vtable `0x70021c7558`) | I |
| `0x7000c905d8` | slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` (vtable `0x70021c7598`) | I |
| `0x7000c905fc` | virtual thunk at `+0x10` with the `+0x20`>>1 adjustment, jumping to slot `x4` (vtable `0x70021c7598`) | I |
| `0x7000c90618` | deleting destructor of vtable `0x70021c75c0`: tail-calls free | I |
| `0x7000c9061c` | slot 2 of vtable `0x70021c75c0`: range check on `+0x18`, then tail-calls `f_700089ae80` with a `0x20`-byt... | I |
| `0x7000c90684` | slot 3 of vtable `0x70021c75c0`: indexes `x1`'s `+0xc0` array by `x3` (16-byte stride) and calls `f_700089`... | I |
| `0x7000c906d4` | getter: returns the count at `+0x18` (slot 4 of vtable `0x70021c75c0`) | I |
| `0x7000c906dc` | constant getter returning 3 (slot 5 of vtable `0x70021c75c0`) | I |
| `0x7000c906e4` | vtable `0x70021c7600` slot 1: tail-calls `f_70008b8530` | I |
| `0x7000c906e8` | virtual thunk using the `+0x8` base and `+0x18`>>1 adjustment, jumping to slot `x1` | I |
| `0x7000c90704` | equality comparison of two holders over `+0x8` and the `+0x10`/`+0x18` pair, returning a bool (3 trap s... | I |
| `0x7000c90750` | thin tail call into `f_7000c90760`, the binder for the `"NARRATIVE_DURATION_MINUTES"` label | C |
| `0x7000c90760` | narrative HUD binder: fills the `+0x710` record for "`SELECTED_STORYLINE`"/"`STORYLINE_STATUS`"/"... | C |
| `0x7000c90a90` | reads the "`storylines`" array, keys on "`storyline_group_id`" and copies the "`DATA_S`" cards ou... | C |
| `0x7000c90e84` | loads the "`SinglesMissionGroups`" field of the "`raid_groups`" table (via `f_7000a14188`) and appl... | C |
| `0x7000c90efc` | reads the "`group_ids`" array into a container and adds the locked groups through `f_7000c942c4` (i... | C |
| `0x7000c90f64` | builds the group list from "`group_ids`", filters on "`is_nlb`" and stores it through `f_7000a6fc7`... | C |
| `0x7000c9104c` | reads the "`set_ids`" array, then adds each reward row through `f_7000c94480` (display) and f_7000c... | C |
| `0x7000c910f0` | reads "`moment_ids`" for the `SinglesMissionSet`/`SinglesMission` tables and copies "`GroupId`"/"... | C |
| `0x7000c91910` | loads a saved "`Situation`" (`balls`/`inning`/`inningIsTop`/`data`) through `f_7000a65a70` and rebu... | C |
| `0x7000c91cb0` | reads "`mission_ids`" and formats the "`SinglesMissionProgress`" summary with snprintf into the... | C |
| `0x7000c92228` | resolves the "`episode_id`" int (`+0x8` of the record) and writes the episode reference through f_7... | C |
| `0x7000c92340` | getter: returns the byte at object`+0x98` | I |
| `0x7000c92348` | sets the `+0x98` byte to 1 and returns 0 | I |
| `0x7000c92358` | reads the "`intro_watched`" flag of `DATA_S` and converts it to a bool through `f_7000a640d0` | C |
| `0x7000c923a8` | returns 0, an empty stub | H |
| `0x7000c923b0` | reads a 16-bit id and compares it with byte `+0x9b` | I |
| `0x7000c92414` | compares the "`completed_episodes`" and "`total_episodes`" values of `DATA_SL` and stores the res... | C |
| `0x7000c924b0` | compares the current "`episode`" number against "`episode_status`" and returns 1 when they differ | C |
| `0x7000c925bc` | checks the "`episode`" entry of `DATA_SL` through `f_70008bb110`/`f_70007dbf20` and returns a flag co... | C |
| `0x7000c92694` | clears flag `+0x9d` and returns whether it was set | I |
| `0x7000c926b0` | copies the "`accolade_card`" value into `DATA_S_ACCOLADE_CARD` through `f_70007dbf20`/`f_70007dc2bc` | C |
| `0x7000c927b0` | builds the `storyline` list from `DATA_S`/`DATA_SL`, calling `f_7000c94950` ("`storyline`") and f_7... | C |
| `0x7000c92910` | checks `f_70008898c4` then writes the magic sentinel `0xdeaddeafdeeddeed` | I |
| `0x7000c92968` | clears flag `+0x308` and returns whether it was set | I |
| `0x7000c929b4` | reads the "`received_storyline_reward`" bool from `DATA_SL` and returns it | C |
| `0x7000c92a0c` | reads the "`outro_watched`" bool from `DATA_SL` and returns it | C |
| `0x7000c92a64` | reads the "`storyline_complete`" int from `DATA_SL` and returns it | C |
| `0x7000c92abc` | checks object at `+0x7e8` with state `+0x5c` equal 3 | I |
| `0x7000c92b20` | loads the "`storyline`" record named by "`storyline_complete`", stores its id at `+0xa4` and applie... | C |
| `0x7000c92d18` | grades the "`episode_number`"/"`response`" pair against `SINGLES_MOMENT_CRITERIA` and stores the... | C |
| `0x7000c92f70` | when the `+0xfd0` pointer is set, calls `f_7000a6fd10` then `f_7000a76130` | I |
| `0x7000c93020` | calls `f_7000c951d0` with the `+0x698` list then `f_7000a6f910` | C |
| `0x7000c9305c` | builds the "`Games_List`" rows: evaluates `SINGLES_MOMENT_CRITERIA` and adds each row with its "l... | C |
| `0x7000c93174` | looks up the "`Games_List`" container by name and returns its `+0xfd0` entry through `f_70008bb200` | C |
| `0x7000c931d4` | calls `f_70008dc780` when the `+0xfd0` pointer is set | I |
| `0x7000c931fc` | parses an id with atoi and applies `f_70005e6b40` | I |
| `0x7000c93290` | parses a value with atoi then calls `f_70005e6b40` | I |
| `0x7000c932f0` | constructor: installs vtable and clears `+0x98` through `+0x140` | I |
| `0x7000c93370` | slot 0 dtor: frees the `+0x158` list via `f_70008d8f78` | I |
| `0x7000c934d4` | destructor: calls `f_7000c93370` then frees the object | I |
| `0x7000c934f8` | Storylines_Main slot 6 reset: zeroes `+0xa4`/`+0x9d`, rebuilds the `+0xfd0` list via `f_7000a68310` and s... | C |
| `0x7000c93548` | Storylines_Main slot 7: after `f_70007df4d0`, on bit 31 of `x1` it reloads the list (`f_70008e1cec`) an... | I |
| `0x7000c93580` | Storylines_Main slot 8: builds the `storyline` screen text, using `std::__1::to_string` plus the "... | C |
| `0x7000c942c4` | allocates a `0x70`-byte `group` row and fills its "`name`"/"`description`"/"`texture_large`"/"... | C |
| `0x7000c94480` | adds one `reward` row, named via "`REWARD%d`", reading its "`type`"/"`display`"; skips when the +... | C |
| `0x7000c94580` | builds the `reward` bar: reads each "`reward`" with "`type`"/"`display`"/"`use_bar`" and appends... | C |
| `0x7000c94950` | copies the "`storyline`"/"`episode`" entry of `DATA_S` into the object with `f_70000e39f4` and writ... | C |
| `0x7000c94c40` | builds the storyline movie path and fills the `DATA_SL` `episode`/`video` record, including the... | C |
| `0x7000c951d0` | reads a moment's "`response`" object: `completed`/`timed`/`time_text` plus the `throw_hand` and... | C |
| `0x7000c954a0` | allocates a `0x70`-byte `moment` record, fills it from the `response`'s `large_texture` and adds it... | C |
| `0x7000c95740` | looks up the `DATA_ITEM_PLAYER` record through the `+0x698` global and copies its `throw_hand`/... | C |
| `0x7000c95818` | name getter for vtable `0x70021c7978` slot 4: returns the "`Storylines_Main`" literal at `+0x79e` | C |
| `0x7000c95824` | slot 10 name/value writer: puts the global string at `+0x718+0x10` and the value at global`+0xc00` in... | I |
| `0x7000c95848` | deleting-destructor thunk for vtable `0x70021c79e0` slot 1: tail-calls free on the object at `x0` | I |
| `0x7000c9584c` | string assignment (slot 2 of `0x70021c79e0`): size check against `+0x18`, then strlen/memmove and the... | I |
| `0x7000c95a94` | string assignment tail (slot 3): measures the source with strlen, memmoves into the `+0x18` buffer,... | I |
| `0x7000c95bf4` | slot 4 getter of vtable `0x70021c79e0`: returns the string size held at `+0x18` | I |
| `0x7000c95bfc` | slot 5 constant of vtable `0x70021c79e0`: returns 2, the string kind tag | I |
| `0x7000c95c04` | slot 1 of vtable `0x70021c7a20`: stores `x0` on the stack and calls `f_7001541118` to release the object | I |
| `0x7000c95c28` | pointer-to-member thunk: adds the packed `+0x18` adjustment to the `+0x8` base then tail-dispatches t... | I |
| `0x7000c95c44` | allocates `0x20` bytes, installs the vtable pair from global`+0xa10+0x10` and copies the `+0x8`/`+0x10` f... | I |
| `0x7000c95c88` | equality predicate: compares the `+0x8` pointers then the `+0x10` pairs and returns 1 only when both... | I |
| `0x7000c95cc8` | deleting-destructor thunk for vtable `0x70021c7a58` slot 1: tail-calls free | I |
| `0x7000c95ccc` | bounds-checked element access (slot 2): rejects `x3` >= `[x0+0x18]`, then tails `f_700089b3c0` with the... | I |
| `0x7000c95d58` | virtual dispatch (slot 3): if `x1` and its `+0xc0` field are non-null, tail-dispatches through that f... | I |
| `0x7000c95da8` | slot 4 getter of vtable `0x70021c7a58`: returns the element count at `+0x18` | I |
| `0x7000c95db0` | slot 5 constant of vtable `0x70021c7a58`: returns 1, the element kind tag | I |
| `0x7000c95db8` | sub-object destructor of vtable `0x70021c7a98`: calls `f_700088feb8` then tails the base destructor f... | I |
| `0x7000c95ddc` | pointer-to-member thunk over base `+0x10` and adjustment `+0x20`, tail-dispatching the resolved target | I |
| `0x7000c95e00` | big routine comparing key `+0x8` with `x1` and `+0x1c` ordering | I |
| `0x7000c95fd0` | one-line wrapper tail-calling `f_7000c95fe0`, the routine that fills the `CRITERIA_STATUS` criteria b... | C |
| `0x7000c95fe0` | initialises the result/reward panel at `+0x940`: `REWARDS`, `RESULT_TAB`, `ALLOW_SKIP` rows plus it... | C |
| `0x7000c96294` | resolves a storyline progress record (`DATA_PG_STORYLINE`, next/current episode) from... | C |
| `0x7000c966bc` | looks a `storyline` up by `storyline_id` in the `storyline` table (`DATA_C`) and returns 0 after... | C |
| `0x7000c96760` | builds the initial unlock criteria: walks `SinglesMissionSet`/`SinglesMission` (`GroupId`,... | C |
| `0x7000c97020` | parses the `Situation` packet (`version`, `inning`, `inningIsTop`, `balls`, runnerOnSecond) and r... | C |
| `0x7000c973b4` | combines flag bytes `+0x9a` and `+0x9b` into a result code | I |
| `0x7000c973e0` | reads `mission_id` of the current episode's `Mission` entry in `DATA_SL_PROG` | C |
| `0x7000c975d0` | sets flag `+0x309` to 1 on the current screen | I |
| `0x7000c975f0` | byte getter: returns the flag at `+0x98` | I |
| `0x7000c975f8` | reads the `DATA_C` flag "`storyline_group_complete`" through `f_7000a640d0` and returns it as a bool | C |
| `0x7000c97650` | queries the `+0xfd0` object then stores a result byte at `+0x9c` | I |
| `0x7000c97700` | Games_List moment flow: runs both list lookups, then the reward rows (`f_7000c985e0`) and the crite... | C |
| `0x7000c977b8` | checks whether the `Games_List` entry exists (`f_700088e520` then `f_700089de28`) and returns 0 eithe... | C |
| `0x7000c97818` | reads `episode_number` from `DATA_PG_NEXT_EPISODE` and stores it as a byte at `+0x9c` | C |
| `0x7000c978f4` | returns true when `+0xa4` and `+0x9c` are both zero | I |
| `0x7000c9790c` | sets flag `+0x30a` to 1 on the current screen | I |
| `0x7000c9792c` | sets flag `+0x308` to 1 on the current screen | I |
| `0x7000c9794c` | bool getter: returns 1 when the 32-bit field at `+0xa4` is non-zero | I |
| `0x7000c9795c` | sets flag `+0x9d` and decrements the `+0xa4` counter | I |
| `0x7000c97978` | parses a value with atoi then calls `f_70005e6b40` | I |
| `0x7000c979d8` | calls `f_7000e23ca0` with `x0`=2, `x2`=1 and limit `0x64` | I |
| `0x7000c97a14` | parses a value with atoi then calls `f_70005e6b40` | I |
| `0x7000c97a9c` | decrements `+0xa4` when flag `+0x9d` and float `+0xa8` allow | I |
| `0x7000c97ad4` | constructor: stores a double constant at `+0xa4`, installs vtable | I |
| `0x7000c97b50` | slot 0 dtor: releases the `+0x118` resource via `f_70015410b4` | I |
| `0x7000c97cac` | destructor: calls `f_7000c97b50` then frees the object | I |
| `0x7000c97cd0` | sets the int at `+0xa4` to 10 and the float at `+0xa8` to 1.0, then tails `f_7000aa617c` with `x0` = 6 | I |
| `0x7000c97d04` | clears the temp string at `sp+0x18`, then copies the global `+0xc50` into `x19` when `f_70008898c4` repor... | I |
| `0x7000c97d54` | post-game episode panel: reads the `DATA_PG_CURRENT_EPISODE` id at `+0xc58` and shows its... | C |
| `0x7000c98078` | requires the `+0xed8` list size at least 4, then big rebuild | I |
| `0x7000c980ec` | matches the screen name `Storylines_PostGame` with strcasecmp and pushes it through `f_7000aa617c` | C |
| `0x7000c98260` | parses a `moment` `response`: `success`, `winning_totals`, `large_texture`, and warns the `MblPxpR`... | C |
| `0x7000c985e0` | builds one `reward` row: reads `item_type`/`type`/`display`, formats `REWARD%d` and sets `use_bar` | C |
| `0x7000c987c0` | stashes the selected moment's `goals`, `criteria` and `status` into the... | C |
| `0x7000c989ec` | name getter for vtable `0x70021c7cc8` slot 4: returns the `Storylines_PostGame` literal at `+0x4fd` | C |
| `0x7000c989f8` | slot 10 name/value writer: the global string at `+0x718+0x10` and the value at global`+0xc68` into `x8` | I |
| `0x7000c98a1c` | deleting-destructor thunk for vtable `0x70021c7d30` slot 1: tail-calls free | I |
| `0x7000c98a20` | string assignment for the `PostGame` member (slot 2 of `0x70021c7d30`): `+0x18` size check, strlen/memm... | I |
| `0x7000c98c68` | string assignment tail for the `PostGame` member (slot 3): memmove into `+0x18` and release through f... | I |
| `0x7000c98dc8` | slot 4 getter of vtable `0x70021c7d30`: returns the size at `+0x18` | I |
| `0x7000c98dd0` | slot 5 constant of vtable `0x70021c7d30`: returns 2 | I |
| `0x7000c98dd8` | slot 1 of vtable `0x70021c7d70`: stores `x0` then calls `f_7001541118` to release it | I |
| `0x7000c98dfc` | pointer-to-member thunk: `+0x8` base plus the packed `+0x18` adjustment, then tail-dispatch | I |
| `0x7000c98e18` | allocates `0x20` bytes, installs the vtable pair from global`+0xd60+0x10` and copies `+0x8`/`+0x10` from `x19` | I |
| `0x7000c98e5c` | equality predicate for vtable `0x70021c7d70`: `+0x8` pointer then `+0x10` pair, returns 1 when equal | I |
| `0x7000c98e9c` | deleting-destructor thunk for vtable `0x70021c7da8` slot 1: tail-calls free | I |
| `0x7000c98ea0` | bounds-checked element access (slot 2 of `0x70021c7da8`): rejects `x3` >= `[x0+0x18]`, tails `f_700089b3c0` | I |
| `0x7000c98f2c` | virtual dispatch (slot 3): tail-dispatches through the non-null `+0xc0` field of `x1` | I |
| `0x7000c98f7c` | slot 4 getter of vtable `0x70021c7da8`: returns the count at `+0x18` | I |
| `0x7000c98f84` | slot 5 constant of vtable `0x70021c7da8`: returns 1 | I |
| `0x7000c98f8c` | sub-object destructor of vtable `0x70021c7de8`: calls `f_700088feb8`, then tails `f_70008b8530` | I |
| `0x7000c98fb0` | pointer-to-member thunk over base `+0x10` and adjustment `+0x20`, then tail-dispatch | I |
| `0x7000c98fcc` | deleting-destructor thunk for vtable `0x70021c7e10` slot 1: tail-calls free | I |
| `0x7000c98fd0` | element writer (slot 2 of `0x70021c7e10`): allocates `0x20` and tails `f_700089ae80` with the `+0xc0` ele... | I |
| `0x7000c99038` | element getter (slot 3): base + (`x3` << 4) indexing, calls `f_700089b160` with the `+0xc80` global | I |
| `0x7000c99088` | slot 4 getter of vtable `0x70021c7e10`: returns the count at `+0x18` | I |
| `0x7000c99090` | slot 5 constant of vtable `0x70021c7e10`: returns 3 | I |
| `0x7000c99098` | slot 1 of vtable `0x70021c7e50`: tails the base-class destructor `f_70008b8530` directly | I |
| `0x7000c9909c` | pointer-to-member thunk resolving the target through `x1`'s vtable, then tail-dispatch | I |
| `0x7000c990b8` | comparison for vtable `0x70021c7e50`: pointer then 16-byte tail of `x0`/`x1`, returns 0 or 1 | I |
| `0x7000c99100` | wrapper tail-calling `f_7000c99110`, the routine that fills the `VIDEO` row | C |
| `0x7000c99110` | fills the `VIDEO` row: sets the `+0x16` flag to 1, stores the name string and the fields at `+0xa30` | C |
| `0x7000c991f0` | resolves a video record (`DATA_V`/`DATA_E`) from `storyline_group_id`, `storyline_id`,... | C |
| `0x7000c9971c` | reads `intro_mission_id` from the `DATA_V` record, falling back to `mission_id`, and returns 0 | C |
| `0x7000c9978c` | loads the `loading_texture` and `name_texture` for a `storyline_id` from the `DATA_L` record | C |
| `0x7000c99a50` | byte getter: returns the flag at `+0x98` (callers use it after the loading_texture fill) | I |
| `0x7000c99a58` | computes an element count from `+0xd0` pointers and sets `+0x98` | I |
| `0x7000c99a98` | sets mode 2 at `+0xa8` then calls the `MovieSprite` updater | C |
| `0x7000c99ab8` | sets mode 1 at `+0xa8` then calls the `MovieSprite` updater | C |
| `0x7000c99ad8` | calls the `MovieSprite` updater when mode `+0xa8` is zero | C |
| `0x7000c99b14` | byte getter: returns the flag at `+0x99` | I |
| `0x7000c99b1c` | parses a value with atoi and stores it at `+0xb0` | I |
| `0x7000c99b68` | calls `f_70008dc780` twice and returns 0 | I |
| `0x7000c99b88` | reads the int `storyline_complete` from the `DATA_V` record and returns it | C |
| `0x7000c99bd4` | if flag `+0x9a` is set, calls the `MovieSprite` updater and returns it | C |
| `0x7000c99c08` | returns field `+0x1d0` of the current screen | I |
| `0x7000c99c28` | one-shot init: sets qword `+0x9c` to 3/1.0f and flag `+0x9b` | I |
| `0x7000c99c4c` | returns 0 if `+0x9c` is zero, else 1 or 2 by `+0xa8` | I |
| `0x7000c99c70` | decrements counter dword `+0x9c` while flag `+0x9b` set, returns pair | I |
| `0x7000c99ca8` | constructor: calls `f_70007e0f90`, inits `+0x98`, `+0x9c` and `+0xac` | I |
| `0x7000c99d10` | destructor: sets vtable, releases member `+0xd0`, calls base dtor `f_70007e10f0` | I |
| `0x7000c99e04` | deleting destructor: calls `0x7000c99d10` then operator delete | I |
| `0x7000c99e28` | resets the video panel: zeroes `+0xa4` and `+0xc0`, sets the `+0x9a` flag, int 3 at `+0x9c` and float 1.0... | I |
| `0x7000c99e64` | if the global at `+0xa98` has its `+0x188` byte set, tails `f_70008e1cec` with the object from `f_70008d`... | I |
| `0x7000c99e9c` | picks and pushes the storyline video: `intro_video` or `current_episode_video` from `DATA_V` unde... | C |
| `0x7000c9a1b4` | creates the `MovieSprite` for the storyline video and places it through `f_7000df2bb0` | C |
| `0x7000c9a308` | name getter for vtable `0x70021c8010` slot 4: returns the `Storylines_Video` literal at `+0x511` | C |
| `0x7000c9a314` | slot 10 name/value writer: string at global`+0x718+0x10` and the value at global`+0xce0` into `x8` | I |
| `0x7000c9a338` | deleting-destructor thunk for vtable `0x70021c8078` slot 1: tail-calls free | I |
| `0x7000c9a33c` | string assignment for the video member (slot 2 of `0x70021c8078`): `+0x18` size check, strlen/memmove... | I |
| `0x7000c9a584` | string assignment tail for the video member (slot 3): memmove into `+0x18` and release through f_70... | I |
| `0x7000c9a6e4` | slot 4 getter of vtable `0x70021c8078`: returns the size at `+0x18` | I |
| `0x7000c9a6ec` | slot 5 constant of vtable `0x70021c8078`: returns 2 | I |
| `0x7000c9a6f4` | slot 1 of vtable `0x70021c80b8`: stores `x0` then calls `f_7001541118` to release it | I |
| `0x7000c9a718` | pointer-to-member thunk: `+0x8` base plus the packed `+0x18` adjustment, then tail-dispatch | I |
| `0x7000c9a734` | allocates `0x20` bytes, installs the vtable pair from global`+0xa8+0x10` and copies the `+0x8` field of... | I |
| `0x7000c9a778` | equality predicate for vtable `0x70021c80b8`: `+0x8` pointer then `+0x10` pair, returns 0 or 1 | I |
| `0x7000c9a7b8` | deleting-destructor thunk for vtable `0x70021c80f0` slot 1: tail-calls free | I |
| `0x7000c9a7bc` | bounds-checked element access (slot 2 of `0x70021c80f0`): rejects `x3` >= `[x0+0x18]`, tails `f_700089b3c0` | I |
| `0x7000c9a848` | virtual dispatch (slot 3): tail-dispatches through the non-null `+0xc0` field of `x1` | I |
| `0x7000c9a898` | slot 4 getter of vtable `0x70021c80f0`: returns the count at `+0x18` | I |
| `0x7000c9a8a0` | slot 5 constant of vtable `0x70021c80f0`: returns 1 | I |
| `0x7000c9a8a8` | sub-object destructor of vtable `0x70021c8130`: calls `f_700088feb8`, then tails `f_70008b8530` | I |
| `0x7000c9a8cc` | pointer-to-member thunk over base `+0x10` and adjustment `+0x20`, then tail-dispatch | I |
| `0x7000c9a8e8` | deleting-destructor thunk for vtable `0x70021c8158` slot 1: tail-calls free | I |
| `0x7000c9a8ec` | element writer (slot 2 of `0x70021c8158`): allocates `0x20` and tails `f_700089ae80` with the `+0xc0` ele... | I |
| `0x7000c9a954` | element getter (slot 3): base + (`x3` << 4) indexing, calls `f_700089b160` with the `+0xcf8` global | I |
| `0x7000c9a9a4` | slot 4 getter of vtable `0x70021c8158`: returns the count at `+0x18` | I |
| `0x7000c9a9ac` | slot 5 constant of vtable `0x70021c8158`: returns 3 | I |
| `0x7000c9a9b4` | slot 1 of vtable `0x70021c8198`: tails the base-class destructor `f_70008b8530` directly | I |
| `0x7000c9a9b8` | pointer-to-member thunk resolving the target through `x1`'s vtable, then tail-dispatch | I |
| `0x7000c9a9d4` | comparison for vtable `0x70021c8198`: pointer then 16-byte tail of `x0`/`x1`, returns 0 or 1 | I |
| `0x7000c9aa20` | wrapper tail-calling `f_7000c9aa30`, the routine that writes the 1P_TEAM_INX row | C |
| `0x7000c9aa30` | fills the team-index row: writes the 1P/2P TEAM/AAA/AA `INDEX` strings and zeroes `+0x148`, `+0x2c8`, +... | C |
| `0x7000c9acec` | rebuilds the playoff team-select scroller rows (home/away, `%d-%d` labels) through the `f_7000c9b3`... | C |
| `0x7000c9b3d0` | formats a value: range-checks 30..94 then tails `f_7000416b40` | I |
| `0x7000c9b4d0` | format helper: range-checks input, calls `f_7001824b74`(`0x13`), tails `f_7000416b40` | I |
| `0x7000c9b5ac` | lookup: indexes dword table at `+0xcc4` by `f_700185bcf0` result minus 5 | I |
| `0x7000c9b608` | validates value in 30..94 and forwards to a sub-formatter | I |
| `0x7000c9b678` | clears the `0x29e8`-byte state block at `+0x29e0` via memset | I |
| `0x7000c9b6d4` | `TeamSelect` menu-hook thunk: tail-calls `f_7000c7be24` so every screen update runs the shared handler | I |
| `0x7000c9b6d8` | deleting destructor: calls `0x7000c9b6d4` then operator delete | I |
| `0x7000c9b6fc` | menu hook: calls `f_7000c7be28` then tails `f_7000c9b740` when set | I |
| `0x7000c9b740` | large menu update body: memsets the `0x38cc`-byte state and calls the `f_700185bc90`/`f_700185bf60`/f_7... | I |
| `0x7000c9c244` | setter storing the 16-bit argument at `+0x29e2` of the team-select object | I |
| `0x7000c9c250` | clears dword `+0x28` of object at `+0xda8`, reads word `+0x29e4` | I |
| `0x7000c9c2d4` | when `f_7000aac4c4` reports advance, refreshes the `TeamSelect_ToAdvance`/`TeamSelect_Reset` labels... | C |
| `0x7000c9c330` | scans the team rows at `+0xda8`/`+0x970` and re-applies the `TeamSelect` advance/reset labels | C |
| `0x7000c9c3f0` | returns true when `f_7001825c20`'s result equals zero | I |
| `0x7000c9c410` | selects word from `+0x29e4`/`+0x29e6` by flag `+0x29e0`, stores `+0x29f2` | I |
| `0x7000c9c4ec` | ORs two state queries; clears `+0x68` when both are false | I |
| `0x7000c9c530` | wrapper tail-calling `f_7000c9c540`, the routine that fills the `IS_SELECTED_TEAM_AVAIL` row | C |
| `0x7000c9c540` | fills the `TEAM`/`IS_SELECTED_TEAM_AVAIL` row: zeroes `+0x28` and the `+0x68` pair, sets `x0+0xde0`, ca... | C |
| `0x7000c9c658` | resets animation state: clears flag `+0x40` and zeroes `+0x28` pair | I |
| `0x7000c9c75c` | forwards dword at `+0x3c` to `f_700185c420` | I |
| `0x7000c9c764` | returns field `+0x3c` when lookup of `0x13` equals 5, else 2 | I |
| `0x7000c9c7b4` | parses argument with atoi and applies it as dword `+0x38` | C |
| `0x7000c9c7f8` | invokes callback at `+0x30` with args `+0x3c` and `+0x28` | I |
| `0x7000c9c89c` | initialises selection box: sets `+0x8`=1, zeroes `+0x10` and `+0x18` | I |
| `0x7000c9c8d0` | vtable slot 0 thunk of `0x70021c8238`: tail-calls `f_70008a6f34`, the table base teardown | I |
| `0x7000c9c8d4` | slot 1 thunk forwarding straight to the slot-0 thunk `f_7000c9c8d0` | I |
| `0x7000c9c8d8` | rebuilds one table row: frees the old row with `f_7000df0e34` then builds the replacement via f_700... | I |
| `0x7000c9c9e4` | element getter (slot 13): returns the `0x18`-byte element at index `x1` of the array at `+0xd90` | I |
| `0x7000c9c9f8` | grows the list at `+0xd90`: builds a `0x28`-byte element at index `x1` and calls `f_70008a8954`/`f_700088fe80` | I |
| `0x7000c9ca98` | dispatch thunk (slot 15): calls the first vtable slot of the object at `x2`, then tails `f_70008b8530` | I |
| `0x7000c9cad0` | element getter (slot 16): returns the `0x18`-byte element at index `x1` of the array at `+0xda0` | I |
| `0x7000c9cae4` | grows the list at `+0xda0`: builds a `0x28`-byte element at index `x1` and calls `f_70008a8954`/`f_700088fe80` | I |
| `0x7000c9cb84` | dispatch thunk (slot 18): calls the first vtable slot of `x2`, then tails `f_70008b8530` | I |
| `0x7000c9cbbc` | sub-object destructor of vtable `0x70021c8358`: calls `f_700088feb8`, then tails `f_70008b8530` | I |
| `0x7000c9cbe0` | pointer-to-member thunk over base `+0x10` and adjustment `+0x20`, then tail-dispatch | I |
| `0x7000c9cc00` | builds display text with snprintf, substituting `EMPTY` for blank fields | C |
| `0x7000c9cd50` | wrapper tail-calling `f_7000c9cd60`, the routine that fills the `STAT_VALUE` row | C |
| `0x7000c9cd60` | fills the `STAT_NAME`/`STAT_RANK`/`STAT_VALUE` row: swaps the `+0xdb8` pointer and copies `0x60` byte... | C |
| `0x7000c9cdfc` | `TeamStats` row rebuild: frees the old row with `f_7000df0e34` then rebuilds it via `f_7000cf9d68`/f_70... | C |
| `0x7000c9d014` | clears the `0x140`-byte block at `+0xc218` | I |
| `0x7000c9d054` | `TeamStats` vtable slot 0 thunk: tail-calls the destructor body `f_7000cfa138` | I |
| `0x7000c9d058` | deleting destructor: calls `0x7000c9d054` then operator delete | I |
| `0x7000c9d07c` | name getter for vtable `0x70021c8398` slot 4: returns the `TeamStats` literal at `+0x36e` | C |
| `0x7000c9d088` | slot 10 name/value writer: string at global`+0x718+0x10` and the value at global`+0xdb8` into `x8` | I |
| `0x7000c9d0ac` | deleting-destructor thunk for vtable `0x70021c8400` slot 1: tail-calls free | I |
| `0x7000c9d0b0` | bounds-checked element access (slot 2 of `0x70021c8400`): rejects `x3` >= `[x0+0x18]`, tails `f_700089b3c0` | I |
| `0x7000c9d13c` | virtual dispatch (slot 3): tail-dispatches through the non-null `+0xc0` field of `x1` | I |
| `0x7000c9d18c` | slot 4 getter of vtable `0x70021c8400`: returns the count at `+0x18` | I |
| `0x7000c9d194` | slot 5 constant of vtable `0x70021c8400`: returns 1 | I |
| `0x7000c9d19c` | sub-object destructor of vtable `0x70021c8440`: calls `f_700088feb8`, then tails `f_70008b8530` | I |
| `0x7000c9d1c0` | pointer-to-member thunk over base `+0x10` and adjustment `+0x20`, then tail-dispatch | I |
| `0x7000c9d1dc` | constructor: stores vtable `f_70007e0f90`()`+0x468` at `+0x0` | I |
| `0x7000c9d20c` | Tendencies vtable slot 0 thunk: tail-calls `f_70007e10f0` for the shared teardown | I |
| `0x7000c9d210` | deleting destructor: calls `0x7000c9d20c` then operator delete | I |
| `0x7000c9d234` | reads the `UNIVERSAL_PROFILE_VIEW` key from the global at `+0x160` and parses it into the tendency... | C |
| `0x7000c9d2e8` | name getter for vtable `0x70021c8468` slot 4: returns the `Tendencies` literal at `+0x2e1` | C |
| `0x7000c9d2f4` | slot 10 name/value writer: string at global`+0x718+0x10` and the value at global`+0xde8` into `x8` | I |
| `0x7000c9d318` | registers the `acquisitiontype` text handler: stores `x0` at `+0xdf0` and tails `f_70004b8eb8` with the... | C |
| `0x7000c9d340` | clears qword slots `+0xf28` and `+0xf30` | I |
| `0x7000c9d35c` | forwards pointer field `+0xdf0` to `f_70004b8f34` | I |
| `0x7000c9d38c` | bool property setter over `+0xdf0`, flags masked, to `f_70004b8f64` | I |
| `0x7000c9d3c0` | registers the `coachgrade` text handler: stores `x0` at `+0xe00` and tails `f_70004b8eb8` with the key... | C |
| `0x7000c9d3e8` | clears qword slots `+0xf38` and `+0xf40` | I |
| `0x7000c9d404` | forwards pointer field `+0xe00` to `f_70004b8f34` | I |
| `0x7000c9d434` | registers the `coachtype` text handler: stores `x0` at `+0xe10` and tails `f_70004b8eb8` with the key a... | C |
| `0x7000c9d45c` | clears qword slots `+0xf48` and `+0xf50` | I |
| `0x7000c9d478` | forwards pointer field `+0xe10` to `f_70004b8f34` | I |
| `0x7000c9d4a8` | registers the `coachview` text handler: stores `x0` at `+0xe20` and tails `f_70004b8eb8` with the key a... | C |
| `0x7000c9d4d0` | clears qword slots `+0xf58` and `+0xf60` | I |
| `0x7000c9d4ec` | forwards pointer field `+0xe20` to `f_70004b8f34` | I |
| `0x7000c9d51c` | bool property setter over `+0xe20` to `f_70004b900c` | I |
| `0x7000c9d550` | three-argument forwarder over `+0xe20` to `f_70004b9054` | I |
| `0x7000c9d58c` | registers the `contractaccepted` text handler: stores `x0` at `+0xe30` and tails `f_70004b8eb8` with th... | C |
| `0x7000c9d5b4` | clears qword slots `+0xf68` and `+0xf70` | I |
| `0x7000c9d5d0` | forwards pointer field `+0xe30` to `f_70004b8f34` | I |
| `0x7000c9d600` | registers the `contractcluboption` text handler: stores `x0` at `+0xe40` and tails `f_70004b8eb8` with... | C |
| `0x7000c9d628` | clears qword slots `+0xf78` and `+0xf80` | I |
| `0x7000c9d644` | forwards pointer field `+0xe40` to `f_70004b8f34` | I |
| `0x7000c9d674` | registers the `contractcountered` text handler: stores `x0` at `+0xe50` and tails `f_70004b8eb8` with t... | C |
| `0x7000c9d69c` | clears qword slots `+0xf88` and `+0xf90` | I |
| `0x7000c9d6b8` | forwards pointer field `+0xe50` to `f_70004b8f34` | I |
| `0x7000c9d6e8` | registers the `contractdecisionresponse` text handler: stores `x0` at `+0xe60`, tails `f_70004b8eb8` wi... | C |
| `0x7000c9d710` | clears qword slots `+0xf98` and `+0xfa0` | I |
| `0x7000c9d72c` | forwards pointer field `+0xe60` to `f_70004b8f34` | I |
| `0x7000c9d75c` | registers the `contractlength` text handler: stores `x0` at `+0xe70` and tails `f_70004b8eb8` with the... | C |
| `0x7000c9d784` | clears qword slots `+0xfa8` and `+0xfb0` | I |
| `0x7000c9d7a0` | forwards pointer field `+0xe70` to `f_70004b8f34` | I |
| `0x7000c9d7d0` | registers the `contractmanagement` text handler: stores `x0` at `+0xe80` and tails `f_70004b8eb8` with... | C |
| `0x7000c9d7f8` | clears qword slots `+0xfb8` and `+0xfc0` | I |
| `0x7000c9d814` | forwards pointer field `+0xe80` to `f_70004b8f34` | I |
| `0x7000c9d844` | bool property setter over `+0xe80` to `f_70004b900c` | I |
| `0x7000c9d878` | three-argument forwarder over `+0xe80` to `f_70004b9054` | I |
| `0x7000c9d8b4` | registers the `contractnegotiationsover` text handler: stores `x0` at `+0xe90`, tails `f_70004b8eb8` wi... | C |
| `0x7000c9d8dc` | clears qword slots `+0xfc8` and `+0xfd0` | I |
| `0x7000c9d8f8` | forwards pointer field `+0xe90` to `f_70004b8f34` | I |
| `0x7000c9d928` | registers the `contractnonegotiation` text handler: stores `x0` at `+0xea0`, tails `f_70004b8eb8` with... | C |
| `0x7000c9d950` | clears qword slots `+0xfd8` and `+0xfe0` | I |
| `0x7000c9d96c` | forwards pointer field `+0xea0` to `f_70004b8f34` | I |
| `0x7000c9d99c` | registers the `contractplayeroption` text handler: stores `x0` at `+0xeb0`, tails `f_70004b8eb8` with k... | C |
| `0x7000c9d9c4` | clears qword slots `+0xfe8` and `+0xff0` | I |
| `0x7000c9d9e0` | forwards pointer field `+0xeb0` to `f_70004b8f34` | I |
| `0x7000c9da10` | registers the `contractstatus` text handler: stores `x0` at `+0xec0` and tails `f_70004b8eb8` with the... | C |
| `0x7000c9da38` | clears qword slots `+0xff8` and `+0x1000` | I |
| `0x7000c9da54` | forwards pointer field `+0xec0` to `f_70004b8f34` | I |
| `0x7000c9da84` | bool property setter over `+0xec0` to `f_70004b8f64` | I |
| `0x7000c9dab8` | three-argument forwarder over `+0xec0` to `f_70004b8fa0` | I |
| `0x7000c9daec` | registers the `customgameentryexamples` text handler: stores `x0` at `+0xed0`, tails `f_70004b8eb8` wit... | C |
| `0x7000c9db14` | clears qword slots `+0x8` and `+0x10` | I |
| `0x7000c9db30` | forwards pointer field `+0xed0` to `f_70004b8f34` | I |
| `0x7000c9db60` | registers the `draftview` text handler: stores `x0` at `+0xee0` and tails `f_70004b8eb8` with the key a... | C |
| `0x7000c9db88` | clears qword slots `+0x18` and `+0x20` | I |
| `0x7000c9dba4` | forwards pointer field `+0xee0` to `f_70004b8f34` | I |
| `0x7000c9dbd4` | bool property setter over `+0xee0` to `f_70004b900c` | I |
| `0x7000c9dc08` | three-argument forwarder over `+0xee0` to `f_70004b9054` | I |
| `0x7000c9dc44` | registers the `gametimedec` text handler: stores `x0` at `+0xef0` and tails `f_70004b8eb8` with the key... | C |
| `0x7000c9dc6c` | clears qword slots `+0x28` and `+0x30` | I |
| `0x7000c9dc88` | forwards pointer field `+0xef0` to `f_70004b8f34` | I |
| `0x7000c9dcb8` | bool property setter over `+0xef0` to `f_70004b900c` | I |
| `0x7000c9dcec` | three-argument forwarder over `+0xef0` to `f_70004b9054` | I |
| `0x7000c9dd28` | registers the `gmgoal` text handler: stores `x0` at `+0xf00` and tails `f_70004b8eb8` with the key at +... | C |
| `0x7000c9dd50` | clears qword slots `+0x38` and `+0x40` | I |
| `0x7000c9dd6c` | forwards pointer field `+0xf00` to `f_70004b8f34` | I |
| `0x7000c9dd9c` | registers the `gmsubgoal` text handler: stores `x0` at `+0xf10` and tails `f_70004b8eb8` with the key a... | C |
| `0x7000c9ddc4` | clears qword slots `+0x48` and `+0x50` | I |
| `0x7000c9dde0` | forwards pointer field `+0xf10` to `f_70004b8f34` | I |
| `0x7000c9de10` | registers the `inbox` text handler: stores `x0` at `+0xf20` and tails `f_70004b8eb8` with the key at +0... | C |
| `0x7000c9de38` | clears qword slots `+0x58` and `+0x60` | I |
| `0x7000c9de54` | forwards pointer field `+0xf20` to `f_70004b8f34` | I |
| `0x7000c9de84` | bool property setter over `+0xf20` to `f_70004b8f64` | I |
| `0x7000c9deb8` | bool property setter over `+0xf20` to `f_70004b900c` | I |
| `0x7000c9deec` | three-argument forwarder over `+0xf20` to `f_70004b9054` | I |
| `0x7000c9df28` | registers the `minigames` text handler: stores `x0` at `+0xf30` and tails `f_70004b8eb8` with the key a... | C |
| `0x7000c9df50` | clears qword slots `+0x68` and `+0x70` | I |
| `0x7000c9df6c` | forwards pointer field `+0xf30` to `f_70004b8f34` | I |
| `0x7000c9df9c` | registers the `misc` text handler: stores `x0` at `+0xf40` and tails `f_70004b8eb8` with the key at `+0xada` | C |
| `0x7000c9dfc4` | clears qword slots `+0x78` and `+0x80` | I |
| `0x7000c9dfe0` | forwards pointer field `+0xf40` to `f_70004b8f34` | I |
| `0x7000c9e010` | bool property setter over `+0xf40` to `f_70004b8f64` | I |
| `0x7000c9e044` | bool property setter over `+0xf40` to `f_70004b900c` | I |
| `0x7000c9e078` | three-argument forwarder over `+0xf40` to `f_70004b9054` | I |
| `0x7000c9e0b4` | registers the `musictypes` text handler: stores `x0` at `+0xf50` and tails `f_70004b8eb8` with the key... | C |
| `0x7000c9e0dc` | clears qword slots `+0x88` and `+0x90` | I |
| `0x7000c9e0f8` | registers the `onlinefe` text handler: stores `x0` at `+0xf60` and tails `f_70004b8eb8` with the key at... | C |
| `0x7000c9e120` | clears qword slots `+0x98` and `+0xa0` | I |
| `0x7000c9e13c` | forwards pointer field `+0xf60` to `f_70004b8f34` | I |
| `0x7000c9e16c` | bool property setter over `+0xf60` to `f_70004b900c` | I |
| `0x7000c9e1a0` | three-argument forwarder over `+0xf60` to `f_70004b9054` | I |
| `0x7000c9e1dc` | forwards pointer field `+0xf60` to `f_70004b90d0` | I |
| `0x7000c9e214` | registers the `pendingtransactionsview` text handler: stores `x0` at `+0xf70`, tails `f_70004b8eb8` wit... | C |
| `0x7000c9e23c` | clears qword slots `+0xa8` and `+0xb0` | I |
| `0x7000c9e258` | forwards pointer field `+0xf70` to `f_70004b8f34` | I |
| `0x7000c9e288` | registers the `playereditorcolors` text handler: stores `x0` at `+0xf80`, tails `f_70004b8eb8` with key... | C |
| `0x7000c9e2b0` | clears qword slots `+0xb8` and `+0xc0` | I |
| `0x7000c9e2cc` | forwards pointer field `+0xf80` to `f_70004b8f34` | I |
| `0x7000c9e2fc` | registers the `playersearch` text handler: stores `x0` at `+0xf90` and tails `f_70004b8eb8` with the ke... | C |
| `0x7000c9e324` | clears qword slots `+0xc8` and `+0xd0` | I |
| `0x7000c9e340` | forwards pointer field `+0xf90` to `f_70004b8f34` | I |
| `0x7000c9e370` | three-argument forwarder over `+0xf90` to `f_70004b8fa0` | I |
| `0x7000c9e3a4` | bool property setter over `+0xf90` to `f_70004b900c` | I |
| `0x7000c9e3d8` | three-argument forwarder over `+0xf90` to `f_70004b9054` | I |
| `0x7000c9e414` | registers the `rosteractions` text handler: stores `x0` at `+0xfa0` and tails `f_70004b8eb8` with the k... | C |
| `0x7000c9e43c` | clears qword slots `+0xd8` and `+0xe0` | I |
| `0x7000c9e458` | forwards pointer field `+0xfa0` to `f_70004b8f34` | I |
| `0x7000c9e488` | bool property setter over `+0xfa0` to `f_70004b900c` | I |
| `0x7000c9e4bc` | three-argument forwarder over `+0xfa0` to `f_70004b9054` | I |
| `0x7000c9e4f8` | registers the `rttstooldescriptions` text handler: stores `x0` at `+0xfb0`, tails `f_70004b8eb8` with k... | C |
| `0x7000c9e520` | clears qword slots `+0xe8` and `+0xf0`, then tails `f_7000c9e550` | I |
| `0x7000c9e540` | wrapper tail-calling `f_7000c9e550`, the routine that writes the SOLO_Baserunning row | C |
| `0x7000c9e550` | fills the solo-skills row: writes the `SOLO_Contact`/Power/Fielding/Throwing/Baserunning labels a... | C |
| `0x7000c9e630` | `TeamSelect` handler: `f_7000df0e34` prologue, branches on arg 1 | C |
| `0x7000c9e72c` | registers the `scheduleview` text handler: stores `x0` at `+0xfc0` and tails `f_70004b8eb8` with the ke... | C |
| `0x7000c9e754` | clears qword slots `+0x200` and `+0x208` | I |
| `0x7000c9e770` | forwards pointer field `+0xfc0` to `f_70004b8f34` | I |
| `0x7000c9e7a0` | bool property setter over `+0xfc0` to `f_70004b900c` | I |
| `0x7000c9e7d4` | three-argument forwarder over `+0xfc0` to `f_70004b9054` | I |
| `0x7000c9e810` | registers the `schedulewarningbox` text handler: stores `x0` at `+0xfd0`, tails `f_70004b8eb8` with key... | C |
| `0x7000c9e838` | clears qword slots `+0x210` and `+0x218` | I |
| `0x7000c9e854` | forwards pointer field `+0xfd0` to `f_70004b8f34` | I |
| `0x7000c9e884` | bool property setter over `+0xfd0` to `f_70004b900c` | I |
| `0x7000c9e8b8` | three-argument forwarder over `+0xfd0` to `f_70004b9054` | I |
| `0x7000c9e8f4` | registers the `scoutdiscoveryposition` text handler: stores `x0` at `+0xfe0`, tails `f_70004b8eb8` with... | C |
| `0x7000c9e91c` | clears qword slots `+0x220` and `+0x228` | I |
| `0x7000c9e938` | bool property setter over `+0xfe0` to `f_70004b8f64` | I |
| `0x7000c9e96c` | registers the `scoutregion` text handler: stores `x0` at `+0xff0` and tails `f_70004b8eb8` with the key... | C |
| `0x7000c9e994` | clears qword slots `+0x230` and `+0x238` | I |
| `0x7000c9e9b0` | forwards pointer field `+0xff0` to `f_70004b8f34` | I |
| `0x7000c9e9e0` | registers the `teamneeds` text handler: stores `x0` at `+0x0` of the table and tails `f_70004b8eb8` wit... | C |
| `0x7000c9ea08` | forwards pointer field `+0x0` to `f_70004b8f34` | I |
| `0x7000c9ea38` | bool property setter over `+0x0` to `f_70004b8f64` | I |
| `0x7000c9ea6c` | registers the `todaysgames` text handler: stores `x0` at `+0x10` of the table and tails `f_70004b8eb8`... | C |
| `0x7000c9ea94` | clears qword slots `+0x250` and `+0x258` | I |
| `0x7000c9eab0` | forwards pointer field `+0x10` to `f_70004b8f34` | I |
| `0x7000c9eae0` | registers the `tradedecision` text handler: stores `x0` at `+0x20` of the table and tails `f_70004b8eb`... | C |
| `0x7000c9eb08` | clears qword slots `+0x260` and `+0x268` | I |
| `0x7000c9eb24` | forwards pointer field `+0x20` to `f_70004b8f34` | I |
| `0x7000c9eb54` | registers the `tradeinterestreason` text handler: stores `x0` at `+0x30` of the table, tails `f_70004b`... | C |
| `0x7000c9eb7c` | clears qword slots `+0x270` and `+0x278` | I |
| `0x7000c9eb98` | registers the `traderumors` text handler: stores `x0` at `+0x40` of the table and tails `f_70004b8eb8`... | C |
| `0x7000c9ebc0` | clears qword slots `+0x280` and `+0x288` | I |
| `0x7000c9ebdc` | forwards pointer field `+0x40` to `f_70004b8f34` | I |
| `0x7000c9ec0c` | bool property setter over `+0x40` to `f_70004b8f64` | I |
| `0x7000c9ec40` | registers the `tradeview` text handler: stores `x0` at `+0x50` of the table and tails `f_70004b8eb8` wi... | C |
| `0x7000c9ec68` | clears qword slots `+0x290` and `+0x298` | I |
| `0x7000c9ec84` | forwards pointer field `+0x50` to `f_70004b8f34` | I |
| `0x7000c9ecb4` | bool property setter over `+0x50` to `f_70004b900c` | I |
| `0x7000c9ece8` | three-argument forwarder over `+0x50` to `f_70004b9054` | I |
| `0x7000c9ed24` | queries `f_70018c90e0`, resets via `f_70018c90f0`, then game-state checks | I |
| `0x7000c9eeb4` | returns a value when state byte at `+0x970` is zero | I |
| `0x7000c9ef2c` | forwards state byte at `+0x970` to `f_700065f590` with 0 | I |
| `0x7000c9ef54` | reads `originalOrg`/`profileIndex` into a `TeamAssociation` record, formatting the numbers with l... | C |
| `0x7000c9f2e4` | calls `f_70007c84e8` and returns 0 | I |
| `0x7000c9f2fc` | calls `f_70007c8674` and returns 0 | I |
| `0x7000c9f314` | static init: iterates list `+0xc88` calling virtual with 1 under guard | I |
| `0x7000c9f3b0` | static init: iterates list `+0xc88` calling virtual with 0 under guard | I |
| `0x7000c9f44c` | tests a feature flag via `f_70005398c0` and inverts the result | I |
| `0x7000c9f470` | constructor: stores vtable `f_7000ab40f4`()`+0x5d8`, tails `f_7000ab41f8` | I |
| `0x7000c9f4a0` | `TitleLoadingScreen` vtable slot 0 thunk: tail-calls `f_7000ab41f8` | I |
| `0x7000c9f4a4` | deleting destructor: calls `0x7000c9f4a0` then operator delete | I |
| `0x7000c9f4c8` | `TitleLoadingScreen` setup: initialises `SaveUtil` and `BootFlowConfig`, then writes one byte through f... | C |
| `0x7000c9f55c` | `TitleLoadingScreen` teardown: resets the online keyboard state and difficulty index, then clears t... | C |
| `0x7000c9f590` | name getter for vtable `0x70021c85d8` slot 4: returns the `TitleLoadingScreen` literal at `+0x66f` | C |
| `0x7000c9f59c` | slot 10 name/value writer: string at global`+0x718+0x10` and the value at global`+0x70` into `x8` | I |
| `0x7000c9f5c0` | deleting-destructor thunk for vtable `0x70021c8640` slot 1: tail-calls free | I |
| `0x7000c9f5c4` | bounds-checked element access (slot 2 of `0x70021c8640`): rejects `x3` >= `[x0+0x18]`, tails `f_700089b3c0` | I |
| `0x7000c9f650` | virtual dispatch (slot 3): tail-dispatches through the non-null `+0xc0` field of `x1` | I |
| `0x7000c9f6a0` | slot 4 getter of vtable `0x70021c8640`: returns the count at `+0x18` | I |
| `0x7000c9f6a8` | slot 5 constant of vtable `0x70021c8640`: returns 1 | I |
| `0x7000c9f6b0` | sub-object destructor of vtable `0x70021c8680`: calls `f_700088feb8`, then tails `f_70008b8530` | I |
| `0x7000c9f6d4` | pointer-to-member thunk over base `+0x10` and adjustment `+0x20`, then tail-dispatch | I |
| `0x7000c9f6f0` | bool getter: returns 1 when the byte at `+0x3b8` equals 1 (the `PlayerCard` page slot) | I |
| `0x7000c9f700` | decides the `PlayerCard` prev/next button state from the bytes at `+0x3b8` and `+0x3bc` against `0x14`/0x... | C |
| `0x7000c9f75c` | returns 1 when byte at `+0x3b8` is 1 or 2 | I |
| `0x7000c9f770` | parses argument with atoi and applies it via `f_700077b3c0` | C |
| `0x7000c9f83c` | resets record: stores byte `+0x3b9`, clears `0x320` bytes at `+0x98` | I |
| `0x7000c9f8dc` | parses argument with atoi and refills the `0x320`-byte record | C |
| `0x7000c9fa08` | looks up a word with `f_70008bb110` and compares with byte `+0x3bb` | I |
| `0x7000c9fa60` | tail-call thunk into `f_7000c9fa70`, the slot-508 method that uses `"SHOW_SEC_FILTER"` | C |
| `0x7000c9fa70` | fills the `0x120`-byte table at `x0+0x3f0` from the `+0x90`/`+0xa0`/`+0xa8` loads ("`SEL_PLR_INX`", "`RANK`... | C |
| `0x7000c9fba4` | `TopProspects` view build (vtable slot 8): calls `f_7000df0e34`, then fills the list through `f_7000df`... | C |
| `0x7000c9ff14` | constructor: sets vtable, clears the `0x325`-byte object via memset | I |
| `0x7000c9ff50` | reset: clears `+0x3b8`, stores `+0x3b9`, tails `f_70007df4cc` | I |
| `0x7000ca0004` | tail-call thunk to `f_70007df4d0`; slot 7 of the `TopProspects` vtable, 4 bytes of code | C |
| `0x7000ca0008` | deleting destructor: calls `f_70007e10f0` then operator delete | I |
| `0x7000ca002c` | returns the object's `+0xe45` name pointer; this widget's "`TopProspects`" label accessor | C |
| `0x7000ca0038` | writes a 3-word view struct at `x8`: [`+0x718`]`+0x10` as the data pointer and [`+0x90`] dereferenced as... | I |
| `0x7000ca005c` | deleting-destructor thunk: tail-calls free on `x0` (vtable `0x70021c87b8` slot 1), no base destructor... | C |
| `0x7000ca0060` | keyed-lookup slot 2 (vtable `0x70021c87b8`): early-out when the `+0x18` key is below `x3`, else tail-ca... | I |
| `0x7000ca00ec` | slot 3 (vtable `0x70021c87b8`): rejects null `x1`, key below `x3`, or [`+0xc0`]==0, else indirect-dispatc... | I |
| `0x7000ca013c` | slot 4 getter (vtable `0x70021c87b8`): returns the qword stored at `+0x18` | I |
| `0x7000ca0144` | slot 5 of vtable `0x70021c87b8`: returns the constant 1 | I |
| `0x7000ca014c` | saves `x19`, calls `f_700088feb8`, then tail-calls `f_70008b8530` (vtable `0x70021c87f8` slot 1) | I |
| `0x7000ca0170` | adjustor thunk: builds the this-pointer as `+0x10` plus half of `+0x20`, then jumps through the slot... | I |
| `0x7000ca018c` | parses argument with atoi and dispatches through `f_70007815f0` | C |
| `0x7000ca01f8` | reads the "`PlayerCardPrevPlayer`"/"`PlayerCardNextPlayer`" input into `sp+0x1c` and compares it wi... | C |
| `0x7000ca0270` | tail-call thunk into `f_7000ca0280`, the slot-509 method that uses `"PLAYER_PROFILE"` | C |
| `0x7000ca0280` | fills the `0xa0`-byte table at `x0+0x4c0` from `+0xc8`/`+0xd8`/`+0xe0` ("`PLAYER_PROFILE`", "`TRADE_METRIC`... | C |
| `0x7000ca0350` | `TradeMetrics` view build (slot 8): `f_7000df0e34` then per-row `f_70007815f0` calls guarded by the `x22`... | C |
| `0x7000ca0534` | clears the `0x6838`-byte block at `+0x68d0` | I |
| `0x7000ca0584` | writes 0xb into the byte at `+0x68d0` when the index `x1` is at least 1, after calling `f_70007df4cc`;... | I |
| `0x7000ca05d0` | rebuilds the `0x6838`-byte block at `+0x68d0` via `f_70006b3ac0` | I |
| `0x7000ca0778` | teardown: calls `f_70007df4d0` then clears `0x6838` bytes at `+0x98` | I |
| `0x7000ca07a4` | deleting destructor: calls `f_70007e10f0` then operator delete | I |
| `0x7000ca07c8` | returns the object's `+0x498` name pointer; the "`TradeMetrics`" screen label | C |
| `0x7000ca07d4` | writes a 3-word view struct at `x8` from [`+0xc8`] (dereferenced) and [`+0x718`]`+0x10`, vtable `0x70021c8`... | I |
| `0x7000ca07f8` | slot-1 free thunk of vtable `0x70021c88b8`: tail-calls free on `x0` and never runs a destructor body | C |
| `0x7000ca07fc` | keyed-lookup slot 2 (vtable `0x70021c88b8`): `+0x18`-vs-`x3` compare with `CC_LS` early return, otherwise... | I |
| `0x7000ca0888` | slot 3 (vtable `0x70021c88b8`): three guards on `x1`, the `+0x18` key and [`+0xc0`], then an indirect dis... | I |
| `0x7000ca08d8` | slot 4 getter (vtable `0x70021c88b8`): returns the qword at `+0x18` | I |
| `0x7000ca08e0` | slot 5 of vtable `0x70021c88b8`: returns the constant 1 | I |
| `0x7000ca08e8` | calls `f_700088feb8` and then tail-calls `f_70008b8530`, keeping `x19` alive across the call (vtable 0x... | I |
| `0x7000ca090c` | adjustor thunk offsetting the this-pointer from the `+0x10`/`+0x20` pair before dispatching through s... | I |
| `0x7000ca0928` | resolves the "`league_slider`" record: `f_70008e04b0`/`f_70008eaa24` then `f_7000a15228` with the `+0xbd`... | C |
| `0x7000ca0a10` | the same "`league_id`" lookup routed through `f_7000ca40a8` and `f_7000a14e70`, with the two stack sl... | C |
| `0x7000ca0aa8` | thunk to `f_7000c7dea4`, the `"STADIUM_SELECT"` routine; body is one tail call plus one unreachable t... | C |
| `0x7000ca0ab0` | reads a word via `f_70008bb110` then updates through `f_7000ab1504` | I |
| `0x7000ca0ba0` | returns 2 when `f_7000c7d280` reports its state bit | I |
| `0x7000ca0bc0` | queries `f_700088fec0` for an object, then calls `f_70004bb8e0` | I |
| `0x7000ca0c6c` | returns the inverse boolean of `f_7000c7d830` | I |
| `0x7000ca0c88` | queries a dword, formats it with snprintf, stores the result | C |
| `0x7000ca0dac` | compares the incoming mode string (`x1+0x4df`) with "`SIMULATION`"/"`COMPETITIVE`" by strcmp and br... | C |
| `0x7000ca0ec0` | walks the list head at `+0x780`, testing the byte at `[x19]` through `f_7001819cd0` twice with `f_700181`... | C |
| `0x7000ca0f8c` | calls `f_7000c7c52c` and returns 0 | I |
| `0x7000ca0fa4` | passes the message "`The settings configurations have been modified.`" (`0x3e`/`0x3d` sizes) to f_700... | C |
| `0x7000ca1114` | reads block `+0x2a28`, calls `f_7000c7e590` then `f_70005e6b40` | I |
| `0x7000ca1220` | sets team association kind 1 via `f_7000c7bf50` | C |
| `0x7000ca1244` | sets team association kind 2 via `f_7000c7bf50` | C |
| `0x7000ca1268` | sets team association kind 3 via `f_7000c7bf50` | C |
| `0x7000ca128c` | returns the byte field at `+0x29d1` of the object at `x0` | I |
| `0x7000ca1298` | clears `+0x28d0` and classifies byte `+0x2a08` by range 1..5 | I |
| `0x7000ca12b8` | forwards state byte at `+0x970` to `f_700065f590` with 0 | I |
| `0x7000ca12e0` | checks whether field `+0xe0` of object from `f_7000d74bd4` equals 1 | I |
| `0x7000ca1328` | copies looked-up record byte `+0x10` into state `+0x2a09` | I |
| `0x7000ca1364` | writes byte `+0x2a09` into the looked-up record's `+0x10` | I |
| `0x7000ca13e0` | parses argument, rebuilds roster list, calls `f_7000ca4880` then `f_7000ca1bb0` | C |
| `0x7000ca147c` | parses the "`L1_R1_IN`" option string with atoi/operator new/memcpy into the buffers at `+0x3e04` a... | C |
| `0x7000ca1bb0` | sets mode bytes `+0x29d0`=6 and `+0x2a08`=1, allocates via operator new | I |
| `0x7000ca1d6c` | rebuilds league block at `+0x3e08` then calls `f_7000ca1bb0` | I |
| `0x7000ca1da4` | clears word `+0x3e08` when its flag bit is unset | I |
| `0x7000ca1e00` | builds a league key via `f_7000ca40a8` and memcmps it | C |
| `0x7000ca1f10` | iterates the `0x18`-stride vector `+0x2a10`..`+0x2a18` calling `f_7000ca3f50` | I |
| `0x7000ca2160` | selection change: bounds-checks `+0x3e00` then calls `f_7000ca3e10` | I |
| `0x7000ca22d0` | returns whether list `+0x2a10`..`+0x2a18` holds at least one entry | I |
| `0x7000ca22f8` | returns whether the list has 4+ entries and byte `+0x2a28` | I |
| `0x7000ca2348` | parses an index with atoi and applies it through `f_7000ca3e10` | C |
| `0x7000ca23e4` | parses an argument and targets list state at `+0x2a28` | C |
| `0x7000ca24b0` | looks up a word with `f_70008bb110` and applies it at `+0x2a28` | I |
| `0x7000ca2534` | looks up a word with `f_70008bb110` then updates `+0x2a28` state | I |
| `0x7000ca25d4` | returns the byte field at `+0x3e04` of the object at `x0`; 8-line getter with no strings or callees | I |
| `0x7000ca25e0` | parses argument then runs the entry-update path with `f_7000ca3f50` | C |
| `0x7000ca26f4` | queries a word then runs the update path with `f_7000ca3f50` | I |
| `0x7000ca27c4` | clamps table index `+0x2a2c` against `+0x3e00` and tests `+0x2a30`==`0x3c` | I |
| `0x7000ca2900` | looks up an "`Options_Table`" row via `f_700088e520`, masks the 6-bit field at `+0x26` and forwards i... | C |
| `0x7000ca2a10` | the same "`Options_Table`" lookup but keyed by `x2`, with an atoi conversion of the row text; three... | C |
| `0x7000ca2bc0` | tail-call thunk into `f_7000ca2bd0`, slot 510, the options-tab descriptor builder using "`GAMEPLAY_S`... | C |
| `0x7000ca2bd0` | fills the `0x440`-byte options-header descriptor at `x0+0x950` from `+0x110`/`+0x128`/`+0x130`/`+0x138`/`+0x14`... | C |
| `0x7000ca302c` | large virtual handler: `f_7000df0e34` guard then rebuilds the entry list | H |
| `0x7000ca394c` | copies 255 characters from `+0x744` with strncpy and maps a value | C |
| `0x7000ca3a2c` | resets member qwords `+0xb0`..`+0xf8` and copies a short name | C |
| `0x7000ca3ba0` | constructor: sets vtable, clears `+0x3e18`, calls `f_70008a8954` | I |
| `0x7000ca3cb0` | resolves a non-empty name via `f_7001819d80` and returns 1 | I |
| `0x7000ca3d00` | destructor: sets vtable, tests `+0x3e08` flag, calls `f_7000c7be24` | I |
| `0x7000ca3dc4` | deleting destructor: calls `0x7000ca3d00` then operator delete | I |
| `0x7000ca3de8` | tail-call thunk to `f_70007df4cc`, slot 6 of the `UserSettings` vtable (4 bytes of code) | C |
| `0x7000ca3dec` | calls `f_70007df4d0` then tail-calls `f_7000ca27c4` (`UserSettings` vtable `0x70021c8d40` slot 7) | C |
| `0x7000ca3e10` | selects the list entry at `+0x2a28` by index and refreshes it | I |
| `0x7000ca3f50` | rebuilds an entry's widgets through the `f_7000de` family | I |
| `0x7000ca40a8` | clears `0xc00` bytes at `+0x840` and builds a league id string | C |
| `0x7000ca419c` | reads `x1` fields and tail-forwards construction to `f_7000ca4894` | I |
| `0x7000ca4280` | returns the `+0xc52` name pointer; the "`UserSettings`" screen identifier | C |
| `0x7000ca428c` | writes a 3-word view struct at `x8` from [`+0x110`] dereferenced and [`+0x718`]`+0x10` (`UserSettings` vtab... | I |
| `0x7000ca42b0` | deleting destructor of the basic_string-keyed table: tail `f_70005b19d0`(free) at vtable `0x70021c8d`... | C |
| `0x7000ca42b4` | slot 2 of the basic_string-keyed table: `+0x18` key check against `x3` then strlen/memmove of the mat... | C |
| `0x7000ca44fc` | slot 3 of the same basic_string table: the same `+0x18` key guard, then `f_70008dc780` plus strlen/me... | C |
| `0x7000ca465c` | slot 4 getter (vtable `0x70021c8da8`): returns the qword at `+0x18`, one direct caller | I |
| `0x7000ca4664` | slot 5 of vtable `0x70021c8da8`: returns the constant 2 | I |
| `0x7000ca466c` | stores `x0` at `sp+0x8` and calls `f_7001541118`, a small allocating wrapper (vtable `0x70021c8de8` slot 1) | I |
| `0x7000ca4690` | adjustor thunk using the `+0x8` pointer and `+0x18` tag to form the this-pointer before dispatching t... | I |
| `0x7000ca46ac` | allocates `0x20` bytes with `f_7001541064` and fills a vtable-bearing object with [`+0xdd8`]`+0x10` and t... | I |
| `0x7000ca46f0` | equality predicate: compares the `+0x8` pointers and the `+0x10`/`+0x18` pair and returns 1 only when b... | I |
| `0x7000ca4730` | free-only slot 1 thunk of vtable `0x70021c8e20`: tail `f_70005b19d0`, no destructor work | C |
| `0x7000ca4734` | slot 2 (vtable `0x70021c8e20`): compares the `+0x18` key with `x3` and tail-calls `f_700089b3c0` when the... | I |
| `0x7000ca47c0` | slot 3 (vtable `0x70021c8e20`): returns early on null `x1`, low key or empty [`+0xc0`], else dispatches... | I |
| `0x7000ca4810` | slot 4 getter (vtable `0x70021c8e20`): returns the qword at `+0x18` | I |
| `0x7000ca4818` | slot 5 of vtable `0x70021c8e20`: returns the constant 1 | I |
| `0x7000ca4820` | calls `f_700088feb8` then tail-calls `f_70008b8530` with `x19` preserved (vtable `0x70021c8e60` slot 1) | I |
| `0x7000ca4844` | adjustor thunk: this-pointer from `+0x10` plus half of `+0x20`, then jump through slot `x4` (vtable 0x7... | I |
| `0x7000ca4860` | slot-1 free thunk of vtable `0x70021c8e88`; four bytes, tail-calls free and returns | C |
| `0x7000ca4864` | adjustor thunk that dispatches through slot index `x2` (not `x4`), offsetting by `+0x10` plus half of +... | I |
| `0x7000ca4880` | vector growth helper at `+0x4c0`: calls the length_error reporter `f_700000e650`, then tail-calls f_7... | C |
| `0x7000ca4894` | vector resize: compares (end-begin)>>2 with count, allocs and memmoves | I |
| `0x7000ca49e0` | vector insert: allocates new storage from begin/end, tail-calls `f_7000ca4cf8` | I |
| `0x7000ca4cf8` | vector reallocation using (end-begin)>>2 with memcpy and memmove | I |
| `0x7000ca4e3c` | second `vector` length_error path at `+0x4c0` that tail-calls `f_7000ca4e50`, the routine formatting... | C |
| `0x7000ca4e50` | rebuilds the coloured list rooted at `+0x10c9` from [`+0x6c0`], formatting each leaf through "... | C |
| `0x7000ca51e8` | reads script parameter and stores its byte at `+0x10c9` | I |
| `0x7000ca522c` | parses a script parameter then rebuilds fields near `+0x1008` | I |
| `0x7000ca5518` | `HireCoachScroller` page setup: bails to `f_7000aac4c4` on a null `x1`, then drives `f_700089de28`/f_7000... | C |
| `0x7000ca57a4` | guards on `+0x950` sign bit and `+0xff4`, then rebuilds list | I |
| `0x7000ca5af0` | bails when `+0x1000` pointer null or nibble at `+0x95c` zero | I |
| `0x7000ca5e04` | returns byte at `+0x1008`, or 0 when it equals 6 | I |
| `0x7000ca5e9c` | branches on byte `+0x1008` (5 or 6) then builds `f_7000df0950` result | I |
| `0x7000ca5f40` | plain tail-call thunk into `f_7000ca5f50`; the first of the two hops toward the coach-attribute table | I |
| `0x7000ca5f50` | second hop: tail-calls `f_7000ca5f60`, slot 511, the routine that uses `"COACH_ATTR_STR"` | C |
| `0x7000ca5f60` | builds the coach attribute table from `+0x158`/`+0x190`/`+0x1a0` ("`COACH`", "`ROLE`", "`TEAM_ABBR`") a... | C |
| `0x7000ca644c` | opens a list with `f_7000df0e34` then walks it via df0xxx accessors | I |
| `0x7000ca6730` | formats coach entries with snprintf "`%s/%s`", clears the qword at `+0x4c` and builds the `0xbf80000`... | C |
| `0x7000ca6b74` | float comparator on fields at `+0x8`, returns 1 when first <= second | I |
| `0x7000ca6b9c` | `ViewCoaches` list build (slot 8): `f_7000df0e34`, then 509 elided ops filling coach rows and "... | C |
| `0x7000ca73e4` | constructor: base `f_70007e0f90` then installs vtable pointer at +0 | I |
| `0x7000ca7580` | "`Coach View`" activate: stores self at `+0x10e8`, clears `+0x10f8` and rebuilds its labels via f_700... | C |
| `0x7000ca782c` | dispatches command 0..3 through byte table `+0xe68` to coach handlers | I |
| `0x7000ca7900` | clears `+0xff4` and qsorts a list when `+0x1008` flag is clear | I |
| `0x7000ca7bfc` | clears `+0x8a8` then tears down object from `+0x1c8` | I |
| `0x7000ca7c5c` | indexes 8-byte slot array at `+0x98` and dispatches its handler | I |
| `0x7000ca7d20` | loads object into a local then acts on `+0x950`, tail `f_70007e10f0` | I |
| `0x7000ca7e94` | indexes the `0x128`-byte coach records at `+0x8a8` by the `+0x950` slot and starts the "... | C |
| `0x7000ca80e0` | renders one coach row: reads the byte at `+0x1008`, and when it equals 6 formats the colours with s... | C |
| `0x7000ca84c0` | fills the "`HireCoachScroller`" list: guards the `+0x8a8` array against the `+0xff4` count, then form... | C |
| `0x7000ca85c8` | non-deleting destructor stub for the `ViewCoaches` widget: bare tail into `f_70007e10f0` | C |
| `0x7000ca85cc` | destructor: calls `f_70007e10f0` then frees this | I |
| `0x7000ca85f0` | returns the `+0x173` name pointer; the "`ViewCoaches`" screen identifier | C |
| `0x7000ca85fc` | writes a 3-word view struct at `x8` from [`+0x190`] and [`+0x718`]`+0x10` (`ViewCoaches` vtable slot 10) | I |
| `0x7000ca8620` | slot-1 free thunk (vtable `0x70021c8fd8`): the destructor body is only a tail call to free | C |
| `0x7000ca8624` | slot 2 (vtable `0x70021c8fd8`): compares the `+0x18` key against `x3` and falls through to tail-calls f... | I |
| `0x7000ca86b0` | slot 3 (vtable `0x70021c8fd8`): null/key/`+0xc0` guards, then a virtual dispatch through the pointer... | I |
| `0x7000ca8700` | slot 4 getter (vtable `0x70021c8fd8`): returns the qword at `+0x18` | I |
| `0x7000ca8708` | slot 5 of vtable `0x70021c8fd8`: returns the constant 1 | I |
| `0x7000ca8710` | calls `f_700088feb8` then tail-calls `f_70008b8530`, with `x19` kept in `sp+0x10` (vtable `0x70021c9018` sl... | I |
| `0x7000ca8734` | adjustor thunk from the `+0x10`/`+0x20` pair, jumping through slot `x4` (vtable `0x70021c9018` slot 2) | I |
| `0x7000ca8750` | free-only slot 1 thunk of vtable `0x70021c9040`; the object is released without running any base de... | C |
| `0x7000ca8754` | adjustor thunk offsetting the this-pointer by half of `+0x20` added to `+0x10`, then jump through `x4`... | I |
| `0x7000ca8770` | returns low byte of `f_700068ff20` result | I |
| `0x7000ca8788` | returns whether `f_7000717984`() is below `f_70007695b8`() | I |
| `0x7000ca87b4` | returns bit 0 of `f_700067d35c`() | I |
| `0x7000ca87cc` | returns 1 if `f_700076963c` else compares two further calls | I |
| `0x7000ca8828` | returns bit 0 of `f_7000763300`() | I |
| `0x7000ca8840` | returns bit 0 of `f_7000762240`() | I |
| `0x7000ca8860` | queries option `0x14` with `f_7001824b74` and tests result against 8 | I |
| `0x7000ca8934` | resolves an object through `f_70008898c4` and tests byte `+0x7e92` | I |
| `0x7000ca8994` | when byte `+0x16ce9` set, calls `f_70007aa010`(this`+0xc80`, `0x36`) | I |
| `0x7000ca89e0` | tail-call thunk into `f_7000ca89f0`, slot 512, which uses `"PROGRESS_BAR_CS_LABEL"` | C |
| `0x7000ca89f0` | fills the label table at `x0+0xf38` (`0xa0` bytes, `x8`=`0x21`) from `+0x1c8`/`+0x1d8`/`+0x1e0` ("... | C |
| `0x7000ca8ad8` | `FranchiseHome` list build (slot 8): `f_7000df0e34` then rows via `f_700073d284` with `f_7000c85074` form... | C |
| `0x7000ca8c80` | constructor: installs vtable from `f_7000c865ec` and zeroes `+0x16ce9` | I |
| `0x7000ca8cbc` | `FranchiseHome` refresh: calls `f_7000c86758`, then `f_7001812c90`(0xa, `0xffff`, `0xffff`) and `f_7000ca8d0`... | I |
| `0x7000ca8d00` | clears flag `+0x16ce9` and rebuilds object, tail `f_7000c867e4` | I |
| `0x7000ca8ddc` | tail-call thunk to `f_7000c867e4`, slot 7 of the `FranchiseHome` vtable | C |
| `0x7000ca8de0` | destructor: calls `f_7000c86730` then frees this | I |
| `0x7000ca8e04` | returns the `+0xa3d` name pointer; the "`FranchiseHome`" screen identifier | C |
| `0x7000ca8e10` | writes a 3-word view struct at `x8` from [`+0x1c8`] and [`+0x718`]`+0x10` (`FranchiseHome` vtable slot 10) | I |
| `0x7000ca8e34` | deleting-destructor thunk (vtable `0x70021c93f0` slot 1): tail-calls free on `x0` | C |
| `0x7000ca8e38` | slot 2 (vtable `0x70021c93f0`): the `+0x18`-vs-`x3` key guard, then a tail call to `f_700089b3c0` | I |
| `0x7000ca8ec4` | slot 3 (vtable `0x70021c93f0`): rejects `x1`==0, key below `x3`, or [`+0xc0`]==0, else dispatches through `x1` | I |
| `0x7000ca8f14` | slot 4 getter (vtable `0x70021c93f0`): returns the qword at `+0x18` | I |
| `0x7000ca8f1c` | slot 5 of vtable `0x70021c93f0`: returns the constant 1 | I |
| `0x7000ca8f24` | calls `f_700088feb8` and tail-calls `f_70008b8530` preserving `x19` (vtable `0x70021c9430` slot 1) | I |
| `0x7000ca8f48` | adjustor thunk (`+0x10` plus half of `+0x20`) dispatching through slot `x4` (vtable `0x70021c9430` slot 2) | I |
| `0x7000ca8f64` | when `f_70007b43c4` succeeds it loads the pointer at `sp+0x8` and calls `f_70007b42a0`; "`GM_DATA`"/"ra... | C |
| `0x7000ca9010` | builds the "`Franchise_Teams`"/"`user_controlled`" query (`0x29`/0x1/0x3 on the stack), allocates w... | C |
| `0x7000ca92bc` | sets the byte at `+0x29e0` to 1, then rebuilds the "`GM_DATA`" page through `f_7000c9c244` and f_7001... | C |
| `0x7000ca93f0` | reads script parameter and stores it near `+0x29e2` | I |

</details>

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
