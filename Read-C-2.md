_This page is generated from `work/map/index/` (and `work/map/saves/schema.json` for Save schema) by `tools/map_functions_doc.py`, built from the game's own code and saves with `tools/map_roles.py` and `tools/save_schema.py`. Edit the tool, not this page._

Region C, part 2 of 2: **2,557 functions** read from their own code (229 confirmed by a string or a named callee, 2,301 inferred from the operations, 27 guesses). These are leads, not verified facts; the audit is on [Read roles](Read-roles).

Rows are in address order and folded in 256 KB bands; open the band you need. The columns are the address, the role in plain words, and the tag that says how the reader justified it.

<details>
<summary>0x7000dc0000 – 0x7000dfffff · 84 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000dec550 | entry writer using 16-bit tables via f_7000de9b70 and f_7000de9b94 | I |
| 0x7000dec8a0 | recursive entry copy over the +0x40 and +0x48 tables | I |
| 0x7000decb1c | keyed lookup via f_7000deaa60 then f_70012e8170 and f_70012e8820 | I |
| 0x7000decc2c | compares 32-bit key then calls f_70012e8170 and f_70012e8820 | I |
| 0x7000decd08 | vtable slot 5: queries f_7001824b74 with 0x13 and maps result 1..6 | I |
| 0x7000decdb0 | transfers +0x10 into a slot via f_700055b040 and clears source | I |
| 0x7000dece50 | same transfer helper using f_700055b040, clears source slot | I |
| 0x7000decef0 | hash lookup in table +0x2a0 returning bucket or +0x28 | I |
| 0x7000ded060 | name normalisation: memset, strncpy then f_7000dee050 per byte | I |
| 0x7000ded1c0 | maps every byte of the string through f_7000dee050 | I |
| 0x7000ded210 | hash lookup against the +0x2c8 table | I |
| 0x7000ded380 | hash lookup at +0x2a0 followed by a long insert path | I |
| 0x7000ded940 | copies and normalises a name string with memset and strncpy | I |
| 0x7000deda30 | name copy plus very long bulk path, null-guarded | I |
| 0x7000dee9b0 | hash map insert: probes buckets, may grow through __next_prime | C |
| 0x7000deed50 | allocates a bucket array of 8-byte entries via f_700055b040 | I |
| 0x7000deeff0 | second hash map insert growing through __next_prime and f_7000def390 | C |
| 0x7000def390 | allocates the bucket array then tail-calls f_70000001d0 | I |
| 0x7000def7b0 | returns the pointer x0 plus 0xc29 | I |
| 0x7000def7c0 | clamps index to 40, selects table +0x228 or +0x370 | I |
| 0x7000def834 | returns x1 when x0 is 0, otherwise x0 plus 2 | I |
| 0x7000def844 | splits a value around 2 into the two out parameters | I |
| 0x7000def868 | reads flag byte at +0xa2 with f_70018450e8 fallback | I |
| 0x7000def8c8 | same +0xa2 flag accessor with f_70018450e8 fallback | I |
| 0x7000def92c | returns 0; empty virtual stub | H |
| 0x7000def934 | returns 0; empty virtual stub | H |
| 0x7000def93c | returns 0; empty virtual stub | H |
| 0x7000def944 | returns 0; empty virtual stub | H |
| 0x7000def94c | returns 0; empty virtual stub | H |
| 0x7000def954 | returns 0; empty virtual stub | H |
| 0x7000def95c | returns 0; empty virtual stub | H |
| 0x7000def964 | returns 0; empty virtual stub | H |
| 0x7000def984 | vtable destructor: calls f_7000def980 then frees this | I |
| 0x7000defed8 | large initialiser building records via f_7000deff40 and f_7000df0c00 | C |
| 0x7000df0950 | allocates a string of x2 over 32 characters via operator new | I |
| 0x7000df0b20 | copy-constructs a record copying +0x0, +0x8, +0x410 and +0x10 | I |
| 0x7000df0c00 | same record copy including +0x410 pointer and +0x10 field | I |
| 0x7000df0cc0 | constructs a tag-5 variant record with payload x1 | I |
| 0x7000df0d00 | constructs a tag-3 variant record from x1 and x2 | I |
| 0x7000df0d20 | constructs a tag-4 variant record from x1 and x2 | I |
| 0x7000df0d40 | constructs a tag-5 variant record from x1 and x2 | I |
| 0x7000df0d60 | constructs a tag-6 variant record from x1 and x2 | I |
| 0x7000df0d7c | constructs a tag-7 variant record with 8-byte payload | I |
| 0x7000df0d98 | constructs a tag-8 variant record with 8-byte payload | I |
| 0x7000df0db4 | constructs a tag-9 variant record with zero payload | I |
| 0x7000df0dd4 | constructs a tag-1 record with payload x1 and x2 | I |
| 0x7000df0df8 | constructs a tag-6 record with 8-byte field at +0x8 | I |
| 0x7000df0e18 | constructs a tag-7 record from x1 and x2 | I |
| 0x7000df0e50 | constructs a tag-11 record copying a 32-bit payload | I |
| 0x7000df0e74 | constructs a tag-12 variant record from x1 and x2 | I |
| 0x7000df0e90 | constructs a tag-9 variant record with zero payload | I |
| 0x7000df0eb0 | constructs a tag-12 variant record from x1 and x2 | I |
| 0x7000df0ed0 | constructs a tag-10 record and copies a small string | I |
| 0x7000df0f50 | constructs a tag-10 record, terminates the copied string | I |
| 0x7000df0fd0 | constructs a record, starts tag 0xa and ends tag 0xb | I |
| 0x7000df1080 | constructs a record ending with the tag 11 value | I |
| 0x7000df1124 | copies a record then strcpys through +0xaa0 when tag is 11 | I |
| 0x7000df11cc | strcpy of the +0xaa0 payload into offset +0x10 | I |
| 0x7000df1240 | same payload copy, converts the length to float | I |
| 0x7000df12c4 | constructs a tag-5 record with 32-bit payload x1 | I |
| 0x7000df12e8 | constructs a tag-6 record copying x1 into +0x8 | I |
| 0x7000df1308 | payload copy helper returning the byte at +0x9 | I |
| 0x7000df138c | second payload copy helper returning the +0x9 flag | I |
| 0x7000df1410 | payload copy converting the +0x9 flag to an integer | I |
| 0x7000df1494 | payload copy returning a sign-extended 64-bit value | I |
| 0x7000df151c | payload copy then returns the 32-bit field at +0x10 | I |
| 0x7000df1590 | initialises a static record and registers itself at base+0x6e0 | I |
| 0x7000df1b00 | memcpy of a payload shortened by 9 bytes | I |
| 0x7000df1be4 | releases cached buffers, guarded by __cxa_guard_acquire | C |
| 0x7000df1d30 | memcpy with length x2 minus 9 then plus 8 | I |
| 0x7000df1e90 | formats a 16-byte key and creates a node via operator new | I |
| 0x7000df2430 | compares tag names with strcmp then walks the +0x20 buffer | C |
| 0x7000df26a8 | three-way switch on x2 writing +0x30 from x1 | I |
| 0x7000df2774 | writes a 4-byte value at +0xc via f_7000df1d30 | I |
| 0x7000df2818 | tag writer: strncmp and strncpy feeding f_7000df2430 | C |
| 0x7000df2a2c | strncmp over the buffer span from +0x20 to +0x30 | C |
| 0x7000df2ab0 | clears many fields from +0x28 through +0xb0 | I |
| 0x7000df2b10 | sets vtable from +0xab0 and releases +0x58 via f_70015410b4 | I |
| 0x7000df2b8c | destructor: calls f_7000df2b10 then frees the object | I |
| 0x7000df39bc | looks up global id 0x13 twice, stores low byte at +0xc | I |
| 0x7000df64d8 | reads +0xae0 object and sets flags 0x2b0/0x2b1 | I |
| 0x7000df68c0 | fills a summary record: float at +0x68, pointers at +0x70 | I |
| 0x7000df6be0 | reads +0xae0, sets flags 0x2b0/0x2b1, long telemetry body | I |
| 0x7000df9068 | clears flags 0x2b0 and 0x2b1 via f_70005e69d0 | I |

</details>
<details>
<summary>0x7000e00000 – 0x7000e3ffff · 112 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000e01530 | rebuilds a string: strlen then memmove inside its buffer | I |
| 0x7000e01680 | tests two predicates then dispatches through f_7000a3b7e0 | I |
| 0x7000e077e0 | returns whether global 0 low byte differs from 8 | I |
| 0x7000e0f820 | zeroes two output ints then checks two predicates | I |
| 0x7000e0f980 | reads +0x678 then +0x9c8, calls f_70000b2000 | I |
| 0x7000e233f0 | walks a 0x340-byte table clearing 16-bit fields, then frees | I |
| 0x7000e23cec | clears +0x708/+0x728 and tail-calls f_7000df0950 | I |
| 0x7000e24700 | scene setup: f_7000df0e34, f_7000df0aa0, then indirect dispatch | I |
| 0x7000e2594c | bounds-checks x1<=3 then indexes the +0xbc0 table | I |
| 0x7000e25bb0 | indexes the +0xbc4 table by an 8-bit key in the +0x140 block | I |
| 0x7000e25d40 | copies the +0x40 buffer of +0x38 bytes into a new[] block | I |
| 0x7000e25fe0 | switches on x2 values 0x4b/0x3e/0x3d over the +0x140 block | I |
| 0x7000e26134 | calls f_7000a1bbb4 and f_7000e26460, tests a returned bit | I |
| 0x7000e261f8 | reads the +0x928 object, calls f_70003461e4, selects 0x1d or 0x1e | I |
| 0x7000e26460 | reads the +0xfd0 pointer, calls f_7000a6d050 | I |
| 0x7000e265b0 | checks byte +0x1169 then queries f_70009b69f8 | I |
| 0x7000e26604 | fills a record from +0x14 to +0x98 with defaults | I |
| 0x7000e26690 | destructor: frees the +0x58 list, tail f_7000dc8610 | I |
| 0x7000e268ac | deleting destructor: f_7000e26690 then free | I |
| 0x7000e26de8 | compares f_7000819fc8 16-bit result with the key at +0x14 | I |
| 0x7000e26e4c | stores f_7000819fc8 low 16 bits at +0x14 | I |
| 0x7000e26e80 | compares the key with +0x38 and scans the +0x40 buffer | I |
| 0x7000e26efc | calls f_7000a46f28 and f_7000346090, ends in f_7000e28640 | I |
| 0x7000e27020 | validates +0x14 and +0x38 then stores mode 5 at +0x10 | I |
| 0x7000e27070 | sets mode 6 and clears byte +0x35 of the +0xac8 object | I |
| 0x7000e270a4 | clamps the +0x88/+0x8c counter pair | I |
| 0x7000e270dc | compares the two ints at +0x28 and +0x2c | I |
| 0x7000e270f4 | decrements the +0x2c counter when it is nonzero | I |
| 0x7000e2710c | increments the +0x2c counter up to 9 | I |
| 0x7000e27148 | sets state 2 at +0xc and +0x14, calls f_7000e27ba0 | I |
| 0x7000e27ba0 | clears the +0x58 list, frees entries, calls f_7000d1cd98 | I |
| 0x7000e28210 | resets the header to 0x01000100 and frees the +0x58 list | I |
| 0x7000e2832c | sets state 3 on the +0x98 object, tail f_700089d4e0 | I |
| 0x7000e283d0 | validates the three ints at +0x8, +0x10, +0x18 | I |
| 0x7000e28640 | copies a 0x148-stride array into a new[] block, then dispatches | I |
| 0x7000e28ba4 | stores a pointer at +0x958 and fills +0x16/+0x36/+0x38 | I |
| 0x7000e28cb0 | resets via f_7000df0e34/f_7000df0aa0 then calls f_7000339338 | I |
| 0x7000e28e24 | zeroes +0x300/+0x3a0 and installs two pointers from f_700178d8a0 | I |
| 0x7000e28f3c | virtual call slot +0x6b0, result stored at +0x78 | I |
| 0x7000e290dc | allocates a large object, passes it to f_7001793608 | I |
| 0x7000e2910c | releases the +0xa8 and +0xc0 objects through f_70018c3290 | I |
| 0x7000e29148 | if +0x90 is set, allocates 0x40 bytes and initialises it | I |
| 0x7000e29224 | destroys the +0x78 object, clears the pointer, frees buffers | I |
| 0x7000e29620 | virtual call +0x6f8, then resets the +0x3a0 object | I |
| 0x7000e29ec0 | copies a struct from x1 into x0 using operator new[] | I |
| 0x7000e2a150 | builds a large structure with operator new[] and f_700056e7a0 | I |
| 0x7000e2aac0 | large geometry routine calling f_7000e2b8a0 and f_70013ed5fc | I |
| 0x7000e2b8a0 | vector float math: subtract then two fused multiply-adds | I |
| 0x7000e2ba34 | returns the pointer at +0x9a8 through x0 | I |
| 0x7000e2ba60 | caches the +0xb28 object at *x19 and sets flag 1 | I |
| 0x7000e2bb40 | clears the +0x5e0 pointer, clears flag 1, tail f_7000d1b8d8 | I |
| 0x7000e2bc04 | deleting destructor: f_7000e2bb40 then free | I |
| 0x7000e2c340 | resets five subsystems from f_7000d81dd8 through f_70017b6a44 | I |
| 0x7000e2ca0c | reads the +0x6f8 manager, calls f_7000d83330 and virtual +0x100 | I |
| 0x7000e2ce60 | guards on the +0xad0 object then calls f_70010e6780 | I |
| 0x7000e2d090 | gated by f_70000a8ef0, drives f_7000427f28 and f_7000428390 | I |
| 0x7000e2d700 | gated by f_70000a8ef0, calls f_7000427f28 and f_70004272f4 | I |
| 0x7000e2da50 | scene build: f_70001db950, f_70001e3f98, clears flag 0x2a2 | I |
| 0x7000e2e3b8 | constructs two sub-objects of 0x40 and 0x38 bytes at +0x80 | I |
| 0x7000e2e4b0 | large vtable handler querying id 0x13, calls f_7000a47490 | I |
| 0x7000e2faf0 | appends a 0x20-byte entry to the +0xb58 vector | I |
| 0x7000e2fc20 | stores x19 into a byte field when x2 is 6 or 1 | I |
| 0x7000e2fcb0 | memmoves entries out of the +0x408 table | I |
| 0x7000e2fd78 | deleting destructor: f_7000d4cd4c then free | I |
| 0x7000e2fe7c | memsets a 0x5b0 record and installs the default slot names | I |
| 0x7000e30068 | mode setup: clears +0x42a, runs f_7000dcfcd4 chain, sets state 9 | I |
| 0x7000e3298c | inverts the virtual +0xc8 test, calls f_7000dd2674 | I |
| 0x7000e3307c | switch on x0 in 0x69..0x6f stores 2 or 0 at +0x190 | I |
| 0x7000e33150 | virtual +0xc8 test then f_700184ac24 and f_70000c1230 | I |
| 0x7000e33588 | guards +0x416, tests +0x84 plus 2, clears +0x514 | I |
| 0x7000e33768 | reads the +0x688 object, stores +0x3da and state +0x240 | I |
| 0x7000e33aa8 | guards +0x416/+0x394, calls f_7000e359e0, dispatches virtual +0x1e8 | I |
| 0x7000e33bb8 | passes a +0x68 flag comparison to f_700181c83c | I |
| 0x7000e33c34 | virtual +0x70 then f_7000e43584/f_7000e43678, tail f_70003e1ef4 | I |
| 0x7000e34ba4 | copies +0x28 to +0x2e60 and sets two flag bytes | I |
| 0x7000e34bc4 | on x0==0x184 copies 24 bytes into +0x2f0c | I |
| 0x7000e35970 | clears +0x20, +0x378, +0x471, +0x5a0 and seeds +0x3514 | I |
| 0x7000e35990 | tests state +0x8 against 0xd, sets +0x43f and +0x9c | I |
| 0x7000e3667c | event handler for codes 0..8, calls f_7000dd36f0 | I |
| 0x7000e36e04 | sets +0x168 for codes 0x2c1/0x2c2, tail f_7000e46e50 | I |
| 0x7000e36f28 | switch on the x1 codes 1..3, calls f_700032a000 | I |
| 0x7000e37038 | tests +0x68 and 3.0f, calls f_7000206020 | I |
| 0x7000e38b10 | reads +0x660, calls f_70000c1230(7) then f_700032a000 | I |
| 0x7000e38cd4 | stores f_70000a9420(1) at +0x67c, calls f_7000e45384 | I |
| 0x7000e38df4 | fills a 4-entry table at +0x1588 from x1+0x10 | I |
| 0x7000e38f14 | sets +0x1fc from code 0x1f..0x21 and a flag byte | I |
| 0x7000e38f60 | clears flag bytes +0x3f3, +0x3f5, +0x449, +0x490, +0x491 | I |
| 0x7000e39050 | play handler clearing +0x114 and calling f_700032a000 | I |
| 0x7000e39b60 | branches on f_70000aa500, else dispatches virtual +0x318 | I |
| 0x7000e39df4 | indexes the +0x720 table by byte +0xa into +0x1e4 | I |
| 0x7000e3ab70 | switch on x1+0x14 values 0..8, calls f_7001657330 | I |
| 0x7000e3b1c0 | sets +0x3f6/+0x3f7 then reads f_70016703f0 result +0x8 | I |
| 0x7000e3bf00 | sets +0x491 or +0x2e44 from the +0x4 byte of x1 | I |
| 0x7000e3bf58 | stores f_7000e462cc result at +0xec, compares f_7000e465cc with 4 | I |
| 0x7000e3c070 | gates on +0x3e0/+0x409 and x0==0xfc, then table index | I |
| 0x7000e3ccf0 | copies three fields to +0x3cc/+0x2e44/+0x2e48, picks 6 or 0x28 | I |
| 0x7000e3d404 | reads the +0x394 object +0x5b0 field, calls f_700032a000 | I |
| 0x7000e3d474 | tests +0x4==1 and +0x30==0x15, sets +0x3f8 | I |
| 0x7000e3d4f4 | guards +0x3f5, calls f_7000e45140, dispatches virtual +0x390 | I |
| 0x7000e3d68c | guards +0x485/+0x394, reads +0x470, calls f_7000dd36f0 | I |
| 0x7000e3dc40 | checks +0x416 and +0x402 then clears +0x416 | I |
| 0x7000e3e1bc | large handler: f_700181c83c guard, f_7000ed2780, virtual +0x80 | I |
| 0x7000e3f3f8 | sets +0x47f=1, calls f_7000ddd4a4 and f_7000ddbbb8 | I |
| 0x7000e3f69c | tests +0x310==0xb, copies the +0x331 byte to +0x45c | I |
| 0x7000e3f6f4 | tests state +0x8==0xe then sets +0x416 | I |
| 0x7000e3f774 | virtual +0x130 then f_7000d16568 and f_7000d19630 | I |
| 0x7000e3f8c4 | on flag x1 copies +0x68 into +0x114, calls f_7000ddb020 | I |
| 0x7000e3f94c | switches on *x1 equalling 3 or 5, calls f_7000dcd510 | I |
| 0x7000e3f9f4 | increments one of two +0x658 counters, sets +0x404 | I |
| 0x7000e3fa2c | virtual +0xf0 then tests the result against 4 | I |
| 0x7000e3fb14 | copies x1 into +0x328 and one of the +0x730 counters | I |
| 0x7000e3fb30 | large event handler testing x0==0x167, calls f_7000dd2674 | I |

</details>
<details>
<summary>0x7000e40000 – 0x7000e7ffff · 301 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000e404e4 | marks a +0x780 table slot when the x1 flags allow | I |
| 0x7000e40550 | compares the +0x780 counter with x1+0x10, dispatches +0x3e0 | I |
| 0x7000e4059c | stores x1 into +0x17c/+0x180 for events 0x2a8/0x2a9 | I |
| 0x7000e405c4 | on x1+0x10==7 clears +0x416 and sets +0x486 | I |
| 0x7000e405e0 | uses the +0x68 flag, calls f_70002803f0 and f_700028f184 | I |
| 0x7000e406e8 | sets +0x3d0 from an x1 byte, dispatches virtual +0x3f0 | I |
| 0x7000e4071c | copies x1+0xc into +0x2b4 behind two flag tests | I |
| 0x7000e40880 | copies the x1 value into +0x2f58 when its flag is set | I |
| 0x7000e40894 | copies +0x520 to +0x524 and reads +0x240 | I |
| 0x7000e40908 | walks +0xb40 to the +0xc0 object +0x32c, dispatches +0x268 | I |
| 0x7000e4097c | checks two flag bytes then calls f_7000dcd510 via +0x960 | I |
| 0x7000e409c8 | on x1+0x8==1 clears the +0x3514 counter, tail f_70003e5444 | I |
| 0x7000e4172c | initialises a record: zeroes +0x14..+0x30, stores x8 at +0x10 | I |
| 0x7000e41754 | returns the smaller of byte +0x3b4 and 5 | I |
| 0x7000e41780 | queries ids 1 and 2, returns whether they differ | I |
| 0x7000e417c0 | compares the byte flag of global id 0x13 with 6 | I |
| 0x7000e41810 | returns the +0xc field when x1 is at most 1 | I |
| 0x7000e41840 | forwards to f_70002803f0 then tail-calls f_7000289458 | I |
| 0x7000e41860 | frees the whole linked list hanging off +0x10 | I |
| 0x7000e418b4 | virtual +0x1c0, then f_700184afa0 and f_700183f6e4 | I |
| 0x7000e41a00 | guards byte +0x41, resets the buffer through f_70003e1fcc | I |
| 0x7000e41ae0 | reads the 16-bit result of f_7001854000, calls f_7000dd2674 | I |
| 0x7000e41d40 | handler on +0x68 and +0x660, calls f_70001db950 and f_70001e23d8 | I |
| 0x7000e42684 | returns the low bit of f_700027c760 only when f_70002803f0 is set | I |
| 0x7000e426c0 | tests x1 against a 0x3a-bit mask, calls f_700183f6e4 | I |
| 0x7000e42878 | maps x1 value 0 to 1, 1 to 0, else -2 | I |
| 0x7000e42890 | queries the +0x18 object for code 0xbb, calls f_700066cc70 | I |
| 0x7000e42a5c | reads the +0x998 context, calls f_7000dd61fc and f_700066c834 | I |
| 0x7000e42bf4 | guards on f_7000dcfcd4 then calls f_7000ddb020 and f_7000ddae9c | I |
| 0x7000e43584 | walks the +0x698 list, calls f_700015f5f0 | I |
| 0x7000e43678 | walks the +0x698 list, calls f_70001607e8 and f_7000160810 | I |
| 0x7000e437e8 | clears +0x40e, stores +0x214, calls f_7000e42c90 | I |
| 0x7000e43c00 | forwards x1 and x2 to virtual slot +0xf8 | I |
| 0x7000e43cc0 | calls virtual +0xf8 and clamps the value it returns | I |
| 0x7000e43d54 | guards +0x3d2, virtual +0xc0 then reads byte +0x12 | I |
| 0x7000e43e40 | tests the sign of the +0x170 and +0x11d0 flags | I |
| 0x7000e43f40 | resolves a handle via f_70018450e8/f_7001843da0, compares with 9 | I |
| 0x7000e44008 | clamps x1 between 0x44 and 0x6a | I |
| 0x7000e44024 | returns the +0x400 byte, or 2 when +0x40f is set | I |
| 0x7000e44050 | clears +0x500 and +0x42e, calls f_70000c1230 with 3 | I |
| 0x7000e440f4 | maps x1 to a small state code, tail-calls f_7000dd36f0 | I |
| 0x7000e44110 | initialises a bitmask at +0x8c, calls f_70013f0574 | I |
| 0x7000e443f8 | queries f_700166a640 and checks the +0x402 byte | I |
| 0x7000e444b4 | resolves global id 9 then tail-calls f_70003e86d0 | I |
| 0x7000e444cc | virtual +0x208 then compares the returned float | I |
| 0x7000e44570 | guards +0x42a, resolves id 0x13, calls f_700183aab0 | I |
| 0x7000e4464c | tests +0x416/+0x402, calls f_70005e6b40 and f_70016703f0 | I |
| 0x7000e448dc | returns the +0x13d0 table entry indexed by x1 | I |
| 0x7000e448f8 | decodes an event word and compares its code with 0x17 | I |
| 0x7000e4494c | ball-fielded handler selecting 0x18 or 0x15, calls f_70000e8814 | I |
| 0x7000e44d70 | tests an event code in the range 0x2b..0x2d | I |
| 0x7000e44de8 | decodes an event word and compares its code with 0 | I |
| 0x7000e44e7c | reads the +0x142a flag table indexed by x1, may return 4 | I |
| 0x7000e44f4c | returns the +0x720 table entry indexed by x1 | I |
| 0x7000e44f6c | tests +0xc0==0x45 and an event code equal to 2 | I |
| 0x7000e44fc0 | guards +0x479, calls f_7000e45238 and f_70000a9420 | I |
| 0x7000e45140 | returns 1 when the +0x170 flag is negative | I |
| 0x7000e45238 | compares +0x16c with x1 and then an event code | I |
| 0x7000e45384 | reads the +0xa60 object +0xf0 field, calls f_700143db54 | I |
| 0x7000e454a4 | zeroes x1 and a float, then tests the +0x170 flag | I |
| 0x7000e45720 | tests the +0x13d0 entry against 0x1f and 0x14 | I |
| 0x7000e45764 | counts +0x2e74 and walks the +0x161c table | I |
| 0x7000e45974 | resolves the +0xf10 handle via f_70000c4650, tail f_700032a3ac | I |
| 0x7000e459b0 | uses f_7000e45764 then f_70000c1230 and f_700032a3ac | I |
| 0x7000e45a90 | returns 1 when the x2 or x4 bits are set, else x20 | I |
| 0x7000e45af0 | branches on +0x465 and the +0x818 code, calls f_7000329ed4 | I |
| 0x7000e45cf8 | virtual +0xd8 then f_7000de8094 and f_7000dd36f0 | I |
| 0x7000e45ec0 | tests +0x2c8, calls f_7000329fb8, writes an out flag | I |
| 0x7000e46084 | clears the +0x2f28 record then calls f_700032abb0 and f_700032a130 | I |
| 0x7000e461b4 | resolves the +0xf10 handle, compares f_7000329fb8 with 3 | I |
| 0x7000e46224 | returns 3 unless +0x418 is clear and +0x2e70 at most 5 | I |
| 0x7000e462cc | computes a ball angle with acosf, asinf, sinf, cosf | I |
| 0x7000e465cc | returns 0 for a non-positive argument, else reads +0x300 | I |
| 0x7000e46784 | clamps the high-water mark between +0x3a0 and 0xb | I |
| 0x7000e467b8 | returns the smaller of x1 and 0xa | I |
| 0x7000e467c8 | large handler calling f_7000ddcdb4, f_7000ddb020 and f_7000ddc100 | I |
| 0x7000e46d50 | maps the +0x108 and +0x12c states to 1, 2 or -2 | I |
| 0x7000e46da4 | stores virtual +0x30 result at +0x33c, logs the manual fade | I |
| 0x7000e46e50 | guards +0x43e then calls f_7000d1fd84 and a virtual | I |
| 0x7000e46f1c | tests two bits of the +0x70 field after f_700181a6bc | I |
| 0x7000e46f6c | guards on +0x320, calls f_7000dd8518 and f_70006b3748 | I |
| 0x7000e4714c | calls f_7000329ecc then f_7000329d3c, excludes result 1 | I |
| 0x7000e471b0 | copies 0x18 bytes from x1 into x0+0x2fe8 | I |
| 0x7000e47254 | indexes +0x998 by +0x68 test, long float compare | I |
| 0x7000e48730 | compares +0x550 with +0x554-1, then a byte field | I |
| 0x7000e4878c | indexes eight-entry int table at +0xcd8 by x1-1 | I |
| 0x7000e487b0 | tests bit x1 below 0x22 in a mask | I |
| 0x7000e487cc | gathers values then tail-calls f_7001c1fbe0 with length 0xff | I |
| 0x7000e48974 | argument dispatch calling six f_7000ddXXXX event helpers | I |
| 0x7000e48eb0 | loops nine entries guarded by empty +0x2c8 | I |
| 0x7000e48f8c | virtual call at vtable+0xe0, compares result with 3 | I |
| 0x7000e49260 | guards flag +0x428 then calls f_700185c230 and f_70007703f0 | I |
| 0x7000e49430 | stores compare result byte at x19, calls f_70007703f0 | I |
| 0x7000e49524 | guards +0x428, calls f_700185c230 then f_70007703f0 | I |
| 0x7000e49664 | bounds x1<=8 and tests bit in +0x13d0 entry | I |
| 0x7000e49698 | 0x13 lookup, branches on result 6, returns base+index | I |
| 0x7000e4978c | looks up +0xda0 object, offsets result by 0x50 | I |
| 0x7000e49adc | float result from +0x42a flag via f_7000e49b74/e49c3c | I |
| 0x7000e49b74 | computes float from 0x13 lookup when +0x42a set | I |
| 0x7000e49c3c | same +0x42a guarded float computation, separate variant | I |
| 0x7000e49d10 | tests sign bit +0xa8 then resolves +0x998 and helpers | I |
| 0x7000e49ddc | 0x13 lookup guarded by +0x42a, returns summed index | I |
| 0x7000e49ec0 | compares id with 0x2c then calls two builder helpers | I |
| 0x7000e49f9c | jump table at +0x2f2 on x1-0x25 returns 0x14/0x15 | I |
| 0x7000e49fe0 | checks byte at +0x161c then f_70000c1230/f_700032a3ac | I |
| 0x7000e4a14c | range test between bounds at +0x11bc and +0x11c0 | I |
| 0x7000e4a178 | maps f_700066c9d0 result to 1 or 2, tail call | I |
| 0x7000e4a19c | tests +0x68 then calls f_7000d1cd78/f_70002059d0/f_700181c83c | I |
| 0x7000e4a204 | guards +0x428, compares 16-bit result from f_7001853010 | I |
| 0x7000e4a278 | three-way float compare of x0 and x1, returns -1/0/1 | I |
| 0x7000e4a2a0 | loop calling f_70004abf90 with 0x1c and 8 constants | I |
| 0x7000e4a320 | queries f_70000c1230 with id 0xb from +0x660 object | I |
| 0x7000e4a3c0 | float result from f_7001824b74/f_70006e1d48 chain, -1 default | I |
| 0x7000e4a5e8 | 0x13 lookup, type 6 branch, calls f_70006e948c | I |
| 0x7000e4a6b4 | guards +0x3d2 then virtual dispatch at vtable+0xc8 | I |
| 0x7000e4a7c4 | accumulates floats via +0x42a guarded 0x13 lookups | I |
| 0x7000e4a8e4 | interpolates float from three floats at x1+0/+4/+8 | I |
| 0x7000e4a9c4 | optional f_7001822a34 lookup then f_70007a9d74/f_70000a91c0 | I |
| 0x7000e4aa44 | optional lookup then range test x-2 <= 3 | I |
| 0x7000e4ab48 | bitmask test on x1 bounded by 0x28 | I |
| 0x7000e4ab68 | validates x1 then calls f_70007bdeb8 and f_70007bde50 | I |
| 0x7000e4ade0 | allocates 0x800 bytes for 0x100 records, calls f_700107bcd0 | C |
| 0x7000e4b078 | indexes pointer array at +0x18 by x1, calls f_7000197424 | I |
| 0x7000e4b23c | clamps x1 into range 0..7 | I |
| 0x7000e4b258 | lookup at +0x998 then tail f_70003e92f4 with +0xc | I |
| 0x7000e4b288 | buckets x1 by thresholds 0x9857, 0x946f, 0x9087 | I |
| 0x7000e4b400 | classifies float at +0x838 against 0.99 and 0.75 | I |
| 0x7000e4b484 | tests bits 0x1800000 of +0x74 against 0x800000 | I |
| 0x7000e4b508 | casts x1 via f_7001843da0 then f_700183bb44(0) | I |
| 0x7000e4b764 | reads object at +0xfd0 and its +0x8 field | I |
| 0x7000e4b7b4 | indexes by f_700066c9d0 then gathers via f_700181c83c | I |
| 0x7000e4b8fc | finds object, virtual call at +0x88, returns byte +0x16 | I |
| 0x7000e4b930 | picks one of two int tables at +0x2e2c/+0x2e34 | I |
| 0x7000e4b978 | calls f_700070ce04 then reads 16-bit field +0x150 | I |
| 0x7000e4b9c4 | virtual call at +0x100 then reads +0x2e70 | I |
| 0x7000e4bb50 | queries +0x660 object with ids 4 and 3 | I |
| 0x7000e4bba8 | maps x1==1 to 1, x1==0 to 0 | I |
| 0x7000e4bbc0 | optional f_700180ef20 lookup then f_700185be70/f_700180f528 | I |
| 0x7000e4bdf4 | guards +0x41b then calls f_7000dd5a70 on the context | I |
| 0x7000e4be3c | converts x1 via f_700183bb94(0xd), bounds result 0x31..0x59 | I |
| 0x7000e4bed0 | queries f_70003e93f0/f_700043b2d8 and inverts result | I |
| 0x7000e4bf44 | maps byte at +0x2fc to 2 or 3 | I |
| 0x7000e4bfa8 | resolves +0x68/+0x728 object then queries six helpers | I |
| 0x7000e4c2cc | increments counter from f_70003fe200 while below 9 | I |
| 0x7000e4c304 | sign bit +0xa8 guard then +0x998 resolution and helpers | I |
| 0x7000e4c4fc | same +0x728/+0xa8 guard walking the +0x998 container | I |
| 0x7000e4c6f4 | guards +0xa8 then calls f_7000e4c4fc and f_7000e4c304 | I |
| 0x7000e4c824 | selects offset 0x454 or 0x458 from x1 bit | I |
| 0x7000e4c870 | compares +0x2f4 with 0x15 then branches | I |
| 0x7000e4cac4 | reads +0x68 then calls four f_7000dd helpers | I |
| 0x7000e4cc00 | indexes +0x998 by +0x68 test then walk helpers | I |
| 0x7000e4cd34 | 0x13 lookup requiring type 4, reads +0x460 pointer | I |
| 0x7000e4cd98 | extracts 3-bit field at +0x61 high bits | I |
| 0x7000e4ce20 | guards 16-bit +0x0 then f_70001e3f98/f_70001e3d88 | I |
| 0x7000e4cea0 | reads +0x6b8 object field +0x20 and multiplies by 0xb60b | I |
| 0x7000e4cfe4 | looks up +0xda0 then walks 260 ops of container | I |
| 0x7000e4d3e8 | buckets a float against 16, 15, 14 thresholds | I |
| 0x7000e4d540 | maps +0x3f0 value to 0, 1 or 2 | I |
| 0x7000e4d580 | resolves +0x128 object then f_70001f7720/f_7000ed2780 | I |
| 0x7000e4d760 | popcounts bits of +0x9b8 then returns +0x14 count | I |
| 0x7000e4d86c | guards x1+0x30 then f_700183e8e0 with id 5 | I |
| 0x7000e4d930 | indexes +0x740 int array from f_70001e23d8 index | I |
| 0x7000e4dc48 | 0x13 lookup with type 6 branch | I |
| 0x7000e4dcd0 | bounds x2<=2 then f_70006b3748/f_70006abc34 | I |
| 0x7000e4ddf0 | same x2<=2 dispatch via f_70006b3748/f_7000446bec | I |
| 0x7000e4def8 | combines four argument test flags into one result | I |
| 0x7000e4df80 | tests +0x6b8 object then f_7000d43ce0/f_70016703f0 | I |
| 0x7000e4e01c | reads +0x18c after magic-multiplying index by 0xcccccccd | I |
| 0x7000e4e064 | maps x1 to 0, 1 or 2 | I |
| 0x7000e4e088 | destructor: calls f_70003d4138 then frees object | C |
| 0x7000e4e0ac | destructor: f_70003d4138 then free, f_70003e5418 cleanup | C |
| 0x7000e4e170 | hash table resize via operator new and __next_prime | C |
| 0x7000e4e4e0 | allocates aligned node block with bad_array_new_length guard | C |
| 0x7000e4e740 | copies table then rehashes via f_7000e4e170 | C |
| 0x7000e4e958 | stores +0x10 offset at x0 and clears +0x538 | I |
| 0x7000e4e98c | constructor installing offset +0x8e0 then tail f_70003d4e8c | I |
| 0x7000e4e9c4 | releases object at +0xaa0 via virtual slot +0x8 | I |
| 0x7000e4e9fc | binds slots 0x1c and 0x16e to x1 fields | I |
| 0x7000e4eb10 | queries virtual slot +0x20, stores flag at +0x538 | I |
| 0x7000e4eb50 | checks +0x13 flag then f_70018688e4 and f_7000e4f0a8 | I |
| 0x7000e4ec08 | seeds srand from time, compares state 0x10e, fades | C |
| 0x7000e4ecfc | switch on ids 0x134, 0x135, 0x25a, 0x25c | I |
| 0x7000e4ed54 | branches on id 0x267 to two different tails | I |
| 0x7000e4ed74 | unbinds slot 0x1c then handles +0x538 flag | I |
| 0x7000e4f044 | forwards x1+0x8 to f_70003dfc0c and returns 1 | I |
| 0x7000e4f0a8 | maps id 5 to 0x13, reads +0x120, casts result | I |
| 0x7000e4f134 | links node into list at +0x88, tail f_70005e6830 | I |
| 0x7000e4f1b0 | destructor clearing +0x8 and unbinding slot 0x2ba | I |
| 0x7000e4f248 | deleting destructor: calls f_7000e4f1b0 then frees | C |
| 0x7000e4fb30 | virtual update: memmove then f_7000dd5b20 dispatch | C |
| 0x7000e501d8 | sets flags +0x28/+0x29 from virtual slot +0x30 | I |
| 0x7000e50248 | copies ints at +0x18, +0x1c, +0x20 to outputs | I |
| 0x7000e50264 | switch on ids 0x155/0x299, forwards to f_700112d428 | I |
| 0x7000e50660 | zeros fields, binds slots 0x11e and 0x123 | I |
| 0x7000e506ec | destructor unbinding slots 0x11e/0x123 and freeing | C |
| 0x7000e50794 | lazily allocates and constructs object at +0xab0 | I |
| 0x7000e507dc | destroys and clears object at +0xab0 | C |
| 0x7000e5146c | switch on ids 0x121/0x122/0x2c3 to four builders | I |
| 0x7000e5184c | resolves +0x998 then builds array via f_7000e53230 | I |
| 0x7000e51cd0 | 0x13 lookup then large builder with operator new[] | I |
| 0x7000e52960 | clears +0x24 then large evaluation via f_70000a7f60 | I |
| 0x7000e52fe4 | clamps float against 11.0 and zero, then rebuilds | I |
| 0x7000e530e0 | rebuilds array of count at +0x0 via operator new[] | C |
| 0x7000e53230 | copies count-at-+0x0 array into fresh storage | C |
| 0x7000e533e0 | switch x1 in 0..4 then calls f_70000a82f0 | I |
| 0x7000e535cc | initialises +0x1b000+0xa8 and stores pointer at +0x58c | I |
| 0x7000e53620 | runs four sub-initialisers in sequence | I |
| 0x7000e53654 | large init: memset/memcpy at +0x25f34 then f_7000e54c00 | C |
| 0x7000e54080 | computes index times 100 and stores at +0x290 | I |
| 0x7000e543a4 | gathers three subobjects at +0x57c/+0xd38/+0xe64 | I |
| 0x7000e545f0 | fills +0x2e4 from six helper calls over +0x25000 | I |
| 0x7000e54c00 | iterates 0x17 records at +0x1b000 via f_70017cee44 | I |
| 0x7000e55584 | optional lookup then f_7001822a8c/f_7001822ab8 sequence | I |
| 0x7000e557b0 | walks +0x25fbc list with casts from f_700184aca0 | I |
| 0x7000e55c80 | fills +0x2fc record and copies a name via strcpy | C |
| 0x7000e56068 | reads +0x2fc record then f_700076e290/f_700184aa20 | I |
| 0x7000e562b0 | updates counters at +0x25f5c for x1 above 1 | I |
| 0x7000e5640c | full rebuild running four sub-builders then lookups | I |
| 0x7000e56e4c | clears out pointers then calls f_700181a6bc | I |
| 0x7000e56f64 | validates x1<4 and x2<0x17, writes x4 | I |
| 0x7000e56fd0 | bounds x1<4 and x2<0x17, compares via f_70018450e8 | I |
| 0x7000e57048 | writes x8 through x4 then bounds via f_70018450e8 | I |
| 0x7000e57528 | loads +0x6a0 object then compares float with zero | I |
| 0x7000e578c0 | looks up +0xda0 then casts via f_7001843da0/f_700183bb94 | I |
| 0x7000e57a18 | resolves +0x120 entry then reads float at +0x190 | I |
| 0x7000e57a98 | 0x13 lookup then f_7001822a34/f_70006e2f54 build | I |
| 0x7000e57d70 | nine-entry table at +0xe10 selected by x1-0xa | I |
| 0x7000e57da0 | walks +0x998 container via f_70001e23d8 and casts | I |
| 0x7000e58190 | sibling +0x998 walk reusing f_70001e23d8 casts | I |
| 0x7000e58590 | third +0x998 walk variant with six helpers | I |
| 0x7000e58990 | fourth +0x998 walk variant with six helpers | I |
| 0x7000e58d90 | same walk plus extra f_7000d1cd98 lookup | I |
| 0x7000e592e0 | increments counter at +0x25f9c indexed by x1 | I |
| 0x7000e59390 | increments counter at +0x25fa4 indexed by x1 | I |
| 0x7000e59440 | increments counter at +0x25fac indexed by x1 | I |
| 0x7000e594f0 | guards byte +0x1f then fills +0x26000+0x28c | I |
| 0x7000e59844 | selects int at +0x1b060 by x1 then returns +0x8 | I |
| 0x7000e59890 | selects int at +0x26300 group by x1 | I |
| 0x7000e598b8 | selects int at +0x26318 group by x1 | I |
| 0x7000e598e0 | selects int at +0x2630c group by x1 | I |
| 0x7000e59908 | returns LD32 at x0+0x26324 | I |
| 0x7000e59920 | guards x2 then calls f_700185c420 and f_7000ed2780 | I |
| 0x7000e59ae0 | memmoves 0x48 bytes then calls five helpers | C |
| 0x7000e5efbc | binds slot 0x1b8 via f_70005e8834 | I |
| 0x7000e5f044 | checks slot id 0x1b8 from f_70005e8890 | I |
| 0x7000e5f0bc | binds slots 0x1b/0x30 then tail f_7000e603b8 | I |
| 0x7000e5f7f8 | unbinds slots 0x1b/0x30 and clears 0x2004 bytes | C |
| 0x7000e5fdd0 | linear search of up to 0x3ff entries from x0+0x10 | I |
| 0x7000e5fe30 | scans up to 0x3ff records comparing field with x1 | I |
| 0x7000e5fe80 | same 0x3ff scan loop, second variant | I |
| 0x7000e5fed0 | same 0x3ff scan loop, third variant | I |
| 0x7000e5ff20 | inserts id/value pair into ring table at +0x2000 | I |
| 0x7000e5ff60 | scans 0x2000 bytes clearing matching 8-byte entry | I |
| 0x7000e5ffa8 | memsets 0xa00 bytes and fills -1 sentinels | C |
| 0x7000e60064 | appends id/value pair while count at +0x80 below 16 | I |
| 0x7000e60090 | searches entry list at +0x0 matching x1 | I |
| 0x7000e600f0 | scans list at +0x4 for a matching id | I |
| 0x7000e60150 | finds entry by id and returns its payload int | I |
| 0x7000e60190 | dispatches on x2 below 9 via f_7001356190 | I |
| 0x7000e602c0 | checks counter at +0xaac indexed by x2<=9 | I |
| 0x7000e603b8 | binds slot 0x144 to x1+0x1c8 | I |
| 0x7000e603d0 | handler for message 0x144 dispatching to f_7000e60190 | I |
| 0x7000e6181c | unbinds slot 0x144 from x1+0x1c8 | I |
| 0x7000e61830 | initialises two counter pairs to 0xff/0xa then allocates | I |
| 0x7000e61918 | destructor unbinding slots 0x12c/0x3f and freeing | C |
| 0x7000e619c8 | lazily constructs object at +0xab8 via f_7000e61830 | I |
| 0x7000e61a10 | destroys and clears object at +0xab8 | C |
| 0x7000e61a50 | allocates and clears array with count at +0x0 | C |
| 0x7000e61d30 | builds query from four args via f_700149c950/f_70014b528c | I |
| 0x7000e62098 | switch on x2 reading case index from +0x362 table | I |
| 0x7000e62450 | frees each element of array at +0x0 via f_70014bbd4c | C |
| 0x7000e62520 | rebuilds array with count at +0x10 via operator new[] | C |
| 0x7000e62730 | sibling array rebuild with count at +0x10 | C |
| 0x7000e62940 | scans byte records at x8+0x8 for x2 | I |
| 0x7000e62990 | counts entries matching x2, capped by 0x28 | I |
| 0x7000e62a20 | third array rebuild with count at +0x10 | C |
| 0x7000e62c40 | large array rebuild from count at +0x10 | C |
| 0x7000e630cc | forwards table entry at +0x24 to f_70014bbd4c | I |
| 0x7000e630f0 | returns whether byte at entry+0x21 is set | I |
| 0x7000e63120 | finds 0x30-byte record and copies fields to x1 | I |
| 0x7000e631c0 | same 0x30-byte record lookup writing to x2 | I |
| 0x7000e63280 | indexes last 0x30-byte record from count at +0x0 | I |
| 0x7000e635c8 | tests flags at +0x8 and +0x3e, sets a masked bit | I |
| 0x7000e637e4 | forwards event 0x11b with field +0x438 to f_70005e6830 | I |
| 0x7000e637fc | forwards event 0x11b with field +0x438 to f_70005e69d0 | I |
| 0x7000e63968 | clears synth fields at +0x410 and +0x19, then inits voice | I |
| 0x7000e63bc0 | gets singleton at +0xc48, allocating it when null | I |
| 0x7000e63c00 | frees singleton at +0xc48 and clears the slot | C |
| 0x7000e63df8 | zeroes a 16-byte field then tails f_7000e63e00 | I |
| 0x7000e63e00 | branches on f_7001824b74(0x13) and picks a news headline | I |
| 0x7000e63f08 | frees member at +0x8 then clears a 16-byte field | C |
| 0x7000e63f40 | gets singleton at +0xc50, constructing it via f_7000e63df8 | I |
| 0x7000e63f88 | destroys singleton at +0xc50 with f_7000e63f08 then free | I |
| 0x7000e63fc4 | validates count at x2 and sets up voice params via f_7000df0f50 | I |
| 0x7000e64dd0 | dispatches on manager field +0xda8 and calls f_7000e6b690 | I |
| 0x7000e697c0 | allocates a buffer and formats an announcement via f_7000e80880 | I |
| 0x7000e6b690 | long text builder calling f_70007635b0 and f_7001811944 | I |
| 0x7000e75d30 | copies argument text with strcpy then forwards to f_7000e80880 | C |
| 0x7000e75e60 | length-checks and searches a substring with strlen and strstr | C |
| 0x7000e7b400 | compares two records by bytes at +0x8 and word at +0x4 | I |
| 0x7000e7ee90 | grows a heap array, reading count at +0x0 and freeing old | C |

</details>
<details>
<summary>0x7000e80000 – 0x7000ebffff · 201 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000e80880 | allocates a 0x10c-byte text buffer, memsets, strcpy, frees | C |
| 0x7000e80b30 | builds a random challenge text using rand and strcpy | C |
| 0x7000e81880 | copies a string list into a new heap buffer | C |
| 0x7000e81dc0 | walks count at +0x0 and copies each string with strcpy | C |
| 0x7000e81e80 | zeroes a 0x109-byte buffer with memset then strcpy | C |
| 0x7000e828d0 | builds announcement text through f_70007677fc and f_70006ec4d8 | I |
| 0x7000e82a40 | function-local static initialiser guarded at +0xdb0 | C |
| 0x7000e82c70 | registers ids 0x122 and 0x11e via f_70005e6830 | I |
| 0x7000e82cf0 | unregisters ids 0x122, 0x11e and 0x215 | I |
| 0x7000e82d5c | builds a 16-byte view from base+0xd9c and tails f_7000e82d90 | I |
| 0x7000e82f60 | large setup: resets +0x175, allocates, calls f_70018450e8 | I |
| 0x7000e83ad4 | removes ids 0x12c and 0x236, frees tree at +0x6b58 | I |
| 0x7000e83b48 | creates singleton at +0xdb8 via operator new and f_7000e82f60 | I |
| 0x7000e83b90 | destroys singleton at +0xdb8 via f_7000e83ad4 and free | I |
| 0x7000e83bcc | matches id 0x236 and range 0xc2000+0x58c, calls f_7000e83c20 | I |
| 0x7000e844f8 | validates voice index, copies name with strlen/strcpy, calls f_7000df0dd4 | C |
| 0x7000e84620 | builds player stat summary via f_7000e84d10 and f_7000e85188 | I |
| 0x7000e865f4 | branches on f_7001824b74(0x13) then calls f_70018263f8 | I |
| 0x7000e8fdb0 | reads word at +0x6b50 or returns 0 when pointer null | I |
| 0x7000e8fdd0 | computes a stat rank summary through f_700183f6e4 and f_7001849974 | I |
| 0x7000e905f0 | parses a value with atoi and reads a table at +0x350 | C |
| 0x7000e90750 | builds team rank text via f_7000e91ff0 and allocates a buffer | I |
| 0x7000e96cb0 | rebuilds an array of 0x18-byte entries with operator new[] | C |
| 0x7000e97090 | fills a record: clears +0x12, stores flag at +0xf | I |
| 0x7000e975b8 | rolls rand and gates on positive arguments x1 to x4 | C |
| 0x7000e97dbc | sets out flag x3 to 1 and clears x4 and x5 | I |
| 0x7000e97dd8 | checks season word at +0xa8 then calls f_7000e90750 and f_7000e84620 | I |
| 0x7000e997a0 | picks a random index and strcpy-copies text into +0x6b50 | C |
| 0x7000e9a44c | recursively frees a binary tree, freeing data at +0x30 | C |
| 0x7000e9a4a0 | zeroes five flag bytes and registers via f_70005e6830 | I |
| 0x7000e9a55c | unregisters ids 0x215, 0x71 and 0x5e | I |
| 0x7000e9a5d8 | creates singleton at +0xf28 via operator new and f_7000e9a4a0 | I |
| 0x7000e9a620 | destroys singleton at +0xf28 via f_7000e9a55c and free | I |
| 0x7000e9a65c | maps id 0x5e+index to a bit mask, calls f_7000e9a770 | I |
| 0x7000e9b0d0 | initialises lists at +0x2f8/+0x300/+0x310, calls f_7000e9e790 | I |
| 0x7000e9f1b4 | frees two lists at +0x2f8 and +0x310 via f_7000ea5a9c | I |
| 0x7000e9f1e4 | creates singleton at +0xf30 via operator new and f_7000e9b0d0 | I |
| 0x7000e9f22c | destroys singleton at +0xf30 via f_7000e9f1b4 and free | I |
| 0x7000e9f268 | resets +0x410 and +0x19 then runs state machine f_7000e9f900 | I |
| 0x7000e9f900 | resumable state machine on pc, formats with f_7001859b50 | I |
| 0x7000e9fee0 | allocates and copies a list node with operator new/strcpy/memset | C |
| 0x7000ea0120 | builds a list of LD16[x0+0x98] entries with operator new and strcpy | C |
| 0x7000ea22f0 | computes geometry with pow and sqrtf, calls f_7000ea2d20 | C |
| 0x7000ea2d20 | compares floats at +0xc and +0x10, returns a flag | I |
| 0x7000ea3128 | evaluates an interpolation curve with powf and float fused multiply-add | C |
| 0x7000ea3860 | large float model update calling f_7000ea4708, sqrtf and pow | C |
| 0x7000ea4708 | compares floats at +0x154 and +0x158, returns flags | I |
| 0x7000ea4b80 | rebuilds a list via f_7000ea51b0 and frees the old one | I |
| 0x7000ea51b0 | indexes a 16-byte-element array, growing it with operator new[] | C |
| 0x7000ea5330 | same rebuild as f_7000ea4b80 with a boolean mode argument | I |
| 0x7000ea5944 | converts counts at +0x14/+0x18/+0x1c to floats and stores them | I |
| 0x7000ea5a9c | recursively frees a tree of nodes via free | C |
| 0x7000ea5ca8 | zeroes a 24-byte record then tails f_7000ea5cb4 | I |
| 0x7000ea5cb4 | selects a game-preview announcement by mode, calls f_7000ea6078 | I |
| 0x7000ea5d90 | frees member at +0x8 then clears a 16-byte field | C |
| 0x7000ea5dc8 | creates singleton at +0x120 via operator new and f_7000ea5ca8 | I |
| 0x7000ea5e10 | destroys singleton at +0x120 via f_7000ea5d90 and free | I |
| 0x7000ea5e4c | builds voice params from a non-empty list, calls f_700185be70 | I |
| 0x7000eabd20 | queries table at +0xda0 via f_700181c8f8 and builds a stat line | I |
| 0x7000eabf40 | iterates records at +0xda0 formatting stats via f_700184aca0 | I |
| 0x7000eac2d0 | copies six arguments into a record at +0x24, calls f_7000eac850 | C |
| 0x7000eac3d0 | resolves two records and formats text via f_700075a844 | I |
| 0x7000eac580 | computes a last-N-games stat line via f_70007679b4 | I |
| 0x7000eac6e0 | computes a last-N-games stat line variant via f_70007679b4 | I |
| 0x7000eac850 | builds a 0x128-byte text record with new[], memset, strcpy, free | C |
| 0x7000eacbfc | constructor: installs vtable and subobject at +0x98 | I |
| 0x7000eacc58 | destructor: restores vtable at +0x98, frees +0xb8, calls f_70007e10f0 | C |
| 0x7000eaccac | deleting destructor: calls f_7000eacc58 then frees the object | C |
| 0x7000eaccd0 | adjusting deleting destructor for the +0x98 subobject, then free | C |
| 0x7000eace64 | parses an integer argument with atoi and calls f_7000ead89c | C |
| 0x7000eaceb4 | clamps index at +0xfc to 1..11 and strcmp-compares a name | C |
| 0x7000ead064 | clamps index at +0xfc to 0..10 then strcmp-compares a name | C |
| 0x7000ead4e8 | constructor: installs vtable at +0x0 and memsets member state | C |
| 0x7000ead6ac | destructor: restores vtable at +0x98, frees +0xb8, calls f_70007e10f0 | I |
| 0x7000ead700 | deleting destructor: calls f_7000ead6ac then frees the object | C |
| 0x7000ead724 | adjusting deleting destructor for the +0x98 subobject, then free | C |
| 0x7000ead74c | resets object: memset 0x2710 bytes at +0x278, clears +0x200 | C |
| 0x7000ead984 | toggles flag at +0xe0 then calls f_7000eaddb0 with new state | I |
| 0x7000ead9d4 | updates a voice context via f_7000df0e34/f_7000df0c00, calls f_70002059d0 | I |
| 0x7000eadca8 | constructor: installs vtable and subobject at +0x98 with +0xd40 | I |
| 0x7000eadd00 | destructor: restores vtable at +0x98, frees +0xb8, calls f_70007e10f0 | I |
| 0x7000eadd54 | deleting destructor: calls f_7000eadd00 then frees the object | C |
| 0x7000eadd78 | adjusting deleting destructor clearing +0xe0 before freeing | C |
| 0x7000eaddb0 | large refresh: rebuilds display lists via f_700184a010 and f_700184bf70 | I |
| 0x7000eae830 | fetches object at +0xa80 and caches it in the out pointer | I |
| 0x7000eae860 | constructor: joins list at +0x678 and stores base at +0xfb0 | I |
| 0x7000eae8bc | destructor: clears list head at +0x678, tails f_7000dc8610 | I |
| 0x7000eae8dc | deleting destructor: calls f_7000eae8bc then frees the object | C |
| 0x7000eaf17c | reads bit 0 of word at +0x20 through pointer at +0x818 | I |
| 0x7000eaf194 | tiny stub writing 2 then 0 to field +0x2c | I |
| 0x7000eaf1b8 | tiny stub writing 2 then 0 to field +0x30 | I |
| 0x7000eafb90 | sets +0x34 to 1 and drives f_7000898620/f_7000898ac0/f_700089c720 | I |
| 0x7000eafce8 | voice setup: f_7000df0e34 then f_7001a4ed84 and f_70002e2348 | I |
| 0x7000eaff08 | builds a small record at +0x0..+0xb and registers via f_70005e6830 | I |
| 0x7000eb03d8 | returns true when state word at +0x48 equals 3 | I |
| 0x7000eb042c | forwards object at +0xab0 to f_7001083c74, returns bit 0 | I |
| 0x7000eb0504 | reloads pointer at +0x88 from the singleton at +0xae0 | I |
| 0x7000eb0bf4 | queries f_700108656c, and if not 1 tails f_70010834d8 | I |
| 0x7000eb0c38 | advances the score-post state, polling f_70000a75a0 and f_7001086c48 | I |
| 0x7000eb0d2c | closes a message box via f_7000eb3b94 and f_700133fcc0 | I |
| 0x7000eb1170 | clears UI with f_700133fcc0 then virtual-calls slot 0x58 | I |
| 0x7000eb11b0 | checks word at +0x30 and calls f_7000a57d6c on the +0x678 object | I |
| 0x7000eb127c | tests a bit of mask 0x3c1 by index at +0x0 | I |
| 0x7000eb1298 | calls f_700108656c then f_7001083520 on the +0x798 object | I |
| 0x7000eb12e0 | opens a message box after checking f_70008dc780 state | I |
| 0x7000eb1474 | tests +0x18c equal to 1 and stores a flag at +0x2c | I |
| 0x7000eb150c | on state check, calls f_7000f34460 and clears word at +0x398 | I |
| 0x7000eb15c8 | clears one of six slots at +0x30 indexed by x1 | I |
| 0x7000eb15dc | stores the f_7000a4a668 result bit at +0x19 | I |
| 0x7000eb1610 | empty stub returning 0 | H |
| 0x7000eb1618 | combines checks on +0xe58==7 and f_70008e0510 results | I |
| 0x7000eb171c | returns f_70000a7660 result masked by the flag at +0x14 | I |
| 0x7000eb1758 | tests whether slot x1 at +0x30 equals 1 | I |
| 0x7000eb1790 | returns true when state word at +0x0 is 10 or 12 | I |
| 0x7000eb21b0 | handles the interactive-prompt exit via f_70010a5544 and f_70010a7764 | I |
| 0x7000eb2410 | ORs flags from +0xc into +0x54, calls f_70010a5544 | I |
| 0x7000eb2554 | fires id 0x1ba through f_70005e8834 and f_70005e6b40 | I |
| 0x7000eb25b8 | reads state word 0x9c8 from the manager at +0xc00 | I |
| 0x7000eb2640 | compares state word at +0x9cc against its argument | I |
| 0x7000eb2690 | compares counters 0x9cc and 0x9d4 with a byte at +0x17 | I |
| 0x7000eb26e0 | fires id 0x151 through f_70005e8834 and f_70005e6b40 | I |
| 0x7000eb271c | fires id 0x152 through f_70005e8834 and f_70005e6b40 | I |
| 0x7000eb2758 | fires id 0x153 through f_70005e8834 and f_70005e6b40 | I |
| 0x7000eb27a0 | sums state counters 0x9c8 and 0x9cc and compares | I |
| 0x7000eb287c | converts +0x50 to a bool, calls f_70005e8638, clears +0x58 | I |
| 0x7000eb2918 | indexes a slot by f_7000a57d6c result and fires f_70005e8834 | I |
| 0x7000eb29a8 | sets state 6, tears down the message box, clears +0xd | I |
| 0x7000eb2a00 | formats counters 0x9c8 and 0x9cc into a timer string | I |
| 0x7000eb3198 | deleting destructor: calls f_7000eb30fc then frees the object | C |
| 0x7000eb3610 | looks up table at +0x884 by value at +0x1c minus 4 | I |
| 0x7000eb3638 | looks up table at +0x8b0 by value at +0x1c minus 1 | I |
| 0x7000eb40bc | tests f_7000d88258(0x32, this+0x10) then plays UI sounds | I |
| 0x7000eb45b4 | returns true when +0x1c is 0x10 and +0x18 in 1..3 | I |
| 0x7000eb45e0 | on state 0x10 calls f_7000ec03c0 and the sound helpers | I |
| 0x7000eb466c | on state 0x10 and +0x18 in 1..2 tails f_7000899ae4 | I |
| 0x7000eb46b0 | if object at +0x10 exists, tails f_7000899ae4 with -1.0f | I |
| 0x7000eb4724 | parses an argument with atoi then updates via f_700065efb0/f_700065f2e0 | C |
| 0x7000eb4870 | parses an argument with atoi, calls f_7001868870 and f_700065f2e0 | C |
| 0x7000eb49e0 | parses an argument with atoi then updates via f_700065efb0/f_700065f8e0 | C |
| 0x7000eb4b3c | parses an argument with atoi, calls f_7001868870 and f_700065f2e0 | C |
| 0x7000eb4cf4 | parses an argument with atoi, calls f_7001868870 and f_700065f2e0 | C |
| 0x7000eb4eac | virtual-calls slot +0x80 with selector 0xb, then f_70000b4430 | I |
| 0x7000eb5294 | sets supported controller style 3 and initialises once | C |
| 0x7000eb53c0 | fires UI event 0x33 via f_70005e6b40 | I |
| 0x7000eb53f0 | parses an argument with atoi and sends it to f_70005e6b40 | C |
| 0x7000eb5438 | parses an argument with atoi and sends it to f_70005e6b40 | C |
| 0x7000eb5480 | fires UI event 0x36 via f_70005e6b40 | I |
| 0x7000eb55f0 | constructor: installs vtable and zeroes word at +0x98 | I |
| 0x7000eb5628 | deleting destructor: calls f_7000eb5624 then frees the object | C |
| 0x7000eb6890 | grows a vector of 8-byte elements with operator new and memmove | C |
| 0x7000eb6ab4 | empty stub returning 0 | H |
| 0x7000eb6abc | fetches an object with f_70003e8730 and dispatches to f_7001913954 | I |
| 0x7000eb6b74 | inserts into a vector using memcpy/memmove, operator new and delete | C |
| 0x7000eb6e10 | allocates aligned storage with operator new, throwing bad_array_new_length | C |
| 0x7000eb7070 | initialises a small header: base pointer, +0x8 zero, +0x14 two | I |
| 0x7000eb7448 | looks up player data at +0x760 by id 0xd06, extracts packed float | I |
| 0x7000eb7554 | builds a summary via f_700076c1e0 and f_7000574c40 | I |
| 0x7000eb77c0 | calls f_70004102c0 once and returns 0 | I |
| 0x7000eb77d8 | virtual voice-parameter setter with strlen check, calls f_7000df0f50 | C |
| 0x7000eb788c | virtual voice-parameter setter variant, calls f_7000df0f50 | C |
| 0x7000eb7938 | constructor: installs vtable, clears +0x98 and +0xa4, sets +0xa0 | I |
| 0x7000eb79e0 | builds a path with f_7000497130, puts, clears flag at +0xa90 | C |
| 0x7000eb7a9c | prints with puts then builds a %s/%s path via f_7000497130 | C |
| 0x7000eb7b7c | guards on pointer at +0xda8 and reads LD16[+0x32] before formatting | I |
| 0x7000eb7c64 | deleting destructor: calls f_70007e10f0 then frees the object | C |
| 0x7000eb7de8 | allocates one byte, constructs via f_7000eb7e68, stores at +0x478 | C |
| 0x7000eb7e1c | destroys the object at +0x478 via f_7000eb7eb4 and free | C |
| 0x7000eb7e68 | constructor: clears +0x0 and registers ids 0x215 and 0x1b3 | I |
| 0x7000eb7eb4 | unregisters ids 0x215 and 0x1b3 | I |
| 0x7000eb7ef0 | dispatches ids 0x1b3 and 0x215 to f_7000eb7f38 | I |
| 0x7000eb7f38 | resolves the object at +0xb38 and tails f_7001823874 | I |
| 0x7000eb86e0 | reads player at +0x6a0 and calls f_7000eb8850 with stack arguments | I |
| 0x7000eb8850 | sets up a plate appearance via f_7001823914 and f_70018238c8 | I |
| 0x7000eb8e60 | game-event handler: reads +0xb38 and +0x5e0, calls f_7000ebb1d0 | I |
| 0x7000ebb1d0 | walks a player list formatting with f_700184ad00 and f_700184aecc | I |
| 0x7000ebb854 | creates the object for slot +0x480 via operator new and f_70005e6830 | C |
| 0x7000ebb904 | destroys slot +0x480: frees, unregisters id 0x11b | C |
| 0x7000ebb994 | dispatches at-bat result events and sets byte at +0x1 | I |
| 0x7000ebba0c | handles a pinch-run at bat: tests bit 4 of +0xc | I |
| 0x7000ebc770 | builds bullpen and offense summary text via f_700075a844 | I |
| 0x7000ebc9c0 | builds a last-N-games summary via f_700075a844 and f_70007639d0 | I |
| 0x7000ebcc70 | sums five packed stat counters over games into floats | I |
| 0x7000ebcee0 | loops game records via f_7001811944, writes five sums | I |
| 0x7000ebd110 | totals stats then writes three floats via f_700076df98 | I |
| 0x7000ebd3a0 | counts games meeting a filter, converts count to float | I |
| 0x7000ebd5d0 | sums two counters over games and writes floats | I |
| 0x7000ebd850 | walks records via f_7001811970 and stores six stats | I |
| 0x7000ebda60 | looks up a game via f_7001812650, aggregates six stats | I |
| 0x7000ebdce0 | per-game aggregate builder using f_700076df98 and f_700076e004 | I |
| 0x7000ebdfa0 | aggregates this-series offense stats into eight floats | I |
| 0x7000ebe2b0 | aggregates this-series pitching stats and stores totals | I |
| 0x7000ebe530 | aggregates last-series offense stats via f_700076d884 | I |
| 0x7000ebe8a0 | aggregates last-series pitching stats into output fields | I |
| 0x7000ebeb70 | decodes packed game records and totals streak counters | I |
| 0x7000ebed40 | computes last-N-game averages and writes eight outputs | I |
| 0x7000ebef90 | computes four last-N-game stat blocks | I |
| 0x7000ebf280 | computes last-N-appearance pitching totals | I |
| 0x7000ebf530 | computes a last-N-game batting split | I |
| 0x7000ebf8a0 | computes appearance stats, writes ten halfword fields | I |
| 0x7000ebfc20 | builds a two-number record summary from game data | I |
| 0x7000ebff90 | builds a record summary, stores twelve halfwords | I |

</details>
<details>
<summary>0x7000ec0000 – 0x7000efffff · 335 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000ec02cc | compares two float pointers, returns 0 or 1 | I |
| 0x7000ec0320 | float compare then forwards to f_70004b8eb8 | I |
| 0x7000ec03a4 | clears the two qwords at +0x488 and +0x490 | I |
| 0x7000ec03c0 | getter: forwards +0x490 field to f_70004b8f34 | I |
| 0x7000ec03f0 | getter: forwards +0xb50 field and flag to f_70004b900c | I |
| 0x7000ec0424 | forwards three arguments to f_70004b9054 through +0xb50 | I |
| 0x7000ec0460 | initialises a big struct and sets +0x9c to 1 | I |
| 0x7000ec04b4 | releases three heap buffers and resets +0x18/+0x30 | I |
| 0x7000ec051c | registers resource ids 0x13f and 0xdc via f_70005e6830 | I |
| 0x7000ec07d0 | releases resource ids 0x13f, 0xdc, 0x2b5 via f_70005e69d0 | I |
| 0x7000ec0a00 | state handler: branches on state 3 and rebuilds two vectors | I |
| 0x7000ec15ac | resets flags +0x1/+0x3 then tests state 4 or 5 | I |
| 0x7000ec1778 | calls two virtual slots +0xf8 then tests a condition | I |
| 0x7000ec1914 | tests object flag +0x28 and builds an entry vector | I |
| 0x7000ec1ab8 | queries two virtual slots and returns a constant result | I |
| 0x7000ec1b74 | on flag +0x3, formats a name and sets +0x8d | I |
| 0x7000ec1db8 | double virtual dispatch then formats and appends a record | I |
| 0x7000ec20c4 | on flag +0x1, rebuilds the two entry vectors | I |
| 0x7000ec2180 | large handler: fills name buffers and rebuilds stat vectors | I |
| 0x7000ec3214 | resets a container, freeing buffers above 0x20/0x41f, clears +0x6 | I |
| 0x7000ec32d4 | builds entries and stores a count at +0x9c | I |
| 0x7000ec3430 | indexes the +0x18 array by the +0x14 field | I |
| 0x7000ec34a4 | guarded handler: on flag +0x6 walks objects into vectors | I |
| 0x7000ec38a8 | compares two players' packed stats via f_700181a81c | I |
| 0x7000ec3ae4 | checks three flags then tail-dispatches virtual slot +0xe8 | I |
| 0x7000ec3b6c | on flag +0x1, compares two stat ids and records a match | I |
| 0x7000ec3cf8 | formats a player name into +0x60 and sets +0x8c | I |
| 0x7000ec3f58 | compares flags +0x3 and +0x4 then calls f_7000ec4c28 | I |
| 0x7000ec4028 | reads stat id +0x4 and sets flags +0x20/+0x21 | I |
| 0x7000ec41a8 | fills a 0x20-byte record from a stat id lookup | I |
| 0x7000ec44f0 | prepares a record then inserts it via f_7000ec4d30 | I |
| 0x7000ec467c | if type +0x8 equals 6, looks up entry and clears +0x22 | I |
| 0x7000ec46f0 | grows a vector of 0x28-byte elements via operator new | I |
| 0x7000ec48b0 | grows a 0x40-stride vector then tail-calls f_7000ec4a24 | I |
| 0x7000ec4a24 | compares two player ids and returns 0 or 1 | I |
| 0x7000ec4ab0 | clears a name buffer then copies and appends text | I |
| 0x7000ec4b68 | rebuilds a name string then calls f_700185d334 | I |
| 0x7000ec4c28 | returns whether the player qualifies (flag checks, count 0x28) | I |
| 0x7000ec4d30 | grows the vector at +0x40 then tail-calls f_7000ec4e64 | I |
| 0x7000ec4e64 | lazily creates and initialises the +0x498 object | I |
| 0x7000ec4eac | frees the +0x498 object and clears the pointer | I |
| 0x7000ec4ef4 | sets the byte flag +0x6 through the +0xb58 object | I |
| 0x7000ec4f0c | tail-calls f_7000ec3214 on the +0x498 object | I |
| 0x7000ec96a8 | tests entry type 0x16 and the 0xffff sentinel | I |
| 0x7000ec9750 | writes four entry fields from an indexed table | I |
| 0x7000ec98b0 | finds an entry by index up to 15 and compares its id | I |
| 0x7000ec9934 | resets the entry fields +0x240 through +0x268 | I |
| 0x7000ec9c98 | fetches a singleton and returns its +0x8 field | I |
| 0x7000ec9cc8 | clears two buffer ranges and stores the 0xffff sentinel | I |
| 0x7000ec9d14 | lazily allocates the +0x4a0 buffer and registers it | I |
| 0x7000ec9e00 | frees the +0x4a0 buffer and releases its handle | I |
| 0x7000ecaaa8 | returns whether a +0x4a0 object exists, storing it | I |
| 0x7000ecaad8 | constructs an object, storing the +0xa48 vtable at +0x0 | I |
| 0x7000ecab18 | slot 35: copies a string and tests a 0x100000 bit | I |
| 0x7000ecae18 | slot 0: installs vtable then frees the +0x20 buffer | I |
| 0x7000ecae60 | slot 1: installs vtable, frees +0x20 then this | I |
| 0x7000ecaea8 | initialises an object against the +0xcc8 sub-object | I |
| 0x7000ecaf90 | slot 0: locks a mutex, takes the thread, installs vtable | I |
| 0x7000ecb140 | slot 1: runs f_7000ecaf90 then frees the object | I |
| 0x7000ecb300 | copies name bytes into four objects at +0xd40..+0xd60 | I |
| 0x7000ecb458 | slot 11: allocates and constructs about twenty sub-objects | I |
| 0x7000ecbb50 | copies names and sets type bytes +0xa3..+0xa5 | I |
| 0x7000ecc12c | clears fields selected by an 8-bit mask | I |
| 0x7000ecca64 | checks state 0x15 then applies sub-state 0xf | I |
| 0x7000eccab4 | returns whether the +0x18 sub-object matches a value | I |
| 0x7000eccb34 | allocates a 0x10-byte functor holding vtable +0xbf0 | I |
| 0x7000eccb98 | allocates a 0x10-byte functor with vtable +0xc38 | I |
| 0x7000eccc1c | registers handle 0x236 with a small vtable object | I |
| 0x7000eccc90 | dispatches ids 0x22f to 0x231 to f_7000eccd74 | I |
| 0x7000ecccf4 | releases handles 0x236 and 0x230 via f_70005e69d0 | I |
| 0x7000eccd50 | destroys via f_7000ecccf4 then frees the object | I |
| 0x7000eccd74 | switches on an index up to 8 to fill the stat result | I |
| 0x7000ecd0e8 | on flag +0x8, writes a field and notifies f_7000db8b78 | I |
| 0x7000ecd1b8 | slot 2: fills a table from +0x728 sub-object getters | I |
| 0x7000ecd5c0 | tests a per-index counter at +0x12c against 2 | I |
| 0x7000ecd600 | sets +0x2c from whether the +0x30 state is below 7 | I |
| 0x7000ecd624 | sets state +0x24 to 2 and branches on +0x30 (8 or 9) | I |
| 0x7000ecd688 | resets +0x24 and clears +0x30 when it is at least 7 | I |
| 0x7000ecd6a4 | sets +0x28 to 2 and clears the +0x23c flag | I |
| 0x7000ecd6c0 | clears +0x28 and conditionally +0x38 and +0x23c | I |
| 0x7000ecd770 | dispatches by entry type through the f_700089* accessors | I |
| 0x7000ecd860 | handles type 2 by calling four f_700089* accessors | I |
| 0x7000ecd928 | returns whether the +0x30 state lies in 1 to 6 | I |
| 0x7000ecd940 | dispatches the +0x28 state to f_7000ecda2c | I |
| 0x7000ecdb94 | on state 2, stores the +0x23c flag and animates +0x38 | I |
| 0x7000ece1ac | slot 1: runs f_7000dc8610 then frees this | I |
| 0x7000ece210 | returns whether the +0xca8 object pointer is set | I |
| 0x7000ecef18 | queries the +0x728 object via f_7000d1f840 and f_7000d1f898 | I |
| 0x7000ecef68 | reads two +0xfd0 flags and calls f_70008e0510 | I |
| 0x7000eceffc | returns whether the mapped entry's +0x1c float is below 1.0 | I |
| 0x7000ecf058 | returns 2 when bit 0x40 is set, else the float test | I |
| 0x7000ecf254 | returns the f_70000a82d0 result masked to one bit | I |
| 0x7000ecf26c | returns the f_70008e1cb0 bit and updates the +0x728 object | I |
| 0x7000ecf2d8 | returns the f_70008e1930 bit and updates the +0x728 object | I |
| 0x7000ecf65c | clears entry fields and fills 0xff bytes via f_700089d4e0 | I |
| 0x7000ecf714 | handles a storyline-failure selection and copies its label | C |
| 0x7000ecf838 | slot 1: releases the +0x808 sub-object then frees this | I |
| 0x7000ecfc30 | copies the +0x24 field into +0x20 | I |
| 0x7000ecfc40 | calls virtual slot +0x80 with 11 and sets +0x3b | I |
| 0x7000ecfc80 | on type 2, fills +0x10 and +0x1c from these getters | I |
| 0x7000ed00c4 | builds a list of stat entries via f_7000df0e34 and f_7000df0aa0 | I |
| 0x7000ed02b4 | slot 1: runs f_7000dc8610 then frees this | I |
| 0x7000ed05b8 | resets the screen state and rebuilds its option list | I |
| 0x7000ed0b88 | if state +0x20 equals 11, dispatches virtual slot +0x78 | I |
| 0x7000ed12b8 | shows the AutoPitching and AutoHitting rows, stores +0x1c | C |
| 0x7000ed13e8 | checks option +0x300 equals 3 then plays the goal animation | I |
| 0x7000ed15e8 | steps the goal field through states, calls f_7000ed1c3c | I |
| 0x7000ed1738 | hides the AutoPitching and AutoHitting rows, stores +0x1c | C |
| 0x7000ed1800 | updates goal state +0x2c/+0x34 and plays its animations | I |
| 0x7000ed1c3c | advances the goal animation state at +0x18 and +0x30 | I |
| 0x7000ed1dd4 | maps goal id +0x34 to animation flags +0x38 to +0x44 | I |
| 0x7000ed20b0 | selects f_7000d1e798 or f_7000d1e7b8 by +0x20 | I |
| 0x7000ed2194 | allocates a 0x39e8-byte object and stores it at +0x118 | I |
| 0x7000ed21c8 | destroys and frees the +0x118 object | I |
| 0x7000ed2204 | constructs the 0x39e8-byte object and clears its flag bytes | I |
| 0x7000ed23d8 | destroys subobjects, calls the +0x40 virtual and frees buffers | I |
| 0x7000ed2534 | releases handles 0x11e and 0x123 via f_70005e69d0 | I |
| 0x7000ed2790 | initialises the subsystem, allocating its 0x28-byte objects | I |
| 0x7000ed2920 | clears a 0x110-byte table to 0xff and formats a message | I |
| 0x7000ed2ba4 | registers handles 0x11e and 0x123 on the +0xd70 object | I |
| 0x7000ed2e80 | clears +0x22 and returns whether +0x25 is zero | I |
| 0x7000ed2e94 | initialises a stats block at +0x998 and clears +0x22 | I |
| 0x7000ed2fa0 | rebuilds tables of ints by copying indexed arrays | I |
| 0x7000ed4130 | rebuilds a table with operator new[] buffers, freeing old ones | I |
| 0x7000ed46c0 | resets comparison fields +0x3458 to +0x3474 to -1 | I |
| 0x7000ed4a60 | builds the stats page from many per-entry getters | I |
| 0x7000ed5490 | compares the +0x6af and +0xd70 bytes and returns 0 or 1 | I |
| 0x7000ed54b0 | waits for the score post and logs the waiting message | C |
| 0x7000ed5504 | if state +0x388 is 2, writes 100 via f_7000f32490 | I |
| 0x7000ed5528 | fills a two-field result from the +0x6af and +0xd70 bytes | I |
| 0x7000ed5624 | returns the low bit of its second argument | I |
| 0x7000ed58b0 | rebuilds a stat array from entries, reallocating buffers | I |
| 0x7000ed62a4 | checks three stat gates and returns the combined result | I |
| 0x7000ed6410 | duplicate stat-gate check using the +0xe58 and +0x8 fields | I |
| 0x7000ed657c | combines the stat-gate check with three predicate helpers | I |
| 0x7000ed65e0 | returns the +0xda8 table entry for an index up to 28 | I |
| 0x7000ed664c | reads both players' +0xc values and branches on the pair | I |
| 0x7000ed678c | looks up id 0xffff and calls f_700066c4f0 when found | I |
| 0x7000ed67bc | returns 0 when the 0xffff lookup succeeds, else f_700066c4f0 | I |
| 0x7000ed67e8 | copies a per-index entry from tables +0x35a4 and +0x3624 | I |
| 0x7000ed6870 | builds a last-N-games stat-line text for a player | I |
| 0x7000ed6c60 | variant stat-line text builder using f_7000763f14 | I |
| 0x7000ed7100 | stat-line builder averaging values with f_70006ec3d4 | I |
| 0x7000ed751c | builds a stat line using five f_700076d8* setters | I |
| 0x7000ed7750 | switches on a 1..30 value to build a draft text block | I |
| 0x7000ed7d30 | sorts the top-prospect table with qsort and copies entries | I |
| 0x7000ed83f0 | zeros a 0x320-byte table and sorts its 30 entries | I |
| 0x7000ed85a0 | computes three stat outputs and formats them into text | I |
| 0x7000ed86d4 | compares the +0x98 halfwords of two player lookups | I |
| 0x7000ed87ac | computes a stat with powf from two getter values | I |
| 0x7000ed89d8 | second powf stat variant using f_70008877b4 and f_7000887898 | I |
| 0x7000ed8c04 | when id equals 12, returns the inverse of f_7000660b6c | I |
| 0x7000eda810 | builds the slugging-percentage percentile block | C |
| 0x7000edaa38 | clears a 0x80-byte struct then formats text into it | I |
| 0x7000edab90 | builds the innings-pitched percentile block | C |
| 0x7000edb9d0 | zeroes a 0x50-byte block taken from the +0x998 record | I |
| 0x7000edbb90 | fills the comparison table from player records | I |
| 0x7000edc7dc | writes a count derived from +0x6a0 via f_700184abb4 | I |
| 0x7000edc858 | builds the batting stat text and sets a type id | I |
| 0x7000edcfe0 | sorts a table of 30 records with qsort | I |
| 0x7000edd1b0 | sorts 30 entries and returns the best one | I |
| 0x7000edd2bc | sorts 30 entries and copies the top ten | I |
| 0x7000edd6c0 | zeros the 0x320-byte table and sorts its entries | I |
| 0x7000edd79c | sorts an array of 29 entries with qsort | I |
| 0x7000edd844 | increments two counters at +0x58 and +0x60 via f_7000000f10 | I |
| 0x7000edda00 | returns a +0x6f0-derived value clamped below 100 | I |
| 0x7000edda58 | tests player one's +0xc value via f_700185bc90 | I |
| 0x7000eddaa4 | returns whether f_7001824b74 of zero equals 1 | I |
| 0x7000eddac4 | returns whether f_70008e0510 returns non-null | I |
| 0x7000eddae0 | returns whether f_700076ce78 is zero after state 9 | I |
| 0x7000eddb04 | compares both players' +0xc values against 4 | I |
| 0x7000eddb60 | copies per-team name bytes into a comparison buffer | I |
| 0x7000ede14c | copies 46 dwords from +0x33a0 into the output block | I |
| 0x7000ede2c0 | copies eight dwords from +0x3458 into the output | I |
| 0x7000ede304 | returns 3 unless the player +0xc lookup matches | I |
| 0x7000ede3f4 | returns the +0x18 count minus one, clamped to zero | I |
| 0x7000ede43c | picks a text via f_700074bad0 after checking eligibility | I |
| 0x7000ede4bc | resolves both players then returns 30 | I |
| 0x7000ede4f8 | on flag +0x59c, updates the +0x788 block | I |
| 0x7000ede6f0 | copies a +0x363c block and two flag bytes | I |
| 0x7000ede7a8 | indexes a 0x1014-stride table and adds byte at +0x363c | I |
| 0x7000ede814 | resolves f_7000d1e7b8 then calls f_700181c83c and f_700184aca0 | I |
| 0x7000ede910 | returns table int at +0x810 minus int at +0xc10 | I |
| 0x7000ede968 | chooses f_7000d1e7b8 or f_7000d1e798 by bit 0 of x3 | I |
| 0x7000edea04 | stores x2 at +0x168 and conditionally at +0x16c | I |
| 0x7000edea18 | loads the int at +0x168 or +0x16c chosen by x1 | I |
| 0x7000edea30 | formats a text line with sprintf and f_7001824b74 | C |
| 0x7000eded8c | tests f_7000d1f9b0 against the object at +0x128 | I |
| 0x7000edef48 | checks byte +0x22 then parses args and calls f_7000eded8c | I |
| 0x7000edefe8 | calls f_70000c1230(3) on the +0x660 handle, returns flag | I |
| 0x7000edf028 | tail-calls f_70000c4290 on the handle at +0xf10 | I |
| 0x7000edf038 | combines f_7000d1ee18 and f_7000d1edc0 tests on +0x728 | I |
| 0x7000edf08c | gets a handle via f_70000c38a0 then calls f_7000329c8c | I |
| 0x7000edf300 | selects +0x60/+0x120/+0x150 by x1 at stride 0xc | I |
| 0x7000edf32c | selects +0x64/+0x124/+0x154 by x1 at stride 0xc | I |
| 0x7000edf358 | selects +0x68/+0x128/+0x158 by x1 at stride 0xc | I |
| 0x7000edf384 | returns constant 0 with no other work | I |
| 0x7000edf38c | returns constant 0 with no other work | I |
| 0x7000edf394 | parses an int argument and builds a CROSS\Movies path | C |
| 0x7000edf504 | parses an int argument and builds a CROSS\Movies path | C |
| 0x7000edf674 | argument handler calling f_700088e520 then f_70008936a0 | I |
| 0x7000edf730 | argument handler calling f_700088e520 then f_7000893620 | I |
| 0x7000edf7f0 | argument handler calling f_700088e520 then f_7000893620 | I |
| 0x7000edf8b0 | sign-extends bit 0 of the int at +0x818+0x20 | I |
| 0x7000edf8d0 | calls vtable+0x78 then vtable+0xc8 and returns bit 0 | I |
| 0x7000edf908 | returns constant 0 | I |
| 0x7000edf910 | gated by f_70000a7660, calls f_7000eb1618 and f_7000eb171c | I |
| 0x7000edfa88 | true when f_70000a7360 or f_70008dc780 succeeds | I |
| 0x7000edfad0 | tail-calls f_7000f2ba64 with zeroed arguments | I |
| 0x7000edfaf4 | when mode f_7001824b74(0x13) is 4 calls f_70002803f0 | I |
| 0x7000edfb30 | tests mode 4 and f_700066cdf0, returns a bool | I |
| 0x7000edfba0 | returns constant 0 | I |
| 0x7000edfba8 | checks the +0xc00 record field +0x4 equals 3 | I |
| 0x7000edfbd0 | atoi argument forwarded to f_7000d4bec0 | C |
| 0x7000edfc0c | passes int at +0x9e4 to f_7000d18070 after f_7000d16568 | I |
| 0x7000edfd4c | checks byte +0x125 on two objects and logs no pitchers left | C |
| 0x7000edfee8 | returns 1 when f_70000a7360, else tests +0xa98 | I |
| 0x7000edff34 | passes +0xbf0 and int at +0xe0 to f_7000f26054 | I |
| 0x7000edff6c | mode 5 returns 1, mode 9 returns f_70000a7360 | I |
| 0x7000edffcc | guarded static initialisation calling f_70005398c0 | C |
| 0x7000ee0104 | guarded singleton access then virtual call vtable+0x140 | I |
| 0x7000ee01a0 | parses a stack out-param via f_700181c784 from +0x788 | I |
| 0x7000ee02a4 | returns constant 0 | I |
| 0x7000ee02ac | guarded tail dispatch through vtable slot +0x160 | I |
| 0x7000ee034c | guarded virtual call through vtable slot +0x140 | I |
| 0x7000ee03e4 | tests f_70005398c0 with the packed constant 0xd089 | I |
| 0x7000ee0404 | reads +0x640, zeroes values above 1, calls f_7000660b10 | I |
| 0x7000ee0430 | loops on f_70018c16b0 and stores masked value at +0x347c | I |
| 0x7000ee04a0 | loops on f_70018c16b0 and stores masked value at +0x347c | I |
| 0x7000ee0508 | checks the +0xbf0 record field +0x24 equals 0x11 | I |
| 0x7000ee0524 | tests bitmask 0x142 of the +0xe90 value, returns 0 | I |
| 0x7000ee0558 | returns whether f_70008e0510 returned non-null | I |
| 0x7000ee0574 | true when f_70008e0510 is set and f_70008e1b3c true | I |
| 0x7000ee05a8 | checks field +0xc0 of the f_70008dc780 result equals 2 | I |
| 0x7000ee05fc | returns low bit of f_700066c4f0 | I |
| 0x7000ee0614 | maps an atoi argument to 0x2bc and calls f_70005e6b40 | C |
| 0x7000ee0660 | returns low bit of f_70000a8e40 | I |
| 0x7000ee0678 | guarded virtual dispatch through vtable slot +0x160 | I |
| 0x7000ee0710 | guarded call via the +0xc80 singleton with flag 0x101 | I |
| 0x7000ee07f4 | calls f_70000c4290(1) twice on the +0x660 handle | I |
| 0x7000ee084c | calls f_70000c4290 with 1 and returns its bit | I |
| 0x7000ee0874 | calls f_70000c4290 with 2 and returns its bit | I |
| 0x7000ee089c | calls f_70000c4290 with 3 and returns its bit | I |
| 0x7000ee0c18 | calls f_70000c4290(1) on +0x660 and combines bits | I |
| 0x7000ee0d20 | looks up time_capsule_id and calls f_7000a6d050 | C |
| 0x7000ee0da4 | calls f_7000f30020 with 0xc when +0xaa8 is set | I |
| 0x7000ee0de0 | returns whether int at +0x818+0xc0 equals 1 | I |
| 0x7000ee0dfc | tail-calls f_700032a000 when f_70000c38a0 returns a handle | I |
| 0x7000ee2770 | formats a line with sprintf via f_7001860370 and f_700185c0f0 | C |
| 0x7000ee29e0 | builds projected-average rows via f_700181ab84 and f_700185be70 | I |
| 0x7000ee4f70 | copies one of two strings with tail strcpy | C |
| 0x7000ee52d0 | reads an atoi argument and copies it with strncpy | C |
| 0x7000ee6c18 | returns whether the int at +0xe00 equals 3 | I |
| 0x7000ee6c30 | compares the int pair at +0x818 and calls f_700074bad0 | I |
| 0x7000ee6d08 | parses via f_700181cac4 then calls f_700076e8b0 and f_700076ed30 | I |
| 0x7000ee6d9c | true when both objects' +0x125 bytes are clear | I |
| 0x7000ee6dd4 | returns 0 and tail-calls f_700076c6b0 | I |
| 0x7000ee6de0 | virtual call vtable+0x10 then branching on the result | I |
| 0x7000ee6e80 | builds entries via f_7000763fe0 and f_7000764250 | I |
| 0x7000ee7030 | sibling builder initialising 0xffff then calling f_7000764580 | I |
| 0x7000ee71dc | atoi argument forwarded to f_7000ee7210 | C |
| 0x7000ee7210 | walks entries calling f_7001824b74 and f_700184aca0 | I |
| 0x7000ee7530 | returns constant 0 | I |
| 0x7000ee7538 | tail-calls f_7000f1ed58 on the object at +0xac8 | I |
| 0x7000ee7548 | parses int +0x120 via f_700181c784 and clears the +0x334 record | I |
| 0x7000ee77f4 | zero-initialises a record then tail-calls f_7000ee7820 | I |
| 0x7000ee7820 | registers sound ids 0x43, 0x55, 0x1bd via f_70005e6830 | I |
| 0x7000ee79ac | stops sound ids 0x43, 0x55, 0x1bd via f_70005e69d0 | I |
| 0x7000ee7ae8 | large state update calling f_7000d1f624 and f_7000d9b924 | I |
| 0x7000ee7eb4 | after f_7000d1fdec test fires ACT_SHOW_BASERUNNING_MSG | C |
| 0x7000ee7f8c | plays an action via f_7000d9b8b8 built from f_70016703f0 | I |
| 0x7000ee8220 | guarded on byte +0x8 then calls f_70002e2348 and f_70001b080c | I |
| 0x7000ee82d8 | state dispatcher calling f_7000ee866c and f_7000ee883c | I |
| 0x7000ee866c | advances index x1+1 then dispatches f_7001678648 | I |
| 0x7000ee883c | tests f_7000d1fdec and byte +0x1f1 then plays an action | I |
| 0x7000eebe9c | links a node: stores base+0xc8 at +0 and a back-pointer | I |
| 0x7000eebed8 | destructor: resets vtable and clears the +0xb8 owner link | I |
| 0x7000eebef8 | deleting destructor calling f_7000eebed8 then free | C |
| 0x7000ef92c0 | measures the string at x0 with strlen before copying | C |
| 0x7000ef9390 | replaces a string using operator new[], strcpy and free | C |
| 0x7000ef9468 | reads manager +0x538 then calls f_7000a1e990 and f_7000a1ea20 | I |
| 0x7000ef9858 | returns whether f_70007a9d74's float truncates to zero | I |
| 0x7000ef9878 | computes an atan2f direction and returns 6 or 7 | C |
| 0x7000ef99a8 | logs an int pair via f_7000f43efc using format %d for %d | C |
| 0x7000ef9a30 | sets the vtable at +0x98 and destroys member +0xb8 | I |
| 0x7000ef9a84 | deleting destructor calling f_7000ef9a30 then free | C |
| 0x7000ef9aa8 | secondary deleting destructor on this-0x98 then free | C |
| 0x7000ef9ccc | tail-calls f_7001086b48 on the object at +0xab0 | I |
| 0x7000efa010 | large UI element builder using f_7000df0e34 and f_700181cac4 | I |
| 0x7000efa6c8 | copies at most 0x7f bytes then strcat | C |
| 0x7000efbe90 | resets the +0xfd0 stats record via f_7000a75740 | I |
| 0x7000efbf20 | walks +0xfd0 records and adds an On Base entry | C |
| 0x7000efc050 | iterates +0xfd0 stat records calling f_7000a184f8 | I |
| 0x7000efc160 | iterates +0xfd0 stat records calling f_7000a18814 | I |
| 0x7000efc268 | measures a string then memmoves to insert characters | C |
| 0x7000efc35c | assigns a string with memmove then calls f_7000efc5ac | C |
| 0x7000efc5ac | virtual build method creating an element then f_7000efc85c | I |
| 0x7000efc85c | clears 0x60 bytes of fields then copies a label with strncpy | C |
| 0x7000efc994 | switches on x1 (0..6) over a byte offset table | I |
| 0x7000efcaf0 | constructor: sets vtable, zeroes +0x98/+0xb0, tail f_7000efcb4c | I |
| 0x7000efcb4c | allocates 0x28-byte nodes and fills them via f_70008b84b0 | I |
| 0x7000efd130 | deleting destructor: sets state +0x98=4 and clears +0xa4 | C |
| 0x7000efd168 | looks up an entry by key +0x698 and reads byte +0x124 | I |
| 0x7000efd1a8 | parses an int argument with atoi into a request record | C |
| 0x7000efd224 | atoi argument then calls f_7000efd610 | C |
| 0x7000efd2b4 | copies +0xa0 into +0xa4 and returns 0 | I |
| 0x7000efd2c4 | compares the state at +0xa0 against 9, 7 and 3 | I |
| 0x7000efd308 | fetches an object then tests f_70018688e4(3) at most 4 | I |
| 0x7000efd354 | atoi argument combined with member +0xb8 then f_7000efd894 | C |
| 0x7000efd3a8 | validates +0xb8, +0xa0==9 and +0xc0 then calls f_7000efd610 | I |
| 0x7000efd3e4 | atoi argument forwarded to f_7000efc994 | C |
| 0x7000efd42c | looks up by key +0x698 and compares the index below 2 | I |
| 0x7000efd494 | initialises a list header then calls f_700133fcc0 and f_70013400e0 | I |
| 0x7000efd610 | builds a request via f_7000deb60c and copies strings | I |
| 0x7000efd894 | queries a record via f_7000deb60c then calls f_7000dec550 | I |
| 0x7000efda4c | virtual build method calling f_7000df0e34 and f_7000efdb80 | I |
| 0x7000efdb80 | builds rows from the +0x660 handle via f_70000c4290 | I |
| 0x7000efde00 | constructor: memsets a member and tail-calls f_7000efde6c | C |
| 0x7000efde6c | allocates 0x28-byte list nodes and zeroes tail fields | I |
| 0x7000efe1ac | sets the vtable at +0x98 and destroys member +0xb8 | I |
| 0x7000efe200 | deleting destructor calling f_7000efe1ac then free | C |
| 0x7000efe224 | secondary deleting destructor on this-0x98 then free | C |
| 0x7000efe260 | reads the +0xc00 record and passes field +0x8 to f_7000a59138 | I |
| 0x7000efe2d8 | virtual call vtable+0x60 then f_70013400e0 with 0xff | I |
| 0x7000efe338 | switches on the int at +0xc00 up to value 6 | I |
| 0x7000efe44c | strcmps the argument against a table name then dispatches | C |
| 0x7000efe528 | stores an atoi argument in byte +0xe2 | C |
| 0x7000efe568 | builds a request, sets state +0x104=9, calls f_7000efeca4 | I |
| 0x7000efe8ec | stores an atoi argument in byte +0xe0 | C |
| 0x7000efe930 | stores an atoi argument in byte +0xe4 | C |
| 0x7000efe970 | clears byte +0xe1 and resets container +0xc0 | I |
| 0x7000efe9dc | looks up a team then builds stat rows via f_7000160824 | I |
| 0x7000efebc8 | compares record pairs at +0x118/+0x1e0 and +0x12c/+0x1f4 | I |
| 0x7000efeca4 | dispatches on state +0x104 == 9 calling f_7000160824 | I |
| 0x7000efef34 | compares two records by byte +0x10 and qword +0 | I |

</details>
<details>
<summary>0x7000f00000 – 0x7000f3ffff · 418 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000f0053c | constructor: sets vtables at +0 and +0x110 | I |
| 0x7000f00604 | constructor body zeroing +0xe4..+0x11a and building lists | I |
| 0x7000f00f6c | deleting destructor calling f_7000f00b90 then free | C |
| 0x7000f00f90 | secondary deleting destructor on this-0x98 then free | C |
| 0x7000f00fe8 | formats the Last percent-d Games line by state +0xf8 | C |
| 0x7000f010e8 | clears +0xfc when state-1 is at most 2 | I |
| 0x7000f01104 | checks masked field +0x26 equals 0x13 then parses | I |
| 0x7000f01154 | stores an atoi argument at +0xf8 | C |
| 0x7000f011b4 | stores an atoi argument at +0x100 after clearing +0xfc | C |
| 0x7000f01200 | resets the container at +0x110 via f_7000898620 | I |
| 0x7000f01228 | reads the flag at +0x680 then queries f_700066c704 and f_700066c6bc | I |
| 0x7000f013cc | initialises panel state and formats Series Tied percent-d-percent-d | C |
| 0x7000f02d10 | clears stat arrays and formats Last percent-d Appearances | C |
| 0x7000f02fa0 | virtual update reading +0x7d8, +0xb70 and layout +0x20 | I |
| 0x7000f06c80 | allocates a 0x2a30-byte array and fills it via f_7000f09120 | C |
| 0x7000f06eb0 | switches on x1 (0..3) building 16-byte entries | I |
| 0x7000f07450 | switches on x1 filling entries at +0x1058 | I |
| 0x7000f08f2c | returns whether the +0x120 record first int is non-zero | I |
| 0x7000f08f90 | reallocates a buffer with operator new[], memset and free | C |
| 0x7000f09120 | deep-copies a record: strcpy strings and operator new[] | C |
| 0x7000f0ae48 | constructor zeroing six flags and setting vtable from +0x1f0 | I |
| 0x7000f0aeb0 | destructor clearing members then freeing the object | C |
| 0x7000f0b05c | stops sound ids 0x236, 0x235 and 0x5e | I |
| 0x7000f0b138 | deleting destructor calling f_7000f0aeb0 then free | C |
| 0x7000f0b9b0 | bounds-checks an atoi argument below 3 then f_7000898620 | C |
| 0x7000f0baf0 | advances counter +0x80, clamps +0x88, sets flag +0xb6 | I |
| 0x7000f0bb2c | increments +0x84 and clamps it to the limit at +0x10 | I |
| 0x7000f0bb54 | increments +0x8c and clamps to the count at +0xc50 | I |
| 0x7000f0bb8c | increments +0x90 and clamps to the count at +0x468 | I |
| 0x7000f0bbc0 | advances index +0x88 into the 0x120-stride array at +0x18 | I |
| 0x7000f0bc00 | three-state machine on +0xdc, ends in state 1 | I |
| 0x7000f0bc94 | increments +0xa8 against the table at +0x78 | I |
| 0x7000f0bcc4 | increments +0x94 and sets flag +0xb7 | I |
| 0x7000f0bcf8 | increments +0x98 and clamps it to +0x20 | I |
| 0x7000f0bd20 | increments +0x9c and sets flag +0xb8 | I |
| 0x7000f0bd54 | increments +0xa0 and clamps it to +0x30 | I |
| 0x7000f0befc | atoi argument handled against state +0xe4 == 2 | C |
| 0x7000f0bf4c | resets indices and calls f_7000f0c5f0 | I |
| 0x7000f0bfa4 | returns constant 0 | I |
| 0x7000f0bfac | registers sound ids 0x236 and 0x235 then tail f_700089d4e0 | I |
| 0x7000f0c57c | state test on +0xdc consulting +0x40 and +0x60 | I |
| 0x7000f0c5f0 | large panel build copying records from +0xc40 | C |
| 0x7000f0d6c0 | rebuilds a 0x120-stride string array with new[], strcpy, free | C |
| 0x7000f0e5d0 | allocates records and fills them via f_7000f106d0 | C |
| 0x7000f0f260 | allocates records and fills them via f_7000f10814 | C |
| 0x7000f0fa80 | memset then builds text entry list via f_700047f10c | I |
| 0x7000f0fc90 | compares pair at +0x0/+0x4, grows 0x100-stride string buffer | I |
| 0x7000f101dc | clears byte +0xc4 then counts list entries at +0xda8 | I |
| 0x7000f10294 | guards on pointer +0x8 then virtual-dispatches through vtable | I |
| 0x7000f106d0 | copies two C strings into fields +0x0 and +0x10 | I |
| 0x7000f10814 | copies strings then runs long update using state +0x398 | I |
| 0x7000f1181c | returns constant 0 | I |
| 0x7000f11824 | tests three predicates then builds substitution prompts | C |
| 0x7000f11ad4 | calls f_7000d9b550 when flag +0x39c set, then sets +0x23 | I |
| 0x7000f11b0c | gates on flags +0x134, +0x131, +0x132 then updates view | I |
| 0x7000f11ed0 | atoi argument then applies to state via f_7000f34654 | I |
| 0x7000f11fd4 | sets flag +0x110 when mode +0x50 equals 3 | I |
| 0x7000f12014 | returns constant 0 | I |
| 0x7000f12248 | queries state with value +0x128, returns boolean | I |
| 0x7000f122c8 | parses int then returns boolean query result | I |
| 0x7000f12314 | picks entry +0x248 or +0x158 by flag +0x108 | I |
| 0x7000f12338 | parses int then calls boolean query f_7000d19fd0 | I |
| 0x7000f12388 | indexes array at +0x360 by atoi value, returns handle | I |
| 0x7000f12488 | returns 0 early when f_70008e04b0 non-null | I |
| 0x7000f124ec | sets byte +0x2d on manager from f_7000d81dd8 | I |
| 0x7000f1250c | compares current id with +0x128 then calls f_7000d47d14 | I |
| 0x7000f12564 | parses int then returns inverted flag +0x154 | I |
| 0x7000f125d0 | fills entry at +0x628/+0x636 then tails f_7000df0950 | I |
| 0x7000f12f44 | constructor: stores vtable at +0x0, clears +0x4a8, allocates | I |
| 0x7000f138d4 | destructor: runs f_7000f137c4 then frees this | I |
| 0x7000f138f8 | destructor: this-0x98 cleanup then free | I |
| 0x7000f14a38 | clamps index +0xe8 against +0x10c then refreshes list | I |
| 0x7000f14b54 | looks up key 0xd06 in table +0x760, creating entry | I |
| 0x7000f17420 | sets flag +0xbb then picks slot by +0x108 | I |
| 0x7000f17560 | when x1 nonzero builds text via f_7001843da0, else 0 | I |
| 0x7000f1763c | passes pair +0xfc to f_7000d87334, clears +0x398 | I |
| 0x7000f176d8 | matches id from f_7000d1e7b8 then tails f_70002062c4 | I |
| 0x7000f177d0 | resizes 4-byte-element array using count at +0x0 | I |
| 0x7000f17914 | selects indexed slot by +0xe8 and +0x108 | I |
| 0x7000f17bd4 | checks flags +0x104/+0x22 then fills label, tails f_7000df0950 | I |
| 0x7000f17f04 | adds several entries via f_7000df0e34/df0aa0/df0dd4 calls | I |
| 0x7000f1817c | walks list at +0x10 into two output counters | I |
| 0x7000f18320 | resets many fields then fills rows via f_70001fffc0 | I |
| 0x7000f19094 | tests count +0x344 then rebuilds rows via f_70002059d0 | I |
| 0x7000f193ec | walks +0x348 list formatting %s(E%d) labels | C |
| 0x7000f19538 | stores element i of 0x110-stride array at +0x10 into *x1 | I |
| 0x7000f19550 | initialises fields +0x1c4..+0x210 then starts float step | I |
| 0x7000f19754 | returns +0x1c8 or +0x1c8+2 by flag +0x39d | I |
| 0x7000f19778 | creates ClosedCaption element under manager | C |
| 0x7000f19800 | toggles int flag at +0x1cc | I |
| 0x7000f19818 | toggles flag +0x1cc then tails f_7000f19850 | I |
| 0x7000f19fdc | zeroes 0x12c bytes at +0x98 after base construct | I |
| 0x7000f1a958 | queries score then calls f_700047af10 ("%d-%d") | C |
| 0x7000f1a9d4 | dispatches RTTS table or PlayerCard view by argument count | C |
| 0x7000f1aa98 | constructs view storing vtable from +0xf68, calls f_70004375c0 | I |
| 0x7000f1abbc | destructor: f_70007e10f0 then free | I |
| 0x7000f1ac10 | destructor: f_70007e10f0 then free | I |
| 0x7000f1b7ec | clears byte +0xd9 and pointers at +0x60..+0x80 | I |
| 0x7000f1b888 | returns two subobject pointers, tails f_7000dc8610 | I |
| 0x7000f1b8ec | destructor: f_7000f1b888 then free | I |
| 0x7000f1b910 | destructor: this-0x8 cleanup then free | I |
| 0x7000f1d678 | halves signed field +0x20 and adds one | I |
| 0x7000f1d6a4 | atoi argument stored at +0x210 | I |
| 0x7000f1d6ec | atoi argument stored at +0x208 | I |
| 0x7000f1d738 | looks up row then stores count at +0x20c | I |
| 0x7000f1d7a4 | forwards current id to f_7000f458a0 when +0x368 set | I |
| 0x7000f1d7dc | forwards current id to f_7000f45990 when +0x368 set | I |
| 0x7000f1d814 | resolves object then returns index capped at 5 | I |
| 0x7000f1d8b0 | looks up key then maps result via f_70006e19e0, else 8 | I |
| 0x7000f1d990 | same lookup via f_700181cac4, maps to value or 8 | I |
| 0x7000f1da64 | atoi argument stored at +0x220 | I |
| 0x7000f1dab0 | calls Target handler f_7000f1e410 and returns 0 | C |
| 0x7000f1dae4 | destructor: releases pitcher quirks then frees | C |
| 0x7000f1e218 | handles key codes 0x13f/0x47, moves focus by 0.5 | C |
| 0x7000f1e290 | resolves player at +0x530 then tails f_7000f564b4 | I |
| 0x7000f1e644 | checks input 0x5b then triggers ACT_PITCHER_BATTER_BARS_OUT | C |
| 0x7000f1e6ac | checks input 0x5b and returns bars-hidden flag | C |
| 0x7000f1e71c | sets widget +0x10 off via f_7000898620/f_700089c720 | I |
| 0x7000f1e800 | skips when +0x220==1, else needs +0x20 and uses 0x790 | I |
| 0x7000f1e988 | stores boolean argument at byte +0x408 | I |
| 0x7000f1e99c | returns boolean argument unchanged | I |
| 0x7000f1e9a4 | forwards subobject +0x88 to action handler f_7000f0c108 | C |
| 0x7000f1e9b4 | if f_7001824b74(0x13)==6, locks mutex and calls f_7000a1e2a0 | C |
| 0x7000f1ea18 | when +0x208==3 and arg set, calls f_7000898620/f_7000898ac0 | I |
| 0x7000f1eaa0 | when +0x208!=3 and +0x20 set, uses x11=0x790 | I |
| 0x7000f1eb30 | calls f_7000899ae4 with -1.0f, type 2, field +0x698+1 | I |
| 0x7000f1eb60 | calls f_7000899ae4 type 0x18 on element +0x50 | I |
| 0x7000f1eb90 | forwards element +0x48 to f_7000898990 | I |
| 0x7000f1eba4 | forwards element +0x58 to f_7000898990 | I |
| 0x7000f1ec14 | when +0x98 set, calls f_7000f482d8,f_7000f32490 with 0x64 | I |
| 0x7000f1ec9c | forwards subobject +0xa0 to f_7000f01228 | I |
| 0x7000f1ecac | calls f_7000f013cc then clears element +0x58 | I |
| 0x7000f1ed00 | forwards +0xb0 to f_7000efe970 or virtual slot 0x58 | I |
| 0x7000f1ed28 | returns whether byte +0xe4 of object +0xb0 is set | I |
| 0x7000f1ed48 | clears byte +0xe4 of object +0xb0 | I |
| 0x7000f1ed58 | forwards subobject +0x70 to f_7000f5107c | I |
| 0x7000f1ede8 | compares id with +0xc18+0x1c then calls f_7000df0dd4 | I |
| 0x7000f1ee48 | sets vtable from +0xbb8 and clears +0x10/+0x18 | I |
| 0x7000f1ef84 | destructor: f_7000f1ee94 then free | I |
| 0x7000f1efa8 | destructor: this-0x8 cleanup then free | I |
| 0x7000f1f110 | queries f_7000d88258(0x25) then sets flag bit 8 in +0x18 | I |
| 0x7000f1f5d4 | sets flag bit 0x8 at halfword +0x18 | I |
| 0x7000f1f5e8 | clears flag bit 0x8 at halfword +0x18 | I |
| 0x7000f1f5fc | sets flag bit 0x1000 at halfword +0x18 | I |
| 0x7000f1f610 | clears flag bit 0x1000 at halfword +0x18 | I |
| 0x7000f1f630 | validates atoi result then stores selector at +0x520 | I |
| 0x7000f1f764 | triggers SELECT_RETREAT when manager +0xaa0 set | C |
| 0x7000f1f790 | calls f_7000899ae4 with -1.0f then tails f_7000f1f110 | I |
| 0x7000f1f7dc | checks flag bit 3 in +0x18 then calls f_7000f2ba64 | I |
| 0x7000f202bc | reads LD32[f_700181c83c()+0xc] then calls f_7000887d88(1) | I |
| 0x7000f20320 | clears +0xa4, reads setting 1, refreshes rows | I |
| 0x7000f205fc | switches on +0x9c (2/3) then calls f_7000894c2c/f_70008952f0 | I |
| 0x7000f2077c | constructs All-Star view, zeroes 0x12f bytes | I |
| 0x7000f212a8 | destructor: f_70007e10f0 then free | I |
| 0x7000f21d8c | constructs view with vtable +0x2e0, clears +0xd8 | I |
| 0x7000f21e28 | destructor: f_7000f21e24 then free | I |
| 0x7000f21e4c | resets +0x208 then rebuilds menu, tests id 0x83 | I |
| 0x7000f21ef4 | collects two lists and fills layout, tails f_7000df0950 | I |
| 0x7000f22394 | delegates to PLAYOFF STATS builder | C |
| 0x7000f23194 | builds save and stat text rows after clearing +0x270 | C |
| 0x7000f231e0 | constructs card view then calls f_7000f23458 | I |
| 0x7000f23458 | adds child elements and lays out row list | I |
| 0x7000f238a0 | loops calling snprintf over items from f_7000ed2780 | I |
| 0x7000f249f0 | clears two output buffers then builds table | I |
| 0x7000f24d54 | destructor: f_70007e10f0 then free | I |
| 0x7000f24ed8 | constructs derived view with vtable +0x650, clears +0x210 | I |
| 0x7000f24f10 | destructor: f_7000f24f0c then free | I |
| 0x7000f25168 | returns global at +0x4a0, stores it to *x0 | I |
| 0x7000f25194 | constructs object and registers it in global +0x4a0 | I |
| 0x7000f251d0 | returns vtable+0x518+0x10, clears slot +0x510 | I |
| 0x7000f251f0 | destructor: f_7000f251d0 then free | I |
| 0x7000f252e0 | handles key codes 0xf/0xd, lazily initialises static | I |
| 0x7000f257c0 | allocates 0x28 bytes and initialises fields +0x10/+0x20/+0x24 | I |
| 0x7000f258e8 | forwards two virtual calls when argument set | I |
| 0x7000f2598c | maps arg to menu id 1..0x12, tails f_7000f25dc4 | I |
| 0x7000f25a10 | large handler reading pair +0x24 and dispatching actions | I |
| 0x7000f25e7c | returns menu index +0x2c unless flag +0xc0 set | I |
| 0x7000f25ed0 | reads two layout values then calls f_7000887d88(1) | I |
| 0x7000f25f3c | reads counters +0x788/+0x9e0 then calls f_7000887d88(2) | I |
| 0x7000f25fc8 | reads counters +0x788/+0x9e0 then calls f_7000887d88(2) | I |
| 0x7000f26054 | reads setting 0x15 twice then calls f_7000887d88(4) | I |
| 0x7000f260b8 | compares row +0xc with arg then calls f_7000887d88(4) | I |
| 0x7000f26118 | checks f_7001824b74(0x13)==6 then calls f_7000887d88(5) | I |
| 0x7000f261ec | queries id 8 twice then forwards float to f_7000f1e9a4 | I |
| 0x7000f263b0 | looks up challenge then calls HideChallenge | C |
| 0x7000f265d0 | forwards boolean to object +0xac8 via f_7000f1e878 | I |
| 0x7000f27074 | reads setting 2 then calls f_70008875ec/f_7000887ac8 | I |
| 0x7000f27308 | constructs list +0x18..+0x34 and tails f_7000dc8610 | I |
| 0x7000f273dc | destructor: f_7000f27360 then free | I |
| 0x7000f27c00 | clears +0x10, promotes state 4 to 7, calls f_7000f29718 | I |
| 0x7000f27cf8 | calls state step f_7000f28c80 with 0 | I |
| 0x7000f27d14 | calls state step f_7000f28c80 with 1 | I |
| 0x7000f27d30 | calls state step f_7000f28c80 with 0 | I |
| 0x7000f27d4c | reads walkup state then calls f_700108b500 | C |
| 0x7000f27f08 | handles walkup input then sets mode +0x50=3 | I |
| 0x7000f281b0 | stores atoi result at +0x30, retries while 1 | I |
| 0x7000f28248 | when state +0x30 is 5 applies choice via f_7000f260b8 | I |
| 0x7000f282b4 | queries virtual predicate +0x148 then falls through | I |
| 0x7000f2832c | rebuilds menu via f_7000f28400 and applies selection | I |
| 0x7000f28400 | resets +0x90 and builds rows from lookup tables | I |
| 0x7000f286d0 | main update gated by +0x10, calls f_7000f28b3c/f_70000c38a0 | I |
| 0x7000f28b0c | looks up +0xf10 then forwards to f_700032a000 | I |
| 0x7000f28b3c | increments entry 3 of object +0x660 by one | I |
| 0x7000f28be4 | increments index at +0x820 when it is not -1 | I |
| 0x7000f28c80 | saves previous state, stores step +0x80, tails f_7000f29534 | I |
| 0x7000f29534 | jump-table dispatch on key code to sub-handlers | I |
| 0x7000f297f0 | tests state +0x30 in range 3..5 | I |
| 0x7000f29804 | when active calls f_700108b500 then f_7000f286d0 | C |
| 0x7000f29980 | reads setting 0x15 then builds row via f_7001849974 | I |
| 0x7000f29b10 | reads setting 0x15 then builds row via f_700184a010 | I |
| 0x7000f29c00 | reads setting 0x15==2 then builds row f_700184a010 | I |
| 0x7000f29dac | reads entry 1 of +0x660 and updates it | I |
| 0x7000f29e88 | resolves object then calls f_70002e2348 and f_70002ed918 | I |
| 0x7000f29f64 | returns mode field +0x50 from manager | I |
| 0x7000f29fd4 | updates view from count +0x698 and subobject +0xa0 | I |
| 0x7000f2a06c | returns global at +0x630 into out pointer | I |
| 0x7000f2a0ec | advances state +0x398 from 1 to 2 | I |
| 0x7000f2a124 | resolves entry via f_700088e530 then calls f_7000f260b8 | I |
| 0x7000f2a260 | calls virtual +0x68 on object +0x350, returns 2 | I |
| 0x7000f2a2c4 | calls virtual +0x108 on object +0x6a8, returns 2 | I |
| 0x7000f2a318 | calls virtual +0x108 on object +0x6a8, returns 2 | I |
| 0x7000f2a36c | resets +0x398 then calls f_7000a2fcf0 when +0x58 set | I |
| 0x7000f2a3d8 | sets state 5 then calls f_7000df2bb0 and f_7000df7b28 | I |
| 0x7000f2a450 | calls virtual +0x90 then sets byte +0x5c | I |
| 0x7000f2a4a4 | sets +0x690=5 then calls f_70000a7660 and f_7000eb2640 | I |
| 0x7000f2a648 | when +0x318 set, calls f_7000a2fcf0(0) and f_70013400e0 | I |
| 0x7000f2a6ac | stores 0x3e8 at +0x68c then handles setting 0x13==4 | I |
| 0x7000f2a73c | stores 7 at +0x68c after f_70008a78ac lookup | I |
| 0x7000f2a770 | returns constant 0 | I |
| 0x7000f2a778 | forwards boolean query to f_7000f335a0 with 1 | I |
| 0x7000f2a794 | returns 5 when f_7000ee0104 true, else checks manager | I |
| 0x7000f2a8ac | checks +0x69d then calls f_7000f32cb4 with 0x20 | C |
| 0x7000f2a8ec | calls home run handler f_7000f33780 | C |
| 0x7000f2a904 | returns 1 when setting 0x13 equals 4 | I |
| 0x7000f2a9a4 | tests byte +0x3a3 and returns inverted flag | I |
| 0x7000f2a9b8 | sets +0x388=10, virtual slot 0x80(9), calls f_7001091fb4 | C |
| 0x7000f2a9f8 | combines two predicates with setting 0x15 value | I |
| 0x7000f2aa34 | returns predicate result from f_7000edf038 | I |
| 0x7000f2aa50 | returns whether state +0xe58 is 0xc or 0xd | I |
| 0x7000f2aa8c | tests row id +0xc equals 0x81, else relooks up | I |
| 0x7000f2aae4 | returns whether +0xe58 is 8 and +0x1100 clear | I |
| 0x7000f2ab28 | returns whether +0xe58 is 8 and +0x1100 clear | I |
| 0x7000f2ab70 | returns whether setting 0x13 equals 5 | I |
| 0x7000f2ab9c | sets state +0x388 to 6 | I |
| 0x7000f2abb4 | returns constant 0 | I |
| 0x7000f2abbc | checks state +0x384 equals 2, sets it to 4, rebuilds list | I |
| 0x7000f2ad60 | calls f_7000f34894 then returns 0 | I |
| 0x7000f2ad78 | looks up entry at +0x998 when +0x338 set; returns 0 | I |
| 0x7000f2adc4 | sets state +0x384 to 2 and byte +0x140 on +0x338 | I |
| 0x7000f2ade0 | starts bullpen flow: sets +0x398/+0x3a0, stores state +0x384 | I |
| 0x7000f2ae40 | queries object 0x15, clears +0x50 and +0x398, calls f_70013400e0 | I |
| 0x7000f2aea0 | resolves id from +0x788 in container +0xda0, acts on hit | I |
| 0x7000f2afc4 | validates argument with f_700088e520 then applies through f_700089de28 | I |
| 0x7000f2b05c | virtual call slot +0x58 on object +0x6a8, returns low bit | I |
| 0x7000f2b090 | converts argument with atoi and forwards to f_7000f30020 | I |
| 0x7000f2b0d0 | calls f_7000f43dc0 with object +0x368, +0x698 and 3 | I |
| 0x7000f2b0fc | calls f_7000f43dc0 with object +0x368, +0x698 and 2 | I |
| 0x7000f2b128 | clears flag +0x398 and conditionally byte +0x39c | I |
| 0x7000f2b140 | resets +0x398 and drives widget +0x798 through vtable +0x78 | I |
| 0x7000f2b1ec | empty stub returning 0 | H |
| 0x7000f2b1f4 | posts event 0xce through f_70005e6b40 | I |
| 0x7000f2b224 | posts event 0xd8 through f_70005e6b40 | I |
| 0x7000f2b254 | calls f_7001340450 with 4 | I |
| 0x7000f2b270 | atoi(argument) then nn::hid::SetSupportedNpadStyleSet | C |
| 0x7000f2b2a4 | tests bit 7 of +0x698 against descriptor byte, returns bit 4 | I |
| 0x7000f2b2f0 | empty stub returning 0 | H |
| 0x7000f2b2f8 | returns low bit of f_7000427f28 | I |
| 0x7000f2b310 | forwards +0x530 to f_7000a5f1f8 then f_7000f1e290 | I |
| 0x7000f2b360 | atoi(argument) then long handler reading +0xc00 | I |
| 0x7000f2b7f8 | checks object +0x128 with f_7000d1b870, then f_7000d1cc04 | I |
| 0x7000f2b848 | reads +0xfd0, calls f_7000a6d050/f_7000a6edc0, tests byte +0x1b | I |
| 0x7000f2b8a0 | compares +0xfd0+0x70 after f_70008e0510, returns bool | I |
| 0x7000f2b930 | guards on +0xfd0/+0x70 then calls f_7000a6d050, f_7000d1f898 | I |
| 0x7000f2b994 | tests field +0x10 of object +0x778, returns comparison flag | I |
| 0x7000f2b9bc | calls f_700076c6b0 and tests value-0x9b below 0x21 | I |
| 0x7000f2b9e0 | double-checks f_70003e53e0 then returns f_70003e5598 result | I |
| 0x7000f2ba04 | checks virtual slot +0x10 equals 3 else returns f_70000a7360 | I |
| 0x7000f2ba64 | tests mode +0xc0 equals 3 then calls f_700108656c, f_7001086770 | I |
| 0x7000f2bb00 | resolves object via f_700177dde0 then calls f_7001878f48 on +0x338 | I |
| 0x7000f2bb40 | empty stub returning 0 | H |
| 0x7000f2bb48 | posts event 0xce through f_70005e6b40 | I |
| 0x7000f2bb78 | tail-calls f_7000f48774 on +0xac8->+0x98 when present | I |
| 0x7000f2bb94 | reads word +0xa4 of object +0xac8->+0xb8 | I |
| 0x7000f2bbb8 | forwards +0xab0 to f_7000f29f64 else reads bytes +0x39c/+0x39d | I |
| 0x7000f2bbe0 | stores atoi(argument) nonzero as byte flag +0x39d | I |
| 0x7000f2bc30 | returns whether +0x50 of f_7000d81dd8() is nonzero | I |
| 0x7000f2be34 | looks up container +0x998 and compares result with +0x6b8 | I |
| 0x7000f2be78 | when +0x330 set, f_7000d8af28 then BoxScore handler f_70004eb59c | C |
| 0x7000f2beec | atoi(argument) indexes table +0x308 and applies entry | I |
| 0x7000f2c0a8 | stores atoi(argument) into word +0x68c | I |
| 0x7000f2c0f4 | resets +0x398 and calls virtual slot +0x98 on +0x5e0 | I |
| 0x7000f2c164 | setter: atoi(argument) stored into word +0x38c | I |
| 0x7000f2c1ac | setter: atoi(argument) stored into word +0x390 | I |
| 0x7000f2c1f4 | when object id 0x13 returns 4, drives substitution menus | I |
| 0x7000f2c3e4 | atoi(argument) then 122 further ops, returns 0 | I |
| 0x7000f2c624 | empty stub returning 0 | H |
| 0x7000f2c62c | empty stub returning 0 | H |
| 0x7000f2c634 | zeroes sixteen qwords +0x5f8..+0x670 then calls snprintf | I |
| 0x7000f2c6f0 | increments counter +0x1fe0 and builds text via f_700153b110 | I |
| 0x7000f2c8d0 | when f_70000a7360, reads record +0xc00 and calls f_7000a59138 | I |
| 0x7000f2c9d8 | returns boolean from f_70000a7f80 | I |
| 0x7000f2c9f0 | posts event 0x2da with payload 9 through f_70005e6b40 | I |
| 0x7000f2ca2c | posts event 0x2da with payload 10 through f_70005e6b40 | I |
| 0x7000f2ca70 | clamps atoi(argument) to 2 and stores at +0x5e0 | I |
| 0x7000f2cabc | looks up id from +0x6a0 in +0xda0, stores field +0xc | I |
| 0x7000f2cb30 | looks up entry in +0xda0 via f_700181cbdc, maps to 0 or 8 | I |
| 0x7000f2cc10 | looks up entry in +0xda0 via f_700181cac4, maps to 0 or 8 | I |
| 0x7000f2cce4 | returns whether f_70008e0510() is nonzero | I |
| 0x7000f2cd00 | returns byte +0x2b of f_7000ed2780()->+0x18 | I |
| 0x7000f2cd34 | branches twice on f_70000a8230 and returns 0 or 2 | I |
| 0x7000f2cdd0 | empty stub returning 0 | H |
| 0x7000f2cdd8 | virtual call slot +0x30 on object +0x1e8, then re-reads it | I |
| 0x7000f2ce2c | empty stub returning 0 | H |
| 0x7000f2ce34 | converts f_70007a9d74() to int at +0x5b0, tests above 2 | I |
| 0x7000f2ce64 | calls f_7000415ebc and returns 0 | I |
| 0x7000f2dabc | constructs subobject at +0x69c with f_70007e0f90 and memset | I |
| 0x7000f2dc8c | tears down object: frees and calls f_7000dc8610/f_70007e10f0 | I |
| 0x7000f2dd34 | deleting destructor: calls f_7000f2dc8c then frees this | I |
| 0x7000f2dd58 | deleting destructor: shifts this by -0x98, calls f_7000f2dc8c, frees | I |
| 0x7000f2dd80 | deleting destructor: shifts this by -0xa0, calls f_7000f2dc8c, frees | I |
| 0x7000f2dda8 | deleting destructor: shifts this by -0x308, calls f_7000f2dc8c, frees | I |
| 0x7000f30020 | large menu update: tests f_70005398c0 on 0xbbbd d089 and runs handlers | I |
| 0x7000f30c20 | reads table +0x678, ids 0x9c8/0x9cc, calls f_7000a5905c | I |
| 0x7000f30ccc | large virtual update building menu state via f_70008c29a8, f_700089aae8 | I |
| 0x7000f31d1c | allocates 0x28-byte block via f_70008b84b0, clears +0x48, returns 1 | I |
| 0x7000f32460 | posts event 0x2e8 through f_70005e6b40, returns 1 | I |
| 0x7000f32610 | handles message 0x2e7, copies text via f_70008a7d30 | I |
| 0x7000f32798 | clears fields +0x638..+0x670 then formats text with snprintf | I |
| 0x7000f335a0 | when object id 0x13 returns 4, drives field-position UI | I |
| 0x7000f33cd0 | allocates and strcpy's text, compares entry id 0x214 | I |
| 0x7000f340d8 | copies +0x128 into +0x698 and reconfigures widget +0x310 | I |
| 0x7000f3414c | handles PauseMenu option via f_7000f25f3c and f_700066cdf0 | C |
| 0x7000f343d4 | shows widget +0x310 with alpha -1.0 via f_7000899ae4 | I |
| 0x7000f343fc | when +0x69e clear and +0x5f0 set, updates widget +0x310 | I |
| 0x7000f34654 | stores argument x1 into +0x698 after f_70000a7360 | I |
| 0x7000f3467c | game-state gate reading byte +0x7e92, returns boolean | I |
| 0x7000f3485c | destroys object +0x6a8 via vtable +0xf0 and clears the slot | I |
| 0x7000f34910 | resets +0x398 and hides widget +0x310 via f_7000898620 | I |
| 0x7000f34968 | configures input 0x14 then tail-calls f_700108710c | I |
| 0x7000f349e4 | substitutes via object +0xac8->+0x98 when argument is 3 | I |
| 0x7000f34bd0 | marks +0x39c, stores +0x5c0, tail-calls widget update f_700089c720 | I |
| 0x7000f34c48 | sets +0x39c and updates widget through f_700089c720 | I |
| 0x7000f34dc0 | virtual calls slots +0x78 and +0x70 then dispatches [x8+0x80] | I |
| 0x7000f34e40 | maps currency id up to 0xb through table +0x2d6, calls f_7000f3d960 | C |
| 0x7000f34fe0 | drives object +0xb30 through f_7000d6d808 and f_7000d6d82c | I |
| 0x7000f350b0 | shows widget +0x310 with alpha -1.0, sets +0x398/+0x39e | I |
| 0x7000f350d4 | tests pointer at +0x58 for null, returns flag | I |
| 0x7000f350fc | sets byte +0x5a9, else formats text through f_700089d4e0 | I |
| 0x7000f3515c | clears +0x69d and tail-calls prompt f_7000f32cb4 with 0x20 | I |
| 0x7000f35168 | compares +0x818->+0x18 with 2 then drives widget +0x798 | I |
| 0x7000f352f4 | gates on f_70000a7360 and f_70000a78f0 then calls f_70000a7990 | I |
| 0x7000f353cc | reads id at +0x6a0 and resolves it via f_700181c83c | I |
| 0x7000f35488 | queries f_700066cdf0 and calls f_70018450e8 when result null | I |
| 0x7000f354dc | tests f_70005398c0 on 0xbbbd d089 then calls f_7000f4a5a8 | I |
| 0x7000f355ec | tests f_7000ee0104 then virtual slot +0x78 on +0xab0 | I |
| 0x7000f35684 | post-game screen: sets +0x3a3, formats pitching line via f_7000f35764 | C |
| 0x7000f35c68 | game-over: tests f_7000f35d80, sets +0x68c=2, formats text | C |
| 0x7000f36380 | resolves via f_7000f25ed0 and stores +0xa08 field into +0x68c | I |
| 0x7000f36418 | drives widget from +0x5d8 through f_7000f25ed0 and +0xad0 | I |
| 0x7000f365f0 | posts event 0x2da, queries f_70008898c4, clears +0x398 | I |
| 0x7000f3667c | runs ACT_DEF_POS_EXIT_MENU action when flag +0x1fc8 is set | C |
| 0x7000f36900 | dispatches ACT_BullpenExitToGame through f_7000f1201c when +0x1fc8 set | C |
| 0x7000f36b20 | builds a large struct of stat strings, calls f_700183e8e0 | I |
| 0x7000f36cd8 | writes +0x28 of object +0x6a8 into caller out-param | I |
| 0x7000f36dc4 | installs fields: stores x19 at +0x28 and +0x8d0+0x10 at +0 | I |
| 0x7000f36dfc | destructor: resets vtable from +0x658 and clears +0x18 | I |
| 0x7000f36e44 | deleting destructor: calls f_7000f36dfc then frees this | I |
| 0x7000f36e70 | stores atoi(argument) into word +0x4c | I |
| 0x7000f36eb8 | stores atoi(argument) into word +0x48 | I |
| 0x7000f36f04 | when (+0x48 or 2) equals 2, calls f_7000f458a0 with widget +0x778 | I |
| 0x7000f36f70 | for +0x48 in 1..3 calls f_7000f45990 after f_7000d1e7b8 | I |
| 0x7000f3773c | empty stub returning 0 | H |
| 0x7000f37d20 | calls f_7001340450 with 4 and returns 0 | I |
| 0x7000f37d44 | atoi(argument), sets +0xe1 flag, calls f_7000f38860 | I |
| 0x7000f37ea0 | virtual +0x198 on +0x798, then f_7001826280 and f_7000f386b8 | I |
| 0x7000f37f98 | stores atoi(argument) into byte +0xe0 | I |
| 0x7000f37fd8 | constructor: installs vtable, operator new, sets +0x128 | I |
| 0x7000f3828c | compares +0x150 with +0x128 after f_7000d1cd98, then f_70007e10f0 | I |
| 0x7000f384a0 | deleting destructor: calls f_7000f38424 then frees this | I |
| 0x7000f384c4 | deleting destructor: shifts this by -0x98, calls f_7000f38424, frees | I |
| 0x7000f385f4 | tests f_70005398c0, queries object 0xf, clears byte +0xe0 | I |
| 0x7000f386b8 | formats text with sprintf and drives f_70004d28a0 | I |
| 0x7000f387f4 | queries object 0x38 via f_7001824b74 and compares with argument | I |
| 0x7000f38860 | large controller handler driving TS_CONTROLLER slots via f_70002030d0 | C |
| 0x7000f38e90 | virtual slot 4: strcpy of argument +0x60 text then f_7000f34e40 | I |
| 0x7000f39380 | virtual slot 5: resets text via f_7000f32798, strcpy, f_7000f3485c | I |
| 0x7000f39f10 | saves custom shift via virtual f_70000c4290 and operator new[] | C |
| 0x7000f3ac20 | scans array +0x250 while count +0x248 below 2, calls f_7000f3f340 | I |
| 0x7000f3ac9c | indexes 0x14-byte records by +0x124 and reads bytes +0x349..+0x34e | I |
| 0x7000f3ae14 | constructor: installs vtable, memsets, tail-calls f_7000f3ae9c | I |
| 0x7000f3ae9c | resets +0x120/+0x124 and registers buffers via f_70008b84b0 | I |
| 0x7000f3b4e8 | destructor: resets vtables from +0xc08 and tears down +0x258 | I |
| 0x7000f3b594 | deleting destructor: calls f_7000f3b4e8 then frees this | I |
| 0x7000f3b5b8 | deleting destructor: shifts this by -0x98, calls f_7000f3b4e8, frees | I |
| 0x7000f3bf68 | defensive alignment coordinator: clamps record index +0x124 to 9 | C |
| 0x7000f3cba8 | branches on +0x50 of f_7000d81dd8 and posts events via f_70005e6b40 | I |
| 0x7000f3d298 | calls f_7000f3c26c (left fielder text) and returns 0 | C |
| 0x7000f3d578 | clears bytes +0x246 and +0x241 when atoi(argument) is nonzero | I |
| 0x7000f3d5d4 | atoi(argument) then writes derived state, returns 0 | I |
| 0x7000f3d648 | calls f_7000f3f184 with 1 | I |
| 0x7000f3d664 | when f_70000a75a0, reads record +0xc00 and calls f_7000a59138 | I |
| 0x7000f3d6e4 | reads word at +0xc00 and compares it with 6 | I |
| 0x7000f3d740 | computes +0x241 from +0x243 shift then dispatches virtually | I |
| 0x7000f3d784 | copies 0x14-byte record +0x278 to +0x340 and calls f_7000f3bf68 | I |
| 0x7000f3d8b8 | memcpy 0xc8 bytes from +0x340 to +0x278 then f_7000f3bf68 | I |
| 0x7000f3d960 | rebuilds defensive positioning: resets +0x234/+0x120, calls f_7000f3dd2c | C |
| 0x7000f3dd2c | matches bytes +0x1..+0x3 of two records and writes outputs | I |
| 0x7000f3df50 | builds defensive-position record list through f_7000f3f758 | I |
| 0x7000f3e8f0 | sets mode bytes +0x234/+0x120 then calls f_7000f3df50 | I |
| 0x7000f3ef74 | restores defensive table entry from +0x278 via f_70001603a4 | I |
| 0x7000f3f340 | indexes tables +0x3cc/+0x408 by argument up to 0xe, calls f_7000f3f758 | I |
| 0x7000f3f4b4 | compares records +0x278/+0x340 and +0x28c/+0x354 with f_7000efef34 | I |
| 0x7000f3f590 | loads record at +0x278 keyed by +0x788 via f_70001603a4 | I |
| 0x7000f3f758 | virtual call f_70000c4290 to build or save a record | I |
| 0x7000f3f8ec | destructor: resets vtable from +0x658 and clears +0x18 | I |
| 0x7000f3f934 | deleting destructor: calls f_7000f3f8ec then frees this | I |
| 0x7000f3f958 | initializer: stores argument at +0x28, -1 at +0x54, reads +0x310 | I |
| 0x7000f3fe30 | stores atoi(argument) into word +0x50 | I |

</details>
<details>
<summary>0x7000f40000 – 0x7000f7ffff · 183 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000f41ccc | walks list from index +0x108, calling f_7000f45f18 | I |
| 0x7000f41da0 | iterates from index +0x108 and processes entries via f_700181c784 | I |
| 0x7000f4244c | virtual lookup f_70000c38a0 on +0x660 then f_7000329c8c | I |
| 0x7000f42764 | constructor: installs vtable from +0xa08 and stores through pointer | I |
| 0x7000f42808 | destructor: resets vtables from +0x668 and frees +0xc0 | I |
| 0x7000f42880 | deleting destructor: calls f_7000f42808 then frees this | I |
| 0x7000f428a4 | deleting destructor: shifts this by -0x98, calls f_7000f42808, frees | I |
| 0x7000f428cc | constructor: initializes subobjects at +0x98 and +0x30658, registers buffers | I |
| 0x7000f430fc | mode 1: clears +0xec, sets flag +0x30658 and +0xf8=1 | I |
| 0x7000f4311c | sets +0xeb=1, clears +0xed and flag +0x30658 | I |
| 0x7000f43140 | resets +0x124, calls f_7000d1e7b8, sets mode +0xec=1 | I |
| 0x7000f43224 | sets mode byte +0xed=1 | I |
| 0x7000f43568 | mode 2: sets +0xf8=2, +0x130=1, flags +0x30658/+0x30662 | I |
| 0x7000f43594 | mode 3: sets +0xf8=3, +0x130=1, flags +0x30658/+0x30662 | I |
| 0x7000f435c0 | empty stub returning 0 | H |
| 0x7000f435c8 | empty stub returning 0 | H |
| 0x7000f435d0 | stores atoi(argument) into word +0x124 | I |
| 0x7000f4361c | empty stub returning 0 | H |
| 0x7000f43624 | tests 16-bit field at +0x185e8 masked 0xffe below 0x19 | I |
| 0x7000f43648 | returns +0xf8 or +0xf8+2 depending on +0x130 | I |
| 0x7000f43660 | atoi(argument) then returns f_7000edf028 of f_7000ed2780 | I |
| 0x7000f436a8 | stores atoi at +0x134 then updates BatText and Zone_%d widgets | C |
| 0x7000f43718 | stores atoi at +0x138, updates Zone_%d text, sets +0x144 | C |
| 0x7000f437dc | atoi(argument) then ACT_PB_HANDEDNESS handler f_7000f448c0 | C |
| 0x7000f43dc0 | edits defensive alignment and formats text via f_7000f43efc | C |
| 0x7000f45230 | updates lineup UI keyed by +0x108 through f_700184bf70 | I |
| 0x7000f45490 | updates lineup UI keyed by +0x10c through f_700184bf70 | I |
| 0x7000f45750 | tests arg bit 0 and writes bar layout from +0x120 | I |
| 0x7000f458a0 | sets state +0xf8=3 and stat +0x12c, resets +0x100 | I |
| 0x7000f45990 | sets state +0xf8=2 and +0x12c, rebuilds BatText labels | I |
| 0x7000f45d64 | clamps float argument near 1.33/-1.25, formats pitch history | I |
| 0x7000f45f18 | gated on state +0xf8==2, then virtual dispatch | I |
| 0x7000f46170 | formats label with snprintf from fields of +0xde8 | C |
| 0x7000f463e4 | constructor: calls f_70007e0f90, clears +0x98/+0xa8/+0xb8 | I |
| 0x7000f4643c | deleting destructor: calls f_7000f46438 then free | I |
| 0x7000f46698 | calls f_7000df0e34 then 1064 float geometry ops | I |
| 0x7000f4785c | tests flags 1, 2 and 3 via f_7000edf028 | I |
| 0x7000f478a0 | constructor: installs vtable, calls f_7000ecaad8, tail f_7000f47900 | I |
| 0x7000f47900 | initialises widget fields +0xe0/+0xe2/+0xe8 and children | I |
| 0x7000f47d14 | destructor: installs vtable, releases +0x108, tail f_70007e10f0 | I |
| 0x7000f47d8c | deleting destructor: calls f_7000f47d14 then free | I |
| 0x7000f47db0 | deleting destructor for interior pointer x0-0x98 then free | I |
| 0x7000f47df8 | clears +0x398 on singleton and sets state +0xe8=3 | I |
| 0x7000f47e20 | resets +0xf8, accepts event id (&0x3f)==0x1d | I |
| 0x7000f47e78 | parses int argument with atoi, then three setters | C |
| 0x7000f47f50 | calls f_7000d1e7b8, f_700181c784 on +0x998, f_7000eded8c | I |
| 0x7000f48120 | clears +0xe8 and returns 1 when +0xf8 nonzero | I |
| 0x7000f4813c | tests two predicates then builds text from +0x6b8 | I |
| 0x7000f48220 | compares +0x778 and +0x420 singletons, sets +0xf8=13 | I |
| 0x7000f48280 | returns whether input flags 1 or 2 are set | I |
| 0x7000f482d8 | reads +0x124 flag, stores at +0xe8, tail f_7000f48368 | I |
| 0x7000f48368 | clears +0x110/+0x120 and calls three UI setters | I |
| 0x7000f4842c | virtual update: tests f_70008898c4, reads byte at +0x7e92 | I |
| 0x7000f48678 | looks up entry at +0x998 then virtual dispatch | I |
| 0x7000f487fc | reads byte +0x98 minus 1 and compares with float | I |
| 0x7000f48858 | checks +0xe0 then queries f_700088e520 and f_70008bb200 | I |
| 0x7000f488cc | stores argument at +0xe0 and clears +0xe8/+0xea | I |
| 0x7000f48924 | sets flag +0xe8=1, refreshes via f_7000f49a30 | I |
| 0x7000f48964 | tests byte +0x2d70 and +0xf8, calls f_7000f34cb8 | I |
| 0x7000f48ab8 | advances counter +0x10c clamped, memsets 0x144 bytes | I |
| 0x7000f48b28 | decrements +0x10c with floor 1, memsets buffer | I |
| 0x7000f48b8c | clamps +0x110 against +0x6b8 count, memsets buffer | I |
| 0x7000f48c08 | clamps +0x110 to half of +0x20 count, memsets | I |
| 0x7000f48c7c | advances +0x114 index while +0x124 table entry nonnegative | I |
| 0x7000f48cc0 | decrements +0x114 index and scans +0x128 table | I |
| 0x7000f48d18 | advances +0x118 up to 14 then memsets and refreshes | I |
| 0x7000f48d7c | steps +0x118 down, memsets buffer, stores at +0x22f8 | I |
| 0x7000f498fc | destructor: installs vtable, calls f_700107ea3c, tail f_70007e10f0 | I |
| 0x7000f499b8 | deleting destructor: calls f_7000f498fc then free | I |
| 0x7000f499dc | deleting destructor via x0-0x98 adjust, then free | I |
| 0x7000f49a30 | rebuilds replay list, measuring strings with strlen | C |
| 0x7000f4a2e0 | builds filtered results list, calls f_7000f49a30 | I |
| 0x7000f4a5a8 | tail f_7000d71c14 on singleton at +0xb60 | I |
| 0x7000f4faf4 | tests +0x1169 flag via f_70008e0510 then f_70009b69f8 | I |
| 0x7000f4fb3c | compares pointer pairs +0x758/+0x760 and +0x780/+0x788 | I |
| 0x7000f4fbdc | installs vtable from +0xcb8 and calls f_70015410b4 | I |
| 0x7000f4fca8 | clears +0x65/+0x169/+0x570, memsets 0x1f0, tail f_7000f4fe0c | I |
| 0x7000f4fe0c | registers sounds 0x11e and 0x65 via f_70005e6830 | I |
| 0x7000f500e0 | runs f_7000f50160 then frees list items, clears +0x570 | I |
| 0x7000f50160 | unregisters sounds 0x11e and 0x65 via f_70005e69d0 | I |
| 0x7000f5107c | copies three ints from +0x818 into +0x814/+0x818/+0x81c | I |
| 0x7000f525a8 | checks moment payoff state and calls f_7000e28bd8 | C |
| 0x7000f52c00 | rebuilds home-run text widget at +0x610, freeing string | I |
| 0x7000f52e48 | large panel builder using operator new[] and free | C |
| 0x7000f54c4c | tests f_70000a7360 then updates scene via f_70008e0510 | I |
| 0x7000f5531c | clears +0x5f8/+0x600 flags and tests +0x5fc==2 | I |
| 0x7000f55350 | returns true when object +0xe58 equals 11 | I |
| 0x7000f55390 | returns whether singleton +0x9e0 equals 1 | I |
| 0x7000f553a8 | calls f_7000d1cd78 then f_700015f5f0, clamps to 0xfd | I |
| 0x7000f553f4 | calls f_7001824b74 with 0x3c and returns nonzero | I |
| 0x7000f55498 | tail-calls f_7000d7412c on singleton +0xab0, masks bit 0 | I |
| 0x7000f554bc | tests setting 0 via f_7001824b74 then f_700074bad0 | I |
| 0x7000f554fc | parses atoi argument and stores at +0x30 | C |
| 0x7000f55550 | sets +0x828=2 and builds string via operator new[]/strcpy | C |
| 0x7000f556a0 | returns ClosedCaption flag via f_7000f1ebb8 on +0xac8 | C |
| 0x7000f556d4 | toggles byte +0x3d and updates via f_70002e2348 | I |
| 0x7000f55f58 | copies ints +0x8/+0xc from +0x818 to +0x830/+0x834 | I |
| 0x7000f55f7c | virtual call slot +0x1b0 on +0x798 object with 1 | I |
| 0x7000f55fb4 | queries f_7000edd844 then compares against +0xa44 byte | I |
| 0x7000f56004 | stores atoi argument at +0xa48 | C |
| 0x7000f56170 | calls f_7000898620 on +0x8 with 0 | I |
| 0x7000f56190 | sets byte +0x35=1 and makes virtual call on +0xab0 | I |
| 0x7000f561d0 | tests f_7000e28ba4 then calls f_7000e28c1c | C |
| 0x7000f56204 | parses atoi argument and calls f_7000a6d7a0 | C |
| 0x7000f562ac | reads f_70009b69f8 result and tests its bound | I |
| 0x7000f56388 | returns early on +0xa4c, else calls f_70000bb41c | I |
| 0x7000f563f4 | tests +0x20-1 below 2 and byte +0x42 | I |
| 0x7000f564ac | returns lowest bit of the argument | I |
| 0x7000f569c4 | writes packed float constants into fields at +0x30 | I |
| 0x7000f57110 | formats label when +0x248>=1, calls f_700183ac6c | I |
| 0x7000f57278 | builds list rows at +0x278 while +0x24c below 0x44 | I |
| 0x7000f57f04 | reads slot +0x260, gets object +0xe0, calls f_70006b3748 | I |
| 0x7000f58628 | clamps list index then fills row via f_7000f57f04 | I |
| 0x7000f588b8 | constructor: installs vtable, operator new[], tail f_7000f58b5c | C |
| 0x7000f58960 | destructor: installs vtable, frees +0x268, tail f_70007e10f0 | I |
| 0x7000f589d4 | deleting destructor: calls f_7000f58960 then free | I |
| 0x7000f589f8 | deleting destructor via x0-0x98 adjust, then free | I |
| 0x7000f58b5c | allocates 0x28 object via f_70008b84b0 and links it | I |
| 0x7000f58ecc | returns whether byte +0x256 equals 0x44 | I |
| 0x7000f58ee0 | clears +0x257 and handles event 0x1d via f_7000f57278 | I |
| 0x7000f58f98 | branches on +0x24d to f_7000f59460 or f_7000f58ee0 | I |
| 0x7000f58fc8 | reads setting 0x15, calls f_7000f2c1f4 and f_7000f5930c | I |
| 0x7000f59090 | polls f_70008bbc30 into 16-bit then updates +0x258 | I |
| 0x7000f59130 | polls event via f_70008bbc30 and calls f_7000f57278 | I |
| 0x7000f591a0 | polls input, clears +0x257, calls f_70008bba00 | I |
| 0x7000f59250 | reads analog value via f_70008bb110 into +0x257 | I |
| 0x7000f59290 | polls input event and forwards to f_7000f57278 | I |
| 0x7000f5930c | indexes table +0x4ec by arg, calls f_7000f57110 | I |
| 0x7000f59460 | clears +0x257 and handles event 0x1d like f_7000f58ee0 | I |
| 0x7000f5a3a4 | clears +0x398 and +0x39c on +0x778 object | I |
| 0x7000f5b004 | virtual dispatch slot +0x88 then calls f_700088e530 | I |
| 0x7000f5b194 | same virtual dispatch, stores result byte at +0x17d | I |
| 0x7000f5b39c | parses atoi argument then calls f_70000aa6c0 | C |
| 0x7000f5b980 | tail-calls f_7000d81dd8 and returns byte +0x26 | I |
| 0x7000f5bd34 | parses atoi argument into byte +0x17e | C |
| 0x7000f5bd74 | calls f_7000819fc8 and masks 16 bits into +0x16c | I |
| 0x7000f5bda8 | parses atoi argument and compares with 1 | C |
| 0x7000f5be18 | atoi then keys f_7000f5fc80 on +0x16c | C |
| 0x7000f5bea8 | atoi, bound-checks below 3, calls f_7000f60218 | C |
| 0x7000f5bfcc | stores atoi at +0x198 and range-checks to 7 | C |
| 0x7000f5c048 | stores atoi argument at +0x19c | C |
| 0x7000f5c58c | constructor: installs vtable, operator new(0x28), links helpers | C |
| 0x7000f5cab8 | deleting destructor: calls f_7000f5ca20 then free | I |
| 0x7000f5cadc | deleting destructor via x0-0x98 adjust, then free | I |
| 0x7000f5d9d4 | resolves lineup via +0x660, calls f_70000c38a0 then f_7000329c8c | I |
| 0x7000f5dc34 | tests f_70008e0510 and setting 4, calls f_70018450e8 | I |
| 0x7000f5df78 | virtual update gated by +0x17d, calls f_70000a7fa0 | I |
| 0x7000f5f75c | looks up unit by +0x174, fills fields via f_700184abb4 | I |
| 0x7000f5fc10 | tests pointer bit 7 of +0x25 and +0x20+11 bound | I |
| 0x7000f5fc80 | substitution builder keyed on +0x174, calls f_700184b3a0 | I |
| 0x7000f60218 | resolves lineup object +0x660 and rebuilds list | I |
| 0x7000f6052c | resolves unit at +0x174, calls f_7000d81dd8, returns 9 | I |
| 0x7000f6086c | resolves unit at +0x174, calls f_700184abb4, returns 9 | I |
| 0x7000f60b90 | builds text lines for unit +0x174 via f_700184a010 | I |
| 0x7000f60fec | if arg nonzero, compares +0x16c and calls f_700184abb4 | I |
| 0x7000f61090 | builds text from +0x998 lookup via f_700184a010 | I |
| 0x7000f6118c | registers handle 0x195 via f_70005e8834 and f_70005e6b40 | I |
| 0x7000f61580 | builds widget via f_7000df0e34 and f_70010ad2c0 | I |
| 0x7000f616dc | constructor: clears fields, registers sound 0x7b, tail f_7000dc8610 | I |
| 0x7000f619dc | deleting destructor: calls f_7000f617a0 then free | I |
| 0x7000f6204c | clears +0x58 and calls f_70010ad2c0/f_70010b04bc | I |
| 0x7000f6206c | atoi argument then tail f_7000899ae4 with float zero | C |
| 0x7000f622dc | gated on +0x58, calls f_70010ad2c0 and tail f_70003d3d50 | I |
| 0x7000f62584 | constructor: calls f_7000dc8fb0, installs vtable, f_70003d4110 | I |
| 0x7000f62608 | destructor: calls five dtor helpers then tail f_70003d3d70 | I |
| 0x7000f62684 | virtual update gated by +0x10 byte, calls GameUniScorer | C |
| 0x7000f629bc | passes +0x414 to f_70003eb818 and tests state 1 | I |
| 0x7000f62d80 | SCREAM audio update: calls f_7001aa1d70 then f_70003e9a18 | C |
| 0x7000f63164 | registers +0x3a0 and +0x3d8 with f_70003d3e5c | I |
| 0x7000f63670 | copies state with memcpy and calls f_7000d6a02c | C |
| 0x7000f63c44 | serialises a block with strcpy, memcpy and memset | C |
| 0x7000f642d8 | deleting destructor: calls f_70003d4138 then free | I |
| 0x7000f642fc | deleting destructor: calls f_70003d4138 then free | I |
| 0x7000f6437c | installs base vtable from +0x760 and calls f_70003e53f0 | I |
| 0x7000f64418 | registers sounds 0x239 and 0x11e via f_70005e6830 | I |
| 0x7000f64598 | reads +0x628 object, adds 2.0f, stores at +0x28 | I |
| 0x7000f645d4 | copies int from +0x8 to +0x20 | I |
| 0x7000f645e4 | constructor: zeroes +0x9c/+0x9e/+0x2c, calls f_7000dcfcd4 | I |
| 0x7000f64788 | switches on opcode 0x60/0x61, calls f_70005e69d0 | I |
| 0x7000f64d5c | bounds argument by 8 then calls f_7000dcfcd4 | I |
| 0x7000f64ee0 | initialises +0x3850 header then tail f_7000f93e80 | I |
| 0x7000f64f28 | constructor: installs vtable and registers +0x2fb0 sub-object | I |
| 0x7000f73410 | gated on argument 4, calls f_7001442e18 for big update | I |

</details>
<details>
<summary>0x7000f80000 – 0x7000fbffff · 470 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000f92d50 | PxP handler dispatching via f_7000e488fc No Doubt Home Run | C |
| 0x7000f937c8 | switches on 16-bit opcode 0x51/0xd2/0x284, tail f_70003df4b8 | I |
| 0x7000f93e80 | resets 0x2e4-byte buffer to 0xff and sets +0x3844=19 | C |
| 0x7000f96ee0 | extracts bitfield from +0x254 and clamps to 0xc35 | I |
| 0x7000f96ef8 | reads vector at +0x180 and clamps count to 0xc35 | I |
| 0x7000f96f74 | calls f_70019c7290/f_70019c7c24 and tests +0x4 sign | I |
| 0x7000f96fb0 | calls f_70006d69e0, masks 16 bits, clamps to 0x13 | I |
| 0x7000f96fd4 | returns whether +0x328 equals argument when nonnegative | I |
| 0x7000f96fe8 | queries f_7001822a34 and calls f_7000e41810 | I |
| 0x7000f97084 | toggles state via f_7000dd4280/f_7000dd41dc after f_7000dcfcd4 | I |
| 0x7000f9713c | similar state toggling via f_7001822db0 after f_7000dcfcd4 | I |
| 0x7000f971fc | calls f_7000dd4280 then f_7000dd41dc on state object | I |
| 0x7000f972b0 | handles table index arg, calls f_7000674f9c and f_700181c83c | I |
| 0x7000f97360 | tests state via f_7000dd4280 and returns 3 | I |
| 0x7000f97410 | forwards two args to f_7000dd4280 and returns bit 0 | I |
| 0x7000f97444 | when f_7000f974c0 returns 3, calls f_70007464c8 | I |
| 0x7000f974c0 | classifies game state via f_70008e0510 and f_7000d1b870 | I |
| 0x7000f976bc | clamps argument to at most 3 | I |
| 0x7000f976cc | clamps argument to at most 4 | I |
| 0x7000f976dc | indexes +0x818 object by f_7000d1e7b8 result | I |
| 0x7000f9772c | clamps argument between 1 and 27 | I |
| 0x7000f97748 | keeps argument when 2 or 3, else fallback | I |
| 0x7000f97760 | PxP intro dispatcher calling f_70006e2b10 when +0x428 set | I |
| 0x7000f979ec | tail f_7001812590(0xffff,0xffff) when +0x428 set | I |
| 0x7000f97a08 | classifies +0x314 counter as above 10 | I |
| 0x7000f97a30 | loops entries comparing via f_700183bb44, returns match | I |
| 0x7000f97aa8 | returns +0x68 of +0x6b8 object clamped to 4 | I |
| 0x7000f97ac8 | picks table 0xd6f or 0x6ae and clamps byte to 4 | I |
| 0x7000f97afc | returns table entry +0xea8[index] for index at most 18 | I |
| 0x7000f97b1c | gated by +0x428, calls f_700183eafc(0x54) then f_7000f97b64 | I |
| 0x7000f97b64 | computes float tier from f_700185a230 against 9.0 | I |
| 0x7000f97e7c | computes float tier from f_700185a230 against 5.0 | I |
| 0x7000f97fa8 | calls f_700066cdf0 then f_700185c230 and f_7000455dc0 | I |
| 0x7000f9807c | returns low 7 bits of 16-bit field +0x2 | I |
| 0x7000f98094 | tests bits 16-22 of +0x0 against 0xe0000 | I |
| 0x7000f980b4 | compares bitfields of +0x0 bits 23-28 vs 12-15 | I |
| 0x7000f980d8 | extracts bits 23-28 of +0x0 | I |
| 0x7000f980f0 | extracts bits 12-15 of +0x0 | I |
| 0x7000f98108 | converts speed bitfields of +0x0 to float | I |
| 0x7000f981b8 | scales bitfield of +0x0 and truncates to int | I |
| 0x7000f98250 | calls f_700066cdf0 then f_700185c230/f_7000455dc0 | I |
| 0x7000f98324 | same helper: f_700066cdf0 then f_700185c230 float result | I |
| 0x7000f98504 | tests state byte +0x8 against 11 or 13 | I |
| 0x7000f9855c | classifies float at +0x560 against 16.0 and 0 | I |
| 0x7000f985a0 | returns a 0..3 code by comparing a float against 20.0 | I |
| 0x7000f986b0 | returns 1 or 2 from two float comparisons with 20.0 | I |
| 0x7000f986d0 | returns 2 when +0x3f7 set, else tests +0x394 | I |
| 0x7000f986f8 | clamps argument x1 into the range 0..2 | I |
| 0x7000f98714 | table lookup at +0xd8c for index up to 22 | I |
| 0x7000f98734 | queries f_7001824b74(5) and maps 0x4f..0x63 | I |
| 0x7000f9879c | tests f_7001824b74(6) result for 2 or 3 | I |
| 0x7000f987dc | for x1 up to 8 selects entry from table at +0x14d4 | I |
| 0x7000f98988 | clamps unsigned 16-bit argument up to at least 13 | I |
| 0x7000f9899c | returns low 16 bits of x1 if under 4, else 4 | I |
| 0x7000f989b0 | clamps unsigned 16-bit argument up to at least 6 | I |
| 0x7000f989c4 | clamps unsigned 16-bit argument up to at least 11 | I |
| 0x7000f989d8 | clamps unsigned 16-bit argument up to at least 31 | I |
| 0x7000f989ec | returns low 16 bits of x1 if under 4, else 4 | I |
| 0x7000f98a00 | clamps unsigned 16-bit argument up to at least 7 | I |
| 0x7000f98a14 | clamps unsigned 16-bit argument up to at least 11 | I |
| 0x7000f98a28 | loads object through +0x820 and compares bytes +0x6b3/+0xd74 | I |
| 0x7000f98a4c | checks global flag +0x483, returns value or its complement | I |
| 0x7000f98a88 | clamps global field +0x468 into 0..4 | I |
| 0x7000f98ab8 | table lookup at +0xde8 for f_70000aa3f0 result up to 2 | I |
| 0x7000f98af4 | queries f_7001824b74(0x3f) and returns 1 or 2 | I |
| 0x7000f98b18 | branches on f_7001824b74(0x13)==4 then builds state | I |
| 0x7000f98d68 | reads value via f_70018659a8/f_7001865984, clamps negative to 0 | I |
| 0x7000f98d9c | tests x1 through f_70018659a8/f_70018658ec, then f_7000dd8cb0 | I |
| 0x7000f98e00 | reads +0x37c and returns 1 or the value | I |
| 0x7000f98e1c | compares count from f_7000203b5c(0), then walks f_7000329ecc | I |
| 0x7000f98eb0 | maps low byte of x1 range 0..7 to 7 or 8 | I |
| 0x7000f98f60 | indexes a 7-way branch by f_7000e48eb0 minus one | I |
| 0x7000f991b0 | loads +0x660 object, calls f_70000c1230 with 3 | I |
| 0x7000f993f8 | resolves +0x660 object via f_70000c4720, counts with f_7000329ecc | I |
| 0x7000f9952c | reads signed 16-bit +0x9c and clamps negative to 0 | I |
| 0x7000f9956c | forwards to f_7000dd8c10 after f_7000dcfcd4, clamps negative | I |
| 0x7000f995a8 | branches on f_7001824b74(0x13) and walks objects at +0x0 | I |
| 0x7000f99674 | returns the low 7 bits of field +0x84 | I |
| 0x7000f996b4 | extracts 7-bit field from +0x74, maps 0x41..0x54 | I |
| 0x7000f996e4 | extracts 4-bit field from +0x74 and tests 1..8 | I |
| 0x7000f99744 | reads +0xda8 pointer and sign-selects f_70018263f8 result | I |
| 0x7000f997e4 | extracts 4-bit field at +0x20, returns value or value-1 | I |
| 0x7000f99824 | tests nibble of +0x20 but returns 0 unconditionally | I |
| 0x7000f99848 | queries f_70000a8dd0, else resolves object via f_70018450e8 | I |
| 0x7000f998ec | extracts 12-bit field from +0x8c and compares 0x7ce | I |
| 0x7000f9992c | branches on f_7001824b74(0x13)==6 and calls f_700065c1f0 | I |
| 0x7000f999a4 | extracts 6-bit field from +0x74, defaults to 0x15 | I |
| 0x7000f999e0 | reads header +0x70 then formats via f_700183aa1c/f_70003e92f4 | I |
| 0x7000f99a84 | queries f_7001824b74(0x13) then f_7000e41810 and f_70003e92f4 | I |
| 0x7000f99aec | extracts 7-bit field from +0x8c and tests 0x76 | I |
| 0x7000f99b48 | indexes table +0xcca by x1 and x2, calls f_700032a000 | I |
| 0x7000f99c80 | loads +0x660 object, calls f_700032a7e4 and f_700032af00 | I |
| 0x7000f99d60 | for x1 equal 6 tests field +0xa4 against 0x32 | I |
| 0x7000f99db4 | dispatches virtual at +0x208 and returns 0x12 by default | I |
| 0x7000f9a030 | calls virtual at +0x208 and returns a boolean | I |
| 0x7000f9a0b4 | extracts 7-bit field +0x76 and maps 0x12..0x2f | I |
| 0x7000f9a11c | clamps argument x1 into 0x12..0x2f | I |
| 0x7000f9a138 | divides (+0x2f4 minus 1) by 11 and indexes bytes | I |
| 0x7000f9a1bc | divides (+0x2f4 minus 1) by 11, defaults 0xb | I |
| 0x7000f9a234 | indexes byte table from +0x2f4 and tests zero | I |
| 0x7000f9a2a8 | adds two floats, compares with zero, returns 0 or 4 | I |
| 0x7000f9a32c | tests +0x84==3 then float +0x55c against 10.0 | I |
| 0x7000f9a3f4 | checks +0x84/+0xa0 then float +0x55c against 25.0 | I |
| 0x7000f9a460 | grades a float on 30/20/14 thresholds, returns 0..3 | I |
| 0x7000f9a4d0 | compares float +0x57c against 0.1 and 3.0 | I |
| 0x7000f9a4f8 | converts float to int, divides by 15, wraps into 0x4b0..0x513 | I |
| 0x7000f9a568 | subtracts 0x4b0 from x1 when above 0x513 | I |
| 0x7000f9a578 | tests whether x1-0x5dc stays within 0xd3 | I |
| 0x7000f9a588 | gated on +0x42a, calls f_700185bcf0 and formats | I |
| 0x7000f9a6c4 | virtual call at +0x30 then f_700181a6bc and f_70018450e8 | I |
| 0x7000f9a74c | tests x1 via f_70017cd44c then f_70017cd4c8/f_70017cd4fc | I |
| 0x7000f9a7b8 | extracts 7-bit field from +0x7c and tests 0x40/0x10 | I |
| 0x7000f9a85c | maps x1 through a compare ladder into 0..6 | I |
| 0x7000f9a890 | maps x1 values 1..3 to 0..3 | I |
| 0x7000f9a8b0 | clamps x1 to 0..0x83 behind flag +0x428 | I |
| 0x7000f9a8d8 | maps x1 to 0..4 using flag +0x428 gates | I |
| 0x7000f9a924 | clamps x1 into 0..0xa | I |
| 0x7000f9a940 | reads +0x668/+0x66c indexed by field +0x68 | I |
| 0x7000f9a988 | adjusts f_7000e43d54 result by subtracting 0x1d | I |
| 0x7000f9a9b0 | indexes +0x670 by +0x68 flag or f_7000e4a6b4 | I |
| 0x7000f9aa08 | maps x1 through 0x64/0x50 compare ladder | I |
| 0x7000f9aafc | uses 1<<x1 bitmask and tests x1 0x31/0x77 | I |
| 0x7000f9ab7c | queries f_7001824b74(0x13), resolves x19 via f_7000e4a178 | I |
| 0x7000f9ac44 | gated on +0x428, calls f_700183aab0 and reads +0x54 | I |
| 0x7000f9aca4 | reads stat 0x16 via f_700183eafc, maps above 4 to 3 | I |
| 0x7000f9ad10 | reads stat 0x16 and returns its int value plus one | I |
| 0x7000f9ad78 | when f_7000f974c0 returns 1, reads stat via f_700183eafc | I |
| 0x7000f9add8 | branches on f_7001824b74(0x13)==6, formats via f_700181c83c | I |
| 0x7000f9b158 | returns flag +0x428 or an x1==1 test | I |
| 0x7000f9b174 | maps signed 16-bit x1 through 0xf9f/0xbb8 thresholds | I |
| 0x7000f9b240 | sign-extends low 16 bits of x1 and selects on sign | I |
| 0x7000f9b258 | gated on +0x42a, reads player stats via f_700183e8e0 | I |
| 0x7000f9b3b0 | gated on +0x42a, formats a player stat via f_700183e8e0 | I |
| 0x7000f9b524 | compares f_7000e4a7c4 float against 0.398 and 0.35 | I |
| 0x7000f9b5d0 | gated on +0x42a, dispatches on f_7001824b74(0x13) | I |
| 0x7000f9b788 | when +0x428 clear, reads stat through f_700183e8e0 | I |
| 0x7000f9b874 | converts f_700183e8e0 stat to int, caps at 0xf | I |
| 0x7000f9b914 | gated on +0x428, reads stat via f_700183e8e0 | I |
| 0x7000f9b988 | gated on +0x42a, queries f_700183aab0 for a stat | I |
| 0x7000f9bad8 | checks +0x428 then compares f_700185a230 rate with 0.5 | I |
| 0x7000f9bc00 | computes a ratio from f_700185a230 and returns up to 0x11 | I |
| 0x7000f9be38 | gated on +0x428, accumulates f_700185a230 into a total | I |
| 0x7000f9bff8 | maps x1 through 0x63/0x59/0x13 ladder to 0..9 | I |
| 0x7000f9c094 | maps x1 through 0x45/0x3b ladder to 0..7 | I |
| 0x7000f9c120 | reads flags +0x2ec0/+0x2ec8 and field +0x130 | I |
| 0x7000f9c16c | forwards four arguments to f_7000dd061c | I |
| 0x7000f9c1fc | reads stat 0x1c via f_700183eafc, returns 0 or 1 | I |
| 0x7000f9c24c | reads stat 0x32 as int when +0x428 set | I |
| 0x7000f9c2bc | reads stat 0x2b, returns 0, 1 or 2 | I |
| 0x7000f9c34c | clamps x1 into 0..0xb | I |
| 0x7000f9c368 | tests whether x1 exceeds 2, returns boolean | I |
| 0x7000f9c374 | clamps x1 into 0..0xb | I |
| 0x7000f9c390 | reads stat 0xc as int via f_700183eafc | I |
| 0x7000f9c3d0 | caps x1 at 0x1c | I |
| 0x7000f9c3e0 | clamps x1 to 0..0x190 behind flag +0x428 | I |
| 0x7000f9c408 | reads stat 0xa via f_700183e8e0 and masks it | I |
| 0x7000f9c5b4 | maps x1 through 0x135/0x12b ladder, default 1 | I |
| 0x7000f9c6a0 | clamps x1 to 0..0x23 behind flag +0x428 | I |
| 0x7000f9c6c8 | maps x1 through 0xf/0x9/0x1 ladder | I |
| 0x7000f9c734 | divides x1 by x2 and compares quotient with 4 | I |
| 0x7000f9c77c | divides by 3 via 0xaaab magic, default 0xf | I |
| 0x7000f9c7d8 | clamps x1 to 0..0x23 behind flag +0x428 | I |
| 0x7000f9c800 | maps x1 through 0x27/0x22 ladder to 0..8 | I |
| 0x7000f9c89c | clamps x1 to 0..0x19 behind flag +0x428 | I |
| 0x7000f9c8c4 | compares f_700185a230 rate with 0.299 and 0.001 | I |
| 0x7000f9c968 | compares f_700185a230 result with 1.5, returns 2 | I |
| 0x7000f9ca3c | compares f_700185a230 result against 0.2246 | I |
| 0x7000f9ca98 | reads stat 0x13 as int via f_700183eafc | I |
| 0x7000f9cad8 | caps x1 at 0x1c | I |
| 0x7000f9cae8 | maps x1 through 0x383/0x2ed/0x2c ladder | I |
| 0x7000f9cb58 | reads stat 0x13 when +0x428 set, compares 5 | I |
| 0x7000f9cc14 | gated on +0x42a, reads 16-bit stat via f_700183aab0 | I |
| 0x7000f9ccf8 | clamps x1 into 1..8 | I |
| 0x7000f9cd14 | clamps x1 into 0..5 | I |
| 0x7000f9cd28 | clamps x1 into 0..5 | I |
| 0x7000f9cd44 | indexes table +0xe1c by field +0x118 minus one | I |
| 0x7000f9cd7c | calls f_70002059d0(0) and returns byte plus one | I |
| 0x7000f9cda0 | looks up +0xda0 entry, formats at +0x50, returns length+1 | I |
| 0x7000f9cde0 | branches on f_7001824b74(0)==7 and builds text via f_70007679b4 | I |
| 0x7000f9d224 | gated on +0x429, maps f_700074bad0 result to 3 or 4 | I |
| 0x7000f9d2a4 | queries f_700074bad0 and f_70007464c8 to pick text | I |
| 0x7000f9d32c | selects text from f_700074bad0/f_70007464c8 family | I |
| 0x7000f9d468 | assembles text from f_7000745e70/f_70007467b0 family | I |
| 0x7000f9d644 | gated on +0x428, compares f_7001853010 output with x1 | I |
| 0x7000f9d6d0 | gated on +0x428, tests f_7001853010 bit | I |
| 0x7000f9d748 | clamps x1 into 0..0xd | I |
| 0x7000f9d764 | computes a distance using sqrtf over f_7000e4a8e4 | C |
| 0x7000f9da18 | compares two floats and returns 0x10e or 0 | I |
| 0x7000f9da7c | tests 16-bit field +0x9a against 0x395f | I |
| 0x7000f9dad0 | tests field +0x9a against a +0xd3c table | I |
| 0x7000f9db28 | tail-calls f_7000dd061c after f_7000dcfcd4 | I |
| 0x7000f9db4c | gets f_7000e41810(1) value, forwards to f_7000dd061c | I |
| 0x7000f9dbc0 | when f_7000f974c0 returns 1, tests f_700185bb90 against 0x11 | I |
| 0x7000f9dc14 | combines flags +0x400/+0x418 with bytes +0x24/+0x23 | I |
| 0x7000f9dc54 | gated on +0x428, calls f_70007679b4 with query result | I |
| 0x7000f9dca4 | clamps x1 to 0..6 behind flag +0x428 | I |
| 0x7000f9dccc | reads stat 0x1b via f_700183ac90/f_700183eafc | I |
| 0x7000f9dd44 | queries f_7001824b74(0) then reads stat via f_700183eafc | I |
| 0x7000f9ddd8 | gated on +0x42a, compares f_7001824b74(0x13) with 6 | I |
| 0x7000f9de70 | caps x1 at 0x65 and compares with flag +0x428 | I |
| 0x7000f9de98 | gated on +0x42a, returns 0 when f_7001824b74(0x13)==6 | I |
| 0x7000f9df30 | gated on +0x42a, long switch on f_7001824b74(0x13) | I |
| 0x7000f9e168 | gated on +0x42a, returns 0 when f_7001824b74(0x13) equals 6 | I |
| 0x7000f9e324 | gated on +0x42a, boolean result on f_7001824b74(0x13) | I |
| 0x7000f9e4e4 | switch on x1+1 via table +0xccf, caps +0x11a0 at 5 | I |
| 0x7000f9e56c | calls f_7001678648, tests field +0x8 against 0x13 | I |
| 0x7000f9e590 | dispatches virtual +0xc0 then divides result by 11 | I |
| 0x7000f9e618 | reads bytes +0x490/+0x491 of global state | I |
| 0x7000f9e648 | queries f_7001824b74(0), then f_70008e0510/f_70008d6e1c | I |
| 0x7000f9e6ec | selects text via f_70007464c8/f_7000745e70 after f_700074bad0 | I |
| 0x7000f9e754 | queries f_7001824b74(0x13) then f_700181c83c and f_7000f974c0 | I |
| 0x7000f9e834 | caps field +0x32c at 0x11 | I |
| 0x7000f9e848 | caps x1 at 0x11 | I |
| 0x7000f9e860 | dispatches virtual +0xc0 and scans its results | I |
| 0x7000f9e9a8 | virtual call at +0x30, then resets object at +0x998 | I |
| 0x7000f9e9dc | resolves object +0x998 and reads stat 0x3b | I |
| 0x7000f9ea24 | virtual +0x30 then stat lookup at +0x998, tests 0x31 | I |
| 0x7000f9eb28 | reads stats 0x3b/0x7c via f_700183bb94, tests 0x31 | I |
| 0x7000f9ec18 | reads byte +0xa and maps 0x59..0x31 to 3/4 | I |
| 0x7000f9ec98 | resolves player then reads stat via f_700183bb94 | I |
| 0x7000f9ed80 | interpolates via f_7001868fd4, compares against 0.5 | I |
| 0x7000f9ee2c | reads stat 0x5a, returns 4 or 5 | I |
| 0x7000f9eeb8 | reads stat 8, maps 0x59/0x13 to 1/2 | I |
| 0x7000f9ef80 | reads stat via f_700183bb94 and tests 0x31 | I |
| 0x7000f9f008 | resolves player and reads stat via f_700183bb94 | I |
| 0x7000f9f0d0 | resolves player, reads stat via f_700183bb94, tests 9 | I |
| 0x7000f9f1d8 | tests whether x1 equals 2, returns boolean | I |
| 0x7000f9f1e4 | clamps x1 into 0..2 | I |
| 0x7000f9f200 | clamps x1 into 0..0xb | I |
| 0x7000f9f21c | clamps x1 into 0..2 | I |
| 0x7000f9f238 | clamps x1 into 0..6 | I |
| 0x7000f9f254 | clamps x1 into 0..6 | I |
| 0x7000f9f270 | clamps x1 into 0..6 | I |
| 0x7000f9f28c | clamps x1 into 0..0x45 | I |
| 0x7000f9f2a8 | clamps x1 into 0..6 | I |
| 0x7000f9f2c4 | clamps x1 into 0..0x19 | I |
| 0x7000f9f2e0 | clamps x1 into 0..8 | I |
| 0x7000f9f2fc | gated on +0x428/+0x42a, loads +0xda8, calls f_7000701f94 | I |
| 0x7000f9f3a4 | adds x2 to +0x1670/+0x1674 by +0x68 flag, divides 11 | I |
| 0x7000f9f3dc | reads +0x3f0, returns 0x15 above 0x14 | I |
| 0x7000f9f420 | looks up +0xda0 text, then reads stats via f_700183eafc | I |
| 0x7000f9f4fc | reads stat 0x1b, returns 0 or 1 | I |
| 0x7000f9f54c | caps x1 at 6 | I |
| 0x7000f9f55c | caps x1 at 6 | I |
| 0x7000f9f56c | maps x1 of 1, 2, 3 to a small enum | I |
| 0x7000f9f590 | virtual call at vtable+0x138 then compares result with 0x2d | I |
| 0x7000f9f704 | rejects x1 outside 1..3, then tests result against 0x2d | I |
| 0x7000f9f858 | loads field +0xda0 and tests a bit of the callee result | I |
| 0x7000f9f984 | looks up key 0xc through f_700183bb94 and compares with 0x7c | I |
| 0x7000f9fad8 | looks up key 5 through f_700183bb94 and compares with 0x7c | I |
| 0x7000f9fbac | looks up key 0 and compares the result with 0x5e | I |
| 0x7000f9fc50 | reads the record at +0xda0 then +0x50 and builds a value | I |
| 0x7000fa002c | looks up key 0 then compares the result with 0x62 | I |
| 0x7000fa018c | returns 2 above 0x17, else forwards to f_7001868fd4 | I |
| 0x7000fa0228 | clamps x1 into the range 0 to 10 | I |
| 0x7000fa0244 | tests byte +0x428 then derives a float near 0.001 | I |
| 0x7000fa02a0 | converts through f_700185a230 and truncates the float to int | I |
| 0x7000fa0318 | branches a float against 0.5 and returns 2 | I |
| 0x7000fa065c | compares a float against 0.4 and returns 4 | I |
| 0x7000fa06f8 | compares a float against 0.45 and selects a result | I |
| 0x7000fa0754 | compares a float against 0.4 and returns 2 | I |
| 0x7000fa0880 | compares a float against 0.4 and returns 0 | I |
| 0x7000fa0950 | repeats the 0.4 float test and returns 0 | I |
| 0x7000fa0a20 | maps x1 to 0..2 using thresholds 0x63 and 0x31 | I |
| 0x7000fa0a6c | maps x1 to 0..2 using 0x82, 0x78, 0x59 thresholds | I |
| 0x7000fa0ad4 | returns min(x1,0x65) or byte +0x428 when set | I |
| 0x7000fa0af4 | maps x1 to 0..7 with thresholds 0x45 and 0x3b | I |
| 0x7000fa0b80 | clamps x1 to 0..0xc8 when flag +0x428 is set | I |
| 0x7000fa0ba8 | range-checks x1-4 against 0x36 and x1 against 0x38 | I |
| 0x7000fa0bd4 | maps x1 in 0..9 down to 0..3 | I |
| 0x7000fa0c0c | reads attribute 0x13 then combines five getter results | I |
| 0x7000fa0d30 | reads attribute 0x13 and forwards to four module getters | I |
| 0x7000fa0e38 | clamps x1 to at most 0x12 | I |
| 0x7000fa0e48 | clamps x1 to at most 0xa | I |
| 0x7000fa0e58 | virtual call at +0x30 then tests mask 0xc000000000 at +0x998 | I |
| 0x7000fa0ee4 | returns bit 0 of f_700027c760 when f_70002845bc is set | I |
| 0x7000fa0f08 | compares +0x8c+2 against +0x194 to return a bool | I |
| 0x7000fa0f5c | guards +0x68 nonzero then resolves a record via five calls | I |
| 0x7000fa1068 | returns byte +0x16 of the object found by f_70017651d0 | I |
| 0x7000fa10a4 | tests bits 30-31 of +0x70 against 1 | I |
| 0x7000fa10f4 | clamps x1 to at most 0x65 | I |
| 0x7000fa1104 | clamps x1 into the range 0 to 9 | I |
| 0x7000fa1120 | clamps x1 to 0..5 around a f_7000dcfcd4 call | I |
| 0x7000fa118c | maps x1 to 0, 1 or 2 with thresholds 0xa and 0x14 | I |
| 0x7000fa1208 | clamps x1 to at most 0xb | I |
| 0x7000fa1218 | reads word +0x718 then interpolates four floats | I |
| 0x7000fa1404 | reads flags +0x2 and +0x3 and float +0x38 | I |
| 0x7000fa144c | returns early for x1 above 8 else calls f_70013f0574 | I |
| 0x7000fa1584 | walks the list at +0x998 for one pitch event | I |
| 0x7000fa1684 | same list walk as 0xfa1584 but limited to x1 below 9 | I |
| 0x7000fa1784 | clamps x1 to 0..3 and returns 0 below zero | I |
| 0x7000fa17a0 | switches on x1 1..3 to choose a base-running handler | I |
| 0x7000fa186c | compares attribute 4 with the field at +0x2f4 | I |
| 0x7000fa189c | maps the attribute 4 byte to 0..9 by wrapped subtract | I |
| 0x7000fa18c8 | clamps x1 into the range 0 to 7 | I |
| 0x7000fa18e4 | adds x2 to the counters at +0x1670 and +0x1674 | I |
| 0x7000fa1940 | computes a step from +0x2f4-1 with multiplier 0xb60b0000 | I |
| 0x7000fa1b3c | same +0x2f4-1 multiply then resolves a record | I |
| 0x7000fa1c80 | returns 2 for x1 above 1 or a missing +0x428 flag | I |
| 0x7000fa1d38 | guards x1 and +0x428 then queries the +0xda0 record | I |
| 0x7000fa1de4 | guards x1 and +0x428 then reads the +0xda0 record | I |
| 0x7000fa1e68 | negates a sign depending on a comparison with 2 | I |
| 0x7000fa1ec0 | virtual call at vtable+0xf8 with argument 1 | I |
| 0x7000fa1f70 | guards x1 then returns a comparison of two counts | I |
| 0x7000fa2004 | returns the 16-bit negation of a f_700185d9b0 count | I |
| 0x7000fa20a4 | reads attribute 0 then dispatches five 0x0744 getters | I |
| 0x7000fa2140 | rounds a float and thresholds it at 500 and 414 | I |
| 0x7000fa220c | rounds a float and returns 10 below threshold 0x18f | I |
| 0x7000fa22c4 | indexes a table by x1 below 8 through five physics getters | I |
| 0x7000fa2394 | larger table walk over the same five physics getters | I |
| 0x7000fa25b0 | reads pointer array element x1 then compares a count | I |
| 0x7000fa25fc | passes a 3-element 0,1,2 array to f_7001a50134 | I |
| 0x7000fa262c | switch on x0-1 in 0..5 via byte table, tail f_70003e92f4 | I |
| 0x7000fa277c | returns x1 unchanged when x1 is at most 3 | I |
| 0x7000fa278c | indexes the dword array at +0x698 by f_7000dd6558 result | I |
| 0x7000fa27d0 | stores x1 at +0x250 when x1 is at most 0x63 | I |
| 0x7000fa27ec | returns x1 when at most 4 else zero | I |
| 0x7000fa27f8 | packs x2 and x3 into a record and returns a capped value | I |
| 0x7000fa2880 | maps the f_7000e4ab68 result into 4..6 | I |
| 0x7000fa28b0 | sorts a float array with qsort and reads fields | C |
| 0x7000fa2cdc | guards x3 and the +0x428 flag then forwards to two helpers | I |
| 0x7000fa2d94 | same guard but reads the +0xda0 record first | I |
| 0x7000fa2e4c | reads a flag then queries f_70006e8350 with 0xa and 1 | I |
| 0x7000fa2ea0 | queries f_70006e84b0 and adjusts a float toward 0.5 | I |
| 0x7000fa3050 | queries f_70006e8350 then scales a timing value | I |
| 0x7000fa32b4 | clamps the f_70006e4f80 byte result to 0xb | I |
| 0x7000fa330c | clamps the f_70006e60b0 byte result to 0xb | I |
| 0x7000fa3384 | compares the f_70006e85f8 result with 0.5 and returns 2 | I |
| 0x7000fa3450 | clamps the f_70006e6270 byte result to 0xb | I |
| 0x7000fa34a8 | clamps the f_70006e4a40 byte result to 0xb | I |
| 0x7000fa3520 | compares the f_70006e8408 result with 0.5 and returns 2 | I |
| 0x7000fa360c | validates a pointer and converts a float read from it | I |
| 0x7000fa373c | same float conversion with four saved vectors | I |
| 0x7000fa389c | reads byte +0x47 of the +0xda0 record and masks 0xffff | I |
| 0x7000fa3964 | same +0x47 byte read with mask 0xffff | I |
| 0x7000fa3a2c | third variant of the +0x47 byte read and mask | I |
| 0x7000fa3af4 | large builder looping 0x19 entries through f_70006b56c0 | I |
| 0x7000fa4014 | classifies x1 into ranges around 0x161, 0x2bd and 0x333 | I |
| 0x7000fa42ac | resolves the +0x998 record then calls five subsystem helpers | I |
| 0x7000fa44c0 | branches when attribute 0x13 equals 6 into two builders | I |
| 0x7000fa45b0 | large event builder gated on +0x428 calling f_700182e2f4 | I |
| 0x7000fa492c | virtual call at +0x30 then four playback helpers | I |
| 0x7000fa4a0c | reads attribute 4 then a virtual call at +0xc0 | I |
| 0x7000fa4aa8 | checks +0x428 then asks f_7001853010 whether to act | I |
| 0x7000fa4b4c | forwards x1 and x2 to f_700076edf0 and returns bit 0 | I |
| 0x7000fa4b6c | returns bit 0 of f_7000ddd68c when x1 is set | I |
| 0x7000fa4b98 | maps the f_700028e4c8 result plus 2 into 0..5 | I |
| 0x7000fa4bd4 | returns a byte from f_7000766a10 when x1 is at most 1 | I |
| 0x7000fa4c0c | reads dword at +0x6a0 then resolves the +0xda0 record | I |
| 0x7000fa4cac | large record builder from +0xda0 with string indexing | I |
| 0x7000fa5240 | builds a list when x3 is non-null, iterating its entries | I |
| 0x7000fa56f4 | compares field +0x4bc with the x1 argument | I |
| 0x7000fa5720 | queries f_700074244c and inverts the result | I |
| 0x7000fa5780 | clamps x1 to at most 0x15 | I |
| 0x7000fa5790 | clamps x1 to at most 0x10 | I |
| 0x7000fa57a0 | clamps x1 to at most 0x1e | I |
| 0x7000fa57b0 | walks f_7001844d48 results until an entry matches | I |
| 0x7000fa5910 | reads the +0xda0 record and qsorts a derived array | C |
| 0x7000fa5d40 | large builder mixing the +0xda0 record and a config flag | I |
| 0x7000fa61cc | tests byte +0x486 then reads a record at +0x143e | I |
| 0x7000fa6534 | maps the f_7000e43d54 result to 0 or 1 | I |
| 0x7000fa655c | compares +0x730 with +0x710 unless f_70008c9788 returns 2 | I |
| 0x7000fa65c8 | forwards x2 up to 9 to f_7001844d48 | I |
| 0x7000fa6638 | compares a float from x1+0x8 against 9 | I |
| 0x7000fa675c | clamps x1 to at most 7 | I |
| 0x7000fa676c | enumerates pitch records through three d1xxx getters | I |
| 0x7000fa6af0 | reads dword at +0x9e0 then calls f_70001e23d8 | I |
| 0x7000fa6bc4 | selects element 0 or 1 of a table at +0x128, reads +0x30 | I |
| 0x7000fa6d1c | same table selection, reads float +0x18 and returns 8 | I |
| 0x7000fa6d8c | tail-calls f_700184b840 with 0xb on the +0x998 record | I |
| 0x7000fa6dc0 | walks the list at +0xda8 summing floats | I |
| 0x7000fa6ef0 | allocates a vector with operator new, fills and frees it | C |
| 0x7000fa72cc | queries 0x32 bytes at +0x3b8 of the +0x998 record | I |
| 0x7000fa7328 | tests whether +0x234 exceeds +0x118 | I |
| 0x7000fa7340 | compares +0x2f4 with the f_700076ed30 result | I |
| 0x7000fa7378 | queries f_7000e4a3c0 with kind 5 and clamps the float | I |
| 0x7000fa73c0 | queries f_7000e4a3c0 with kind 9 and clamps the float | I |
| 0x7000fa7408 | queries f_7000e4a3c0 with kind 0 and clamps the float | I |
| 0x7000fa7450 | reads and zeroes a pitch record through three d1xxx getters | I |
| 0x7000fa7600 | tests floats +0x574 and +0x578 then returns 3 | I |
| 0x7000fa764c | tail-calls f_7001812590 with 0xffff after a flag test | I |
| 0x7000fa7680 | builds an entry through f_700180ef20 and f_700180f528 | I |
| 0x7000fa7804 | branches when attribute 0x13 equals 8 then three helpers | I |
| 0x7000fa78a4 | tests bit 7 of byte +0x25 behind x1 | I |
| 0x7000fa792c | resolves the pointer at +0xf10 and tests f_700032a7e4 | I |
| 0x7000fa7998 | reads float +0x35a0 and scales it by 104.5 | I |
| 0x7000fa7ad4 | tests flags +0x428 and +0x42a then calls f_7001835570 | I |
| 0x7000fa7bb8 | same two-flag test with the result negated | I |
| 0x7000fa7cbc | returns x1 when at most 9 else x8 | I |
| 0x7000fa7ccc | maps x1 to 0..10 with thresholds 0x63 and 0x59 | I |
| 0x7000fa7d78 | reads float +0x18 of the f_70003ec150 result, picks 1/3 or 2/3 | I |
| 0x7000fa7dc8 | returns x1 when at most 7 else x8 | I |
| 0x7000fa7dd8 | adds x2 to a count from the +0xda0 record, capped at 10 | I |
| 0x7000fa7e1c | resolves the object from f_70000aa160 and reads +0x998 | I |
| 0x7000fa7fa8 | branches on attribute 0x13 equal to 6 into two builders | I |
| 0x7000fa8130 | reads a count at +0x168 then +0x10c to index a table | I |
| 0x7000fa8178 | looks a record up via f_70016703f0 and tests byte +0xa0 | I |
| 0x7000fa82cc | builds the +0x998 record list for a play result | I |
| 0x7000fa8540 | maps x1 to 0..13 with thresholds 0xa5 and 0x96 | I |
| 0x7000fa860c | virtual call at +0x208 with x1, returns 0xc above 8 | I |
| 0x7000fa86c4 | follows three pointers to +0x148 and compares key 0xc371 | I |
| 0x7000fa8828 | queries f_70002e90c0 and returns 14 on one branch | I |
| 0x7000fa89a0 | reads pointer +0x660 and dispatches subtype 3 | I |
| 0x7000fa8a5c | reads count 7 from the +0x998 record and clamps to 5 | I |
| 0x7000fa8a9c | maps flag x2 bit 0 to 0x11 or 0x1c, calls f_700065c26c | I |
| 0x7000fa8bc0 | maps x1 to 0, 1, 10 or 11 by range tests | I |
| 0x7000fa8c5c | maps x1 to 1..4 by thresholds 3 and 1 | I |
| 0x7000fa8ca0 | maps x1 using an unsigned compare of x1-1 with 7 | I |
| 0x7000fa8cb4 | large builder gated on x3 at most 6 calling f_70006b56c0 | I |
| 0x7000fa95b0 | parses text with atoi into two zeroed output ints | C |
| 0x7000fa978c | extracts 9 bits of +0x74 and subtracts 0x96 | I |
| 0x7000fa97d0 | walks the list rooted at +0x1118 with stride 0x10b0 | I |
| 0x7000fa9a10 | reads attribute 0x13 and fills two output values | I |
| 0x7000fa9b50 | same attribute 0x13 read, second output variant | I |
| 0x7000fa9c7c | tests the pointer at +0xfd0 for null | I |
| 0x7000fa9c94 | returns bit 0 of the f_700066c4f0 result | I |
| 0x7000fa9cac | iterates to +0x350 and keeps the minimum value | I |
| 0x7000faa158 | loads floats +0x544 and +0x54c from a ball record | I |
| 0x7000faa22c | maps x1 to 0..8 by thresholds 0x69, 0x63 and 0x45 | I |
| 0x7000faa2a8 | walks the list at +0x18 with two iterator calls | I |
| 0x7000faa3a4 | same list walk returning 0..4 by iterator result | I |
| 0x7000faa440 | zeroes four locals then builds a value from x1+0x30 | I |
| 0x7000faa560 | same build with two extra 0x01fd getters | I |
| 0x7000faa6d0 | returns x1 or the flag byte +0x428 depending on a test | I |
| 0x7000faa6e8 | clamps the f_70006e4a40 byte result to 0xb | I |
| 0x7000faa764 | returns the f_70006e4f80 byte for key 5 | I |
| 0x7000faa7ac | clamps the f_70006e4f80 byte result to 0xb | I |
| 0x7000faa828 | queries keys 5 through f_70006e4c00 and f_70006e4dc0 | I |
| 0x7000faa8c8 | same two getters with key 0xa | I |
| 0x7000faa964 | returns the f_70006e5140 byte for key 5 | I |
| 0x7000faa9b0 | clamps the f_70006e5140 byte for key 0xa | I |
| 0x7000faa9f8 | returns the f_70006e4810 byte for key 0xa | I |
| 0x7000faaa44 | returns config flag 0x10 as a bool | I |
| 0x7000faaa70 | returns config flag 4 as a bool | I |
| 0x7000faaa9c | returns config flag 0x11 as a bool | I |
| 0x7000faaacc | returns config flag 0xb as a bool | I |
| 0x7000faaafc | returns config flag 3 as a bool | I |
| 0x7000faab28 | returns config flag 6 as a bool | I |
| 0x7000faab54 | returns config flag 2 as a bool | I |
| 0x7000faab80 | returns config flag 0 as a bool | I |
| 0x7000faabac | returns config flag 0xc as a bool | I |
| 0x7000faabd8 | returns config flag 0xf as a bool | I |
| 0x7000faac04 | returns config flag 0xa as a bool | I |
| 0x7000faac34 | returns config flag 7 as a bool | I |
| 0x7000faac60 | queries f_70006e1ae0 with x1=1, returns bit 0 | I |
| 0x7000faac8c | queries f_70006e1ae0 with x1=9, returns bit 0 | I |
| 0x7000faacbc | queries f_70006e1ae0 with x1=0x12, returns bit 0 | I |
| 0x7000faacec | queries f_70006e1ae0 with x1=5, returns bit 0 | I |
| 0x7000faad1c | queries f_70006e1ae0 with x1=0xd, returns bit 0 | I |
| 0x7000faad4c | queries f_70006e1ae0 with x1=0xe, returns bit 0 | I |
| 0x7000faad78 | computes x1+2*x2+3*x3+4*x4 clamped to 0..10 | I |
| 0x7000faada4 | clamps x1 into 0..10 | I |
| 0x7000faadc0 | clamps x1 into 0..11 | I |
| 0x7000faaddc | reads +0xc8 and +0xcc of f_70008e0510 object | I |
| 0x7000faae50 | checks object fields +0xe58==8 and +0x1110==3 | I |
| 0x7000faae98 | scans records matching byte +0x10 to argument | I |
| 0x7000fab0e0 | picks record field +0xc or +0x1c by byte +0x0, clamps 0..14 | I |
| 0x7000fab15c | table lookups on bytes +0x0/+0x8, result clamped 0..14 | I |
| 0x7000fab27c | computes vector floats from +0x28/+0x30, tests 0x46 threshold | I |
| 0x7000fab34c | maps x1 against 0/5/9 to codes 1,10,x1-5 | I |
| 0x7000fab380 | null-guards args then calls f_70001db950/f_70001e23d8 | I |
| 0x7000fab4a8 | compares global +0x9e0 with x1, calls f_70002803f0/f_700028f760 | I |
| 0x7000fab51c | tests global +0xe00 against 6 then runs 785-op body | I |
| 0x7000fac1a0 | indexes table at +0xd22 from pointer difference, calls f_7000fac550 | I |
| 0x7000fac550 | float-keyed record comparison reading LD16[x0] and +0x4 keys | I |
| 0x7000fad2e0 | indexes table at +0xd34, scales by 4, calls f_7000fad690 | I |
| 0x7000fad690 | compares record keys at +0x4, reads pointer +0x228 | I |
| 0x7000fad874 | stores +0x3850/+0x3858 fields then tail f_7000fd9a80 | I |
| 0x7000fad8bc | vtable slot 0 init: stores vtable at +0x0, calls f_70003d4138 | I |
| 0x7000fbb320 | dispatches on x0==4 after f_7001442e18, reads +0x18 byte | I |

</details>
<details>
<summary>0x7000fc0000 – 0x7000ffffff · 453 functions</summary>

| Address | Role | Tag |
|---|---|---|
| 0x7000fd8700 | reads +0x18 pointer, calls f_70003e5c44 then 734-op update | I |
| 0x7000fd91c8 | switches on LD16[x0+8] values 0xea/0x3f3/0x2f7 | I |
| 0x7000fd9a80 | memsets 0x2e4 bytes at object+0x356c to 0xff | C |
| 0x7000fe43e8 | reads 25-bit field at +0x254, validates against 0xc35 | I |
| 0x7000fe4400 | follows +0x180 pointer chain, calls f_7001a20af4 | I |
| 0x7000fe447c | calls f_70019c7290 then f_70019c7c24(1/2), tests float +0x4 | I |
| 0x7000fe44b8 | calls f_70006d69e0, masks 16 bits, caps at 19 | I |
| 0x7000fe44dc | tests field +0x328 in range 0..x1, returns bool | I |
| 0x7000fe44f0 | queries f_7001822a34/f_7001822a8c and returns flag bit | I |
| 0x7000fe458c | fetches manager then calls f_7000dd4280(1)/f_7000dd41dc(0) | I |
| 0x7000fe4644 | same toggle path, final call f_7001822db0 | I |
| 0x7000fe4704 | manager fetch then f_7000dd4280(1) and f_7000dd41dc(0) | I |
| 0x7000fe47b8 | runs toggle sequence, returns constant 3 | I |
| 0x7000fe4868 | forwards two args to f_7000dd4280 after f_7000dcfcd4 | I |
| 0x7000fe489c | when f_7000fe4918()==3 calls f_700074bad0 and masks 0xff | I |
| 0x7000fe4918 | switch table at +0x3fa keyed by f_7001824b74(0) | I |
| 0x7000fe4a88 | clamps x1 to at most 3 | I |
| 0x7000fe4a98 | clamps x1 to at most 4 | I |
| 0x7000fe4aa8 | indexes pointer array +0x818 by f_7000d1e7b8 result | I |
| 0x7000fe4af8 | bounds x1 into 1..14, treating 13 specially | I |
| 0x7000fe4b18 | returns x8 unless x1 is 2 or 3 | I |
| 0x7000fe4b30 | guarded +0x428 path building f_70006e881c/f_70006e2b10 calls | I |
| 0x7000fe4dbc | when flag +0x428 set tails f_7001812590(0xffff,0xffff) | I |
| 0x7000fe4dd8 | classifies +0x314 value as 0, x8, or 1 | I |
| 0x7000fe4e00 | loops calling f_7001843da0 then f_700183bb44 per index | I |
| 0x7000fe4e78 | reads byte +0x8 of record at +0x900, offset by x1 | I |
| 0x7000fe4eac | indexes word array at +0x628 by x1 <= 18 | I |
| 0x7000fe4ecc | gates on +0x428, calls f_700183eafc(0x54), tails f_7000fe4f14 | I |
| 0x7000fe4f14 | float blend via f_700185a230 against 9.0/6.0 thresholds | I |
| 0x7000fe522c | same float ramp with 5.0 step, returns 2 | I |
| 0x7000fe5358 | returns 7-bit field at +0x2 | I |
| 0x7000fe5370 | tests bits 16-22 of +0x0 against 0xe0000 | I |
| 0x7000fe5390 | compares 6-bit field of +0x0 with 4-bit field | I |
| 0x7000fe53b4 | extracts 6-bit field (bits 23-28) of +0x0 | I |
| 0x7000fe53cc | extracts 4-bit field (bits 12-15) of +0x0 | I |
| 0x7000fe53e4 | builds float from 7-bit and 6-bit fields, calls f_700185a230 | I |
| 0x7000fe5494 | scales 7-bit field by f_700185a230 result, truncates to int | I |
| 0x7000fe552c | calls f_700066cdf0 with out slot sp+0x18, then f_700185c230 | I |
| 0x7000fe5600 | same out-parameter query with 100-op body | I |
| 0x7000fe57e0 | returns 1 when manager field +0x8 is 11 or 13 | I |
| 0x7000fe5838 | classifies float at +0x560 against 16.0, defaults to 0x38 | I |
| 0x7000fe587c | maps float input through 20.0/13.0 thresholds to 2 or 3 | I |
| 0x7000fe598c | reads flags +0x3f7/+0x3f8 and count +0x394 | I |
| 0x7000fe59b4 | clamps x1 to at most 2 | I |
| 0x7000fe59d0 | indexes word table at +0x674 by x1 <= 22 | I |
| 0x7000fe59f0 | queries f_7001824b74(5), maps low byte into range | I |
| 0x7000fe5a58 | clamps x1 to at most 10 | I |
| 0x7000fe5a74 | branches on f_7001824b74(0x13)==6, then subsystem calls | I |
| 0x7000fe5c64 | same 0x13 query branch adding f_700185c230 call | I |
| 0x7000fe5e88 | tests float against 0 and 20.0 | I |
| 0x7000fe5ea8 | returns whether f_7001824b74(6) is 2 or 3 | I |
| 0x7000fe5ee8 | dispatches on x1 <= 8 through f_7000e45720, table at +0x14d4 | I |
| 0x7000fe6094 | clamps 16-bit x1 to at most 13 | I |
| 0x7000fe60a8 | returns 4 when x1&0xfffc zero, else x1&0xffff | I |
| 0x7000fe60bc | clamps 16-bit x1 to at most 6 | I |
| 0x7000fe60d0 | clamps 16-bit x1 to at most 11 | I |
| 0x7000fe60e4 | clamps 16-bit x1 to at most 31 | I |
| 0x7000fe60f8 | clamps 16-bit x1 to at most 31 | I |
| 0x7000fe610c | returns 4 when x1&0xfffc zero, else x1&0xffff | I |
| 0x7000fe6120 | clamps 16-bit x1 to at most 11 | I |
| 0x7000fe6134 | clamps 16-bit x1 to at most 11 | I |
| 0x7000fe6148 | compares bytes +0x6b3 and +0xd74 of object at +0x820 | I |
| 0x7000fe616c | reads flag +0x483 then returns byte or its complement | I |
| 0x7000fe61a8 | clamps manager field +0x468 into 0..4 | I |
| 0x7000fe61d8 | table lookup at +0x6d0 keyed by f_70000aa3f0 low byte | I |
| 0x7000fe6214 | returns 1 or 2 from f_7001824b74(0x3f) low byte | I |
| 0x7000fe6238 | runs when f_7001824b74(0x13)==4, calls f_7000dd8440 | I |
| 0x7000fe6488 | queries f_70018659a8/f_7001865984, clamps negative to zero | I |
| 0x7000fe64bc | queries f_70018659a8 and f_70018658ec then f_7000dd8cb0 | I |
| 0x7000fe6520 | maps +0x37c value to a small flag | I |
| 0x7000fe653c | compares f_7000203b5c(0) against argument after f_7000d1cd98 | I |
| 0x7000fe65d0 | switches on f_7000e48eb0()-1 <= 6 with local flags | I |
| 0x7000fe6820 | dereferences +0x660 then f_70000c1230(...,3) dispatch | I |
| 0x7000fe6a68 | queries f_70000c4720 on +0x660 object, counts f_7000329ecc | I |
| 0x7000fe6b9c | returns 16-bit field +0x9c of x1 dereferenced, clamped | I |
| 0x7000fe6bdc | calls f_7000dd8c10(...,0) via manager, clamps result | I |
| 0x7000fe6c18 | walks linked objects when f_7001824b74(0x13)==6 | I |
| 0x7000fe6ce4 | lookup at object+0x998 then 16-bit field +0x9a | I |
| 0x7000fe6d30 | returns 7-bit field +0x84 of dereferenced x1 | I |
| 0x7000fe6d70 | extracts 7-bit field at +0x74, clamps to 0x41..0x54 | I |
| 0x7000fe6da0 | reads 4-bit field at +0x74 minus one, max 7 | I |
| 0x7000fe6e00 | subtracts f_7001824f80 result from f_70018263f8 value | I |
| 0x7000fe6ea0 | extracts 4-bit field +0x20 minus one, clamped | I |
| 0x7000fe6ee0 | compares two 4-bit nibbles of field +0x20 | I |
| 0x7000fe6f04 | queries f_70000a8dd0 then compares a 64-bit value | I |
| 0x7000fe6fa8 | reads 12-bit field +0x8c, compares to 0x7ce | I |
| 0x7000fe6fe8 | when f_7001824b74(0x13)==6 calls f_700065c1f0 and clamps | I |
| 0x7000fe7060 | extracts 6-bit field at +0x74, max 0x15 | I |
| 0x7000fe70a0 | reads +0x70 then calls f_700183aa1c and f_70003e92f4 | I |
| 0x7000fe7144 | combines f_7001824b74(0x13) with x1+2, calls f_7000e41810 | I |
| 0x7000fe71ac | maps 7-bit field at +0x8c, bounded by 0x76 | I |
| 0x7000fe7208 | indexes table at +0x409 for x1<=4, x2<=9 | I |
| 0x7000fe7340 | gets +0x660 object, calls f_70000c1230(3) and f_700032a000 | I |
| 0x7000fe7420 | for x1 in 6..8 tests +0xa4 against 0x32 and 2 | I |
| 0x7000fe7474 | virtual call through +0x208 keyed by x1<=8, returns 0x12 | I |
| 0x7000fe76f0 | same +0x208 virtual call, returns boolean | I |
| 0x7000fe7774 | clamps 7-bit field at +0x76 into 0x12..0x2f | I |
| 0x7000fe77dc | clamps x1 into 0x12..0x2f | I |
| 0x7000fe77f8 | iterates +0x2f4 count over table at +0x68 | I |
| 0x7000fe787c | same +0x2f4 iteration with bound 11 | I |
| 0x7000fe78f4 | adds two floats and classifies the sum | I |
| 0x7000fe7978 | when +0x84==3 classifies float at +0x55c | I |
| 0x7000fe7a40 | checks +0x84/+0xa0 then float +0x55c against 25.0 | I |
| 0x7000fe7aac | maps float through 30/20/15 thresholds to 1..3 | I |
| 0x7000fe7b1c | tests float at +0x57c against 0.1 and 3.0 | I |
| 0x7000fe7b44 | converts float to int, divides by 5, wraps at 0x4b0 | I |
| 0x7000fe7bb4 | wraps x1 by subtracting 0x4b0 above 0x513 | I |
| 0x7000fe7bc4 | tests x1-0x5dc against a 0xd3 range | I |
| 0x7000fe7bd4 | if flag +0x42a clear, indexes table by f_700185bcf0()-6 | I |
| 0x7000fe7c14 | same +0x42a guard with f_700185bcf0 and 63-op body | I |
| 0x7000fe7d50 | virtual call through manager vtable +0x30 | I |
| 0x7000fe7dd8 | out-param query f_70017cd44c then f_70017cd4c8/f_70017cd4fc | I |
| 0x7000fe7e44 | extracts 7-bit field at +0x7c, compares 0x40/0x10 | I |
| 0x7000fe7ee8 | clamps x1 into 1..4 | I |
| 0x7000fe7f04 | clamps x1 into 0..7 | I |
| 0x7000fe7f20 | clamps x1 to 0x83, zero when +0x428 clear | I |
| 0x7000fe7f48 | maps x1 into 0..4 under flag +0x428 | I |
| 0x7000fe7f94 | selects word +0x668/+0x66c by +0x68, clamps 0x1a | I |
| 0x7000fe7fdc | maps f_7000e43d54 result around 0x1d..0x22 | I |
| 0x7000fe8004 | selects word at +0x670 odd/even by +0x68 | I |
| 0x7000fe805c | maps x1 through 0x64/0x50/0xf thresholds | I |
| 0x7000fe8108 | builds bit mask from x1<=49 and switches | I |
| 0x7000fe8170 | branches on f_7001824b74(0x13), calls f_7000e4a178 | I |
| 0x7000fe8238 | guarded f_700183aab0 lookup then 16-bit field +0x54 | I |
| 0x7000fe82d0 | returns 16-bit field +0x54 after f_700183aab0 | I |
| 0x7000fe8330 | reads stat 0x16 via f_700183eafc, returns int+1 | I |
| 0x7000fe8398 | when f_7000fe4918()==1 reads stat via f_700183eafc | I |
| 0x7000fe83f8 | decodes low byte into 1..8 range | I |
| 0x7000fe84a0 | large f_7001824b74(0x13) branch calling f_700181c83c/f_700184abb4 | I |
| 0x7000fe8800 | returns flag +0x428 or 1 depending on x1 | I |
| 0x7000fe881c | iterates linked list +0x30 under f_7001824b74(0x13) result | I |
| 0x7000fe892c | maps 16-bit x1 through 0xf9f/0xbb8 thresholds to 5/6 | I |
| 0x7000fe89fc | guarded by flag +0x42a then f_7001824b74(0x13) chain | I |
| 0x7000fe8bb4 | clamps x1 low 16 bits to non-negative | I |
| 0x7000fe8bcc | flag +0x42a guard then f_7001824b74(0x13)==6 branch | I |
| 0x7000fe8c98 | same +0x42a guard with 67-op branch cascade | I |
| 0x7000fe8df0 | compares f_7000e4a7c4() against 0.4 and 0.35 | I |
| 0x7000fe8e9c | reads stat via f_7001824b74(0)/f_700183e8e0 when +0x428 set | I |
| 0x7000fe8f88 | flag +0x428 stat path with f_700183f6e4 | I |
| 0x7000fe8ffc | 0.001-scaled float via f_700185a230, tested against 0.5 | I |
| 0x7000fe9108 | 0.001 float conversion then double math, returns 0x11 | I |
| 0x7000fe9340 | 0.001 float path via f_700185a230 after f_7001824b74(0) | I |
| 0x7000fe9500 | maps x1 through 0x63/0x59/0x13 thresholds | I |
| 0x7000fe959c | forwards four args to f_7000dd061c on manager | I |
| 0x7000fe962c | reads stat 0x1c via f_700183eafc, returns >0 flag | I |
| 0x7000fe967c | stat 0x32 via f_700183eafc under flag +0x428 | I |
| 0x7000fe96ec | reads stat 0x2b via f_700183eafc, returns 2 | I |
| 0x7000fe977c | clamps x1 into 0..11 | I |
| 0x7000fe9798 | clamps x1 into 0..11 | I |
| 0x7000fe97b4 | reads stat 0xc via f_700183eafc, returns int | I |
| 0x7000fe97f4 | clamps x1 to at most 0x1e | I |
| 0x7000fe9804 | clamps x1 to 0x190, zero when +0x428 clear | I |
| 0x7000fe982c | reads stat 0xa via f_700183e8e0 then masks bits | I |
| 0x7000fe99d8 | maps x1 through 0x135/0x12b thresholds to 0xd | I |
| 0x7000fe9ac4 | clamps x1 into 0..0x29 with +0x428 gate | I |
| 0x7000fe9aec | maps x1 through 0xf/0x9/0x1 to 3 or 5 | I |
| 0x7000fe9b58 | divides x1 by x2 and tests under 4 | I |
| 0x7000fe9ba0 | computes (x1*9)/3 under flag +0x428 | I |
| 0x7000fe9bfc | clamps x1 into 0..0x29 with flag gate | I |
| 0x7000fe9c24 | clamps x1 into 0..0x1a with flag gate | I |
| 0x7000fe9c4c | 0.001 float via f_700185a230 compared with 0.3, returns 4 | I |
| 0x7000fe9cf0 | 0.01-scaled float via f_700185a230, compares 1.5, returns 2 | I |
| 0x7000fe9dc4 | reads stat 0x5b then long float computation | I |
| 0x7000fea09c | 0.001-scaled float tested against 0.225 | I |
| 0x7000fea0f8 | reads stat 0x13 via f_700183eafc, returns int | I |
| 0x7000fea138 | clamps x1 to at most 0x1c | I |
| 0x7000fea148 | maps x1 through 0x383/0x2ed/0x2c thresholds | I |
| 0x7000fea1d8 | stat 0x13 via f_700183eafc then filter around 5 | I |
| 0x7000fea294 | flag +0x42a guard then f_7001824b74(0x13)/f_700183aab0 | I |
| 0x7000fea334 | same +0x42a guard, sign-extends f_700183aab0 result | I |
| 0x7000fea418 | clamps x1 into 1..8 | I |
| 0x7000fea434 | clamps x1 into 0..5 | I |
| 0x7000fea448 | clamps x1 into 0..5 | I |
| 0x7000fea464 | indexes table at +0x704 by +0x118-1, returns flag | I |
| 0x7000fea49c | calls f_70002059d0 and returns its low byte plus one | I |
| 0x7000fea4c0 | loads +0xda0 object, calls f_700181c83c, forwards +0x50 with length 4 | I |
| 0x7000fea500 | dispatches on f_7001824b74(0)==7, then PXP bonus helpers f_70007679f4/f_700076760c | I |
| 0x7000fea944 | reads flag +0x429 then maps f_7001824b74(0) to 3 or 4 | I |
| 0x7000fea9c4 | when f_7001824b74(0)==1 calls f_700074bad0 and f_70007464c8 | I |
| 0x7000feaa4c | checks flag +0x428 then forwards to f_7000744e84/f_7000745edc | I |
| 0x7000feab88 | combines f_7000745e70/f_70007467b0/f_7000745f48 results after state check | I |
| 0x7000fead64 | returns x1 or f_7001853010 result gated by flag +0x428 | I |
| 0x7000feadf0 | queries f_7001853010 through a stack temp, returns x1 or clamp | I |
| 0x7000feae68 | clamps x1 into 0..13 | I |
| 0x7000feae84 | tests base indices 0,1,2 and computes sqrtf distances between them | I |
| 0x7000feb138 | returns 0x10e (270) when float x0>0 and x2>=0, else 0 | I |
| 0x7000feb19c | walks a list of f_70018450e8 objects when state 0x13 is 6 | I |
| 0x7000feb270 | larger walk of the same f_70018450e8 list after state 6 check | I |
| 0x7000feb350 | gets the singleton via f_7000dcfcd4 then tail-calls f_7000dd061c | I |
| 0x7000feb374 | calls f_7000e41810(1) then f_7000dd061c and merges results | I |
| 0x7000feb3e8 | when f_7000fe4918()==1 compares f_700185bb90(x1) with 0x11 | I |
| 0x7000feb43c | reads flags +0x400/+0x418 then returns byte +0x23 or its negation | I |
| 0x7000feb47c | maps x1 to 1/2 then calls f_7001824b74 and f_70007679b4 | I |
| 0x7000feb4cc | clamps x1 into 0..7 when flag +0x428 is set, else 0 | I |
| 0x7000feb4f4 | tests flag +0x428 and calls f_700183ac90 then f_700183eafc(0x1b) | I |
| 0x7000feb56c | gated on +0x42a, compares state 0x13 with 6, returns x1 or value | I |
| 0x7000feb604 | returns min(x1,100) when x1 exceeds field +0x428, else the field | I |
| 0x7000feb62c | maps x1 bands 0x14/0xa/0 to 3, 1, 0 when +0x428 set | I |
| 0x7000feb66c | gated on +0x42a, checks state 6 then calls f_700183aab0 | I |
| 0x7000feb714 | long switch over state f_7001824b74(0x13) gated on +0x42a | I |
| 0x7000feb94c | state 0x13==6 predicate gated on +0x42a returning 0 or value | I |
| 0x7000febb08 | state 0x13==6 predicate gated on +0x42a returning 0 or 1 | I |
| 0x7000febcc8 | jump table on x1+1 (<5) then clamps field +0x11a0 to 5 | I |
| 0x7000febd50 | calls f_7001678648 and compares its field +0x8 with 0x13 | I |
| 0x7000febd74 | reads +0x68 then dispatches vtable slot +0xc0, maps result-1 against 0xb | I |
| 0x7000febdfc | returns flag +0x490, else byte +0x491 of the f_7000dcfcd4 singleton | I |
| 0x7000febe2c | checks f_7001824b74(0)==1 and f_700074bad0 byte <=0x16 | I |
| 0x7000febe78 | after state 1 calls f_700074bad0, f_70007464c8 and f_7000745e70 | I |
| 0x7000febee0 | when state 0x13==6 calls f_700181c83c and f_7000fe4918 | I |
| 0x7000febfc0 | returns min(field +0x32c, 17) | I |
| 0x7000febfd4 | returns min(x1, 17) | I |
| 0x7000febff0 | dispatches vtable slot +0xc0 on the singleton, branches on result-1 | I |
| 0x7000fec138 | vtable +0x30 dispatch then f_700181a6bc on this+0x998 | I |
| 0x7000fec16c | reads object at +0x998 and tests f_700183bb94 result against 0x31 | I |
| 0x7000fec1b4 | vtable +0x30 then +0x998 lookup, returns 0/1 vs 0x31 | I |
| 0x7000fec268 | checks the +0x998 object via f_700183bb94(0x3b) against 0x59/0x31 | I |
| 0x7000fec308 | reads player byte +0xa and maps 0x59/0x31 ranges to 3 or 4 | I |
| 0x7000fec388 | resolves player object (f_70018450e8 fallback) and compares f_700183bb94 with 0x31 | I |
| 0x7000fec460 | calls f_7001868fd4 and compares the returned float with 0.5 | I |
| 0x7000fec50c | calls f_700183bb94 and maps its result around 0x5a to 4 or 5 | I |
| 0x7000fec598 | calls f_700183bb94(8) and tests result against 0x59 and 0x13 | I |
| 0x7000fec660 | resolves player and returns 0/1 from f_700183bb94 result vs 0x31 | I |
| 0x7000fec6e8 | returns 1 when x1 equals 2 | I |
| 0x7000fec6f4 | clamps x1 into 0..2 | I |
| 0x7000fec710 | clamps x1 into 0..11 | I |
| 0x7000fec72c | clamps x1 into 0..2 | I |
| 0x7000fec748 | clamps x1 into 0..6 | I |
| 0x7000fec764 | clamps x1 into 0..6 | I |
| 0x7000fec780 | clamps x1 into 0..6 | I |
| 0x7000fec79c | clamps x1 into 0..69 (0x45) | I |
| 0x7000fec7b8 | clamps x1 into 0..6 | I |
| 0x7000fec7d4 | clamps x1 into 0..25 (0x19) | I |
| 0x7000fec7f0 | clamps x1 into 0..11 | I |
| 0x7000fec80c | gated on +0x428/+0x42a, calls f_7000651f40/f_7000701f94 on the +0xda8 object | I |
| 0x7000fec8b4 | sums +0x1670/+0x1674 conditionally then tests the total against 0xb | I |
| 0x7000fec8ec | clamps field +0x3f0 into 1..13 | I |
| 0x7000fec918 | resolves the +0xda0 player for x1<=1 via f_700181c83c, returns 0 | I |
| 0x7000fec9f4 | queries the object at x1+0x30 with f_700183eafc(0x1b), returns 0/1 | I |
| 0x7000feca44 | returns min(x1, 6) | I |
| 0x7000feca54 | returns min(x1, 6) | I |
| 0x7000feca64 | maps x1 1/2/3+ to 1/2/3, other values to -2 | I |
| 0x7000feca88 | vtable +0x138 dispatch(3) then tests f_700183bb94 result against 0x2d | I |
| 0x7000fecb9c | for x1 in 1..3 dispatches the singleton and compares result with 0x2d | I |
| 0x7000fecc90 | resolves +0xda0 via f_700181a81c and tests f_700183bb94 result <=0x2d | I |
| 0x7000fecd5c | calls f_700183bb94(0xc) and tests the result against 0x5e and 0x2c | I |
| 0x7000fece50 | calls f_700183bb94(5) and returns 5 with a 47-op fallback | I |
| 0x7000fecf2c | calls f_700183bb94(0) and tests result against 0x5e and 0x31 | I |
| 0x7000fecfd0 | returns 2 when x1>0x17, else f_7001868fd4 result with x21 | I |
| 0x7000fed06c | clamps x1 into 0..10 | I |
| 0x7000fed088 | gated on +0x428, compares f_700185a230 result with 1.0 and 0.2 | I |
| 0x7000fed0e4 | multiplies f_700185a230(x1) by 0.001 and truncates to int | I |
| 0x7000fed15c | classifies f_700185a230(x1) against 0.5 over 242 ops, returns 2 | I |
| 0x7000fed4a0 | classifies f_700185a230(x1) result and returns 4 | I |
| 0x7000fed53c | compares f_700185a230(x1) with 0.5 and returns one of two values | I |
| 0x7000fed598 | compares f_700185a230(x1) with 0.5 over 91 ops, returns 2 | I |
| 0x7000fed6c4 | reads f_700185a230(x1) with 0.5 comparison, returns 0 | I |
| 0x7000fed794 | reads f_700185a230(x1) with 0.5 comparison, returns 0 | I |
| 0x7000fed864 | maps x1 over 0x63/0x31/0x1d to 4/2/1/0 when +0x428 set | I |
| 0x7000fed8b0 | maps x1 over 0x82/0x78/0x59 to 6/2/1/0 when +0x428 set | I |
| 0x7000fed918 | returns min(x1,100) when +0x428 set, else the flag value | I |
| 0x7000fed938 | maps x1 thresholds 0x59/0x4f to 9, 1, 0 | I |
| 0x7000fed9e4 | maps x1 thresholds 0..0xc8 into 0xc9-capped codes when +0x428 set | I |
| 0x7000feda0c | special-cases x1-4==0x36 to 0x3a, gated on +0x428 | I |
| 0x7000feda38 | maps x1 ranges 0/4/9 to 0/1/3 when +0x428 set | I |
| 0x7000feda70 | gated on +0x428, builds a value from f_7000767580 and f_7000dd68d4 | I |
| 0x7000fedb94 | second +0x428-gated variant using f_7000767580 and f_7000dd68d4 | I |
| 0x7000fedc9c | returns min(x1, 18) | I |
| 0x7000fedcac | returns min(x1, 10) | I |
| 0x7000fedcbc | vtable +0x30 then tests bits 0xc000000000 of the +0x998 lookup result | I |
| 0x7000fedd48 | queries f_70002845bc twice and returns bit 0 of f_700027c760 | I |
| 0x7000fedd6c | tests +0x8c==-2 and +0x194 against 1 and 3 | I |
| 0x7000feddc0 | counts via f_7000d1cd98/f_70002059d0 from field +0x68 then formats with f_70017651d0 | I |
| 0x7000fedecc | returns byte +0x16 of the f_70017651d0 object, 1 when +0x68 is zero | I |
| 0x7000fedf08 | tests the 2-bit field at +0x70 bits 2..3 for value 1 | I |
| 0x7000fedf58 | returns min(x1, 100) | I |
| 0x7000fedf68 | clamps x1 into 0..9 | I |
| 0x7000fedf84 | clamps x1 into 0..5 on both sides of a f_7000dcfcd4 call | I |
| 0x7000fedff0 | maps x1 bands 0xa/0x14 to 0/1/2 | I |
| 0x7000fee06c | returns min(x1, 11) | I |
| 0x7000fee07c | clamps x1 into 0..2 | I |
| 0x7000fee098 | reads flag x1+0x2 and the +0x718 vector, calls f_70013f0574 | I |
| 0x7000fee284 | reads flags +0x2/+0x3/+0x5 and float +0x38 of x1 | I |
| 0x7000fee2cc | passes an 8/9/10 index list to f_70013f0574 | I |
| 0x7000fee404 | for x1>=8 queries the +0x998 object via f_70006aba2c/f_70006abb94 | I |
| 0x7000fee504 | for x1>=9 queries the +0x998 object via f_70006aba2c/f_70006abb94 | I |
| 0x7000fee604 | clamps x1 into 0..3 | I |
| 0x7000fee620 | switch on x1 3/2/1 calling f_7000dcfcd4, f_700032a000 and f_7000fee504 | I |
| 0x7000fee6ec | compares f_7001824b74(4) with field +0x2f4, returns 0/1 | I |
| 0x7000fee71c | reads f_7001824b74(4) byte and returns value-1 adjusted against 9 | I |
| 0x7000fee748 | clamps x1 into 0..7 | I |
| 0x7000fee764 | adds x2 to +0x1670/+0x1674 and picks a field by +0x68 | I |
| 0x7000fee7b4 | maps x1 to 1/2 then calls f_7001824b74 and f_7000767844 | I |
| 0x7000fee86c | gated on +0x428, calls f_700181c83c and f_700185d9b0 | I |
| 0x7000fee918 | gated on +0x428, resolves +0xda0 player then calls f_700185d9b0 | I |
| 0x7000fee99c | maps x1 to 1/2 then tests f_7000767094 result against 2 | I |
| 0x7000fee9f4 | dispatches vtable slot +0xf8 with argument 1 | I |
| 0x7000feeaa4 | dispatches vtable slot +0xf8 with 1 then uses the argument | I |
| 0x7000feeb38 | gated on +0x428, resolves +0xda0 and compares f_700185d9b0 result >=x2 | I |
| 0x7000feebcc | negates f_700185d9b0 result on the +0x998 path and masks 16 bits | I |
| 0x7000feec6c | state==1 gated; sums f_7000746638/f_7000744e84/f_7000745edc/f_7000745f48 | I |
| 0x7000feed08 | rounds a float by +/-0.5 to int, tests 500 and 414 | I |
| 0x7000feedd4 | for x1<=8 formats via f_7000d1e7b8/f_7000d1ebb0 then calls f_70014ade5c | I |
| 0x7000feeea4 | longer x1<=8 formatting variant using f_7000d6b0b8/f_7000d6a02c/f_70014ade5c | I |
| 0x7000fef0c0 | indexes an 8-byte-stride table by x1<8, calls f_70001b0c44/f_7001a50134 | I |
| 0x7000fef10c | calls f_7001a50134 with stack array {0,1,2}, returns x0==1 | I |
| 0x7000fef13c | switch over f_7000e4a9c4()-1 using byte table +0x459, tail f_70003e92f4 | I |
| 0x7000fef344 | sign-extends the low 16 bits of f_7000660cf4(x1) and tests against 2000 | I |
| 0x7000fef370 | returns x1 when x1<3, otherwise the x8 fallback | I |
| 0x7000fef380 | reads +0x698 indexed by f_7000dd6558 result when <=1 | I |
| 0x7000fef3c4 | stores x1 at +0x250 when x1 <= 0x63 | I |
| 0x7000fef3e0 | returns x1 when x1<4, else 0 | I |
| 0x7000fef3ec | resolves x1's player object, calls f_70018450e8/f_70007bdeb8, returns <=6 | I |
| 0x7000fef474 | maps f_7000e4ab68() result 0..5 to 1..6 | I |
| 0x7000fef4a0 | sorts a player list with qsort after f_700183f6e4/f_700183e8e0 | I |
| 0x7000fef8cc | for x3<=1 and +0x428 set calls f_7000674870 after f_700181c83c | I |
| 0x7000fef984 | same +0x428-gated f_7000674870 call on the +0xda0 object | I |
| 0x7000fefa3c | adds 8 to x1 when x1>=4 and x2 bit set, else x1-1 | I |
| 0x7000fefa64 | maps the difference x2-x1 (1..6) to codes 0x14..0x17 | I |
| 0x7000fefaa0 | checks f_70006e1dc0 then reads f_70006e8350(10,1) against 0.25 | I |
| 0x7000fefaf4 | reads f_70006e84b0(10,1) and converts the value to a code | I |
| 0x7000fefca4 | samples f_70006e8350(10,1) and returns 10 | I |
| 0x7000feff08 | reads f_70006e4f80(10,1) byte, returns 0xb fallback | I |
| 0x7000feff60 | reads f_70006e60b0(10,1) byte, returns 0xb fallback | I |
| 0x7000feffd8 | reads f_70006e85f8(10,1) and returns 2 | I |
| 0x7000ff00a4 | reads f_70006e6270(10,1) byte, returns 0xb fallback | I |
| 0x7000ff00fc | reads f_70006e4a40(10,1) byte, returns 0xb fallback | I |
| 0x7000ff0174 | reads f_70006e8408(10,1) and returns 2 | I |
| 0x7000ff0260 | gated on +0x428, resolves the x1+0x8 list and calls f_700185a230 | I |
| 0x7000ff0390 | larger +0x428-gated variant of the x1+0x8 list and f_700185a230 | I |
| 0x7000ff04f0 | resolves +0xda0 object, reads byte +0x47, calls f_70006e02a8 | I |
| 0x7000ff05b8 | same +0xda0/+0x47 stat lookup, guarded by f_70018450e8 | I |
| 0x7000ff0680 | third copy of the +0xda0/+0x47 lookup calling f_70006e02a8 | I |
| 0x7000ff0748 | large builder: calls f_70006b56c0 then f_70018450e8 over 0x19-sized data | H |
| 0x7000ff0c68 | maps id ranges 0x2bd/0x161/0x333 into a 12-code category | I |
| 0x7000ff0f00 | resolves +0x998 object then calls f_7000ed2780/f_7000edea18 | I |
| 0x7000ff1120 | gated on state 0x13==6, calls f_70006b3c50 and f_700183aa1c | I |
| 0x7000ff1210 | gated on +0x428, builds a value via f_700182e2f4 then f_70018450e8 | H |
| 0x7000ff158c | vtable +0x30 dispatch then f_7000dde6d0/f_7000dde4fc/f_7000ddcdb4 | I |
| 0x7000ff166c | reads f_7001824b74(4) then dispatches vtable +0xc0 and returns 1 | I |
| 0x7000ff1708 | gated on +0x428, calls f_7001853010 then f_700183e8e0 | I |
| 0x7000ff17ac | forwards x1/x2 to f_700076edf0 and returns bit 0 | I |
| 0x7000ff17cc | returns f_7000ddd68c(x1,x2) bit 0, or 0 when x1 null | I |
| 0x7000ff17f8 | calls f_700028e4c8(1,x1,0) and caps x0+2 at 5 | I |
| 0x7000ff1834 | for x1<=1 with +0x428 set calls f_7000e41810/f_7000766a10 | I |
| 0x7000ff186c | reads index at +0x6a0 then resolves +0xda0 player and calls f_700184abb4 | I |
| 0x7000ff190c | large +0xda0 player scan using f_7001843da0/f_700183bb94 queries | H |
| 0x7000ff1ea0 | builds a list from x3's object via f_700184aca0/f_700184a010 | H |
| 0x7000ff2354 | compares field +0x4bc with x1 and returns 0/1 | I |
| 0x7000ff2380 | allocates 0x800 bytes with new[] for 0x100 entries | I |
| 0x7000ff24c0 | calls f_700074244c(0) then f_70007426f0, returns 1 on hit | I |
| 0x7000ff2520 | returns min(x1, 21) | I |
| 0x7000ff2530 | returns min(x1, 16) | I |
| 0x7000ff2540 | returns min(x1, 30) | I |
| 0x7000ff2550 | tests x1's object with f_7001844d48(0,1) and walks entries | I |
| 0x7000ff26b0 | sorts the f_7000e4a2a0 list with qsort after f_700184a010 | H |
| 0x7000ff2ae0 | big +0xda0 builder sampling f_70006e6270 and f_700184a010 | H |
| 0x7000ff2f6c | walks the +0x143e sub-table when +0x486 set, calls f_7000dd8d2c | I |
| 0x7000ff32d4 | maps f_7000e43d54() result 0/1 to 0/1 | I |
| 0x7000ff32fc | tests f_70008c9788()==2 then differences +0x730 and +0x710 | I |
| 0x7000ff3368 | for x2<=9 reads byte +0xa2 of x1's object | I |
| 0x7000ff33e4 | resolves the x1+0x8 list (f_700183f6e4 fallback) and tests against 9 | I |
| 0x7000ff3508 | returns min(x1, 7) | I |
| 0x7000ff3518 | updates the +0x998 object from f_7000d16568/f_7000d19630/f_7000d18070 comparisons | I |
| 0x7000ff38a0 | reads the +0x9e0 counter and calls f_70001e23d8 | I |
| 0x7000ff3974 | indexes the +0x128 array by x1, calls f_7000206094, reads +0x30 | I |
| 0x7000ff3acc | indexes the +0x128 array, reads float +0x18, returns 8 | I |
| 0x7000ff3b3c | for x1<=1 tail-calls f_700184b840(object+0x998+0x50, 0xb) | I |
| 0x7000ff3b70 | loops the +0xda8 list calling f_700185c230/f_7000e4a178 | I |
| 0x7000ff3ca0 | allocates a vector with operator new/free and tail-calls f_7000ff407c | I |
| 0x7000ff407c | reads f_7001862710(object+0x3b8, 0x32) float, returns 5 fallback | I |
| 0x7000ff40d8 | compares +0x234 with +0x118 and zero, returns 0/1 | I |
| 0x7000ff40f0 | compares field +0x2f4 with f_700076ed30(x1,x2,3) result | I |
| 0x7000ff4128 | converts f_7000e4a3c0(...,5) to int against 11.0 | I |
| 0x7000ff4170 | converts f_7000e4a3c0(...,9) to int against 13.0 | I |
| 0x7000ff41b8 | compares a float from f_7000e4a3c0 with 16.0 and converts to int | I |
| 0x7000ff4200 | zeroes object via f_7000d16568/f_7000d19630 then ST32[+0x0]=0 | I |
| 0x7000ff43b0 | returns 3 when +0x574 and +0x578 are positive | I |
| 0x7000ff43fc | when +0x428 set, calls f_70006e2b10 then tails f_7001812590(0xffff) | I |
| 0x7000ff4430 | guards +0x428 then formats via f_700180ef20 and f_700180f528 | I |
| 0x7000ff45b4 | queries script var 0x13 and branches when it is not 8 | I |
| 0x7000ff4654 | tests bit 7 of the object byte at +0x25 | I |
| 0x7000ff46dc | reads global +0xf10 then tests f_700032a7e4 bit 0 | I |
| 0x7000ff4748 | reads float at +0x35a0 and compares with 104.5, returns 0x56 | I |
| 0x7000ff4884 | guards +0x428/+0x42a then returns f_7001835570 result or zero | I |
| 0x7000ff4968 | guarded +0x428/+0x42a lookup returning value or its negation | I |
| 0x7000ff4a6c | returns x1 when below 9, else the fallback x8 | I |
| 0x7000ff4a7c | maps x1 through 99 and 89 thresholds to 9/10 then masks | I |
| 0x7000ff4b28 | calls f_70003ec150 and picks float 0.332 or 0.664 | I |
| 0x7000ff4b78 | returns x1 when below 7, else the fallback x8 | I |
| 0x7000ff4b88 | reads +0xda0, indexes field 4 via f_700184a010, adds x19 | I |
| 0x7000ff4bcc | resolves f_70000aa160 then reads fields of the +0x998 object | I |
| 0x7000ff4d58 | queries script var 0x13, on 6 calls f_700183ac90 and f_700183eafc | I |
| 0x7000ff4ee0 | reads +0x168 then +0x10c and returns count-1 when <= 4 | I |
| 0x7000ff4f28 | when flag bit 0 set, follows +0x8 and reads +0xa0 | I |
| 0x7000ff507c | tests f_700185bc80 then builds lookup via f_700185c420/f_7001860228 | I |
| 0x7000ff513c | iterates the list at +0x68 calling f_700184aca0 per entry | I |
| 0x7000ff53b0 | maps x1 through 165 and 150 thresholds to 12/13 | I |
| 0x7000ff547c | for x1 <= 8 dispatches vtable +0x208, else returns 12 | I |
| 0x7000ff5534 | compares script vars 1 and 2 fetched with f_7001824b74 | I |
| 0x7000ff5660 | indexes a 0x2d8-stride array, reads +0xdd0 then +0xb04 | I |
| 0x7000ff5724 | resolves the +0x18/+0x10 chain and calls f_700143bf44(0xc371) | I |
| 0x7000ff5888 | compares the f_70002e90c0 result and returns 10 or 0 | I |
| 0x7000ff59a0 | walks +0x660 then calls f_70000c1230 with 3 | I |
| 0x7000ff5a5c | reads field 7 at +0x998/+0x50 and clamps it to 5 | I |
| 0x7000ff5a9c | picks constant 0x1c or 0x11 from x2 bit 0, calls f_700065c26c | I |
| 0x7000ff5b70 | maps x1 to state ids, returning 10/11 near 11 | I |
| 0x7000ff5c0c | maps x1 to 1..4 by comparisons with 3 and 1 | I |
| 0x7000ff5c50 | returns x1 for small x1 else x1-1, compared with 7 | I |
| 0x7000ff5c64 | large x3 <= 6 switch dispatching f_70006b56c0 | I |
| 0x7000ff6560 | parses text with atoi into two out params and calls f_700183aa1c | C |
| 0x7000ff673c | reads the 9-bit field at +0x74, subtracts 0x96 when >= 150 | I |
| 0x7000ff6780 | guards pointer at +0x1118 and walks a table near 0x10b0 | I |
| 0x7000ff69c0 | checks +0x428 then queries var 0x13 and formats via f_700183aa1c | I |
| 0x7000ff6b00 | same +0x428 guard, var 0x13 lookup then f_700183aa1c | I |
| 0x7000ff6c2c | returns 1 when the pointer at +0xfd0 is non-null | I |
| 0x7000ff6c44 | returns bit 0 of f_700066c4f0 | I |
| 0x7000ff6c5c | maps x1 1/2 through f_7000770a90 after the +0x428 guard | I |
| 0x7000ff6ccc | reads +0x350 fields via f_70006e1d48/f_70006e31a0, returns clamped | I |
| 0x7000ff7178 | reads counters +0x544/+0x54c after f_7000d1cd78/f_7000205444 | I |
| 0x7000ff724c | maps x1 through 105/99/69 thresholds into buckets 8/7/2 | I |
| 0x7000ff72c8 | reads +0x18 then f_70003dfee4/f_70003dffac, defaults 8 | I |
| 0x7000ff73c4 | same +0x18 lookup as ff72c8 but defaults 4 | I |
| 0x7000ff7460 | builds four stack strings then calls f_700183e8e0/f_700183f6e4 | I |
| 0x7000ff7580 | same string builder plus f_70001fd560/f_70001fcf68 extras | I |
| 0x7000ff76f0 | returns x1 when +0x428 set and x1 < 11, else fallback | I |
| 0x7000ff7708 | calls f_70006e4a40(5,1) and maps the byte, else 11 | I |
| 0x7000ff7784 | returns the low byte of f_70006e4f80(5,1) | I |
| 0x7000ff77cc | calls f_70006e4f80(5,1) and defaults to 11 | I |
| 0x7000ff7848 | calls f_70006e4c00/f_70006e4dc0(5,1), defaults 12 | I |
| 0x7000ff78e8 | calls f_70006e4dc0(10,1) and defaults to 12 | I |
| 0x7000ff7984 | returns the byte from f_70006e5140(5,1) | I |
| 0x7000ff79d0 | returns the byte from f_70006e5140(10,1) | I |
| 0x7000ff7a18 | calls f_70006e4810(10,1) and masks the byte | I |
| 0x7000ff7a64 | var 0x13 lookup then formats through f_7000446a70 | I |
| 0x7000ff7bd4 | var 0x13 == 6 branch formatting via f_7000e4a178 | I |
| 0x7000ff7d24 | calls f_700066cdf0 then f_70003fee58, returns bit 0 | I |
| 0x7000ff7d70 | var 0x13 == 4 branch computing via f_700043b308/f_7000453408 | I |
| 0x7000ff7e74 | calls f_700066cdf0 into slot +0x18 then f_700042a7b4 | I |
| 0x7000ff7fd0 | for var 0x13 == 4 calls f_70003fdc78(0x87) | I |
| 0x7000ff8144 | var 0x13 == 4 branch calling f_70003fdc78/f_70003fddc4/f_70003e92f4 | I |
| 0x7000ff8544 | calls f_7000edd1b0 on the f_70006b3c50 result and subtracts 1 | I |
| 0x7000ff85b0 | calls f_7000edd6c0 and returns x0-5 clamped | I |
| 0x7000ff8610 | scans list at +0x900 while +0x2f4 >= 1, caps at 5 | I |
| 0x7000ff86c4 | computes a float from +0x28/+0x30 and compares with 70 | I |
| 0x7000ff8794 | maps x1 <= 9 to a flag then long 766-op body | I |
| 0x7000ff93c0 | indexes byte table at +0x5d0 by (x1-x0)/8 then f_7000ff9770 | I |
| 0x7000ff9770 | compares floats at +0x4 and stores a pointer at x20 | I |
| 0x7000ff9944 | constructs object: class ptr at +0x0, 0 at +0x8, f_70003ef934 at +0x20 | C |
| 0x7000ff9dd0 | walks the +0x628 list until null and zeroes +0x28 | I |
| 0x7000ff9e10 | virtual dispatch at vtable +0xf8 after f_7000dcfcd4 | I |
| 0x7000ffa268 | forwards x1+0x20 to f_70003dfc0c and tests the +0xc flag | I |
| 0x7000ffa320 | writes 0x131 at +0x3850 then tails f_700102b5c8 | I |
| 0x7000ffa368 | vtable slot 0 constructor: class ptr at +0x0 then +0x2fb0 init | I |

</details>
