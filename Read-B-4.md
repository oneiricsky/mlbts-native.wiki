_This page is generated from `work/map/index/` (and `work/map/saves/schema.json` for Save schema) by `tools/map_functions_doc.py`, built from the game's own code and saves with `tools/map_roles.py` and `tools/save_schema.py`. Edit the tool, not this page._

Region B, part 4 of 4: **725 functions** read from their own code (145 confirmed by a string or a named callee, 576 inferred from the operations, 4 guesses). These are leads, not verified facts; the audit is on [Read roles](Read-roles).

Rows are in address order and folded in 256 KB bands; open the band you need. The columns are the address, the role in plain words, and the tag that says how the reader justified it.

<details>
<summary>0x7000b80000 – 0x7000bbffff · 214 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000b9330c | branches on editor bytes +0xa71 to +0xa73 and +0xa99 | I |
| 0x7000b93638 | reads 16-bit key via f_70008bb110 then calls f_7000b93170 | I |
| 0x7000b9368c | returns whether byte +0xa9a equals zero | I |
| 0x7000b936a0 | parses atoi argument then calls f_7000b93170 and f_70007adf64 | C |
| 0x7000b937c8 | calls f_70016bee00 and f_70016c23d0 when +0xaa0 object exists | I |
| 0x7000b9384c | if f_70007accbc true, calls f_700076c7e0 with byte +0xa70 | I |
| 0x7000b9389c | calls f_70008d4d70 with byte +0xa70, 0x2710 and 1 | I |
| 0x7000b938d8 | returns zero; empty stub with no operations | H |
| 0x7000b938e0 | calls uniform_batting_gloves helper f_7000b97da0 and returns 0 | C |
| 0x7000b93900 | clears byte +0xa7b and fills +0xa75 with 0x01010101 | I |
| 0x7000b93968 | constructor: vtable base+0xf78, memset, fills +0x798, calls f_70016aa518 | I |
| 0x7000b93ae0 | destructor: releases list at +0x780, tail base dtor | I |
| 0x7000b93bac | deleting destructor: calls f_7000b93ae0 then frees object | C |
| 0x7000b94f94 | switches on x1 up to 0x13 via table +0xd60, stores +0x708 | I |
| 0x7000b96940 | updates color when +0xe0 differs, calls f_70012fbc20 and f_700169ead8 | I |
| 0x7000b96a98 | initializes color fields at +0xab0 and +0xac8 with 0xff | I |
| 0x7000b96c30 | validates color editor state at +0xa0, calls f_70012fcae4 | I |
| 0x7000b97c90 | reads +0xa0 object and calls f_70007adf64, f_70016bd060 | I |
| 0x7000b9869c | looks up equipment entry via f_70007adf64 then calls f_7000b96940 | I |
| 0x7000b9920c | follows +0x318 of singleton f_70008dc780 into +0x260 | I |
| 0x7000b99534 | resets editor: f_7000b9d2c0 then f_70008dc780 and f_70008e2f4c | I |
| 0x7000b995f4 | returns true when manager +0xfd0 exists and f_70008e0510 nonzero | I |
| 0x7000b99628 | compares f_7001824b74 of 0x13 with 4 | I |
| 0x7000b999dc | sets byte +0xa4 to 1 when f_70008c9788 result equals 4 | I |
| 0x7000b99a1c | tests combined flags at +0xe8/+0xec and +0xfc | I |
| 0x7000b99dac | compares +0xac with +0xb8 and checks pointer +0xd0 | I |
| 0x7000b99e00 | returns whether +0xac is less than +0xb8 | I |
| 0x7000b9a060 | calls UnlimitedRewardsBar helper f_7000b9d42c and sets +0xf8 | C |
| 0x7000b9a1a0 | sets flag +0xf9 and byte +0x30d on singleton f_70008dc780 | I |
| 0x7000b9a1d4 | returns byte +0x2a of object at +0xf58 when present | I |
| 0x7000b9a210 | clears byte +0x30d on singleton f_70008dc780 | I |
| 0x7000b9a230 | stores x8 at +0x15c then calls f_700043d2cc | I |
| 0x7000b9a28c | reads +0x15c, calls f_700043d2b0, writes result back | I |
| 0x7000b9a5d0 | iterates list at +0x118 with end +0x110 calling f_70008c2508 | I |
| 0x7000b9a680 | when +0xf8 set, converts +0xc0 to float and calls f_7000b9dfb8 | I |
| 0x7000b9b0d4 | probes mission id strings at x1+0x986, +0x78c and +0xefc | I |
| 0x7000b9b98c | returns zero; empty stub with no operations | H |
| 0x7000b9b9a0 | handles program advance on list +0x138, sets Param_Chan9FeedbackInvertPhase | C |
| 0x7000b9bd14 | constructor: vtable base+0x5b0, zeroes +0x98, +0xa0, +0xa4, +0x7d | I |
| 0x7000b9bdc0 | destructor: frees list at +0x110/+0x118, calls f_7000b1dc9c | I |
| 0x7000b9bf44 | deleting destructor: calls f_7000b9bdc0 then frees object | C |
| 0x7000b9c3a4 | queries f_70008898c4 then +0xed8 object, calls f_70009b6920 | I |
| 0x7000b9c5ac | builds ol_UniversalProfile_PostGame request via f_7000889b88 | C |
| 0x7000b9d2c0 | resets bytes +0x98/+0x9a, copies +0x240 to +0xa8, dispatches | I |
| 0x7000b9d8f8 | slot 2: operator new plus f_70008a8948 when +0x18 fits | C |
| 0x7000b9e510 | state machine: maps +0xb8 value 1 to 2, tail f_7000b9ece0 | I |
| 0x7000b9e86c | constructor: vtable base+0xaa0, stores double constants at +0x98 | I |
| 0x7000b9e8e4 | destructor: releases +0x128 subobject, tail base dtor f_70007e10f0 | I |
| 0x7000b9e998 | deleting destructor: calls f_7000b9e8e4 then frees object | C |
| 0x7000b9eb40 | slot 7: f_70007df4d0 then f_7000b9c3a4 when f_70008898c4 true | I |
| 0x7000b9ece0 | counts (x118-x110)/8 elements, stores count at +0xb8 | I |
| 0x7000b9edec | reads +0xed8 object, calls f_70009b6920, rejects results below 4 | I |
| 0x7000ba0b38 | reads 16-bit value via f_70008bb110 and inverts zero test | I |
| 0x7000ba0b74 | calls f_7000ba6950 and returns 2 or 0 | I |
| 0x7000ba0b94 | frees +0x21d0 payload buffer, resets via f_7000d74ba4 | C |
| 0x7000ba0c10 | sets byte on +0x348 object then returns 2 or 0 | I |
| 0x7000ba0c40 | stores payload size at +0x21dc and logs Payload size RAW | C |
| 0x7000ba0cf8 | clears +0x21d0 buffer pointer and a trailing byte | C |
| 0x7000ba0d78 | reads 16-bit key via f_70008bb110 and stores it at +0x558 | I |
| 0x7000ba0dc4 | stores atoi of argument at +0x564 | C |
| 0x7000ba0e10 | logs preview download error with index +0x558, moves focus | C |
| 0x7000ba0e90 | drives text-entry state at +0x2160, calls f_7000ba723c | I |
| 0x7000ba103c | formats text with snprintf for entry at +0x2160 | C |
| 0x7000ba1744 | compares +0x548 with +0x1a0 of f_70008dc780 singleton | I |
| 0x7000ba2358 | stores atoi of argument at +0x5d0 | C |
| 0x7000ba2394 | parses atoi and adds it to dword +0x550 | C |
| 0x7000ba2450 | sleeps 500 microseconds per pass while advancing paging at +0x100 | C |
| 0x7000ba2e20 | returns flag from state +0x21f0 while passing x1+0xd2f and 0xd | I |
| 0x7000ba2e64 | sets flag at +0x2291 then tests byte +0x2298 | I |
| 0x7000ba31e0 | sets flag +0x2291 then branches on byte +0x22f8, clears halfword | I |
| 0x7000ba41e4 | stores atoi of argument at +0x544 and clears +0x570 | C |
| 0x7000ba45cc | destructor: frees buffers then tail-calls itself on x0-0x98 | I |
| 0x7000ba4bc0 | deleting destructor: calls f_7000ba45cc then frees object | C |
| 0x7000ba4be4 | deleting destructor for -0x98 subobject: f_7000ba45cc then free | C |
| 0x7000ba4c0c | slot 6 SaveUtil handler: frees +0x21d0 payload, calls f_70004dda60 | C |
| 0x7000ba54d4 | slot 7: resets keyboard state and frees +0x21d0 buffer | C |
| 0x7000ba61f8 | calls f_70018a38a0 then f_70007df500 with stack temp | I |
| 0x7000ba6230 | compares string lengths with strlen and memcmp, logs mismatch | C |
| 0x7000ba6950 | builds StadiumVault payload from +0x21d0 buffer and +0x21dc size | C |
| 0x7000ba6a18 | releases +0x21d0 buffer and rebuilds via f_70016a9f80 | I |
| 0x7000ba723c | finds text input widget, logs failure when not located | C |
| 0x7000ba7468 | second text-input handler, logs failed to locate text input | C |
| 0x7000ba7728 | stores byte x1 at +0x21c6 and sets halfword +0x21c7 | I |
| 0x7000ba7740 | sets bytes at +0x21c4, +0x21c5 and clears +0x21c8 | I |
| 0x7000ba775c | invokes virtual method at vtable+0x8 of object +0x8 | I |
| 0x7000ba7940 | frees +0x21d0 buffer and rebuilds via f_70016a9f80 | I |
| 0x7000ba7c80 | compares string with strlen and memcmp then tail f_7000ba7d00 | C |
| 0x7000ba7d00 | thread-safe static init with __cxa_guard, calls f_70005485d0 | C |
| 0x7000ba7fc4 | computes strlen then tail-calls f_70000e38a8 string helper | C |
| 0x7000ba8734 | slot 2: operator new plus f_70008a8948 when +0x18 fits | C |
| 0x7000ba884c | slot 2: operator new and f_70008a8948 with f_700089c1a0 vtable | C |
| 0x7000ba90c0 | constructor: vtable base+0x2b0, clears +0x98 and +0xa0 | I |
| 0x7000ba90fc | deleting destructor: calls f_7000ba90f8 then frees object | C |
| 0x7000ba998c | reads 16-bit key via f_70008bb110 then calls f_7000c7e004 | I |
| 0x7000ba99e8 | same key read path: f_70008bb110 then f_7000c7e004 with x4=0 | I |
| 0x7000ba9a44 | queries f_700088e520 then runs large f_700089aa98 path | I |
| 0x7000baa918 | returns whether +0xc0 of f_70008dc780 singleton equals 1 | I |
| 0x7000baa940 | sets config values via f_7001824c18 for ids 0x15, 0x37, 0x38 | I |
| 0x7000baa978 | forwards widget at +0x8b8 with index 2 to f_7000bae6b0 | I |
| 0x7000baa99c | forwards widget at +0x8c8 with index 2 to f_7000bae6b0 | I |
| 0x7000baa9c0 | forwards widget at +0x8d8 with index 2 to f_7000bae6b0 | I |
| 0x7000baa9e4 | forwards widget at +0x8e8 with index 2 to f_7000bae6b0 | I |
| 0x7000baaa10 | parses atoi then updates widget via f_7000bae954 and f_70008e16f0 | C |
| 0x7000baab64 | parses x3 with atoi, bounds-checks it, returns table entry | C |
| 0x7000baabc0 | parses x3 with atoi then drives five layout helpers, 309 more ops | C |
| 0x7000bab044 | checks manager field +0x18c equals 1, calls f_70008e04b0 and f_70007ae688 | I |
| 0x7000bab124 | tests manager field +0x18c, then property get and set calls | I |
| 0x7000bab1ac | zeroes a local, tests f_7000aa60e4, calls f_7000bae050 and f_7000baeb1c | I |
| 0x7000bab298 | parses x3 with atoi, bounds-checks 1..N, calls f_7000bad898 | C |
| 0x7000bab324 | checks manager field +0x18c, calls f_70007c8da0 and f_7000baed14 | I |
| 0x7000bab4e0 | builds upload record, null-checks x2, calls f_700185bf60 and tests result | I |
| 0x7000bab8ac | reads property 1, calls f_70007a50c0(2,1), returns 2 | I |
| 0x7000bac070 | walks pointer at this+0xda8, null-checks it, calls six helpers | I |
| 0x7000bac41c | reads 32-bit field at +0xe90, computes 1<<(value-5) mask | I |
| 0x7000bac6c8 | reads global property 0x13, returns 1 when it equals 1 | I |
| 0x7000bac7c0 | tests byte at this+0x599c, calls six helpers, returns 2 on one path | I |
| 0x7000baca7c | validates x3 string argument then parses it with atoi | C |
| 0x7000bacb0c | reads byte at +0x59a0, calls f_70008e04b0, sets code 0x13 | I |
| 0x7000bacbc0 | reads property 1 then calls f_70007a50c0 and f_7000baede8 | I |
| 0x7000bacc14 | compares argument with string at x1+0x54a using strcmp | C |
| 0x7000bacc74 | parses x3 with atoi, checks result above 4, 673 more ops | C |
| 0x7000bad830 | indexes 32-bit array at this+0x5908, returns error 0x23 | I |
| 0x7000bad898 | bounds-checks x1 against 1, indexes table, tail-calls f_700185c580 | I |
| 0x7000bad9d0 | reads this+0x5998, calls f_7000c9b678, clears [x19+0x5990] | I |
| 0x7000badabc | stores x9 through pointer at x8+0x418 when x1 is 0..2 | I |
| 0x7000badae0 | vtable slot 0: stores base subobject pointer at x0, tail f_7000c9b6d4 | I |
| 0x7000badaf4 | deleting destructor: calls f_7000badae0 then frees the object | I |
| 0x7000badb18 | vtable slot 6: base call, argument dispatch, checks 0x1 bound | I |
| 0x7000baddfc | frees [x20+0x5938] when set, via f_70008b8530 then f_70009a3edc | I |
| 0x7000badfec | returns AND of predicates f_700088e520 and f_700089aa98 | I |
| 0x7000bae050 | builds controller-arrow UI: calls f_700185c420 and five layout helpers | I |
| 0x7000bae6b0 | parses x3 with atoi, looks up f_70005398c0, calls f_7000bae954 | C |
| 0x7000bae954 | byte-masks x1, calls f_7000bad898 then five UI helpers | I |
| 0x7000baeb1c | clears this+0x5908, stores x23 at +0x58e0, calls six helpers | I |
| 0x7000baed14 | returns 0x25 unless global property 0x13 equals 5 | I |
| 0x7000baed54 | tail-calls f_7000bae954 with x0=2, x1=1 | I |
| 0x7000baede8 | zeroes [x29+0x18], calls f_700088e520, extracts byte by ROR32 24 | I |
| 0x7000baeec0 | bounds-checks index, loads table at +0x588, tail-dispatches virtual | I |
| 0x7000baf080 | calls f_70007dd6ac then copies three fields into x19+0x50 | I |
| 0x7000baf0e4 | builds two iterators from +0x680 and +0xcd0, dispatches virtual at +0x8 | I |
| 0x7000baf224 | calls f_7000baf0e4 then tail-calls f_70008b8514 | I |
| 0x7000baf4d8 | zeroes a local, tests f_7000d74ba4, then runs five calls | I |
| 0x7000baf630 | when [x0+0x180] equals 1, walks list at [x20+0x7d8] | I |
| 0x7000baf6ac | requests a 0x2e8-byte object from f_70005e6b40, returns 1 | I |
| 0x7000baf8f4 | vtable slot 2: calls f_7000baf838 then frees the object | I |
| 0x7000baf918 | null-checks x0, zeroes [x0], walks list at [x20+0x250] | I |
| 0x7000baffb0 | hashes the NUL-terminated string at x0 byte by byte | I |
| 0x7000bb0020 | large update: looks up UserSettings then 1253 more ops | C |
| 0x7000bb1a70 | allocates 0x59a8-byte object, runs f_7000bad9d0 and f_7000bdbad8 | C |
| 0x7000bb1b2c | allocates 0x3e20 bytes, constructs f_7000ca3ba0, adds PlayListIcon | C |
| 0x7000bb1cd8 | allocates 0xcf0-byte object and 0x12b0-byte part, wires f_7000ce43c8 | I |
| 0x7000bb2338 | allocates 0x5b8 and 0x6d0 objects, then calls f_7000cdd06c | I |
| 0x7000bb2604 | allocates 0x3a88-byte object, calls f_7000cedcb0 and f_7000bb1a70 | I |
| 0x7000bb29a0 | tests [x19+0xa38], then tail-restarts f_7000bb2eb4 with nulls | I |
| 0x7000bb2ae8 | vtable slot 24: thread-local guard, reads [x21+0xe20], returns 0 | C |
| 0x7000bb2c80 | vtable slot 25: thread-local guard on [x22+0xe20], then 302 ops | C |
| 0x7000bb313c | vtable slot 12: thread-local guard, tail-dispatches vtable slot +0x170 | I |
| 0x7000bb3310 | vtable slot 27: thread-local init, compares 64-bit result, returns bool | I |
| 0x7000bb36dc | if [x22+0xa38] set, allocates with operator new and calls f_7000baf388 | C |
| 0x7000bb3740 | zeroes a stack local, calls f_7000aa60e4, returns its predicate | I |
| 0x7000bb3bd4 | reads [x8+0xd58], calls f_70009b6a1c and f_70009d5320 | I |
| 0x7000bb3e10 | thread-local guard on [x21+0xe20], calls f_70009b6ad8 then helpers | I |
| 0x7000bb41f0 | big handler: thread-local guard then f_70016c66a4 and f_7000aa6ff4 | I |
| 0x7000bb4f24 | vtable slot 6: walks [x20+0xd98] list, virtual dispatch, long body | I |
| 0x7000bb5d18 | vtable slot 41: checks [this+0x38], calls f_7000aac494 and f_70008983a0 | I |
| 0x7000bb6c10 | allocates 0x20 bytes via f_7001541064, reads [x8+0x818], pushes | I |
| 0x7000bb6d48 | calls f_7000aa60e4 then stores x1 at +0x120 and +0x124 | I |
| 0x7000bb6ddc | vtable slot 1: calls f_70007e10f0 then frees the object | I |
| 0x7000bb6e30 | vtable slot 1: calls f_7000c86730 then frees the object | I |
| 0x7000bb6ef0 | returns when x3 is 0, divides by 3, tails f_7000bb6fc0 | I |
| 0x7000bb6fc0 | vtable slot 1: calls f_7001541118 and restores the frame | I |
| 0x7000bb8340 | reads flag at +0xe6 then calls olPlayerCommerce::FetchCatalog | C |
| 0x7000bb8500 | calls f_70009b7c80 then show_shop_product.redeem_all, returns 0 | C |
| 0x7000bb8a78 | returns 0 | I |
| 0x7000bb8a80 | loads [x8+0xa0], calls f_70009b6920, returns whether result > 3 | I |
| 0x7000bb8c58 | strcmp against string at +0xe16, then Show/HideStoreIcon | C |
| 0x7000bb8cb8 | returns 0; with x2 nonzero runs 220 ops then f_7000a96738 | I |
| 0x7000bb90ec | zeroes 16-bit local, calls f_70008bb110, reads it back | I |
| 0x7000bb9208 | tests byte at +0xbd, returns byte at +0xbc or +0x5f5 | I |
| 0x7000bb9224 | returns 0, then copies struct fields at x8+0xc44 | I |
| 0x7000bb98c0 | compares [x0+0x118] with x0+0x120, calls f_70008c2508 when equal | I |
| 0x7000bb9948 | base ctor, zeroes +0xa0, stores +0xb8/+0xc4/+0x110 | I |
| 0x7000bb99c0 | vtable slot 0: stores list head from [x8+0xb40], tail-recurses at x0-0x98 | I |
| 0x7000bb9b90 | vtable slot 1: calls f_7000bb99c0 then frees the object | I |
| 0x7000bb9bb4 | destructor at offset -0x98: calls f_7000bb99c0 then frees | I |
| 0x7000bba978 | loads [x0+0x8], dispatches its virtual slot +0x8, 468 more ops | I |
| 0x7000bbb284 | vtable slot 2: compares [x0+0x18] with x3, allocates via operator new | C |
| 0x7000bbb938 | clears byte at +0xad and returns its previous value | I |
| 0x7000bbb948 | reads global +0x318, strlen, builds XBLWEB request string | C |
| 0x7000bbbafc | reads global +0x318 pointer and compares it with 0xa658 offset | I |
| 0x7000bbbb48 | base ctor, zeroes +0xa0 and +0xa6, sets vtable +0x338 | I |
| 0x7000bbbb84 | vtable slot 1: calls f_7000bbbb80 then frees the object | I |
| 0x7000bbc72c | gets global singleton, allocates 0x58-byte object, calls f_70009321b0 | C |
| 0x7000bbc8dc | checks [x0+0x2c0] equals 4, then compares strings at +0x310 | I |
| 0x7000bbc9f4 | calls f_7000bbe12c and returns 0 | I |
| 0x7000bbca0c | tests f_70007ae688, calls f_70007b42a0, then property setter | I |
| 0x7000bbca58 | reads property 1, calls f_70007a50c0(2,1), returns 2 | I |
| 0x7000bbcb28 | writes 0 to stack byte, calls f_70009322c0 on +0x2b8 object | I |
| 0x7000bbcb8c | writes 1 to stack byte, calls f_70009322c0 on +0x2b8 object | I |
| 0x7000bbcbf4 | writes 2 to stack byte, calls f_70009322c0 on +0x2b8 object | I |
| 0x7000bbcc5c | writes 3 to stack byte, calls f_70009322c0 on +0x2b8 object | I |
| 0x7000bbccc4 | writes 4 to stack byte, calls f_70009322c0 on +0x2b8 object | I |
| 0x7000bbcd2c | writes 5 to stack byte, calls f_70009322c0 on +0x2b8 object | I |
| 0x7000bbcd94 | writes 6 to stack byte, calls f_70009322c0 then 259 more ops | I |
| 0x7000bbd274 | calls f_7000c9b678, clears +0x58b8/+0x58c0, tails f_7000bbd2e0 | I |
| 0x7000bbd2e0 | reads [x0+0x58c8] and rebuilds the +0x58b8 list, 785 ops | I |
| 0x7000bbdf40 | vtable slot 0: stores [x8+0x650] subobject, reads +0x58e8 and +0x958 | I |
| 0x7000bbdfd8 | vtable slot 1: calls f_7000bbdf40 then frees the object | I |
| 0x7000bbe12c | gets singleton, calls f_70009322c0 on object +0x2b8 with 1 | I |
| 0x7000bbe1a0 | formats text with snprintf, then f_7000aac4c4 and f_700089de28 | C |
| 0x7000bbf460 | base ctor, sets vtable from +0x7e8, zeroes +0x98 and +0xe8 | I |
| 0x7000bbf4a8 | vtable slot 0: stores [x8+0x910] subobject, tests bit at +0xc8 | I |
| 0x7000bbf554 | vtable slot 1: calls f_7000bbf4a8 then frees the object | I |
| 0x7000bbfff4 | tests bytes +0xa9 and +0xa8, then sets +0xa9 to 1 | I |

</details>
<details>
<summary>0x7000bc0000 – 0x7000bfffff · 511 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000bc0098 | scans entries at [x0+0xa0] while byte +0xa8 is set | I |
| 0x7000bc00e0 | returns 2 when byte at +0xa8 is nonzero, else 0 | I |
| 0x7000bc00f4 | base ctor, zeroes +0xa8 and +0x98, sets vtable +0x9c0 | I |
| 0x7000bc04a4 | vtable slot 1: calls f_70007e10f0 then frees the object | I |
| 0x7000bc0628 | reads [x0+0x6c0], calls f_700181b000, returns result+1 nonzero | I |
| 0x7000bc0650 | returns 0 | I |
| 0x7000bc0658 | parses x3 with atoi, then calls f_700181b000 and f_700181a850 | C |
| 0x7000bc06f8 | base ctor, stores vtable from +0xad8 at +0x0 | I |
| 0x7000bc072c | vtable slot 1: calls f_7000bc0728 then frees the object | I |
| 0x7000bc08b0 | if [x0+0x98] set, calls f_70008974fc with [x8+0xa0] | I |
| 0x7000bc08e0 | if [x0+0x98] and [x8+0xa0] set, calls f_70008a0b00 | I |
| 0x7000bc0918 | parses x3 with atoi, stores derived 0/1 flag at +0xa8 | C |
| 0x7000bc0970 | reads byte +0xaa, calls f_700040be50 then f_7000440904 and f_700181a6fc | I |
| 0x7000bc09ec | parses x3 with atoi, compares with 1, calls f_700041025c | C |
| 0x7000bc0a40 | parses x3 with atoi, stores derived 0/1 flag at +0xab | C |
| 0x7000bc0a94 | parses x3 with atoi, then calls f_70004101dc and f_700040ff24 | C |
| 0x7000bc0b3c | tests bytes +0xaa and +0xab, calls f_70008bb110 and f_700040ff24 | I |
| 0x7000bc0bc0 | zeroes 16-bit local, calls f_70008bb110, compares result with 1 | I |
| 0x7000bc0c50 | zeroes a local then returns the 16-bit value f_70008bb110 writes | I |
| 0x7000bc0c7c | parses x3 with atoi, then calls f_700181a6fc and f_700183b3c0 | C |
| 0x7000bc0d24 | toggles byte at +0xa9 with exclusive or 1 | I |
| 0x7000bc0d38 | calls f_70007c474c and f_7001824d40, writes +0x78 and +0x98, tails f_7000df0950 | I |
| 0x7000bc0e98 | base ctor, zeroes byte +0xa8 and +0x98, sets vtable +0xcf8 | I |
| 0x7000bc1124 | vtable slot 1: calls f_70007e10f0 then frees the object | I |
| 0x7000bc15d8 | tests bytes +0x98 and +0x99, calls f_7000443ba4, f_7000bc3bc8, f_7000bc3b04 | I |
| 0x7000bc1634 | tests bytes +0x98 and +0x99, calls f_7000443ba4, f_7000bc3ddc, f_7000bc3b04 | I |
| 0x7000bc1708 | tests f_7000bc4024 then virtual lookup 0xd06 on this+0x760 | I |
| 0x7000bc17ac | byte +0x98/+0x99 dispatch to f_7000bc3614, f_7000bc50ec, f_7000bc3bc8 | I |
| 0x7000bc19b8 | byte +0x98/+0x99 dispatch to f_7000bc3ddc, f_7000bc50ec, f_7000bc3b04 | I |
| 0x7000bc1d38 | calls f_7000bc2444 with x1=1 and returns 0 | I |
| 0x7000bc2224 | clears 0x1b8 bytes at +0x120, sets vtable from +0xab8 | C |
| 0x7000bc22a0 | walks vector with stride 0x18, calls f_70008b84b0 and f_70008b8530 | I |
| 0x7000bc2444 | if x1 set zeroes 16-bit +0x98, calls f_700044014c and f_7000bc52e4 | I |
| 0x7000bc274c | vtable slot 8 large updater: 943 more ops over attributes | I |
| 0x7000bc3614 | calls f_700046eaa0, f_7000443ba4, f_7000445cc0 and f_700041d0cc | I |
| 0x7000bc378c | calls f_700046eaa0, then returns pointer x19+0x2c | I |
| 0x7000bc37f4 | virtual lookup 0xd06 on this+0x760, calls f_70018450e8 and f_7001843da0 | I |
| 0x7000bc3924 | calls f_700043f324(x1,0) and returns half the byte result | I |
| 0x7000bc3964 | calls f_700046eaa0 then f_7000bc3614 with the result | I |
| 0x7000bc39e8 | calls f_700046eaa0, then f_7000bc37f4 when it returns true | I |
| 0x7000bc3a5c | virtual lookup 0xd06 on +0x760, calls f_7001843da0, f_700183bacc, f_700040f264 | I |
| 0x7000bc3b04 | zeroes 16-bit +0x2d6, calls f_700046eaa0, f_7000bc3614, f_7000bc37f4 | I |
| 0x7000bc3bc8 | byte x1 dispatch: calls f_7000bc3614, f_7000443ba4, f_7000bc50ec, f_7000bc55d0 | I |
| 0x7000bc3ddc | compares byte x1 with 4, calls f_7000443ba4 and f_7000bc50ec | I |
| 0x7000bc4024 | virtual lookup 0xd06 on this+0x760, then f_7000443ba4, 177 ops | I |
| 0x7000bc4310 | sets attribute by index, reports bad index through f_700183c0c8 | C |
| 0x7000bc50ec | zeroes +0xd8, calls f_700183c070, f_700183b4bc, f_7000bc4024, f_7000bc53f0 | I |
| 0x7000bc51d0 | compares byte x1 with 4, builds vector via f_7000bc59d8 | I |
| 0x7000bc52e4 | calls f_700046eaa0, then f_700181a6fc and f_7000443ba4 | I |
| 0x7000bc53f0 | sets attributes by index, errors via f_700183c0c8 on bad index | C |
| 0x7000bc55d0 | compares byte x1 with 4, calls f_7000443ba4, tails f_7000bc5704 | I |
| 0x7000bc5704 | vtable slot 0: stores [x8+0xab8] subobject, frees [x0+0x2b8] | I |
| 0x7000bc5854 | vtable slot 1: calls f_7000bc5704 then frees the object | I |
| 0x7000bc60a4 | reads [x0+0x98], calls preset helper f_7000bc80b0, f_7000bc7ce0, f_7000bc6bc0 | C |
| 0x7000bc60e0 | reads [x0+0x98], calls preset helper f_7000bc83a8, f_7000bc7ce0, f_7000bc6bc0 | C |
| 0x7000bc611c | lookup on +0x760 then f_7000bc86d0 upgrades preset_groups | C |
| 0x7000bc6258 | calls f_7000bc6cf0 with x1=1 and returns 0 | I |
| 0x7000bc6274 | virtual lookup 0xd06 on [x0+0x6c0], then PlayerCard call | C |
| 0x7000bc62ac | tests RttsStateMode then calls f_7000aba500 with a null | C |
| 0x7000bc6674 | base ctor, zeroes +0x28c/+0x2c0, memsets, tails f_7000bc6730 | I |
| 0x7000bc6730 | walks 0x18-stride vector, calls f_70008b84b0, tails f_7000bc6cf0(1) | I |
| 0x7000bc6bc0 | tests f_70005398c0, virtual lookup 0xd06, writes via f_700183bb94 | I |
| 0x7000bc6cf0 | if x1 set zeroes [x19+0x98]; memsets then calls f_700044014c, f_7000bca210 | I |
| 0x7000bc77c0 | calls f_700040c288 then f_7000bc7a14 with the arguments | I |
| 0x7000bc7864 | virtual lookup 0xd06 on +0x760, calls f_700040bf0c and f_70018450e8 | I |
| 0x7000bc7a14 | calls f_700040bf0c, f_700181a6fc, f_7000bc7864, f_7000445cc0 | I |
| 0x7000bc7b54 | calls f_700040c230 then f_700040c288 with the byte result | I |
| 0x7000bc7bd4 | calls f_700040c230 then f_700040c288 with the byte result | I |
| 0x7000bc7c54 | calls f_700040c230 then f_700040c288 with the byte result | I |
| 0x7000bc7ce0 | zeroes 16-bit at this+0xa81, calls f_7000bc7a14 and f_7000bc7864 | I |
| 0x7000bc7de0 | calls f_700040c230, pushes to vector f_7000bc59d8, f_70008b84b0 | I |
| 0x7000bc7f10 | virtual lookup 0xd06 on +0x760, calls f_700040c230 and f_7000bc7864 | I |
| 0x7000bc7fd8 | zeroes +0x2d0, calls f_700183c070, f_7000bca30c and f_7000bcaa30 | I |
| 0x7000bc86d0 | guarded preset upgrade loop calling f_700040c230 and f_700183c0c8 errors | I |
| 0x7000bca0b0 | calls f_700040c230 and f_700040c288, erases vector via f_7000bc59d8 | I |
| 0x7000bca210 | virtual lookup 0xd06 on [x0+0x6c0], calls f_7001843da0 and f_700183bb94 | I |
| 0x7000bca30c | tests f_700040c230 result, reads 16-bit +0xa6, 479 more ops | I |
| 0x7000bcaa30 | calls f_700040c230 and error helper f_700183c0c8, 140 more ops | C |
| 0x7000bcac90 | vtable slot 0: stores [x8+0xd08] subobject, calls f_7000bcade0, f_70007e10f0 | I |
| 0x7000bcad8c | vtable slot 1: calls f_7000bcac90 then frees the object | I |
| 0x7000bcade0 | recursively frees tree nodes at [x1] and [x1+0x8] | I |
| 0x7000bcaf50 | strcmp on [x23+0x8], calls f_70008b84b0 and f_7000011b50 | C |
| 0x7000bcb058 | calls f_7000ab35e0, stores subobject +0x1d8, tails f_7000ab3610 | I |
| 0x7000bcb08c | vtable slot 1: calls f_7000bcb088 then frees the object | I |
| 0x7000bcb228 | validates x3 string then parses it with atoi, calls f_700075f804 | C |
| 0x7000bcb290 | slot 409: gathers +0x10/+0x20/+0x28 fields, calls f_7000df0950 | I |
| 0x7000bcb348 | base ctor, stores vtable from +0x2c0, tails f_70006591e4 | I |
| 0x7000bcb3b4 | vtable slot 1: calls f_70007e10f0 then frees the object | I |
| 0x7000bcb540 | zeroes 16-bit local, calls f_70008bbb90 then f_7000ab3fd0 and f_700076bc80 | I |
| 0x7000bcb5cc | copies byte at +0x578 to +0x64f when value is not 2 | I |
| 0x7000bcb624 | forwards to f_700079eab4 and returns 0 | I |
| 0x7000bcb63c | forwards to f_700065f8e0 and returns 0 | I |
| 0x7000bcb660 | calls f_70008bbb90 and branches on result bit 0 | I |
| 0x7000bcb6f0 | calls FORTY_MAN_ROSTER handler with two roster entries | C |
| 0x7000bcb73c | queries id 0xe and passes comparison result to f_7001824c18 | I |
| 0x7000bcbd04 | constructs object storing vtable and two fields at +0x29e0 | I |
| 0x7000bcc218 | destructor: calls f_7000c7be24 then frees the object | I |
| 0x7000bcc448 | toggles byte at +0x3a9 then tails f_7000bcc470 | I |
| 0x7000bcc638 | constructor memsets 0x312 bytes and installs vtable at +0x4f0 | I |
| 0x7000bcc6c0 | clears +0x3a8 and resolves object named at +0x760 | I |
| 0x7000bcc778 | destructor: calls f_70007e10f0 then frees the object | I |
| 0x7000bccbec | reads a record via f_700088e520 then dispatches record handlers | I |
| 0x7000bcccd8 | passes byte at +0x98 to f_7000466850 | I |
| 0x7000bcd398 | constructor installing vtable from +0x698 and clearing +0x98 | I |
| 0x7000bcd3ec | destructor: calls f_70007e10f0 then frees the object | I |
| 0x7000bcd570 | returns 0 | I |
| 0x7000bcd578 | returns 0 and tails f_7000bcd590 | I |
| 0x7000bcd75c | returns 0 | I |
| 0x7000bcd764 | constructor installing vtable loaded from +0x7b0 | I |
| 0x7000bcd844 | destructor: calls f_70007e10f0 then frees the object | I |
| 0x7000bcde48 | clears byte behind the pointer at +0x820 | I |
| 0x7000bcdff0 | constructor installing vtable loaded from +0x928 | I |
| 0x7000bce0d4 | destructor: calls f_70007e10f0 then frees the object | I |
| 0x7000bce304 | reads byte into +0x3a9 then calls f_7000bcecb0 | I |
| 0x7000bce3d8 | returns 0 | I |
| 0x7000bce3e0 | returns 0 and tails f_7000bce400 | I |
| 0x7000bce8e0 | constructor clearing +0x3a8/+0x3aa and installing vtable from +0xc70 | I |
| 0x7000bcea10 | looks up object id 0xd06 via table at +0x760 | I |
| 0x7000bcecb0 | looks up id 0xd06 and walks its entries | I |
| 0x7000bcf01c | destructor: calls f_70007e10f0 then frees the object | I |
| 0x7000bcf1a0 | memsets and clears +0x996, walks pointer at +0x730 | I |
| 0x7000bcf348 | reads byte into +0x998 then calls f_7000bcfa00 | I |
| 0x7000bcf390 | reads halfword into +0x994 through f_70008bb110 | I |
| 0x7000bcf3d0 | reads halfword, compares with 0x1fe, calls f_7000bcfaf0 | I |
| 0x7000bcf47c | range-checks +0x994/+0x996 against 0x1fe and returns boolean | I |
| 0x7000bcf594 | indexes table at +0x198 by halfword +0x994 after range check | I |
| 0x7000bcf5d8 | range-checks +0x994/+0x996 then walks the entry list | I |
| 0x7000bcf6f8 | forwards to f_7000bcfa00 and returns 0 | I |
| 0x7000bcf710 | calls f_7000412680 and returns 0 | I |
| 0x7000bcf9bc | triggers SaveUserInventory START then refreshes the inventory | C |
| 0x7000bcfaf0 | clears 16 bytes at +0x999 and walks the +0x730 pointer | I |
| 0x7000bcfbdc | constructor clearing +0x994, memset, vtable from +0x908 | I |
| 0x7000bcfdb8 | looks up id 0xd06 then queries helpers on +0x188 | I |
| 0x7000bd0224 | destructor: calls f_70007e10f0 then frees the object | I |
| 0x7000bd0828 | looks up id 0xd06 and reads its first field | I |
| 0x7000bd0d80 | constructor clearing +0x98 and +0xa8, installs vtable | I |
| 0x7000bd0db8 | virtual method qsorting entries after comparing count with 1 | I |
| 0x7000bd1190 | compares two records' first bytes via f_70003fddc4 | I |
| 0x7000bd1240 | destructor: calls f_70007e10f0 then frees the object | I |
| 0x7000bd1844 | guards on f_7000aac4c4 then reads a halfword | I |
| 0x7000bd1984 | parses decimal string with strtoul into halfword +0x9a | I |
| 0x7000bd19c4 | reads halfword into +0x9c through f_70008bb110 | I |
| 0x7000bd1a04 | reads halfword into +0xa0 through f_70008bb110 | I |
| 0x7000bd1a4c | dispatches on +0x108 type byte using upgrade helpers | C |
| 0x7000bd1bfc | jump table at +0x23 on type byte +0x108 | I |
| 0x7000bd1d98 | parses decimal string with strtoul and applies the attribute | I |
| 0x7000bd1f64 | jump table at +0x2b on type byte +0x108 | I |
| 0x7000bd20cc | copies a string using strlen, memmove and strtoul | I |
| 0x7000bd22e4 | reads byte and rejects values above 0xa | I |
| 0x7000bd2340 | large record builder zeroing the +0x10a block, sets +0xa2 = 0x100 | I |
| 0x7000bd3088 | switch on type byte +0x108 via table at +0x6f | I |
| 0x7000bd3140 | parses decimal string then applies upgrade through f_7000440904 | I |
| 0x7000bd33a4 | parses decimal string and applies the upgrade record | I |
| 0x7000bd35e0 | jump table at +0x83 on type byte +0x108 | I |
| 0x7000bd3744 | switch on +0x108 with table at +0x87, applies upgrade | C |
| 0x7000bd3d34 | constructor initialising the container at +0x130, then fills it | I |
| 0x7000bd442c | large virtual dispatcher over +0x108 attribute records | I |
| 0x7000bd5310 | range-checks two byte arguments against 0x3a and 3 | I |
| 0x7000bd5398 | switch on +0x108 via table at +0xf2, returns halfword | I |
| 0x7000bd5438 | switch on +0x108 with table at +0xf6 | I |
| 0x7000bd6984 | compares two packed 16-bit values and their flag bits | I |
| 0x7000bd69b0 | destructor freeing list at +0x140 then calling f_70007e10f0 | I |
| 0x7000bd6a50 | destructor: calls f_7000bd69b0 then frees the object | I |
| 0x7000bd6be0 | rehash: counts bits, __next_prime, calls f_7000bd6f60 | I |
| 0x7000bd6f60 | allocates bucket nodes and relinks the list at +0x0 | I |
| 0x7000bd7c90 | container helper reading LD32[x0] and LD32[x1-0x4] | I |
| 0x7000bd7e40 | loops over entries seeded from LD32[x0+0x0] | I |
| 0x7000bd8000 | merge deciding on element distance against 5, calls f_7000bd8480 | I |
| 0x7000bd8480 | invokes comparator through pointer at [x4] on two keys | I |
| 0x7000bd8650 | sort range: computes element count then calls f_7000bd8b10 | I |
| 0x7000bd8b10 | recursive merge sort step on ranges with count 2 or more | I |
| 0x7000bd9e5c | looks up id 0xd06 and formats it via f_700185c230 | I |
| 0x7000bd9efc | copies a string using length LD32[x1+0x8] and strncpy | I |
| 0x7000bd9f88 | copies a string using length LD32[x1+0x8] and strncpy | I |
| 0x7000bda014 | constructor initialising sub-objects at +0x3310, +0x3d10, +0x511a | I |
| 0x7000bda1d0 | virtual method scanning records based at +0x511a then calls f_7000bda510 | I |
| 0x7000bda350 | looks up id 0xd06 and formats a value with %1.2f | C |
| 0x7000bda510 | clears +0xb0/+0x8 and fills a vector of entries | I |
| 0x7000bdaa20 | copies +0x98 to +0x8 and looks up id 0xd06 | I |
| 0x7000bdab50 | looks up id 0xd06 and fills formatted string fields | I |
| 0x7000bdad90 | looks up id 0xd06, strcpy name, stores it at +0xa0 | I |
| 0x7000bdb020 | grows a vector, strcpy'ing the new element in | C |
| 0x7000bdb1ac | memsets 0x106 bytes then builds a record | I |
| 0x7000bdb290 | memsets 0x106 bytes then builds an alternate record | I |
| 0x7000bdb3b4 | destructor freeing the +0x98 vector then the object | I |
| 0x7000bdb570 | constructor installing vtable loaded from +0x270 | I |
| 0x7000bdb5a4 | destructor: calls f_7000bdb5a0 then frees the object | I |
| 0x7000bdb730 | parses an integer with atoi from the key/value string | I |
| 0x7000bdb7a0 | stores atoi result in byte +0x18c when it is 0 or 1 | I |
| 0x7000bdb7dc | passes the dword at +0x188 to f_70006629b8 | I |
| 0x7000bdb7f8 | reads a halfword and checks the enabled byte +0x18c | I |
| 0x7000bdb870 | formats the name for id +0x188 into a buffer | I |
| 0x7000bdbad8 | constructor storing id at +0x188 and setting +0x18c = 0xffff | I |
| 0x7000bdbc70 | looks up a handle via f_7000aa60e4 then applies the flag | I |
| 0x7000bdbfa0 | indexes 8-byte entries at +0x110 for ids below 0xe | I |
| 0x7000bdbff4 | formats a name string from an id using two helpers | I |
| 0x7000bdc590 | destructor: calls f_70007e10f0 then frees the object | I |
| 0x7000bdc714 | parses atoi and compares it with halfword +0x98 | I |
| 0x7000bdc9f4 | constructor installing vtable from +0x4d0 and clearing +0x98 | I |
| 0x7000bdca5c | destructor: calls f_70007e10f0 then frees the object | I |
| 0x7000bdcbe0 | reads dword at +0x6dbc and queries f_70006798a0 | I |
| 0x7000bdccf4 | range-tests byte at +0x6de8 then calls f_700068ff20 | I |
| 0x7000bdcd44 | tests byte at +0x6de8 then dispatches to f_70007109cc | I |
| 0x7000bdcdf0 | guards on f_70018260f0 then reads the member at +0x350 | I |
| 0x7000bdce90 | tails f_70007549c0 on the pointer at +0x6db0 | I |
| 0x7000bdcea0 | returns the byte at +0x6dd3 | I |
| 0x7000bdceb4 | returns 0 | I |
| 0x7000bdcebc | parses atoi and stores a mode clamped to 3 | I |
| 0x7000bdcf44 | tests byte at +0x6de8 within +5 of 6 | I |
| 0x7000bdcf5c | parses atoi into a byte field | I |
| 0x7000bdcfc8 | returns whether the byte at +0x6dfb is non-zero | I |
| 0x7000bdcfdc | checks bytes at +0x6dfa and +0x6ded against 6, 1, 4 | I |
| 0x7000bdd014 | sets byte +0x6dd1 when index at +0x6dfa is at most 0xb | I |
| 0x7000bdd070 | refreshes cache at +0x6db0 then calls f_7000bdd980 | I |
| 0x7000bdd100 | calls f_70006abee8 on +0x6db0 with argument 0 | I |
| 0x7000bdd120 | parses atoi and sets byte +0x6dd4 | I |
| 0x7000bdd17c | returns the low bit of f_7000755100 | I |
| 0x7000bdd194 | calls the PlayerCard helper on the +0x6db0 object | C |
| 0x7000bdd1c0 | maps byte at +0x6dec to 1 or 2 above 5 | I |
| 0x7000bdd1e0 | parses atoi then fills the buffer at +0x6dd8 | I |
| 0x7000bdd2d0 | checks packed bits [x1+0x26]&0x3f equal 0x13 | I |
| 0x7000bdd3b8 | parses an atoi index used at +0x6dfa | I |
| 0x7000bdd7e0 | constructor installing vtable and initialising members at +0x6db8 | I |
| 0x7000bdd930 | on argument 1 reloads dword +0x6dbc and refreshes | I |
| 0x7000bdd980 | master refresh rebuilding the +0x6db8 map block | I |
| 0x7000bddc6c | clears +0x4ab8 and the +0x6db0 cache on success | I |
| 0x7000bddd90 | validates key via f_7000bdde70 then stores the entry | I |
| 0x7000bdde70 | looks up a 4..7 key in the map at +0x6db8 | I |
| 0x7000bddf54 | resizes the map at +0x6db8 and reinserts entries | I |
| 0x7000bde0b0 | memsets an array whose element count derives from x2 | I |
| 0x7000bde1e0 | serialises dword +0x6dbc through the lookup at +0x6c0 | I |
| 0x7000bde310 | returns 3 when the record flag +0xa2 is unset | I |
| 0x7000bde3b4 | compares the f_7000711b1c result with byte +0x6dfc + 1 | I |
| 0x7000bde458 | jump table at +0x189 on index up to 4, returns 16-bit | I |
| 0x7000bde4f0 | looks up handles for elements and fills a vector | I |
| 0x7000bde804 | compares records by float at +0x8 then int at +0xc | I |
| 0x7000bde864 | sign-extends the low 9 bits of dword [x0+0x70] | I |
| 0x7000bde8d0 | qsorts entries at +0x6dbc using the byte +0x6deb flag | I |
| 0x7000bdeb40 | memsets 0x5d0 bytes then builds entries via f_7000bde0b0 | I |
| 0x7000bdf200 | memsets a 0x5d0-byte scratch array then qsorts it | I |
| 0x7000bdf390 | memsets 0x5d0 bytes at +0x3f18 and clears map +0x6db8 | I |
| 0x7000bdf530 | qsorts the list at +0x6deb when f_7000755100 is true | I |
| 0x7000bdf6fc | clears the map at +0x6dc5 and resets the 3-key lookup | I |
| 0x7000bdfc10 | rebuilds and qsorts the +0x6db8 map entries | I |
| 0x7000bdfee0 | iterates from byte +0x6de8 and reinserts map entries | I |
| 0x7000be0180 | walks map at +0x6def inserting handles taken from +0x6c0 | I |
| 0x7000be0290 | groups entries at +0x6db8 by the byte field +0x6de8 | I |
| 0x7000be0650 | builds a sorted 0x5d0-byte table based at +0x6dbc | I |
| 0x7000be0a10 | memsets 0x240 bytes and rebuilds the +0x6db8 index | I |
| 0x7000be1290 | fills and qsorts a 0x5d0-byte table based at +0x6dbc | I |
| 0x7000be1b88 | virtual formatter printing entry fields with %s, %s | C |
| 0x7000be23a0 | destructor: calls f_70007e10f0 then frees the object | I |
| 0x7000be25f8 | calls the GM_DATA handler f_7000be27ec with null | C |
| 0x7000be2788 | calls f_7000be29d0 with the f_700076c680 context | I |
| 0x7000be27a8 | constructor installing vtable from +0x980, clears +0x98/+0x9c | I |
| 0x7000be29d0 | extracts an object via f_70007cf940 then queries variants | I |
| 0x7000be2d04 | destructor: calls f_70007e10f0 then frees the object | I |
| 0x7000be2f2c | parses atoi into a byte field and returns 2 | I |
| 0x7000be30ac | reads the bonus_per_game field via f_7000be39d8 | C |
| 0x7000be331c | constructor installing vtable from +0xaf8 and clearing +0x98 | I |
| 0x7000be335c | destructor: calls f_7000be3358 then frees the object | I |
| 0x7000be4458 | parses an atoi value and checks it via f_70008bb110 | I |
| 0x7000be4520 | reads a halfword then builds a record via f_7000be5480 | I |
| 0x7000be4590 | calls f_7000be5150 and returns 0 | I |
| 0x7000be50b0 | constructor clearing +0x98 to +0x3c8 and memsetting from +0xa0 | I |
| 0x7000be5150 | memsets 0x310 bytes at +0xa0 then loads keys | I |
| 0x7000be5480 | builds an entry list from two inputs and fills fields | I |
| 0x7000be56a8 | looks up two keys and compares their ids | I |
| 0x7000be57ec | destructor: calls f_70007e10f0 then frees the object | I |
| 0x7000be5970 | tests flag 0x19 on the object at +0xa0 | I |
| 0x7000be59a0 | combines totals at +0x110 and +0x12c then tests the result | I |
| 0x7000be59e4 | returns 0 | I |
| 0x7000be59f0 | initialises counters at +0x110/+0x114 and creates an object | I |
| 0x7000be5c00 | compares the f_70007695b8 and f_7000717984 results | I |
| 0x7000be5c30 | loops over the list at +0x98 counting entries | I |
| 0x7000be5ce4 | computes big_board_priority from fields +0x110 and +0x138 | C |
| 0x7000be5db8 | sets +0xb0 = 4 and updates the object at +0xa0 | I |
| 0x7000be5e80 | parses atoi and compares it with 3 | I |
| 0x7000be5ec4 | reads dword [object+0x70] of the +0xa0 object | I |
| 0x7000be5f2c | builds a PlayerCard when the +0x11b flag is set | C |
| 0x7000be5fc0 | parses atoi then recomputes the value at +0x144 | I |
| 0x7000be603c | parses atoi, reads +0x15e, calls f_7001824b74 | I |
| 0x7000be6150 | parses atoi and recomputes counters from +0x12c | I |
| 0x7000be691c | constructor storing +0xb0/+0xf8 then calling f_7000be84cc | I |
| 0x7000be6ab0 | loops up to 0xc7 entries accumulating list statistics | I |
| 0x7000be6c20 | walks the +0x98 list summing via f_7000668ac0 | I |
| 0x7000be6d10 | sets +0xb0 and updates the +0xa0/+0xa8 record | I |
| 0x7000be84cc | switches on +0xb0 value 1 or 2 and sets +0x168 | I |
| 0x7000be8690 | resets +0x154/+0x130/+0x162 from the byte at +0x15e | I |
| 0x7000be8b98 | deleting destructor: base teardown f_70007e10f0 then frees object | C |
| 0x7000be8e3c | parses int with atoi then forwards to f_7000be9110 | C |
| 0x7000be8fc8 | constructor: zeroes +0x98,+0xb2,+0xb0,+0xa0 then compares float | I |
| 0x7000be9110 | fills record: memsets storage then calls f_7001865014 and f_700186518c | C |
| 0x7000be925c | virtual cleanup: memsets buffer at +0xa0 then tears down base | C |
| 0x7000be92cc | lookup record, zeroes caller out param, reads word +0xb4 | I |
| 0x7000be9660 | iterates records calling f_700181a81c per entry after f_7001864fe4 | I |
| 0x7000be9744 | deleting destructor: base teardown then frees object | C |
| 0x7000be98c8 | parses int, looks up container entry, returns handle | I |
| 0x7000be9a3c | inverts byte at +0xbc when f_700067e500 returns 15 | I |
| 0x7000be9a98 | parses int then compares against f_7000676540 value | I |
| 0x7000be9b24 | parses argument and compares selector dword at +0x3570 | I |
| 0x7000be9ba0 | indexes 0x28-stride slots by byte +0x358e, tests word +0xdc | I |
| 0x7000be9c14 | reads slot byte +0x358e then calls RemovedFromFABB handler f_7000678708 | C |
| 0x7000be9d68 | parses int and stores it into indexed slot via f_700067f240 | I |
| 0x7000be9e40 | rebuilds state then calls f_700076cba0 with id +0x3570,7,1 | I |
| 0x7000be9e74 | resets +0x3558 and +0x3591 then rebuilds records | I |
| 0x7000bea188 | forwards to f_7000bed530 motivation-cap query and returns 0 | I |
| 0x7000bea1a0 | reads bytes +0x358e,+0x3590,+0x3591 of 0x28-stride slot | I |
| 0x7000bea254 | parses argument then reads word at +0x3594 | I |
| 0x7000bea2d8 | parses argument then loads dword at slot+0x760+0x38 | I |
| 0x7000bea330 | parses argument, calls f_7000cca730, returns 2 | I |
| 0x7000bea3cc | thin wrapper calling f_7000bec064, returns 0 | I |
| 0x7000bea3e4 | tests slot word +0xdc equals 1 for index +0x358e | I |
| 0x7000bea414 | parses int argument with atoi, returns byte result | C |
| 0x7000bea480 | returns whether f_700067e500 result differs from 15 | I |
| 0x7000bea49c | passes slot byte +0x358e to f_7000bee844, returns bit | I |
| 0x7000bea4bc | parses argument then forwards slot lookup to f_7000680960 | I |
| 0x7000bea558 | parses argument and returns whether value is nonzero | I |
| 0x7000bea5a4 | parses argument and tests parsed value above 3 | I |
| 0x7000bea5f0 | clears 0x1a0e bytes at +0x13c then rebuilds lists | C |
| 0x7000bea6d0 | memsets 0x1a0e-byte block, resets +0x358d, rebuilds lists | C |
| 0x7000bea7b0 | clears 0x1a0e bytes and byte +0x3590, rebuilds lists | C |
| 0x7000bea884 | calls f_700076cba0 with id +0x3570, 7, 0 | I |
| 0x7000bea8a8 | parses int argument with atoi | C |
| 0x7000bea8f4 | parses argument and compares parsed word with 2 | I |
| 0x7000bea944 | looks up +0x760 entry by word +0xdc then calls f_700073a5b0 | I |
| 0x7000beaafc | parses int and resolves PlayerCard entry via f_70004d76d0 | C |
| 0x7000beac44 | parses int, finds PlayerCard via f_70004d76d0, returns 2 | C |
| 0x7000bead30 | tests flag byte at +0x3591 equals zero | I |
| 0x7000bead44 | parses int, calls f_7000679d9c, then rebuilds via f_7000bebc60 | I |
| 0x7000beaeac | parses argument, edits slot +0x358e+0xc, calls RemovedFromFABB | C |
| 0x7000beb0ac | inverts byte at +0x358c between 0 and 1 | I |
| 0x7000beb0c8 | parses int, updates setting via f_7000677860/f_700076cba0, rebuilds | I |
| 0x7000beb140 | parses argument, applies f_70006778bc, rebuilds via f_7000bebc60 | I |
| 0x7000beb19c | parses int and addresses byte +0x358f | I |
| 0x7000beb200 | parses int, clears block, rebuilds list tables | C |
| 0x7000beb310 | parses int, memsets block, rebuilds list tables | C |
| 0x7000beb434 | returns zero | H |
| 0x7000beb43c | reads object at +0x350, tests word +0x34 via f_7000678d44 | I |
| 0x7000beb480 | reads slot +0x358e then tail-calls formatter f_7000df0950 | I |
| 0x7000beba4c | constructor: memsets 0x3427 bytes to 0xff at +0x13c | C |
| 0x7000bebb10 | virtual update: if param >= 1 rebuilds via f_7000bebc60 and f_7000bec064 | I |
| 0x7000bebc60 | fills slot record: memset, store at +0xc4, may log duplicate assignment | I |
| 0x7000bec064 | rebuilds table at +0x355e from id +0x3570, stores counts | I |
| 0x7000bec508 | recomputes word count at +0x3598 using f_7000676edc | I |
| 0x7000bec710 | initializes nested record +0x98/+0x20 then base teardown f_70007df4d0 | I |
| 0x7000beca4c | validates index below 3, writes result through out pointer x4 | I |
| 0x7000becb1c | compares slot word +0xdc with 1 for index below 3 | I |
| 0x7000becba0 | large rebuild: zeroes +0xdc, calls accessors, tails f_7000bee844 | I |
| 0x7000bee844 | indexed accessor: validates index below 3, stride 0x28 | I |
| 0x7000bee95c | iterates container calling f_7000beeba0 per entry | I |
| 0x7000beeba0 | sorts array with qsort and compares id at +0x3570 | C |
| 0x7000beedec | validates index and flag, writes through out pointer x4 | I |
| 0x7000beee9c | validates index then calls f_700067e670 for out pointer | I |
| 0x7000beef50 | rebuilds list at +0x78: memset, qsort, f_7000742b70 | C |
| 0x7000bef1ac | large virtual handler: parses via f_7000df0e34 then long dispatch | I |
| 0x7000bf0340 | deleting destructor: base teardown then frees object | C |
| 0x7000bf04c4 | looks up by id +0xb4 via f_7000680a20 then f_7000680500 | I |
| 0x7000bf05bc | tests AND of dwords +0xa0,+0xa8,+0xb0 is zero | I |
| 0x7000bf05dc | looks up +0x760 entry by word +0xc4, calls f_7000682b7c | I |
| 0x7000bf1118 | looks up +0x760 entry by +0xc4 and tests first pointer | I |
| 0x7000bf117c | branches on f_700067e500 equal 15 then calls four setters | I |
| 0x7000bf12c0 | loops over list at +0x6c0 calling f_7000680c20 | I |
| 0x7000bf13d0 | parses id, calls f_700067eab0/f_7000680a20, then RemovedFromFABB | C |
| 0x7000bf1500 | walks +0x760 list by +0xc4 and stores a dword | I |
| 0x7000bf15d8 | finds PlayerCard for +0xc4 entry then tails f_7000df0950 | C |
| 0x7000bf1774 | constructor sets state byte +0x98 to 3, clears +0xbc | I |
| 0x7000bf1a68 | deleting destructor: base teardown then frees object | C |
| 0x7000bf1bec | if word +0xd46a at most 0x12b calls f_7001824b74(0x24) | I |
| 0x7000bf1c84 | parses argument then calls f_70004b9dac with format %s %d | C |
| 0x7000bf1cf8 | reads dword at +0xd3fc and passes it to f_700077cff4 | I |
| 0x7000bf1d18 | indexes 0xa8-stride array by +0xd46a then calls f_700078d6f0 | I |
| 0x7000bf1dc4 | indexes 0xa8 array at +0x488, calls f_700077e0e8 and f_700077e6cc | I |
| 0x7000bf1e48 | reads word at +0xd3f8+0x72, indexes 0xa8 array, calls f_700077d22c | I |
| 0x7000bf1eb4 | reads byte at slot+0x4e8 for index +0xd46a | I |
| 0x7000bf1f30 | parses argument via f_70008bb110 and returns 0 | I |
| 0x7000bf1f98 | tests byte at +0xd460 for zero | I |
| 0x7000bf1fac | parses argument, checks byte +0x62 of block +0xd3fc | I |
| 0x7000bf2020 | parses argument then calls f_70006abd30 with parsed word | I |
| 0x7000bf2090 | parses argument then calls f_70018450e8 with local pointer | I |
| 0x7000bf21c8 | parses argument then calls f_700079bfa0 | I |
| 0x7000bf2240 | parses argument, calls f_7000bf5870, stores pointer at +0x3a8 | I |
| 0x7000bf2360 | parses two arguments, calls f_70006abd30 and f_700079bfa0 | I |
| 0x7000bf2444 | parses argument and uses offset +0xd46a | I |
| 0x7000bf248c | parses argument, block +0xd410, calls f_700047f190 | I |
| 0x7000bf2530 | parses argument and writes byte +0xd45f | I |
| 0x7000bf2588 | parses one argument then runs long per-slot update | I |
| 0x7000bf2854 | parses argument, edits block +0xd3fc, calls f_7000bf4d20 | I |
| 0x7000bf290c | parses int, writes byte +0xd45d, calls f_7000bf3814 | I |
| 0x7000bf2978 | advances counter +0xd458 with wrap, then calls f_7000bf4fa0 | I |
| 0x7000bf29b0 | reads pointer +0x98, dereferences +0x70, calls color helpers | I |
| 0x7000bf2a1c | parses int, updates block +0xd3fc, calls f_7000bf3814 | I |
| 0x7000bf2aac | parses int, writes byte +0xd461, calls f_7000bf3814 | I |
| 0x7000bf2b18 | parses int, writes block +0xd464, calls f_7000bf3814 | I |
| 0x7000bf2b84 | parses int, writes byte +0xd468, calls f_7000bf3814 | I |
| 0x7000bf2bf0 | stores f_700076c680 result at +0xd3fc then refreshes | I |
| 0x7000bf2c24 | calls f_7000bf3814 and returns 0 | I |
| 0x7000bf321c | initializes nested object at +0x40 and zeroes its fields | I |
| 0x7000bf3260 | sorts list sized by byte +0x8c with qsort | C |
| 0x7000bf33d0 | sorts second list sized by byte +0x90 with qsort | C |
| 0x7000bf3540 | constructor: memsets 0xc580 bytes, builds nested object at +0x40 | C |
| 0x7000bf36c0 | virtual update: memsets and rebuilds via f_7000bf5c44 | I |
| 0x7000bf4400 | builds string with strcat for case byte at most 9 | C |
| 0x7000bf4530 | concatenates strings with strlen and strcat for case at most 9 | C |
| 0x7000bf4650 | formats and appends text via f_7000c9ec0c then strcat | C |
| 0x7000bf4774 | compares id with 0x12b, indexes 0xa8 record, calls f_7001863ff4 | I |
| 0x7000bf4880 | dispatch on byte at most 0x61 comparing word +0x98 | I |
| 0x7000bf4970 | appends a name to buffer with strlen and strcat | C |
| 0x7000bf4a40 | dispatches on byte at most 0x61, stores entry at +0x3a8 | I |
| 0x7000bf4d20 | resets byte +0x62 of block +0xd3fc, walks +0xd3dc block | I |
| 0x7000bf4fa0 | large rebuild: memsets 0xc4e0 bytes at +0xd3fc, refills | C |
| 0x7000bf5870 | switches on byte +0x69 of block +0xd3fc, calls color lookups | I |
| 0x7000bf5924 | switches on +0x69, calls f_700079b2a8 and f_700079b4f4 | I |
| 0x7000bf59e0 | memsets 0x620-byte record then builds via f_7001838b6c | C |
| 0x7000bf5c44 | dispatches formatting to five helpers, returns bool | I |
| 0x7000bf5d50 | rebuilds +0xd3e8 block over 11 entries calling f_7000784e80 | I |
| 0x7000bf6140 | builds entry: stores byte +0x64 and pointer at +0x3a8 | I |
| 0x7000bf63b0 | formats two strings with %s %s into caller buffer | C |
| 0x7000bf6538 | formats two strings with %s %s and sets color | C |
| 0x7000bf6790 | copies name with strncpy, falls back to EMPTY label | C |
| 0x7000bf68ec | formats two strings with %s %s and applies color | C |
| 0x7000bf6a40 | deleting destructor: base teardown then frees object | C |
| 0x7000bf6bc4 | parses argument and compares name with strcmp | C |
| 0x7000bf6cec | reads flag +0xad, calls f_700185a150 on +0x4f8c8 object | I |
| 0x7000bf6d88 | parses argument then dispatches virtual method at vtable+0x40 | I |
| 0x7000bf6ed4 | forwards flag byte +0xe8 to f_7000bfade0 | I |
| 0x7000bf73a8 | calls f_700185a150(0x4c) on +0x4f8b8 object then f_7000bfaf48 | I |
| 0x7000bf7404 | if object +0x4f8b8 alive calls f_70007ad8b0 with +0xac | I |
| 0x7000bf7944 | resets object at +0x4f8c8 via f_70007ad8fc(0) | I |
| 0x7000bf7970 | parses argument, updates selector object +0x4f8e0 via f_7000bfb2d0 | I |
| 0x7000bf7a8c | parses argument, steps byte +0xc9 with limit 10 | I |
| 0x7000bf7bd0 | recomputes byte +0xc9 from modes +0xe8 and +0xe9 | I |
| 0x7000bf7c2c | adds step to byte +0xc9 for modes 7 and 10 | I |
| 0x7000bf7c8c | decrements byte +0xc9 for modes 7 and 10 | I |
| 0x7000bf7cd0 | increments byte +0xc9 clamped for modes 7 and 10 | I |
| 0x7000bf7d20 | loads team-color object +0x4f8c0 and warns when missing | C |
| 0x7000bf8150 | builds FavoriteColorSpriteUE names and validates league colors | C |
| 0x7000bf84b8 | rebuilds team color textures through three helpers | C |
| 0x7000bf84f0 | clears byte +0xc9 unless mode +0xe8 is 7 or 10 | I |
| 0x7000bf850c | calls f_7000bfba48 and returns 0 | I |
| 0x7000bf8524 | calls f_7000bfbe0c and returns 0 | I |
| 0x7000bf8a70 | matches name case-insensitively with strcasecmp on +0x4f8b8 object | C |
| 0x7000bf8cd4 | parses argument and checks value at most 4 | I |
| 0x7000bf8d1c | named color lookup on +0x4f8b8 with strcasecmp then f_700088fec0 | C |
| 0x7000bf8eb0 | copies name with strncpy and reads bytes +0xe0/+0xe1 | C |
| 0x7000bf8f94 | second named-color lookup on +0x4f8b8 via strcasecmp | C |
| 0x7000bf9124 | reads flags +0xe0/+0xe1 then calls f_700185f294 | I |
| 0x7000bf91b0 | third named-color lookup on +0x4f8b8 via strcasecmp | C |
| 0x7000bf933c | reads flags +0xe0/+0xe1 then calls f_700185f2c4 | I |
| 0x7000bf93c4 | if dword +0xbc at most 4 forwards it to f_70008bb1a0 | I |
| 0x7000bf93f4 | parses int and adds it to byte +0xc8 color index | C |
| 0x7000bf9468 | parses int and compares it with 10 | I |
| 0x7000bf94ac | returns whether f_7001825c20 result is above 0 | I |
| 0x7000bf94c8 | increments counter +0x7c8 then tail-calls f_7000df0950 | I |
| 0x7000bf983c | large update: clears +0xa8, calls color and dialog helpers | I |
| 0x7000bfa7a0 | virtual teardown: releases member +0xb0 then zeroes object | I |
| 0x7000bfade0 | strcasecmp lookup of named color, special case 6 | C |
| 0x7000bfaf48 | calls f_700185a150 with id +0x9c on +0x4f8c8 object | I |
| 0x7000bfb03c | three-way strcmp comparison returning -1, 0 or 1 | C |
| 0x7000bfb2d0 | returns early if dword +0xb0 equals argument, else updates colors | I |
| 0x7000bfb430 | rebuilds +0x4f8c0 textures: parses color then updates resources | I |
| 0x7000bfb754 | byte-swaps color dword +0x9c and calls f_70007ad3b4 | I |
| 0x7000bfb8ac | copies 3 color bytes from +0x2d8 into local +0x1d | I |
| 0x7000bfba48 | resets team-color object +0x4f8b8 and re-registers callbacks | I |
| 0x7000bfbe0c | reads flag +0x2b of +0x4f8b8, calls f_70004b4790 | I |
| 0x7000bfc17c | sets uniform color and warns if target is not a uniform | C |
| 0x7000bfd3ec | deleting destructor: base teardown then frees object | C |
| 0x7000bfd570 | returns zero | H |
| 0x7000bfd578 | calls f_7000c7e240 with id 0x1b, returns 0 | I |
| 0x7000bfd59c | calls f_7001824b74(0x4f), returns whether result above 0 | I |
| 0x7000bfd5bc | calls f_7001824b74(0x50), returns whether result nonzero | I |
| 0x7000bfd5dc | pushes bytes +0x2ae0/+0x2ae1 into settings 0x51/0x52 | I |
| 0x7000bfdcd0 | mirrors setting 0x50 and rebuilds label with %dst | C |
| 0x7000bfdd28 | parses int, sets setting 0x50/0x52, rebuilds %dst label | C |
| 0x7000bfddb8 | parses int, updates setting, rebuilds %dst label | C |
| 0x7000bfde48 | parses int, updates setting and formats %dst message | C |
| 0x7000bfe0f0 | constructor: calls f_7000c7bd20 then clears +0x29e0/+0x2ae0 | I |
| 0x7000bfe74c | deleting destructor: f_7000c7be24 teardown then frees object | C |
| 0x7000bfeb70 | constructor: memsets 0x640 bytes at +0xa0, clears +0x98 | C |
| 0x7000bfebb0 | virtual update: reinitializes 0x640-byte block at +0xa0 | C |
| 0x7000bfed88 | compares handles then calls color helpers, base teardown | I |
| 0x7000bfefe8 | deleting destructor: base teardown then frees object | C |
| 0x7000bff170 | scout assignment update reading bytes +0x58b and +0x59b | C |
| 0x7000bff3a0 | clears byte flag at +0x58c | I |
| 0x7000bff3b4 | checks index +0x599 and flag +0x58b, reads +0xe8/+0x100 | I |
| 0x7000bff410 | parses argument and compares dword +0x148 with it | I |
| 0x7000bff48c | checks pointer in index slot +0xe8/+0x100 for +0x599 | I |
| 0x7000bff534 | calls f_7000c02268 and returns 0 | I |
| 0x7000bff54c | reads index +0x599, calls f_7000c021a4, loads +0x118 field | I |
| 0x7000bff598 | indexes table at +0xe8 by +0x592, calls f_7000c02344, clears +0x0 | I |
| 0x7000bff690 | guarded by byte +0x58b, resolves entry via f_7000c021a4 and rewrites it | I |
| 0x7000bff7f4 | indexes +0x118 table by byte +0x598, calls f_700076194c | I |
| 0x7000bff8b0 | resolves list via f_7000c021a4, returns byte +0x120 of entry | I |
| 0x7000bff8f8 | tests mode byte +0x58b and index +0x599 against 2 | I |
| 0x7000bff93c | logs each entry of the +0x58b list with f_7000c02790 | C |
| 0x7000bffacc | atoi parses argument text, applies it via f_70008bbb90 | I |
| 0x7000bffbd4 | loads entry at +0x118 and returns f_7000761cf8 bit | I |
| 0x7000bffc08 | queries f_700088e520, applies +0x59a byte via f_70008bb200 | I |
| 0x7000bffc64 | forwards to f_7000c01260 and returns 0 | I |
| 0x7000bffc84 | selects +0xe8 or +0x100 by +0x58b, tests pointer | I |
| 0x7000bffcc0 | atoi parses argument and uses its low byte | I |
| 0x7000bffd3c | returns byte +0x123 of the entry indexed by +0x598 | I |
| 0x7000bffd70 | stores atoi result in +0x594 when it is 0 or 1 | I |
| 0x7000bffdac | stores atoi result in +0x595 when below 4 | I |
| 0x7000bffde8 | sets flag +0x58a, stores f_7000c021a4 result at +0x598 | I |
| 0x7000bffe1c | copies bytes +0x8/+0x9 of entry into +0x121/+0x122 | I |
| 0x7000bffe70 | reads halfword +0x1d6 of entry, sets flag +0x58c | I |
| 0x7000bffeb4 | reads a 16-bit value through f_70008bbc30 and compares with 2 | I |
| 0x7000bfff00 | derives +0x59a state from bytes +0x123/+0x133/+0x143 | I |
| 0x7000bfff44 | reads 16-bit arg via f_70008bbc30, updates +0x58b/+0x59b state | I |
| 0x7000bffff0 | atoi parses index, resolves it with f_7000c021a4, walks entry | I |

</details>
