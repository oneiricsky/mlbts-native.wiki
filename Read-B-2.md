_Tags: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region B, part 2 of 7: 3,500 functions read from their own code (310 confirmed by a string or a named callee, 3,137 inferred from the operations, 53 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x7000700000</code> to <code>0x700073ffff</code> · 132 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x700072be9c` | initialises a `0x20e`-byte record with an extra `f_700040f8a4` call | I |
| `0x700072bfec` | initialises a `0x20e`-byte record, sets `+0x0`/`+0x38`, tails actor | I |
| `0x700072c0f0` | initialises a `0x20e`-byte record, sets `+0x0`/`+0x38`, tails actor | I |
| `0x700072c1f4` | initialises a `0x20e`-byte record, sets `+0x0`/`+0x38`, tails actor | I |
| `0x700072c2f8` | initialises a `0x20e`-byte record, sets `+0x0`/`+0x38`, tails actor | I |
| `0x700072c3fc` | initialises a `0x20e`-byte record, sets `+0x0`/`+0x38`, tails actor | I |
| `0x700072c500` | initialises a `0x20e`-byte record keeping the third argument | I |
| `0x700072c614` | clears a record, writes `0xff` to `+0xbd8`, tails actor init | I |
| `0x700072c700` | memset record, manager lookup, sets `+0x38`, tails actor init | I |
| `0x700072c870` | memset record, manager lookup, sets `+0x38`, tails actor init | I |
| `0x700072c9e0` | clears record, runs two-arg helpers, tails the shared actor init | I |
| `0x700072cb00` | clears record, runs two-arg helpers, tails the shared actor init | I |
| `0x700072cc20` | reads the `[x8+0xda8]` object then builds the record and tails | I |
| `0x700072cd80` | clears a record, sets `+0x0`/`+0x38`, tails the shared actor init | I |
| `0x700072ce94` | calls `f_700072cf00` with mode 2 and returns 2 | I |
| `0x700072cf00` | switches on mode `x1` to the field setter trio | I |
| `0x700072d0b0` | stores the byte argument at [object`+0x730`]`+0x25c` | I |
| `0x700072d0c4` | manager `0x13` query, compares the field with 4, tails setter | I |
| `0x700072d100` | manager `0x13` query, compares the field with 4, tails setter | I |
| `0x700072d13c` | manager `0x13` query then two follow-up subsystem calls | I |
| `0x700072d1bc` | manager `0x13` query then tails the delete-message handler | C |
| `0x700072d200` | manager `0x13` query then tails the delete-all handler | C |
| `0x700072d244` | returns field `+0x10`, copies it out when non-null | I |
| `0x700072d25c` | creates a 'New Message' notification under Notification System | C |
| `0x700072d300` | builds a `Notification System` record stamped with the current time | C |
| `0x700072d6a4` | virtual destructor resetting vtable at `+0x0` and releasing `+0xa0` | I |
| `0x700072d7a0` | second `Notification System` path: stamps the time and posts via `f_70018263f8`/`f_700182cfc0` | C |
| `0x700072d8d8` | deleting destructor tail: tail-calls the free routine; 1 trap site | I |
| `0x700072d8e0` | vtable slot 2: copies the id at `x2+0xc` into `+0x778` and forwards to `f_700072d980` | I |
| `0x700072d970` | unreachable trap stub, 8 lines, 3 `rt_udf` sites, no code | I |
| `0x700072d980` | adds `x2` to the counter at `+0x0`, tests byte `+0x29` | I |
| `0x700072db30` | recursively descends tree children at `+0x0` and `+0x8` | I |
| `0x700072dbc8` | recursively frees tree nodes, clears links, tails the deallocator | C |
| `0x700072dc10` | vtable slot 229: relinks the `+0x990` list (clears `+0x10`, points `+0x0` at `x8`) then `f_70000001d0` | I |
| `0x700072dc40` | large state pass over manager `0x13` with bit-test loop | I |
| `0x700072e7e0` | queries manager `0x13` and returns a byte comparison flag | I |
| `0x700072e860` | long routine over manager `0x13` data, branches on mode == 2 | I |
| `0x700072f728` | queries record kind 3 index 1 then inverts the result | I |
| `0x700072f780` | looks up the `+0x760` entry then calls `f_70007545c8` | I |
| `0x700072f808` | tests the `+0x760` entry with `f_7001849974` and returns zero | I |
| `0x700072f864` | iterates the `+0x760` table calling `f_7000754ae8` per entry | I |
| `0x700072fa58` | predicate test then manager `0x13` lookup, returns one | I |
| `0x700072fb0c` | tests the `+0x760` entry then calls `f_7000753cbc` | I |
| `0x700072fc00` | manager `0x13` scan applying per-entry updates via `f_70018189b8` | I |
| `0x700072fce0` | adds a player to the organization; logs the add-failed error when the roster insert fails | C |
| `0x7000730360` | very large roster insertion routine with many field checks | I |
| `0x7000731f3c` | type test then compares kind with 3 and fetches a record | I |
| `0x7000731fe4` | compares floats at `+0x8` of two objects and selects one | I |
| `0x7000732050` | collects entries into an array and sorts them with qsort | C |
| `0x7000732518` | walks the list head at `[x0]` and dispatches with id `0x1f` | I |
| `0x70007325c0` | bulk player-record copy: memcpy plus the `f_700184d`*/`f_700184e`* serialiser calls over 1503 lines | I |
| `0x7000733a50` | collects records and sorts them with qsort | C |
| `0x7000733bf0` | 1882-line decoder of the encoded player strings into record fields | C |
| `0x7000735640` | type test then builds a scoring float constant `0x3e990000` | I |
| `0x700073568c` | reads the `+0xa2` byte of a player record and folds it into a bounded rating | I |
| `0x7000735980` | calls the keyed record routine `f_70007325c0` and returns a bit | I |
| `0x70007359f0` | when the flag is set runs the add-player path and updates | I |
| `0x7000735d00` | collects records into an array, sorts, then fetches by key | C |
| `0x7000735ef0` | multi-branch roster update walking player records | I |
| `0x7000736690` | walks the `+0x760` table applying `f_700184e3f0` range updates | I |
| `0x7000736a20` | zero-fills `0x620` bytes and initialises the `+0x640` count fields | I |
| `0x7000736a64` | allocates and constructs the `+0x780` object when absent | I |
| `0x7000736aac` | frees the `+0x780` object and clears the pointer | C |
| `0x7000736ae0` | fills `0x341c` bytes with `0xff` and reports duplicate assignment | C |
| `0x7000736be0` | walks records setting bit 31 in a flags word | I |
| `0x7000736e48` | stores the new id at `+0x640` and refreshes dependent records | I |
| `0x7000737040` | large record routine reading many fields through getter helpers | I |
| `0x7000737754` | visits each child record and calls `f_700067f240` | I |
| `0x7000737a10` | manager `0x24` lookup, writes packed flags word at `+0x10` | I |
| `0x7000737cd0` | stores a child entry at an index and bumps the count | I |
| `0x7000737e50` | returns the string at `[x0]` or an empty fallback | I |
| `0x7000737e70` | manager `0x14` lookup comparing a byte with 9 | I |
| `0x7000737ef0` | resolves the child entry and forwards it to `f_7000738410` | I |
| `0x7000737fac` | dispatches by record kind with four arguments | I |
| `0x7000738100` | resolves a record and walks its children | I |
| `0x7000738190` | iterates all records reading fields `f_70007107e4`/`f_70007108d0` | I |
| `0x7000738410` | copies child entries into a buffer cleared by memset | I |
| `0x7000738614` | tails `f_7000738190` with the object at `+0xa18` | I |
| `0x7000738634` | dispatches one record via `f_700067f240` and `f_7000682b0c` | I |
| `0x700073873c` | tails `f_7000737754` through the object at `+0xa18` | I |
| `0x7000738758` | walks children reading the byte at `+0x4` of each record | I |
| `0x70007389e0` | clears a buffer, copies record fields, then walks children | I |
| `0x7000738ef0` | zeroes a `0x620`-byte player record (memset) then fills it from the save tables | I |
| `0x7000739480` | bulk record import: manager lookup, memset, per-record dispatch | I |
| `0x7000739d14` | when kind equals 7 calls `f_70007104ec` and `f_7000678d44` | I |
| `0x7000739de0` | record tree walk keyed on the `_XMLLODSLRIGLMAPUDTA` field | C |
| `0x700073a5b0` | resolves a record through an out-parameter | I |
| `0x700073a680` | iterates records by kind and updates via `f_700073d5b0` | I |
| `0x700073aa50` | validates record id `0x24f8` and returns one | I |
| `0x700073ab74` | resolves a child record through an out-parameter | I |
| `0x700073ac40` | uses the `+0x780` object then dispatches two record routines | I |
| `0x700073ae8c` | tails the validator through the `+0x780` object pointer | I |
| `0x700073aea4` | adds a record: resolves it, fills fields, calls `f_7000711274` | I |
| `0x700073afb4` | tails `f_7000737fac` through the object at `+0xa18` | I |
| `0x700073afd4` | checks the `+0x780` object then passes id `0xd06` onward | I |
| `0x700073b030` | checks the `+0x38` count then walks records with `f_700183aa1c` | I |
| `0x700073b19c` | returns byte `+0x47` of the record found by `f_700183aa74` | I |
| `0x700073b1e0` | clears the `0xd070`-byte table and sorts it with qsort | C |
| `0x700073b34c` | validates two records and returns status 1 or 2 | I |
| `0x700073b88c` | returns int field `+0xc` of the nested object, else zero | I |
| `0x700073b8c4` | updates the `+0x760` entry, tests kind, calls `f_7000754ba0` | I |
| `0x700073bc38` | resolves a record then collects ids via `f_70007aa010` | I |
| `0x700073bd90` | checks record kind then calls the two-record validator | I |
| `0x700073bf20` | iterates the collection resolved by `f_70018387f8`, collecting entries | I |
| `0x700073c078` | resolves a record then releases it via `f_7000def8c8` | I |
| `0x700073c1f8` | removes a player then reports the failing removal | C |
| `0x700073c220` | promotes a player to closer (CP) and logs the promote-failed error | C |
| `0x700073c700` | benches a player out of the closer role and logs the bench-failed error | C |
| `0x700073d204` | looks up the `+0x760` entry then calls `f_70018387f8` | I |
| `0x700073d260` | bounds-checks index <= `0x1d` and copies a table word | I |
| `0x700073d284` | resolves a reference via `f_700182037c` then `f_70018203ac` | I |
| `0x700073d2cc` | finds the `+0x760` entry, clears the out-param, returns flag | I |
| `0x700073d354` | finds the `+0x760` entry, clears the out-param, returns flag | I |
| `0x700073d3dc` | returns int field `+0xc` of the record resolved by `f_700183862c` | I |
| `0x700073d420` | manager `0x13` query; returns `0x2e` when the field equals 3 | I |
| `0x700073d478` | manager `0x13` query; returns `0x2e` when the field equals 3 | I |
| `0x700073d4d0` | finds a record by key in the `+0x760` table | I |
| `0x700073d5b0` | finds a `+0x760` entry then updates it via `f_70006abc34` | I |
| `0x700073d730` | removes a `+0x760` table entry via `f_7001838f08` | I |
| `0x700073d800` | looks up a `+0x760` entry and returns `f_70006abb1c` result | I |
| `0x700073d8c0` | looks up a `+0x760` entry and clears it | I |
| `0x700073d9c0` | finds an entry and stores it via `f_700183acb4` | I |
| `0x700073dab0` | rebuilds the lookup table: memset, iterate, reinsert | I |
| `0x700073ea50` | walks entries calling `f_700073f65c` and `f_700073f4c4` | I |
| `0x700073ee60` | walks entries calling `f_700073f65c` and `f_700073f4c4` | I |
| `0x700073f1c0` | iterates entries via `f_700073f4c4` and returns a flag | I |
| `0x700073f4c4` | maps records to ids via `f_7000753f10` and `f_700184d440` | I |
| `0x700073f65c` | reads the `+0x50` sub-object, tests kind 7, calls `f_7000754530` | I |
| `0x700073f7a8` | computes a float ratio from fields at `+0x0`/`+0xc`/`+0x14` | I |
| `0x700073f854` | walks records computing a weighted float with divide and fma | I |
| `0x700073fa60` | walks a list accumulating a floating-point total | I |
| `0x700073fc20` | aggregates stats, converting floats to ints, reads string fields | I |

</details>
<details>
<summary><code>0x7000740000</code> to <code>0x700077ffff</code> · 746 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000740480` | tests the record with `f_70006b9da4` then calls `f_70007404f8` | I |
| `0x70007404f8` | clamps a computed rating float and stores via `f_700183aad4` | I |
| `0x7000740a60` | iterates the list at `+0x6c0` calling `f_700073f854` | I |
| `0x7000740ae0` | iterates the `+0x6c0` list calling `f_7000780ad8` | I |
| `0x7000740c04` | combines several stat getters into one computed value | I |
| `0x7000740fc8` | computes a scaled float using constant `0x3c230000` | I |
| `0x7000741174` | divides two stat values and stores the ratio | I |
| `0x7000741468` | reads the 16-bit field `+0x4` and returns a boolean | I |
| `0x7000741584` | dereferences the record then tail-calls `f_7000740c04` | I |
| `0x700074160c` | returns 10.0 or 8.0 based on a float comparison | I |
| `0x7000741630` | computes a float from three getters and stores it | I |
| `0x7000741a48` | maps a team id (`x1` <= `0x44`) through the field at `+0x70` then queries `f_700185c230` | I |
| `0x7000741c88` | range-checks index (1..`0x3b`) and returns a table float | I |
| `0x7000741d58` | range-checks index and sets one in the `+0x424` bit table | I |
| `0x7000741ef8` | range-checks index and clears a word through a pointer table | I |
| `0x7000741f40` | reads the entry count at `+0x38` and calls `f_7000741fc0` | I |
| `0x7000741fc0` | walks child records calling `f_70006abaf4` and `f_70006abc0c` | I |
| `0x70007421fc` | reads field `+0x70` of the child record then tails `f_70006747f8` | I |
| `0x700074241c` | extracts a 5-bit field from the nested pointer `+0x7c` | I |
| `0x700074243c` | getter: returns a 5-bit field from bits 37..41 of the `+0x7c` word | I |
| `0x700074244c` | computes and clamps a stat from battle getters | I |
| `0x70007426f0` | returns 0 or 2 from a float comparison after stat getters | I |
| `0x7000742870` | resolves a record, walks children, calls `f_7001844170` | I |
| `0x7000742b70` | returns 0 unless the list exists, then calls `f_7000742c70` | I |
| `0x7000742c70` | walks the child array counting entries with default 12 | I |
| `0x7000742f4c` | reads the 16-bit field `+0x76` and tails `f_7000742fb0` | I |
| `0x7000742fb0` | interpolates between two integer inputs over a range | I |
| `0x7000743200` | checks the `+0x38` count then iterates calling `f_7000743310` | I |
| `0x7000743310` | resolves a record via `f_70006587a8` and returns a byte | I |
| `0x70007433d0` | walks entries calling `f_7000742870` and `f_70007a064c` | I |
| `0x7000743840` | 848-line loader of the player record table through the `f_700185e8`* accessors | I |
| `0x700074443c` | sets an attribute by index or logs a no-attribute error | C |
| `0x70007444f0` | loads the player file via `f_7000743840` then deserialises it | C |
| `0x7000744704` | resolves a record then stores computed stats through `f_700183aad4` | I |
| `0x70007448fc` | stores stats via `f_700183e8e0` and updates the byte table | I |
| `0x7000744b30` | updates byte and flag tables via `f_7000741630` and `f_7000741c88` | I |
| `0x7000744cc8` | forwards to `f_7000658af0` then tails `f_7000658ba0` | I |
| `0x7000744d00` | logs the player loop count then iterates with `f_7000658af0`/`f_7000658ba0` | C |
| `0x7000744da4` | range-checks index `0x16` then resolves via `f_70017d2b00` | I |
| `0x7000744e84` | resolves an object into a stack out-param and returns it | I |
| `0x7000744ef0` | resolves an object into a stack out-param and returns it | I |
| `0x7000744f5c` | range-checks index `0x16` then resolves via `f_70017d2b00` | I |
| `0x700074503c` | range-checks index and indexes the `+0x7cc` table, default 0xd | I |
| `0x7000745060` | indexes the 3-entry table at `+0x6b0` then resolves it | I |
| `0x7000745114` | manager `0x13` state query gated by `f_7001825e40` | I |
| `0x70007454f4` | resolves a reference via `f_7001824b44` and manager `0x13` | I |
| `0x700074554c` | resolves a reference then calls `f_7000745114`, returns a bit | I |
| `0x7000745600` | loops `0x16` times resolving each entry via `f_70017d2b00` | I |
| `0x70007457b0` | 20-caller predicate over a team/player pair, returning a bool after `f_7001825f60`/`f_7001825f20` | I |
| `0x7000745a0c` | range-checks index and returns the table word at `+0x6c8` | I |
| `0x7000745a30` | resolves an object into a stack out-param, returns zero | I |
| `0x7000745aa0` | resolves an object into caller out-param `x1`, returns flag | I |
| `0x7000745b10` | zeroes stack temp at `x29+0x18`, calls `f_70017d2b00` and `f_70017d2b64` | I |
| `0x7000745b84` | clears stack temp `x29+0x18`, calls the two helpers, returns 0 | I |
| `0x7000745bf0` | returns 1 when (`x0` & `0xff`) is 4 or more | I |
| `0x7000745c00` | returns 1 when (`x0` & `0xfc`) is 4 or more | I |
| `0x7000745c10` | bounds-checks byte arg `0x16`, loads LD32 from table `+0x724` | I |
| `0x7000745c34` | zeroes stack temp, calls `f_70017d2b00`, `f_70017d2b64`, `f_70017d26f8` | I |
| `0x7000745cd0` | zeroes stack temp, calls the same three helpers, returns value | I |
| `0x7000745d6c` | zeroes stack temp, calls `f_70017d2b00`, `f_70017d2b64`, `f_70017d26f8` | I |
| `0x7000745e04` | temp-init wrapper around `f_70017d2b00`/`f_70017d2b64`, returns 0 | I |
| `0x7000745e70` | temp-init wrapper around `f_70017d2b00`/b64, returns 0; 19 callers | I |
| `0x7000745edc` | zeroes `+0x18` temp, calls `f_70017d2b00`/b64, returns 0; 41 callers | I |
| `0x7000745f48` | zeroes `+0x18` temp, calls `f_70017d2b00`/b64, returns 0; 41 callers | I |
| `0x7000745fb4` | clears *`x1` then calls `f_70017d2ad0` and `f_70017d2b30` | I |
| `0x7000746024` | tests helper result bit then loads byte at `+0x4` | I |
| `0x70007461b0` | loops with counters `x19`/`x21` calling `f_70017d2b00`/`f_70017d2b64` | I |
| `0x7000746330` | guards arg >=1 then tail-calls `f_70018263c0`, returning 1 | I |
| `0x70007464c8` | maps a small enum (0..`0x16`) through the byte table at `+0x5c0` and dispatches, default 1 | I |
| `0x7000746510` | walks a list starting at index `0x16` (66 ops) | I |
| `0x7000746638` | reads byte table at `+0x5d7`, returns (count>>1)+1 | I |
| `0x70007466f4` | reads byte table at `+0x5ee` inside a 198-op loop | I |
| `0x70007467b0` | switches a mode 0..10 through the table named by the `6666` literal and the `f_70017d2b`* accessors | C |
| `0x7000746a30` | assembles constants `0x101`..`0x103` and writes them to `x2` | I |
| `0x7000746df0` | large setup routine calling `f_7000746a30` and `f_70007696a4` | I |
| `0x70007470f0` | compares two args, branches, returns 0 on unequal path | I |
| `0x7000747258` | scans entries below `0x16` calling `f_7001826340`/380/3c0 | I |
| `0x7000747440` | switch-dispatched 519-op routine calling `f_7000747258` | I |
| `0x7000747870` | builds a list, stores at `+0x8`, calls `f_7000747df0`(7,1) | I |
| `0x7000747df0` | 390-op container setup calling `f_70017d2ad0`/`f_70017d2b30` | I |
| `0x7000747fe0` | fills a roster entry with the `oooo` placeholder pattern via `f_70017d2b00`/`f_70007696a4` | C |
| `0x7000748430` | tests `f_700183564c` bit then calls `f_70007aa010` | I |
| `0x7000748690` | mid-level builder calling `f_7000746df0` and `f_7000747440` | I |
| `0x700074894c` | sorts entries with qsort then calls `f_7000748e64` | C |
| `0x7000748e64` | guards `x1`==0xc then calls `f_7000748690` with `x2` | I |
| `0x70007490c0` | collects and sorts records with qsort, then walks them | C |
| `0x7000749a08` | builds a 6-entry list, sorts it, calls `f_7000748690` | C |
| `0x7000749b3c` | builds an 8-entry list, sorts it, calls `f_7000748690` | C |
| `0x7000749c70` | reads field `+0x6c0` and tests `f_700181ad34` result | I |
| `0x700074a08c` | large sorted record builder calling `f_7000767898` and `f_700185bcf0` | C |
| `0x700074adb4` | setup routine calling `f_70007aa010` and `f_7000747fe0` | I |
| `0x700074b080` | sorts a list with qsort then walks it via `f_700185bcf0` | C |
| `0x700074b750` | loops up to `0xff` entries, tail-calls `f_700076c990`(`0x20`) | I |
| `0x700074bac4` | 4-caller forwarder: calls `f_700076c990` with tag `0x20` and `x0` moved to `x1` | I |
| `0x700074bad0` | forwards selector `0x20` to `f_7001824b74` | I |
| `0x700074bae8` | six-argument setup forwarding to `f_70017d2ad0`/`f_70017d2b30` | I |
| `0x700074bbc0` | switch-dispatched 339-op routine calling `f_700185bc80` | I |
| `0x700074bea0` | clears *`x1` then tests `f_700185bc80` result bit | I |
| `0x700074c0b0` | returns 1 when the arg is 0xb or more | I |
| `0x700074c0bc` | indexes by byte arg + 2, calls `f_70006eb1b4` and `f_7001813730` | I |
| `0x700074c10c` | schedule routine calling `f_70008dc780` twice and `f_70008e1738` | I |
| `0x700074c4b0` | very large builder calling `f_700076c6b0` and `f_70018c16b0` | I |
| `0x700074cc90` | clears output slots and writes `+0x8` from helper walk | I |
| `0x700074d09c` | validates then calls `f_700072e7e0` and `f_700185c820` | I |
| `0x700074d178` | null guard, tests `f_700183b3c0`, then calls `f_70006b3748` | I |
| `0x700074d290` | 1640-op memset-and-fill routine calling `f_700074d178` | C |
| `0x700074eba0` | 801-op memset builder calling `f_700184a540`/`f_7001849974` | C |
| `0x700074f7e4` | null-guarded three-call helper returning `f_700183acb4` result | I |
| `0x700074f8a0` | 1660-op builder storing pointers into array [`x9`+(`x8`<<3)] | C |
| `0x70007511b0` | allocates selector `0x13` then fills via `f_700185c230` | I |
| `0x7000751370` | huge dispatcher branching on `LD8[x8]` calling `f_7000752894` | I |
| `0x70007522b0` | null-guarded copy calling `f_70006b3748` and `f_700183bb94` | I |
| `0x7000752550` | reads record at `+0x998` and rebuilds several fields | I |
| `0x7000752894` | looks up record then tests byte `+0xa2` against 8 | I |
| `0x7000752be4` | null-guarded lookup via `f_700184ac24` with args 1 and 4 | I |
| `0x7000752f70` | iterates up to 0xb calling `f_700073d5b0`/`f_700073d9c0` | I |
| `0x7000753274` | null-guarded routine calling `f_700184d440` and `f_700076c360` | I |
| `0x70007534a0` | team lookup via `f_700076c360` then calls `f_70006b9da4` | I |
| `0x7000753540` | queries map at `+0x760` then calls `f_7001838580` with 3 | I |
| `0x7000753628` | double null guard then copies via `f_70007695f8`/`f_700073d800` | I |
| `0x7000753880` | reads counter at `+0x760+0x3c` and compares with 1 | I |
| `0x7000753960` | clears flag byte `+0x364` then calls `f_700072e7e0` | I |
| `0x70007539f0` | null-guarded bulk copy calling `f_70007679b4` and `f_7001849974` | I |
| `0x7000753cbc` | tests byte `+0x363` for byte arguments 0..4 | I |
| `0x7000753d14` | null guard then team lookup via `f_700184a7f0` | I |
| `0x7000753f10` | clears output pointer, memsets, then calls `f_700074f8a0` | C |
| `0x7000754148` | looks up key in map at `+0x760`, returns 0 | I |
| `0x7000754194` | maps `f_700075442c` result `0x1c`/`0x28` to 0xd, 0xe, `0x1e` | I |
| `0x70007541d0` | memsets output then tail-calls `f_700075442c` after `f_700074d290` | C |
| `0x700075442c` | 13-caller helper resolving a UI/asset handle by id and returning it | I |
| `0x7000754530` | 6-caller wrapper: converts with `f_700185c230` then tail-calls `f_700075442c` | I |
| `0x7000754544` | reads object at `+0x350` and its 16-bit field `+0x32`, returns 5 | I |
| `0x70007545c8` | map lookup at `+0x760` then calls `f_700184a540` | I |
| `0x7000754620` | copies 0xd fields at `+0x50` via `f_700184e4bc` | I |
| `0x70007546d0` | copies 0xd fields at `+0x50`, then `f_700184cb80`/`f_700183acb4` | I |
| `0x7000754780` | map lookup at `+0x760` then copy via `f_700184e4bc` | I |
| `0x700075487c` | double null guard then three-field copy via `f_700184c3ec` | I |
| `0x70007549c0` | tests `f_7001825f60` bit and returns 1 on hit | I |
| `0x7000754ae8` | queries selector `0x13` and compares the result with 5 | I |
| `0x7000754ba0` | map lookup at `+0x760` then calls `f_700184a9c0`/`f_700075442c` | I |
| `0x7000754ca8` | range-checks state `0x1d` then dispatches via `f_7000754ae8` | I |
| `0x7000754fbc` | checks `f_700185bc80` then calls `f_7001812610`(`0xffff`,`0xffff`) | I |
| `0x7000755064` | maps `f_7001812610`(`0xffff`,`0xffff`) results below 8 to `0x14` | I |
| `0x70007550a8` | thin forwarder: tail-calls `f_70007695f8` unchanged | I |
| `0x70007550ac` | null guard then forwards to `f_7000754ca8` | I |
| `0x7000755100` | returns whether config value 7 is non-zero | I |
| `0x7000755120` | large state builder branching on `f_70018385b0` and `f_700181ac54` | I |
| `0x7000755c70` | large copy routine calling `f_700184aca0` and `f_700076c360` | I |
| `0x70007565a0` | bit-flag guard then calls `f_70007567f0` and `f_7000757230` | I |
| `0x70007567f0` | big schedule walker calling `f_7000752f70` and `f_70018260f0` | I |
| `0x7000757230` | collects two references via `f_70018388f0`/`f_7001838948` | I |
| `0x7000757380` | memsets `0xe00` bytes then initialises via `f_700184e4bc` | C |
| `0x7000757610` | huge roster builder driving `f_70018385d0` and `f_7001838580` | I |
| `0x7000758714` | loops `f_7000757610` over teams then tail-calls it with `0x1d` | I |
| `0x700075890c` | team lookup then calls `f_700075a844` and `f_7000764cb0` | I |
| `0x70007589d0` | calls `f_700073d4d0`(3,1) and compares the result | I |
| `0x7000758a70` | memsets then reports duplicate assignment via `f_7000720980` | C |
| `0x7000758e50` | range-checks byte arg <=`0x11` then calls `f_700184d41c` | I |
| `0x7000758fc0` | lookup with arg 1 then tests flag byte `+0x364` | I |
| `0x7000759044` | walks list at `+0xda8` calling `f_700184c3ec` | I |
| `0x7000759210` | guarded record copy via `f_700184e4bc` then `f_700183bb94` | I |
| `0x7000759390` | guards `x3` then tail-calls `f_7000759210` | I |
| `0x70007595bc` | null-guarded forwarder: returns 0 for `x2` == 0, else tails `f_7000759210` | I |
| `0x70007595cc` | guard `x2` then long walk reading `LD32[x8+0x74]` | I |
| `0x7000759650` | generates female players onto teams when the `FEMALE_ROSTERS game option is enabled` | C |
| `0x7000759bc8` | returns whether `f_70018450e8` finds the object | I |
| `0x7000759c10` | scans list at `+0x6c0` with `0xff`/`0xffff` sentinels | I |
| `0x7000759cc0` | tests byte `+0x9` in range 1..`0x17` | I |
| `0x7000759cd4` | validates id <=`0x99` then tail-calls `f_70007663cc` | I |
| `0x7000759e00` | checks `f_7000759cd4` then calls `f_7000745d6c` with byte `+0x9` | I |
| `0x7000759f40` | checks `f_7000759cd4` then calls `f_7000745d6c` with byte `+0x9` | I |
| `0x700075a080` | checks `f_7000759cd4` then calls `f_7000745cd0` | I |
| `0x700075a188` | checks `f_7000759cd4` then calls `f_7000745cd0` (8 callers) | I |
| `0x700075a290` | checks `f_7000759cd4` then calls `f_7000745c34` | I |
| `0x700075a398` | checks `f_7000759cd4` then calls `f_7000745c34` (4 callers) | I |
| `0x700075a4a0` | compares `f_7000759f40` and `f_7000759e00` results | I |
| `0x700075a4e4` | compares `f_7000759f40` and `f_7000759e00` results, reversed order | I |
| `0x700075a528` | dispatches on byte `+0x7` to `f_7000759e00` or `f_7000759f40` | I |
| `0x700075a538` | dispatches on byte `+0x7` to `f_7000759f40` or `f_7000759e00` | I |
| `0x700075a548` | dispatches on byte `+0x7` to `f_700075a080` or `f_700075a188` | I |
| `0x700075a558` | dispatches on byte `+0x7` to `f_700075a188` or `f_700075a080` | I |
| `0x700075a568` | dispatches on byte `+0x7` to `f_700075a290` or `f_700075a398` | I |
| `0x700075a578` | dispatches on byte `+0x7` to `f_700075a398` or `f_700075a290` | I |
| `0x700075a588` | dispatches on `x3`==`0x17` and `x2` <= `0x87` | I |
| `0x700075a6a4` | map lookup at `+0x760` then `f_70007461b0`, returns count-1 | I |
| `0x700075a724` | indexes by byte `+0x9` minus 1, calls `f_7000746330` | I |
| `0x700075a844` | validates index 1..`0x16` then calls `f_7000746330` | I |
| `0x700075a8f8` | range-tests `x0` in `0x7d`..`0x86` and `0x87`..`0x99`, tail `f_7000766d94` | I |
| `0x700075a92c` | range-tests `x0` with mask `0x3cf`, tail-calls `f_7000766dfc` | I |
| `0x700075a960` | initialises `0x398`-byte block and pointers `+0x398`/`+0x3a0`/`+0x400` | C |
| `0x700075a9e0` | assigns `x1` into null-checked pointers `+0x400`/`+0x410`/`+0x418` | I |
| `0x700075aa34` | or-tests `f_700058a850` and `f_70008898c4`, calls `f_70007aa1d0` | I |
| `0x700075aaac` | loads pointer at `+0x7d8` into *`x0`, returns null test | I |
| `0x700075aadc` | loads pointer at `+0x7d8` into *`x0`, returns null test | I |
| `0x700075ab0c` | large routine testing bitmask (`x9` >> `x23`) & flag | I |
| `0x700075ae84` | tests bit `x8` of a mask for `x1` in `0x7d`..`0x86` | I |
| `0x700075af48` | reads pointer `+0xda0`, looks up `f_700181c83c`, scans `+0x50` | I |
| `0x700075b388` | branches on the `+0x7d0` flag: early-out to `f_7000de7c28`, else runs the roster update path | I |
| `0x700075b46c` | builds two byte flags and queries `f_700181a6bc` | I |
| `0x700075b63c` | large dispatcher using `f_7000759cc0` and `f_70007663cc` | I |
| `0x700075ba1c` | reads state `+0x3b4` and range-checks `0x87`..`0x99` | I |
| `0x700075bc1c` | allocates selector `0x14` and calls `f_7000651f40` | I |
| `0x700075bdbc` | scans records at `+0x70` comparing against `f_70007697f4` | I |
| `0x700075c300` | clears view-state bytes and calls `f_70007aa010` with `0x47` | I |
| `0x700075c35c` | sets byte `+0x3ce` and caches pointer `+0x350` at `+0x3b0` | I |
| `0x700075c3b0` | clears byte `+0x3ca` then calls `f_700075c59c` | I |
| `0x700075c59c` | if byte `+0x3c9` set, calls `f_700075c684` | I |
| `0x700075c644` | returns field `+0x3e8` of the object at `+0x7d8` | I |
| `0x700075c684` | stores mode `+0x3b4` then drives `f_700075de84`/`f_700075cd34` | I |
| `0x700075c8d0` | returns field `+0x3e8` from the `+0x7d8` singleton | I |
| `0x700075c910` | resets 16-bit `+0x3ca` and increments counter at `+0x3c0` | I |
| `0x700075ccd0` | compares `f_700076c7e0` result and stores at `+0xa1f0` | I |
| `0x700075cd34` | walks list at `+0xda8` comparing ids via `f_70007697f4` | I |
| `0x700075cf94` | allocates selector `0x13` then calls `f_700075c3b0` | I |
| `0x700075d200` | tests sign bit of `+0x398` then memsets and rebuilds | C |
| `0x700075d8d0` | classifies `f_700075cd34` result then calls `f_700075d200` | I |
| `0x700075dc50` | reads `+0x3a4` and list `+0xda8` then calls `f_700075dd50` | I |
| `0x700075dd50` | calls `f_7001812190` with `0xffff` sentinels then `f_7001812470` | I |
| `0x700075de84` | validates mode `+0x3b4` via `f_700185bc90` and `f_7000651f40` | I |
| `0x700075dfb0` | tests state word `+0x3b8` in range 1..4 | I |
| `0x700075dfc4` | resets the `+0x3b8` mode block (clears `+0x3c9` and `+0x3b8`) then tails `f_700075c300` | I |
| `0x700075e19c` | clears view flags then calls `f_700075c910` | I |
| `0x700075e2fc` | initialises six view-state fields at `+0x398`..`+0x3cf` | I |
| `0x700075e320` | empty function, 5 lines: prologue and return only; eight callers | I |
| `0x700075e324` | resets flags, stores list at `+0x3ac`, checks `+0x3d8` | I |
| `0x700075e3b0` | stores mode bytes `+0x3c6`/`+0x3c9` after `f_7001341060` | I |
| `0x700075e4c8` | sets state `+0x3b8`=1 and resets container at `+0x7a8` | I |
| `0x700075e514` | allocates object with operator new and stores at `+0x7d8` | C |
| `0x700075e55c` | frees object at `+0x7d8` and clears the pointer | C |
| `0x700075e58c` | stores callbacks `+0x3e0`/`+0x3f8` then tail-calls `f_700075e3b0` | I |
| `0x700075e5ac` | stores `x3` at `+0x3e0` of object `+0x7d8`, calls `f_70018263f8` | I |
| `0x700075e64c` | writes the `franchise`/`career` save settings (`num_mlb_games`, `num_milb_games`, `game_mode`) | C |
| `0x700075f000` | reads list `+0xda8` and resolves via `f_700076c7e0` | I |
| `0x700075f06c` | returns the byte arg when 0xc or less, else 0 | I |
| `0x700075f080` | queries `f_7001823640` then copies via `f_700184abb4` | I |
| `0x700075f184` | builds a stage record from configs `0x4f`, `0x51` and `0x52` | I |
| `0x700075f3e0` | forwards six fields of the struct to `f_70000a99e0` | I |
| `0x700075f400` | zeroes the dword at `+0x7ec` and the pointer at `+0x7e4` of the object reached through `x8` | I |
| `0x700075f414` | stores a boolean byte in array `+0xdb8` for index <= 0xb | I |
| `0x700075f430` | reads a boolean from array `+0x7e4` for index <= 0xb | I |
| `0x700075f458` | tests `x0` in range 4..9 | I |
| `0x700075f468` | tests `x0` in range 1..3 | I |
| `0x700075f478` | scales a float by 10 and maps the remainder to 3..5 | I |
| `0x700075f4c0` | reads config `0x51`, compares with 9, returns bumped value | I |
| `0x700075f4e4` | maps config `0x52` to value+7 when <= 3 | I |
| `0x700075f50c` | converts config `0x4f` to float and multiplies by 0.1 | I |
| `0x700075f538` | writes `0xa2` type tag then fills record via `f_700076bc80` | I |
| `0x700075f804` | sets configs `0x51`/`0x52` from object at `+0x350` | I |
| `0x700075f8d0` | guarded builder reading `LD32[x20+8]`, calls `f_70018263f8` | I |
| `0x700075fa40` | large formatting routine calling `f_70007603b0` and `f_7000655af0` | I |
| `0x70007600fc` | queries `f_700180e0ec`(2) and returns 2 or 3 | I |
| `0x7000760140` | accumulates the `f_7000677920` result into `x21` | I |
| `0x70007603b0` | range-checks `0x1d` then forwards to `f_7000655c5c` | I |
| `0x7000760550` | large formatter calling `f_70007608c8` and `f_70017cd080` | I |
| `0x70007608c8` | adds 1.0 or 2.0 to a float then converts to int | I |
| `0x70007609f4` | descriptor builder for small type ids (`x1`-1 <= 2) | I |
| `0x7000760e34` | classifies the value against `0x55` into 1 or 2 | I |
| `0x7000760f5c` | range-checks `0x1d` then calls `f_7000760e34` | I |
| `0x700076100c` | decodes bitfield at `+0x8c` (bits 14..20) into 3 or -1 | I |
| `0x7000761070` | guarded copy calling `f_7000657ad0` and `f_7000656670` | I |
| `0x7000761260` | calls `f_7001812190` with `0xffff` sentinels and inverts result | I |
| `0x7000761320` | builds and sorts a table with qsort, calls `f_700079ed40` | C |
| `0x700076194c` | initialises a small descriptor from four arguments | I |
| `0x7000761968` | guarded comparison calling `f_700180e560` and `f_700180e0a0` | I |
| `0x7000761a44` | formats record via `f_700180e0ec`(3) and `f_7000655af0` | I |
| `0x7000761c10` | guarded query via `f_700180e51c` returning the low bit | I |
| `0x7000761c84` | validates `x2`, zeroes *`x2`, calls `f_700180e51c`, returns boolean | I |
| `0x7000761cf8` | returns bool: byte at `+0x7` of `x0` is non-zero | I |
| `0x7000761d0c` | converts byte arg to float, clamps to `0x14`..`0x6e2d` | I |
| `0x7000761d60` | calls `f_70018c16b0` and five helpers, no dominant operation | H |
| `0x7000761eb0` | loops index 0..`0x95` calling `f_7000761d60` each pass | I |
| `0x7000761f04` | converts byte arg to float, divides then fma | I |
| `0x7000761f38` | reads byte `+0x6`, calls `f_7000761260`, tail `f_7000760550` | I |
| `0x7000762090` | guards `x0` <= `0x1d`, calls `f_7000773da0` with `x2`=3 | I |
| `0x7000762240` | calls `f_70007695b8`, `f_7000717810`, `f_7000717984` in sequence | I |
| `0x70007622a0` | copies record via memset and helpers, stores byte to `+0xa` | I |
| `0x70007626c8` | computes power-based formula using pow and `f_7000761d60` | C |
| `0x7000762840` | loads pointer at this`+0x350`, tests halfword `+0x30`, calls `f_70007626c8` | I |
| `0x700076294c` | clears fields `+0x7`, `+0x9`, `+0xc` and sets `+0x0` to `0xffff` | I |
| `0x7000762968` | looks up via `f_700180e51c`, folds in `0x40000`, calls `f_7000762ae8` | I |
| `0x7000762a40` | clears buffer with memset, then compares byte arg `x1` to zero | I |
| `0x7000762ae8` | sign-extends a returned byte and multiplies by a scale | I |
| `0x7000762c3c` | saves `x1`/`x2` then calls `f_700180e560` and `f_700180e580` | I |
| `0x7000762ccc` | calls `f_700180e560`, clears stack slot `+0x18`, calls `f_700180e580` | I |
| `0x7000762e20` | conditional-negates a computed difference, no callers | I |
| `0x7000762f00` | zeroes struct with memset then fills it via `f_7000652a4c` | I |
| `0x70007631c4` | lookup `f_700180e51c`, returns 0 when bit0 of result clear | I |
| `0x700076329c` | adds halfword from `f_70007695b8` to (`x0+0x9e`)&`0xff`, plus one | I |
| `0x7000763300` | if `f_7000769680` true, reads halfword via `f_70007695b8` and combines | I |
| `0x7000763388` | guards `x0` <= `0x1d`, then sorts array with qsort | C |
| `0x7000763510` | loops to `0xffff` calling `f_7000762ccc` per entry | I |
| `0x70007635b0` | guarded init helper: zeroes `x2`[0] and a stack pair, runs the `f_70018113ec`/`f_7001811478` pair, retu... | I |
| `0x7000763630` | guards `x2`, builds record through `f_70018113ec`/`f_7001811478`/`f_7001811944` | I |
| `0x70007637a0` | guarded construct keyed on `x0`: zeroes a stack pair, calls `f_70018113ec` then the `f_7001811944` help... | I |
| `0x7000763860` | same shape as `0x7000763630` but calls `f_7001811970` variant | I |
| `0x70007639d0` | same guarded construct as `f_70007637a0` but with the `f_7001811970` helper; returns the `x1` handle | I |
| `0x7000763a90` | parses record into out param, stores byte `+0x7` to `x19` | I |
| `0x7000763c40` | parses record into out params, writes byte `+0x7` | I |
| `0x7000763dec` | zeroes out params `x3`, `x4`, `x5` then parses record | I |
| `0x7000763f14` | clears *`x3` then reads fields via `f_7001811970`/`f_700181a81c` | I |
| `0x7000763fe0` | guards `x2`, calls `f_70018450e8` and parse helpers, returns bit | I |
| `0x7000764250` | clears vector 8 then parses record through `f_70018450e8` | I |
| `0x7000764580` | parses record then divides two floats (`FOP_DIV`) | I |
| `0x7000764830` | extracts 4-bit field from record`+0x8` (bits 58-61) | I |
| `0x7000764a20` | 201-line table builder: spills eight callee-saved regs, runs the guard helpers, ends extracting a... | I |
| `0x7000764cb0` | adds 4-bit field of `LD32[x8]` into accumulator `x21` | I |
| `0x7000764f30` | tests bit 61 and masks low 12 bits of result | I |
| `0x70007650c0` | parses record via `f_7001811944` into output at `sp+0x18` | I |
| `0x7000765210` | large omitted body around `f_7001811944`, restores `0x150`-byte frame | H |
| `0x7000765360` | logs the home and away notable players of the game, including the `NULL` case "... | C |
| `0x70007662e4` | calls `f_70018113c4`, forwards popped value to `f_7001810f1c` | I |
| `0x7000766314` | clears out params `x1` and stack`+0x18`, then looks up | I |
| `0x700076635c` | lookup via `f_7001852118` into *`x2`, then `f_700185220c` | I |
| `0x70007663cc` | resolves item into stack slot then calls `f_700185220c` | I |
| `0x7000766450` | reads setting `0x13`, compares to 3, fetches stats via `f_700185e864` | I |
| `0x70007665b0` | queries `f_70005398c0` with `0x94ca0ea1`, stores bytes `+0x0`/`+0x8` | I |
| `0x7000766680` | branches when setting `0x13` equals 3, then refetches it | I |
| `0x7000766730` | tests counter at this`+0x798` then calls `f_700183f14c` | I |
| `0x70007668a0` | same test of `LD32[this+0x798]`, calls `f_700183ed58` | I |
| `0x7000766a10` | walks list via `f_7001852c50` clearing entries, returns 0 | I |
| `0x7000766b50` | iterates lookup list calling `f_7001852c50` with `x1` | I |
| `0x7000766be8` | walks list from `f_7001852118`, calls `f_7001852c50` per entry | I |
| `0x7000766d00` | same list walk with `f_7001852c50`, returns 0 | I |
| `0x7000766d94` | resolves via `f_7001852118`, clears slot, calls `f_700185219c` | I |
| `0x7000766dfc` | same lookup and clear pattern calling `f_700185219c` | I |
| `0x7000766e64` | same three-step lookup with `f_700185219c`, returns 0 | I |
| `0x7000766ecc` | reads bytes at `+0x6` and `+0xe` of looked-up record | I |
| `0x7000766f14` | reads bytes at `+0x7` and `+0xf` of looked-up record | I |
| `0x7000766f5c` | bounds-checks `f_700185be70` result minus 5 against range | I |
| `0x7000766fb4` | reads bytes at `+0x1` and `+0x9` of looked-up record | I |
| `0x7000766ffc` | returns looked-up field plus offset `x20` | I |
| `0x7000767094` | reads bytes at `+0x0` and `+0x8` of looked-up record | I |
| `0x70007670dc` | returns byte at `+0x9` of looked-up record | I |
| `0x700076711c` | returns byte at `+0xf` of looked-up record | I |
| `0x700076715c` | reads bytes at `+0x8` and `+0x9` of looked-up record | I |
| `0x70007671a4` | returns byte at `+0xe` of looked-up record | I |
| `0x70007671e4` | resolves row via `f_70018520cc`, writes with `f_70018521d4` | I |
| `0x7000767248` | identical body, another `f_70018521d4` write target | I |
| `0x70007672ac` | identical body, third `f_70018521d4` write target | I |
| `0x7000767310` | identical body, fourth `f_70018521d4` write target | I |
| `0x7000767374` | identical body, fifth `f_70018521d4` write target | I |
| `0x70007673d8` | identical body, sixth `f_70018521d4` write target | I |
| `0x700076743c` | resolves row, calls `f_7001852164` on success | I |
| `0x7000767490` | same row lookup, another `f_7001852164` target | I |
| `0x70007674e4` | same row lookup, third `f_7001852164` target | I |
| `0x7000767538` | reads signed halfword at `+0x1a` of looked-up record | I |
| `0x7000767580` | returns halfword at `+0x1a` of looked-up record | I |
| `0x70007675c0` | sign-extends halfword `+0x1a` then masks high bits | I |
| `0x700076760c` | returns byte at `+0x2` of looked-up record | I |
| `0x700076764c` | returns looked-up field plus offset `x20`, 23 ops | I |
| `0x70007676e4` | reads bytes at `+0x2` and `+0xa` of looked-up record | I |
| `0x700076772c` | reads bytes at `+0x8` and `+0xa` of looked-up record | I |
| `0x7000767774` | returns byte at `+0xa` of looked-up record | I |
| `0x70007677b4` | returns float at team table[`x0`*`0x18` + 0xc] | I |
| `0x70007677d8` | returns float at team record `+0x8`, index <= `0x5e` | I |
| `0x70007677fc` | returns float at offset 0 of team record index `x0` | I |
| `0x7000767820` | returns float at team record `+0x4`, `0x5e` bound | I |
| `0x7000767844` | returns a float only if byte `+0x0` is set | I |
| `0x7000767898` | converts `f_700185be70` result minus 5 into floats | I |
| `0x700076790c` | returns float when byte `+0x6` non-zero, else 0 | I |
| `0x7000767960` | returns float when byte `+0x7` non-zero, else 0 | I |
| `0x70007679b4` | returns byte at `+0x0` of looked-up record | I |
| `0x70007679f4` | sums `f_700185be70` and halfword via `f_70007695b8`, calls `f_7000651f98` | I |
| `0x7000767adc` | returns byte at `+0x8` of looked-up record | I |
| `0x7000767b1c` | returns byte at `+0x24` of looked-up record | I |
| `0x7000767b5c` | writes seven args into table rows via `f_7000767e08` | I |
| `0x7000767e08` | row lookup then `f_7001852c50` and `f_7001852c70` on team stats | I |
| `0x7000767f50` | resolves row, clears stack slot, returns via `f_70018520cc` | I |
| `0x7000767f8c` | same row resolve and clear, second target | I |
| `0x7000767fc8` | checks row exists via `f_70018520cc`, 2-op body | I |
| `0x7000767ffc` | same row resolve body, third target | I |
| `0x7000768038` | resolves row then looks up record via `f_7001852118` | I |
| `0x70007680c4` | same row resolve body, fourth target | I |
| `0x7000768100` | zeroes float at team record offset 0 for index `x0` | I |
| `0x7000768120` | zeroes float at team record `+0x4` | I |
| `0x7000768140` | zeroes float at team record `+0x8` | I |
| `0x7000768160` | clamps `x1` to `0xff` and stores byte at record`+0x10` | I |
| `0x7000768190` | clamps `x1` to `0xff` and stores byte at record`+0x11` | I |
| `0x70007681c0` | returns byte at team record `+0x13`, index <= `0x5e` | I |
| `0x70007681e8` | returns byte at team record `+0x10` for index `x0` | I |
| `0x7000768210` | returns byte at team record `+0x11` for index `x0` | I |
| `0x7000768238` | guards `f_700185bc80`, composes stat via `f_70007697c4` and `f_70007679f4` | I |
| `0x70007682ec` | returns byte at team record `+0x12`, default 1 | I |
| `0x7000768314` | stores `x1` byte at team record `+0x12` | I |
| `0x7000768334` | returns byte at team record `+0x14`, default 0 | I |
| `0x700076838c` | checks `f_70007695f8` then calls `f_7000778790` with two zeros | I |
| `0x7000768400` | initialises `0x8e8`-byte table: zeroes `0x18` and sets `+0x14` | I |
| `0x7000768434` | computes percentage by dividing and adding floats via `f_7000770a90` | I |
| `0x7000768500` | large standings computation: qsort plus `f_7000768434` per team | H |
| `0x7000769390` | memset then fills table rows from `f_70006650e4` results | I |
| `0x70007694b0` | vtable slot 230: stamps id `x9` and flag byte 1 into every `0x30`-byte record from `x11` up to `x8+0x8e8` | I |
| `0x70007694f8` | compares setting `0x13` with 1 and branches, returns 1 | I |
| `0x70007695b8` | returns halfword at `+0x32` of the active record | I |
| `0x70007695f8` | tests setting `0x14` for values 2 or 3, returns bool | I |
| `0x700076963c` | compares setting `0x14` with 9, returns derived bool | I |
| `0x7000769680` | returns true when setting `0x14` equals 4 | I |
| `0x70007696a4` | branches on setting `0x14`, returns byte from `f_70006ec3d4` | I |
| `0x70007696f4` | returns difference of two `f_70006ec3d4` reads | I |
| `0x70007697a0` | indexes 5-entry int table at `+0x9b4` with `x0`-2 | I |
| `0x70007697c4` | returns `f_70006ec414` byte when `f_7001825e00` equals 1, else `0xa2` | I |
| `0x70007697f4` | dispatches to `f_70006ec314`/`f_70006ec354` for modes 5 and 6 | I |
| `0x7000769814` | divides (halfword+1) from `+0x32` by constant, returns int | I |
| `0x7000769874` | looks up record via `f_7001824b14`, reads stack result `+0x18` | I |
| `0x70007698d8` | resolves record through `f_7001824b14` into cleared out-param | I |
| `0x7000769910` | starts from pointer at this`+0xda0`, calls `f_700181c7b4` chain | I |
| `0x7000769aa0` | variant of `0x7000769910` with `f_700183eafc` and 88 ops | I |
| `0x7000769c30` | loads this`+0xda0` and calls `f_700181c7b4` with out-param | I |
| `0x7000769db0` | large record build via `f_700181a850` and `f_700183e8e0` | I |
| `0x700076a1e0` | builds record via `f_7001838b6c`/`f_7001838ed4` and `f_700074554c` | I |
| `0x700076a530` | walks list at this`+0x998`, calls `f_700183b3c0` per entry | I |
| `0x700076a8a0` | uses pointer at `+0x6c0`, calls `f_7000721768` and `f_70018377fc` | I |
| `0x700076ab04` | returns halfword at `+0x0` after `f_700183567c` guard | I |
| `0x700076ac74` | calls `f_700183564c`, forwards result to `f_7001835648` | I |
| `0x700076acb0` | memset plus `f_700076b310` build a large table | I |
| `0x700076b310` | formats text via `f_700074554c`, terminates with `ST8[x8+x9]` | I |
| `0x700076b434` | formats a "`%s: %d for %d`" stat line into the caller buffer with strlen and strcat | C |
| `0x700076b7bc` | formats a pitcher line "`%s: %s IP, %d BB, %d K`" with strncpy and the %1.2f formatter `f_7001859b50` | C |
| `0x700076b87c` | row lookup then writes through `f_70018530e4` | I |
| `0x700076b8e8` | row lookup, another `f_7001853104` write target | I |
| `0x700076b958` | extracts 3-bit field (bits 11-13) of halfword `+0x0` | I |
| `0x700076b9a4` | returns low 3 bits of byte at `+0x0` | I |
| `0x700076b9e8` | returns bits 11-13 of halfword at `+0x0` | I |
| `0x700076ba2c` | returns low 3 bits of byte at `+0x1` | I |
| `0x700076ba70` | row lookup, adds `0xc29` to `f_70018530bc` result | I |
| `0x700076bae0` | row lookup, adds `0xc29` to `f_70018530d4` result | I |
| `0x700076bb50` | builds bitmask 1<<(`x0-0xb2`) for `x0` up to `0xce` | I |
| `0x700076bb90` | tests bit (`x0-0xb2`) of a `0x17d` mask | I |
| `0x700076bbe0` | reads setting `0x3d` when `f_7001824b44` succeeds | I |
| `0x700076bc20` | queries `f_7001820b68` then `f_7001820b98` with `x0`/`x1` | I |
| `0x700076bc80` | fills out-param with `f_7001825004` when `f_7001824b44` succeeds | I |
| `0x700076bcd0` | reads setting `0x44`, returns 1 fallback | I |
| `0x700076bd10` | reads setting `0x13`, returns 0 fallback | I |
| `0x700076bd50` | reads setting 0 with `f_7001824b74`, returns 0 | I |
| `0x700076bd90` | reads setting `0x43`, returns 3 fallback | I |
| `0x700076bdd0` | reads byte at config`+0x970`, calls `f_7001819dc0`/`f_700181a688` | I |
| `0x700076be30` | maps `x0` in 0..`0x1d` to `x0`+5, else -1 | I |
| `0x700076be80` | reads setting `0x53`, maps to `0x1e` or value-5 | I |
| `0x700076beb0` | dispatches on `x0` in 1..3, tail-sets setting `0x53` | I |
| `0x700076bf50` | handles `x0` <= 3 using `f_7001824b44` and `f_7001824b74` | I |
| `0x700076bfb0` | queries `f_70008e0510` and `f_70008e1848`, returns boolean | I |
| `0x700076c010` | resolves `f_7001819d80` into a cleared out-param | I |
| `0x700076c060` | combines `f_7001826310` value with setting read via `f_7001824b44` | I |
| `0x700076c100` | reads setting `0x3e` after `f_7001824b44` check, returns bool | I |
| `0x700076c150` | compares setting `0x13` with 4, else reads `0x18`, returns 1 | I |
| `0x700076c1e0` | returns true when setting `0x14` is zero | I |
| `0x700076c200` | guards `x0` <= `0x1d` then calls `f_7001824b44` with out-param | I |
| `0x700076c260` | reads index via `f_700185c420` then loads record with `f_7001824b44` | I |
| `0x700076c2c0` | same index load through `f_700185c420` then `f_7001824b44` | I |
| `0x700076c320` | returns 0xe when setting `0x13` is not 3 | I |
| `0x700076c360` | reads setting `0x26` then fills record via `f_70018199e4`/`f_7001820d00` | I |
| `0x700076c4d0` | reads setting `0x13` then `f_7001819dc0`/`f_700181a688` lookups | I |
| `0x700076c5c0` | indexes int table at `+0x9d4` by `x0`, index <= `0x1d` | I |
| `0x700076c5e0` | calls `f_70018688e4` with `x1` = 0, returns low byte | I |
| `0x700076c600` | calls `f_70018688e4` with `x1` = 1, returns low byte | I |
| `0x700076c620` | returns setting `0x1c` when (value & `0xfc`) is zero, else -1 | I |
| `0x700076c650` | returns setting `0x1a` when <= `0x1e`, else -1 | I |
| `0x700076c680` | returns byte config value of key `0x1b` when it is below `0x1e`, otherwise -1 | I |
| `0x700076c6b0` | returns config value 9 when the `f_7001824b44` predicate holds, otherwise returns 0 | I |
| `0x700076c6f0` | reads byte at config`+0x970` then calls `f_7001819dc0` | I |
| `0x700076c740` | creates entry via `f_7001819d80` and stores byte at `+0x10` | I |
| `0x700076c7e0` | compares settings `0x1b` and `0x1c`, calls `f_700185c600` | I |
| `0x700076c850` | reads settings `0x1b`/`0x1c` and computes via `f_70018252a0` and `f_700073b19c` | I |
| `0x700076c930` | discards result of setting `0x14` read, returns 0 | I |
| `0x700076c950` | writes `x0` through `f_7001824c18` after `f_7001824b14` check | I |
| `0x700076c990` | writes `x0` and `x1` through `f_7001824c18` | I |
| `0x700076c9e0` | iterates entries at config`+0x970` with `f_7001824ff0` | I |
| `0x700076ca50` | calls `f_7001824ff0` with `x0` and `x1` | I |
| `0x700076caa0` | guards `x0` <= `0x99` then writes setting via `f_7001824c18` | I |
| `0x700076cae0` | guards byte `x0` <= `0x99` then sets setting via `f_7001824c18` | I |
| `0x700076cb20` | same `0x99` guard, second setter variant | I |
| `0x700076cb60` | byte `0x99` guard, second setter variant | I |
| `0x700076cba0` | guards `x0` <= `0x1d` then `f_7001819d80`/`f_700181a690` lookup | I |
| `0x700076cc40` | sets settings 0xf to `0x12` by re-entering `f_7001824c18` | I |
| `0x700076cd00` | calls `f_7001825c20` when setting `0x13` differs from 3 | I |
| `0x700076cd4c` | copies string with strncpy, sets `+0x40` zero and `+0x44` = 6 | C |
| `0x700076ce28` | zeroes `0x28` bytes at `x0` then strncpy of `0x27` | C |
| `0x700076ce44` | zeroes `+0x8`, `+0x10`, `+0x28` then strncpy `0x13` bytes | C |
| `0x700076ce60` | returns bit 3 of the byte at `+0x5a` as a single boolean flag | I |
| `0x700076ce6c` | returns the two-bit field at bits 1-2 of the byte at `+0x5a` | I |
| `0x700076ce78` | bounds-checks `x0` against `0xd9` then returns the dword at `+0x4` of record `x0` in a `0x50`-byte-stride t... | I |
| `0x700076cea0` | guards `x0-0xd9`, reads word `+0x3c` of `0x50`-stride record | I |
| `0x700076cec8` | guards `x0-0xd9`, reads 16-bit `+0x44` of `0x50`-stride record | I |
| `0x700076cef0` | guards `x0-0xd9`, reads 16-bit `+0x42` of `0x50`-stride record | I |
| `0x700076cf18` | tests bit 0x8 of byte `+0x40`, returns 0 or 1 | I |
| `0x700076cf48` | extracts bits 1-2 of byte `+0x40` in `0x50`-stride record | I |
| `0x700076cf74` | guards index then calls `f_70005398c0` on record | I |
| `0x700076d01c` | returns pointer `+0x10` of record plus `0xc29` | I |
| `0x700076d08c` | returns the qword at `+0x10` of table record `x0` (`0x50`-byte stride) biased by `+0xc29` | I |
| `0x700076d0b8` | returns pointer `+0x18` of record plus `0xc29` | I |
| `0x700076d0e4` | returns pointer `+0x20` (else `+0x8`) plus `0xc29` | I |
| `0x700076d110` | returns the qword at `+0x8` of table record `x0` (`0x50`-byte stride) biased by `+0xc29` | I |
| `0x700076d13c` | guards `x0-0xd9`, reads word `+0x28` of `0x50`-stride record | I |
| `0x700076d164` | guards `x0-0xd9`, reads 16-bit `+0x30` of `0x50`-stride record | I |
| `0x700076d18c` | indexed dword read from the `+0xa4c` table keyed by `x0`; the flag path calls `f_7000660498`, default `0x1e` | I |
| `0x700076d234` | range-checks `x0-0x23` against `0x3b` then calls `f_7000660498` | I |
| `0x700076d2a4` | calls two helpers then indexes table at `+0xa4c` | I |
| `0x700076d2e0` | saves `x19`-`x27` and calls `f_70005398c0` with `0x101` | I |
| `0x700076d3c0` | builds packed constant `0x21100000` then calls two helpers | I |
| `0x700076d570` | saves six callee registers then calls `f_70005398c0` | I |
| `0x700076d668` | empty function, 5 lines: prologue and return only (one franchise caller) | I |
| `0x700076d66c` | returns zero | I |
| `0x700076d674` | returns zero | I |
| `0x700076d67c` | returns zero | I |
| `0x700076d684` | empty function, 5 lines: prologue and return only; three franchise callers | I |
| `0x700076d688` | empty stub, 5 lines: prologue and return only; reached from the libwebp callers | I |
| `0x700076d68c` | returns the constant 0 (single `x0` assignment, 7 lines) | I |
| `0x700076d694` | empty stub, 5 lines: prologue and return only; only libwebp decode paths call it | I |
| `0x700076d698` | empty function, 5 lines: prologue and return only (two franchise callers) | I |
| `0x700076d69c` | returns zero | I |
| `0x700076d6a4` | zeroes 16 bytes at `x0` and initialises thread-local pools | I |
| `0x700076d7ac` | null-tests pointer at `x0`+0 before thread-local pool access | I |
| `0x700076d86c` | returns v1/v2 when v2 positive, else zero | I |
| `0x700076d884` | returns v1/v2 when v2 positive, else zero | I |
| `0x700076d89c` | guarded divide of combined v2-v3-v1+v4 float expression | I |
| `0x700076d8cc` | float helper: returns 27.0f * v2 in v0 unless v2 > 0 and v1 == 0, which yields 0 | I |
| `0x700076d904` | returns `x0` over `x1`+`x2`+`x3`+`x4`, zero guarded | I |
| `0x700076d930` | calls `f_700185a230` then scales by `0x3a83126f` constant | I |
| `0x700076d980` | returns `x0`+`x1`+2*`x2`+4*`x3` integer sum | I |
| `0x700076d994` | returns `x0`+`x1`+`x2` integer sum | I |
| `0x700076d9a0` | converts two integer ranges to floats, zero when empty | I |
| `0x700076da34` | guards `x0` then builds floats from `x1` and `x3`+`x4` | I |
| `0x700076da7c` | guards `x0` then divides int `x0` by 3.0 | I |
| `0x700076daa4` | returns `x1`*60/`x0` as float, zero guarded | I |
| `0x700076dac8` | returns `x1`*60/`x0` as float, zero guarded | I |
| `0x700076daec` | returns `x0`/`x1` as float, zero guarded | I |
| `0x700076db08` | returns `x1`*60/`x0` as float, zero guarded | I |
| `0x700076db2c` | returns (`x1`+`x2`)*`x3` and `x0`+`x2` as floats | I |
| `0x700076db54` | returns float difference v0-v1 | I |
| `0x700076db5c` | computes `x1`-`x2`+`x3`+`x4`-`x5` as float, `x0` guarded | I |
| `0x700076db88` | maps (`x0`-`x3`)-(`x1`+`x2`) to float with FMA bias | I |
| `0x700076dc10` | returns doubled `x0` and `x1` when `x0`+`x1` exceeds 1 | I |
| `0x700076dc40` | applies affine map with -0.598 constant to ints | I |
| `0x700076dc6c` | guards `x0` then divides by 3 and scales 9*(`x1`+`x2`) | I |
| `0x700076dc98` | returns `x1`/`x0` as float, zero guarded | I |
| `0x700076dcb4` | returns `x0`/(`x0`+`x1`) as float, zero guarded | I |
| `0x700076dcd4` | divides `x0` by `x1` then multiplies by constant | I |
| `0x700076dcfc` | normalises `x0`/`x1` then rescales, zero guarded | I |
| `0x700076dd24` | float helper computing ((v3/3.0f)/9.0f) * ((v2 - v0)/10.0f + 0.5f - v1) | I |
| `0x700076dd54` | vector computation via `f_700185a080` comparing two floats | I |
| `0x700076df98` | period-wrap helper: adds v0+v1 and steps by `0xff5c` while the sum exceeds v1 | I |
| `0x700076dfe4` | adds v0+v1 then guarded divide, else zero | I |
| `0x700076e004` | returns `x1`*60/`x0` as float, zero guarded | I |
| `0x700076e028` | divides integer `x0` by float v0, zero guarded | I |
| `0x700076e04c` | returns (`x0`+`x1`)/(`x0`+`x1`+`x2`), zero guarded | I |
| `0x700076e070` | returns sum of five integers | I |
| `0x700076e084` | loads pointers `+0x6d0`/`+0x6d8`/`+0x6e0` then calls five helpers | I |
| `0x700076e1f8` | clears counters reached via `+0x6d0`, `+0xd28`, `+0xd38`, `+0xd40` | I |
| `0x700076e254` | guards `x0` then stores `x1` in word table `+0x108` | I |
| `0x700076e26c` | stores `x1` in `+0xd38` table, clears `+0xd40` slot | I |
| `0x700076e290` | clears slot `x1` then loads pointer table at `+0xf8` | I |
| `0x700076e2f8` | queries `f_700185a89c` then `f_700185a9c4`, returns 1 | I |
| `0x700076e368` | reads byte `+0x190` of object from `f_700185a8e0` | I |
| `0x700076e3b0` | clears stack slot `+0x18` then runs six-helper query | I |
| `0x700076e4e0` | reads byte `+0x192` of object from `f_700185a8e0` | I |
| `0x700076e520` | reads byte `+0x193` of object from `f_700185a8e0` | I |
| `0x700076e560` | guards `x2`, three helper calls, returns low bit | I |
| `0x700076e640` | guards `x2`, opens via `f_700185a8e0`, stores result | I |
| `0x700076e7c0` | zeroes out param, guarded helper chain returns bool | I |
| `0x700076e8b0` | queries `f_700185a8e0` then `f_700185a978` on stack temp | I |
| `0x700076e970` | queries `f_700185a8e0` then `f_700185a978` | I |
| `0x700076ea30` | clears `+0x18` then queries `f_700185a8e0` and `f_700185a978` | I |
| `0x700076eb00` | clears `+0x18` then queries `f_700185a8e0` and `f_700185a978` | I |
| `0x700076ebd0` | clears `+0x18` then queries `f_700185a8e0` and `f_700185a9a4` | I |
| `0x700076ec60` | clears `+0x18` then queries `f_700185a8e0` and `f_700185a978` | I |
| `0x700076ed30` | clears `+0x18` then queries `f_700185a8e0` and `f_700185a978` | I |
| `0x700076edf0` | stack temp query via `f_700185a8e0` and `f_700185a978` | I |
| `0x700076eeb0` | zeroes out param, guarded chain returns bool bit | I |
| `0x700076ef98` | large routine, six helpers, early out when `x1` null | I |
| `0x700076f53c` | range-checks `x0-0x1d` then two helpers, returns 0 | I |
| `0x700076f5b8` | range-checks `x0-0x1d` then two helpers, returns 0 | I |
| `0x700076f634` | range-checks `x0-0x1d`, zeroes local, calls two helpers | I |
| `0x700076f6b8` | range-checks `x0-0x1d` then two helpers, returns 0 | I |
| `0x700076f738` | range-checks `x0-0x1d` then two helpers, returns 0 | I |
| `0x700076f7b8` | range-checks `x0-0x1d` then two helpers, returns 0 | I |
| `0x700076f840` | large body over `f_70018c1870` plus three helpers | I |
| `0x700076fb30` | loops with counters 0/5/9 calling `f_7000744e84` family | I |
| `0x700076ff70` | recursive walker tail-calling itself over helper chain | I |
| `0x70007700e8` | tail-call thunk into `f_700076ff70` with no other work | I |
| `0x70007700ec` | compares `+0x4` ints then strcmp, zero when null | C |
| `0x70007701c0` | large parser writing bytes through `ST8[x14]` | I |
| `0x70007703f0` | 306-line name-table walker: loops with `f_700185bc90`/`f_700185c230`/`f_700185be70` and writes the next... | I |
| `0x7000770840` | advances `+0x3b8`/`+0xc23` pointers then calls `f_7000574c40` | I |
| `0x7000770900` | logs "`Looping over all teams to find a player`" and prints "`Found %s %s on the %s roster`" once... | C |
| `0x7000770a90` | builds array with `f_7000771b10` then sorts with qsort | C |
| `0x7000770c2c` | passes stack int to `f_7000768334` and returns it | I |
| `0x7000770c60` | allocates `0x14` then runs six-helper lookup chain | I |
| `0x7000770f20` | tests `f_700185be70` result then calls five helpers | I |
| `0x70007711b0` | allocates `0x14` then five helpers incl `f_7000744e84` | I |
| `0x70007712c0` | calls `f_70007695f8` then builds and compares record | I |
| `0x7000771590` | queries six accessors and assembles a record | I |
| `0x7000771890` | loads list at `+0x6c0` and sorts it with qsort | C |
| `0x70007719f8` | calls `f_70007701c0` twice, the second as tail | I |
| `0x7000771a20` | clears stack slot then `f_700185d27c` and four helpers | I |
| `0x7000771b10` | memsets a buffer, fills it, then qsorts | C |
| `0x7000772054` | range-checks `x0`-6 then three helpers | I |
| `0x7000772250` | fills candidate list from `f_700181c8f8` and qsorts | C |
| `0x7000772510` | guarded list build using safe divide `f_700076d884` | I |
| `0x70007727f0` | guarded list build then qsort | C |
| `0x7000772ac4` | 2D range check then lookup via pointer `+0xd58` | I |
| `0x7000772b00` | guards `x0-0x1d` then qsorts built table | C |
| `0x7000772d60` | two loaders, builds table via `f_7000771b10`, qsorts | C |
| `0x7000773084` | queries `f_700182037c` then `f_70018203d4`, returns 0 | I |
| `0x70007730cc` | bounded word lookup at `+0xfc0`, defaults 1 | I |
| `0x70007730ec` | bounded word lookup at `+0x38`, defaults 2 | I |
| `0x7000773110` | stores id and flag, zeroes `0x4368`-byte table | I |
| `0x7000773180` | large initialiser calling six helpers including `f_7000def868` | I |
| `0x7000773514` | builds list via `f_7000def868` and five helpers | I |
| `0x70007737d8` | comparator on int at `+0x8`, greater-than, 0 if null | I |
| `0x7000773800` | loads count at +0 then sorts list with qsort | C |
| `0x7000773ae0` | qsorts `0x4368`-byte table using `f_7000def868` | C |
| `0x7000773da0` | very large dispatcher over six helpers, guarded by `x1` | I |
| `0x70007747f0` | comparator on int at +0, less-than, 0 if null | I |
| `0x7000774820` | memsets a record then fills it via five helpers | C |
| `0x7000774a80` | reads count at +0 then queries six helpers | I |
| `0x7000774c30` | memsets and allocates then calls `f_70007750e0` | C |
| `0x70007750e0` | large routine indexing the table at `+0x4368` | I |
| `0x7000776d74` | bounded dispatch on `x0`<4 through table `+0xab0` | I |
| `0x7000776e10` | builds record via `f_7000774a80` and five helpers | I |
| `0x700077722c` | guarded `f_700077a298`, `f_7000774c30` and `f_7000773514` | I |
| `0x70007773d0` | builds via `f_7000774c30` then `f_7000773514` | I |
| `0x7000777750` | seeds table via `f_7000773110` then `f_7000774820` | I |
| `0x70007777a8` | seeds table via `f_7000773110` then `f_7000776e10` | I |
| `0x7000777800` | seeds table, qsort helper, then `f_700077722c` | I |
| `0x700077785c` | seeds table via `f_7000773110` then `f_700077722c` | I |
| `0x70007778a4` | seeds table, sorts, then `f_700077722c` with `x3` | I |
| `0x7000777918` | seeds table then sorts and rebuilds via three helpers | I |
| `0x70007779e8` | seeds table via `f_7000773110` then `f_7000774c30` | I |
| `0x7000777aa4` | comparator on int at `+0x8`, less-than, 0 if null | I |
| `0x7000777ad0` | clears stack slot then queries five helpers | I |
| `0x7000777cd4` | bounded float lookup in table at `+0x110` | I |
| `0x7000777cf0` | guarded `f_700183aa1c` then two helpers, zero if null | I |
| `0x7000777df8` | allocates `0x14` then five-helper build | I |
| `0x7000777f00` | guarded call of `f_7000777df8` then four helpers | I |
| `0x7000777fa4` | reads pointer at +0 then three helpers | I |
| `0x70007780a4` | guarded call of `f_7000777df8` then four helpers | I |
| `0x7000778148` | guarded build via `f_7000777df8` with stack temp `+0x1c` | I |
| `0x7000778224` | guarded `f_7000777cf0` then four helpers | I |
| `0x7000778320` | guarded `f_7000777cf0` then four helpers, returns flag | I |
| `0x70007783cc` | guarded `f_7000777cf0` then four helpers, bit result | I |
| `0x70007784b4` | reads pointer at +0, compares kind 8, six helpers | I |
| `0x70007786b8` | reads id at `+0xc`, resolves then calls `f_7000778790` | I |
| `0x7000778790` | large ranking routine over six accessors | I |
| `0x7000778c5c` | compares ids at `+0xc` then calls `f_7000778db0` | I |
| `0x7000778db0` | computes rank via six helpers incl `f_7000779450` | I |
| `0x70007792fc` | compares ids at `+0xc` then calls `f_7000778db0` | I |
| `0x7000779450` | large loop collecting ranked entries via six helpers | I |
| `0x7000779b50` | resolves id via `f_7000767094` then five helpers | I |
| `0x7000779ccc` | calls `f_7000779f30` and five accessors | I |
| `0x7000779d6c` | passes object`+0x998` into `f_7000768334` and `f_70007786b8` | I |
| `0x7000779e70` | reads `+0x998` then four helpers and allocation | I |
| `0x7000779f30` | reads id at `+0xc`, resolves, ranks via `f_7000778790` | I |
| `0x700077a054` | 2D bounded lookup indexed by `x0` and low byte `x1` | I |
| `0x700077a08c` | range-checked two-helper call, returns 0 | I |
| `0x700077a0e4` | indexes 0xc-stride table, returns `x8` equal `x1` | I |
| `0x700077a150` | guarded lookup then stores byte at `x0` | I |
| `0x700077a240` | stores the low byte of `x1` at `+0x0` (one-byte setter) | I |
| `0x700077a248` | queries `f_7001863740` then `f_7001863794` | I |
| `0x700077a298` | queries `f_7001863740` then `f_7001863794`, 0 on miss | I |
| `0x700077a2e0` | queries `f_7001863740` then `f_7001863794` | I |
| `0x700077a330` | queries `f_7001863740` then `f_7001863794` | I |
| `0x700077a380` | queries `f_7001863740` then `f_7001863770` | I |
| `0x700077a3cc` | queries `f_7001863740` then `f_7001863814` | I |
| `0x700077a414` | queries `f_7001863740` then `f_70018637bc` | I |
| `0x700077a45c` | queries `f_7001863740` then `f_7001863aac` with `x1` | I |
| `0x700077a4b8` | queries `f_7001863740` then `f_7001863844` | I |
| `0x700077a500` | queries `f_7001863740` then `f_7001863aac`, 44 ops | I |
| `0x700077a5dc` | queries `f_7001863740` then `f_7001863888` | I |
| `0x700077a624` | queries `f_7001863740` then `f_70018638e0` | I |
| `0x700077a680` | reads byte `+0xa14` of object from `f_7001863740` | I |
| `0x700077a6d0` | sorts via `f_7000771890` then reads byte `+0xa14` | I |
| `0x700077a88c` | opens via `f_7001863710` then two accessors | I |
| `0x700077a8ec` | opens via `f_7001863710` then `f_70018637ec` | I |
| `0x700077a9b0` | loops index 0..`0x1e` querying `f_7001863874` | I |
| `0x700077aa00` | opens via `f_7001863710` then two accessors | I |
| `0x700077aa60` | opens via `f_7001863710` then memsets via `f_70018639e4` | C |
| `0x700077aa90` | opens via `f_7001863710` then `f_7001863830` | I |
| `0x700077aad8` | opens via `f_7001863710` then `f_70018637d8` | I |
| `0x700077ab20` | opens via `f_7001863710` then `f_7001863860` | I |
| `0x700077ab68` | opens via `f_7001863710` then `f_7001863874` | I |
| `0x700077abb0` | opens via `f_7001863710` then `f_70018638a4` | I |
| `0x700077abf8` | opens via `f_7001863710` with no further calls | I |
| `0x700077ac2c` | calls `f_700077a240` then `f_700077a6d0` on stack temp | I |
| `0x700077ac58` | comparator on int at `+0x8`, greater-than, 0 if null | I |
| `0x700077ac7c` | comparator on int at `+0x8`, less-than, 0 if null | I |
| `0x700077aca0` | compares `+0x8` values then strcmp, zero when null | C |
| `0x700077ad10` | memsets, fills via `f_7000771b10`, then qsorts | C |
| `0x700077af40` | reads id at `+0xc` then calls `f_700077ad10` | I |
| `0x700077afd0` | computes float rate `x22`/`x21` through six helpers | I |
| `0x700077b160` | computes scaled rate `x22`/`x21` via `f_700183eafc` | I |
| `0x700077b2f0` | stores `x8` into `+0xd80` object then memsets `0x320` bytes | C |
| `0x700077b3c0` | if non-null sorts records with qsort and five helpers | C |
| `0x700077b6a0` | tests `f_70006abce0` then calls five more helpers | I |
| `0x700077b7a0` | guarded `f_700183b3c0` then compares result flags | I |
| `0x700077b838` | guarded `f_700183b3c0` then three helpers, compares | I |
| `0x700077b90c` | reads pointer at +0 then five-helper chain | I |
| `0x700077ba94` | guards two pointers, reads `[x20]`, calls `f_700077cfc0` | I |
| `0x700077bcb0` | large `0x100`-frame initialiser calling `f_700181ac54` and `f_700183b3c0` | H |
| `0x700077c350` | compares float fields at `+0x4` of two objects | I |
| `0x700077c38c` | looks up entry via `f_700183b3c0`, returns index plus one | I |
| `0x700077c534` | builds stack temporaries then calls `f_700077bcb0` and `f_700182034c` | I |
| `0x700077c790` | reads count at `+0x798`, branches below 1, calls `f_70006abce0` | I |
| `0x700077c820` | zeroes `0x320`-byte buffer with memset then sets `0x64` | I |
| `0x700077c8a8` | `0x130`-frame wrapper that calls roster builder `f_700077bcb0` | I |
| `0x700077cba0` | clears object with memset then calls `f_7001825e40` and `f_7001825f60` | I |
| `0x700077ccf0` | reads count at `+0x798` and calls `f_70006abcb8` below 1 | I |
| `0x700077cd80` | looks up entry via `f_700183b3c0` out-param and tests bit 0 | I |
| `0x700077cee0` | walks list at `+0xda8` calling `f_7001824f80` and `f_7000742c70` | I |
| `0x700077cfc0` | loads pointer at `+0x0` then tail-calls `f_700183bb94` with 0xa | I |
| `0x700077cff4` | tests index <= `0x1d` and value <= 0xa via `f_700077d024` | I |
| `0x700077d024` | scans container under lock `f_7001864c78`/`f_7001864ca8`, returns element | I |
| `0x700077d22c` | scans trade container under lock, calls `f_7001864098` | I |
| `0x700077d478` | iterates container, stores two ints at `+0x4c` and `+0x50` | I |
| `0x700077d6f0` | reads field `+0x40` then calls `f_700077da5c` and `f_700077d860` | I |
| `0x700077d7b0` | reads field `+0x40` then calls `f_700077da5c` | I |
| `0x700077d860` | reads fields `+0x40` and `+0x44`, drives `f_7001864028`/`f_7001864040` | I |
| `0x700077da5c` | long locked container scan calling `f_7001864028` and `f_7001864710` | I |
| `0x700077dea0` | loops list at `+0x6c0` comparing entries via `f_700181a81c` | I |
| `0x700077e0e8` | scans container under lock and returns state 9 | I |
| `0x700077e420` | builds list via `f_7001812190`/`f_700076c680` under lock | H |
| `0x700077e6cc` | looks up entry by id under lock `f_7001864c78`/`f_7001864cfc` | I |
| `0x700077e74c` | scans container under lock, calls `f_700186412c`, returns 0 | I |
| `0x700077e944` | reads `[x0]`, resolves via `f_70007808a0`/`f_7000711b1c`, tail `f_700183bb94` | I |
| `0x700077eae4` | marks a `0x18`-byte struct invalid with `0xff08` pattern | I |
| `0x700077eb00` | tests bit (byte `+0x14` minus 6) of mask `0x31` | I |
| `0x700077eb1c` | returns halfword at table+`x1`*2 for index <= 3 else `0xffff` | I |
| `0x700077eb3c` | returns halfword from table`+0x8` when index <= 3 | I |
| `0x700077eb60` | reads `+0x4c` and calls `f_7001863f8c`/`f_7001863ff4` | I |
| `0x700077eccc` | initialises three `0x18`-byte entries and clears flag `+0xf2` | I |
| `0x700077ed3c` | initialises entry, adds one via `f_700077eb60`, stores count `+0xf1` | I |
| `0x700077edec` | indexes `0x18`-byte array by byte `+0xf0`, max 9 | I |
| `0x700077ee38` | validates index <= 9 and writes result pointer out | I |
| `0x700077ee6c` | compares halfword at `+0x98` with a value, returns 0 or 1 | I |
| `0x700077efb8` | bounds-checks byte `+0xf0` then calls `f_70018646f0`/`f_7001864710` | I |
| `0x700077f0a8` | bounds-checks index then calls `f_700079f8e4`/`f_700079f9e8` | I |
| `0x700077f140` | reads count at `+0xf0` and walks entries when non-zero | I |
| `0x700077f200` | collects entries then qsorts with comparator `f_700077ee6c` | C |
| `0x700077f468` | tail qsorts entries of size `0x18` using comparator at `+0xd98` | C |
| `0x700077f47c` | compares bytes at `+0x14` of two entries against 3 | I |
| `0x700077f56c` | clears a `0x2e`-byte record and stores `x8` at `+0x8` | I |
| `0x700077f590` | compares 32-bit fields at `+0x0` of two objects | I |
| `0x700077f5a8` | queries globals `0x1e` and `0x26` via `f_7001824b74`, compares | I |
| `0x700077f640` | fills bytes `+0x1c` to `+0x29` with `0x01` pattern | I |
| `0x700077f8dc` | collects entries via `f_700079b240` then qsorts them | C |
| `0x700077fd00` | range-checks two indices <= `0x1d` then calls `f_700073b19c` | I |
| `0x700077fe14` | queries `f_70018260f0`, else calls `f_7001812610`(`0xffff`,`0xffff`) | I |
| `0x700077fe7c` | looks up entry then tests bit 6 of byte `+0x26` | I |

</details>
<details>
<summary><code>0x7000780000</code> to <code>0x70007bffff</code> · 642 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000780058` | resolves an id via `f_7001812610` and calls `f_700077fe7c` | I |
| `0x70007800f4` | reads id at `+0x40` and calls `f_7000754620`/`f_70007546d0` on `+0x760` | I |
| `0x7000780454` | calls `f_7000780470` and tests result plus one | I |
| `0x7000780470` | fetches global `0x24`, iterates calling `f_7000712064`/`f_7000705aa0` | I |
| `0x70007807a4` | table lookup returning int at `+0x2f4` plus index*4 | I |
| `0x70007807c4` | compares two table ints at `+0xdb0` against 2 | I |
| `0x700078084c` | returns whether table[`+0x2f4`][index] minus 3 >= 2 | I |
| `0x7000780878` | returns whether table[`+0x2f4`][index] >= 2 | I |
| `0x70007808a0` | dereferences `[x0]` and compares halfword `+0x98` with `0xd06` | I |
| `0x70007808f0` | classifies two ints at `+0x2f4`/`+0x2f8`, returning 2 | I |
| `0x7000780ab4` | reads byte at `+0x36c` indexed by id at `+0x98` | I |
| `0x7000780ad8` | validates type <= 2 then calls `f_70017d1c28`/`f_70017d1c64` | I |
| `0x7000780b50` | walks list at `+0xda8`, converts ints to floats, tail `f_700185a080` | I |
| `0x7000780c70` | divides an int by 10.0f after type <= 2 check | I |
| `0x7000780cf8` | loads `0x0000000200000002` constant then calls `f_7000780e30`/`f_70007815f0` | I |
| `0x7000780dfc` | fills `0x80` bytes at `+0xdb0` with `0x0000000200000002` | I |
| `0x7000780e30` | builds list via `f_7001812190` then calls `f_700079ea78` | I |
| `0x7000781054` | reads count at `+0x6f8` and calls `f_70007815f0` | I |
| `0x7000781110` | builds array via `f_700181ac54` then qsorts it | C |
| `0x7000781388` | calls `f_70018c1a40`(3,`x1`) and stores result at `+0xdf8+0x74` | I |
| `0x700078158c` | validates id at `+0x98` then calls `f_70007815f0` with out-param | I |
| `0x70007815f0` | large builder calling `f_70007a0718` and `f_700183dd60` | H |
| `0x7000781e7c` | returns 0 unless byte at `+0x734` set; calls `f_7000742c70` | I |
| `0x7000781ffc` | checks `f_7000781e7c` then calls `f_7000710d60` and tail `f_700185a080` | I |
| `0x70007821f0` | builds entries via `f_700077eccc`/`f_700077f0a8` under `f_7001864fe4` | I |
| `0x70007825e8` | null-guards two pointers then calls `f_7001863f8c`/`f_7001863ff4` | I |
| `0x7000782750` | clears record then qsorts via `f_7000782974` | C |
| `0x7000782974` | large builder calling `f_7000711b1c`/`f_7000742b70` and `f_70007808f0` | H |
| `0x7000782e98` | compares ints at `+0x8` of two entries | I |
| `0x7000782f5c` | clears fields then tail `f_700185a080`, stores ints at `+0x14` | I |
| `0x70007830d0` | dispatches trade logic with constants 2 and `0x10` to `f_7000783330` | I |
| `0x7000783330` | fetches global `0x23` then calls `f_7000794920`/`f_70007944e0` | I |
| `0x70007834c8` | scores candidates via `f_7000794790` and `f_7000794920` | H |
| `0x7000783884` | reads id at `[x1]`, calls `f_700076c360`(6) then `f_7000791dac` | I |
| `0x7000783d90` | main trade evaluation loop calling `f_70007830d0` and `f_700076c200` | H |
| `0x7000784e28` | looks up team table at `+0x2f4` then calls `f_7000770a90` | I |
| `0x7000784e80` | bounds-checks index against 0xa then calls `f_700079b180`/`f_700079af90` | I |
| `0x7000784f00` | evaluates offers via `f_70007800f4` and `f_7000780470` | H |
| `0x70007852e4` | builds a list in stack slots then qsorts it | C |
| `0x70007859b0` | very large routine calling `f_7000799520` and `f_700077a298` | H |
| `0x70007871e0` | memsets trade state then calls `f_7000788008`/`f_70007882a0` | H |
| `0x7000788008` | checks flags, reads bytes `+0x0` and `+0x2a`, calls `f_70007852e4` | I |
| `0x70007882a0` | builds candidate array, qsorts it, calls `f_700079ae2c` | C |
| `0x7000788514` | reads `[x1]` and field `+0x70`, calls `f_700185c230` | I |
| `0x7000788670` | indexes container at `x1`-1 via `f_7001863f8c`/`f_7001863ff4` | I |
| `0x7000788720` | trade evaluation via `f_700078bed0` and container helpers | H |
| `0x7000788c40` | memsets state then calls `f_7000789580` and `f_70007815f0` | H |
| `0x7000789580` | builds list via `f_700079ae2c`/`f_700079b0f4` and `f_700077fd00` | H |
| `0x7000789970` | CPU trade logic driver: prints "`*** CPU Trade Logic for %s ***`" then loops the teams making tra... | C |
| `0x700078b860` | adds the user team to the list of teams with matching players ("User team (%s) randomly added") b... | C |
| `0x700078bc08` | forwards arguments to `f_7000788514` and `f_700077fd00` | I |
| `0x700078bcf4` | formats two strings through `f_7001844144` after null check | C |
| `0x700078bd40` | null-guards then container operations `f_7001863f8c`/`f_7001863f04` | I |
| `0x700078be64` | calls `f_7001863f8c` with a cleared out-param slot | I |
| `0x700078bed0` | large trade valuation loop calling `f_7000437c18` | H |
| `0x700078c868` | adds user team to the trade list via `f_700079c178` | H |
| `0x700078cb4c` | compares ints at `+0x5c` of two entries, returns -1/0/1 | I |
| `0x700078cba0` | stores `+0x4c` value and resolves via `f_7001863f8c` | I |
| `0x700078ccfc` | checks type via `f_700076c360`(6) then calls `f_700077cff4` | I |
| `0x700078cfbc` | builds key via `f_7001863cd8` then calls `f_70007aa5a0` | I |
| `0x700078d0ac` | team-index bounds check then `f_700185c110` and `f_7000767844` | I |
| `0x700078d4d0` | iterates via `f_700185c110`/`f_700185d27c` and formats strings | I |
| `0x700078d6bc` | clears record then calls CPU trade logic `f_7000789970` | C |
| `0x700078d6f0` | resolves teams via `f_700181a6fc`(`0xd06`) then calls `f_700078cba0` | I |
| `0x700078dcf4` | memsets state then calls `f_70007871e0` and `f_7000788c40` | I |
| `0x700078de80` | scans trade list under lock, calls `f_700077da5c` | H |
| `0x700078e438` | validates type <= 2 then tests player id `+0x98` | I |
| `0x700078e4b4` | validates type <= 2 then calls `f_70017d1c48`/`f_70017d1c64` | I |
| `0x700078e540` | clears record via `f_700077f56c` then calls `f_70007852e4` | I |
| `0x700078e580` | fetches global `0x1f` then builds list via `f_7001812190` | H |
| `0x700078ebf0` | fetches global `0x1f` then calls `f_700078d6f0` | H |
| `0x700078f354` | validates selector <= 3 then container ops `f_7001864028`/`f_7001864040` | I |
| `0x700078f658` | walks list at `+0x350` via `f_700078f9b4` | I |
| `0x700078f9b4` | validates team index then calls `f_700184f534`/`f_70006abee8` | I |
| `0x700078faf0` | stores key at `+0x0`, memsets table, calls `f_700073d284` | I |
| `0x700078fddc` | validates id <= `0x12b` and resolves it via `f_7001863f8c` | I |
| `0x700078feac` | clears out-param and calls `f_7001863f8c` | I |
| `0x700078ff40` | processes list at `+0x79e0` calling `f_70007907c0` | H |
| `0x70007907c0` | copies record with memcpy then calls `f_70007825e8` | I |
| `0x7000790910` | computes a value via `f_7000793d70` and `f_7000791830` | H |
| `0x7000790c34` | looks list up at `+0x350` via `f_70018260f0`, returns `x8-0xa` | I |
| `0x7000790cc0` | resolves player via `f_70006abd30`, compares id `0xd06` | I |
| `0x7000790dc0` | iterates list at `+0x79e0` calling `f_7000790ee0` | I |
| `0x7000790ee0` | copies entry with memcpy then calls `f_7000790910` | I |
| `0x7000791440` | iterates container calling `f_7000790cc0` | H |
| `0x7000791830` | returns 1.0f by default, else `f_7000793808`/`f_7000793d70` | I |
| `0x70007919b8` | combines `f_7000794060` and `f_700079367c` scores | H |
| `0x7000791c50` | sums scores via `f_7000793808` over a team list | H |
| `0x7000791dac` | reads `+0x44` and returns a boolean from `f_7000711b1c` | H |
| `0x700079255c` | reads a "`sKFF`"-tagged chunk through `f_70006b3748` and `f_70006b3c50` and returns a success bool | C |
| `0x700079298c` | stores two pointers at `+0x79e0`/`+0x79e8` then tail `f_7000792a00` | I |
| `0x7000792a00` | rebuilds trade list, memsets and refills via `f_7001838b6c` | H |
| `0x7000792f00` | walks list via `f_700078ff40` and container helpers | H |
| `0x7000793170` | iterates container computing scores via `f_70018260f0` | H |
| `0x7000793450` | loops `0x12c` entries at `+0x8010` clearing them | I |
| `0x7000793538` | tail qsorts `0x12c` entries of `0x68` bytes | C |
| `0x7000793570` | compares ints at `+0x58` of two entries | I |
| `0x70007935ac` | compares ints at `+0x5c` of two entries | I |
| `0x70007935e8` | multiplies float at `+0x450` by a count for kind <= 0xa | I |
| `0x700079362c` | multiplies floats from `+0x468`/`+0x470` when type equals 2 | I |
| `0x700079367c` | sums player values via `f_7000793808` and `f_70006b9e54` | H |
| `0x7000793808` | evaluates a player's trade value via `f_700079b240` | H |
| `0x7000793c44` | returns 1.0f or a value from `f_70006ba464` | I |
| `0x7000793d70` | computes a rating via `f_70006ba464` and `f_70006ba3c4` | H |
| `0x7000794060` | returns 0 or compares a float from `+0x4d0` | H |
| `0x7000794230` | returns 0 or a value from `f_70006abd30`/`f_700079bfa0` | H |
| `0x7000794324` | computes a score with `f_700077a0e4` and `f_700077a08c` | H |
| `0x70007944e0` | reads `+0x44` then scores via `f_70007919b8` and `f_7000791830` | H |
| `0x7000794790` | looks up entry at `x1`-1 and evaluates via `f_7000793808` | I |
| `0x70007948a4` | resolves team via `f_7000711b1c` and tests `f_7000742b70` result | I |
| `0x7000794920` | indexes entry at `x1`-1 and calls `f_7000791c50` | I |
| `0x7000794a70` | checks `f_700077f5a8` then trade evaluation via `f_700076c680` | H |
| `0x7000795260` | memsets trade state then calls `f_7000793450` and `f_7000792a00` | H |
| `0x7000795a08` | tail-call thunk into the trade-score routine `f_7000795a10` | I |
| `0x7000795a10` | loads "`frontend//franchise//TradeScoreSystem.xml`" and scores trades from `rolePct`,... | C |
| `0x7000797630` | clears a `0x50`-byte-stride array at `+0xf28` | I |
| `0x70007976cc` | reads `0x50`-stride entry at `+0xf28` and tests byte `+0x8` | I |
| `0x7000797768` | bounds-checks index <= `0x1d` and writes pointer out | I |
| `0x70007977c0` | fetches global `0x14` and branches when low byte is not 4 | I |
| `0x7000797c90` | dispatches to `f_70007985a0`, `f_70007988d0` and `f_7000798b94` | I |
| `0x7000797e30` | bounds-checks team then stats lookup `f_700185c110`/`f_70006650e4` | I |
| `0x7000798138` | compares byte `+0x0` against `0x50`-stride table entry | I |
| `0x70007985a0` | walks players calling `f_7000799030` with `f_700077da5c` | H |
| `0x70007988d0` | similar scan that stores type 2 at a target byte | H |
| `0x7000798b94` | calls `f_700079c1dc` and `f_7000773da0` for a player | H |
| `0x7000798eb0` | computes a value via `f_700079ae2c` and `f_700079b0f4` | H |
| `0x7000799030` | indexes entry at `x1`-1, calls `f_70007808a0` | H |
| `0x7000799230` | loops `0x30`-stride entries storing at `+0x2a` | I |
| `0x70007994b0` | vtable slot 231: primes `0x30`-byte records from `x10` up to `x8+0x960` with id `x9` and zeroed trailing... | I |
| `0x7000799520` | big trade-state init storing `x1` at `+0x0` | H |
| `0x700079a0f0` | memsets and fills trade state at `+0x938` via `f_700079dc60` | H |
| `0x700079ab20` | reads id at `+0x0` and rebuilds list via `f_7001838b6c` | H |
| `0x700079ae2c` | looks up entry via `f_7001864f70` and returns byte `+0x34` | I |
| `0x700079ae6c` | looks up entry via `f_7001864f28` then calls `f_7001863c80` | I |
| `0x700079af0c` | resolves team via `f_7000711b1c` then `f_70006ba464`/`f_70006ba3c4` | I |
| `0x700079af90` | validates index <= 0xa then container lookups | H |
| `0x700079b0f4` | looks up entry, writes pointer out, returns 0/1 | I |
| `0x700079b180` | validates index <= 0xa then computes via `f_7000def844` | I |
| `0x700079b240` | looks up entry with out-param, returns 0 on miss | I |
| `0x700079b2a8` | looks up entry then calls `f_7001863c60`/`f_7001863ca0` | I |
| `0x700079b4f4` | looks up entry and calls `f_7001863cbc` | I |
| `0x700079b5d0` | looks up entry then walks related via `f_7001863c60`/`f_7001863ca0` | I |
| `0x700079b8a0` | reads id at `+0x0`, looks up entry, calls `f_700079ba10` | I |
| `0x700079ba10` | loops list at `+0x6c0` calling `f_700079b5d0` | I |
| `0x700079bc64` | looks up entry, writes pointer out, returns flag | I |
| `0x700079bce4` | looks up entry then `f_7001863cbc`, bails if missing | I |
| `0x700079bf60` | tests bit (`x1`+2) of int at `+0x0`, bounds `0x1d` | I |
| `0x700079bfa0` | dereferences `[x0]` and calls `f_700185c420`/`f_7001864f28` | I |
| `0x700079c044` | looks up entry, compares a field, returns 0/1 | I |
| `0x700079c178` | validates index <= `0x13` then looks up entry | I |
| `0x700079c1cc` | returns `x1` when `x0` is zero else `x0`+2 | I |
| `0x700079c1dc` | passes a scratch value and calls `f_7000def844`/`f_7001864f28` | I |
| `0x700079c278` | looks up entry then calls `f_700079c310` | I |
| `0x700079c310` | looks up entry and reads int at `+0x0` | I |
| `0x700079c3ec` | checks type via `f_700076c360`(6) then calls `f_700079b8a0` | I |
| `0x700079c550` | calls `f_70007807a4` and `f_700077dea0` over team records | H |
| `0x700079c7a0` | reads type at `+0x0` then calls `f_700079e600` and `f_700079b2a8` | I |
| `0x700079ccd0` | reads type at `+0x0` and calls `f_700079cf60` with 0xb | I |
| `0x700079ce50` | reads type at `+0x0` and dispatches to `f_700079c310` | I |
| `0x700079cf60` | 871-line reader for a "`PsKFF`"-tagged block: header check then record loop through `f_700079e3b0` | C |
| `0x700079dba0` | sorts records via qsort and compares floats | I |
| `0x700079dc60` | builds an object via `f_7001838b6c` and `f_7001843d80` | H |
| `0x700079de70` | null-guards both pointers then calls `f_70006ba464` | I |
| `0x700079dfd0` | dereferences `+0x0` and tests bit 0 of `LD16[node+0x20]` | I |
| `0x700079e1d0` | reads pointer at `+0xf30` then calls `f_70007777a8` | I |
| `0x700079e3b0` | null-guards two pointers then calls `f_700077a2e0` | I |
| `0x700079e564` | compares the floats at `+0x8` of both arguments | I |
| `0x700079e600` | reads type at `+0x0` and builds result at `sp+0x18` | I |
| `0x700079e6e0` | reads type at `+0x0` then calls `f_70007aa010` | I |
| `0x700079e7f8` | calls `f_7000799520` and `f_700079c3ec` with selectors 0 and 1 | I |
| `0x700079ea78` | forwards `x0` to `f_7000799520` then calls `f_700079c3ec` | I |
| `0x700079eab4` | calls `f_7000799520` and `f_700079b8a0` with selectors 0 and 1 | I |
| `0x700079ed40` | memsets then builds object via `f_7001838b6c` and `f_7001844170` | I |
| `0x700079f440` | guarded cleanup: calls `f_7001864fe4` then `f_7001864fe0` | I |
| `0x700079f470` | builds a trade record then calls `f_700079f7b0` and `f_700079f8e4` | I |
| `0x700079f7b0` | clears stack slot then calls `f_7001812190` and `f_7001813730` | I |
| `0x700079f8e4` | memsets then memcpys a string, filling `0xff` bytes | I |
| `0x700079f9e8` | memsets and memcpys a string without `f_7001865158` | I |
| `0x700079fad0` | clears stack slot then returns constant `0x25` | I |
| `0x700079fb38` | clears stack slot then returns constant 0xc | I |
| `0x700079fba0` | clears stack slot then returns 0 | I |
| `0x700079fc10` | compares `x0` with `0x24` then builds record via `f_7001812650` | I |
| `0x70007a0244` | tests `f_70006b9da4` then calls `f_700183aa1c` and `f_70006b3748` | I |
| `0x70007a03e8` | two flag tests via `f_70006b9da4` and `f_70006b3748` | I |
| `0x70007a0458` | reads property `0x13` twice and returns whether it equals 8 | I |
| `0x70007a04c0` | sign-extends bit 8 of `LD32[node+0x70]`, keeping low 9 bits | I |
| `0x70007a064c` | checks `f_70006abc80` then tail-calls `f_70006ba520` with 2 | I |
| `0x70007a0718` | guarded call to `f_70007a064c` after `f_700183b3c0` | I |
| `0x70007a0760` | reads property `0x13` then calls `f_700184e4bc` and `f_70007a0244` | I |
| `0x70007a08c0` | reads property `0x13`, calls `f_700184d440` then `f_70007a0d4c` | I |
| `0x70007a0b30` | walks children calling `f_700184b140` and `f_700184ae7c` | H |
| `0x70007a0d4c` | null-checks then calls `f_70006b3c90` and `f_70006b3e84` | I |
| `0x70007a0f60` | calls `f_700184e4bc` and `f_70007a0d4c` then `f_700075487c` | I |
| `0x70007a1170` | passes selector 0xb to `f_700184e4bc` then `f_70007a064c` | I |
| `0x70007a1300` | passes selector `0x10` to `f_700184e4bc` then `f_70007a064c` | I |
| `0x70007a14d0` | checks `f_700183b3c0` then calls `f_7001849380` with 0xb | I |
| `0x70007a1864` | guarded memset through `f_70018656a0` | I |
| `0x70007a1894` | reads property `0x13`, branches on 3, calls `f_70007a0244` | I |
| `0x70007a193c` | copies pointer to `+0x8` and tail-calls `f_700055b040` | I |
| `0x70007a1964` | initialises object fields with `0x7e3` and `0x180c` | I |
| `0x70007a1990` | copies `0x20` bytes from `x1` and zeroes `+0x2e` | I |
| `0x70007a19f0` | compares `LD64[LD64[x10+0xf80]`] against 0 | I |
| `0x70007a1a40` | loads pointer at `+0x270`, stores it at `x0`, returns non-null | I |
| `0x70007a1a5c` | calls nlohmann JSON `f_70007a1a70` then tail-calls `f_70007a2420` | C |
| `0x70007a1a70` | nlohmann JSON loader for "`FRONTEND/Uniforms/MlbUnis.json`" (library code) | C |
| `0x70007a2420` | nlohmann JSON loader for "`FRONTEND/Uniforms/MlbUniRules.json`" (library code) | C |
| `0x70007a2dec` | bounds-checks index against `LD32[base+0x808]`, returns LD16 entry | I |
| `0x70007a2e24` | reads JSON-backed field at `+0xe70`, returns it when positive | C |
| `0x70007a2f1c` | returns `LD16[field+0x1c]` from the JSON object | C |
| `0x70007a3030` | compares index at `+0xd04` and returns flag bits from `+0x22` | I |
| `0x70007a306c` | returns the dword at `+0x18` | I |
| `0x70007a3074` | returns the pointer at `+0x0` | I |
| `0x70007a307c` | returns the pointer at `+0x10` | I |
| `0x70007a3084` | returns bits 1-2 of the halfword at `+0x24` | I |
| `0x70007a3090` | returns bits 6-8 of the halfword at `+0x24` | I |
| `0x70007a309c` | returns bits 3-5 of the halfword at `+0x24` | I |
| `0x70007a30a8` | returns bit 9 of the halfword at `+0x24` | I |
| `0x70007a30b4` | returns bits 0-1 of the halfword at `+0x22` | I |
| `0x70007a30c0` | returns bits 3-5 of the halfword at `+0x22` | I |
| `0x70007a30cc` | returns bit 6 of the halfword at `+0x22` | I |
| `0x70007a30d8` | returns bit 2 of the halfword at `+0x22` | I |
| `0x70007a30e4` | returns bit 8 of the halfword at `+0x22` | I |
| `0x70007a30f0` | sets or clears bit `0x80` of `LD16[x0+0x22]` | I |
| `0x70007a3110` | sets or clears bit 0x2 of `LD16[x0+0x24]` | I |
| `0x70007a3130` | writes bits 6-9 of `LD16[x0+0x24]` from `x1` | I |
| `0x70007a3148` | writes bit 3 of `LD16[x0+0x24]` from `x1` | I |
| `0x70007a3160` | writes bits 3-6 of `LD16[x0+0x22]` from `x1` | I |
| `0x70007a3178` | writes low 3 bits of `+0x22` and qword at `+0x10` | I |
| `0x70007a3188` | stores `x1` into the pointer field at `+0x10` | I |
| `0x70007a3190` | looks up count at `+0x808` for id `x0` and subtracts | I |
| `0x70007a3260` | looks up entry for id `x0` and returns `LD16[entry+0x4]` | I |
| `0x70007a3330` | builds the uniform JSON structure via `f_70007a1a70` | C |
| `0x70007a3658` | calls nlohmann JSON `f_70007a1a70` then returns 0 | C |
| `0x70007a3768` | writes `x0` to *`x1` unless sign bit or bounds fail | I |
| `0x70007a37b0` | bounds-checks 16-bit index against `0xfd`, writes `+0xe78` | I |
| `0x70007a37e4` | zero-fills fields `+0x4` to `+0x50` and stores `x8` at `+0x0` | I |
| `0x70007a381c` | fetches a JSON field then tail-calls `f_70007a3890` | C |
| `0x70007a3890` | searches entries at `+0xe70` comparing `LD32[entry]` with `x1` | I |
| `0x70007a3a4c` | selects table `+0xd68` or `+0xdc0` and tail-calls `f_70007a3890` | I |
| `0x70007a3a90` | writes deref of `+0xf80` to *`x3` and returns non-zero flag | I |
| `0x70007a3b10` | clamps table value from `+0xd68`+8 to at most `0x20` | I |
| `0x70007a3c30` | clamps the selected table value, returning `x10` below `0x20` | I |
| `0x70007a3cd0` | copies and compares helmet decal name strings | C |
| `0x70007a3dac` | parses one uniform entry's `uniform_path`, `assetname`, `dpy_name`, `decalInfo` and `gameid` fiel... | C |
| `0x70007a44f0` | parses a uniform rule object (`teamid`, `uni_id`, `pants_id`, `cap_id`, `percentage`) and aborts... | C |
| `0x70007a4940` | reads a JSON value via `f_7000013788` then frees it | C |
| `0x70007a4ab0` | copies name vector with strcpy and reallocates via `f_700055b040` | C |
| `0x70007a4bcc` | `std::vector` length_error path: throws through `f_700000e650` labelled "`vector`", then tails f_7000... | C |
| `0x70007a4be0` | vtable slot 232: clears sub-objects at `+0x8`, `+0x10`, `+0x18` | I |
| `0x70007a4c40` | validates index `x2` then calls `f_70007a3030` and `f_7001865b54` | I |
| `0x70007a4f3c` | gets and sets colour components via the `f_7001865eec` family | I |
| `0x70007a4fdc` | forwards four args then tail-calls `f_70007a5430` with 0 | I |
| `0x70007a50c0` | selects pointer from `+0x78` or `+0x70` and walks colour entries | I |
| `0x70007a5430` | calls `f_70007a3768` and builds a colour list | I |
| `0x70007a5600` | large colour-table updater calling `f_70007a3030` and `f_70007a19f0` | I |
| `0x70007a5c74` | selects `+0x78` or `+0x70` by index `x0` and stores `x1` there | I |
| `0x70007a5d54` | reads flags at `+0x22` then calls `f_7001812590` and `f_70018263f8` | I |
| `0x70007a5fc0` | converts bool `x0` to float via `f_70018c1360` then `f_70007a61c0` | I |
| `0x70007a61c0` | selects `+0x78` or `+0x70` and calls `f_7001865ed4` | I |
| `0x70007a6294` | stores property values for ids 1 and 2 at `+0x834` | I |
| `0x70007a62d0` | tail-calls `f_7001812c90` with selector 5 | I |
| `0x70007a6360` | validates index via `f_70007a37b0` then calls `f_70007a4c40` | I |
| `0x70007a64b0` | large uniform colour setup calling `f_700073d4d0` and `f_70006b3b60` | I |
| `0x70007a72b0` | reads count at `+0x760+0x38` and calls `f_70006b3b60` | I |
| `0x70007a7374` | tail-calls `f_7001844170`, creating the object first if null | I |
| `0x70007a7394` | calls `f_700076c360` and tail-calls `f_70007215f8` | I |
| `0x70007a77a0` | places a player on a team and reports "`ERROR`: Unable to remove player from team when attempting... | C |
| `0x70007a7af0` | drives `f_70007a64b0` after an `f_700183b3c0` check | I |
| `0x70007a7fa0` | checks `f_700183b3c0` then calls `f_700076c360` and `f_7001868f48` | I |
| `0x70007a80f4` | withdraws a player from a team, logging "`ERROR`: Unable to remove player from team when attempti... | C |
| `0x70007a81e0` | reads `+0x760+0x38` count and calls `f_700181a850` | I |
| `0x70007a8264` | zeroes stack index then builds a name via `f_70018263f8` | I |
| `0x70007a8510` | updates flags at `+0xbd8` and calls `f_7000725020` | I |
| `0x70007a8a50` | returns early when `LD16[+0x760+0x38]` is zero | I |
| `0x70007a8b14` | memsets `0x1e0` bytes then qsorts the filled table | I |
| `0x70007a8fa0` | computes a sinf-based angle then calls `f_70018c1360` | C |
| `0x70007a9164` | reads property `0x45` then fills a record at `+0x680` | I |
| `0x70007a923c` | picks between the values of properties `0x45` and `0x46` | I |
| `0x70007a9284` | picks between the values of properties 0x5 and `0x45` | I |
| `0x70007a92cc` | clamps `x1` to 0xe then converts via `f_70018c1360` | I |
| `0x70007a93a0` | clamps two values to 0xe and `0x64` | I |
| `0x70007a9464` | checks property `0x45` then zeroes the `+0x8` field | I |
| `0x70007a94fc` | calls `f_70007a9574`(0,1) then sets properties 5, `0x46`, `0x49` | I |
| `0x70007a9574` | large training setup calling `f_700076c1e0` and `f_7001824b74` | I |
| `0x70007a9d74` | returns the float at `+0x8` of the object found by `f_7001822a34`, 0.0 when the lookup fails | I |
| `0x70007a9dcc` | three-argument setter: `x2` to `+0x0`, `x4` to `+0x8` and `x3` to `+0x10` | I |
| `0x70007a9ddc` | zeroes `0x4123` bytes then stores -1 at `+0x4124` | I |
| `0x70007a9e00` | clears count at `+0x4124` and walks a `0x60`-stride list | I |
| `0x70007a9e70` | indexes table at `+0x3980` by `x1` and calls `f_70007a9dcc` | I |
| `0x70007aa010` | bounds-checks `x1` against `0x72` before dispatch | I |
| `0x70007aa170` | clears `+0x4124` and walks a `0x60`-stride list | I |
| `0x70007aa1d0` | switches on the state at `+0x4124` between 1 and 2 | I |
| `0x70007aa368` | sets the state at `+0x4124` to 1 | I |
| `0x70007aa380` | writes state at `+0x4124` of the object at `+0xc80` | I |
| `0x70007aa4e4` | returns whether the state at `+0x4124` equals 1 | I |
| `0x70007aa500` | reads the counter at `+0x4128` and returns whether it is set | I |
| `0x70007aa520` | vtable slot 233: zeroes the `0x2760`-byte record region at `+0xa8` in a loop, then tails `f_70000001d0` | I |
| `0x70007aa5a0` | reads trade id at `+0x44` and tail-calls `f_7001863cf8` | I |
| `0x70007aa640` | switches on type `0x49`, returning 2 for one case | I |
| `0x70007aa71c` | resolves an id via `f_700185c420` and writes byte at `+0x4` | I |
| `0x70007aa790` | copies `LD64[x0+0x10]` to *`x1` and reports non-null | I |
| `0x70007aa7b4` | checks type `0x46` and non-null `+0x10` then calls `f_7000671fb0` | I |
| `0x70007aa820` | five-arg variant writing byte at `+0x4` of the resolved object | I |
| `0x70007aa8a4` | copies `LD64[x0+0x10]` to *`x1` and returns a flag | I |
| `0x70007aa8c8` | copies `LD64[x0+0x8]` to *`x1` and returns a flag | I |
| `0x70007aa8ec` | dispatches on type `0x40`, returning 0xb for one case | I |
| `0x70007aaa6c` | checks type `0x40` then calls `f_7000741fc0` and `f_700073d800` | I |
| `0x70007aab80` | checks type `0x40` then calls `f_7000725020` and `f_7000723a9c` | I |
| `0x70007aac5c` | resolves an id via `f_700185c420` and writes byte at `+0x4` | I |
| `0x70007aacd0` | checks type `0x4f` then calls `f_700079b5d0` and `f_700184f534` | I |
| `0x70007aad40` | resolves an id via `f_700185c420` and writes byte at `+0x4` | I |
| `0x70007aadb4` | checks type `0x50` then calls `f_700184f534` and `f_700184f5d8` | I |
| `0x70007aae20` | five-arg variant writing byte at `+0x4` of the resolved object | I |
| `0x70007aaebc` | checks type `0x42` then calls `f_7001825f60` and `f_7000741fc0` | I |
| `0x70007aaf8c` | dispatches on type `0x42`, returning 9 for one case | I |
| `0x70007ab100` | checks type `0x42` and reads the table at `+0xda8` | I |
| `0x70007ab208` | reads id at `+0x44` from the `+0xda8` table, tail-calls `f_7001863cf8` | I |
| `0x70007ab2a8` | checks type `0x4a` then calls `f_700078f658` on `+0x8` | I |
| `0x70007ab2d4` | checks type `0x4a` then calls `f_7000780e30` with 0 | I |
| `0x70007ab300` | checks type `0x4a`, reads `+0x4c` and calls `f_700079ea78` | I |
| `0x70007ab340` | checks type `0x4a` then calls `f_7000725020` and `f_7000725630` | I |
| `0x70007ab3fc` | reads id at `+0x44` and calls `f_7001863cf8` via `+0xda8` | I |
| `0x70007ab4b4` | checks type `0x4c` then calls `f_7000725020` and `f_7000725630` | I |
| `0x70007ab5f0` | checks type `0x4c` then calls `f_700076c680` and `f_7001863f8c` | I |
| `0x70007ab790` | zero-fills an object and stores `x8+0x458` at `+0x0` | I |
| `0x70007ab7bc` | installs the vtable then frees the buffer at `+0x8` | I |
| `0x70007ab808` | destroys the base object then calls `f_7001541118` | I |
| `0x70007ab834` | bounds-checks index `x1` against 8 then calls `f_70016bed70` | I |
| `0x70007ab8a4` | bounds-checks index against 8 and writes a table entry to *`x2` | I |
| `0x70007ab8d8` | bounds-checks index `x1` against 8 then calls `f_70016bed70` | I |
| `0x70007ab948` | allocates a new[] buffer, memsets it and copies entries | I |
| `0x70007abba8` | frees the buffer at `+0x8` and zeroes the fields | I |
| `0x70007abbe4` | calls `f_70016bd310` on `+0x10` then tail-calls it again | I |
| `0x70007abca4` | table lookup `LD32[base+x0*4]` in one of two tables | I |
| `0x70007abcd4` | returns `LD32[+0x5c0 + x0*4]` for `x0` at most 4 | I |
| `0x70007abcf4` | returns 1 when `x0` is 1 or 2, else 0 | I |
| `0x70007abd0c` | builds logo names around "`LogoAll`" with snprintf and fills eight logo slots through indirect calls | C |
| `0x70007ac1f0` | validates index `x1` then calls `f_70007ce630` and `f_70017cc990` | I |
| `0x70007ac374` | parses a "`CUSTOMTD_%d_%d`" key with sscanf into two ids and forwards them to `f_70007ac3d0` | C |
| `0x70007ac3d0` | same index validation, then calls `f_70006610fc` | I |
| `0x70007ac518` | destroys sub-objects then tail-calls `f_70016c0640` | I |
| `0x70007ac554` | formats a "`CUSTOMTD_%d_%d`" key with snprintf and resolves it through `f_70016a9f80` | C |
| `0x70007ac64c` | builds the "`CUSTOMTD_%d_%d`" key and inserts it into the list at `+0x1a0` via `f_70016c0640` | C |
| `0x70007ac6e8` | writes the "`CUSTOMTD_%d_%d`" key for index `x1`-1 (1..4) into `x2` and returns whether it worked | C |
| `0x70007ac7b8` | formats the "`CUSTOMTD_%d_%d`" key and picks its dword from the `+0x1d0` table for index `x1`-1 | C |
| `0x70007ac82c` | formats the "`CUSTOMTD_%d_%d`" key and strcpy's the paired name from the `+0x5c0`/`+0x5d4` tables | C |
| `0x70007ac8b4` | validates index `x1` through `f_70007ac1f0`, then builds and registers the "`CUSTOMTD_%d_%d`" key via... | C |
| `0x70007ac984` | formats the "`CUSTOMTD_%d_%d`" key and inserts it into the `+0x1a0` list; returns early on index -1 | C |
| `0x70007aca2c` | reallocates the buffer at `+0x8`, memsets and copies entries | I |
| `0x70007acc1c` | zero-initialises a `0x21`-byte record and stores `x8` at `+0x10` | I |
| `0x70007acc34` | empty function, 5 lines: prologue and return only (one caller in the uniform code) | I |
| `0x70007acc38` | allocates with operator new and installs it at `+0x1b0` | I |
| `0x70007acc80` | frees the object at `+0x1b0` and clears the slot | I |
| `0x70007accbc` | returns the pointer at `+0x1b0` through *`x0` | I |
| `0x70007accec` | returns `LD64[object at +0x1b0]` through *`x1` | I |
| `0x70007acd20` | returns `LD64[obj+0x8]` through *`x1` from slot `+0x1b0` | I |
| `0x70007acd60` | creates colour entries at `+0x1b0` via `f_70007ac1f0` | I |
| `0x70007acec0` | returns early unless both pointers exist, then calls `f_70007ac1f0` | I |
| `0x70007acf14` | tail-calls `f_70007aca2c` when the pointer is non-null | I |
| `0x70007acf24` | calls `f_70016aa518` on the `+0x8` and `+0x10` sub-objects | I |
| `0x70007acf5c` | forwards to `f_70007ae464` and `f_70007ac82c` | I |
| `0x70007ad064` | resolves index via `f_700185c420` then calls `f_70017cca4c` | I |
| `0x70007ad100` | validates index via `f_700185c420` then calls `f_70007ce630` | I |
| `0x70007ad160` | resolves an entry then calls `f_70007ab8a4` and `f_70017cc990` | I |
| `0x70007ad2c8` | calls `f_70007ad160` then `f_70017cca4c` | I |
| `0x70007ad3b4` | validates index then calls `f_70017cca4c` and `f_7000661c9c` | I |
| `0x70007ad450` | allocates a `0x60`-byte object then rebuilds the colour list | I |
| `0x70007ad510` | returns early unless the flag at `+0x20` is set | I |
| `0x70007ad64c` | validates index then calls `f_70007abbe4` and `f_70007ad160` | I |
| `0x70007ad704` | validates index then updates the colour via `f_70017cca4c` | I |
| `0x70007ad80c` | fetches the object at `+0x1b0` then calls `f_70007ac1f0` | I |
| `0x70007ad8b0` | stores the dword `x1` at `+0x10` and the pointer `x2` at `+0x18` | I |
| `0x70007ad8bc` | validates the index at `+0x10` and checks the `+0x18` pointer | I |
| `0x70007ad8fc` | re-indexes when `x1` is set, storing the new index at `+0x10` | I |
| `0x70007ad984` | walks the colour list, warning on an invalid MLB colour index | C |
| `0x70007ad9f0` | sets an MLB colour by index and prints "`WARNING: Invalid MLB Color index. Color not set.`" for a... | C |
| `0x70007adb44` | empty stub, 5 lines: prologue and return only; both callers are team-colour paths | I |
| `0x70007adb48` | destroys via `f_70007adb44` then calls `f_7001541118` | I |
| `0x70007adb74` | composes an MLB colour from league (1..`0x1d`) and index, warning when either is out of range | C |
| `0x70007adc34` | writes one of three team-colour bytes at `+0x2d8` and warns with "... | C |
| `0x70007adc78` | packs the three team-colour bytes at `+0x2d8`..`+0x2da` into one 0xRRGGBB value; warns on a bad index | C |
| `0x70007adce4` | sets a uniform colour through the attribute table, printing "... | C |
| `0x70007ade84` | indexes byte table at `+0x5f9` and maps special colour indices | I |
| `0x70007adf64` | selects uniform slot at `+0x8` or `+0x170` by attribute index | I |
| `0x70007ae414` | calls `f_70007ae464` with flag 1 and returns 0 | I |
| `0x70007ae464` | validates index then updates the UI colour widgets | I |
| `0x70007ae550` | calls `f_70007ae464` then `f_70016bd060` and `f_70016bd600` | I |
| `0x70007ae5bc` | indexes byte table at `+0x7a0` using `f_700076bd10` result minus 1 | I |
| `0x70007ae650` | sets two fields at `+0x760` then tail-calls `f_7000712ae0` | I |
| `0x70007ae688` | returns the pointer at `+0x1d8` through *`x0` | I |
| `0x70007ae6b8` | allocates with operator new and installs it at `+0x1d8` | I |
| `0x70007ae708` | frees the object at `+0x1d8` after `f_70007a9e70` | I |
| `0x70007ae740` | vtable slot 3: resolves an object with `f_700075aaac`, releases it through `f_700075e320` and returns 1 | I |
| `0x70007ae774` | vtable slot 4: applies operation id `0x2a` to the object at `+0xc80` (tail `f_70007aa010`) | I |
| `0x70007ae788` | empty function, 5 lines: prologue and return only (vtable `0x700218e498` slot 5) | I |
| `0x70007ae78c` | vtable slot 6: same lookup and release pair as slot 3, without returning a status | I |
| `0x70007ae7bc` | vtable slot 2 builder (427 lines): opens widget state with `f_70007aa170`, then binds keys `0x29` thr... | I |
| `0x70007aee54` | empty function, 5 lines: prologue and return only (vtable `0x700218e498` slot 0) | I |
| `0x70007aee58` | vtable slot 1 deleting destructor: tail-call to free | I |
| `0x70007aee60` | checks type `0x29` then calls `f_7000744d00` and `f_70007aff94` | I |
| `0x70007af170` | sets property `0x1b` from the `f_700076c650` result | I |
| `0x70007af1b0` | checks type `0x29` then calls `f_700185e864` and `f_700185e90c` | I |
| `0x70007af430` | reads stats at `+0x760` and calls `f_700183e8e0` and `f_700183de98` | I |
| `0x70007af6ec` | checks object `0x42` exists, then calls `f_70007b02a0` twice | I |
| `0x70007af724` | forwards to `f_7000781054` and returns 0 | I |
| `0x70007af740` | builds the "`game_options`"/"`ModeOptions`" option list for `game_mode` `0x29` (295 lines) | C |
| `0x70007afba8` | forwards to `f_700065dfc0` and returns 0 | I |
| `0x70007afbc0` | forwards to `f_7000662830` and returns 0 | I |
| `0x70007afbd8` | forwards to `f_70006e0448` and returns 0 | I |
| `0x70007afbf0` | forwards to the `FEMALE_ROSTERS` option query `f_7000759650` | C |
| `0x70007afc08` | tail-call thunk to `f_70017c24f4` with the caller's `x0` | I |
| `0x70007afc14` | range-checks index against 4 then calls `f_70007afc94` | I |
| `0x70007afc48` | tail-calls `f_70017c24f4` with `x0` = 0 to clear the current selection | I |
| `0x70007afc50` | same index guard, larger body indexing `0x1e0`-stride array | I |
| `0x70007afc94` | dispatch switch on a value 0..4 that routes to one of five handlers (one indirect call) | I |
| `0x70007aff94` | stores lookup result at `+0x1e0` entry and 1 at `+0x10` | I |
| `0x70007afff0` | index guard, `f_70007afc94` then `0x1e0`-stride access | I |
| `0x70007b0024` | tests bit 0 from `f_700185a744` then three more calls | I |
| `0x70007b0080` | guarded by `f_700185a744`, runs four-call lookup sequence | I |
| `0x70007b01c0` | zeroes out-param at `x29+0x18` then six-call helper sequence | I |
| `0x70007b02a0` | reads field `+0x6c0`, queries `f_700181acf0` size `0x20`, then `f_70018491d0` | I |
| `0x70007b0330` | calls `f_700065a980` only when `f_70018260f0` returns false | I |
| `0x70007b0350` | forwards to `f_7000741f40` and returns 0 | I |
| `0x70007b0368` | when `f_700075aaac` true, calls end_date_selected handler `f_700075e64c` | C |
| `0x70007b03a0` | large routine: saves many registers, calls six helpers | H |
| `0x70007b08c0` | guarded by `f_700075aaac`, calls `f_700075e2fc` then `f_700077c534` | I |
| `0x70007b0a3c` | forwards to `f_7000766450` and returns 0 | I |
| `0x70007b0a54` | forwards to `f_700077c790` and returns 0 | I |
| `0x70007b0a6c` | calls `f_7001824c18` with arguments `0x14` and 0x4 | I |
| `0x70007b0a8c` | forwards to `f_70006eb224` and returns 0 | I |
| `0x70007b0aa4` | forwards to `f_70006eed90` and returns 0 | I |
| `0x70007b0ac0` | calls `f_7001824c18`(`0x14`,2), `f_70007698d8`, then long reset chain | I |
| `0x70007b0d04` | calls `f_7001864be0` only when `f_7001864c78` succeeds | I |
| `0x70007b0d40` | passes 1 to `f_7000758714` then runs five-call setup | I |
| `0x70007b0ed0` | reads list at `+0x6c0` and loops calling `f_700070a2d0` | I |
| `0x70007b0f40` | calls `f_7000708cf4` for indices 0, 1, 2 then more | I |
| `0x70007b1050` | reads count at `+0x760+0x38`, returns early below 1 | I |
| `0x70007b10d0` | calls `f_700071ebb0` then `f_70007565a0` with two zeros | I |
| `0x70007b10f4` | null-checks `+0x350` object and `LD16[+0x30]`, then `f_7001835740` | I |
| `0x70007b12c0` | clears byte `+0xc4` and halfword `+0xc2` on object from `f_70006ef4a0` | I |
| `0x70007b1300` | loops over list at `+0xda8` calling four helpers per item | I |
| `0x70007b139c` | forwards to `f_7000768400` and returns 0 | I |
| `0x70007b13b4` | calls `f_7000780cf8` with 0 and returns 0 | I |
| `0x70007b13d0` | calls `f_70007d0360` for ascending index pairs | I |
| `0x70007b154c` | resets via `f_700068ac70` then conditionally calls `f_70007ad450` | I |
| `0x70007b1580` | conditionally calls `f_70007ad510` when `f_70007accbc` succeeds | I |
| `0x70007b15b0` | six-call franchise init ending in tail `f_7000744d00` (`InitPlayers`) | C |
| `0x70007b15dc` | franchise reset sequence ending in tail `f_70007b02a0` | C |
| `0x70007b1620` | memsets `0xd070` bytes then initialises five sub-objects | I |
| `0x70007b1870` | memsets a large block then six-call initialisation | I |
| `0x70007b1ba8` | retires a player: prints "`Retiring %s %s db index = %d`" then locates his roster entry with f_70... | C |
| `0x70007b1db0` | records a retirement: zeroes the `0x640`-byte player record and prints "`Retired player: %s %s`" | C |
| `0x70007b2330` | fills records then sorts them with qsort | I |
| `0x70007b2510` | walks list comparing field `+0x50` with strcmp | I |
| `0x70007b2660` | clears `+0x640`, reads count `+0x38`, sorts with qsort | I |
| `0x70007b2724` | stores byte `x1` to `x2` when <=`0xc7`, returns 1 | I |
| `0x70007b2760` | type `0x4d` handler dispatching through four callees | I |
| `0x70007b2810` | copies field `+0x8` to out pointer `x1`, returns 1 if set | I |
| `0x70007b2834` | type `0x48` handler across six callees | I |
| `0x70007b2948` | type `0x6b` handler calling five helpers including `f_700079fc10` | I |
| `0x70007b2a0c` | conditionally calls `f_700075c35c` when `f_700075aaac` succeeds | I |
| `0x70007b2a40` | type 2 handler reads byte `+0x5` and calls `f_70006f91a8` | I |
| `0x70007b2a90` | type `0x51` handler passes field `+0x8` to `f_700071ea90` | I |
| `0x70007b2ac4` | type `0x53` handler passes field `+0x8` to `f_70007589d0` | I |
| `0x70007b2af0` | type `0x52` handler calls `f_70007567f0` with field `+0x8` and 1 | I |
| `0x70007b2b24` | type `0x54` handler calls `f_700071ea90` and `f_70007565a0` | I |
| `0x70007b2b64` | type `0x55` handler making five helper calls | I |
| `0x70007b2c20` | type `0x55` handler reading `+0x8` then `f_700070f478` | I |
| `0x70007b2c80` | type `0x55` handler with four-call `f_7000725630` chain | I |
| `0x70007b2d48` | copies field `+0x8` to out pointer `x1`, returns 1 if set | I |
| `0x70007b2d70` | formats two name strings then runs five-call sequence | I |
| `0x70007b2e98` | conditionally formats `%s` `%s` via `f_70006fbad8` | I |
| `0x70007b2ecc` | conditionally formats `%s` `%s` via `f_70006fba10` | I |
| `0x70007b2f00` | type `0x5f` handler calling six helpers including `f_70006f5520` | I |
| `0x70007b2fb0` | guards count `+0x760+0x38` then runs four-call update | I |
| `0x70007b30c0` | type `0x5b` handler, 266-op body across six callees | I |
| `0x70007b35a0` | type `0x5b` handler calling `f_70006f4fd4` | I |
| `0x70007b3634` | conditionally formats `%s` `%s` via `f_70006fbba0` | I |
| `0x70007b3668` | forwards to error reporter `f_7000707ad0` (player not found) | C |
| `0x70007b3680` | `DetermineArbitrationDates`: walks the players computing arbitration dates, logging the first date... | C |
| `0x70007b37d0` | zeroes flag at `x29+0x1c` then six-call lookup | I |
| `0x70007b3908` | type `0x65` handler passes field `+0x8` to `f_7000708018` | I |
| `0x70007b3934` | type `0x61` handler with five helper calls | I |
| `0x70007b3a10` | type `0x62` handler with five calls including `f_700079fc10` | I |
| `0x70007b3ab0` | conditionally calls `f_70006fc59c` when `f_70006ef4a0` succeeds | I |
| `0x70007b3ae4` | calls `f_7000717f8c` with arguments 2 and 0 | I |
| `0x70007b3b04` | forwards to `f_7000717d50` and returns 0 | I |
| `0x70007b3b20` | adds a Rule 5 draft pick to his new organization, logging "... | C |
| `0x70007b3e5c` | conditionally calls `f_70006fc728` when `f_70006ef4a0` succeeds | I |
| `0x70007b3e90` | type `0x38` handler with five calls including `f_700079fc10` | I |
| `0x70007b3f38` | conditionally formats `%s` `%s` via `f_70006fbc68` | I |
| `0x70007b3f6c` | forwards to `f_700071fad0` with its string table | C |
| `0x70007b3f84` | calls `f_7000757230` with 0 and returns 0 | I |
| `0x70007b3fa0` | type `0x69` handler with six calls including `f_700079fc10` | I |
| `0x70007b408c` | type `0x6c` handler calling `f_7000741fc0` last | I |
| `0x70007b4150` | type `0x6c` handler with four calls ending `f_7000725630` | I |
| `0x70007b4200` | type `0x6a` handler with five calls including `f_700079fc10` | I |
| `0x70007b42a0` | stores object at `+0xca0` then two virtual calls, tail `f_70007aa170` | I |
| `0x70007b4314` | clears the slot at `+0x1f8`, dispatches the virtual at vtable`+0x20`, then tails `f_70007aa170` on `x0+0x70` | I |
| `0x70007b4344` | stores object at `+0xca0` then tail-dispatches vtable `+0x28` | I |
| `0x70007b4384` | stores object at `+0xca0` then tail-dispatches vtable `+0x30` | I |
| `0x70007b43c4` | copies pointer at `+0x200` to out `x0`, returns 1 if set | I |
| `0x70007b43f4` | loads pointer at `+0x200`, else allocates via operator new | I |
| `0x70007b4444` | loads object at `+0x200` and virtual-calls vtable `+0x8` | I |
| `0x70007b447c` | vtable slot 3 handler: memset plus six calls, 1452 ops | I |
| `0x70007b4504` | vtable slot 4: applies operation `0x2a`, then clears the pointer at `+0xe60` | I |
| `0x70007b453c` | empty function, 5 lines: prologue and return only (vtable `0x700218e4e0` slot 5) | I |
| `0x70007b4540` | vtable slot 6: lookup via `f_700075aaac` then release via `f_700075e320` | I |
| `0x70007b4570` | vtable slot 2 builder (2140 lines): opens state with `f_70007aa170` and binds the widget entries en... | I |
| `0x70007b66cc` | vtable slot 1 deleting destructor: tail-call to free | I |
| `0x70007b66d0` | calls `f_7000769874` then reads `+0x350` object when enabled | I |
| `0x70007b6730` | forwards to `f_70006e0448` and returns 0 | I |
| `0x70007b6748` | calls `f_70006e0448` then `f_70006e0480` | I |
| `0x70007b6764` | runs five setters starting with `f_70006526d0` and 1 | I |
| `0x70007b67ac` | forwards to `f_7000663ebc` and returns 0 | I |
| `0x70007b67c4` | calls four reset helpers, passing 1 to `f_7000780cf8` | I |
| `0x70007b67ec` | forwards to `f_700065a980` and returns 0 | I |
| `0x70007b6810` | loops over list at `+0x970` with counter `0x13` calling `f_700076ca50` | I |
| `0x70007b68c8` | conditionally calls `f_70006f9bec` when `f_70006ef4a0` succeeds | I |
| `0x70007b68fc` | forwards to `f_7000702770` and returns 0 | I |
| `0x70007b6914` | type 0 handler checks `+0x8` against 1 then formats name | I |
| `0x70007b696c` | calls `f_70007021fc` only for objects with type id 0 | I |
| `0x70007b69a0` | sets up slot `0x27` then writes halfword at `+0x30` | I |
| `0x70007b6a1c` | calls `f_70007668a0` then `f_7000766730` | I |
| `0x70007b6a38` | forwards to `f_7000766680` and returns 0 | I |
| `0x70007b6a50` | forwards to `f_70007444f0` and returns 0 | I |
| `0x70007b6a68` | type 9 object with field `+0x8` == 5 goes to `f_700079e7f8` | I |
| `0x70007b6ab0` | huge routine saving twelve vector registers, six calls | H |
| `0x70007b706c` | type 9 handler passes field `+0x8` to `f_70006dfcf0` | I |
| `0x70007b70b8` | compares 16-bit count from `f_70007695b8` against `f_7000717810` | I |
| `0x70007b70f8` | same count guard, then `f_7000762240` and `f_7000668c90` | I |
| `0x70007b7140` | when `f_700184f534` succeeds, memsets through `f_700184f528` | I |
| `0x70007b7174` | forwards to `f_7000759c10` and returns 0 | I |
| `0x70007b718c` | forwards to `f_700076a1e0` and returns 0 | I |
| `0x70007b71a4` | forwards to `f_70006b9840` and returns 0 | I |
| `0x70007b71bc` | forwards to `f_700071f8d0` and returns 0 | I |
| `0x70007b71e0` | walks list via index at `+0x208` then zeroes it | I |
| `0x70007b72a0` | guards count at `+0x760+0x38` then tails `f_7000713ad0` | I |
| `0x70007b73ec` | tail-call thunk to `f_7000713ad0` with no other work | I |
| `0x70007b73f0` | reads `+0x350` object after `f_70007695f8` false, four calls | I |
| `0x70007b7488` | forwards to `f_70007d0870` and returns 0 | I |
| `0x70007b74a0` | reads list at `+0xda8` and runs 88-op update over six callees | I |
| `0x70007b762c` | branches on `f_70007695f8`/`f_70007d02e8`, then calls `f_70007d01e0` | I |
| `0x70007b7750` | when both guard checks false, memsets and fills via `f_7000763300` | I |
| `0x70007b7828` | when `f_700182e3d4` succeeds, calls `f_700182e3d0` | I |
| `0x70007b785c` | conditionally calls `f_70006f1a20` when `f_70006ef4a0` succeeds | I |
| `0x70007b7890` | forwards to `f_700071ebb0` and returns 0 | I |
| `0x70007b78a8` | calls `f_70007565a0` with two zero arguments | I |
| `0x70007b78d0` | zeroes flag then loops filtered by `0xffff` calling `f_70018450e8` | I |
| `0x70007b79f0` | large routine starting `f_70007454f4` over 188-op body | I |
| `0x70007b7d20` | when `f_7000769680` true, compares counts then `f_7000668ef0` | I |
| `0x70007b7d64` | calls `f_7000780e30` with 0 and returns 0 | I |
| `0x70007b7d80` | two guard calls then 64-bit compare and `f_70006b532c` | I |
| `0x70007b7e40` | checks halfword `+0x32` against `0x1e` then calls `f_70007a8b14` | I |
| `0x70007b7e90` | forwards to `f_70007a8510` and returns 0 | I |
| `0x70007b7ea8` | large routine calling `f_70007454f4`, `f_7000745114`, `f_7000755c70` | H |
| `0x70007b8220` | zeroes out-param then six-call update when `f_7000725020` succeeds | I |
| `0x70007b8300` | forwards to `f_7000706740` and returns 0 | I |
| `0x70007b8318` | when lookup `0x14` returns 4, calls `f_70007a0760` | I |
| `0x70007b8344` | calls `f_7000758a70` then `f_70007097d0` | I |
| `0x70007b8360` | calls `f_70007821f0` only when `f_70018199e4` is false | I |
| `0x70007b8380` | calls `f_700077b2f0` then `f_700077c534` | I |
| `0x70007b839c` | zeroes flag, sets `0xffff` filters, then five-call query | I |
| `0x70007b8440` | when lookup `0x14` returns 4, reads `+0x350` and calls `f_7000740a60` | I |
| `0x70007b84a4` | forwards to `f_7000de7bd8` and returns 0 | I |
| `0x70007b84bc` | walks objects of type `0x12`..`0x16` testing byte `+0xc` | I |
| `0x70007b8520` | reads halfword `+0x34` of `+0x350` object then `f_7000684260` | I |
| `0x70007b865c` | forwards to `f_7000736be0` and returns 0 | I |
| `0x70007b8680` | huge handler, 550 ops, over the `+0x350` object | I |
| `0x70007b8f20` | checks `+0x34` then calls `f_70006823f0` on `+0x350` object | I |
| `0x70007b8fc0` | calls four reset helpers in sequence | I |
| `0x70007b8ff0` | guards count at `+0x760+0x38` then calls `f_70018377b0` | I |
| `0x70007b906c` | zeroes flag and runs 98-op filtered query ending `f_70018119b0` | I |
| `0x70007b9204` | when lookup `0x13` is not 3, retries then `f_70007aa010` | I |
| `0x70007b9284` | checks halfword `+0x34` against 5 then calls `f_70007aa010` | I |
| `0x70007b9304` | queries type 0xc with `0xffff` bounds then `f_700071a7d0` | I |
| `0x70007b9330` | checks `+0x34` is at least 6 then calls `f_7000684ed0` | I |
| `0x70007b9380` | zeroes flag then 143-op update over six callees | I |
| `0x70007b9608` | zeroes locals, runs filtered query then `f_700071ebb0` | I |
| `0x70007b9674` | zeroes locals, runs filtered query then `f_70007565a0` | I |
| `0x70007b96e8` | forwards to `f_700066e15c` and returns 0 | I |
| `0x70007b9700` | forwards to `f_70006b9130` and returns 0 | I |
| `0x70007b9718` | calls `f_70007719f8` then `f_70006e28c0` | I |
| `0x70007b9734` | calls `f_70006b95a0` only when both guard checks fail | I |
| `0x70007b9760` | large routine over list at `+0xda0` with six callees | I |
| `0x70007b9b7c` | forwards to `f_7000765360` logging home notable player | C |
| `0x70007b9b94` | calls `f_7000769db0` then `f_700076a530` with 1 | I |
| `0x70007b9bb4` | looks up object 2, offsets `+0x760`, calls `f_700181acf0` | I |
| `0x70007b9c30` | 187-op routine over six callees, null-guarded | I |
| `0x70007b9f2c` | type `0x11` handler writing bytes at `x29+0x1d` and `+0x1e` | I |
| `0x70007ba184` | calls `f_700075890c` for lookup results 1 and 2 | I |
| `0x70007ba1b0` | builds `INV_ANON` string list at `+0x730` using strlen | C |
| `0x70007ba4f0` | parses upper-case numeric strings with snprintf, toupper, atof | C |
| `0x70007ba728` | franchise event handler: gathers the players via `f_700185c420`, runs the roster loops and tails f_... | I |
| `0x70007baa90` | fills `0x2d0` bytes of 24-byte records at `+0x538` with sentinel | I |
| `0x70007baabc` | validates ids <=`0x1d` and <=2, stores pair in `0x18`-stride table | I |
| `0x70007baaf0` | starts with lookup 1 and `f_700185bc80` guard, four calls | I |
| `0x70007bac18` | fetches objects 1 and 2 then calls `f_700070ce84` | I |
| `0x70007bace8` | 91-op routine between objects 1 and 2, five calls | I |
| `0x70007bae84` | 313-op routine starting from lookup 1 with six callees | I |
| `0x70007bb36c` | forwards to `f_700065a980` and returns 0 | I |
| `0x70007bb384` | type `0x12` object with byte `+0x5` set goes to `f_70007b0080` | I |
| `0x70007bb3bc` | type `0x12` handler calling `f_7001860228` and `f_7001860288` | I |
| `0x70007bb464` | invokes callback stored at `+0x210` with argument from `+0x218` | I |
| `0x70007bb498` | invokes callback stored at `+0x210` with argument from `+0x218` | I |
| `0x70007bb4cc` | stores callback and context pair at `+0x210` and `+0x218` | I |
| `0x70007bb4f4` | clears paired pointers at `+0xc70`/`+0xc78` when both match | I |
| `0x70007bb524` | reads mode from `f_700074bad0`, resolves with `f_7000745fb4` | I |
| `0x70007bb5a0` | 96-op routine keyed on `f_700074bad0` result | I |
| `0x70007bb740` | forwards to `f_700065a980` and returns 0 | I |
| `0x70007bb758` | when `f_700074bad0` result is 4..10, calls `f_70007b0080` | I |
| `0x70007bb784` | type `0x19` handler calling `f_700181ad34` and `f_700185db90` | I |
| `0x70007bb804` | type `0x1a` handler formats "%s (%s)" from field `+0x10` | I |
| `0x70007bb860` | type `0x1a` handler passes object field `+0x8` to `f_700070ce84` | I |
| `0x70007bb910` | type `0x1a` handler, 359-op body across six callees | I |
| `0x70007bbeec` | type `0x1a` handler masks `+0x10` with `0xfffffffe` then `f_70007b0024` | I |
| `0x70007bbf30` | calls `f_7000707154` then `f_7000707250` | I |
| `0x70007bbf4c` | type `0x1c` handler checking field `+0xc` == 0xa, five calls | I |
| `0x70007bbfc0` | very large 1120-op handler branching on value 9, six callees | I |
| `0x70007bd150` | clears memory with memset then calls six helpers | I |
| `0x70007bd630` | null-guarded routine calling six helpers, returns 0 | I |
| `0x70007bd950` | initialises subsystem via `f_7001812c90`(0xf,`0xffff`,`0xffff`) | I |
| `0x70007bdc28` | compares argument with `0xd9` then calls `f_700076ce78` | I |
| `0x70007bdc6c` | queries `f_7001824b74`(0x1) and returns flag 1 | I |
| `0x70007bdd4c` | reads setting `0x13` byte and branches on equal 1 | I |
| `0x70007bde40` | clears five qword fields of the record at `+0x0`, `+0x10`, `+0x18` and `+0x1e` | I |
| `0x70007bde50` | out-param writer storing `x8` at `x3` when `x2`<6 | I |
| `0x70007bdeb8` | writes two out-params and tests (`x1`&`0xfe`) | I |
| `0x70007be284` | clears struct fields from `+0x0` to `+0x1f0` | I |
| `0x70007beee0` | clears struct via `f_70007be284` then strncpy a name | C |
| `0x70007bf3a0` | indexes array at `[x11+0xd48]` with `0xc08` stride | I |
| `0x70007bf4d0` | vtable slot 234: clears the `0x1810`-byte record array at `+0xd48` in `0x28`-byte steps | I |
| `0x70007bf510` | type`-0x20` handler passing field `+0x8` to `f_700185db90` | I |
| `0x70007bf560` | type`-0x21` handler reading field `+0x8` then six calls | I |
| `0x70007bf648` | tests two predicates then calls with `0x14`/4 | I |
| `0x70007bf690` | loops counter to `0x1e` calling `f_70017cd080` | I |
| `0x70007bf6e0` | reads count at `+0x760+0x38` and skips below 1 | I |
| `0x70007bf758` | type`-0xd` handler forwarding to format call `f_70006fa4d8` | I |
| `0x70007bf7b0` | type`-0xd` handler calling six helpers | I |
| `0x70007bf970` | type`-0xd` handler reading `+0x8` then `f_7000755120` | I |
| `0x70007bfaa0` | type`-0xd` handler formatting `%s` (`%s`) via `f_70006fa860` | C |
| `0x70007bfbb0` | large type`-0xd` handler testing flag at `+0x8` | I |

</details>
<details>
<summary><code>0x70007c0000</code> to <code>0x70007fffff</code> · 1,012 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70007c0210` | loops 30 times calling `f_70007457b0` per index | I |
| `0x70007c0280` | type`-0xd` handler with 409 ops calling six helpers | I |
| `0x70007c08f0` | type`-0xd` handler calling five helpers | I |
| `0x70007c0bd0` | calls four f_700186xxxx helpers in sequence | I |
| `0x70007c0d5c` | calls `f_7000719e00` when setting `0x14` equals 6 | I |
| `0x70007c0d90` | `EventEndOfSeason`::`UpdateROYServiceTimes`: loops over the player count at `+0x32` updating service time | C |
| `0x70007c0e90` | calls `f_7000706e90` when setting `0x14` equals 6 | I |
| `0x70007c0ec0` | type`-0xe` handler calling six helpers | I |
| `0x70007c1060` | type`-0xf` handler calling two f_7001852xxx helpers | I |
| `0x70007c1128` | type`-0x22` handler passing byte `+0x5` to `f_7000751370` | I |
| `0x70007c1154` | queries `f_700066cc70` then forwards out-param to `f_7000431610` | I |
| `0x70007c1188` | calls `f_70017bc698` on object`+0x7a8` | I |
| `0x70007c11a8` | type`-0x1b` check then calls `f_7001824c18` | I |
| `0x70007c11f0` | null-guarded routine calling six f_70018xxxx helpers | I |
| `0x70007c1490` | clears local `+0x18` then tests `f_70018356fc` result | I |
| `0x70007c1520` | type`-0x1e` handler calling `f_70007c1490` and five helpers | I |
| `0x70007c1718` | type`-0x15` handler calling five helpers | I |
| `0x70007c18f8` | type`-0x15` handler forwarding to `f_70006f72f8` | I |
| `0x70007c1950` | type`-0x15` handler testing flag at `+0x8` | I |
| `0x70007c1b4c` | calls `f_7000672ed0` then `f_7000673e70` | I |
| `0x70007c1b68` | reads setting 1 and tests `f_700185bc90` on `+0x350` | I |
| `0x70007c1bc0` | when `f_700076bd50` returns 3 passes `[x0+0xc80]` and `0x28` | I |
| `0x70007c1bf4` | thunk calling `f_7000663ebc` | I |
| `0x70007c1c0c` | thunk calling `f_70004409a0` | I |
| `0x70007c1c24` | walks list at `+0x350` copying 16-bit fields to `+0x20` | I |
| `0x70007c1d84` | thunk calling `f_7000de7c28` | I |
| `0x70007c1da0` | reads count at `+0x760+0x38` then tail `f_70005b19d0` | I |
| `0x70007c2170` | vtable slot 1 deleting destructor: tail-call to free | I |
| `0x70007c2174` | empty function, 5 lines: prologue and return only (the cEventExitGameModeClient vtable slot 2) | I |
| `0x70007c2178` | returns the constant 12 (0xc) as the vtable slot 3 value | I |
| `0x70007c2180` | returns the name pointer at `+0xc66`, the "`cEventExitGameModeClient`" event name | C |
| `0x70007c2190` | calls `f_7001824c18`(`0x14`,0x9) then uses `+0x350` | I |
| `0x70007c22a0` | writes `AmateurProgression_%d.txt` via `f_7000652a90` | C |
| `0x70007c23d0` | reads count at `+0x760+0x40` and loops when >=1 | I |
| `0x70007c246c` | thunk calling `f_70007b1870` | I |
| `0x70007c2490` | calls pow then scales values | C |
| `0x70007c25c0` | thunk calling `f_70007a81e0` | I |
| `0x70007c25e0` | reads count at `+0x760+0x38` then calls five helpers | I |
| `0x70007c26e8` | thunk calling `f_7000743200` | I |
| `0x70007c2700` | `UpdateContracts`: loops over the player count at `+0x38` and re-signs contracts | C |
| `0x70007c2994` | calls `f_7000703a30` for indices 0,1,2 onward | I |
| `0x70007c2a98` | calls `f_7000780e30`(0) then `f_700077ac2c`(1) | I |
| `0x70007c2abc` | thunk calling `f_7001863910` | I |
| `0x70007c2ad4` | thunk calling `f_700073b1e0` | I |
| `0x70007c2af0` | memsets `0xd070` bytes then qsorts the table | C |
| `0x70007c2c78` | thunk calling `f_700073b030` | I |
| `0x70007c2c90` | formats `%d`.%dM via `f_70006fb50c` after query | C |
| `0x70007c2cd0` | loops over list at `+0xda8` calling `f_7000723a9c` | I |
| `0x70007c2d70` | loops calling six `f_700185a` setters | I |
| `0x70007c2e34` | thunk calling `f_7001860400` | I |
| `0x70007c2e4c` | calls five f_70007xxxx helpers in sequence | I |
| `0x70007c2e74` | thunk calling `f_70006767d0` | I |
| `0x70007c2e8c` | forwards constants `0x14` and 0xe to `f_7001824c18` | I |
| `0x70007c2eac` | thunk calling `f_700065dfc0` | I |
| `0x70007c2ec4` | thunk calling `f_70006abf30` | I |
| `0x70007c2edc` | calls `f_7000679db0`(2,0) then packs `0x4b40` constant | I |
| `0x70007c3210` | calls `f_700071ebb0` then `f_70007565a0`(0,0) | I |
| `0x70007c3234` | thunk calling `f_700077ccf0` | I |
| `0x70007c324c` | queries `f_70006ef4a0` then calls `f_70006fbfa4` | I |
| `0x70007c3280` | thunk calling `f_700071a340` | I |
| `0x70007c3298` | queries `f_70006ef4a0` then calls `f_70006fc09c` | I |
| `0x70007c32cc` | forwards constants `0x14` and 5 to `f_7001824c18` | I |
| `0x70007c32ec` | calls `f_70005e6b40`(`0x12`) with stack flag 1 | I |
| `0x70007c3324` | calls `f_7000657800` then `f_70007183b0` | I |
| `0x70007c3340` | forwards (1,0) to `f_7000717f8c` | I |
| `0x70007c3360` | thunk calling `f_7000717d50` | I |
| `0x70007c3380` | calls `f_7001824c18`(`0x14`,4) then four helpers | I |
| `0x70007c34dc` | queries `f_70006ef4a0` then calls `f_70006fc204` | I |
| `0x70007c3510` | calls `f_70005e6b40`(`0x12`) with flag byte 0 | I |
| `0x70007c3544` | logs *** 2-way Player *** via `f_700066a5c0` | C |
| `0x70007c3794` | forwards constants `0x14` and 3 to `f_7001824c18` | I |
| `0x70007c37b4` | queries `f_70006ef4a0` then calls `f_70006fa71c` | I |
| `0x70007c37e8` | thunk calling `f_700073ae8c` | I |
| `0x70007c3800` | thunk calling `f_7000741f40` | I |
| `0x70007c3818` | calls `f_7001824c18`(`0x14`,0xa) then two helpers | I |
| `0x70007c3840` | type`-0x3d` handler calling six helpers | I |
| `0x70007c3934` | handles a type`-0x3e` lineup event: prints "`replaced with: %s %s`" and resets the matchup records | C |
| `0x70007c3a20` | out-param predicate: returns whether `[x0+0x10]` non-zero | I |
| `0x70007c3a44` | type`-0x43` handler calling six helpers | I |
| `0x70007c3c34` | type`-0x43` handler reading `+0x10` then `f_700070f478` | I |
| `0x70007c3c88` | type`-0x44` handler calling five helpers | I |
| `0x70007c3df8` | type`-0x44` handler dereferencing `+0x10` then two calls | I |
| `0x70007c3e38` | tests byte at `+0x72f` then calls two `f_700079` helpers | I |
| `0x70007c3ea0` | type`-0x44` handler looping with `f_7000723a9c` | I |
| `0x70007c3f70` | guarded type`-0x44` handler calling five helpers | I |
| `0x70007c403c` | type`-0x45` handler passing `+0x8` and `+0x10` to `f_700079b5d0` | I |
| `0x70007c4070` | type`-0x45` handler writing 32-bit field at `+0x70` | I |
| `0x70007c40f4` | type`-0x4b` handler passing `LD32[x19+0x4c]` to `f_7000795260` | I |
| `0x70007c4150` | guarded by `f_700076c360`(0,1); ends in `f_7000741f40` | I |
| `0x70007c4690` | type`-0x6f` handler calling five f_70007acxxx helpers | I |
| `0x70007c46f8` | type`-0x72` handler calling `f_70007ad80c` | I |
| `0x70007c474c` | out-param: returns object at `+0xa30` | I |
| `0x70007c477c` | allocates with operator new then copies `[x19+0xa30]` | C |
| `0x70007c47cc` | virtual call through slot `+0x8` of object at `+0xa30` | I |
| `0x70007c4804` | RTTS player-data init: memset and Initializing `RttsPlayerData` log | C |
| `0x70007c4874` | vtable slot 4: runs the RTTS helpers `f_7000437610` and `f_70004375a0`, then applies operation `0x2a` | C |
| `0x70007c489c` | empty function, 5 lines: prologue and return only (RTTS vtable `0x700218e560` slot 5) | I |
| `0x70007c48a0` | vtable slot 6: releases via `f_700075aaac` and `f_700075e320`, then calls `f_7000449ac8` | I |
| `0x70007c48d4` | vtable slot 2 builder (2487 lines) for the RTTS screen: opens state with `f_70007aa170`, binds entr... | I |
| `0x70007c6f9c` | vtable slot 1 deleting destructor: tail-call to free | I |
| `0x70007c6fa0` | out-param: returns object at `+0xa38` | I |
| `0x70007c6fd0` | allocates with operator new then copies `[x19+0xa38]` | C |
| `0x70007c7020` | virtual call on `+0xa38` object then tail `f_70007a9e70` | I |
| `0x70007c7058` | vtable slot 3: lookup and release pair, then returns 5 as the screen id | I |
| `0x70007c708c` | vtable slot 4: applies operation `0x2a` to the object at `+0xc80` | I |
| `0x70007c70a0` | empty function, 5 lines: prologue and return only (vtable `0x700218e5a8` slot 5) | I |
| `0x70007c70a4` | vtable slot 6: lookup via `f_700075aaac` then release via `f_700075e320` | I |
| `0x70007c70d4` | vtable slot 2 builder (441 lines): binds the `0x71`-entry widget tree starting from the object at +... | I |
| `0x70007c77a4` | vtable slot 1 deleting destructor: tail-call to free | I |
| `0x70007c77a8` | type`-0x17` handler calling six helpers | I |
| `0x70007c7938` | type`-0x18` handler calling six helpers | I |
| `0x70007c7dc0` | walks list at `+0x6c0` calling `f_70006abb1c` per entry | I |
| `0x70007c80d0` | reads count at `+0x760+0x38` and loops when >=1 | I |
| `0x70007c8160` | loops over list at `+0x6c0` calling `f_7000735980` | I |
| `0x70007c81d0` | demo-game setup routine making six helper calls | I |
| `0x70007c8498` | calls `f_70005398c0` and stores result byte at `+0xa40` | I |
| `0x70007c84d8` | stores the low byte of `x0` at `+0xa40` (one-byte flag setter) | I |
| `0x70007c84e8` | lazy singleton init with `__cxa_guard` acquire/release | C |
| `0x70007c8674` | thread-safe lazy construction of object at `+0xc80` | C |
| `0x70007c8760` | zeroes `0x50`-byte block and two 16-bit fields | I |
| `0x70007c87a4` | sets a byte in array at `+0x8e8` to 1 | I |
| `0x70007c87b8` | guarded dispatcher calling `f_70007cb040` and five helpers | I |
| `0x70007c8b60` | float-compares vector against 0 then calls `f_70007cb040` | I |
| `0x70007c8da0` | six-helper handler sharing `f_70007cb040` with neighbouring routines | I |
| `0x70007c9134` | reads list at `+0xda0` then calls `f_70007c8b60` | I |
| `0x70007c9294` | large dispatcher calling `f_70007c9` sub-handlers | I |
| `0x70007c9930` | calls `f_70007cae90` and four table helpers | I |
| `0x70007c9b00` | calls `f_70007c8b60` with `f_700076bc80` result | I |
| `0x70007c9dd0` | calls `f_70007cae90` then four table helpers | I |
| `0x70007c9fb0` | writes bytes indexed by `LD16[x26+0x130]` | I |
| `0x70007ca890` | six-helper handler testing `f_700185bc80` predicate | I |
| `0x70007cac30` | six-helper handler testing `f_700185bc80` predicate | I |
| `0x70007cae90` | clears local `+0x18`, reads `+0x8f8` then `f_700184b140` | I |
| `0x70007cb040` | shared six-helper routine calling `f_7001843da0` and `f_700183bb94` | I |
| `0x70007cb284` | huge team-colour setter warning on invalid assignment | C |
| `0x70007cdec4` | allocates then tail-calls `f_70005e6830` for object at `+0xac0` | C |
| `0x70007cdf20` | reads count at `+0x760+0x38` then calls `f_700183dda0` | I |
| `0x70007ce014` | tears down object at `+0xac0` via `f_70005e69d0` and free | C |
| `0x70007ce060` | constructor-style init; builds members at `+0x764` and `+0xbd0` | I |
| `0x70007ce60c` | forwards to `f_70007ce060` | I |
| `0x70007ce630` | out-param lookup for index up to `0x1d` | I |
| `0x70007ce668` | out-param lookup index<=`0x1d` returning entry at `+0xf20` | I |
| `0x70007ce6a4` | out-param lookup index<=`0x1d` returning entry at `+0xf20` | I |
| `0x70007ce6e0` | out-param lookup index<=`0x1d` returning entry at `+0xdb8` | I |
| `0x70007ce71c` | index check then tail `f_7000df0950` with `0x20` bytes | I |
| `0x70007ce760` | player database loader: walks the `D_PLR_PROFILE`/`D_PLYR_CONTRACT` sections tagged `"[DESC]"` and... | C |
| `0x70007cee80` | tail-call thunk into the "PARTNERSHIPS" table builder `f_70007cee90` | C |
| `0x70007cee90` | vtable slot 235: registers the "`PARTNERSHIPS`" name (element size `0x20`) on the collection at +0x... | C |
| `0x70007ceed0` | tree routine calling `f_7000df1d30` and puts | C |
| `0x70007cf124` | stores `x8` at `+0x0` and its low dword at `+0x8` | I |
| `0x70007cf134` | tail-call thunk into `f_70007ceed0` from the `D_PLYR_CONTRACT` path | I |
| `0x70007cf138` | writes 32-bit slot when index at most 2 | I |
| `0x70007cf14c` | reads 32-bit slot when index at most 2 | I |
| `0x70007cf168` | loads object at `+0xe18` then tail-calls `f_70007ce6e0` | I |
| `0x70007cf194` | loads object at `+0xe18` then tail-calls `f_70007ce71c` | I |
| `0x70007cf1c0` | tail-call thunk into the `"YEAR_START_RATE"` table builder `f_70007cf1d0` | C |
| `0x70007cf1d0` | vtable slot 236: registers the goal, rating and security names (`YEAR_START_RATE`, `SUB_GOALS`,... | C |
| `0x70007cf300` | reads one GM expectation field through `f_7000df1d30` and `f_7000df1d00`, logging the "`s9Amp`" key w... | C |
| `0x70007cf4c0` | guarded insert calling `f_7000df0dd4` with length 0xa | I |
| `0x70007cf5cc` | calls `f_70007cfdfc` then clears 16-bit field at `+0x6c` | I |
| `0x70007cf63c` | empty function, 5 lines: prologue and return only (its one caller is `f_70007cf640`) | I |
| `0x70007cf640` | destructor: calls `f_70007cf63c` then frees object | C |
| `0x70007cf670` | loads the `D_GM_HISTORY` and `D_GM_EXPECTATION` manager record, parsing each expectation through... | C |
| `0x70007cf940` | loads object at `+0xe18` then tail-calls `f_70007ce668` | I |
| `0x70007cf96c` | loads object at `+0xe18` then tail-calls `f_70007ce6a4` | I |
| `0x70007cf998` | writes byte slot at `+0x4d` when index at most `0x20` | I |
| `0x70007cf9ac` | writes byte slot at `+0x2c` when index at most `0x20` | I |
| `0x70007cf9c0` | reads byte slot at `+0x4d` when index at most `0x20` | I |
| `0x70007cf9dc` | reads byte slot at `+0x2c` when index at most `0x20` | I |
| `0x70007cf9f8` | out-param pointer lookup for index at most 1 | I |
| `0x70007cfa30` | out-param pointer lookup for index at most 1 | I |
| `0x70007cfa68` | out-param pointer lookup for index up to 4 at `+0x12` | I |
| `0x70007cfa98` | out-param lookup index up to 4 then 117 ops | I |
| `0x70007cfad0` | tail-call thunk into the `"COMPLETED_GOAL"` table builder `f_70007cfae0` | C |
| `0x70007cfae0` | vtable slot 237: registers `PROGRESS`, `GOAL`, `DIVISION_RANK`, `OVERALL_RANK` and... | C |
| `0x70007cfb60` | reads a field of the second GM expectation record via `f_70007cfd20`, logging the "`s9Amp`" key whe... | C |
| `0x70007cfd20` | guarded insert calling `f_7000df0dd4` with length 5 | I |
| `0x70007cfdfc` | initialises a 5-byte record: dword `0xffff` at `+0x0` and a zero byte at `+0x4` | I |
| `0x70007cfe0c` | tail-call thunk into the "s9Amp" reader `f_70007cfb60` | C |
| `0x70007cfe10` | tail-call thunk into the `"EXPECTATION_RES"` table builder `f_70007cfe20` | C |
| `0x70007cfe20` | vtable slot 238: registers `YEAR`, `TEAM`, `EXPECTATION` and `EXPECTATION_RES` on the collection... | C |
| `0x70007cfe90` | reads a field of the third GM expectation record via `f_70007d0050`, logging the "`s9Amp`" key on f... | C |
| `0x70007d0050` | guarded insert; tail-calls `f_70007cfe90` | I |
| `0x70007d010c` | tail-call thunk into the third "s9Amp" reader `f_70007cfe90` | C |
| `0x70007d0110` | indexes 32-bit table at `+0xaa0` for ids 1 to `0x3e` | I |
| `0x70007d0134` | packs constants 2,3,4,9 into descriptor at `x1` | I |
| `0x70007d01e0` | predicate-guarded; calls `f_70007d0360` and `f_70007d04c4` | I |
| `0x70007d02e8` | returns 1 when `f_70007695f8` true, else three calls | I |
| `0x70007d0360` | reads list at `+0xda8` then calls `f_70007d0110` | I |
| `0x70007d04c4` | two predicate guards then tail `f_70018444f0` | I |
| `0x70007d05c0` | guarded routine: memset then five helper calls | I |
| `0x70007d0870` | logs `ERROR` over-assignment message via `f_7000720980` | C |
| `0x70007d0960` | range test: returns whether `x0-0xa` exceeds 3 | I |
| `0x70007d0970` | type-0 object with `+0x8` at most 1, tail `f_70007b6914` | I |
| `0x70007d09a0` | loops list at `+0xda8` with id `0x13` calling `f_7000723a9c` | I |
| `0x70007d0a50` | when setting `0x14` is 4 handles budget_remaining field | C |
| `0x70007d0b04` | increments 16-bit count at `+0x34` of object at `+0x350` | I |
| `0x70007d0b90` | predicate-guarded; reads setting `0x14` and returns 3 | I |
| `0x70007d0c28` | calls `f_7001812c90`(0xc,`0xffff`,`0xffff`) after predicate | I |
| `0x70007d0c70` | predicate-guarded routine calling `f_700067db0c` | I |
| `0x70007d0db0` | predicate-guarded; calls `f_7000682b7c` then `f_70006f04c8` | I |
| `0x70007d0ea0` | guarded: calls `f_700076c360` with 7 and returns 1 | I |
| `0x70007d0f70` | loops list at `+0x6c0` calling `f_700067f004` | I |
| `0x70007d0ff0` | type`-0x17` handler calling six helpers | I |
| `0x70007d11a0` | type`-0x18` handler calling six helpers | I |
| `0x70007d1578` | predicate-guarded; reads setting 1 and calls `f_70006ec4d8` | I |
| `0x70007d1704` | predicate-guarded; reads setting 1 then calls `f_700068c6f4` | I |
| `0x70007d1780` | type`-0x12` handler reading byte `+0x5`; six calls | I |
| `0x70007d1978` | type`-0x1a` handler calling four `f_700068e` accessors | I |
| `0x70007d1a3c` | type`-0x1a` handler calling `f_700068d1c8` | I |
| `0x70007d1ab4` | calls `f_700068e320` for indices 0,1,2 then 1476 ops | I |
| `0x70007d1bc0` | franchise season save/load: copies `franchise_id` and `season_year` and the `world_series_winner`... | C |
| `0x70007d38b8` | queries list at `+0xda0` via `f_700181c884` then `f_700066f1a0` | I |
| `0x70007d391c` | calls `f_70007bbfc0` then handles type`-0x1d` object | I |
| `0x70007d3a64` | type`-0x21` handler reading `+0x8` and calling `f_700068d4f0` | I |
| `0x70007d3ad0` | type`-0xd` handler calling six helpers | I |
| `0x70007d3bb8` | handles `INV_ANON` inventory object at `+0x730` | C |
| `0x70007d3db0` | loops calling `f_700068e6a4` with index and context | I |
| `0x70007d3e10` | loops calling `f_700068e6a4` with index `x19`, 0, `x20` | I |
| `0x70007d3e68` | calls `f_70007ba1b0` then `f_700077c534`, returns 0 | I |
| `0x70007d3e84` | initialises via `f_700068c674` then `f_700068d8e0`(0,1) | I |
| `0x70007d4138` | calls `f_7000660600` and returns 0 | I |
| `0x70007d4150` | formats hex digits via `f_7001538a18`, reads table `+0x350` | C |
| `0x70007d41e8` | calls `f_70007b1580` then `f_70007baa90` | I |
| `0x70007d4204` | sets many entries by calling `f_700068d8e0` with index 0..n | I |
| `0x70007d4380` | tests `LD32[x0]` against 5 then formats two strings | I |
| `0x70007d440c` | calls `f_700068d7b4` for indices 0,1,2 and more | I |
| `0x70007d4510` | checks `LD32[x0]` equals 4, reads byte `+0x5` | I |
| `0x70007d4560` | clears the three pointers at `+0x0`, `+0x8` and `+0x10` | I |
| `0x70007d456c` | computes ceil of `LD16[x0+0x102]` over `LD8[x0+0x11b]` | I |
| `0x70007d4598` | divides `LD16[x0+0x102]` by `LD8[x0+0x11b]`, returns per or remainder | I |
| `0x70007d45d8` | computes ceil of (`+0x106` - `+0x104`) over `LD8[x0+0x11b]` | I |
| `0x70007d4620` | returns `LD16[x0+0x104]` modulo `LD8[x0+0x11b]` | I |
| `0x70007d4660` | returns field `+0x70` through out-parameter `x1` | I |
| `0x70007d4684` | returns field `+0x78` through out-parameter `x1` | I |
| `0x70007d46a8` | returns field `+0x80` through out-parameter `x1` | I |
| `0x70007d46cc` | returns field `+0x88` through out-parameter `x1` | I |
| `0x70007d46f0` | returns field `+0x90` through out-parameter `x1` | I |
| `0x70007d4714` | returns field `+0x98` through out-parameter `x1` | I |
| `0x70007d4738` | returns field `+0xa0` through out-parameter `x1` | I |
| `0x70007d475c` | returns field `+0xa8` through out-parameter `x1` | I |
| `0x70007d4780` | returns field `+0xb0` through out-parameter `x1` | I |
| `0x70007d47a4` | returns field `+0xb8` through out-parameter `x1` | I |
| `0x70007d47c8` | returns field `+0xc8` through out-parameter `x1` | I |
| `0x70007d47ec` | sets packed flag `0x200000` at `+0x11d`, stores abs(`x1`) at `+0x108` | I |
| `0x70007d4828` | returns `+0x108` negated unless packed bit `0x200000` is set | I |
| `0x70007d4848` | calls `f_70007d4ae8` with `x1` masked to one bit | I |
| `0x70007d48bc` | branches on packed bit 18 of `+0x11d`, reads `+0xf0` | I |
| `0x70007d4938` | returns field `+0xc0` through out-parameter `x1` | I |
| `0x70007d495c` | iterates collection gated by `+0x35` bit 9, calls `f_70007d52bc` | I |
| `0x70007d4a30` | iterates collection via `+0x35` bit 9 and `+0x38`, calls `f_70007d52bc` | I |
| `0x70007d4ae8` | iterates with `+0x35` bit 9 and vtable slot at `+0x10` | I |
| `0x70007d4bb8` | writes low nibble of `+0x35` from `x1` and sets bit 8 | I |
| `0x70007d4be8` | initialises small object with magic `0x800080` at `+0x22` | I |
| `0x70007d4c20` | stores `x1` at `+0x4` after float compare, touches `+0x26` state | I |
| `0x70007d4c8c` | returns the embedded "`UIScreen`" name pointer at `+0x6a` | C |
| `0x70007d4c98` | returns the embedded "`UITemplate`" name pointer at `+0x2b1` | C |
| `0x70007d4ca4` | copies context dword `+0xd64` into `[x8]` | I |
| `0x70007d4cb4` | copies context dword `+0xd68` into `[x8]` | I |
| `0x70007d4cc4` | returns object field `+0x10` unless flag byte `+0x89` bit 0 | I |
| `0x70007d4d00` | computes element base plus index times `0x18`, count `+0x74` | I |
| `0x70007d4db0` | returns element of `+0x30` array, stride `0x18`, count `+0x7a` | I |
| `0x70007d4e40` | returns element of `+0x40` array, stride `0x18`, count `+0x7e` | I |
| `0x70007d4ed0` | calls `f_70018a38a0` then reads count at `+0x78` | I |
| `0x70007d4f90` | bounds-checks index `x1` against `LD16[x0+0x78]`, returns element | I |
| `0x70007d5020` | calls `f_70018a38a0`, clears `[x19]`, fills result | I |
| `0x70007d50f0` | returns element of `+0x28` array with count `+0x78` | I |
| `0x70007d5180` | returns element of `+0x38` array with count `+0x7c` | I |
| `0x70007d5210` | returns element of `+0x48` array with count `+0x80` | I |
| `0x70007d5298` | returns field `+0x0` through out-parameter `x1` | I |
| `0x70007d52bc` | returns field `+0x0` through out-parameter `x1` | I |
| `0x70007d52e0` | gets field `+0x58` then tail-calls `f_70018a38a0` | I |
| `0x70007d5310` | vtable slot 239: registers the "`UIScreen`" and "`UITemplate`" names (`+0x6a`, `+0x2b1`) via `f_70018a`... | C |
| `0x70007d534c` | stores signed `x1` at `+0x3c` and sets dirty `0x40000` | I |
| `0x70007d5394` | returns field `+0x58` through out-parameter `x1` | I |
| `0x70007d53b8` | indexes byte table at `+0x60` unless `x1` is negative | I |
| `0x70007d53f4` | returns field `+0x50` through out-parameter `x1` | I |
| `0x70007d5418` | returns field `+0x30` through out-parameter `x1` | I |
| `0x70007d543c` | stores `x1` at `+0xa` when `+0x30` differs, sets dirty | I |
| `0x70007d545c` | returns field `+0x30` through out-parameter `x1` | I |
| `0x70007d5480` | stores `x1` at `+0x12` when `+0x38` differs, sets dirty | I |
| `0x70007d54a0` | returns field `+0x38` through out-parameter `x1` | I |
| `0x70007d54c4` | stores `x1` at `+0x1a` when `+0x40` differs, sets dirty | I |
| `0x70007d54e4` | returns field `+0x40` through out-parameter `x1` | I |
| `0x70007d5508` | returns field `+0x30` through out-parameter `x1` | I |
| `0x70007d552c` | returns field `+0x38` through out-parameter `x1` | I |
| `0x70007d5550` | returns field `+0x40` through out-parameter `x1` | I |
| `0x70007d5574` | returns field `+0x48` through out-parameter `x1` | I |
| `0x70007d5598` | returns field `+0x50` through out-parameter `x1` | I |
| `0x70007d55bc` | returns field `+0x58` through out-parameter `x1` | I |
| `0x70007d55e0` | returns field `+0x60` through out-parameter `x1` | I |
| `0x70007d5604` | returns field `+0x68` through out-parameter `x1` | I |
| `0x70007d5628` | stores `x1` at `+0xa` when `+0x30` differs and flag bit 0 clear | I |
| `0x70007d565c` | returns `+0x30` unless flag `+0x41` bit 0 is set | I |
| `0x70007d5688` | stores `x1` at `+0xa` and sets flag bit 0 at `+0x1b` | I |
| `0x70007d56b8` | returns `+0x30` unless flag `+0x41` bit 0 is set | I |
| `0x70007d56e4` | stores `x1` at `+0x12` and sets flag bit 1 at `+0x41` | I |
| `0x70007d5718` | returns `+0x38` unless flag `+0x41` bit 1 is set | I |
| `0x70007d5744` | stores `x1` at `+0x12` and ORs 2 into `+0x1b` | I |
| `0x70007d5774` | returns `+0x38` unless flag `+0x41` bit 1 is set | I |
| `0x70007d57a0` | calls `f_70007d57fc` with stack output then compares | I |
| `0x70007d57fc` | iterates list gated by `+0x35` bit 9 and `+0x38` | I |
| `0x70007d58f8` | calls `f_70007d5954` with stack output then compares | I |
| `0x70007d5954` | iterates list gated by `+0x35` bit 9 and `+0x38` | I |
| `0x70007d5a50` | calls `f_70007d57fc` with float key from `+0x10` | I |
| `0x70007d5aa8` | calls `f_70007d5954` with float key from `+0x14` | I |
| `0x70007d5b00` | calls `f_70007d57fc` and returns element field `+0x10` | I |
| `0x70007d5b38` | calls `f_70007d5954` and returns element field `+0x14` | I |
| `0x70007d5b70` | returns field `+0x80` through out-parameter `x1` | I |
| `0x70007d5ba0` | scans `+0x80` array and returns matching element | I |
| `0x70007d5be4` | returns field `+0x88` through out-parameter `x1` | I |
| `0x70007d5c08` | stores abs(`x1`) at `+0xd0` and sets sign bit 27 | I |
| `0x70007d5c28` | returns `+0xd0` negated when `+0xda` bit 3 is clear | I |
| `0x70007d5c3c` | returns field `+0x90` through out-parameter `x1` | I |
| `0x70007d5c60` | returns field `+0x30` through out-parameter `x1` | I |
| `0x70007d5c84` | returns field `+0x30` through out-parameter `x1` | I |
| `0x70007d5ca8` | returns field `+0x38` through out-parameter `x1` | I |
| `0x70007d5ccc` | returns field `+0x40` through out-parameter `x1` | I |
| `0x70007d5cf0` | returns field `+0x48` through out-parameter `x1` | I |
| `0x70007d5d14` | returns field `+0x80` through out-parameter `x1` | I |
| `0x70007d5d40` | returns `+0x80` element unless `x1` bit 7 is set | I |
| `0x70007d5d90` | bounds table with bytes `+0x10c` and `+0x10e`, returns element | I |
| `0x70007d5dec` | returns field `+0x88` through out-parameter `x1` | I |
| `0x70007d5e10` | returns field `+0x98` through out-parameter `x1` | I |
| `0x70007d5e40` | returns element indexed by bytes `+0x10c` and `+0x10e` | I |
| `0x70007d5ec0` | returns byte `+0x83` while `+0x10c` is below `+0x10e` | I |
| `0x70007d5f18` | returns field `+0x90` through out-parameter `x1` | I |
| `0x70007d5f40` | returns byte `+0x84` while `+0x10c` is below `+0x10e` | I |
| `0x70007d5fa0` | sums floats over `+0x90` collection gated by `+0x10c` | I |
| `0x70007d6090` | returns float `+0x60` of element while `+0x10c` below `+0x10e` | I |
| `0x70007d60e0` | returns float `+0x70` of element while `+0x10c` below `+0x10e` | I |
| `0x70007d6128` | returns field `+0xa0` through out-parameter `x1` | I |
| `0x70007d614c` | returns field `+0xa0` through out-parameter `x1` | I |
| `0x70007d6170` | quantises `LD16[x0+0x100]` by 0.5 and 16, marks dirty | I |
| `0x70007d62e0` | quantises `LD16[x0+0x108]`, stores at `+0x50`, marks dirty | I |
| `0x70007d6460` | quantises `LD16[x0+0x104]` by 0.5 and 16, marks dirty | I |
| `0x70007d65c8` | sets packed bit at `+0x115`, stores abs(`x1`) at `+0xea` | I |
| `0x70007d6610` | returns `+0xea` negated unless packed bit 50 is set | I |
| `0x70007d6638` | constructs type `0x1b` object via `f_70007d4be8`, clears `+0x12` | I |
| `0x70007d66bc` | negates float result and sets dirty bits 20 and 18 | I |
| `0x70007d6728` | constructs type `0x23` object via `f_70007d4be8` | I |
| `0x70007d67b8` | returns field `+0x30` through out-parameter `x1` | I |
| `0x70007d67dc` | returns field `+0x38` through out-parameter `x1` | I |
| `0x70007d6800` | scans `+0x38` array and returns matching element | I |
| `0x70007d6850` | scans `+0x38` array and returns matching element | I |
| `0x70007d6894` | returns field `+0x40` through out-parameter `x1` | I |
| `0x70007d68b8` | returns field `+0x40` through out-parameter `x1` | I |
| `0x70007d68dc` | returns field `+0x48` through out-parameter `x1` | I |
| `0x70007d6900` | returns field `+0x50` through out-parameter `x1` | I |
| `0x70007d6924` | returns field `+0x58` through out-parameter `x1` | I |
| `0x70007d6948` | stores abs(`x1`) at `+0x7e` and sets sign bit in `+0x86` | I |
| `0x70007d6970` | returns `+0x7e` negated when `+0x86` bit 5 is clear | I |
| `0x70007d6984` | returns field `+0x30` through out-parameter `x1` | I |
| `0x70007d69a8` | returns field `+0x38` through out-parameter `x1` | I |
| `0x70007d69cc` | returns field `+0x40` through out-parameter `x1` | I |
| `0x70007d69f0` | returns field `+0x48` through out-parameter `x1` | I |
| `0x70007d6a14` | returns field `+0x50` through out-parameter `x1` | I |
| `0x70007d6a38` | returns field `+0x58` through out-parameter `x1` | I |
| `0x70007d6a5c` | returns field `+0x60` through out-parameter `x1` | I |
| `0x70007d6a80` | returns field `+0x68` through out-parameter `x1` | I |
| `0x70007d6aa4` | returns field `+0x70` through out-parameter `x1` | I |
| `0x70007d6ac8` | returns field `+0x0` through out-parameter `x1` | I |
| `0x70007d6aec` | constructs type 0xc object via `f_70007d4be8`, zeros `+0x30` | I |
| `0x70007d6b1c` | decodes 4-bit type at `+0x4c`, indexes table at `+0xb9c` | I |
| `0x70007d6b8c` | switches on 4-bit type `+0x4c`, returns 2 or masked bits | I |
| `0x70007d6c14` | switches on 4-bit type `+0x4c`, returns 0xb or nibble | I |
| `0x70007d6c9c` | maps type minus 1 in range 1..7 to 2-bit value | I |
| `0x70007d6d3c` | returns bits 4 to 5 of `+0x40` member for type 4 | I |
| `0x70007d6d68` | returns float member `+0x0` for type 3 or 2 | I |
| `0x70007d6db0` | per-type float handling then marks `+0x0` dirty `0x1000000` | I |
| `0x70007d6e18` | divides 1.0 by a per-type member value | I |
| `0x70007d6e84` | per-type handling then marks `+0x0` dirty `0x1000000` | I |
| `0x70007d6f58` | returns ratio from `+0x40` when type bits are `0x300` | I |
| `0x70007d6f90` | `0x300` type ratio then marks `+0x0` dirty `0x1000000` | I |
| `0x70007d6fec` | lazily initialises a static guard then per-type value | C |
| `0x70007d7098` | compares `LD32[x1]` with per-type member and marks dirty | I |
| `0x70007d7114` | returns one-bit flag from mask test off table `+0xbaf` | I |
| `0x70007d71a8` | lazily initialises a static guard then per-type value | C |
| `0x70007d7244` | type 4 or 3 branch then marks `+0x0` dirty | I |
| `0x70007d72ac` | returns a bit from a byte member for type 4 or 3 | I |
| `0x70007d72e4` | returns 1.0 divided by member when type bits are `0x400` | I |
| `0x70007d7318` | `0x400` type ratio then marks `+0x0` dirty `0x1000000` | I |
| `0x70007d7370` | returns bit 0 of member byte `+0x15`, default 1 | I |
| `0x70007d739c` | returns 1.0 divided by member when type bits are `0x400` | I |
| `0x70007d73d0` | `0x400` type branch then marks `+0x0` dirty `0x1000000` | I |
| `0x70007d7428` | returns bit 1 of member byte `+0x15`, default 1 | I |
| `0x70007d7454` | returns float member `+0x8` for type 7 or 4 | I |
| `0x70007d7498` | type 7 or 4 branch then marks `+0x0` dirty | I |
| `0x70007d7500` | returns float member `+0xc` when type bits are `0x200` | I |
| `0x70007d7524` | `0x200` type branch then marks `+0x0` dirty `0x1000000` | I |
| `0x70007d7564` | calls cosf on member float when type bits are `0x200` | C |
| `0x70007d75c4` | computes angle with atan2f then sinf and cosf | C |
| `0x70007d769c` | calls sinf on member float when type bits are `0x200` | C |
| `0x70007d76fc` | computes angle with atan2f then sinf and cosf | C |
| `0x70007d77d4` | returns member ratio for type 7 or 4 by division | I |
| `0x70007d7824` | type 7 or 4 branch then marks `+0x0` dirty | I |
| `0x70007d78e4` | returns member ratio for type 7 or 4 by division | I |
| `0x70007d7938` | type 7 or 4 branch then marks `+0x0` dirty | I |
| `0x70007d79c8` | returns float member when type is 2 through 7 | I |
| `0x70007d7a1c` | type 2 through 7 branch then marks `+0x0` dirty | I |
| `0x70007d7a94` | compares member float with `x1` when type bits are `0x700` | I |
| `0x70007d7ad8` | `0x700` type branch then marks `+0x0` dirty | I |
| `0x70007d7b20` | returns bit 4 of member byte `+0x1c` for type `0x700` | I |
| `0x70007d7b4c` | returns float member `+0x10` for type bits `0x700` | I |
| `0x70007d7b70` | returns float member `+0x14` for type bits `0x700` | I |
| `0x70007d7b94` | returns bit 2 of member dword `+0x1c` for type `0x700` | I |
| `0x70007d7bc0` | returns bit 3 of member byte `+0x1c` for type `0x700` | I |
| `0x70007d7bec` | returns bit 5 of member byte `+0x1c` for type `0x700` | I |
| `0x70007d7c18` | clears bits 4 and 7 of flag byte `+0x15` | I |
| `0x70007d7c48` | returns `+0x30` unless flag `+0x3b` bit 4 is set | I |
| `0x70007d7c74` | stores `x1` at `+0xa` and sets `+0x15` bit 4 | I |
| `0x70007d7ca4` | returns `+0x30` unless flag `+0x3b` bit 4 is set | I |
| `0x70007d7cd0` | returns field `+0x38` through out-parameter `x1` | I |
| `0x70007d7cf4` | returns field `+0x40` through out-parameter `x1` | I |
| `0x70007d7d18` | returns `+0x48` when `+0xb9` bit 5 is set | I |
| `0x70007d7d44` | returns `+0x48` when `+0xb9` bit 5 is clear | I |
| `0x70007d7d70` | returns `+0x50` when `+0xb9` bit 6 is set | I |
| `0x70007d7d9c` | returns `+0x50` when `+0xb9` bit 6 is clear | I |
| `0x70007d7dc8` | returns `+0x58` when `+0xb9` bit 7 is set | I |
| `0x70007d7df4` | returns `+0x58` when `+0xb9` bit 7 is clear | I |
| `0x70007d7e20` | returns field `+0x60` through out-parameter `x1` | I |
| `0x70007d7e44` | indexes dword table `+0x60` by byte `x1`, bound `+0xb4` | I |
| `0x70007d7e74` | reads pointer field `+0x68` into `x1`, returns found flag | I |
| `0x70007d7e98` | indexed getter: 32-bit array at `+0x68`, count `+0xb5` | I |
| `0x70007d7ec8` | reads pointer field `+0x70` into `x1`, returns found flag | I |
| `0x70007d7eec` | reads pointer field `+0x70` into `x1`, returns found flag | I |
| `0x70007d7f10` | reads pointer field `+0x70` into `x1`, returns found flag | I |
| `0x70007d7f34` | reads pointer field `+0x78` into `x1`, returns found flag | I |
| `0x70007d7f58` | reads pointer field `+0x80` into `x1`, returns found flag | I |
| `0x70007d7f7c` | setter: float arg quantised (16.0) versus field `+0xa4` | I |
| `0x70007d7fe0` | setter: float arg quantised (16.0) versus field `+0xa6` | I |
| `0x70007d8044` | reads pointer field `+0x88` into `x1`, returns found flag | I |
| `0x70007d8068` | ceil division of `LD16[x0+0x102]` by `LD8[x0+0x11b]` | I |
| `0x70007d8094` | returns 1-based slot: divisor or remainder of index | I |
| `0x70007d80d4` | divides (`+0x106` minus `+0x104`) by `LD8[x0+0x11b]` | I |
| `0x70007d8120` | reduces `LD16[x0+0x104]` modulo `LD8[x0+0x11b]` | I |
| `0x70007d8160` | reads pointer field `+0x70` into `x1`, returns found flag | I |
| `0x70007d8184` | reads pointer field `+0x78` into `x1`, returns found flag | I |
| `0x70007d81a8` | reads pointer field `+0x80` into `x1`, returns found flag | I |
| `0x70007d81cc` | reads pointer field `+0x88` into `x1`, returns found flag | I |
| `0x70007d81f0` | reads pointer field `+0x90` into `x1`, returns found flag | I |
| `0x70007d8214` | reads pointer field `+0x98` into `x1`, returns found flag | I |
| `0x70007d8238` | reads pointer field `+0xa0` into `x1`, returns found flag | I |
| `0x70007d825c` | reads pointer field `+0xa8` into `x1`, returns found flag | I |
| `0x70007d8280` | reads pointer field `+0xb0` into `x1`, returns found flag | I |
| `0x70007d82a4` | reads pointer field `+0xb8` into `x1`, returns found flag | I |
| `0x70007d82c8` | reads pointer field `+0xc8` into `x1`, returns found flag | I |
| `0x70007d82ec` | setter: abs(`x1`) at `+0x108`, sign bit into `+0x11d` | I |
| `0x70007d8328` | getter: signed `LD16[x0+0x108]`, sign from `+0x11d` bit 21 | I |
| `0x70007d8348` | calls `f_70007d85e8` with `x1`&1 when `+0x11b` nonzero | I |
| `0x70007d83bc` | if `+0x11d` bit 18 clear, returns float from `+0xf0` | I |
| `0x70007d8438` | reads pointer field `+0xc0` into `x1`, returns found flag | I |
| `0x70007d845c` | wrapper of `f_70007d52bc`, guarded by `+0x35` bit 9 | I |
| `0x70007d8530` | wrapper of `f_70007d52bc` with `+0x38` null guard | I |
| `0x70007d85e8` | wrapper of `f_70007d52bc` using value at `+0x14` | I |
| `0x70007d86b8` | reads pointer field `+0x30` into `x1`, returns found flag | I |
| `0x70007d86dc` | reads pointer field `+0x30` into `x1`, returns found flag | I |
| `0x70007d8700` | setter: stores `x2` at `+0x30` or `+0x38` chosen by `x1` | I |
| `0x70007d8718` | getter: reads `+0x30` or `+0x38` chosen by `x1` | I |
| `0x70007d875c` | reads pointer field `+0x40` into `x1`, returns found flag | I |
| `0x70007d8780` | reads pointer field `+0x48` into `x1`, returns found flag | I |
| `0x70007d87a4` | reads pointer field `+0x50` into `x1`, returns found flag | I |
| `0x70007d87c8` | reads pointer field `+0x58` into `x1`, returns found flag | I |
| `0x70007d87ec` | reads pointer field `+0x60` into `x1`, returns found flag | I |
| `0x70007d8810` | reads pointer field `+0x68` into `x1`, returns found flag | I |
| `0x70007d8834` | reads pointer field `+0x70` into `x1`, returns found flag | I |
| `0x70007d8858` | returns 2-bit selector from `+0xa4` when `+0x38` set | I |
| `0x70007d8870` | reads pointer field `+0x50` into `x1`, returns found flag | I |
| `0x70007d8894` | reads pointer field `+0x58` into `x1`, returns found flag | I |
| `0x70007d88b8` | setter: stores `x1` at `+0xa`, marks dirty | I |
| `0x70007d88d8` | getter: `+0x30` pointer gated by bits of `+0x49` | I |
| `0x70007d8910` | setter: `x1` to `+0xa`, sets flag and `+0x23` bit | I |
| `0x70007d8940` | getter: `+0x30` pointer gated by `+0x49` bit 8 | I |
| `0x70007d896c` | setter: stores `x1` at `+0x12`, marks dirty | I |
| `0x70007d898c` | getter: `+0x38` pointer gated by `+0x49` bits `0x260` | I |
| `0x70007d89c4` | setter: `x1` at `+0x12`, sets `+0x23` bit `0x200` | I |
| `0x70007d89f4` | getter: `+0x38` pointer gated by `+0x49` bit 9 | I |
| `0x70007d8a20` | setter: `x1` at `+0x0`, clears `+0x10` bit `0x200` | I |
| `0x70007d8a40` | getter: `+0x0` pointer gated by `+0x10` bit 9 | I |
| `0x70007d8a6c` | setter: `x1` at `+0x0`, swaps `+0x10` bits `0x80`/`0x200` | I |
| `0x70007d8a90` | getter: `+0x0` pointer gated by `+0x10` bit 9 | I |
| `0x70007d8abc` | setter: `x1` at `+0x8`, clears `+0x10` bit `0x400` | I |
| `0x70007d8adc` | getter: `+0x8` pointer gated by `+0x10` bit 10 | I |
| `0x70007d8b08` | setter: `x1` at `+0x8`, swaps `+0x10` bits `0x100`/`0x400` | I |
| `0x70007d8b2c` | getter: `+0x8` pointer gated by `+0x10` bit 10 | I |
| `0x70007d8b58` | getter: byte `+0x4a` gated on `+0x30` non-null | I |
| `0x70007d8b9c` | reads pointer field `+0x30` into `x1`, returns found flag | I |
| `0x70007d8bc0` | setter: sign-extended `x1` into `+0x27`, marks dirty | I |
| `0x70007d8c14` | getter: `+0x40` pointer gated on `+0x26` flag bits | I |
| `0x70007d8c48` | reads pointer field `+0x40` into `x1`, returns found flag | I |
| `0x70007d8c6c` | getter: `+0x40` pointer gated on `+0x26` flag bits | I |
| `0x70007d8ca0` | getter: `+0x40` pointer gated on `+0x26` flag bits | I |
| `0x70007d8cd4` | setter: sign-extended `x1` into `+0x4c`, sets `0x40000` | I |
| `0x70007d8d28` | reads pointer field `+0x38` into `x1`, returns found flag | I |
| `0x70007d8d4c` | indexed getter: 32-bit array at `+0x38`, count `+0x70` | I |
| `0x70007d8d80` | setter: float arg scaled with 0.5/16.0 versus field `+0x1ae` | I |
| `0x70007d8eb4` | reads pointer field `+0x80` into `x1`, returns found flag | I |
| `0x70007d8ee0` | setter: compares `+0x150`, stores `x1` at `+0x12a` | I |
| `0x70007d8fe0` | setter: float arg converted (16.0) versus field `+0x1a8` | I |
| `0x70007d9100` | setter: replaces low 6 bits of `+0x1d8` from `x1` | I |
| `0x70007d9280` | if float `+0x190` nonzero, zeroes `+0x16a`, sets flag | I |
| `0x70007d93a0` | if float `+0x194` nonzero, zeroes `+0x16e`, sets flag | I |
| `0x70007d94c0` | setter: writes `+0x1d8` sign bit from `x1` | I |
| `0x70007d9640` | setter: float arg scaled with 0.5/16.0 versus field `+0x1b0` | I |
| `0x70007d9780` | setter: compares `+0x154`, stores value at `+0x12e` | I |
| `0x70007d98b0` | setter: float arg scaled with 0.5/16.0 versus byte `+0x1d3` | I |
| `0x70007d99f0` | setter: float arg scaled with 0.5/16.0 versus byte `+0x1d4` | I |
| `0x70007d9b30` | setter: compares `+0x158`, stores value at `+0x132` | I |
| `0x70007d9c70` | setter: byte `+0x1d5` versus truncated float product | I |
| `0x70007d9d90` | setter: byte `+0x1d6` versus truncated float product | I |
| `0x70007d9eb0` | setter: compares `+0x15c`, stores value at `+0x136` | I |
| `0x70007d9fe0` | setter: float arg converted (16.0) versus field `+0x1ac` | I |
| `0x70007da100` | reads pointer field `+0x88` into `x1`, returns found flag | I |
| `0x70007da124` | reads pointer field `+0x90` into `x1`, returns found flag | I |
| `0x70007da148` | indexed getter: 16-bit array at `+0x90`, count `+0x1d2` | I |
| `0x70007da184` | reads pointer field `+0x98` into `x1`, returns found flag | I |
| `0x70007da1a8` | reads pointer field `+0xa0` into `x1`, returns found flag | I |
| `0x70007da1cc` | reads pointer field `+0xa8` into `x1`, returns found flag | I |
| `0x70007da1f0` | reads pointer field `+0xb0` into `x1`, returns found flag | I |
| `0x70007da214` | reads pointer field `+0xb8` into `x1`, returns found flag | I |
| `0x70007da238` | reads pointer field `+0xc0` into `x1`, returns found flag | I |
| `0x70007da25c` | reads pointer field `+0xc8` into `x1`, returns found flag | I |
| `0x70007da280` | reads pointer field `+0xc8` into `x1`, returns found flag | I |
| `0x70007da2a4` | reads pointer field `+0xd0` into `x1`, returns found flag | I |
| `0x70007da2c8` | reads pointer field `+0xd0` into `x1`, returns found flag | I |
| `0x70007da2ec` | reads pointer field `+0xd8` into `x1`, returns found flag | I |
| `0x70007da310` | reads pointer field `+0xe0` into `x1`, returns found flag | I |
| `0x70007da334` | reads pointer field `+0xe8` into `x1`, returns found flag | I |
| `0x70007da358` | reads pointer field `+0xf0` into `x1`, returns found flag | I |
| `0x70007da37c` | reads pointer field `+0xf8` into `x1`, returns found flag | I |
| `0x70007da3a0` | reads pointer field `+0x100` into `x1`, returns found flag | I |
| `0x70007da3c4` | reads pointer field `+0x108` into `x1`, returns found flag | I |
| `0x70007da3e8` | reads pointer field `+0x110` into `x1`, returns found flag | I |
| `0x70007da40c` | reads pointer field `+0x118` into `x1`, returns found flag | I |
| `0x70007da430` | reads pointer field `+0x120` into `x1`, returns found flag | I |
| `0x70007da454` | reads pointer field `+0x128` into `x1`, returns found flag | I |
| `0x70007da478` | reads pointer field `+0x130` into `x1`, returns found flag | I |
| `0x70007da49c` | reads pointer field `+0x138` into `x1`, returns found flag | I |
| `0x70007da4c0` | setter: abs(`x1`) at `+0x1c2`, sign into `+0x1d8` bit 55 | I |
| `0x70007da4e0` | getter: signed `LD16[x0+0x1c2]`, sign bit from `+0x1de` | I |
| `0x70007da4f4` | setter: sign-extended `x1` into byte `+0x1ca`, bit 56 | I |
| `0x70007da518` | getter: signed `LD8[x0+0x1ca]` using `+0x1df` bit 0 | I |
| `0x70007da52c` | reads pointer field `+0x140` into `x1`, returns found flag | I |
| `0x70007da550` | reads pointer field `+0x40` into `x1`, returns found flag | I |
| `0x70007da574` | reads pointer field `+0x0` into `x1`, returns found flag | I |
| `0x70007da598` | reads pointer field `+0x8` into `x1`, returns found flag | I |
| `0x70007da5bc` | reads pointer field `+0x10` into `x1`, returns found flag | I |
| `0x70007da5e0` | reads pointer field `+0x0` into `x1`, returns found flag | I |
| `0x70007da604` | getter: copies `LD64[x8]` and `LD16[x8+8]` into `x2` | I |
| `0x70007da640` | reads pointer field `+0x0` into `x1`, returns found flag | I |
| `0x70007da664` | reads pointer field `+0x8` into `x1`, returns found flag | I |
| `0x70007da688` | reads pointer field `+0x0` into `x1`, returns found flag | I |
| `0x70007da6ac` | reads pointer field `+0x8` into `x1`, returns found flag | I |
| `0x70007da6d0` | scans list at `+0x0` for a matching 16-bit id | I |
| `0x70007da734` | bounded forward scan advancing *`x1`, returns found flag | I |
| `0x70007da830` | frees object: tag byte `+0xb` checked against `0x3d` | I |
| `0x70007da858` | returns 1 when the byte at `+0xb` equals 15, otherwise 0 | I |
| `0x70007da868` | empty function, 5 lines: prologue and return only; three UI and texture callers | I |
| `0x70007da86c` | vtable slot 2: appends one element copied from `x2+0x10` through `f_7000896410`, returning a status | I |
| `0x70007da8bc` | empty function, 5 lines: prologue and return only (vtable `0x700218e610` slot 3) | I |
| `0x70007da8c0` | empty function, 5 lines: prologue and return only; three callers in the `0x7000897`... tree code | I |
| `0x70007da8c4` | vtable slot 1 deleting destructor: tail-call to free | I |
| `0x70007da8d0` | constructor: `f_700058e8e0`, `f_70018a38a0` guard, `f_70008b84b0` | I |
| `0x70007daa50` | reads pointer field `+0x10` into `x1`, returns found flag | I |
| `0x70007daa74` | vtable init: loads `+0x930` table, tail `f_70007daccc` | I |
| `0x70007daaf0` | deleting destructor: calls `f_70007daa74` then frees | C |
| `0x70007dab20` | vtable slot 2: walks the container at `+0x20` calling `f_70008b84b0` and `f_7000011b50` for each 8-byte id | I |
| `0x70007dabe8` | unreachable trap stub, 1 `rt_udf` site; 6 lines, vtable `0x700218e650` slot 3 | I |
| `0x70007dabf0` | vtable slot 4: same container walk as slot 2 but keyed by the dword at `+0x0` | I |
| `0x70007dacc4` | returns the constant 1 (vtable `0x700218e650` slot 5) | I |
| `0x70007daccc` | recursive teardown of a tree, then tail `f_7000df0950` | I |
| `0x70007dad10` | tail-call thunk into the "SEMIDRKGRY" colour-table builder `f_70007dad20` | C |
| `0x70007dad20` | vtable slot 240: fills the six-entry colour palette (`GOLD`, `WHITE`, `BLACK`, `ORIGINAL`,... | C |
| `0x70007db734` | initialises via `f_7000df0dd4` with zero arguments | I |
| `0x70007db7b0` | folds a string to a lowercase hash via tolower | C |
| `0x70007db7f4` | lookup: `f_70007dc550` compare then `f_70007dc660` at `+0x20` | I |
| `0x70007db878` | lookup: `f_70007dc550` then `f_70007dc900` on `+0x20` key | I |
| `0x70007db8c0` | node init: zeroes fields, links `x8` at `+0x0` and `x1` | I |
| `0x70007db8e0` | iterates list at `+0x20` destroying entries via `f_70007dc9cc` | I |
| `0x70007db9e0` | container insert/rebalance using `f_70007dcb30` and `f_70007dcf40` | I |
| `0x70007dbcc0` | walks tree at `+0x8` comparing keys, calls `f_70007dd5c0` | I |
| `0x70007dbe00` | guarded by `f_70018a38a0`, then scans list at `+0x20` | I |
| `0x70007dbea0` | container lookup by key, returns value pointer through `x2` | I |
| `0x70007dbf20` | `f_70018a38a0` guard, clears *`x19`, returns found flag | I |
| `0x70007dbfd0` | `f_70018a38a0` guard wrapper around `f_70007dc020` | I |
| `0x70007dc020` | `f_70018a38a0` guard, `f_70000571c0`, allocate `f_7000888a48` | I |
| `0x70007dc2b8` | empty function, 5 lines: prologue and return only (two UI callers) | I |
| `0x70007dc2bc` | `f_70018a38a0` guard wrapper calling `f_70007dc310` | I |
| `0x70007dc310` | `f_70018a38a0` guard, then `f_70007dc020` and `f_70007dcc40` | I |
| `0x70007dc550` | compares a string key with memcmp over its bytes | C |
| `0x70007dc660` | key compare by memcmp then insert via `f_70007dc7e4` | C |
| `0x70007dc7e4` | shifts string bytes with memmove, then `f_70007dc8e0` basic_string | C |
| `0x70007dc8e0` | `std::string` length_error path at `+0x73b`: throws through `f_700000e650` labelled "`basic_string`" | C |
| `0x70007dc900` | destroys list entries at `+0x8` with alloc-free pair | I |
| `0x70007dc9cc` | recursive node destructor freeing both children | I |
| `0x70007dca30` | iterates container from `LD64[x0+0x0]` calling `f_70007dcad0` | I |
| `0x70007dcad0` | recursive node free via `f_7000888a4c` | I |
| `0x70007dcb30` | finds position by 64-bit key before allocating | I |
| `0x70007dcc40` | finds position by 32-bit key before allocating | I |
| `0x70007dcd50` | erases/rebuilds nodes, calls `f_70007dd200` and `f_70007dcad0` | I |
| `0x70007dcf40` | container cleanup: `f_70007dd020` then frees remaining nodes | I |
| `0x70007dd020` | key compare on `+0x20` then erase, calls `f_700000e650` | I |
| `0x70007dd1e8` | `std::vector` length_error path at `+0x4c0` through `f_700000e650` | C |
| `0x70007dd200` | large container rebuild with alloc/free pair | I |
| `0x70007dd5c0` | searches tree by 64-bit key comparing `LD64[x11+0x20]` | I |
| `0x70007dd6ac` | stores `+0x9e8+0x10` at `+0x0`, count 1, second at `+0x10` | I |
| `0x70007dd718` | constructor: `f_70007e0894`, `f_70007db8c0`, zeroes `+0x30`/`+0x48`/`+0x60` | I |
| `0x70007dd7fc` | allocates a `0x98`-byte object with operator new and initialises | C |
| `0x70007dd940` | object init: pointer table from `+0xa00`, calls `f_70007db8e0` | I |
| `0x70007ddaa0` | range on `+0xe0`, `f_70015411f0`, tail `f_70007dd940` at `-0x20` | I |
| `0x70007ddb9c` | vtable slot 0 thunk: adjusts `x0` by `-0x20` and tail-calls the real destructor `f_70007dd940` | I |
| `0x70007ddba4` | deleting destructor: `f_70007dd940` then frees | C |
| `0x70007ddbc8` | deleting destructor for subobject at `-0x20` | C |
| `0x70007ddbf0` | constructs object via `f_70007dd718` and `f_70007dd940` | I |
| `0x70007dde70` | vtable slot 3: iterates the linked list at `+0x10` and calls a virtual on each node (3 indirect sites) | I |
| `0x70007ddf00` | builds a player-card widget, forwards to `f_70007db9e0` | I |
| `0x70007de220` | vtable slot 2: the same `+0x10` list walk with a different virtual entry point | I |
| `0x70007de2b0` | vtable slot 2: tail-calls `f_70007db9e0` on the sub-object at `+0x88` | I |
| `0x70007de2b8` | vtable slot 3: tail-calls `f_70007dbcc0` on the sub-object at `+0x88` | I |
| `0x70007de2c0` | releases reference-counted object at `+0xf8` | I |
| `0x70007de320` | list operation at `+0xe0` with `f_70007dfd7c` and `f_70015411f0` | I |
| `0x70007de3f0` | list insert/erase at `+0xe0` calling `f_70007e0400` | I |
| `0x70007de56c` | `f_70018a38a0` guard, copies stack value, calls `f_70007de5b0` | I |
| `0x70007de5b0` | iterates [`+0x28`,`+0x30`) with `f_70007e09c0` and `f_70007e12c0` | I |
| `0x70007de6a8` | forwards to `f_70007e1280` when `+0x8` pointer set | I |
| `0x70007de6c0` | searches map at `+0xd0` by 32-bit key, returns `+0x28` | I |
| `0x70007de710` | map lookup/insert at `+0xd0` with alloc-free pair | I |
| `0x70007de810` | virtual method: `f_70018a38a0` guard, `f_70007ddbf0`, tail-calls self `-0x20` | I |
| `0x70007deb00` | vtable slot 3 thunk: shifts `x0` by `-0x20` then tails `f_70007de810` | I |
| `0x70007deb10` | virtual method: alloc-free pair with `f_70007e0bc0` and `f_70007e0d10` | I |
| `0x70007ded98` | vtable slot 2 thunk: shifts `x0` by `-0x20` then tails `f_70007deb10` | I |
| `0x70007deda0` | vtable slot 5: looks up the key at `x1` in the std-style hash table at `+0x90` and returns the node p... | I |
| `0x70007dee00` | virtual method: reads `+0x90`, calls `f_7000876790` and `f_70007def60` | I |
| `0x70007def60` | large setup reading `+0xa10`, calls `f_70007de5b0` and `f_70007de3f0` | I |
| `0x70007df180` | virtual method mirroring `f_70007dee00` with `f_70007def60` | I |
| `0x70007df2dc` | builds stack key then map calls `f_70007e30b0`/`f_70007dc2bc` | I |
| `0x70007df44c` | calls `f_70007e30b0` then `f_70007dbfd0` or `rt_dispatch` | I |
| `0x70007df4cc` | empty function, 5 lines: prologue and return only; 265 callers, the busiest stub in this batch | I |
| `0x70007df4d0` | empty function, 5 lines: prologue and return only; sibling of the slot 6 stub with 267 callers | I |
| `0x70007df4d4` | vtable slot 8: forwards through the virtual at vtable`+0x48` via `rt_dispatch` | I |
| `0x70007df500` | calls `f_70007e30b0` with out-param, returns `+0x28` | I |
| `0x70007df5a0` | calls `f_70007e30b0` then `f_70007de710` and `f_70007e0600` | I |
| `0x70007df670` | calls `f_70007e30b0` then `f_70007de710`, returns `+0x7a8` | I |
| `0x70007df6bc` | forwards to the handler at [`[x0+0x90]+0xf8`]`+0x18` unless `x1` == -1 (musttail `rt_dispatch`) | I |
| `0x70007df6e0` | vtable slot 10: stores the name pointer at `+0x7b8` with a null second word into the pair at `x8` | I |
| `0x70007df6f8` | global getter: `f_70007e30b0` then `+0x88`, flag gated | I |
| `0x70007df734` | deleting destructor: `f_70007e10f0` then frees | C |
| `0x70007df758` | returns the `std::string` data pointer: `+0x69` when the short flag at `+0x68` is set, else the heap po... | I |
| `0x70007df770` | vtable slot 1 deleting destructor: tail-call to free | I |
| `0x70007df774` | returns the constant 1 (vtable `0x700218e7b8` slot 4) | I |
| `0x70007df77c` | returns the constant 0 (vtable `0x700218e7b8` slot 5) | I |
| `0x70007df784` | stores pointers from `+0x9e8`/`+0x9f0` offsets `+0x10` | I |
| `0x70007df7bc` | stores the `+0x10`-offset pointers from `+0x9e8` and `+0x9f0` into `x0` and tails `f_70008b8514` | I |
| `0x70007df810` | writes the string object at `+0x818` into `x0`, then dispatches the virtual at `+0x8` on the pointer at... | I |
| `0x70007df838` | destructor tail: dispatches the virtual at `+0x8` on the object at `x0+0x8`, then frees | I |
| `0x70007df87c` | sibling destructor tail: same virtual dispatch then free, using the `+0x9f0` table | I |
| `0x70007df8c0` | recursive tree destructor freeing both children | I |
| `0x70007df948` | recursive two-child tree destructor, alloc-free pair per node | I |
| `0x70007df9a4` | recursively frees both children of a tree node | I |
| `0x70007dfa00` | recursively frees both children of a tree node | I |
| `0x70007dfa5c` | recursively frees both children of a tree node | I |
| `0x70007dfac0` | walks the list at `x0` calling `f_70007dfd7c` per node | I |
| `0x70007dfb60` | looks up a 32-bit key in a hash container | I |
| `0x70007dfc70` | looks up a 32-bit key in a hash container | I |
| `0x70007dfd7c` | recursively frees tree nodes, calling `f_70015410b4` per node | I |
| `0x70007dfe00` | compares two keys then finds or inserts via `f_70007dff10` | I |
| `0x70007dff10` | walks the tree comparing strings with memcmp | C |
| `0x70007e0314` | stores a memmove-copied string key, throwing on overflow | C |
| `0x70007e0400` | erases map entries and releases the storage at `+0x4c0` | I |
| `0x70007e05e4` | `std::vector` length_error throw at `+0x4c0` (12 lines, 2 trap sites) | C |
| `0x70007e0600` | looks up a 32-bit key in a hash container | I |
| `0x70007e0710` | destroys the vector at `x0` and its `+0x4c0` storage | I |
| `0x70007e0880` | `std::vector` length_error throw at `+0x4c0`, then tails `f_70007e0894` | C |
| `0x70007e0894` | builds a node with vtable from `+0xa20` and owner back-pointer | I |
| `0x70007e08c0` | destroys a node, clearing the child slot at `+0x8` | I |
| `0x70007e0978` | destructor: calls `f_70007e08c0` then frees the object | C |
| `0x70007e099c` | reads the pointer at `+0x8` and returns whether set | I |
| `0x70007e09c0` | reads the pointer at `+0x10` and returns whether set | I |
| `0x70007e09f0` | builds a stack temporary and forwards to `f_70007e0bc0` | I |
| `0x70007e0bc0` | registers entries into the lookup table via `f_70007e0e20` | I |
| `0x70007e0d10` | scans the vector for the element pointer `x8` | I |
| `0x70007e0d90` | scans the vector for the element pointer `x8` | I |
| `0x70007e0e0c` | tail-forwards the field at `+0x8` to `f_70007e2cb0` | I |
| `0x70007e0e14` | empty function, 5 lines: prologue and return only (vtable `0x700218e838` slot 2) | I |
| `0x70007e0e18` | unreachable trap stub, 1 `rt_udf` site; 6 lines, vtable `0x700218e838` slot 3 | I |
| `0x70007e0e20` | destroys the vector of nodes via `f_70007e0f90` | I |
| `0x70007e0f90` | zero-initialises node fields from `+0x10` through `+0x88` | I |
| `0x70007e0fe4` | resets the node and copies a string in | C |
| `0x70007e10f0` | constructs the widget with vtable from `+0xa28` and subtree `+0x20` | I |
| `0x70007e125c` | destructor: calls `f_70007e10f0` then frees the object | C |
| `0x70007e1280` | builds a stack key at `x29+0x1c` and calls `f_70007e12c0` | I |
| `0x70007e12c0` | looks up by the 32-bit id at `+0x80`, calls `f_70007e1490` | I |
| `0x70007e1490` | walks a vector calling `f_70007e0e20` per element | I |
| `0x70007e1620` | lowercases a string and compares it with stored keys | C |
| `0x70007e1790` | walks the tree comparing keys case-insensitively | C |
| `0x70007e1b34` | compares string keys then inserts via `f_70007e32d0` | C |
| `0x70007e1cd4` | allocates strlen`+0x10` bytes and builds the key string | C |
| `0x70007e1de0` | lowercases the key then calls `f_70007e1b34` | C |
| `0x70007e1ee0` | searches the list at `+0x40` for a matching 32-bit id | I |
| `0x70007e1f60` | resets the vector at `+0x20` and stores `x1` at `+0x90` | I |
| `0x70007e1fe8` | inserts a string entry and grows the table via `f_70007e21d0` | C |
| `0x70007e21d0` | string refresh: measures with strlen, shifts text with memmove and re-emits labels through f_7000... | I |
| `0x70007e2550` | updates the entry from `f_70007e21d0` with a copied string | C |
| `0x70007e2730` | recursively walks tree nodes calling `f_70007e3440` | I |
| `0x70007e2a30` | walks the vector at `+0x8` calling `f_70007e3550` | I |
| `0x70007e2cb0` | walks the map at `+0x40` forwarding pairs to `f_70007e1490` | I |
| `0x70007e30a8` | empty function, 5 lines: prologue and return only (vtable `0x700218e868` slot 2) | I |
| `0x70007e30ac` | empty function, 5 lines: prologue and return only (vtable `0x700218e868` slot 3) | I |
| `0x70007e30b0` | reads the pointer at `+0x90` and returns whether set | I |
| `0x70007e30d4` | returns the constant 0 (vtable `0x700218e868` slot 5) | I |
| `0x70007e30dc` | recursively frees both children of a tree node | I |
| `0x70007e3138` | recursively walks nodes, resetting each entry | I |
| `0x70007e31c0` | looks up a 32-bit key in a hash container | I |
| `0x70007e32d0` | assigns a string key with memmove and a length check | C |
| `0x70007e3440` | looks up a 32-bit key in a hash container | I |
| `0x70007e3550` | searches a hash bucket chain for a matching key | I |
| `0x70007e3640` | walks the hashtable at `+0x18` dispatching to `f_70007e40b0` | I |
| `0x70007e3830` | formats and stores a "`content`" string with sprintf, sized by strlen, through the `f_7000a63b28` a... | C |
| `0x70007e3ef0` | validates a non-empty string and compares its length | C |
| `0x70007e3fc0` | decodes the short/long string flag and compares | I |
| `0x70007e40b0` | compares records by the 32-bit field at `+0x1c` | C |
| `0x70007e4580` | comparator: returns the difference of the dwords at `+0x1c` of `x0` and `x1` | I |
| `0x70007e4590` | constructs a table entry at `+0x30` with vtable from `+0xa38` | I |
| `0x70007e4718` | destructor: calls `f_70007e4590` then tail `f_70008b8514` | I |
| `0x70007e4740` | parses a key string with strchr, strncpy and atoi | C |
| `0x70007e4914` | forwards the record at `+0x38` to `f_70007e6220` | I |
| `0x70007e4970` | formats the key with vsprintf then parses via `f_70007e4740` | C |
| `0x70007e4a98` | formats a key with vsprintf and parses it with atoi | C |
| `0x70007e4b94` | formats a key with vsprintf and parses it with atoi | C |
| `0x70007e4c90` | formats a key with vsprintf and parses it with atof | C |
| `0x70007e4d98` | formats and appends a named entry to the string buffer | C |
| `0x70007e5090` | looks up the 32-bit id at `+0x18` and stores the record | I |
| `0x70007e5130` | finds the record with the matching 32-bit id | I |
| `0x70007e5188` | formats a key with vsprintf then parses via `f_70007e4740` | C |
| `0x70007e5278` | forwards the call to `f_70007e52a0` | I |
| `0x70007e52a0` | evaluates an expression via the df0 calls then `f_70007e5cf0` | I |
| `0x70007e5688` | formats and parses an integer key | C |
| `0x70007e5784` | formats and parses a float key with atof | C |
| `0x70007e5890` | looks up a 64-bit key in a hash container | I |
| `0x70007e59a0` | recursively frees the nodes of a tree | I |
| `0x70007e5a70` | destroys the vector at `x0` via `f_70007e5be0` | I |
| `0x70007e5be0` | `std::vector` length_error throw at `+0x4c0` (13 lines, 3 trap sites) | C |
| `0x70007e5c00` | searches the hash chain for a matching 64-bit key | I |
| `0x70007e5cf0` | looks up a 32-bit key then tails `f_70018a38a0` at `+0x2ec` | I |
| `0x70007e5e00` | vtable slot 241: registers "`vcount`", "`to_str`" and "`str_len`" (`+0x5b1`, `+0xcbe`, `+0x2ec`) via f_... | C |
| `0x70007e5e4c` | inserts a string entry, memmove then `f_70007db7f4` | C |
| `0x70007e5f70` | constructs an entry at `+0x10` with vtable from `+0xa30` | I |
| `0x70007e6034` | destructor: calls `f_70007e5f70` then tail `f_70008b8514` | I |
| `0x70007e6058` | appends a string and stores the new length at `+0x30` | C |
| `0x70007e6138` | appends a string and stores the 32-bit length at `+0x30` | C |
| `0x70007e6220` | checks the element count at `+0x30` against 1 | I |
| `0x70007e6268` | converts the float pair at `x1+0x10` into the field `+0x24` | I |
| `0x70007e62d4` | returns the uint16 at `+0x1e` of the entry selected by `+0x790` | I |
| `0x70007e6320` | decodes the 6-bit type at `+0x26` into `x1` | I |
| `0x70007e6424` | builds a float from the tables at `+0x788` then tails `f_70007e8e38` | I |
| `0x70007e65dc` | tail-call thunk into `f_70007e8e38` (the null check lives in the caller) | I |
| `0x70007e65e0` | multiplies `x8` by the factor at `+0x10`, zero when unset | I |
| `0x70007e6610` | converts a value using the inverse of the `+0x10` scale | I |
| `0x70007e6640` | combines two table lookups via `f_70007e67fc` | I |
| `0x70007e67fc` | builds a float vector from the tables at `+0x788` | I |
| `0x70007e6acc` | scales a float by the factor at `+0x10` when set | I |
| `0x70007e6b08` | computes a ratio using the `+0x10` scale | I |
| `0x70007e6b44` | looks up the table at `+0x788` then tails `f_70007e8e38` | I |
| `0x70007e6c38` | builds a value from the tables and stores it at `+0xc` | I |
| `0x70007e6df0` | scales a float by the factor at `+0x14` when set | I |
| `0x70007e6e20` | computes a ratio using the `+0x14` scale | I |
| `0x70007e6e50` | combines two `+0x14` table lookups via `f_70007e700c` | I |
| `0x70007e700c` | builds a float vector from the tables at `+0x788` | I |
| `0x70007e72dc` | scales a float by the factor at `+0x14` when set | I |
| `0x70007e7318` | converts a value using the inverse of the `+0x14` scale | I |
| `0x70007e7354` | looks up the table at `+0x788` then tails `f_70007e8e38` | I |
| `0x70007e7448` | looks up the global table entry at `+0x4294` | I |
| `0x70007e7514` | looks up the global table then calls `f_70011ae408` | I |
| `0x70007e75f8` | tests the flag byte at `+0x42a4` after `f_700088a828` | I |
| `0x70007e7650` | reads the `+0xd98` singleton and the 16-bit field at `+0x2a` | I |
| `0x70007e76bc` | scales a value into the target units at `+0x10` | I |
| `0x70007e7708` | adds to the value at `+0x4` and applies the `+0x26` modifier | I |
| `0x70007e7810` | checks the `+0x10` scale then applies the change | I |
| `0x70007e788c` | scales a value into the target units at `+0x14` | I |
| `0x70007e78d8` | checks the `+0x14` scale then applies the change | I |
| `0x70007e7954` | dispatch: loads two vec4s from `+0x10`, tests the byte at `+0x792` and tails `f_7000870310` or `f_700087`... | I |
| `0x70007e7aa0` | large float layout computation ending in `f_70007e8310` | I |
| `0x70007e8310` | compares computed values then calls `f_70007e87d0` | I |
| `0x70007e8638` | evaluates the `+0x10` and `+0x14` pair, tails `f_700086ff20` | I |
| `0x70007e8704` | maps the 6-bit type at `+0x26` (1..`0x25`) through the `+0xc3c` table, tail-calling `f_700086ff20` or f_7... | I |
| `0x70007e87d0` | fills an output record with interpolated table values | I |
| `0x70007e8e38` | same type dispatch through the `+0xc62` jump table, tail-calling `f_70008706d0` or `f_700087098c` | I |
| `0x70007e8f04` | null-checking thunk: tail-calls `f_70007e8e38` when `x0` is non-null | I |
| `0x70007e8f10` | tests the 6-bit type at `+0x26` against `0x17` | I |
| `0x70007e8fcc` | checks the type at `+0x26` lies in `0x1b`..`0x25` | I |
| `0x70007e9194` | derives a float pair from the counter at `+0x2608` | I |
| `0x70007e9380` | halves the `+0x10`/`+0x14` pair and writes two offsets | I |
| `0x70007e9404` | forwards to `f_70007e9194` then calls `f_70011ad1c0` | I |
| `0x70007e9494` | returns the `+0xd98` entry when the low bit is set | I |
| `0x70007e94e0` | type dispatch that updates the entry via `f_70007ec5dc` | I |
| `0x70007e98f0` | same type dispatch applied to the `+0xccb` variant | I |
| `0x70007e9bd0` | same type dispatch applied to the `+0xcf1` variant | I |
| `0x70007e9eb0` | type range check then evaluates the entry | I |
| `0x70007ea160` | decodes the type then updates the vector-backed values | I |
| `0x70007ea350` | type dispatch for the `+0xd3d` variant via `f_70007ecb90` | I |
| `0x70007ea6c0` | builds a 6-byte result record from the decoded type | I |
| `0x70007eab50` | type check then updates the entry via `f_70007ea160` | I |
| `0x70007eb030` | destroys a vector of 8-byte elements | I |
| `0x70007eb160` | destroys the container at `x29+0x18` via `f_70007eb18c` | I |
| `0x70007eb18c` | initialises the record at `x22` with `f_7000df0e34`, runs the 133-line setup, then tails `f_7000869b8c` | I |
| `0x70007eb350` | forwards the call to `f_70007eb18c` | I |
| `0x70007eb374` | scales a float by the factor at `+0x10` when set | I |
| `0x70007eb3a0` | scales a float by the factor at `+0x14` when set | I |
| `0x70007eb3cc` | `std::vector` length_error throw at `+0x4c0`, then tails `f_70007eb3e0` | C |
| `0x70007eb3e0` | walks 8-byte vector elements applying `f_70007eb550` | I |
| `0x70007eb550` | walks a range of UI data-element records (span `x19`-`x23`) shifting entries and dispatching through... | I |
| `0x70007ec070` | sorts two elements by the float at `+0xc` | I |
| `0x70007ec210` | insertion-sorts a small array using the table at `+0xde0` | I |
| `0x70007ec5a0` | zeroes the two 16-byte fields at `+0x0` and `+0x10` of the object in `x0` (small reset helper) | I |
| `0x70007ec5ac` | clears bit 4 of the flags byte at `+0x56` | I |
| `0x70007ec5dc` | updates a sprite texture when the flag bit is set | I |
| `0x70007ec664` | empty function, 5 lines: prologue and return only; its caller `0x70007e98f0` gets no work | I |
| `0x70007ec668` | empty function, 5 lines: 4-byte body, so the hook called by `0x70007e9bd0` does nothing | I |
| `0x70007ec66c` | empty function, 5 lines: immediate return, no side effect for caller `0x70007e9eb0` | I |
| `0x70007ec670` | resolves the table entry then updates the animation | I |
| `0x70007ec7c0` | loops over `x1` indices calling `f_70011b09b8` | I |
| `0x70007ec918` | sets up the sprite texture and timing from the table | I |
| `0x70007ecb90` | tests flag bit 19 of `+0x26` then adjusts the animation | I |
| `0x70007ecd3c` | empty function, 5 lines: bare return stub reached from `0x70007e8704` | I |
| `0x70007ecd40` | empty function, 5 lines: bare return stub reached from `0x70007e7954` | I |
| `0x70007ecd44` | tails to `f_7000817f38` or `f_7000818080` by type | I |
| `0x70007ecd4c` | null-guarded tail thunk: forwards `x0`/`x3` (low bit masked) to `f_7000817f38` | I |
| `0x70007ecd5c` | null-guarded tail thunk that forwards to `f_7000818010` (no other work) | I |
| `0x70007ecd68` | null-guarded tail thunk that forwards to `f_7000818080` | I |
| `0x70007ecd74` | forwards the `+0x38` entry and `+0x48` offset to `f_70007e9eb0` | I |
| `0x70007ecda0` | resolves table entries then updates via `f_70008a1740` | I |
| `0x70007ecfd0` | large per-frame update walking entries via `f_70007ee220` | I |
| `0x70007edca0` | compares the 16-bit halves and updates via `f_7000818788` | I |
| `0x70007ededc` | forwards to `f_70008187f0` and compares the low byte | I |
| `0x70007edf18` | pushes the geometry at `+0x50` when `+0x64` bit 0 is set | I |
| `0x70007ee028` | reads the uint16 table value then updates the draw data | I |
| `0x70007ee210` | null-guarded tail thunk into `f_7000818b90`; carries one unreachable trap site | I |
| `0x70007ee220` | updates both vectors of the entry at `+0x38` | I |
| `0x70007ee3b0` | destroys a vector of 8-byte elements | I |
| `0x70007ee4e0` | updates one entry addressed by the `+0x48` offset | I |
| `0x70007ee5b0` | destroys a vector of 8-byte elements | I |
| `0x70007ee6e0` | `std::vector` length_error stub: adds `0x4c0` to this and calls the length_error handler `f_700000e650` | C |
| `0x70007ee700` | destroys a vector of 4-byte elements | I |
| `0x70007ee870` | destroys a vector then tails to `f_70008180e8` | I |
| `0x70007ee9e0` | `std::vector` length_error stub on this`+0x4c0`, then tail-calls the `f_70007ee9f4` thunk | C |
| `0x70007ee9f4` | null-guarded tail thunk to `f_7000817f38` with the flag argument masked to bit 0 | I |
| `0x70007eea04` | null-guarded tail thunk to `f_7000818010` | I |
| `0x70007eea10` | null-guarded tail thunk to `f_7000818080` | I |
| `0x70007eea1c` | null-guarded tail thunk into `f_70008180e8`; two trap sites in the body | I |
| `0x70007eea30` | fills a `0x70`-byte result record and tails `f_7000df0950` | I |
| `0x70007eed48` | null-guarded tail thunk to `f_7000818264` | I |
| `0x70007eed54` | null-guarded tail thunk to `f_70008187f0` | I |
| `0x70007eed60` | null-guarded tail thunk to `f_7000818940` | I |
| `0x70007eed6c` | null-guarded tail thunk to `f_7000818a60` | I |
| `0x70007eed78` | null-guarded tail thunk into `f_7000818b90`; three trap sites | I |
| `0x70007eed90` | vtable trampoline (0 callers) that tail-calls the slot-242 `ORIENTATION` getter `f_70007eeda0` | C |
| `0x70007eeda0` | slot-242 field registration: declares `ORIENTATION` with `MIN_VALUE`/`MAX_VALUE`/`CURR_VALUE` at... | C |
| `0x70007eee5c` | reads four property values then applies `f_7000875370` | I |
| `0x70007ef0b0` | reads the properties then applies `f_700087542c` | I |
| `0x70007ef1c8` | reads the properties then stores the result at `+0x8b` | I |
| `0x70007ef328` | resolves the table then dispatches to `f_70007ef550` | I |
| `0x70007ef550` | property lookups then applies `f_70008a1590` | I |
| `0x70007ef67c` | reads properties, computes a value, applies `f_70008746a0` | I |
| `0x70007ef99c` | resolves the entry then hands the sprite to `f_70007f09b8` | I |
| `0x70007efb5c` | large sprite update advancing the keyframe timing | I |
| `0x70007f09b8` | computes sprite timing from the table at `+0x84c` | I |
| `0x70007f0db4` | tests flag bit 19 of `+0x26` then adjusts the sprite | I |
| `0x70007f0f0c` | sets dirty bit 24 when the `+0x26` type words differ | I |
| `0x70007f0f7c` | computes a distance between two records with sqrtf | C |
| `0x70007f1258` | returns zero | I |
| `0x70007f1260` | forwards the call to `f_70007f1284` | I |
| `0x70007f1284` | evaluates an expression via four `f_7000df0` calls | I |
| `0x70007f1380` | recomputes sprite steps and applies `f_7000817f38` | I |
| `0x70007f1470` | recomputes sprite steps and applies `f_7000818010` | I |
| `0x70007f1550` | recomputes sprite steps and applies `f_7000818080` | I |
| `0x70007f161c` | second null-guarded thunk into `f_70008180e8`; two traps, distinct call site from `0x70007eea1c` | I |
| `0x70007f1630` | marks the record dirty and updates it via `f_7000887cc4` | I |
| `0x70007f1930` | reads the `+0x8ac` counter and recurses into `f_70007eab50` | I |
| `0x70007f1ad0` | tests flag bit 19 then updates via `f_70007ea350` | I |
| `0x70007f1be0` | recomputes the entry timing and marks it dirty | I |
| `0x70007f1ca0` | null-guarded thunk to `f_7000818940` (second copy of this getter forwarder) | I |
| `0x70007f1cac` | null-guarded thunk to `f_7000818a60` | I |
| `0x70007f1cb8` | null-guarded thunk to `f_7000818b90` with no trap sites | I |
| `0x70007f1cc4` | computes `x1` minus the flag times the `+0x61` step | I |
| `0x70007f1d04` | advances the sprite frame by the step at `+0x61` | I |
| `0x70007f1df0` | null-guarded thunk to `f_700083ac94` with the flag argument masked to bit 0 | I |
| `0x70007f1e00` | null-guarded thunk to `f_700083addc` | I |
| `0x70007f1e0c` | null-guarded thunk to `f_700083ae78` | I |
| `0x70007f1e18` | null-guarded thunk to `f_700083af1c` | I |
| `0x70007f1e24` | writes bit 19 of `+0x26` from `x1`, saving the old word | I |
| `0x70007f1e9c` | table lookup then a flag update via `f_70007e75f8` | I |
| `0x70007f1f18` | builds a request record then applies `f_70008756a0` | I |
| `0x70007f2294` | empty function, 5 lines: 4-byte return stub called from `0x70007e8704` | I |
| `0x70007f2298` | empty function, 5 lines: 4-byte return stub called from `0x70007e7954` | I |
| `0x70007f229c` | returns zero | I |
| `0x70007f22a4` | resets the sprite state then calls `f_70007f2574` | I |
| `0x70007f2574` | queries the property map then calls `f_70007f3c68` | I |
| `0x70007f2628` | queries the property map then calls `f_700083f0f8` | I |
| `0x70007f26f0` | checks the flags at `+0x35` and updates via `f_70008a2488` | I |
| `0x70007f27e8` | rebuilds the entry unless bit 9 of `+0x35` is set | I |
| `0x70007f2870` | clears `+0x40` and rebuilds via `f_700083daa4` | I |
| `0x70007f2904` | main property update: reads the map and rebuilds the sprite | I |
| `0x70007f2d14` | property update then rebuild via `f_700083f21c` | I |
| `0x70007f2f88` | property lookup then the `f_700083dde4` update | I |
| `0x70007f3178` | sums block positions into four output rectangles | I |
| `0x70007f36e8` | computes the row layout then applies positions via `f_70007e7708` | I |
| `0x70007f3c68` | computes the column layout and applies it via `f_70007f3178` | I |
| `0x70007f4088` | skips when `+0x35` bit 9 is set, else builds via `f_700083f008` | I |
| `0x70007f41a4` | switch on the 6-bit element kind at `+0x26` (values 7..`0x1d`) selecting one of four element handlers | I |
| `0x70007f41e8` | full property rebuild of the sprite via `f_70007fa490` | I |
| `0x70007f4628` | queries the property map and returns 3 | I |
| `0x70007f4674` | queries the property map then stores the result | I |
| `0x70007f46c0` | gets a value into an out slot via `f_70007d5954`, returns 3 | I |
| `0x70007f470c` | looks up an entry via `f_70007d5954` into the slot at `x29+0x18` | I |
| `0x70007f4758` | compares the `f_70007d5954` lookup result, returns 0 or 1 | I |
| `0x70007f47a0` | compares the `f_70007d57fc` lookup result, returns 0 or 1 | I |
| `0x70007f47e8` | queries `f_70007d5954` and returns through saved vector registers | I |
| `0x70007f4838` | queries `f_70007d57fc` and returns through saved vector registers | I |
| `0x70007f4888` | second `f_70007d5954` query wrapper saving vector registers | I |
| `0x70007f48d8` | queries `f_70007d57fc` then zeroes blocks at `+0x100` and `+0x160` | I |
| `0x70007f4930` | zero-caller trampoline that tail-calls the slot-243 `CURRENT_TEMPLATE_INDEX_NZ` getter `f_70007f4940` | C |
| `0x70007f4940` | slot-243 registration: describes `CURRENT_TEMPLATE_INDEX`/TYPE, `CELL_INDEX` and `CURRENT_INDEX`... | C |
| `0x70007f4b2c` | memsets `0x180` bytes at `+0xa98` and resets the list head | I |
| `0x70007f4b6c` | calls `f_70007f26f0` then `f_70007d5b70` on the entry | I |
| `0x70007f4bb4` | calls `f_70007f27e8` then `f_70007d5b70` on the entry | I |
| `0x70007f4bf8` | calls `f_70007f2870` then clears 2 bytes at `+0xc8` | I |
| `0x70007f4c80` | builds an entry view via `f_70007fc080`, compares the `+0xca` count | I |
| `0x70007f4e10` | indexes the entry array with `+0xc8`/`+0xca`, `0xffff` when null | I |
| `0x70007f4ea0` | large UI update calling `f_70007f5520` and `f_70008a1740` | I |
| `0x70007f5520` | element walk calling the `f_70007d5c3c` and `f_70007d5ba0` range helpers | I |
| `0x70007f5720` | computes a position from `+0xd2`/`+0xca` then calls `f_70007f5520` | I |
| `0x70007f5830` | computes a data element's layout from the 32-bit field at `+0xb4` and the 16-bit value at `+0xca`, ca... | I |
| `0x70007f5b80` | very large layout routine calling `f_70007e7650` and `f_70007d5aa8` | I |
| `0x70007f61dc` | returns `+0x9c` float when `+0xd8` bit4 clear, else `f_70007d5aa8` | I |
| `0x70007f6214` | mirror getter reading `+0x98` guarded by `+0xd8` bit4 | I |
| `0x70007f624c` | large update calling `f_70007e9494` and `f_70011b16d4` | I |
| `0x70007f6550` | reads `+0xca` then calls `f_70007f7bc0` and `f_70007f7d70` | I |
| `0x70007f66a0` | reads two element values via `f_70007fb14c` and `f_70007d5aa8` | I |
| `0x70007f6980` | walks entries with the `f_70007d5be4` and `f_700089a370` iterators | I |
| `0x70007f6f50` | large layout blend using `f_70007f7ac0` and a float multiply-subtract | I |
| `0x70007f77bc` | switches on the 2-bit field at `+0xda` then calls `f_70007f7870` | I |
| `0x70007f7870` | reads `f_70007d5aa8` and `f_70007d5a50` values across the `+0xca` entries | I |
| `0x70007f7ac0` | returns the `f_70007f7bc0` or `f_70007f7d70` value, zero when null | I |
| `0x70007f7bc0` | entry getter validating with `f_70008bc9a0`, range from `f_70007d5c3c` | I |
| `0x70007f7d70` | second entry getter using the `f_70007d5c3c` range helpers | I |
| `0x70007f7f20` | dispatches to `f_70007f7bc0` or `f_70007f7d70` on `+0xd8` bit4 | I |
| `0x70007f7f40` | copies an entry range with memmove and the vector helpers | I |
| `0x70007f8170` | walks the `+0xca` entries calling `f_70007d5aa8` and `f_70007d5a50` | I |
| `0x70007f8460` | iterates the vector and calls `f_70007f8590` per element | I |
| `0x70007f8590` | per-element update calling `f_70007fa490` and `f_70007f86e0` | I |
| `0x70007f86e0` | checks the `+0xce` count then calls `f_70007f5720` and `f_70007f6f50` | I |
| `0x70007f87c0` | large update running `f_70007f36e8` then `f_70007e8638` | I |
| `0x70007f8c50` | variant of `f_70007f87c0` using `f_70007f3c68` and `f_70007e62d4` | I |
| `0x70007f9130` | finds or inserts an entry, calls `f_70007fca88` | I |
| `0x70007f9354` | collects entries whose `+0xce` count is non-zero | I |
| `0x70007f9450` | dispatches to `f_70007f9590` after counting the `+0xca` entries | I |
| `0x70007f9590` | large iterator rebuild of the entry list | I |
| `0x70007f9ba0` | inserts an entry through `f_70007d5c60`, calls `f_70007fc610` | I |
| `0x70007f9c50` | walks entries, inserting with `f_70007f9ba0` and `f_70007f9ff4` | I |
| `0x70007f9ff4` | iterator walk ending in a tail call to `f_70007f9c50` | I |
| `0x70007fa220` | 4-way switch on argument `x2` (0..3) through a byte table at `+0xf25`, tailing into `f_70007f9c50` | I |
| `0x70007fa3a4` | tests `+0x35` bit 10 and returns a boolean | I |
| `0x70007fa46c` | returns the `+0xc4`/`+0xc0` ratio, -1.0f when empty | I |
| `0x70007fa490` | computes the element rectangle from `f_70007fa3a4` and `f_70007fa6e0` | I |
| `0x70007fa6e0` | computes an offset from the `+0xc8` count and `+0xca` limit | I |
| `0x70007fa820` | checks `+0x26` bit 19 then calls `f_70007fa490` | I |
| `0x70007fa938` | loads the `+0xc0` float pair, stores `+0xb4`, tail `f_70007f2904` | I |
| `0x70007faa20` | reads `+0xd7` and tail-calls `f_70007f2904` | I |
| `0x70007faae0` | uses the `+0x56` flag, calls `f_70007fab90` then `f_70007fbc10` | I |
| `0x70007fab90` | vector walk calling `f_70007faf9c` per entry | I |
| `0x70007faf9c` | compares its argument with 6 then calls `f_70007f7870` | I |
| `0x70007fb14c` | reads `f_70007d5aa8` and `f_70007d5a50` values, keyed on `+0xd7` | I |
| `0x70007fb310` | returns an `f_70007d5c28` lookup or a `0xffff` sentinel | I |
| `0x70007fb458` | stores the argument on the stack then calls `f_70007fb4a8` | I |
| `0x70007fb484` | thin forwarding wrapper to `f_70007fb4a8` | I |
| `0x70007fb4a8` | builds a list via `f_7000df0e34` and `f_70007fb310`, then `f_70007fbaa0` | I |
| `0x70007fba8c` | `std::vector` length_error stub: this`+0x4c0` then the length_error handler, finishing in `f_70007fbaa0` | C |
| `0x70007fbaa0` | iterates the vector calling `f_70007fbc10` per node | I |
| `0x70007fbc10` | advances a vector node then tail-calls `f_70007fbd28` | I |
| `0x70007fbd14` | `std::vector` length_error stub for a different object; this`+0x4c0` then tail to `f_70007fbd28` | C |
| `0x70007fbd28` | container search over `f_70007d5c60` to `f_70007d5cf0` with `f_7000817f38` | I |
| `0x70007fbe60` | container search using the predicate `f_7000818010` | I |
| `0x70007fbf78` | container search using the predicate `f_7000818080` | I |
| `0x70007fc080` | container search using the predicate `f_70008180e8` | I |
| `0x70007fc140` | clears bit 18 of a 32-bit field, calls `f_70007ea6c0` | I |
| `0x70007fc508` | container search using the predicate `f_7000818264` | I |
| `0x70007fc610` | search keyed on `+0x26`/`+0x2a` with the predicate `f_70008187f0` | I |
| `0x70007fc774` | container search using the predicate `f_7000818940` | I |
| `0x70007fc8f4` | container search using the predicate `f_7000818a60` | I |
| `0x70007fca88` | rebuilds a container, zeroing the blocks at `+0x160` and `+0x1c0` | I |
| `0x70007fcc30` | trampoline for the row-template instance property; tails the slot-244 getter `f_70007fcc40` | C |
| `0x70007fcc40` | slot-244 registration: writes `CURRENT_ROW` / `CURRENT_ROW_TEMPLATE_INSTANCE` field descriptors i... | C |
| `0x70007fd088` | memsets `0x780` bytes at `+0xab0` and resets the list head | I |
| `0x70007fd0c8` | looks up an entry then stores the result at `+0xc4` | I |
| `0x70007fd164` | runs `f_70007f27e8` then `f_70007d5d14` and `f_70007d5f18` | I |
| `0x70007fd1d0` | runs `f_70007f2870` then stores the lookup at `+0xc4` | I |
| `0x70007fd270` | extracts `+0x26` bit 20 and calls `f_7000809820` | I |
| `0x70007fd410` | large layout update keyed on the `+0xf4` count | I |
| `0x70007fda10` | reads float values via `f_70007d5a50` and `f_70007d5e40` | I |
| `0x70007fdd24` | iterates entries calling `f_70007d5dec` and `f_70007d4d00` | I |
| `0x70007fded4` | compares `+0xec` then tail-calls `f_70008056a0` | I |
| `0x70007fdfd8` | per-element update reading the 32-bit field at `+0xc4`, ending in a tail call to `f_70008056a0` | I |
| `0x70007fe1a0` | very large list rebuild with memset and `f_70007e7650` | I |
| `0x70007febc8` | guards on `+0xbc` then reads `+0x14`, else tail `f_70007d5aa8` | I |
| `0x70007febf8` | guards on `+0xb8` then reads `+0x10`, else tail `f_70007d5a50` | I |
| `0x70007fec28` | second large update sharing the `f_70007e9494` and `f_70011b16d4` callees | I |
| `0x70007fef50` | tests `+0x35` bit 10 and compares against `+0xf4` | I |
| `0x70007ff030` | compares an element float to `+0xf4` when `+0x35` bit10 is set | I |
| `0x70007ff150` | predicate combining `+0x35` bit10 with the `f_70007d5dec` result | I |
| `0x70007ff2a0` | finds the entry by `+0xe8` and calls `f_700080d0b0` | I |
| `0x70007ff490` | computes an element value from `+0x26` via `f_70007f22a4` and `f_7000803630` | I |
| `0x70007ff6a0` | huge routine ending in a tail call to `f_70008026f0` | I |

</details>
<details>
<summary><code>0x7000800000</code> to <code>0x700083ffff</code> · 432 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70008000a0` | checks the `+0xe8` count then calls `f_7000801bb0` and `f_70007fded4` | I |
| `0x7000800180` | large layout routine running `f_70007f36e8` then `f_7000809080` | I |
| `0x7000800780` | twin layout routine using `f_70007f3c68` and `f_70007e62d4` | I |
| `0x7000800d90` | finds an element and stores it into the container node | I |
| `0x7000800fc0` | uses the `+0xf4` count and dispatches to `f_7000801100` | I |
| `0x7000801100` | large iterator walk with the `f_700089e010` and `f_70008a254c` helpers | I |
| `0x7000801730` | reads `f_70007d5dec`, `f_70007d5e10` and an `f_70007d5aa8` lookup | I |
| `0x7000801954` | collects entries whose `+0xe8` count is non-zero | I |
| `0x7000801a4c` | inserts an element then calls `f_700080b100` | I |
| `0x7000801b00` | lookup through `f_70007d5dec` into a stack slot | I |
| `0x7000801bb0` | list rebuild ending in a tail call to `f_7000802240` | I |
| `0x70008020b0` | 4-way byte-table dispatch on `x2` (table at `+0xf55`) into the glow/blur row handler `f_7000802240` | I |
| `0x7000802240` | per-element update keyed on `+0xf4`, calls `f_7000802bb4` | I |
| `0x700080251c` | compares `+0xf4` with its argument, returns 0 or 1 | I |
| `0x7000802590` | inserts into the container at `+0x115`, calls `f_7000848d30` | I |
| `0x70008026f0` | large container rebuild using `f_70007d5f40` and `f_70007d6090` | I |
| `0x7000802bb4` | walks elements with the `f_700089e8c4` and `f_70008a254c` helpers | I |
| `0x7000802e20` | vector walk ending in a tail call to `f_700080318c` | I |
| `0x700080318c` | inserts an element or returns zero when a pointer is null | I |
| `0x7000803248` | returns 0 unless enable bit 10 of the 16-bit flags at `+0x35` is set, else runs the element update... | I |
| `0x70008033bc` | returns `+0xec` minus `+0xf2` as a 16-bit difference | I |
| `0x7000803428` | second `+0xec` minus `+0xf2` difference helper | I |
| `0x70008034a4` | compares `+0xf4` with its argument, returns a boolean | I |
| `0x7000803518` | returns the `+0xd0`/`+0xd4` ratio, -1.0f when empty | I |
| `0x7000803540` | checks the `+0x10f` flag then reads an element float | I |
| `0x7000803630` | large layout routine calling `f_7000803d30` and `f_70007d4bb8` | I |
| `0x7000803d30` | vector walk ending in a tail call to `f_7000803e60` | I |
| `0x7000803e60` | appends a new node to the list at `+0x8` | I |
| `0x7000803f80` | runs `f_7000803630` and `f_7000871afc` for one element | I |
| `0x7000804220` | sets `+0xc4` from `+0xcc`/`+0xd4` then calls `f_700080cdc8` | I |
| `0x7000804330` | finds an element by `+0xf4` then calls `f_7000805ec0` | I |
| `0x7000804440` | uses the `+0x82` flag, calls `f_7000802e20` and `f_70007fbc10` | I |
| `0x700080450c` | compares its argument with 6 then calls `f_700080ca6c` | I |
| `0x7000804760` | gathers element values then tail-calls `f_70007f2904` | I |
| `0x70008048b0` | queries `f_70007f46c0` and `f_70007f470c` then tail-calls `f_70007d58f8` | I |
| `0x7000804be0` | null-guarded thunk into `f_70007d58f8` with the flag in `x1` bit 0, returning zero in vector reg 0 | I |
| `0x7000804bf4` | returns the `f_700080ccd0` or `f_70007d57a0` value, zero on null | I |
| `0x7000804c98` | accumulates a float through `f_70007d5aa8` with a multiply-add | I |
| `0x7000804de0` | counts the entries that satisfy `f_70007d5e10` | I |
| `0x7000804ec0` | returns an `f_70007d6610` lookup or a `0xffff` sentinel | I |
| `0x7000804fc4` | stores the argument on the stack then calls `f_7000805014` | I |
| `0x7000804ff0` | thin forwarding wrapper to `f_7000805014` | I |
| `0x7000805014` | builds a list via `f_7000df0e34` with clamped `f_7000804ec0` lookups | I |
| `0x7000805570` | gated by `+0x35` bit10, compares `+0xf4` then `f_70007ff030` | I |
| `0x700080565c` | short-circuits `f_7000805570` and `f_70007ff150` then tail `f_70007ff2a0` | I |
| `0x70008056a0` | container rebuild calling `f_700080c78c`, keyed on `+0xe8` | I |
| `0x70008059b0` | copies an element range with memmove then calls `f_7000806190` | I |
| `0x7000805c10` | reads element values via `f_70007d5dec` and `f_70007d5e10`, returns float | I |
| `0x7000805ec0` | list update ending in a tail call to `f_7000806174` | I |
| `0x7000806160` | `std::vector` length_error stub on this`+0x4c0`, finishing in the `f_7000806174` handler thunk | C |
| `0x7000806174` | shared `std::vector` length_error handler (4 callers): adds `0x4c0` to this and calls `f_700000e650` | C |
| `0x7000806190` | vector walk tail-calling `f_7000806300` | I |
| `0x7000806300` | vector walk tail-calling `f_7000806470` | I |
| `0x7000806470` | container search using the predicate `f_7000817f38` | I |
| `0x70008066fc` | reads node field `+0x0` then forwards to `f_7000817f38` | I |
| `0x70008067c8` | container search through `f_70007d6984` to `f_70007d6aa4` | I |
| `0x7000806a94` | container search using the predicate `f_7000818080` | I |
| `0x7000806d28` | container search using the predicate `f_70008180e8` | I |
| `0x7000806f10` | clears bit 18 of a field then searches with `f_700081810c` | I |
| `0x700080739c` | container search using the predicate `f_7000818264` | I |
| `0x70008076a0` | search keyed on `+0x26`/`+0x2a` with the predicate `f_70008187f0` | I |
| `0x700080793c` | large container walk over `f_70007d6984` to `f_70007d6a5c` | I |
| `0x7000807e64` | container walk then calls `f_70007e8638` | I |
| `0x7000808028` | very large container walk using `f_70007d69f0` and `f_70007d6a14` | I |
| `0x700080873c` | calls `f_70007e6268` then the predicate `f_7000818a60` | I |
| `0x70008089fc` | container search using the predicate `f_7000818b90` | I |
| `0x7000808d24` | resolves node field `+0x8` then forwards to `f_7000818b90` | I |
| `0x7000808e54` | container lookup between `f_70007d69a8` and `f_70007d69cc` calling `f_7000808f00` | I |
| `0x7000808f00` | tests the node at `+0x38`, calls `f_70007ea6c0` | I |
| `0x7000809028` | memsets `0x19c80` bytes at `+0xac8` then resets counters | I |
| `0x7000809080` | container walk using `f_70007d67b8` and `f_70007d6894` | I |
| `0x70008092a8` | reads node field `+0x0` then forwards to `f_7000817f38` | I |
| `0x7000809380` | container walk over the `f_70007d67b8` range | I |
| `0x70008095d0` | container walk with the predicate `f_7000818080` | I |
| `0x7000809820` | container walk with the predicate `f_70008180e8` | I |
| `0x7000809a60` | clears bit 18 then walks with `f_700081810c` | I |
| `0x7000809eb0` | very large element update calling `f_700080a6d0` and `f_700080a5ec` | I |
| `0x700080a5ec` | compares the `+0x7c` byte then inserts via `f_70007d4d00` | I |
| `0x700080a6d0` | memsets state and sets the flags at `+0x3b0` and `+0x410` | I |
| `0x700080aa2c` | list routine sharing the `f_70007e9494` and `f_70011b1024` callees | I |
| `0x700080ad4c` | calls `f_700080aa2c` then the predicate `f_7000818264` | I |
| `0x700080ae34` | second variant calling `f_700080aa2c` then `f_7000818264` | I |
| `0x700080af20` | third variant calling `f_700080aa2c` then `f_7000818264` | I |
| `0x700080b008` | fourth variant calling `f_700080aa2c` then `f_7000818264` | I |
| `0x700080b100` | search keyed on `+0x26`/`+0x2a` with the predicate `f_70008187f0` | I |
| `0x700080b330` | large container walk with float multiply comparisons | I |
| `0x700080b774` | container work then calls `f_70007e8638` | I |
| `0x700080b940` | large container walk calling `f_70007e62d4` | I |
| `0x700080be9c` | calls `f_70007e6268` then the predicate `f_7000818a60` | I |
| `0x700080c160` | container walk calling `f_70008089fc` and `f_7000818b90` | I |
| `0x700080c3ac` | resolves node field `+0x8` then forwards to `f_7000818b90` | I |
| `0x700080c4e0` | returns an `f_70007d6970` lookup or a `0xffff` sentinel | I |
| `0x700080c610` | iterator walk calling `f_7000808e54` and `f_70007d6850` | I |
| `0x700080c78c` | element update keyed on the 32-bit field at `+0x64`, calling `f_70007f46c0`/`f_700080c960` and rebuildi... | I |
| `0x700080c960` | checks the `+0x83` flag then reads the `f_70007febf8` value | I |
| `0x700080ca6c` | returns the `+0x70`/`+0x74` ratio, -1.0f when empty | I |
| `0x700080ca90` | validates `x6` then calls `f_700080a5ec` and `f_70007f2904` | I |
| `0x700080ccd0` | returns the `f_70007d6800` value, zero when null | I |
| `0x700080cdc8` | stores `+0x64` and compares `+0x74`, tail `f_700080c960` | I |
| `0x700080ce10` | masks the `+0x35` low nibble then calls `f_700080ca90` | I |
| `0x700080ce7c` | clears `+0x70` and `+0x68`, stores `+0x64` | I |
| `0x700080cea0` | reads `+0x70` and calls `f_700080a5ec` and `f_70007d6800` | I |
| `0x700080cfe0` | chains `f_700080cea0`, `f_700080ca90` and `f_700080c960` | I |
| `0x700080d0b0` | reads the `+0x83` flag then returns the `f_70007d6850` value | I |
| `0x700080d168` | compares `+0x82` bytes when the `+0x86` bit0 flag is set | I |
| `0x700080d1b0` | zero-initializes an array of `0x420`-byte records starting at `[x8+0xac8]` (vtable slot 245) | I |
| `0x700080d214` | fetches the glow/blur sprite gradient (string at `x1+0x275`) and stores it in the `+0xae0` effect slot | C |
| `0x700080d300` | recurses into the child at `+0x30` using offset `+0x48` | I |
| `0x700080d324` | runs `f_70007ea6c0` and `f_70007e75f8` on the element | I |
| `0x700080d3d8` | very large update building float vectors at `+0x20`/`+0x28` | I |
| `0x700080da18` | builds the rotated glow/blur quad with cosf/sinf and writes the two vertex pairs at `+0x20` and `+0x28` | C |
| `0x700080e398` | creates a temporary blur render target via `f_70008102dc` | C |
| `0x700080e888` | large GPU blur pass calling `f_70011adbbc` and `f_70011ada68` | I |
| `0x700080ef14` | reads `+0x40` and fetches a texture through `f_70008a2370` | I |
| `0x700080efcc` | rebases the `+0x40` pointer from absolute to relative | I |
| `0x700080f020` | advances `+0x40` by `x1` and recurses into the child | I |
| `0x700080f054` | checks `+0x26` bit 19 then calls `f_70007ea350` | I |
| `0x700080f200` | update routine calling `f_70007d7500`, `f_70007d6d68`, `f_70007e6320` | I |
| `0x700080f370` | spills v8-v15 then calls six element helpers | I |
| `0x700080f560` | reads pointer at `+0x30` and calls two helpers | I |
| `0x700080f618` | loads float `+0x14`, scales by 0.125, converts to int | I |
| `0x700080f6ac` | creates the offscreen UI render target named by the format "`UIOffscreenRT_%d_%d`" for a width/he... | C |
| `0x700080f85c` | calls three b8 helpers then compares counter with 2 | I |
| `0x700080f89c` | sets up the UI effect camera (`uiElementEffect::s_pEffectCamera`) and its... | C |
| `0x700080fd44` | clears local, calls `f_70007d7a94`, returns boolean | I |
| `0x700080fdb4` | packs three bytes into a 32-bit colour word | I |
| `0x700080feb0` | tests bit returned by `f_70007d7a94` then calls `f_70008bc630` | I |
| `0x700080ff2c` | tests `f_70007d7b70` bit then calls `f_70008bc7b0` | I |
| `0x700080ffa8` | builds offscreen render target through `f_700080f6ac` | C |
| `0x70008100bc` | returns 1 when two 64-bit values are equal | I |
| `0x700081017c` | loads pointer at `+0xd98` and calls `f_70011ad110` | I |
| `0x7000810234` | tests float at `+0x27c8`, calls `f_70011ac780` when nonzero | I |
| `0x7000810284` | checks `+0xd98` and `+0xb00`, calls `f_7001c1fb20` at `+0x8c8` | I |
| `0x70008102dc` | allocates the temporary blur render target "`UITempBlurRT_%d_%d`" and runs the blur pass (13 indi... | C |
| `0x7000810a38` | large element update calling six UI helpers | I |
| `0x7000810df0` | reads `+0x38`, calls `f_700080f618` and `f_70008b8a24` | I |
| `0x7000810eec` | frees the pointer at `+0x8` when it is non-zero | C |
| `0x7000810f24` | prepares the "`UIEffectSpriteRT`" render texture: passes this`+0xa10` to `f_7000875588` and sizes it... | C |
| `0x7000810ff8` | reads flag byte `+0x3b`, binds texture via `f_70008a2370` | C |
| `0x70008110b4` | tests bit 4 of byte `+0x3b`, calls `f_700087542c` | I |
| `0x7000811118` | tests bit 4 of `+0x3b`, calls `f_7000875430` | I |
| `0x7000811180` | clears stack slot, tests bit 4, calls `f_70008755c0` | I |
| `0x70008111cc` | stores `x1`, calls three helpers, dispatches through vtable`+0x70` | I |
| `0x7000811248` | draws the element through the `UIColorDodge` blend mode onto the `UIOverlay` layer via `f_70007d7c`... | C |
| `0x700081171c` | runs the horizontal glow/blur row pass: binds "`Camera`", the "`BlurA`" texture and the... | C |
| `0x7000811c30` | drives the UI effect camera's per-frame draw, dispatching the camera virtual method at vtable `+0x70` | C |
| `0x70008120e4` | rewrites bit 19 of flags at `+0x26` from byte argument | I |
| `0x700081215c` | empty function, 5 lines: 4-byte return stub called from `0x70007e8704` | I |
| `0x7000812160` | empty function, 5 lines: 4-byte return stub called from `0x70007e7954` | I |
| `0x7000812164` | writes 1.0 float pairs at `+0xa50`, tails `f_7000df0950` | I |
| `0x7000812170` | slot-246 reset: sets the `+0xa50` colour block to alpha 1.0, clears the `+0xa10` buffer header, then... | I |
| `0x70008121b0` | zero-caller trampoline to the slot-247 `NUM_DATAPOINTS` getter `f_70008121c0` | C |
| `0x70008121c0` | slot-247 registration writing the `DATAPOINT` / `NUM_DATAPOINTS` property table into `[x1+0xf40]` | C |
| `0x7000812230` | large texture-bind build using `f_70008a2370` and `f_7000875370` | C |
| `0x70008125f0` | sibling texture build using `f_700087542c` and `f_70007d7d9c` | I |
| `0x7000812940` | sibling texture build using `f_7000875430` and `f_70007d7d70` | I |
| `0x7000812c80` | tests bit 18 of flags `+0x26` then calls `f_7000812f30` | I |
| `0x7000812f30` | reads halfword `+0xb9`, calls `f_70008a1590` and `f_7000deff40` | I |
| `0x7000813210` | builds `NULL`-terminated argument list then calls `f_7000df1240` | I |
| `0x7000813670` | largest element update, 3616-byte body, six helpers | I |
| `0x7000814490` | transforms four float pairs and zeroes `+0x38` | I |
| `0x7000814630` | zeroes state with memset then reads flags `+0x26` | I |
| `0x7000814890` | checks byte `+0xb0`, calls `f_70007f0db4` and `f_700086ab80` | I |
| `0x70008149f0` | large pass calling `f_7000845a80` and `f_70007e8638` | I |
| `0x70008152e0` | scales four floats by the common factor v12 | I |
| `0x7000815c48` | returns zero | I |
| `0x7000815c50` | layout pass calling `f_700089a370` and `f_70008a2568` | I |
| `0x7000816170` | 3520-byte layout pass that rotates using cosf | C |
| `0x7000816f30` | reads halfword `+0xa0` then large layout pass | I |
| `0x7000817900` | reads halfword `+0xa0` then 1300-byte layout pass | I |
| `0x7000817e14` | forwards a stack slot to `f_7000817e64` | I |
| `0x7000817e40` | wrapper passing `x0` to `f_7000817e64` | I |
| `0x7000817e64` | constructs container with zeroed args through four `f_7000df0` helpers | I |
| `0x7000817f38` | shared 30-caller texture setter using `f_70008a2370` | C |
| `0x7000818010` | reads `+0x38` and `+0x48`, calls `f_70007e98f0` | I |
| `0x7000818080` | adds `+0x38` to the element base then calls `f_70007e9bd0` | I |
| `0x70008180e8` | tail-calls `f_70007e9eb0` with the `+0x48` offset | I |
| `0x700081810c` | requires two pointers then calls `f_70008a14c0` | I |
| `0x7000818264` | shared 40-caller element refresh ending in `f_70007d5418` | I |
| `0x7000818788` | returns flag derived from halfword `+0x4d` after `f_70007d5418` | I |
| `0x70008187f0` | sets bit 19 of `+0x26` from argument, calls `f_70008a1820` | I |
| `0x7000818940` | wrapper calling `f_70007e6320` then `f_70007e8310` | I |
| `0x7000818a60` | wrapper calling `f_70007e6320` then `f_70007e7aa0` | I |
| `0x7000818b90` | reads pointer at `+0x38` then calls `f_70007e65dc` | I |
| `0x7000818c48` | zeroes `0xa80` bytes at `+0xb78` and links `+0xb80` | C |
| `0x7000818cc8` | returns zero | I |
| `0x7000818cd0` | dispatches to `f_7000828f24` then tail-calls `f_70008193cc` | I |
| `0x7000818da0` | switch on (`x1`-2) over 0..3 choosing one of four element update paths, ending in the vector handle... | I |
| `0x70008193cc` | element build calling `f_7000819a94` with geometry helpers | I |
| `0x7000819a94` | layout then `f_700081a254` using `f_7000821540` lookup | I |
| `0x7000819db0` | walks children calling `f_700081a254` and `f_70007d8238` | I |
| `0x7000819fc8` | reads count byte `+0x11b`, calls `f_70007d8068` and `f_70007d8094` | I |
| `0x700081a184` | computes an index from the 3-byte field at `+0x11d` | I |
| `0x700081a1f4` | returns count at `+0x11b` plus one | I |
| `0x700081a254` | fills `+0x2e0`/`+0x2f0`/`+0x2f8` then tails `f_7000df0950` | I |
| `0x700081a9a0` | zero-caller trampoline to the slot-248 `CURRENT_INDEX_NZ` getter `f_700081a9b0` | C |
| `0x700081a9b0` | slot-248 registration: writes `CURRENT_INDEX`/ROW/COL and `CELL_INDEX` descriptors for the table... | C |
| `0x700081ac78` | builds quad fields then finalises through `f_70007d81cc` | I |
| `0x700081aea4` | forwards the element and flag to `f_7000817f38` | I |
| `0x700081af70` | sibling quad build reading the `+0x68` pointer | I |
| `0x700081b1d0` | sibling quad build through `f_7000829350` and `f_7000818080` | I |
| `0x700081b490` | reads `LD64[x1]+0x10` then calls `f_700081b730` | I |
| `0x700081b730` | index from `+0x11d`, calls `f_70008180e8` | I |
| `0x700081b984` | passes a zeroed byte at `sp+0x1c` to `f_700081a254` | I |
| `0x700081b9f0` | largest list-element pass, 4336 bytes, six helpers | I |
| `0x700081cae0` | `NULL`-terminated helper list then `f_700081ee10` | I |
| `0x700081ce30` | vertex build using `f_70007d845c` and `f_70007d8214` | I |
| `0x700081d3a0` | big pass querying `f_700082a208` and `f_7000821200` | I |
| `0x700081dc50` | accumulates float times index from `+0x11d` | I |
| `0x700081de80` | largest element update, 3984 bytes, calls `f_700081ee10` | I |
| `0x700081ee10` | reads flags `+0x35` then tail-calls `f_7000822120` | I |
| `0x700081ef5c` | rebuilds via `f_70008293b0` then reads count `+0x11b` | I |
| `0x700081efc0` | large clipped pass ending with call `f_7000828e00` | I |
| `0x700081f7d0` | geometry helper calling `f_70007d845c` and `f_70007d85e8` | I |
| `0x700081f8f4` | text-shaping helper calling `f_70011b16d4` and `f_70007e9404` | I |
| `0x700081fc14` | reads count byte `+0x11b` then calls `f_7000818264` | I |
| `0x700081fd40` | wraps a vertex index using `+0x104` and `+0x112` limits | I |
| `0x700081fe84` | calls `f_700081fd40` then `f_70008226bc` | I |
| `0x700081fffc` | text run then `f_7000818264` | I |
| `0x7000820120` | big pass mixing `f_700081dc50` and `f_7000818264` | I |
| `0x70008209a4` | stores a float into the array at `x8` plus index times four | I |
| `0x7000820cac` | second text run then `f_7000818264` | I |
| `0x7000820dd0` | accumulates size when bit 10 of `+0x35` is set | I |
| `0x7000820fc0` | bit-10 sibling calling `f_70008284bc` and `f_70008bc9a0` | I |
| `0x7000821200` | clamps a comparison result to 0 or 9 | I |
| `0x7000821410` | computes from `+0x11d` using `f_70008284bc` | I |
| `0x7000821540` | compares the two 16-bit results of `f_70007d8068` | I |
| `0x7000821650` | 600-op index build then `f_700081a254` | I |
| `0x7000821f08` | two-pointer guarded lookup calling `f_70008284bc` | I |
| `0x7000822120` | rebuild after `f_7000886ee4` then `f_700081a254` | I |
| `0x700082267c` | calls `f_7000821f08` with 1 then tails with 2 | I |
| `0x70008226bc` | compares `+0x104` and `+0x112` counters, returns boolean | I |
| `0x70008227b4` | logs the element mask then calls `f_700081cae0` | C |
| `0x7000822820` | draw/update of the horizontal-list element; logs itself with "... | C |
| `0x7000822f90` | switches on low nibble of flags at `+0x35` | I |
| `0x70008230b4` | clears halfword `+0xfe` then rebuilds via `f_70008293b0` | I |
| `0x7000823150` | vertex generation pass using `f_70007d845c` | I |
| `0x7000823560` | vertex pass returning an equality flag | I |
| `0x70008238f8` | gates on visibility bit 10 of `+0x35`, then returns `x19` with the low bit set when the count matches... | I |
| `0x7000823a60` | rebuild pass chaining `f_7000823150` and `f_7000823560` | I |
| `0x7000824140` | same rebuild plus a `f_7000821540` lookup | I |
| `0x7000824828` | clip pass calling `f_70008291e4` and `f_7000824d48` | I |
| `0x7000824d48` | mutual pass with `f_7000824828`, unsigned compares | I |
| `0x7000825230` | adds count-and-7 low bits to a float from `f_7000821200` | I |
| `0x70008252e8` | clamps a value by `+0x102` through `f_700089a370` | I |
| `0x7000825420` | row layout pass starting from `f_7000821200` | I |
| `0x7000825750` | builds horizontal-list cells through `f_70008259a0` | I |
| `0x70008259a0` | cell builder calling `f_70008187f0` and `f_70008a0970` | I |
| `0x7000825ca0` | loops over cells calling `f_70008a2568` | I |
| `0x7000826120` | quad expansion using `f_7000821f08` | I |
| `0x70008267f0` | large pass ending with a float divide | I |
| `0x7000826fbc` | wraps `f_70007e8638` with a full vector spill | I |
| `0x7000827180` | ORs `0x40000` into the flag word and stores it at +0 | I |
| `0x7000827bbc` | builds state then calls `f_7000818a60` | I |
| `0x7000827e80` | quad pass calling `f_7000828294` and `f_7000818b90` | I |
| `0x7000828294` | guards `LD64[x0+0x8]` then calls `f_7000818b90` | I |
| `0x70008283d0` | returns absolute index from the 3-byte field `+0x11d` | I |
| `0x70008284bc` | clamps the index from `f_70007d8068` result | I |
| `0x7000828598` | divides `+0x106` by count `+0x11b` then tails `f_7000825420` | I |
| `0x70008285f0` | iterates vertices via `f_70007d8328` and returns magnitude | I |
| `0x700082874c` | forwards a stack slot to `f_700082879c` | I |
| `0x7000828778` | wrapper forwarding `x0` to `f_700082879c` | I |
| `0x700082879c` | appends `x2` entries from the array at `x22` to the list element; returns early for a non-positive co... | I |
| `0x7000828bcc` | returns zero when either variant `f_7000820dd0` or `f_7000820fc0` hits | I |
| `0x7000828cdc` | text-run helper then `f_7000818264` | I |
| `0x7000828e00` | adds `0x4c0`, calls `f_700000e650`, tails `f_7000828f38` | I |
| `0x7000828f24` | `std::vector` length_error stub on this`+0x4c0` used by 5 call sites, finishing in `f_7000828f38` | C |
| `0x7000828f38` | cell insert path clearing `+0x40` | I |
| `0x7000829174` | lookup then `f_7000829c48` | I |
| `0x70008291e4` | lookup then `f_700083f0f8` | I |
| `0x7000829254` | tests bit 9 of `+0x35` then calls `f_700083d904` | I |
| `0x7000829304` | tests bit 9 of `+0x35` then calls `f_700083da14` | I |
| `0x7000829350` | clears `+0x40` then tails `f_700083f0f8` | I |
| `0x70008293b0` | rebuild helper: lookup then `f_7000819a94` | I |
| `0x7000829514` | float init then `f_700083f21c` | I |
| `0x7000829600` | lookup then `f_700083dde4` | I |
| `0x7000829700` | zeroes four output ints then fills them via `f_70007d8530` | I |
| `0x7000829938` | resolves a cell rectangle via `f_7000829700` | I |
| `0x7000829c48` | compares two floats and rebuilds via `f_70008293b0` | I |
| `0x7000829ec4` | compares the `+0x38` pointer then calls `f_700083f008` | I |
| `0x7000829f80` | tails `f_7000822f90` when flags-and`-0x3f` equals `0x10` | I |
| `0x7000829f9c` | checks flags `+0x35` then rebuilds via `f_700083f0f8` | I |
| `0x700082a208` | returns 3, reading byte `+0x5c` on the lookup path | I |
| `0x700082a250` | returns 1 unless the lookup result is at least 0 | I |
| `0x700082a298` | returns a float fetched by the `f_70007d8530` lookup | I |
| `0x700082a2e8` | sibling of `f_700082a298` returning the lookup float | I |
| `0x700082a338` | empty function, 5 lines: 4-byte body, nothing for caller `0x70007e94e0` | I |
| `0x700082a33c` | empty function, 5 lines: 4-byte body, nothing for caller `0x70007e98f0` | I |
| `0x700082a340` | empty function, 5 lines: 4-byte body, nothing for caller `0x70007e9bd0` | I |
| `0x700082a344` | empty function, 5 lines: 4-byte body, nothing for caller `0x70007e9eb0` | I |
| `0x700082a348` | stores `x1` in a stack slot then calls three helpers | I |
| `0x700082a3c4` | reads the object at `+0xd98` then calls `f_70007e7650` | I |
| `0x700082a430` | toggles bit 19 of `+0x26` from the byte argument | I |
| `0x700082a4a4` | XORs flag words and ORs `0x40000` into +0 | I |
| `0x700082a528` | computes a distance with sqrtf when flag words differ | C |
| `0x700082a650` | returns zero | I |
| `0x700082a658` | stores `x1` in a stack slot, calls `f_7000889f4c` and helpers | I |
| `0x700082a7e4` | dispatches on a byte argument no greater than 3 | I |
| `0x700082a85c` | zeroes `0xa80` bytes at `+0xba0` and links `+0xba8` | C |
| `0x700082a8dc` | returns zero | I |
| `0x700082a8f0` | dispatches to `f_7000828f24` then tails `f_700082afec` | I |
| `0x700082a9c0` | list-element twin of `0x7000818da0`: 4-way switch on (`x1`-2) over its own handlers, ending in f_7000... | I |
| `0x700082afec` | second-class constructor body building `f_700082b6c4` | I |
| `0x700082b6c4` | sibling of `f_7000819a94` using `f_70007d456c` | I |
| `0x700082b9e0` | vertex walk calling `f_700082be6c` | I |
| `0x700082bbe8` | reads count byte `+0x11b`, helper for 16 callers | I |
| `0x700082bda4` | computes an index from `+0x11d`, OR-ing in 1 | I |
| `0x700082be1c` | returns count at `+0x11b` plus one | I |
| `0x700082be6c` | fills `+0x2e0` to `+0x2f8` then tails `f_7000df0950` | I |
| `0x700082c580` | zero-caller trampoline to the slot-249 `CURRENT_INDEX_NZ` getter `f_700082c590` | C |
| `0x700082c590` | slot-249 registration for the list: `CURRENT_INDEX`/ROW/COL and `CELL_INDEX` descriptors off [`x8`+... | C |
| `0x700082c858` | sibling builder of `f_700081ac78` | I |
| `0x700082ca84` | forwards the element and flag to `f_7000817f38` | I |
| `0x700082cb50` | sibling of `f_700081af70` reading the `+0x68` pointer | I |
| `0x700082cdb0` | sibling of `f_700081b1d0` using `f_7000818080` | I |
| `0x700082d070` | sibling of `f_700081b490` reading `LD64[x1]+0x10` | I |
| `0x700082d320` | sibling of `f_700081b730` using the `+0x11d` index | I |
| `0x700082d580` | passes a zeroed byte to `f_700082be6c` | I |
| `0x700082d5e0` | sibling of `f_700081b9f0`, 4352-byte pass | I |
| `0x700082e6e0` | sibling of `f_700081cae0` with the `NULL` list call | I |
| `0x700082ea40` | sibling of `f_700081ce30` vertex pass | I |
| `0x700082efa0` | sibling of `f_700081d3a0` ending with `f_7000833d70` | I |
| `0x700082f844` | sibling of `f_700081dc50`: index times float | I |
| `0x700082fa80` | sibling of `f_700081de80`, 4048-byte pass | I |
| `0x7000830a50` | sibling of `f_700081ee10`, tails `f_7000833d70` | I |
| `0x7000830b9c` | sibling of `f_700081ef5c` | I |
| `0x7000830c00` | sibling of `f_700081efc0` ending with `f_700083ab70` | I |
| `0x70008313a0` | sibling of `f_700081f7d0` geometry helper | I |
| `0x70008314d0` | sibling of `f_700081f8f4` text helper | I |
| `0x70008317f0` | sibling of `f_700081fc14` | I |
| `0x700083191c` | sibling of `f_700081fd40`, fma then subtract | I |
| `0x7000831a9c` | sibling of `f_700081fe84` | I |
| `0x7000831c0c` | sibling of `f_700081fffc` | I |
| `0x7000831d30` | sibling of `f_7000820120` | I |
| `0x70008325bc` | sibling of `f_70008209a4`, stores a float into an array | I |
| `0x70008328c4` | sibling of `f_7000820cac` | I |
| `0x70008329e8` | sibling of `f_7000820dd0`, bit 10 of `+0x35` | I |
| `0x7000832c24` | sibling of `f_7000820fc0` | I |
| `0x7000832e64` | sibling of `f_7000821200` clamping to 0 or 9 | I |
| `0x7000833074` | sibling of `f_7000821410` | I |
| `0x70008331a4` | sibling of `f_7000821540`, tests bit 17 | I |
| `0x70008332f0` | sibling of `f_7000821650`, reads byte `+0x11a` | I |
| `0x7000833b54` | sibling of `f_7000821f08`, two-pointer guard | I |
| `0x7000833d70` | sibling of `f_7000822120` using `f_7000886ee4` | I |
| `0x700083431c` | tests query id 3, then tails `f_7000833b54` with id 4 | I |
| `0x700083435c` | selects `x8` or 1 on `CC_LE` after comparing `+0x112` and `+0x104` | I |
| `0x7000834484` | applies uiElementDataList mask and dispatches to `f_70008a1820` | C |
| `0x70008344f0` | draw/update of the vertical list element; logs itself with "`uiElementDataList Mask 0x%lx`" | C |
| `0x7000834c90` | dispatches on 4-bit subtype at `+0x35` to layout helpers | I |
| `0x7000834db4` | clears 16-bit flag at `+0xfe` then tails `f_7000873058` | I |
| `0x7000834e50` | rebuilds row layout through `f_70007d46f0` family helpers | I |
| `0x7000835280` | draws row content then tail-calls `f_7000836a2c` | I |
| `0x7000835624` | visibility-bit 10 test for the data list followed by a count comparison; returns booleans and tai... | I |
| `0x7000835790` | lays out and draws row via `f_7000834e50`, `f_7000835280` | I |
| `0x7000835e70` | row update calling `f_70008331a4`, `f_7000834e50`, `f_7000835280` | I |
| `0x7000836558` | rebuilds row and recurses into `f_7000836a2c` | I |
| `0x7000836a2c` | walks children, mutually recursing with `f_7000836558`, comparing counts | I |
| `0x7000836f08` | converts 3-bit field at `+0x11d` to float and adds base | I |
| `0x7000836fc0` | clamps index from `+0x102` and refreshes list via `f_700089a370` | I |
| `0x70008370f8` | iterates entries, updating each with `f_7000832e64` and flags | I |
| `0x7000837428` | adds element: calls `f_7000837640` then container insert helpers | I |
| `0x7000837640` | constructs element: zeroes stack slot, calls ctor `f_70008a0970` | I |
| `0x7000837930` | loops the list calling `f_70008a2568` per element | I |
| `0x7000837db0` | queries `f_7000833b54` then rebuilds children through `f_70007d475c` | I |
| `0x7000838480` | computes ratio with `FOP_DIV` and forwards to `f_7000896410` | I |
| `0x7000838c4c` | updates element by calling `f_70007e8638` with arguments | I |
| `0x7000838e10` | rebuilds layout and sets dirty bit `0x40000` in flags at `+0x0` | I |
| `0x700083984c` | forwards each row to `f_70007e6268` and `f_7000818a60` | I |
| `0x7000839b10` | iterates entries calling `f_7000839f14` and `f_7000873bd4` | I |
| `0x7000839f14` | loads pointer at `+0x8` and calls `f_7000818b90` on it | I |
| `0x700083a050` | computes count from `+0x11d`/`+0x11f` and clamps negatives to zero | I |
| `0x700083a13c` | returns one of two values after 16-bit id test | I |
| `0x700083a218` | divides `+0x106` by `+0x11b` and tails `f_70008370f8` | I |
| `0x700083a270` | collects items via callback `f_70007d4828` and clamps count | I |
| `0x700083a3cc` | spills argument to stack and calls `f_700083a41c` | I |
| `0x700083a3f8` | forwards stack argument pointer to `f_700083a41c` | I |
| `0x700083a41c` | list variant of the entry-append loop: pushes `x2` items from `x22` after the `x2`>0 and pointer checks | I |
| `0x700083a84c` | returns 0 when `f_70008329e8` or `f_7000832c24` is true | I |
| `0x700083a95c` | returns float difference of 16-bit fields `+0x112` and `+0x104` | I |
| `0x700083aa4c` | forwards element and flag to `f_70008314d0`, `f_70007d4c20` | I |
| `0x700083ab70` | second variant forwarding to `f_70008314d0` and `f_70007d4c20` | I |
| `0x700083ac94` | gets texture via `f_70008a2370` when bit0 of `+0x41` set | C |
| `0x700083addc` | tests bit0 of `+0x41` then calls `f_70007d56b8`, `f_700087542c` | I |
| `0x700083ae78` | reads flag `+0x41` then calls `f_70007d56b8`, `f_7000875430` | I |
| `0x700083af1c` | tests bit0 of `+0x41` and calls `f_70008755c0` | I |
| `0x700083afa8` | tests bit0 of `+0x41`, returns boolean from `f_7000deff40` | I |
| `0x700083b05c` | tests bit1 of `+0x41`, returns boolean from `f_7000deff40` | I |
| `0x700083b110` | zeroes a `0x18`-byte out struct, tails `f_70000001d0` | I |
| `0x700083b300` | slot-250 clear: resets the `0x18`-byte sub-object at `[x1+0xa88]` (flag byte `+0x10`, pointer pair at +... | I |
| `0x700083b330` | compares floats at `+0x4` of two objects, returns sign | I |
| `0x700083b370` | compares floats at `+0x8` of two objects, returns sign | I |
| `0x700083b3a4` | resolves self-relative pointer at `+0x30`, tails `f_70007e94e0` | I |
| `0x700083b3d8` | bases `+0x48` offset on `x19`, calls `f_70007e98f0` | I |
| `0x700083b420` | adds `x1` to pointer at `+0x30`, tails `f_70007e9bd0` | I |
| `0x700083b448` | passes pointer at `+0x30` and `+0x48` base to `f_70007e9eb0` | I |
| `0x700083b470` | updates row fields then dispatches through `f_700088a8c4` | I |
| `0x700083b710` | sorts entries with qsort then calls `f_700083c380` and `f_700083c920` | C |
| `0x700083b908` | returns 0 when non-negative, else `x8` (`CC_PL` test) | I |
| `0x700083ba1c` | calls `f_70007eab50` for both objects, adding `0xd98` base | I |
| `0x700083bab8` | compares bit19 of `+0x26` with arg, tails `f_70007ea350` | I |
| `0x700083bb70` | accumulates float totals, dispatches to `f_70007e8310` | I |
| `0x700083bdb0` | zeroes float at `+0x16` and sets dirty bit `0x40000` | I |
| `0x700083c060` | calls `f_70007e65dc` on the pointer at `+0x30` | I |
| `0x700083c120` | zeroes 16-byte out value then calls `f_70007ea6c0` | I |
| `0x700083c380` | one sort pass: compares via `f_70007d86b8`, moves via `f_70007e7708` | I |
| `0x700083c920` | sort pass gated on byte `x3`, compares with `f_70007d86b8` | I |
| `0x700083ce40` | sort pass over a range using `f_70007d86b8` and `f_70007e7708` | I |
| `0x700083d3e0` | sort pass gated on byte `x3`, compares with `f_70007d86b8` | I |
| `0x700083d904` | reads texture via `f_70008a2370` when `x3` bit0 set | C |
| `0x700083da14` | clamps offset against field `+0x38` using `f_7000818010` result | I |
| `0x700083daa4` | advances pointer at `+0x38` by `x19`, calls `f_7000818080` | I |
| `0x700083db30` | reads sub-object at `+0x50` and its `+0x26` flags | I |
| `0x700083dbfc` | resolves handle with `f_7000889f4c`, calls `f_70007e7448` | I |
| `0x700083dde4` | resolves handle, allocates via `f_70008a23dc`, calls `f_70011b1024` | I |
| `0x700083dff8` | reads pointer at `+0x38` then calls `f_70008187f0` | I |
| `0x700083e0c0` | scales value with `FOP_DIV` and stores via `f_7000818940` | I |
| `0x700083e8b4` | computes values with `f_70007e6268`, zeroes result, stores `f_7000818a60` | I |
| `0x700083f008` | compares field `+0x38` with `x21`, calls `f_7000818b90` | I |
| `0x700083f0f8` | clears bit7 and sets bit8 of flags at `+0x35` | I |
| `0x700083f21c` | switches on 3-bit field at `+0x35`, formats via `f_7000df0950` | I |
| `0x700083f440` | zero-caller trampoline to the slot-251 `CAN_SCROLL_RIGHT` getter `f_700083f450` | C |
| `0x700083f450` | slot-251 registration exposing `CAN_SCROLL_LEFT`/`RIGHT`/UP/DOWN/VERT/HORZ through the table at [... | C |
| `0x700083f4e8` | masks `x3` to bit0, calls `f_70007f26f0` and `f_700083b3a4` | I |
| `0x700083f550` | calls `f_70007f27e8`, reads child at `+0x80`, calls `f_700083b3d8` | I |
| `0x700083f59c` | reads pointer at `+0x80`, adds `x19`, calls `f_700083b420` | I |
| `0x700083f5e4` | reads child at `+0x80` and tails `f_700083b448` | I |
| `0x700083f5f8` | resolves handle and calls `f_70007e7448`, `f_700083c120` | I |
| `0x700083f914` | returns float `+0xa8` minus `+0xa0` gated on `+0x80` | I |
| `0x700083f958` | returns float `+0xac` minus `+0xa4` gated on `+0x80` | I |
| `0x700083f99c` | compares float `+0xac` then updates layout via `f_70007d57a0` | I |
| `0x700083fec8` | tests bit10 of `+0x35`, compares `+0xa4` with zero | I |
| `0x700083ffb0` | tests bit10 of `+0x35`, compares `+0xac` with zero | I |

</details>
<details>
<summary><code>0x7000840000</code> to <code>0x700087ffff</code> · 536 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000840098` | tests bit10 of `+0x35`, compares `+0xa0` with zero | I |
| `0x700084017c` | tests bit10 of `+0x35`, compares `+0xa8` with zero | I |
| `0x7000840260` | reads flags `+0x26`, calls `f_70007f22a4` and `f_700083bab8` | I |
| `0x7000840388` | forwards element to `f_70007f36e8` and `f_7000896830` | I |
| `0x70008404d8` | forwards to `f_70007f3c68` then `f_700083bdb0` | I |
| `0x7000840684` | calls `f_70007f4088` then `f_700083c060` when true | I |
| `0x7000840708` | row hit test on bit10 of `+0x35` and float `+0xac` | I |
| `0x7000840898` | column hit test on bit10 of `+0x35` and float `+0xa8` | I |
| `0x7000840a20` | resets scroll state: zeroes `+0x88` and `+0x70`, clears `+0x7a` bits | I |
| `0x7000840a44` | table element's 4-way dispatch on (`x1`-1) after the visibility check, ending in `f_7000841648` with... | I |
| `0x7000840acc` | rebuilds row and sets dirty bit `0x40000` at `+0x0` | I |
| `0x7000840ea4` | rebuilds row through `f_70007d5aa8`, `f_700089e010`, `f_70007e7708` | I |
| `0x7000841274` | rebuilds row and sets dirty bit `0x40000` at `+0x0` | I |
| `0x7000841648` | rebuilds row through `f_70007d5a50`, `f_700089e010`, `f_70007e7708` | I |
| `0x7000841a20` | negates a float and calls `f_7000840a44` for mode 3 | I |
| `0x7000841bd4` | returns 1.0f for modes up to 3, else 0.0f | I |
| `0x7000841ccc` | spills argument to stack and calls `f_7000841d1c` | I |
| `0x7000841cf8` | forwards stack argument pointer to `f_7000841d1c` | I |
| `0x7000841d1c` | builds a struct writing `+0x90`, `+0x96`, `+0x98`, tails `f_7000df0950` | I |
| `0x7000842090` | zero-caller trampoline to the slot-252 `MIN_STR` getter `f_70008420a0` | C |
| `0x70008420a0` | slot-252 registration: writes `MIN_STR` / `MAX_STR` / `POINT` field descriptors for the block at... | C |
| `0x7000842194` | constructs object: zeroes out slot, calls `f_70007d8718` family | I |
| `0x700084247c` | constructs sub-object then calls `f_700087542c` | I |
| `0x7000842630` | constructs sub-object then calls `f_7000875430` | I |
| `0x70008427f0` | attaches object: stores `x1`, calls `f_70007e7448` and `f_7000842b4c` | I |
| `0x7000842b4c` | stores 16-bit result at `+0x7e`, refreshes via `f_70008a1590` | I |
| `0x7000842cd8` | reads value with `f_70008a14c0` into stack slots, returns 0 | I |
| `0x7000842dc0` | zeroes two out-params then walks entries via `f_70007d8718` | I |
| `0x7000842f78` | resolves handle, calls `f_700084310c` and `f_70008451dc` | I |
| `0x700084310c` | large redraw pass calling `f_7000844570` and `f_70011b09b8` | I |
| `0x7000843c6c` | gated on bit19 of `+0x26`; calls `f_700086ab80`, tests `+0xa4` bit4 | I |
| `0x7000843e40` | iterates entries with `f_70007d8718` then calls `f_70007e8310` | I |
| `0x70008440f4` | iterates entries, calls `f_700086af24` and `f_7000845678` | I |
| `0x700084445c` | returns boolean from `f_70008457c4` across list entries | I |
| `0x7000844570` | computes text metrics via `f_70011b16d4` and `f_70011b1024` | I |
| `0x70008447e0` | reads count at `+0x2a` then iterates via `f_70007d8718` | I |
| `0x7000844918` | formats a float with the %.1f callee `f_7000844968` | C |
| `0x7000844944` | forwards stack argument to the %.1f formatter `f_7000844968` | C |
| `0x7000844968` | formats a value with the "`%.1f`" format into a temporary string for a table cell (3 indirect calls) | C |
| `0x7000844c10` | zero-caller trampoline to the slot-253 `VALUE_STR` getter `f_7000844c20` | C |
| `0x7000844c20` | slot-253 registration for `VALUE` / `VALUE_STR`: `0x40`-byte descriptor into `[x1+0xfb0]`, name at th... | C |
| `0x7000844c78` | gets entry via `f_70007d8870` then calls `f_7000869c3c` | I |
| `0x7000844d28` | looks up entry, calls `f_7000869c74` and `f_700087542c` | I |
| `0x7000844db0` | looks up entry, calls `f_7000869c78` and `f_7000875430` | I |
| `0x7000844e3c` | resolves handle into stack buffer, calls `f_70008a1590` | I |
| `0x70008451d4` | returns 0; single-operation stub | I |
| `0x70008451dc` | compares packed 16-bit halves and calls `f_70011b1024` | I |
| `0x7000845438` | copies flag word to `+0x26` of `x21`, calls `f_700086ab80` | I |
| `0x7000845560` | forwards to `f_7000818940` and `f_70007e8310` | I |
| `0x7000845678` | forwards to `f_7000818a60` and `f_700086af24` | I |
| `0x70008457c4` | returns boolean from `f_7000818b90` after lookup `f_70007d8870` | I |
| `0x7000845834` | formats a float via the %.1f callee `f_7000845884` | C |
| `0x7000845860` | forwards to the %.1f formatter `f_7000845884` | C |
| `0x7000845884` | single-value flavour of the "`%.1f`" formatter: builds one formatted string instead of the table'... | C |
| `0x70008459dc` | tests bit4 of `+0x72` then calls `f_70008a1740`, `f_70008746a0` | I |
| `0x7000845a80` | reads texture entry via `f_70008a2370` gated on `+0x49` flags | C |
| `0x7000845bc8` | tests bit8 of `+0x49` then calls `f_70007d8940`, `f_700087542c` | I |
| `0x7000845c64` | tests bit8 of `+0x49` then calls `f_7000875430` | I |
| `0x7000845d10` | masks `+0x49` with `0x160` then calls `f_70008755c0` | I |
| `0x7000845db4` | resolves handle then calls `f_70008936a0` | I |
| `0x7000845e70` | large update pass reaching `f_700183b3c0` and `f_700176def4` | I |
| `0x7000846944` | sets bit19 of `+0x26` and writes `+0x2a` | I |
| `0x70008469bc` | empty function, 5 lines: 4-byte return stub called from `0x70007e8704` | I |
| `0x70008469c0` | empty function, 5 lines: 4-byte return stub called from `0x70007e7954` | I |
| `0x70008469c4` | returns 0; single-operation stub | I |
| `0x70008469cc` | clears flag bits at `+0x49` with mask `0xeeff`, zeroes result | I |
| `0x7000846a00` | slot-254 reset of the colour block at `+0x8b0` (alpha 1.0) and the buffer header at `+0x8e0`, then ta... | I |
| `0x7000846a40` | reads texture entry via `f_70008a2370` gated on `+0x10` flags | C |
| `0x7000846b88` | tests bit9 of `+0x10` then calls `f_70007d8a90`, `f_700087542c` | I |
| `0x7000846c24` | tests bit9 of `+0x10` then calls `f_7000875430` | I |
| `0x7000846cd0` | forwards to `f_7000846a40` and `f_70007d8b9c` | I |
| `0x7000846d90` | forwards to `f_7000846b88` and `f_70007d8b9c` | I |
| `0x7000846e30` | calls `f_7000846c24` when `f_70007d8b9c` returns true | I |
| `0x7000846ed0` | calls `f_70008755c0` after `f_70007d8b9c` succeeds | I |
| `0x7000846fac` | stores owner at `+0x4218`, then calls `f_7000874608` | I |
| `0x7000847094` | large update pass calling `f_70007d8b58` and `f_70008a23dc` | I |
| `0x7000847940` | compares bit19 of `+0x26`, calls `f_70008a1820`, `f_70008a1590` | I |
| `0x7000847a40` | empty function, 5 lines: 4-byte body, nothing for caller `0x70007e8704` | I |
| `0x7000847a44` | empty function, 5 lines: 4-byte body, nothing for caller `0x70007e7954` | I |
| `0x7000847a48` | returns 0; single-operation stub | I |
| `0x7000847a50` | subtracts row step byte times direction, tails `f_7000847a90` | I |
| `0x7000847a90` | applies signed row step from `+0x4b`/`+0x4d` then refreshes list | I |
| `0x7000847b80` | slot-255 reset of the colour block at `+0x904` and header at `+0x938`, then tail-calls `f_70000001d0` | I |
| `0x7000847bc0` | forwards to `f_70007d86b8` then `f_7000817f38` | I |
| `0x7000847c28` | calls `f_70007d86b8` and returns element when true | I |
| `0x7000847c7c` | calls `f_70007d86b8` and returns value when true | I |
| `0x7000847ccc` | calls `f_70007d86b8` then `f_70008180e8` with stack slot | I |
| `0x7000847d08` | resolves handle then calls `f_70007d86b8`, `f_700081810c` | I |
| `0x7000847de4` | resolves handle then calls `f_7000818264`, `f_70007e9404` | I |
| `0x7000847eb0` | compares bit19 of `+0x26` then calls `f_70007d86b8`, `f_70008187f0` | I |
| `0x7000847f94` | calls `f_70007d86b8` per entry then `f_70007e8310` | I |
| `0x70008481c0` | calls `f_70007d86b8` per entry then `f_70007e7aa0` | I |
| `0x700084842c` | returns boolean from `f_7000818b90` over `f_70007d86b8` entries | I |
| `0x70008484bc` | scales 16-bit field `+0x58` against 16.0f, calls `f_70007d66bc` | I |
| `0x7000848514` | empty function, 5 lines: 4-byte return with two callers expecting a no-op | I |
| `0x7000848518` | forwards float at `+0x14` to `f_70007d66bc` | I |
| `0x7000848528` | builds values with `f_700089a760`, calls `f_70008aa370` | I |
| `0x70008487c4` | updates text lighting params via `f_70008aabe0` | C |
| `0x7000848964` | reads object at `+0x38` and calls `f_70008acbd0` with 1 | I |
| `0x7000848998` | copies a table of 3-byte entries whose count sits at [`[x0+0x38]+0x2`] with memcpy | I |
| `0x7000848a58` | attaches object: calls `f_700084b1e4` and `f_700082a8dc` | I |
| `0x7000848c48` | detaches or refreshes: calls `f_70008487c4` and `f_70008acbd0` | I |
| `0x7000848d30` | sets bit19 of `+0x26` and steps offset `+0x10` | I |
| `0x7000848e80` | reads 16-bit at `+0x60` and calls `f_70007d66bc` | I |
| `0x7000849010` | computes value from `f_70007e62d4` and calls `f_70007d66bc` | I |
| `0x70008491e0` | returns 0; single-operation stub | I |
| `0x70008491e8` | compares `+0x30` pointer with `x1`, calls `f_70008aa370` | I |
| `0x7000849440` | compares key at `x1` with `+0x4c`, calls `f_70008a1590` | I |
| `0x70008496ec` | returns 16.0f-scaled `+0x58` value unless bit24 of `+0x6d` | I |
| `0x70008497d8` | extracts 6-bit field at `+0x6d`, builds string via `f_7000df0950` | I |
| `0x7000849890` | zero-caller trampoline to the slot-256 `ACTIVE_TAB_TEXT` getter `f_70008498a0` | C |
| `0x70008498a0` | slot-256 registration exposing `TAB_COUNT`, `ACTIVE_TAB`, `ACTIVE_TAB_TEXT` and `PARENT_TAB` for... | C |
| `0x7000849920` | stores `+0x30`-derived value at `+0x40`, refreshes `f_70007d8d28` | I |
| `0x7000849aa0` | stores `+0x30`-derived value at `+0x40`, calls `f_7000818010` | I |
| `0x7000849c00` | advances pointer by `x19` and stores at `+0x40` | I |
| `0x7000849d48` | attaches object and calls `f_7000874608` | I |
| `0x7000849f8c` | adds 1 to index, reads count at `+0x2a`, calls `f_700086b1d0` | I |
| `0x700084a1f8` | resolves handle and calls `f_70011b1024`, `f_7000818264` | I |
| `0x700084a3f0` | reads `+0x26` flags, calls `f_7000849f8c` and `f_70008a1590` | I |
| `0x700084a5c0` | forwards to `f_70007e8638` with 219 intermediate ops | I |
| `0x700084a980` | computes value with `f_70007e62d4` and `f_70007e6268`, calls `f_7000818a60` | I |
| `0x700084ad70` | compares pointer at `+0x48` with `x21`, calls `f_7000818b90` | I |
| `0x700084ae7c` | adjusts tab index by byte step at `+0x71`, tails `f_7000849f8c` | I |
| `0x700084aebc` | looks up index with `f_700088e520` then calls `f_7000849f8c` | I |
| `0x700084af04` | calls `f_70007d8ca0` then `f_7000871afc` with the result | I |
| `0x700084af38` | spills argument to stack and calls `f_700084af88` | I |
| `0x700084af64` | forwards stack argument pointer to `f_700084af88` | I |
| `0x700084af88` | builds compound value: zeroes args, calls `f_700088e520`, `f_70007d8d4c` | I |
| `0x700084b164` | zeros a `0x1800`-byte buffer at `+0xc00` with memset | C |
| `0x700084b1e4` | hit/validity test returning 0 or 1 after checking three arguments and comparing against `0x42a2` | I |
| `0x700084b4a8` | tests bit33 of `+0x1d8`, calls `f_70007d9100`, `f_70007d94c0` | I |
| `0x700084b57c` | returns 0 unless bit33 of `+0x1d8`, then `f_70007d94c0` | I |
| `0x700084b600` | large rebuild: calls `f_700084b6d0`, `f_70008b8530`, tails `f_700084c2d4` | I |
| `0x700084b6d0` | main table-widget walk: reads the bytes at `+0x1d1`/`+0x1d2` and iterates rows and cells (784 ops) | I |
| `0x700084c2d4` | computes clamped scroll via `f_700084c658` and `f_700084c76c` | I |
| `0x700084c658` | multiplies count `+0x1a2` by byte `+0x1d1` and adds | I |
| `0x700084c76c` | sums bytes `+0x1cd` and `+0x1d2`, truncates to int | I |
| `0x700084c914` | reads byte `+0x1cf`, converts via `f_70007da148`, scales result | I |
| `0x700084c9a0` | compares `f_70007da238` result with 4 and byte `+0x1cc` | I |
| `0x700084ca74` | walks rows via `f_70007da2ec`/310/334, zeroing through `x3` | I |
| `0x700084cbe0` | compares pointers at `+0x8` then tails `f_70008b8530` | I |
| `0x700084ccd0` | compares pointers at `+0x8` and tail-calls `f_700084cdb8` | I |
| `0x700084cdb8` | tests bytes `+0x1d2`/`+0x1cc`/`+0x1ce` and returns 0 or 1 | I |
| `0x700084ce0c` | walks a table writing through `x3`, calls `f_70007da358`/37c | I |
| `0x700084cf9c` | tests `+0x1d2` against `+0x1cc` and `+0x1cf`, returns bool | I |
| `0x700084cffc` | fills a record at `+0x300`/`+0x310` and tails `f_7000df0950` | I |
| `0x700084d060` | zero-caller trampoline to the slot-257 `CURRENT_INDEX_NZ` getter `f_700084d070` | C |
| `0x700084d070` | slot-257 registration for the table: `CURRENT_INDEX`/ROW/COL, `ACTIVE_ROW` and `CELL_ROW` descrip... | C |
| `0x700084d470` | iterates table cells via `f_70007da3a0`/3c4/3e8, calls `f_70007f26f0` | I |
| `0x700084d960` | reads pointer at `+0x0` and calls `f_7000817f38` | I |
| `0x700084da2c` | table layout pass calling `f_70007f27e8` and cell iterators | I |
| `0x700084de9c` | table layout pass calling `f_70007f2870` and `f_7000818080` | I |
| `0x700084e370` | exchanges table rows via `f_70007da4f4`/4c0/518 and `f_700084e85c` | I |
| `0x700084e85c` | walks row cells via `f_70007da3a0`/3c4/3e8, `f_70008180e8` | I |
| `0x700084ebb0` | UI message handler: `f_7000889f4c` and `f_70007e7448` for table events | I |
| `0x7000850e80` | attaches child widget via `f_70008a1590` and `f_7000856760` | I |
| `0x7000851530` | lays out cells, computing float offsets via `f_70007d58f8` | I |
| `0x7000851ef0` | table update loop: `f_70007f46c0`, `f_7000853b50`, `f_7000853fa0` | I |
| `0x700085376c` | converts byte `+0x1cf` to float via `f_70007da148`, else 0 | I |
| `0x70008537cc` | tests `+0x1d8` bits 21 and 29, calls `f_7000886ee4` | I |
| `0x70008538f8` | tests `+0x1d8` bits 21 and 28, calls `f_7000886ee4` | I |
| `0x70008539b0` | sets a bool flag via `f_70007d57a0`, reads `f_70007da124` | I |
| `0x7000853a70` | walks a list through `+0x8`, calls `f_70008b84b0`, `f_7000011b50` | I |
| `0x7000853b50` | compares `+0x1cc`/`+0x1d2`, iterates cells via `f_70007da2ec`/358 | I |
| `0x7000853fa0` | row and cell pass calling `f_70007da2ec` and `f_700089a370` | I |
| `0x70008549fc` | returns `+0x1bc` minus `+0x1ba`, else `0xffff` | I |
| `0x7000854a20` | builds table rows via `f_700089e010` and `f_70007da2ec` | I |
| `0x7000854fb0` | calls `f_7000886ee4` with 3 then fills cells | I |
| `0x7000855470` | lays out and draws datatable cells using `f_70007d58f8` | I |
| `0x7000855e40` | dispatches UI messages to child widgets via `f_70007e7514` | I |
| `0x7000856760` | updates table widget, calling `f_700085e910` and `f_700085fc50` | I |
| `0x7000856a80` | updates table state, calls `f_700085e910` and `f_7000860950` | I |
| `0x7000856e20` | compares `+0x1a2` with byte `+0x1d1`, calls `f_70007f2904` | I |
| `0x7000856e90` | memsets a buffer, lays out table, sets `+0x5ec` to 1 | I |
| `0x7000857668` | cell update loop; clears bit 24 of `+0x1d8` | I |
| `0x70008595d0` | rebuilds rows via `f_70007da4f4`/518 when `+0x1da` set | I |
| `0x7000859af0` | updates table cells via `f_70007da2ec` and `f_700085c4a4` | I |
| `0x7000859d90` | calls `f_700085c010` then `f_70007d4c20`/`f_7000818264` on row | I |
| `0x7000859eac` | clears row via `f_70007da4c0`, sets width `0xffff` | I |
| `0x700085a070` | rebuilds whole table, calling `f_700085c010` per cell | I |
| `0x700085bab8` | zeros table entry at index `x8`, calls `f_70005748ac` | I |
| `0x700085bd30` | calls `f_700085c010` then `f_70007d4c20`/`f_7000818264` for row | I |
| `0x700085be4c` | clears row via `f_70007da430`/4c0, sets `0xffff` length | I |
| `0x700085c010` | draws widget: `f_70007e9194` and `f_70011b1024` passes | I |
| `0x700085c330` | tests `+0x35` bit 10 and `+0x1a2` vs `+0x1d1` | I |
| `0x700085c374` | returns bool from `+0x35` bit 10 and `+0x1a2`/`+0x1d1` | I |
| `0x700085c3bc` | tests `+0x35` bit 10 and `+0x1cd` vs `+0x1d2` | I |
| `0x700085c404` | tests `+0x35` bit 10, compares `+0x1cd` with `+0x1d2` | I |
| `0x700085c454` | clamps byte `+0x1d0` by item type at `+0x35` | I |
| `0x700085c4a4` | calls `f_70007da478` then `f_700085c010` with extra args | I |
| `0x700085c5f0` | calls `f_70007d58f8` then selects one of two values | I |
| `0x700085c71c` | row update: `f_700085c010` then `f_70007d4c20`/`f_7000818264` | I |
| `0x700085c838` | computes a cell value via `f_7000868d60` and `f_70007d58f8` | I |
| `0x700085c9c4` | row update: `f_700085c010` then `f_7000818264` | I |
| `0x700085cae0` | table widget update: reads flags `+0x26`/`+0x2a`, calls `f_700085cb60` | I |
| `0x700085cb60` | draw of the table data element, logging itself with "`uiElementDataTable Mask 0x%lx`" | C |
| `0x700085d500` | routes change when `x2` is 3, tails `f_7000851530` | I |
| `0x700085d6c0` | dispatches by item type (`+0x35` and 0xf) to `f_700085e910` | I |
| `0x700085d7c0` | resets `+0x178` to -1.0f, `+0x198` to 0, tails `f_70007f2904` | I |
| `0x700085d850` | lays out a row, computing float offsets via `f_70007d58f8` | I |
| `0x700085e2a0` | tails `f_700085fc50` after selecting row arguments | I |
| `0x700085e898` | table element's 4-way dispatch on (`x1`-1) behind the visibility gate, tailing into `f_700085fc50` | I |
| `0x700085e910` | updates widget: calls `f_700085d850` and `f_7000856760` | I |
| `0x700085ee9c` | update pass calling `f_700085e910` and `f_700085e2a0` | I |
| `0x700085f4c0` | calls `f_70007f2628` then updates table via `f_7000856a80` | I |
| `0x700085fc50` | table update pass via `f_70007f46c0` and `f_7000853b50` | I |
| `0x700086041c` | computes float from byte `+0x1d1` times 0.5 plus `+0x1a6` | I |
| `0x7000860498` | writes word `+0x1bc` and notifies via `f_700089a370`/`f_70007d4d00` | I |
| `0x7000860574` | converts byte `+0x1d2` via `f_70007da148` to float, else 0 | I |
| `0x70008606a8` | combines `f_7000860574` with `f_7000856a80` state into floats | I |
| `0x70008608fc` | returns `+0x1d0` minus `+0x1cf` adjusted for type 3 | I |
| `0x7000860950` | stores byte `+0x1d0` and notifies via `f_700089a370`/`f_70007d4d00` | I |
| `0x7000860a30` | reads byte `+0x1cf` into an int via `f_70007da148` | I |
| `0x7000860aa0` | rebuilds and draws table: `f_7000861ca0` then `f_7000855470` | I |
| `0x7000861ca0` | checks dirty flag `+0x1da`, rebuilds header via `f_70008a0970` | I |
| `0x7000861e30` | allocates and zeroes a row, then calls `f_7000851530` | I |
| `0x7000861f80` | walks cells via `f_70007da2ec` and calls `f_70008187f0` | I |
| `0x70008622a8` | computes float from `+0x62` using 0.5 and 16.0, sets `0x40000` | I |
| `0x70008622e8` | computes row geometry via `f_700089e010` using `f_700084cf9c` | I |
| `0x7000862780` | lays out cells with float math, calls `f_700084cffc` | I |
| `0x7000862ed0` | updates row: `f_70008539b0` then layout via `f_70007d58f8` | I |
| `0x7000863380` | draws cells via `f_70007da3a0` and `f_70007e7708` | I |
| `0x70008639d0` | full table draw: `f_70007f36e8` then per-cell `f_70007da3a0` | I |
| `0x7000865674` | forwards its arguments to `f_70007e8638` with saved frame | I |
| `0x7000865840` | full table draw using `f_70007f3c68` and `f_70007da3a0` | I |
| `0x70008679a4` | calls `f_70007e6268` and `f_7000818a60` with saved vectors | I |
| `0x7000867c70` | table reflow: `f_70007f4088` and `f_700086821c` | I |
| `0x700086821c` | reads child pointer `+0x8` and calls `f_7000818b90` | I |
| `0x700086834c` | computes geometry from `+0x1a6`/`+0x1a0`, calls `f_7000856760` | I |
| `0x70008684d4` | copies `+0x184` geometry, tails `f_70007f2904` after `f_700086834c` | I |
| `0x7000868578` | re-lays out with geometry `+0x18c`, tails `f_70007f2904` | I |
| `0x7000868620` | selects column `0xffff` via `f_70007da4e0`, calls `f_700088e520` | I |
| `0x7000868750` | clears a selection mask via `f_70007da518` and `f_700088e520` | I |
| `0x70008688a4` | wraps `f_70008688f4` with a stack-held object pointer | I |
| `0x70008688d0` | small wrapper calling `f_70008688f4` with `x0` | I |
| `0x70008688f4` | handles widget command: `x2` is 1 check, calls `f_7000868620` | I |
| `0x7000868c04` | predicate: `+0x35` bit 10, `+0x1a2` vs `+0x1d1` | I |
| `0x7000868c6c` | predicate: `+0x35` bit 10, `+0x1cd` vs `+0x1d2` | I |
| `0x7000868ce4` | returns bool for `+0x35` bit 10 and `+0x1a2`/`+0x1d1` | I |
| `0x7000868d60` | initialises a cell: clears argument, calls `f_70007d57a0`/`f_70007d5a50` | I |
| `0x7000868efc` | fills a `0x18`-byte descriptor, tails `f_7000df0950` | I |
| `0x7000869080` | zero-caller trampoline to the slot-258 `ELEMENT` getter `f_7000869090` | C |
| `0x7000869090` | slot-258 registration of the `ELEMENT` string property: `0x20`-byte descriptor into `[x1+0xc28]`, nam... | C |
| `0x70008690d0` | queries `f_70007da550` and dispatches to `f_7000875370` | I |
| `0x70008691e0` | tests `f_70007da550` result then calls `f_700087542c` | I |
| `0x7000869290` | clears `+0x38` and calls `f_7000875430` | I |
| `0x7000869330` | parses equipment attribute text, calls `f_7000874130` | C |
| `0x700086948c` | UI message handler: `f_700088a8c4`, `f_70007e7448`, `f_70008a024c` | I |
| `0x700086962c` | reads `+0x38` and calls `f_70007d52bc`/`f_70007e7708` | I |
| `0x70008696f4` | message handler calling `f_700088a8c4` and `f_70007e7514` | I |
| `0x7000869830` | sets up child widget, stores `x22` at `+0x410` | I |
| `0x7000869aec` | empty function, 5 lines: 4-byte body, nothing for caller `0x70007e8704` | I |
| `0x7000869af0` | empty function, 5 lines: 4-byte body, nothing for caller `0x70007e7954` | I |
| `0x7000869af4` | reads `+0x38` and returns bool from `f_7000818b90` | I |
| `0x7000869b8c` | selects child index `x2`-2 and calls `f_70007eb350` | I |
| `0x7000869c3c` | clears `+0x38` and scales `+0x58` by 16.0 when `x3` set | I |
| `0x7000869c74` | empty function, 5 lines: 4-byte no-op body shared by 5 call sites | I |
| `0x7000869c78` | null-guarded clear of the 8-byte pointer field at `+0x38` (3 callers) | I |
| `0x7000869c84` | builds widget tree via `f_700086a150` and `f_700086b90c` | I |
| `0x700086a150` | recursive build and update calling `f_700086b970` | I |
| `0x700086a644` | handles NEW_UILightingPararms callback via `f_70008b22d0` | C |
| `0x700086a7ec` | second copy of the 3-byte-stride table copy: memcpy of [`[x0+0x38]+0x2`] entries | I |
| `0x700086a8ac` | message handler dispatching via `f_7000889f4c` and `f_700088a194` | I |
| `0x700086aa9c` | handler calling `f_700086a644` after `f_70007e7514` | I |
| `0x700086ab80` | adds child item via `f_70008b4ad0` and `f_70008a1590` | I |
| `0x700086acd0` | computes geometry from `+0x68`..`+0x74`, sets flag `0x40000` | I |
| `0x700086af24` | xor-compares flag word `+0x26`, calls `f_70007e62d4` | I |
| `0x700086b1c8` | returns 0 | I |
| `0x700086b1d0` | inserts an item at index `+0x4c` via `f_70008a1590` | I |
| `0x700086b62c` | returns 0 when `+0x70` bit 27 set, else metric | I |
| `0x700086b7b4` | sets bit 27 of `+0x70` and returns 1 | I |
| `0x700086b90c` | recursively frees children at `+0x0`/`+0x8` via `f_70008b8530` | I |
| `0x700086b970` | copies a `0xf0`-byte item record, tails `f_7000df0950` | I |
| `0x700086ba80` | zero-caller trampoline to the slot-259 `CAN_SCROLL_RIGHT` getter `f_700086ba90` | C |
| `0x700086ba90` | slot-259 registration: `NUM_ROWS`, `CURRENT_ROW` and the six `CAN_SCROLL_`* flags for the widget... | C |
| `0x700086bb48` | allocates `0x18` bytes from the pool at `+0x6d0` | I |
| `0x700086bb90` | scales `+0xde` by input float, tails `f_700086bc30` | I |
| `0x700086bc30` | recomputes widget layout when `+0xf2` set, `f_700086f488` | I |
| `0x700086bef4` | finds text node at `+0x78` and calls `f_700086bf90` | I |
| `0x700086bf90` | sets text metrics from `+0xfb` via `f_70008a1e40` | I |
| `0x700086c150` | computes from `+0xd8` with 0.5/16.0, calls `f_700086f274` | I |
| `0x700086c280` | compares `+0xf9` low 6 bits with `x1`, `f_700086f274` | I |
| `0x700086c3b0` | copies `+0xc0` into `+0x9a`, sets dirty bit `0x1000000` | I |
| `0x700086c460` | clears `+0xaa` when `+0xd0` nonzero, sets dirty bit | I |
| `0x700086c500` | clears `+0xae` when `+0xd4` nonzero, sets dirty bit | I |
| `0x700086c5a0` | copies bit 14 of `+0xf9` into `+0xd3`, sets dirty bit | I |
| `0x700086c670` | compares float `+0xe8` with `x8`, sets dirty bit | I |
| `0x700086c760` | compares float `+0xea` with `x8`, sets dirty bit | I |
| `0x700086c850` | copies `+0xc4` into `+0x9e`, sets dirty bit `0x1000000` | I |
| `0x700086c900` | divides `+0xf5` as float, sets dirty bit `0x40000` | I |
| `0x700086ca10` | divides `+0xf6` as float, sets dirty bit `0x40000` | I |
| `0x700086cb20` | copies `+0xc8` into `+0xa2`, sets dirty bit `0x40000` | I |
| `0x700086cbd0` | divides `+0xf7` as float, sets dirty bit `0x40000` | I |
| `0x700086cca0` | divides `+0xf8` as float, sets dirty bit `0x40000` | I |
| `0x700086cd70` | copies `+0xcc` into `+0xa6`, sets dirty bit `0x40000` | I |
| `0x700086ce20` | message handler sets flag `0x2000000`, calls `f_7000873058` | I |
| `0x700086d5f0` | copies an item descriptor and calls `f_7000011b50` | I |
| `0x700086d6c4` | text box draw: `f_70007e9194` and `f_70011b1024` passes | I |
| `0x700086d8e0` | forwards to `f_7000848c48` after inline setup ops | I |
| `0x700086da68` | tests `+0x26` bit 19 then calls `f_7000873058` | I |
| `0x700086dadc` | clears `+0xec`, updates text offset via `f_700086e2a0` | I |
| `0x700086db40` | visibility-gated helper: returns 0 immediately unless bit 10 of `+0x35` is set, else calls `f_700086`... | I |
| `0x700086dbe0` | text layout: `f_700086df50` and `f_700086e608` | I |
| `0x700086df50` | text layout pass: calls `f_700086dbe0` and `f_700086e608` | I |
| `0x700086e2a0` | updates text range then tails `f_7000872e8c` | I |
| `0x700086e450` | tests `+0x26` bit 19, updates range, tails `f_7000872e8c` | I |
| `0x700086e608` | clamps text start/end (`+0xe4`/`+0xe2`), sets dirty `0x40000` | I |
| `0x700086e940` | checks `+0xf2` and `+0x80`, sets dirty flag `0x40000` | I |
| `0x700086eacc` | allocates a `0x78`-byte text object via `f_70008b84b0` | I |
| `0x700086ef70` | creates and attaches a text object via `f_700086eacc` | I |
| `0x700086f160` | frees the object at `+0x70` via `f_7000848d30` | I |
| `0x700086f274` | sets text content via `f_70008491e8` and updates layout | I |
| `0x700086f488` | touches `+0x80` and `+0x70`, sets dirty `0x40000` | I |
| `0x700086f510` | maps enum `x1` (2,4,5,6) to a float scale | I |
| `0x700086f780` | computes float from text bounds `+0xe2`/`+0xf2` | I |
| `0x700086f8f0` | draw of the text-box element, comparing bit 19 of `+0x26` against `x1`'s byte; logs "... | C |
| `0x700086fd0c` | sets text (`+0xe6`=`0xffff`) and calls `f_70008a1f40`/`f_700086ef70` | I |
| `0x700086fe8c` | predicate on `+0x26` bit 19, calls `f_7000873058` | I |
| `0x700086ff20` | text box draw: `f_700087361c` then per-glyph `f_700086c150` | I |
| `0x7000870310` | text box draw: `f_7000873948` then `f_70007e62d4` | I |
| `0x70008706d0` | returns 0 | I |
| `0x70008706d8` | calls `f_700088e520` then `f_700086fd0c` to set text | I |
| `0x700087071c` | picks a text line from table and tails `f_700086f274` | I |
| `0x700087075c` | scales `+0xd8` then tails `f_7000872fac` | I |
| `0x7000870798` | null-guarded tail thunk into `f_7000872fac` | I |
| `0x70008707a4` | clears text state (`+0xa8`/`+0xe6`), tails `f_7000848514` | I |
| `0x70008707e4` | null-guarded thunk to `f_70008484bc` with the flag masked to bit 0 | I |
| `0x70008707f4` | null-guarded tail thunk into `f_7000848514` | I |
| `0x7000870800` | clears the object at `+0x30` via `f_7000848518` | I |
| `0x7000870854` | allocates and zeroes object; compares `+0x26` bit 19 with `x1` | I |
| `0x7000870974` | null-guarded tail thunk into `f_7000848e80` | I |
| `0x7000870980` | null-guarded tail thunk into `f_7000849010` | I |
| `0x700087098c` | null-guarded tail thunk into `f_70008491e0` | I |
| `0x7000870998` | opens the on-screen keyboard ("`Enter Text`") for the text box and applies the typed value throug... | C |
| `0x7000870a90` | measures a string with strlen, returns `0x18`-byte record | I |
| `0x7000870cd4` | dispatches on `x2` (<=5) after strlen, calls `f_7000899ae4` | I |
| `0x7000870f10` | measures a string and reads `+0x80`/`+0x8e` text metrics | I |
| `0x700087102c` | message handler that tails `f_7000848c48` | I |
| `0x7000871208` | null-guarded call of `f_7000848c48` with the third argument forced to 0 | I |
| `0x700087121c` | copies a text string with strncpy into `+0x8c` buffer | C |
| `0x700087129c` | clears `+0x38` and scales `+0x68` when `x3` set | I |
| `0x70008712d4` | empty function, 5 lines: 4-byte body, nothing for caller `0x70007e98f0` | I |
| `0x70008712d8` | null-guarded clear of the pointer at `+0x38` (text-box variant of `0x7000869c78`) | I |
| `0x70008712e4` | builds and updates text widget via `f_7000871760`, `f_700086b90c` | I |
| `0x7000871760` | copies item records via `f_700086b970` | I |
| `0x7000871afc` | sets flags `0x1800000` and clears the field at `-0x36` | I |
| `0x7000871b20` | draws a text box via `f_70007e9194` and `f_70011b1024` | I |
| `0x7000871e14` | third copy of the 3-byte-stride table copy using memcpy, guarded on the count at [`[x0+0x38]+0x2`] | I |
| `0x7000871ed4` | message handler calling `f_7000889f4c` and `f_700088a194` | I |
| `0x7000872068` | handler calling `f_7000871b20` after `f_70007e7514` | I |
| `0x7000872150` | adds child item via `f_70008b4ad0`, tests `+0x26` bit 19 | I |
| `0x70008722a0` | recomputes text rect from `+0x68`..`+0x76`, sets dirty | I |
| `0x7000872424` | xor-compares flag words `+0x26`, calls `f_70007e62d4` | I |
| `0x70008725f0` | returns 0 | I |
| `0x70008725f8` | returns visibility from `+0x7e` bit 23 and float test | I |
| `0x7000872640` | inserts a text item via `f_70008a1590` and `f_70008a1740` | I |
| `0x7000872900` | returns 0 when `+0x7e` bit 27 set; else metric | I |
| `0x7000872a88` | sets bit 27 of `+0x7e` and returns 1 | I |
| `0x7000872be0` | rebuilds list: `f_700083dff8`, clears `+0x40` | I |
| `0x7000872e1c` | forwards to `f_70007d4a30` and `f_7000873948` | I |
| `0x7000872e8c` | calls `f_70007d4a30` then `f_700083f0f8` | I |
| `0x7000872efc` | tests `+0x35` bit 9, reflows via `f_700083d904` | I |
| `0x7000872fac` | tests `+0x35` bit 9 and calls `f_700083da14` | I |
| `0x7000872ff8` | clears `+0x40` then tails `f_700083f0f8` | I |
| `0x7000873058` | list lookup via `f_70007d4a30`, forwards to `f_700086f780` | I |
| `0x70008731d4` | reads list via `f_70007d4a30` then `f_700083f21c` | I |
| `0x70008732d8` | list lookup `f_70007d4a30` then tail `f_700083dde4` | I |
| `0x70008733d8` | zeroes four out dwords then fills them from a lookup | I |
| `0x700087361c` | walks table cells calling `f_70008733d8` and `f_70007e6268` | I |
| `0x7000873948` | row iteration; compares a float then calls `f_7000873058` | I |
| `0x7000873bd4` | tests the `+0x38` object at `LD16[x0+0x35]` bit 9 | I |
| `0x7000873c94` | dispatches on (field&`0x3f`)==`0x24` to `f_7000834c90` or `f_700086da68` | I |
| `0x7000873cbc` | builds a text-box message from the `+0x35` flags | I |
| `0x7000873f9c` | list lookup writing an out-param at `sp+0x18` | I |
| `0x7000873ffc` | returns 3 after a guarded list lookup | I |
| `0x7000874048` | tests whether a UI element data mask is set | I |
| `0x7000874090` | queries `f_70007d4a30` into a stack temp and returns it | I |
| `0x70008740e0` | queries `f_70007d4a30` into a stack temp and returns it | I |
| `0x7000874130` | formats equipment attribute text from the `+0x208` table | I |
| `0x70008743e8` | checks slot at `+0x210` is 1..12 and formats a value | I |
| `0x7000874608` | reads attribute slot 1..9 from `+0x210` into an int out | I |
| `0x70008746a0` | reads attribute slot 1..9 at `+0x210` into a float out | I |
| `0x7000874784` | shifts 1 by the `+0x210` slot and calls `f_7001c1fb20` | I |
| `0x70008747c0` | builds a localised asset path with snprintf using the format "`%s.lang_%s`" into a `0x400`-byte buffer | C |
| `0x7000874930` | loads a localised name into a string via `f_70007da574` | I |
| `0x7000874a08` | frees the buffer at `+0x0` and nulls the pointer | C |
| `0x7000874a40` | loads a string then resolves it into a node | I |
| `0x7000874b20` | probes a `0x10`-byte-stride table for a key and writes the found element's fields through `x19` and `x22` | I |
| `0x7000874cc0` | advances a cursor then notifies `f_7000875370` | I |
| `0x7000874d28` | advances a cursor then notifies `f_7000875430` | I |
| `0x7000874d80` | adds `x1` to the cursor at `+0x8` | I |
| `0x7000874d98` | adds `x1` to the cursor at `+0x8` | I |
| `0x7000874db0` | normalises a name in place with toupper, strlen and memmove | C |
| `0x700087533c` | releases the string at `+0x0` via `f_70008b8530` and nulls it | I |
| `0x7000875370` | tests the `+0xb` bit 0 flag then calls `f_70007da5e0` | I |
| `0x700087542c` | empty function, 5 lines: 4-byte no-op body with 24 callers | I |
| `0x7000875430` | tests the `+0xb` bit 1 flag then calls `f_70007da5e0` | I |
| `0x70008754a0` | resolves the entry at `+0xc9` and tails `f_70018a38a0` | I |
| `0x700087550c` | `std::string` out_of_range stub: this`+0x73b` then the out_of_range handler `f_7000011d30`, finishing i... | C |
| `0x7000875520` | `std::string` length_error handler on this`+0x73b`, calling `f_700000e650` (two callers) | C |
| `0x7000875540` | slot-260 registration: three string properties at this`+0x37`, `+0xde6`, `+0xc9` through `f_70018a38a0` | I |
| `0x7000875588` | allocates a 1000-entry `0x3e80`-byte array and zeroes the count | C |
| `0x70008755c0` | virtual call through vtable`+0x10`, returns result != 0 | I |
| `0x7000875650` | walks the list at `+0x8` and returns a hit through `x2` | I |
| `0x70008756a0` | tests flag `+0x10` then builds a color via `f_700176e060` | I |
| `0x7000875790` | initialises a tree root: links `+0x40`, zeroes `+0x80` and `+0x90` | I |
| `0x70008757e0` | inserts four tree roots (`+0x48` to `+0x88`) from one source | I |
| `0x7000875aa8` | frees the four trees rooted at `+0x48`, `+0x58`, `+0x70`, `+0x88` | I |
| `0x7000875af0` | dispatches on the `+0xaa` dirty flag to seven update routines | I |
| `0x7000875f50` | clears flag `+0xab` then calls `f_7000875f90` and `f_700088478c` | I |
| `0x7000875f90` | early-outs on the dirty byte at `+0xaa`, otherwise runs `f_700087acd0`/`f_700087aed8` and tails f_70008... | I |
| `0x7000876030` | rebuilds the `+0xaa` list, freeing old nodes with `f_70008b8530` | I |
| `0x70008766b8` | walks the `+0xaa` list matching a key via `f_700087aed8` | I |
| `0x7000876790` | returns the pointer at `+0x20` through `x1` | I |
| `0x70008767b4` | returns the pointer at `+0x28` through `x1` | I |
| `0x70008767d8` | returns the pointer at `+0x30` through `x1` | I |
| `0x70008767fc` | returns the pointer at `+0x38` through `x1` | I |
| `0x7000876820` | membership test of a key in the `+0x48` tree | I |
| `0x70008768b0` | inserts into the `+0x40` tree using the comparator at `+0x4b0` | I |
| `0x7000876920` | destroys the tree at `+0x40`, freeing with `f_70008b84b0` | I |
| `0x7000876c60` | finds key `x1` in the `+0x60` tree by node field `+0x20` | I |
| `0x7000876ce4` | inserts into the `+0x58` tree using the comparator at `+0x4b0` | I |
| `0x7000876d50` | destroys the `+0x58` tree, freeing nodes with `f_70008b8530` | I |
| `0x7000877090` | registers an entry into four trees then updates `f_70007da830` | I |
| `0x7000877210` | returns the 32-bit value at node`+0x28` from the `+0x78` tree | I |
| `0x70008772b0` | reads node`+0x30` from the `+0x90` tree into a two-word out | I |
| `0x7000877354` | recursively destroys tree nodes, calling `f_70008773bc` per node | I |
| `0x70008773bc` | recursively frees node payloads with `f_70008b8530` | I |
| `0x7000877418` | recursively destroys the second tree via `f_70008773bc` | I |
| `0x7000877480` | recursively destroys the `+0x70` tree via `f_70008774e8` | I |
| `0x70008774e8` | recursively frees node payloads with `f_70008b8530` | I |
| `0x7000877544` | recursively destroys the `+0x88` tree via `f_70008775ac` | I |
| `0x70008775ac` | recursively frees node payloads with `f_70008b8530` | I |
| `0x7000877610` | inserts a key with `f_7000877760` then rebalances `f_7000877928` | I |
| `0x7000877760` | tree search step comparing node keys at `+0x20` | I |
| `0x7000877928` | allocates a node via `f_7000877a00` and links it | I |
| `0x7000877a00` | tree search step comparing node keys at `+0x20` | I |
| `0x7000877bd0` | inserts into the second tree and rebalances via `f_7000877928` | I |
| `0x7000877d20` | tree search step comparing node keys at `+0x20` | I |
| `0x7000877ef0` | inserts into the third tree and rebalances via `f_7000878208` | I |
| `0x7000878040` | tree search step comparing node keys at `+0x20` | I |
| `0x7000878208` | allocates a node and links it into the third tree | I |
| `0x70008782e0` | tree search step comparing node keys at `+0x20` | I |
| `0x70008784b0` | inserts into the fourth tree and rebalances via `f_70008787c8` | I |
| `0x7000878600` | tree search step comparing node keys at `+0x20` | I |
| `0x70008787c8` | allocates a node and links it into the fourth tree | I |
| `0x70008788c0` | tree search step comparing node keys at `+0x20` | I |
| `0x7000878a90` | clears the bucket chain at `+0x10`, freeing then reallocating nodes | I |
| `0x7000878d70` | allocates a `0x28`-byte node and links it at `+0x10` | I |
| `0x7000878e40` | allocates and links a new node in its bucket chain | I |
| `0x7000878f60` | allocates and links a new node in its bucket chain | I |
| `0x7000879080` | frees the chain at `x1+0x8`, calling `f_70008773bc` per node | I |
| `0x7000879130` | frees the chain at `x1+0x8`, calling `f_70008773bc` per node | I |
| `0x70008791e0` | allocates and links a new node in its bucket chain | I |
| `0x7000879300` | allocates and links a new node in its bucket chain | I |
| `0x7000879410` | allocates and links a new node in its bucket chain | I |
| `0x7000879530` | allocates and links a new node in its bucket chain | I |
| `0x700087963c` | empty function, 5 lines: 4-byte body, nothing for caller `0x70008820e0` | I |
| `0x7000879640` | empty function, 5 lines: 4-byte body, nothing for caller `0x70008824e0` | I |
| `0x7000879644` | empty function, 5 lines: 4-byte body, nothing for caller `0x7000882770` | I |
| `0x7000879648` | looks up by the 32-bit key at `+0x4` then tails `f_7000879a50` | I |
| `0x7000879680` | adjuster thunk: shifts this by `+0x8` and tail-calls `f_70008798e0` with the flag in `x3` bit 0 | I |
| `0x7000879694` | adjuster thunk: shifts this by `+0x8` and tail-calls `f_70008799a0` | I |
| `0x70008796a4` | adjuster thunk: shifts this by `+0x8` and tail-calls `f_7000879a50`; three trap sites | I |
| `0x70008796c0` | inserts a keyed entry into the `+0x60` and `+0x70` trees | I |
| `0x70008798e0` | insert wrapper: `f_70007da640` plus `f_7000879b7c` | I |
| `0x70008799a0` | insert wrapper: `f_70007da640` plus `f_7000879be4` | I |
| `0x7000879a50` | insert wrapper: `f_70007da640` plus `f_7000879c4c` | I |
| `0x7000879af4` | insert wrapper: `f_70007da664` plus `f_7000879cc0` | I |
| `0x7000879b7c` | gets a node from `f_70007da688` and inserts via `f_70007da6ac` | I |
| `0x7000879be4` | gets a node from `f_70007da688` and inserts via `f_70007da6ac` | I |
| `0x7000879c4c` | gets a node from `f_70007da688` and inserts via `f_70007da6ac` | I |
| `0x7000879cc0` | allocates a new entry then fills it via `f_7000879ef0` | I |
| `0x7000879ef0` | copies a payload into a node, freeing the old with `f_70008773bc` | I |
| `0x700087a170` | allocates a node via `f_7000888a48` and links it | I |
| `0x700087a274` | adds `x2` to the counter at `+0x8` | I |
| `0x700087a28c` | subtracts `x1` from the counter at `+0x8` | I |
| `0x700087a2a4` | adds `x1` to the counter at `+0x8` | I |
| `0x700087a2bc` | passes bit 6 of `+0x1` as a flag to `f_700087a2c8` | I |
| `0x700087a2c8` | rebuilds child widgets by walking `f_7000897080` and `f_70008974fc` | I |
| `0x700087a5d0` | resolves a child by key via `f_700087aed8` and `f_700089a370` | I |
| `0x700087a730` | iterates the chain at `+0x0` inserting through `f_700087b3d0` | I |
| `0x700087a800` | iterates the chain at `+0x0` through `f_700087b420` | I |
| `0x700087a8b0` | iterates the chain at `+0x0` through `f_700087b454` | I |
| `0x700087a960` | walks the widget list, reinserting each entry via `f_7000877090` | I |
| `0x700087acd0` | re-inserts an entry into the tree with `f_7000879af4` | I |
| `0x700087aea4` | second `+0x8` adjuster into `f_70008798e0` (bit-0 flag forwarded in `x3`) | I |
| `0x700087aeb8` | second `+0x8` adjuster into `f_70008799a0` | I |
| `0x700087aec8` | second `+0x8` adjuster into `f_7000879a50` | I |
| `0x700087aed8` | looks up the value at `+0x8` via `f_70007da640` and `f_70007d5180` | I |
| `0x700087af60` | updates child lists, dispatching on flag bit 1 of `+0x1` | I |
| `0x700087b3d0` | forwards to `f_700087b580` then tails `f_70008798e0` | I |
| `0x700087b420` | forwards to `f_700087b610` then inserts the `+0x18` sub-object | I |
| `0x700087b454` | forwards to `f_700087b6a0` then inserts the `+0x18` sub-object | I |
| `0x700087b490` | moves a key from one tree to another via `f_70008768b0` | I |
| `0x700087b580` | advances the cursor at `+0x8` through `f_700087ca44` | I |
| `0x700087b610` | subtracts from the cursor at `+0x8` through `f_700087ca6c` | I |
| `0x700087b6a0` | adds `x19` to the cursor at `+0x8` through `f_700087ca94` | I |
| `0x700087b720` | rebuilds the widget index lists and frees the old nodes | I |
| `0x700087c0d0` | computes a transform with powf, sinf, cosf, sqrtf, exp2f | C |
| `0x700087ca44` | clamps the cursor at `+0x0` by `x2` when `+0xa` is set | I |
| `0x700087ca6c` | subtracts `x1` from the cursor at `+0x0` when `+0xa` is set | I |
| `0x700087ca94` | adds `x1` to the cursor at `+0x0` when `+0xa` is set | I |
| `0x700087cac0` | animation step: reads `+0x78`, evaluates `f_700087c0d0` and `f_700087cdf0` | I |
| `0x700087cdf0` | evaluates a keyframe from the `+0x90` list via `f_70008772b0` | I |
| `0x700087cf28` | per-frame widget update: walks children and applies animation | I |
| `0x700087e7d8` | scales the u16 at `+0x18` by 16, sets flag `0x40000` | I |
| `0x700087e818` | scales the u16 at `+0x1a` by 16, sets flag `0x40000` | I |
| `0x700087e858` | scales the u16 at `+0x1c` by 16, sets flag `0x40000` | I |
| `0x700087e898` | scales the u16 at `+0x38` by 16, sets flag `0x1000000` | I |
| `0x700087e8d8` | scales the u16 at `+0x64` by 16, sets flag `0x1000000` | I |
| `0x700087e918` | scales the u16 at `+0x64` by 16, sets flag `0x1000000` | I |
| `0x700087e958` | scales the u16 at `+0x74` by 16, sets flag `0x1000000` | I |
| `0x700087e998` | scales the u16 at `+0x66` by 16, sets flag `0x1000000` | I |
| `0x700087e9d8` | scales the u16 at `+0x66` by 16, sets flag `0x1000000` | I |
| `0x700087ea18` | scales the u16 at `+0x76` by 16, sets flag `0x1000000` | I |
| `0x700087ea58` | scales the u8 at `+0x69` by 16, sets flag `0x1000000` | I |
| `0x700087ea9c` | scales the u8 at `+0x6c` by 16, sets flag `0x1000000` | I |
| `0x700087eae0` | scales the u8 at `+0x7a` by 16, sets flag `0x1000000` | I |
| `0x700087eb24` | scales the u8 at `+0x6a` by 16, sets flag `0x1000000` | I |
| `0x700087eb68` | scales the u8 at `+0x6d` by 16, sets flag `0x1000000` | I |
| `0x700087ebac` | scales the u8 at `+0x7b` by 16, sets flag `0x1000000` | I |
| `0x700087ebf0` | scales the u16 at `+0x32` by 16, sets flag `0x40000` | I |
| `0x700087ec30` | scales the u16 at `+0x38` by 16, sets flag `0x40000` | I |
| `0x700087ec70` | scales the u16 at `+0x36` by 16, sets flag `0x40000` | I |
| `0x700087ecb0` | scales the u16 at `+0x34` by 16, sets flag `0x40000` | I |
| `0x700087ecf0` | toggles bit `0x200` at `+0x11d` when bit 4 differs from `x1` | I |
| `0x700087ed44` | toggles bit `0x200` at `+0x11d` when bit 4 differs from `x1` | I |
| `0x700087ed98` | writes bit 23 of the qword at `+0x1b2` from `x1` | I |
| `0x700087ede0` | compares the two counts at `+0xa` and `+0xb` of a cursor | I |
| `0x700087ef04` | lays out text glyph runs, calling `f_70007e6df0` and `f_70007e72dc` | I |
| `0x700087f6e8` | zeroes a 12-byte out struct after `f_700087a5d0` | I |
| `0x700087f770` | empty function, 5 lines: 4-byte body, nothing for caller `0x70008820e0` | I |
| `0x700087f774` | empty function, 5 lines: 4-byte body, nothing for caller `0x70008824e0` | I |
| `0x700087f778` | empty function, 5 lines: 4-byte body, nothing for caller `0x7000882770` | I |
| `0x700087f77c` | re-inserts an entry then tails `f_7000879a50` | I |

</details>

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
