_Tags: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region B, part 7 of 7: 726 functions read from their own code (214 confirmed by a string or a named callee, 510 inferred from the operations, 2 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x7000bc0000</code> to <code>0x7000bfffff</code> · 726 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000bd0360` | slot 5 of vtable `0x70021b9ca8` returns the constant 1 | I |
| `0x7000bd0368` | destructor body of 3-slot vtable `0x70021b9ce8`: `f_700088feb8` then tail-call `f_70008b8530` | I |
| `0x7000bd038c` | virtual thunk of vtable `0x70021b9ce8` slot 2: call the `x0+0x10` pointer biased by (`x0+0x20`)>>1 | I |
| `0x7000bd03a8` | slot 1 of the name-keyed map vtable `0x70021b9d10`: tail-calls free | C |
| `0x7000bd03ac` | name-keyed map insert/find (second instance, vtable `0x70021b9d10` slot 2): `+0x18` hint check plus s... | I |
| `0x7000bd05f4` | name-keyed map slot 3 for vtable `0x70021b9d10`: strlen/memmove key compare reaching `f_70000e3894` w... | I |
| `0x7000bd0754` | slot 4 getter of the `0x70021b9d10` map: returns the `+0x18` field | I |
| `0x7000bd075c` | slot 5 of the `0x70021b9d10` map returns the constant 2 | I |
| `0x7000bd0764` | constructor stub of vtable `0x70021b9d50`: spills `x0` and calls `f_7001541118` | I |
| `0x7000bd0788` | virtual thunk of vtable `0x70021b9d50` slot 2: dispatch the `x0+0x8` pointer biased by (`x0+0x18`)>>1 | I |
| `0x7000bd07a4` | allocates a `0x20`-byte node with `f_7001541064` and installs the vtable at `+0xd40+0x10`, the `+0x8` pay... | I |
| `0x7000bd07e8` | equality predicate comparing the `+0x8` pointer and the `+0x10` pair of both objects, returning 1 on... | I |
| `0x7000bd0828` | looks up id `0xd06` and reads its first field | I |
| `0x7000bd08b0` | wrapper that tail-calls `f_7000bd08c0`, the interested-colleges row publisher | C |
| `0x7000bd08c0` | writes the `0x60`-byte interested-college row at `x0+0xdf8` from the `+0xb00`/`+0xb18`/`+0xb20` fields and... | C |
| `0x7000bd09a0` | builds the `missions_progress` table: snprintf per `mission` entry, sets the `is_complete` flag a... | C |
| `0x7000bd0c40` | renders the Rtts_CollegeCommit tab: zeroed frame args into `f_7000df0e34`, then row work with f_700... | I |
| `0x7000bd0d80` | constructor clearing `+0x98` and `+0xa8`, installs vtable | I |
| `0x7000bd0db8` | virtual method qsorting entries after comparing count with 1 | I |
| `0x7000bd1190` | compares two records' first bytes via `f_70003fddc4` | I |
| `0x7000bd123c` | Rtts_CollegeCommit vtable slot 7: 4-byte thunk to `f_70007df4d0` | I |
| `0x7000bd1240` | destructor: calls `f_70007e10f0` then frees the object | I |
| `0x7000bd1264` | tab-name getter returning the `Rtts_CollegeCommit` label at widget offset `+0x78b` | C |
| `0x7000bd1270` | writes the `0x18`-byte descriptor at `x8` from the `+0x718+0x10` pointer and the entry at `+0xb00` | I |
| `0x7000bd1294` | slot 1 of list vtable `0x70021b9e20`: tail-calls free on the list object | C |
| `0x7000bd1298` | checked append for list vtable `0x70021b9e20`: `+0x18` end pointer vs `x3`, grow with `f_70008b84b0`/f_70... | I |
| `0x7000bd1324` | bounds-checked accessor of vtable `0x70021b9e20`: null `x1`, `+0x18` over `x3` or null `+0xc0` return early... | I |
| `0x7000bd1374` | slot 4 getter of vtable `0x70021b9e20`: returns the `+0x18` field | I |
| `0x7000bd137c` | slot 5 of vtable `0x70021b9e20` returns the constant 1 | I |
| `0x7000bd1384` | destructor body of 3-slot vtable `0x70021b9e60`: `f_700088feb8` then tail-call `f_70008b8530` | I |
| `0x7000bd13a8` | virtual thunk of vtable `0x70021b9e60` slot 2: call the `x0+0x10` pointer biased by (`x0+0x20`)>>1 | I |
| `0x7000bd13c4` | slot 1 of name-keyed map vtable `0x70021b9e88`: frees the map by tail-calling free | C |
| `0x7000bd13c8` | name-keyed map insert/find (third instance, vtable `0x70021b9e88` slot 2): `+0x18` hint check and str... | I |
| `0x7000bd1610` | name-keyed map slot 3 for vtable `0x70021b9e88`: strlen/memmove key walk ending in `f_70000e3894` on... | I |
| `0x7000bd1770` | slot 4 getter of the `0x70021b9e88` map: returns the `+0x18` field | I |
| `0x7000bd1778` | slot 5 of the `0x70021b9e88` map returns the constant 2 | I |
| `0x7000bd1780` | constructor stub of vtable `0x70021b9ec8`: spills `x0` and calls `f_7001541118` | I |
| `0x7000bd17a4` | virtual thunk of vtable `0x70021b9ec8` slot 2: dispatch the `x0+0x8` pointer biased by (`x0+0x18`)>>1 | I |
| `0x7000bd17c0` | allocates a `0x20`-byte node with `f_7001541064` and installs the vtable at `+0xeb8+0x10`, the `+0x8` pay... | I |
| `0x7000bd1804` | equality predicate comparing the `+0x8` pointer and the `+0x10` pair of `x0` and `x1`, returning 1 only w... | I |
| `0x7000bd1844` | guards on `f_7000aac4c4` then reads a halfword | I |
| `0x7000bd1984` | parses decimal string with strtoul into halfword `+0x9a` | I |
| `0x7000bd19c4` | reads halfword into `+0x9c` through `f_70008bb110` | I |
| `0x7000bd1a04` | reads halfword into `+0xa0` through `f_70008bb110` | I |
| `0x7000bd1a4c` | dispatches on `+0x108` type byte using upgrade helpers | C |
| `0x7000bd1bfc` | jump table at `+0x23` on type byte `+0x108` | I |
| `0x7000bd1d98` | parses decimal string with strtoul and applies the attribute | I |
| `0x7000bd1f64` | jump table at `+0x2b` on type byte `+0x108` | I |
| `0x7000bd20cc` | copies a string using strlen, memmove and strtoul | I |
| `0x7000bd22e4` | reads byte and rejects values above 0xa | I |
| `0x7000bd2340` | large record builder zeroing the `+0x10a` block, sets `+0xa2` = `0x100` | I |
| `0x7000bd3078` | sets the 16-bit field at `+0xa2` to `0x100` and returns 0 | I |
| `0x7000bd3088` | switch on type byte `+0x108` via table at `+0x6f` | I |
| `0x7000bd3140` | parses decimal string then applies upgrade through `f_7000440904` | I |
| `0x7000bd33a4` | parses decimal string and applies the upgrade record | I |
| `0x7000bd35e0` | jump table at `+0x83` on type byte `+0x108` | I |
| `0x7000bd3744` | switch on `+0x108` with table at `+0x87`, applies upgrade | C |
| `0x7000bd3890` | wrapper that tail-calls `f_7000bd38a0`, the add-effect page publisher | C |
| `0x7000bd38a0` | fills the `0x4a0`-byte perk page at `x0+0x2e8` with the list indexes, available tokens and mastery/ad... | C |
| `0x7000bd3d34` | constructor initialising the container at `+0x130`, then fills it | I |
| `0x7000bd3f1c` | `PerksProgression` on-enter: zeroes `+0x98`/`+0x9c`, stores `f_700044014c`'s result in `+0x9e`, sets `+0x12e`... | I |
| `0x7000bd3f80` | rebuilds the perk list: resizes the vector behind `+0xa8`, calls the `f_7000413e14`/`f_7000414e50` row... | I |
| `0x7000bd4428` | `PerksProgression` vtable slot 7: 4-byte thunk to `f_70007df4d0` | I |
| `0x7000bd442c` | large virtual dispatcher over `+0x108` attribute records | I |
| `0x7000bd5310` | range-checks two byte arguments against `0x3a` and 3 | I |
| `0x7000bd5398` | switch on `+0x108` via table at `+0xf2`, returns halfword | I |
| `0x7000bd5438` | switch on `+0x108` with table at `+0xf6` | I |
| `0x7000bd559c` | perk upgrade rule engine: tests each perk's trigger-timing, increased-effect and upgrade flags wi... | C |
| `0x7000bd6984` | compares two packed 16-bit values and their flag bits | I |
| `0x7000bd69b0` | destructor freeing list at `+0x140` then calling `f_70007e10f0` | I |
| `0x7000bd6a50` | destructor: calls `f_7000bd69b0` then frees the object | I |
| `0x7000bd6a74` | tab-name getter returning the `PerksProgression` label at widget offset `+0x239` | C |
| `0x7000bd6a80` | writes the `0x18`-byte descriptor at `x8` from the `+0x718+0x10` pointer and the entry at `+0xa60` | I |
| `0x7000bd6aa4` | slot 1 of list vtable `0x70021ba100`: frees the list object by tail-calling free | C |
| `0x7000bd6aa8` | checked append for list vtable `0x70021ba100`: `+0x18` end pointer vs `x3`, grow via `f_70008b84b0`/f_700... | I |
| `0x7000bd6b34` | bounds-checked accessor of vtable `0x70021ba100`: early return for null `x1`, `+0x18` over `x3` or null +... | I |
| `0x7000bd6b84` | slot 4 getter of vtable `0x70021ba100`: returns the `+0x18` field | I |
| `0x7000bd6b8c` | slot 5 of vtable `0x70021ba100` returns the constant 1 | I |
| `0x7000bd6b94` | destructor body of 3-slot vtable `0x70021ba140`: `f_700088feb8` then tail-call `f_70008b8530` | I |
| `0x7000bd6bb8` | virtual thunk of vtable `0x70021ba140` slot 2: call the `x0+0x10` pointer biased by (`x0+0x20`)>>1 | I |
| `0x7000bd6be0` | rehash: counts bits, `__next_prime`, calls `f_7000bd6f60` | I |
| `0x7000bd6f60` | allocates bucket nodes and relinks the list at `+0x0` | I |
| `0x7000bd71b0` | `std::vector` range guard: hands `x0+0x4c0` plus the `vector` length-error message to `f_700000e650` | C |
| `0x7000bd71d0` | sorts/rebuilds the perk rows: 35 indirect calls plus the five `f_7000bd7c90`..`f_7000bd8650` helpers... | I |
| `0x7000bd7c90` | container helper reading `LD32[x0]` and `LD32[x1-0x4]` | I |
| `0x7000bd7e40` | loops over entries seeded from `LD32[x0+0x0]` | I |
| `0x7000bd8000` | merge deciding on element distance against 5, calls `f_7000bd8480` | I |
| `0x7000bd8480` | invokes comparator through pointer at `[x4]` on two keys | I |
| `0x7000bd8650` | sort range: computes element count then calls `f_7000bd8b10` | I |
| `0x7000bd8b10` | recursive merge sort step on ranges with count 2 or more | I |
| `0x7000bd8cb0` | wrapper that tail-calls `f_7000bd8cc0`, the player-record page publisher | C |
| `0x7000bd8cc0` | fills the `0x4c0`-byte records page at `x0+0x7d8` with the callup indicator, point multiplier and cur... | C |
| `0x7000bd9174` | renders the RTTSOutlook screen: frame start with `f_7000df0e34`, then 801 elided ops formatting out... | C |
| `0x7000bd9e5c` | looks up id `0xd06` and formats it via `f_700185c230` | I |
| `0x7000bd9efc` | copies a string using length `LD32[x1+0x8]` and strncpy | I |
| `0x7000bd9f88` | copies a string using length `LD32[x1+0x8]` and strncpy | I |
| `0x7000bda014` | constructor initialising sub-objects at `+0x3310`, `+0x3d10`, `+0x511a` | I |
| `0x7000bda1d0` | virtual method scanning records based at `+0x511a` then calls `f_7000bda510` | I |
| `0x7000bda350` | looks up id `0xd06` and formats a value with %1.2f | C |
| `0x7000bda510` | clears `+0xb0`/`+0x8` and fills a vector of entries | I |
| `0x7000bdaa20` | copies `+0x98` to `+0x8` and looks up id `0xd06` | I |
| `0x7000bdab50` | looks up id `0xd06` and fills formatted string fields | I |
| `0x7000bdad90` | looks up id `0xd06`, strcpy name, stores it at `+0xa0` | I |
| `0x7000bdaff0` | RTTSOutlook on-exit: calls `f_70007df4d0` and resets the vector end pointer at `+0xa0` back to the +0... | I |
| `0x7000bdb020` | grows a vector, strcpy'ing the new element in | C |
| `0x7000bdb1ac` | memsets `0x106` bytes then builds a record | I |
| `0x7000bdb290` | memsets `0x106` bytes then builds an alternate record | I |
| `0x7000bdb374` | RTTSOutlook constructor: installs the vtable from `+0xc00+0x10`, releases the `+0x98` vector and tail... | I |
| `0x7000bdb3b4` | destructor freeing the `+0x98` vector then the object | I |
| `0x7000bdb3fc` | tab-name getter returning the `RTTSOutlook` label at widget offset `+0x149` | C |
| `0x7000bdb408` | writes the `0x18`-byte descriptor at `x8` from the `+0x718+0x10` pointer and the entry at `+0xc08` | I |
| `0x7000bdb42c` | slot 1 of list vtable `0x70021ba1d0`: frees the list object with a tail call to free | C |
| `0x7000bdb430` | checked append for list vtable `0x70021ba1d0`: compares the `+0x18` end pointer with `x3`, grows via f_... | I |
| `0x7000bdb4bc` | bounds-checked accessor of vtable `0x70021ba1d0`: three guard exits then an indirect dispatch throu... | I |
| `0x7000bdb50c` | slot 4 getter of vtable `0x70021ba1d0`: returns the `+0x18` field | I |
| `0x7000bdb514` | slot 5 of vtable `0x70021ba1d0` returns the constant 1 | I |
| `0x7000bdb51c` | destructor body of 3-slot vtable `0x70021ba210`: `f_700088feb8` then tail-call `f_70008b8530` | I |
| `0x7000bdb540` | virtual thunk of vtable `0x70021ba210` slot 2: call the `x0+0x10` pointer biased by (`x0+0x20`)>>1 | I |
| `0x7000bdb55c` | vector range guard: passes `x0+0x4c0` to `f_700000e650`, then tail-calls `f_7000bdb570` | C |
| `0x7000bdb570` | constructor installing vtable loaded from `+0x270` | I |
| `0x7000bdb5a0` | `PostseasonStateMode` vtable slot 0 body: tail-calls `f_7000ab3610` | I |
| `0x7000bdb5a4` | destructor: calls `f_7000bdb5a0` then frees the object | I |
| `0x7000bdb5c8` | empty function, 5 lines with no operations: a no-op slot 6 of the `PostseasonStateMode` vtable | I |
| `0x7000bdb5cc` | empty function, 5 lines with no operations: a no-op slot 7 of the `PostseasonStateMode` vtable | I |
| `0x7000bdb5d0` | tab-name getter returning the `PostseasonStateMode` label at widget offset `+0xb7d` | C |
| `0x7000bdb5dc` | writes the `0x18`-byte descriptor at `x8` from the `+0x718+0x10` pointer and the entry at `+0xb30` | I |
| `0x7000bdb600` | slot 1 of list vtable `0x70021ba2e8`: tail-calls free on the list object | C |
| `0x7000bdb604` | checked append for list vtable `0x70021ba2e8`: `+0x18` end pointer vs `x3`, grow via `f_70008b84b0`/f_700... | I |
| `0x7000bdb690` | bounds-checked accessor of vtable `0x70021ba2e8`: null `x1`, `+0x18` over `x3` and null `+0xc0` all skip th... | I |
| `0x7000bdb6e0` | slot 4 getter of vtable `0x70021ba2e8`: returns the `+0x18` field | I |
| `0x7000bdb6e8` | slot 5 of vtable `0x70021ba2e8` returns the constant 1 | I |
| `0x7000bdb6f0` | destructor body of 3-slot vtable `0x70021ba328`: `f_700088feb8` then tail-call `f_70008b8530` | I |
| `0x7000bdb714` | virtual thunk of vtable `0x70021ba328` slot 2: call the `x0+0x10` pointer biased by (`x0+0x20`)>>1 | I |
| `0x7000bdb730` | parses an integer with atoi from the key/value string | I |
| `0x7000bdb790` | returns 1 when the byte at `+0x18c` is non-zero, otherwise 0 | I |
| `0x7000bdb7a0` | stores atoi result in byte `+0x18c` when it is 0 or 1 | I |
| `0x7000bdb7dc` | passes the dword at `+0x188` to `f_70006629b8` | I |
| `0x7000bdb7f8` | reads a halfword and checks the enabled byte `+0x18c` | I |
| `0x7000bdb870` | formats the name for id `+0x188` into a buffer | I |
| `0x7000bdb8c0` | wrapper that tail-calls `f_7000bdb8d0`, the league-highlight page publisher | C |
| `0x7000bdb8d0` | fills the league-highlight page at `x0+0x8b0` with the org count, stadium texture and team index, t... | C |
| `0x7000bdbad8` | constructor storing id at `+0x188` and setting `+0x18c` = `0xffff` | I |
| `0x7000bdbb60` | `StadiumAssign` on-enter: builds stadium rows from the `+0x6c0` list via `f_700185c0f0`/`f_700185c420`, t... | I |
| `0x7000bdbc70` | looks up a handle via `f_7000aa60e4` then applies the flag | I |
| `0x7000bdbcbc` | `StadiumAssign` on-exit: calls `f_70004a2590`, then tail-calls `f_70007df4d0` with the saved `x1` | I |
| `0x7000bdbce8` | renders the `StadiumAssign` tab: frame start via `f_7000df0e34`, then stadium rows and the `f_7000bdbf`... | I |
| `0x7000bdbfa0` | indexes 8-byte entries at `+0x110` for ids below 0xe | I |
| `0x7000bdbff4` | formats a name string from an id using two helpers | I |
| `0x7000bdc590` | destructor: calls `f_70007e10f0` then frees the object | I |
| `0x7000bdc5b4` | tab-name getter returning the `StadiumAssign` label at widget offset `+0xcd1` | C |
| `0x7000bdc5c0` | writes the `0x18`-byte descriptor at `x8` from the `+0x718+0x10` pointer and the entry at `+0xde8` | I |
| `0x7000bdc5e4` | slot 1 of list vtable `0x70021ba448`: frees the list object by tail-calling free | C |
| `0x7000bdc5e8` | checked append for list vtable `0x70021ba448`: `+0x18` end pointer vs `x3`, grow via `f_70008b84b0`/f_700... | I |
| `0x7000bdc674` | bounds-checked accessor of vtable `0x70021ba448`: rejects null `x1`, the `+0x18` bound over `x3` and a nu... | I |
| `0x7000bdc6c4` | slot 4 getter of vtable `0x70021ba448`: returns the `+0x18` field | I |
| `0x7000bdc6cc` | slot 5 of vtable `0x70021ba448` returns the constant 1 | I |
| `0x7000bdc6d4` | destructor body of 3-slot vtable `0x70021ba488`: `f_700088feb8` then tail-call `f_70008b8530` | I |
| `0x7000bdc6f8` | virtual thunk of vtable `0x70021ba488` slot 2: call the `x0+0x10` pointer biased by (`x0+0x20`)>>1 | I |
| `0x7000bdc714` | parses atoi and compares it with halfword `+0x98` | I |
| `0x7000bdc778` | player-card page step: reads the 16-bit index at `+0x98`, calls `f_700181a7e8` on `+0x760` and routes t... | C |
| `0x7000bdc7d0` | wrapper that tail-calls `f_7000bdc7e0`, the player-profile page publisher | C |
| `0x7000bdc7e0` | fills the `0x80`-byte player-profile row at `x0+0xa20` with the `PLAYER`/`PLAYER_INDEX`/`PLAYER_TEAM`... | C |
| `0x7000bdc898` | renders the `CommonQueries` tab: zeroed frame args into `f_7000df0e34`, then query rows using f_70018... | I |
| `0x7000bdc9f4` | constructor installing vtable from `+0x4d0` and clearing `+0x98` | I |
| `0x7000bdca28` | `CommonQueries` on-enter: calls `f_70007df4cc` and clears the 16-bit field at `+0x98` when `x1`-1 stays b... | I |
| `0x7000bdca58` | `CommonQueries` vtable slot 7: 4-byte thunk to `f_70007df4d0` | I |
| `0x7000bdca5c` | destructor: calls `f_70007e10f0` then frees the object | I |
| `0x7000bdca80` | tab-name getter returning the `CommonQueries` label at widget offset `+0x959` | C |
| `0x7000bdca8c` | writes the `0x18`-byte descriptor at `x8` from the `+0x718+0x10` pointer and the entry at `+0xbf8` | I |
| `0x7000bdcab0` | slot 1 of list vtable `0x70021ba548`: tail-calls free on the list object | C |
| `0x7000bdcab4` | checked append for list vtable `0x70021ba548`: `+0x18` end pointer vs `x3`, grow through `f_70008b84b0`/f... | I |
| `0x7000bdcb40` | bounds-checked accessor of vtable `0x70021ba548`: three early exits then an indirect dispatch throu... | I |
| `0x7000bdcb90` | slot 4 getter of vtable `0x70021ba548`: returns the `+0x18` field | I |
| `0x7000bdcb98` | slot 5 of vtable `0x70021ba548` returns the constant 1 | I |
| `0x7000bdcba0` | destructor body of 3-slot vtable `0x70021ba588`: `f_700088feb8` then tail-call `f_70008b8530` | I |
| `0x7000bdcbc4` | virtual thunk of vtable `0x70021ba588` slot 2: call the `x0+0x10` pointer biased by (`x0+0x20`)>>1 | I |
| `0x7000bdcbe0` | reads dword at `+0x6dbc` and queries `f_70006798a0` | I |
| `0x7000bdccf4` | range-tests byte at `+0x6de8` then calls `f_700068ff20` | I |
| `0x7000bdcd38` | returns the byte at `+0x6dc4` of the big RTTS screen object | I |
| `0x7000bdcd44` | tests byte at `+0x6de8` then dispatches to `f_70007109cc` | I |
| `0x7000bdcdf0` | guards on `f_70018260f0` then reads the member at `+0x350` | I |
| `0x7000bdce90` | tails `f_70007549c0` on the pointer at `+0x6db0` | I |
| `0x7000bdcea0` | returns the byte at `+0x6dd3` | I |
| `0x7000bdcea8` | returns the byte at `+0x6dd3` of the big RTTS screen object | I |
| `0x7000bdceb4` | returns 0 | I |
| `0x7000bdcebc` | parses atoi and stores a mode clamped to 3 | I |
| `0x7000bdcf44` | tests byte at `+0x6de8` within +5 of 6 | I |
| `0x7000bdcf5c` | parses atoi into a byte field | I |
| `0x7000bdcfc8` | returns whether the byte at `+0x6dfb` is non-zero | I |
| `0x7000bdcfdc` | checks bytes at `+0x6dfa` and `+0x6ded` against 6, 1, 4 | I |
| `0x7000bdd014` | sets byte `+0x6dd1` when index at `+0x6dfa` is at most 0xb | I |
| `0x7000bdd050` | returns the byte at `+0x6dd1` of the big RTTS screen object | I |
| `0x7000bdd05c` | sets the byte at `+0x6dd1` to 1 and returns 0 | I |
| `0x7000bdd070` | refreshes cache at `+0x6db0` then calls `f_7000bdd980` | I |
| `0x7000bdd100` | calls `f_70006abee8` on `+0x6db0` with argument 0 | I |
| `0x7000bdd120` | parses atoi and sets byte `+0x6dd4` | I |
| `0x7000bdd168` | sets the byte at `+0x6dd4` to 1 and returns 0 | I |
| `0x7000bdd17c` | returns the low bit of `f_7000755100` | I |
| `0x7000bdd194` | calls the `PlayerCard` helper on the `+0x6db0` object | C |
| `0x7000bdd1c0` | maps byte at `+0x6dec` to 1 or 2 above 5 | I |
| `0x7000bdd1e0` | parses atoi then fills the buffer at `+0x6dd8` | I |
| `0x7000bdd2d0` | checks packed bits `[x1+0x26]`&`0x3f` equal `0x13` | I |
| `0x7000bdd3b8` | parses an atoi index used at `+0x6dfa` | I |
| `0x7000bdd410` | wrapper that tail-calls `f_7000bdd420`, the pitcher-type roster page publisher | C |
| `0x7000bdd420` | fills the roster page at `x0+0xdb0` with reliever counts, roster colours and the filter, then tail-... | C |
| `0x7000bdd7e0` | constructor installing vtable and initialising members at `+0x6db8` | I |
| `0x7000bdd888` | `DepthChart` on-enter: builds the `+0xdc8` view from the `+0x548` collection, calls `f_7000bdd980`/f_7000... | I |
| `0x7000bdd930` | on argument 1 reloads dword `+0x6dbc` and refreshes | I |
| `0x7000bdd980` | master refresh rebuilding the `+0x6db8` map block | I |
| `0x7000bddc6c` | clears `+0x4ab8` and the `+0x6db0` cache on success | I |
| `0x7000bddd80` | `DepthChart` on-exit: clears `+0x6db0` and the byte at `+0x6dd1`, then tail-calls `f_70007df4d0` | I |
| `0x7000bddd90` | validates key via `f_7000bdde70` then stores the entry | I |
| `0x7000bdde70` | looks up a 4..7 key in the map at `+0x6db8` | I |
| `0x7000bddf54` | resizes the map at `+0x6db8` and reinserts entries | I |
| `0x7000bde0b0` | memsets an array whose element count derives from `x2` | I |
| `0x7000bde1e0` | serialises dword `+0x6dbc` through the lookup at `+0x6c0` | I |
| `0x7000bde310` | returns 3 when the record flag `+0xa2` is unset | I |
| `0x7000bde3b4` | compares the `f_7000711b1c` result with byte `+0x6dfc` + 1 | I |
| `0x7000bde458` | jump table at `+0x189` on index up to 4, returns 16-bit | I |
| `0x7000bde4f0` | looks up handles for elements and fills a vector | I |
| `0x7000bde804` | compares records by float at `+0x8` then int at `+0xc` | I |
| `0x7000bde864` | sign-extends the low 9 bits of dword `[x0+0x70]` | I |
| `0x7000bde8d0` | qsorts entries at `+0x6dbc` using the byte `+0x6deb` flag | I |
| `0x7000bdeb40` | memsets `0x5d0` bytes then builds entries via `f_7000bde0b0` | I |
| `0x7000bdf200` | memsets a `0x5d0`-byte scratch array then qsorts it | I |
| `0x7000bdf390` | memsets `0x5d0` bytes at `+0x3f18` and clears map `+0x6db8` | I |
| `0x7000bdf530` | qsorts the list at `+0x6deb` when `f_7000755100` is true | I |
| `0x7000bdf6fc` | clears the map at `+0x6dc5` and resets the 3-key lookup | I |
| `0x7000bdf7e0` | builds a two-name label from the record behind `x1` (its `+0xa2` byte) and passes it on through f_700... | C |
| `0x7000bdfc10` | rebuilds and qsorts the `+0x6db8` map entries | I |
| `0x7000bdfee0` | iterates from byte `+0x6de8` and reinserts map entries | I |
| `0x7000be0180` | walks map at `+0x6def` inserting handles taken from `+0x6c0` | I |
| `0x7000be0290` | groups entries at `+0x6db8` by the byte field `+0x6de8` | I |
| `0x7000be0650` | builds a sorted `0x5d0`-byte table based at `+0x6dbc` | I |
| `0x7000be0a10` | memsets `0x240` bytes and rebuilds the `+0x6db8` index | I |
| `0x7000be1290` | fills and qsorts a `0x5d0`-byte table based at `+0x6dbc` | I |
| `0x7000be1b88` | virtual formatter printing entry fields with `%s`, `%s` | C |
| `0x7000be23a0` | destructor: calls `f_70007e10f0` then frees the object | I |
| `0x7000be23c4` | tab-name getter returning the `DepthChart` label at widget offset `+0x807` | C |
| `0x7000be23d0` | writes the `0x18`-byte descriptor at `x8` from the `+0x718+0x10` pointer and the entry at `+0x558` | I |
| `0x7000be23f4` | slot 1 of the 3-slot vtable `0x70021ba8a0`: frees the object by tail-calling free | C |
| `0x7000be23f8` | virtual thunk of vtable `0x70021ba8a0` slot 2: call the `x0+0x10` pointer biased by (`x0+0x20`)>>1 | I |
| `0x7000be2414` | slot 1 of list vtable `0x70021ba8c8`: frees the list object by tail-calling free | C |
| `0x7000be2418` | checked append for list vtable `0x70021ba8c8`: `+0x18` end pointer vs `x3`, grow via `f_70008b84b0`/f_700... | I |
| `0x7000be24a4` | bounds-checked accessor of vtable `0x70021ba8c8`: early return for null `x1`, the `+0x18` bound over `x3`... | I |
| `0x7000be24f4` | slot 4 getter of vtable `0x70021ba8c8`: returns the `+0x18` field | I |
| `0x7000be24fc` | slot 5 of vtable `0x70021ba8c8` returns the constant 1 | I |
| `0x7000be2504` | destructor body of 3-slot vtable `0x70021ba908`: `f_700088feb8` then tail-call `f_70008b8530` | I |
| `0x7000be2528` | virtual thunk of vtable `0x70021ba908` slot 2: call the `x0+0x10` pointer biased by (`x0+0x20`)>>1, the... | I |
| `0x7000be2550` | wrapper that tail-calls `f_7000be2560`, the table-header row publisher | C |
| `0x7000be2560` | fills the `0x40`-byte table-header row at `x0+0xe28` with the header-tab label and goal level, then t... | C |
| `0x7000be25f8` | calls the `GM_DATA` handler `f_7000be27ec` with null | C |
| `0x7000be2614` | Goals tab handler: atoi's the argument, writes the result into the `+0x98` slot group and refreshes... | C |
| `0x7000be26ec` | advances the Goals sub-tab: increments the byte at `+0x9c` with wraparound at 2, then rebuilds the... | C |
| `0x7000be2788` | calls `f_7000be29d0` with the `f_700076c680` context | I |
| `0x7000be27a8` | constructor installing vtable from `+0x980`, clears `+0x98`/`+0x9c` | I |
| `0x7000be27e0` | `GmGoals` slot 6 setter: zeroes the `+0x98` field, then tail-calls `f_7000be27ec` to rebuild the goals... | C |
| `0x7000be27ec` | builds the GM goals screen from the "`GOALS`"/"`GM_DATA`" block, adding a progress row through f_... | C |
| `0x7000be28e4` | empty function, 5 lines: prologue and return only (`GmGoals` vtable slot 7) | I |
| `0x7000be28e8` | slot 8 widget pass: runs the `f_7000df0e34`/`f_7000df0aa0` layout helpers and steps the item list off... | I |
| `0x7000be29d0` | extracts an object via `f_70007cf940` then queries variants | I |
| `0x7000be2ab0` | builds one goal row's text from "`level`", "`description`", "`progress`"/"`total`"/"`count`" and... | C |
| `0x7000be2d04` | destructor: calls `f_70007e10f0` then frees the object | I |
| `0x7000be2d28` | returns the embedded `GmGoals` sub-object at `x0+0x7cc` (vtable slot 4 accessor) | C |
| `0x7000be2d34` | writes a `0x18`-byte descriptor {string pointer, length, `+0x738` pointer} into `x8` (slot 10) | I |
| `0x7000be2d58` | deleting destructor (vtable `0x70021ba9f8` slot 1): tail-calls free(`x0`) | C |
| `0x7000be2d5c` | type-checked cast helper: bails with `CC_LS` on the `+0x18` id compare, else calls `f_700089b3c0` with... | I |
| `0x7000be2de8` | checked indirect forwarder: rejects a null `x1` or null `x1+0xc0`, then tail-dispatches through the v... | I |
| `0x7000be2e38` | getter for the `+0x18` 64-bit id (vtable `0x70021ba9f8` slot 4) | I |
| `0x7000be2e40` | constant getter returning 1 (vtable `0x70021ba9f8` slot 5) | I |
| `0x7000be2e48` | two-stage teardown: saves `x19`, calls `f_700088feb8`, then tail-calls `f_70008b8530` | I |
| `0x7000be2e6c` | callable-invoke thunk: offsets `x0` by the `+0x20` tag bit and dispatches the vtable entry held in `x4` | I |
| `0x7000be2e88` | "HasInventoryData" probe: looks up "`PS_DATA`" and rebuilds the inventory from "items" and "bonus... | C |
| `0x7000be2f2c` | parses atoi into a byte field and returns 2 | I |
| `0x7000be2f74` | getter for the 32-bit counter at `+0x9c` | I |
| `0x7000be2f7c` | reads the `INV_DATA` "`item`" entry's "`brand_id`" and returns 2 when the key is found | C |
| `0x7000be30ac` | reads the bonus_per_game field via `f_7000be39d8` | C |
| `0x7000be3114` | looks up the caller's key in the `INV_DATA` "`item`" array, returning 2 when found and 0 otherwise | C |
| `0x7000be31c4` | "InventoryView" save path: compares the item counts and writes the user inventory through f_7000d... | C |
| `0x7000be3260` | 9-line thunk that tail-calls the "EQUIPPED" menu builder `f_7000be3270` | C |
| `0x7000be3270` | builds the 6-entry "`EQUIPPED`"/"`EARNINGS`" text table at `+0xed8` (`0x40`-byte stride) and tail-cal... | C |
| `0x7000be331c` | constructor installing vtable from `+0xaf8` and clearing `+0x98` | I |
| `0x7000be3358` | Partnerships constructor stub: tail-calls `f_70007e10f0` to set the vtable and the `+0x20` subtree | C |
| `0x7000be335c` | destructor: calls `f_7000be3358` then frees the object | I |
| `0x7000be3380` | Partnerships slot 6 init: calls `f_70007df4cc`, then clears the byte at `+0x98` and stores the result... | I |
| `0x7000be33ac` | Partnerships slot 7 update: runs the "FranchiseSponsorshipUpdate" refresh when the `+0x98` flag is... | C |
| `0x7000be33f8` | writes the "`sponsorships`" table: walks "`num_items`" entries, tests each with the has_item look... | C |
| `0x7000be36d4` | Partnerships slot 8 render: starts the df0e34 layout pass and fills the item rows through f_7000b... | C |
| `0x7000be37e4` | builds the "`item[%d].id`" key (offset `+0x6b`) and reads that field out of `INV_DATA` | C |
| `0x7000be38f0` | allocates a `0x70`-byte "`items`" record, fills it from `INV_DATA` and registers it via `f_7000d2540`... | C |
| `0x7000be39d8` | parses the "`items`" table into `PS_DATA`, reading each entry's "`type`" and "`bonus_per_game`" | C |
| `0x7000be3c50` | has_item test: builds key text in a `0x200`-byte memset buffer with sprintf/strcat and searches... | C |
| `0x7000be3e78` | returns the embedded `Partnerships` sub-object at `x0+0x9cc` | C |
| `0x7000be3e84` | writes a `0x18`-byte descriptor built from the `+0x770` and `+0x718` fields into `x8` (slot 10) | I |
| `0x7000be3ea8` | deleting destructor of the Partnerships helper vtable `0x70021bab70` (slot 1): tail-calls free(`x0`) | C |
| `0x7000be3eac` | type-checked cast helper for vtable `0x70021bab70`: id compare at `+0x18`, then `f_700089b3c0` with siz... | I |
| `0x7000be3f38` | checked indirect forwarder (slot 3 of `0x70021bab70`): needs `x1` and `x1+0xc0`, then `rt_dispatch` via +... | I |
| `0x7000be3f88` | getter for the `+0x18` 64-bit id (vtable `0x70021bab70` slot 4) | I |
| `0x7000be3f90` | constant getter returning 1 (vtable `0x70021bab70` slot 5) | I |
| `0x7000be3f98` | two-stage teardown for vtable `0x70021babb0`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000be3fbc` | callable-invoke thunk: adds the `+0x20` tag to the `+0x10` base pointer and dispatches entry `x4` | I |
| `0x7000be3fd8` | deleting destructor of the basic_string-shaped vtable `0x70021babd8`: tail-calls free(`x0`) | C |
| `0x7000be3fdc` | basic_string copy path: bounds-checks the `+0x18` length against `x3`, then rebuilds the buffer with... | C |
| `0x7000be4224` | second basic_string copy step: calls `f_70008dc780` before the same strlen/memmove buffer rebuild | C |
| `0x7000be4384` | returns the `+0x18` data pointer of the basic_string view (slot 4), read by `f_7000be4224` | C |
| `0x7000be438c` | constant getter returning 2 for the basic_string-shaped vtable slot 5 | I |
| `0x7000be4394` | small cleanup thunk: stores `x0` on the stack and calls `f_7001541118` | I |
| `0x7000be43b8` | callable-invoke thunk: offsets the `+0x8` base pointer by the `+0x18` tag and dispatches entry `x4` | I |
| `0x7000be43d4` | allocates a `0x20`-byte object, points it at the `0xc08+0x10` vtable and copies two fields of `x19` int... | I |
| `0x7000be4418` | equality predicate: compares the `+0x8` key and then the `+0x10` pair, returning 1 when both match | I |
| `0x7000be4458` | parses an atoi value and checks it via `f_70008bb110` | I |
| `0x7000be44ec` | hands the "`PlayerCardPrevPlayer`"/"NextPlayer" command to the `PlayerCard` view `f_70004d76d0` when... | C |
| `0x7000be4520` | reads a halfword then builds a record via `f_7000be5480` | I |
| `0x7000be4590` | calls `f_7000be5150` and returns 0 | I |
| `0x7000be45b0` | 16-byte thunk that tail-calls the `"TOTAL_PLYRSTAFF_PAYROLL_STR"` line builder `f_7000be45c0` | C |
| `0x7000be45c0` | fills the front-office payroll panel (`BUDGET_TAB`, `YEAR`, `EST_REVENUE`, `REVENUE_SHARING_STR`,... | C |
| `0x7000be4854` | Budget slot 8 rebuild: runs the df0e34 layout pass and rewrites the "`%d/%d`" progress rows | C |
| `0x7000be50b0` | constructor clearing `+0x98` to `+0x3c8` and memsetting from `+0xa0` | I |
| `0x7000be511c` | Budget slot 6 init: calls `f_7000be5150` first, then tail-calls `f_70007df4cc` with the saved `x1` | C |
| `0x7000be5150` | memsets `0x310` bytes at `+0xa0` then loads keys | I |
| `0x7000be547c` | 5-line forwarder (vtable `0x70021bacb0` slot 7): tail-calls `f_70007df4d0` unchanged | I |
| `0x7000be5480` | builds an entry list from two inputs and fills fields | I |
| `0x7000be56a8` | looks up two keys and compares their ids | I |
| `0x7000be57dc` | compares two objects by their leading 32-bit field and returns the difference | I |
| `0x7000be57ec` | destructor: calls `f_70007e10f0` then frees the object | I |
| `0x7000be5810` | returns the embedded `Budget` sub-object at `x0+0xe01` | C |
| `0x7000be581c` | writes a `0x18`-byte descriptor {pointer, 0, `+0x6c8` pointer} into `x8` (slot 10) | I |
| `0x7000be5840` | deleting destructor (vtable `0x70021bad18` slot 1): tail-calls free(`x0`) | C |
| `0x7000be5844` | type-checked cast helper for vtable `0x70021bad18`: id compare at `+0x18`, then `f_700089b3c0` with siz... | I |
| `0x7000be58d0` | checked indirect forwarder (slot 3 of `0x70021bad18`): null checks on `x1` and `x1+0xc0`, then `rt_dispatch` | I |
| `0x7000be5920` | getter for the `+0x18` 64-bit id (vtable `0x70021bad18` slot 4) | I |
| `0x7000be5928` | constant getter returning 1 (vtable `0x70021bad18` slot 5) | I |
| `0x7000be5930` | two-stage teardown for vtable `0x70021bad58`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000be5954` | callable-invoke thunk over the `+0x10` base pointer and `+0x20` tag (vtable `0x70021bad58`) | I |
| `0x7000be5970` | tests flag `0x19` on the object at `+0xa0` | I |
| `0x7000be5990` | returns the byte flag at `+0x119` | I |
| `0x7000be5998` | returns the byte flag at `+0x11a` | I |
| `0x7000be59a0` | combines totals at `+0x110` and `+0x12c` then tests the result | I |
| `0x7000be59dc` | returns the byte flag at `+0x11b` | I |
| `0x7000be59e4` | returns 0 | I |
| `0x7000be59f0` | initialises counters at `+0x110`/`+0x114` and creates an object | I |
| `0x7000be5c00` | compares the `f_70007695b8` and `f_7000717984` results | I |
| `0x7000be5c30` | loops over the list at `+0x98` counting entries | I |
| `0x7000be5ce4` | computes big_board_priority from fields `+0x110` and `+0x138` | C |
| `0x7000be5db8` | sets `+0xb0` = 4 and updates the object at `+0xa0` | I |
| `0x7000be5e80` | parses atoi and compares it with 3 | I |
| `0x7000be5ec4` | reads dword [object`+0x70`] of the `+0xa0` object | I |
| `0x7000be5f2c` | builds a `PlayerCard` when the `+0x11b` flag is set | C |
| `0x7000be5fc0` | parses atoi then recomputes the value at `+0x144` | I |
| `0x7000be603c` | parses atoi, reads `+0x15e`, calls `f_7001824b74` | I |
| `0x7000be6150` | parses atoi and recomputes counters from `+0x12c` | I |
| `0x7000be6280` | 16-byte thunk that tail-calls the `"SELECTED_AMATEUR"` panel builder `f_7000be6290` | C |
| `0x7000be6290` | fills the amateur draft panel (`SELECTED_FA`, `SELECTED_AMATEUR`, `FA_RANK`, `DRAFT_SIGNINGS`,... | C |
| `0x7000be691c` | constructor storing `+0xb0`/`+0xf8` then calling `f_7000be84cc` | I |
| `0x7000be69c0` | `ContractOffer` slot 6 init: fills `+0x110` and `+0x13c` from `f_700076c680`/`f_700071c900`, then calls f_7... | C |
| `0x7000be6ab0` | loops up to `0xc7` entries accumulating list statistics | I |
| `0x7000be6c20` | walks the `+0x98` list summing via `f_7000668ac0` | I |
| `0x7000be6d10` | sets `+0xb0` and updates the `+0xa0`/`+0xa8` record | I |
| `0x7000be6e38` | big-board table copy: per row strcpy/strncpy "`franchise_id`" and "`calendar_date`" and read "... | C |
| `0x7000be84cc` | switches on `+0xb0` value 1 or 2 and sets `+0x168` | I |
| `0x7000be8664` | slot 7 init: calls `f_70007df4d0`, clears the `+0xa0` pair and stores the result at `+0x114` | I |
| `0x7000be8690` | resets `+0x154`/`+0x130`/`+0x162` from the byte at `+0x15e` | I |
| `0x7000be87b0` | `ContractOffer` slot 8 render: df0e34 pass, then edits the offer rows through `f_7000769680`/`f_700076`... | C |
| `0x7000be8b98` | deleting destructor: base teardown `f_70007e10f0` then frees object | C |
| `0x7000be8bbc` | returns the embedded `ContractOffer` sub-object at `x0+0xd68` | C |
| `0x7000be8bc8` | writes a `0x18`-byte descriptor built from the `+0xfa0` pointer into `x8` (slot 10) | I |
| `0x7000be8bec` | deleting destructor (vtable `0x70021baf80` slot 1): tail-calls free(`x0`) | C |
| `0x7000be8bf0` | type-checked cast helper for vtable `0x70021baf80`: id compare at `+0x18`, then `f_700089b3c0` with siz... | I |
| `0x7000be8c7c` | checked indirect forwarder (slot 3 of `0x70021baf80`): returns early on null `x1`/`x1+0xc0`, else `rt_di`... | I |
| `0x7000be8ccc` | getter for the `+0x18` 64-bit id (vtable `0x70021baf80` slot 4) | I |
| `0x7000be8cd4` | constant getter returning 1 (vtable `0x70021baf80` slot 5) | I |
| `0x7000be8cdc` | two-stage teardown for vtable `0x70021bafc0`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000be8d00` | callable-invoke thunk over the `+0x10` base pointer and `+0x20` tag (vtable `0x70021bafc0`) | I |
| `0x7000be8d1c` | parses the prev/next-player request with `f_70008bb110` and the table lookups, then opens the Playe... | C |
| `0x7000be8e3c` | parses int with atoi then forwards to `f_7000be9110` | C |
| `0x7000be8ea0` | 16-byte thunk that tail-calls the `"NUM_SIGNINGS"` panel builder `f_7000be8eb0` | C |
| `0x7000be8eb0` | fills the signings list panel (`LIST_PLAYER`, `FILTER_TAB`, `ICON_TAB`, `IS_ALL`, `NUM_SIGNINGS`,... | C |
| `0x7000be8fc8` | constructor: zeroes `+0x98`,`+0xb2`,`+0xb0`,`+0xa0` then compares float | I |
| `0x7000be9008` | `LeagueSignings` slot 6 setup: rebuilds the `+0x308` list, memsets the scratch buffer and stores the... | C |
| `0x7000be9110` | fills record: memsets storage then calls `f_7001865014` and `f_700186518c` | C |
| `0x7000be925c` | virtual cleanup: memsets buffer at `+0xa0` then tears down base | C |
| `0x7000be92cc` | lookup record, zeroes caller out param, reads word `+0xb4` | I |
| `0x7000be9388` | `LeagueSignings` slot 8 render: df0e34 pass, then rebuilds each signing row from `f_700183a0b0`/f_700... | C |
| `0x7000be9660` | iterates records calling `f_700181a81c` per entry after `f_7001864fe4` | I |
| `0x7000be9744` | deleting destructor: base teardown then frees object | C |
| `0x7000be9768` | returns the embedded `LeagueSignings` sub-object at `x0+0xf53` | C |
| `0x7000be9774` | writes a `0x18`-byte descriptor built from the `+0xd0` pointer into `x8` (slot 10) | I |
| `0x7000be9798` | deleting destructor (vtable `0x70021bb080` slot 1): tail-calls free(`x0`) | C |
| `0x7000be979c` | type-checked cast helper for vtable `0x70021bb080`: id compare at `+0x18`, then `f_700089b3c0` with siz... | I |
| `0x7000be9828` | checked indirect forwarder (slot 3 of `0x70021bb080`): null checks then `rt_dispatch` through `+0x10` | I |
| `0x7000be9878` | getter for the `+0x18` 64-bit id (vtable `0x70021bb080` slot 4) | I |
| `0x7000be9880` | constant getter returning 1 (vtable `0x70021bb080` slot 5) | I |
| `0x7000be9888` | two-stage teardown for vtable `0x70021bb0c0`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000be98ac` | callable-invoke thunk over the `+0x10` base pointer and `+0x20` tag (vtable `0x70021bb0c0`) | I |
| `0x7000be98c8` | parses int, looks up container entry, returns handle | I |
| `0x7000be9a3c` | inverts byte at `+0xbc` when `f_700067e500` returns 15 | I |
| `0x7000be9a98` | parses int then compares against `f_7000676540` value | I |
| `0x7000be9b24` | parses argument and compares selector dword at `+0x3570` | I |
| `0x7000be9ba0` | indexes `0x28`-stride slots by byte `+0x358e`, tests word `+0xdc` | I |
| `0x7000be9c14` | reads slot byte `+0x358e` then calls `RemovedFromFABB` handler `f_7000678708` | C |
| `0x7000be9d68` | parses int and stores it into indexed slot via `f_700067f240` | I |
| `0x7000be9e34` | returns the byte flag at `+0x358e` | I |
| `0x7000be9e40` | rebuilds state then calls `f_700076cba0` with id `+0x3570`,7,1 | I |
| `0x7000be9e74` | resets `+0x3558` and `+0x3591` then rebuilds records | I |
| `0x7000bea188` | forwards to `f_7000bed530` motivation-cap query and returns 0 | I |
| `0x7000bea1a0` | reads bytes `+0x358e`,`+0x3590`,`+0x3591` of `0x28`-stride slot | I |
| `0x7000bea23c` | returns the byte flag at `+0x3590` | I |
| `0x7000bea248` | returns the byte flag at `+0x3591` | I |
| `0x7000bea254` | parses argument then reads word at `+0x3594` | I |
| `0x7000bea2cc` | returns the byte flag at `+0x358f` | I |
| `0x7000bea2d8` | parses argument then loads dword at slot`+0x760+0x38` | I |
| `0x7000bea330` | parses argument, calls `f_7000cca730`, returns 2 | I |
| `0x7000bea3cc` | thin wrapper calling `f_7000bec064`, returns 0 | I |
| `0x7000bea3e4` | tests slot word `+0xdc` equals 1 for index `+0x358e` | I |
| `0x7000bea414` | parses int argument with atoi, returns byte result | C |
| `0x7000bea480` | returns whether `f_700067e500` result differs from 15 | I |
| `0x7000bea49c` | passes slot byte `+0x358e` to `f_7000bee844`, returns bit | I |
| `0x7000bea4bc` | parses argument then forwards slot lookup to `f_7000680960` | I |
| `0x7000bea558` | parses argument and returns whether value is nonzero | I |
| `0x7000bea5a4` | parses argument and tests parsed value above 3 | I |
| `0x7000bea5f0` | clears `0x1a0e` bytes at `+0x13c` then rebuilds lists | C |
| `0x7000bea6d0` | memsets `0x1a0e`-byte block, resets `+0x358d`, rebuilds lists | C |
| `0x7000bea7b0` | clears `0x1a0e` bytes and byte `+0x3590`, rebuilds lists | C |
| `0x7000bea884` | calls `f_700076cba0` with id `+0x3570`, 7, 0 | I |
| `0x7000bea8a8` | parses int argument with atoi | C |
| `0x7000bea8f4` | parses argument and compares parsed word with 2 | I |
| `0x7000bea944` | looks up `+0x760` entry by word `+0xdc` then calls `f_700073a5b0` | I |
| `0x7000beaafc` | parses int and resolves `PlayerCard` entry via `f_70004d76d0` | C |
| `0x7000beac44` | parses int, finds `PlayerCard` via `f_70004d76d0`, returns 2 | C |
| `0x7000bead30` | tests flag byte at `+0x3591` equals zero | I |
| `0x7000bead44` | parses int, calls `f_7000679d9c`, then rebuilds via `f_7000bebc60` | I |
| `0x7000beaeac` | parses argument, edits slot `+0x358e+0xc`, calls `RemovedFromFABB` | C |
| `0x7000beb0ac` | inverts byte at `+0x358c` between 0 and 1 | I |
| `0x7000beb0c8` | parses int, updates setting via `f_7000677860`/`f_700076cba0`, rebuilds | I |
| `0x7000beb140` | parses argument, applies `f_70006778bc`, rebuilds via `f_7000bebc60` | I |
| `0x7000beb19c` | parses int and addresses byte `+0x358f` | I |
| `0x7000beb200` | parses int, clears block, rebuilds list tables | C |
| `0x7000beb310` | parses int, memsets block, rebuilds list tables | C |
| `0x7000beb434` | returns zero | H |
| `0x7000beb43c` | reads object at `+0x350`, tests word `+0x34` via `f_7000678d44` | I |
| `0x7000beb480` | reads slot `+0x358e` then tail-calls formatter `f_7000df0950` | I |
| `0x7000beb510` | 16-byte thunk that tail-calls the `"FALIST_PLYR_PTR"` panel builder `f_7000beb520` | C |
| `0x7000beb520` | fills the free-agent big board (`FREE_AGENT`, `FALIST_PLYR_PTR`, `REMOVED_FA_PTR`, `BB_SELECTION`... | C |
| `0x7000beba4c` | constructor: memsets `0x3427` bytes to `0xff` at `+0x13c` | C |
| `0x7000bebb10` | virtual update: if param >= 1 rebuilds via `f_7000bebc60` and `f_7000bec064` | I |
| `0x7000bebc60` | fills slot record: memset, store at `+0xc4`, may log duplicate assignment | I |
| `0x7000bec064` | rebuilds table at `+0x355e` from id `+0x3570`, stores counts | I |
| `0x7000bec508` | recomputes word count at `+0x3598` using `f_7000676edc` | I |
| `0x7000bec710` | initializes nested record `+0x98`/`+0x20` then base teardown `f_70007df4d0` | I |
| `0x7000beca48` | `FreeAgencyBigBoard` slot 7 forwarder: tail-calls `f_70007df4d0` unchanged | C |
| `0x7000beca4c` | validates index below 3, writes result through out pointer `x4` | I |
| `0x7000becb1c` | compares slot word `+0xdc` with 1 for index below 3 | I |
| `0x7000becba0` | large rebuild: zeroes `+0xdc`, calls accessors, tails `f_7000bee844` | I |
| `0x7000bed530` | team FA write-back: writes "`budget_remaining`" and "`has_swap_occured`" next to "`franchise_id`"... | C |
| `0x7000bee844` | indexed accessor: validates index below 3, stride `0x28` | I |
| `0x7000bee95c` | iterates container calling `f_7000beeba0` per entry | I |
| `0x7000beeba0` | sorts array with qsort and compares id at `+0x3570` | C |
| `0x7000beedec` | validates index and flag, writes through out pointer `x4` | I |
| `0x7000beee9c` | validates index then calls `f_700067e670` for out pointer | I |
| `0x7000beef50` | rebuilds list at `+0x78`: memset, qsort, `f_7000742b70` | C |
| `0x7000bef1ac` | large virtual handler: parses via `f_7000df0e34` then long dispatch | I |
| `0x7000bf0340` | deleting destructor: base teardown then frees object | C |
| `0x7000bf0364` | returns the embedded `FreeAgencyBigBoard` sub-object at `x0+0x78b` | C |
| `0x7000bf0370` | writes a `0x18`-byte descriptor built from the `+0x60` pointer into `x8` (slot 10) | I |
| `0x7000bf0394` | deleting destructor (vtable `0x70021bb5b8` slot 1): tail-calls free(`x0`) | C |
| `0x7000bf0398` | type-checked cast helper for vtable `0x70021bb5b8`: id compare at `+0x18`, then `f_700089b3c0` with siz... | I |
| `0x7000bf0424` | checked indirect forwarder (slot 3 of `0x70021bb5b8`): null checks then `rt_dispatch` through `+0x10` | I |
| `0x7000bf0474` | getter for the `+0x18` 64-bit id (vtable `0x70021bb5b8` slot 4) | I |
| `0x7000bf047c` | constant getter returning 1 (vtable `0x70021bb5b8` slot 5) | I |
| `0x7000bf0484` | two-stage teardown for vtable `0x70021bb5f8`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000bf04a8` | callable-invoke thunk over the `+0x10` base pointer and `+0x20` tag (vtable `0x70021bb5f8`) | I |
| `0x7000bf04c4` | looks up by id `+0xb4` via `f_7000680a20` then `f_7000680500` | I |
| `0x7000bf05bc` | tests AND of dwords `+0xa0`,`+0xa8`,`+0xb0` is zero | I |
| `0x7000bf05dc` | looks up `+0x760` entry by word `+0xc4`, calls `f_7000682b7c` | I |
| `0x7000bf0624` | getter for the 32-bit field at `+0xbc` | I |
| `0x7000bf062c` | parses one offseason-opportunity row: atoi's `player_id`, copies `franchise_id`/`calendar_date`,... | C |
| `0x7000bf1118` | looks up `+0x760` entry by `+0xc4` and tests first pointer | I |
| `0x7000bf117c` | branches on `f_700067e500` equal 15 then calls four setters | I |
| `0x7000bf12c0` | loops over list at `+0x6c0` calling `f_7000680c20` | I |
| `0x7000bf13d0` | parses id, calls `f_700067eab0`/`f_7000680a20`, then `RemovedFromFABB` | C |
| `0x7000bf1500` | walks `+0x760` list by `+0xc4` and stores a dword | I |
| `0x7000bf15d8` | finds `PlayerCard` for `+0xc4` entry then tails `f_7000df0950` | C |
| `0x7000bf1630` | 16-byte thunk that tail-calls the `"CALLING_AGENT_INX"` panel builder `f_7000bf1640` | C |
| `0x7000bf1640` | fills the free-agency opportunity panel (`OPPORTUNITY_TYPE`, `PLAYER_INDEX`, `IS_RIVAL_OPP`,... | C |
| `0x7000bf1774` | constructor sets state byte `+0x98` to 3, clears `+0xbc` | I |
| `0x7000bf17cc` | `FreeAgencyOpportunity` slot 6 init: for `x1` >= 1 stores `f_700076c680`'s result at `+0xb4`, zeroes `+0xb`... | C |
| `0x7000bf1824` | `FreeAgencyOpportunity` slot 8 render: df0e34 pass, then indexes the opportunity array with (`x20` +... | C |
| `0x7000bf1a68` | deleting destructor: base teardown then frees object | C |
| `0x7000bf1a8c` | returns the embedded `FreeAgencyOpportunity` sub-object at `x0+0x78b` | C |
| `0x7000bf1a98` | writes a `0x18`-byte descriptor built from the `+0x98` pointer into `x8` (slot 10) | I |
| `0x7000bf1abc` | deleting destructor (vtable `0x70021bb790` slot 1): tail-calls free(`x0`) | C |
| `0x7000bf1ac0` | type-checked cast helper for vtable `0x70021bb790`: id compare at `+0x18`, then `f_700089b3c0` with siz... | I |
| `0x7000bf1b4c` | checked indirect forwarder (slot 3 of `0x70021bb790`): null checks then `rt_dispatch` through `+0x10` | I |
| `0x7000bf1b9c` | getter for the `+0x18` 64-bit id (vtable `0x70021bb790` slot 4) | I |
| `0x7000bf1ba4` | constant getter returning 1 (vtable `0x70021bb790` slot 5) | I |
| `0x7000bf1bac` | two-stage teardown for vtable `0x70021bb7d0`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000bf1bd0` | callable-invoke thunk over the `+0x10` base pointer and `+0x20` tag (vtable `0x70021bb7d0`) | I |
| `0x7000bf1bec` | if word `+0xd46a` at most `0x12b` calls `f_7001824b74`(`0x24`) | I |
| `0x7000bf1c84` | parses argument then calls `f_70004b9dac` with format `%s` `%d` | C |
| `0x7000bf1cf8` | reads dword at `+0xd3fc` and passes it to `f_700077cff4` | I |
| `0x7000bf1d18` | indexes `0xa8`-stride array by `+0xd46a` then calls `f_700078d6f0` | I |
| `0x7000bf1dc4` | indexes `0xa8` array at `+0x488`, calls `f_700077e0e8` and `f_700077e6cc` | I |
| `0x7000bf1e48` | reads word at `+0xd3f8+0x72`, indexes `0xa8` array, calls `f_700077d22c` | I |
| `0x7000bf1eb4` | reads byte at slot`+0x4e8` for index `+0xd46a` | I |
| `0x7000bf1f30` | parses argument via `f_70008bb110` and returns 0 | I |
| `0x7000bf1f98` | tests byte at `+0xd460` for zero | I |
| `0x7000bf1fac` | parses argument, checks byte `+0x62` of block `+0xd3fc` | I |
| `0x7000bf2020` | parses argument then calls `f_70006abd30` with parsed word | I |
| `0x7000bf2090` | parses argument then calls `f_70018450e8` with local pointer | I |
| `0x7000bf21c8` | parses argument then calls `f_700079bfa0` | I |
| `0x7000bf2240` | parses argument, calls `f_7000bf5870`, stores pointer at `+0x3a8` | I |
| `0x7000bf2360` | parses two arguments, calls `f_70006abd30` and `f_700079bfa0` | I |
| `0x7000bf2444` | parses argument and uses offset `+0xd46a` | I |
| `0x7000bf248c` | parses argument, block `+0xd410`, calls `f_700047f190` | I |
| `0x7000bf2530` | parses argument and writes byte `+0xd45f` | I |
| `0x7000bf2588` | parses one argument then runs long per-slot update | I |
| `0x7000bf25dc` | decrements the selected-player index parsed by `f_70008bb110` and reopens the `PlayerCard` view | C |
| `0x7000bf266c` | routes the four next/prev their/our player commands, atoi'ing the argument and calling `f_7000bf4970` | C |
| `0x7000bf27c8` | steps the team-player index from `f_70008bb110` and opens the `PlayerCard` view for it | C |
| `0x7000bf2854` | parses argument, edits block `+0xd3fc`, calls `f_7000bf4d20` | I |
| `0x7000bf290c` | parses int, writes byte `+0xd45d`, calls `f_7000bf3814` | I |
| `0x7000bf2978` | advances counter `+0xd458` with wrap, then calls `f_7000bf4fa0` | I |
| `0x7000bf29b0` | reads pointer `+0x98`, dereferences `+0x70`, calls color helpers | I |
| `0x7000bf2a1c` | parses int, updates block `+0xd3fc`, calls `f_7000bf3814` | I |
| `0x7000bf2aac` | parses int, writes byte `+0xd461`, calls `f_7000bf3814` | I |
| `0x7000bf2b18` | parses int, writes block `+0xd464`, calls `f_7000bf3814` | I |
| `0x7000bf2b84` | parses int, writes byte `+0xd468`, calls `f_7000bf3814` | I |
| `0x7000bf2bf0` | stores `f_700076c680` result at `+0xd3fc` then refreshes | I |
| `0x7000bf2c24` | calls `f_7000bf3814` and returns 0 | I |
| `0x7000bf2c40` | 16-byte thunk that tail-calls the `"FAKE_TWITTER_HNDL"` panel builder `f_7000bf2c50` | C |
| `0x7000bf2c50` | fills the trade panel (`PENDING_PLYR`, `SELECTED_PLYR`, `ACTIVE_TRADE_IDX`, `ARE_NEUTRAL_MKTS`,... | C |
| `0x7000bf321c` | initializes nested object at `+0x40` and zeroes its fields | I |
| `0x7000bf3260` | sorts list sized by byte `+0x8c` with qsort | C |
| `0x7000bf33d0` | sorts second list sized by byte `+0x90` with qsort | C |
| `0x7000bf3540` | constructor: memsets `0xc580` bytes, builds nested object at `+0x40` | C |
| `0x7000bf36c0` | virtual update: memsets and rebuilds via `f_7000bf5c44` | I |
| `0x7000bf3814` | reads the trade state block at `+0xd3fc` (word +0 and byte `+0x69`) and tail-calls `f_7000bf5d50` | I |
| `0x7000bf38e4` | `TradeManagement` slot 7 forwarder: tail-calls `f_70007df4d0` unchanged | C |
| `0x7000bf38e8` | `TradeManagement` slot 8 render: df0e34 pass, indexes the `0x448`-stride trade entries and formats sa... | C |
| `0x7000bf4400` | builds string with strcat for case byte at most 9 | C |
| `0x7000bf4530` | concatenates strings with strlen and strcat for case at most 9 | C |
| `0x7000bf4650` | formats and appends text via `f_7000c9ec0c` then strcat | C |
| `0x7000bf4774` | compares id with `0x12b`, indexes `0xa8` record, calls `f_7001863ff4` | I |
| `0x7000bf4880` | dispatch on byte at most `0x61` comparing word `+0x98` | I |
| `0x7000bf4970` | appends a name to buffer with strlen and strcat | C |
| `0x7000bf4a40` | dispatches on byte at most `0x61`, stores entry at `+0x3a8` | I |
| `0x7000bf4d20` | resets byte `+0x62` of block `+0xd3fc`, walks `+0xd3dc` block | I |
| `0x7000bf4fa0` | large rebuild: memsets `0xc4e0` bytes at `+0xd3fc`, refills | C |
| `0x7000bf5870` | switches on byte `+0x69` of block `+0xd3fc`, calls color lookups | I |
| `0x7000bf5924` | switches on `+0x69`, calls `f_700079b2a8` and `f_700079b4f4` | I |
| `0x7000bf59e0` | memsets `0x620`-byte record then builds via `f_7001838b6c` | C |
| `0x7000bf5c44` | dispatches formatting to five helpers, returns bool | I |
| `0x7000bf5d50` | rebuilds `+0xd3e8` block over 11 entries calling `f_7000784e80` | I |
| `0x7000bf6140` | builds entry: stores byte `+0x64` and pointer at `+0x3a8` | I |
| `0x7000bf63b0` | formats two strings with `%s` `%s` into caller buffer | C |
| `0x7000bf6538` | formats two strings with `%s` `%s` and sets color | C |
| `0x7000bf6790` | copies name with strncpy, falls back to `EMPTY` label | C |
| `0x7000bf68ec` | formats two strings with `%s` `%s` and applies color | C |
| `0x7000bf6a40` | deleting destructor: base teardown then frees object | C |
| `0x7000bf6a64` | returns the embedded `TradeManagement` sub-object at `x0+0x370` | C |
| `0x7000bf6a70` | writes a `0x18`-byte descriptor built from the `+0x108` pointer into `x8` (slot 10) | I |
| `0x7000bf6a94` | deleting destructor (vtable `0x70021bbb60` slot 1): tail-calls free(`x0`) | C |
| `0x7000bf6a98` | type-checked cast helper for vtable `0x70021bbb60`: id compare at `+0x18`, then `f_700089b3c0` with siz... | I |
| `0x7000bf6b24` | checked indirect forwarder (slot 3 of `0x70021bbb60`): null checks then `rt_dispatch` through `+0x10` | I |
| `0x7000bf6b74` | getter for the `+0x18` 64-bit id (vtable `0x70021bbb60` slot 4) | I |
| `0x7000bf6b7c` | constant getter returning 1 (vtable `0x70021bbb60` slot 5) | I |
| `0x7000bf6b84` | two-stage teardown for vtable `0x70021bbba0`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000bf6ba8` | callable-invoke thunk over the `+0x10` base pointer and `+0x20` tag (vtable `0x70021bbba0`) | I |
| `0x7000bf6bc4` | parses argument and compares name with strcmp | C |
| `0x7000bf6cec` | reads flag `+0xad`, calls `f_700185a150` on `+0x4f8c8` object | I |
| `0x7000bf6d88` | parses argument then dispatches virtual method at vtable`+0x40` | I |
| `0x7000bf6ed4` | forwards flag byte `+0xe8` to `f_7000bfade0` | I |
| `0x7000bf6f00` | colour-picker command handler: strcmp's the name, then rebuilds the "`FavoriteColorSpriteUE_%d`"... | C |
| `0x7000bf7380` | returns the byte at `+0xe8` only when it is at least 0xb, else 0 | I |
| `0x7000bf7390` | returns the word at `+0xbc` only when it is at least 5, else 0 | I |
| `0x7000bf73a0` | getter for the byte flag at `+0xc8` | I |
| `0x7000bf73a8` | calls `f_700185a150`(`0x4c`) on `+0x4f8b8` object then `f_7000bfaf48` | I |
| `0x7000bf7404` | if object `+0x4f8b8` alive calls `f_70007ad8b0` with `+0xac` | I |
| `0x7000bf7440` | rebuilds every "`FavoriteColorSpriteUE_%d`" sprite from the current colour table under `+0x4f000` | C |
| `0x7000bf7944` | resets object at `+0x4f8c8` via `f_70007ad8fc`(0) | I |
| `0x7000bf7970` | parses argument, updates selector object `+0x4f8e0` via `f_7000bfb2d0` | I |
| `0x7000bf7a74` | getter for the byte flag at `+0xab` | I |
| `0x7000bf7a7c` | stores `x8` at `+0xd0` and returns 0 | I |
| `0x7000bf7a8c` | parses argument, steps byte `+0xc9` with limit 10 | I |
| `0x7000bf7bd0` | recomputes byte `+0xc9` from modes `+0xe8` and `+0xe9` | I |
| `0x7000bf7c2c` | adds step to byte `+0xc9` for modes 7 and 10 | I |
| `0x7000bf7c8c` | decrements byte `+0xc9` for modes 7 and 10 | I |
| `0x7000bf7cd0` | increments byte `+0xc9` clamped for modes 7 and 10 | I |
| `0x7000bf7d20` | loads team-color object `+0x4f8c0` and warns when missing | C |
| `0x7000bf8150` | builds `FavoriteColorSpriteUE` names and validates league colors | C |
| `0x7000bf84b8` | rebuilds team color textures through three helpers | C |
| `0x7000bf84f0` | clears byte `+0xc9` unless mode `+0xe8` is 7 or 10 | I |
| `0x7000bf850c` | calls `f_7000bfba48` and returns 0 | I |
| `0x7000bf8524` | calls `f_7000bfbe0c` and returns 0 | I |
| `0x7000bf8540` | colour-picker setup gated on the `+0xaa` flag: finds the Hue/`SatVal` selector widgets by name and po... | C |
| `0x7000bf896c` | parses a "`Color%d`" command and adds its index into the float at `+0xd0` | C |
| `0x7000bf8a70` | matches name case-insensitively with strcasecmp on `+0x4f8b8` object | C |
| `0x7000bf8b80` | "`Team%d`" command: adds the parsed team index into the float at `+0xd4` and warns when the MLB col... | C |
| `0x7000bf8c64` | reads the custom-team record at `+0xf8b8` and pushes its team_name_audio_id into the audio table | C |
| `0x7000bf8cd4` | parses argument and checks value at most 4 | I |
| `0x7000bf8d1c` | named color lookup on `+0x4f8b8` with strcasecmp then `f_700088fec0` | C |
| `0x7000bf8eb0` | copies name with strncpy and reads bytes `+0xe0`/`+0xe1` | C |
| `0x7000bf8f94` | second named-color lookup on `+0x4f8b8` via strcasecmp | C |
| `0x7000bf9124` | reads flags `+0xe0`/`+0xe1` then calls `f_700185f294` | I |
| `0x7000bf91b0` | third named-color lookup on `+0x4f8b8` via strcasecmp | C |
| `0x7000bf933c` | reads flags `+0xe0`/`+0xe1` then calls `f_700185f2c4` | I |
| `0x7000bf93c4` | if dword `+0xbc` at most 4 forwards it to `f_70008bb1a0` | I |
| `0x7000bf93f4` | parses int and adds it to byte `+0xc8` color index | C |
| `0x7000bf9468` | parses int and compares it with 10 | I |
| `0x7000bf94ac` | returns whether `f_7001825c20` result is above 0 | I |
| `0x7000bf94c8` | increments counter `+0x7c8` then tail-calls `f_7000df0950` | I |
| `0x7000bf9510` | 16-byte thunk that tail-calls the `"NUM_CATEGORIES"` panel builder `f_7000bf9520` | C |
| `0x7000bf9520` | fills the attributes colour panel (`CATEGORY_TAB`, `ATTR_TIP`, `ATTR_VALUE`, `COLOR_MODE`,... | C |
| `0x7000bf983c` | large update: clears `+0xa8`, calls color and dialog helpers | I |
| `0x7000bf9980` | `CustomTeamEdit` slot 6 init: caches the "`Custom Teams Audio`" index at `+0x8b6+0xda` and loads the... | C |
| `0x7000bf9bc4` | resets the colour picker: zeroes the `+0xd0` colour float and the `+0xc8` flag, then re-inits the Hue... | C |
| `0x7000bf9e40` | loads `frontend//CustomTeamNames.tdt`, atoi's its lines and sorts the name table with qsort | C |
| `0x7000bfa2f0` | loads `frontend//CustomTeamLocations.tdt`, atoi's its lines and sorts the location table with qsort | C |
| `0x7000bfa7a0` | virtual teardown: releases member `+0xb0` then zeroes object | I |
| `0x7000bfa8e4` | `CustomTeamEdit` slot 8 render: df0e34 pass, formats the "`%d / %d`" counter and strcpy's the edite... | C |
| `0x7000bfade0` | strcasecmp lookup of named color, special case 6 | C |
| `0x7000bfaf48` | calls `f_700185a150` with id `+0x9c` on `+0x4f8c8` object | I |
| `0x7000bfb03c` | three-way strcmp comparison returning -1, 0 or 1 | C |
| `0x7000bfb060` | regenerates the `HueTexture`/`SatValTexture` pair behind "`m_pTeamColorTex[%d]`" from the current... | C |
| `0x7000bfb2d0` | returns early if dword `+0xb0` equals argument, else updates colors | I |
| `0x7000bfb430` | rebuilds `+0x4f8c0` textures: parses color then updates resources | I |
| `0x7000bfb754` | byte-swaps color dword `+0x9c` and calls `f_70007ad3b4` | I |
| `0x7000bfb8ac` | copies 3 color bytes from `+0x2d8` into local `+0x1d` | I |
| `0x7000bfb960` | creates or refreshes one "`FavoriteColorSpriteUE_%d`" sprite for the colour index in `x1` | C |
| `0x7000bfba48` | resets team-color object `+0x4f8b8` and re-registers callbacks | I |
| `0x7000bfbe0c` | reads flag `+0x2b` of `+0x4f8b8`, calls `f_70004b4790` | I |
| `0x7000bfbef0` | formats the "`FavoriteColorSpriteUE_%d`" name with the byte in `x1` and fetches that sprite | C |
| `0x7000bfbfc0` | builds the "`MLBColor%d%d`" name from the league and colour indices and warns when the league is... | C |
| `0x7000bfc17c` | sets uniform color and warns if target is not a uniform | C |
| `0x7000bfd3ec` | deleting destructor: base teardown then frees object | C |
| `0x7000bfd410` | returns the embedded `CustomTeamEdit` sub-object at `x0+0x7c4` | C |
| `0x7000bfd41c` | writes a `0x18`-byte descriptor built from the `+0x3f0` pointer into `x8` (slot 10) | I |
| `0x7000bfd440` | deleting destructor (vtable `0x70021bc038` slot 1): tail-calls free(`x0`) | C |
| `0x7000bfd444` | type-checked cast helper for vtable `0x70021bc038`: id compare at `+0x18`, then `f_700089b3c0` with siz... | I |
| `0x7000bfd4d0` | checked indirect forwarder (slot 3 of `0x70021bc038`): null checks then `rt_dispatch` through `+0x10` | I |
| `0x7000bfd520` | getter for the `+0x18` 64-bit id (vtable `0x70021bc038` slot 4) | I |
| `0x7000bfd528` | constant getter returning 1 (vtable `0x70021bc038` slot 5) | I |
| `0x7000bfd530` | two-stage teardown for vtable `0x70021bc078`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000bfd554` | callable-invoke thunk over the `+0x10` base pointer and `+0x20` tag (vtable `0x70021bc078`) | I |
| `0x7000bfd570` | returns zero | H |
| `0x7000bfd578` | calls `f_7000c7e240` with id `0x1b`, returns 0 | I |
| `0x7000bfd59c` | calls `f_7001824b74`(`0x4f`), returns whether result above 0 | I |
| `0x7000bfd5bc` | calls `f_7001824b74`(`0x50`), returns whether result nonzero | I |
| `0x7000bfd5dc` | pushes bytes `+0x2ae0`/`+0x2ae1` into settings `0x51`/`0x52` | I |
| `0x7000bfd630` | leverage/`H2H` update: atoi's `screen_state`, `leverage_index_value`/inning and `phm_enabled`/innin... | C |
| `0x7000bfdcd0` | mirrors setting `0x50` and rebuilds label with %dst | C |
| `0x7000bfdd28` | parses int, sets setting `0x50`/`0x52`, rebuilds %dst label | C |
| `0x7000bfddb8` | parses int, updates setting, rebuilds %dst label | C |
| `0x7000bfde48` | parses int, updates setting and formats %dst message | C |
| `0x7000bfdf90` | 16-byte thunk that tail-calls the `"EXAMPLE_SITUATION_TEXT"` panel builder `f_7000bfdfa0` | C |
| `0x7000bfdfa0` | fills the leverage panel (`LEVERAGE_INX`, `LEVERAGE_INX_CAT`, `IS_LEVERAGE_SET`,... | C |
| `0x7000bfe0f0` | constructor: calls `f_7000c7bd20` then clears `+0x29e0`/`+0x2ae0` | I |
| `0x7000bfe138` | `CustomGameEntry` slot 6 setup: builds the `OptionAnimatedSprite` at `+0x2ae0` and forwards to the "%ds... | C |
| `0x7000bfe218` | slot 7 forwarder (vtable `0x70021bc190`): tail-calls `f_7000c7c4e0` unchanged | I |
| `0x7000bfe21c` | `CustomGameEntry` slot 8 render: df0e34 pass, then formats the entry's "`%.1f`" value and updates i... | C |
| `0x7000bfe3a0` | formats the "`%dst`" ordinal label for the entry's number and copies it into the label buffer | C |
| `0x7000bfe6c8` | ordinal helper: divides `x1` with the `0x6667` magic constant to pick a suffix and calls `f_7000000f10` | I |
| `0x7000bfe74c` | deleting destructor: `f_7000c7be24` teardown then frees object | C |
| `0x7000bfe770` | returns the embedded `CustomGameEntry` sub-object at `x0+0xe16` | C |
| `0x7000bfe77c` | writes a `0x18`-byte descriptor built from the `+0xfd8` pointer into `x8` (slot 10) | I |
| `0x7000bfe7a0` | deleting destructor (vtable `0x70021bc1f8` slot 1): tail-calls free(`x0`) | C |
| `0x7000bfe7a4` | type-checked cast helper for vtable `0x70021bc1f8`: id compare at `+0x18`, then `f_700089b3c0` with siz... | I |
| `0x7000bfe830` | checked indirect forwarder (slot 3 of `0x70021bc1f8`): null checks then `rt_dispatch` through `+0x10` | I |
| `0x7000bfe880` | getter for the `+0x18` 64-bit id (vtable `0x70021bc1f8` slot 4) | I |
| `0x7000bfe888` | constant getter returning 1 (vtable `0x70021bc1f8` slot 5) | I |
| `0x7000bfe890` | two-stage teardown for vtable `0x70021bc238`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000bfe8b4` | callable-invoke thunk over the `+0x10` base pointer and `+0x20` tag (vtable `0x70021bc238`) | I |
| `0x7000bfe8d0` | rejects parsed player indices above `0xc7` and otherwise opens the `PlayerCard` view | C |
| `0x7000bfe940` | 16-byte thunk that tail-calls the `"PLAYER_PROFILE"` panel builder `f_7000bfe950` | C |
| `0x7000bfe950` | fills the player-profile panel (`PLAYER`, `PLAYER_PROFILE`, `NUM_PLAYERS`) at `+0xa88` | C |
| `0x7000bfe9ec` | PPIEligiblePlayers slot 8 render: df0e34 pass, then rebuilds each eligible-player row via f_70018... | C |
| `0x7000bfeb70` | constructor: memsets `0x640` bytes at `+0xa0`, clears `+0x98` | C |
| `0x7000bfebb0` | virtual update: reinitializes `0x640`-byte block at `+0xa0` | C |
| `0x7000bfed88` | compares handles then calls color helpers, base teardown | I |
| `0x7000bfefe4` | PPIEligiblePlayers slot 7 forwarder: tail-calls `f_70007df4d0` unchanged | C |
| `0x7000bfefe8` | deleting destructor: base teardown then frees object | C |
| `0x7000bff00c` | returns the embedded `PPIEligiblePlayers` sub-object at `x0+0xe26` | C |
| `0x7000bff018` | writes a `0x18`-byte descriptor built from the `+0xb58` pointer into `x8` (slot 10) | I |
| `0x7000bff03c` | deleting-destructor stub for vtable `0x70021bc2e0` (slot 1 of 6): tail-calls free on `x0` | C |
| `0x7000bff040` | vtable `0x70021bc2e0` slot 2: range-checks the `+0x18` field against `x3`, then tail-calls `f_700089b3c0`... | I |
| `0x7000bff0cc` | vtable slot 3 of 6: bails when `x1` or its `+0xc0` pointer is null, then dispatches through `x1` after... | I |
| `0x7000bff11c` | vtable `0x70021bc2e0` slot 4 getter: returns the 64-bit field at `+0x18` of the object at `x0` | I |
| `0x7000bff124` | vtable `0x70021bc2e0` slot 5 constant: always returns 1 | I |
| `0x7000bff12c` | vtable `0x70021bc320` slot 1: calls `f_700088feb8`, restores `x19`, then tail-calls `f_70008b8530` | I |
| `0x7000bff150` | virtual-dispatch thunk: `x0` = `+0x10` base + (`+0x20` tag >> 1), then jumps to the target held in `x4` | I |
| `0x7000bff170` | scout assignment update reading bytes `+0x58b` and `+0x59b` | C |
| `0x7000bff3a0` | clears byte flag at `+0x58c` | I |
| `0x7000bff3b4` | checks index `+0x599` and flag `+0x58b`, reads `+0xe8`/`+0x100` | I |
| `0x7000bff410` | parses argument and compares dword `+0x148` with it | I |
| `0x7000bff48c` | checks pointer in index slot `+0xe8`/`+0x100` for `+0x599` | I |
| `0x7000bff534` | calls `f_7000c02268` and returns 0 | I |
| `0x7000bff54c` | reads index `+0x599`, calls `f_7000c021a4`, loads `+0x118` field | I |
| `0x7000bff598` | indexes table at `+0xe8` by `+0x592`, calls `f_7000c02344`, clears `+0x0` | I |
| `0x7000bff690` | guarded by byte `+0x58b`, resolves entry via `f_7000c021a4` and rewrites it | I |
| `0x7000bff7f4` | indexes `+0x118` table by byte `+0x598`, calls `f_700076194c` | I |
| `0x7000bff898` | returns the byte flag at `+0x594` | I |
| `0x7000bff8a0` | returns the byte flag at `+0x599` | I |
| `0x7000bff8a8` | returns the byte flag at `+0x58b` | I |
| `0x7000bff8b0` | resolves list via `f_7000c021a4`, returns byte `+0x120` of entry | I |
| `0x7000bff8f8` | tests mode byte `+0x58b` and index `+0x599` against 2 | I |
| `0x7000bff93c` | logs each entry of the `+0x58b` list with `f_7000c02790` | C |
| `0x7000bffacc` | atoi parses argument text, applies it via `f_70008bbb90` | I |
| `0x7000bffbd4` | loads entry at `+0x118` and returns `f_7000761cf8` bit | I |
| `0x7000bffc08` | queries `f_700088e520`, applies `+0x59a` byte via `f_70008bb200` | I |
| `0x7000bffc64` | forwards to `f_7000c01260` and returns 0 | I |
| `0x7000bffc7c` | returns the byte flag at `+0x58a` | I |
| `0x7000bffc84` | selects `+0xe8` or `+0x100` by `+0x58b`, tests pointer | I |
| `0x7000bffcc0` | atoi parses argument and uses its low byte | I |
| `0x7000bffd3c` | returns byte `+0x123` of the entry indexed by `+0x598` | I |
| `0x7000bffd5c` | returns the byte flag at `+0x58d` | I |
| `0x7000bffd64` | clears the byte at `+0x58a` and returns 0 | I |
| `0x7000bffd70` | stores atoi result in `+0x594` when it is 0 or 1 | I |
| `0x7000bffdac` | stores atoi result in `+0x595` when below 4 | I |
| `0x7000bffde8` | sets flag `+0x58a`, stores `f_7000c021a4` result at `+0x598` | I |
| `0x7000bffe1c` | copies bytes `+0x8`/`+0x9` of entry into `+0x121`/`+0x122` | I |
| `0x7000bffe70` | reads halfword `+0x1d6` of entry, sets flag `+0x58c` | I |
| `0x7000bffea4` | sets the byte at `+0x58c` to 1 and returns 0 | I |
| `0x7000bffeb4` | reads a 16-bit value through `f_70008bbc30` and compares with 2 | I |
| `0x7000bfff00` | derives `+0x59a` state from bytes `+0x123`/`+0x133`/`+0x143` | I |
| `0x7000bfff44` | reads 16-bit arg via `f_70008bbc30`, updates `+0x58b`/`+0x59b` state | I |
| `0x7000bffff0` | atoi parses index, resolves it with `f_7000c021a4`, walks entry | I |

</details>

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
