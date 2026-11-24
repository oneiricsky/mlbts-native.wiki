_This page is generated from `work/map/index/` (and `work/map/saves/schema.json` for Save schema) by `tools/map_functions_doc.py`, built from the game's own code and saves with `tools/map_roles.py` and `tools/save_schema.py`. Edit the tool, not this page._

Region B, part 2 of 4: **3,500 functions** read from their own code (270 confirmed by a string or a named callee, 3,213 inferred from the operations, 17 guesses). These are leads, not verified facts; the audit is on [Read roles](Read-roles).

Rows are in address order and folded in 256 KB bands; open the band you need. The columns are the address, the role in plain words, and the tag that says how the reader justified it.

<details>
<summary>0x7000780000 – 0x70007bffff · 331 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x70007a7374 | tail-calls f_7001844170, creating the object first if null | I |
| 0x70007a7394 | calls f_700076c360 and tail-calls f_70007215f8 | I |
| 0x70007a7af0 | drives f_70007a64b0 after an f_700183b3c0 check | I |
| 0x70007a7fa0 | checks f_700183b3c0 then calls f_700076c360 and f_7001868f48 | I |
| 0x70007a81e0 | reads +0x760+0x38 count and calls f_700181a850 | I |
| 0x70007a8264 | zeroes stack index then builds a name via f_70018263f8 | I |
| 0x70007a8510 | updates flags at +0xbd8 and calls f_7000725020 | I |
| 0x70007a8a50 | returns early when LD16[+0x760+0x38] is zero | I |
| 0x70007a8b14 | memsets 0x1e0 bytes then qsorts the filled table | I |
| 0x70007a8fa0 | computes a sinf-based angle then calls f_70018c1360 | C |
| 0x70007a9164 | reads property 0x45 then fills a record at +0x680 | I |
| 0x70007a923c | picks between the values of properties 0x45 and 0x46 | I |
| 0x70007a9284 | picks between the values of properties 0x5 and 0x45 | I |
| 0x70007a92cc | clamps x1 to 0xe then converts via f_70018c1360 | I |
| 0x70007a93a0 | clamps two values to 0xe and 0x64 | I |
| 0x70007a9464 | checks property 0x45 then zeroes the +0x8 field | I |
| 0x70007a94fc | calls f_70007a9574(0,1) then sets properties 5, 0x46, 0x49 | I |
| 0x70007a9574 | large training setup calling f_700076c1e0 and f_7001824b74 | I |
| 0x70007a9ddc | zeroes 0x4123 bytes then stores -1 at +0x4124 | I |
| 0x70007a9e00 | clears count at +0x4124 and walks a 0x60-stride list | I |
| 0x70007a9e70 | indexes table at +0x3980 by x1 and calls f_70007a9dcc | I |
| 0x70007aa010 | bounds-checks x1 against 0x72 before dispatch | I |
| 0x70007aa170 | clears +0x4124 and walks a 0x60-stride list | I |
| 0x70007aa1d0 | switches on the state at +0x4124 between 1 and 2 | I |
| 0x70007aa368 | sets the state at +0x4124 to 1 | I |
| 0x70007aa380 | writes state at +0x4124 of the object at +0xc80 | I |
| 0x70007aa4e4 | returns whether the state at +0x4124 equals 1 | I |
| 0x70007aa500 | reads the counter at +0x4128 and returns whether it is set | I |
| 0x70007aa5a0 | reads trade id at +0x44 and tail-calls f_7001863cf8 | I |
| 0x70007aa640 | switches on type 0x49, returning 2 for one case | I |
| 0x70007aa71c | resolves an id via f_700185c420 and writes byte at +0x4 | I |
| 0x70007aa790 | copies LD64[x0+0x10] to *x1 and reports non-null | I |
| 0x70007aa7b4 | checks type 0x46 and non-null +0x10 then calls f_7000671fb0 | I |
| 0x70007aa820 | five-arg variant writing byte at +0x4 of the resolved object | I |
| 0x70007aa8a4 | copies LD64[x0+0x10] to *x1 and returns a flag | I |
| 0x70007aa8c8 | copies LD64[x0+0x8] to *x1 and returns a flag | I |
| 0x70007aa8ec | dispatches on type 0x40, returning 0xb for one case | I |
| 0x70007aaa6c | checks type 0x40 then calls f_7000741fc0 and f_700073d800 | I |
| 0x70007aab80 | checks type 0x40 then calls f_7000725020 and f_7000723a9c | I |
| 0x70007aac5c | resolves an id via f_700185c420 and writes byte at +0x4 | I |
| 0x70007aacd0 | checks type 0x4f then calls f_700079b5d0 and f_700184f534 | I |
| 0x70007aad40 | resolves an id via f_700185c420 and writes byte at +0x4 | I |
| 0x70007aadb4 | checks type 0x50 then calls f_700184f534 and f_700184f5d8 | I |
| 0x70007aae20 | five-arg variant writing byte at +0x4 of the resolved object | I |
| 0x70007aaebc | checks type 0x42 then calls f_7001825f60 and f_7000741fc0 | I |
| 0x70007aaf8c | dispatches on type 0x42, returning 9 for one case | I |
| 0x70007ab100 | checks type 0x42 and reads the table at +0xda8 | I |
| 0x70007ab208 | reads id at +0x44 from the +0xda8 table, tail-calls f_7001863cf8 | I |
| 0x70007ab2a8 | checks type 0x4a then calls f_700078f658 on +0x8 | I |
| 0x70007ab2d4 | checks type 0x4a then calls f_7000780e30 with 0 | I |
| 0x70007ab300 | checks type 0x4a, reads +0x4c and calls f_700079ea78 | I |
| 0x70007ab340 | checks type 0x4a then calls f_7000725020 and f_7000725630 | I |
| 0x70007ab3fc | reads id at +0x44 and calls f_7001863cf8 via +0xda8 | I |
| 0x70007ab4b4 | checks type 0x4c then calls f_7000725020 and f_7000725630 | I |
| 0x70007ab5f0 | checks type 0x4c then calls f_700076c680 and f_7001863f8c | I |
| 0x70007ab790 | zero-fills an object and stores x8+0x458 at +0x0 | I |
| 0x70007ab7bc | installs the vtable then frees the buffer at +0x8 | I |
| 0x70007ab808 | destroys the base object then calls f_7001541118 | I |
| 0x70007ab834 | bounds-checks index x1 against 8 then calls f_70016bed70 | I |
| 0x70007ab8a4 | bounds-checks index against 8 and writes a table entry to *x2 | I |
| 0x70007ab8d8 | bounds-checks index x1 against 8 then calls f_70016bed70 | I |
| 0x70007ab948 | allocates a new[] buffer, memsets it and copies entries | I |
| 0x70007abba8 | frees the buffer at +0x8 and zeroes the fields | I |
| 0x70007abbe4 | calls f_70016bd310 on +0x10 then tail-calls it again | I |
| 0x70007abca4 | table lookup LD32[base+x0*4] in one of two tables | I |
| 0x70007abcd4 | returns LD32[+0x5c0 + x0*4] for x0 at most 4 | I |
| 0x70007abcf4 | returns 1 when x0 is 1 or 2, else 0 | I |
| 0x70007ac1f0 | validates index x1 then calls f_70007ce630 and f_70017cc990 | I |
| 0x70007ac3d0 | same index validation, then calls f_70006610fc | I |
| 0x70007ac518 | destroys sub-objects then tail-calls f_70016c0640 | I |
| 0x70007aca2c | reallocates the buffer at +0x8, memsets and copies entries | I |
| 0x70007acc1c | zero-initialises a 0x21-byte record and stores x8 at +0x10 | I |
| 0x70007acc38 | allocates with operator new and installs it at +0x1b0 | I |
| 0x70007acc80 | frees the object at +0x1b0 and clears the slot | I |
| 0x70007accbc | returns the pointer at +0x1b0 through *x0 | I |
| 0x70007accec | returns LD64[object at +0x1b0] through *x1 | I |
| 0x70007acd20 | returns LD64[obj+0x8] through *x1 from slot +0x1b0 | I |
| 0x70007acd60 | creates colour entries at +0x1b0 via f_70007ac1f0 | I |
| 0x70007acec0 | returns early unless both pointers exist, then calls f_70007ac1f0 | I |
| 0x70007acf14 | tail-calls f_70007aca2c when the pointer is non-null | I |
| 0x70007acf24 | calls f_70016aa518 on the +0x8 and +0x10 sub-objects | I |
| 0x70007acf5c | forwards to f_70007ae464 and f_70007ac82c | I |
| 0x70007ad064 | resolves index via f_700185c420 then calls f_70017cca4c | I |
| 0x70007ad100 | validates index via f_700185c420 then calls f_70007ce630 | I |
| 0x70007ad160 | resolves an entry then calls f_70007ab8a4 and f_70017cc990 | I |
| 0x70007ad2c8 | calls f_70007ad160 then f_70017cca4c | I |
| 0x70007ad3b4 | validates index then calls f_70017cca4c and f_7000661c9c | I |
| 0x70007ad450 | allocates a 0x60-byte object then rebuilds the colour list | I |
| 0x70007ad510 | returns early unless the flag at +0x20 is set | I |
| 0x70007ad64c | validates index then calls f_70007abbe4 and f_70007ad160 | I |
| 0x70007ad704 | validates index then updates the colour via f_70017cca4c | I |
| 0x70007ad80c | fetches the object at +0x1b0 then calls f_70007ac1f0 | I |
| 0x70007ad8bc | validates the index at +0x10 and checks the +0x18 pointer | I |
| 0x70007ad8fc | re-indexes when x1 is set, storing the new index at +0x10 | I |
| 0x70007ad984 | walks the colour list, warning on an invalid MLB colour index | C |
| 0x70007adb48 | destroys via f_70007adb44 then calls f_7001541118 | I |
| 0x70007ade84 | indexes byte table at +0x5f9 and maps special colour indices | I |
| 0x70007adf64 | selects uniform slot at +0x8 or +0x170 by attribute index | I |
| 0x70007ae414 | calls f_70007ae464 with flag 1 and returns 0 | I |
| 0x70007ae464 | validates index then updates the UI colour widgets | I |
| 0x70007ae550 | calls f_70007ae464 then f_70016bd060 and f_70016bd600 | I |
| 0x70007ae5bc | indexes byte table at +0x7a0 using f_700076bd10 result minus 1 | I |
| 0x70007ae650 | sets two fields at +0x760 then tail-calls f_7000712ae0 | I |
| 0x70007ae688 | returns the pointer at +0x1d8 through *x0 | I |
| 0x70007ae6b8 | allocates with operator new and installs it at +0x1d8 | I |
| 0x70007ae708 | frees the object at +0x1d8 after f_70007a9e70 | I |
| 0x70007aee60 | checks type 0x29 then calls f_7000744d00 and f_70007aff94 | I |
| 0x70007af170 | sets property 0x1b from the f_700076c650 result | I |
| 0x70007af1b0 | checks type 0x29 then calls f_700185e864 and f_700185e90c | I |
| 0x70007af430 | reads stats at +0x760 and calls f_700183e8e0 and f_700183de98 | I |
| 0x70007af6ec | checks object 0x42 exists, then calls f_70007b02a0 twice | I |
| 0x70007af724 | forwards to f_7000781054 and returns 0 | I |
| 0x70007afba8 | forwards to f_700065dfc0 and returns 0 | I |
| 0x70007afbc0 | forwards to f_7000662830 and returns 0 | I |
| 0x70007afbd8 | forwards to f_70006e0448 and returns 0 | I |
| 0x70007afbf0 | forwards to the FEMALE_ROSTERS option query f_7000759650 | C |
| 0x70007afc14 | range-checks index against 4 then calls f_70007afc94 | I |
| 0x70007afc50 | same index guard, larger body indexing 0x1e0-stride array | I |
| 0x70007aff94 | stores lookup result at +0x1e0 entry and 1 at +0x10 | I |
| 0x70007afff0 | index guard, f_70007afc94 then 0x1e0-stride access | I |
| 0x70007b0024 | tests bit 0 from f_700185a744 then three more calls | I |
| 0x70007b0080 | guarded by f_700185a744, runs four-call lookup sequence | I |
| 0x70007b01c0 | zeroes out-param at x29+0x18 then six-call helper sequence | I |
| 0x70007b02a0 | reads field +0x6c0, queries f_700181acf0 size 0x20, then f_70018491d0 | I |
| 0x70007b0330 | calls f_700065a980 only when f_70018260f0 returns false | I |
| 0x70007b0350 | forwards to f_7000741f40 and returns 0 | I |
| 0x70007b0368 | when f_700075aaac true, calls end_date_selected handler f_700075e64c | C |
| 0x70007b03a0 | large routine: saves many registers, calls six helpers | H |
| 0x70007b08c0 | guarded by f_700075aaac, calls f_700075e2fc then f_700077c534 | I |
| 0x70007b0a3c | forwards to f_7000766450 and returns 0 | I |
| 0x70007b0a54 | forwards to f_700077c790 and returns 0 | I |
| 0x70007b0a6c | calls f_7001824c18 with arguments 0x14 and 0x4 | I |
| 0x70007b0a8c | forwards to f_70006eb224 and returns 0 | I |
| 0x70007b0aa4 | forwards to f_70006eed90 and returns 0 | I |
| 0x70007b0ac0 | calls f_7001824c18(0x14,2), f_70007698d8, then long reset chain | I |
| 0x70007b0d04 | calls f_7001864be0 only when f_7001864c78 succeeds | I |
| 0x70007b0d40 | passes 1 to f_7000758714 then runs five-call setup | I |
| 0x70007b0ed0 | reads list at +0x6c0 and loops calling f_700070a2d0 | I |
| 0x70007b0f40 | calls f_7000708cf4 for indices 0, 1, 2 then more | I |
| 0x70007b1050 | reads count at +0x760+0x38, returns early below 1 | I |
| 0x70007b10d0 | calls f_700071ebb0 then f_70007565a0 with two zeros | I |
| 0x70007b10f4 | null-checks +0x350 object and LD16[+0x30], then f_7001835740 | I |
| 0x70007b12c0 | clears byte +0xc4 and halfword +0xc2 on object from f_70006ef4a0 | I |
| 0x70007b1300 | loops over list at +0xda8 calling four helpers per item | I |
| 0x70007b139c | forwards to f_7000768400 and returns 0 | I |
| 0x70007b13b4 | calls f_7000780cf8 with 0 and returns 0 | I |
| 0x70007b13d0 | calls f_70007d0360 for ascending index pairs | I |
| 0x70007b154c | resets via f_700068ac70 then conditionally calls f_70007ad450 | I |
| 0x70007b1580 | conditionally calls f_70007ad510 when f_70007accbc succeeds | I |
| 0x70007b15b0 | six-call franchise init ending in tail f_7000744d00 (InitPlayers) | C |
| 0x70007b15dc | franchise reset sequence ending in tail f_70007b02a0 | C |
| 0x70007b1620 | memsets 0xd070 bytes then initialises five sub-objects | I |
| 0x70007b1870 | memsets a large block then six-call initialisation | I |
| 0x70007b2330 | fills records then sorts them with qsort | I |
| 0x70007b2510 | walks list comparing field +0x50 with strcmp | I |
| 0x70007b2660 | clears +0x640, reads count +0x38, sorts with qsort | I |
| 0x70007b2724 | stores byte x1 to x2 when <=0xc7, returns 1 | I |
| 0x70007b2760 | type 0x4d handler dispatching through four callees | I |
| 0x70007b2810 | copies field +0x8 to out pointer x1, returns 1 if set | I |
| 0x70007b2834 | type 0x48 handler across six callees | I |
| 0x70007b2948 | type 0x6b handler calling five helpers including f_700079fc10 | I |
| 0x70007b2a0c | conditionally calls f_700075c35c when f_700075aaac succeeds | I |
| 0x70007b2a40 | type 2 handler reads byte +0x5 and calls f_70006f91a8 | I |
| 0x70007b2a90 | type 0x51 handler passes field +0x8 to f_700071ea90 | I |
| 0x70007b2ac4 | type 0x53 handler passes field +0x8 to f_70007589d0 | I |
| 0x70007b2af0 | type 0x52 handler calls f_70007567f0 with field +0x8 and 1 | I |
| 0x70007b2b24 | type 0x54 handler calls f_700071ea90 and f_70007565a0 | I |
| 0x70007b2b64 | type 0x55 handler making five helper calls | I |
| 0x70007b2c20 | type 0x55 handler reading +0x8 then f_700070f478 | I |
| 0x70007b2c80 | type 0x55 handler with four-call f_7000725630 chain | I |
| 0x70007b2d48 | copies field +0x8 to out pointer x1, returns 1 if set | I |
| 0x70007b2d70 | formats two name strings then runs five-call sequence | I |
| 0x70007b2e98 | conditionally formats %s %s via f_70006fbad8 | I |
| 0x70007b2ecc | conditionally formats %s %s via f_70006fba10 | I |
| 0x70007b2f00 | type 0x5f handler calling six helpers including f_70006f5520 | I |
| 0x70007b2fb0 | guards count +0x760+0x38 then runs four-call update | I |
| 0x70007b30c0 | type 0x5b handler, 266-op body across six callees | I |
| 0x70007b35a0 | type 0x5b handler calling f_70006f4fd4 | I |
| 0x70007b3634 | conditionally formats %s %s via f_70006fbba0 | I |
| 0x70007b3668 | forwards to error reporter f_7000707ad0 (player not found) | C |
| 0x70007b37d0 | zeroes flag at x29+0x1c then six-call lookup | I |
| 0x70007b3908 | type 0x65 handler passes field +0x8 to f_7000708018 | I |
| 0x70007b3934 | type 0x61 handler with five helper calls | I |
| 0x70007b3a10 | type 0x62 handler with five calls including f_700079fc10 | I |
| 0x70007b3ab0 | conditionally calls f_70006fc59c when f_70006ef4a0 succeeds | I |
| 0x70007b3ae4 | calls f_7000717f8c with arguments 2 and 0 | I |
| 0x70007b3b04 | forwards to f_7000717d50 and returns 0 | I |
| 0x70007b3e5c | conditionally calls f_70006fc728 when f_70006ef4a0 succeeds | I |
| 0x70007b3e90 | type 0x38 handler with five calls including f_700079fc10 | I |
| 0x70007b3f38 | conditionally formats %s %s via f_70006fbc68 | I |
| 0x70007b3f6c | forwards to f_700071fad0 with its string table | C |
| 0x70007b3f84 | calls f_7000757230 with 0 and returns 0 | I |
| 0x70007b3fa0 | type 0x69 handler with six calls including f_700079fc10 | I |
| 0x70007b408c | type 0x6c handler calling f_7000741fc0 last | I |
| 0x70007b4150 | type 0x6c handler with four calls ending f_7000725630 | I |
| 0x70007b4200 | type 0x6a handler with five calls including f_700079fc10 | I |
| 0x70007b42a0 | stores object at +0xca0 then two virtual calls, tail f_70007aa170 | I |
| 0x70007b4344 | stores object at +0xca0 then tail-dispatches vtable +0x28 | I |
| 0x70007b4384 | stores object at +0xca0 then tail-dispatches vtable +0x30 | I |
| 0x70007b43c4 | copies pointer at +0x200 to out x0, returns 1 if set | I |
| 0x70007b43f4 | loads pointer at +0x200, else allocates via operator new | I |
| 0x70007b4444 | loads object at +0x200 and virtual-calls vtable +0x8 | I |
| 0x70007b447c | vtable slot 3 handler: memset plus six calls, 1452 ops | I |
| 0x70007b66d0 | calls f_7000769874 then reads +0x350 object when enabled | I |
| 0x70007b6730 | forwards to f_70006e0448 and returns 0 | I |
| 0x70007b6748 | calls f_70006e0448 then f_70006e0480 | I |
| 0x70007b6764 | runs five setters starting with f_70006526d0 and 1 | I |
| 0x70007b67ac | forwards to f_7000663ebc and returns 0 | I |
| 0x70007b67c4 | calls four reset helpers, passing 1 to f_7000780cf8 | I |
| 0x70007b67ec | forwards to f_700065a980 and returns 0 | I |
| 0x70007b6810 | loops over list at +0x970 with counter 0x13 calling f_700076ca50 | I |
| 0x70007b68c8 | conditionally calls f_70006f9bec when f_70006ef4a0 succeeds | I |
| 0x70007b68fc | forwards to f_7000702770 and returns 0 | I |
| 0x70007b6914 | type 0 handler checks +0x8 against 1 then formats name | I |
| 0x70007b696c | calls f_70007021fc only for objects with type id 0 | I |
| 0x70007b69a0 | sets up slot 0x27 then writes halfword at +0x30 | I |
| 0x70007b6a1c | calls f_70007668a0 then f_7000766730 | I |
| 0x70007b6a38 | forwards to f_7000766680 and returns 0 | I |
| 0x70007b6a50 | forwards to f_70007444f0 and returns 0 | I |
| 0x70007b6a68 | type 9 object with field +0x8 == 5 goes to f_700079e7f8 | I |
| 0x70007b6ab0 | huge routine saving twelve vector registers, six calls | H |
| 0x70007b706c | type 9 handler passes field +0x8 to f_70006dfcf0 | I |
| 0x70007b70b8 | compares 16-bit count from f_70007695b8 against f_7000717810 | I |
| 0x70007b70f8 | same count guard, then f_7000762240 and f_7000668c90 | I |
| 0x70007b7140 | when f_700184f534 succeeds, memsets through f_700184f528 | I |
| 0x70007b7174 | forwards to f_7000759c10 and returns 0 | I |
| 0x70007b718c | forwards to f_700076a1e0 and returns 0 | I |
| 0x70007b71a4 | forwards to f_70006b9840 and returns 0 | I |
| 0x70007b71bc | forwards to f_700071f8d0 and returns 0 | I |
| 0x70007b71e0 | walks list via index at +0x208 then zeroes it | I |
| 0x70007b72a0 | guards count at +0x760+0x38 then tails f_7000713ad0 | I |
| 0x70007b73f0 | reads +0x350 object after f_70007695f8 false, four calls | I |
| 0x70007b7488 | forwards to f_70007d0870 and returns 0 | I |
| 0x70007b74a0 | reads list at +0xda8 and runs 88-op update over six callees | I |
| 0x70007b762c | branches on f_70007695f8/f_70007d02e8, then calls f_70007d01e0 | I |
| 0x70007b7750 | when both guard checks false, memsets and fills via f_7000763300 | I |
| 0x70007b7828 | when f_700182e3d4 succeeds, calls f_700182e3d0 | I |
| 0x70007b785c | conditionally calls f_70006f1a20 when f_70006ef4a0 succeeds | I |
| 0x70007b7890 | forwards to f_700071ebb0 and returns 0 | I |
| 0x70007b78a8 | calls f_70007565a0 with two zero arguments | I |
| 0x70007b78d0 | zeroes flag then loops filtered by 0xffff calling f_70018450e8 | I |
| 0x70007b79f0 | large routine starting f_70007454f4 over 188-op body | I |
| 0x70007b7d20 | when f_7000769680 true, compares counts then f_7000668ef0 | I |
| 0x70007b7d64 | calls f_7000780e30 with 0 and returns 0 | I |
| 0x70007b7d80 | two guard calls then 64-bit compare and f_70006b532c | I |
| 0x70007b7e40 | checks halfword +0x32 against 0x1e then calls f_70007a8b14 | I |
| 0x70007b7e90 | forwards to f_70007a8510 and returns 0 | I |
| 0x70007b7ea8 | large routine calling f_70007454f4, f_7000745114, f_7000755c70 | H |
| 0x70007b8220 | zeroes out-param then six-call update when f_7000725020 succeeds | I |
| 0x70007b8300 | forwards to f_7000706740 and returns 0 | I |
| 0x70007b8318 | when lookup 0x14 returns 4, calls f_70007a0760 | I |
| 0x70007b8344 | calls f_7000758a70 then f_70007097d0 | I |
| 0x70007b8360 | calls f_70007821f0 only when f_70018199e4 is false | I |
| 0x70007b8380 | calls f_700077b2f0 then f_700077c534 | I |
| 0x70007b839c | zeroes flag, sets 0xffff filters, then five-call query | I |
| 0x70007b8440 | when lookup 0x14 returns 4, reads +0x350 and calls f_7000740a60 | I |
| 0x70007b84a4 | forwards to f_7000de7bd8 and returns 0 | I |
| 0x70007b84bc | walks objects of type 0x12..0x16 testing byte +0xc | I |
| 0x70007b8520 | reads halfword +0x34 of +0x350 object then f_7000684260 | I |
| 0x70007b865c | forwards to f_7000736be0 and returns 0 | I |
| 0x70007b8680 | huge handler, 550 ops, over the +0x350 object | I |
| 0x70007b8f20 | checks +0x34 then calls f_70006823f0 on +0x350 object | I |
| 0x70007b8fc0 | calls four reset helpers in sequence | I |
| 0x70007b8ff0 | guards count at +0x760+0x38 then calls f_70018377b0 | I |
| 0x70007b906c | zeroes flag and runs 98-op filtered query ending f_70018119b0 | I |
| 0x70007b9204 | when lookup 0x13 is not 3, retries then f_70007aa010 | I |
| 0x70007b9284 | checks halfword +0x34 against 5 then calls f_70007aa010 | I |
| 0x70007b9304 | queries type 0xc with 0xffff bounds then f_700071a7d0 | I |
| 0x70007b9330 | checks +0x34 is at least 6 then calls f_7000684ed0 | I |
| 0x70007b9380 | zeroes flag then 143-op update over six callees | I |
| 0x70007b9608 | zeroes locals, runs filtered query then f_700071ebb0 | I |
| 0x70007b9674 | zeroes locals, runs filtered query then f_70007565a0 | I |
| 0x70007b96e8 | forwards to f_700066e15c and returns 0 | I |
| 0x70007b9700 | forwards to f_70006b9130 and returns 0 | I |
| 0x70007b9718 | calls f_70007719f8 then f_70006e28c0 | I |
| 0x70007b9734 | calls f_70006b95a0 only when both guard checks fail | I |
| 0x70007b9760 | large routine over list at +0xda0 with six callees | I |
| 0x70007b9b7c | forwards to f_7000765360 logging home notable player | C |
| 0x70007b9b94 | calls f_7000769db0 then f_700076a530 with 1 | I |
| 0x70007b9bb4 | looks up object 2, offsets +0x760, calls f_700181acf0 | I |
| 0x70007b9c30 | 187-op routine over six callees, null-guarded | I |
| 0x70007b9f2c | type 0x11 handler writing bytes at x29+0x1d and +0x1e | I |
| 0x70007ba184 | calls f_700075890c for lookup results 1 and 2 | I |
| 0x70007ba1b0 | builds INV_ANON string list at +0x730 using strlen | C |
| 0x70007ba4f0 | parses upper-case numeric strings with snprintf, toupper, atof | C |
| 0x70007baa90 | fills 0x2d0 bytes of 24-byte records at +0x538 with sentinel | I |
| 0x70007baabc | validates ids <=0x1d and <=2, stores pair in 0x18-stride table | I |
| 0x70007baaf0 | starts with lookup 1 and f_700185bc80 guard, four calls | I |
| 0x70007bac18 | fetches objects 1 and 2 then calls f_700070ce84 | I |
| 0x70007bace8 | 91-op routine between objects 1 and 2, five calls | I |
| 0x70007bae84 | 313-op routine starting from lookup 1 with six callees | I |
| 0x70007bb36c | forwards to f_700065a980 and returns 0 | I |
| 0x70007bb384 | type 0x12 object with byte +0x5 set goes to f_70007b0080 | I |
| 0x70007bb3bc | type 0x12 handler calling f_7001860228 and f_7001860288 | I |
| 0x70007bb464 | invokes callback stored at +0x210 with argument from +0x218 | I |
| 0x70007bb498 | invokes callback stored at +0x210 with argument from +0x218 | I |
| 0x70007bb4cc | stores callback and context pair at +0x210 and +0x218 | I |
| 0x70007bb4f4 | clears paired pointers at +0xc70/+0xc78 when both match | I |
| 0x70007bb524 | reads mode from f_700074bad0, resolves with f_7000745fb4 | I |
| 0x70007bb5a0 | 96-op routine keyed on f_700074bad0 result | I |
| 0x70007bb740 | forwards to f_700065a980 and returns 0 | I |
| 0x70007bb758 | when f_700074bad0 result is 4..10, calls f_70007b0080 | I |
| 0x70007bb784 | type 0x19 handler calling f_700181ad34 and f_700185db90 | I |
| 0x70007bb804 | type 0x1a handler formats "%s (%s)" from field +0x10 | I |
| 0x70007bb860 | type 0x1a handler passes object field +0x8 to f_700070ce84 | I |
| 0x70007bb910 | type 0x1a handler, 359-op body across six callees | I |
| 0x70007bbeec | type 0x1a handler masks +0x10 with 0xfffffffe then f_70007b0024 | I |
| 0x70007bbf30 | calls f_7000707154 then f_7000707250 | I |
| 0x70007bbf4c | type 0x1c handler checking field +0xc == 0xa, five calls | I |
| 0x70007bbfc0 | very large 1120-op handler branching on value 9, six callees | I |
| 0x70007bd150 | clears memory with memset then calls six helpers | I |
| 0x70007bd630 | null-guarded routine calling six helpers, returns 0 | I |
| 0x70007bd950 | initialises subsystem via f_7001812c90(0xf,0xffff,0xffff) | I |
| 0x70007bdc28 | compares argument with 0xd9 then calls f_700076ce78 | I |
| 0x70007bdc6c | queries f_7001824b74(0x1) and returns flag 1 | I |
| 0x70007bdd4c | reads setting 0x13 byte and branches on equal 1 | I |
| 0x70007bde50 | out-param writer storing x8 at x3 when x2<6 | I |
| 0x70007bdeb8 | writes two out-params and tests (x1&0xfe) | I |
| 0x70007be284 | clears struct fields from +0x0 to +0x1f0 | I |
| 0x70007beee0 | clears struct via f_70007be284 then strncpy a name | C |
| 0x70007bf3a0 | indexes array at [x11+0xd48] with 0xc08 stride | I |
| 0x70007bf510 | type-0x20 handler passing field +0x8 to f_700185db90 | I |
| 0x70007bf560 | type-0x21 handler reading field +0x8 then six calls | I |
| 0x70007bf648 | tests two predicates then calls with 0x14/4 | I |
| 0x70007bf690 | loops counter to 0x1e calling f_70017cd080 | I |
| 0x70007bf6e0 | reads count at +0x760+0x38 and skips below 1 | I |
| 0x70007bf758 | type-0xd handler forwarding to format call f_70006fa4d8 | I |
| 0x70007bf7b0 | type-0xd handler calling six helpers | I |
| 0x70007bf970 | type-0xd handler reading +0x8 then f_7000755120 | I |
| 0x70007bfaa0 | type-0xd handler formatting %s (%s) via f_70006fa860 | C |
| 0x70007bfbb0 | large type-0xd handler testing flag at +0x8 | I |

</details>
<details>
<summary>0x70007c0000 – 0x70007fffff · 870 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x70007c0210 | loops 30 times calling f_70007457b0 per index | I |
| 0x70007c0280 | type-0xd handler with 409 ops calling six helpers | I |
| 0x70007c08f0 | type-0xd handler calling five helpers | I |
| 0x70007c0bd0 | calls four f_700186xxxx helpers in sequence | I |
| 0x70007c0d5c | calls f_7000719e00 when setting 0x14 equals 6 | I |
| 0x70007c0e90 | calls f_7000706e90 when setting 0x14 equals 6 | I |
| 0x70007c0ec0 | type-0xe handler calling six helpers | I |
| 0x70007c1060 | type-0xf handler calling two f_7001852xxx helpers | I |
| 0x70007c1128 | type-0x22 handler passing byte +0x5 to f_7000751370 | I |
| 0x70007c1154 | queries f_700066cc70 then forwards out-param to f_7000431610 | I |
| 0x70007c1188 | calls f_70017bc698 on object+0x7a8 | I |
| 0x70007c11a8 | type-0x1b check then calls f_7001824c18 | I |
| 0x70007c11f0 | null-guarded routine calling six f_70018xxxx helpers | I |
| 0x70007c1490 | clears local +0x18 then tests f_70018356fc result | I |
| 0x70007c1520 | type-0x1e handler calling f_70007c1490 and five helpers | I |
| 0x70007c1718 | type-0x15 handler calling five helpers | I |
| 0x70007c18f8 | type-0x15 handler forwarding to f_70006f72f8 | I |
| 0x70007c1950 | type-0x15 handler testing flag at +0x8 | I |
| 0x70007c1b4c | calls f_7000672ed0 then f_7000673e70 | I |
| 0x70007c1b68 | reads setting 1 and tests f_700185bc90 on +0x350 | I |
| 0x70007c1bc0 | when f_700076bd50 returns 3 passes [x0+0xc80] and 0x28 | I |
| 0x70007c1bf4 | thunk calling f_7000663ebc | I |
| 0x70007c1c0c | thunk calling f_70004409a0 | I |
| 0x70007c1c24 | walks list at +0x350 copying 16-bit fields to +0x20 | I |
| 0x70007c1d84 | thunk calling f_7000de7c28 | I |
| 0x70007c1da0 | reads count at +0x760+0x38 then tail f_70005b19d0 | I |
| 0x70007c2190 | calls f_7001824c18(0x14,0x9) then uses +0x350 | I |
| 0x70007c22a0 | writes AmateurProgression_%d.txt via f_7000652a90 | C |
| 0x70007c23d0 | reads count at +0x760+0x40 and loops when >=1 | I |
| 0x70007c246c | thunk calling f_70007b1870 | I |
| 0x70007c2490 | calls pow then scales values | C |
| 0x70007c25c0 | thunk calling f_70007a81e0 | I |
| 0x70007c25e0 | reads count at +0x760+0x38 then calls five helpers | I |
| 0x70007c26e8 | thunk calling f_7000743200 | I |
| 0x70007c2994 | calls f_7000703a30 for indices 0,1,2 onward | I |
| 0x70007c2a98 | calls f_7000780e30(0) then f_700077ac2c(1) | I |
| 0x70007c2abc | thunk calling f_7001863910 | I |
| 0x70007c2ad4 | thunk calling f_700073b1e0 | I |
| 0x70007c2af0 | memsets 0xd070 bytes then qsorts the table | C |
| 0x70007c2c78 | thunk calling f_700073b030 | I |
| 0x70007c2c90 | formats %d.%dM via f_70006fb50c after query | C |
| 0x70007c2cd0 | loops over list at +0xda8 calling f_7000723a9c | I |
| 0x70007c2d70 | loops calling six f_700185a setters | I |
| 0x70007c2e34 | thunk calling f_7001860400 | I |
| 0x70007c2e4c | calls five f_70007xxxx helpers in sequence | I |
| 0x70007c2e74 | thunk calling f_70006767d0 | I |
| 0x70007c2e8c | forwards constants 0x14 and 0xe to f_7001824c18 | I |
| 0x70007c2eac | thunk calling f_700065dfc0 | I |
| 0x70007c2ec4 | thunk calling f_70006abf30 | I |
| 0x70007c2edc | calls f_7000679db0(2,0) then packs 0x4b40 constant | I |
| 0x70007c3210 | calls f_700071ebb0 then f_70007565a0(0,0) | I |
| 0x70007c3234 | thunk calling f_700077ccf0 | I |
| 0x70007c324c | queries f_70006ef4a0 then calls f_70006fbfa4 | I |
| 0x70007c3280 | thunk calling f_700071a340 | I |
| 0x70007c3298 | queries f_70006ef4a0 then calls f_70006fc09c | I |
| 0x70007c32cc | forwards constants 0x14 and 5 to f_7001824c18 | I |
| 0x70007c32ec | calls f_70005e6b40(0x12) with stack flag 1 | I |
| 0x70007c3324 | calls f_7000657800 then f_70007183b0 | I |
| 0x70007c3340 | forwards (1,0) to f_7000717f8c | I |
| 0x70007c3360 | thunk calling f_7000717d50 | I |
| 0x70007c3380 | calls f_7001824c18(0x14,4) then four helpers | I |
| 0x70007c34dc | queries f_70006ef4a0 then calls f_70006fc204 | I |
| 0x70007c3510 | calls f_70005e6b40(0x12) with flag byte 0 | I |
| 0x70007c3544 | logs *** 2-way Player *** via f_700066a5c0 | C |
| 0x70007c3794 | forwards constants 0x14 and 3 to f_7001824c18 | I |
| 0x70007c37b4 | queries f_70006ef4a0 then calls f_70006fa71c | I |
| 0x70007c37e8 | thunk calling f_700073ae8c | I |
| 0x70007c3800 | thunk calling f_7000741f40 | I |
| 0x70007c3818 | calls f_7001824c18(0x14,0xa) then two helpers | I |
| 0x70007c3840 | type-0x3d handler calling six helpers | I |
| 0x70007c3a20 | out-param predicate: returns whether [x0+0x10] non-zero | I |
| 0x70007c3a44 | type-0x43 handler calling six helpers | I |
| 0x70007c3c34 | type-0x43 handler reading +0x10 then f_700070f478 | I |
| 0x70007c3c88 | type-0x44 handler calling five helpers | I |
| 0x70007c3df8 | type-0x44 handler dereferencing +0x10 then two calls | I |
| 0x70007c3e38 | tests byte at +0x72f then calls two f_700079 helpers | I |
| 0x70007c3ea0 | type-0x44 handler looping with f_7000723a9c | I |
| 0x70007c3f70 | guarded type-0x44 handler calling five helpers | I |
| 0x70007c403c | type-0x45 handler passing +0x8 and +0x10 to f_700079b5d0 | I |
| 0x70007c4070 | type-0x45 handler writing 32-bit field at +0x70 | I |
| 0x70007c40f4 | type-0x4b handler passing LD32[x19+0x4c] to f_7000795260 | I |
| 0x70007c4150 | guarded by f_700076c360(0,1); ends in f_7000741f40 | I |
| 0x70007c4690 | type-0x6f handler calling five f_70007acxxx helpers | I |
| 0x70007c46f8 | type-0x72 handler calling f_70007ad80c | I |
| 0x70007c474c | out-param: returns object at +0xa30 | I |
| 0x70007c477c | allocates with operator new then copies [x19+0xa30] | C |
| 0x70007c47cc | virtual call through slot +0x8 of object at +0xa30 | I |
| 0x70007c4804 | RTTS player-data init: memset and Initializing RttsPlayerData log | C |
| 0x70007c6fa0 | out-param: returns object at +0xa38 | I |
| 0x70007c6fd0 | allocates with operator new then copies [x19+0xa38] | C |
| 0x70007c7020 | virtual call on +0xa38 object then tail f_70007a9e70 | I |
| 0x70007c77a8 | type-0x17 handler calling six helpers | I |
| 0x70007c7938 | type-0x18 handler calling six helpers | I |
| 0x70007c7dc0 | walks list at +0x6c0 calling f_70006abb1c per entry | I |
| 0x70007c80d0 | reads count at +0x760+0x38 and loops when >=1 | I |
| 0x70007c8160 | loops over list at +0x6c0 calling f_7000735980 | I |
| 0x70007c81d0 | demo-game setup routine making six helper calls | I |
| 0x70007c8498 | calls f_70005398c0 and stores result byte at +0xa40 | I |
| 0x70007c84e8 | lazy singleton init with __cxa_guard acquire/release | C |
| 0x70007c8674 | thread-safe lazy construction of object at +0xc80 | C |
| 0x70007c8760 | zeroes 0x50-byte block and two 16-bit fields | I |
| 0x70007c87a4 | sets a byte in array at +0x8e8 to 1 | I |
| 0x70007c87b8 | guarded dispatcher calling f_70007cb040 and five helpers | I |
| 0x70007c8b60 | float-compares vector against 0 then calls f_70007cb040 | I |
| 0x70007c8da0 | six-helper handler sharing f_70007cb040 with neighbouring routines | I |
| 0x70007c9134 | reads list at +0xda0 then calls f_70007c8b60 | I |
| 0x70007c9294 | large dispatcher calling f_70007c9 sub-handlers | I |
| 0x70007c9930 | calls f_70007cae90 and four table helpers | I |
| 0x70007c9b00 | calls f_70007c8b60 with f_700076bc80 result | I |
| 0x70007c9dd0 | calls f_70007cae90 then four table helpers | I |
| 0x70007c9fb0 | writes bytes indexed by LD16[x26+0x130] | I |
| 0x70007ca890 | six-helper handler testing f_700185bc80 predicate | I |
| 0x70007cac30 | six-helper handler testing f_700185bc80 predicate | I |
| 0x70007cae90 | clears local +0x18, reads +0x8f8 then f_700184b140 | I |
| 0x70007cb040 | shared six-helper routine calling f_7001843da0 and f_700183bb94 | I |
| 0x70007cb284 | huge team-colour setter warning on invalid assignment | C |
| 0x70007cdec4 | allocates then tail-calls f_70005e6830 for object at +0xac0 | C |
| 0x70007cdf20 | reads count at +0x760+0x38 then calls f_700183dda0 | I |
| 0x70007ce014 | tears down object at +0xac0 via f_70005e69d0 and free | C |
| 0x70007ce060 | constructor-style init; builds members at +0x764 and +0xbd0 | I |
| 0x70007ce60c | forwards to f_70007ce060 | I |
| 0x70007ce630 | out-param lookup for index up to 0x1d | I |
| 0x70007ce668 | out-param lookup index<=0x1d returning entry at +0xf20 | I |
| 0x70007ce6a4 | out-param lookup index<=0x1d returning entry at +0xf20 | I |
| 0x70007ce6e0 | out-param lookup index<=0x1d returning entry at +0xdb8 | I |
| 0x70007ce71c | index check then tail f_7000df0950 with 0x20 bytes | I |
| 0x70007ceed0 | tree routine calling f_7000df1d30 and puts | C |
| 0x70007cf138 | writes 32-bit slot when index at most 2 | I |
| 0x70007cf14c | reads 32-bit slot when index at most 2 | I |
| 0x70007cf168 | loads object at +0xe18 then tail-calls f_70007ce6e0 | I |
| 0x70007cf194 | loads object at +0xe18 then tail-calls f_70007ce71c | I |
| 0x70007cf4c0 | guarded insert calling f_7000df0dd4 with length 0xa | I |
| 0x70007cf5cc | calls f_70007cfdfc then clears 16-bit field at +0x6c | I |
| 0x70007cf640 | destructor: calls f_70007cf63c then frees object | C |
| 0x70007cf940 | loads object at +0xe18 then tail-calls f_70007ce668 | I |
| 0x70007cf96c | loads object at +0xe18 then tail-calls f_70007ce6a4 | I |
| 0x70007cf998 | writes byte slot at +0x4d when index at most 0x20 | I |
| 0x70007cf9ac | writes byte slot at +0x2c when index at most 0x20 | I |
| 0x70007cf9c0 | reads byte slot at +0x4d when index at most 0x20 | I |
| 0x70007cf9dc | reads byte slot at +0x2c when index at most 0x20 | I |
| 0x70007cf9f8 | out-param pointer lookup for index at most 1 | I |
| 0x70007cfa30 | out-param pointer lookup for index at most 1 | I |
| 0x70007cfa68 | out-param pointer lookup for index up to 4 at +0x12 | I |
| 0x70007cfa98 | out-param lookup index up to 4 then 117 ops | I |
| 0x70007cfd20 | guarded insert calling f_7000df0dd4 with length 5 | I |
| 0x70007d0050 | guarded insert; tail-calls f_70007cfe90 | I |
| 0x70007d0110 | indexes 32-bit table at +0xaa0 for ids 1 to 0x3e | I |
| 0x70007d0134 | packs constants 2,3,4,9 into descriptor at x1 | I |
| 0x70007d01e0 | predicate-guarded; calls f_70007d0360 and f_70007d04c4 | I |
| 0x70007d02e8 | returns 1 when f_70007695f8 true, else three calls | I |
| 0x70007d0360 | reads list at +0xda8 then calls f_70007d0110 | I |
| 0x70007d04c4 | two predicate guards then tail f_70018444f0 | I |
| 0x70007d05c0 | guarded routine: memset then five helper calls | I |
| 0x70007d0870 | logs ERROR over-assignment message via f_7000720980 | C |
| 0x70007d0960 | range test: returns whether x0-0xa exceeds 3 | I |
| 0x70007d0970 | type-0 object with +0x8 at most 1, tail f_70007b6914 | I |
| 0x70007d09a0 | loops list at +0xda8 with id 0x13 calling f_7000723a9c | I |
| 0x70007d0a50 | when setting 0x14 is 4 handles budget_remaining field | C |
| 0x70007d0b04 | increments 16-bit count at +0x34 of object at +0x350 | I |
| 0x70007d0b90 | predicate-guarded; reads setting 0x14 and returns 3 | I |
| 0x70007d0c28 | calls f_7001812c90(0xc,0xffff,0xffff) after predicate | I |
| 0x70007d0c70 | predicate-guarded routine calling f_700067db0c | I |
| 0x70007d0db0 | predicate-guarded; calls f_7000682b7c then f_70006f04c8 | I |
| 0x70007d0ea0 | guarded: calls f_700076c360 with 7 and returns 1 | I |
| 0x70007d0f70 | loops list at +0x6c0 calling f_700067f004 | I |
| 0x70007d0ff0 | type-0x17 handler calling six helpers | I |
| 0x70007d11a0 | type-0x18 handler calling six helpers | I |
| 0x70007d1578 | predicate-guarded; reads setting 1 and calls f_70006ec4d8 | I |
| 0x70007d1704 | predicate-guarded; reads setting 1 then calls f_700068c6f4 | I |
| 0x70007d1780 | type-0x12 handler reading byte +0x5; six calls | I |
| 0x70007d1978 | type-0x1a handler calling four f_700068e accessors | I |
| 0x70007d1a3c | type-0x1a handler calling f_700068d1c8 | I |
| 0x70007d1ab4 | calls f_700068e320 for indices 0,1,2 then 1476 ops | I |
| 0x70007d38b8 | queries list at +0xda0 via f_700181c884 then f_700066f1a0 | I |
| 0x70007d391c | calls f_70007bbfc0 then handles type-0x1d object | I |
| 0x70007d3a64 | type-0x21 handler reading +0x8 and calling f_700068d4f0 | I |
| 0x70007d3ad0 | type-0xd handler calling six helpers | I |
| 0x70007d3bb8 | handles INV_ANON inventory object at +0x730 | C |
| 0x70007d3db0 | loops calling f_700068e6a4 with index and context | I |
| 0x70007d3e10 | loops calling f_700068e6a4 with index x19, 0, x20 | I |
| 0x70007d3e68 | calls f_70007ba1b0 then f_700077c534, returns 0 | I |
| 0x70007d3e84 | initialises via f_700068c674 then f_700068d8e0(0,1) | I |
| 0x70007d4138 | calls f_7000660600 and returns 0 | I |
| 0x70007d4150 | formats hex digits via f_7001538a18, reads table +0x350 | C |
| 0x70007d41e8 | calls f_70007b1580 then f_70007baa90 | I |
| 0x70007d4204 | sets many entries by calling f_700068d8e0 with index 0..n | I |
| 0x70007d4380 | tests LD32[x0] against 5 then formats two strings | I |
| 0x70007d440c | calls f_700068d7b4 for indices 0,1,2 and more | I |
| 0x70007d4510 | checks LD32[x0] equals 4, reads byte +0x5 | I |
| 0x70007d456c | computes ceil of LD16[x0+0x102] over LD8[x0+0x11b] | I |
| 0x70007d4598 | divides LD16[x0+0x102] by LD8[x0+0x11b], returns per or remainder | I |
| 0x70007d45d8 | computes ceil of (+0x106 - +0x104) over LD8[x0+0x11b] | I |
| 0x70007d4620 | returns LD16[x0+0x104] modulo LD8[x0+0x11b] | I |
| 0x70007d4660 | returns field +0x70 through out-parameter x1 | I |
| 0x70007d4684 | returns field +0x78 through out-parameter x1 | I |
| 0x70007d46a8 | returns field +0x80 through out-parameter x1 | I |
| 0x70007d46cc | returns field +0x88 through out-parameter x1 | I |
| 0x70007d46f0 | returns field +0x90 through out-parameter x1 | I |
| 0x70007d4714 | returns field +0x98 through out-parameter x1 | I |
| 0x70007d4738 | returns field +0xa0 through out-parameter x1 | I |
| 0x70007d475c | returns field +0xa8 through out-parameter x1 | I |
| 0x70007d4780 | returns field +0xb0 through out-parameter x1 | I |
| 0x70007d47a4 | returns field +0xb8 through out-parameter x1 | I |
| 0x70007d47c8 | returns field +0xc8 through out-parameter x1 | I |
| 0x70007d47ec | sets packed flag 0x200000 at +0x11d, stores abs(x1) at +0x108 | I |
| 0x70007d4828 | returns +0x108 negated unless packed bit 0x200000 is set | I |
| 0x70007d4848 | calls f_70007d4ae8 with x1 masked to one bit | I |
| 0x70007d48bc | branches on packed bit 18 of +0x11d, reads +0xf0 | I |
| 0x70007d4938 | returns field +0xc0 through out-parameter x1 | I |
| 0x70007d495c | iterates collection gated by +0x35 bit 9, calls f_70007d52bc | I |
| 0x70007d4a30 | iterates collection via +0x35 bit 9 and +0x38, calls f_70007d52bc | I |
| 0x70007d4ae8 | iterates with +0x35 bit 9 and vtable slot at +0x10 | I |
| 0x70007d4bb8 | writes low nibble of +0x35 from x1 and sets bit 8 | I |
| 0x70007d4be8 | initialises small object with magic 0x800080 at +0x22 | I |
| 0x70007d4c20 | stores x1 at +0x4 after float compare, touches +0x26 state | I |
| 0x70007d4ca4 | copies context dword +0xd64 into [x8] | I |
| 0x70007d4cb4 | copies context dword +0xd68 into [x8] | I |
| 0x70007d4cc4 | returns object field +0x10 unless flag byte +0x89 bit 0 | I |
| 0x70007d4d00 | computes element base plus index times 0x18, count +0x74 | I |
| 0x70007d4db0 | returns element of +0x30 array, stride 0x18, count +0x7a | I |
| 0x70007d4e40 | returns element of +0x40 array, stride 0x18, count +0x7e | I |
| 0x70007d4ed0 | calls f_70018a38a0 then reads count at +0x78 | I |
| 0x70007d4f90 | bounds-checks index x1 against LD16[x0+0x78], returns element | I |
| 0x70007d5020 | calls f_70018a38a0, clears [x19], fills result | I |
| 0x70007d50f0 | returns element of +0x28 array with count +0x78 | I |
| 0x70007d5180 | returns element of +0x38 array with count +0x7c | I |
| 0x70007d5210 | returns element of +0x48 array with count +0x80 | I |
| 0x70007d5298 | returns field +0x0 through out-parameter x1 | I |
| 0x70007d52bc | returns field +0x0 through out-parameter x1 | I |
| 0x70007d52e0 | gets field +0x58 then tail-calls f_70018a38a0 | I |
| 0x70007d534c | stores signed x1 at +0x3c and sets dirty 0x40000 | I |
| 0x70007d5394 | returns field +0x58 through out-parameter x1 | I |
| 0x70007d53b8 | indexes byte table at +0x60 unless x1 is negative | I |
| 0x70007d53f4 | returns field +0x50 through out-parameter x1 | I |
| 0x70007d5418 | returns field +0x30 through out-parameter x1 | I |
| 0x70007d543c | stores x1 at +0xa when +0x30 differs, sets dirty | I |
| 0x70007d545c | returns field +0x30 through out-parameter x1 | I |
| 0x70007d5480 | stores x1 at +0x12 when +0x38 differs, sets dirty | I |
| 0x70007d54a0 | returns field +0x38 through out-parameter x1 | I |
| 0x70007d54c4 | stores x1 at +0x1a when +0x40 differs, sets dirty | I |
| 0x70007d54e4 | returns field +0x40 through out-parameter x1 | I |
| 0x70007d5508 | returns field +0x30 through out-parameter x1 | I |
| 0x70007d552c | returns field +0x38 through out-parameter x1 | I |
| 0x70007d5550 | returns field +0x40 through out-parameter x1 | I |
| 0x70007d5574 | returns field +0x48 through out-parameter x1 | I |
| 0x70007d5598 | returns field +0x50 through out-parameter x1 | I |
| 0x70007d55bc | returns field +0x58 through out-parameter x1 | I |
| 0x70007d55e0 | returns field +0x60 through out-parameter x1 | I |
| 0x70007d5604 | returns field +0x68 through out-parameter x1 | I |
| 0x70007d5628 | stores x1 at +0xa when +0x30 differs and flag bit 0 clear | I |
| 0x70007d565c | returns +0x30 unless flag +0x41 bit 0 is set | I |
| 0x70007d5688 | stores x1 at +0xa and sets flag bit 0 at +0x1b | I |
| 0x70007d56b8 | returns +0x30 unless flag +0x41 bit 0 is set | I |
| 0x70007d56e4 | stores x1 at +0x12 and sets flag bit 1 at +0x41 | I |
| 0x70007d5718 | returns +0x38 unless flag +0x41 bit 1 is set | I |
| 0x70007d5744 | stores x1 at +0x12 and ORs 2 into +0x1b | I |
| 0x70007d5774 | returns +0x38 unless flag +0x41 bit 1 is set | I |
| 0x70007d57a0 | calls f_70007d57fc with stack output then compares | I |
| 0x70007d57fc | iterates list gated by +0x35 bit 9 and +0x38 | I |
| 0x70007d58f8 | calls f_70007d5954 with stack output then compares | I |
| 0x70007d5954 | iterates list gated by +0x35 bit 9 and +0x38 | I |
| 0x70007d5a50 | calls f_70007d57fc with float key from +0x10 | I |
| 0x70007d5aa8 | calls f_70007d5954 with float key from +0x14 | I |
| 0x70007d5b00 | calls f_70007d57fc and returns element field +0x10 | I |
| 0x70007d5b38 | calls f_70007d5954 and returns element field +0x14 | I |
| 0x70007d5b70 | returns field +0x80 through out-parameter x1 | I |
| 0x70007d5ba0 | scans +0x80 array and returns matching element | I |
| 0x70007d5be4 | returns field +0x88 through out-parameter x1 | I |
| 0x70007d5c08 | stores abs(x1) at +0xd0 and sets sign bit 27 | I |
| 0x70007d5c28 | returns +0xd0 negated when +0xda bit 3 is clear | I |
| 0x70007d5c3c | returns field +0x90 through out-parameter x1 | I |
| 0x70007d5c60 | returns field +0x30 through out-parameter x1 | I |
| 0x70007d5c84 | returns field +0x30 through out-parameter x1 | I |
| 0x70007d5ca8 | returns field +0x38 through out-parameter x1 | I |
| 0x70007d5ccc | returns field +0x40 through out-parameter x1 | I |
| 0x70007d5cf0 | returns field +0x48 through out-parameter x1 | I |
| 0x70007d5d14 | returns field +0x80 through out-parameter x1 | I |
| 0x70007d5d40 | returns +0x80 element unless x1 bit 7 is set | I |
| 0x70007d5d90 | bounds table with bytes +0x10c and +0x10e, returns element | I |
| 0x70007d5dec | returns field +0x88 through out-parameter x1 | I |
| 0x70007d5e10 | returns field +0x98 through out-parameter x1 | I |
| 0x70007d5e40 | returns element indexed by bytes +0x10c and +0x10e | I |
| 0x70007d5ec0 | returns byte +0x83 while +0x10c is below +0x10e | I |
| 0x70007d5f18 | returns field +0x90 through out-parameter x1 | I |
| 0x70007d5f40 | returns byte +0x84 while +0x10c is below +0x10e | I |
| 0x70007d5fa0 | sums floats over +0x90 collection gated by +0x10c | I |
| 0x70007d6090 | returns float +0x60 of element while +0x10c below +0x10e | I |
| 0x70007d60e0 | returns float +0x70 of element while +0x10c below +0x10e | I |
| 0x70007d6128 | returns field +0xa0 through out-parameter x1 | I |
| 0x70007d614c | returns field +0xa0 through out-parameter x1 | I |
| 0x70007d6170 | quantises LD16[x0+0x100] by 0.5 and 16, marks dirty | I |
| 0x70007d62e0 | quantises LD16[x0+0x108], stores at +0x50, marks dirty | I |
| 0x70007d6460 | quantises LD16[x0+0x104] by 0.5 and 16, marks dirty | I |
| 0x70007d65c8 | sets packed bit at +0x115, stores abs(x1) at +0xea | I |
| 0x70007d6610 | returns +0xea negated unless packed bit 50 is set | I |
| 0x70007d6638 | constructs type 0x1b object via f_70007d4be8, clears +0x12 | I |
| 0x70007d66bc | negates float result and sets dirty bits 20 and 18 | I |
| 0x70007d6728 | constructs type 0x23 object via f_70007d4be8 | I |
| 0x70007d67b8 | returns field +0x30 through out-parameter x1 | I |
| 0x70007d67dc | returns field +0x38 through out-parameter x1 | I |
| 0x70007d6800 | scans +0x38 array and returns matching element | I |
| 0x70007d6850 | scans +0x38 array and returns matching element | I |
| 0x70007d6894 | returns field +0x40 through out-parameter x1 | I |
| 0x70007d68b8 | returns field +0x40 through out-parameter x1 | I |
| 0x70007d68dc | returns field +0x48 through out-parameter x1 | I |
| 0x70007d6900 | returns field +0x50 through out-parameter x1 | I |
| 0x70007d6924 | returns field +0x58 through out-parameter x1 | I |
| 0x70007d6948 | stores abs(x1) at +0x7e and sets sign bit in +0x86 | I |
| 0x70007d6970 | returns +0x7e negated when +0x86 bit 5 is clear | I |
| 0x70007d6984 | returns field +0x30 through out-parameter x1 | I |
| 0x70007d69a8 | returns field +0x38 through out-parameter x1 | I |
| 0x70007d69cc | returns field +0x40 through out-parameter x1 | I |
| 0x70007d69f0 | returns field +0x48 through out-parameter x1 | I |
| 0x70007d6a14 | returns field +0x50 through out-parameter x1 | I |
| 0x70007d6a38 | returns field +0x58 through out-parameter x1 | I |
| 0x70007d6a5c | returns field +0x60 through out-parameter x1 | I |
| 0x70007d6a80 | returns field +0x68 through out-parameter x1 | I |
| 0x70007d6aa4 | returns field +0x70 through out-parameter x1 | I |
| 0x70007d6ac8 | returns field +0x0 through out-parameter x1 | I |
| 0x70007d6aec | constructs type 0xc object via f_70007d4be8, zeros +0x30 | I |
| 0x70007d6b1c | decodes 4-bit type at +0x4c, indexes table at +0xb9c | I |
| 0x70007d6b8c | switches on 4-bit type +0x4c, returns 2 or masked bits | I |
| 0x70007d6c14 | switches on 4-bit type +0x4c, returns 0xb or nibble | I |
| 0x70007d6c9c | maps type minus 1 in range 1..7 to 2-bit value | I |
| 0x70007d6d3c | returns bits 4 to 5 of +0x40 member for type 4 | I |
| 0x70007d6d68 | returns float member +0x0 for type 3 or 2 | I |
| 0x70007d6db0 | per-type float handling then marks +0x0 dirty 0x1000000 | I |
| 0x70007d6e18 | divides 1.0 by a per-type member value | I |
| 0x70007d6e84 | per-type handling then marks +0x0 dirty 0x1000000 | I |
| 0x70007d6f58 | returns ratio from +0x40 when type bits are 0x300 | I |
| 0x70007d6f90 | 0x300 type ratio then marks +0x0 dirty 0x1000000 | I |
| 0x70007d6fec | lazily initialises a static guard then per-type value | C |
| 0x70007d7098 | compares LD32[x1] with per-type member and marks dirty | I |
| 0x70007d7114 | returns one-bit flag from mask test off table +0xbaf | I |
| 0x70007d71a8 | lazily initialises a static guard then per-type value | C |
| 0x70007d7244 | type 4 or 3 branch then marks +0x0 dirty | I |
| 0x70007d72ac | returns a bit from a byte member for type 4 or 3 | I |
| 0x70007d72e4 | returns 1.0 divided by member when type bits are 0x400 | I |
| 0x70007d7318 | 0x400 type ratio then marks +0x0 dirty 0x1000000 | I |
| 0x70007d7370 | returns bit 0 of member byte +0x15, default 1 | I |
| 0x70007d739c | returns 1.0 divided by member when type bits are 0x400 | I |
| 0x70007d73d0 | 0x400 type branch then marks +0x0 dirty 0x1000000 | I |
| 0x70007d7428 | returns bit 1 of member byte +0x15, default 1 | I |
| 0x70007d7454 | returns float member +0x8 for type 7 or 4 | I |
| 0x70007d7498 | type 7 or 4 branch then marks +0x0 dirty | I |
| 0x70007d7500 | returns float member +0xc when type bits are 0x200 | I |
| 0x70007d7524 | 0x200 type branch then marks +0x0 dirty 0x1000000 | I |
| 0x70007d7564 | calls cosf on member float when type bits are 0x200 | C |
| 0x70007d75c4 | computes angle with atan2f then sinf and cosf | C |
| 0x70007d769c | calls sinf on member float when type bits are 0x200 | C |
| 0x70007d76fc | computes angle with atan2f then sinf and cosf | C |
| 0x70007d77d4 | returns member ratio for type 7 or 4 by division | I |
| 0x70007d7824 | type 7 or 4 branch then marks +0x0 dirty | I |
| 0x70007d78e4 | returns member ratio for type 7 or 4 by division | I |
| 0x70007d7938 | type 7 or 4 branch then marks +0x0 dirty | I |
| 0x70007d79c8 | returns float member when type is 2 through 7 | I |
| 0x70007d7a1c | type 2 through 7 branch then marks +0x0 dirty | I |
| 0x70007d7a94 | compares member float with x1 when type bits are 0x700 | I |
| 0x70007d7ad8 | 0x700 type branch then marks +0x0 dirty | I |
| 0x70007d7b20 | returns bit 4 of member byte +0x1c for type 0x700 | I |
| 0x70007d7b4c | returns float member +0x10 for type bits 0x700 | I |
| 0x70007d7b70 | returns float member +0x14 for type bits 0x700 | I |
| 0x70007d7b94 | returns bit 2 of member dword +0x1c for type 0x700 | I |
| 0x70007d7bc0 | returns bit 3 of member byte +0x1c for type 0x700 | I |
| 0x70007d7bec | returns bit 5 of member byte +0x1c for type 0x700 | I |
| 0x70007d7c18 | clears bits 4 and 7 of flag byte +0x15 | I |
| 0x70007d7c48 | returns +0x30 unless flag +0x3b bit 4 is set | I |
| 0x70007d7c74 | stores x1 at +0xa and sets +0x15 bit 4 | I |
| 0x70007d7ca4 | returns +0x30 unless flag +0x3b bit 4 is set | I |
| 0x70007d7cd0 | returns field +0x38 through out-parameter x1 | I |
| 0x70007d7cf4 | returns field +0x40 through out-parameter x1 | I |
| 0x70007d7d18 | returns +0x48 when +0xb9 bit 5 is set | I |
| 0x70007d7d44 | returns +0x48 when +0xb9 bit 5 is clear | I |
| 0x70007d7d70 | returns +0x50 when +0xb9 bit 6 is set | I |
| 0x70007d7d9c | returns +0x50 when +0xb9 bit 6 is clear | I |
| 0x70007d7dc8 | returns +0x58 when +0xb9 bit 7 is set | I |
| 0x70007d7df4 | returns +0x58 when +0xb9 bit 7 is clear | I |
| 0x70007d7e20 | returns field +0x60 through out-parameter x1 | I |
| 0x70007d7e44 | indexes dword table +0x60 by byte x1, bound +0xb4 | I |
| 0x70007d7e74 | reads pointer field +0x68 into x1, returns found flag | I |
| 0x70007d7e98 | indexed getter: 32-bit array at +0x68, count +0xb5 | I |
| 0x70007d7ec8 | reads pointer field +0x70 into x1, returns found flag | I |
| 0x70007d7eec | reads pointer field +0x70 into x1, returns found flag | I |
| 0x70007d7f10 | reads pointer field +0x70 into x1, returns found flag | I |
| 0x70007d7f34 | reads pointer field +0x78 into x1, returns found flag | I |
| 0x70007d7f58 | reads pointer field +0x80 into x1, returns found flag | I |
| 0x70007d7f7c | setter: float arg quantised (16.0) versus field +0xa4 | I |
| 0x70007d7fe0 | setter: float arg quantised (16.0) versus field +0xa6 | I |
| 0x70007d8044 | reads pointer field +0x88 into x1, returns found flag | I |
| 0x70007d8068 | ceil division of LD16[x0+0x102] by LD8[x0+0x11b] | I |
| 0x70007d8094 | returns 1-based slot: divisor or remainder of index | I |
| 0x70007d80d4 | divides (+0x106 minus +0x104) by LD8[x0+0x11b] | I |
| 0x70007d8120 | reduces LD16[x0+0x104] modulo LD8[x0+0x11b] | I |
| 0x70007d8160 | reads pointer field +0x70 into x1, returns found flag | I |
| 0x70007d8184 | reads pointer field +0x78 into x1, returns found flag | I |
| 0x70007d81a8 | reads pointer field +0x80 into x1, returns found flag | I |
| 0x70007d81cc | reads pointer field +0x88 into x1, returns found flag | I |
| 0x70007d81f0 | reads pointer field +0x90 into x1, returns found flag | I |
| 0x70007d8214 | reads pointer field +0x98 into x1, returns found flag | I |
| 0x70007d8238 | reads pointer field +0xa0 into x1, returns found flag | I |
| 0x70007d825c | reads pointer field +0xa8 into x1, returns found flag | I |
| 0x70007d8280 | reads pointer field +0xb0 into x1, returns found flag | I |
| 0x70007d82a4 | reads pointer field +0xb8 into x1, returns found flag | I |
| 0x70007d82c8 | reads pointer field +0xc8 into x1, returns found flag | I |
| 0x70007d82ec | setter: abs(x1) at +0x108, sign bit into +0x11d | I |
| 0x70007d8328 | getter: signed LD16[x0+0x108], sign from +0x11d bit 21 | I |
| 0x70007d8348 | calls f_70007d85e8 with x1&1 when +0x11b nonzero | I |
| 0x70007d83bc | if +0x11d bit 18 clear, returns float from +0xf0 | I |
| 0x70007d8438 | reads pointer field +0xc0 into x1, returns found flag | I |
| 0x70007d845c | wrapper of f_70007d52bc, guarded by +0x35 bit 9 | I |
| 0x70007d8530 | wrapper of f_70007d52bc with +0x38 null guard | I |
| 0x70007d85e8 | wrapper of f_70007d52bc using value at +0x14 | I |
| 0x70007d86b8 | reads pointer field +0x30 into x1, returns found flag | I |
| 0x70007d86dc | reads pointer field +0x30 into x1, returns found flag | I |
| 0x70007d8700 | setter: stores x2 at +0x30 or +0x38 chosen by x1 | I |
| 0x70007d8718 | getter: reads +0x30 or +0x38 chosen by x1 | I |
| 0x70007d875c | reads pointer field +0x40 into x1, returns found flag | I |
| 0x70007d8780 | reads pointer field +0x48 into x1, returns found flag | I |
| 0x70007d87a4 | reads pointer field +0x50 into x1, returns found flag | I |
| 0x70007d87c8 | reads pointer field +0x58 into x1, returns found flag | I |
| 0x70007d87ec | reads pointer field +0x60 into x1, returns found flag | I |
| 0x70007d8810 | reads pointer field +0x68 into x1, returns found flag | I |
| 0x70007d8834 | reads pointer field +0x70 into x1, returns found flag | I |
| 0x70007d8858 | returns 2-bit selector from +0xa4 when +0x38 set | I |
| 0x70007d8870 | reads pointer field +0x50 into x1, returns found flag | I |
| 0x70007d8894 | reads pointer field +0x58 into x1, returns found flag | I |
| 0x70007d88b8 | setter: stores x1 at +0xa, marks dirty | I |
| 0x70007d88d8 | getter: +0x30 pointer gated by bits of +0x49 | I |
| 0x70007d8910 | setter: x1 to +0xa, sets flag and +0x23 bit | I |
| 0x70007d8940 | getter: +0x30 pointer gated by +0x49 bit 8 | I |
| 0x70007d896c | setter: stores x1 at +0x12, marks dirty | I |
| 0x70007d898c | getter: +0x38 pointer gated by +0x49 bits 0x260 | I |
| 0x70007d89c4 | setter: x1 at +0x12, sets +0x23 bit 0x200 | I |
| 0x70007d89f4 | getter: +0x38 pointer gated by +0x49 bit 9 | I |
| 0x70007d8a20 | setter: x1 at +0x0, clears +0x10 bit 0x200 | I |
| 0x70007d8a40 | getter: +0x0 pointer gated by +0x10 bit 9 | I |
| 0x70007d8a6c | setter: x1 at +0x0, swaps +0x10 bits 0x80/0x200 | I |
| 0x70007d8a90 | getter: +0x0 pointer gated by +0x10 bit 9 | I |
| 0x70007d8abc | setter: x1 at +0x8, clears +0x10 bit 0x400 | I |
| 0x70007d8adc | getter: +0x8 pointer gated by +0x10 bit 10 | I |
| 0x70007d8b08 | setter: x1 at +0x8, swaps +0x10 bits 0x100/0x400 | I |
| 0x70007d8b2c | getter: +0x8 pointer gated by +0x10 bit 10 | I |
| 0x70007d8b58 | getter: byte +0x4a gated on +0x30 non-null | I |
| 0x70007d8b9c | reads pointer field +0x30 into x1, returns found flag | I |
| 0x70007d8bc0 | setter: sign-extended x1 into +0x27, marks dirty | I |
| 0x70007d8c14 | getter: +0x40 pointer gated on +0x26 flag bits | I |
| 0x70007d8c48 | reads pointer field +0x40 into x1, returns found flag | I |
| 0x70007d8c6c | getter: +0x40 pointer gated on +0x26 flag bits | I |
| 0x70007d8ca0 | getter: +0x40 pointer gated on +0x26 flag bits | I |
| 0x70007d8cd4 | setter: sign-extended x1 into +0x4c, sets 0x40000 | I |
| 0x70007d8d28 | reads pointer field +0x38 into x1, returns found flag | I |
| 0x70007d8d4c | indexed getter: 32-bit array at +0x38, count +0x70 | I |
| 0x70007d8d80 | setter: float arg scaled with 0.5/16.0 versus field +0x1ae | I |
| 0x70007d8eb4 | reads pointer field +0x80 into x1, returns found flag | I |
| 0x70007d8ee0 | setter: compares +0x150, stores x1 at +0x12a | I |
| 0x70007d8fe0 | setter: float arg converted (16.0) versus field +0x1a8 | I |
| 0x70007d9100 | setter: replaces low 6 bits of +0x1d8 from x1 | I |
| 0x70007d9280 | if float +0x190 nonzero, zeroes +0x16a, sets flag | I |
| 0x70007d93a0 | if float +0x194 nonzero, zeroes +0x16e, sets flag | I |
| 0x70007d94c0 | setter: writes +0x1d8 sign bit from x1 | I |
| 0x70007d9640 | setter: float arg scaled with 0.5/16.0 versus field +0x1b0 | I |
| 0x70007d9780 | setter: compares +0x154, stores value at +0x12e | I |
| 0x70007d98b0 | setter: float arg scaled with 0.5/16.0 versus byte +0x1d3 | I |
| 0x70007d99f0 | setter: float arg scaled with 0.5/16.0 versus byte +0x1d4 | I |
| 0x70007d9b30 | setter: compares +0x158, stores value at +0x132 | I |
| 0x70007d9c70 | setter: byte +0x1d5 versus truncated float product | I |
| 0x70007d9d90 | setter: byte +0x1d6 versus truncated float product | I |
| 0x70007d9eb0 | setter: compares +0x15c, stores value at +0x136 | I |
| 0x70007d9fe0 | setter: float arg converted (16.0) versus field +0x1ac | I |
| 0x70007da100 | reads pointer field +0x88 into x1, returns found flag | I |
| 0x70007da124 | reads pointer field +0x90 into x1, returns found flag | I |
| 0x70007da148 | indexed getter: 16-bit array at +0x90, count +0x1d2 | I |
| 0x70007da184 | reads pointer field +0x98 into x1, returns found flag | I |
| 0x70007da1a8 | reads pointer field +0xa0 into x1, returns found flag | I |
| 0x70007da1cc | reads pointer field +0xa8 into x1, returns found flag | I |
| 0x70007da1f0 | reads pointer field +0xb0 into x1, returns found flag | I |
| 0x70007da214 | reads pointer field +0xb8 into x1, returns found flag | I |
| 0x70007da238 | reads pointer field +0xc0 into x1, returns found flag | I |
| 0x70007da25c | reads pointer field +0xc8 into x1, returns found flag | I |
| 0x70007da280 | reads pointer field +0xc8 into x1, returns found flag | I |
| 0x70007da2a4 | reads pointer field +0xd0 into x1, returns found flag | I |
| 0x70007da2c8 | reads pointer field +0xd0 into x1, returns found flag | I |
| 0x70007da2ec | reads pointer field +0xd8 into x1, returns found flag | I |
| 0x70007da310 | reads pointer field +0xe0 into x1, returns found flag | I |
| 0x70007da334 | reads pointer field +0xe8 into x1, returns found flag | I |
| 0x70007da358 | reads pointer field +0xf0 into x1, returns found flag | I |
| 0x70007da37c | reads pointer field +0xf8 into x1, returns found flag | I |
| 0x70007da3a0 | reads pointer field +0x100 into x1, returns found flag | I |
| 0x70007da3c4 | reads pointer field +0x108 into x1, returns found flag | I |
| 0x70007da3e8 | reads pointer field +0x110 into x1, returns found flag | I |
| 0x70007da40c | reads pointer field +0x118 into x1, returns found flag | I |
| 0x70007da430 | reads pointer field +0x120 into x1, returns found flag | I |
| 0x70007da454 | reads pointer field +0x128 into x1, returns found flag | I |
| 0x70007da478 | reads pointer field +0x130 into x1, returns found flag | I |
| 0x70007da49c | reads pointer field +0x138 into x1, returns found flag | I |
| 0x70007da4c0 | setter: abs(x1) at +0x1c2, sign into +0x1d8 bit 55 | I |
| 0x70007da4e0 | getter: signed LD16[x0+0x1c2], sign bit from +0x1de | I |
| 0x70007da4f4 | setter: sign-extended x1 into byte +0x1ca, bit 56 | I |
| 0x70007da518 | getter: signed LD8[x0+0x1ca] using +0x1df bit 0 | I |
| 0x70007da52c | reads pointer field +0x140 into x1, returns found flag | I |
| 0x70007da550 | reads pointer field +0x40 into x1, returns found flag | I |
| 0x70007da574 | reads pointer field +0x0 into x1, returns found flag | I |
| 0x70007da598 | reads pointer field +0x8 into x1, returns found flag | I |
| 0x70007da5bc | reads pointer field +0x10 into x1, returns found flag | I |
| 0x70007da5e0 | reads pointer field +0x0 into x1, returns found flag | I |
| 0x70007da604 | getter: copies LD64[x8] and LD16[x8+8] into x2 | I |
| 0x70007da640 | reads pointer field +0x0 into x1, returns found flag | I |
| 0x70007da664 | reads pointer field +0x8 into x1, returns found flag | I |
| 0x70007da688 | reads pointer field +0x0 into x1, returns found flag | I |
| 0x70007da6ac | reads pointer field +0x8 into x1, returns found flag | I |
| 0x70007da6d0 | scans list at +0x0 for a matching 16-bit id | I |
| 0x70007da734 | bounded forward scan advancing *x1, returns found flag | I |
| 0x70007da830 | frees object: tag byte +0xb checked against 0x3d | I |
| 0x70007da8d0 | constructor: f_700058e8e0, f_70018a38a0 guard, f_70008b84b0 | I |
| 0x70007daa50 | reads pointer field +0x10 into x1, returns found flag | I |
| 0x70007daa74 | vtable init: loads +0x930 table, tail f_70007daccc | I |
| 0x70007daaf0 | deleting destructor: calls f_70007daa74 then frees | C |
| 0x70007daccc | recursive teardown of a tree, then tail f_7000df0950 | I |
| 0x70007db734 | initialises via f_7000df0dd4 with zero arguments | I |
| 0x70007db7b0 | folds a string to a lowercase hash via tolower | C |
| 0x70007db7f4 | lookup: f_70007dc550 compare then f_70007dc660 at +0x20 | I |
| 0x70007db878 | lookup: f_70007dc550 then f_70007dc900 on +0x20 key | I |
| 0x70007db8c0 | node init: zeroes fields, links x8 at +0x0 and x1 | I |
| 0x70007db8e0 | iterates list at +0x20 destroying entries via f_70007dc9cc | I |
| 0x70007db9e0 | container insert/rebalance using f_70007dcb30 and f_70007dcf40 | I |
| 0x70007dbcc0 | walks tree at +0x8 comparing keys, calls f_70007dd5c0 | I |
| 0x70007dbe00 | guarded by f_70018a38a0, then scans list at +0x20 | I |
| 0x70007dbea0 | container lookup by key, returns value pointer through x2 | I |
| 0x70007dbf20 | f_70018a38a0 guard, clears *x19, returns found flag | I |
| 0x70007dbfd0 | f_70018a38a0 guard wrapper around f_70007dc020 | I |
| 0x70007dc020 | f_70018a38a0 guard, f_70000571c0, allocate f_7000888a48 | I |
| 0x70007dc2bc | f_70018a38a0 guard wrapper calling f_70007dc310 | I |
| 0x70007dc310 | f_70018a38a0 guard, then f_70007dc020 and f_70007dcc40 | I |
| 0x70007dc550 | compares a string key with memcmp over its bytes | C |
| 0x70007dc660 | key compare by memcmp then insert via f_70007dc7e4 | C |
| 0x70007dc7e4 | shifts string bytes with memmove, then f_70007dc8e0 basic_string | C |
| 0x70007dc900 | destroys list entries at +0x8 with alloc-free pair | I |
| 0x70007dc9cc | recursive node destructor freeing both children | I |
| 0x70007dca30 | iterates container from LD64[x0+0x0] calling f_70007dcad0 | I |
| 0x70007dcad0 | recursive node free via f_7000888a4c | I |
| 0x70007dcb30 | finds position by 64-bit key before allocating | I |
| 0x70007dcc40 | finds position by 32-bit key before allocating | I |
| 0x70007dcd50 | erases/rebuilds nodes, calls f_70007dd200 and f_70007dcad0 | I |
| 0x70007dcf40 | container cleanup: f_70007dd020 then frees remaining nodes | I |
| 0x70007dd020 | key compare on +0x20 then erase, calls f_700000e650 | I |
| 0x70007dd200 | large container rebuild with alloc/free pair | I |
| 0x70007dd5c0 | searches tree by 64-bit key comparing LD64[x11+0x20] | I |
| 0x70007dd6ac | stores +0x9e8+0x10 at +0x0, count 1, second at +0x10 | I |
| 0x70007dd718 | constructor: f_70007e0894, f_70007db8c0, zeroes +0x30/+0x48/+0x60 | I |
| 0x70007dd7fc | allocates a 0x98-byte object with operator new and initialises | C |
| 0x70007dd940 | object init: pointer table from +0xa00, calls f_70007db8e0 | I |
| 0x70007ddaa0 | range on +0xe0, f_70015411f0, tail f_70007dd940 at -0x20 | I |
| 0x70007ddba4 | deleting destructor: f_70007dd940 then frees | C |
| 0x70007ddbc8 | deleting destructor for subobject at -0x20 | C |
| 0x70007ddbf0 | constructs object via f_70007dd718 and f_70007dd940 | I |
| 0x70007ddf00 | builds a player-card widget, forwards to f_70007db9e0 | I |
| 0x70007de2c0 | releases reference-counted object at +0xf8 | I |
| 0x70007de320 | list operation at +0xe0 with f_70007dfd7c and f_70015411f0 | I |
| 0x70007de3f0 | list insert/erase at +0xe0 calling f_70007e0400 | I |
| 0x70007de56c | f_70018a38a0 guard, copies stack value, calls f_70007de5b0 | I |
| 0x70007de5b0 | iterates [+0x28,+0x30) with f_70007e09c0 and f_70007e12c0 | I |
| 0x70007de6a8 | forwards to f_70007e1280 when +0x8 pointer set | I |
| 0x70007de6c0 | searches map at +0xd0 by 32-bit key, returns +0x28 | I |
| 0x70007de710 | map lookup/insert at +0xd0 with alloc-free pair | I |
| 0x70007de810 | virtual method: f_70018a38a0 guard, f_70007ddbf0, tail-calls self -0x20 | I |
| 0x70007deb10 | virtual method: alloc-free pair with f_70007e0bc0 and f_70007e0d10 | I |
| 0x70007dee00 | virtual method: reads +0x90, calls f_7000876790 and f_70007def60 | I |
| 0x70007def60 | large setup reading +0xa10, calls f_70007de5b0 and f_70007de3f0 | I |
| 0x70007df180 | virtual method mirroring f_70007dee00 with f_70007def60 | I |
| 0x70007df2dc | builds stack key then map calls f_70007e30b0/f_70007dc2bc | I |
| 0x70007df44c | calls f_70007e30b0 then f_70007dbfd0 or rt_dispatch | I |
| 0x70007df500 | calls f_70007e30b0 with out-param, returns +0x28 | I |
| 0x70007df5a0 | calls f_70007e30b0 then f_70007de710 and f_70007e0600 | I |
| 0x70007df670 | calls f_70007e30b0 then f_70007de710, returns +0x7a8 | I |
| 0x70007df6f8 | global getter: f_70007e30b0 then +0x88, flag gated | I |
| 0x70007df734 | deleting destructor: f_70007e10f0 then frees | C |
| 0x70007df784 | stores pointers from +0x9e8/+0x9f0 offsets +0x10 | I |
| 0x70007df8c0 | recursive tree destructor freeing both children | I |
| 0x70007df948 | recursive two-child tree destructor, alloc-free pair per node | I |
| 0x70007df9a4 | recursively frees both children of a tree node | I |
| 0x70007dfa00 | recursively frees both children of a tree node | I |
| 0x70007dfa5c | recursively frees both children of a tree node | I |
| 0x70007dfac0 | walks the list at x0 calling f_70007dfd7c per node | I |
| 0x70007dfb60 | looks up a 32-bit key in a hash container | I |
| 0x70007dfc70 | looks up a 32-bit key in a hash container | I |
| 0x70007dfd7c | recursively frees tree nodes, calling f_70015410b4 per node | I |
| 0x70007dfe00 | compares two keys then finds or inserts via f_70007dff10 | I |
| 0x70007dff10 | walks the tree comparing strings with memcmp | C |
| 0x70007e0314 | stores a memmove-copied string key, throwing on overflow | C |
| 0x70007e0400 | erases map entries and releases the storage at +0x4c0 | I |
| 0x70007e0600 | looks up a 32-bit key in a hash container | I |
| 0x70007e0710 | destroys the vector at x0 and its +0x4c0 storage | I |
| 0x70007e0894 | builds a node with vtable from +0xa20 and owner back-pointer | I |
| 0x70007e08c0 | destroys a node, clearing the child slot at +0x8 | I |
| 0x70007e0978 | destructor: calls f_70007e08c0 then frees the object | C |
| 0x70007e099c | reads the pointer at +0x8 and returns whether set | I |
| 0x70007e09c0 | reads the pointer at +0x10 and returns whether set | I |
| 0x70007e09f0 | builds a stack temporary and forwards to f_70007e0bc0 | I |
| 0x70007e0bc0 | registers entries into the lookup table via f_70007e0e20 | I |
| 0x70007e0d10 | scans the vector for the element pointer x8 | I |
| 0x70007e0d90 | scans the vector for the element pointer x8 | I |
| 0x70007e0e0c | tail-forwards the field at +0x8 to f_70007e2cb0 | I |
| 0x70007e0e20 | destroys the vector of nodes via f_70007e0f90 | I |
| 0x70007e0f90 | zero-initialises node fields from +0x10 through +0x88 | I |
| 0x70007e0fe4 | resets the node and copies a string in | C |
| 0x70007e10f0 | constructs the widget with vtable from +0xa28 and subtree +0x20 | I |
| 0x70007e125c | destructor: calls f_70007e10f0 then frees the object | C |
| 0x70007e1280 | builds a stack key at x29+0x1c and calls f_70007e12c0 | I |
| 0x70007e12c0 | looks up by the 32-bit id at +0x80, calls f_70007e1490 | I |
| 0x70007e1490 | walks a vector calling f_70007e0e20 per element | I |
| 0x70007e1620 | lowercases a string and compares it with stored keys | C |
| 0x70007e1790 | walks the tree comparing keys case-insensitively | C |
| 0x70007e1b34 | compares string keys then inserts via f_70007e32d0 | C |
| 0x70007e1cd4 | allocates strlen+0x10 bytes and builds the key string | C |
| 0x70007e1de0 | lowercases the key then calls f_70007e1b34 | C |
| 0x70007e1ee0 | searches the list at +0x40 for a matching 32-bit id | I |
| 0x70007e1f60 | resets the vector at +0x20 and stores x1 at +0x90 | I |
| 0x70007e1fe8 | inserts a string entry and grows the table via f_70007e21d0 | C |
| 0x70007e2550 | updates the entry from f_70007e21d0 with a copied string | C |
| 0x70007e2730 | recursively walks tree nodes calling f_70007e3440 | I |
| 0x70007e2a30 | walks the vector at +0x8 calling f_70007e3550 | I |
| 0x70007e2cb0 | walks the map at +0x40 forwarding pairs to f_70007e1490 | I |
| 0x70007e30b0 | reads the pointer at +0x90 and returns whether set | I |
| 0x70007e30dc | recursively frees both children of a tree node | I |
| 0x70007e3138 | recursively walks nodes, resetting each entry | I |
| 0x70007e31c0 | looks up a 32-bit key in a hash container | I |
| 0x70007e32d0 | assigns a string key with memmove and a length check | C |
| 0x70007e3440 | looks up a 32-bit key in a hash container | I |
| 0x70007e3550 | searches a hash bucket chain for a matching key | I |
| 0x70007e3640 | walks the hashtable at +0x18 dispatching to f_70007e40b0 | I |
| 0x70007e3ef0 | validates a non-empty string and compares its length | C |
| 0x70007e3fc0 | decodes the short/long string flag and compares | I |
| 0x70007e40b0 | compares records by the 32-bit field at +0x1c | C |
| 0x70007e4590 | constructs a table entry at +0x30 with vtable from +0xa38 | I |
| 0x70007e4718 | destructor: calls f_70007e4590 then tail f_70008b8514 | I |
| 0x70007e4740 | parses a key string with strchr, strncpy and atoi | C |
| 0x70007e4914 | forwards the record at +0x38 to f_70007e6220 | I |
| 0x70007e4970 | formats the key with vsprintf then parses via f_70007e4740 | C |
| 0x70007e4a98 | formats a key with vsprintf and parses it with atoi | C |
| 0x70007e4b94 | formats a key with vsprintf and parses it with atoi | C |
| 0x70007e4c90 | formats a key with vsprintf and parses it with atof | C |
| 0x70007e4d98 | formats and appends a named entry to the string buffer | C |
| 0x70007e5090 | looks up the 32-bit id at +0x18 and stores the record | I |
| 0x70007e5130 | finds the record with the matching 32-bit id | I |
| 0x70007e5188 | formats a key with vsprintf then parses via f_70007e4740 | C |
| 0x70007e5278 | forwards the call to f_70007e52a0 | I |
| 0x70007e52a0 | evaluates an expression via the df0 calls then f_70007e5cf0 | I |
| 0x70007e5688 | formats and parses an integer key | C |
| 0x70007e5784 | formats and parses a float key with atof | C |
| 0x70007e5890 | looks up a 64-bit key in a hash container | I |
| 0x70007e59a0 | recursively frees the nodes of a tree | I |
| 0x70007e5a70 | destroys the vector at x0 via f_70007e5be0 | I |
| 0x70007e5c00 | searches the hash chain for a matching 64-bit key | I |
| 0x70007e5cf0 | looks up a 32-bit key then tails f_70018a38a0 at +0x2ec | I |
| 0x70007e5e4c | inserts a string entry, memmove then f_70007db7f4 | C |
| 0x70007e5f70 | constructs an entry at +0x10 with vtable from +0xa30 | I |
| 0x70007e6034 | destructor: calls f_70007e5f70 then tail f_70008b8514 | I |
| 0x70007e6058 | appends a string and stores the new length at +0x30 | C |
| 0x70007e6138 | appends a string and stores the 32-bit length at +0x30 | C |
| 0x70007e6220 | checks the element count at +0x30 against 1 | I |
| 0x70007e6268 | converts the float pair at x1+0x10 into the field +0x24 | I |
| 0x70007e62d4 | returns the uint16 at +0x1e of the entry selected by +0x790 | I |
| 0x70007e6320 | decodes the 6-bit type at +0x26 into x1 | I |
| 0x70007e6424 | builds a float from the tables at +0x788 then tails f_70007e8e38 | I |
| 0x70007e65e0 | multiplies x8 by the factor at +0x10, zero when unset | I |
| 0x70007e6610 | converts a value using the inverse of the +0x10 scale | I |
| 0x70007e6640 | combines two table lookups via f_70007e67fc | I |
| 0x70007e67fc | builds a float vector from the tables at +0x788 | I |
| 0x70007e6acc | scales a float by the factor at +0x10 when set | I |
| 0x70007e6b08 | computes a ratio using the +0x10 scale | I |
| 0x70007e6b44 | looks up the table at +0x788 then tails f_70007e8e38 | I |
| 0x70007e6c38 | builds a value from the tables and stores it at +0xc | I |
| 0x70007e6df0 | scales a float by the factor at +0x14 when set | I |
| 0x70007e6e20 | computes a ratio using the +0x14 scale | I |
| 0x70007e6e50 | combines two +0x14 table lookups via f_70007e700c | I |
| 0x70007e700c | builds a float vector from the tables at +0x788 | I |
| 0x70007e72dc | scales a float by the factor at +0x14 when set | I |
| 0x70007e7318 | converts a value using the inverse of the +0x14 scale | I |
| 0x70007e7354 | looks up the table at +0x788 then tails f_70007e8e38 | I |
| 0x70007e7448 | looks up the global table entry at +0x4294 | I |
| 0x70007e7514 | looks up the global table then calls f_70011ae408 | I |
| 0x70007e75f8 | tests the flag byte at +0x42a4 after f_700088a828 | I |
| 0x70007e7650 | reads the +0xd98 singleton and the 16-bit field at +0x2a | I |
| 0x70007e76bc | scales a value into the target units at +0x10 | I |
| 0x70007e7708 | adds to the value at +0x4 and applies the +0x26 modifier | I |
| 0x70007e7810 | checks the +0x10 scale then applies the change | I |
| 0x70007e788c | scales a value into the target units at +0x14 | I |
| 0x70007e78d8 | checks the +0x14 scale then applies the change | I |
| 0x70007e7aa0 | large float layout computation ending in f_70007e8310 | I |
| 0x70007e8310 | compares computed values then calls f_70007e87d0 | I |
| 0x70007e8638 | evaluates the +0x10 and +0x14 pair, tails f_700086ff20 | I |
| 0x70007e87d0 | fills an output record with interpolated table values | I |
| 0x70007e8f10 | tests the 6-bit type at +0x26 against 0x17 | I |
| 0x70007e8fcc | checks the type at +0x26 lies in 0x1b..0x25 | I |
| 0x70007e9194 | derives a float pair from the counter at +0x2608 | I |
| 0x70007e9380 | halves the +0x10/+0x14 pair and writes two offsets | I |
| 0x70007e9404 | forwards to f_70007e9194 then calls f_70011ad1c0 | I |
| 0x70007e9494 | returns the +0xd98 entry when the low bit is set | I |
| 0x70007e94e0 | type dispatch that updates the entry via f_70007ec5dc | I |
| 0x70007e98f0 | same type dispatch applied to the +0xccb variant | I |
| 0x70007e9bd0 | same type dispatch applied to the +0xcf1 variant | I |
| 0x70007e9eb0 | type range check then evaluates the entry | I |
| 0x70007ea160 | decodes the type then updates the vector-backed values | I |
| 0x70007ea350 | type dispatch for the +0xd3d variant via f_70007ecb90 | I |
| 0x70007ea6c0 | builds a 6-byte result record from the decoded type | I |
| 0x70007eab50 | type check then updates the entry via f_70007ea160 | I |
| 0x70007eb030 | destroys a vector of 8-byte elements | I |
| 0x70007eb160 | destroys the container at x29+0x18 via f_70007eb18c | I |
| 0x70007eb350 | forwards the call to f_70007eb18c | I |
| 0x70007eb374 | scales a float by the factor at +0x10 when set | I |
| 0x70007eb3a0 | scales a float by the factor at +0x14 when set | I |
| 0x70007eb3e0 | walks 8-byte vector elements applying f_70007eb550 | I |
| 0x70007ec070 | sorts two elements by the float at +0xc | I |
| 0x70007ec210 | insertion-sorts a small array using the table at +0xde0 | I |
| 0x70007ec5ac | clears bit 4 of the flags byte at +0x56 | I |
| 0x70007ec5dc | updates a sprite texture when the flag bit is set | I |
| 0x70007ec670 | resolves the table entry then updates the animation | I |
| 0x70007ec7c0 | loops over x1 indices calling f_70011b09b8 | I |
| 0x70007ec918 | sets up the sprite texture and timing from the table | I |
| 0x70007ecb90 | tests flag bit 19 of +0x26 then adjusts the animation | I |
| 0x70007ecd44 | tails to f_7000817f38 or f_7000818080 by type | I |
| 0x70007ecd74 | forwards the +0x38 entry and +0x48 offset to f_70007e9eb0 | I |
| 0x70007ecda0 | resolves table entries then updates via f_70008a1740 | I |
| 0x70007ecfd0 | large per-frame update walking entries via f_70007ee220 | I |
| 0x70007edca0 | compares the 16-bit halves and updates via f_7000818788 | I |
| 0x70007ededc | forwards to f_70008187f0 and compares the low byte | I |
| 0x70007edf18 | pushes the geometry at +0x50 when +0x64 bit 0 is set | I |
| 0x70007ee028 | reads the uint16 table value then updates the draw data | I |
| 0x70007ee220 | updates both vectors of the entry at +0x38 | I |
| 0x70007ee3b0 | destroys a vector of 8-byte elements | I |
| 0x70007ee4e0 | updates one entry addressed by the +0x48 offset | I |
| 0x70007ee5b0 | destroys a vector of 8-byte elements | I |
| 0x70007ee700 | destroys a vector of 4-byte elements | I |
| 0x70007ee870 | destroys a vector then tails to f_70008180e8 | I |
| 0x70007eea30 | fills a 0x70-byte result record and tails f_7000df0950 | I |
| 0x70007eee5c | reads four property values then applies f_7000875370 | I |
| 0x70007ef0b0 | reads the properties then applies f_700087542c | I |
| 0x70007ef1c8 | reads the properties then stores the result at +0x8b | I |
| 0x70007ef328 | resolves the table then dispatches to f_70007ef550 | I |
| 0x70007ef550 | property lookups then applies f_70008a1590 | I |
| 0x70007ef67c | reads properties, computes a value, applies f_70008746a0 | I |
| 0x70007ef99c | resolves the entry then hands the sprite to f_70007f09b8 | I |
| 0x70007efb5c | large sprite update advancing the keyframe timing | I |
| 0x70007f09b8 | computes sprite timing from the table at +0x84c | I |
| 0x70007f0db4 | tests flag bit 19 of +0x26 then adjusts the sprite | I |
| 0x70007f0f0c | sets dirty bit 24 when the +0x26 type words differ | I |
| 0x70007f0f7c | computes a distance between two records with sqrtf | C |
| 0x70007f1258 | returns zero | I |
| 0x70007f1260 | forwards the call to f_70007f1284 | I |
| 0x70007f1284 | evaluates an expression via four f_7000df0 calls | I |
| 0x70007f1380 | recomputes sprite steps and applies f_7000817f38 | I |
| 0x70007f1470 | recomputes sprite steps and applies f_7000818010 | I |
| 0x70007f1550 | recomputes sprite steps and applies f_7000818080 | I |
| 0x70007f1630 | marks the record dirty and updates it via f_7000887cc4 | I |
| 0x70007f1930 | reads the +0x8ac counter and recurses into f_70007eab50 | I |
| 0x70007f1ad0 | tests flag bit 19 then updates via f_70007ea350 | I |
| 0x70007f1be0 | recomputes the entry timing and marks it dirty | I |
| 0x70007f1cc4 | computes x1 minus the flag times the +0x61 step | I |
| 0x70007f1d04 | advances the sprite frame by the step at +0x61 | I |
| 0x70007f1e24 | writes bit 19 of +0x26 from x1, saving the old word | I |
| 0x70007f1e9c | table lookup then a flag update via f_70007e75f8 | I |
| 0x70007f1f18 | builds a request record then applies f_70008756a0 | I |
| 0x70007f229c | returns zero | I |
| 0x70007f22a4 | resets the sprite state then calls f_70007f2574 | I |
| 0x70007f2574 | queries the property map then calls f_70007f3c68 | I |
| 0x70007f2628 | queries the property map then calls f_700083f0f8 | I |
| 0x70007f26f0 | checks the flags at +0x35 and updates via f_70008a2488 | I |
| 0x70007f27e8 | rebuilds the entry unless bit 9 of +0x35 is set | I |
| 0x70007f2870 | clears +0x40 and rebuilds via f_700083daa4 | I |
| 0x70007f2904 | main property update: reads the map and rebuilds the sprite | I |
| 0x70007f2d14 | property update then rebuild via f_700083f21c | I |
| 0x70007f2f88 | property lookup then the f_700083dde4 update | I |
| 0x70007f3178 | sums block positions into four output rectangles | I |
| 0x70007f36e8 | computes the row layout then applies positions via f_70007e7708 | I |
| 0x70007f3c68 | computes the column layout and applies it via f_70007f3178 | I |
| 0x70007f4088 | skips when +0x35 bit 9 is set, else builds via f_700083f008 | I |
| 0x70007f41e8 | full property rebuild of the sprite via f_70007fa490 | I |
| 0x70007f4628 | queries the property map and returns 3 | I |
| 0x70007f4674 | queries the property map then stores the result | I |
| 0x70007f46c0 | gets a value into an out slot via f_70007d5954, returns 3 | I |
| 0x70007f470c | looks up an entry via f_70007d5954 into the slot at x29+0x18 | I |
| 0x70007f4758 | compares the f_70007d5954 lookup result, returns 0 or 1 | I |
| 0x70007f47a0 | compares the f_70007d57fc lookup result, returns 0 or 1 | I |
| 0x70007f47e8 | queries f_70007d5954 and returns through saved vector registers | I |
| 0x70007f4838 | queries f_70007d57fc and returns through saved vector registers | I |
| 0x70007f4888 | second f_70007d5954 query wrapper saving vector registers | I |
| 0x70007f48d8 | queries f_70007d57fc then zeroes blocks at +0x100 and +0x160 | I |
| 0x70007f4b2c | memsets 0x180 bytes at +0xa98 and resets the list head | I |
| 0x70007f4b6c | calls f_70007f26f0 then f_70007d5b70 on the entry | I |
| 0x70007f4bb4 | calls f_70007f27e8 then f_70007d5b70 on the entry | I |
| 0x70007f4bf8 | calls f_70007f2870 then clears 2 bytes at +0xc8 | I |
| 0x70007f4c80 | builds an entry view via f_70007fc080, compares the +0xca count | I |
| 0x70007f4e10 | indexes the entry array with +0xc8/+0xca, 0xffff when null | I |
| 0x70007f4ea0 | large UI update calling f_70007f5520 and f_70008a1740 | I |
| 0x70007f5520 | element walk calling the f_70007d5c3c and f_70007d5ba0 range helpers | I |
| 0x70007f5720 | computes a position from +0xd2/+0xca then calls f_70007f5520 | I |
| 0x70007f5b80 | very large layout routine calling f_70007e7650 and f_70007d5aa8 | I |
| 0x70007f61dc | returns +0x9c float when +0xd8 bit4 clear, else f_70007d5aa8 | I |
| 0x70007f6214 | mirror getter reading +0x98 guarded by +0xd8 bit4 | I |
| 0x70007f624c | large update calling f_70007e9494 and f_70011b16d4 | I |
| 0x70007f6550 | reads +0xca then calls f_70007f7bc0 and f_70007f7d70 | I |
| 0x70007f66a0 | reads two element values via f_70007fb14c and f_70007d5aa8 | I |
| 0x70007f6980 | walks entries with the f_70007d5be4 and f_700089a370 iterators | I |
| 0x70007f6f50 | large layout blend using f_70007f7ac0 and a float multiply-subtract | I |
| 0x70007f77bc | switches on the 2-bit field at +0xda then calls f_70007f7870 | I |
| 0x70007f7870 | reads f_70007d5aa8 and f_70007d5a50 values across the +0xca entries | I |
| 0x70007f7ac0 | returns the f_70007f7bc0 or f_70007f7d70 value, zero when null | I |
| 0x70007f7bc0 | entry getter validating with f_70008bc9a0, range from f_70007d5c3c | I |
| 0x70007f7d70 | second entry getter using the f_70007d5c3c range helpers | I |
| 0x70007f7f20 | dispatches to f_70007f7bc0 or f_70007f7d70 on +0xd8 bit4 | I |
| 0x70007f7f40 | copies an entry range with memmove and the vector helpers | I |
| 0x70007f8170 | walks the +0xca entries calling f_70007d5aa8 and f_70007d5a50 | I |
| 0x70007f8460 | iterates the vector and calls f_70007f8590 per element | I |
| 0x70007f8590 | per-element update calling f_70007fa490 and f_70007f86e0 | I |
| 0x70007f86e0 | checks the +0xce count then calls f_70007f5720 and f_70007f6f50 | I |
| 0x70007f87c0 | large update running f_70007f36e8 then f_70007e8638 | I |
| 0x70007f8c50 | variant of f_70007f87c0 using f_70007f3c68 and f_70007e62d4 | I |
| 0x70007f9130 | finds or inserts an entry, calls f_70007fca88 | I |
| 0x70007f9354 | collects entries whose +0xce count is non-zero | I |
| 0x70007f9450 | dispatches to f_70007f9590 after counting the +0xca entries | I |
| 0x70007f9590 | large iterator rebuild of the entry list | I |
| 0x70007f9ba0 | inserts an entry through f_70007d5c60, calls f_70007fc610 | I |
| 0x70007f9c50 | walks entries, inserting with f_70007f9ba0 and f_70007f9ff4 | I |
| 0x70007f9ff4 | iterator walk ending in a tail call to f_70007f9c50 | I |
| 0x70007fa3a4 | tests +0x35 bit 10 and returns a boolean | I |
| 0x70007fa46c | returns the +0xc4/+0xc0 ratio, -1.0f when empty | I |
| 0x70007fa490 | computes the element rectangle from f_70007fa3a4 and f_70007fa6e0 | I |
| 0x70007fa6e0 | computes an offset from the +0xc8 count and +0xca limit | I |
| 0x70007fa820 | checks +0x26 bit 19 then calls f_70007fa490 | I |
| 0x70007fa938 | loads the +0xc0 float pair, stores +0xb4, tail f_70007f2904 | I |
| 0x70007faa20 | reads +0xd7 and tail-calls f_70007f2904 | I |
| 0x70007faae0 | uses the +0x56 flag, calls f_70007fab90 then f_70007fbc10 | I |
| 0x70007fab90 | vector walk calling f_70007faf9c per entry | I |
| 0x70007faf9c | compares its argument with 6 then calls f_70007f7870 | I |
| 0x70007fb14c | reads f_70007d5aa8 and f_70007d5a50 values, keyed on +0xd7 | I |
| 0x70007fb310 | returns an f_70007d5c28 lookup or a 0xffff sentinel | I |
| 0x70007fb458 | stores the argument on the stack then calls f_70007fb4a8 | I |
| 0x70007fb484 | thin forwarding wrapper to f_70007fb4a8 | I |
| 0x70007fb4a8 | builds a list via f_7000df0e34 and f_70007fb310, then f_70007fbaa0 | I |
| 0x70007fbaa0 | iterates the vector calling f_70007fbc10 per node | I |
| 0x70007fbc10 | advances a vector node then tail-calls f_70007fbd28 | I |
| 0x70007fbd28 | container search over f_70007d5c60 to f_70007d5cf0 with f_7000817f38 | I |
| 0x70007fbe60 | container search using the predicate f_7000818010 | I |
| 0x70007fbf78 | container search using the predicate f_7000818080 | I |
| 0x70007fc080 | container search using the predicate f_70008180e8 | I |
| 0x70007fc140 | clears bit 18 of a 32-bit field, calls f_70007ea6c0 | I |
| 0x70007fc508 | container search using the predicate f_7000818264 | I |
| 0x70007fc610 | search keyed on +0x26/+0x2a with the predicate f_70008187f0 | I |
| 0x70007fc774 | container search using the predicate f_7000818940 | I |
| 0x70007fc8f4 | container search using the predicate f_7000818a60 | I |
| 0x70007fca88 | rebuilds a container, zeroing the blocks at +0x160 and +0x1c0 | I |
| 0x70007fd088 | memsets 0x780 bytes at +0xab0 and resets the list head | I |
| 0x70007fd0c8 | looks up an entry then stores the result at +0xc4 | I |
| 0x70007fd164 | runs f_70007f27e8 then f_70007d5d14 and f_70007d5f18 | I |
| 0x70007fd1d0 | runs f_70007f2870 then stores the lookup at +0xc4 | I |
| 0x70007fd270 | extracts +0x26 bit 20 and calls f_7000809820 | I |
| 0x70007fd410 | large layout update keyed on the +0xf4 count | I |
| 0x70007fda10 | reads float values via f_70007d5a50 and f_70007d5e40 | I |
| 0x70007fdd24 | iterates entries calling f_70007d5dec and f_70007d4d00 | I |
| 0x70007fded4 | compares +0xec then tail-calls f_70008056a0 | I |
| 0x70007fe1a0 | very large list rebuild with memset and f_70007e7650 | I |
| 0x70007febc8 | guards on +0xbc then reads +0x14, else tail f_70007d5aa8 | I |
| 0x70007febf8 | guards on +0xb8 then reads +0x10, else tail f_70007d5a50 | I |
| 0x70007fec28 | second large update sharing the f_70007e9494 and f_70011b16d4 callees | I |
| 0x70007fef50 | tests +0x35 bit 10 and compares against +0xf4 | I |
| 0x70007ff030 | compares an element float to +0xf4 when +0x35 bit10 is set | I |
| 0x70007ff150 | predicate combining +0x35 bit10 with the f_70007d5dec result | I |
| 0x70007ff2a0 | finds the entry by +0xe8 and calls f_700080d0b0 | I |
| 0x70007ff490 | computes an element value from +0x26 via f_70007f22a4 and f_7000803630 | I |
| 0x70007ff6a0 | huge routine ending in a tail call to f_70008026f0 | I |

</details>
<details>
<summary>0x7000800000 – 0x700083ffff · 391 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x70008000a0 | checks the +0xe8 count then calls f_7000801bb0 and f_70007fded4 | I |
| 0x7000800180 | large layout routine running f_70007f36e8 then f_7000809080 | I |
| 0x7000800780 | twin layout routine using f_70007f3c68 and f_70007e62d4 | I |
| 0x7000800d90 | finds an element and stores it into the container node | I |
| 0x7000800fc0 | uses the +0xf4 count and dispatches to f_7000801100 | I |
| 0x7000801100 | large iterator walk with the f_700089e010 and f_70008a254c helpers | I |
| 0x7000801730 | reads f_70007d5dec, f_70007d5e10 and an f_70007d5aa8 lookup | I |
| 0x7000801954 | collects entries whose +0xe8 count is non-zero | I |
| 0x7000801a4c | inserts an element then calls f_700080b100 | I |
| 0x7000801b00 | lookup through f_70007d5dec into a stack slot | I |
| 0x7000801bb0 | list rebuild ending in a tail call to f_7000802240 | I |
| 0x7000802240 | per-element update keyed on +0xf4, calls f_7000802bb4 | I |
| 0x700080251c | compares +0xf4 with its argument, returns 0 or 1 | I |
| 0x7000802590 | inserts into the container at +0x115, calls f_7000848d30 | I |
| 0x70008026f0 | large container rebuild using f_70007d5f40 and f_70007d6090 | I |
| 0x7000802bb4 | walks elements with the f_700089e8c4 and f_70008a254c helpers | I |
| 0x7000802e20 | vector walk ending in a tail call to f_700080318c | I |
| 0x700080318c | inserts an element or returns zero when a pointer is null | I |
| 0x70008033bc | returns +0xec minus +0xf2 as a 16-bit difference | I |
| 0x7000803428 | second +0xec minus +0xf2 difference helper | I |
| 0x70008034a4 | compares +0xf4 with its argument, returns a boolean | I |
| 0x7000803518 | returns the +0xd0/+0xd4 ratio, -1.0f when empty | I |
| 0x7000803540 | checks the +0x10f flag then reads an element float | I |
| 0x7000803630 | large layout routine calling f_7000803d30 and f_70007d4bb8 | I |
| 0x7000803d30 | vector walk ending in a tail call to f_7000803e60 | I |
| 0x7000803e60 | appends a new node to the list at +0x8 | I |
| 0x7000803f80 | runs f_7000803630 and f_7000871afc for one element | I |
| 0x7000804220 | sets +0xc4 from +0xcc/+0xd4 then calls f_700080cdc8 | I |
| 0x7000804330 | finds an element by +0xf4 then calls f_7000805ec0 | I |
| 0x7000804440 | uses the +0x82 flag, calls f_7000802e20 and f_70007fbc10 | I |
| 0x700080450c | compares its argument with 6 then calls f_700080ca6c | I |
| 0x7000804760 | gathers element values then tail-calls f_70007f2904 | I |
| 0x70008048b0 | queries f_70007f46c0 and f_70007f470c then tail-calls f_70007d58f8 | I |
| 0x7000804bf4 | returns the f_700080ccd0 or f_70007d57a0 value, zero on null | I |
| 0x7000804c98 | accumulates a float through f_70007d5aa8 with a multiply-add | I |
| 0x7000804de0 | counts the entries that satisfy f_70007d5e10 | I |
| 0x7000804ec0 | returns an f_70007d6610 lookup or a 0xffff sentinel | I |
| 0x7000804fc4 | stores the argument on the stack then calls f_7000805014 | I |
| 0x7000804ff0 | thin forwarding wrapper to f_7000805014 | I |
| 0x7000805014 | builds a list via f_7000df0e34 with clamped f_7000804ec0 lookups | I |
| 0x7000805570 | gated by +0x35 bit10, compares +0xf4 then f_70007ff030 | I |
| 0x700080565c | short-circuits f_7000805570 and f_70007ff150 then tail f_70007ff2a0 | I |
| 0x70008056a0 | container rebuild calling f_700080c78c, keyed on +0xe8 | I |
| 0x70008059b0 | copies an element range with memmove then calls f_7000806190 | I |
| 0x7000805c10 | reads element values via f_70007d5dec and f_70007d5e10, returns float | I |
| 0x7000805ec0 | list update ending in a tail call to f_7000806174 | I |
| 0x7000806190 | vector walk tail-calling f_7000806300 | I |
| 0x7000806300 | vector walk tail-calling f_7000806470 | I |
| 0x7000806470 | container search using the predicate f_7000817f38 | I |
| 0x70008066fc | reads node field +0x0 then forwards to f_7000817f38 | I |
| 0x70008067c8 | container search through f_70007d6984 to f_70007d6aa4 | I |
| 0x7000806a94 | container search using the predicate f_7000818080 | I |
| 0x7000806d28 | container search using the predicate f_70008180e8 | I |
| 0x7000806f10 | clears bit 18 of a field then searches with f_700081810c | I |
| 0x700080739c | container search using the predicate f_7000818264 | I |
| 0x70008076a0 | search keyed on +0x26/+0x2a with the predicate f_70008187f0 | I |
| 0x700080793c | large container walk over f_70007d6984 to f_70007d6a5c | I |
| 0x7000807e64 | container walk then calls f_70007e8638 | I |
| 0x7000808028 | very large container walk using f_70007d69f0 and f_70007d6a14 | I |
| 0x700080873c | calls f_70007e6268 then the predicate f_7000818a60 | I |
| 0x70008089fc | container search using the predicate f_7000818b90 | I |
| 0x7000808d24 | resolves node field +0x8 then forwards to f_7000818b90 | I |
| 0x7000808e54 | container lookup between f_70007d69a8 and f_70007d69cc calling f_7000808f00 | I |
| 0x7000808f00 | tests the node at +0x38, calls f_70007ea6c0 | I |
| 0x7000809028 | memsets 0x19c80 bytes at +0xac8 then resets counters | I |
| 0x7000809080 | container walk using f_70007d67b8 and f_70007d6894 | I |
| 0x70008092a8 | reads node field +0x0 then forwards to f_7000817f38 | I |
| 0x7000809380 | container walk over the f_70007d67b8 range | I |
| 0x70008095d0 | container walk with the predicate f_7000818080 | I |
| 0x7000809820 | container walk with the predicate f_70008180e8 | I |
| 0x7000809a60 | clears bit 18 then walks with f_700081810c | I |
| 0x7000809eb0 | very large element update calling f_700080a6d0 and f_700080a5ec | I |
| 0x700080a5ec | compares the +0x7c byte then inserts via f_70007d4d00 | I |
| 0x700080a6d0 | memsets state and sets the flags at +0x3b0 and +0x410 | I |
| 0x700080aa2c | list routine sharing the f_70007e9494 and f_70011b1024 callees | I |
| 0x700080ad4c | calls f_700080aa2c then the predicate f_7000818264 | I |
| 0x700080ae34 | second variant calling f_700080aa2c then f_7000818264 | I |
| 0x700080af20 | third variant calling f_700080aa2c then f_7000818264 | I |
| 0x700080b008 | fourth variant calling f_700080aa2c then f_7000818264 | I |
| 0x700080b100 | search keyed on +0x26/+0x2a with the predicate f_70008187f0 | I |
| 0x700080b330 | large container walk with float multiply comparisons | I |
| 0x700080b774 | container work then calls f_70007e8638 | I |
| 0x700080b940 | large container walk calling f_70007e62d4 | I |
| 0x700080be9c | calls f_70007e6268 then the predicate f_7000818a60 | I |
| 0x700080c160 | container walk calling f_70008089fc and f_7000818b90 | I |
| 0x700080c3ac | resolves node field +0x8 then forwards to f_7000818b90 | I |
| 0x700080c4e0 | returns an f_70007d6970 lookup or a 0xffff sentinel | I |
| 0x700080c610 | iterator walk calling f_7000808e54 and f_70007d6850 | I |
| 0x700080c960 | checks the +0x83 flag then reads the f_70007febf8 value | I |
| 0x700080ca6c | returns the +0x70/+0x74 ratio, -1.0f when empty | I |
| 0x700080ca90 | validates x6 then calls f_700080a5ec and f_70007f2904 | I |
| 0x700080ccd0 | returns the f_70007d6800 value, zero when null | I |
| 0x700080cdc8 | stores +0x64 and compares +0x74, tail f_700080c960 | I |
| 0x700080ce10 | masks the +0x35 low nibble then calls f_700080ca90 | I |
| 0x700080ce7c | clears +0x70 and +0x68, stores +0x64 | I |
| 0x700080cea0 | reads +0x70 and calls f_700080a5ec and f_70007d6800 | I |
| 0x700080cfe0 | chains f_700080cea0, f_700080ca90 and f_700080c960 | I |
| 0x700080d0b0 | reads the +0x83 flag then returns the f_70007d6850 value | I |
| 0x700080d168 | compares +0x82 bytes when the +0x86 bit0 flag is set | I |
| 0x700080d300 | recurses into the child at +0x30 using offset +0x48 | I |
| 0x700080d324 | runs f_70007ea6c0 and f_70007e75f8 on the element | I |
| 0x700080d3d8 | very large update building float vectors at +0x20/+0x28 | I |
| 0x700080e398 | creates a temporary blur render target via f_70008102dc | C |
| 0x700080e888 | large GPU blur pass calling f_70011adbbc and f_70011ada68 | I |
| 0x700080ef14 | reads +0x40 and fetches a texture through f_70008a2370 | I |
| 0x700080efcc | rebases the +0x40 pointer from absolute to relative | I |
| 0x700080f020 | advances +0x40 by x1 and recurses into the child | I |
| 0x700080f054 | checks +0x26 bit 19 then calls f_70007ea350 | I |
| 0x700080f200 | update routine calling f_70007d7500, f_70007d6d68, f_70007e6320 | I |
| 0x700080f370 | spills v8-v15 then calls six element helpers | I |
| 0x700080f560 | reads pointer at +0x30 and calls two helpers | I |
| 0x700080f618 | loads float +0x14, scales by 0.125, converts to int | I |
| 0x700080f85c | calls three b8 helpers then compares counter with 2 | I |
| 0x700080fd44 | clears local, calls f_70007d7a94, returns boolean | I |
| 0x700080fdb4 | packs three bytes into a 32-bit colour word | I |
| 0x700080feb0 | tests bit returned by f_70007d7a94 then calls f_70008bc630 | I |
| 0x700080ff2c | tests f_70007d7b70 bit then calls f_70008bc7b0 | I |
| 0x700080ffa8 | builds offscreen render target through f_700080f6ac | C |
| 0x70008100bc | returns 1 when two 64-bit values are equal | I |
| 0x700081017c | loads pointer at +0xd98 and calls f_70011ad110 | I |
| 0x7000810234 | tests float at +0x27c8, calls f_70011ac780 when nonzero | I |
| 0x7000810284 | checks +0xd98 and +0xb00, calls f_7001c1fb20 at +0x8c8 | I |
| 0x7000810a38 | large element update calling six UI helpers | I |
| 0x7000810df0 | reads +0x38, calls f_700080f618 and f_70008b8a24 | I |
| 0x7000810eec | frees the pointer at +0x8 when it is non-zero | C |
| 0x7000810ff8 | reads flag byte +0x3b, binds texture via f_70008a2370 | C |
| 0x70008110b4 | tests bit 4 of byte +0x3b, calls f_700087542c | I |
| 0x7000811118 | tests bit 4 of +0x3b, calls f_7000875430 | I |
| 0x7000811180 | clears stack slot, tests bit 4, calls f_70008755c0 | I |
| 0x70008111cc | stores x1, calls three helpers, dispatches through vtable+0x70 | I |
| 0x70008120e4 | rewrites bit 19 of flags at +0x26 from byte argument | I |
| 0x7000812164 | writes 1.0 float pairs at +0xa50, tails f_7000df0950 | I |
| 0x7000812230 | large texture-bind build using f_70008a2370 and f_7000875370 | C |
| 0x70008125f0 | sibling texture build using f_700087542c and f_70007d7d9c | I |
| 0x7000812940 | sibling texture build using f_7000875430 and f_70007d7d70 | I |
| 0x7000812c80 | tests bit 18 of flags +0x26 then calls f_7000812f30 | I |
| 0x7000812f30 | reads halfword +0xb9, calls f_70008a1590 and f_7000deff40 | I |
| 0x7000813210 | builds NULL-terminated argument list then calls f_7000df1240 | I |
| 0x7000813670 | largest element update, 3616-byte body, six helpers | I |
| 0x7000814490 | transforms four float pairs and zeroes +0x38 | I |
| 0x7000814630 | zeroes state with memset then reads flags +0x26 | I |
| 0x7000814890 | checks byte +0xb0, calls f_70007f0db4 and f_700086ab80 | I |
| 0x70008149f0 | large pass calling f_7000845a80 and f_70007e8638 | I |
| 0x70008152e0 | scales four floats by the common factor v12 | I |
| 0x7000815c48 | returns zero | I |
| 0x7000815c50 | layout pass calling f_700089a370 and f_70008a2568 | I |
| 0x7000816170 | 3520-byte layout pass that rotates using cosf | C |
| 0x7000816f30 | reads halfword +0xa0 then large layout pass | I |
| 0x7000817900 | reads halfword +0xa0 then 1300-byte layout pass | I |
| 0x7000817e14 | forwards a stack slot to f_7000817e64 | I |
| 0x7000817e40 | wrapper passing x0 to f_7000817e64 | I |
| 0x7000817e64 | constructs container with zeroed args through four f_7000df0 helpers | I |
| 0x7000817f38 | shared 30-caller texture setter using f_70008a2370 | C |
| 0x7000818010 | reads +0x38 and +0x48, calls f_70007e98f0 | I |
| 0x7000818080 | adds +0x38 to the element base then calls f_70007e9bd0 | I |
| 0x70008180e8 | tail-calls f_70007e9eb0 with the +0x48 offset | I |
| 0x700081810c | requires two pointers then calls f_70008a14c0 | I |
| 0x7000818264 | shared 40-caller element refresh ending in f_70007d5418 | I |
| 0x7000818788 | returns flag derived from halfword +0x4d after f_70007d5418 | I |
| 0x70008187f0 | sets bit 19 of +0x26 from argument, calls f_70008a1820 | I |
| 0x7000818940 | wrapper calling f_70007e6320 then f_70007e8310 | I |
| 0x7000818a60 | wrapper calling f_70007e6320 then f_70007e7aa0 | I |
| 0x7000818b90 | reads pointer at +0x38 then calls f_70007e65dc | I |
| 0x7000818c48 | zeroes 0xa80 bytes at +0xb78 and links +0xb80 | C |
| 0x7000818cc8 | returns zero | I |
| 0x7000818cd0 | dispatches to f_7000828f24 then tail-calls f_70008193cc | I |
| 0x70008193cc | element build calling f_7000819a94 with geometry helpers | I |
| 0x7000819a94 | layout then f_700081a254 using f_7000821540 lookup | I |
| 0x7000819db0 | walks children calling f_700081a254 and f_70007d8238 | I |
| 0x7000819fc8 | reads count byte +0x11b, calls f_70007d8068 and f_70007d8094 | I |
| 0x700081a184 | computes an index from the 3-byte field at +0x11d | I |
| 0x700081a1f4 | returns count at +0x11b plus one | I |
| 0x700081a254 | fills +0x2e0/+0x2f0/+0x2f8 then tails f_7000df0950 | I |
| 0x700081ac78 | builds quad fields then finalises through f_70007d81cc | I |
| 0x700081aea4 | forwards the element and flag to f_7000817f38 | I |
| 0x700081af70 | sibling quad build reading the +0x68 pointer | I |
| 0x700081b1d0 | sibling quad build through f_7000829350 and f_7000818080 | I |
| 0x700081b490 | reads LD64[x1]+0x10 then calls f_700081b730 | I |
| 0x700081b730 | index from +0x11d, calls f_70008180e8 | I |
| 0x700081b984 | passes a zeroed byte at sp+0x1c to f_700081a254 | I |
| 0x700081b9f0 | largest list-element pass, 4336 bytes, six helpers | I |
| 0x700081cae0 | NULL-terminated helper list then f_700081ee10 | I |
| 0x700081ce30 | vertex build using f_70007d845c and f_70007d8214 | I |
| 0x700081d3a0 | big pass querying f_700082a208 and f_7000821200 | I |
| 0x700081dc50 | accumulates float times index from +0x11d | I |
| 0x700081de80 | largest element update, 3984 bytes, calls f_700081ee10 | I |
| 0x700081ee10 | reads flags +0x35 then tail-calls f_7000822120 | I |
| 0x700081ef5c | rebuilds via f_70008293b0 then reads count +0x11b | I |
| 0x700081efc0 | large clipped pass ending with call f_7000828e00 | I |
| 0x700081f7d0 | geometry helper calling f_70007d845c and f_70007d85e8 | I |
| 0x700081f8f4 | text-shaping helper calling f_70011b16d4 and f_70007e9404 | I |
| 0x700081fc14 | reads count byte +0x11b then calls f_7000818264 | I |
| 0x700081fd40 | wraps a vertex index using +0x104 and +0x112 limits | I |
| 0x700081fe84 | calls f_700081fd40 then f_70008226bc | I |
| 0x700081fffc | text run then f_7000818264 | I |
| 0x7000820120 | big pass mixing f_700081dc50 and f_7000818264 | I |
| 0x70008209a4 | stores a float into the array at x8 plus index times four | I |
| 0x7000820cac | second text run then f_7000818264 | I |
| 0x7000820dd0 | accumulates size when bit 10 of +0x35 is set | I |
| 0x7000820fc0 | bit-10 sibling calling f_70008284bc and f_70008bc9a0 | I |
| 0x7000821200 | clamps a comparison result to 0 or 9 | I |
| 0x7000821410 | computes from +0x11d using f_70008284bc | I |
| 0x7000821540 | compares the two 16-bit results of f_70007d8068 | I |
| 0x7000821650 | 600-op index build then f_700081a254 | I |
| 0x7000821f08 | two-pointer guarded lookup calling f_70008284bc | I |
| 0x7000822120 | rebuild after f_7000886ee4 then f_700081a254 | I |
| 0x700082267c | calls f_7000821f08 with 1 then tails with 2 | I |
| 0x70008226bc | compares +0x104 and +0x112 counters, returns boolean | I |
| 0x70008227b4 | logs the element mask then calls f_700081cae0 | C |
| 0x7000822f90 | switches on low nibble of flags at +0x35 | I |
| 0x70008230b4 | clears halfword +0xfe then rebuilds via f_70008293b0 | I |
| 0x7000823150 | vertex generation pass using f_70007d845c | I |
| 0x7000823560 | vertex pass returning an equality flag | I |
| 0x7000823a60 | rebuild pass chaining f_7000823150 and f_7000823560 | I |
| 0x7000824140 | same rebuild plus a f_7000821540 lookup | I |
| 0x7000824828 | clip pass calling f_70008291e4 and f_7000824d48 | I |
| 0x7000824d48 | mutual pass with f_7000824828, unsigned compares | I |
| 0x7000825230 | adds count-and-7 low bits to a float from f_7000821200 | I |
| 0x70008252e8 | clamps a value by +0x102 through f_700089a370 | I |
| 0x7000825420 | row layout pass starting from f_7000821200 | I |
| 0x7000825750 | builds horizontal-list cells through f_70008259a0 | I |
| 0x70008259a0 | cell builder calling f_70008187f0 and f_70008a0970 | I |
| 0x7000825ca0 | loops over cells calling f_70008a2568 | I |
| 0x7000826120 | quad expansion using f_7000821f08 | I |
| 0x70008267f0 | large pass ending with a float divide | I |
| 0x7000826fbc | wraps f_70007e8638 with a full vector spill | I |
| 0x7000827180 | ORs 0x40000 into the flag word and stores it at +0 | I |
| 0x7000827bbc | builds state then calls f_7000818a60 | I |
| 0x7000827e80 | quad pass calling f_7000828294 and f_7000818b90 | I |
| 0x7000828294 | guards LD64[x0+0x8] then calls f_7000818b90 | I |
| 0x70008283d0 | returns absolute index from the 3-byte field +0x11d | I |
| 0x70008284bc | clamps the index from f_70007d8068 result | I |
| 0x7000828598 | divides +0x106 by count +0x11b then tails f_7000825420 | I |
| 0x70008285f0 | iterates vertices via f_70007d8328 and returns magnitude | I |
| 0x700082874c | forwards a stack slot to f_700082879c | I |
| 0x7000828778 | wrapper forwarding x0 to f_700082879c | I |
| 0x7000828bcc | returns zero when either variant f_7000820dd0 or f_7000820fc0 hits | I |
| 0x7000828cdc | text-run helper then f_7000818264 | I |
| 0x7000828e00 | adds 0x4c0, calls f_700000e650, tails f_7000828f38 | I |
| 0x7000828f38 | cell insert path clearing +0x40 | I |
| 0x7000829174 | lookup then f_7000829c48 | I |
| 0x70008291e4 | lookup then f_700083f0f8 | I |
| 0x7000829254 | tests bit 9 of +0x35 then calls f_700083d904 | I |
| 0x7000829304 | tests bit 9 of +0x35 then calls f_700083da14 | I |
| 0x7000829350 | clears +0x40 then tails f_700083f0f8 | I |
| 0x70008293b0 | rebuild helper: lookup then f_7000819a94 | I |
| 0x7000829514 | float init then f_700083f21c | I |
| 0x7000829600 | lookup then f_700083dde4 | I |
| 0x7000829700 | zeroes four output ints then fills them via f_70007d8530 | I |
| 0x7000829938 | resolves a cell rectangle via f_7000829700 | I |
| 0x7000829c48 | compares two floats and rebuilds via f_70008293b0 | I |
| 0x7000829ec4 | compares the +0x38 pointer then calls f_700083f008 | I |
| 0x7000829f80 | tails f_7000822f90 when flags-and-0x3f equals 0x10 | I |
| 0x7000829f9c | checks flags +0x35 then rebuilds via f_700083f0f8 | I |
| 0x700082a208 | returns 3, reading byte +0x5c on the lookup path | I |
| 0x700082a250 | returns 1 unless the lookup result is at least 0 | I |
| 0x700082a298 | returns a float fetched by the f_70007d8530 lookup | I |
| 0x700082a2e8 | sibling of f_700082a298 returning the lookup float | I |
| 0x700082a348 | stores x1 in a stack slot then calls three helpers | I |
| 0x700082a3c4 | reads the object at +0xd98 then calls f_70007e7650 | I |
| 0x700082a430 | toggles bit 19 of +0x26 from the byte argument | I |
| 0x700082a4a4 | XORs flag words and ORs 0x40000 into +0 | I |
| 0x700082a528 | computes a distance with sqrtf when flag words differ | C |
| 0x700082a650 | returns zero | I |
| 0x700082a658 | stores x1 in a stack slot, calls f_7000889f4c and helpers | I |
| 0x700082a7e4 | dispatches on a byte argument no greater than 3 | I |
| 0x700082a85c | zeroes 0xa80 bytes at +0xba0 and links +0xba8 | C |
| 0x700082a8dc | returns zero | I |
| 0x700082a8f0 | dispatches to f_7000828f24 then tails f_700082afec | I |
| 0x700082afec | second-class constructor body building f_700082b6c4 | I |
| 0x700082b6c4 | sibling of f_7000819a94 using f_70007d456c | I |
| 0x700082b9e0 | vertex walk calling f_700082be6c | I |
| 0x700082bbe8 | reads count byte +0x11b, helper for 16 callers | I |
| 0x700082bda4 | computes an index from +0x11d, OR-ing in 1 | I |
| 0x700082be1c | returns count at +0x11b plus one | I |
| 0x700082be6c | fills +0x2e0 to +0x2f8 then tails f_7000df0950 | I |
| 0x700082c858 | sibling builder of f_700081ac78 | I |
| 0x700082ca84 | forwards the element and flag to f_7000817f38 | I |
| 0x700082cb50 | sibling of f_700081af70 reading the +0x68 pointer | I |
| 0x700082cdb0 | sibling of f_700081b1d0 using f_7000818080 | I |
| 0x700082d070 | sibling of f_700081b490 reading LD64[x1]+0x10 | I |
| 0x700082d320 | sibling of f_700081b730 using the +0x11d index | I |
| 0x700082d580 | passes a zeroed byte to f_700082be6c | I |
| 0x700082d5e0 | sibling of f_700081b9f0, 4352-byte pass | I |
| 0x700082e6e0 | sibling of f_700081cae0 with the NULL list call | I |
| 0x700082ea40 | sibling of f_700081ce30 vertex pass | I |
| 0x700082efa0 | sibling of f_700081d3a0 ending with f_7000833d70 | I |
| 0x700082f844 | sibling of f_700081dc50: index times float | I |
| 0x700082fa80 | sibling of f_700081de80, 4048-byte pass | I |
| 0x7000830a50 | sibling of f_700081ee10, tails f_7000833d70 | I |
| 0x7000830b9c | sibling of f_700081ef5c | I |
| 0x7000830c00 | sibling of f_700081efc0 ending with f_700083ab70 | I |
| 0x70008313a0 | sibling of f_700081f7d0 geometry helper | I |
| 0x70008314d0 | sibling of f_700081f8f4 text helper | I |
| 0x70008317f0 | sibling of f_700081fc14 | I |
| 0x700083191c | sibling of f_700081fd40, fma then subtract | I |
| 0x7000831a9c | sibling of f_700081fe84 | I |
| 0x7000831c0c | sibling of f_700081fffc | I |
| 0x7000831d30 | sibling of f_7000820120 | I |
| 0x70008325bc | sibling of f_70008209a4, stores a float into an array | I |
| 0x70008328c4 | sibling of f_7000820cac | I |
| 0x70008329e8 | sibling of f_7000820dd0, bit 10 of +0x35 | I |
| 0x7000832c24 | sibling of f_7000820fc0 | I |
| 0x7000832e64 | sibling of f_7000821200 clamping to 0 or 9 | I |
| 0x7000833074 | sibling of f_7000821410 | I |
| 0x70008331a4 | sibling of f_7000821540, tests bit 17 | I |
| 0x70008332f0 | sibling of f_7000821650, reads byte +0x11a | I |
| 0x7000833b54 | sibling of f_7000821f08, two-pointer guard | I |
| 0x7000833d70 | sibling of f_7000822120 using f_7000886ee4 | I |
| 0x700083431c | tests query id 3, then tails f_7000833b54 with id 4 | I |
| 0x700083435c | selects x8 or 1 on CC_LE after comparing +0x112 and +0x104 | I |
| 0x7000834484 | applies uiElementDataList mask and dispatches to f_70008a1820 | C |
| 0x7000834c90 | dispatches on 4-bit subtype at +0x35 to layout helpers | I |
| 0x7000834db4 | clears 16-bit flag at +0xfe then tails f_7000873058 | I |
| 0x7000834e50 | rebuilds row layout through f_70007d46f0 family helpers | I |
| 0x7000835280 | draws row content then tail-calls f_7000836a2c | I |
| 0x7000835790 | lays out and draws row via f_7000834e50, f_7000835280 | I |
| 0x7000835e70 | row update calling f_70008331a4, f_7000834e50, f_7000835280 | I |
| 0x7000836558 | rebuilds row and recurses into f_7000836a2c | I |
| 0x7000836a2c | walks children, mutually recursing with f_7000836558, comparing counts | I |
| 0x7000836f08 | converts 3-bit field at +0x11d to float and adds base | I |
| 0x7000836fc0 | clamps index from +0x102 and refreshes list via f_700089a370 | I |
| 0x70008370f8 | iterates entries, updating each with f_7000832e64 and flags | I |
| 0x7000837428 | adds element: calls f_7000837640 then container insert helpers | I |
| 0x7000837640 | constructs element: zeroes stack slot, calls ctor f_70008a0970 | I |
| 0x7000837930 | loops the list calling f_70008a2568 per element | I |
| 0x7000837db0 | queries f_7000833b54 then rebuilds children through f_70007d475c | I |
| 0x7000838480 | computes ratio with FOP_DIV and forwards to f_7000896410 | I |
| 0x7000838c4c | updates element by calling f_70007e8638 with arguments | I |
| 0x7000838e10 | rebuilds layout and sets dirty bit 0x40000 in flags at +0x0 | I |
| 0x700083984c | forwards each row to f_70007e6268 and f_7000818a60 | I |
| 0x7000839b10 | iterates entries calling f_7000839f14 and f_7000873bd4 | I |
| 0x7000839f14 | loads pointer at +0x8 and calls f_7000818b90 on it | I |
| 0x700083a050 | computes count from +0x11d/+0x11f and clamps negatives to zero | I |
| 0x700083a13c | returns one of two values after 16-bit id test | I |
| 0x700083a218 | divides +0x106 by +0x11b and tails f_70008370f8 | I |
| 0x700083a270 | collects items via callback f_70007d4828 and clamps count | I |
| 0x700083a3cc | spills argument to stack and calls f_700083a41c | I |
| 0x700083a3f8 | forwards stack argument pointer to f_700083a41c | I |
| 0x700083a84c | returns 0 when f_70008329e8 or f_7000832c24 is true | I |
| 0x700083a95c | returns float difference of 16-bit fields +0x112 and +0x104 | I |
| 0x700083aa4c | forwards element and flag to f_70008314d0, f_70007d4c20 | I |
| 0x700083ab70 | second variant forwarding to f_70008314d0 and f_70007d4c20 | I |
| 0x700083ac94 | gets texture via f_70008a2370 when bit0 of +0x41 set | C |
| 0x700083addc | tests bit0 of +0x41 then calls f_70007d56b8, f_700087542c | I |
| 0x700083ae78 | reads flag +0x41 then calls f_70007d56b8, f_7000875430 | I |
| 0x700083af1c | tests bit0 of +0x41 and calls f_70008755c0 | I |
| 0x700083afa8 | tests bit0 of +0x41, returns boolean from f_7000deff40 | I |
| 0x700083b05c | tests bit1 of +0x41, returns boolean from f_7000deff40 | I |
| 0x700083b110 | zeroes a 0x18-byte out struct, tails f_70000001d0 | I |
| 0x700083b330 | compares floats at +0x4 of two objects, returns sign | I |
| 0x700083b370 | compares floats at +0x8 of two objects, returns sign | I |
| 0x700083b3a4 | resolves self-relative pointer at +0x30, tails f_70007e94e0 | I |
| 0x700083b3d8 | bases +0x48 offset on x19, calls f_70007e98f0 | I |
| 0x700083b420 | adds x1 to pointer at +0x30, tails f_70007e9bd0 | I |
| 0x700083b448 | passes pointer at +0x30 and +0x48 base to f_70007e9eb0 | I |
| 0x700083b470 | updates row fields then dispatches through f_700088a8c4 | I |
| 0x700083b710 | sorts entries with qsort then calls f_700083c380 and f_700083c920 | C |
| 0x700083b908 | returns 0 when non-negative, else x8 (CC_PL test) | I |
| 0x700083ba1c | calls f_70007eab50 for both objects, adding 0xd98 base | I |
| 0x700083bab8 | compares bit19 of +0x26 with arg, tails f_70007ea350 | I |
| 0x700083bb70 | accumulates float totals, dispatches to f_70007e8310 | I |
| 0x700083bdb0 | zeroes float at +0x16 and sets dirty bit 0x40000 | I |
| 0x700083c060 | calls f_70007e65dc on the pointer at +0x30 | I |
| 0x700083c120 | zeroes 16-byte out value then calls f_70007ea6c0 | I |
| 0x700083c380 | one sort pass: compares via f_70007d86b8, moves via f_70007e7708 | I |
| 0x700083c920 | sort pass gated on byte x3, compares with f_70007d86b8 | I |
| 0x700083ce40 | sort pass over a range using f_70007d86b8 and f_70007e7708 | I |
| 0x700083d3e0 | sort pass gated on byte x3, compares with f_70007d86b8 | I |
| 0x700083d904 | reads texture via f_70008a2370 when x3 bit0 set | C |
| 0x700083da14 | clamps offset against field +0x38 using f_7000818010 result | I |
| 0x700083daa4 | advances pointer at +0x38 by x19, calls f_7000818080 | I |
| 0x700083db30 | reads sub-object at +0x50 and its +0x26 flags | I |
| 0x700083dbfc | resolves handle with f_7000889f4c, calls f_70007e7448 | I |
| 0x700083dde4 | resolves handle, allocates via f_70008a23dc, calls f_70011b1024 | I |
| 0x700083dff8 | reads pointer at +0x38 then calls f_70008187f0 | I |
| 0x700083e0c0 | scales value with FOP_DIV and stores via f_7000818940 | I |
| 0x700083e8b4 | computes values with f_70007e6268, zeroes result, stores f_7000818a60 | I |
| 0x700083f008 | compares field +0x38 with x21, calls f_7000818b90 | I |
| 0x700083f0f8 | clears bit7 and sets bit8 of flags at +0x35 | I |
| 0x700083f21c | switches on 3-bit field at +0x35, formats via f_7000df0950 | I |
| 0x700083f4e8 | masks x3 to bit0, calls f_70007f26f0 and f_700083b3a4 | I |
| 0x700083f550 | calls f_70007f27e8, reads child at +0x80, calls f_700083b3d8 | I |
| 0x700083f59c | reads pointer at +0x80, adds x19, calls f_700083b420 | I |
| 0x700083f5e4 | reads child at +0x80 and tails f_700083b448 | I |
| 0x700083f5f8 | resolves handle and calls f_70007e7448, f_700083c120 | I |
| 0x700083f914 | returns float +0xa8 minus +0xa0 gated on +0x80 | I |
| 0x700083f958 | returns float +0xac minus +0xa4 gated on +0x80 | I |
| 0x700083f99c | compares float +0xac then updates layout via f_70007d57a0 | I |
| 0x700083fec8 | tests bit10 of +0x35, compares +0xa4 with zero | I |
| 0x700083ffb0 | tests bit10 of +0x35, compares +0xac with zero | I |

</details>
<details>
<summary>0x7000840000 – 0x700087ffff · 479 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000840098 | tests bit10 of +0x35, compares +0xa0 with zero | I |
| 0x700084017c | tests bit10 of +0x35, compares +0xa8 with zero | I |
| 0x7000840260 | reads flags +0x26, calls f_70007f22a4 and f_700083bab8 | I |
| 0x7000840388 | forwards element to f_70007f36e8 and f_7000896830 | I |
| 0x70008404d8 | forwards to f_70007f3c68 then f_700083bdb0 | I |
| 0x7000840684 | calls f_70007f4088 then f_700083c060 when true | I |
| 0x7000840708 | row hit test on bit10 of +0x35 and float +0xac | I |
| 0x7000840898 | column hit test on bit10 of +0x35 and float +0xa8 | I |
| 0x7000840a20 | resets scroll state: zeroes +0x88 and +0x70, clears +0x7a bits | I |
| 0x7000840acc | rebuilds row and sets dirty bit 0x40000 at +0x0 | I |
| 0x7000840ea4 | rebuilds row through f_70007d5aa8, f_700089e010, f_70007e7708 | I |
| 0x7000841274 | rebuilds row and sets dirty bit 0x40000 at +0x0 | I |
| 0x7000841648 | rebuilds row through f_70007d5a50, f_700089e010, f_70007e7708 | I |
| 0x7000841a20 | negates a float and calls f_7000840a44 for mode 3 | I |
| 0x7000841bd4 | returns 1.0f for modes up to 3, else 0.0f | I |
| 0x7000841ccc | spills argument to stack and calls f_7000841d1c | I |
| 0x7000841cf8 | forwards stack argument pointer to f_7000841d1c | I |
| 0x7000841d1c | builds a struct writing +0x90, +0x96, +0x98, tails f_7000df0950 | I |
| 0x7000842194 | constructs object: zeroes out slot, calls f_70007d8718 family | I |
| 0x700084247c | constructs sub-object then calls f_700087542c | I |
| 0x7000842630 | constructs sub-object then calls f_7000875430 | I |
| 0x70008427f0 | attaches object: stores x1, calls f_70007e7448 and f_7000842b4c | I |
| 0x7000842b4c | stores 16-bit result at +0x7e, refreshes via f_70008a1590 | I |
| 0x7000842cd8 | reads value with f_70008a14c0 into stack slots, returns 0 | I |
| 0x7000842dc0 | zeroes two out-params then walks entries via f_70007d8718 | I |
| 0x7000842f78 | resolves handle, calls f_700084310c and f_70008451dc | I |
| 0x700084310c | large redraw pass calling f_7000844570 and f_70011b09b8 | I |
| 0x7000843c6c | gated on bit19 of +0x26; calls f_700086ab80, tests +0xa4 bit4 | I |
| 0x7000843e40 | iterates entries with f_70007d8718 then calls f_70007e8310 | I |
| 0x70008440f4 | iterates entries, calls f_700086af24 and f_7000845678 | I |
| 0x700084445c | returns boolean from f_70008457c4 across list entries | I |
| 0x7000844570 | computes text metrics via f_70011b16d4 and f_70011b1024 | I |
| 0x70008447e0 | reads count at +0x2a then iterates via f_70007d8718 | I |
| 0x7000844918 | formats a float with the %.1f callee f_7000844968 | C |
| 0x7000844944 | forwards stack argument to the %.1f formatter f_7000844968 | C |
| 0x7000844c78 | gets entry via f_70007d8870 then calls f_7000869c3c | I |
| 0x7000844d28 | looks up entry, calls f_7000869c74 and f_700087542c | I |
| 0x7000844db0 | looks up entry, calls f_7000869c78 and f_7000875430 | I |
| 0x7000844e3c | resolves handle into stack buffer, calls f_70008a1590 | I |
| 0x70008451d4 | returns 0; single-operation stub | I |
| 0x70008451dc | compares packed 16-bit halves and calls f_70011b1024 | I |
| 0x7000845438 | copies flag word to +0x26 of x21, calls f_700086ab80 | I |
| 0x7000845560 | forwards to f_7000818940 and f_70007e8310 | I |
| 0x7000845678 | forwards to f_7000818a60 and f_700086af24 | I |
| 0x70008457c4 | returns boolean from f_7000818b90 after lookup f_70007d8870 | I |
| 0x7000845834 | formats a float via the %.1f callee f_7000845884 | C |
| 0x7000845860 | forwards to the %.1f formatter f_7000845884 | C |
| 0x70008459dc | tests bit4 of +0x72 then calls f_70008a1740, f_70008746a0 | I |
| 0x7000845a80 | reads texture entry via f_70008a2370 gated on +0x49 flags | C |
| 0x7000845bc8 | tests bit8 of +0x49 then calls f_70007d8940, f_700087542c | I |
| 0x7000845c64 | tests bit8 of +0x49 then calls f_7000875430 | I |
| 0x7000845d10 | masks +0x49 with 0x160 then calls f_70008755c0 | I |
| 0x7000845db4 | resolves handle then calls f_70008936a0 | I |
| 0x7000845e70 | large update pass reaching f_700183b3c0 and f_700176def4 | I |
| 0x7000846944 | sets bit19 of +0x26 and writes +0x2a | I |
| 0x70008469c4 | returns 0; single-operation stub | I |
| 0x70008469cc | clears flag bits at +0x49 with mask 0xeeff, zeroes result | I |
| 0x7000846a40 | reads texture entry via f_70008a2370 gated on +0x10 flags | C |
| 0x7000846b88 | tests bit9 of +0x10 then calls f_70007d8a90, f_700087542c | I |
| 0x7000846c24 | tests bit9 of +0x10 then calls f_7000875430 | I |
| 0x7000846cd0 | forwards to f_7000846a40 and f_70007d8b9c | I |
| 0x7000846d90 | forwards to f_7000846b88 and f_70007d8b9c | I |
| 0x7000846e30 | calls f_7000846c24 when f_70007d8b9c returns true | I |
| 0x7000846ed0 | calls f_70008755c0 after f_70007d8b9c succeeds | I |
| 0x7000846fac | stores owner at +0x4218, then calls f_7000874608 | I |
| 0x7000847094 | large update pass calling f_70007d8b58 and f_70008a23dc | I |
| 0x7000847940 | compares bit19 of +0x26, calls f_70008a1820, f_70008a1590 | I |
| 0x7000847a48 | returns 0; single-operation stub | I |
| 0x7000847a50 | subtracts row step byte times direction, tails f_7000847a90 | I |
| 0x7000847a90 | applies signed row step from +0x4b/+0x4d then refreshes list | I |
| 0x7000847bc0 | forwards to f_70007d86b8 then f_7000817f38 | I |
| 0x7000847c28 | calls f_70007d86b8 and returns element when true | I |
| 0x7000847c7c | calls f_70007d86b8 and returns value when true | I |
| 0x7000847ccc | calls f_70007d86b8 then f_70008180e8 with stack slot | I |
| 0x7000847d08 | resolves handle then calls f_70007d86b8, f_700081810c | I |
| 0x7000847de4 | resolves handle then calls f_7000818264, f_70007e9404 | I |
| 0x7000847eb0 | compares bit19 of +0x26 then calls f_70007d86b8, f_70008187f0 | I |
| 0x7000847f94 | calls f_70007d86b8 per entry then f_70007e8310 | I |
| 0x70008481c0 | calls f_70007d86b8 per entry then f_70007e7aa0 | I |
| 0x700084842c | returns boolean from f_7000818b90 over f_70007d86b8 entries | I |
| 0x70008484bc | scales 16-bit field +0x58 against 16.0f, calls f_70007d66bc | I |
| 0x7000848518 | forwards float at +0x14 to f_70007d66bc | I |
| 0x7000848528 | builds values with f_700089a760, calls f_70008aa370 | I |
| 0x70008487c4 | updates text lighting params via f_70008aabe0 | C |
| 0x7000848964 | reads object at +0x38 and calls f_70008acbd0 with 1 | I |
| 0x7000848a58 | attaches object: calls f_700084b1e4 and f_700082a8dc | I |
| 0x7000848c48 | detaches or refreshes: calls f_70008487c4 and f_70008acbd0 | I |
| 0x7000848d30 | sets bit19 of +0x26 and steps offset +0x10 | I |
| 0x7000848e80 | reads 16-bit at +0x60 and calls f_70007d66bc | I |
| 0x7000849010 | computes value from f_70007e62d4 and calls f_70007d66bc | I |
| 0x70008491e0 | returns 0; single-operation stub | I |
| 0x70008491e8 | compares +0x30 pointer with x1, calls f_70008aa370 | I |
| 0x7000849440 | compares key at x1 with +0x4c, calls f_70008a1590 | I |
| 0x70008496ec | returns 16.0f-scaled +0x58 value unless bit24 of +0x6d | I |
| 0x70008497d8 | extracts 6-bit field at +0x6d, builds string via f_7000df0950 | I |
| 0x7000849920 | stores +0x30-derived value at +0x40, refreshes f_70007d8d28 | I |
| 0x7000849aa0 | stores +0x30-derived value at +0x40, calls f_7000818010 | I |
| 0x7000849c00 | advances pointer by x19 and stores at +0x40 | I |
| 0x7000849d48 | attaches object and calls f_7000874608 | I |
| 0x7000849f8c | adds 1 to index, reads count at +0x2a, calls f_700086b1d0 | I |
| 0x700084a1f8 | resolves handle and calls f_70011b1024, f_7000818264 | I |
| 0x700084a3f0 | reads +0x26 flags, calls f_7000849f8c and f_70008a1590 | I |
| 0x700084a5c0 | forwards to f_70007e8638 with 219 intermediate ops | I |
| 0x700084a980 | computes value with f_70007e62d4 and f_70007e6268, calls f_7000818a60 | I |
| 0x700084ad70 | compares pointer at +0x48 with x21, calls f_7000818b90 | I |
| 0x700084ae7c | adjusts tab index by byte step at +0x71, tails f_7000849f8c | I |
| 0x700084aebc | looks up index with f_700088e520 then calls f_7000849f8c | I |
| 0x700084af04 | calls f_70007d8ca0 then f_7000871afc with the result | I |
| 0x700084af38 | spills argument to stack and calls f_700084af88 | I |
| 0x700084af64 | forwards stack argument pointer to f_700084af88 | I |
| 0x700084af88 | builds compound value: zeroes args, calls f_700088e520, f_70007d8d4c | I |
| 0x700084b164 | zeros a 0x1800-byte buffer at +0xc00 with memset | C |
| 0x700084b4a8 | tests bit33 of +0x1d8, calls f_70007d9100, f_70007d94c0 | I |
| 0x700084b57c | returns 0 unless bit33 of +0x1d8, then f_70007d94c0 | I |
| 0x700084b600 | large rebuild: calls f_700084b6d0, f_70008b8530, tails f_700084c2d4 | I |
| 0x700084c2d4 | computes clamped scroll via f_700084c658 and f_700084c76c | I |
| 0x700084c658 | multiplies count +0x1a2 by byte +0x1d1 and adds | I |
| 0x700084c76c | sums bytes +0x1cd and +0x1d2, truncates to int | I |
| 0x700084c914 | reads byte +0x1cf, converts via f_70007da148, scales result | I |
| 0x700084c9a0 | compares f_70007da238 result with 4 and byte +0x1cc | I |
| 0x700084ca74 | walks rows via f_70007da2ec/310/334, zeroing through x3 | I |
| 0x700084cbe0 | compares pointers at +0x8 then tails f_70008b8530 | I |
| 0x700084ccd0 | compares pointers at +0x8 and tail-calls f_700084cdb8 | I |
| 0x700084cdb8 | tests bytes +0x1d2/+0x1cc/+0x1ce and returns 0 or 1 | I |
| 0x700084ce0c | walks a table writing through x3, calls f_70007da358/37c | I |
| 0x700084cf9c | tests +0x1d2 against +0x1cc and +0x1cf, returns bool | I |
| 0x700084cffc | fills a record at +0x300/+0x310 and tails f_7000df0950 | I |
| 0x700084d470 | iterates table cells via f_70007da3a0/3c4/3e8, calls f_70007f26f0 | I |
| 0x700084d960 | reads pointer at +0x0 and calls f_7000817f38 | I |
| 0x700084da2c | table layout pass calling f_70007f27e8 and cell iterators | I |
| 0x700084de9c | table layout pass calling f_70007f2870 and f_7000818080 | I |
| 0x700084e370 | exchanges table rows via f_70007da4f4/4c0/518 and f_700084e85c | I |
| 0x700084e85c | walks row cells via f_70007da3a0/3c4/3e8, f_70008180e8 | I |
| 0x700084ebb0 | UI message handler: f_7000889f4c and f_70007e7448 for table events | I |
| 0x7000850e80 | attaches child widget via f_70008a1590 and f_7000856760 | I |
| 0x7000851530 | lays out cells, computing float offsets via f_70007d58f8 | I |
| 0x7000851ef0 | table update loop: f_70007f46c0, f_7000853b50, f_7000853fa0 | I |
| 0x700085376c | converts byte +0x1cf to float via f_70007da148, else 0 | I |
| 0x70008537cc | tests +0x1d8 bits 21 and 29, calls f_7000886ee4 | I |
| 0x70008538f8 | tests +0x1d8 bits 21 and 28, calls f_7000886ee4 | I |
| 0x70008539b0 | sets a bool flag via f_70007d57a0, reads f_70007da124 | I |
| 0x7000853a70 | walks a list through +0x8, calls f_70008b84b0, f_7000011b50 | I |
| 0x7000853b50 | compares +0x1cc/+0x1d2, iterates cells via f_70007da2ec/358 | I |
| 0x7000853fa0 | row and cell pass calling f_70007da2ec and f_700089a370 | I |
| 0x70008549fc | returns +0x1bc minus +0x1ba, else 0xffff | I |
| 0x7000854a20 | builds table rows via f_700089e010 and f_70007da2ec | I |
| 0x7000854fb0 | calls f_7000886ee4 with 3 then fills cells | I |
| 0x7000855470 | lays out and draws datatable cells using f_70007d58f8 | I |
| 0x7000855e40 | dispatches UI messages to child widgets via f_70007e7514 | I |
| 0x7000856760 | updates table widget, calling f_700085e910 and f_700085fc50 | I |
| 0x7000856a80 | updates table state, calls f_700085e910 and f_7000860950 | I |
| 0x7000856e20 | compares +0x1a2 with byte +0x1d1, calls f_70007f2904 | I |
| 0x7000856e90 | memsets a buffer, lays out table, sets +0x5ec to 1 | I |
| 0x7000857668 | cell update loop; clears bit 24 of +0x1d8 | I |
| 0x70008595d0 | rebuilds rows via f_70007da4f4/518 when +0x1da set | I |
| 0x7000859af0 | updates table cells via f_70007da2ec and f_700085c4a4 | I |
| 0x7000859d90 | calls f_700085c010 then f_70007d4c20/f_7000818264 on row | I |
| 0x7000859eac | clears row via f_70007da4c0, sets width 0xffff | I |
| 0x700085a070 | rebuilds whole table, calling f_700085c010 per cell | I |
| 0x700085bab8 | zeros table entry at index x8, calls f_70005748ac | I |
| 0x700085bd30 | calls f_700085c010 then f_70007d4c20/f_7000818264 for row | I |
| 0x700085be4c | clears row via f_70007da430/4c0, sets 0xffff length | I |
| 0x700085c010 | draws widget: f_70007e9194 and f_70011b1024 passes | I |
| 0x700085c330 | tests +0x35 bit 10 and +0x1a2 vs +0x1d1 | I |
| 0x700085c374 | returns bool from +0x35 bit 10 and +0x1a2/+0x1d1 | I |
| 0x700085c3bc | tests +0x35 bit 10 and +0x1cd vs +0x1d2 | I |
| 0x700085c404 | tests +0x35 bit 10, compares +0x1cd with +0x1d2 | I |
| 0x700085c454 | clamps byte +0x1d0 by item type at +0x35 | I |
| 0x700085c4a4 | calls f_70007da478 then f_700085c010 with extra args | I |
| 0x700085c5f0 | calls f_70007d58f8 then selects one of two values | I |
| 0x700085c71c | row update: f_700085c010 then f_70007d4c20/f_7000818264 | I |
| 0x700085c838 | computes a cell value via f_7000868d60 and f_70007d58f8 | I |
| 0x700085c9c4 | row update: f_700085c010 then f_7000818264 | I |
| 0x700085cae0 | table widget update: reads flags +0x26/+0x2a, calls f_700085cb60 | I |
| 0x700085d500 | routes change when x2 is 3, tails f_7000851530 | I |
| 0x700085d6c0 | dispatches by item type (+0x35 and 0xf) to f_700085e910 | I |
| 0x700085d7c0 | resets +0x178 to -1.0f, +0x198 to 0, tails f_70007f2904 | I |
| 0x700085d850 | lays out a row, computing float offsets via f_70007d58f8 | I |
| 0x700085e2a0 | tails f_700085fc50 after selecting row arguments | I |
| 0x700085e910 | updates widget: calls f_700085d850 and f_7000856760 | I |
| 0x700085ee9c | update pass calling f_700085e910 and f_700085e2a0 | I |
| 0x700085f4c0 | calls f_70007f2628 then updates table via f_7000856a80 | I |
| 0x700085fc50 | table update pass via f_70007f46c0 and f_7000853b50 | I |
| 0x700086041c | computes float from byte +0x1d1 times 0.5 plus +0x1a6 | I |
| 0x7000860498 | writes word +0x1bc and notifies via f_700089a370/f_70007d4d00 | I |
| 0x7000860574 | converts byte +0x1d2 via f_70007da148 to float, else 0 | I |
| 0x70008606a8 | combines f_7000860574 with f_7000856a80 state into floats | I |
| 0x70008608fc | returns +0x1d0 minus +0x1cf adjusted for type 3 | I |
| 0x7000860950 | stores byte +0x1d0 and notifies via f_700089a370/f_70007d4d00 | I |
| 0x7000860a30 | reads byte +0x1cf into an int via f_70007da148 | I |
| 0x7000860aa0 | rebuilds and draws table: f_7000861ca0 then f_7000855470 | I |
| 0x7000861ca0 | checks dirty flag +0x1da, rebuilds header via f_70008a0970 | I |
| 0x7000861e30 | allocates and zeroes a row, then calls f_7000851530 | I |
| 0x7000861f80 | walks cells via f_70007da2ec and calls f_70008187f0 | I |
| 0x70008622a8 | computes float from +0x62 using 0.5 and 16.0, sets 0x40000 | I |
| 0x70008622e8 | computes row geometry via f_700089e010 using f_700084cf9c | I |
| 0x7000862780 | lays out cells with float math, calls f_700084cffc | I |
| 0x7000862ed0 | updates row: f_70008539b0 then layout via f_70007d58f8 | I |
| 0x7000863380 | draws cells via f_70007da3a0 and f_70007e7708 | I |
| 0x70008639d0 | full table draw: f_70007f36e8 then per-cell f_70007da3a0 | I |
| 0x7000865674 | forwards its arguments to f_70007e8638 with saved frame | I |
| 0x7000865840 | full table draw using f_70007f3c68 and f_70007da3a0 | I |
| 0x70008679a4 | calls f_70007e6268 and f_7000818a60 with saved vectors | I |
| 0x7000867c70 | table reflow: f_70007f4088 and f_700086821c | I |
| 0x700086821c | reads child pointer +0x8 and calls f_7000818b90 | I |
| 0x700086834c | computes geometry from +0x1a6/+0x1a0, calls f_7000856760 | I |
| 0x70008684d4 | copies +0x184 geometry, tails f_70007f2904 after f_700086834c | I |
| 0x7000868578 | re-lays out with geometry +0x18c, tails f_70007f2904 | I |
| 0x7000868620 | selects column 0xffff via f_70007da4e0, calls f_700088e520 | I |
| 0x7000868750 | clears a selection mask via f_70007da518 and f_700088e520 | I |
| 0x70008688a4 | wraps f_70008688f4 with a stack-held object pointer | I |
| 0x70008688d0 | small wrapper calling f_70008688f4 with x0 | I |
| 0x70008688f4 | handles widget command: x2 is 1 check, calls f_7000868620 | I |
| 0x7000868c04 | predicate: +0x35 bit 10, +0x1a2 vs +0x1d1 | I |
| 0x7000868c6c | predicate: +0x35 bit 10, +0x1cd vs +0x1d2 | I |
| 0x7000868ce4 | returns bool for +0x35 bit 10 and +0x1a2/+0x1d1 | I |
| 0x7000868d60 | initialises a cell: clears argument, calls f_70007d57a0/f_70007d5a50 | I |
| 0x7000868efc | fills a 0x18-byte descriptor, tails f_7000df0950 | I |
| 0x70008690d0 | queries f_70007da550 and dispatches to f_7000875370 | I |
| 0x70008691e0 | tests f_70007da550 result then calls f_700087542c | I |
| 0x7000869290 | clears +0x38 and calls f_7000875430 | I |
| 0x7000869330 | parses equipment attribute text, calls f_7000874130 | C |
| 0x700086948c | UI message handler: f_700088a8c4, f_70007e7448, f_70008a024c | I |
| 0x700086962c | reads +0x38 and calls f_70007d52bc/f_70007e7708 | I |
| 0x70008696f4 | message handler calling f_700088a8c4 and f_70007e7514 | I |
| 0x7000869830 | sets up child widget, stores x22 at +0x410 | I |
| 0x7000869af4 | reads +0x38 and returns bool from f_7000818b90 | I |
| 0x7000869b8c | selects child index x2-2 and calls f_70007eb350 | I |
| 0x7000869c3c | clears +0x38 and scales +0x58 by 16.0 when x3 set | I |
| 0x7000869c84 | builds widget tree via f_700086a150 and f_700086b90c | I |
| 0x700086a150 | recursive build and update calling f_700086b970 | I |
| 0x700086a644 | handles NEW_UILightingPararms callback via f_70008b22d0 | C |
| 0x700086a8ac | message handler dispatching via f_7000889f4c and f_700088a194 | I |
| 0x700086aa9c | handler calling f_700086a644 after f_70007e7514 | I |
| 0x700086ab80 | adds child item via f_70008b4ad0 and f_70008a1590 | I |
| 0x700086acd0 | computes geometry from +0x68..+0x74, sets flag 0x40000 | I |
| 0x700086af24 | xor-compares flag word +0x26, calls f_70007e62d4 | I |
| 0x700086b1c8 | returns 0 | I |
| 0x700086b1d0 | inserts an item at index +0x4c via f_70008a1590 | I |
| 0x700086b62c | returns 0 when +0x70 bit 27 set, else metric | I |
| 0x700086b7b4 | sets bit 27 of +0x70 and returns 1 | I |
| 0x700086b90c | recursively frees children at +0x0/+0x8 via f_70008b8530 | I |
| 0x700086b970 | copies a 0xf0-byte item record, tails f_7000df0950 | I |
| 0x700086bb48 | allocates 0x18 bytes from the pool at +0x6d0 | I |
| 0x700086bb90 | scales +0xde by input float, tails f_700086bc30 | I |
| 0x700086bc30 | recomputes widget layout when +0xf2 set, f_700086f488 | I |
| 0x700086bef4 | finds text node at +0x78 and calls f_700086bf90 | I |
| 0x700086bf90 | sets text metrics from +0xfb via f_70008a1e40 | I |
| 0x700086c150 | computes from +0xd8 with 0.5/16.0, calls f_700086f274 | I |
| 0x700086c280 | compares +0xf9 low 6 bits with x1, f_700086f274 | I |
| 0x700086c3b0 | copies +0xc0 into +0x9a, sets dirty bit 0x1000000 | I |
| 0x700086c460 | clears +0xaa when +0xd0 nonzero, sets dirty bit | I |
| 0x700086c500 | clears +0xae when +0xd4 nonzero, sets dirty bit | I |
| 0x700086c5a0 | copies bit 14 of +0xf9 into +0xd3, sets dirty bit | I |
| 0x700086c670 | compares float +0xe8 with x8, sets dirty bit | I |
| 0x700086c760 | compares float +0xea with x8, sets dirty bit | I |
| 0x700086c850 | copies +0xc4 into +0x9e, sets dirty bit 0x1000000 | I |
| 0x700086c900 | divides +0xf5 as float, sets dirty bit 0x40000 | I |
| 0x700086ca10 | divides +0xf6 as float, sets dirty bit 0x40000 | I |
| 0x700086cb20 | copies +0xc8 into +0xa2, sets dirty bit 0x40000 | I |
| 0x700086cbd0 | divides +0xf7 as float, sets dirty bit 0x40000 | I |
| 0x700086cca0 | divides +0xf8 as float, sets dirty bit 0x40000 | I |
| 0x700086cd70 | copies +0xcc into +0xa6, sets dirty bit 0x40000 | I |
| 0x700086ce20 | message handler sets flag 0x2000000, calls f_7000873058 | I |
| 0x700086d5f0 | copies an item descriptor and calls f_7000011b50 | I |
| 0x700086d6c4 | text box draw: f_70007e9194 and f_70011b1024 passes | I |
| 0x700086d8e0 | forwards to f_7000848c48 after inline setup ops | I |
| 0x700086da68 | tests +0x26 bit 19 then calls f_7000873058 | I |
| 0x700086dadc | clears +0xec, updates text offset via f_700086e2a0 | I |
| 0x700086dbe0 | text layout: f_700086df50 and f_700086e608 | I |
| 0x700086df50 | text layout pass: calls f_700086dbe0 and f_700086e608 | I |
| 0x700086e2a0 | updates text range then tails f_7000872e8c | I |
| 0x700086e450 | tests +0x26 bit 19, updates range, tails f_7000872e8c | I |
| 0x700086e608 | clamps text start/end (+0xe4/+0xe2), sets dirty 0x40000 | I |
| 0x700086e940 | checks +0xf2 and +0x80, sets dirty flag 0x40000 | I |
| 0x700086eacc | allocates a 0x78-byte text object via f_70008b84b0 | I |
| 0x700086ef70 | creates and attaches a text object via f_700086eacc | I |
| 0x700086f160 | frees the object at +0x70 via f_7000848d30 | I |
| 0x700086f274 | sets text content via f_70008491e8 and updates layout | I |
| 0x700086f488 | touches +0x80 and +0x70, sets dirty 0x40000 | I |
| 0x700086f510 | maps enum x1 (2,4,5,6) to a float scale | I |
| 0x700086f780 | computes float from text bounds +0xe2/+0xf2 | I |
| 0x700086fd0c | sets text (+0xe6=0xffff) and calls f_70008a1f40/f_700086ef70 | I |
| 0x700086fe8c | predicate on +0x26 bit 19, calls f_7000873058 | I |
| 0x700086ff20 | text box draw: f_700087361c then per-glyph f_700086c150 | I |
| 0x7000870310 | text box draw: f_7000873948 then f_70007e62d4 | I |
| 0x70008706d0 | returns 0 | I |
| 0x70008706d8 | calls f_700088e520 then f_700086fd0c to set text | I |
| 0x700087071c | picks a text line from table and tails f_700086f274 | I |
| 0x700087075c | scales +0xd8 then tails f_7000872fac | I |
| 0x70008707a4 | clears text state (+0xa8/+0xe6), tails f_7000848514 | I |
| 0x7000870800 | clears the object at +0x30 via f_7000848518 | I |
| 0x7000870854 | allocates and zeroes object; compares +0x26 bit 19 with x1 | I |
| 0x7000870a90 | measures a string with strlen, returns 0x18-byte record | I |
| 0x7000870cd4 | dispatches on x2 (<=5) after strlen, calls f_7000899ae4 | I |
| 0x7000870f10 | measures a string and reads +0x80/+0x8e text metrics | I |
| 0x700087102c | message handler that tails f_7000848c48 | I |
| 0x700087121c | copies a text string with strncpy into +0x8c buffer | C |
| 0x700087129c | clears +0x38 and scales +0x68 when x3 set | I |
| 0x70008712e4 | builds and updates text widget via f_7000871760, f_700086b90c | I |
| 0x7000871760 | copies item records via f_700086b970 | I |
| 0x7000871afc | sets flags 0x1800000 and clears the field at -0x36 | I |
| 0x7000871b20 | draws a text box via f_70007e9194 and f_70011b1024 | I |
| 0x7000871ed4 | message handler calling f_7000889f4c and f_700088a194 | I |
| 0x7000872068 | handler calling f_7000871b20 after f_70007e7514 | I |
| 0x7000872150 | adds child item via f_70008b4ad0, tests +0x26 bit 19 | I |
| 0x70008722a0 | recomputes text rect from +0x68..+0x76, sets dirty | I |
| 0x7000872424 | xor-compares flag words +0x26, calls f_70007e62d4 | I |
| 0x70008725f0 | returns 0 | I |
| 0x70008725f8 | returns visibility from +0x7e bit 23 and float test | I |
| 0x7000872640 | inserts a text item via f_70008a1590 and f_70008a1740 | I |
| 0x7000872900 | returns 0 when +0x7e bit 27 set; else metric | I |
| 0x7000872a88 | sets bit 27 of +0x7e and returns 1 | I |
| 0x7000872be0 | rebuilds list: f_700083dff8, clears +0x40 | I |
| 0x7000872e1c | forwards to f_70007d4a30 and f_7000873948 | I |
| 0x7000872e8c | calls f_70007d4a30 then f_700083f0f8 | I |
| 0x7000872efc | tests +0x35 bit 9, reflows via f_700083d904 | I |
| 0x7000872fac | tests +0x35 bit 9 and calls f_700083da14 | I |
| 0x7000872ff8 | clears +0x40 then tails f_700083f0f8 | I |
| 0x7000873058 | list lookup via f_70007d4a30, forwards to f_700086f780 | I |
| 0x70008731d4 | reads list via f_70007d4a30 then f_700083f21c | I |
| 0x70008732d8 | list lookup f_70007d4a30 then tail f_700083dde4 | I |
| 0x70008733d8 | zeroes four out dwords then fills them from a lookup | I |
| 0x700087361c | walks table cells calling f_70008733d8 and f_70007e6268 | I |
| 0x7000873948 | row iteration; compares a float then calls f_7000873058 | I |
| 0x7000873bd4 | tests the +0x38 object at LD16[x0+0x35] bit 9 | I |
| 0x7000873c94 | dispatches on (field&0x3f)==0x24 to f_7000834c90 or f_700086da68 | I |
| 0x7000873cbc | builds a text-box message from the +0x35 flags | I |
| 0x7000873f9c | list lookup writing an out-param at sp+0x18 | I |
| 0x7000873ffc | returns 3 after a guarded list lookup | I |
| 0x7000874048 | tests whether a UI element data mask is set | I |
| 0x7000874090 | queries f_70007d4a30 into a stack temp and returns it | I |
| 0x70008740e0 | queries f_70007d4a30 into a stack temp and returns it | I |
| 0x7000874130 | formats equipment attribute text from the +0x208 table | I |
| 0x70008743e8 | checks slot at +0x210 is 1..12 and formats a value | I |
| 0x7000874608 | reads attribute slot 1..9 from +0x210 into an int out | I |
| 0x70008746a0 | reads attribute slot 1..9 at +0x210 into a float out | I |
| 0x7000874784 | shifts 1 by the +0x210 slot and calls f_7001c1fb20 | I |
| 0x7000874930 | loads a localised name into a string via f_70007da574 | I |
| 0x7000874a08 | frees the buffer at +0x0 and nulls the pointer | C |
| 0x7000874a40 | loads a string then resolves it into a node | I |
| 0x7000874cc0 | advances a cursor then notifies f_7000875370 | I |
| 0x7000874d28 | advances a cursor then notifies f_7000875430 | I |
| 0x7000874d80 | adds x1 to the cursor at +0x8 | I |
| 0x7000874d98 | adds x1 to the cursor at +0x8 | I |
| 0x7000874db0 | normalises a name in place with toupper, strlen and memmove | C |
| 0x700087533c | releases the string at +0x0 via f_70008b8530 and nulls it | I |
| 0x7000875370 | tests the +0xb bit 0 flag then calls f_70007da5e0 | I |
| 0x7000875430 | tests the +0xb bit 1 flag then calls f_70007da5e0 | I |
| 0x70008754a0 | resolves the entry at +0xc9 and tails f_70018a38a0 | I |
| 0x7000875588 | allocates a 1000-entry 0x3e80-byte array and zeroes the count | C |
| 0x70008755c0 | virtual call through vtable+0x10, returns result != 0 | I |
| 0x7000875650 | walks the list at +0x8 and returns a hit through x2 | I |
| 0x70008756a0 | tests flag +0x10 then builds a color via f_700176e060 | I |
| 0x7000875790 | initialises a tree root: links +0x40, zeroes +0x80 and +0x90 | I |
| 0x70008757e0 | inserts four tree roots (+0x48 to +0x88) from one source | I |
| 0x7000875aa8 | frees the four trees rooted at +0x48, +0x58, +0x70, +0x88 | I |
| 0x7000875af0 | dispatches on the +0xaa dirty flag to seven update routines | I |
| 0x7000875f50 | clears flag +0xab then calls f_7000875f90 and f_700088478c | I |
| 0x7000876030 | rebuilds the +0xaa list, freeing old nodes with f_70008b8530 | I |
| 0x70008766b8 | walks the +0xaa list matching a key via f_700087aed8 | I |
| 0x7000876790 | returns the pointer at +0x20 through x1 | I |
| 0x70008767b4 | returns the pointer at +0x28 through x1 | I |
| 0x70008767d8 | returns the pointer at +0x30 through x1 | I |
| 0x70008767fc | returns the pointer at +0x38 through x1 | I |
| 0x7000876820 | membership test of a key in the +0x48 tree | I |
| 0x70008768b0 | inserts into the +0x40 tree using the comparator at +0x4b0 | I |
| 0x7000876920 | destroys the tree at +0x40, freeing with f_70008b84b0 | I |
| 0x7000876c60 | finds key x1 in the +0x60 tree by node field +0x20 | I |
| 0x7000876ce4 | inserts into the +0x58 tree using the comparator at +0x4b0 | I |
| 0x7000876d50 | destroys the +0x58 tree, freeing nodes with f_70008b8530 | I |
| 0x7000877090 | registers an entry into four trees then updates f_70007da830 | I |
| 0x7000877210 | returns the 32-bit value at node+0x28 from the +0x78 tree | I |
| 0x70008772b0 | reads node+0x30 from the +0x90 tree into a two-word out | I |
| 0x7000877354 | recursively destroys tree nodes, calling f_70008773bc per node | I |
| 0x70008773bc | recursively frees node payloads with f_70008b8530 | I |
| 0x7000877418 | recursively destroys the second tree via f_70008773bc | I |
| 0x7000877480 | recursively destroys the +0x70 tree via f_70008774e8 | I |
| 0x70008774e8 | recursively frees node payloads with f_70008b8530 | I |
| 0x7000877544 | recursively destroys the +0x88 tree via f_70008775ac | I |
| 0x70008775ac | recursively frees node payloads with f_70008b8530 | I |
| 0x7000877610 | inserts a key with f_7000877760 then rebalances f_7000877928 | I |
| 0x7000877760 | tree search step comparing node keys at +0x20 | I |
| 0x7000877928 | allocates a node via f_7000877a00 and links it | I |
| 0x7000877a00 | tree search step comparing node keys at +0x20 | I |
| 0x7000877bd0 | inserts into the second tree and rebalances via f_7000877928 | I |
| 0x7000877d20 | tree search step comparing node keys at +0x20 | I |
| 0x7000877ef0 | inserts into the third tree and rebalances via f_7000878208 | I |
| 0x7000878040 | tree search step comparing node keys at +0x20 | I |
| 0x7000878208 | allocates a node and links it into the third tree | I |
| 0x70008782e0 | tree search step comparing node keys at +0x20 | I |
| 0x70008784b0 | inserts into the fourth tree and rebalances via f_70008787c8 | I |
| 0x7000878600 | tree search step comparing node keys at +0x20 | I |
| 0x70008787c8 | allocates a node and links it into the fourth tree | I |
| 0x70008788c0 | tree search step comparing node keys at +0x20 | I |
| 0x7000878a90 | clears the bucket chain at +0x10, freeing then reallocating nodes | I |
| 0x7000878d70 | allocates a 0x28-byte node and links it at +0x10 | I |
| 0x7000878e40 | allocates and links a new node in its bucket chain | I |
| 0x7000878f60 | allocates and links a new node in its bucket chain | I |
| 0x7000879080 | frees the chain at x1+0x8, calling f_70008773bc per node | I |
| 0x7000879130 | frees the chain at x1+0x8, calling f_70008773bc per node | I |
| 0x70008791e0 | allocates and links a new node in its bucket chain | I |
| 0x7000879300 | allocates and links a new node in its bucket chain | I |
| 0x7000879410 | allocates and links a new node in its bucket chain | I |
| 0x7000879530 | allocates and links a new node in its bucket chain | I |
| 0x7000879648 | looks up by the 32-bit key at +0x4 then tails f_7000879a50 | I |
| 0x70008796c0 | inserts a keyed entry into the +0x60 and +0x70 trees | I |
| 0x70008798e0 | insert wrapper: f_70007da640 plus f_7000879b7c | I |
| 0x70008799a0 | insert wrapper: f_70007da640 plus f_7000879be4 | I |
| 0x7000879a50 | insert wrapper: f_70007da640 plus f_7000879c4c | I |
| 0x7000879af4 | insert wrapper: f_70007da664 plus f_7000879cc0 | I |
| 0x7000879b7c | gets a node from f_70007da688 and inserts via f_70007da6ac | I |
| 0x7000879be4 | gets a node from f_70007da688 and inserts via f_70007da6ac | I |
| 0x7000879c4c | gets a node from f_70007da688 and inserts via f_70007da6ac | I |
| 0x7000879cc0 | allocates a new entry then fills it via f_7000879ef0 | I |
| 0x7000879ef0 | copies a payload into a node, freeing the old with f_70008773bc | I |
| 0x700087a170 | allocates a node via f_7000888a48 and links it | I |
| 0x700087a274 | adds x2 to the counter at +0x8 | I |
| 0x700087a28c | subtracts x1 from the counter at +0x8 | I |
| 0x700087a2a4 | adds x1 to the counter at +0x8 | I |
| 0x700087a2bc | passes bit 6 of +0x1 as a flag to f_700087a2c8 | I |
| 0x700087a2c8 | rebuilds child widgets by walking f_7000897080 and f_70008974fc | I |
| 0x700087a5d0 | resolves a child by key via f_700087aed8 and f_700089a370 | I |
| 0x700087a730 | iterates the chain at +0x0 inserting through f_700087b3d0 | I |
| 0x700087a800 | iterates the chain at +0x0 through f_700087b420 | I |
| 0x700087a8b0 | iterates the chain at +0x0 through f_700087b454 | I |
| 0x700087a960 | walks the widget list, reinserting each entry via f_7000877090 | I |
| 0x700087acd0 | re-inserts an entry into the tree with f_7000879af4 | I |
| 0x700087aed8 | looks up the value at +0x8 via f_70007da640 and f_70007d5180 | I |
| 0x700087af60 | updates child lists, dispatching on flag bit 1 of +0x1 | I |
| 0x700087b3d0 | forwards to f_700087b580 then tails f_70008798e0 | I |
| 0x700087b420 | forwards to f_700087b610 then inserts the +0x18 sub-object | I |
| 0x700087b454 | forwards to f_700087b6a0 then inserts the +0x18 sub-object | I |
| 0x700087b490 | moves a key from one tree to another via f_70008768b0 | I |
| 0x700087b580 | advances the cursor at +0x8 through f_700087ca44 | I |
| 0x700087b610 | subtracts from the cursor at +0x8 through f_700087ca6c | I |
| 0x700087b6a0 | adds x19 to the cursor at +0x8 through f_700087ca94 | I |
| 0x700087b720 | rebuilds the widget index lists and frees the old nodes | I |
| 0x700087c0d0 | computes a transform with powf, sinf, cosf, sqrtf, exp2f | C |
| 0x700087ca44 | clamps the cursor at +0x0 by x2 when +0xa is set | I |
| 0x700087ca6c | subtracts x1 from the cursor at +0x0 when +0xa is set | I |
| 0x700087ca94 | adds x1 to the cursor at +0x0 when +0xa is set | I |
| 0x700087cac0 | animation step: reads +0x78, evaluates f_700087c0d0 and f_700087cdf0 | I |
| 0x700087cdf0 | evaluates a keyframe from the +0x90 list via f_70008772b0 | I |
| 0x700087cf28 | per-frame widget update: walks children and applies animation | I |
| 0x700087e7d8 | scales the u16 at +0x18 by 16, sets flag 0x40000 | I |
| 0x700087e818 | scales the u16 at +0x1a by 16, sets flag 0x40000 | I |
| 0x700087e858 | scales the u16 at +0x1c by 16, sets flag 0x40000 | I |
| 0x700087e898 | scales the u16 at +0x38 by 16, sets flag 0x1000000 | I |
| 0x700087e8d8 | scales the u16 at +0x64 by 16, sets flag 0x1000000 | I |
| 0x700087e918 | scales the u16 at +0x64 by 16, sets flag 0x1000000 | I |
| 0x700087e958 | scales the u16 at +0x74 by 16, sets flag 0x1000000 | I |
| 0x700087e998 | scales the u16 at +0x66 by 16, sets flag 0x1000000 | I |
| 0x700087e9d8 | scales the u16 at +0x66 by 16, sets flag 0x1000000 | I |
| 0x700087ea18 | scales the u16 at +0x76 by 16, sets flag 0x1000000 | I |
| 0x700087ea58 | scales the u8 at +0x69 by 16, sets flag 0x1000000 | I |
| 0x700087ea9c | scales the u8 at +0x6c by 16, sets flag 0x1000000 | I |
| 0x700087eae0 | scales the u8 at +0x7a by 16, sets flag 0x1000000 | I |
| 0x700087eb24 | scales the u8 at +0x6a by 16, sets flag 0x1000000 | I |
| 0x700087eb68 | scales the u8 at +0x6d by 16, sets flag 0x1000000 | I |
| 0x700087ebac | scales the u8 at +0x7b by 16, sets flag 0x1000000 | I |
| 0x700087ebf0 | scales the u16 at +0x32 by 16, sets flag 0x40000 | I |
| 0x700087ec30 | scales the u16 at +0x38 by 16, sets flag 0x40000 | I |
| 0x700087ec70 | scales the u16 at +0x36 by 16, sets flag 0x40000 | I |
| 0x700087ecb0 | scales the u16 at +0x34 by 16, sets flag 0x40000 | I |
| 0x700087ecf0 | toggles bit 0x200 at +0x11d when bit 4 differs from x1 | I |
| 0x700087ed44 | toggles bit 0x200 at +0x11d when bit 4 differs from x1 | I |
| 0x700087ed98 | writes bit 23 of the qword at +0x1b2 from x1 | I |
| 0x700087ede0 | compares the two counts at +0xa and +0xb of a cursor | I |
| 0x700087ef04 | lays out text glyph runs, calling f_70007e6df0 and f_70007e72dc | I |
| 0x700087f6e8 | zeroes a 12-byte out struct after f_700087a5d0 | I |
| 0x700087f77c | re-inserts an entry then tails f_7000879a50 | I |
| 0x700087f8c0 | re-inserts an entry into the +0x58 tree, tails f_70008799a0 | I |
| 0x700087fa90 | destroys the sub-tree at +0x8 and clears +0x20 | I |
| 0x700087fac0 | rebuilds entry lists, freeing stale nodes with f_70008773bc | I |
| 0x700087fecc | forwards to f_700087fa6c then tails f_70008798e0 | I |
| 0x700087ff1c | forwards to f_700087fa80 then inserts the +0x30 sub-object | I |
| 0x700087ff50 | forwards to f_700087fa90 then inserts the +0x30 sub-object | I |
| 0x700087ff84 | inserts a node and stores it at +0x410, freeing the old | I |

</details>
<details>
<summary>0x7000880000 – 0x70008bffff · 779 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x70008800bc | adds x2 to the counter at +0x8 | I |
| 0x70008800d4 | subtracts x1 from the counter at +0x8 | I |
| 0x70008800ec | adds x1 to the counter at +0x8 | I |
| 0x7000880104 | copies a name with strncpy into a node and reinserts it | C |
| 0x70008801e0 | re-inserts an entry with a new key via f_7000879af4 | I |
| 0x7000880440 | re-inserts an entry with a new key via f_7000879af4 | I |
| 0x7000880650 | re-inserts an entry with a new key via f_7000879af4 | I |
| 0x700088089c | stores a 16-bit size and pointer into a small out struct | I |
| 0x7000880960 | forwards to f_700087542c then inserts via f_70008799a0 | I |
| 0x7000880a1c | forwards to f_7000875430 then inserts the +0x18 sub-object | I |
| 0x7000880ad0 | rebuilds the entry tables, re-inserting each node | I |
| 0x7000881114 | forwards to f_7000875370 then inserts via f_70008798e0 | I |
| 0x7000881198 | forwards to f_700087542c then inserts via f_70008799a0 | I |
| 0x7000881224 | forwards to f_7000875430 then inserts the +0x10 sub-object | I |
| 0x70008812a0 | re-inserts an entry, updating the +0x58 and +0x60 trees | I |
| 0x7000881580 | adds x2 to the counter at +0x8 | I |
| 0x7000881598 | subtracts x1 from the counter at +0x8 | I |
| 0x70008815b0 | adds x1 to the counter at +0x8 | I |
| 0x70008815c8 | forwards an entry to f_700087acd0 to reinsert it | I |
| 0x700088168c | tests the +0x8 cursor and calls f_700089ff88 on a hit | I |
| 0x7000881714 | dispatches a keyed lookup to f_700089cf04 and f_700089fb40 | I |
| 0x70008818b4 | tests the +0x1 flag then calls f_700089f7f0 | I |
| 0x7000881960 | inserts a keyed entry into the +0x58 and +0x60 tables | I |
| 0x7000881b40 | clamps the cursor at +0x8 by the 16-bit limit at +0x2 | I |
| 0x7000881b90 | subtracts x1 from the cursor at +0x8 when under the +0x2 limit | I |
| 0x7000881be0 | adds x1 to the cursor at +0x8 when under the +0x2 limit | I |
| 0x7000881c24 | forwards the 32-bit key at +0x4 to f_700089ba20 | I |
| 0x7000881c70 | stores the computed value at +0x10 then tails f_7000881f70 | I |
| 0x7000881cf0 | forwards to f_7000881ff0 when the 16-bit count at +0x2 is set | I |
| 0x7000881d80 | advances +0x10 by x2 then tails f_7000882070 | I |
| 0x7000881df0 | looks up the entry at +0x18 and re-registers it via f_700089b850 | I |
| 0x7000881f70 | wrapper: forwards two pointers to f_70008820e0 | I |
| 0x7000881ff0 | wrapper: forwards two pointers to f_70008824e0 | I |
| 0x7000882070 | wrapper: forwards two pointers to f_7000882770 | I |
| 0x70008820e0 | inserts an entry: allocates via f_70008829fc and links with f_70007da734 | I |
| 0x70008824e0 | removes an entry, shrinking the count with f_700087a28c | I |
| 0x7000882770 | grows an entry, adding to the count with f_700087a2a4 | I |
| 0x7000882a08 | reads the +0x28 pointer via f_70008767b4 into f_70008a2a00 | I |
| 0x7000882b00 | advances the cursor at +0x8 by x8 then tails f_7000882dc0 | I |
| 0x7000882b38 | relinks the +0x8 array via f_7000882e60 then subtracts x1 | I |
| 0x7000882b88 | adds x2 to the pointer at +0x8, tails f_7000882ee0 | I |
| 0x7000882bc0 | walks children via f_7000879af4 and relinks each with f_700088af90 | I |
| 0x7000882dc0 | walks the +0x10 vector elements through f_70008798e0 and f_70008820e0 | I |
| 0x7000882e60 | rebases x1 elements of stride 0x28 by subtracting x2 | I |
| 0x7000882ee0 | rebases x1 elements of stride 0x28 by adding x2 | I |
| 0x7000882f60 | adds x2 to arrays +0x8/+0x10 and fields +0x18/+0x20 | I |
| 0x7000883080 | subtracts x2 from arrays +0x8/+0x10 and fields +0x18/+0x20 | I |
| 0x7000883180 | subtracts x1 from arrays +0x8/+0x10 and fields +0x18/+0x20, tails f_7000883e1c | I |
| 0x7000883280 | relinks a whole screen graph, dispatching per node type to many fixups | I |
| 0x7000883cc8 | computes +0x30 by a virtual call on the object at +0x28 | I |
| 0x7000883e20 | adds x2 to the pointer at +0x8 when both are non-null | I |
| 0x7000883e38 | subtracts x1 from the pointer at +0x8 when non-null | I |
| 0x7000883e50 | adds x1 to the pointer at +0x8 when non-null | I |
| 0x7000883e68 | resolves the +0xc child via f_700088aea0, relinks with f_700088af90 | I |
| 0x7000883f80 | clears +0x4, looks up the entry via f_700088aef0, relinks children | I |
| 0x70008840e0 | relinks the +0x0/+0x8/+0x20 fields, resolving children via f_700088af40 | I |
| 0x70008842b0 | adds x2 to the +0x10 array, +0x18 and +0x20, tails f_7000875370 | I |
| 0x7000884370 | subtracts x1 from the +0x10 array, +0x18 and +0x20, tails f_700087542c | I |
| 0x7000884410 | adds x1 to the +0x10 array, +0x18 and +0x20, tails f_7000875430 | I |
| 0x700088478c | sets bit 0 of the byte at +0x1 | I |
| 0x70008847ac | probes x4 with f_70008bc930 then the 0x70013402e0 and 0x70013403f0 handlers | I |
| 0x7000884848 | tests byte +0x1 then dispatches x4 through f_70008bc930 | I |
| 0x70008848ec | initialises an option entry, calling f_700088fec0 and memset on its buffers | I |
| 0x7000884b50 | relinks a node list, calling f_7000804220 and f_7000834db4 per subtype | I |
| 0x7000884d84 | relinks the +0x8 vector through f_70008798e0 then f_7000879a50 | I |
| 0x7000884dc0 | relinks the +0x8/+0x10 list nodes, rebasing each +0x410 by the delta | I |
| 0x7000884f68 | relinks +0x8/+0x10 then tails f_7000875370 | I |
| 0x7000885004 | relinks the +0x18 vector through f_70008799a0 then f_700087542c | I |
| 0x7000885070 | relinks the +0x18 vector through f_7000879a50 then f_7000875430 | I |
| 0x70008850e0 | relinks a node, following the +0xdb0 sublist via f_70007f9450 | I |
| 0x70008852a0 | relinks the +0x8 pointer then tails f_70008798e0 | I |
| 0x7000885308 | relinks +0x8 and +0x10 via f_700087542c then f_70008799a0 | I |
| 0x700088535c | adds x19 to the pointer at +0x8, tails f_7000879a50 | I |
| 0x70008853b0 | relinks a node, reading the 16-bit field at +0xd2 | I |
| 0x7000885588 | tests the +0x1 flag then relinks via f_7000875370 | I |
| 0x7000885624 | relinks the +0x18 vector with f_70008799a0 and f_700087542c | I |
| 0x7000885690 | relinks the +0x18 vector with f_7000879a50 and f_7000875430 | I |
| 0x7000885700 | relinks a node, following the +0xdb0 sublist via f_7000800fc0 | I |
| 0x70008858c0 | relinks the +0x8 pointer then tails f_70008798e0 | I |
| 0x7000885928 | relinks +0x8 and +0x10 via f_700087542c then f_70008799a0 | I |
| 0x700088597c | adds x19 to the pointer at +0x8, tails f_7000879a50 | I |
| 0x70008859d0 | relinks a node, reading the 16-bit field at +0xec | I |
| 0x7000885ba8 | relinks the +0x8 child then tails f_7000875370 | I |
| 0x7000885c14 | relinks the +0x8 child, then f_700087542c on +0x20 | I |
| 0x7000885c64 | relinks the +0x8 child, then f_7000875430 on +0x20 | I |
| 0x7000885cb0 | relinks a node, calling f_70008447e0 on its +0x8 sublist | I |
| 0x7000885ea0 | relinks a node with a virtual dispatch and stores byte +0x82 | I |
| 0x7000886130 | relinks the +0x8/+0x10 list nodes, rebasing +0x410 and +0x38 | I |
| 0x70008862d8 | relinks the +0x28 child, then f_70008798e0 on +0x10 | I |
| 0x700088636c | relinks the +0x28 child, then f_70008799a0 on +0x10 | I |
| 0x70008863cc | relinks the +0x28 child, then f_7000879a50 on +0x10 | I |
| 0x7000886428 | empty body, returns immediately | H |
| 0x7000886430 | relinks the +0x28 child and reads the byte at +0x3c | I |
| 0x70008864c4 | relinks the +0x28 child via f_700087a28c and f_70008799a0 | I |
| 0x7000886524 | relinks the +0x28 child via f_700087a2a4 and f_7000879a50 | I |
| 0x7000886580 | relinks the +0xa8 child table, calling per-type fixups | I |
| 0x7000886b40 | relinks a node after comparing the +0x0 pointer with x20 | I |
| 0x7000886ca0 | creates the +0x7b0 object with operator new when absent | C |
| 0x7000886d10 | reads +0x7b0 into the out-pointer, returns 1 when non-zero | I |
| 0x7000886ee4 | returns a pointer into the table reached from +0x8b8 | I |
| 0x7000886f2c | packs entry x1 bytes into 32 bits, 0xffffffff when missing | I |
| 0x7000886fc4 | gathers the +0x698 stat fields into a value | I |
| 0x700088717c | packs entry x1 bytes, defaulting to index 1 | I |
| 0x7000887214 | validates entry x1 and forwards to f_7000887320 | I |
| 0x7000887320 | computes a scaled value from entry x1 using sqrt and powf | I |
| 0x70008875ec | returns the packed value for entry x1, else zero | I |
| 0x70008876d0 | returns the packed value for entry x1, one as default | I |
| 0x70008877b4 | packs entry x1 using the +0xa flag, zero default | I |
| 0x7000887898 | packs entry x1 using the +0xa flag, one default | I |
| 0x700088797c | packs the +0xb and +0xc flags of entry x1 | I |
| 0x7000887ac8 | converts two bytes to floats and calls f_7000887f68 | I |
| 0x7000887b78 | packs the +0xc flag of entry x1 with f_7000887f68 | I |
| 0x7000887cc4 | returns table[x1] from the global at +0xca0 or +0xca8, else -1 | I |
| 0x7000887d48 | stores one word in two table slots when the flag is clear | I |
| 0x7000887d88 | stores two different words into two table slots | I |
| 0x7000887dc8 | converts the bytes of x0 to floats and calls f_7000887f68 | I |
| 0x7000887e98 | converts the bytes of x0 to floats and calls f_7000887f68 | I |
| 0x7000887f68 | evaluates a power curve with powf and stores the float | C |
| 0x7000888714 | returns the object at +0x8b8 through x0, true when non-zero | I |
| 0x7000888744 | indexes the +0x8 array, falling back to the global at +0xcf0 | I |
| 0x7000888768 | returns the 32-bit field at +0x0 of 16-byte element x1 | I |
| 0x70008887a4 | returns the 32-bit field at +0x4 of 16-byte element x1 | I |
| 0x70008887e0 | tests whether field +0x9 of element x1 equals 1 | I |
| 0x700088880c | tests whether field +0xa of element x1 equals 1 | I |
| 0x7000888838 | tests whether field +0x9 of element x1 equals 2 | I |
| 0x7000888864 | tests whether field +0xa of element x1 equals 2 | I |
| 0x7000888890 | tests whether field +0x9 of element x1 equals 3 | I |
| 0x70008888bc | tests whether field +0xa of element x1 equals 3 | I |
| 0x70008888e8 | reads byte +0xb of element x1 and tests it against zero | I |
| 0x7000888934 | reads byte +0xc of element x1 then tails f_70005b19d0 | I |
| 0x7000888990 | empty body, returns immediately | H |
| 0x70008889a0 | empty body, returns immediately | H |
| 0x70008889b0 | returns 0 | I |
| 0x70008889c0 | calls f_70008b8580 and f_700055d2f4 with a 0x923 offset | I |
| 0x7000888a10 | calls f_70008b8570 then the f_700055cb10 handler | I |
| 0x7000888a30 | returns 0 | I |
| 0x7000888a40 | empty body, returns immediately | H |
| 0x7000888a60 | returns 0 | I |
| 0x7000888a70 | empty body, returns immediately | H |
| 0x7000888a80 | empty body, returns immediately | H |
| 0x7000888a90 | empty body, returns immediately | H |
| 0x7000888aa0 | empty body, returns immediately | H |
| 0x7000888ab0 | empty body, returns immediately | H |
| 0x7000888ac0 | returns the constant data pointer 0x7001c7c29 | I |
| 0x7000888ba0 | empty body, returns immediately | H |
| 0x7000888ed0 | formats a message with vsnprintf and clears byte +0x43 | C |
| 0x7000888f54 | constructs the 0x7f0-byte widget: sets +0x8 to one, clears +0x7e0 | I |
| 0x700088901c | resets the widget: clears +0x7e8 and releases the +0x18 entry | I |
| 0x70008890f4 | calls the virtual method at +0x20 then stores +0x1bc | I |
| 0x7000889164 | maps x1 in 0..4 into the table at 0x7001d8b924, tails f_70004ba07c | I |
| 0x7000889388 | zeroes the 0x790-byte region and clears +0x798 through +0x7a8 | C |
| 0x70008893e0 | copies a string into the +0x790 buffer and stores length +0x7b4 | C |
| 0x7000889620 | copies the string at +0x68 into the widget buffer, then f_70008893e0 | C |
| 0x7000889788 | zeroes 0x40 bytes then copies x1 into the buffer with strncpy | C |
| 0x70008897a8 | copies 0x40 bytes into the buffer and sets the +0x7b0 header | C |
| 0x7000889834 | reads +0x7e0 into the out-pointer and returns one when non-zero | I |
| 0x7000889868 | replaces the entry at +0xce8, allocating with operator new | C |
| 0x70008898c4 | reads the object at +0x9d8 into the out-pointer | I |
| 0x70008898e8 | releases the object at +0x9d8, decrementing its +0x8 count | C |
| 0x7000889944 | initialises a 0x7e84-byte object with memset | C |
| 0x7000889978 | clears the +0x7e90 ring entry when its byte +0x2 is set | I |
| 0x7000889a00 | advances the +0x7e90 ring index and zeroes 0x7d8 bytes | C |
| 0x7000889a60 | copies ring slots at +0x7e90 and keeps their count | C |
| 0x7000889b88 | tests the +0x7e91 key against x1 | I |
| 0x7000889bbc | clears the +0x7e91 key with memset | C |
| 0x7000889c18 | copies the +0x7e90 record and forwards to f_70018b7cf0 and f_70018b8590 | C |
| 0x7000889d00 | forwards to f_7000548d80 then f_70018b7c90 at +0x9e0 | I |
| 0x7000889d30 | builds the cache path with f_70018b82e0 and f_70018b805c | I |
| 0x7000889db0 | forwards the cache key to f_70018b8810 | I |
| 0x7000889e9c | zeroes the +0x4200 stat block and stores x1 at +0x4200 | C |
| 0x7000889f4c | copies the +0x4200 through +0x4298 stat fields from x1 | C |
| 0x700088a094 | returns the 64-bit field at +0x4208 through x1 | I |
| 0x700088a0a8 | returns the 64-bit field at +0x4210 through x1 | I |
| 0x700088a0bc | returns the 64-bit field at +0x4200 through x1 | I |
| 0x700088a0e0 | returns the 64-bit field at +0x4218 through x1 | I |
| 0x700088a0f4 | returns the 64-bit field at +0x4220 through x1 | I |
| 0x700088a108 | returns the 64-bit field at +0x4228 through x1 | I |
| 0x700088a11c | returns the 64-bit field at +0x4230 through x1 | I |
| 0x700088a130 | returns the 64-bit field at +0x4238 through x1 | I |
| 0x700088a144 | returns the 64-bit field at +0x4240 through x1 | I |
| 0x700088a158 | returns the 64-bit field at +0x4248 through x1 | I |
| 0x700088a16c | returns the 64-bit field at +0x4250 through x1 | I |
| 0x700088a180 | returns the 64-bit field at +0x4258 through x1 | I |
| 0x700088a194 | returns the 64-bit field at +0x4260 through x1 | I |
| 0x700088a1a8 | returns the 64-bit field at +0x4268 through x1 | I |
| 0x700088a1bc | returns the 64-bit field at +0x4270 through x1 | I |
| 0x700088a1d0 | returns the 64-bit field at +0x4278 through x1 | I |
| 0x700088a1e4 | clears the 0x4200-byte table and the count byte at +0x42a1 | C |
| 0x700088a1f8 | returns the 8-byte entry x1 and its +0x200 record, bounds from +0x42a1 | I |
| 0x700088a264 | appends x1 at index count and clears its +0x200 record | I |
| 0x700088a310 | copies the 0x100-byte record at +0x200 selected by x1 | C |
| 0x700088a3e8 | returns the 64-bit field at +0x4280 through x1 | I |
| 0x700088a3fc | stores x1 at +0x4288 and at +0x410 of the +0x4200 object | I |
| 0x700088a410 | links +0x3f0 and sets byte +0x42a2 from the +0x26 flags | I |
| 0x700088a4b0 | fills the +0x560 stat block from the +0x4200 through +0x4260 fields | I |
| 0x700088a828 | copies +0x4208 into +0x3f0 of the object at +0x4200 | I |
| 0x700088a83c | compares the +0x42a0 version byte and resets a global flag | I |
| 0x700088a8c4 | returns the 64-bit field at +0x4200 through x1 | I |
| 0x700088a8e0 | sets up the screen node fields +0x90 through +0xab, clearing vectors | I |
| 0x700088aa40 | resizes the 0xb0-byte element vector, moving survivors and freeing the old block | I |
| 0x700088abb0 | destroys every 0xb0-byte element and frees the +0x0 buffer | I |
| 0x700088ac34 | clamps the +0xa5 mode byte to 0..5, reads a +0x510 entry | I |
| 0x700088ad54 | copies the +0x28 record of the entry reached from +0x4b0 | I |
| 0x700088adc0 | copies the +0x28 record of the entry reached from +0x4b0 | I |
| 0x700088ae2c | copies the +0x28 record of the entry reached from +0x4b0 | I |
| 0x700088aea0 | finds the entry with matching +0x20 key in the +0x38 list | I |
| 0x700088aef0 | finds the entry with matching +0x20 key in the +0x38 list | I |
| 0x700088af40 | finds the entry with matching +0x20 key in the +0x38 list | I |
| 0x700088af90 | relinks a node: resolves the +0x20 and +0x18 children with f_700088af40 | I |
| 0x700088b0ac | forwards to f_700088b100 twice, the second on +0x18 | I |
| 0x700088b100 | inserts elements into the 0xb0-byte vector, reallocating when full | I |
| 0x700088b5b0 | grows the +0x8 vector, constructing 0xb0-byte elements in the new block | I |
| 0x700088b710 | forwards the +0x48 vector to f_70008a2910 when byte +0xab is set | I |
| 0x700088b7a0 | forwards the +0x48 vector to f_7000876030 when byte +0xab is set | I |
| 0x700088b830 | forwards the +0x10 field to f_70008766b8 when byte +0xab is set | I |
| 0x700088b8b0 | forwards the +0x10 field to f_7000876d50 when byte +0xab is set | I |
| 0x700088b950 | erases elements at x1 in the 0xb0-byte vector, shifting the rest down | I |
| 0x700088bd90 | copies elements, constructing four sub-objects per 0xb0-byte element | I |
| 0x700088bf30 | returns the 64-bit field at +0x48 through x1 | I |
| 0x700088bf54 | returns +0x58 through x1 when the +0xab flag is set | I |
| 0x700088bf80 | returns the 64-bit field at +0x68 through x1 | I |
| 0x700088bfa4 | returns the sum of +0x68 and +0x78 through x1 | I |
| 0x700088bfdc | returns the sum of +0x70 and +0x80 through x1 | I |
| 0x700088c008 | returns the 64-bit field at +0x60 through x1 | I |
| 0x700088c030 | destroys the nested 0xb0-byte vector then frees the child object | I |
| 0x700088c0c8 | recursively frees the binary tree at x1 | C |
| 0x700088c140 | grows the 0xb0-byte vector and destroys the old elements | I |
| 0x700088c300 | constructs the +0x40 sub-object of the element via f_700088c600 | I |
| 0x700088c600 | constructs a 0x30-byte sub-object and registers it with f_7000877928 | I |
| 0x700088c770 | constructs the +0x58 sub-object of the element via f_700088ca70 | I |
| 0x700088ca70 | constructs a 0x30-byte sub-object and registers it with f_7000877928 | I |
| 0x700088cbe0 | constructs the +0x70 sub-object of the element via f_700088cee0 | I |
| 0x700088cee0 | constructs the third slot sub-object via f_700088d1d0 | I |
| 0x700088d1d0 | allocates a 0x30-byte node and links it at +0x10 | I |
| 0x700088d2b0 | constructs a 0x30-byte sub-object and registers it with f_7000878208 | I |
| 0x700088d420 | constructs the +0x88 sub-object of the element via f_700088d720 | I |
| 0x700088d720 | constructs the fourth slot sub-object via f_700088da10 | I |
| 0x700088da10 | allocates a 0x38-byte node and links it at +0x10 | I |
| 0x700088db00 | constructs a 0x38-byte sub-object and registers it with f_70008787c8 | I |
| 0x700088dc70 | guarded lookup: skips when LD64[x22+0x8] null, reads LD64[x1] | I |
| 0x700088dd80 | iterates shared container calling f_700088e0d0 and f_700088c300, compares x4 with 1 | I |
| 0x700088e0d0 | reads pointer at +0x8 then dispatches to f_700088c770 and f_700088cbe0 | I |
| 0x700088e250 | looks up element from LD64[x1+0x8] and stores found pointer via x19 | I |
| 0x700088e360 | builds 64-bit double from 0x8ba3 constant, calls f_7001c1fbf0 on this+0xb78 | I |
| 0x700088e6b0 | searches int array at +0x20 while LD16[x0+0x1e] is nonzero | I |
| 0x700088e6e8 | returns object at global+0xd10 through x0 and reports non-null | I |
| 0x700088e710 | returns early when LD64[x0+0x38] is null, else runs 58 ops | I |
| 0x700088e824 | zeroes 0x80 bytes of object fields +0x0 through +0x70 | I |
| 0x700088e848 | allocates an object with operator new and initialises it via f_700088e824 | I |
| 0x700088f220 | computes element count from byte fields +0x31, +0x32 and word +0x18 | I |
| 0x700088f2a4 | computes a division ratio of table row counts, default 1.0 | I |
| 0x700088f348 | returns byte +0x5 of table row at stride x9*x10 | I |
| 0x700088f384 | returns word +0x16 of table row chosen by x1 low 16 bits | I |
| 0x700088f400 | returns byte +0x4 of table row chosen by x1 index | I |
| 0x700088f440 | returns byte +0x5 of table row chosen by x1 index | I |
| 0x700088f480 | returns float +0x10 of table row, 0.0 when index invalid | I |
| 0x700088f4b8 | returns float +0x14 of table row, 0.0 when index invalid | I |
| 0x700088f4f0 | returns float +0x18 of table row, 0.0 when index invalid | I |
| 0x700088f528 | returns float +0x1c of table row, 0.0 when index invalid | I |
| 0x700088f560 | returns byte +0x8 of table row chosen by x1 index | I |
| 0x700088f5a0 | returns byte +0x9 of table row chosen by x1 index | I |
| 0x700088f5e0 | compares a row float and returns 0 or 1 boolean | I |
| 0x700088f628 | resolves a table row and writes the resulting pointer to x2 | I |
| 0x700088f680 | computes 24-byte element count of vector at +0x20 | I |
| 0x700088f7b0 | walks 24-byte-element vector at +0x20 and returns LD32 of element | I |
| 0x700088f864 | clears three out floats then scales one by row stride | I |
| 0x700088f90c | returns a row field and writes a float through x2 | I |
| 0x700088f978 | recursively walks tree children +0x0 and +0x8, then frees node | I |
| 0x700088f9c0 | destroys vector at +0x0, calling f_700088fb50 per element | I |
| 0x700088fb50 | assigns range x1..x2 into the container at this+0x8 | I |
| 0x700088fc60 | erases one element at this+0x8 and frees its storage | I |
| 0x700088fe80 | constructor: stores global+0xd18 vtable in x0 and byte arg at +0xc | I |
| 0x700088fec0 | reads global pointer at +0xc00 into x0 and reports non-null | I |
| 0x700088fee4 | decrements LD32 at +0x8 of global+0xc00 object, then frees it | I |
| 0x700088ff40 | initialises large UI object: memcpy helpers then sets byte at +0x1052 | I |
| 0x70008902bc | constructs object: sets +0x8=1, clears +0x10, memset, calls f_7000890954 | I |
| 0x7000890364 | destructor: destroys member at +0x28 then tail calls f_70008a6f34 | I |
| 0x70008903b0 | copies a name string with strncpy/strlen and rebuilds the member | I |
| 0x7000890544 | virtual dispatch through pointer at +0x1040, vtable slot +0x10 | I |
| 0x7000890590 | sets +0x30=0x100, +0x1054=1 and forwards to f_7000896274 | I |
| 0x70008905c0 | copies a string into +0x102f+0x25 when flag +0x2a is set | I |
| 0x7000890638 | measures string at +0x30 with strlen and compares via f_7000559cc0 | I |
| 0x700089067c | virtual call slot +0x20 with null args, then clears fields at +0x38 | I |
| 0x7000890954 | constructor: vtable from global+0xd70, links new node at +0xd78 | I |
| 0x70008909ac | constructor sets vtable from global+0xd70 then clears a global pointer | I |
| 0x7000890a04 | 12-byte stub testing global flag at +0xda8 after f_70008b8a24 | I |
| 0x700089144c | global teardown at +0xcc8: frees, releases, tail-recurses into itself | I |
| 0x7000891904 | looks up a CUSTOMTD_%d_%d custom-team asset, then calls f_70008919b4 | C |
| 0x70008919b4 | builds object through f_70008dc780 and f_70008e0510 lookup chain | I |
| 0x7000891bd0 | alternate entry to the f_70008919b4 custom-team lookup, clears out pointer | I |
| 0x7000891c6c | indexes global table +0xc50 by x1 range 0..5, returns non-null | I |
| 0x7000891ca0 | indexes global table +0xcc0 by x1 range 0..6, returns non-null | I |
| 0x7000891cdc | guarded calls to f_700185c420 then f_70012e8170 and f_70012e8820 | I |
| 0x7000891d80 | formats the CUSTOMTD key and looks up custom-team data | C |
| 0x7000891edc | queries f_7001824b74 with 0x13; result 3 calls f_7000660de0 | I |
| 0x7000892208 | tail frees the tree rooted at this+0x8 | I |
| 0x7000892210 | returns constant 1 | I |
| 0x7000892220 | allocates a 0x18-byte object and registers it via f_700119c8e4 | I |
| 0x7000892350 | rebuilds list at +0xcd0: frees, allocates, calls f_70008927a0 | I |
| 0x7000892620 | wraps a f_70008927a0 lookup and reads element +0x0 | I |
| 0x7000892660 | allocates and stores a node in the list at global+0xce0 | I |
| 0x70008927a0 | finds list entry at +0xcd0 by index, checking LD32 count and +0x10 | I |
| 0x70008929e0 | looks up entry then calls f_700058a850 and three f_700119ca helpers | I |
| 0x7000892a50 | looks up entry, reads element +0x0, calls f_700119cb84 | I |
| 0x7000892a90 | looks up entry then calls f_700119cc1c on element +0x0 | I |
| 0x7000892e94 | replaces a byte buffer with free/operator new[]/memset and logs a time range | C |
| 0x7000893190 | appends a list node at +0xcd0 using operator new and f_700119cb24 | I |
| 0x70008933d0 | second list-manipulation path at +0xcd0, guarded by LD32 count | I |
| 0x7000893620 | looks up entry and calls f_700119cb4c on its +0x0 pointer | I |
| 0x7000893660 | looks up entry from stack slot -4 and calls f_700119cb6c | I |
| 0x70008936a0 | looks up entry and calls the f_700119cb34 predicate on element +0x0 | I |
| 0x70008936e0 | clears two out ints then queries an entry with f_70008927a0 | I |
| 0x7000893740 | queries an entry and returns the 32-bit value left at sp-4 | I |
| 0x7000893770 | reads table +0x680, x1=0xc4, calls f_7001819d80 and f_700181a678 | I |
| 0x7000893e40 | recursively deletes tree children +0x0 and +0x8, then frees each node | I |
| 0x7000893eb0 | formats a string with f_7000660b6c and copies data via f_7000893fe0 | I |
| 0x7000893fa0 | extracts 9-bit field +0x70, checks range 0x5f..0x7c, then formats | I |
| 0x7000893fe0 | copies data from the global+0xcf0 container under a scope guard | I |
| 0x70008941e0 | initialises a temporary at sp+0x18 via f_70007accbc and f_70007acf5c | I |
| 0x7000894270 | returns constant 0 | I |
| 0x7000894280 | returns constant 0 | I |
| 0x7000894290 | allocates a buffer from the global+0xcf0 pool and calls f_70016aa518 | I |
| 0x7000894510 | releases the pool object at +0xcf0 via f_70016aa518 then clears it | I |
| 0x70008946c0 | guarded memcpy of x3 bytes into a global container | I |
| 0x70008949ac | clears global +0xde0 and calls the NetworkBranding texture loader | C |
| 0x7000894b50 | guarded calls to f_70012e8170 and f_70012e8820 with x1, x2 | I |
| 0x7000894bfc | lazily stores x0 into global+0xd10 and links node pointers | I |
| 0x7000894c50 | releases the global+0xd10 object when its +0x8 count drops | I |
| 0x7000894fa0 | compares string arguments with strlen/memcmp, then calls f_7000895024 | I |
| 0x7000895024 | constructs object: +0x8=1, +0x10=0, +0x18=0 from global+0xdd8 | I |
| 0x70008952a8 | compares counters +0xe8 and +0xe9 before calling f_700089c720 | I |
| 0x70008953c0 | builds a New Message notification and appends it to the queue | C |
| 0x70008954c0 | appends an entry to the notification queue counters +0xe8 and +0xe9 | I |
| 0x7000895588 | inserts and moves notification entries at +0x18 using memmove | I |
| 0x7000895890 | strtoul-parses an id and indexes slot +0x28+8*i for i<15 | I |
| 0x7000895980 | compares two ids and replaces the entry via f_7000895ac0 and f_7000895ec4 | I |
| 0x7000895ac0 | searches a sorted list using repeated memcmp key comparisons | I |
| 0x7000895ec4 | erases an element with memmove and throws basic_string on bad input | I |
| 0x7000896000 | finds an element by memcmp key in the list at +0x8 | I |
| 0x7000896110 | constructor: memset 0x243 bytes and vtable from global+0xe38 | I |
| 0x700089614c | returns the pointer this+0x14a through the out pointer x1 | I |
| 0x7000896164 | copies name strings with strncpy/memset then calls virtual slot +0x20 | I |
| 0x7000896274 | range-checks the id against 0x7e then looks up via f_700088e6e8 | I |
| 0x70008963c0 | returns the global pointer at +0xdc0 through out param x0 | I |
| 0x7000896410 | updates a screen: reads +0x60, calls f_7000897134 and f_70008972f0 | I |
| 0x7000896830 | updates the +0x60 delta via f_70008971dc and f_7000897324 | I |
| 0x7000896c90 | adds x20 to field +0x60, then updates f_7000897278 and f_7000897370 | I |
| 0x7000897080 | toggles the flag byte at +0x8c and refreshes layout via f_70008187f0 | I |
| 0x7000897134 | switches on type byte +0x10 (0x85/0x86) and calls f_70008820e0 | I |
| 0x70008971dc | switches on +0x10 in 0x85..0x87, then calls f_70008824e0 | I |
| 0x7000897278 | accumulates x2 into +0x0 based on type +0x10, tail f_7000882770 | I |
| 0x70008972f0 | advances pointer +0x0 by x8 then calls f_70008820e0 with byte +0xc | I |
| 0x7000897324 | advances field +0x0 and calls f_70008824e0 with byte +0xc | I |
| 0x7000897370 | advances +0x0 by x1 then tails into f_7000882770 | I |
| 0x70008973a0 | guarded scope around f_700088a8e0 with begin/end helper pair | I |
| 0x70008974fc | validates an index in 1..6 and writes the result to x2 | I |
| 0x700089758c | constructs a screen object: +0x8=1, clears +0x10..+0x100, calls f_70008a2ad0 | I |
| 0x7000897844 | writes -1.0f into three float pairs at +0x4c8, +0x4d0, +0x4d8 | I |
| 0x700089785c | constructs a screen: strncpy name, sets +0x3f0/+0x418, calls f_7000897bf4 | I |
| 0x7000897bf4 | copies screen state under a guard and calls f_70007da8c0 | I |
| 0x7000897d38 | sets screen callback fields +0x3e0/+0x3e8/+0x418 and a +0x4e0 flag bit | I |
| 0x7000897db0 | returns field +0x408 through the out pointer x1 | I |
| 0x7000897dd0 | iterates the list at +0x230/+0x238 under a scope guard | I |
| 0x7000897e68 | guarded lookup calling f_70008a6ea4 and f_70007d4d00 | I |
| 0x7000897fb0 | constructs message object: vtable global+0xe40, reads flags +0x4e0 | I |
| 0x70008983a0 | updates screen state, then calls f_7000898990 and f_7000898ac0 | I |
| 0x7000898620 | refreshes the widget list at +0x8/+0xd0 via f_7000898990, f_7000898ac0 | I |
| 0x70008986c8 | builds a text element with strlen under two scope guards | I |
| 0x7000898990 | adds a widget to the list at +0x220 via f_70008a4040 | I |
| 0x7000898ac0 | lays out the widget list at +0x208 and reads flag byte +0x4e1 | I |
| 0x7000898cd0 | frees the widget at +0x30 then calls f_70008a4450 | I |
| 0x7000898e88 | wraps f_70018a38a0 then calls f_7000898ed0 with the stack value | I |
| 0x7000898ed0 | guarded widget attach via f_70008a4340 then f_70008a6f40 | I |
| 0x7000899050 | looks up a widget and returns its +0x28 field through x19 | I |
| 0x7000899100 | looks up a widget, returns +0x28 pointer through out param | I |
| 0x70008991b0 | creates and attaches a widget via f_70008a6e38 and f_70008a6eec | I |
| 0x7000899358 | tests flag bits 7 and 1 of +0x4e0, updates +0x220 list | I |
| 0x7000899404 | large per-widget update calling f_70013403f0, f_7001340400 and f_70013417d0 | I |
| 0x7000899a84 | clamps x1 into 1..7 then tails into f_700089e150 via f_7001340250 | I |
| 0x7000899af8 | clears int slots +0x468/+0x480/+0x498 for index x1 | I |
| 0x7000899b20 | returns LD32[x0+0x420+4*x1] when x1 is at most 5 | I |
| 0x7000899b40 | returns LD32[x0+0x438+4*x1] when x1 is at most 5 | I |
| 0x7000899b60 | adds or removes a widget driven by f_7000889e9c | I |
| 0x7000899e6c | builds a list from global+0xd98 using f_70011ac764 and f_70011ac780 | I |
| 0x700089a00c | guarded callback chain through f_70008b9180, f_70008b9198 and f_70008b91d0 | I |
| 0x700089a100 | iterates the list at +0x390/+0x398 and calls f_700089a4d0 | I |
| 0x700089a370 | returns the first element of the list at +0x390/+0x398 | I |
| 0x700089a3dc | lookup by key through f_70008a6e5c in the +0x390 list | I |
| 0x700089a470 | walks the chain at +0xc0 and returns an element +0x28 pointer | I |
| 0x700089a4d0 | rebuilds the list at +0xa8 through five f_70008a6xxx helpers | I |
| 0x700089a760 | forwards the key at x1 to the callback +0x3e8 via f_7000874b20 | I |
| 0x700089a7a0 | replaces a vector member using operator new/free and f_70008a464c | I |
| 0x700089a900 | when field +0x3c8 is set, calls f_7000875f50 and f_70008a4660 | I |
| 0x700089a9c4 | returns field +0x400 through an out param via f_700088bfa4 and f_700088bfdc | I |
| 0x700089aa98 | reports whether field +0x400 is non-null through x1 | I |
| 0x700089aabc | returns field +0x3f8, otherwise falls back to f_700088e6e8 | I |
| 0x700089aae8 | guarded update of a widget using zeroed stack locals | I |
| 0x700089ab78 | guarded update of the container at +0x248 | I |
| 0x700089ac04 | inserts the argument into the list +0x230 via f_700089ac50 | I |
| 0x700089ac50 | list insert/erase: compares LD64[x0+0x8] with self, frees node | I |
| 0x700089ae80 | allocates 0x18 bytes for the list at +0x260 | I |
| 0x700089aef4 | inserts the argument into the list at +0x260 via f_700089af40 | I |
| 0x700089af40 | list node compare and free at +0x260 with tail f_70008b8530 | I |
| 0x700089b160 | guarded list operation with begin/end helpers, then a free | I |
| 0x700089b240 | creates a widget via f_70008991b0, dispatches f_70008a7530 and f_70008a71f0 | I |
| 0x700089b3c0 | very hot widget constructor: begin guard pair then f_70008a4710 | I |
| 0x700089b560 | parses a non-empty string argument then calls f_70008a4820 | I |
| 0x700089b6b0 | sets the string member at +0x278 via f_70008a4820 | I |
| 0x700089b7a0 | looks up the global list +0xe48 by the key at x1 | I |
| 0x700089b850 | invokes a callback from the global+0xe48 list through vtable +0x10 | I |
| 0x700089ba20 | second dispatch into the global+0xe48 list with three arguments | I |
| 0x700089bc00 | sets a map entry for the key at x19+0x8 via f_70008a4910 | I |
| 0x700089bd00 | calls f_70008a4a40 with the temporary at sp+0x18 | I |
| 0x700089bde0 | map insert or lookup through f_70008a4b80 for the key x19+0x8 | I |
| 0x700089bee0 | looks up the container at +0x298 via f_70008a4cb0 | I |
| 0x700089bfb0 | finds an element by int key and returns its +0x28 pointer | I |
| 0x700089c090 | guarded six-argument map operation, forwarding x6 through x20 | I |
| 0x700089c1a0 | map lookup via f_70008a4df0 for the key at x19+0x8 | I |
| 0x700089c2a0 | looks up the container at +0x2c8 via f_70008a4f20 | I |
| 0x700089c370 | looks up key at x1, writes result through x2 | I |
| 0x700089c460 | map lookup via f_70008a5060 for the key at x19+0x8 | I |
| 0x700089c560 | looks up the container at +0x2e0 via f_70008a5190 | I |
| 0x700089c630 | resolves key at x1, writes element through x2 | I |
| 0x700089c720 | screen switch: calls f_700089c9e0 then f_700089c900 on list +0x220 | I |
| 0x700089c840 | screen transition calling f_700089c9e0 with three args under a guard | I |
| 0x700089c900 | dispatches a screen-list update through f_700089cf60 and f_700089d0a0 | I |
| 0x700089cf04 | returns whether the list +0x218/+0x220 is empty for widget x1 | I |
| 0x700089cf60 | tests bit 1 of widget flag byte +0x22, then calls f_700088b710 | I |
| 0x700089d0a0 | updates the widget list +0x220 using f_70008a6e5c and f_70008a42d0 | I |
| 0x700089d240 | creates a message widget via f_70008a19e0 and f_7000897bf4 | I |
| 0x700089d530 | increments the counter at +0x210 and calls f_70007d4e40 | I |
| 0x700089d728 | checks the list +0x218/+0x220, then calls f_70007d4e40 | I |
| 0x700089d7c0 | iterates widgets calling f_70007d4e40 for each element | I |
| 0x700089d900 | moves a widget via f_70007d4db0 and f_700088b0ac | I |
| 0x700089d9e0 | guarded calls to f_700088b830 and f_700088b7a0 | I |
| 0x700089dab0 | widget visibility and animation via f_70007d4db0 and f_700088b830 | I |
| 0x700089dba8 | increments the +0x210 counter then calls f_70007d4db0 | I |
| 0x700089dd90 | sets a widget via f_70007d4db0 when the +0x218/+0x220 list is non-empty | I |
| 0x700089dea0 | sets widget text and animation via f_70007d50f0 and f_70007d4ca4 | I |
| 0x700089e010 | getter: copies field +0x3e0 into out param, returns nonzero | I |
| 0x700089e034 | getter: copies field +0x3e8 into out param, returns nonzero | I |
| 0x700089e060 | lock, copies a string member to out param, unlocks | I |
| 0x700089e150 | lock, builds UI record and posts kUIEventEnter event | C |
| 0x700089e488 | tests flag +0x4e0, decrements index, calls f_7001340250 | I |
| 0x700089e760 | lock, reads member +0x8, forwards to f_700089e958 | I |
| 0x700089e8c4 | lock, getter returning field +0x8 into out param | I |
| 0x700089e958 | lock, searches string nodes and copies result out | I |
| 0x700089eb90 | lock, reads node pointers and calls f_700088b710 | I |
| 0x700089ed20 | lock, fills container from member, calls f_700088b940 | I |
| 0x700089eea0 | lock, builds screen record copying several member fields | I |
| 0x700089f680 | iterates vector range +0x0..+0x8, destroys and frees | I |
| 0x700089f768 | lock, compares +0x218 with +0x220, calls f_70008180e8 | I |
| 0x700089f7f0 | lock, rejects index below 1, calls f_700089f880 | I |
| 0x700089f880 | lock, rebuilds selection entries from +0x218 and +0x220 | I |
| 0x700089fb40 | lock, finds entry by name using strcasecmp | C |
| 0x700089fcf0 | lock, compares names with strcasecmp, returns match | C |
| 0x700089fdbc | lock, copies member +0x8 to out param when key given | I |
| 0x700089fe60 | lock, finds named entry with strcasecmp, copies string | C |
| 0x700089ff88 | copies string field to out param, returns success flag | I |
| 0x70008a0008 | lock, stores 32-bit result into out param, reads +0x220 | I |
| 0x70008a00b4 | lock, compares +0x218 with +0x220, returns 0 | I |
| 0x70008a0140 | lock, returns node pointer at +0x388 or null | I |
| 0x70008a024c | lock, iterates range +0x398..+0x3a0 via f_70008a52d0 | I |
| 0x70008a02d0 | lock, compares +0x390 with +0x398 and refreshes | I |
| 0x70008a0334 | lock, iterates +0x3b0..+0x3b8 calling f_70007eb3e0 | I |
| 0x70008a03b8 | lock, compares +0x3a8 with +0x3b0, calls f_70008a0b00 | I |
| 0x70008a044c | loads +0x400, reads 16-bit +0x98, tail-calls f_70008a0b00 | I |
| 0x70008a0470 | lock, updates ordered container and clears nodes | I |
| 0x70008a06f0 | lock, checks pointer +0x60 then destroys container | I |
| 0x70008a07a4 | getter: returns string from pointer at +0x400 | I |
| 0x70008a07c0 | lock, tests 16-bit flag at +0x12, notifies listeners | I |
| 0x70008a08b0 | lock, walks list at +0x200 and frees each node | I |
| 0x70008a0970 | searches list at +0x200 by key, inserts node | I |
| 0x70008a0ff8 | indexes pointer array at +0x2f0, tests entry nonzero | I |
| 0x70008a1030 | lock, validates args then copies string fields +0x8/+0x10 | I |
| 0x70008a1250 | thin wrapper forwarding to f_70008a1280 | I |
| 0x70008a1280 | lock, builds UI item and calls f_70007e1ee0 | I |
| 0x70008a1448 | getter: copies +0x4e8 field into out param, returns nonzero | I |
| 0x70008a146c | getter: copies +0x3f0 field into out param, returns nonzero | I |
| 0x70008a1490 | getter: copies +0x3f0 field into out param, returns nonzero | I |
| 0x70008a14c0 | lock, clears 32-bit out and tests pointer +0x1f0 | I |
| 0x70008a1590 | lock, memcpy element into container then rebalances | C |
| 0x70008a1740 | lock, calls f_7000874130 when pointer +0x1f0 is set | I |
| 0x70008a1820 | lock, clears container at +0x1e8 when +0x1f0 set | I |
| 0x70008a18ac | tests whether four qwords +0x350..+0x368 are all zero | I |
| 0x70008a18e4 | assigns x1 into the qwords at +0x350 to +0x368 | I |
| 0x70008a19e0 | lock, builds element via f_70008a6de8 and pushes it | I |
| 0x70008a1ae0 | looks up entry in table at +0xdc8, returns found flag | I |
| 0x70008a1be0 | lookup in table +0xe48 then virtual call vtable+0x8 | I |
| 0x70008a1ca0 | walks list at +0xd8, calls f_70011ad8e0 per node | I |
| 0x70008a1de0 | walks list at +0xd8 matching key at node+0x20 | I |
| 0x70008a1e40 | copies name string with strlen and memcpy into +0x90 map | C |
| 0x70008a1f40 | lock, looks up node at +0x90, calls f_70008a6120 | I |
| 0x70008a1fe0 | lock, finds node at +0x90 and returns its +0x28 | I |
| 0x70008a2090 | lock, reads container range +0x390 and returns element | I |
| 0x70008a2238 | clamps index x2 to 1..7, tail-calls f_7001340250 | I |
| 0x70008a22dc | writes x2 and x1 into arrays +0x468/+0x480/+0x498 | I |
| 0x70008a2318 | releases entry in table +0xdc8 and calls f_70008b84b0 | I |
| 0x70008a23dc | guarded lookup: tests argument bits, calls f_700088e520 | I |
| 0x70008a2488 | clears two out params then performs two lookups | I |
| 0x70008a254c | writes x1 to out param, returns nonzero | I |
| 0x70008a2568 | writes x1 to out param, returns nonzero | I |
| 0x70008a2584 | memcpy element into container, then calls f_7000896c90 | C |
| 0x70008a2638 | loads list head from *x2, rebuilds and calls f_700089d0a0 | I |
| 0x70008a2710 | lock, builds record from string arg and stores element | C |
| 0x70008a2910 | setter for pointer at +0x400 | I |
| 0x70008a2920 | compares +0x218/+0x220, copies field via f_70008a6ea4 | I |
| 0x70008a2a00 | compares +0x218/+0x220, copies +0x8 field to *x2 | I |
| 0x70008a2ad0 | vector clear: destroys elements +0x0..+0x10 then frees | I |
| 0x70008a2c20 | vector regrow and copy, calls f_70008a2d90 | I |
| 0x70008a3590 | insertion-sort step over vector range, calls f_70008a3890 | I |
| 0x70008a3890 | compares three keys and swaps elements in place | I |
| 0x70008a39d0 | partitions vector range by element key, merge step | I |
| 0x70008a3d60 | reads node at *x0, destroys it, clears slot | I |
| 0x70008a3df8 | recursively walks tree children, calls f_70008b8530 | I |
| 0x70008a3e54 | recursively walks tree children, freeing via f_70008a5574 | I |
| 0x70008a3ebc | recursively walks tree children, calls f_70008b8530 | I |
| 0x70008a3f18 | recursively walks tree, calls f_70008a6324 per node | I |
| 0x70008a3f80 | recursively walks tree children, calls f_70008b8530 | I |
| 0x70008a3fdc | recursively walks tree children, calls f_70008b8530 | I |
| 0x70008a4040 | recursively walks tree, extra work past f_70008b8530 | I |
| 0x70008a4104 | recursively walks tree children, calls f_70008b8530 | I |
| 0x70008a4160 | recursively walks tree children, calls f_70008b8530 | I |
| 0x70008a41bc | recursively walks tree children, calls f_70008b8530 | I |
| 0x70008a4218 | recursively walks tree children, calls f_70008b8530 | I |
| 0x70008a4274 | recursively walks tree children, calls f_70008b8530 | I |
| 0x70008a42d0 | recursively frees tree nodes with free | C |
| 0x70008a4340 | walks tree with 32-bit key, calls f_7000011b50 | I |
| 0x70008a4450 | walks list comparing key at node+0x20 | I |
| 0x70008a4540 | walks tree with 64-bit key, tail-calls f_70008a4660 | I |
| 0x70008a4660 | finds list tail at +0x8 and frees nodes | C |
| 0x70008a4710 | walks tree with 32-bit key, calls f_7000011b50 | I |
| 0x70008a4820 | walks list comparing 32-bit key at node+0x20 | I |
| 0x70008a4910 | walks tree by key and allocates replacement node | I |
| 0x70008a4a40 | walks list at +0x8, calls f_70000571c0 per node | I |
| 0x70008a4b80 | walks tree by key and allocates replacement node | I |
| 0x70008a4cb0 | walks list at +0x8, calls f_70000571c0 per node | I |
| 0x70008a4df0 | walks tree by key and allocates replacement node | I |
| 0x70008a4f20 | walks list at +0x8, calls f_70000571c0 per node | I |
| 0x70008a5060 | walks tree by key and allocates replacement node | I |
| 0x70008a5190 | walks list at +0x8, calls f_70000571c0 per node | I |
| 0x70008a52d0 | vector range destroy and copy, calls f_70008a5440 | I |
| 0x70008a5460 | tree lookup with 64-bit key, calls f_7000011b50 | I |
| 0x70008a5574 | recursively walks tree children, calls f_70008b8530 | I |
| 0x70008a55d0 | tree lookup with 64-bit key, calls f_7000011b50 | I |
| 0x70008a56e0 | walks list at +0x8 and frees nodes recursively | C |
| 0x70008a5790 | copies vector elements with memcpy, calls f_70008a5950 | C |
| 0x70008a5970 | tree lookup with 64-bit key, calls f_7000011b50 | I |
| 0x70008a5a80 | walks list at +0x8, frees each node | C |
| 0x70008a5b90 | inserts copied element into container with growth step | I |
| 0x70008a5d50 | container insert and rehash loop, calls f_70008a5d38 | I |
| 0x70008a5f00 | tree lookup with 64-bit key, calls f_7000011b50 | I |
| 0x70008a6010 | tree lookup with 64-bit key, calls f_7000011b50 | I |
| 0x70008a6120 | walks list comparing 64-bit key at node+0x20 | I |
| 0x70008a6210 | tree lookup with 64-bit key, calls f_7000011b50 | I |
| 0x70008a6324 | recursively walks tree children, calls f_70008b8530 | I |
| 0x70008a6380 | tree lookup with 32-bit key, calls f_7000011b50 | I |
| 0x70008a6490 | walks list comparing 32-bit key at node+0x20 | I |
| 0x70008a6580 | walks list at +0x8, frees nodes then recursion | C |
| 0x70008a6630 | tree lookup with 64-bit key, calls f_7000011b50 | I |
| 0x70008a6740 | walks list comparing 64-bit key at node+0x20 | I |
| 0x70008a682c | reads current thread and fills two-qword handle | C |
| 0x70008a696c | stores 16 bytes into +0xe68 owner, tail f_7000573d04 | C |
| 0x70008a6a74 | builds thread record from +0xe20, calls f_7000573b00 | C |
| 0x70008a6c20 | builds thread record from +0xe20, calls f_700089aa98 | C |
| 0x70008a6dc8 | constructs 0x28-byte record from five register args | I |
| 0x70008a6de8 | copies 0x28-byte record, merges flag bit at +0x22 | I |
| 0x70008a6e38 | getter: copies +0x0 field into out param, returns nonzero | I |
| 0x70008a6e5c | getter: copies +0x0 field into out param, returns nonzero | I |
| 0x70008a6e80 | getter: copies +0x8 field into out param, returns nonzero | I |
| 0x70008a6ea4 | getter: copies +0x8 field into out param, returns nonzero | I |
| 0x70008a6ec8 | getter: copies +0x10 field into out param, returns nonzero | I |
| 0x70008a6eec | getter: copies +0x18 field into out param, returns nonzero | I |
| 0x70008a6f10 | getter: copies +0x18 field into out param, returns nonzero | I |
| 0x70008a6f34 | empty vtable slot 0 stub, returns immediately | H |
| 0x70008a6f40 | virtual calls through vtable +0x68 and +0x78 | I |
| 0x70008a70c0 | virtual call vtable+0x68 then f_70008a1be0 | I |
| 0x70008a71f0 | screen enter: tests +0x18, walks five lists, virtual +0xf0 | I |
| 0x70008a7530 | screen exit: tests +0x18, walks five lists, tail f_7000df0dd4 | I |
| 0x70008a7850 | replaces singleton at +0xe70 with newly allocated object | C |
| 0x70008a78ac | global getter returning singleton from +0xdd8 | I |
| 0x70008a78d0 | releases singleton at +0xdd8 when refcount drops | C |
| 0x70008a792c | checks flag +0x7f5, clears +0x7d9 after update | I |
| 0x70008a7a84 | increments counter +0x7d0, returns 2 on wrap | I |
| 0x70008a7ad0 | returns constant zero | I |
| 0x70008a7ad8 | queries f_70008898c4 then returns member +0x7e90 | I |
| 0x70008a7b38 | constructs object, stores vtable pointer, tail-calls f_7000888fa4 | I |
| 0x70008a7b70 | builds a text run from stack args, five helpers | I |
| 0x70008a7c48 | builds text run taking byte flag at sp+0x60 | I |
| 0x70008a7d30 | thunk: forces 0xff and repacks args for f_70008a7d70 | I |
| 0x70008a7d70 | text run builder with colour, six helpers | I |
| 0x70008a7eac | thunk: forces 0xff and repacks args for f_70008a7eec | I |
| 0x70008a7eec | text run builder with colour, six helpers | I |
| 0x70008a801c | thunk: forces 0xff and repacks args for f_70008a805c | I |
| 0x70008a805c | text run builder with colour, six helpers | I |
| 0x70008a818c | thunk: forces 0xff and repacks args for f_70008a81cc | I |
| 0x70008a81cc | text run builder with colour, six helpers | I |
| 0x70008a82fc | thunk: forces 0xff and repacks args for f_70008a833c | I |
| 0x70008a833c | text run builder with colour, six helpers | I |
| 0x70008a846c | builds text run from five args using f_70008897a8 | I |
| 0x70008a8538 | builds multi-line text block, clears result +0x20 | I |
| 0x70008a8948 | copies a 32-bit field between objects | I |
| 0x70008a8954 | lazy-initialises global at +0xeb8 under cxa guard | C |
| 0x70008a89b0 | allocates and installs singleton at +0xec0 | C |
| 0x70008a8a0c | getter for pointer at +0xec8 | I |
| 0x70008a8a30 | releases singleton at +0xec8 when refcount drops | C |
| 0x70008a91c8 | checks flag +0x7f5 and reads +0x7b0 pointer | I |
| 0x70008a9234 | increments counter +0x7d0, returns 2 on wrap | I |
| 0x70008a9280 | returns constant zero | I |
| 0x70008a9288 | constructs object at +0x840, sets +0x868 flag pair | I |
| 0x70008a9350 | builds text run with f_70008893e0 and f_7000889788 | I |
| 0x70008a94fc | virtual copy: fields +0x7c0..+0x7d0 then memcpy | C |
| 0x70008a9774 | lock, clears +0x30/+0x40 and loads TeamBranding texture | C |
| 0x70008aa018 | lock, releases resources and clears byte flag +0xfa8 | C |
| 0x70008aa184 | lock, compares two arguments via f_70012e8170 | I |
| 0x70008aa2a0 | resets list head at +0x0, releases old node | I |
| 0x70008aa328 | queries f_700088e6e8 then escapes text via f_700088e8c0 | I |
| 0x70008aa370 | formats text with sprintf, memsets and lays out runs | C |
| 0x70008aa900 | walks C string bytes, calls strlen, returns length | C |
| 0x70008aaa30 | large text layout pass, calls f_70008b7f58 | I |
| 0x70008ab920 | compares two pointers and moves a text run | I |
| 0x70008ab9d0 | glyph geometry pass using cosf, sinf and memcpy | C |
| 0x70008acbd0 | lock, updates text entry from +0xf30, calls f_70008b0bf0 | I |
| 0x70008ad1b0 | parses number with f_7001340470, stores 32-bit result | I |
| 0x70008ad614 | probes f_7001340470 and returns zero | I |
| 0x70008ad698 | decodes one UTF-8 character, reports its byte size | I |
| 0x70008ad8c0 | converts UTF-8 string to codepoints via f_70008ad698 | C |
| 0x70008add90 | measures and converts UTF-8 string to wide characters | C |
| 0x70008ade70 | text layout: splits on 0x20 and lays out runs | I |
| 0x70008ae758 | advances text cursor +0x6d, updates glyph metrics | I |
| 0x70008aeaf0 | copies 16-bit +0x4a to +0x4e, applies run | I |
| 0x70008aec10 | lays out one token, measures with f_70008ad1b0 | I |
| 0x70008aef70 | measures token glyphs, yields 0xbac3 when missing | I |
| 0x70008af4e0 | tests character against 0x2d and calls f_7000886ee4 | I |
| 0x70008af640 | token layout measuring the run with f_70008aaa30 | I |
| 0x70008af7c0 | copies token text with memcpy and computes width | C |
| 0x70008afab0 | handles hyphen token metrics, tail-calls f_70008ae758 | I |
| 0x70008afc00 | handles hyphen token metrics, tail-calls f_70008ae758 | I |
| 0x70008afd3c | computes glyph quad floats and positions per character | I |
| 0x70008b010c | guarded lazy init copying object at +0xbf0 via f_70008b0694 | C |
| 0x70008b03f4 | stores dword x2 at object+0x8c after testing singleton+0xf48 flag | I |
| 0x70008b0450 | compares float x1 with 0 and 0.5, stores double at +0x30 | I |
| 0x70008b0694 | copies sixteen dwords (0x40 bytes) from x1 to x0 | I |
| 0x70008b0720 | walks list entries at +0x20, freeing each via f_70008b8530 | I |
| 0x70008b0810 | iterates container at +0x8, reallocating entries with f_70008b84b0 | I |
| 0x70008b0930 | zeroes 32-byte struct, stores string pointer x1 and calls strlen | C |
| 0x70008b0a00 | subtracts x1 from field +0x1c, stores result at +0xc | I |
| 0x70008b0aac | returns field +0x8 when +0x14 is below +0x1c, else zero | I |
| 0x70008b0ac4 | returns +0xc unless +0x18 exceeds +0x1c, then zero | I |
| 0x70008b0ad8 | adds LD8[x2+0x20] to LD32[x2-0xc], compares with x2-0x4 | I |
| 0x70008b0b3c | compares byte flags +0xc and dwords +0x8 of two objects | I |
| 0x70008b0b88 | tests flag +0xc then compares dword +0x0, returns bool | I |
| 0x70008b0bd8 | copies 16 bytes from x1 to x0 when x1 non-null | I |
| 0x70008b0bf0 | if list at +0x10 non-empty, calls f_7001304960 on entries | I |
| 0x70008b0c80 | builds or compares text using f_70013035b0 empty-string helper | C |
| 0x70008b0e7c | calls f_7001303804, reloads +0x10, then calls f_70008b1100 | I |
| 0x70008b0f0c | clears byte +0xb1 and rebuilds string fields via f_7001303810 | I |
| 0x70008b1100 | measures vector at +0x0, tail-calls f_70008b1270 and f_70008b1284 | I |
| 0x70008b1284 | allocates with f_70008b84b0 and stores result at +0x80 | I |
| 0x70008b1310 | formats text with sprintf and memset, sets flag dword +0x8 | C |
| 0x70008b1b28 | copies 16 bytes to stack then calls f_70008aa900 | I |
| 0x70008b1b50 | checks dword +0x1c, then builds lists via f_70008b5de0 and f_70008b4c98 | I |
| 0x70008b1e50 | compares two objects, returning equality, after calling f_70008b7f58 | I |
| 0x70008b2020 | rebuilds option list: f_70008b7d80, compares via f_70008b0b88, frees | I |
| 0x70008b2fe0 | large update routine calling f_700088f384, f_700088f680, f_70011ad2c0 | H |
| 0x70008b4ad0 | reads singleton +0xf60 then calls f_70008b0720 and f_70008b0bf0 | I |
| 0x70008b4b6c | scales int16 +0x1a by float +0x1c, stores result at x4 | I |
| 0x70008b4c98 | passes field +0x0 and halfword x20+0x46 to f_700088f480 | I |
| 0x70008b4e14 | updates render state via f_700088f680 and f_700088f7b0 | I |
| 0x70008b51e4 | guarded lazy init copying object at +0xbf0 via f_70008b0694 | C |
| 0x70008b54cc | tests flag at singleton+0xf68, calls f_70008b7f44, f_70007dc8e0 | I |
| 0x70008b5de0 | dispatches on argument x4 against 0x1f to f_70008b6330 and f_70008b6438 | I |
| 0x70008b6330 | checks byte +0x64 then routes to f_70008b69f0, f_70008b6ac4, f_70008b6784 | I |
| 0x70008b6438 | compares via f_70008b1e50, then updates field +0x24 under lock | I |
| 0x70008b6580 | copies flag into byte +0x64 after f_70008b4b6c and f_70008b7f58 | I |
| 0x70008b69f0 | stores +0x54 and +0x30 values, tail-calls f_70008b7b2c | I |
| 0x70008b6ac4 | uses +0x14 gate to update geometry via f_70008b4e14 | I |
| 0x70008b6c30 | writes halfword +0x46, rebuilds via f_70008b4c98 and f_70008b4e14 | I |
| 0x70008b6f20 | variant of +0x46 update using f_70008ad614 and constant 0xbac3 | I |
| 0x70008b7350 | compares f_70008b0aac result with 0x2d, calls f_7000886ee4 | I |
| 0x70008b74b0 | zeroes dword +0x10 after index compare, tails f_70008b7b2c | I |
| 0x70008b7590 | copies a string into field +0x10, checks +0x66 flag | C |
| 0x70008b78a0 | index compare then tail-calls f_70008b4c98 with f_700088f2a4 result | I |
| 0x70008b79f0 | second index-compare variant building f_70008b4c98 via f_700088f864 | I |
| 0x70008b7b2c | compares x2+0x10 with x1+0x28, calls f_70008b0a00 | I |
| 0x70008b7d80 | resizes vector at +0x8, allocating entries via f_70008b84b0 | I |
| 0x70008b7f58 | loads byte +0x1 and dword +0x10, tails f_700088f680 | I |
| 0x70008b8380 | returns unless dword x1+0x0 equals 1, then tails f_700080d214 | I |
| 0x70008b83a0 | looks up object via +0xf88, forwards to f_7000875588 | I |
| 0x70008b8420 | shutdown helper: calls f_700129f8bc on +0xf88, returns zero | I |
| 0x70008b844c | frees pointer through UI Engine Mem Pool via f_700055afd0 | C |
| 0x70008b84b0 | frees object through UI Engine Mem Pool singleton +0xf78 | C |
| 0x70008b8514 | tails pool free f_700055b040 with arguments 0 and 1 | C |
| 0x70008b8530 | tails UI Engine Mem Pool free f_700055b040 with 0, 1 | C |
| 0x70008b8550 | copies pool pointer +0xf70 into +0xf78, fixes up fields | I |
| 0x70008b85b0 | aligned allocation wrapper calling f_700055a820 with size x1 | C |
| 0x70008b8628 | allocates via operator new and links node at +0x100 | C |
| 0x70008b8670 | unlinks and frees the list head stored at +0x100 | C |
| 0x70008b86ac | thread-scoped setup using nn::os::GetCurrentThread and timeout 0x270f | C |
| 0x70008b87c8 | per-thread lock init using g_ThreadId and f_7000888a54 | C |
| 0x70008b8918 | releases per-thread resource via f_7000888a5c and f_7000573d04 | I |
| 0x70008b8a24 | zero-initialises object, sets up TLS pools via f_7000573b00 | I |
| 0x70008b8bec | teardown: clears object then tails f_7000573d04 under thread guard | I |
| 0x70008b8da4 | allocates 0x188-byte object when TLS singleton +0xe20 is null | I |
| 0x70008b8e88 | frees thread-local object at +0xe20 via f_70018a3ed4 | I |
| 0x70008b8f78 | thread-safe push of a new node onto list at +0xe20 | I |
| 0x70008b9084 | publishes object pointer into singleton +0xdb0 and +0xe20 | I |
| 0x70008b9180 | initialises pair from x1, caches x1+0x38 at +0x8 | I |
| 0x70008b9198 | looks up cached pointer +0x8 and calls f_70007e6320 | I |
| 0x70008b91d0 | checks pointer +0x8 equals base plus dword +0x48 | I |
| 0x70008b91f0 | composite update calling f_700089e8c4, f_700089e010, f_70007d4ca4 | I |
| 0x70008b9560 | loads pointer +0x128, stores at x0, returns nonzero flag | I |
| 0x70008b9760 | sets up constants 3, 4, 0 and calls f_70008b9810 | I |
| 0x70008b97c0 | passes stack value x29+0x10 into f_70008b9810 | I |
| 0x70008b9810 | large float-argument routine calling f_70013ec52c | I |
| 0x70008b9b20 | builds heap string copy with strlen, operator new, memmove | C |
| 0x70008b9cf0 | computes transform from x29+0x28 and calls f_70008b9e20 | I |
| 0x70008b9e20 | transform routine: f_70012fbc20 then tails f_70012fcae4 | I |
| 0x70008ba2a0 | second transform variant calling f_70012fbc20 and f_70008b9e20 | I |
| 0x70008ba570 | creates element for slot +0x140 with operator new, f_70008b8a24 | C |
| 0x70008ba5e0 | looks up slot +0x140, rebuilds via f_70008b8a24 and f_70008bab20 | I |
| 0x70008ba6c0 | keys map entry by string: strlen, operator new, memcpy, f_70008bab70 | C |
| 0x70008ba7e0 | string-keyed lookup: allocates copy, memcmp, frees on miss | C |
| 0x70008bab20 | recursively frees tree children at +0x0 and +0x8, then node | C |
| 0x70008bab70 | inserts string key into tree using memcmp and operator new | C |
| 0x70008baef0 | releases object at +0x158 via f_70012e7ed0 and free | C |
| 0x70008baf50 | queries table at +0x158 with f_70012e7f80, then f_70012e8820 | I |
| 0x70008bafc0 | adds entry to table at +0x160 via f_70012e7f80 and f_70012e8820 | I |
| 0x70008bb040 | copies chars with strncpy then trims whitespace using isspace | C |
| 0x70008bb110 | extracts six-bit type from dword +0x26 and branches | I |
| 0x70008bb1a0 | tests f_700088e520 result then calls f_70008bb200 | I |
| 0x70008bb200 | type check on x1+0x26, then calls f_700081ee10 and f_7000830a50 | I |
| 0x70008bb2f0 | dispatches by +0x26 type to f_70007faa20 and f_7000828598 | I |
| 0x70008bb3e0 | maps types 0x1d and 0x13 to halfword output at x1 | I |
| 0x70008bb440 | returns true when type +0x26 in range 9 to 0x1d | I |
| 0x70008bb4d0 | returns halfword field for type in range, stores it at x1 | I |
| 0x70008bb540 | type-gated call to f_70007d8094 and f_70007d456c | I |
| 0x70008bb5e0 | type-gated call to f_70007d8068 and f_70007d4598 | I |
| 0x70008bb690 | clamps index against type field, returning x0 minus one | I |
| 0x70008bb7b0 | computes index arithmetic: x1 minus 16-bit x2 plus product | I |
| 0x70008bb8b0 | checks types 0x1d and 0x13, calls f_70008227b4 and f_7000834484 | I |
| 0x70008bb940 | type-gated multi-call: f_70007fa820, f_7000841a20, f_700086da68 | I |
| 0x70008bba00 | second type-gated variant calling f_70007fa938 and f_7000840a20 | I |
| 0x70008bbb10 | type gate 0x10..0x24 calling f_700081ef5c and f_7000830b9c | I |
| 0x70008bbb90 | writes halfword at x1 when type check passes | I |
| 0x70008bbc30 | type-gated call to f_70008033bc and f_700085c454 | I |
| 0x70008bbd00 | type gate (x minus 0x10) calling f_70007d8120, f_70008549fc | I |
| 0x70008bbd80 | longer variant of type-gated f_70008033bc and f_700085c454 call | I |
| 0x70008bbec0 | copies byte field to x1 when type within 0x10..0x24 | I |
| 0x70008bbf30 | writes byte at x1 for types 0x1d and 0x13 | I |
| 0x70008bbfa0 | same byte store variant for type 0x13 | I |
| 0x70008bbff0 | combines halfword +0x2a with dword +0x26, tests type 0x1d | I |
| 0x70008bc0f0 | type range 7..0x1d test returning bool | I |
| 0x70008bc250 | when type equals 0x23 calls f_70008725f8 | I |
| 0x70008bc2a0 | allocates 0x9d0-byte object, zeroes +0x9c0 and +0x9c8 | C |
| 0x70008bc420 | hashes fields at +0x9c8 with xor-shift, returns zero | I |
| 0x70008bc4f0 | interval lookup using +0x9c8, returns x0 offset | I |
| 0x70008bc5e0 | indexes table at +0xd40, returns entry plus 0xe7a | I |
| 0x70008bc630 | scales float field +0x10 by rate, returns float | I |
| 0x70008bc7b0 | same float computation using field +0x14 | I |
| 0x70008bc930 | range-checks index, calls f_7001819cd0 and f_70018688e4 | I |
| 0x70008bc9a0 | initialises buffer at +0x200 and tails f_7000df0950 | I |
| 0x70008bcba0 | marks object ready and builds vector via f_700154104c | I |
| 0x70008bcc80 | populates display_values vector calling f_70008bde14 and f_70008bf968 | I |
| 0x70008bd430 | loads vtable from +0x968 and virtual-dispatches through rt_dispatch | I |
| 0x70008bd518 | constructor wrapper calling f_70008bd430 then f_7001541118 | I |
| 0x70008bde14 | formats %s%d%s string, allocating and moving bytes | C |
| 0x70008be030 | stores owner at +0x60, pushes entries via f_70008be208 | I |
| 0x70008be8ac | looks up named option, warns via f_70008be9a0 when missing | C |
| 0x70008bed20 | removes option from vector, shifting entries with memmove | C |
| 0x70008bf2b0 | scans options vector +0x10, tails f_70008bf35c | I |
| 0x70008bf35c | thin forwarder to f_70008bf380 | I |
| 0x70008bf380 | parses dynamic option index with atoi, errors on out of range | C |
| 0x70008bf980 | inserts option, storing +0x58, +0x76, +0x78 fields | I |
| 0x70008bfce0 | constructor: vtable from f_70008c108c, zeroes +0x68 and +0x98 | I |
| 0x70008bfd20 | same constructor pattern using f_70008c11dc | I |
| 0x70008bfd60 | destructor: sets vtable from +0x940, destroys members | I |
| 0x70008bfe70 | allocates 0x40 bytes, fills vector, deletes via f_70008bffa4 | C |
| 0x70008bffb0 | string compare with memcmp against key from f_7001539890 | C |

</details>
<details>
<summary>0x70008c0000 – 0x70008fffff · 406 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x70008c01f0 | second memcmp-based key lookup over larger object | C |
| 0x70008c03f0 | vtable slot 3: memcmp comparison of list at +0x88 | C |
| 0x70008c04e0 | vtable slot 21: memcmp comparison of list at +0x88 | C |
| 0x70008c05d0 | vtable slot 22: memcmp compare, also loads dword +0x68 | C |
| 0x70008c0740 | vtable slot 7: hashes bytes +0x70 with pointers +0x78 | I |
| 0x70008c0aac | reads a byte flag via f_70008bbec0 into stack temp | I |
| 0x70008c0ae8 | advances index +0xa4 by x1, resetting to zero on overflow | I |
| 0x70008c0b34 | resolves index via f_70008bb110 then virtual-dispatches using +0xa0 | I |
| 0x70008c0bb4 | vtable slot 18: copies name with strncpy, returns ordering bool | C |
| 0x70008c0dec | builds string member using +0x950 vtable and f_70008c0f28 | I |
| 0x70008c0f60 | destructor: restores vtable from +0x950, releases flagged +0x20 | I |
| 0x70008c0fdc | destructor variant also tail-calling f_70008c1078 and f_70008c108c | I |
| 0x70008c108c | constructs string field: marks +0x8, calls f_70008c11dc | I |
| 0x70008c11dc | identical constructor variant calling f_70008c132c | I |
| 0x70008c132c | vtable slot 0: sets vtable from +0x938, frees flagged +0x40 | I |
| 0x70008c13e0 | compares short or long string representation with memcmp | C |
| 0x70008c1498 | string lookup: strlen and memcmp, then f_70008c1520 | C |
| 0x70008c1520 | returns short buffer +0x29 or heap pointer +0x38 by flag | I |
| 0x70008c1538 | constructs string at this+0x40 from strlen input, tails f_70000e38a8 | C |
| 0x70008c15e4 | builds object via f_70008c11dc then formats with f_7001c1fbf0 | I |
| 0x70008c1d6c | vtable slot 0: destroys member +0xd0 and base f_70008c132c | I |
| 0x70008c1e40 | vtable slot 3: atoi parse then stores +0x78 and +0x98 | C |
| 0x70008c2470 | zeroes 0x110 bytes at this+0x10 with memset | C |
| 0x70008c24c4 | resets animation fields +0x118..+0x13c, sets +0x13c to 3 | I |
| 0x70008c24f0 | sets byte flag +0x144 from low bit of x1 | I |
| 0x70008c2508 | advances double timer at +0x118 when flag +0x144 set | I |
| 0x70008c284c | initialises vptr from +0xc80 and calls f_70008a8954 | I |
| 0x70008c28c4 | links node at +0x8 into singleton +0xf70, calls f_700087121c | I |
| 0x70008c2914 | allocates and constructs object for slot +0x4e8 when empty | C |
| 0x70008c2970 | virtual-calls slot 1 of object at +0x4e8 | I |
| 0x70008c29a8 | bool test on singleton +0xc98, with cleanup path freeing memory | C |
| 0x70008c2d6c | adjusts pointer +0x0 by its own value then tails f_70018a38a0 | I |
| 0x70008c2da4 | initialises two pointers: +0x10 points to this+0x8 | I |
| 0x70008c2dc0 | destructor: vtable from +0x7e0, frees member +0x18 under lock | I |
| 0x70008c2e50 | deleting destructor: f_70008c2dc0 then tail free | C |
| 0x70008c2e80 | assigns member +0x10, reallocating via f_70008b84b0 | I |
| 0x70008c2f40 | clears container: frees heap block at +0x8 under lock | I |
| 0x70008c3170 | destroys container: f_70008c2f40 then free and f_7000899b60 | C |
| 0x70008c3420 | initialises object with f_70018a38a0 and zeroes first field | I |
| 0x70008c34b0 | constructor setting vtable from result+0x818 | I |
| 0x70008c34e8 | UI routine calling f_700088ff40, f_70008963c0 and f_70008c3a78 | I |
| 0x70008c3960 | constructor zeroing +0x1060 and +0x1068 after f_70008902bc | I |
| 0x70008c39d8 | allocates 0x1078-byte object with operator new and constructs it | C |
| 0x70008c3a78 | compares names with strcmp then virtual-dispatches | C |
| 0x70008c3e04 | parses option text with atoi and applies via f_7000aa617c | C |
| 0x70008c422c | index range guard then resolves via f_70018a38a0 | C |
| 0x70008c42d4 | same option-index guard variant calling f_70018a38a0 | C |
| 0x70008c4384 | parses two-part option with atoi, range-guarded | C |
| 0x70008c4460 | builds or defaults option value via f_70008be208 | I |
| 0x70008c451c | reads option value via f_70008bb110 with range-guard error path | I |
| 0x70008c45a4 | applies parsed option via f_70008a0b00 and f_70008a044c | I |
| 0x70008c46f4 | option apply using +0x990 table then f_70008a044c | I |
| 0x70008c47a4 | atoi parse with different range-error path f_70008be448 | C |
| 0x70008c4870 | parses into stack halfword +0x1c with range guard | I |
| 0x70008c4930 | reads byte option through f_70008c0aac after f_70018a38a0 | I |
| 0x70008c49c8 | atoi parses and advances index via f_70008c0ae8 | C |
| 0x70008c4a60 | resolves index via f_70008c0b34 after f_70018a38a0 | I |
| 0x70008c4e30 | constructor: vtable from f_7000895024, zeroes +0xf0 and +0x50 | I |
| 0x70008c501c | zero-initialises object, sets vtable from singleton +0xe10 | I |
| 0x70008c503c | stores six dword arguments into fields +0xc through +0x24 | I |
| 0x70008c507c | tests masked id 0x21108949 via f_70005398c0, returns boolean | I |
| 0x70008c50c8 | loads container at x19+0x658 and tails f_70007ab948 | I |
| 0x70008c5560 | clears trees at +0xc98 via f_70008d9090 and f_70008d91f0 | I |
| 0x70008c5830 | vtable slot 0 teardown of trees at +0x848 | I |
| 0x70008c5c44 | destroys vectors at +0x6b0 and +0x6c8 | I |
| 0x70008c5db8 | frees list at +0x188 then tails f_700185c110 | I |
| 0x70008c9790 | checks mode +0xfb8 equals 1 then advances state | I |
| 0x70008c9d40 | stores byte at +0x69c and dword +0xe58 | I |
| 0x70008c9dac | branches on +0xe58 range 4..12, calls f_7000a6d050 | I |
| 0x70008c9ed0 | tests +0x680 against 999 then tails f_7000953f70 | I |
| 0x70008c9f04 | returns whether byte +0x69c is zero, tails f_700185c110 | I |
| 0x70008c9f14 | reads 3-byte colour at +0xb80 indexed by x1 | I |
| 0x70008c9f74 | reads 3-byte colour at +0x7cc indexed by x1 | I |
| 0x70008c9fd4 | decomposes colour at +0xb80, calls f_70013f0dd8 | I |
| 0x70008ca0b4 | conditionally copies colour objects at +0x8b0 | I |
| 0x70008ca100 | copies colour struct fields and destroys strings | I |
| 0x70008cadc0 | builds colour from x2 fields, calls f_7000a63c90 | I |
| 0x70008cb178 | sets uniform colour at +0x8a8, warns via f_70007adce4 | C |
| 0x70008cc43c | allocates 0x48 bytes and stores result at +0x1170 | I |
| 0x70008cc46c | frees object at +0x1170 via f_70009456c8 | I |
| 0x70008cc47c | virtual call slot +0x8 on object at +0x1170 | I |
| 0x70008cc4b0 | checks flag +0x69c, calls f_70008cc510 on +0x760 | I |
| 0x70008cc510 | rebuilds player table +0xcf8, logs team player count | C |
| 0x70008ce3b0 | indexes hash table with stride 0x1d23 via f_70018c1f90 | I |
| 0x70008ce530 | walks player table +0xcf8 freeing nodes via f_7000011b50 | I |
| 0x70008cf480 | searches list +0xcf8 for node key +0x20 equal x1 | I |
| 0x70008cf7c0 | searches tree +0xcb8 by key +0x20, returns +0x28 | I |
| 0x70008cf810 | walks tree +0xcb0..+0xcb8, returns node field +0x28 | I |
| 0x70008cf8b0 | iterates tree at +0xcb0 calling f_70018450e8 per node | I |
| 0x70008cf9d0 | searches tree +0xcd0 by key +0x20, returns +0x28 | I |
| 0x70008cfa20 | pops free-list head from +0xca0 into +0xd00 | I |
| 0x70008cfa50 | releases cache list +0xd00 and logo buffer +0xc80 | I |
| 0x70008cfee4 | loads DD_DefaultLogo.bin when +0xc80 buffer empty | C |
| 0x70008cff58 | copies default logo bytes with memcpy f_7001c1fba0 | C |
| 0x70008cffd0 | looks up logo path around +0x848, calls f_70007abca4 | I |
| 0x70008d0108 | checks virtual slot value 2 then rebuilds logo at +0x848 | I |
| 0x70008d2c30 | copies uniform colour at +0xd10 via f_70008ca100 | I |
| 0x70008d2ca0 | handles colour index 0..2 using table at +0xd48 | I |
| 0x70008d3b74 | queries LogoAll at +0x848 via f_70007abd0c | C |
| 0x70008d3bcc | frees list at +0xe08 and zeroes head at +0xe00 | I |
| 0x70008d3c10 | builds list at +0xe08, frees nodes via f_7000011b50 | I |
| 0x70008d3da8 | copies three colour bytes to +0xb80 index x1 | I |
| 0x70008d3dcc | copies colour bytes to +0x7cc and +0x7d4 indexed x1 | I |
| 0x70008d3f64 | tests (field at +0xc00+8 and 0xfffffffe) equals 2 | I |
| 0x70008d3f84 | returns whether field at +0xc00+8 is below 1 | I |
| 0x70008d3fa0 | zeroes block at +0xe5c and dword at +0xe94 | I |
| 0x70008d3fbc | stores dword at +0xe5c indexed by x1 when <=1 | I |
| 0x70008d3fd4 | reads byte table +0xe64 indexed by x1 when <=25 | I |
| 0x70008d400c | writes byte table +0xe64 indexed by x1 when <=25 | I |
| 0x70008d4040 | runs large body only when x0 equals 0x13e | I |
| 0x70008d4754 | forwards id 0x13e and +0x548 to f_70005e6830 | I |
| 0x70008d479c | maps rating thresholds 0x383 and 0x31f to mode 7 | I |
| 0x70008d4d50 | indexes pointer table +0x7a8/+0x7b8 by x1 and flag x2 | I |
| 0x70008d4d70 | indexes table +0x7a8/+0x7b8 by x1 and flag x3 | I |
| 0x70008d58c0 | destroys string at +0xea8 when flag +0x18 set | I |
| 0x70008d5910 | moves schedule entries with memmove and rebuilds tree | C |
| 0x70008d5c84 | rebuilds tree via f_700184a3f0 and f_700184e424 | I |
| 0x70008d5df0 | returns 0xa5 when mode +0xfb8 equals 1 | I |
| 0x70008d5e8c | maps 0x5f..0x72 through table at +0x134, else 0xaa | I |
| 0x70008d5eb0 | clamps x1 to 0xaa outside range 0xab..0xb5 | I |
| 0x70008d5ec4 | maps x1 through range checks -0x10/-0xb/-0x6 to indices | I |
| 0x70008d68c8 | branches on +0x105c calling DiamondDynasty helper f_70009062fc | C |
| 0x70008d6e1c | combines mode checks +0xfb8 and +0x105c with flag +0xf88 | I |
| 0x70008d6e70 | checks +0xf8c in 3/4 and +0xfa0 equals 5 | I |
| 0x70008d6ed4 | initialises counters at +0x1100..+0x1124 then large body | I |
| 0x70008d7ce0 | erases vector range at +0x558 with memmove, calls f_70008d8c20 | C |
| 0x70008d7e60 | destructor releasing container at +0x558 via f_70015410b4 | I |
| 0x70008d7f40 | tests +0x6a0==1 and +0x6a4==1, returns boolean | I |
| 0x70008d7f60 | walks list at +0xe28 freeing nodes via f_7000011b50 | I |
| 0x70008d8030 | searches list +0xe28 by key +0x1c, returns +0x20 | I |
| 0x70008d80b0 | guarded one-time init at +0xe48 with __cxa_guard_acquire | C |
| 0x70008d81d8 | destructor of string container at +0xe10 | I |
| 0x70008d8228 | destroys container +0x528 then calls delete f_7001541118 | I |
| 0x70008d8288 | deleting destructor calling f_7001541118 on this | I |
| 0x70008d82b0 | sets flag before object, clears +0xf4, frees tree | I |
| 0x70008d84e0 | releases optional string at +0x58 when flag +0x48 set | I |
| 0x70008d85a0 | walks list at [x0] destroying nodes with f_70015410b4 | I |
| 0x70008d8660 | destroys member lists via f_70008d8890 and f_70008d8950 | I |
| 0x70008d8890 | walks list at [x0] freeing nodes via f_70015410b4 | I |
| 0x70008d8950 | walks list at [x0] freeing nodes via f_70015410b4 | I |
| 0x70008d8a10 | walks list at [x0] freeing nodes via f_70015410b4 | I |
| 0x70008d8ad0 | destroys container +0x550 then delete via f_7001541118 | I |
| 0x70008d8b30 | destroys +0x558 container, releases +0x4c0, tails f_70008d8c20 | I |
| 0x70008d8c20 | erases elements at +0x560 with memmove and f_70000e3894 | C |
| 0x70008d8f4c | destructor calling f_70008d8e80 then delete f_7001541118 | I |
| 0x70008d8f78 | recursively frees tree nodes via f_70015410b4 | I |
| 0x70008d8fd0 | walks list at [x0] freeing nodes via f_70015410b4 | I |
| 0x70008d9090 | recursively destroys tree, freeing nodes with f_70015410b4 | I |
| 0x70008d90e8 | recursively frees tree nodes via f_70015410b4 | I |
| 0x70008d9140 | recursively frees tree nodes via f_70015410b4 | I |
| 0x70008d9198 | recursively frees tree nodes via f_70015410b4 | I |
| 0x70008d91f0 | recursively frees tree nodes via f_70015410b4 | I |
| 0x70008d9248 | recursively frees tree nodes via f_70015410b4 | I |
| 0x70008d92a0 | recursively frees tree nodes and payload via f_70015410b4 | I |
| 0x70008d9328 | recursively frees tree and releases +0x4c0 via f_700000e650 | I |
| 0x70008d93c0 | vector insert at +0x4c0 using memmove and f_70000e3894 | C |
| 0x70008d9520 | recursively frees nodes with strings and +0x4c0 buffers | I |
| 0x70008d98d0 | erases vector range computed from +0x0 pointers | I |
| 0x70008d9a2c | inserts element with memmove, destroying old strings | C |
| 0x70008d9b80 | grows vector using 0xcccc pattern then calls f_70008d9cfc | I |
| 0x70008d9cfc | copies element into new buffer with memmove | C |
| 0x70008d9e60 | rebuilds vector via f_70008da110 and f_70008d9cfc | I |
| 0x70008da110 | destroys vector elements and releases +0x4c0 | I |
| 0x70008da200 | constructs object using universalProfile helper f_7000a23bcc | C |
| 0x70008da638 | zeroes dword in 2x6 table at +0x204 indexed x1,x2 | I |
| 0x70008da660 | vector rebuild with memmove and f_70008d950c | C |
| 0x70008db68c | returns table dword +0x204 for x1<=1, x2<=5 | I |
| 0x70008db6c0 | vtable slot 0 teardown of trees via f_70008e4f68 | I |
| 0x70008dbe24 | destructor releasing string at +0xfe0 via f_70015410b4 | I |
| 0x70008dbe74 | unlinks owned pointer then calls f_70015410b4 on owner | I |
| 0x70008dbeb0 | releases pointer from owner at +0x958 then deletes | I |
| 0x70008dbf40 | builds string at +0x400 with strlen and memmove | C |
| 0x70008dc038 | forwards field at +0x926 to f_70008e52b0 then f_70000e3b50 | I |
| 0x70008dc084 | builds string object via f_70008e6220 and f_70000e3b50 | I |
| 0x70008dc3b0 | loads draft_list XML path with type 0xe via f_70008e6220 | I |
| 0x70008dc460 | vtable slot 3 sets state +0xc4=3 and calls f_7000a265d0 | I |
| 0x70008dc768 | stores two dwords at +0x510/+0x514, returns +0x198 object | I |
| 0x70008dc794 | vtable slot 4 sets state 1, clears +0x419, calls f_7000a5ec20 | I |
| 0x70008dc830 | destroys list at +0x90..+0x98 via f_70008e6330 | I |
| 0x70008dca00 | resets list at +0x90 with f_70008e6330 and f_70008e6440 | I |
| 0x70008dcb80 | allocates 0x28 bytes and initialises list at +0x78 | I |
| 0x70008dcc78 | finds node in list +0x78..+0x80 via f_70004c8040 | I |
| 0x70008dcd5c | frees trees at +0x30 and +0x48 via f_70008e590c | I |
| 0x70008dcdf0 | iterates list +0x90..+0x98 calling f_7000a136b0, returns 1 | I |
| 0x70008df140 | type-dispatch on 0x7c02, reports STRING/VOID error f_70008df420 | C |
| 0x70008e04b0 | virtual call slot +0x10 on object from +0xa98/+0x198 | I |
| 0x70008e0510 | global accessor resolving singleton via +0xa98 then +0x198 | I |
| 0x70008e1574 | inserts string element with memmove, tails f_70008e16f0 | C |
| 0x70008e16f0 | tests field at +0xd0/+0x198 non-zero through vtable | I |
| 0x70008e1738 | walks container +0xd0 and calls f_70008c9788 | I |
| 0x70008e1848 | resolves +0xa98 object and calls f_70008c9788 | I |
| 0x70008e18f8 | tests +0x1c4 nonzero or +0x1c0 nonzero via +0xa98 | I |
| 0x70008e1930 | tests object at +0xfd0 via f_7000a6d050 | I |
| 0x70008e1974 | compares +0xfd0 object field +0x10, releases strings | I |
| 0x70008e1b3c | queries +0xfd0 object via f_7000a6d050, returns 0 | I |
| 0x70008e1cb0 | tests id field +0x1c4 against 0x2743 via +0xd0 | I |
| 0x70008e1cd4 | tests +0xc8==1 and byte +0x30c nonzero | I |
| 0x70008e1cec | clears +0x1c0/+0x1c8 and sets flag at [obj+0x5f0] | I |
| 0x70008e1d18 | reads settings object +0x698 via f_70008e1ed0 and f_7000a6d050 | I |
| 0x70008e1ed0 | copies +0xfd0 settings struct and frees old strings | C |
| 0x70008e20d4 | tests +0xfd0 object via f_7000a6d050 | I |
| 0x70008e2118 | tests +0xfd0 object via f_7000a6d050 | I |
| 0x70008e215c | maps f_70007a4c40 result to 0x1e or 2 | I |
| 0x70008e219c | tests x1 in set 2,0x1e, returns boolean | I |
| 0x70008e21b0 | stores dword at +0x248 indexed by x1 when <=1 | I |
| 0x70008e21c4 | reads dword at +0x248 indexed by x1 when <=1 | I |
| 0x70008e21e0 | stores dword at +0x250 indexed by x1 when <=1 | I |
| 0x70008e21f4 | reads dword at +0x250 indexed by x1 when <=1 | I |
| 0x70008e2210 | builds vector at +0xda0 via f_700181c83c and f_70008e54a0 | I |
| 0x70008e2a14 | guarded lazy init of global at +0x970 | C |
| 0x70008e2abc | guarded lazy init of global at +0x978 | C |
| 0x70008e2b64 | checks byte +0x1a8 of f_70009b6a1c result | I |
| 0x70008e2b88 | forwards buffer +0x458 to f_7000a65bd8 XML size cap | C |
| 0x70008e2bc8 | appends string at +0x458 using memmove | C |
| 0x70008e2c80 | destroys vector +0x478..+0x480 via f_70008e6624 | I |
| 0x70008e2db0 | formats string with snprintf then appends via memmove | C |
| 0x70008e2f40 | resets vector end +0x478 from +0x470, returns +0x514 | I |
| 0x70008e2f60 | walks container +0x518..+0x520 performing 379 ops | I |
| 0x70008e3650 | builds element with constant 0x38e3 and f_70008e6650 | I |
| 0x70008e3958 | destructor releasing string at +0x40 via f_70015410b4 | I |
| 0x70008e39b0 | destructor of container owning pool at +0x5f8 | I |
| 0x70008e3a80 | allocates 0x2000-byte buffer, strcpy and strcat, frees | C |
| 0x70008e3bd0 | copies string with memcpy and calls f_70008e5100 | C |
| 0x70008e3dc0 | concatenates strings with strncpy/strcat then f_70008e3a80 | C |
| 0x70008e4068 | stores 24-byte struct at +0x488, calls player.set_player_settings | C |
| 0x70008e40a4 | reads and clears flag byte at +0x568 | I |
| 0x70008e40b4 | reads pointer table +0x4d0 indexed by x1 when <=6 | I |
| 0x70008e40d0 | checks handles +0x630/+0x640 and returns dword +0x20 | I |
| 0x70008e412c | deletes buffer at +0x4c0 and clears +0x4c8 | I |
| 0x70008e4170 | virtual call slot +0x10 on singleton from +0xa98 | I |
| 0x70008e41d0 | virtual call slot +0x10 on singleton from +0xa98 | I |
| 0x70008e4230 | virtual call slot +0x10 on singleton from +0xa98 | I |
| 0x70008e4290 | virtual dispatch then tails f_70004b9754 with ids 7,8 | I |
| 0x70008e45a0 | initialises +0x670 block, registers menu id 9 | I |
| 0x70008e4640 | initialises +0x6f0 block, registers menu id 10 | I |
| 0x70008e46e0 | initialises +0x770 block, registers menu id 11 | I |
| 0x70008e4780 | initialises +0x7f0 block, registers menu id 12 | I |
| 0x70008e4820 | initialises +0x870 block, registers menu id 13 | I |
| 0x70008e48c0 | initialises +0x8f0 block with id 0x28, tails f_70005b19d0 | I |
| 0x70008e49f4 | deleting destructor calling f_7001541118 on this | I |
| 0x70008e4a18 | destructor walking map at +0x128 with owner pool +0x958 | I |
| 0x70008e4bc0 | destructor calling f_70008e4a18 then delete f_7001541118 | I |
| 0x70008e4bec | destroys container +0x5d0, calls delete f_7001541118 | I |
| 0x70008e4c4c | deleting destructor calling f_7001541118 on this | I |
| 0x70008e4c70 | walks range x1..x2 freeing nodes via f_7000011b50 | I |
| 0x70008e4da0 | finds tree node by key +0x1c, stores result to x2 | I |
| 0x70008e4f68 | recursively frees tree nodes via f_70015410b4 | I |
| 0x70008e4fc0 | destructor releasing container with pool +0x5f8 then delete | I |
| 0x70008e5098 | destroys container +0x600 then delete f_7001541118 | I |
| 0x70008e5100 | grows string buffer with operator new[], strcpy, free | C |
| 0x70008e52b0 | lookup by memcmp over string keys, erases with memmove | C |
| 0x70008e54a0 | resizes vector with memset then calls f_70008e5618 | C |
| 0x70008e5630 | resizes vector counted by shift of 2, calls f_70008e5760 | C |
| 0x70008e5780 | shrinks vector using memmove then destroys emptied slots | C |
| 0x70008e590c | recursively frees tree nodes and payload via f_70015410b4 | I |
| 0x70008e59a8 | recursively frees tree nodes via f_70015410b4 | I |
| 0x70008e5a20 | recursively frees tree nodes via f_70015410b4 | I |
| 0x70008e5a78 | recursively frees tree nodes via f_70015410b4 | I |
| 0x70008e5ad0 | finds element via f_70008e5d50, frees list via f_70008e590c | I |
| 0x70008e5d50 | compares keys with memcmp then frees nodes f_7000011b50 | C |
| 0x70008e6050 | copies vector elements at +0x0..+0x10 and tails f_70008e6220 | I |
| 0x70008e6220 | compares a key with memcmp, checks count at +0x8 | I |
| 0x70008e6330 | compares key bytes with memcmp, reads count +0x8 | I |
| 0x70008e6440 | copies string elements with memmove, tails f_70008e6638 | I |
| 0x70008e6650 | copies vector storage with memmove then tails f_70008e67d0 | I |
| 0x70008e67d0 | guards x3, copies strings, tails f_70008e6944 | I |
| 0x70008e6960 | rebuilds vector fields then tails f_70008e6e64 | I |
| 0x70008e6e78 | if flag +0x8 and pointer +0x18 set, calls f_70015410b4 | I |
| 0x70008e6eb8 | zeroes fields from +0x0 through +0x68 | I |
| 0x70008e6ee0 | compares doubles at +0x58, loops calling f_70008e6e78 | I |
| 0x70008e7150 | vtable slot 0: installs vtable from +0x568, inits fields | I |
| 0x70008e7670 | large initialiser touching +0x760 with strlen and name helpers | I |
| 0x70008e899c | tests flag +0x60 and pointer +0x70, calls f_70015410b4 | I |
| 0x70008e8a80 | tests flag +0x80 and pointer +0x90, tails f_7000a65200 | I |
| 0x70008e8d84 | checks pointer [x1] then calls f_70018450e8 allocator | I |
| 0x70008e8e78 | dispatches virtual slot on +0x948 then stores replacement | I |
| 0x70008e8ed4 | calls f_70009f3498 on +0x948 then rechecks pointer | I |
| 0x70008e8f18 | tails f_70009f33c8 with pointer at +0x948 | I |
| 0x70008e8f28 | tails f_70009f2ea0(pointer+0x948, 0) | I |
| 0x70008e8f3c | reads byte at +0x680 and returns 5 or 6 | I |
| 0x70008e8f70 | tails f_70009f3500 on +0x948, else returns 1 | I |
| 0x70008e8f90 | iterates vector at +0x0 calling f_70008e90b8 | I |
| 0x70008e90b8 | appends string elements to a vector, tails f_70008e9380 | I |
| 0x70008e93a0 | iterates entries with constant 0xca1b calling f_70008e9508 | I |
| 0x70008e9508 | copies elements then tails f_70008e9764 | I |
| 0x70008e9780 | copies and rebuilds entries then tails f_70008e99f0 | I |
| 0x70008e9a10 | iterates entries with constant 0x6db7 calling f_70008e9b78 | I |
| 0x70008e9b78 | copies elements calling f_70008e9d50 | I |
| 0x70008e9d50 | guards x3, copies elements, tails f_70008e9e9c | I |
| 0x70008e9eb0 | resets league news/chat state at +0x658, calls f_70008ea000 | I |
| 0x70008ea000 | stores +0x6f8 into +0x700, frees tree via f_70008f1284 | I |
| 0x70008ea670 | vtable slot 0: installs vtable +0x588, frees tree lists | I |
| 0x70008ea890 | calls f_70008f1090 then walks list at +0x28 | I |
| 0x70008eaa24 | writes +0x660/+0x668 pair and vtable+0x438 into x8 | I |
| 0x70008eaa44 | stores 16-byte result of f_7001538964 at +0x660 | I |
| 0x70008eaa84 | copies 16 bytes from [x1+0x8] into +0x660 | I |
| 0x70008ec910 | scans entries at +0x6c0 with f_700181a6bc, tails f_7001539cc0 | I |
| 0x70008ed2d8 | reads +0x694 and +0x1a0 to compute a count | I |
| 0x70008ed700 | tree lookup on a key walking nodes +0x28 and +0x30 | I |
| 0x70008edb70 | map lookup by key through node +0x28 | I |
| 0x70008edfb0 | converts a pushed message with f_70009b6a1c, calls f_700153b110 | I |
| 0x70008ee304 | erases a string range with memmove | I |
| 0x70008ee5f0 | builds chat strings with strlen and memmove | I |
| 0x70008eeea8 | tests flag +0x80 and pointer +0x90, calls f_70015410b4 | I |
| 0x70008eef8c | switches on +0x794 building news chat strings | I |
| 0x70008eff78 | formats date via f_70008ef8b8 and appends the string | I |
| 0x70008f0234 | checks index against 0x19 then formats a date string | I |
| 0x70008f05bc | switches on +0x794 values 0/1/2 then calls f_700047a8fc | I |
| 0x70008f0da4 | copies a 16-byte pair then tails f_70008f1090 | I |
| 0x70008f1090 | hashes with magic constants 0x4ec5/0xc4ec/0xec4e, calls f_70008eeea8 | I |
| 0x70008f1284 | recursively walks tree children at +0x0 and +0x8 | I |
| 0x70008f12dc | recursive tree teardown over children +0x0 and +0x8 | I |
| 0x70008f1350 | walks 0x20-stride records from +0x20 via f_70008f18e0 | I |
| 0x70008f18e0 | iterates 0x18-stride records copying with memmove | I |
| 0x70008f1a70 | compares two pointer ranges and returns a boolean | I |
| 0x70008f1ce0 | rebuilds league state calling f_70017c2350 and f_70017c24a4 | I |
| 0x70008f1f60 | vtable slot 0: installs vtable +0x570, destroys +0x658 object | I |
| 0x70008f2010 | virtual call on +0x658 object then frees it | I |
| 0x70008f2070 | allocates 0x68 bytes, stores at +0x658, sets +0x6b8 | I |
| 0x70008f20ac | tails f_70009f7198 with the object at +0x658 | I |
| 0x70008f20bc | tails f_70009f5efc with the object at +0x658 | I |
| 0x70008f20cc | tails f_70009f67f8(obj+0x658, 1) | I |
| 0x70008f20e0 | tails f_70009f6808(obj+0x658, 1) | I |
| 0x70008f20f4 | calls f_70009f6870 and returns its flag | I |
| 0x70008f2124 | tails f_70009f6910 with the object at +0x658 | I |
| 0x70008f2134 | tests bytes +0x6b8/+0x6b9 and stores 0x100 at +0x6b8 | I |
| 0x70008f2174 | calls f_70009f6a00 then f_70009f67f8 on +0x658 | I |
| 0x70008f21cc | tails f_70009f6774 with the object at +0x658 | I |
| 0x70008f21dc | tails f_70009f6d90 with the object at +0x658 | I |
| 0x70008f21ec | sets byte +0x62 of the object at +0x658 | I |
| 0x70008f2200 | tests byte +0x62 of the +0x658 object | I |
| 0x70008f2220 | tails f_70009f6990 with the object at +0x658 | I |
| 0x70008f2230 | tests byte +0x65 of the +0x658 object | I |
| 0x70008f2250 | stores byte x1 at +0x65 of the +0x658 object | I |
| 0x70008f2264 | tests byte +0x63 of the +0x658 object | I |
| 0x70008f2284 | virtual call on the +0x658 object | I |
| 0x70008f22b8 | tails f_70009f6e00 on +0x658, else returns 10 | I |
| 0x70008f22cc | stores six ints at +0x7c0 through +0x7d4 | I |
| 0x70008f2564 | copies 0x100 bytes to +0x6c0 and sets flags | I |
| 0x70008f2598 | stores two ints at +0x688 and +0x68c | I |
| 0x70008f25b0 | looks up a record, memsets it, calls f_70009ef0b8 | I |
| 0x70008f2788 | tails f_700076d2e0 with ints +0x884 and +0x888 | I |
| 0x70008f2870 | resets mode state, memsets +0x788, clears +0xaa0 | I |
| 0x70008f2930 | vtable slot 0: installs vtable +0x5a0 then runs teardown | I |
| 0x70008f3054 | bounds-checks index 0x1f and zeroes +0x688[index] | I |
| 0x70008f3068 | zeroes +0x708[index] and clears the string at +0xa88 | I |
| 0x70008f30a4 | returns dword +0x688[index] bounded by 0x1f | I |
| 0x70008f30bc | returns dword +0x708[index] bounded by 0x1f | I |
| 0x70008f30d4 | clears 0x18-stride record +0x788[index] | I |
| 0x70008f30f8 | flag-tests +0xa88 then copies, tails f_70008f31a8 | I |
| 0x70008f31b4 | installs vtable pointer taken from +0x300 | I |
| 0x70008f321c | installs vtable +0x628 then tails f_70008f9b90 | I |
| 0x70008f3420 | vtable slot 0: locks +0x8, tears down, redispatches | I |
| 0x70008f36a0 | installs vtable +0x6f8 and calls f_70008f59ac | I |
| 0x70008f37c0 | constructor: vtable +0x210, calls f_70008f5de8 and f_70008f3954 | I |
| 0x70008f3854 | copies 16 bytes to +0x158, calls f_70008f5f60 | I |
| 0x70008f3954 | clears +0x1c/+0x20/+0x1f8 and starts the session | I |
| 0x70008f3b58 | under lock stores a vtable byte at +0x1f | I |
| 0x70008f3bbc | checks byte +0x21 then fetches roster players | I |
| 0x70008f40b0 | calls f_7001545a10 then socket helper f_7001545aa0 on +0x30 | I |
| 0x70008f48dc | copies header field then calls f_70008f6648 and f_70008f6810 | I |
| 0x70008f4ad0 | vtable slot 7: destroys via f_70008f49ec, frees pointer +0x40 | I |
| 0x70008f4f50 | checks record flag and processes roster add | I |
| 0x70008f5034 | htons/ntohs port conversion building a socket address | C |
| 0x70008f52ec | locks, releases +0x40, tails f_70008f536c | I |
| 0x70008f536c | htons port then sends via socket helpers | C |
| 0x70008f548c | returns +0x58 object when its type +0x8 equals 2 | I |
| 0x70008f54ac | returns the pointer object+0xa0 | I |
| 0x70008f54b4 | tests pointer +0x48 and dword +0x180 equals 1 | I |
| 0x70008f54d4 | returns dword +0x8 of the object at +0x58 | I |
| 0x70008f54ec | tests +0x58 object type +0x8 equals 2 | I |
| 0x70008f56d0 | constructor installs vtable +0x210 and calls f_70008f5de8 | I |
| 0x70008f5720 | destructor thunk calling f_7001541118 | I |
| 0x70008f5744 | destructor thunk calling f_7001541118 | I |
| 0x70008f5988 | destructor thunk calling f_7001541118 | I |
| 0x70008f59ac | vtable slot 0: installs vtable +0x710 and tears down fields | I |
| 0x70008f5de8 | installs vtable +0x718, reads +0x78 and +0x958 | I |
| 0x70008f5ea0 | reads pointer chain [x0] then stores it at sp+0x18 | I |
| 0x70008f5f60 | erases and compacts vector elements via f_70008f61f0 | I |
| 0x70008f61f0 | compares begin/end pointers at +0x0 and +0x8 | I |
| 0x70008f62cc | appends a string element and tails f_70008f6404 | I |
| 0x70008f6418 | vtable slot 1 destructor thunk calling f_7001541118 | I |
| 0x70008f6648 | copies 16 bytes and a string field with memcpy | I |
| 0x70008f6810 | copies vector range then tails f_70008e6624 | I |
| 0x70008f69a0 | dispatches to f_70008f6c50 and f_70008f8d6c | I |
| 0x70008f6c50 | deserialises fields via f_70008f6f08 through f_70008f874c | I |
| 0x70008f6f08 | installs vtable +0x738 and copies a large field | I |
| 0x70008f7a44 | installs vtable +0x740, copies data, tails f_70008f7e54 | I |
| 0x70008f7e54 | installs vtable +0x748 and deserialises, tails f_70008f874c | I |
| 0x70008f874c | installs vtable +0x750 and tails f_70008f897c | I |
| 0x70008f897c | copies 0x164 bytes and tails f_70008f8b6c | I |
| 0x70008f8b80 | installs vtable +0x760 and calls f_70008f8d6c | I |
| 0x70008f8d6c | copies fields +0x10..+0x38 and calls f_70008f9114 | I |
| 0x70008f9114 | assigns strings at +0x8 and +0x20, stores +0x350 | I |
| 0x70008f9364 | copies 16-byte pairs then tails f_70008f97e4 | I |
| 0x70008f97f8 | vtable slot 1: installs two vtables from +0x700 and +0x210 | I |
| 0x70008f99a0 | iterates vector +0x0..+0x10 freeing elements | I |
| 0x70008f9b90 | compares +0x8 pointer with x1, else uses +0x4f0 | I |
| 0x70008f9c50 | memsets a temp record and calls f_70008f9e24 | I |
| 0x70008f9e24 | copies the key at [x1] and memmoves its payload | I |
| 0x70008f9ff0 | looks up an entry by key at +0x10 | I |
| 0x70008fa714 | reads singleton via f_70008e0510 plus +0xc00 subtree | I |
| 0x70008fac0c | installs vtable +0x740 and clears +0x98 | I |
| 0x70008fac54 | vtable slot 1 destructor: calls f_70008fac50 then frees this | I |
| 0x70008fac78 | large handler storing an int arg, calls f_7000df0aa0 | I |
| 0x70008fff54 | frees pointer +0x270 and resets with f_70015411d0 | I |

</details>
<details>
<summary>0x7000900000 – 0x700093ffff · 244 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000901aa0 | updates party state via f_70009b5754 and f_70009b5d1c | I |
| 0x7000901e18 | reads dword +0x58cc behind the pointer at +0xcb0 | I |
| 0x7000901f34 | looks up id 0xd06 in the map at +0x6c0 | I |
| 0x7000901f5c | stores the lookup result at +0xa00 of the singleton | I |
| 0x7000901f84 | returns true when both singleton lookups are non-null | I |
| 0x7000901fb8 | cycles index +0x100 upward on right-stick input | C |
| 0x7000901ffc | cycles index +0x100 downward on left-stick input | C |
| 0x7000902044 | copies dword +0x710 from the singleton into +0x100 | I |
| 0x7000902070 | builds text via f_700181ab84 and calls f_7000735980 | I |
| 0x70009020fc | checks pointer +0x318 then calls f_7000a32440 | I |
| 0x7000902140 | returns true when both session lookups succeed | I |
| 0x7000902184 | on a ready session logs and calls f_700090efc0 | I |
| 0x7000902544 | parses an argv string into arguments, calls f_7000defed8 | I |
| 0x7000902aec | converts argv[0] with atoi and calls f_7000a56dd4 | I |
| 0x7000902fdc | atoi on argv then calls f_70008c9d40 | I |
| 0x7000903028 | atoi of argv[0] then a singleton lookup | I |
| 0x7000903068 | reads byte +0xef0 from the singleton and applies it | I |
| 0x7000903260 | tails f_70008c9788 with the singleton | I |
| 0x7000903488 | checks a flag via f_70005398c0 then calls f_70008c9d70 | I |
| 0x7000903a88 | resets sub-mode via f_70008c9d70 and clears +0x29 | I |
| 0x7000903ad0 | returns the +0xf58 pointer from the singleton, else 0 | I |
| 0x7000903b0c | returns constant zero | I |
| 0x7000903b14 | reads the +0xf58 pointer from the singleton after checks | I |
| 0x7000903b60 | atoi argv[0] and pass it to the singleton | I |
| 0x7000903bbc | refreshes the lineup via f_700090e400 and f_70008cf4d0 | I |
| 0x7000903df0 | atoi argv then calls f_70009d5320 and f_70009322c0 | I |
| 0x7000903f10 | tests pointer +0xfd0 and its +0xd8 field | I |
| 0x7000904088 | dispatches on the +0xfd0 object via f_7000a6d050 | I |
| 0x7000904204 | reads dword +0x24 of the object at +0xfd0 | I |
| 0x7000904238 | compares +0x250 of the +0xfd0 object, tails f_700090e0e0 | I |
| 0x700090427c | checks the argv pointer and singleton, returns 0 | I |
| 0x70009042c0 | returns dword +0x1134 from the singleton | I |
| 0x70009042ec | returns dword +0x1138 from the singleton | I |
| 0x700090448c | atoi on argv when argc exceeds one | I |
| 0x70009044fc | atoi argv[0] and compare the result with 1 | I |
| 0x7000904538 | reads 16 bits via f_70008bb110 and stores byte +0xf90 | I |
| 0x7000904588 | stores byte +0x150 as a dword at singleton+0xeb0 | I |
| 0x70009045b4 | compares dword +0xf8c with 3 and updates it | I |
| 0x7000904658 | returns byte +0xf88 from the singleton | I |
| 0x7000904670 | passes byte +0xf94 with id 9 to f_7001824c18 | I |
| 0x7000904694 | allocates a list entry when +0x330/+0x338 list empty | I |
| 0x7000904708 | allocates a list entry when +0x330/+0x338 list empty | I |
| 0x700090477c | allocates a list entry when +0x330/+0x338 list empty | I |
| 0x70009047f0 | allocates a list entry when +0x330/+0x338 list empty | I |
| 0x7000904864 | allocates a list entry when +0x330/+0x338 list empty | I |
| 0x70009048d8 | allocates a list entry when +0x330/+0x338 list empty | I |
| 0x700090494c | allocates and pushes an entry onto the list at +0x330 | I |
| 0x70009049e0 | parses an argv string, calls f_70009b69f8 and f_70004a87e0 | I |
| 0x7000904c20 | converts an arg string and calls f_70009b69f8 | I |
| 0x7000904e50 | builds an entry from argv, calls f_70004a87e0 | I |
| 0x7000905120 | reads record +0xa8 and calls f_700094b834/f_700094ac60 | I |
| 0x7000905260 | returns a computed value from record +0xa8 via f_700094b834 | I |
| 0x7000905404 | queries a stat record via f_700094b840 and f_700094b884 | I |
| 0x70009054f0 | queries the +0xa8 record via f_700094b84c | I |
| 0x70009056f4 | gets manager, tests +0xa8, then dispatches async refresh | I |
| 0x7000905ab0 | tests manager +0xa8 then calls async state helpers | I |
| 0x7000905b28 | returns +0x2b8 when +0x330 differs from +0x338 | I |
| 0x7000905b58 | forwards to the pool_refresh_time updater and returns 0 | C |
| 0x7000905b70 | forwards to the No Opponent check and returns 0 | C |
| 0x7000905b88 | tests manager +0xa0, reads +0x64, runs async series | I |
| 0x7000905bf4 | tests manager +0xa0 and word +0x238 before async series | I |
| 0x7000905c5c | parses a number with strtol and stores it via f_7000949b94 | I |
| 0x7000905ce8 | strtol wrapper returning 0 when the string pointer is null | I |
| 0x7000905d28 | tests manager +0xa8 then calls three async helpers | I |
| 0x7000905d74 | stores a string under onboarding_phase using strlen and memmove | C |
| 0x7000905f34 | returns 0 and does nothing else | H |
| 0x7000905f3c | calls f_70009b6a1c and dispatches virtual slot +0xb8 | I |
| 0x700090608c | calls f_70008e0510 again when the first result is non-null | I |
| 0x70009060ac | returns 0 and does nothing else | H |
| 0x70009060b4 | zeroes +0xb8/+0xc8/+0xd8 and builds the lineup object | I |
| 0x70009061a8 | sets vtable from +0x830 and releases the +0x230 subobject | I |
| 0x70009062d8 | deleting destructor: runs f_70009061a8 then frees | I |
| 0x7000907dc0 | fetches game state and forwards arguments to f_700090cb70 | I |
| 0x7000907f10 | locks the mutex, writes a byte, calls f_700090cdc0 | I |
| 0x70009080e0 | grows a vector with operator new, copy and free | I |
| 0x70009081f0 | vector growth calling operator new, vector helper and throw helper | I |
| 0x700090be24 | copies a flagged record, zeroing +0x0 when bit 0 clears | I |
| 0x700090bf38 | fetches state and parses the +0xf60 sub-block via f_700090bfb0 | I |
| 0x700090bfb0 | walks the +0x0 list inserting strings into a sorted map | I |
| 0x700090c7c0 | atoi-parses a number and builds a two-character key string | I |
| 0x700090c974 | maps an index 0..5 through a 32-bit table at +0x2d4 | I |
| 0x700090c990 | resolves the +0xdc0 object and formats it via f_70018450e8 | I |
| 0x700090cb70 | reads the structure at +0x8 then appends its entries | I |
| 0x700090cdc0 | reads counters at +0x8 then a 790-op rebuild loop | I |
| 0x700090dc58 | resets the intrusive list at +0x108, freeing +0x110 | I |
| 0x700090dc90 | composes a player_id value and calls f_70005398c0 | I |
| 0x700090dd80 | calls f_70008c9788 then runs a long state branch chain | I |
| 0x700090e400 | fetches state and formats records via f_70018450e8 and f_700184aca0 | I |
| 0x700090e5c4 | validates lineup players and logs the invalid-player message | C |
| 0x700090e66c | reads the rating at +0xc00+0x8, compares to 1 | I |
| 0x700090e85c | large handler calling f_7001824b74 and the f_7001838b6c helpers | I |
| 0x700090fb34 | forwards the manager's +0xa8 object to f_700094b824 | I |
| 0x700090fb5c | forwards the manager's +0xa8 object to f_700094b834 | I |
| 0x700090fb74 | clears a byte in a small table indexed by the low byte | I |
| 0x7000912a20 | tests +0x130 then copies a string and calls f_7000a1bbb4 | I |
| 0x7000912b50 | sets vtable from +0x808 and walks the +0x60 list | I |
| 0x7000912cd0 | compares two pointers then rewrites the range via f_7000912e00 | I |
| 0x7000912e00 | compares the range end +0x8 and the +0x1c key, then reallocates | I |
| 0x7000912ff4 | tears down a vector with two f_7001541118 calls | I |
| 0x70009131b4 | allocates a task object and posts it via f_70009321b0 | I |
| 0x70009133d0 | constructs at +0x18 from the +0x8a8 and +0xff8 sources | I |
| 0x7000913540 | builds a string vector from +0x718 and tails f_70009137e0 | I |
| 0x70009137f4 | sets vtable from +0x8c8 then frees two subobjects | I |
| 0x7000913830 | builds a notification from manager +0xa8 and frees it | I |
| 0x7000913a78 | recursively walks a binary tree, calling f_70015410b4 per node | I |
| 0x70009145e4 | allocates 0x20 bytes and sets vtable from +0xb50 | I |
| 0x7000914668 | frees two subobjects then tears down the +0x4c0 member | I |
| 0x70009146a0 | reallocates vector storage between +0x0 and +0x10, moving elements | I |
| 0x7000914854 | vector destructor: two f_7001541118 calls | I |
| 0x7000914918 | initialises a flag object with vtable +0x4b8, +0x8=1 | I |
| 0x7000914940 | hex-encodes state with the 0123456789abcdef table | C |
| 0x7000914e48 | sets vtable +0xc8 then logs the arena sub-mode transition | C |
| 0x7000914e80 | creates a sub-mode task object and zeroes state +0xeec | I |
| 0x7000915210 | posts a sub-mode 2 task, logging the arena transition | I |
| 0x7000915ccc | logs and posts a sub-mode 0xb task via f_70009321b0 | I |
| 0x7000916030 | sets vtable +0xf0 then logs the casual-coop sub-mode transition | C |
| 0x7000916068 | logs sub-mode 0xc and posts a task object | I |
| 0x7000916220 | sets vtable +0xd60 then logs the sub-mode 3 transition | C |
| 0x7000916248 | builds a sub-mode task at +0x2b8, zeroes +0xeec | I |
| 0x7000916ca4 | initialises a struct: vtable +0x100, fields +0x10/+0x11/+0x14 | I |
| 0x7000916cc8 | initialises a struct with fields at +0x10/+0x11/+0x14 | I |
| 0x7000916cec | destructor: vtable +0x100, releases +0x20, clears +0x28 | I |
| 0x7000916d38 | deleting destructor: runs f_7000916cec then frees | I |
| 0x700091827c | init helper: vtable +0xe40 and clears +0x10 | I |
| 0x7000919978 | sets vtable from +0xf20 then tails f_70009b5590 | I |
| 0x7000919d00 | drives the DiamondDynasty sequence: transition then f_7000907f10 | C |
| 0x700091ace4 | reads the +0x678 table and formats through f_700181c83c | I |
| 0x700091aec8 | initialises +0x8/+0x10/+0x18 then tails f_70009b55d0 | I |
| 0x700091bbe8 | destructor: vtable from +0x160, f_70009b55d0, then frees | I |
| 0x700091c0f8 | sets +0x8=1 and +0xc=id, copies the challenge list | I |
| 0x700091c1d0 | copies the challenge-list container and sets the +0x8 flag | I |
| 0x700091c530 | grows a vector from +0x10 then chains to f_700091c71c | I |
| 0x700091c71c | appends an entry from the +0x2c0/+0x2c8 range | I |
| 0x700091c854 | builds a challenge entry with vtable +0x910 and status +0xfc | I |
| 0x700091c8cc | builds the +0x910 challenge entry after f_700091c1d0 | I |
| 0x700091c9bc | constructs a task at +0x2b8 and posts via f_70009321b0 | I |
| 0x700091d098 | allocates an 8-byte task and posts it | I |
| 0x700091d2b8 | destructor: vtable +0x270, frees the +0x8 object | I |
| 0x700091d3e0 | init: vtable +0xa80 with fields +0x10 and +0x18 | I |
| 0x700091d3fc | destructor: vtable +0x278, f_70009b8e28, clears +0x8 | I |
| 0x700091d44c | deleting destructor: runs f_700091d3fc then frees | I |
| 0x700091dd60 | assigns the string at +0x10 using strlen | I |
| 0x700091dd94 | assigns the string at +0x28 using strlen | I |
| 0x700091e110 | init: vtable +0xb30 and +0x10=x1 | I |
| 0x700091e128 | destructor: vtable +0x280, f_70009b8e28, clears +0x8 | I |
| 0x700091e178 | deleting destructor: runs f_700091e128 then frees | I |
| 0x700091e448 | builds a key string for the +0x2b8 challenge object | I |
| 0x700091e5ac | init: vtable +0xbe0 and +0x8=0 | I |
| 0x700091e5c4 | reads +0xa48 from the f_70009b7ca8 result | I |
| 0x700091e62c | deleting destructor: runs f_700091e5c4 then frees | I |
| 0x700091e7e0 | reads +0xa48 and dispatches its virtual slot +0x8 | I |
| 0x700091ea14 | init: vtable +0xc50 and +0x8=0 | I |
| 0x700091ea2c | destructor: vtable +0xc50 then f_70009b7dec | I |
| 0x700091ea9c | deleting destructor: runs f_700091ea2c then frees | I |
| 0x700091ec34 | reads +0xa48 and stores its virtual +0x8 result | I |
| 0x700091ec80 | formats the +0x2b8 challenge name into the entry | I |
| 0x700091ede4 | init: vtable +0x2d8, zero +0x8, tail f_70009b5590 | I |
| 0x700091ee20 | destructor: frees the +0x30 vector, vtable +0x2d8 | I |
| 0x700091ee68 | deleting destructor: runs f_700091ee20 then frees | I |
| 0x700091ef8c | tests f_70009b5764 then builds entries via f_7000927660 | I |
| 0x700091f468 | init: vtable +0xd30 and clears +0x10 | I |
| 0x700091f480 | sets vtable +0xda0, reads +0x530, returns 1 | I |
| 0x700091f9a0 | collects results from the four f_7000a5ad getters | I |
| 0x7000920000 | writes 0 to two output words then queries match objects | I |
| 0x7000920210 | collects results and appends them through f_7000927070 | I |
| 0x70009209e0 | queries the manager and two match objects, returns 1 | I |
| 0x7000920dc0 | init helper: vtable +0x318, stores x2 at +0xc8 | I |
| 0x7000920e00 | copies the game_option.view string into the +0x320 object | C |
| 0x7000922610 | matches a 16-bit id against +0x30, +0x32 and +0xe0 | I |
| 0x7000922900 | init: vtable +0xef0 with bytes at +0x8/+0x9 | I |
| 0x7000922928 | deleting destructor: runs f_7000922924 then frees | I |
| 0x70009230c4 | clears a record and stores a field at +0x28 | I |
| 0x70009230e0 | initialises the option record, clears +0x50, calls f_7000927d30 | I |
| 0x7000923280 | destructor: vtable +0x340, releases the +0x68 subobject | I |
| 0x7000923450 | deleting destructor: runs f_7000923280 then frees | I |
| 0x7000923bbc | counts the +0x70 list and logs the co-op matchmaking session | C |
| 0x7000924300 | reads +0x958 and appends the player entry via f_7000928340 | I |
| 0x7000924400 | indexes a 0x30-stride table by id, writes +0x28 | I |
| 0x7000924580 | reads the 0x30-stride player entry and compares +0x28 | I |
| 0x7000924ee8 | init: vtable +0xfd0 and +0x8=x1 | I |
| 0x7000924f00 | sets vtable +0xfd0 then tails f_70009b8e28 | I |
| 0x7000924f14 | deleting destructor: runs f_7000924f00 then frees | I |
| 0x7000925208 | allocates an 8-byte task and posts via f_70009321b0 | I |
| 0x700092533c | spawns work on a new nn::os thread | C |
| 0x7000925518 | init: vtable +0x3e8, clears +0x58/+0x68, allocates | I |
| 0x70009255cc | looks up the +0x400 table entry and calls f_7000925d94 | I |
| 0x7000925630 | destructor: vtable +0x3e8, releases the f_70009b7c94 object | I |
| 0x7000925790 | deleting destructor: runs f_7000925630 then frees | I |
| 0x70009257b4 | copies a name with strncpy and builds the entry | I |
| 0x7000925be0 | zeroes the out flag at x3 then fills the entry | I |
| 0x7000925d94 | copies the +0x38 record into the entry with strncpy | I |
| 0x700092607c | reads the +0x678 table head and calls f_700076cae0 and peers | I |
| 0x70009269c0 | destructor: vtable +0x320, frees the +0x18 object | I |
| 0x7000926bc0 | destructor: vtable +0x200, frees the +0x2b8 vector | I |
| 0x7000926d90 | resizes a vector to x1 entries using memset and reallocation | I |
| 0x7000926f10 | grows the vector for a half-size request using memset | I |
| 0x7000927070 | appends an element to the vector at +0x0, reallocating | I |
| 0x700092733c | destroys the vector at +0x8 then compares the ends | I |
| 0x7000927660 | grows a vector for x4 elements, rejects x4 below 1 | I |
| 0x70009279f4 | vector destructor then begin/end compare | I |
| 0x7000927d30 | rebuilds the record array via the f_70009230c4 clearer | I |
| 0x7000927fe4 | destroys the +0x8 array with two f_7001541118 calls | I |
| 0x7000928230 | equality operator comparing the +0x8 keys | I |
| 0x7000928340 | appends a computed element count to the vector at +0x0 | I |
| 0x70009284bc | destructor: two f_7001541118 then begin/end compare | I |
| 0x7000928580 | constructs a 0x50-byte pool entry with vtables +0xfa8/+0x970 | I |
| 0x70009285b4 | sets vtable +0xb70 then tails f_70009285c8 | I |
| 0x70009287b0 | counts non-null pointers at +0x10 and +0x20 | I |
| 0x7000929064 | copies a 0x30-byte challenge record from x1 into the node | I |
| 0x7000929160 | calls f_70009b8d60 and f_70009f08f0 when non-null | I |
| 0x7000929198 | calls f_70009b8d60 and f_70009f09c0 when non-null | I |
| 0x700092960c | walks the +0x10 list and sends via f_7000aaef24 | I |
| 0x7000929aa8 | sets +0x41 then runs a long friend-info update | I |
| 0x700092ae20 | compares the +0x8 cursor pair and appends via f_700092bc8c | I |
| 0x700092b004 | chat send: sets +0x41 and sends message type 6 | C |
| 0x700092b05c | sends the queued chat message, comparing +0x10 and +0x38 | C |
| 0x700092b17c | chat send type 2: clears +0x41 and sends via +0x38 | C |
| 0x700092b3fc | chat send type 3 with the argument from +0x38 | C |
| 0x700092b498 | replaces the +0x38 chat object, releasing the old one | I |
| 0x700092b580 | tests the +0x10/+0x38 pair before a long state update | I |
| 0x700092bc30 | chat send type 1 through the +0x38 object | C |
| 0x700092bc8c | assigns the string argument using memset and memmove | I |
| 0x700092be1c | string destructor then begin/end compare | I |
| 0x700092bee0 | clears a chat entry (vtable +0x500) and rebuilds it | I |
| 0x700092c010 | destructor: vtable +0x500, frees when +0x108 bit set | I |
| 0x700092c158 | fills the record at +0x58 from the message | I |
| 0x700092cb20 | copies a two-word header and reads the +0x10 flag | I |
| 0x700092cc38 | copies a 0x20-byte record then tails f_700153b110 | I |
| 0x700092cc50 | reads a length-prefixed record and consumes it via f_700092cde8 | I |
| 0x700092cde8 | advances the +0xc read cursor by a bounded byte count | I |
| 0x700092ce50 | decodes an SSO string length and advances the +0xc cursor | I |
| 0x700092d070 | reads the blob length at +0x8 and copies it via f_700092d318 | I |
| 0x700092d318 | copies a fixed blob out, resetting the +0x0 destination | I |
| 0x700092d3d4 | compares 0x10 bytes of two buffers via f_700153520c | I |
| 0x700092d428 | builds a message record and sends via f_700153b110 | I |
| 0x700092d638 | reads a record, clears +0x26, sets up f_700153ac00 | I |
| 0x700092e0c8 | assigns two strings at +0xd8 and +0xf0 | I |
| 0x700092e110 | copies option strings at +0xd8 and +0xf0 | I |
| 0x700092e174 | recursively frees a two-child tree of strings | I |
| 0x700092e1cc | constructs the +0x130 subentry with vtable +0xc28 | I |
| 0x700092e260 | copies game-room option fields from +0x130 through +0x208 | I |
| 0x700092e410 | indexed getter for the 0x18-entry option array at +0x130 | I |
| 0x700092e42c | indexed setter for the option array at +0x130 | I |
| 0x700092e440 | indexed getter for the option array at +0x194 | I |

</details>
